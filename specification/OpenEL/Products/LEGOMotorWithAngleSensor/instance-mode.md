```mermaid
classDiagram
    direction LR

    %% ==========================================
    %% 1. マスタ & 複合製品の親子構成（2026-04-27 & 2026-10-19）
    %% ==========================================
    class DK_MOTOR["0x00000001 : Device Kind {OE_DK}"] {
        Name = "Motor"
    }

    class DK_ANGLE["0x0000000E : Device Kind {OE_DK}"] {
        Name = "RotaryAngleSensor"
    }

    class PD_PARENT["0x00020001 : Product {OE_PD}"] {
        ProductName = "LEGO Motor with Rotate Angle Sensor"
    }
    class TPD_PARENT["0x00020001 : Top Product {OE_TPD}"]

    %% 子製品1: モーター部 (0x00020002)
    class PD_SUB_M["0x00020002 : Product {OE_PD}"] {
        ProductName = "Motor in LEGO Motor..."
    }
    class CPD_SUB_M["0x00020002 : Child Product {OE_CPD}"]
    class AIPD_SUB_M["0x00020001-0x00020002 : Assembly {OE_AIPD}"]

    %% 子製品2: 角度センサー部 (0x00020003)
    class PD_SUB_A["0x00020003 : Product {OE_PD}"] {
        ProductName = "Angle Sensor in LEGO Motor..."
    }
    class CPD_SUB_A["0x00020003 : Child Product {OE_CPD}"]
    class AIPD_SUB_A["0x00020001-0x00020003 : Assembly {OE_AIPD}"]

    %% ==========================================
    %% 2. Case 2 新規ドライバ仕様 & マッピング
    %% ==========================================
    class DKIPD_SUB_M["SubMotor-Motor : DK in Product {OE_DKIPD}"] {
        ProductID = "0x00020002"
        DeviceKindID = "0x00000001"
        DDSpecID = "b15eba9c..."
    }
    class DDS_M2["b15eba9c : Device Driver Spec {OE_DDS}"] {
        SpecificationName = "LEGO Motor Device Driver Specification"
    }

    class DKIPD_SUB_A["SubAngle-AngleSensor : DK in Product {OE_DKIPD}"] {
        ProductID = "0x00020003"
        DeviceKindID = "0x0000000E"
        DDSpecID = "c1d2e3f4..."
    }
    class DDS_A2["d8e182be : Device Driver Spec {OE_DDS}"] {
        SpecificationName = "LEGO Motor Drive Specification"
    }

    %% ==========================================
    %% 3. 【再利用】Case 1 から再利用される指示項目群（黄色強調）
    %% ==========================================
    class ITS_DRIVE["4cacd128 : Item Spec {OE_ITS}"] {
        Name = "Drive (Reused)"
    }
    class DIS_DRIVE["Drive : Device Item Spec {OE_DIS}"]
    class DIIS_DRIVE["Drive : Instruct Item Spec {OE_DIIS}"]
    class ITDDS_DRIVE2["Drive-DDS2 : Item Spec in DDS {OE_ITDDS}"]

    class ITS_STOP["b5c4f0ca : Item Spec {OE_ITS}"] {
        Name = "Stop (Reused)"
    }
    class DIS_STOP["Stop : Device Item Spec {OE_DIS}"]
    class DIIS_STOP["Stop : Instruct Item Spec {OE_DIIS}"]
    class ITDDS_STOP2["Stop-DDS2 : Item Spec in DDS {OE_ITDDS}"]

    class ITS_ROT["723a63db : Item Spec {OE_ITS}"] {
        Name = "Rotate to Angle (Reused)"
    }
    class DIS_ROT["Rotate to Angle : Device Item Spec {OE_DIS}"]
    class DIIS_ROT["Rotate to Angle : Instruct Item Spec {OE_DIIS}"]
    class ITDDS_ROT2["Rotate-DDS2 : Item Spec in DDS {OE_ITDDS}"]

    class ITS_RESET["0e9074ff : Item Spec {OE_ITS}"] {
        Name = "Reset Angle (Reused)"
    }
    class DIS_RESET["Reset Angle : Device Item Spec {OE_DIS}"]
    class DIIS_RESET["Reset Angle : Instruct Item Spec {OE_DIIS}"]
    class ITDDS_RESET2["Reset-DDS2 : Item Spec in DDS {OE_ITDDS}"]

    %% ==========================================
    %% 4. 【新規】Case 2 で追加された観測項目（角度センサー）
    %% ==========================================
    class ITS_ANG["dd1fc35a : Item Spec {OE_ITS}"] {
        Name = "Rotate Angle Sensor"
    }
    class DIS_ANG["Rotate Angle Sensor : Device Item Spec {OE_DIS}"]
    class DOIS_ANG["Rotate Angle Sensor : Observed Item Spec {OE_DOIS}"]
    class PS_ANG["Angle : Parameter Spec {OE_PS}"] {
        Description = "Rotation angle of the motor axis"
    }
    class DT_INT["8aa01859 : Data Type {OE_DT}"]
    class BDT_INT["Integer : Base Data Type {OE_BDT}"]

    %% ==========================================
    %% 意味的リンク定義
    %% ==========================================

    %% 複合製品の親子構成 (R4, R5, R6)
    PD_PARENT <|-- TPD_PARENT : R5
    PD_SUB_M <|-- CPD_SUB_M : R5
    PD_PARENT .. AIPD_SUB_M : R4
    PD_SUB_M .. AIPD_SUB_M : R4
    CPD_SUB_M -- AIPD_SUB_M : R6

    PD_SUB_A <|-- CPD_SUB_A : R5
    PD_PARENT .. AIPD_SUB_A : R4
    PD_SUB_A .. AIPD_SUB_A : R4
    CPD_SUB_A -- AIPD_SUB_A : R6

    %% 子製品1 (Motor) -> DDS_M2 -> 再利用指示項目群
    DK_MOTOR -- DKIPD_SUB_M : R3
    PD_SUB_M .. DKIPD_SUB_M : R16
    DDS_M2 .. DKIPD_SUB_M : R16

    DDS_M2 .. ITDDS_DRIVE2 : R8
    DIS_DRIVE .. ITDDS_DRIVE2 : R8
    ITS_DRIVE <|-- DIS_DRIVE : R11
    DIS_DRIVE <|-- DIIS_DRIVE : R14
    DK_MOTOR -- DIS_DRIVE : R7

    DDS_M2 .. ITDDS_STOP2 : R8
    DIS_STOP .. ITDDS_STOP2 : R8
    ITS_STOP <|-- DIS_STOP : R11
    DIS_STOP <|-- DIIS_STOP : R14
    DK_MOTOR -- DIS_STOP : R7

    DDS_M2 .. ITDDS_ROT2 : R8
    DIS_ROT .. ITDDS_ROT2 : R8
    ITS_ROT <|-- DIS_ROT : R11
    DIS_ROT <|-- DIIS_ROT : R14
    DK_MOTOR -- DIS_ROT : R7

    DDS_M2 .. ITDDS_RESET2 : R8
    DIS_RESET .. ITDDS_RESET2 : R8
    ITS_RESET <|-- DIS_RESET : R11
    DIS_RESET <|-- DIIS_RESET : R14
    DK_MOTOR -- DIS_RESET : R7

    %% 子製品2 (Angle Sensor) -> DDS_A2 & 新規観測項目
    DK_ANGLE -- DKIPD_SUB_A : R3
    PD_SUB_A .. DKIPD_SUB_A : R16
    DDS_A2 .. DKIPD_SUB_A : R16

    DK_ANGLE -- DIS_ANG : R7
    ITS_ANG <|-- DIS_ANG : R11
    DIS_ANG <|-- DOIS_ANG : R14
    ITS_ANG -- PS_ANG : R12
    PS_ANG -- DT_INT : R23
    DT_INT <|-- BDT_INT : R20

    %% ==========================================
    %% スタイル色分け
    %% 白：ベース(2026-04-27) / 薄青：拡張製品(2026-10-19) / 黄色：Case1再利用 / 薄緑：Case2新規
    %% ==========================================
    style DK_MOTOR fill:#ffffff,stroke:#333
    style DK_ANGLE fill:#ffffff,stroke:#333
    style DT_INT fill:#ffffff,stroke:#333
    style BDT_INT fill:#ffffff,stroke:#333

    style PD_PARENT fill:#eef6ff,stroke:#2b6cb0
    style TPD_PARENT fill:#eef6ff,stroke:#2b6cb0
    style PD_SUB_M fill:#eef6ff,stroke:#2b6cb0
    style CPD_SUB_M fill:#eef6ff,stroke:#2b6cb0
    style AIPD_SUB_M fill:#eef6ff,stroke:#2b6cb0
    style PD_SUB_A fill:#eef6ff,stroke:#2b6cb0
    style CPD_SUB_A fill:#eef6ff,stroke:#2b6cb0
    style AIPD_SUB_A fill:#eef6ff,stroke:#2b6cb0

    %% 【黄色・太枠】Case 1 からの再利用インスタンス
    style ITS_DRIVE fill:#fef08a,stroke:#ca8a04,stroke-width:2px
    style DIS_DRIVE fill:#fef08a,stroke:#ca8a04,stroke-width:2px
    style DIIS_DRIVE fill:#fef08a,stroke:#ca8a04,stroke-width:2px
    style ITS_STOP fill:#fef08a,stroke:#ca8a04,stroke-width:2px
    style DIS_STOP fill:#fef08a,stroke:#ca8a04,stroke-width:2px
    style DIIS_STOP fill:#fef08a,stroke:#ca8a04,stroke-width:2px
    style ITS_ROT fill:#fef08a,stroke:#ca8a04,stroke-width:2px
    style DIS_ROT fill:#fef08a,stroke:#ca8a04,stroke-width:2px
    style DIIS_ROT fill:#fef08a,stroke:#ca8a04,stroke-width:2px
    style ITS_RESET fill:#fef08a,stroke:#ca8a04,stroke-width:2px
    style DIS_RESET fill:#fef08a,stroke:#ca8a04,stroke-width:2px
    style DIIS_RESET fill:#fef08a,stroke:#ca8a04,stroke-width:2px

    %% 【薄緑】Case 2 新規インスタンス
    style DKIPD_SUB_M fill:#f0fdf4,stroke:#15803d
    style DDS_M2 fill:#f0fdf4,stroke:#15803d
    style DKIPD_SUB_A fill:#f0fdf4,stroke:#15803d
    style DDS_A2 fill:#f0fdf4,stroke:#15803d
    style ITDDS_DRIVE2 fill:#f0fdf4,stroke:#15803d
    style ITDDS_STOP2 fill:#f0fdf4,stroke:#15803d
    style ITDDS_ROT2 fill:#f0fdf4,stroke:#15803d
    style ITDDS_RESET2 fill:#f0fdf4,stroke:#15803d
    style ITS_ANG fill:#f0fdf4,stroke:#15803d
    style DIS_ANG fill:#f0fdf4,stroke:#15803d
    style DOIS_ANG fill:#f0fdf4,stroke:#15803d
    style PS_ANG fill:#f0fdf4,stroke:#15803d
```