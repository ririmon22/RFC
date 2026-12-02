# RADIUS実験：段階別開発計画と累積シーケンス
## 1. 方針
Level 0を必達とし、時間・検証結果に応じてLevel 1～6を追加する。L0は市販Switch、L1以降はLinux Switch実機を主対象とする（事前の仮想PoC可）。独立CA、証明書更新・失効管理などのセキュリティ運用は独立レベルとして対象外。ただし証明書期限・信頼チェーン・サーバ名検証はL0で維持する。強度向上は最終L6のみ。試験用X.509によるDevID模擬とIEEE 802.1AR完全準拠は区別する。
各機器のC言語mainはメニュー、OSS起動、IPC、監視、ログ、一般通信を担当。認証・鍵管理・暗号は既存OSS/Kernelに任せる。市販Switchには自作mainを配置しない。A/Bは同じソースを別設定で実行する。CLIは構築・診断用のみ。ソース・ビルド設定は固定し、各PCで互換性を確認する。
## 2. レベル一覧
|Level|機能|構成|規格|追加OSS・機能|合格条件|
|---|---|---|---|---|---|
|0|デバイス認証|市販802.1X Switch|802.1X / RFC 3748, 5216, 9190, 2865, 3579|wpa_supplicant、FreeRADIUS、OpenSSL、wpa_ctrl|正規A/Bのみ一般通信可。誤証明書・未認証は拒否。|
|1|鍵管理・鍵合意|Linux Switch|802.1X MKA / RFC 7268|hostapd、libnl、Linux MACsec|PSKなしでEAP由来MKA・SA確立。|
|2|一般通信保護|Linux Switch|802.1AE / 802.1Q関連|Linux Bridge または OVS|AES-128 MACsecでA-B疎通。未成立・平文迂回は拒否。|
|3|接続ポリシー|Linux Switch|OpenFlow等・システム固有|nftables または OpenFlow、ポリシー制御|認証・SA成立でもポリシー不一致は拒否。|
|4|デバイス健全性検証|Verifier追加|TCG TPM 2.0 / DMTF DSP0274 / RFC 9334|tpm2-tss、tpm2-tools、libspdm、Keylime等|新鮮なEvidence・期待値・署名を検証し認可へ反映。|
|5|動的信頼管理|L4構成|RATS関連・システム固有|再測定・状態監視・認可連携|稼働中の測定対象異常を検出し、規定時間内に遮断。|
|6|セキュリティ強度向上|L5構成|NIST SP 800-57 / IEEE / RFC 9765等|既存OSS設定変更・必要時改修、RADIUS保護|暗号ごとの強度・相互運用・残存制約を評価。|
L1/L2は評価上分ける。MKAによりSAが登録されるため実装上は連動する。L0からL1へのSwitch置換ではL0相当の認証・遮断を再検証する。L3以降の機能は依存関係を満たせば部分的に並行可能。L6は全体強化を評価するが256 bit強度の一律保証ではない。
## 3. 機器と自作機能
|Level|Supplicant A/B|Switch|RADIUS / Verifier|
|---|---|---|---|
|0|メニュー、wpa_ctrl、EAP-TLS、Socket送受信|市販Switchの802.1Xポート制御|FreeRADIUS起動・ログ|
|1|MKA状態監視|hostapd、MKA、libnl|MSKとSession-ID配送確認|
|2|MACsec監視|MACsec論理IFのみをBridge/OVSへ接続|変更なし|
|3|原則変更なし|認証済みIDと転送制御|ポリシー判定|
|4|TPM/SPDM Evidence取得|限定経路と検証結果連携|Verifier・評価結果連携|
|5|再測定|動的遮断|継続評価|
|6|暗号設定変更|暗号設定変更|暗号設定・RADIUS保護|
OS候補：A/B AlmaLinux 8系、Linux Switch Ubuntu 24.04、RADIUS Ubuntu 22.04。版・NIC・Kernel設定は未確定。L1以降のSwitchは端末2リンクと管理1リンクを分離する想定。
## 4. 累積シーケンス
各図はそのレベルの正常系を前レベルから積み上げた論理図。黄色背景の rect が当該レベルの新規・変更範囲。EAP-TLS内部は集約表示。実パケットの順序を厳密に規定する図ではない。A/BのEAP/MKAセッションは独立。RADIUSは一般通信の経路に入らない。L4以降の管理通信は認証後・一般通信許可前でも到達できる限定経路を設計し、循環依存を避ける。矢印は論理的インターフェースであり、未選定の連携プロトコルを確定したものではない。
### Level 0：デバイス認証
追加範囲：wpa_supplicant、FreeRADIUS、OpenSSL、wpa_ctrl。

