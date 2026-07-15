# Bài 5: Bài Tập Sáng Tạo - Xây Dựng Workflow Tích Hợp

## 1. Thiết kế luồng xử lý
- **Input:**
  - Tổng số tiền đơn hàng (VD: 500.000 VNĐ) - Kiểu: `double` hoặc `BigDecimal`.
  - Ngày thực hiện giao dịch - Kiểu: `LocalDate` hoặc `boolean isWeekend`.
  - Hạng thành viên của khách hàng - Kiểu: `enum` hoặc `boolean isVip`.
- **Output:**
  - Tổng số điểm thưởng khách hàng nhận được - Kiểu: `int` (số nguyên, có thể làm tròn xuống hoặc lên theo quy tắc, ở đây mặc định làm tròn xuống cho an toàn).

**Luồng tính toán (Sơ đồ ASCII):**
```text
[Bắt đầu: Nhận OrderValue, isWeekend, isVip]
                     |
                     v
[Bước 1: Tính điểm cơ bản]
Base Points = OrderValue / 100,000
                     |
                     v
[Bước 2: Kiểm tra Cuối tuần?]
Nếu isWeekend == true  => Points = Base Points * 2
Nếu isWeekend == false => Points = Base Points
                     |
                     v
[Bước 3: Kiểm tra hạng VIP?]
Nếu isVip == true  => Final Points = Points + (Points * 0.2)
Nếu isVip == false => Final Points = Points
                     |
                     v
[Kết thúc: Trả về Final Points (kiểu int, làm tròn xuống)]
```

## 2. Xây dựng Workflow / Mega-Prompt
Đây là đoạn Mega-Prompt được sử dụng để đóng vai trò AI Solution Architect và yêu cầu LLM sinh mã nguồn chuẩn:

```text
Bạn là một AI Solution Architect và Senior Java Developer. Hãy chuyển hóa quy tắc nghiệp vụ sau thành mã nguồn thực tế đạt chuẩn production bằng Java.

Quy tắc tính điểm thưởng (Loyalty Points):
- Cứ tiêu 100.000 VNĐ thì được 1 điểm thưởng.
- Nếu mua hàng vào cuối tuần (Thứ 7, Chủ Nhật) thì tổng số điểm được nhân đôi.
- Khách hàng thuộc hạng VIP luôn được cộng thêm 20% vào số điểm cuối cùng (sau khi đã tính các ưu đãi khác).

Yêu cầu đầu ra:
1. Viết một class `LoyaltyPointCalculator` chứa phương thức `calculatePoints(double orderValue, boolean isWeekend, boolean isVip)` trả về kiểu `int` (Làm tròn xuống).
2. Thêm Javadoc giải thích chi tiết cho class và phương thức.
3. Viết một class `LoyaltyPointCalculatorTest` sử dụng JUnit 5 để bao phủ (cover) toàn bộ các trường hợp, bao gồm cả Edge Cases (ví dụ: đơn hàng có giá trị âm, đơn hàng dưới 100k, giá trị lẻ).
Chỉ trả về mã code và giải thích ngắn gọn.
```

## 3. Kiểm chứng thực tế (Log Text)
*Dưới đây là mô phỏng quá trình trò chuyện với LLM dựa trên Mega-Prompt ở trên:*

**User:**
Bạn là một AI Solution Architect và Senior Java Developer. Hãy chuyển hóa quy tắc nghiệp vụ sau thành mã nguồn thực tế đạt chuẩn production bằng Java.
Quy tắc tính điểm thưởng (Loyalty Points):
- Cứ tiêu 100.000 VNĐ thì được 1 điểm thưởng.
- Nếu mua hàng vào cuối tuần (Thứ 7, Chủ Nhật) thì tổng số điểm được nhân đôi.
- Khách hàng thuộc hạng VIP luôn được cộng thêm 20% vào số điểm cuối cùng (sau khi đã tính các ưu đãi khác).
Yêu cầu đầu ra:
1. Viết một class `LoyaltyPointCalculator` chứa phương thức `calculatePoints(double orderValue, boolean isWeekend, boolean isVip)` trả về kiểu `int` (Làm tròn xuống).
2. Thêm Javadoc giải thích chi tiết cho class và phương thức.
3. Viết một class `LoyaltyPointCalculatorTest` sử dụng JUnit 5 để bao phủ (cover) toàn bộ các trường hợp, bao gồm cả Edge Cases (ví dụ: đơn hàng có giá trị âm, đơn hàng dưới 100k, giá trị lẻ).

