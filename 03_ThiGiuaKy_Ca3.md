# Lời giải Đề thi Giữa kỳ — Ca 3 (Đề 01, 02, 03)

---

## ĐỀ SỐ 01: `calculateOrderTotal(double[] prices, int[] quantities, int discountCode)`

### 1. Đánh số mã nguồn và Đồ thị luồng điều khiển nhị phân

```java
double calculateOrderTotal(double[] prices, int[] quantities, int discountCode) {
    double total = 0;                               // (1)
    int i = 0;

    while (i < prices.length) {                     // (2)
        if (prices[i] > 0                           // (3)
            && quantities[i] > 0) {                 // (4)
            total += prices[i] * quantities[i];     // (5)
        }
        i++;                                        // (6)
    }

    if (discountCode == 1                           // (7)
        && total > 1000000) {                       // (8)
        total = total * 0.85;                       // (9)
    } else if (discountCode == 2) {                 // (10)
        total = total - 50000;                      // (11)
        if (total < 0) {                            // (12)
            total = 0;                              // (13)
        }
    }

    if (total < 200000                              // (14)
        && total > 0) {                             // (15)
        total += 30000;                             // (16)
    }

    return total;                                   // (17)
}
```

```mermaid
flowchart TD
    start((start)) --> 1((1))
    1 --> 2((2))
    2 -->|Đúng| 3((3))
    2 -->|Sai| 7((7))
    3 -->|Đúng| 4((4))
    3 -->|Sai| 6((6))
    4 -->|Đúng| 5((5))
    4 -->|Sai| 6
    5 --> 6
    6 --> 2
    7 -->|Đúng| 8((8))
    7 -->|Sai| 10((10))
    8 -->|Đúng| 9((9))
    8 -->|Sai| 10
    9 --> 14((14))
    10 -->|Đúng| 11((11))
    10 -->|Sai| 14
    11 --> 12((12))
    12 -->|Đúng| 13((13))
    12 -->|Sai| 14
    13 --> 14
    14 -->|Đúng| 15((15))
    14 -->|Sai| 17((17))
    15 -->|Đúng| 16((16))
    15 -->|Sai| 17
    16 --> 17
    17 --> e((end))
```

### 2. Độ phức tạp của đồ thị

- Số nút điều kiện nhị phân: `P = 9` (`2, 3, 4, 7, 8, 10, 12, 14, 15`).
- `C(Vg) = P + 1 = 9 + 1 = 10`.
- Kết luận: Cần xác định **10 đường thi hành tuyến tính độc lập**.

### 3. Các đường thi hành tuyến tính độc lập

| Path | The actual Path of it |
| --- | --- |
| P1 | start -> 1 -> 2 -> 7 -> 10 -> 14 -> 15 -> 17 -> end |
| P2 | start -> 1 -> 2 -> 3 -> 6 -> 2 -> ... -> 7 -> 10 -> 14 -> 15 -> 17 -> end |
| P3 | start -> 1 -> 2 -> 3 -> 4 -> 6 -> 2 -> ... -> 7 -> 10 -> 14 -> 15 -> 17 -> end |
| P4 | start -> 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 2 -> ... -> 7 -> 10 -> 14 -> 17 -> end |
| P5 | start -> 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 2 -> ... -> 7 -> 10 -> 14 -> 15 -> 16 -> 17 -> end |
| P6 | start -> 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 2 -> ... -> 7 -> 8 -> 9 -> 14 -> 17 -> end |
| P7 | start -> 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 2 -> ... -> 7 -> 8 -> 10 -> 14 -> 17 -> end |
| P8 | start -> 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 2 -> ... -> 7 -> 10 -> 11 -> 12 -> 13 -> 14 -> 15 -> 17 -> end |
| P9 | start -> 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 2 -> ... -> 7 -> 10 -> 11 -> 12 -> 14 -> 15 -> 16 -> 17 -> end |
| P10 | start -> 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 2 -> ... -> 7 -> 10 -> 11 -> 12 -> 14 -> 17 -> end |

### 4. Bảng các testcase

