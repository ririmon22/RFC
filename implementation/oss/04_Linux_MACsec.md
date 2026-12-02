# Linux MACsec：SecYとデータパス
## 1. 責務・規格
IEEE802.1AEのフレーム保護。MKAやEAPを実行しない。ユーザー空間のKaYがNetlinkでSecY/SC/SAを設定する。
|用語|意味|
|---|---|
|SecY|MACsec送受信処理の実体|
|SC|一方向Secure Channel、SCIで識別|
|SA|SC内の鍵・PN・ANの状態|
|SAK|一般通信保護鍵|
|SCI|System IdentifierとPort Identifier|
|AN|2bitのSA番号|
|PN|パケット番号、nonceの構成要素|
|ICV|完全性検証値|
## 2. データ経路
送信: 平文→MACsec IF→TxSA→SecTAG/暗号化/ICV→物理IF。受信: 物理IF→SCI/ANからRxSA選択→検証・復号→MACsec IF。物理IFへ直接送る経路は自動保護されない。物理IFとMACsec IFの両方を同じデータBridgeに入れない。
## 3. 設定・観測
|項目|値の候補|意味|
|---|---|---|
|cipher|gcm-aes-128|基本。256/XPNは版対応確認|
|encrypt|on/off|暗号化の有無|
|protect|on/off|送信フレーム保護|
|validate|strict/check/disabled|受信検証。基本はstrictを確認|
|replay|on/off|リプレイ保護|
|window|非負整数|受信PN許容。基本0候補|
|send_sci|on/off|SCI明示|
|port|1等|SCIのPort部分|
|icvlen|16候補|ICV長。採用cipherの制約に従う|
|encodingsa|0..3|送信SA選択|
|offload|off/phy/mac|初期はoffで観測容易化|
既定値・許容範囲は実機manとKernelで確認。MKAが管理中は手動設定で競合させない。
```bash
modinfo macsec
ip link show type macsec
ip -details link show type macsec
ip macsec show
ip -s macsec show
```
手動IF作成はMKAと分離した単体試験のみ：ip link add link veth-s name ms-test type macsec encrypt on protect on validate strict。SAなしでは保護通信は成立しない。静的鍵を再使用しPNをリセットしない。終了後 ip link del ms-test。鍵値を含む表示は保存前に除去。
## 4. ソース
drivers/net/macsec.c: macsec_start_xmit、macsec_handle_frame、macsec_add_txsa等。include/uapi/linux/if_macsec.h: Generic NetlinkのADD/UPD/DEL_TXSA/RXSA等。RTNLでlink設定、Generic NetlinkでSA管理。driver_macsec_linux.cがユーザー空間側の入口。関数名・呼出は採用Kernelで確認。
## 5. 合格基準
物理IFで0x88e5かつ暗号化フラグ、論理IFで元フレーム、Tx/Rx SA active、PN/統計増加。平文注入、誤鍵、リプレイ、SAなし、リンク切断、daemon停止時の残留SAを検証。ICV失敗をカウンタで確認。ハードウェアoffload時は外部TAP等で観測。
## 6. 256 bit拡張
Kernel AES256対応のみで鍵管理全体の強度を保証しない。KaYのCAK/KEK/SAKとsuite、PN枯渇/XPNを確認。GCMタグ制約は残る。
## 7. 出典
- https://man7.org/linux/man-pages/man8/ip-macsec.8.html
- https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/net/macsec.c
- https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/if_macsec.h
- https://standards.ieee.org/ieee/802.1AE/7154/
実機未検証。