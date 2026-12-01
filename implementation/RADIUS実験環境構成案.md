# RADIUS実験環境構成案

作成日：2026-12-01。予算上限30,000円（税込・追加購入全体）。設計候補であり実機検証済みではない。

## 1. 目的・範囲

IEEE 802.1X/EAP-TLSによる端末認証、RADIUSによる認証・認可、MKAによる鍵確立、IEEE 802.1AE MACsecによる通信保護を比較検証する。市販Switchでは端末終端を代替案とし、ソフトウェア/仮想Switchでは原則Switch終端とする。AES-256を目標とするが、全暗号処理の256 bit強度を保証しない。

独立CA局、Verifier、TPM、SPDM、CoA、RADIUS/1.1、複数Switch間認証は拡張。試験用CAは当面RADIUS側でOpenSSL等により発行する（本番PKIではない）。Windowsは対象外。

## 2. 保有機材と割当

|ID|OS|内蔵LAN|役割|
|---|---|---:|---|
|PC01|Ubuntu 24.04|1|Linux Switch / 仮想環境ホスト|
|PC02|Ubuntu 22.04|1|FreeRADIUS / 試験用証明書発行|
|PC03|AlmaLinux 8系|1|Supplicant A|
|PC04|AlmaLinux 8系|1|Supplicant B|

AlmaLinuxの申告版8.1は実機確認が必要。各PCのUSB3ポート、Kernel、NIC、iproute2、wpa_supplicantの機能を事前確認する。

## 3. 構成一覧

|ID|構成|使用PC数|MACsec終端|追加NIC|目的|
|---|---|---:|---|---:|---|
|ENV-01A|市販Switch|3|なし|0|実機802.1X/RADIUS|
|ENV-01B|市販Switch|3|A/B端末|0|MACsec非対応Switchの代替|
|ENV-02A|Linux Bridge|4|Linux Switch|2|認証・保護・転送の統合|
|ENV-02B|Open vSwitch|4|Linux Switch|2|OpenFlowによる認可制御比較|
|ENV-03A|Namespace + Linux Bridge|1|仮想Switch|0|基本機能の先行検証|
|ENV-03B|Namespace + OVS|1|仮想Switch|0|制御方式比較|
|ENV-03C|KVM/QEMU|1|仮想Switch|0|異なるOS/Kernelの検証|
|EXT-01|仮想Switch 2台|1|Switch間|0|端末側平文・Switch間MACsec|

## 4. 構成1：市販Switch

```mermaid
flowchart TD
 R["PC02 Ubuntu 22.04 / FreeRADIUS"] ---|"管理・RADIUS"| S["市販802.1X Switch"]
 A["PC03 AlmaLinux / Supplicant A"] ---|"802.1X / Ethernet"| S
 S ---|"802.1X / Ethernet"| B["PC04 AlmaLinux / Supplicant B"]
 A -. "ENV-01B: 端末間MACsec論理リンク" .- B
```

|ポート|接続先|設定|
|---|---|---|
|1|PC03|802.1X authenticator、認証前データ拒否|
|2|PC04|同上|
|3|PC02|RADIUSへの到達性確保、端末用認証対象外|
|4以降|未使用/ミラー|原則無効。必要時のみ使用|

RADIUS用ポートと端末用VLANの分離、管理経路の到達性を確認する。PC01は使用不要。端末A/Bは同じ許可VLANに収容する。

### 4.1 MACsec非対応時の代替

市販SwitchはMACsec暗号文を復号せず転送する。A/BでLinux MACsecを設定。物理NIC上で802.1Xを実行し、一般通信のIPはMACsec論理IFに置く。平文データの迂回を防止する。

|方式|実現性|条件|
|---|---|---|
|静的SAK|条件付き|EtherType 0x88E5の転送、MTU、両端のSA/SCI/PN設定|
|事前共有CAK + MKA|条件付き|EAPOL-MKAの端末間透過、802.1X終端との共存|
|EAP由来端末間CAK|追加設計|個別EAPセッションのMSKは異なる。別途共有鍵確立が必要|

通常のBridgeは予約グループMAC宛EAPOLを転送しない場合がある。透過機能があってもAuthenticator機能との同時利用は未確認。静的SAKは鍵合意検証の代替ではない。再起動で同じSAK/nonceを再使用しない。失敗時は直接接続でMACsec/MKA単体を検証し、市販Switch統合は未達とする。

## 5. 構成2：物理Linux Switch