```mermaid
sequenceDiagram
    participant A as Supplicant A
    participant S as 市販Switch
    participant B as Supplicant B
    participant R as RADIUS
    rect rgb(255, 236, 183)
        Note over A,R: L0 IEEE 802.1X + EAP-TLS + RADIUS
        A->>A: メニューから認証開始
        A->>S: EAPOL-Start（開始方法の候補）
        A<<->>S: EAP Identity / EAP-TLS
        S<<->>R: RADIUS Access-Request / Challenge（EAP中継）
        R->>R: 証明書検証・EAP-TLS相互認証・MSK導出
        R->>S: Access-Accept（EAP-Success）
        S->>A: EAP-Success
        B->>B: メニューから認証開始
        B<<->>S: EAPOL / EAP-TLS
        S<<->>R: RADIUSによるBの独立認証
        R->>S: Access-Accept
        S->>B: EAP-Success
    end
    Note over A,B: 正規端末の認証成功後のみポート開放
    A->>S: 一般通信（平文）
    S->>B: L2転送（平文）
```

合格条件：正規A/Bのみ一般通信可。誤証明書・未認証は拒否。

### Level 1：鍵管理・鍵合意
追加範囲：hostapd、libnl、Linux MACsec。

```mermaid
sequenceDiagram
    participant A as Supplicant A
    participant S as Linux Switch
    participant B as Supplicant B
    participant R as RADIUS
    Note over A,R: L0 IEEE 802.1X + EAP-TLS + RADIUS
    A->>A: メニューから認証開始
    A->>S: EAPOL-Start（開始方法の候補）
    A<<->>S: EAP Identity / EAP-TLS
    S<<->>R: RADIUS Access-Request / Challenge（EAP中継）
    R->>R: 証明書検証・EAP-TLS相互認証・MSK導出
    rect rgb(255, 236, 183)
        R->>S: Access-Accept（EAP-Success・MSK鍵素材・EAP-Key-Name）
    end
    S->>A: EAP-Success
    B->>B: メニューから認証開始
    B<<->>S: EAPOL / EAP-TLS
    S<<->>R: RADIUSによるBの独立認証
    R->>S: Access-Accept（Bの鍵素材・Session-ID）
    S->>B: EAP-Success
    rect rgb(255, 236, 183)
        Note over A,S: AリンクのEAP由来鍵管理
        A->>A: MSKからCAK/CKN・ICK/KEK導出
        S->>S: A用MSK・Session-IDからCAK/CKN・ICK/KEK導出
        A<<->>S: MKPDU交換・Key Server選出・SAK配送
        A->>A: Tx/Rx SA設定
        S->>S: A用Tx/Rx SA設定
        Note over S,B: Bリンクも独立したEAP由来MKA
        S<<->>B: MKPDU交換・Key Server選出・SAK配送
        S->>S: B用Tx/Rx SA設定
        B->>B: Tx/Rx SA設定
    end
    Note over A,B: SA確立までを評価。一般通信保護の合格判定はL2
```

合格条件：PSKなしでEAP由来MKA・SA確立。

### Level 2：一般通信保護
追加範囲：Linux Bridge または OVS。

