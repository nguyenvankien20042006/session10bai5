# Bài 5: Bài Tập Sáng Tạo - Khởi Tạo Workflow SRS Hoàn Chỉnh

---

## 1. Thiết kế luồng nghiệp vụ (Input / Output / Flow)

### Input
- User đang xem một sản phẩm (productId)
- Lịch sử mua hàng của user (order history)
- Dữ liệu catalog sản phẩm (product catalog)
- Event: product_view

---

### Output
- Danh sách sản phẩm gợi ý (Top N recommendations)
- Metadata: score, reason (vì sao được gợi ý)
- Response API trả về cho UI (recommendation list)

---

### Luồng xử lý nghiệp vụ (Logic Flow)

```text
User view product
        ↓
Frontend gửi event: /recommendation/view?productId&userId
        ↓
Recommendation Service nhận request
        ↓
Lấy thông tin sản phẩm hiện tại (Product Context)
        ↓
Truy vấn lịch sử mua hàng của user
        ↓
Tính toán similarity (category, brand, behavior)
        ↓
Gọi rule engine / AI model scoring
        ↓
Rank danh sách sản phẩm liên quan
        ↓
Loại bỏ sản phẩm đã mua
        ↓
Trả về Top N sản phẩm gợi ý

Vai trò:
Bạn là một Senior AI System Architect chuyên thiết kế hệ thống Recommendation System cho e-commerce scale lớn.

Mục tiêu:
Chuyển yêu cầu thô "gợi ý sản phẩm thông minh dựa trên sản phẩm đang xem và lịch sử mua hàng" thành một tài liệu SRS hoàn chỉnh.

Ngữ cảnh:
Hệ thống Shop AI đang xây dựng module AI Product Recommendation. Hệ thống cần xử lý real-time user behavior và historical purchase data để đưa ra gợi ý sản phẩm chính xác.

Ràng buộc:
- Phải thiết kế đầy đủ Use Case Description.
- Phải tạo Functional Requirements chi tiết.
- Phải xây dựng Data Dictionary sơ bộ.
- Không đi sâu vào model AI implementation (chỉ mô tả logic hệ thống).
- Ưu tiên tính mở rộng (scalable design).

Yêu cầu đầu ra:

1. Use Case Description:
- Actor
- Trigger
- Pre-condition
- Main Flow
- Alternate Flow
- Post-condition

2. Functional Requirements:
- FR-ID
- Description
- Business Logic
- Exception Handling

3. Data Dictionary:
- Entity name
- Fields
- Description
- Source (user/product/order/logs)

Tất cả phải được trình bày theo chuẩn tài liệu SRS.


# SRS - AI Product Recommendation Module

---

## 1. Use Case Description

### Use Case: UC-REC-01 - Product Recommendation Generation

**Actor:**
- End User
- Recommendation Service

**Trigger:**
- User xem một sản phẩm (product_view event)

**Pre-condition:**
- User đã đăng nhập hệ thống
- Có dữ liệu lịch sử mua hàng hoặc hành vi xem sản phẩm

**Main Flow:**
1. User truy cập trang chi tiết sản phẩm
2. Hệ thống ghi nhận event product_view
3. Recommendation Service nhận request
4. Hệ thống lấy product context hiện tại
5. Truy vấn lịch sử mua hàng của user
6. Tính toán mức độ liên quan giữa sản phẩm hiện tại và các sản phẩm khác
7. Xếp hạng danh sách sản phẩm liên quan
8. Trả về danh sách recommendation cho UI

**Alternate Flow:**
- A1: User không có lịch sử mua hàng
  → Hệ thống sử dụng trending products hoặc popular items

- A2: Không đủ dữ liệu sản phẩm liên quan
  → Trả về fallback list theo category

**Post-condition:**
- Danh sách sản phẩm gợi ý được hiển thị trên UI

---

## 2. Functional Requirements

### FR-01: Recommendation Generation
- Hệ thống phải tạo danh sách sản phẩm gợi ý dựa trên productId hiện tại và userId
- Logic: similarity(product_current, product_candidate)

### FR-02: User History Analysis
- Hệ thống phải phân tích lịch sử mua hàng để xác định sở thích người dùng
- Logic: order_history + behavior logs

### FR-03: Real-time Processing
- Hệ thống phải xử lý recommendation trong thời gian thực khi user view sản phẩm
- Latency requirement: < 300ms

### FR-04: Fallback Mechanism
- Nếu không đủ dữ liệu cá nhân hóa → dùng trending products

### FR-05: Deduplication Rule
- Không hiển thị lại sản phẩm user đã mua hoặc đang xem

---

## 3. Data Dictionary

### Entity: User
- userId: ID người dùng
- purchaseHistory: danh sách đơn hàng
- behaviorLogs: log hành vi

---

### Entity: Product
- productId: ID sản phẩm
- category: nhóm sản phẩm
- brand: thương hiệu
- price: giá

---

### Entity: Order
- orderId: ID đơn hàng
- userId: người mua
- productList: danh sách sản phẩm
- timestamp: thời gian mua

---

### Entity: RecommendationResult
- productId
- score
- reason (why recommended)