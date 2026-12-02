# Open vSwitch：基本L2転送候補B
## 1. 責務
OVSはソフトウェアSwitch。Linux Bridgeの代替として基本に残す。OpenFlowの高度な認可制御は拡張。OVS単体をEAP/MKA実装とみなさない。
## 2. 構造
ovs-vsctl -> OVSDB (ovsdb-server) -> ovs-vswitchd -> datapath。ovs-ofctlでOpenFlow状態を操作/観測。Linux MACsec論理IFをsystem portとして接続する案を検証する。OVS独自IPsec tunnel機能とは別。
## 3. 導入・操作
Ubuntu: apt install openvswitch-switch。ovs-vsctl --version、ovs-vsctl show。OVS daemonとdatapathのnamespace配置は先に検証する。既存ホストOVSに影響しない隔離環境で実施。
```bash
ovs-vsctl add-br br-lab
ovs-vsctl add-port br-lab macsec-a
ovs-vsctl add-port br-lab macsec-b
ovs-vsctl list-ports br-lab
ovs-vsctl list Interface
ovs-ofctl show br-lab
ovs-ofctl dump-flows br-lab
```
|項目|基本候補|意味|
|---|---|---|
|datapath_type|system|Kernel datapath候補|
|Interface type|system/空欄|既存Linux IF|
|tag/trunks|未設定|VLANは必要時|
|fail_mode|standalone候補（controllerなし）|基本L2転送。実際のflowを確認|
|controller|未設定|独自認可は拡張|
|mtu_request|未設定|MACsec overhead考慮して必要時設定|
fail_mode=secureはcontroller利用時のフォールバック防止候補であり、単体で全通信dropを保証しない。拡張ではdefault drop、残留flow寿命、controller停止時動作を別途設計。基本でも未認証/SAなしは通信不可が必要。物理NICをOVSへ直接接続しない。
## 4. ソース
vswitchd/bridge.c、ofproto/、lib/dpif*.c、datapath/（Kernel同梱datapathとの版差注意）。OVSDB schemaはvswitchd/vswitch.ovsschema。採用タグで調査。
## 5. 比較試験
Bridgeと同じ証明書・暗号suite・試験条件で、疎通、平文迂回、SAなし、再接続、CPU/throughput、ログ・設定作業量を比較。MACsec IF再生成時のport再登録、OVSがMACsec IFを正常に扱えるか、MTUを確認。終了時 ovs-vsctl del-br br-lab（専用Bridgeのみ）。
## 6. 拡張
OpenFlow/OVSDBによる動的認可、CoA/Attestationとの連携。256 bit化は原則データIF側で対応、OVSの性能は再試験。
## 7. 根拠
- https://docs.openvswitch.org/
- https://docs.openvswitch.org/en/stable/faq/configuration/
- https://github.com/openvswitch/ovs
- https://www.openvswitch.org/support/dist-docs/ovs-vsctl.8.html
- https://www.openvswitch.org/support/dist-docs/ovs-vswitchd.conf.db.5.html
実機未検証、MACsec IF連携は採用条件。