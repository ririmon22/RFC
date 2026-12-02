# wpa_supplicant：有線EAP-TLS/MKA
## 1. 責務・規格
IEEE802.1X peer、RFC3748/5216/9190のEAP peer、MKA/KaY/CP。TLS backendはOpenSSL候補。Kernel MACsecへdriver経由で設定。RADIUS clientではない。DevIDは証明書プロファイルと鍵保護を別評価。
## 2. 内部構造
```text
EAPOL RX -> EAPOL state machine -> EAP peer/TLS -> MSK
 EAP success callback -> KaY -> CAK/CKN -> ICK/KEK -> MKA
 -> CP/SecY callbacks -> macsec_linux -> Netlink -> Kernel
```
|ソース|調査箇所|
|---|---|
|wpa_supplicant/config.c, config_file.c|設定の範囲・初期化・解析|
|src/eapol_supp/eapol_supp_sm.c|EAPOL状態・eapol_sm_get_key|
|src/eap_peer/eap_tls.c|TLS method・鍵取得|
|wpa_supplicant/wpas_glue.c|wpa_supplicant_eapol_cb|
|wpa_supplicant/wpas_kay.c|ieee802_1x_notify_create_actor、MSK取得|
|src/pae/ieee802_1x_key.c|CAK/CKN/ICK/KEK KDF|
|src/pae/ieee802_1x_kay.c, ieee802_1x_cp.c|MKA/CP|
|src/drivers/driver_macsec_linux.c|SecY制御|
2.11公開ソースではEAP成功callbackからactor生成の呼出が確認されている。ここに示す全経路は版混在の調査地図。固定版でcall graphを検証する。
## 3. 導入と設定
Ubuntu: apt install wpasupplicant。AlmaLinux: rpm -q wpa_supplicant、dnf info wpa_supplicant。wpa_supplicant -v/-hで版とdriverを確認。必要時CONFIG_MACSEC、CONFIG_DRIVER_MACSEC_LINUX、CONFIG_EAP_TLS、OpenSSL backendを確認しビルド。パッケージ名・有効機能は配布版依存。
|項目|実験値|意味・制約|
|---|---|---|
|ctrl_interface|/run/radius-lab/peer|制御socket、権限を限定|
|ap_scan|0|有線向け|
|eapol_version|3|採用版で許容値確認|
|key_mgmt|IEEE8021X|有線EAP|
|eap|TLS|他methodへの意図しない変更を避ける|
|eapol_flags|0|動的WEP鍵を要求しない|
|identity|peer-a|外部ID。証明書の認証済みIDとは区別|
|ca_cert|ca.pem|信頼anchor|
|client_cert/private_key|peer-a.pem/key|個別資格情報|
|domain_match|radius.lab.test|SAN名の照合|
|macsec_policy|1|MACsec選択。単体でfail closed保証なし|
|macsec_integ_only|0|暗号化を要求する候補|
|macsec_replay_protect|1|リプレイ保護要求|
|macsec_replay_window|0|厳格な順序候補|
|mka_priority|255|例。小さい値が優先される選出要素|
|mka_cak/mka_ckn|未設定|EAP由来鍵を使うため|
上記は実験値であって全ての既定値ではない。2.10系設定例を参照、採用版で解析可能性・範囲・既定値を照合。
```ini
ctrl_interface=/run/radius-lab/peer
ap_scan=0
eapol_version=3
network={
 key_mgmt=IEEE8021X
 eap=TLS
 eapol_flags=0
 identity="peer-a"
 ca_cert="/etc/radius-lab/ca.pem"
 client_cert="/etc/radius-lab/peer-a.pem"
 private_key="/etc/radius-lab/peer-a.key"
 domain_match="radius.lab.test"
 macsec_policy=1
 macsec_integ_only=0
 macsec_replay_protect=1
}
```
設定候補。証明書・パス・版確認後、隔離namespaceで wpa_supplicant -i veth-s -D macsec_linux -c peer.conf -d。wpa_cli -p /run/radius-lab/peer -i veth-s status を試す。-K（鍵表示）禁止。既存NetworkManagerによる同一IF管理を避ける。
## 4. 試験と異常系
EAP-Success、actor生成、MKPDU、Tx/Rx SA、暗号化フレームを突合。誤CA、誤サーバ名、期限切れ、秘密鍵不一致、SA未成立、リンク再接続で通信不可を確認。EAP成功だけでMKA成功とみなさない。TLS debugや鍵ログを共有しない。
## 5. 拡張
EAP由来CAK長をwpas_kay.cで確認、将来の256 bitはKDF/ICK/KEK/SAK suiteと両端の互換性を照合。単純な定数変更禁止。P-521とTLS suiteはbackend・設定対応を確認。
## 6. 出典
- https://w1.fi/wpa_supplicant/
- https://chromium.googlesource.com/chromiumos/third_party/hostap/+/refs/heads/stabilize-starline-16182.B-wpa_supplicant-2.10.0/wpa_supplicant/wpa_supplicant.conf
- https://chromium.googlesource.com/chromiumos/third_party/hostap/+/refs/tags/hostap_2_11/wpa_supplicant/wpas_glue.c
- https://sources.debian.org/src/wpa/2%3A2.9.0-21%2Bdeb11u2/wpa_supplicant/wpas_kay.c
- https://www.rfc-editor.org/rfc/rfc9190.html
実機未検証、全設定値の網羅ではない。