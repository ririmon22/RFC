# FIPS 203 — ML-KEM

原典：https://csrc.nist.gov/pubs/fips/203/final 。鍵カプセル化の標準であり署名方式ではない。KeyGenでencapsulation/decapsulation keyを作り、Encapsでciphertextと共有秘密を生成し、Decapsで共有秘密を回復する。

|方式|カテゴリ|公開鍵 bytes|秘密鍵 bytes|ciphertext bytes|
|---|---:|---:|---:|---:|
|ML-KEM-512|1|800|1632|768|
|ML-KEM-768|3|1184|2400|1088|
|ML-KEM-1024|5|1568|3168|1568|

共有秘密は32 bytes。カテゴリ5は量子計算機に対する256 bitを直接意味しない。P-521 ECDHEとのハイブリッドは採用するプロトコルの定義済みgroup・combinerを利用し、独自連結しない。TLS/EAP/SPDMの対応規格と実装は別調査。試験：既知解、異常ciphertext、乱数品質、相互運用、断片化・メモリ使用量。
