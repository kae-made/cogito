```mermaid
classDiagram
    direction LR

    %% ==========================================
    %% 1. マスタ・製品定義（2026-04-27 & 2026-10-19）
    %% ==========================================
    class ORG_SEEED["SEEED : Organization {OE_ORG}"] {
        Name = "Seeed Studio, Inc."
        ShortName = "SEEED"
    }

    class V_SEEED["0x0000000E : Vendor {OE_V}"] {
        VendorID = "0x0000000E"
        ShortName = "SEEED"
    }

    class ORG_KEX["KEX : Organization {OE_ORG}"] {
        Name = "Knowledge and Experience"
        ShortName = "KEX"
    }

    class V_KEX["0x00001000 : Vendor {OE_V}"] {
        VendorID = "0x00001000"
        ShortName = "KEX"
    }

    class PD_TSL["0x00001000 : Product {OE_PD}"] {
        ProductID = "0x00001000"
        ProductName = "TSL2561"
        VendorID = "0x0000000E"
    }

    class TPD_TSL["TSL2561 : Top Product {OE_TPD}"] {
        ProductID = "0x00001000"
        VendorID = "0x0000000E"
    }

    class DK_LIGHT["0x00001000 : Device Kind {OE_DK}"] {
        DeviceKindID = "0x00001000"
        Name = "Light Sensor"
        No = 1000
    }

    %% ==========================================
    %% 2. ドライバ仕様 & 関連クラス（2026-10-27）
    %% ==========================================
    class DKIPD_TSL["TSL2561-LightSensor : DK in Product {OE_DKIPD}"] {
        ProductID = "0x00001000"
        DeviceKindID = "0x00001000"
        DDSpecID = "5a74311b..."
    }

    class DDS_TSL["5a74311b : Device Driver Spec {OE_DDS}"] {
        DDSpecID = "5a74311b..."
        SpecificationName = "Light Sensor TSL2561"
        DefinedVendorID = "0x00010000"
    }

    class ITDDS_ILL["Illuminance-DDS : Item Spec in DDS {OE_ITDDS}"] {
        ItemID = "31c7b556..."
        DDSpecID = "5a74311b..."
    }

    %% ==========================================
    %% 3. 観測項目（Illuminance）の Is-a 階層
    %% ==========================================
    class ITS_ILL["31c7b556 : Item Spec {OE_ITS}"] {
        ItemID = "31c7b556..."
        Name = "Illuminance"
        DefinedVendorID = "0x00010000"
    }

    class DIS_ILL["Illuminance : Device Item Spec {OE_DIS}"] {
        ItemID = "31c7b556..."
        DeviceKindID = "0x00001000"
    }

    class DOIS_ILL["Illuminance : Observed Item Spec {OE_DOIS}"] {
        ItemID = "31c7b556..."
    }

    %% ==========================================
    %% 4. 設定項目（GainMode）と関連クラス（R9）
    %% ==========================================
    class CFS_GAIN["Gain-Illuminance : Config Spec {OE_CFS}"] {
        ConfigurationItemID = "892e3f6f..."
        DeviceItemID = "31c7b556..."
    }

    class ITS_GAIN["892e3f6f : Item Spec {OE_ITS}"] {
        ItemID = "892e3f6f..."
        Name = "GainMode for measurement"
        DefinedVendorID = "0x00010000"
    }

    class CIS_GAIN["GainMode : Config Item Spec {OE_CIS}"] {
        ItemID = "892e3f6f..."
    }

    %% ==========================================
    %% 5. パラメータ仕様 & データ型定義
    %% ==========================================
    class PS_INTENSITY["intensity : Parameter Spec {OE_PS}"] {
        ItemID = "31c7b556..."
        Name = "intensity"
        DataTypeID = "79333786..."
    }

    class DT_LUX["79333786 : Data Type {OE_DT}"] {
        DataTypeID = "79333786..."
        Description = "Illuminance of light"
    }

    class SDT_LUX["lux : Specific Data Type {OE_SDT}"] {
        DataTypeID = "79333786..."
        DefinedVendorID = "00010000"
        Name = "lux"
    }

    class PDT_LUX["lux : Primitive Data Type {OE_PDT}"] {
        DataTypeID = "79333786..."
        Base_DataTypeID = "8aa01859..."
        NotationID = "NULL"
    }

    class VNR_POS_INT["0fab8ba0 : Value Notation Rule {OE_VNR}"] {
        NotationID = "0fab8ba0..."
        Rule = "^(?:0|[1-9]\\d*)$"
    }

    class DT_INT["8aa01859 : Data Type {OE_DT}"] {
        DataTypeID = "8aa01859..."
    }

    class BDT_INT["Integer : Base Data Type {OE_BDT}"] {
        DataTypeID = "8aa01859..."
        Name = "Integer"
    }

    class PS_GAIN["GainMode : Parameter Spec {OE_PS}"] {
        ItemID = "892e3f6f..."
        Name = "GainMode"
        DataTypeID = "5201fa10..."
    }

    class DT_GAIN["5201fa10 : Data Type {OE_DT}"] {
        DataTypeID = "5201fa10..."
        Description = "Gain Mode for TSL2561"
    }

    class SDT_GAIN["GainMode : Specific Data Type {OE_SDT}"] {
        DataTypeID = "5201fa10..."
        DefinedVendorID = "00010000"
        Name = "GainMode"
    }

    class EDT_GAIN["GainMode : Enumerated Data Type {OE_EDT}"] {
        DataTypeID = "5201fa10..."
    }

    class EDTI_GAIN1["Gain1 : Enum Item {OE_EDTI}"] {
        Name = "Gain1"
        Description = "Gain mode : x 1"
    }

    class EDTI_GAIN16["Gain16 : Enum Item {OE_EDTI}"] {
        Name = "Gain16"
        Description = "Gain mode : x 16"
    }

    %% ==========================================
    %% 意味的リンク定義
    %% ==========================================

    %% ベンダー・製品・デバイス種別
    ORG_SEEED -- V_SEEED : R1 [is / may be]
    V_SEEED -- PD_TSL : R2 [provide / is provided by]
    PD_TSL <|-- TPD_TSL : R5 (is-a)
    DK_LIGHT -- DKIPD_TSL : R3 [is real module for]
    DK_LIGHT -- DIS_ILL : R7 [refer as kind of]

    %% KEX ベンダー (R1) と、ID桁ズレ(0x00001000 vs 0x00010000)の対応注記
    ORG_KEX -- V_KEX : R1 [is / may be]
    V_KEX .. DDS_TSL : R17 (ID表記差)
    V_KEX .. ITS_ILL : R13 (ID表記差)
    V_KEX .. ITS_GAIN : R13 (ID表記差)
    V_KEX .. SDT_LUX : R22 (ID表記差)
    V_KEX .. SDT_GAIN : R22 (ID表記差)

    %% R16: Product と DDS の関連クラス接続
    PD_TSL .. DKIPD_TSL : R16 [is operation spec]
    DDS_TSL .. DKIPD_TSL : R16 [is operated via]

    %% R8: DDS と DIS の関連クラス接続
    DDS_TSL .. ITDDS_ILL : R8 [is detail of]
    DIS_ILL .. ITDDS_ILL : R8 [use as part of]

    %% 観測項目 Illuminance の Is-a 階層 (R11, R14)
    ITS_ILL <|-- DIS_ILL : R11 (is-a)
    DIS_ILL <|-- DOIS_ILL : R14 (is-a)

    %% 設定項目 GainMode の Is-a 階層 (R11) と R9 関連クラス接続
    ITS_GAIN <|-- CIS_GAIN : R11 (is-a)
    DIS_ILL .. CFS_GAIN : R9 [configure]
    CIS_GAIN .. CFS_GAIN : R9 [is target of]

    %% パラメータ仕様 (R12) とデータ型 (R23)
    ITS_ILL -- PS_INTENSITY : R12 [is accompanied by]
    PS_INTENSITY -- DT_LUX : R23 [is data type of]

    ITS_GAIN -- PS_GAIN : R12 [is accompanied by]
    PS_GAIN -- DT_GAIN : R23 [is data type of]

    %% lux データ型階層 (R20, R21, R26)
    DT_LUX <|-- SDT_LUX : R20 (is-a)
    SDT_LUX <|-- PDT_LUX : R21 (is-a)
    PDT_LUX -- DT_INT : R26 [is base data type of]
    DT_INT <|-- BDT_INT : R20 (is-a)

    %% GainMode 列挙型階層 (R20, R21, R25)
    DT_GAIN <|-- SDT_GAIN : R20 (is-a)
    SDT_GAIN <|-- EDT_GAIN : R21 (is-a)
    EDT_GAIN -- EDTI_GAIN1 : R25 [have]
    EDT_GAIN -- EDTI_GAIN16 : R25 [have]

    %% ==========================================
    %% スタイル色分け（出典ファイル別）
    %% 白：2026-04-27ベース / 薄青：2026-10-19拡張 / 薄緑：2026-10-27サンプル
    %% ==========================================
    style ORG_SEEED fill:#ffffff,stroke:#333
    style V_SEEED fill:#ffffff,stroke:#333
    style DT_INT fill:#ffffff,stroke:#333
    style BDT_INT fill:#ffffff,stroke:#333

    style ORG_KEX fill:#eef6ff,stroke:#2b6cb0
    style V_KEX fill:#eef6ff,stroke:#2b6cb0
    style PD_TSL fill:#eef6ff,stroke:#2b6cb0
    style TPD_TSL fill:#eef6ff,stroke:#2b6cb0
    style DK_LIGHT fill:#eef6ff,stroke:#2b6cb0

    style DKIPD_TSL fill:#f0fdf4,stroke:#15803d
    style DDS_TSL fill:#f0fdf4,stroke:#15803d
    style ITDDS_ILL fill:#f0fdf4,stroke:#15803d
    style ITS_ILL fill:#f0fdf4,stroke:#15803d
    style DIS_ILL fill:#f0fdf4,stroke:#15803d
    style DOIS_ILL fill:#f0fdf4,stroke:#15803d
    style CFS_GAIN fill:#f0fdf4,stroke:#15803d
    style ITS_GAIN fill:#f0fdf4,stroke:#15803d
    style CIS_GAIN fill:#f0fdf4,stroke:#15803d
    style PS_INTENSITY fill:#f0fdf4,stroke:#15803d
    style DT_LUX fill:#f0fdf4,stroke:#15803d
    style SDT_LUX fill:#f0fdf4,stroke:#15803d
    style PDT_LUX fill:#f0fdf4,stroke:#15803d
    style VNR_POS_INT fill:#f0fdf4,stroke:#15803d
    style PS_GAIN fill:#f0fdf4,stroke:#15803d
    style DT_GAIN fill:#f0fdf4,stroke:#15803d
    style SDT_GAIN fill:#f0fdf4,stroke:#15803d
    style EDT_GAIN fill:#f0fdf4,stroke:#15803d
    style EDTI_GAIN1 fill:#f0fdf4,stroke:#15803d
    style EDTI_GAIN16 fill:#f0fdf4,stroke:#15803d
```