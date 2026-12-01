# EAP-TLS由来MKA：ソースコード調査

2026-12-01。対象：wpa_supplicant、hostapd、FreeRADIUS、Linux MACsec。公開ソースの関数・インターフェースを追跡した予備調査。異なる版の公開ミラーを含むため、単一版の完全なcall graph、実機相互運用、最新版の対応を保証しない。一部ソースページは取得失敗し検索索引でのみ確認した。

## 1. 全体の処理経路

```mermaid
sequenceDiagram
 participant P as wpa_supplicant
 participant A as hostapd
 participant R as FreeRADIUS
 participant K as Linux MACsec (各端点)
 P->>A: EAPOL
 A->>R: RADIUS EAP-Message
 Note over P,R: EAP-TLS成立 / 両端でMSK生成
 R->>A: Access-Accept + MS-MPPE鍵属性
 A->>P: EAP-Success
 Note over P,A: MSKから同一リンクのCAK/CKNを導出
 P->>A: MKPDU (ICKによるICV)
 A->>P: MKPDU (Key ServerからKEKで保護したSAK)
 Note over P,A: Key Serverは選出される。図ではAと仮定
 A->>K: Generic NetlinkによるSA導入
 P->>K: 同様に端末側SA導入
 Note over P,K: 認証・認可・SA成立を確認して転送許可
```

EAP由来CAKはリンクごとに独立。異なる端末のMSKを相互共有しない。

## 2. FreeRADIUS：MSK生成・NAS配送

|ソース|関数・処理|確認|
|---|---|---|
|src/modules/rlm_eap/libeap/eap_tls.c|TLS成功処理、TLS1.3用 EXPORTER_EAP_TLS_Key_Material|公開ソース索引で確認|
|src/modules/rlm_eap/libeap/mppe_keys.c|eaptls_gen_mppe_keys()|同上|
|同上|SSL_export_keying_material()、eap_add_reply()|同上|
|src/lib/eap/tls.c（別系統）|eap_crypto_mppe_keys() 呼出|公式Doxygenで確認|

RFC9190ではMSK 64 octets、EMSK 64 octets。従来のMPPE鍵属性はMSKの前半32 octetsをRecv-Key、後半32 octetsをSend-KeyとしてNASへ配送する。EMSKは配送しない。TLS1.2と1.3で導出方法を混同しない。FreeRADIUSの版によりパス・関数名が異なる。Ubuntu22.04の標準版でRFC9190の完全対応を検証する。

## 3. hostapd：鍵受領とMKA

|ソース|関数|役割|
|---|---|---|
|src/ap/ieee802_1x.c|ieee802_1x_get_keys()|RADIUS応答の鍵属性抽出|
|同上 / src/radius/radius.c|radius_msg_get_ms_keys()|共有秘密・要求Authenticatorに基づく従来属性処理|
|src/ap/ieee802_1x.c|ieee802_1x_notify_create_actor_hapd() の呼出箇所|MKA起動側の探索点|
|src/ap/wpa_auth_kay.c|ieee802_1x_notify_create_actor_hapd()|MSK、Session-IDからMKA participant生成|
|同上|ieee802_1x_get_key() 呼出|EAP状態機械から鍵取得|
|src/pae/ieee802_1x_key.c|ieee802_1x_cak_aes_cmac(), ieee802_1x_ckn_aes_cmac()|CAK/CKN導出|
|src/pae/ieee802_1x_kay.c|ieee802_1x_kay_create_mka()|MKA参加者生成|

公開ミラーにはDEFAULT_KEY_LENを使用するEAP由来経路がある。NASが受け取るMSK全体の長さ、CAK導出に実際に使う長さ、セッションIDの受渡しを区別する。RADIUS Access-Acceptは認可結果であり、SA導入を保証しない。

重要：以前の資料で src/ap/ieee802_1x_kay.c としていたAuthenticator側アダプタの実ファイル名は、今回参照した実装では src/ap/wpa_auth_kay.c。

