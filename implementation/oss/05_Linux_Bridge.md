# Linux Bridge：基本L2転送候補A
## 1. 責務
Linux Kernel内のL2転送、FDB学習、VLAN filtering、STPなど（IEEE802.1Q関連）。802.1XやMKAはhostapd、暗号処理はMACsec。Bridge自体に認証成功を保証する機構を仮定しない。
## 2. 接続
```text
NIC A <-> MACsec A <-> br-lab <-> MACsec B <-> NIC B
             hostapd/KaYが両SAを管理
管理NIC <-> FreeRADIUS（br-labへ入れない）
```
|項目|値候補|意味|
|---|---|---|
|stp_state|0/1|ループ防止。単純2ポートは0候補|
|vlan_filtering|0/1|VLANフィルタ。単純ラボは0候補|
|learning|on/off|FDB学習|
|flood|on/off|未知unicast転送|
|group_fwd_mask|版依存|予約グループMACの転送制御|
|ageing_time|版依存|FDB寿命|
EAPOLは物理リンクで終端し、Bridge経由で透過させる前提にしない。全設定のデフォルトと範囲は実機の ip link help bridge と公式文書を参照。
## 3. 操作
MACsec論理IF生成後、専用namespace内で実施。名前は実際のIFに合わせる。
```bash
ip link add br-lab type bridge stp_state 0 vlan_filtering 0
ip link set macsec-a master br-lab
ip link set macsec-b master br-lab
ip link set br-lab up
bridge link show
bridge fdb show br br-lab
bridge vlan show
ip -details link show master br-lab
```
既存MKAがIFのUP/DOWNを管理していればその管理を尊重。再生成時にBridge登録が失われる場合は標準設定/イベント連携を検討。終了時にラボのBridgeだけ削除。
## 4. ソース
net/bridge/br_input.c:受信、br_forward.c:転送、br_fdb.c:FDB、br_vlan.c:VLAN、br_netlink.c:設定。Kernelの固定版を参照。
## 5. 試験
A/B MACsec成立時にping/FDB学習、片側SAなしで通信不可。物理IF直接平文、管理IFからデータ側への迂回、リンク再接続、daemon異常停止を確認。独自端末ポリシーは拡張だが基本遮断が不足したらnftables等の最小対策は基本必須として追加。
## 6. 拡張
VLAN、nftables bridge family、動的接続ポリシー。256 bit化でL2転送自体の変更は原則不要、MTU/性能は再評価。
## 7. 出典
- https://docs.kernel.org/networking/bridge.html
- https://man7.org/linux/man-pages/man8/bridge.8.html
- https://man7.org/linux/man-pages/man8/ip-link.8.html
- https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/bridge
実機未検証。