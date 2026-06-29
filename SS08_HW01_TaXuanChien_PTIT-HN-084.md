# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

## 1. Phân tích các trường hợp biên khi đọc chuỗi JSON từ hệ thống cũ

Khi tích hợp dữ liệu từ hệ thống Core Banking cũ, có thể phát sinh nhiều trường hợp dữ liệu không hợp lệ cần xử lý an toàn.

### 1. JSON không hợp lệ

- Sai cú pháp JSON.
- Thiếu dấu ngoặc.
- Thiếu dấu phẩy.
- Sai kiểu dữ liệu.

**Xử lý:**

- Bắt Exception của Jackson.
- Ghi log lỗi.
- Không làm sập chương trình.

---

### 2. Thiếu trường id

Ví dụ:

```json
{
  "amount":1000,
  "status":"SUCCESS"
}
```

Hoặc

```json
{
  "id":""
}
```

**Xử lý**

- Bỏ qua bản ghi.
- Ghi log:
  ```
  Invalid transaction: missing id
  ```

---

### 3. amount không phải số

Ví dụ

```json
{
  "amount":"abc"
}
```

hoặc

```json
{
  "amount":"1O0O"
}
```

(chứa chữ O thay vì số 0)

**Xử lý**

- Bỏ qua bản ghi.
- Ghi log lỗi parse.

---

### 4. amount <= 0

Ví dụ

```json
{
  "amount":0
}
```

hoặc

```json
{
  "amount":-500
}
```

**Xử lý**

- Không hợp lệ.
- Bỏ qua.

---

### 5. status không hợp lệ

Ví dụ

```json
"PENDING"
```

```json
"CANCEL"
```

```json
"OK"
```

Theo yêu cầu chỉ chấp nhận:

- SUCCESS
- FAILED

**Xử lý**

Bỏ qua bản ghi.

---

### 6. transactionDate sai định dạng

Ví dụ

```text
2025/01/01
```

hoặc

```text
01-01-2025
```

hoặc

```text
abc
```

**Xử lý**

- Bỏ qua.
- Ghi log.

---

### 7. JSON chứa trường dư

Ví dụ

```json
{
  "id":"T01",
  "amount":100,
  "status":"SUCCESS",
  "transactionDate":"2025-01-01T10:00:00",
  "customer":"ABC"
}
```

**Xử lý**

Jackson bỏ qua nếu cấu hình Ignore Unknown Properties.

---

### 8. Danh sách rỗng

```json
[]
```

**Kết quả**

Trả về

```java
Collections.emptyList()
```

---

### 9. JSON null

```text
null
```

hoặc

```java
String json = null;
```

**Xử lý**

Trả về List rỗng.

---

### 10. Một số dòng lỗi xen lẫn dòng đúng

Ví dụ

```
Transaction 1 ✔
Transaction 2 ✘
Transaction 3 ✔
Transaction 4 ✘
```

**Yêu cầu**

Không được dừng toàn bộ chương trình.

Parser phải:

- ghi log lỗi
- bỏ qua dòng lỗi
- tiếp tục đọc các dòng còn lại

---

# 2. Prompt tối ưu

## Vai trò (Role)

Bạn là Senior Java Developer có hơn 10 năm kinh nghiệm phát triển hệ thống ngân hàng và Spring Boot.

## Bối cảnh (Context)

SecureBank đang tích hợp dữ liệu giao dịch từ hệ thống Core Banking cũ.

Đầu vào là một chuỗi Raw JSON đại diện cho danh sách giao dịch.

Dữ liệu có thể chứa nhiều lỗi biên như:

- thiếu id
- amount âm
- amount là chuỗi
- status sai
- transactionDate sai định dạng

Parser phải hoạt động ổn định, không làm dừng toàn bộ tiến trình import.

## Nhiệm vụ (Task)

Hãy sinh mã nguồn Java 17 cho:

- TransactionDTO (Java Record)
- TransactionParser

Yêu cầu:

- dùng Jackson ObjectMapper
- dùng Spring Boot
- parse JSON thành List<TransactionDTO>

Kiểm tra dữ liệu:

- id không được null hoặc rỗng
- amount > 0
- status chỉ nhận SUCCESS hoặc FAILED
- transactionDate parse thành LocalDateTime

