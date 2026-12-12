# 📊 Enterprise NLQ Assistant
Enterprise NLQ là hệ thống truy vấn dữ liệu doanh nghiệp bằng ngôn ngữ tự nhiên. Người dùng đặt câu hỏi trong giao diện Chrome Extension; backend NestJS tìm schema phù hợp bằng vector search, dùng Gemini để sinh SQL PostgreSQL, kiểm tra SQL bằng guardrails và trả kết quả kèm nhận xét AI cùng biểu đồ.
![alt text](image.png)

## ✨ Tính năng chính

| Mã | Tính năng | Mô tả |
|---|---|---|
| **FR-01** | **Text-to-SQL** | Nhận chuỗi văn bản, phân tích thực thể và trả về JSON gồm `sql_query`, `chart_type`, `explanation`. |
| **FR-02** | **Trực quan hóa tự động** | Tự động chọn Pie Chart (tỷ trọng), Line Chart (chuỗi thời gian), Bar Chart (so sánh) và render qua Apache ECharts. |
| **FR-03** | **Contextual Drill-down** | Duy trì ngữ cảnh hội thoại (Redis/session) để hỏi đáp đào sâu, tự động JOIN hoặc thêm WHERE. |
| **FR-04** | **Semantic Schema Search** | Nhúng câu hỏi thành vector, so khớp với schema trong PostgreSQL (pgvector) để lấy DDL bảng liên quan. |
| **FR-05** | **Business Glossary** | Gắn định nghĩa nội bộ (VD: "Khách hàng VIP") vào System Prompt để AI tính toán chuẩn xác. |
| **FR-06** | **Báo cáo tự động** | Ghim truy vấn, thiết lập CronJob, tự động phân tích bất thường (Anomaly Detection) và gửi email báo cáo. |

### 🔒 Tính năng bảo mật

- **SQL Guardrails**: Sử dụng AST Parser phân tích cây cú pháp, chặn **100%** các lệnh `DROP`, `DELETE`, `UPDATE`.
- **Read-only Access**: Backend chỉ kết nối Business Schema bằng tài khoản có duy nhất quyền `SELECT`.
- **Auto LIMIT**: Tự động thêm `LIMIT 100` vào mọi câu SQL trước khi thực thi để bảo vệ RAM.
- **RBAC**: Phân quyền theo `role_code` (ADMIN, SALES, HR...) để chặn truy xuất schema không thuộc thẩm quyền.

---

## 🏗️ Kiến trúc hệ thống

Hệ thống được thiết kế theo **Microservices / Modular Monolith** với 3 lớp phân tách rõ ràng:

```
┌─────────────────┐     ┌──────────────────────────────────────┐     ┌─────────────────┐
│   NGƯỜI DÙNG    │────▶│         NestJS API (Modular)         │────▶│  DỊCH VỤ NGOÀI  │
│  & GIAO DIỆN    │     │  ┌─────────────────────────────────┐ │     │  & CSDL         │
│                 │     │  │         Orchestrator            │ │     │                 │
│ Chrome Extension│◀────│  │  (Điều phối chính)              │ │     │ Google Gemini   │
│ (React+TS)      │     │  └──┬────┬────┬────┬────┬────┬─────┘ │     │ (Embeddings)    │
│                 │     │     │    │    │    │    │    │       │     │                 │
│ Web Portal      │     │  ┌──▼┐┌──▼─┐┌─▼──┐┌▼───┐┌▼──┐┌▼────┐ │     │ Google Gemini   │
│                 │     │  │Vec││AI  ││SQL ││DB  ││Rep││Chat │ │     │ (Text-to-SQL)   │
│                 │     │  │tor││Svc ││Grd ││Svc ││Gen││Ops  │ │     │                 │
│                 │     │  └──┘└───┘└────┘└────┘└───┘└─────┘ │     │ Core PostgreSQL │
│                 │     │  ┌─────────────────────────────────┐ │     │ (System Schema) │
│                 │     │  │        Cron Scheduler           │ │     │                 │
│                 │     │  └─────────────────────────────────┘ │     │ Business        │
└─────────────────┘     └──────────────────────────────────────┘     │ PostgreSQL      │
                                                                      │ (Read Replica)  │
                                                                      │                 │
                                                                      │ Brevo Email API │
                                                                      └─────────────────┘

```

### Luồng xử lý AI (5 bước an toàn)

