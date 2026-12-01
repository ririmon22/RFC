# RADIUS実験：OSS候補一覧（選定前）

作成日：2026-12-01。環境構成は [RADIUS実験環境構成案](RADIUS実験環境構成案.md) を参照。

## 目的

有線802.1X、EAP-TLS、RADIUS、MKA、MACsecの統合を検証する。最終目標は事前共有CAKではなく、EAP-TLSから得たMSKを基に同一リンクのSupplicantとAuthenticatorがCAK/CKNを確立し、MKAでSAKを配送する方式。異なる端末のMSKを直接共有しない。静的SAKと事前共有CAKは切り分け試験のみ。市販MACsec非対応Switchでの端末終端方式は別設計とし、統合目標の達成とはみなさない。

## 候補母集団（36項目、重複・自作案・プロトコルを含む）

|分類|候補|
|---|---|
|Supplicant|wpa_supplicant、NetworkManager、Xsupplicant|
|Authenticator|hostapd、改造版hostapd、自作Authenticator案|
|AAA/NAC|FreeRADIUS、PacketFence、radsecproxy|
|Switch|Linux Bridge、Open vSwitch、VPP|
|MKA/MACsec|Linux Kernel MACsec、iproute2、wpa_supplicant KaY、hostapd KaY、NetworkManager|
|ポリシー制御|nftables、iptables、ebtables、OpenFlow/ovs-ofctl、OS-Ken|
|暗号/証明書|OpenSSL、GnuTLS、wolfSSL|
|仮想化|Network Namespace/veth、KVM、QEMU、Containerlab、Mininet|
|試験|Wireshark、tcpdump、iperf3、radclient、eapol_test、Scapy|

## 詳細調査対象（14候補）

wpa_supplicant、hostapd、FreeRADIUS、Linux MACsec、Linux Bridge、Open vSwitch、改造版hostapd、iproute2、nftables、OpenSSL、NetworkManager、PacketFence、radsecproxy、VPP。

## 評価軸

OS/Kernel・ライセンス・保守・対応規格・EAP-TLS 1.3・P-521・SHA-512・AES-256 MACsec・256 bit CAK・EAP由来MKA・PSK MKA・RFC9765・CoA・連携API・設定・ログ・追加実装・仮想環境。役割外は対象外、根拠不足は未確認とする。

最重要判定：EAP成功後、MSKがNASに渡り、両端で整合するCAK/CKNが導出され、MKAでSAK確立、MACsec SA導入、認証/認可/SAの成立後に一般通信が許可されること。256 bit CAKとAES-256 SAKは別確認。独立CA/TPM/SPDMは拡張。

この文書は調査前の候補一覧であり、対応保証ではない。
