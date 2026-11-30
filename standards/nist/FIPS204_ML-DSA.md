# FIPS 204 — ML-DSA

原典：https://csrc.nist.gov/pubs/fips/204/final 。格子ベース署名。KeyGen、Sign、Verifyを規定し、鍵交換・通信暗号化は担当しない。

|方式|カテゴリ|公開鍵 bytes|秘密鍵 bytes|署名 bytes|
|---|---:|---:|---:|---:|
|ML-DSA-44|2|1312|2560|2420|
|ML-DSA-65|3|1952|4032|3309|
|ML-DSA-87|5|2592|4896|4627|

カテゴリ5は量子256 bitの直接保証ではない。Pure/HashML-DSAとcontextを混同しない。証明書OID、TLS署名scheme、SPDM交渉値、TPM鍵対応は各規格に依存。EAPの断片化、証明書チェーン、組込みメモリ、署名遅延を測定する。弱いCAと未対応機器への降格を別途管理。
