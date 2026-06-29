# BÀI 4: Thực hành Viết Unit Test

## 1. Phác thảo các kịch bản kiểm thử biên

### A. Unit Test cho TransactionParser

#### Test Case 1: Chuỗi JSON rỗng

* Input: `""`
* Kết quả mong đợi:

  * Không phát sinh Exception.
  * Trả về `List<TransactionDTO>` rỗng.

---

#### Test Case 2: JSON sai định dạng

Ví dụ:

```json
[
 {"id":"T01","amount":100
```

* Kết quả mong đợi:

  * Bắt được lỗi parse JSON.
  * Không làm sập chương trình.
  * Trả về danh sách rỗng.

---

#### Test Case 3: amount âm

```json
[
 {
   "id":"T01",
   "amount":-500,
   "status":"SUCCESS",
   "transactionDate":"2025-01-01T10:00:00"
 }
]
```

Kết quả mong đợi:

* Bản ghi bị bỏ qua.
* Danh sách trả về rỗng.

---

#### Test Case 4: JSON hợp lệ

```json
[
 {
   "id":"T01",
   "amount":5000,
   "status":"SUCCESS",
   "transactionDate":"2025-01-01T10:00:00"
 }
]
```

Kết quả mong đợi:

* Parse thành công.
* Danh sách có đúng 1 phần tử.
* Các giá trị đúng với dữ liệu đầu vào.

---

### B. Unit Test cho LedgerBalanceCalculator

#### Test Case 1: Danh sách Account = null

Kết quả:

* Trả về `0`.

---

#### Test Case 2: Danh sách rỗng

Kết quả:

* Trả về `0`.

---

#### Test Case 3: Danh sách chứa Account có balance âm

Kết quả:

* Không cộng vào tổng.

---

#### Test Case 4: Danh sách chứa Account null

Kết quả:

* Không phát sinh `NullPointerException`.
* Bỏ qua phần tử null.

---

#### Test Case 5: activeOnly = true

Kết quả:

* Chỉ cộng tài khoản có trạng thái `"ACTIVE"`.

---

#### Test Case 6: activeOnly = false

Kết quả:

* Cộng tất cả tài khoản hợp lệ thuộc đúng chi nhánh.

---

# 2. Prompt yêu cầu AI sinh Unit Test

## Vai trò

Bạn là **Senior QA Engineer** có hơn 10 năm kinh nghiệm kiểm thử hệ thống Java Enterprise và Spring Boot.

## Bối cảnh

Tôi có hai lớp Java:

* `TransactionParser`
* `LedgerBalanceCalculator`

Hãy tạo bộ Unit Test đạt chuẩn Production-ready.

## Công nghệ bắt buộc

* Java 17
* JUnit 5
* Mockito
* `@ExtendWith(MockitoExtension.class)`
* `@Mock`
* `@InjectMocks`

Nếu có dependency hoặc repository thì sử dụng Mockito để mock.

## Yêu cầu đối với TransactionParser

Viết đầy đủ Unit Test cho các trường hợp:

* JSON rỗng.
* JSON sai định dạng.
* amount âm.
* amount bằng 0.
* status không hợp lệ.
* transactionDate sai định dạng.
* JSON hợp lệ.
* Có nhiều bản ghi đúng và sai xen kẽ.

## Yêu cầu đối với LedgerBalanceCalculator

Viết Unit Test cho các trường hợp:

* Danh sách Account bằng null.
* Danh sách rỗng.
* Account null.
* Balance âm.
* Balance bằng 0.
* Sai branch.
* activeOnly = true.
* activeOnly = false.
* Kiểm tra tổng số dư được tính đúng.

## Ràng buộc đầu ra

Trước khi sinh code, hãy:

1. Phân tích chiến lược kiểm thử.
2. Giải thích vì sao chọn từng Test Case.

Sau đó sinh đầy đủ:

* `TransactionParserTest`
* `LedgerBalanceCalculatorTest`

Yêu cầu:

* Code JUnit 5 sạch.
* Dùng Mockito đúng chuẩn.
* Có chú thích bằng tiếng Việt.
* Đặt tên phương thức test theo chuẩn `should...When...`.
* Mỗi test chỉ kiểm thử một hành vi.
* Sử dụng `assertEquals`, `assertTrue`, `assertThrows`, `verify` khi phù hợp.

## Đầu ra mong muốn

Trình bày theo thứ tự:

1. Phân tích chiến lược kiểm thử.
2. Danh sách Test Case.
3. `TransactionParserTest`.
4. `LedgerBalanceCalculatorTest`.
5. Giải thích ngắn gọn từng nhóm Unit Test.
6. Ví dụ kết quả khi chạy toàn bộ test thành công.

---

# 3. Minh chứng chạy thực tế

Sau khi gửi prompt trên cho AI, sao chép nguyên văn toàn bộ phản hồi của AI, bao gồm:

* Phân tích chiến lược kiểm thử.
* Danh sách Test Case.
* Mã nguồn đầy đủ của `TransactionParserTest`.
* Mã nguồn đầy đủ của `LedgerBalanceCalculatorTest`.
* Phần giải thích và kết quả chạy Unit Test.

Đây là phần minh chứng chạy thực tế theo yêu cầu của đề bài.
