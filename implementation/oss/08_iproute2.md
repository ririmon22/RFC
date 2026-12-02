# iproute2：ラボネットワーク設定
## 1. 責務
Linux Netlinkのユーザー空間ツール。ip link/address/route/netns/macsec、bridge等を提供。MKAを実行しない。Kernelの操作を行う。
## 2. 最小仮想構成
専用Linuxホストで名前衝突がないことを確認。以下はroot権限で実行する候補。既存namespace/IFは削除しない。
```bash
ip netns add rl-peer
ip netns add rl-nas
ip netns add rl-radius
ip link add rl-p type veth peer name rl-a
ip link add rl-m type veth peer name rl-r
ip link set rl-p netns rl-peer
ip link set rl-a netns rl-nas
ip link set rl-m netns rl-nas
ip link set rl-r netns rl-radius
for ns in rl-peer rl-nas rl-radius; do ip -n "$ns" link set lo up; done
ip -n rl-peer link set rl-p up
ip -n rl-nas link set rl-a up
ip -n rl-nas link set rl-m up
ip -n rl-radius link set rl-r up
ip -n rl-nas addr add 192.168.100.1/24 dev rl-m
ip -n rl-radius addr add 192.168.100.2/24 dev rl-r
ip netns exec rl-nas ping -c 3 192.168.100.2
```
アクセス側物理vethには一般通信用IPを置かない。IPv6 link-local等の意図しない平文も観測し、必要に応じて専用IF設定で制御する。Namespaceはネットワーク分離であり、ファイルシステム/プロセス/Kernelの独立を保証しない。
## 3. 操作・設定一覧
|操作|意味|
|---|---|
|ip netns list/exec|namespace一覧/実行|
|ip -n NS link show|IF状態|
|ip -n NS address show|IP|
|ip -n NS route show|経路|
|ip -n NS -details link show type macsec|MACsec IF|
|ip netns exec NS ip macsec show|SA状態、鍵値除去|
|ip -n NS -s link show|IF統計|
|ip netns exec NS bridge fdb show|L2学習|
|ip link set IF master BR|Bridge登録|
|ip link set IF nomaster|Bridge解除|
|ip link set IF mtu N|MTU。実機制約を確認|
MKA生成後にMACsec IF名を確認し、peer側10.10.10.1/24、NAS側10.10.10.2/24を論理IFに割り当てる。物理IFはIPなし。標準OSS管理中は手動SA作成やUP/DOWNの競合を避ける。
## 4. ソース
ip/iplink.c、ip/iplink_macsec.c、ip/ipmacsec.c、ip/ipnetns.c、bridge/。固定版で確認。
## 5. 終了と試験
専用daemonを正常停止し、ip netns pids NSで残存process確認。作成した3 namespaceだけ ip netns del で削除。システム全体のnetwork serviceを停止しない。管理経路疎通、IF所属、経路、物理IFの平文迂回、MTU、SA状態を記録。
## 6. 拡張
2端末・2Switch、VLAN、OVS、物理NICへ移行。256 bit suite表示はiproute2/Kernel版に依存。
## 7. 出典
- https://man7.org/linux/man-pages/man8/ip-netns.8.html
- https://man7.org/linux/man-pages/man8/ip-link.8.html
- https://man7.org/linux/man-pages/man8/ip-macsec.8.html
- https://git.kernel.org/pub/scm/network/iproute2/iproute2.git/
手順未実行。