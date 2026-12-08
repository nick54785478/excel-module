# Excel 企業級核心與物料清單 (BOM) 處理模組

[![Java](https://img.shields.io/badge/Java-22%20%7C%2021%2B-orange.svg)](https://adoptium.net/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.2-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Architecture](https://img.shields.io/badge/Architecture-DDD%20%7C%20Clean%20%7C%20Hexagonal-blue.svg)](#2-架構總覽與引擎選型)
[![Engines](https://img.shields.io/badge/Engines-FastExcel%200.20.2%20%7C%20POI%205.5.1%20%7C%20JXLS%203.2.0-purple.svg)](#22-三大引擎選型指南)
[![Rule Engine](https://img.shields.io/badge/Rule%20Engine-EasyRules%204.1.0-red.svg)](https://github.com/j-easy/easy-rules)
[![Tests](https://img.shields.io/badge/Tests-325%20Passed-success.svg)](#5-核心技術棧與品質保證)

> 企業級高性能 Excel 處理與製造業多階 BOM 匯出模組。嚴格遵循 **DDD**、**Clean Architecture** 與 **六角形架構 (Ports & Adapters)**，整合三種試算表引擎（FastExcel / Apache POI / JXLS 3.x），涵蓋百萬級 $O(1)$ 串流、平行分片 ZIP 打包、宣告式物件映射、EasyRules 規則檢核與錯誤回標、以及非同步長任務追蹤。

**快速導覽**：[快速開始](#1-快速開始) · [架構與引擎選型](#2-架構總覽與引擎選型) · [七大核心子模組](#3-七大核心子模組) · [文件索引中心](#4-文件索引中心) · [技術棧與品質保證](#5-核心技術棧與品質保證)

---

## 1. 快速開始

### 啟動與測試

```bash
# 啟動服務 (預設內建 H2 資料庫，自動預載 2,000 筆物料主檔與 25 筆 BOM 測試資料)
./mvnw spring-boot:run

# 執行全套單元與整合測試 (325 tests)
./mvnw clean test
```

### 常用互動端點

* **Swagger UI**：`http://localhost:8080/swagger-ui.html`
* **OpenAPI 3.0 JSON**：`http://localhost:8080/v3/api-docs`
* **快速驗證（一鍵下載無人機多階 BOM 報表）**：
  ```bash
  curl -i "http://localhost:8080/api/v1/bom/excel?parentMaterialCode=MAT-FG-001" -O -J
  ```
  > 完整 cURL 指令大全、Postman 集合與各情境實測步驟，請見 👉 [API 測試手冊 (`doc/test/README.md`)](doc/test/README.md)

### 核心組態開關 (`src/main/resources/application.properties`)

```properties
# 底層讀寫引擎熱切換：FAST_EXCEL (預設，極速串流) | APACHE_POI (進階樣式、公式與安全防護)
excel.engine=FAST_EXCEL

# @TrackExcelTask 非同步長任務追蹤與檔案落盤開關 (預設 true；false 時零 AOP/DB 開銷)
excel.task.enabled=true
```

---

## 2. 架構總覽與引擎選型

### 2.1 六角形分層架構

```mermaid
flowchart LR
    P["Presentation Layer<br/>Controllers / @ValidateExcel<br/>Resource & ACL Assembler"]
    A["Application Layer<br/>Inbound Ports (UseCases)<br/>CQRS Services / SPI<br/>Outbound Ports (*Port)"]
    D["Domain Layer<br/>Pure Java / Zero Lombok<br/>Material & Bom Aggregates"]
    I["Infrastructure Layer<br/>Outbound Adapters (*Adapter)<br/>FastExcel / POI / JXLS / EasyRules / JPA"]
    C["Configuration Layer<br/>@Configuration Bean Wiring"]

    P --> A
    A --> D
    I -. 實作 Port .-> A
    C -. 集中裝配 .-> A
    C -. 集中裝配 .-> I
```

> 詳細分層契約、設計決策與演進藍圖，請見 👉 [模組總體架構設計 (`doc/design/architecture-design.md`)](doc/design/architecture-design.md)

### 2.2 三大引擎選型指南

| 引擎 | 核心定位 | 記憶體模型 | 適用場景 |
| :--- | :--- | :--- | :--- |
| **FastExcel 0.20.2** *(預設)* | 極速串流讀寫 (StAX) | 常數級 $O(1)$ | 百萬級明細資料匯出、高併發低延遲 API、大檔分片 ZIP 打包 |
| **Apache POI 5.5.1** | 全功能報表引擎 (SXSSF / SAX) | 滑動視窗暫存沖刷 | 動態 `=SUM(...)` 公式、跨欄合併、密碼保護、頁首頁尾與視覺化錯誤回標 |
| **JXLS 3.2.0** | 宣告式範本引擎 (WYSIWYG) | 範本渲染 + JEXL 沙箱 | 複雜視覺排版、企業 Logo/圖表、由業務端維護 `.xlsx` 範本（0 程式碼變更） |

### 2.3 專案核心目錄結構

```text
excel-module/
├── doc/                          # 完整設計文件、維護手冊、測試指引與 .xlsx 測試範本
│   ├── design/                   # 架構總綱與七大維度專題設計文件
│   ├── maintenance/              # 開發與維運操作手冊
│   ├── template/                 # 測試用業務與 JXLS 範本檔案 (.xlsx)
│   └── test/                     # API 測試指引、OpenAPI YAML 與 Postman Collection
└── src/main/java/com/example/demo/
    ├── domain/                   # 【領域層】純 Java、無 Lombok (bom/, material/)
    ├── application/              # 【應用層】annotation/, port/in/, port/out/, service/, shared/, assembler/
    ├── infrastructure/           # 【基礎設施層】adapter/, engine/, persistence/, report/, template/, validator/, aspect/
    ├── presentation/             # 【表現層】controller/, resource/, assembler/, aspect/, resolver/, exception/
    └── config/                   # 【配置層】全域 Bean 裝配與引擎/開關配置
```

---

## 3. 七大核心子模組

專案依 **DDD 垂直切片**劃分為七大對稱子模組，每個子模組在各分層皆有獨立命名空間：

| 子模組 | 核心能力 | 關鍵端點 / 標註 | 設計文件 | 測試指引 |
| :---: | :--- | :--- | :---: | :---: |
| **`core`** | 雙引擎熱切換、$O(1)$ 大數據串流讀寫、Record/POJO 宣告式映射與自動工作表路由 | `/api/v1/excel`<br>`/api/v1/excel/bean-mapping`<br>`@ExcelSheet`, `@ExcelColumn` | [串流處理](doc/design/streaming-processing.md)<br>[物件映射](doc/design/declarative-bean-mapping.md) | [映射指引](doc/test/declarative_bean_mapping_guide.md) |
| **`bom`** | 製造業多階 BOM 樹狀遞迴展開、單階用量匯總、物料主檔三合一匯出與成本卷算 | `/api/v1/bom/excel`<br>`/api/v1/excel/material-bom` | [BOM 聚合設計](doc/design/material_bom_aggregate_design.md) | [API 手冊](doc/test/README.md) |
| **`parallel`** | 模式 A 多緒查 DB 背壓管線 + 模式 B 多活頁簿平行產製與 ZIP 串流壓縮（突破 104 萬列限制） | `/api/v1/excel/parallel/pipeline/stream`<br>`/api/v1/excel/parallel/partition/zip/stream` | [高並發架構](doc/design/thread-safety-and-concurrency.md)<br>[輸出埠對比](doc/design/excel-writer-vs-partition-writer-comparison.md) | [平行分片指引](doc/test/parallel_and_partition_export_testing_guide.md) |
| **`report`** | 報表裝飾策略工廠 SPI、合計列與動態 SUM 公式、跨欄合併、工作表密碼與列印機密標籤 | `/api/v1/excel/reports/{reportKey}/export`<br>`ExcelReportDecoratorStrategy` | [報表樣式與安全](doc/design/template-styles-and-security.md) | [報表安全指引](doc/test/template_styles_and_security_testing_guide.md) |
| **`task`** | 宣告式 AOP 長任務追蹤、SpEL 動態檔名、ThreadLocal 進度累計、`REQUIRES_NEW` 持久化與檔案落盤下載 | `/api/v1/excel/tasks/{taskId}/progress`<br>`/api/v1/excel/tasks/{taskId}/download`<br>`@TrackExcelTask` | [長任務追蹤](doc/design/annotation-driven-task-tracking.md) | [長任務指引](doc/test/annotation_driven_task_testing_guide.md) |
| **`template`** | JXLS 3.x 所見即所得渲染、JEXL 沙箱防 CVE、動態欄位映射、模型自定義工廠與 DB-First 範本 CRUD | `/api/v1/excel/templates`<br>`/api/v1/excel/templates/{key}/stream`<br>`ExcelTemplateModelCustomizer` | [JXLS 總覽](doc/design/jxls-template-export.md) | [範本匯出指引](doc/test/excel_template_export_testing_guide.md)<br>[動態映射指引](doc/test/jxls_dynamic_field_mapping_testing_guide.md) |
| **`validation`** | EasyRules 非短路全量規則檢核、AOP 前置守衛與視覺化「錯誤回標檔」（淡紅底深紅字 + 錯誤原因欄） | `/api/v1/excel/validation/{key}/feedback`<br>`@ValidateExcel`, `@ValidatedExcelData` | [客製檢核與回標](doc/design/custom-validation-and-error-feedback.md) | [檢核回標指引](doc/test/custom_validation_testing_guide.md) |

---

## 4. 文件索引中心

本專案將所有細節拆分至 `doc/` 目錄，可依閱讀目的快速直達：

### 4.1 架構與專題設計 (`doc/design/`)

* **全域總綱**：[Excel 模組總體架構設計與演進藍圖](doc/design/architecture-design.md)

| 主題維度 | 入口主文件 | 深入專題子文件 |
| :--- | :--- | :--- |
| **領域模型 (DDD)** | [Material 與 BOM 聚合設計](doc/design/material_bom_aggregate_design.md) | [01 聚合根與實體](doc/design/material-bom-aggregate/01-domain-aggregates-and-entities.md) · [02 六角埠與持久化](doc/design/material-bom-aggregate/02-hexagonal-ports-and-persistence.md) |
| **維度一：物件映射** | [宣告式物件映射總覽](doc/design/declarative-bean-mapping.md) | [01 反射快取與轉換器](doc/design/declarative-bean-mapping/01-reflection-cache-and-converters.md) · [02 Ports 與 REST 綁定](doc/design/declarative-bean-mapping/02-ports-usecases-and-rest-binding.md) · [03 模型自動註冊表](doc/design/declarative-bean-mapping/03-sheet-model-registry.md) |
| **維度二：檢核回標** | [客製檢核與錯誤回標總覽](doc/design/custom-validation-and-error-feedback.md) | [01 EasyRules 管線](doc/design/custom-validation-and-error-feedback/01-easyrules-validation-pipeline.md) · [02 錯誤回標與防衛切面](doc/design/custom-validation-and-error-feedback/02-error-marked-excel-and-guard-aspect.md) |
| **維度三：大數據串流** | [常數級記憶體串流處理](doc/design/streaming-processing.md) | [01 串流寫出與 Flush](doc/design/streaming-processing/01-streaming-write-and-memory-flush.md) · [02 串流讀取與分塊消費](doc/design/streaming-processing/02-streaming-read-and-chunk-consumer.md) |
| **維度四：長任務追蹤** | [宣告式長任務追蹤總覽](doc/design/annotation-driven-task-tracking.md) | [01 AOP 與上下文保護](doc/design/annotation-driven-task-tracking/01-aop-lifecycle-and-context-protection.md) · [02 持久化與前端輪詢](doc/design/annotation-driven-task-tracking/02-persistence-api-and-frontend-lifecycle.md) |
| **維度五：樣式與安全** | [報表樣式、公式與安全防護](doc/design/template-styles-and-security.md) | [01 底層樣式與防護規範](doc/design/template-styles-and-security/01-engine-styles-and-protection.md) · [02 報表裝飾策略工廠](doc/design/template-styles-and-security/02-customizable-report-decorator.md) |
| **維度六：高並發分片** | [高並發與執行緒安全架構](doc/design/thread-safety-and-concurrency.md) | [01 執行緒安全與棧隔離](doc/design/thread-safety-and-concurrency/01-thread-safety-analysis-and-stack-confinement.md) · [02 生產者管線與 ZIP 分片](doc/design/thread-safety-and-concurrency/02-producer-consumer-and-multithread-zip-partition.md) · [寫入輸出埠選型對比](doc/design/excel-writer-vs-partition-writer-comparison.md) |
| **維度七：JXLS 範本** | [JXLS 宣告式範本總覽](doc/design/jxls-template-export.md) | [01 語法與 JEXL 沙箱](doc/design/jxls-template-export/01-jxls-template-syntax-and-engine.md) · [02 六角架構與自定義工廠](doc/design/jxls-template-export/02-hexagonal-architecture-and-ports.md) · [03 領域聚合範本](doc/design/jxls-template-export/03-domain-aggregate-jxls-templates.md) · [04 欄位動態映射](doc/design/jxls-template-export/04-dynamic-field-mapping-engine.md) · [05 動態範本裝飾](doc/design/jxls-template-export/05-dynamic-template-decorator.md) · [06 範本 DB CRUD 維護](doc/design/jxls-template-export/06-excel-template-management-crud.md) |

### 4.2 開發與維護手冊 (`doc/maintenance/`)

* [宣告式物件映射開發與維護手冊](doc/maintenance/declarative-bean-mapping-manual.md)
* [客製驗證與錯誤回標使用維護手冊](doc/maintenance/custom-validation-and-error-feedback-manual.md)

### 4.3 API 測試指引與範本資產 (`doc/test/` & `doc/template/`)

* **總入口**：[API 測試手冊與測試矩陣 (`doc/test/README.md`)](doc/test/README.md) · [測試範本清單與結構說明 (`doc/template/README.md`)](doc/template/README.md)
* **匯入資產**：[OpenAPI 3.0 規格 (`openapi_specification.yaml`)](doc/test/openapi_specification.yaml) · [Postman 測試集合 (`excel_bom_module_postman_collection.json`)](doc/test/excel_bom_module_postman_collection.json)
* **專題測試指引**：
  [物件映射](doc/test/declarative_bean_mapping_guide.md) · [客製檢核與回標](doc/test/custom_validation_testing_guide.md) · [長任務追蹤](doc/test/annotation_driven_task_testing_guide.md) · [報表樣式與安全](doc/test/template_styles_and_security_testing_guide.md) · [平行管線與 ZIP 分片](doc/test/parallel_and_partition_export_testing_guide.md) · [JXLS 範本匯出](doc/test/excel_template_export_testing_guide.md) · [JXLS 欄位動態映射](doc/test/jxls_dynamic_field_mapping_testing_guide.md)

---

## 5. 核心技術棧與品質保證

| 類別 | 技術選型 |
| :--- | :--- |
| **語言與框架** | Java 22 / 21+ (Records & Pattern Matching) · Spring Boot 4.1.2 · Spring AOP & SpEL |
| **Excel 引擎** | FastExcel 0.20.2 · Apache POI 5.5.1 (SXSSF / SAX) · JXLS 3.2.0 (JEXL Sandbox) |
| **檢核與規則** | EasyRules 4.1.0 · Jakarta Bean Validation (Hibernate Validator) |
| **持久化與文件** | Spring Data JPA / Hibernate (H2 / MySQL 9.7) · SpringDoc OpenAPI 3.1.1 |

### 開發與測試規範

* **架構紀律**：遵循 [`.agents/AGENTS.md`](.agents/AGENTS.md) —— 領域層維持純 Java 且禁用 Lombok；Port 介面嚴禁傳遞框架物件；Resource/DTO 維持純資料載體並透過 Assembler 轉換；命名嚴守 `*UseCase`、`*Port`、`*Adapter`、`*CommandService`/`*QueryService`。
* **自動化驗證**：所有 UseCase 與關鍵基礎設施適配器皆具備 BDD Gherkin（`Feature / Scenario / Given-When-Then`）單元與整合測試，目前 **325/325 全數通過 (`BUILD SUCCESS`)**。