```mermaid
sequenceDiagram
    participant A as Supplicant A
    participant S as Linux Switch
    participant B as Supplicant B
    participant R as RADIUS
    Note over A,R: L0 IEEE 802.1X + EAP-TLS + RADIUS
    A->>A: メニューから認証開始
    A->>S: EAPOL-Start（開始方法の候補）
    A<<->>S: EAP Identity / EAP-TLS
    S<<->>R: RADIUS Access-Request / Challenge（EAP中継）
    R->>R: 証明書検証・EAP-TLS相互認証・MSK導出
    R->>S: Access-Accept（EAP-Success・MSK鍵素材・EAP-Key-Name）
    S->>A: EAP-Success
    B->>B: メニューから認証開始
    B<<->>S: EAPOL / EAP-TLS
    S<<->>R: RADIUSによるBの独立認証
    R->>S: Access-Accept（Bの鍵素材・Session-ID）
    S->>B: EAP-Success
    Note over A,S: AリンクのEAP由来鍵管理
    A->>A: MSKからCAK/CKN・ICK/KEK導出
    S->>S: A用MSK・Session-IDからCAK/CKN・ICK/KEK導出
    A<<->>S: MKPDU交換・Key Server選出・SAK配送
    A->>A: Tx/Rx SA設定
    S->>S: A用Tx/Rx SA設定
    Note over S,B: Bリンクも独立したEAP由来MKA
    S<<->>B: MKPDU交換・Key Server選出・SAK配送
    S->>S: B用Tx/Rx SA設定
    B->>B: Tx/Rx SA設定
    rect rgb(255, 236, 183)
        alt 両リンクのSA確立
            A->>S: MACsec保護フレーム（Aリンク）
            S->>S: 復号・L2転送・再暗号化
            S->>B: MACsec保護フレーム（Bリンク）
        else 条件不成立
            S->>S: 一般通信を遮断（迂回経路も禁止）
        end
    end
```

合格条件：AES-128 MACsecでA-B疎通。未成立・平文迂回は拒否。

### Level 3：接続ポリシー
追加範囲：nftables または OpenFlow、ポリシー制御。

```mermaid
sequenceDiagram
    participant A as Supplicant A
    participant S as Linux Switch
    participant B as Supplicant B
    participant R as RADIUS
    Note over A,R: L0 IEEE 802.1X + EAP-TLS + RADIUS
    A->>A: メニューから認証開始
    A->>S: EAPOL-Start（開始方法の候補）
    A<<->>S: EAP Identity / EAP-TLS
    S<<->>R: RADIUS Access-Request / Challenge（EAP中継）
    R->>R: 証明書検証・EAP-TLS相互認証・MSK導出
    R->>S: Access-Accept（EAP-Success・MSK鍵素材・EAP-Key-Name）
    S->>A: EAP-Success
    B->>B: メニューから認証開始
    B<<->>S: EAPOL / EAP-TLS
    S<<->>R: RADIUSによるBの独立認証
    R->>S: Access-Accept（Bの鍵素材・Session-ID）
    S->>B: EAP-Success
    Note over A,S: AリンクのEAP由来鍵管理
    A->>A: MSKからCAK/CKN・ICK/KEK導出
    S->>S: A用MSK・Session-IDからCAK/CKN・ICK/KEK導出
    A<<->>S: MKPDU交換・Key Server選出・SAK配送
    A->>A: Tx/Rx SA設定
    S->>S: A用Tx/Rx SA設定
    Note over S,B: Bリンクも独立したEAP由来MKA
    S<<->>B: MKPDU交換・Key Server選出・SAK配送
    S->>S: B用Tx/Rx SA設定
    B->>B: Tx/Rx SA設定
    rect rgb(255, 236, 183)
        Note over S,R: 独自接続ポリシー（連携方法は設計候補）
        S<<->>R: 認証済みID・接続ポリシー判定情報
        S->>S: A-Bの転送許可条件を設定
    end
    alt 全許可条件成立
        A->>S: MACsec保護フレーム（Aリンク）
        S->>S: 復号・L2転送・再暗号化
        S->>B: MACsec保護フレーム（Bリンク）
    else 条件不成立
        S->>S: 一般通信を遮断（迂回経路も禁止）
    end
```

合格条件：認証・SA成立でもポリシー不一致は拒否。

### Level 4：デバイス健全性検証
追加範囲：tpm2-tss、tpm2-tools、libspdm、Keylime等。