```mermaid
flowchart TD
 R["PC02 FreeRADIUS"] ---|"LAN3 / 独立管理経路"| S["PC01 Ubuntu 24.04 / Linux Switch"]
 A["PC03 Supplicant A"] ===|"LAN1 / MACsec A"| S
 S ===|"LAN2 / MACsec B"| B["PC04 Supplicant B"]
```

|PC01 IF|機材|接続先|
|---|---|---|
|LAN1|内蔵LAN|PC03|
|LAN2|USB-LAN 1|PC04|
|LAN3|USB-LAN 2|PC02|

直接接続で市販Switch不要。管理経路はデータBridgeへ入れない。A/B用の物理IFもデータBridgeへ直結せず、MACsec論理IFを接続する。

```text
物理LAN1 <-> MACsec IF1 <-> 転送Bridge <-> MACsec IF2 <-> 物理LAN2
    EAPOL / MKA             平文転送                  EAPOL / MKA
             認証状態 + 認可 + SA状態 -> 転送許可
LAN3 <-> FreeRADIUS（独立）
```

|機能|ENV-02A|ENV-02B|
|---|---|---|
|Authenticator|hostapd wired候補|同左|
|L2転送|Linux Bridge|Open vSwitch|
|通信制御|nftables bridge family / ポート管理|OpenFlow flow table|
|設定管理|iproute2|OVSDB / ovs-vsctl|
|MACsec|Linux Kernel + iproute2|同左（論理IF接続要検証）|
|MKA|wpa_supplicant/hostapdの対応実装を調査|同左|
|統合制御|認証・SA状態からルールを制御する追加機構|同左|

OVS単体で802.1X AuthenticatorやMKAが提供されると仮定しない。標準hostapd wiredでEAP成功時のMSK受渡し、MKA起動、SA導入、ポート制御まで自動化できるかは未検証。静的SAK、事前共有CAKによるMKA、EAP認証を単体検証してから統合する。OVSはdefault dropを明示し、コントローラ停止時のfail-openを防ぐ。Linux Bridgeでも未認証データの迂回を防止する。

## 6. 構成3：完全仮想

```mermaid
flowchart TD
 subgraph H["PC01 Ubuntu 24.04"]
 R["ns-radius"] ---|"veth 管理"| S["ns-switch / Bridge または OVS"]
 A["ns-a"] ===|"veth + MACsec"| S
 S ===|"veth + MACsec"| B["ns-b"]
 end
```

4 namespace、3 vethペアを基本とする。OVS daemon/datapathとnamespaceの配置は実装時に検証する。KVM案は4 VMを基本とし、独立した仮想L2セグメントで接続する。ハイパーバイザのBridgeがEAPOLを遮断しないことを確認する。ホストの物理LAN不要。NamespaceはKernel共有のため独立した機器の信頼境界を再現しない。

拡張：A -- SW-A == MACsec == SW-B -- B。RADIUSへは各Switchの独立管理経路を設ける。端末接続ポートは認証のみ、Switch間ポートはMACsec必須。認証順序は規格が保証せず、一般通信許可は必要な認証・保護リンクの成立で判断する。

## 7. 購入機材候補

価格は2026-12-01調査時に閲覧できた公開掲載値。検索キャッシュを含むため現在の在庫・購入確定額ではない。税込、送料別。PoE不要。Switchは1台だけ購入する。

|候補|RJ45|価格|802.1X/EAP-TLSの根拠|判断|
|---|---:|---:|---|---|
|I-O DATA BSH-G08MB|8|21,780円（メーカー希望価格）|公式仕様に代理認証EAP-TLS明記|第一候補。予算内で認証方式の根拠が明確|
|TP-Link TL-SG2008P V2|8|15,800円（価格.com掲載）|802.1X/RADIUS、国内仕様はPAP/EAP-MD5記載|価格優先候補。EAP-TLS中継の確認必須|
|TP-Link SG2008 V4.20|8|19,778円（前回調査時の別型番SG2008掲載参考、今回未再確認）|国内仕様は802.1X、PAP/EAP-MD5|PoE不要候補。版と価格を再確認|
|NETGEAR GS308T|8|14,300円（前回参考定価、在庫未確認）|メーカー発表にRADIUS/802.1X|参考候補。販売状況・EAP-TLS確認|

いずれもMACsec終端対応の根拠なし。0x88E5透過、最大フレーム長、MKA透過と802.1X同時動作は未確認。I-O DATAはEAP-TLSの明記があるため従来のTP-Link第一候補から変更したが、FreeRADIUS相互運用を保証しない。

### 7.1 予算

