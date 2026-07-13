# BÀI 2: Thực hành Gỡ lỗi từ Stack Trace

## 1. Nội dung Prompt gỡ lỗi

```text id="md7jwa"
Hãy đóng vai là một Java Debugger chuyên nghiệp. Tôi đang gặp lỗi khi chạy phương thức lưu giao dịch vào cơ sở dữ liệu quan hệ. Hãy đọc toàn bộ mã nguồn và Stack Trace bên dưới, sau đó giải thích ý nghĩa lỗi, chỉ ra nguyên nhân gốc rễ (Root Cause) và sửa lại mã nguồn để an toàn hơn.

Mã nguồn gây lỗi:

import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {

        // Lỗi logic: Không kiểm tra xem userId có tồn tại trong bảng Users hay không
        // Dẫn đến lỗi vi phạm khóa ngoại (Foreign Key Constraint Violation) dưới CSDL

        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        PreparedStatement ps = connection.prepareStatement(sql);

        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);

        ps.executeUpdate();
    }
}

Stack Trace thực tế từ Console:

org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException: Referential integrity constraint violation: "CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)"; SQL statement:
 INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?) [23506-214] at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)
at TransactionRepository.saveTransaction(TransactionRepository.java:13)
at Main.main(Main.java:10)

Yêu cầu:
1. Giải nghĩa thông báo lỗi trong Stack Trace bằng ngôn ngữ dễ hiểu.
2. Chỉ ra nguyên nhân gốc rễ vì sao hệ thống bị lỗi.
3. Sửa lại class TransactionRepository.
4. Trước khi INSERT vào bảng transactions, phải kiểm tra userId có tồn tại trong bảng users hay không.
5. Nếu userId không tồn tại, ném ngoại lệ tùy chỉnh UserNotFoundException thay vì để database ném lỗi khóa ngoại.
6. Bổ sung kiểm tra dữ liệu đầu vào cơ bản như transactionId rỗng, userId null và amount <= 0.
7. Sử dụng PreparedStatement an toàn và try-with-resources để đóng tài nguyên.
8. Trả về mã nguồn Java hoàn chỉnh gồm TransactionRepository và UserNotFoundException.
```

---

## 2. Minh chứng chạy thực tế – Phản hồi của AI

### 2.1. Giải nghĩa lỗi trong Stack Trace

Stack Trace cho biết hệ thống bị lỗi tại câu lệnh:

```sql id="wqybmy"
INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)
```

Thông báo lỗi quan trọng là:

```text id="vxzuc8"
Referential integrity constraint violation:
PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)
```

Điều này có nghĩa là chương trình đang cố gắng thêm một giao dịch vào bảng `transactions` với `user_id = 99`, nhưng trong bảng `users` không tồn tại người dùng có `id = 99`.

Vì bảng `transactions.user_id` đang tham chiếu đến `users.id` bằng khóa ngoại, cơ sở dữ liệu không cho phép thêm giao dịch cho một người dùng không tồn tại.

---

### 2.2. Nguyên nhân gốc rễ

Nguyên nhân gốc rễ không phải là lỗi cú pháp Java, mà là lỗi logic nghiệp vụ.

Hàm `saveTransaction()` đang insert trực tiếp giao dịch mà không kiểm tra trước:

```text id="l8ndzf"
userId có tồn tại trong bảng users hay không?
```

Khi `userId = 99` không tồn tại, database phát hiện vi phạm khóa ngoại và ném lỗi:

```text id="7fb0ex"
JdbcSQLIntegrityConstraintViolationException
```

Cách xử lý tốt hơn là kiểm tra người dùng trước khi insert. Nếu không tồn tại, chương trình chủ động ném ngoại lệ nghiệp vụ rõ nghĩa:

```text id="p18kum"
UserNotFoundException
```

Như vậy lỗi được kiểm soát ở tầng ứng dụng thay vì để database ném lỗi làm sập tiến trình.

---

## 3. Mã nguồn Java đã sửa đổi an toàn

### 3.1. `UserNotFoundException.java`

