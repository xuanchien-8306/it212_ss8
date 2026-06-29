# Prompt Debugging

Bạn hãy đóng vai **Java Debugger chuyên nghiệp** với hơn 10 năm kinh nghiệm phát triển và gỡ lỗi các hệ thống Java/Spring Boot sử dụng cơ sở dữ liệu quan hệ.

## Bối cảnh

Trong hệ thống SecureBank, khi thực hiện lưu giao dịch vào cơ sở dữ liệu, chương trình bị sập và xuất hiện ngoại lệ `DataIntegrityViolationException`. Hãy phân tích nguyên nhân và đề xuất cách sửa theo chuẩn Clean Code.

## Mã nguồn gây lỗi

```java
import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {

        // Lỗi logic: Không kiểm tra xem userId có tồn tại trong bảng Users hay không
        // Dẫn đến lỗi vi phạm khóa ngoại (Foreign Key Constraint Violation)

        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        PreparedStatement ps = connection.prepareStatement(sql);

        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);

        ps.executeUpdate();
    }
}
```

## Stack Trace thực tế

```text
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException:
Referential integrity constraint violation:
"CONSTRAINT_FOREIGN_KEY_USER:
PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID)
REFERENCES PUBLIC.USERS(ID) (99)";

SQL statement:

INSERT INTO transactions (id, user_id, amount)
VALUES (?, ?, ?)

[23506-214]

at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)

at TransactionRepository.saveTransaction(TransactionRepository.java:13)

at Main.main(Main.java:10)
```

## Yêu cầu

Trước khi sửa mã nguồn, hãy trình bày:

1. Phân tích Stack Trace.
2. Giải thích ý nghĩa của từng phần trong thông báo lỗi.
3. Xác định Root Cause.
4. Giải thích vì sao lỗi này dẫn đến `DataIntegrityViolationException`.
5. Phân tích những rủi ro nếu tiếp tục để CSDL tự phát hiện lỗi.

## Sau đó hãy sửa mã nguồn

Yêu cầu:

* Bổ sung phương thức kiểm tra `userId` có tồn tại trong bảng `Users` hay không trước khi thực hiện INSERT.
* Nếu `userId` không tồn tại thì ném ra `UserNotFoundException`.
* Không để CSDL phát sinh lỗi Foreign Key Constraint.
* Sử dụng `PreparedStatement`.
* Đóng tài nguyên bằng `try-with-resources`.
* Áp dụng Clean Code.
* Viết thêm lớp `UserNotFoundException`.
* Thêm comment giải thích các đoạn mã quan trọng.

## Đầu ra mong muốn

Trình bày theo đúng thứ tự:

1. Phân tích Stack Trace.
2. Giải thích Root Cause.
3. Hướng khắc phục.
4. Mã nguồn `UserNotFoundException`.
5. Mã nguồn `TransactionRepository` đã sửa hoàn chỉnh.
6. Giải thích cách hoạt động của phiên bản mới.
7. Minh họa một trường hợp `userId` tồn tại và một trường hợp `userId` không tồn tại.

## Minh chứng chạy thực tế:
1. Phân tích Stack Trace
Stack Trace
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException:
Referential integrity constraint violation:
"CONSTRAINT_FOREIGN_KEY_USER:
PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID)
REFERENCES PUBLIC.USERS(ID) (99)";

SQL statement:

INSERT INTO transactions (id, user_id, amount)
VALUES (?, ?, ?)

[23506-214]

at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)

at TransactionRepository.saveTransaction(TransactionRepository.java:13)

at Main.main(Main.java:10)
Ý nghĩa từng phần
JdbcSQLIntegrityConstraintViolationException: Cơ sở dữ liệu H2 phát hiện vi phạm ràng buộc toàn vẹn dữ liệu.
Referential integrity constraint violation: Vi phạm khóa ngoại (Foreign Key Constraint).
FOREIGN KEY(USER_ID) REFERENCES USERS(ID): Cột transactions.user_id phải tham chiếu tới một bản ghi có thật trong bảng users.
(99): Giá trị userId = 99 không tồn tại trong bảng users.
TransactionRepository.java:13: Lỗi phát sinh tại dòng gọi ps.executeUpdate().
Main.main(Main.java:10): Phương thức main() gọi saveTransaction().
2. Root Cause

Nguyên nhân gốc rễ không phải ở câu lệnh INSERT, mà là thiếu bước kiểm tra sự tồn tại của userId trước khi ghi dữ liệu.

Luồng thực thi:

Nhận userId.
Không kiểm tra bảng users.
Thực hiện INSERT.
Database phát hiện khóa ngoại không hợp lệ.
Database ném JdbcSQLIntegrityConstraintViolationException.
Trong Spring, ngoại lệ này thường được bao bọc thành DataIntegrityViolationException.
3. Hướng khắc phục

Thay vì để cơ sở dữ liệu phát hiện lỗi, ứng dụng nên:

Kiểm tra userId có tồn tại trong bảng users.
Nếu không tồn tại:
dừng xử lý;
ném UserNotFoundException.
Chỉ thực hiện INSERT khi userId hợp lệ.

Điều này giúp:

tránh lỗi từ cơ sở dữ liệu;
dễ kiểm soát luồng xử lý;
cung cấp thông báo rõ ràng hơn cho người dùng.
4. UserNotFoundException
public class UserNotFoundException extends Exception {

    public UserNotFoundException(Long userId) {
        super("User with ID " + userId + " does not exist.");
    }
}
5. TransactionRepository đã sửa
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class TransactionRepository {

    private final Connection connection;

    public TransactionRepository(Connection connection) {
        this.connection = connection;
    }

    /**
     * Kiểm tra user có tồn tại trong bảng Users hay không
     */
    private boolean userExists(Long userId) throws SQLException {

        String sql = "SELECT 1 FROM users WHERE id = ?";

        try (PreparedStatement ps = connection.prepareStatement(sql)) {

            ps.setLong(1, userId);

            try (ResultSet rs = ps.executeQuery()) {

                return rs.next();

            }
        }
    }

    /**
     * Lưu giao dịch
     */
    public void saveTransaction(String transactionId,
                                Long userId,
                                double amount)
            throws SQLException, UserNotFoundException {

        // Kiểm tra khóa ngoại trước
        if (!userExists(userId)) {
            throw new UserNotFoundException(userId);
        }

        String sql =
                "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        // Tự động đóng PreparedStatement
        try (PreparedStatement ps = connection.prepareStatement(sql)) {

            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);

            ps.executeUpdate();
        }
    }
}
6. Giải thích cách hoạt động
saveTransaction() được gọi.
Gọi userExists(userId).
Thực hiện:
SELECT 1
FROM users
WHERE id = ?
Nếu tồn tại:
thực hiện INSERT.
Nếu không tồn tại:
ném UserNotFoundException.
Không còn để cơ sở dữ liệu ném lỗi vi phạm khóa ngoại.
7. Minh họa
Trường hợp 1: userId tồn tại

Giả sử bảng users có:

id	name
1	Alice

Gọi:

saveTransaction("TX001", 1L, 5000);

Kết quả:

INSERT thành công.
Trường hợp 2: userId không tồn tại

Gọi:

saveTransaction("TX002", 99L, 5000);

Kết quả:

UserNotFoundException:
User with ID 99 does not exist.

Không còn xuất hiện:

JdbcSQLIntegrityConstraintViolationException

và cũng không để cơ sở dữ liệu phát sinh lỗi DataIntegrityViolationException, giúp ứng dụng xử lý lỗi chủ động và an toàn hơn.