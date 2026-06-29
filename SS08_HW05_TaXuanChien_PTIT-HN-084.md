# BÀI 5: Thực hành Thiết kế Cổng Kiểm toán đối soát giao dịch

## 1. Mô tả ý đồ thiết kế

Hệ thống Đối soát giao dịch (Reconciliation System) có nhiệm vụ so sánh dữ liệu giao dịch giữa hệ thống Core Banking và đối tác thanh toán (Visa/Mastercard) nhằm phát hiện các giao dịch sai lệch.

Quy trình được thiết kế theo 3 bước:

* **Bước 1:** Đánh giá và so sánh hai phương án đối soát (Java Collection và SQL JOIN) để lựa chọn giải pháp phù hợp về hiệu năng và khả năng mở rộng.
* **Bước 2:** Phân tích rủi ro lệch múi giờ giữa hai hệ thống và đề xuất cách chuẩn hóa thời gian bằng Java Date Time API (`ZonedDateTime`) trước khi đối soát.
* **Bước 3:** Sinh mã nguồn dịch vụ `ReconciliationService` theo chuẩn Spring Boot, có xử lý đối soát, ghi log và phát hiện sai lệch.

---

# BƯỚC 1 – Prompt tư vấn giải pháp (Options & Trade-offs)

Bạn hãy đóng vai **System Architect** có hơn 10 năm kinh nghiệm thiết kế hệ thống ngân hàng.

## Bối cảnh

SecureBank cần xây dựng hệ thống đối soát giao dịch giữa:

* Core Banking
* Visa/Mastercard

Hãy đề xuất và so sánh hai phương án:

### Phương án 1

Nạp toàn bộ hai danh sách giao dịch vào Java Collection rồi đối soát trong bộ nhớ.

### Phương án 2

Đối soát trực tiếp tại Database bằng SQL JOIN.

## Yêu cầu

Trước tiên hãy phân tích:

* nguyên lý hoạt động;
* ưu điểm;
* nhược điểm;
* trường hợp nên sử dụng.

Sau đó lập bảng so sánh theo các tiêu chí:

* Hiệu năng
* Tốc độ xử lý
* Tiêu thụ RAM
* Khả năng mở rộng
* Chi phí bảo trì
* Phù hợp với dữ liệu 5 triệu giao dịch/ngày

Cuối cùng đưa ra kết luận và khuyến nghị phương án tối ưu.

---

# BƯỚC 2 – Prompt phân tích What-if

Tiếp tục với thiết kế ở Bước 1.

Giả sử:

* Core Banking lưu thời gian theo GMT+7.
* Visa lưu thời gian theo GMT+0.

Điều này dẫn tới việc đối chiếu theo ngày bị sai lệch.

## Yêu cầu

Phân tích:

* Nguyên nhân.
* Ảnh hưởng.
* Ví dụ minh họa.

Sau đó đề xuất giải pháp sử dụng Java 8 Date Time API.

Yêu cầu:

* sử dụng `ZonedDateTime`;
* chuẩn hóa toàn bộ thời gian về UTC;
* giải thích vì sao UTC là lựa chọn phù hợp;
* minh họa bằng mã Java;
* nêu các lưu ý khi triển khai thực tế.

---

# BƯỚC 3 – Prompt sinh mã nguồn

Tiếp tục từ hai bước trước.

Bạn là **Senior Java Developer**.

Không tiết lộ chuỗi suy luận nội bộ. Thay vào đó, hãy trình bày:

1. Phân tích yêu cầu.
2. Phác thảo thuật toán ở mức tổng quan.
3. Chiến lược xử lý lỗi.

Sau đó sinh mã nguồn Java Spring Boot hoàn chỉnh cho:

```java
ReconciliationService
```

với phương thức:

```java
reconcile(
    List<Transaction> coreTxns,
    List<Transaction> partnerTxns
)
```

## Yêu cầu kỹ thuật

* Java 17
* Spring Boot
* Lombok `@Slf4j`
* Chuẩn hóa thời gian bằng `ZonedDateTime` về UTC
* So sánh giao dịch theo ID
* Nếu lệch số tiền:

  * ghi log;
  * tạo bản ghi lỗi hoặc ném ngoại lệ.
* Nếu lệch trạng thái:

  * ghi log;
  * tạo bản ghi lỗi hoặc ném ngoại lệ.
* Nếu giao dịch thiếu ở một hệ thống:

  * ghi log cảnh báo.
* Áp dụng Clean Code.
* Có comment giải thích.
* Mã nguồn Production-ready.

## Đầu ra mong muốn

1. Phân tích yêu cầu.
2. Thuật toán tổng quan.
3. Mã nguồn đầy đủ của `ReconciliationService`.
4. Giải thích cách hoạt động.
5. Ví dụ dữ liệu đầu vào và kết quả đối soát.

---

# Minh chứng thực tế

Sau khi gửi lần lượt 3 prompt trên cho AI trong cùng một cuộc trò chuyện, sao chép nguyên văn toàn bộ phản hồi của AI vào đây, bao gồm:

* Bảng so sánh hai phương án đối soát (Bước 1).
* Giải pháp xử lý lệch múi giờ bằng `ZonedDateTime` (Bước 2).
* Mã nguồn hoàn chỉnh của `ReconciliationService` (Bước 3).

Đây là phần minh chứng chạy thực tế theo đúng yêu cầu của đề bài.