|品目|数量|単価|金額|
|---|---:|---:|---:|
|BSH-G08MB|1|21,780|21,780|
|TP-Link UE306 JP USB3 Type-A GbE|2|1,292|2,584|
|Cat5e/Cat6 LANケーブル|5|400（概算）|2,000|
|合計|||26,364|
|残額（送料等）|||3,636|

TL-SG2008Pを選ぶ場合は合計20,384円、残額9,616円。USB-LANはメーカーがLinux用ドライバを提供しないため、Kernel標準ドライバとの対応確認が必要。送料込み30,000円を超える場合は購入しない。

### 7.2 出典

- [I-O DATA BSH-GMB 価格・概要](https://www.iodata.jp/product/lan/switch/bsh-gmb/) / [仕様（EAP-TLS）](https://www.iodata.jp/product/lan/switch/bsh-gmb/spec.htm)
- [TP-Link TL-SG2008P V2](https://www.tp-link.com/jp/business-networking/omada-switch-smart/tl-sg2008p/v2/) / [価格](https://kakaku.com/item/K0001687912/spec/)
- [TP-Link SG2008 V4.20](https://www.tp-link.com/jp/business-networking/omada-switch-smart/sg2008/v4.20/)
- [NETGEAR GS308T/GS310TP公式発表](https://www.netgear.com/jp/about/local-press-releases/2019/20190220_gs308t_310tp/)
- [UE306公式仕様](https://www.tp-link.com/jp/home-networking/computer-accessory/ue306/) / [価格](https://kakaku.com/item/K0001594736/)

### 7.3 購入前の必須確認

外部FreeRADIUSへの有線EAP-TLS中継、認証前遮断、VLAN、ポートミラー、ローカル管理、0x88E5透過、フレーム長（MACsecオーバーヘッド分）、MKA透過と認証の共存、ハードウェア版/ファームウェア、送料・返品条件。CoAやRFC9765は拡張条件であり基本構成の購入必須条件ではない。

## 8. OSS一覧

|OSS|役割|参照|
|---|---|---|
|FreeRADIUS|AAA|https://www.freeradius.org/|
|wpa_supplicant / hostapd|EAP / Authenticator / MKA候補|https://w1.fi/|
|Linux Bridge|L2転送|https://docs.kernel.org/networking/bridge.html|
|Open vSwitch|L2転送・OpenFlow/OVSDB|https://docs.openvswitch.org/|
|iproute2 / Linux MACsec|SA・暗号処理|https://www.man7.org/linux/man-pages/man8/ip-macsec.8.html|
|nftables|転送制御|https://wiki.nftables.org/|
|OpenSSL|試験用PKI|https://openssl-library.org/|
|tcpdump / Wireshark / iperf3|観測・性能測定|https://www.wireshark.org/|

OS同梱パッケージのバージョンとビルド設定を記録する。必要なら検証用ビルドを別管理。EAP-TLS 1.3、P-521、MACsec AES-256、MKA 256 bit CAKは実装対応を確認してから採用する。

## 9. 検証範囲と進行順

|項目|市販SW|Linux SW|仮想SW|
|---|---|---|---|
|EAP-TLS / RADIUS|製品確認|実装確認|実装確認|
|端末終端MACsec|透過条件付き|単体可能|単体可能|
|Switch終端MACsec|対象外|目標|目標|
|EAP由来MKA統合|対象外（端末間は別設計）|追加検証|追加検証|
|物理NIC/実機転送|可|可|不可|
|内部制御観測|製品依存|可|可|

順序：仮想Bridgeで通常通信と遮断 → EAP-TLS → 静的SAK → MKA単体 → 認証と保護リンク統合 → OVS比較 → 物理Linux Switch → 市販Switch。市販Switch購入前に必須項目を照会する。各ステップで認証結果、認可結果、SA状態、実際の疎通、拒否時のパケットを記録する。

## 10. 受入条件

- 未認証・認可拒否の端末は一般通信不可。
- MACsec必須ポートではSA未成立時の平文フォールバック禁止。
- 物理IFで0x88E5、MACsec論理IFで復号済みフレームを観測。
- 誤鍵・不正ICV・再送・リンク切断・RADIUS停止/復旧を試験。
- 認証成功だけを統合成功とみなさない。MKA未統合なら明示する。
- 256 bit暗号プロファイルは [規格横断資料](256bit暗号強度_規格横断プロファイル.md) に従い、未達と例外を区別。

## 11. 拡張

独立CA局、TPM/Verifier、SPDM、稼働中再測定、CoA、RADIUS/1.1、複数Switchを基本構成の合格後に追加する。実機価格・製品仕様・OSS統合は未検証であり、本書は購入・設計判断のための案とする。