**AI:**
Chào bạn, dưới đây là mã nguồn Java đạt chuẩn production cùng với bộ Unit Test sử dụng JUnit 5.

### 1. Mã nguồn Production (Logic)
```java
/**
 * Lớp tính toán điểm thưởng (Loyalty Points) dựa trên giá trị đơn hàng,
 * thời gian giao dịch và hạng thành viên của khách hàng.
 */
public class LoyaltyPointCalculator {

    private static final double POINT_EXCHANGE_RATE = 100000.0;
    private static final int WEEKEND_MULTIPLIER = 2;
    private static final double VIP_BONUS_RATE = 0.2;

    /**
     * Tính toán tổng số điểm thưởng.
     *
     * @param orderValue Giá trị đơn hàng (VNĐ)
     * @param isWeekend  true nếu giao dịch thực hiện vào Thứ 7, Chủ Nhật
     * @param isVip      true nếu khách hàng là VIP
     * @return Số điểm thưởng đạt được (đã được làm tròn xuống thành số nguyên)
     */
    public int calculatePoints(double orderValue, boolean isWeekend, boolean isVip) {
        if (orderValue <= 0) {
            return 0; // Xử lý edge case: Giá trị đơn hàng không hợp lệ
        }

        // Bước 1: Điểm cơ bản
        int basePoints = (int) (orderValue / POINT_EXCHANGE_RATE);

        // Bước 2: Nhân đôi điểm nếu vào cuối tuần
        int pointsAfterWeekend = isWeekend ? basePoints * WEEKEND_MULTIPLIER : basePoints;

        // Bước 3: Thưởng thêm 20% cho thành viên VIP
        double finalPoints = isVip ? pointsAfterWeekend * (1 + VIP_BONUS_RATE) : pointsAfterWeekend;

        // Trả về kết quả làm tròn xuống
        return (int) Math.floor(finalPoints);
    }
}
```

### 2. Unit Test (JUnit 5)
```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertEquals;

public class LoyaltyPointCalculatorTest {

    private final LoyaltyPointCalculator calculator = new LoyaltyPointCalculator();

    @Test
    void testNormalDayNonVip() {
        // 550,000 / 100,000 = 5 điểm
        assertEquals(5, calculator.calculatePoints(550000, false, false));
    }

    @Test
    void testWeekendNonVip() {
        // 550,000 / 100,000 = 5. Cuối tuần x2 = 10 điểm
        assertEquals(10, calculator.calculatePoints(550000, true, false));
    }

    @Test
    void testNormalDayVip() {
        // 500,000 / 100,000 = 5. VIP +20% = 6 điểm
        assertEquals(6, calculator.calculatePoints(500000, false, true));
    }

    @Test
    void testWeekendVip() {
        // 500,000 / 100,000 = 5. Cuối tuần x2 = 10. VIP +20% = 12 điểm
        assertEquals(12, calculator.calculatePoints(500000, true, true));
    }

    @Test
    void testNegativeOrderValue() {
        // Edge case: Đơn hàng âm
        assertEquals(0, calculator.calculatePoints(-150000, true, true));
    }

    @Test
    void testOrderValueLessThan100k() {
        // Edge case: Đơn hàng nhỏ hơn 100k -> 0 điểm
        assertEquals(0, calculator.calculatePoints(99000, true, true));
    }

    @Test
    void testDecimalPointsFlooring() {
        // 500,000 -> Base = 5. Cuối tuần -> 10
        // Thử nghiệm với VIP: 10 + 20% = 12 (tròn)
        // Nếu lẻ: VD base = 7, Cuối tuần x2 = 14, VIP = 14 + 14*0.2 = 16.8 -> floor thành 16
        // Order: 750,000
        assertEquals(16, calculator.calculatePoints(750000, true, true));
    }
}
```
*Tất cả các test case đều đã được thiết kế để bao phủ toàn bộ luồng nghiệp vụ và các giá trị dị biệt (âm, không đạt ngưỡng).*
