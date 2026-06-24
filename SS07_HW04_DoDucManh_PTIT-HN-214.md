
# BÀI 4: Phân tích & Lựa chọn (Prompt yêu cầu thêm test case, kiểm thử logic)

## Đáp án

**Chọn: Phương án B.**

## Giải thích

Phương án **B** là lựa chọn tối ưu vì áp dụng đầy đủ các thành phần của một prompt chất lượng:

- **Role:** Đóng vai Senior QA Engineer giúp AI tập trung vào góc nhìn kiểm thử.
- **Goal:** Viết unit test cho `PasswordValidator`.
- **Context:** Xác định rõ đối tượng cần kiểm thử.
- **Constraint:** Yêu cầu sử dụng JUnit 5, Parameterized Test và bao phủ đầy đủ các trường hợp biên như `null`, chuỗi rỗng, quá ngắn, quá dài, thiếu chữ hoa, chữ thường, chữ số, ký tự đặc biệt,...
- **Format:** Trả về mã nguồn Java hoàn chỉnh kèm giải thích.

Nhờ các yêu cầu cụ thể này, AI sẽ sinh ra bộ test đầy đủ, dễ bảo trì và có độ bao phủ cao.

### Nhược điểm của các phương án còn lại

**Phương án A**

- Prompt quá chung chung.
- Không yêu cầu JUnit 5 hay Parameterized Test.
- Không yêu cầu kiểm thử các trường hợp biên.
- Dễ tạo bộ test thiếu hoặc chưa đủ độ bao phủ.

**Phương án C**

- Sai mục tiêu của bài toán.
- Tập trung viết lại `PasswordValidator` thay vì viết Unit Test.
- Không giúp kiểm chứng tính đúng đắn của logic.

---

# Mã nguồn JUnit 5

````java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.*;

public class PasswordValidatorTest {

    @ParameterizedTest
    @ValueSource(strings = {
            "Password@1",
            "Java#2025",
            "Hello$123",
            "Abcdef1%"
    })
    void shouldAcceptValidPasswords(String password) {
        assertTrue(PasswordValidator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "",
            "Pass1@",
            "abcdefg1@",
            "ABCDEFG1@",
            "Password@",
            "Password1",
            "Password 1@",
            "ThisPasswordIsWayTooLong123@"
    })
    void shouldRejectInvalidPasswords(String password) {
        assertFalse(PasswordValidator.isValid(password));
    }

    @Test
    void shouldRejectNullPassword() {
        assertFalse(PasswordValidator.isValid(null));
    }

    @Test
    void shouldRejectSevenCharacters() {
        assertFalse(PasswordValidator.isValid("Ab1@abc"));
    }

    @Test
    void shouldRejectTwentyOneCharacters() {
        assertFalse(
                PasswordValidator.isValid("Abcdefghijklmnopqr1@X")
        );
    }

    @Test
    void shouldRejectWithoutUppercase() {
        assertFalse(
                PasswordValidator.isValid("password1@")
        );
    }

    @Test
    void shouldRejectWithoutLowercase() {
        assertFalse(
                PasswordValidator.isValid("PASSWORD1@")
        );
    }

    @Test
    void shouldRejectWithoutDigit() {
        assertFalse(
                PasswordValidator.isValid("Password@")
        );
    }

    @Test
    void shouldRejectWithoutSpecialCharacter() {
        assertFalse(
                PasswordValidator.isValid("Password1")
        );
    }
}