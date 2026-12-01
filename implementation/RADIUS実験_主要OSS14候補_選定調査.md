# RADIUS実験：主要14 OSS候補の選定調査

2026-12-01。公開文書・一部ソースの調査。実機試験、全候補の固定版ソース監査、ライセンス依存関係監査は未実施。[候補一覧](RADIUS実験_OSS候補一覧.md)と[環境構成](RADIUS実験環境構成案.md)の続編。

## 1. 必須経路

EAP-TLS peer/serverでMSKを得る。RADIUSが同一セッションの鍵素材をNASへ配送し、peer/NASでCAKとCKNを導出、MKAを起動、SAKを配送、SecYにSA導入。認証・認可・保護リンク成立のANDでデータ転送を許可する。PSK MKAは切り分けのみ。端末間の独立したMSKは共有CAKではない。

## 2. 14候補

|OSS|役割・設定/API|ライセンス概略|評価・制約|
|---|---|---|---|
|wpa_supplicant|EAP-TLS、wired/macsec_linux、wpas_kay.c、ctrl_iface|BSD系|第一候補。EAP由来CAKの長さと呼出条件が最重要|
|hostapd|外部RADIUS、Authenticator、ieee802_1x.c/ieee802_1x_kay.c、ctrl_iface|BSD系|第一候補。有線EAPからMKA、SecY連携の実動作未確認|
|FreeRADIUS|EAP TLS、clients.conf、mods-enabled/eap、users/policy、radclient|GPL系|第一候補。Ubuntu22.04標準3.0.26系、3.2系も比較。RFC9190完全対応、RFC9765は版別確認|
|Linux MACsec|SecY/SC/SA、rtnetlink/genl、drivers/net/macsec.c|GPL-2.0系|採用。AES-256/XPN候補。MKA自体は担当外|
|Linux Bridge|L2/FDB/VLAN、bridge/ip、group_fwd_mask|GPL-2.0系|基本転送。認証状態連携は追加制御|
|Open vSwitch|ovs-vswitchd/OVSDB/OpenFlow、ovs-vsctl/ovs-ofctl|Apache-2.0中心|比較転送。MACsec論理IF接続、default drop、fail_mode secure、残留flowの寿命を確認|
|改造版hostapd/wpa_supplicant|EAP-MSK→CAK→MKA→SAK、OVSポート連携|元実装BSD系、差分要確認|参考のみ。READMEの試験環境Ubuntu16.10/kernel4.8、現行TLSや安全性未確認|
|iproute2|ip link/ip macsec/bridge、netlink|GPL-2.0系|採用。静的SAK、状態観測。鍵合意担当外|
|nftables|bridge family、forward chain、atomic rule update|GPL系|Bridge案で採用。認証/SA状態連携が必要。OVS転送の制御はOpenFlowを優先|
|OpenSSL|TLS1.3、P-521、SHA-512、AES-256-GCM、X.509|3系Apache-2.0|採用。Groups/SignatureAlgorithms/Ciphersuitesの上位OSS設定可否を確認|
|NetworkManager|macsec.mode=eap/psk、802-1x.eap=tls、nmcli/D-Bus|GPL/LGPL系|比較候補。Supplicant依存。直接操作と競合させない|
|PacketFence|統合NAC、FreeRADIUS、VLAN/ACL/CoA|GPL系|拡張候補。MKA終端ではない。基本実験では過剰|
|radsecproxy|RADIUS UDP/TCP/TLS/DTLS proxy|BSD系|拡張候補。RFC9765対応未確認。UDP区間のMD5依存は残る|
|VPP|L2 bridge-domain/cross-connect、CLI/API|Apache-2.0中心|性能比較用に保留。EAP/MKA統合の根拠なし|

ライセンスは主要部分の概略。採用時に固定版LICENSEと依存を確認する。

## 3. 重要なソース所見