```java id="e2er2x"
public class UserNotFoundException extends Exception {

    public UserNotFoundException(Long userId) {
        super("User not found with id: " + userId);
    }
}
```

---

### 3.2. `InvalidTransactionException.java`

```java id="z4dhel"
public class InvalidTransactionException extends Exception {

    public InvalidTransactionException(String message) {
        super(message);
    }
}
```

---

### 3.3. `TransactionRepository.java`

```java id="lxirra"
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
     * Lưu giao dịch vào database.
     *
     * Trước khi INSERT, hàm kiểm tra userId có tồn tại
     * trong bảng users hay không để tránh lỗi Foreign Key.
     */
    public void saveTransaction(
            String transactionId,
            Long userId,
            double amount
    ) throws Exception {

        validateInput(
                transactionId,
                userId,
                amount
        );

        if (!userExists(userId)) {
            throw new UserNotFoundException(userId);
        }

        String sql = """
                INSERT INTO transactions (id, user_id, amount)
                VALUES (?, ?, ?)
                """;

        try (
                PreparedStatement ps =
                        connection.prepareStatement(sql)
        ) {
            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);

            ps.executeUpdate();
        }
    }

    /**
     * Kiểm tra dữ liệu đầu vào cơ bản.
     */
    private void validateInput(
            String transactionId,
            Long userId,
            double amount
    ) throws InvalidTransactionException {

        if (transactionId == null
                || transactionId.isBlank()) {

            throw new InvalidTransactionException(
                    "Transaction ID must not be null or blank"
            );
        }

        if (userId == null) {
            throw new InvalidTransactionException(
                    "User ID must not be null"
            );
        }

        if (amount <= 0) {
            throw new InvalidTransactionException(
                    "Amount must be greater than 0"
            );
        }
    }

    /**
     * Kiểm tra userId có tồn tại trong bảng users hay không.
     */
    private boolean userExists(Long userId)
            throws SQLException {

        String sql = """
                SELECT 1
                FROM users
                WHERE id = ?
                """;

        try (
                PreparedStatement ps =
                        connection.prepareStatement(sql)
        ) {
            ps.setLong(1, userId);

            try (
                    ResultSet rs = ps.executeQuery()
            ) {
                return rs.next();
            }
        }
    }
}
```

---

## 4. Giải thích mã nguồn đã sửa

Phiên bản mới bổ sung bước kiểm tra trước khi insert:

```java id="kh9a3l"
if (!userExists(userId)) {
    throw new UserNotFoundException(userId);
}
```

Hàm `userExists()` thực hiện truy vấn:

```sql id="e4zr6y"
SELECT 1 FROM users WHERE id = ?
```

Nếu không tìm thấy người dùng, chương trình chủ động ném `UserNotFoundException`. Nhờ vậy, lỗi được báo rõ ràng ở tầng nghiệp vụ thay vì để database ném lỗi khóa ngoại khó hiểu hơn.

Ngoài ra, code còn được cải thiện bằng cách:

* Kiểm tra `transactionId` không được rỗng.
* Kiểm tra `userId` không được null.
* Kiểm tra `amount` phải lớn hơn 0.
* Sử dụng `try-with-resources` để tự động đóng `PreparedStatement` và `ResultSet`.
* Vẫn dùng `PreparedStatement` để tránh nối chuỗi SQL thủ công.

---

## 5. Kết luận

Lỗi ban đầu là lỗi vi phạm khóa ngoại vì chương trình cố lưu giao dịch với `user_id = 99` nhưng bảng `users` không có người dùng tương ứng.

Cách sửa đúng là không để database phát hiện lỗi quá muộn, mà phải kiểm tra nghiệp vụ trước:

```text id="jsj2g7"
Nhận dữ liệu giao dịch
        ↓
Validate input
        ↓
Kiểm tra userId tồn tại
        ↓
Nếu không tồn tại: ném UserNotFoundException
        ↓
Nếu tồn tại: INSERT vào transactions
```

Sau khi sửa, mã nguồn an toàn hơn, dễ hiểu hơn và tránh để một lỗi dữ liệu làm sập toàn bộ tiến trình.
