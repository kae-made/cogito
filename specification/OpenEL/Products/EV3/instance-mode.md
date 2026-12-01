```mermaid
classDiagram
    direction LR

    %% ==========================================
    %% 1. マスタ & 再利用されるドライバ仕様（黄色・太枠）
    %% ==========================================
    class DK_MOTOR["0x00000001 : Device Kind {OE_DK}"] {
        Name = "Motor"
    }

    class DK_ANGLE["0x0000000E : Device Kind {OE_DK}"] {
        Name = "RotaryAngleSensor"
    }

    class DDS_MOTOR["2634bd0c : Device Driver Spec {OE_DDS}"] {
        SpecificationName = "LEGO Motor DDS (Reused)"
    }

    class DDS_ANGLE["d8e182be : Device Driver Spec {OE_DDS}"] {
        SpecificationName = "Angle Sensor DDS (Reused)"
    }

    %% ==========================================
    %% 2. EV3 親製品 & 3つのポート子製品（2026-04-27 & 2026-10-19）
    %% ==========================================
    class PD_EV3["0x00000001 : Product {OE_PD}"] {
        ProductName = "EV3"
    }
    class TPD_EV3["EV3 : Top Product {OE_TPD}"]

    %% Port A
    class PD_PORT_A["0x00030001 : Product {OE_PD}"] {
        ProductName = "LEGO Motor Port A"
    }
    class CPD_PORT_A["Port A : Child Product {OE_CPD}"]
    class AIPD_PORT_A["EV3-PortA : Assembly {OE_AIPD}"]

    %% Port B
    class PD_PORT_B["0x00030002 : Product {OE_PD}"] {
        ProductName = "LEGO Motor Port B"
    }
    class CPD_PORT_B["Port B : Child Product {OE_CPD}"]
    class AIPD_PORT_B["EV3-PortB : Assembly {OE_AIPD}"]

    %% Port C
    class PD_PORT_C["0x00030003 : Product {OE_PD}"] {
        ProductName = "LEGO Motor Port C"
    }
    class CPD_PORT_C["Port C : Child Product {OE_CPD}"]
    class AIPD_PORT_C["EV3-PortC : Assembly {OE_AIPD}"]

    %% ==========================================
    %% 3. 【新規】Case 3 で追加された 6つのマッピング（OE_DKIPD）
    %% ==========================================
    class DKIPD_A_M["PortA-Motor : DK in Product {OE_DKIPD}"]
    class DKIPD_A_A["PortA-Angle : DK in Product {OE_DKIPD}"]

    class DKIPD_B_M["PortB-Motor : DK in Product {OE_DKIPD}"]
    class DKIPD_B_A["PortB-Angle : DK in Product {OE_DKIPD}"]

    class DKIPD_C_M["PortC-Motor : DK in Product {OE_DKIPD}"]
    class DKIPD_C_A["PortC-Angle : DK in Product {OE_DKIPD}"]

    %% ==========================================
    %% 意味的リンク定義
    %% ==========================================

    %% EV3 親製品の Is-a (R5)
    PD_EV3 <|-- TPD_EV3 : R5

    %% Port A の親子構成 (R4, R5, R6) & マッピング (R3, R16)
    PD_PORT_A <|-- CPD_PORT_A : R5
    PD_EV3 .. AIPD_PORT_A : R4
    PD_PORT_A .. AIPD_PORT_A : R4
    CPD_PORT_A -- AIPD_PORT_A : R6

    DK_MOTOR -- DKIPD_A_M : R3
    PD_PORT_A .. DKIPD_A_M : R16
    DDS_MOTOR .. DKIPD_A_M : R16

    DK_ANGLE -- DKIPD_A_A : R3
    PD_PORT_A .. DKIPD_A_A : R16
    DDS_ANGLE .. DKIPD_A_A : R16

    %% Port B の親子構成 (R4, R5, R6) & マッピング (R3, R16)
    PD_PORT_B <|-- CPD_PORT_B : R5
    PD_EV3 .. AIPD_PORT_B : R4
    PD_PORT_B .. AIPD_PORT_B : R4
    CPD_PORT_B -- AIPD_PORT_B : R6

    DK_MOTOR -- DKIPD_B_M : R3
    PD_PORT_B .. DKIPD_B_M : R16
    DDS_MOTOR .. DKIPD_B_M : R16

    DK_ANGLE -- DKIPD_B_A : R3
    PD_PORT_B .. DKIPD_B_A : R16
    DDS_ANGLE .. DKIPD_B_A : R16

    %% Port C の親子構成 (R4, R5, R6) & マッピング (R3, R16)
    PD_PORT_C <|-- CPD_PORT_C : R5
    PD_EV3 .. AIPD_PORT_C : R4
    PD_PORT_C .. AIPD_PORT_C : R4
    CPD_PORT_C -- AIPD_PORT_C : R6

    DK_MOTOR -- DKIPD_C_M : R3
    PD_PORT_C .. DKIPD_C_M : R16
    DDS_MOTOR .. DKIPD_C_M : R16

    DK_ANGLE -- DKIPD_C_A : R3
    PD_PORT_C .. DKIPD_C_A : R16
    DDS_ANGLE .. DKIPD_C_A : R16

    %% ==========================================
    %% スタイル色分け
    %% 白：ベース(2026-04-27) / 薄青：拡張製品(2026-10-19) / 黄色：Case1&2再利用 / 薄紫：Case3新規
    %% ==========================================
    style DK_MOTOR fill:#ffffff,stroke:#333
    style DK_ANGLE fill:#ffffff,stroke:#333
    style PD_EV3 fill:#ffffff,stroke:#333
    style TPD_EV3 fill:#ffffff,stroke:#333

    style PD_PORT_A fill:#eef6ff,stroke:#2b6cb0
    style CPD_PORT_A fill:#eef6ff,stroke:#2b6cb0
    style AIPD_PORT_A fill:#eef6ff,stroke:#2b6cb0
    style PD_PORT_B fill:#eef6ff,stroke:#2b6cb0
    style CPD_PORT_B fill:#eef6ff,stroke:#2b6cb0
    style AIPD_PORT_B fill:#eef6ff,stroke:#2b6cb0
    style PD_PORT_C fill:#eef6ff,stroke:#2b6cb0
    style CPD_PORT_C fill:#eef6ff,stroke:#2b6cb0
    style AIPD_PORT_C fill:#eef6ff,stroke:#2b6cb0

    %% 【黄色・太枠】Case 1 / Case 2 からの再利用 DDS
    style DDS_MOTOR fill:#fef08a,stroke:#ca8a04,stroke-width:2px
    style DDS_ANGLE fill:#fef08a,stroke:#ca8a04,stroke-width:2px

    %% 【薄紫】Case 3 新規追加（OE_DKIPD × 6）
    style DKIPD_A_M fill:#f3e8ff,stroke:#7e22ce
    style DKIPD_A_A fill:#f3e8ff,stroke:#7e22ce
    style DKIPD_B_M fill:#f3e8ff,stroke:#7e22ce
    style DKIPD_B_A fill:#f3e8ff,stroke:#7e22ce
    style DKIPD_C_M fill:#f3e8ff,stroke:#7e22ce
    style DKIPD_C_A fill:#f3e8ff,stroke:#7e22ce
```