Debian wpa 2.9系およびFreeBSD公開ミラーのwpas_kay.cにはDEFAULT_KEY_LEN=16のEAP由来CAK経路がある。PSK経路では設定CAK長を使う。hostapd 2.9系の公開差分にもEAP由来CAKをDEFAULT_KEY_LENで生成する処理がある。したがって256 bit CAKを事前共有できることをEAP由来256 bit対応の根拠にしない。現在採用する版のMSK使用長、CAK KDF、ICK/KEK長、MKA cipher suite、SAK長を双方で確認する。単純に定数を32へ変更して準拠とみなさない。256 bit SAKが成立してもCAK/KEKが128 bitなら鍵保護の保証は制約される。

## 4. 実機調査ゲート

|Gate|確認|合格条件|
|---|---|---|
|G1|OS/パッケージ|cat /etc/os-release、uname -r、apt-cache policy、rpm -q、openssl versionで版固定|
|G2|ドライバ|wpa_supplicant -h、hostapd -h、ビルド設定、modprobe macsec、ip link help macsec|
|G3|EAP|eapol_testで証明書検証、EAP-TLS版、P-521、実際の署名方式を確認|
|G4|NAS鍵受取|同一EAPセッションに対応するMSK取得・長さを確認。鍵値をログ出力しない|
|G5|CAK/CKN|peer/NASでEAP由来経路を実行、長さとMKA成立確認。PSKを使用しない|
|G6|SA|ip macsec showと端点状態、0x888e/0x88e5 capture。鍵値は公開しない|
|G7|転送|未認証、認可拒否、SA未成立、切断、daemon停止でfail closed|
|G8|強度|EAP由来256 CAK、KEK/ICK長、AES256 SAKを個別確認。未達なら明記|

## 5. 採用案

仮想/物理の共通スタックはwpa_supplicant + hostapd + FreeRADIUS + OpenSSL + Linux MACsec + iproute2。Bridge/nftablesを先行し、OVS/OpenFlowを比較。認証状態・SA状態の連携は小さな追加制御機構で実装候補。旧forkは参照のみ。G5不成立なら有線ドライバ/鍵連携のソース調査を行い、PSKへの置換を最終合格にしない。

## 6. 根拠

- https://sources.debian.org/src/wpa/2%3A2.9.0-21%2Bdeb11u2/wpa_supplicant/wpas_kay.c
- https://cocalc.com/github/freebsd/freebsd-src/blob/main/contrib/wpa/wpa_supplicant/wpas_kay.c
- https://cgit-dev.freebsd.org/src-test/commit/?id=61ba7d6203bdf21c1e14dda217e1bcbe7b35abf6
- https://w1.fi/hostapd/index.html
- https://packages.ubuntu.com/noble/hostapd
- https://packages.ubuntu.com/jammy/freeradius
- https://www.freeradius.org/release_notes/?br=3.2.x&re=3.2.7
- https://www.freeradius.org/documentation/freeradius-server/4.0.0/reference/raddb/mods-available/eap.html
- https://github.com/alessandrotrisolini/hostapd
- https://www.man7.org/linux/man-pages/man8/ip-macsec.8.html
- https://docs.kernel.org/next/networking/bridge.html
- https://docs.openvswitch.org/en/latest/intro/what-is-ovs/
- https://wiki.nftables.org/wiki-nftables/index.php/Bridge_filtering
- https://docs.openssl.org/3.4/man3/SSL_CONF_cmd/
- https://networkmanager.pages.freedesktop.org/NetworkManager/NetworkManager/nm-settings-nmcli.html
- https://www.packetfence.org/doc/PacketFence_Developers_Guide.html
- https://radsecproxy.github.io/
- https://docs.fd.io/vpp/26.02/aboutvpp/featurelist.html
- https://www.rfc-editor.org/rfc/rfc9190.html
- https://www.rfc-editor.org/rfc/rfc9765.html

未確認：全14候補の最新リリース・全ライセンス・全設定範囲、AlmaLinux実機版、EAP由来256 bit CAKの現行upstream実装、hostapd wiredとmacsec_linuxの統合動作、RFC9765対応版。追加確認後に採用確定する。
