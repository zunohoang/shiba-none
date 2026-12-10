# Lời giải Đề thi Giữa kỳ — Ca 2 (Đề 04, 05, 06)

---

## ĐỀ SỐ 04: `sumEven(int[] numbers)`

### 1. Đánh số mã nguồn và Đồ thị luồng điều khiển nhị phân

```java
int sumEven(int[] numbers) {
    if (numbers == null)                            // (1)
        return 0;                                   // (2)

    int sum = 0;                                    // (3)
    int i = 0;

    while (i < numbers.length) {                    // (4)
        if (numbers[i] >= 0                         // (5)
            && numbers[i] % 2 == 0) {               // (6)
            sum += numbers[i];                      // (7)
        }
        i++;                                        // (8)
    }

    return sum;                                     // (9)
}
```

```mermaid
flowchart TD
    start((start)) --> 1((1))
    1 -->|Đúng| 2((2))
    2 --> e((end))
    1 -->|Sai| 3((3))
    3 --> 4((4))
    4 -->|Đúng| 5((5))
    4 -->|Sai| 9((9))
    9 --> e
    5 -->|Đúng| 6((6))
    5 -->|Sai| 8((8))
    6 -->|Đúng| 7((7))
    6 -->|Sai| 8
    7 --> 8
    8 --> 4
```

### 2. Độ phức tạp của đồ thị

- Số nút điều kiện nhị phân: `P = 4` (các nút `1, 4, 5, 6`).
- `C(Vg) = P + 1 = 4 + 1 = 5`.
- Kiểm tra chéo: `N = 11` (`start, 1..9, end`), `E = 14` -> `C(Vg) = E - N + 2 = 14 - 11 + 2 = 5`.
- Kết luận: Cần xác định **5 đường thi hành tuyến tính độc lập**.

### 3. Các đường thi hành tuyến tính độc lập

| Path | The actual Path of it |
| --- | --- |
| P1 | start -> 1 -> 2 -> end |
| P2 | start -> 1 -> 3 -> 4 -> 9 -> end |
| P3 | start -> 1 -> 3 -> 4 -> 5 -> 8 -> 4 -> ... -> 9 -> end |
| P4 | start -> 1 -> 3 -> 4 -> 5 -> 6 -> 8 -> 4 -> ... -> 9 -> end |
| P5 | start -> 1 -> 3 -> 4 -> 5 -> 6 -> 7 -> 8 -> 4 -> ... -> 9 -> end |

### 4. Bảng các testcase

Hàm duyệt toàn bộ mảng `numbers` với độ dài đầu vào thay đổi (không có giới hạn lặp cố định `n` từ đề bài), nên áp dụng 4 ca kiểm thử vòng lặp đầu (`0, 1, 2, k > 2`).

| ID | Path that it uses | Input | Expected Output | Note |
| --- | --- | --- | --- | --- |
| TC1 | P1 | `numbers = null` | `0` | Mảng null |
| TC2 / TCL0 | P2 | `numbers = {}` | `0` | Mảng rỗng (**Lặp 0 lần** — `TCL0`) |
| TC3 / TCL1 | P3 | `numbers = {-4}` | `0` | Phần tử âm `< 0` (**Lặp 1 lần** — `TCL1`) |
| TC4 / TCL2 | P4 | `numbers = {3, 5}` | `0` | Các phần tử dương lẻ (**Lặp 2 lần** — `TCL2`) |
| TC5 / TCLk | P5 | `numbers = {2, 3, -2, 6}` | `8` | Có số chẵn dương, cộng vào `sum` (**Lặp `k = 4` lần** — `TCLk`) |

### 5. Cài đặt JUnit 5

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import org.junit.jupiter.api.Test;

