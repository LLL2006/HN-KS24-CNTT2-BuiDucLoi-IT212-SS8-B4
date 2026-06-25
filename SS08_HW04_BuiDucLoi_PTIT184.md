# Bài 4: Thực hành Viết Unit Test

## 1. Phác thảo các kịch bản kiểm thử biên

### Cho TransactionParser

- JSON rỗng hoặc null: phải trả về danh sách rỗng và không ném lỗi.
- JSON sai định dạng: phải log lỗi và trả về danh sách rỗng.
- JSON chứa amount âm hoặc không hợp lệ: phải bỏ qua dòng đó.
- JSON đúng định dạng: phải parse thành danh sách TransactionDTO hợp lệ.

### Cho LedgerBalanceCalculator

- Danh sách accounts null: phải trả về 0.0.
- Danh sách rỗng: phải trả về 0.0.
- Danh sách chứa tài khoản null hoặc số dư âm: phải bỏ qua các mục không hợp lệ.
- Khi activeOnly = true: chỉ tính tài khoản có trạng thái ACTIVE và số dư dương.
- Khi activeOnly = false: tính tất cả tài khoản có số dư dương.

## 2. Prompt kiểm thử logic tối ưu

Prompt:

Bạn là Senior QA Engineer chuyên về Java. Hãy viết bộ unit test bằng JUnit 5 kết hợp Mockito cho hai class sau:

1. TransactionParser
2. LedgerBalanceCalculator

Yêu cầu:

- Dùng JUnit 5.
- Dùng Mockito để mock dependency nếu cần.
- Viết test sạch, rõ ràng, có chú thích bằng tiếng Việt.
- Sử dụng @Mock và @InjectMocks khi phù hợp.
- Bao phủ các trường hợp biên sau:
  - TransactionParser: JSON rỗng, JSON sai định dạng, amount âm hoặc không hợp lệ, JSON đúng định dạng.
  - LedgerBalanceCalculator: accounts null, accounts rỗng, chứa account null hoặc balance âm, kiểm tra logic lọc theo activeOnly.
- Trả về toàn bộ mã nguồn test class hoàn chỉnh.

## 3. Minh chứng chạy thực tế (phản hồi mẫu của AI)

Phản hồi mẫu:

```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.List;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class TransactionParserTest {

    @Mock
    private ObjectMapper objectMapper;

    @InjectMocks
    private TransactionParser transactionParser;

    @Test
    void shouldReturnEmptyListWhenJsonIsBlank() throws Exception {
        // Trường hợp đầu vào JSON rỗng
        List<TransactionDTO> result = transactionParser.parse("   ");
        assertTrue(result.isEmpty());
    }

    @Test
    void shouldReturnEmptyListWhenJsonIsInvalid() throws Exception {
        // Trường hợp JSON bị lỗi định dạng
        when(objectMapper.readTree("{invalid"))
                .thenThrow(new JsonProcessingException("bad json") {});

        List<TransactionDTO> result = transactionParser.parse("{invalid");
        assertTrue(result.isEmpty());
    }

    @Test
    void shouldSkipInvalidAmount() throws Exception {
        // Trường hợp amount âm hoặc không hợp lệ
        String json = "[{\"id\":\"t1\",\"amount\":-10,\"status\":\"SUCCESS\",\"transactionDate\":\"2024-01-01T10:00:00\"}]";
        when(objectMapper.readTree(json)).thenReturn(objectMapper.readTree(json));

        List<TransactionDTO> result = transactionParser.parse(json);
        assertTrue(result.isEmpty());
    }

    @Test
    void shouldParseValidJson() throws Exception {
        // Trường hợp JSON đúng định dạng
        String json = "[{\"id\":\"t1\",\"amount\":100,\"status\":\"SUCCESS\",\"transactionDate\":\"2024-01-01T10:00:00\"}]";
        when(objectMapper.readTree(json)).thenReturn(objectMapper.readTree(json));

        List<TransactionDTO> result = transactionParser.parse(json);
        assertEquals(1, result.size());
        assertEquals("t1", result.get(0).id());
    }
}

@ExtendWith(MockitoExtension.class)
class LedgerBalanceCalculatorTest {

    @InjectMocks
    private LedgerBalanceCalculator calculator;

    @Test
    void shouldReturnZeroWhenAccountsIsNull() {
        // Danh sách tài khoản null
        double result = calculator.calculateTotalBalance(null, "HCM", true);
        assertEquals(0.0, result);
    }

    @Test
    void shouldReturnZeroWhenAccountsIsEmpty() {
        // Danh sách rỗng
        double result = calculator.calculateTotalBalance(List.of(), "HCM", true);
        assertEquals(0.0, result);
    }

    @Test
    void shouldIgnoreNullAndNegativeBalanceAccounts() {
        // Chứa account null và số dư âm
        Account account1 = new Account("HCM", "ACTIVE", -50);
        Account account2 = null;
        double result = calculator.calculateTotalBalance(List.of(account1, account2), "HCM", true);
        assertEquals(0.0, result);
    }

    @Test
    void shouldFilterByActiveStatusWhenActiveOnlyTrue() {
        // Chỉ tính tài khoản ACTIVE khi activeOnly = true
        Account active = new Account("HCM", "ACTIVE", 100);
        Account inactive = new Account("HCM", "INACTIVE", 200);
        double result = calculator.calculateTotalBalance(List.of(active, inactive), "HCM", true);
        assertEquals(100.0, result);
    }

    @Test
    void shouldIncludeAllPositiveBalanceAccountsWhenActiveOnlyFalse() {
        // Khi activeOnly = false, tính tất cả tài khoản có số dư dương
        Account active = new Account("HCM", "ACTIVE", 100);
        Account inactive = new Account("HCM", "INACTIVE", 200);
        double result = calculator.calculateTotalBalance(List.of(active, inactive), "HCM", false);
        assertEquals(300.0, result);
    }
}
```