## 4. wpa_supplicant：MSK取得とMKA

|ソース|関数|役割|
|---|---|---|
|wpa_supplicant/wpas_glue.c|wpa_supplicant_notify_eapol_done()|EAPOL終了通知。MKA起動条件の追跡起点|
|wpa_supplicant/wpas_kay.c|ieee802_1x_alloc_kay_sm()|KaYの初期化、ドライバcallback登録|
|同上|ieee802_1x_notify_create_actor()|EAP由来MKA actor生成|
|同上|ieee802_1x_auth_get_msk()|MSK取得|
|同上 / src/eapol_supp/eapol_supp_sm.c|eapol_sm_get_key()|EAPOL状態機械の鍵取得|
|同上|ieee802_1x_cak_aes_cmac(), ieee802_1x_ckn_aes_cmac()|CAK/CKN生成|
|同上|ieee802_1x_kay_create_mka()|EAP_EXCHANGEの参加者作成|

EAP method内部のTLS exporter呼出からEAPOL終了callbackまでの完全な呼出順は固定版で再確認する。wpa_supplicant 2.9の公開実装にはDEFAULT_KEY_LEN=16のEAP由来経路がある。現行版での256 bit対応は未確定。PSK経路と分離する。

## 5. 共通KaY：ICK/KEK・SAK

src/pae/ieee802_1x_key.c と ieee802_1x_kay.c、ieee802_1x_cp.c、ieee802_1x_secy_ops.c を中心に追う。

|関数・インターフェース|役割|
|---|---|
|ieee802_1x_kay_create_mka()|参加者作成|
|ieee802_1x_kek_aes_cmac() / ieee802_1x_ick_aes_cmac()|CAKを基に鍵導出|
|ieee802_1x_kay_new_sak()|新SAK処理の公開API|
|ieee802_1x_sak_aes_cmac()|SAK導出関数|
|aes_wrap()|配送SAKの保護|
|ieee802_1x_kay_create_sas()|SA生成API|
|ieee802_1x_kay_enable_rx_sas() / enable_tx_sas()|SA有効化API|

Key ServerはMKAの選出結果で決まる。ICKでMKPDU完全性、KEKでSAK配送保護、SAKで一般通信保護。CP状態機械を介した正確な呼出順・SAK更新条件は固定版で追跡する。関数の存在だけではEAP連携が実行される証拠ではない。

## 6. Linux MACsec driver と Kernel

src/drivers/driver_macsec_linux.c では以下を公開ソース本文で確認した。

|関数|通信|役割|
|---|---|---|
|macsec_drv_create_transmit_sc()|RTNL/libnl|MACsec論理IF/TxSC設定|
|macsec_drv_create_transmit_sa()|MACSEC_CMD_ADD_TXSA|AN、PN、KEYID、KEY、ACTIVEを渡す|
|macsec_drv_create_receive_sa()|MACSEC_CMD_ADD_RXSA|RxSA追加|
|macsec_drv_enable_transmit_sa()|MACSEC_CMD_UPD_TXSA経由|TxSA有効化、encoding SA選択|
|macsec_drv_handle_data()|PF_PACKET / ETH_P_PAE|HOSTAPDビルドでEAPOL受信、EVENT_NEW_STAとEAPOL RX通知|

Kernel drivers/net/macsec.cのGeneric Netlink operationはMACSEC_CMD_ADD_TXSAをmacsec_add_txsaへ渡す。カーネルで鍵長等を検査しSAを作成する。暗号化・復号を行うのはSecYのデータパスであり、KernelはEAP-TLSやMKAを担当しない。

ここから、有線Authenticatorでdriver=macsec_linuxを検討する価値がある。driver=wiredのみでMKAのドライバ操作まで可能と仮定しない。Bridge/OVSに対する転送開放は別制御。

## 7. AES-256の重要な版差