1. **Trích xuất ngữ cảnh** — Vector Search tìm bảng/cột liên quan trong Schema Metadata.
2. **Điều phối Prompt** — Tổng hợp ngữ cảnh + Business Glossary + câu hỏi thành Prompt hoàn chỉnh.
3. **LLM Generation** — Gemini trả về JSON: SQL hợp lệ + cấu hình biểu đồ + giải thích logic.
4. **Kiểm duyệt an toàn** — AST Parser chặn DDL/DML (trừ SELECT), tự động thêm LIMIT.
5. **Thực thi & Hiển thị** — Chạy trên Read-Replica DB, trả dữ liệu về Frontend vẽ biểu đồ.

---

## 🛠️ Công nghệ sử dụng

| Phân lớp | Công nghệ | Lý do lựa chọn |
|---|---|---|
| **Frontend & Visualization** | React.js, TailwindCSS, Apache ECharts | Render biểu đồ động linh hoạt, tương tác mượt mà |
| **Backend Core** | NestJS (Node.js) | Chuẩn doanh nghiệp, hỗ trợ DI và tích hợp bảo mật |
| **AI & LLM Engine** | Gemini 1.5 API | Tốc độ nhanh, hỗ trợ xuất dữ liệu cấu trúc tốt |
| **Vector Indexing & DB** | PostgreSQL, pgvector | Lưu trữ Schema và vector embeddings cho Semantic Search |
| **Security / Validator** | node-sql-parser / JSQLParser | Phân tích AST, chặn SQL Injection và lệnh cập nhật |
| **Queue Management** | Redis BullMQ | Xử lý bất đồng bộ, tránh nghẽn DB và Rate Limit LLM |
| **Email Service** | Brevo Email API | Gửi báo cáo tự động qua email nội bộ |

---
## 🗄️ Thiết kế dữ liệu

Hệ thống sử dụng PostgreSQL với **2 Schema tách biệt**:

### System Schema (Backend Read/Write)
| Bảng | Mô tả |
|---|---|
| `users` | Quản lý người dùng và phân quyền RBAC |
| `schema_metadata` | Lưu cấu trúc CSDL + vector embeddings cho RAG |
| `business_glossary` | Từ điển nghiệp vụ nội bộ |
| `audit_logs` | Nhật ký truy vấn & cảnh báo bảo mật |
| `saved_reports` | Báo cáo đã ghim & cấu hình CronJob |

### Business Schema (Read-Only)
Mô phỏng phân hệ Quản lý Bán hàng - E-commerce:
- `customers` — Khách hàng
- `categories` — Danh mục
- `products` — Sản phẩm
- `orders` — Đơn hàng
- `order_items` — Chi tiết đơn hàng

---

## 📡 API Endpoints 

| Method | Endpoint | Mô tả |
|---|---|---|
| `POST` | `/api/query` | Gửi câu hỏi NLQ, nhận SQL + chart config |
| `GET` | `/api/query/:id` | Lấy kết quả truy vấn theo ID |
| `POST` | `/api/reports` | Tạo báo cáo mới (ghim) |
| `GET` | `/api/reports` | Danh sách báo cáo của user |
| `PATCH` | `/api/reports/:id/schedule` | Cấu hình CronJob gửi báo cáo |
| `GET` | `/api/glossary` | Danh sách thuật ngữ nghiệp vụ |
| `GET` | `/api/audit-logs` | Nhật ký truy vấn (ADMIN only) |


## 🔐 Bảo mật

- **SQL Guardrails** — AST Parser chặn 100% lệnh DDL/DML nguy hiểm.
- **Read-only DB** — Tài khoản kết nối Business Schema chỉ có quyền `SELECT`.
- **RBAC** — Phân quyền theo vai trò, chặn truy xuất schema ngoài thẩm quyền.
- **Audit Logging** — Ghi lại mọi truy vấn và cảnh báo bảo mật.
- **Rate Limiting** — Redis BullMQ xử lý bất đồng bộ, tránh quá tải DB và LLM API.

---

## 🐛 Xử lý lỗi thường gặp

| Lỗi | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `BLOCKED_BY_AST` | Câu SQL chứa lệnh nguy hiểm | Kiểm tra lại câu hỏi, chỉ dùng SELECT |
| `DB_ERROR` | Sai schema hoặc bảng không tồn tại | Kiểm tra `schema_metadata` đã cập nhật chưa |
| `AI_HALLUCINATION` | AI bịa logic tính toán | Bổ sung định nghĩa vào `business_glossary` |
| `RATE_LIMIT_EXCEEDED` | Gọi Gemini quá nhiều | Tăng số worker BullMQ hoặc giảm tần suất CronJob |

