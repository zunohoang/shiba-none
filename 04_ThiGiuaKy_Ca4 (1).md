# Lời giải Đề thi Giữa kỳ — Ca 4 (Đề 07, 08, 09)

---

## ĐỀ SỐ 07: `gcd(int a, int b)`

### 1. Đánh số mã nguồn và Đồ thị luồng điều khiển nhị phân

```java
int gcd(int a, int b) {
    if (a == 0                                      // (1)
        || b == 0) {                                // (2)
        return a + b;                               // (3)
    }
    while (a != b) {                                // (4)
        if (a > b) {                                // (5)
            a -= b;                                 // (6)
        } else {
            b -= a;                                 // (7)
        }
    }
    return a;                                       // (8)
}
```

```mermaid
flowchart TD
    start((start)) --> 1((1))
    1 -->|Đúng| 3((3))
    1 -->|Sai| 2((2))
    2 -->|Đúng| 3
    2 -->|Sai| 4((4))
    3 --> e((end))
    4 -->|Đúng| 5((5))
    4 -->|Sai| 8((8))
    5 -->|Đúng| 6((6))
    5 -->|Sai| 7((7))
    6 --> 4
    7 --> 4
    8 --> e
```

### 2. Độ phức tạp của đồ thị

- Số nút điều kiện nhị phân: `P = 4` (`1, 2, 4, 5`).
- `C(Vg) = P + 1 = 4 + 1 = 5`.
- Kiểm tra chéo: `N = 10`, `E = 13` -> `E - N + 2 = 13 - 10 + 2 = 5`.

### 3. Các đường thi hành tuyến tính độc lập

| Path | The actual Path of it |
| --- | --- |
| P1 | start -> 1 -> 3 -> end |
| P2 | start -> 1 -> 2 -> 3 -> end |
| P3 | start -> 1 -> 2 -> 4 -> 8 -> end |
| P4 | start -> 1 -> 2 -> 4 -> 5 -> 6 -> 4 -> ... -> 8 -> end |
| P5 | start -> 1 -> 2 -> 4 -> 5 -> 7 -> 4 -> ... -> 8 -> end |

### 4. Bảng các testcase

| ID | Path that it uses | Input | Expected Output | Note |
| --- | --- | --- | --- | --- |
| TC1 | P1 | `a = 0, b = 5` | `5` | `a == 0` |
| TC2 | P2 | `a = 5, b = 0` | `5` | `a != 0, b == 0` |
| TC3 / TCL0 | P3 | `a = 6, b = 6` | `6` | `a == b` (**Lặp 0 lần** — `TCL0`) |
| TC4 / TCL2 | P4 | `a = 15, b = 5` | `5` | `a > b`, trừ `a -= b` (**Lặp 2 lần** — `TCL2`) |
| TC5 / TCL1 | P5 | `a = 5, b = 10` | `5` | `a < b`, trừ `b -= a` (**Lặp 1 lần** — `TCL1`) |
| TC6 / TCLk | P4 + P5 | `a = 25, b = 10` | `5` | Bổ sung mức lặp `k` (**Lặp `k = 4` lần** — `TCLk`) |

### 5. Cài đặt JUnit 5

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import org.junit.jupiter.api.Test;

public class GcdTest {
    @Test void testTC1_AZero() { assertEquals(5, Solution.gcd(0, 5)); }
    @Test void testTC2_BZero() { assertEquals(5, Solution.gcd(5, 0)); }
    @Test void testTC3_EqualLoop0() { assertEquals(6, Solution.gcd(6, 6)); }
    @Test void testTC4_AGreaterLoop2() { assertEquals(5, Solution.gcd(15, 5)); }
    @Test void testTC5_BGreaterLoop1() { assertEquals(5, Solution.gcd(5, 10)); }
    @Test void testTC6_FourLoops() { assertEquals(5, Solution.gcd(25, 10)); }
}
```

---

## ĐỀ SỐ 08: `cal(int m, int n)`

### 1. Đánh số mã nguồn và Đồ thị luồng điều khiển nhị phân

```java
public static int cal(int m, int n) {
    if (m < 0) {                                    // (1)
        m = -m;                                     // (2)
    }
    if (n < 0) {                                    // (3)
        n = -n;                                     // (4)
    }
    if (m == 0                                      // (5)
        || n == 0) {                                // (6)
        return 0;                                   // (7)
    }
    while (m != n) {                                // (8)
        if (m > n) {                                // (9)
            m = m - n;                              // (10)
        } else {
            n = n - m;                              // (11)
        }
    }
    return m;                                       // (12)
}
```

```mermaid
flowchart TD
    start((start)) --> 1((1))
    1 -->|Đúng| 2((2))
    1 -->|Sai| 3((3))
    2 --> 3
    3 -->|Đúng| 4((4))
    3 -->|Sai| 5((5))
    4 --> 5
    5 -->|Đúng| 7((7))
    5 -->|Sai| 6((6))
    6 -->|Đúng| 7
    6 -->|Sai| 8((8))
    7 --> e((end))
    8 -->|Đúng| 9((9))
    8 -->|Sai| 12((12))
    9 -->|Đúng| 10((10))
    9 -->|Sai| 11((11))
    10 --> 8
    11 --> 8
    12 --> e