Nếu một bản ghi không hợp lệ:

- ghi log lỗi
- bỏ qua bản ghi
- tiếp tục đọc các bản ghi còn lại

Không được throw Exception làm dừng toàn bộ parser.

## Định dạng đầu ra (Format)

Trước khi sinh code hãy thực hiện Dry-run CoT:

1. Phân tích yêu cầu.
2. Liệt kê các trường hợp biên.
3. Phác thảo thuật toán.
4. Giải thích cách xử lý lỗi.
5. Sau đó mới sinh mã nguồn Java 17 hoàn chỉnh.

Code phải bao gồm:

- imports
- TransactionDTO
- TransactionParser
- comment giải thích
- clean code

---

# 3. Minh chứng chạy thực tế

Prompt của bạn nhìn chung khá tốt, nhưng có một điểm không phù hợp với các mô hình AI hiện nay:

"Yêu cầu AI trình bày luồng suy luận từng bước (CoT)"

Các mô hình của OpenAI không tiết lộ chuỗi suy luận nội bộ (Chain of Thought). Nếu yêu cầu như vậy, AI sẽ không cung cấp CoT nội bộ mà chỉ đưa ra giải thích hoặc phác thảo ở mức cao.

Bạn nên thay bằng yêu cầu như sau:

Prompt
Prompt

Bạn hãy đóng vai trò là Senior Java Developer có hơn 10 năm kinh nghiệm phát triển hệ thống ngân hàng bằng Java 17 và Spring Boot.

Bối cảnh

SecureBank cần tích hợp dữ liệu giao dịch từ hệ thống Core Banking cũ. Dữ liệu đầu vào là một Raw JSON String chứa danh sách giao dịch. Dữ liệu có thể chứa nhiều lỗi biên như:

thiếu trường id
id rỗng
amount là chuỗi ("abc")
amount <= 0
status không hợp lệ
transactionDate sai định dạng
JSON có dòng lỗi xen lẫn dòng đúng
Nhiệm vụ

Hãy sinh mã nguồn Java 17 cho:

TransactionDTO (Java Record).
TransactionParser.
Yêu cầu kỹ thuật
Sử dụng thư viện Jackson ObjectMapper của Spring Boot để parse JSON.
Đầu vào là một chuỗi JSON.
Đầu ra là List<TransactionDTO>.
TransactionDTO gồm:
String id
BigDecimal amount
String status
LocalDateTime localDateTime
Kiểm tra dữ liệu:
id không được null hoặc rỗng.
amount phải là số và lớn hơn 0.
status chỉ được phép là "SUCCESS" hoặc "FAILED".
transactionDate phải parse được thành LocalDateTime.
Nếu một bản ghi không hợp lệ:
ghi log lỗi;
bỏ qua bản ghi đó;
tiếp tục xử lý các bản ghi còn lại;
không làm dừng toàn bộ tiến trình import.
Áp dụng Clean Code và xử lý Exception hợp lý.
Trước khi sinh mã nguồn

Không tiết lộ chuỗi suy luận nội bộ.

Thay vào đó, hãy trình bày:

Phân tích yêu cầu.
Các trường hợp biên có thể xảy ra.
Phác thảo thuật toán ở mức tổng quan.
Chiến lược validate dữ liệu và xử lý lỗi.
Sau đó

Sinh mã nguồn Java 17 hoàn chỉnh gồm:

TransactionDTO
TransactionParser
đầy đủ import
comment cần thiết
ví dụ JSON đầu vào
ví dụ kết quả đầu ra
giải thích cách hoạt động của chương trình.

Phiên bản này vẫn đáp ứng đúng yêu cầu của bài tập (phân tích, phác thảo thuật toán trước khi sinh code) nhưng không yêu cầu AI tiết lộ chuỗi suy luận nội bộ, nên sẽ hoạt động ổn định với các mô hình AI hiện nay.

Bao gồm đầy đủ:

- Phân tích
- Dry-run
- Thuật toán
- Mã nguồn TransactionDTO
- Mã nguồn TransactionParser
- Log giải thích của AI

**Lưu ý:** Không chỉnh sửa nội dung phản hồi của AI để đảm bảo tính xác thực.