```mermaid
sequenceDiagram
    participant A as Supplicant A
    participant S as Linux Switch
    participant B as Supplicant B
    participant R as RADIUS
    participant V as Verifier
    Note over A,R: L0 IEEE 802.1X + EAP-TLS + RADIUS
    A->>A: メニューから認証開始
    A->>S: EAPOL-Start（開始方法の候補）
    A<<->>S: EAP Identity / EAP-TLS
    S<<->>R: RADIUS Access-Request / Challenge（EAP中継）
    R->>R: 証明書検証・EAP-TLS相互認証・MSK導出
    R->>S: Access-Accept（EAP-Success・MSK鍵素材・EAP-Key-Name）
    S->>A: EAP-Success
    B->>B: メニューから認証開始
    B<<->>S: EAPOL / EAP-TLS
    S<<->>R: RADIUSによるBの独立認証
    R->>S: Access-Accept（Bの鍵素材・Session-ID）
    S->>B: EAP-Success
    Note over A,S: AリンクのEAP由来鍵管理
    A->>A: MSKからCAK/CKN・ICK/KEK導出
    S->>S: A用MSK・Session-IDからCAK/CKN・ICK/KEK導出
    A<<->>S: MKPDU交換・Key Server選出・SAK配送
    A->>A: Tx/Rx SA設定
    S->>S: A用Tx/Rx SA設定
    Note over S,B: Bリンクも独立したEAP由来MKA
    S<<->>B: MKPDU交換・Key Server選出・SAK配送
    S->>S: B用Tx/Rx SA設定
    B->>B: Tx/Rx SA設定
    Note over S,R: 独自接続ポリシー（連携方法は設計候補）
    S<<->>R: 認証済みID・接続ポリシー判定情報
    S->>S: A-Bの転送許可条件を設定
    rect rgb(255, 236, 183)
        Note over A,V: 認証済み端末向け限定管理経路（別途設計）
        V->>A: Challenge / nonce
        A->>A: TPM Quote・測定ログ取得、SPDM測定情報取得
        A->>V: Evidence（署名・測定値等）
        V->>V: 鮮度・署名・期待値・端末との結び付きを検証
        V->>B: Challenge / nonce
        B->>V: Bの独立したEvidence
        V->>V: BのEvidence検証
        V->>R: Attestation Result（連携方式は未確定）
        R->>S: 健全性評価を反映した認可情報
        S->>S: 一般通信の許可条件に評価結果を追加
    end
    alt 全許可条件成立
        A->>S: MACsec保護フレーム（Aリンク）
        S->>S: 復号・L2転送・再暗号化
        S->>B: MACsec保護フレーム（Bリンク）
    else 条件不成立
        S->>S: 一般通信を遮断（迂回経路も禁止）
    end
```

合格条件：新鮮なEvidence・期待値・署名を検証し認可へ反映。

### Level 5：動的信頼管理
追加範囲：再測定・状態監視・認可連携。

```mermaid
sequenceDiagram
    participant A as Supplicant A
    participant S as Linux Switch
    participant B as Supplicant B
    participant R as RADIUS
    participant V as Verifier
    Note over A,R: L0 IEEE 802.1X + EAP-TLS + RADIUS
    A->>A: メニューから認証開始
    A->>S: EAPOL-Start（開始方法の候補）
    A<<->>S: EAP Identity / EAP-TLS
    S<<->>R: RADIUS Access-Request / Challenge（EAP中継）
    R->>R: 証明書検証・EAP-TLS相互認証・MSK導出
    R->>S: Access-Accept（EAP-Success・MSK鍵素材・EAP-Key-Name）
    S->>A: EAP-Success
    B->>B: メニューから認証開始
    B<<->>S: EAPOL / EAP-TLS
    S<<->>R: RADIUSによるBの独立認証
    R->>S: Access-Accept（Bの鍵素材・Session-ID）
    S->>B: EAP-Success
    Note over A,S: AリンクのEAP由来鍵管理
    A->>A: MSKからCAK/CKN・ICK/KEK導出
    S->>S: A用MSK・Session-IDからCAK/CKN・ICK/KEK導出
    A<<->>S: MKPDU交換・Key Server選出・SAK配送
    A->>A: Tx/Rx SA設定
    S->>S: A用Tx/Rx SA設定
    Note over S,B: Bリンクも独立したEAP由来MKA
    S<<->>B: MKPDU交換・Key Server選出・SAK配送
    S->>S: B用Tx/Rx SA設定
    B->>B: Tx/Rx SA設定
    Note over S,R: 独自接続ポリシー（連携方法は設計候補）
    S<<->>R: 認証済みID・接続ポリシー判定情報
    S->>S: A-Bの転送許可条件を設定
    Note over A,V: 認証済み端末向け限定管理経路（別途設計）
    V->>A: Challenge / nonce
    A->>A: TPM Quote・測定ログ取得、SPDM測定情報取得
    A->>V: Evidence（署名・測定値等）
    V->>V: 鮮度・署名・期待値・端末との結び付きを検証
    V->>B: Challenge / nonce
    B->>V: Bの独立したEvidence
    V->>V: BのEvidence検証
    V->>R: Attestation Result（連携方式は未確定）
    R->>S: 健全性評価を反映した認可情報
    S->>S: 一般通信の許可条件に評価結果を追加
    alt 全許可条件成立
        A->>S: MACsec保護フレーム（Aリンク）
        S->>S: 復号・L2転送・再暗号化
        S->>B: MACsec保護フレーム（Bリンク）
    else 条件不成立
        S->>S: 一般通信を遮断（迂回経路も禁止）
    end
    rect rgb(255, 236, 183)
        loop 稼働中の再測定
            V->>A: 新しいChallenge
            A->>V: 新しいEvidence
            V->>V: 測定対象の状態を再評価
            alt 異常を検出
                V->>R: 評価結果更新
                R->>S: 認可変更通知（方式未確定）
                S->>S: 対象端末の一般通信を遮断
            else 正常
                S->>S: 許可条件を維持
            end
        end
    end
```