```

### 2. Độ phức tạp của đồ thị

- Số nút điều kiện nhị phân: `P = 6` (`1, 3, 5, 6, 8, 9`).
- `C(Vg) = P + 1 = 6 + 1 = 7`.

### 3. Các đường thi hành tuyến tính độc lập

| Path | The actual Path of it |
| --- | --- |
| P1 | start -> 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 8 -> 12 -> end |
| P2 | start -> 1 -> 3 -> 5 -> 7 -> end |
| P3 | start -> 1 -> 3 -> 5 -> 6 -> 7 -> end |
| P4 | start -> 1 -> 3 -> 5 -> 6 -> 8 -> 12 -> end |
| P5 | start -> 1 -> 3 -> 5 -> 6 -> 8 -> 9 -> 10 -> 8 -> ... -> 12 -> end |
| P6 | start -> 1 -> 3 -> 5 -> 6 -> 8 -> 9 -> 11 -> 8 -> ... -> 12 -> end |
| P7 | start -> 1 -> 2 -> 3 -> 5 -> 6 -> 8 -> 12 -> end |

### 4. Bảng các testcase

| ID | Path that it uses | Input | Expected Output | Note |
| --- | --- | --- | --- | --- |
| TC1 | P1 | `m = -4, n = -4` | `4` | Cả `m, n` âm, sau đổi dấu bằng nhau |
| TC2 | P2 | `m = 0, n = 5` | `0` | `m == 0` |
| TC3 | P3 | `m = 5, n = 0` | `0` | `m != 0, n == 0` |
| TC4 / TCL0 | P4 | `m = 7, n = 7` | `7` | `m == n > 0` (**Lặp 0 lần** — `TCL0`) |
| TC5 / TCL1 | P5 | `m = 12, n = 6` | `6` | `m > n` (**Lặp 1 lần** — `TCL1`) |
| TC6 / TCL2 | P6 | `m = 6, n = 18` | `6` | `m < n` (**Lặp 2 lần** — `TCL2`) |
| TC7 | P7 | `m = -5, n = 5` | `5` | `m < 0, n > 0` |
| TC8 / TCLk | P5 + P6 | `m = 30, n = 12` | `6` | Bổ sung mức lặp `k` (**Lặp `k = 4` lần** — `TCLk`) |

### 5. Cài đặt JUnit 5

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import org.junit.jupiter.api.Test;

public class CalTest {
    @Test void testTC1_BothNeg() { assertEquals(4, Solution.cal(-4, -4)); }
    @Test void testTC2_MZero() { assertEquals(0, Solution.cal(0, 5)); }
    @Test void testTC3_NZero() { assertEquals(0, Solution.cal(5, 0)); }
    @Test void testTC4_EqualPosLoop0() { assertEquals(7, Solution.cal(7, 7)); }
    @Test void testTC5_MGreaterLoop1() { assertEquals(6, Solution.cal(12, 6)); }
    @Test void testTC6_NGreaterLoop2() { assertEquals(6, Solution.cal(6, 18)); }
    @Test void testTC7_MNegNPos() { assertEquals(5, Solution.cal(-5, 5)); }
    @Test void testTC8_LoopK() { assertEquals(6, Solution.cal(30, 12)); }
}
```

---

## ĐỀ SỐ 09: `average(int value, int step, int min, int max)`

### 1. Đánh số mã nguồn và Đồ thị luồng điều khiển nhị phân

