# RADIUS Lab OSS教材：構成と規格対応
## 目的と前提
標準OSSを無改造で利用し、有線EAP-TLSからMKA、MACsecまでを検証する。基本はAES-128。接続ポリシー、256 bit級、独立CA、TPM/SPDM、CoA、RADIUS/1.1は拡張。認証失敗時・SA未成立時の遮断は基本に残す。Windows対象外。実機未検証の設計教材であり、規格適合証明ではない。
## 構成
```mermaid
flowchart LR
 subgraph A["Supplicant A / AlmaLinux"]
 P["wpa_supplicant / OpenSSL"] --> K["Kernel MACsec"]
 end
 subgraph S["Switch / Ubuntu 24.04"]
 H["hostapd / KaY"] --> M["Kernel MACsec A/B"]
 M --> B["Linux Bridge または OVS"]
 end
 subgraph R["RADIUS / Ubuntu 22.04"]
 F["FreeRADIUS / OpenSSL"]
 end
 P <-->|EAPOL / MKA| H
 K <-->|MACsec| M
 H <-->|RADIUS 独立管理経路| F
 M <-->|MACsec| Q["Supplicant B：Aと同構成"]
```
|規格|Supplicant|Switch|RADIUS|
|---|---|---|---|
|802.1X|wpa_supplicant|hostapd|外部EAP server|
|802.1AE|Linux MACsec|Linux MACsec|対象外|
|802.1AR|試験X.509で模擬|対象外|試験CA・証明書検証|
|802.1Q|端末VLANは必要時|Bridge/OVS|対象外|
|RFC3748/5216/9190|EAP peer|EAP中継|EAP server|
|RFC2865/3579/3580|対象外|NAS|AAA|
|RFC5246/8446/5280|OpenSSL|依存のみ|OpenSSL|
|RFC2548|対象外|MPPE属性復元|MSK配送|
規格本文の版・条項番号は採用版確定後に照合。802.1AR適合、TLS1.3対応を推定しない。
## 鍵と境界
EAP peer/serverがMSK 64 octetsを導出。RADIUSが同一セッションの鍵素材をNASに配送。peer/NASがCAK/CKNを導出し、KaYがICK/KEKを導出、選出されたKey ServerがSAKを生成・配送。KernelはSAの設定と暗号処理のみ。EMSKをNASに渡さない。AとBのMSKは独立。市販非MACsec Switchでの端末間MACsecは別方式であり、EAP連動の代替合格にはしない。
## 教材一覧
|資料|目的|
|---|---|
|[01](01_wpa_supplicant.md)|端末認証・MKA|
|[02](02_hostapd.md)|NAS・MKA|
|[03](03_FreeRADIUS.md)|EAP server・鍵配送|
|[04](04_Linux_MACsec.md)|SecY・SA|
|[05](05_Linux_Bridge.md)|L2転送|
|[06](06_Open_vSwitch.md)|比較L2転送|
|[07](07_OpenSSL.md)|試験PKI・TLS|
|[08](08_iproute2.md)|ネットワーク設定|
|[09](09_検証ツール.md)|観測・合格基準|
## 共通の進め方
1. Ubuntu24.04の標準パッケージを起点に版を記録。AlmaLinux実機の版確認。ビルド機能が足りない場合のみ保守される固定版からビルド。
2. 3 namespace、2 vethで1リンクを確認。EAP-TLS単体、MSK配送、EAP由来MKA、SA、暗号通信の順に証跡を取得。
3. 端末B追加。MACsec論理IFだけをBridge/OVSへ接続。物理IFと管理IFはデータBridgeへ入れない。
4. 未認証、SAなし、平文直接送信、誤証明書、再接続、daemon停止で試験。必要なら最小限の制御を追加。自作なしは結果で判断する。
## 拡張の境界
端末別ポリシーは拡張、基本のfail closedは必須。OVS自体は基本の代替候補。256 bit移行は証明書/TLS、CAK/ICK/KEK/SAK、cipher suite、RADIUS保護を再評価。タグ長はAES256でも増えない。暗号実装の自作はしない。
## 根拠
- https://1.ieee802.org/security/802.1x/
- https://1.ieee802.org/security/802-1ar/
- https://standards.ieee.org/ieee/802.1AE/7154/
- https://www.rfc-editor.org/rfc/rfc9190.html
- https://www.rfc-editor.org/rfc/rfc3579.html
- https://www.rfc-editor.org/rfc/rfc2548.html
- https://www.rfc-editor.org/rfc/rfc5280.html
関連：[環境構成](../RADIUS実験環境構成案.md)、[基本暗号とMKA](../RADIUS実験_基本暗号プロファイルとMKA起動調査.md)。