public class SumEvenTest {
    @Test void testTC1_NullArray() { assertEquals(0, Solution.sumEven(null)); }
    @Test void testTC2_EmptyArray() { assertEquals(0, Solution.sumEven(new int[]{})); }
    @Test void testTC3_NegativeLoop1() { assertEquals(0, Solution.sumEven(new int[]{-4})); }
    @Test void testTC4_OddLoop2() { assertEquals(0, Solution.sumEven(new int[]{3, 5})); }
    @Test void testTC5_MixedLoopK() { assertEquals(8, Solution.sumEven(new int[]{2, 3, -2, 6})); }
}
```

---

## ĐỀ SỐ 05: `countPassed(double[] scores)`

### 1. Đánh số mã nguồn và Đồ thị luồng điều khiển nhị phân

```java
int countPassed(double[] scores) {
    if (scores == null)                             // (1)
        return 0;                                   // (2)

    int passed = 0;                                 // (3)
    int i = 0;

    while (i < scores.length) {                     // (4)
        if (scores[i] >= 5.0) {                     // (5)
            passed++;                               // (6)
        }
        i++;                                        // (7)
    }

    if (passed == 0) {                              // (8)
        return 0;                                   // (9)
    }

    return passed;                                  // (10)
}
```

```mermaid
flowchart TD
    start((start)) --> 1((1))
    1 -->|Đúng| 2((2))
    2 --> e((end))
    1 -->|Sai| 3((3))
    3 --> 4((4))
    4 -->|Đúng| 5((5))
    4 -->|Sai| 8((8))
    5 -->|Đúng| 6((6))
    5 -->|Sai| 7((7))
    6 --> 7
    7 --> 4
    8 -->|Đúng| 9((9))
    8 -->|Sai| 10((10))
    9 --> e
    10 --> e
```

### 2. Độ phức tạp của đồ thị

- Số nút điều kiện nhị phân: `P = 4` (`1, 4, 5, 8`).
- `C(Vg) = P + 1 = 4 + 1 = 5`.
- Kiểm tra chéo: `N = 12`, `E = 15` -> `E - N + 2 = 15 - 12 + 2 = 5`.

### 3. Các đường thi hành tuyến tính độc lập

| Path | The actual Path of it |
| --- | --- |
| P1 | start -> 1 -> 2 -> end |
| P2 | start -> 1 -> 3 -> 4 -> 8 -> 9 -> end |
| P3 | start -> 1 -> 3 -> 4 -> 5 -> 7 -> 4 -> ... -> 8 -> 9 -> end |
| P4 | start -> 1 -> 3 -> 4 -> 5 -> 6 -> 7 -> 4 -> ... -> 8 -> 10 -> end |
| P5 | start -> 1 -> 3 -> 4 -> 5 -> 7 -> 4 -> 5 -> 6 -> 7 -> 4 -> ... -> 8 -> 10 -> end |

### 4. Bảng các testcase

Hàm duyệt toàn bộ mảng `scores` không cố định giới hạn `n`, áp dụng 4 mức lặp (`0, 1, 2, k > 2`) gộp vào các `TC` cơ bản.

| ID | Path that it uses | Input | Expected Output | Note |
| --- | --- | --- | --- | --- |
| TC1 | P1 | `scores = null` | `0` | Danh sách điểm null |
| TC2 / TCL0 | P2 | `scores = {}` | `0` | Mảng rỗng (**Lặp 0 lần** — `TCL0`) |
| TC3 / TCL1 | P3 | `scores = {4.5}` | `0` | Không có sinh viên đạt, `passed == 0` (**Lặp 1 lần** — `TCL1`) |
| TC4 / TCL2 | P4 | `scores = {5.0, 8.5}` | `2` | Có sinh viên đạt (**Lặp 2 lần** — `TCL2`) |
| TC5 / TCLk | P5 | `scores = {3.0, 5.0, 4.9, 9.0}` | `2` | Kết hợp trượt và đạt (**Lặp `k = 4` lần** — `TCLk`) |

### 5. Cài đặt JUnit 5

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import org.junit.jupiter.api.Test;

public class CountPassedTest {
    @Test void testTC1_Null() { assertEquals(0, Solution.countPassed(null)); }
    @Test void testTC2_EmptyLoop0() { assertEquals(0, Solution.countPassed(new double[]{})); }
    @Test void testTC3_NonePassedLoop1() { assertEquals(0, Solution.countPassed(new double[]{4.5})); }
    @Test void testTC4_PassedLoop2() { assertEquals(2, Solution.countPassed(new double[]{5.0, 8.5})); }
    @Test void testTC5_MixedLoopK() { assertEquals(2, Solution.countPassed(new double[]{3.0, 5.0, 4.9, 9.0})); }
}
```

