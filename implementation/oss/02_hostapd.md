# hostapd：有線AuthenticatorとMKA
## 1. 責務
802.1X Authenticator/NAS、EAPOLとRADIUS EAP-Messageの中継、Access-Accept/Reject処理、MSK取得、KaY/CP/SecY制御。外部FreeRADIUSがTLSを終端。hostapdだけでL2転送を担当しない。
## 2. 処理とソース
|ファイル|調査対象|
|---|---|
|hostapd/config_file.c|設定解析とビルド条件|
|src/ap/ieee802_1x.c|RADIUS受信、ieee802_1x_get_keys、EAP状態|
|src/radius/radius.c|radius_msg_get_ms_keys、属性復元|
|src/ap/wpa_auth_kay.c|ieee802_1x_notify_create_actor_hapd|
|src/pae/ieee802_1x_key.c|CAK/CKN/ICK/KEK|
|src/pae/ieee802_1x_kay.c, ieee802_1x_cp.c|MKA/CP|
|src/drivers/driver_macsec_linux.c|EAPOL RX、SecY callbacks、Netlink|
Access-Accept→EAP鍵取得→actor生成→KaY→SAという調査経路。固定版の完全なcall graphは未確認。旧版ソースの関数存在は統合成功の証明ではない。
## 3. 導入と設定
apt install hostapd。hostapd -v/-h。macsec_linux driver有無、CONFIG_MACSEC/CONFIG_DRIVER_MACSEC_LINUXとRADIUS client機能を確認。wired driverは認証単体の切り分け候補。外部EAP server構成でhostapdの内部TLS serverは不要。
|項目|候補値|意味|
|---|---|---|
|interface|veth-a|アクセス側物理IF|
|driver|macsec_linux|MACsec連携候補|
|ctrl_interface|/run/radius-lab/nas|管理socket|
|ieee8021x|1|802.1X|
|eapol_version|3|MACsec対応ビルドで許容確認|
|eap_server|0|外部EAP server|
|own_ip_addr|192.168.100.1|NAS識別IP候補|
|nas_identifier|nas-a|NAS識別|
|auth_server_addr|192.168.100.2|RADIUS管理IP|
|auth_server_port|1812|認証UDP|
|auth_server_shared_secret|個別生成値|NAS/Serverで一致、Git禁止|
|macsec_policy|1|MACsec有効候補。Key Server判断に従う|
|macsec_integ_only|0|暗号化要求|
|macsec_replay_protect|1|再送防止要求|
|mka_priority|128|実験用優先度|
|mka_cak/mka_ckn|未設定|PSKを使用しない|
```ini
interface=veth-a
driver=macsec_linux
ctrl_interface=/run/radius-lab/nas
ieee8021x=1
eapol_version=3
eap_server=0
own_ip_addr=192.168.100.1
nas_identifier=nas-a
auth_server_addr=192.168.100.2
auth_server_port=1812
auth_server_shared_secret=REPLACE_WITH_RANDOM_SECRET
macsec_policy=1
macsec_integ_only=0
macsec_replay_protect=1
mka_priority=128
```
隔離namespaceで hostapd -d nas.conf。hostapd_cli -p /run/radius-lab/nas -i veth-a status / all_sta（対応確認）。共有秘密は設定時のみ置換。ログに鍵を出さない。
## 4. ポート制御
KaYのCP状態機械からSecY操作が呼ばれるが、Linux driverがすべてのCP状態を実際の転送遮断に反映するかは未確認。macsec_policy=1のみでは平文禁止保証なし。物理IFはデータBridgeへ入れない。保護・厳格検証・SA状態を観測し、認証失敗/SAなし/daemon停止で負試験。2ポートではインスタンスごとのsocket、IF、NAS識別を分離。管理IFを転送経路から隔離。
## 5. 拡張
256 bit CAKの導出・ICK/KEK・SAK suite、CoA、RADIUS/1.1、動的認可を後で検討。標準で不足が明らかになるまで改造しない。
## 6. 根拠
- https://w1.fi/hostapd/
- https://chromium.googlesource.com/chromiumos/third_party/hostap/+/refs/heads/firmware-ec-R131-16063.2.B-wpa_supplicant-2.10.0/hostapd/hostapd.conf
- https://android.googlesource.com/platform/external/wpa_supplicant_8/+/c3b41ba025127c4a6cd2a567f9b904ea3fbaa826/src/ap/wpa_auth_kay.c
- https://www.rfc-editor.org/rfc/rfc3579.html
- https://www.rfc-editor.org/rfc/rfc3580.html
設定は未試験。既定値・全範囲・条項番号は採用版で追確認。