| ID | Path that it uses | Input | Expected Output | Note |
| --- | --- | --- | --- | --- |
| TC1 / TCL0 | P1 | `prices={}, quantities={}, discountCode=0` | `0.0` | Mảng rỗng (**Lặp 0 lần** — `TCL0`) |
| TC2 | P2 | `prices={-10}, quantities={1}, discountCode=0` | `0.0` | `prices[0] <= 0` (Lặp 1 lần) |
| TC3 | P3 | `prices={50000}, quantities={0}, discountCode=0` | `0.0` | `quantities[0] <= 0` (Lặp 1 lần) |
| TC4 / TCL1 | P4 | `prices={250000}, quantities={1}, discountCode=0` | `250000.0` | Tổng `>= 200000`, miễn phí ship (**Lặp 1 lần** — `TCL1`) |
| TC5 | P5 | `prices={100000}, quantities={1}, discountCode=0` | `130000.0` | Tổng `< 200000`, cộng 30000 ship (Lặp 1 lần) |
| TC6 / TCLk | P6 | `prices={300000, 400000, 500000, 800000}, quantities={1,1,1,1}, discountCode=1` | `1700000.0` | `discountCode=1` & `total > 1000000`, giảm 15% (**Lặp `k = 4` lần** — `TCLk`) |
| TC7 | P7 | `prices={500000}, quantities={1}, discountCode=1` | `500000.0` | `discountCode=1` nhưng `total <= 1000000` (Lặp 1 lần) |
| TC8 | P8 | `prices={30000}, quantities={1}, discountCode=2` | `0.0` | `discountCode=2`, sau trừ âm -> gán `0` (Lặp 1 lần) |
| TC9 | P9 | `prices={100000}, quantities={1}, discountCode=2` | `80000.0` | `discountCode=2`, còn 50000 < 200000 -> +30000 ship (Lặp 1 lần) |
| TC10 / TCL2 | P10 | `prices={150000, 150000}, quantities={1, 1}, discountCode=2` | `250000.0` | `discountCode=2`, còn 250000 >= 200000 -> miễn ship (**Lặp 2 lần** — `TCL2`) |

### 5. Cài đặt JUnit 5

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import org.junit.jupiter.api.Test;

