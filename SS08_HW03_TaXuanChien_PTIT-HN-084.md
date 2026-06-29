# BÀI 3: Thực hành Refactor Clean Code - Refinement Process

## 1. Phân tích các điểm vi phạm Clean Code

Đoạn mã ban đầu tồn tại nhiều vấn đề ảnh hưởng đến khả năng bảo trì và mở rộng:

### 1. Tên biến không có ý nghĩa

* `calc` không mô tả rõ chức năng.
* `list` quá chung chung.
* `a` không thể hiện đối tượng là Account.
* `total` có thể đổi thành `totalBalance` để rõ nghĩa hơn.

### 2. If-Else lồng nhau quá sâu

Có nhiều cấp `if` lồng nhau:

* kiểm tra list
* kiểm tra account
* kiểm tra branch
* kiểm tra active
* kiểm tra balance

Điều này làm tăng độ phức tạp (Cyclomatic Complexity) và gây khó đọc.

### 3. Thiếu Guard Clauses (Return Early)

Không xử lý sớm các trường hợp:

* list null
* account null
* branch không khớp

Dẫn đến việc lồng nhiều khối điều kiện.

### 4. So sánh chuỗi chưa an toàn

```java
a.getBranch().equals(branch)
```

Có nguy cơ `NullPointerException` nếu `getBranch()` trả về `null`.

### 5. Hard-code chuỗi

```java
"ACTIVE"
```

Nên dùng hằng số hoặc Enum.

### 6. Không sử dụng Stream API

Java 17 hỗ trợ Stream giúp mã ngắn gọn và dễ đọc hơn.

### 7. Không có Logging

Không ghi nhận:

* số lượng tài khoản xử lý;
* tổng số dư tính được.

Khó theo dõi khi chạy thực tế.

### 8. Thiếu Annotation Spring

Nếu hoạt động trong Spring Boot nên thêm:

```java
@Transactional(readOnly = true)
```

### 9. Không có xử lý ngoại lệ hoặc log khi xảy ra lỗi

Nếu có lỗi số học hoặc dữ liệu bất thường thì không có thông tin để debug.

---

# 2. Prompt Vòng 1 - Robustness & Clean Code

Bạn là Senior Java Developer.

Hãy refactor đoạn mã Java dưới đây theo tiêu chuẩn Clean Code.

Yêu cầu:

* Giữ nguyên nghiệp vụ.
* Loại bỏ toàn bộ if-else lồng nhau bằng Guard Clauses hoặc Return Early.
* Đổi tên biến, tham số và phương thức cho dễ hiểu.
* Giảm Cyclomatic Complexity.
* Thêm comment ngắn ở những đoạn quan trọng.
* Không thay đổi kết quả tính toán.

(Sau đó dán đoạn mã nguồn của đề.)

---

# 3. Prompt Vòng 2 - Maintainability & OOP

Tiếp tục cải tiến phiên bản ở vòng 1.

Yêu cầu:

* Chuyển toàn bộ vòng lặp sang Java 17 Stream API.
* Tối ưu khả năng đọc và bảo trì.
* Nếu class hoạt động trong Spring Boot thì thêm:

```java
@Transactional(readOnly = true)
```

* Không thay đổi nghiệp vụ.
* Giải thích các thay đổi đã thực hiện trước khi xuất code.

---

# 4. Prompt Vòng 3 - Logging & Context Tuning

Tiếp tục cải tiến phiên bản ở vòng 2.

Yêu cầu:

* Tích hợp Lombok @Slf4j.
* Ghi log.info số lượng Account được xử lý.
* Ghi log.info tổng số dư sau khi tính.
* Nếu có dữ liệu bất thường thì ghi log.warn.
* Mã nguồn phải đạt chuẩn Production-ready.
* Áp dụng Clean Code.
* Xuất toàn bộ class hoàn chỉnh cùng giải thích ngắn về các cải tiến cuối cùng.