hostapd/wpa_supplicant 2.11 (2024-07-20) のリリース情報にはGCM-AES-256追加が明記される。従って2.10標準パッケージを無条件採用しない（ディストリビューションによるbackportは別途確認）。公開設定例には macsec_csindex=1 があるが採用版の設定解析を確認する。

AES-256 SAK対応とEAP由来256 bit CAK対応は別。古い実装のDEFAULT_KEY_LEN=16を単純に32に変更するだけで規格適合とみなさない。IEEEの該当版のEAP由来CAK導出条件、入力MSK長、CAK長、両端の選択規則、ICK/KEK長、相互運用を先に照合する。現時点では256 bit CAK要件は未達/未確認として扱う。

## 8. 試験ゲートと選定

|Gate|確認|証跡|
|---|---|---|
|G0|OS・パッケージ・ソースタグ・ビルド設定|版一覧、CONFIG_MACSEC等|
|G1|EAP-TLS|EAP成功、証明書、実選択TLS版/group/signature|
|G2|RADIUS鍵配送|Access-Accept、鍵属性の存在と復元長、Session-ID|
|G3|EAP由来CAK/CKN|両端でEAP_EXCHANGE経路、鍵長、MKA成立。PSKなし|
|G4|MKA|Key Server、MKPDU、SAK配送・受領、選択cipher suite|
|G5|Kernel SA|Tx/Rx SA、AN、PN、Netlink成功、IF状態|
|G6|転送|未認証・認可拒否・SAなし・切断時にfail closed|
|G7|強度|CAK/ICK/KEK/SAKの長さを個別確認|

秘密鍵・MSK・CAK・SAKの値はログやGitに記録しない。鍵表示を有効にするデバッグオプションを使用しない。採用候補はhostapd/wpa_supplicant 2.11以上の保守される固定版、FreeRADIUSのRFC9190対応を確認した版、Linux MACsec。バージョン確定前に仮想1リンクでG0–G5を実施する。認証・鍵合意が成立しない場合は追加実装箇所を特定する。静的SAK/PSKを最終合格にしない。

## 9. 参照ソース

- https://sources.debian.org/src/wpa/2%3A2.9.0-21%2Bdeb11u2/wpa_supplicant/wpas_kay.c
- https://chromium.googlesource.com/chromiumos/third_party/hostap/+/refs/tags/hostap_2_11/wpa_supplicant/wpas_kay.c
- https://android.googlesource.com/platform/external/wpa_supplicant_8/+/c3b41ba025127c4a6cd2a567f9b904ea3fbaa826/src/ap/wpa_auth_kay.c
- https://android.googlesource.com/platform/external/wpa_supplicant_8/+/c3b41ba025127c4a6cd2a567f9b904ea3fbaa826/src/ap/ieee802_1x.c
- https://android.googlesource.com/platform/external/wpa_supplicant_8/+/master/src/pae/ieee802_1x_key.c
- https://android.googlesource.com/platform/external/wpa_supplicant_8/+/b756d2873566bb6dbd11715c6f2352ef1f1046c7/src/pae/ieee802_1x_kay.c
- https://android.googlesource.com/platform/external/wpa_supplicant_8/+/master/src/drivers/driver_macsec_linux.c
- https://code.googlesource.com/linux/torvalds/linux/+/fdce8bd38037a4a2b2961ca4abffaab195690b30/drivers/net/macsec.c
- https://fossies.org/linux/freeradius-server/src/modules/rlm_eap/libeap/eap_tls.c
- https://fossies.org/linux/freeradius-server/src/modules/rlm_eap/libeap/mppe_keys.c
- https://doc.freeradius.org/eap_2tls_8c_source.html
- https://lists.infradead.org/pipermail/hostap/2024-August/042972.html
- https://www.rfc-editor.org/rfc/rfc9190.html

関連：[OSS選定](RADIUS実験_主要OSS14候補_選定調査.md)、[環境構成](RADIUS実験環境構成案.md)。