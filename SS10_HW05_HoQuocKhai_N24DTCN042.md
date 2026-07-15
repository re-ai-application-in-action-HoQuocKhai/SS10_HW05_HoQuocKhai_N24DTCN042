# BÀI 5: Bài Tập Sáng Tạo - Khởi Tạo Workflow SRS Hoàn Chỉnh

**Họ và tên:** Hồ Quốc Khải
**Mã sinh viên:** N24DTCN042

---

## 1. Phân tích & Thiết kế Luồng nghiệp vụ
Từ yêu cầu thô *"Gợi ý sản phẩm liên quan khi đang xem một món đồ, dựa trên lịch sử mua hàng"*, tôi định nghĩa lại luồng xử lý nghiệp vụ như sau:

- **Input (Đầu vào):** 
  - `userId` (Định danh khách hàng đang đăng nhập, dùng để truy xuất lịch sử).
  - `currentProductId` (Sản phẩm khách hàng đang mở xem).
- **Output (Đầu ra):** 
  - Danh sách Top 5 sản phẩm (List of Products) có điểm số liên quan (Recommendation Score) cao nhất.
- **Sơ đồ Luồng xử lý (ASCII Diagram):**

```text
[Người dùng xem trang Sản phẩm] 
            │ (gửi currentProductId & userId)
            ▼
[Recommendation Service (Backend)]
            │
      ┌─────┴─────┐
      ▼           ▼
[Fetch Lịch sử] [Fetch Đặc tả SP] 
(Orders DB)     (Category/Tags DB)
      │           │
      └─────┬─────┘
            ▼
[Recommendation Engine (Thuật toán)]
(Tính điểm Tương đồng & Collaborative Filtering)
            │
            ▼
[Trả về mảng Top 5 Sản phẩm] ➔ [Hiển thị UI "Có thể bạn cũng thích"]
```

---

## 2. Thiết kế Workflow / Mega-Prompt
Tôi thiết kế một Mega-Prompt chuẩn 5 thành phần để AI tự động cấu trúc hóa yêu cầu thô thành tài liệu SRS chuẩn:

```text
Đóng vai trò là Lead Business Analyst (BA) tại một công ty công nghệ.
[Ngữ cảnh]: Khách hàng vừa cung cấp yêu cầu thô bằng lời nói cho module "AI Product Recommendation" (Gợi ý sản phẩm thông minh) của hệ thống Shop AI: "Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."
[Mục tiêu]: Hãy chuyển hóa hoàn toàn câu nói thô sơ này thành một phân đoạn tài liệu SRS (Software Requirements Specification) chuyên nghiệp dành cho đội ngũ Dev và Data.
[Ràng buộc & Định dạng đầu ra]: Bắt buộc xuất ra định dạng Markdown với 3 phần rõ ràng:
1. **Use Case Description:** Tên UC, Actor, Mô tả ngắn gọn.
2. **Functional Requirements:** Gạch đầu dòng rõ luồng xử lý chính: Dữ liệu đầu vào (Input) là gì, hệ thống xử lý (Processing) như thế nào, và Đầu ra (Output) trả về mấy sản phẩm.
3. **Data Dictionary:** Lập một Bảng Markdown định nghĩa sơ bộ các trường dữ liệu cần thiết để thuật toán chạy được (VD: `ProductCategory`, `UserPurchaseHistory`).
```

---

## 3. Kiểm chứng thực tế (Text Log Phản hồi từ LLM)

*Dưới đây là nguyên văn kết quả do AI trả về khi chạy thực nghiệm Mega-Prompt trên:*

```markdown
# TÀI LIỆU SRS: MODULE GỢI Ý SẢN PHẨM THÔNG MINH (AI RECOMMENDATION)

## 1. Tóm tắt Use Case (Use Case Description)
- **Mã Use Case:** UC-REC-01
- **Tên Use Case:** Gợi ý sản phẩm cá nhân hóa.
- **Actor (Tác nhân):** Người dùng hệ thống (Đã đăng nhập).
- **Mô tả:** Hệ thống tự động phân tích sản phẩm người dùng đang xem hiện tại và đối chiếu với lịch sử mua sắm trong quá khứ để hiển thị danh sách các sản phẩm liên quan có tỷ lệ mua kèm cao nhất.

## 2. Yêu cầu chức năng (Functional Requirements)
**FR1: Tiếp nhận Dữ liệu Đầu vào (Input)**
- Khi Actor truy cập vào trang Chi tiết sản phẩm, hệ thống bắt buộc phải thu thập được 2 tham số: `currentProductId` (ID sản phẩm đang xem) và `userId` (ID của Actor).

**FR2: Xử lý Thuật toán Gợi ý (Processing)**
- Hệ thống truy xuất cơ sở dữ liệu `Orders` để lấy lịch sử mua hàng của Actor trong 6 tháng gần nhất.
- Hệ thống đối chiếu danh mục (Category) và nhãn (Tags) của `currentProductId` với các sản phẩm khác trong hệ thống.
- Chạy thuật toán chấm điểm (Recommendation Score) dựa trên 2 tiêu chí trọng số: (1) Cùng danh mục/nhãn với sản phẩm đang xem (40%), (2) Thường được mua cùng nhau trong lịch sử (60%).

**FR3: Trả về Kết quả (Output)**
- Hệ thống sắp xếp điểm số từ cao xuống thấp và lọc ra **Top 5 sản phẩm** tốt nhất (Loại trừ các sản phẩm Actor đã mua).
- Trả về danh sách để hiển thị trên giao diện dưới khối tiêu đề *"Sản phẩm dành riêng cho bạn"*.

## 3. Từ điển Dữ liệu (Data Dictionary)

| Tên Thực thể (Entity) | Trường dữ liệu (Field) | Kiểu dữ liệu (Type) | Mô tả (Description) |
| :--- | :--- | :--- | :--- |
| **UserPurchaseHistory** | `userId` | Long | ID của người dùng (Khóa ngoại) |
| | `purchasedProductIds` | Array<Long> | Danh sách ID các sản phẩm đã mua thành công |
| | `lastPurchaseDate` | DateTime | Dùng để giới hạn lịch sử trong 6 tháng |
| **ProductMetadata** | `productId` | Long | ID sản phẩm (Khóa chính) |
| | `categoryId` | Int | Phân loại ngành hàng để đối chiếu độ tương đồng |
| | `tags` | Array<String> | Các từ khóa nhãn dán (VD: "Mùa hè", "Giảm giá") |
| **RecommendationResult**| `suggestedProductId` | Long | ID của sản phẩm được gợi ý |
| | `matchScore` | Float | Điểm số độ phù hợp (0.0 - 1.0) |
```