---

## ĐỀ SỐ 06: `calculateTotal(double[] prices)`

### 1. Đánh số mã nguồn và Đồ thị luồng điều khiển nhị phân

```java
double calculateTotal(double[] prices) {
    if (prices == null)                             // (1)
        return 0;                                   // (2)

    double total = 0;                               // (3)
    int i = 0;

    while (i < prices.length) {                     // (4)
        if (prices[i] > 0) {                        // (5)
            total += prices[i];                     // (6)
        }
        i++;                                        // (7)
    }

    if (total >= 1000000) {                         // (8)
        total = total * 0.9;                        // (9)
    }

    return total;                                   // (10)
}
```

```mermaid
flowchart TD
    start((start)) --> 1((1))
    1 -->|Đúng| 2((2))
    2 --> e((end))
    1 -->|Sai| 3((3))
    3 --> 4((4))
    4 -->|Đúng| 5((5))
    4 -->|Sai| 8((8))
    5 -->|Đúng| 6((6))
    5 -->|Sai| 7((7))
    6 --> 7
    7 --> 4
    8 -->|Đúng| 9((9))
    8 -->|Sai| 10((10))
    9 --> 10
    10 --> e
```

### 2. Độ phức tạp của đồ thị

- Số nút điều kiện nhị phân: `P = 4` (`1, 4, 5, 8`).
- `C(Vg) = P + 1 = 4 + 1 = 5`.
- Kiểm tra chéo: `N = 12`, `E = 15` -> `E - N + 2 = 5`.

### 3. Các đường thi hành tuyến tính độc lập

| Path | The actual Path of it |
| --- | --- |
| P1 | start -> 1 -> 2 -> end |
| P2 | start -> 1 -> 3 -> 4 -> 8 -> 10 -> end |
| P3 | start -> 1 -> 3 -> 4 -> 5 -> 7 -> 4 -> ... -> 8 -> 10 -> end |
| P4 | start -> 1 -> 3 -> 4 -> 5 -> 6 -> 7 -> 4 -> ... -> 8 -> 10 -> end |
| P5 | start -> 1 -> 3 -> 4 -> 5 -> 6 -> 7 -> 4 -> ... -> 8 -> 9 -> 10 -> end |

### 4. Bảng các testcase

| ID | Path that it uses | Input | Expected Output | Note |
| --- | --- | --- | --- | --- |
| TC1 | P1 | `prices = null` | `0.0` | Danh sách giá null |
| TC2 / TCL0 | P2 | `prices = {}` | `0.0` | Mảng rỗng (**Lặp 0 lần** — `TCL0`) |
| TC3 / TCL1 | P3 | `prices = {-50000}` | `0.0` | Giá không hợp lệ `<= 0` (**Lặp 1 lần** — `TCL1`) |
| TC4 / TCL2 | P4 | `prices = {200000, 300000}` | `500000.0` | Tổng `< 1.000.000`, không giảm giá (**Lặp 2 lần** — `TCL2`) |
| TC5 / TCLk | P5 | `prices = {500000, -100, 300000, 200000}` | `900000.0` | Tổng `>= 1.000.000`, giảm 10% (**Lặp `k = 4` lần** — `TCLk`) |

### 5. Cài đặt JUnit 5

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import org.junit.jupiter.api.Test;

public class CalculateTotalTest {
    @Test void testTC1_Null() { assertEquals(0.0, Solution.calculateTotal(null), 1e-6); }
    @Test void testTC2_EmptyLoop0() { assertEquals(0.0, Solution.calculateTotal(new double[]{}), 1e-6); }
    @Test void testTC3_InvalidLoop1() { assertEquals(0.0, Solution.calculateTotal(new double[]{-50000}), 1e-6); }
    @Test void testTC4_NoDiscountLoop2() { assertEquals(500000.0, Solution.calculateTotal(new double[]{200000, 300000}), 1e-6); }
    @Test void testTC5_DiscountLoopK() { assertEquals(900000.0, Solution.calculateTotal(new double[]{500000, -100, 300000, 200000}), 1e-6); }
}
```
