# Bài 3: Thực hành Refactor Clean Code - Refinement Process

## Phần 1: Phân tích vi phạm Clean Code của đoạn mã gốc
Dưới đây là các lỗi của class `LedgerBalanceCalculator` ban đầu:
- **Lỗi Arrow Anti-Pattern:** Sử dụng if-else lồng nhau quá sâu lên tới 5 cấp, làm cho mã nguồn trở nên khó đọc, khó hiểu và phức tạp hóa luồng điều khiển.
- **Lỗi đặt tên biến vô nghĩa:** Các biến được đặt tên như `a`, `list` không thể hiện rõ ý nghĩa và mục đích sử dụng, vi phạm nghiêm trọng quy tắc đặt tên trong Clean Code.
- **Lỗi trùng lặp code (Duplicate code):** Đoạn mã thực hiện cộng dồn `total += a.getBalance()` bị lặp lại ở nhiều nhánh điều kiện khác nhau.
- **Lỗi thiếu khả năng theo dõi (Observability):** Không có cơ chế Logging để ghi nhận các thông tin cần thiết, gây khó khăn cho quá trình theo dõi, gỡ lỗi và kiểm tra khi có sự cố xảy ra.

## Phần 2: Thiết kế chuỗi Prompt Cải tiến (Refinement Chain)
Dưới đây là 3 câu Prompt tôi sẽ sử dụng để chat với AI nhằm cải tiến mã nguồn:

- **Vòng 1 (Robustness & Clean Code):** "Hãy refactor đoạn mã tính tổng số dư trên bằng kỹ thuật Guard Clauses (Return Early) để loại bỏ hoàn toàn if-else lồng nhau. Đồng thời đổi tên các biến 'a', 'list' thành các danh từ rõ nghĩa."
- **Vòng 2 (Maintainability & OOP):** "Rất tốt. Bây giờ hãy nâng cấp hàm vừa sửa bằng Java 17 Stream API để luồng xử lý mang tính khai báo (Declarative) và dễ đọc hơn. Thêm annotation @Transactional(readOnly = true) ở cấp độ class giả định chạy trong Spring Boot."
- **Vòng 3 (Logging & Context Tuning):** "Tuyệt vời. Cuối cùng, hãy tích hợp Lombok @Slf4j vào class. Bổ sung các câu lệnh log.info để in ra số lượng tài khoản đầu vào trước khi xử lý và in ra tổng tiền tính được trước khi return."

## Phần 3: Minh chứng chạy thực tế (Kết quả ở Vòng 3)
Dưới đây là toàn bộ đoạn mã Java hoàn chỉnh của class `LedgerBalanceCalculator` sau khi thực hiện Prompt Vòng 3:

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.transaction.annotation.Transactional;
import java.util.List;

@Slf4j
@Transactional(readOnly = true)
public class LedgerBalanceCalculator {

    public double calculateTotalBalance(List<Account> accounts, boolean activeOnly) {
        if (accounts == null || accounts.isEmpty()) {
            log.info("Processing 0 accounts. Total balance calculated: 0.0");
            return 0.0;
        }

        log.info("Processing {} accounts.", accounts.size());

        double totalBalance = accounts.stream()
                .filter(account -> !activeOnly || "ACTIVE".equals(account.getStatus()))
                .filter(account -> account.getBalance() > 0)
                .mapToDouble(Account::getBalance)
                .sum();

        log.info("Total balance calculated: {}", totalBalance);

        return totalBalance;
    }
}
```
