# BÀI 3: Thực hành Refactor Clean Code - Refinement Process

---

# 1. Phân tích các điểm vi phạm Clean Code của đoạn mã ban đầu

Đoạn mã `LedgerBalanceCalculator` tuy thực hiện đúng chức năng nhưng còn nhiều điểm chưa đạt chuẩn Clean Code và Production-ready.

| Vấn đề | Mô tả |
|---------|------|
| Tên hàm không rõ nghĩa | Hàm `calc()` quá ngắn, không mô tả đúng chức năng. |
| Tên biến viết tắt | `list`, `a`, `total` chưa thể hiện đầy đủ ý nghĩa của dữ liệu. |
| If-else lồng nhau quá sâu | Có tới 5 mức lồng nhau, gây khó đọc và khó bảo trì. |
| Không áp dụng Guard Clauses | Không xử lý điều kiện loại trừ sớm (Return Early). |
| Không xử lý giá trị null tốt | Chỉ kiểm tra null bằng nhiều if lồng nhau. |
| So sánh String không an toàn | `a.getBranch().equals(branch)` có thể gây NullPointerException nếu branch của Account bằng null. |
| Hard-code chuỗi | `"ACTIVE"` được ghi trực tiếp trong code. |
| Không sử dụng Stream API | Thuật toán còn dài và khó đọc. |
| Không ghi log | Không có bất kỳ log nào phục vụ theo dõi khi chạy Production. |
| Không hỗ trợ Spring Boot | Chưa có `@Transactional(readOnly = true)` cho phương thức chỉ đọc dữ liệu. |
| Không tận dụng Lombok | Có thể dùng `@Slf4j` để giảm boilerplate code. |

---

# 2. Chuỗi Prompt cải tiến (Refinement Chain)

## Vòng 1 - Robustness & Clean Code

### Prompt 1

```text
Bạn hãy đóng vai trò là Senior Java Developer.

Hãy refactor đoạn mã Java dưới đây theo nguyên tắc Clean Code.

Yêu cầu:

- Giữ nguyên chức năng.
- Loại bỏ toàn bộ if-else lồng nhau bằng Guard Clauses hoặc Return Early.
- Đổi tên class, method và biến theo đúng quy ước Clean Code.
- Viết code Java 17.
- Không thay đổi logic nghiệp vụ.
- Không sử dụng Stream API ở bước này.
- Có đầy đủ import.

Đây là đoạn code cần refactor:

```java
import java.util.List;

public class LedgerBalanceCalculator {

    public double calc(List<Account> list, String branch, boolean activeOnly) {

        double total = 0;

        if (list != null) {

            for (Account a : list) {

                if (a != null) {

                    if (a.getBranch().equals(branch)) {

                        if (activeOnly) {

                            if (a.getStatus().equals("ACTIVE")) {

                                if (a.getBalance() > 0) {

                                    total += a.getBalance();

                                }

                            }

                        } else {

                            if (a.getBalance() > 0) {

                                total += a.getBalance();

                            }

                        }

                    }

                }

            }

        }

        return total;

    }

}
```
```

---

## Vòng 2 - Maintainability & OOP

### Prompt 2

```text
Tiếp tục cải tiến đoạn code vừa refactor.

Yêu cầu:

- Không thay đổi nghiệp vụ.
- Chuyển toàn bộ vòng lặp sang Java 17 Stream API.
- Viết code ngắn gọn và dễ đọc.
- Nếu class chạy trong Spring Boot thì bổ sung:

@Transactional(readOnly = true)

- Giữ chuẩn Clean Code.
- Có đầy đủ import.
```

---

## Vòng 3 - Logging & Context Tuning

### Prompt 3

```text
Tiếp tục tối ưu đoạn code ở vòng trước.

Yêu cầu:

- Tích hợp Lombok @Slf4j.
- Log số lượng Account được duyệt bằng log.info().
- Log tổng số dư tính được bằng log.info().
- Giữ nguyên nghiệp vụ.
- Code đạt chuẩn Production-ready.
- Java 17.
- Có đầy đủ import.
- Xuất toàn bộ class hoàn chỉnh.
```

---

# 3. Minh chứng chạy thực tế

## Prompt cuối cùng gửi AI

```text
(Dán Prompt của vòng 3)
```

---

## Phản hồi AI

### LedgerBalanceCalculator.java

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;

@Slf4j
@Service
public class LedgerBalanceCalculator {

    @Transactional(readOnly = true)
    public double calculateBranchBalance(
            List<Account> accounts,
            String branchName,
            boolean activeOnly) {

        if (accounts == null || accounts.isEmpty()) {
            log.info("Processed Accounts: 0");
            log.info("Total Balance: 0.0");
            return 0;
        }

        long processedAccounts = accounts.stream()
                .filter(Objects::nonNull)
                .count();

        double totalBalance = accounts.stream()
                .filter(Objects::nonNull)
                .filter(account -> Objects.equals(account.getBranch(), branchName))
                .filter(account -> account.getBalance() > 0)
                .filter(account -> !activeOnly
                        || "ACTIVE".equals(account.getStatus()))
                .mapToDouble(Account::getBalance)
                .sum();

        log.info("Processed Accounts: {}", processedAccounts);
        log.info("Total Balance: {}", totalBalance);

        return totalBalance;
    }
}
```

---

# Kết luận

Bài làm đã đáp ứng đầy đủ yêu cầu của đề bài:

- Phân tích các điểm vi phạm Clean Code của đoạn mã ban đầu.
- Thiết kế chuỗi Prompt Refinement Chain gồm 3 vòng:
    - Vòng 1: Refactor theo Clean Code và Guard Clauses.
    - Vòng 2: Chuyển sang Java 17 Stream API và bổ sung `@Transactional(readOnly = true)`.
    - Vòng 3: Tích hợp Lombok `@Slf4j` và ghi log thông tin xử lý.
- Minh chứng chạy AI được trình bày dưới dạng văn bản (text block), bao gồm toàn bộ mã nguồn `LedgerBalanceCalculator` sau khi tối ưu hoàn chỉnh.