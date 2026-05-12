```mermaid
erDiagram
    %% Relationships
    USERS ||--o{ DATA : "has (결제/증빙 내역)"
    USERS ||--o{ REPORTS : "has (세금 리포트)"
    USERS ||--o{ BIZ_HISTORY : "tracks (상태/과세유형 변경 이력)"
    
    %% Tables
    USERS {
        VARCHAR(12) b_id PK "사업자등록번호"
        VARCHAR(255) nm "상호명"
        ENUM tax_type "과세유형 (GENERAL/SIMPLIFIED)"
        DATE tax_type_change_dt "과세유형 전환일자"
        VARCHAR(10) ind_cd "업종코드"
        VARCHAR(255) ind_nm "업종명"
        DATE end_dt "폐업일"
        ENUM b_stt "영업상태 (CONTINUED/TEMP_CLOSED/CLOSED)"
        DATETIME created_at ""
        DATETIME updated_at ""
    }

    TAX_RATE {
        VARCHAR(10) ind_cd PK "업종코드"
        VARCHAR(4) target_year PK "귀속연도"
        VARCHAR(10) ind_nm "업종명"
        DECIMAL vat_rt "업종별 부가가치율"
        DECIMAL exp_rt "단순경비율"
        DATETIME created_at ""
        DATETIME updated_at ""
    }

    DATA {
        BIGINT data_id PK ""
        VARCHAR(12) b_id FK "사업자등록번호"
        ENUM data_type "데이터 유형 (SALES/PURCHASE)"
        ENUM data_method "증빙자료 유형 (INVOICE/CARD/RECEIPT/CASH)"
        BOOLEAN is_e "전자발행 여부"
        BOOLEAN is_mod "수정 여부"
        VARCHAR(20) card_num "카드번호"
        VARCHAR(12) vendor_id "거래처 사업자번호"
        DATE trans_dt "거래일자"
        DECIMAL net_value "공급가액"
        DECIMAL vat_value "부가세액"
        DECIMAL total_price "공급대가"
        DATETIME created_at ""
        DATETIME updated_at ""
    }

    REPORTS {
        BIGINT report_id PK ""
        VARCHAR(12) b_id FK "사업자등록번호"
        ENUM report_type "신고 유형 (VAT/CIT)"
        ENUM period_type "월간 또는 누적 (MONTHLY/ACCUMULATED)"
        VARCHAR(50) period_target "YYYY-MM"
        DECIMAL tax_result "예상세액"
        JSON tax_calc "계산 근거"
        DATETIME created_at ""
        DATETIME updated_at ""
    }

    BIZ_HISTORY {
        BIGINT h_id PK ""
        VARCHAR(12) b_id FK "사업자등록번호"
        ENUM b_stt "사업 상태"
        ENUM tax_type "부가가치세 신고유형"
        DATE tax_type_change_dt "과세유형 전환일자"
        DATE tax_type_end_dt "해당 유형 종료일"
        DATE end_dt "폐업일"
    }

    batch_requests {
        BIGINT request_id PK ""
        VARCHAR(255) job_name "실행할 Job 이름"
        VARCHAR(255) file_name "파일명"
        TEXT file_data "파일데이터"
        TEXT job_parameters "Job 파라미터 (JSON)"
        ENUM status "상태 (READY/PROCESSING/COMPLETED/FAILED)"
        DATETIME created_at ""
        DATETIME updated_at ""
    }
```
