# FreeRADIUS：EAP-TLSとMSK配送
## 1. 責務
RFC2865のAAA、RFC3579のEAP搬送、RFC5216/9190のEAP-TLS server。NASはhostapd。MSKの鍵素材をNASに渡すがCAK/SAKは生成しない。EMSKは渡さない。
## 2. データ経路
```text
Access-Request(EAP-Message) -> client/secret検証 -> authorize/eap
 -> EAP-TLS handshake -> client cert検証 -> authenticate/eap
 -> Access-Challenge または Access-Accept/Reject
 -> MS-MPPE-Recv-Key / Send-Key (MSK)
```
MSKは64 octets、従来MPPE属性は前半32/後半32に分割。RADIUS共有秘密はEAP-TLSの鍵と別。従来UDPは隔離管理リンクで使用し全体の128bit強度を保証しない。
## 3. 導入
Ubuntu22.04標準版を実機で確認、仮想Ubuntu24.04とは版が異なる可能性。apt install freeradius freeradius-utils openssl。freeradius -v、dpkg-query -W freeradius、freeradius -XCで構文検証。配布版の既存設定をバックアップし、隔離環境の専用設定を使う。3系は通常 /etc/freeradius/3.0/、4系の設定例を混ぜない。
|ファイル|用途|
|---|---|
|clients.conf|NAS登録|
|mods-available/eap / mods-enabled/eap|EAP module|
|sites-enabled/default|authorize/authenticate/post-auth|
|certs/|試験証明書|
|mods-config/files/authorize|端末固有ポリシーは拡張|
```text
client lab_nas {
 ipaddr = 192.168.100.1
 secret = REPLACE_WITH_RANDOM_SECRET
}
```
EAPモジュール既存 tls-config 節に以下の相当値を設定候補とする（全ファイル置換例ではない）。
```text
default_eap_type = tls
tls-config tls-common {
 private_key_file = /etc/radius-lab/server.key
 certificate_file = /etc/radius-lab/server.pem
 ca_file = /etc/radius-lab/ca.pem
 tls_min_version = "1.2"
}
tls {
 tls = tls-common
}
```
|項目|注意|
|---|---|
|CA|ラボ専用信頼anchor、任意の公開CAを受入れない|
|秘密鍵|サービスユーザーのみ読み取り、適切な所有権|
|TLS版|1.2以上、1.3/RFC9190は実装確認|
|証明書|serverAuth/clientAuth、SAN名、期限、チェーン|
|認証ID|外部EAP Identityと証明書内IDを区別|
|セッション再開|最初の試験では無効化候補、設定名は版で確認|
|Message-Authenticator|EAPパケットの整合性確認、更新済み版を使う|
既定値・範囲は採用版の同梱コメントを参照。上記は構文/動作未確認の抜粋。
## 4. 操作と検証
専用namespaceで freeradius -X（デバッグ出力に資格情報が含まれ得るので保存前に除去）。既存daemonとUDPポート競合させない。eapol_testでEAP-TLSを先行確認、NAS経由の統合でAccess-AcceptとMPPE属性を確認。radclientは単体RADIUS試験でありEAP-TLS完走の代替ではない。誤CA・期限切れ・誤秘密・NAS未登録・停止/復旧を試験。
## 5. ソース探索
3系 src/modules/rlm_eap/libeap/eap_tls.c、mppe_keys.c、eaptls_gen_mppe_keys、SSL_export_keying_material。別系統 src/lib/eap/tls.c、eap_crypto_mppe_keys。TLS1.2 PRFとTLS1.3 exporterを区別。固定タグで関数と属性設定を照合。
## 6. 拡張
RFC5176 CoA、RFC9765 RADIUS/1.1、SQL/PacketFence、独立CA。radsecproxyのみで全区間のMD5を排除できない。
## 7. 根拠
- https://www-fr.freeradius.org/documentation/freeradius-server/3.2.8/tutorials/eap-tls.html
- https://github.com/FreeRADIUS/freeradius-server
- https://doc.freeradius.org/
- https://www.rfc-editor.org/rfc/rfc2548.html
- https://www.rfc-editor.org/rfc/rfc3579.html
- https://www.rfc-editor.org/rfc/rfc9190.html
実機未検証。