合格条件：稼働中の測定対象異常を検出し、規定時間内に遮断。

### Level 6：セキュリティ強度向上
追加範囲：既存OSS設定変更・必要時改修、RADIUS保護。

```mermaid
sequenceDiagram
    participant A as Supplicant A
    participant S as Linux Switch
    participant B as Supplicant B
    participant R as RADIUS
    participant V as Verifier
    rect rgb(255, 236, 183)
        Note over A,R: L6 共通暗号プロファイルを事前設定（新規通信ではない）
        Note over A,B: PKI/TLS・CAK/ICK/KEK/SAK・MACsec cipherを強化候補へ変更
        Note over S,R: RADIUS経路の保護方式を再選定
        Note over A,V: TPM/SPDMの対応暗号とハードウェア制約を評価
    end
    Note over A,R: L0 IEEE 802.1X + EAP-TLS + RADIUS
    A->>A: メニューから認証開始
    A->>S: EAPOL-Start（開始方法の候補）
    A<<->>S: EAP Identity / EAP-TLS
    S<<->>R: RADIUS Access-Request / Challenge（EAP中継）
    R->>R: 証明書検証・EAP-TLS相互認証・MSK導出
    R->>S: Access-Accept（EAP-Success・MSK鍵素材・EAP-Key-Name）
    S->>A: EAP-Success
    B->>B: メニューから認証開始
    B<<->>S: EAPOL / EAP-TLS
    S<<->>R: RADIUSによるBの独立認証
    R->>S: Access-Accept（Bの鍵素材・Session-ID）
    S->>B: EAP-Success
    Note over A,S: AリンクのEAP由来鍵管理
    A->>A: MSKからCAK/CKN・ICK/KEK導出
    S->>S: A用MSK・Session-IDからCAK/CKN・ICK/KEK導出
    A<<->>S: MKPDU交換・Key Server選出・SAK配送
    A->>A: Tx/Rx SA設定
    S->>S: A用Tx/Rx SA設定
    Note over S,B: Bリンクも独立したEAP由来MKA
    S<<->>B: MKPDU交換・Key Server選出・SAK配送
    S->>S: B用Tx/Rx SA設定
    B->>B: Tx/Rx SA設定
    Note over S,R: 独自接続ポリシー（連携方法は設計候補）
    S<<->>R: 認証済みID・接続ポリシー判定情報
    S->>S: A-Bの転送許可条件を設定
    Note over A,V: 認証済み端末向け限定管理経路（別途設計）
    V->>A: Challenge / nonce
    A->>A: TPM Quote・測定ログ取得、SPDM測定情報取得
    A->>V: Evidence（署名・測定値等）
    V->>V: 鮮度・署名・期待値・端末との結び付きを検証
    V->>B: Challenge / nonce
    B->>V: Bの独立したEvidence
    V->>V: BのEvidence検証
    V->>R: Attestation Result（連携方式は未確定）
    R->>S: 健全性評価を反映した認可情報
    S->>S: 一般通信の許可条件に評価結果を追加
    alt 全許可条件成立
        A->>S: MACsec保護フレーム（Aリンク）
        S->>S: 復号・L2転送・再暗号化
        S->>B: MACsec保護フレーム（Bリンク）
    else 条件不成立
        S->>S: 一般通信を遮断（迂回経路も禁止）
    end
    loop 稼働中の再測定
        V->>A: 新しいChallenge
        A->>V: 新しいEvidence
        V->>V: 測定対象の状態を再評価
        alt 異常を検出
            V->>R: 評価結果更新
            R->>S: 認可変更通知（方式未確定）
            S->>S: 対象端末の一般通信を遮断
        else 正常
            S->>S: 許可条件を維持
        end
    end
```

