# Dap an lua chon: Phuong an B

## 1. Phan tich tai sao Phuong an B la toi uu nhat

Phuong an B la phuong an xuat sac nhat vi no tuan thu cac ky thuat dat prompt kiem thu logic cao cap sau:

- **Role Prompting ro rang:** Gan vai tro "Senior QA Engineer" giup dinh huong mo hinh AI sinh ra cac ca kiem thu co tinh toan dien, chu dao, tap trung vao do bao phu (coverage) chu khong chi kiem thu qua loa.
- **Dinh nghia cong nghe cu the:** Chi dinh phien ban framework kiem thu JUnit 5 va ky thuat cu the la Parameterized Test (`@ParameterizedTest`, `@ValueSource`). Ky thuat nay giup viet code test cuc ky ngan gon, tranh lap lai code (DRY - Don't Repeat Yourself) khi muon kiem tra hang loat gia tri dau vao khac nhau.
- **Vach ra danh sach Edge Cases chi tiet:** Diem dac biet cua Phuong an B la no cung cap han mot danh sach cac test case bien va ngoai le can bao phu:
  - Mật khẩu null và chuỗi rỗng (Null & Empty checks).
  - Chuỗi chứa khoảng trắng (Whitespace checks).
  - Độ dài biên dưới (7 ký tự - loi) và biên tren (21 ký tự - loi).
  - Thiếu từng thành phần đơn lẻ (thiếu hoa, thiếu số, thiếu ký tự đặc biệt).
  Dieu nay loai bo kha nang AI bo sot cac kiem tra ranh gioi va dieu kien bien nhay cam.
- **Yeu cau dau ra truc quan:** Ma nguon Java JUnit 5 hoan chinh di kem voi giai thich chi tiet giup nha phat trien de dang doc hieu va ap dung ngay vao du an.

---

## 2. Phan tich ly do loai tru cac phuong an con lai

### Phuong an A:
- Prompt qua ngan gon va thieu thong tin nghiep vu (Under-specified): AI se khong biet quy tac mat khau hop le la gi (do dai bao nhieu, ky tu nao) va cung khong biet phai su dung framework kiem thu nao (JUnit 4, JUnit 5 hay TestNG).
- Code phat sinh thuong se kem chat luong: AI co xu huong viet tung phuong thuc test rieng le cho tung ca thu nghiem, gay ra su lap lai code khong can thiet va thieu di cac truong hop bien nghiem ngat nhu null, chuoi rong hay khoang trang.

### Phuong an C:
- Phai phan kiem thu (Anti-pattern): Phuong an nay co y dinh tron tranh viec viet unit test bang cach dung regex ngan hon. Trong thuc te phat trien phan mem, viet regex phuc tap cang can phai viet Unit Test de kiem chung tinh dung dan vi regex rat de sai sot va kho doc. Viec khong viet test se de lai lo hong bao mat lon va loi logic nghiep vu ma khong bi phat hien.

---

## 3. Ma nguon JUnit 5 test class do AI sinh ra tu Phuong an B

Gia su lop PasswordValidator duoc dinh nghia nhu sau:

```java
package com.quickpay.validation;

public class PasswordValidator {

    /**
     * Kiem tra mat khau hop le:
     * - Do dai tu 8 den 20 ky tu.
     * - Co it nhat 1 chu hoa, 1 chu thuong, 1 chu so va 1 ky tu dac biet (@, #, $, %).
     * - Khong chua khoang trang.
     */
    public boolean isValid(String password) {
        if (password == null || password.length() < 8 || password.length() > 20) {
            return false;
        }
        
        boolean hasUpper = false;
        boolean hasLower = false;
        boolean hasDigit = false;
        boolean hasSpecial = false;
        
        String specialChars = "@#$%";

        for (char c : password.toCharArray()) {
            if (Character.isWhitespace(c)) {
                return false; // Mat khau khong duoc chua khoang trang
            }
            if (Character.isUpperCase(c)) {
                hasUpper = true;
            } else if (Character.isLowerCase(c)) {
                hasLower = true;
            } else if (Character.isDigit(c)) {
                hasDigit = true;
            } else if (specialChars.indexOf(c) != -1) {
                hasSpecial = true;
            }
        }

        return hasUpper && hasLower && hasDigit && hasSpecial;
    }
}
```

Duoi day la lop Unit Test hoan chinh sinh ra tu prompt toi uu:

```java
package com.quickpay.validation;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullAndEmptySource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertTrue;

class PasswordValidatorTest {

    private PasswordValidator validator;

    @BeforeEach
    void setUp() {
        validator = new PasswordValidator();
    }

    @ParameterizedTest
    @ValueSource(strings = {
        "Abcde12@",      // 8 ky tu, du tieu chuan
        "VeryStrong1#",  // 12 ky tu, du tieu chuan
        "A1b#C2d$E3f%G4h!" // 16 ky tu, du tieu chuan
    })
    @DisplayName("Nen tra ve true voi cac mat khau hop le va du manh")
    void shouldReturnTrueForValidPasswords(String password) {
        assertTrue(validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
        "Short1@",           // Quá ngắn: 7 ký tự (biên dưới - 1)
        "VeryLongPassword12345678@", // Quá dài: 26 ký tự (biên trên + 6)
        "         ",         // Chỉ chứa khoảng trắng
        "Abc 123@",          // Chứa khoảng trắng ở giữa
        "abcde12@",          // Thiếu chữ hoa
        "ABCDE12@",          // Thiếu chữ thường
        "Abcdefgh@",         // Thiếu chữ số
        "Abcdefg1",          // Thiếu ký tự đặc biệt
        "Abcde12&"           // Ký tự đặc biệt không nằm trong tập hợp cho phép (@, #, $, %)
    })
    @DisplayName("Nen tra ve false voi cac mat khau vi pham dieu kien bien hoac quy tac cu phap")
    void shouldReturnFalseForInvalidPasswords(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest
    @NullAndEmptySource
    @DisplayName("Nen tra ve false neu mat khau bi null hoac rong")
    void shouldReturnFalseForNullAndEmptyPasswords(String password) {
        assertFalse(validator.isValid(password));
    }
}
```

### Giai thich chi tiet cac test case duoc kiem thu:

1. **`shouldReturnTrueForValidPasswords`**: Kiem thu cac mat khau dat chuan de dam bao he thong khong bi false-alarm (tu choi mat khau dung).
2. **`shouldReturnFalseForInvalidPasswords`**: Kiem thu toan bo cac ranh gioi va thieu hut logic thanh phan:
   - "Short1@": Kiem tra do dai duoi nguong cho phep (7 ky tu).
   - "VeryLongPassword12345678@": Kiem tra vuot qua nguong cho phep (26 ky tu).
   - Ca test chua khoang trang o giua va chua toan khoang trang de dam bao tinh toan ven ve bao mat.
   - Cac ca test thieu tung phan (chu hoa, thuong, so, ky tu dac biet hop le).
3. **`shouldReturnFalseForNullAndEmptyPasswords`**: Su dung `@NullAndEmptySource` de truyen ca gia tri `null` va chuoi rong `""` vao tham so, kiem tra an toan de phong chuong trinh gap loi NullPointerException khi chay runtime.
