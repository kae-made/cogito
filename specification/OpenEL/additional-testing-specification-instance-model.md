```mermaid
classDiagram
    direction LR

    %% ==========================================
    %% 1. 組織 & ベンダー（3ペア = 6インスタンス）
    %% ==========================================
    class ORG_KEX["KEX : Organization {OE_ORG}"] {
        Name = "Knowledge and Experience"
        ShortName = "KEX"
    }
    class V_KEX["0x00001000 : Vendor {OE_V}"] {
        VendorID = "0x00001000"
        ShortName = "KEX"
    }

    class ORG_V1["V1 : Organization {OE_ORG}"] {
        Name = "Tester1 for Specification Validation"
        ShortName = "V1"
    }
    class V_V1["0x00001001 : Vendor {OE_V}"] {
        VendorID = "0x00001001"
        ShortName = "V1"
    }

    class ORG_V2["V2 : Organization {OE_ORG}"] {
        Name = "Tester2 for Specification Validation"
        ShortName = "V2"
    }
    class V_V2["0x00001002 : Vendor {OE_V}"] {
        VendorID = "0x00001002"
        ShortName = "V2"
    }

    %% ==========================================
    %% 2. デバイス種別 & 単体製品（TSL2561, LEGO Motor）
    %% ==========================================
    class DK_LIGHT["0x00001000 : Device Kind {OE_DK}"] {
        Name = "Light Sensor"
        No = 1000
    }

    class PD_TSL["0x00001000 : Product {OE_PD}"] {
        ProductName = "TSL2561"
        VendorID = "0x0000000E"
    }
    class TPD_TSL["TSL2561 : Top Product {OE_TPD}"]

    class PD_LMOTOR["0x00010001 : Product {OE_PD}"] {
        ProductName = "LEGO Motor"
        VendorID = "0x00000009"
    }
    class TPD_LMOTOR["LEGO Motor : Top Product {OE_TPD}"]

    %% ==========================================
    %% 3. Case 2 製品構成（複合モーター & 2子部品 = 8インスタンス）
    %% ==========================================
    class PD_M_ANG["0x00020001 : Product {OE_PD}"] {
        ProductName = "LEGO Motor with Rotate Angle Sensor"
    }
    class TPD_M_ANG["0x00020001 : Top Product {OE_TPD}"]

    class PD_SUB_M["0x00020002 : Product {OE_PD}"] {
        ProductName = "Motor in LEGO Motor..."
    }
    class CPD_SUB_M["0x00020002 : Child Product {OE_CPD}"]
    class AIPD_SUB_M["0x00020001-0x00020002 : Assembly {OE_AIPD}"]

    class PD_SUB_A["0x00020003 : Product {OE_PD}"] {
        ProductName = "Angle Sensor in LEGO Motor..."
    }
    class CPD_SUB_A["0x00020003 : Child Product {OE_CPD}"]
    class AIPD_SUB_A["0x00020001-0x00020003 : Assembly {OE_AIPD}"]

    %% ==========================================
    %% 4. Case 3 製品構成（EV3 Port A/B/C = 9インスタンス）
    %% ==========================================
    class EXT_EV3["0x00000001 : Product {OE_PD} (外部)"] {
        ProductName = "EV3"
    }

    class PD_PA["0x00030001 : Product {OE_PD}"] {
        ProductName = "LEGO Motor Port A"
    }
    class CPD_PA["Port A : Child Product {OE_CPD}"]
    class AIPD_PA["EV3-PortA : Assembly {OE_AIPD}"]

    class PD_PB["0x00030002 : Product {OE_PD}"] {
        ProductName = "LEGO Motor Port B"
    }
    class CPD_PB["Port B : Child Product {OE_CPD}"]
    class AIPD_PB["EV3-PortB : Assembly {OE_AIPD}"]

    class PD_PC["0x00030003 : Product {OE_PD}"] {
        ProductName = "LEGO Motor Port C"
    }
    class CPD_PC["Port C : Child Product {OE_CPD}"]
    class AIPD_PC["EV3-PortC : Assembly {OE_AIPD}"]

    %% ==========================================
    %% 意味的リンク定義
    %% ==========================================

    %% 組織 - ベンダー (R1)
    ORG_KEX -- V_KEX : R1
    ORG_V1 -- V_V1 : R1
    ORG_V2 -- V_V2 : R1

    %% 単体 Top Product (R5)
    PD_TSL <|-- TPD_TSL : R5
    PD_LMOTOR <|-- TPD_LMOTOR : R5

    %% Case 2 親子構成 (R4, R5, R6)
    PD_M_ANG <|-- TPD_M_ANG : R5
    PD_SUB_M <|-- CPD_SUB_M : R5
    PD_M_ANG .. AIPD_SUB_M : R4
    PD_SUB_M .. AIPD_SUB_M : R4
    CPD_SUB_M -- AIPD_SUB_M : R6

    PD_SUB_A <|-- CPD_SUB_A : R5
    PD_M_ANG .. AIPD_SUB_A : R4
    PD_SUB_A .. AIPD_SUB_A : R4
    CPD_SUB_A -- AIPD_SUB_A : R6

    %% Case 3 親子構成 (R4, R5, R6)
    PD_PA <|-- CPD_PA : R5
    EXT_EV3 .. AIPD_PA : R4
    PD_PA .. AIPD_PA : R4
    CPD_PA -- AIPD_PA : R6

    PD_PB <|-- CPD_PB : R5
    EXT_EV3 .. AIPD_PB : R4
    PD_PB .. AIPD_PB : R4
    CPD_PB -- AIPD_PB : R6

    PD_PC <|-- CPD_PC : R5
    EXT_EV3 .. AIPD_PC : R4
    PD_PC .. AIPD_PC : R4
    CPD_PC -- AIPD_PC : R6

    %% ==========================================
    %% スタイル設定
    %% ==========================================
    style EXT_EV3 fill:#f3f4f6,stroke:#6b7280,stroke-dasharray: 4 4
```