合格条件：暗号ごとの強度・相互運用・残存制約を評価。

## 5. レベル別の追加通信と証跡
|Level|新規通信・処理|証跡|
|---|---|---|
|0|EAPOL、RADIUS/EAP-TLS、平文一般通信|EAP成功/失敗、Access-Accept/Reject、正負疎通|
|1|EAP-Key-Name属性102、MKPDU、SA設定|鍵値を記録せず属性存在・MKA・Tx/Rx SAを確認|
|2|EtherType 0x88E5、復号・L2転送・再暗号化|物理IFで暗号化フラグ、論理IFで平文、PN・統計、平文迂回負試験|
|3|認可情報連携、転送ルール更新|許可/拒否ログ、ルール、負試験|
|4|Challenge/Evidence/Attestation Result|nonce、署名検証、期待値照合、対象IDとの結合、失敗時遮断|
|5|再測定・評価変更・遮断|測定時刻、異常検出時刻、遮断時刻、規定時間との比較|
|6|新規通信とは限らない。暗号suite等の変更|実際に選択された暗号、鍵長、タグ長、強度評価、全段階回帰試験|
## 6. 設計上の注意・未確定事項
- 市販SwitchのEAP-TLS pass-through、ポート制御、RADIUS到達性は購入前確認。L0でMACsecを要求しない。
- L1のEAP Session-IDはRFC 7268 EAP-Key-Nameを確認。FreeRADIUSの属性設定とhostapdの受信/actor生成を固定版で照合する。標準OSSのみで成立するかは未試験。
- L2では物理NICをデータBridgeへ直接登録しない。保護/暗号化/strict validation/SA状態を観測。daemon停止時の残留SAや平文迂回も評価。基本遮断不足は独自ポリシーとは別に解決する。
- L3のポリシー情報の配送は標準RADIUS属性か独自連携か未確定。nftables/OpenFlowは代替候補。
- L4のSPDMはローカルRequester/Responderの測定を想定し、外部VerifierへのEvidence搬送・署名検証・信頼の結合を別途設計する。単なる検証OK通知を信頼根拠にしない。
- L5は起動時PCRだけで稼働中の侵害全般を検出できない。測定対象・頻度・異常時挙動を定義する。
- L6はAES-256、CAK/ICK/KEK/SAK、PKI、TLS、RADIUS/TLSまたはRADIUS/1.1、TPM/SPDMを個別評価。AES-256の鍵長は認証タグ強度を増やさない。旧方式のMD5依存、ハードウェア制約、実装対応を評価する。
- 全レベル未実機検証。既存要件・実装資料は変更せず、この文書を新しい段階分けの参照とする。
## 7. 参照資料
- [IEEE 802.1X](https://1.ieee802.org/security/802.1x/)
- [IEEE 802.1AE](https://standards.ieee.org/ieee/802.1AE/7154/)
- [RFC 5216](https://www.rfc-editor.org/rfc/rfc5216.html)、[RFC 9190](https://www.rfc-editor.org/rfc/rfc9190.html)、[RFC 3579](https://www.rfc-editor.org/rfc/rfc3579.html)、[RFC 7268](https://www.rfc-editor.org/rfc/rfc7268.html)
- [RFC 9334](https://www.rfc-editor.org/rfc/rfc9334.html)、[RFC 9765](https://www.rfc-editor.org/rfc/rfc9765.html)
- [NIST SP 800-57 Part 1 Rev.5](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
- [OSS教材](oss/00_OSS構成と規格対応一覧.md)
- [基本暗号とMKA起動調査](RADIUS実験_基本暗号プロファイルとMKA起動調査.md)