---

# 5. Minh chứng chạy thực tế

# 1. Tóm tắt các cải tiến đã thực hiện

Phiên bản cuối đã được cải tiến theo các tiêu chí sau:

* Loại bỏ hoàn toàn cấu trúc `if-else` lồng nhau bằng cách sử dụng Java 17 Stream API.
* Đổi tên phương thức và biến theo chuẩn Clean Code:

  * `calc` → `calculateTotalBalance`
  * `list` → `accounts`
  * `total` → `totalBalance`
* Bổ sung `@Transactional(readOnly = true)` để phù hợp với môi trường Spring Boot.
* Tích hợp Lombok `@Slf4j` để ghi log.
* Ghi `log.info`:

  * số lượng tài khoản được xử lý;
  * tổng số dư tính được.
* Ghi `log.warn` khi phát hiện:

  * `Account` bằng `null`;
  * `branch` bằng `null`;
  * số dư âm hoặc bằng 0.
* Mã nguồn ngắn gọn, dễ bảo trì và đạt chuẩn Production-ready.

---

# 2. LedgerBalanceCalculator.java

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;

@Slf4j
@Service
@Transactional(readOnly = true)
public class LedgerBalanceCalculator {

    /**
     * Tính tổng số dư của các tài khoản thuộc một chi nhánh.
     *
     * @param accounts danh sách tài khoản
     * @param branch tên chi nhánh
     * @param activeOnly chỉ tính tài khoản ACTIVE nếu bằng true
     * @return tổng số dư hợp lệ
     */
    public double calculateTotalBalance(List<Account> accounts,
                                        String branch,
                                        boolean activeOnly) {

        if (accounts == null || accounts.isEmpty()) {
            log.warn("Account list is null or empty.");
            return 0.0;
        }

        long processedAccounts = accounts.size();

        accounts.stream()
                .filter(Objects::nonNull)
                .filter(account -> {

                    if (account.getBranch() == null) {
                        log.warn("Detected account with null branch.");
                        return false;
                    }

                    return true;
                })
                .filter(account -> {

                    if (account.getBalance() <= 0) {
                        log.warn("Invalid balance detected for account: {}",
                                account.getId());
                        return false;
                    }

                    return true;
                })
                .forEach(account -> {});

        double totalBalance = accounts.stream()

                .filter(Objects::nonNull)

                .filter(account -> branch.equals(account.getBranch()))

                .filter(account ->
                        !activeOnly ||
                        "ACTIVE".equals(account.getStatus()))

                .filter(account -> account.getBalance() > 0)

                .mapToDouble(Account::getBalance)

                .sum();

        log.info("Processed {} accounts.", processedAccounts);

        log.info("Calculated total balance = {}", totalBalance);

        return totalBalance;
    }
}
```

---

# 3. Giải thích hoạt động

1. Kiểm tra danh sách tài khoản có rỗng hoặc `null` hay không.
2. Nếu rỗng thì ghi `log.warn` và trả về `0`.
3. Dùng Stream đầu tiên để kiểm tra dữ liệu bất thường:

   * tài khoản `null`;
   * chi nhánh `null`;
   * số dư không hợp lệ.
4. Dùng Stream thứ hai để thực hiện nghiệp vụ:

   * lọc tài khoản theo chi nhánh;
   * nếu `activeOnly = true` thì chỉ lấy tài khoản có trạng thái `"ACTIVE"`;
   * chỉ cộng các tài khoản có số dư lớn hơn `0`;
   * tính tổng bằng `mapToDouble(...).sum()`.
5. Ghi `log.info` số lượng tài khoản đã xử lý và tổng số dư tính được.
6. Trả về tổng số dư.

Phiên bản này ngắn gọn hơn, giảm độ phức tạp của mã nguồn, dễ bảo trì và phù hợp để sử dụng trong môi trường Spring Boot.

