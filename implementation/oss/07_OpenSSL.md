# OpenSSL：試験PKIとTLS
## 1. 責務
X.509証明書 (RFC5280)、TLS1.2/1.3 (RFC5246/8446)、暗号library。wpa_supplicant/FreeRADIUSから利用される候補。IEEE802.1AR DevIDの製造時プロビジョニング・秘密鍵保護・証明書profileへの完全準拠をOpenSSLだけでは保証しない。
## 2. 証明書設計
|対象|基本候補|
|---|---|
|CA|P-256、SHA256、CA:TRUE、keyCertSign/cRLSign|
|Server|P-256、CA:FALSE、digitalSignature、serverAuth、SAN DNS:radius.lab.test|
|Peer A/B|個別P-256鍵、CA:FALSE、digitalSignature、clientAuth、個別ID|
|有効期間|短期ラボ専用、時計同期|
|信頼anchor|ラボCAのみ|
## 3. 発行例
隔離ラボの専用ディレクトリ内、umask 077。独立CAは拡張のため当面試験CAをRADIUS機に置くが、本番では別管理。秘密鍵はGitに入れない。
```bash
umask 077
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out ca.key
openssl req -new -x509 -key ca.key -sha256 -days 30 -subj '/CN=Lab CA' -addext 'basicConstraints=critical,CA:TRUE,pathlen:0' -addext 'keyUsage=critical,keyCertSign,cRLSign' -out ca.pem
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out server.key
openssl req -new -key server.key -subj '/CN=radius.lab.test' -out server.csr
cat > server.ext <<'EOF'
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature
extendedKeyUsage=serverAuth
subjectAltName=DNS:radius.lab.test
EOF
openssl x509 -req -in server.csr -CA ca.pem -CAkey ca.key -CAcreateserial -days 14 -sha256 -extfile server.ext -out server.pem
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out peer-a.key
openssl req -new -key peer-a.key -subj '/CN=peer-a' -out peer-a.csr
cat > peer.ext <<'EOF'
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature
extendedKeyUsage=clientAuth
subjectAltName=URI:urn:radius-lab:peer-a
EOF
openssl x509 -req -in peer-a.csr -CA ca.pem -CAkey ca.key -CAserial ca.srl -days 14 -sha256 -extfile peer.ext -out peer-a.pem
openssl verify -CAfile ca.pem -purpose sslserver -verify_hostname radius.lab.test server.pem
openssl verify -CAfile ca.pem -purpose sslclient peer-a.pem
openssl x509 -in server.pem -noout -text
```
例は未実行。Bは別鍵と別IDで発行。CA秘密鍵とpeer秘密鍵をRADIUS実行ユーザーに不要に配布しない。実運用の失効管理は openssl ca や専用CAを検討。
## 4. TLS設定
|項目|候補|確認|
|---|---|---|
|TLS最小版|1.2|上位OSS設定|
|Groups|P-256|実際のECDHE group|
|SignatureAlgorithms|ECDSA SHA256|証明書署名とhandshake署名を区別|
|Cipher|ECDHE-ECDSA-AES128-GCM-SHA256 (TLS1.2)|上位OSSが許容|
|Ciphersuites|TLS_AES_128_GCM_SHA256 (TLS1.3)|RFC9190対応時|
openssl version -a、openssl list -providers、openssl ciphers -v で確認。library対応とEAP実装対応は別。TLS1.3のsuiteは署名/groupを指定しない。
## 5. ソースと試験
OpenSSL ssl/、crypto/ec/、crypto/x509/。証明書検証成功、誤CA/名前/期限/EKUで失敗することをEAP経由でも確認。openssl verify成功はEAP成功の証明ではない。
## 6. 拡張
P-521/SHA512、AES256、独立CA/EST、失効、TPM保護。CAK/SAKやRADIUSの強度は別。GCMタグ長は変わらない。
## 7. 根拠
- https://docs.openssl.org/3.0/man1/openssl-genpkey/
- https://docs.openssl.org/3.0/man1/openssl-req/
- https://docs.openssl.org/3.0/man1/openssl-x509/
- https://docs.openssl.org/3.0/man1/openssl-verify/
- https://docs.openssl.org/3.0/man3/SSL_CONF_cmd/
- https://www.rfc-editor.org/rfc/rfc5280.html
実機未検証。