public class CalculateOrderTotalTest {
    @Test void testTC1() { assertEquals(0.0, Solution.calculateOrderTotal(new double[]{}, new int[]{}, 0), 1e-6); }
    @Test void testTC2() { assertEquals(0.0, Solution.calculateOrderTotal(new double[]{-10}, new int[]{1}, 0), 1e-6); }
    @Test void testTC3() { assertEquals(0.0, Solution.calculateOrderTotal(new double[]{50000}, new int[]{0}, 0), 1e-6); }
    @Test void testTC4() { assertEquals(250000.0, Solution.calculateOrderTotal(new double[]{250000}, new int[]{1}, 0), 1e-6); }
    @Test void testTC5() { assertEquals(130000.0, Solution.calculateOrderTotal(new double[]{100000}, new int[]{1}, 0), 1e-6); }
    @Test void testTC6() { assertEquals(1700000.0, Solution.calculateOrderTotal(new double[]{300000, 400000, 500000, 800000}, new int[]{1, 1, 1, 1}, 1), 1e-6); }
    @Test void testTC7() { assertEquals(500000.0, Solution.calculateOrderTotal(new double[]{500000}, new int[]{1}, 1), 1e-6); }
    @Test void testTC8() { assertEquals(0.0, Solution.calculateOrderTotal(new double[]{30000}, new int[]{1}, 2), 1e-6); }
    @Test void testTC9() { assertEquals(80000.0, Solution.calculateOrderTotal(new double[]{100000}, new int[]{1}, 2), 1e-6); }
    @Test void testTC10() { assertEquals(250000.0, Solution.calculateOrderTotal(new double[]{150000, 150000}, new int[]{1, 1}, 2), 1e-6); }
}
```

---

## ĐỀ SỐ 02: `calculateElectricityBill(double[] kwhUsages, int customerType)`

### 1. Đánh số mã nguồn và Đồ thị luồng điều khiển nhị phân

```java
double calculateElectricityBill(double[] kwhUsages, int customerType) {
    if (kwhUsages == null) {                        // (1)
        return -1;                                  // (2)
    }
    double totalKwh = 0;                            // (3)
    int highUsageMonths = 0;
    int i = 0;
    while (i < kwhUsages.length) {                  // (4)
        if (kwhUsages[i] < 0) {                     // (5)
            return -2;                              // (6)
        }
        totalKwh += kwhUsages[i];                   // (7)
        if (kwhUsages[i] >= 300) {                  // (8)
            highUsageMonths++;                      // (9)
        }
        i++;                                        // (10)
    }
    double bill = 0;                                // (11)
    if (customerType == 1) {                        // (12)
        if (totalKwh > 500) {                       // (13)
            bill = totalKwh * 3000;                 // (14)
        } else {
            bill = totalKwh * 2500;                 // (15)
        }
    } else if (customerType == 2) {                 // (16)
        if (highUsageMonths >= 3) {                 // (17)
            bill = totalKwh * 2000 - 100000;        // (18)
        } else {
            bill = totalKwh * 2000;                 // (19)
        }
    } else {
        return -3;                                  // (20)
    }
    if (bill < 50000                                // (21)
        && bill > 0) {                              // (22)
        bill = 50000;                               // (23)
    }
    return bill;                                    // (24)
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
    4 -->|Sai| 11((11))
    5 -->|Đúng| 6((6))
    6 --> e
    5 -->|Sai| 7((7))
    7 --> 8((8))
    8 -->|Đúng| 9((9))
    8 -->|Sai| 10((10))
    9 --> 10
    10 --> 4
    11 --> 12((12))
    12 -->|Đúng| 13((13))
    12 -->|Sai| 16((16))
    13 -->|Đúng| 14((14))
    13 -->|Sai| 15((15))
    14 --> 21((21))
    15 --> 21
    16 -->|Đúng| 17((17))
    16 -->|Sai| 20((20))
    20 --> e
    17 -->|Đúng| 18((18))
    17 -->|Sai| 19((19))
    18 --> 21
    19 --> 21
    21 -->|Đúng| 22((22))
    21 -->|Sai| 24((24))
    22 -->|Đúng| 23((23))
    22 -->|Sai| 24
    23 --> 24
    24 --> e
```

### 2. Độ phức tạp của đồ thị

- Số nút điều kiện nhị phân: `P = 10` (`1, 4, 5, 8, 12, 13, 16, 17, 21, 22`).
- `C(Vg) = P + 1 = 10 + 1 = 11`.

### 3. Các đường thi hành tuyến tính độc lập

| Path | The actual Path of it |
| --- | --- |
| P1 | start -> 1 -> 2 -> end |
| P2 | start -> 1 -> 3 -> 4 -> 5 -> 6 -> end |
| P3 | start -> 1 -> 3 -> 4 -> 11 -> 12 -> 16 -> 20 -> end |
| P4 | start -> 1 -> 3 -> 4 -> 11 -> 12 -> 13 -> 15 -> 21 -> 22 -> 24 -> end |
| P5 | start -> 1 -> 3 -> 4 -> 5 -> 7 -> 8 -> 10 -> 4 -> ... -> 11 -> 12 -> 13 -> 15 -> 21 -> 22 -> 23 -> 24 -> end |
| P6 | start -> 1 -> 3 -> 4 -> 5 -> 7 -> 8 -> 10 -> 4 -> ... -> 11 -> 12 -> 13 -> 15 -> 21 -> 24 -> end |
| P7 | start -> 1 -> 3 -> 4 -> 5 -> 7 -> 8 -> 9 -> 10 -> 4 -> ... -> 11 -> 12 -> 13 -> 14 -> 21 -> 24 -> end |
| P8 | start -> 1 -> 3 -> 4 -> 5 -> 7 -> 8 -> 10 -> 4 -> ... -> 11 -> 12 -> 16 -> 17 -> 19 -> 21 -> 24 -> end |
| P9 | start -> 1 -> 3 -> 4 -> 5 -> 7 -> 8 -> 9 -> 10 -> 4 -> ... -> 11 -> 12 -> 16 -> 17 -> 18 -> 21 -> 24 -> end |
| P10 | start -> 1 -> 3 -> 4 -> 11 -> 12 -> 16 -> 17 -> 19 -> 21 -> 22 -> 24 -> end |
| P11 | start -> 1 -> 3 -> 4 -> 5 -> 7 -> 8 -> 10 -> 4 -> ... -> 11 -> 12 -> 16 -> 17 -> 19 -> 21 -> 22 -> 23 -> 24 -> end |

### 4. Bảng các testcase

| ID | Path that it uses | Input | Expected Output | Note |
| --- | --- | --- | --- | --- |
| TC1 | P1 | `kwhUsages=null, customerType=1` | `-1.0` | Mảng null |
| TC2 | P2 | `kwhUsages={-5}, customerType=1` | `-2.0` | Số điện âm không hợp lệ (thoát ở lần lặp 1) |
| TC3 | P3 | `kwhUsages={}, customerType=9` | `-3.0` | Loại khách hàng không hợp lệ |
| TC4 / TCL0 | P4 | `kwhUsages={}, customerType=1` | `0.0` | Mảng rỗng, `bill = 0` (**Lặp 0 lần** — `TCL0`) |
| TC5 | P5 | `kwhUsages={10}, customerType=1` | `50000.0` | `bill = 25000 < 50000` -> tối thiểu `50000` (Lặp 1 lần) |
| TC6 / TCL1 | P6 | `kwhUsages={100}, customerType=1` | `250000.0` | Loại 1, `totalKwh <= 500` (**Lặp 1 lần** — `TCL1`) |
| TC7 / TCL2 | P7 | `kwhUsages={300, 300}, customerType=1` | `1800000.0` | Loại 1, `totalKwh > 500` (**Lặp 2 lần** — `TCL2`) |
| TC8 | P8 | `kwhUsages={100}, customerType=2` | `200000.0` | Loại 2, `highUsageMonths < 3` (Lặp 1 lần) |
| TC9 / TCLk | P9 | `kwhUsages={300, 300, 300}, customerType=2` | `1700000.0` | Loại 2, `highUsageMonths >= 3`, giảm 100k (**Lặp `k = 3` lần** — `TCLk`) |
| TC10 | P10 | `kwhUsages={}, customerType=2` | `0.0` | Loại 2, mảng rỗng (Lặp 0 lần) |
| TC11 | P11 | `kwhUsages={10}, customerType=2` | `50000.0` | Loại 2, `bill = 20000 < 50000` -> tối thiểu `50000` (Lặp 1 lần) |

### 5. Cài đặt JUnit 5

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import org.junit.jupiter.api.Test;

public class CalculateElectricityBillTest {
    @Test void testTC1_Null() { assertEquals(-1.0, Solution.calculateElectricityBill(null, 1), 1e-6); }
    @Test void testTC2_NegativeKwh() { assertEquals(-2.0, Solution.calculateElectricityBill(new double[]{-5}, 1), 1e-6); }
    @Test void testTC3_InvalidType() { assertEquals(-3.0, Solution.calculateElectricityBill(new double[]{}, 9), 1e-6); }
    @Test void testTC4_EmptyType1() { assertEquals(0.0, Solution.calculateElectricityBill(new double[]{}, 1), 1e-6); }
    @Test void testTC5_MinBill() { assertEquals(50000.0, Solution.calculateElectricityBill(new double[]{10}, 1), 1e-6); }
    @Test void testTC6_Type1Normal() { assertEquals(250000.0, Solution.calculateElectricityBill(new double[]{100}, 1), 1e-6); }
    @Test void testTC7_Type1High() { assertEquals(1800000.0, Solution.calculateElectricityBill(new double[]{300, 300}, 1), 1e-6); }
    @Test void testTC8_Type2Normal() { assertEquals(200000.0, Solution.calculateElectricityBill(new double[]{100}, 2), 1e-6); }
    @Test void testTC9_Type2Discount() { assertEquals(1700000.0, Solution.calculateElectricityBill(new double[]{300, 300, 300}, 2), 1e-6); }
    @Test void testTC10_Type2Empty() { assertEquals(0.0, Solution.calculateElectricityBill(new double[]{}, 2), 1e-6); }
    @Test void testTC11_Type2MinBill() { assertEquals(50000.0, Solution.calculateElectricityBill(new double[]{10}, 2), 1e-6); }
}
```

---

## ĐỀ SỐ 03: `evaluateStudentSemester(double[] grades, int[] credits)`

### 1. Đánh số mã nguồn và Đồ thị luồng điều khiển nhị phân

```java
double evaluateStudentSemester(double[] grades, int[] credits) {
    double sumWeighted = 0;                         // (1)
    int sumCredits = 0;
    boolean hasFailed = false;
    int i = 0;
    while (i < grades.length) {                     // (2)
        if (grades[i] < 0                           // (3)
            || grades[i] > 10                       // (4)
            || credits[i] <= 0) {                   // (5)
            return -2;                              // (6)
        }
        if (grades[i] < 4.0) {                      // (7)
            hasFailed = true;                       // (8)
        }
        sumWeighted += grades[i] * credits[i];      // (9)
        sumCredits += credits[i];
        i++;
    }
    if (sumCredits == 0) {                          // (10)
        return 0;                                   // (11)
    }
    double gpa = sumWeighted / sumCredits;          // (12)
    if (hasFailed) {                                // (13)
        return -gpa;                                // (14)
    }
    if (gpa >= 8.0) {                               // (15)
        gpa = gpa * 1.1;                            // (16)
        if (gpa > 10.0) {                           // (17)
            gpa = 10.0;                             // (18)
        }
    }
    return gpa;                                     // (19)
}
```

```mermaid
flowchart TD
    start((start)) --> 1((1))
    1 --> 2((2))
    2 -->|Đúng| 3((3))
    2 -->|Sai| 10((10))
    3 -->|Đúng| 6((6))
    3 -->|Sai| 4((4))
    4 -->|Đúng| 6
    4 -->|Sai| 5((5))
    5 -->|Đúng| 6
    5 -->|Sai| 7((7))
    6 --> e((end))
    7 -->|Đúng| 8((8))
    7 -->|Sai| 9((9))
    8 --> 9
    9 --> 2
    10 -->|Đúng| 11((11))
    11 --> e
    10 -->|Sai| 12((12))
    12 --> 13((13))
    13 -->|Đúng| 14((14))
    14 --> e
    13 -->|Sai| 15((15))
    15 -->|Đúng| 16((16))
    15 -->|Sai| 19((19))
    16 --> 17((17))
    17 -->|Đúng| 18((18))
    17 -->|Sai| 19
    18 --> 19
    19 --> e
```

### 2. Độ phức tạp của đồ thị

- Số nút điều kiện nhị phân: `P = 9` (`2, 3, 4, 5, 7, 10, 13, 15, 17`).
- `C(Vg) = P + 1 = 9 + 1 = 10`.

### 3. Các đường thi hành tuyến tính độc lập

| Path | The actual Path of it |
| --- | --- |
| P1 | start -> 1 -> 2 -> 10 -> 11 -> end |
| P2 | start -> 1 -> 2 -> 3 -> 6 -> end |
| P3 | start -> 1 -> 2 -> 3 -> 4 -> 6 -> end |
| P4 | start -> 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> end |
| P5 | start -> 1 -> 2 -> 3 -> 4 -> 5 -> 7 -> 8 -> 9 -> 2 -> ... -> 10 -> 12 -> 13 -> 14 -> end |
| P6 | start -> 1 -> 2 -> 3 -> 4 -> 5 -> 7 -> 9 -> 2 -> ... -> 10 -> 12 -> 13 -> 15 -> 19 -> end |
| P7 | start -> 1 -> 2 -> 3 -> 4 -> 5 -> 7 -> 9 -> 2 -> ... -> 10 -> 12 -> 13 -> 15 -> 16 -> 17 -> 19 -> end |
| P8 | start -> 1 -> 2 -> 3 -> 4 -> 5 -> 7 -> 9 -> 2 -> ... -> 10 -> 12 -> 13 -> 15 -> 16 -> 17 -> 18 -> 19 -> end |
| P9 | start -> 1 -> 2 -> 3 -> 4 -> 5 -> 7 -> 8 -> 9 -> 2 -> 3 -> 4 -> 5 -> 7 -> 9 -> 2 -> ... -> 10 -> 12 -> 13 -> 14 -> end |
| P10 | start -> 1 -> 2 -> 3 -> 4 -> 5 -> 7 -> 9 -> 2 -> 3 -> 4 -> 5 -> 7 -> 9 -> 2 -> ... -> 10 -> 12 -> 13 -> 15 -> 16 -> 17 -> 19 -> end |

### 4. Bảng các testcase

| ID | Path that it uses | Input | Expected Output | Note |
| --- | --- | --- | --- | --- |
| TC1 / TCL0 | P1 | `grades={}, credits={}` | `0.0` | Mảng rỗng, `sumCredits == 0` (**Lặp 0 lần** — `TCL0`) |
| TC2 | P2 | `grades={-1}, credits={3}` | `-2.0` | `grades[0] < 0` (thoát ở lần lặp 1) |
| TC3 | P3 | `grades={11}, credits={3}` | `-2.0` | `grades[0] > 10` (thoát ở lần lặp 1) |
| TC4 | P4 | `grades={7}, credits={0}` | `-2.0` | `credits[0] <= 0` (thoát ở lần lặp 1) |
| TC5 | P5 | `grades={3.5}, credits={3}` | `-3.5` | Có môn trượt `< 4.0`, trả về `-gpa` (Lặp 1 lần) |
| TC6 / TCL1 | P6 | `grades={7.0}, credits={3}` | `7.0` | Đạt, `gpa < 8.0` (**Lặp 1 lần** — `TCL1`) |
| TC7 | P7 | `grades={8.5}, credits={3}` | `9.35` | `gpa >= 8.0`, nhân 1.1 không vượt 10 (Lặp 1 lần) |
| TC8 / TCLk | P8 | `grades={9.5, 9.5, 9.5, 9.5}, credits={2, 2, 2, 2}` | `10.0` | `gpa * 1.1 > 10.0`, giới hạn về `10.0` (**Lặp `k = 4` lần** — `TCLk`) |
| TC9 / TCL2 | P9 | `grades={3.0, 8.0}, credits={2, 2}` | `-5.5` | Kết hợp trượt & đạt (**Lặp 2 lần** — `TCL2`) |
| TC10 | P10 | `grades={8.0, 9.0}, credits={2, 2}` | `9.35` | Nhiều môn đều đạt, `gpa >= 8.0` (Lặp 2 lần) |

### 5. Cài đặt JUnit 5

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import org.junit.jupiter.api.Test;

public class EvaluateStudentSemesterTest {
    @Test void testTC1_Empty() { assertEquals(0.0, Solution.evaluateStudentSemester(new double[]{}, new int[]{}), 1e-6); }
    @Test void testTC2_NegGrade() { assertEquals(-2.0, Solution.evaluateStudentSemester(new double[]{-1}, new int[]{3}), 1e-6); }
    @Test void testTC3_OverGrade() { assertEquals(-2.0, Solution.evaluateStudentSemester(new double[]{11}, new int[]{3}), 1e-6); }
    @Test void testTC4_ZeroCredit() { assertEquals(-2.0, Solution.evaluateStudentSemester(new double[]{7}, new int[]{0}), 1e-6); }
    @Test void testTC5_Failed() { assertEquals(-3.5, Solution.evaluateStudentSemester(new double[]{3.5}, new int[]{3}), 1e-6); }
    @Test void testTC6_NormalGpa() { assertEquals(7.0, Solution.evaluateStudentSemester(new double[]{7.0}, new int[]{3}), 1e-6); }
    @Test void testTC7_BonusGpa() { assertEquals(9.35, Solution.evaluateStudentSemester(new double[]{8.5}, new int[]{3}), 1e-6); }
    @Test void testTC8_CappedGpa() { assertEquals(10.0, Solution.evaluateStudentSemester(new double[]{9.5, 9.5, 9.5, 9.5}, new int[]{2, 2, 2, 2}), 1e-6); }
    @Test void testTC9_MixedFail() { assertEquals(-5.5, Solution.evaluateStudentSemester(new double[]{3.0, 8.0}, new int[]{2, 2}), 1e-6); }
    @Test void testTC10_MultiBonus() { assertEquals(9.35, Solution.evaluateStudentSemester(new double[]{8.0, 9.0}, new int[]{2, 2}), 1e-6); }
}
```
