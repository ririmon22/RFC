# RADIUS実験：基本暗号プロファイルとMKA起動調査

2026-12-01。方針変更：256 bit級暗号は拡張要求。基本試験では既存OSSによるEAP-TLS→MSK→CAK/CKN→MKA→SA導入→通信許可を優先する。本書は[前回ソース調査](RADIUS実験_EAP由来MKA_ソースコード調査.md)の補足・訂正。実機試験未実施。

## 1. 基本プロファイル

|項目|基本候補|将来変更|
|---|---|---|
|証明書/署名|ECDSA P-256/SHA-256|P-521/SHA-512、CAチェーン再発行|
|TLS鍵交換|ECDHE P-256|P-521、両端のgroup設定|
|TLS|1.2以上、EAP-TLS 1.3は対応確認後|AES-256対応suite等|
|MSK|64 octets|長さ自体は変更不要|
|CAK|16 octets|EAP由来32 octetsの規格・実装照合|
|ICK/KEK|16 octets候補|CAK/KDF/アルゴリズム選択の照合|
|SAK|16 octets|32 octets、MKA suite選択|
|MACsec|GCM-AES-128|GCM-AES-256または対応するXPN|
|RADIUS|隔離した管理リンク上の従来UDP|RADIUS/1.1等、MD5依存排除|

従来RADIUSを含むため全体128 bit強度を保証しない。GCM/CMACの128 bitタグはAES-256にしても変更されない。将来の移行は[規格横断プロファイル](256bit暗号強度_規格横断プロファイル.md)参照。PSK CAK、静的SAKは切り分けのみ。

## 2. Supplicant側：固定タグで確認した呼出

参照：hostap_2_11 の wpa_supplicant/wpas_glue.c、253–344行付近。
https://chromium.googlesource.com/chromiumos/third_party/hostap/+/refs/tags/hostap_2_11/wpa_supplicant/wpas_glue.c

EAPOL完了callback wpa_supplicant_eapol_cb() は result が EAPOL_SUPP_RESULT_SUCCESS の場合に ieee802_1x_notify_create_actor(wpa_s, wpa_s->last_eapol_src) を呼ぶ。失敗時は認証タイムアウト処理へ進む。これは前回の推定を訂正する重要点。wpa_supplicant_notify_eapol_done() は別のcallbackで、WPA状態遷移を扱い、このactor生成の直接呼出元ではない。

```text
wpa_supplicant_eapol_cb()
  ├─ failure: 認証失敗処理
  └─ success: ieee802_1x_notify_create_actor()
               -> wpas_kay.c 内のMSK取得・CAK/CKN導出・actor生成（旧版で確認、2.11本体の再照合必要）
```

## 3. Authenticator側

Android/FreeBSDの公開ミラーで ieee802_1x.c から ieee802_1x_notify_create_actor_hapd() が呼ばれることを検索索引で確認。FreeBSDの2.9取り込み差分には wpa_auth_kay.c 内でKaY未初期化またはDO_NOT_SECUREなら処理しない条件、MSK取得処理がある。2.11固定タグの該当ページは取得失敗したため、正確な直接呼出元・条件・順序は未確定。

- https://android.googlesource.com/platform/external/wpa_supplicant_8/+/0be32f16ad21da5b5f30ab56b2b49a10260c41fc/src/ap/ieee802_1x.c
- https://cgit-dev.freebsd.org/src-test/commit/?id=61ba7d6203bdf21c1e14dda217e1bcbe7b35abf6

確認すべき経路：RADIUS Access-Accept -> MPPE属性復元 -> EAP状態機械へ鍵設定 -> EAP成功/認可通知 -> actor生成 -> 共通KaY -> SecY操作。これは探索順であり確定call graphではない。

## 4. ドライバ選択とビルド

|項目|候補|
|---|---|
|Supplicant|macsec_linux、key_mgmt=IEEE8021X、eap=TLS、macsec_policy=1|
|Authenticator|driver=macsec_linux、ieee8021x=1、macsec_policy=1、外部RADIUS設定|
|ビルド|CONFIG_MACSEC=y、CONFIG_DRIVER_MACSEC_LINUX=y、CONFIG_EAP_TLS等を採用版で確認|
|暗号スイート|GCM-AES-128（既定候補）|
|PSK設定|mka_cak/mka_cknを設定しない|

上記は設定候補であり、そのまま動くことを確認した設定ファイルではない。wiredドライバは比較用。macsec_linuxの有線EAPOL受信・SecY callbackを優先調査。ホストのNetworkManagerとの管理競合を避ける。2.11は参照版であり本番採用版ではない。修正済みの保守版を実験開始時に選定する。

## 5. 最小実験

Ubuntu24.04上にpeer、NAS、RADIUSの3 namespace。peer–NASはveth、NAS–RADIUSは別veth。Bridge/OVSはまだ置かない。証明書は試験CAで発行し、サーバ名・CA検証を有効にする。RADIUS管理IPは独立経路。データIPはMACsec論理IFだけに設定する。

|試験|合格条件|
|---|---|
|T1|EAP-TLS成功、Access-Accept、証明書検証|
|T2|両端でEAP由来actor生成、PSKなし|
|T3|MKPDU交換、同じCAへの参加、Key Server選出|
|T4|Tx/Rx SA導入と有効化、AES-128|
|T5|MACsec論理IF間のping成功、物理vethで0x88E5を観測|
|T6|誤証明書/SAなし/認可拒否でデータ通信不可|

コマンド候補：wpa_supplicant -h、hostapd -h、ip link show type macsec、ip macsec show、tcpdump -ni IF 'ether proto 0x888e or ether proto 0x88e5'。ip macsec show等の出力に鍵が含まれる可能性があるため保存前に除去する。デバッグ鍵表示オプションを禁止。T1〜T6合格後に端末B、Bridge/nftables、OVSを追加。

## 6. 256 bit移行の残課題

CAK導出・MSK使用長、ICK/KEK導出、MKA cipher suite、SAK長、Kernel/driver、TLS/PKI設定、RADIUS保護、タグ長制約。基本実験では改修しない。暗号設定と認可/転送制御を分離し、後から差し替え可能にする。2.11のリリース履歴にはGCM-AES-256追加があるが、EAP由来256 bit CAKの保証ではない。

## 7. 残りの確認

2.11固定版のAuthenticator側およびwpas_kay.c取得に失敗したため完全call graph未完成。FreeRADIUS版固定、設定解析、ビルド、実機試験も未実施。次は実験用ソース取得後に rg で actor生成の全呼出箇所、CONFIG_MACSEC、ドライバ登録、CAK長、CP状態機械を確認する。これを根拠に追加実装要否を決める。