```java
double average(int value, int step, int min, int max) {
    double res = 0.0;                               // (1)
    int i = 0;
    int k = 0;
    int count = 0;
    int sum = 0;
    double temp = 0.0;
    while (k < step) {                              // (2)
        k++;                                        // (3)
        temp = value * k;
        if (temp >= min                             // (4)
            && temp <= max) {                       // (5)
            count++;                                // (6)
            sum += temp;
        }
        if (temp > max)                             // (7)
            break;                                  // (8)
    }
    if (count > 0) {                                // (9)
        res = sum / count;                          // (10)
    }
    return res;                                     // (11)
}
```

### 2. Độ phức tạp của đồ thị

- Số nút điều kiện nhị phân: `P = 5` (`2, 4, 5, 7, 9`).
- `C(Vg) = P + 1 = 5 + 1 = 6`.

```mermaid
flowchart TD
    start((start)) --> 1((1))
    1 --> 2((2))
    2 -->|Đúng| 3((3))
    2 -->|Sai| 9((9))
    3 --> 4((4))
    4 -->|Đúng| 5((5))
    4 -->|Sai| 7((7))
    5 -->|Đúng| 6((6))
    5 -->|Sai| 7
    6 --> 7
    7 -->|Đúng| 8((8))
    7 -->|Sai| 2
    8 --> 9
    9 -->|Đúng| 10((10))
    9 -->|Sai| 11((11))
    10 --> 11
    11 --> e((end))
```

### 3. Các đường thi hành tuyến tính độc lập

| Path | The actual Path of it |
| --- | --- |
| P1 | start -> 1 -> 2 -> 9 -> 11 -> end |
| P2 | start -> 1 -> 2 -> 3 -> 4 -> 7 -> 2 -> ... -> 9 -> 11 -> end |
| P3 | start -> 1 -> 2 -> 3 -> 4 -> 5 -> 7 -> 8 -> 9 -> 11 -> end |
| P4 | start -> 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> 2 -> ... -> 9 -> 10 -> 11 -> end |
| P5 | start -> 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> 2 -> 3 -> 4 -> 7 -> 8 -> 9 -> 10 -> 11 -> end |
| P6 | start -> 1 -> 2 -> 3 -> 4 -> 7 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> 2 -> ... -> 9 -> 10 -> 11 -> end |

### 4. Bảng các testcase

| ID | Path that it uses | Input | Expected Output | Note |
| --- | --- | --- | --- | --- |
| TC1 / TCL0 | P1 | `value=5, step=0, min=1, max=10` | `0.0` | `step <= 0` (**Lặp 0 lần** — `TCL0`) |
| TC2 / TCL1 | P2 | `value=2, step=1, min=5, max=10` | `0.0` | `temp=2 < min`, `count=0` (**Lặp 1 lần** — `TCL1`) |
| TC3 | P3 | `value=15, step=1, min=1, max=10` | `0.0` | `temp=15 > max`, thoát `break` (thoát ở lần lặp 1) |
| TC4 / TCL2 | P4 | `value=5, step=2, min=1, max=10` | `7.0` | `sum/count = 15/2 = 7` chia nguyên (**Lặp 2 lần** — `TCL2`) |
| TC5 / TCLk | P5 | `value=5, step=3, min=1, max=10` | `7.0` | Trong khoảng rồi `temp=15 > max` break (**Lặp `k = 3` lần** — `TCLk`) |
| TC6 | P6 | `value=3, step=3, min=5, max=10` | `7.0` | Lần 1 `< min`, lần 2–3 trong `[5, 10]` (Lặp 3 lần) |

### 5. Cài đặt JUnit 5

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import org.junit.jupiter.api.Test;

public class AverageTest {
    @Test void testTC1_ZeroStepLoop0() { assertEquals(0.0, Solution.average(5, 0, 1, 10), 1e-6); }
    @Test void testTC2_BelowMinLoop1() { assertEquals(0.0, Solution.average(2, 1, 5, 10), 1e-6); }
    @Test void testTC3_BreakAboveMax() { assertEquals(0.0, Solution.average(15, 1, 1, 10), 1e-6); }
    @Test void testTC4_InRangeLoop2() { assertEquals(7.0, Solution.average(5, 2, 1, 10), 1e-6); }
    @Test void testTC5_BreakAfterInRange() { assertEquals(7.0, Solution.average(5, 3, 1, 10), 1e-6); }
    @Test void testTC6_BelowMinThenInRange() { assertEquals(7.0, Solution.average(3, 3, 5, 10), 1e-6); }
}
```
