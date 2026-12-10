# Giải đáp Đề cương Ôn tập Lý thuyết — Kiểm thử phần mềm (Bám sát Giáo trình LMS UTC)

Tài liệu này trả lời đầy đủ 13 câu hỏi lý thuyết (12 câu trong `docs/ĐỀ CƯƠNG ÔN TẬP MÔN KIỂM THỬ PHẦN MỀM_CQ.docx` và câu 13 bổ sung), bám sát nội dung các bộ slide bài giảng (ThS. Nguyễn Thu Hường) đã thu thập từ khóa học LMS (`course/11533/view`) tại `knowledge/03_LMS_Course_11533_TongHop.md` và `knowledge/slide_images/`.

---

## 1. Khái niệm kiểm thử phần mềm, kiểm định, thẩm định. Đặc điểm của kiểm thử phần mềm

- **Khái niệm Kiểm thử phần mềm (Software Testing)**:
  - Là một quá trình thực hiện trong một chương trình nhằm mục đích tìm kiếm các lỗi có thể xảy ra của chương trình. Mục đích của kiểm thử là **tìm ra lỗi, không phải tìm ra nguyên nhân gây ra lỗi**.
  - Trong khái niệm tổng thể, Kiểm thử phần mềm được nhìn nhận là hai quá trình **kiểm định (Verification)** và **thẩm định (Validation)** cho một phần mềm.
  *(Nguồn: `1_Giới thiệu KTPM` — Slide 10)*
- **Kiểm định (Verification)**:
  - *"Are we building the product right?"* — Chúng ta đang xây dựng một phần mềm tương thích với đặc tả yêu cầu?
  *(Nguồn: `1_Giới thiệu KTPM` — Slide 11)*
- **Thẩm định (Validation)**:
  - *"Are we building the right product?"* — Chúng ta đang xây dựng một phần mềm thỏa mãn những gì người dùng yêu cầu?
  *(Nguồn: `1_Giới thiệu KTPM` — Slide 11)*
- **Đặc điểm của kiểm thử phần mềm**:
  1. **Process**: Kiểm thử phần mềm là một tiến trình, không phải là một hành động đơn lẻ.
  2. **All life cycle activities**: Kiểm thử phần mềm được thực hiện trong mọi hoạt động của quy trình phát triển phần mềm cũng như trong mỗi bước nhỏ của từng hoạt động đó.
  3. **As a program**: Kiểm thử phần mềm cũng như phát triển một phần mềm, cần đầy đủ các bước: lên kế hoạch, phân tích, thiết kế, cài đặt, chuẩn bị môi trường và thực thi để đưa ra kết quả cuối cùng.
  4. **Static vs Dynamic**:
     - *Static test*: thực hiện mà không cần thực thi chương trình (ví dụ: reviewing, inspection, ...).
     - *Dynamic test*: thực hiện cần đến việc thực thi chương trình hoặc một phần chương trình (ví dụ: unit test, integration test, system test, ...).
  *(Nguồn: `1_Giới thiệu KTPM` — Slide 13, 14)*

---

## 2. So sánh giữa Kiểm định (Verification) và Thẩm định (Validation)

| Tiêu chí | Kiểm định (Verification) | Thẩm định (Validation) |
| --- | --- | --- |
| **Câu hỏi cốt lõi** | *Are we building the product right?* (Phần mềm có tương thích với đặc tả yêu cầu không?) | *Are we building the right product?* (Phần mềm có thỏa mãn những gì người dùng yêu cầu không?) |
| **Vị trí trên mô hình chữ V** | Nhánh trái của chữ V: `Requirement Gathering` → `System Analysis` → `Software Design` → `Module Design` → `Coding`. | Nhánh phải của chữ V: `Unit Testing` → `Integration Testing` → `System Testing` → `Acceptance Testing`. |
| **Kỹ thuật liên quan trong giáo trình** | Kiểm tra sự phù hợp với đặc tả (bao gồm kiểm thử tĩnh `reviewing, inspection` và kiểm thử hộp đen đối chiếu đặc tả). | Kiểm thử động qua việc cài đặt và thực thi chương trình (`Unit, Integration, System, Acceptance Testing`; kiểm thử hộp trắng xác định hoạt động qua cài đặt). |

*(Nguồn: `1_Giới thiệu KTPM` — Slide 11, 12, 14; `2_Quy trình KTPM` — Slide 18; `3_Kiểm thử hộp trắng` — Slide 4; `5_Kiểm thử hộp đen` — Slide 4)*

---

## 3. Quy trình kiểm thử phần mềm gồm những bước nào?

Theo giáo trình, quy trình kiểm thử phần mềm (*Software Testing Process*) gồm **4 bước chính**:

1. **Bước 1 — Lập kế hoạch kiểm thử (`Test Planning` — Thủ công hoặc Tự động / *Manual or Automation*)**:
   - *Người thực hiện*: Quản lý kiểm thử (`Test Manager`).
   - *Đầu vào*: Yêu cầu/Phạm vi (`Requirements/Scope`), Đặc tả thành phần cần kiểm thử (`Specified (what will be test?)`), Ước lượng kiểm thử (`Test Estimation`), Chiến lược kiểm thử (`Strategy Testing`), Các loại kiểm thử (`Types of Test`), Môi trường kiểm thử (`Environment Test`).
   - *Các bước con*: B1 Phân tích sản phẩm → B2 Xây dựng chiến lược kiểm thử (phạm vi, loại kiểm thử, Rủi ro & Vấn đề - *Risk & Issues*, nhân sự) → B3 Xác định mục tiêu kiểm thử → B4 Xác định tiêu chí kiểm thử (thực hiện, đình chỉ, kết thúc) → B5 Hoạch định nguồn lực → B7 Xây dựng lịch trình → B8 Xác định sản phẩm bàn giao.
   - *Đầu ra*: Kế hoạch kiểm thử (`Test Plan`).
2. **Bước 2 — Phân tích và thiết kế kiểm thử (`Test Analysis & Design` — Thủ công hoặc Tự động / *Manual or Automation*)**:
   - *Người thực hiện*: Chuyên viên phân tích kiểm thử (`Test Analyst`).
   - *Đầu vào*: Yêu cầu (`Requirements`), Yêu cầu đã đặc tả (`Specified Requirements`), Kế hoạch kiểm thử (`Test Plan`).
   - *Đầu ra*: Ca kiểm thử / Kịch bản kiểm thử tự động (`Test Cases / Test Scripts`), Quy trình kiểm thử (`Test Procedures`), Kịch bản kiểm thử (`Test Scenarios`), Dữ liệu kiểm thử (`Test Data`).
3. **Bước 3 — Thực thi kiểm thử (`Test Executing` — Thủ công hoặc Tự động / *Manual or Automation*)**:
   - *Người thực hiện*: Kiểm thử viên (`Tester`).
   - *Đầu vào*: Ca kiểm thử / Kịch bản (`Test Cases/Test Scripts`), Quy trình kiểm thử (`Test Procedures`), Kịch bản kiểm thử (`Test Scenarios`), Dữ liệu kiểm thử (`Test Data`).
   - *Đầu ra*: Kết quả kiểm thử (`Test Results`), Kiểm thử (`Test`).
4. **Bước 4 — Báo cáo và đánh giá (`Test Report & Evaluation`)**:
   - *Người thực hiện*: Kiểm thử viên / Nhóm kiểm thử (`Tester / Test`).
   - *Đầu vào*: Kết quả kiểm thử (`Test Results`).
   - *Đầu ra*: Báo cáo kiểm thử cuối cùng (`Final Test Reports`).

*(Nguồn: `2_Quy trình KTPM` — Slide 4, 43, 45–64)*

---

## 4. So sánh Kiểm thử hộp đen và Kiểm thử hộp trắng

| Tiêu chí | Kiểm thử hộp đen (Black-Box Testing) | Kiểm thử hộp trắng (White-Box Testing) |
| --- | --- | --- |
| **Cơ sở kiểm thử** | Dựa vào thông tin về các **đặc tả của yêu cầu**, không cần quan tâm cấu trúc dữ liệu thiết kế bên trong, thuật toán cài đặt, quá trình xử lý dữ liệu. | Dựa vào **cấu trúc dữ liệu và thuật toán** được cài đặt bên trong của chương trình (kiểm thử dựa vào cấu trúc). |
| **Mục tiêu theo giáo trình** | Xác định hoạt động của phần mềm có đáp ứng đặc tả hay không (quá trình *verification*). | Xác định hoạt động của phần mềm thông qua việc cài đặt (quá trình *validation*). |
| **Yêu cầu người kiểm thử** | Không cần có kiến thức về lập trình. | Phải có kiến thức về ngôn ngữ lập trình. |
| **Mức kiểm thử áp dụng** | `Integration Test`, `System Test` và đặc biệt quan tâm đến `Acceptance Test`. | `Unit Test`, `Regression Test` (cũng có thể áp dụng cho `Integration Test`, `System Test`). |
| **Phạm vi & Kỹ thuật** | Gồm cả chức năng và phi chức năng (hiệu năng, tính mở...); các kỹ thuật: Phân lớp tương đương, Phân tích giá trị biên, Bảng quyết định, Sơ đồ chuyển trạng thái, Lược đồ nhân quả. | Gồm: Kiểm thử dựa trên luồng điều khiển (CFG, độ phức tạp `C(Vg)`, phủ cấp 1–3, vòng lặp) và Kiểm thử dựa trên luồng dữ liệu. |

*(Nguồn: `3_Kiểm thử hộp trắng` — Slide 4–9; `5_Kiểm thử hộp đen` — Slide 2, 4, 5)*

---

## 5. Nêu một số mức kiểm thử phần mềm

Theo sơ đồ các mức kiểm thử phần mềm từ `Start (Requirements & Design)` đến `Finish`:
1. **Unit Testing (Kiểm thử đơn vị)**: Kiểm thử từng đơn vị/module nhỏ nhất (tương ứng với *Module Design* trên mô hình chữ V).
2. **Regression Testing (Kiểm thử hồi quy)**: Thực hiện kiểm thử lại sau khi sửa lỗi hoặc thay đổi để đảm bảo không phát sinh lỗi mới ở các phần đã chạy đúng.
3. **Integration Testing (Kiểm thử tích hợp)**: Kiểm thử sự kết hợp giữa các module (tương ứng với *Software Design* trên mô hình chữ V).
4. **System Testing (Kiểm thử hệ thống)**: Kiểm thử toàn bộ hệ thống hoàn chỉnh (tương ứng với *System Analysis* trên mô hình chữ V).
5. **Acceptance Testing (Kiểm thử chấp nhận)**: Kiểm thử nghiệm thu theo yêu cầu người dùng cuối (tương ứng với *Requirement Gathering* trên mô hình chữ V).

*(Nguồn: `1_Giới thiệu KTPM` — Slide 12, 24)*

---

## 6. Ví dụ về lỗi phần mềm và ảnh hưởng đối với người dùng cũng như nhà sản xuất phần mềm

Giáo trình nêu các ví dụ thực tế điển hình:
- **Ví dụ 1 — Lỗi Disney’s Lion King (1994–1995)**:
  - *Nguyên nhân*: Hệ thống không được kiểm thử trên các môi trường máy tính khác nhau; ngay sau Giáng sinh (26/12), khách hàng không thể chạy phần mềm *The Lion King Animated StoryBook*.
  - *Ảnh hưởng*: Khách hàng bất mãn, gọi điện khiếu nại liên tục; Disney phải từ bỏ thị trường phần mềm.
- **Ví dụ 2 — Lỗi Intel Pentium Floating Point Division Bug (1994)**:
  - *Mô tả*: Phép tính `(4195835 / 3145727) * 3145727 – 4195835` cho kết quả sai do lỗi chia dấu phẩy động. Khi kiểm thử Intel đã phát hiện nhưng coi đây không phải là lỗi.
  - *Ảnh hưởng*: Khi bị công bố trên Internet, khách hàng không chấp nhận → Intel phải thu hồi sản phẩm và tốn **400.000.000 USD** khắc phục hậu quả.
- **Ví dụ 3 — Sự cố Y2K (2000)**:
  - *Mô tả*: Định dạng năm 2 chữ số (ví dụ `73` thay vì `1973`) gây lỗi tính toán khi sang năm 2000 (`00`, `01`).
  - *Ảnh hưởng*: Mất hàng trăm tỷ USD trên toàn thế giới để cập nhật và sửa lỗi.
- **Tổng kết ảnh hưởng chung**:
  - *Đối với người dùng*: Không hài lòng khi bỏ tiền mua sản phẩm không đúng chất lượng.
  - *Đối với nhà sản xuất*: Chi phí khắc phục lỗi lớn hơn rất nhiều so với chi phí kiểm thử; uy tín, thương hiệu công ty bị suy giảm.

*(Nguồn: `1_Giới thiệu KTPM` — Slide 4–8)*

---

## 7. Nêu sự khác biệt giữa hai quá trình: kiểm định và thẩm định trong quy trình kiểm thử phần mềm

- **Kiểm định (Verification)** trả lời câu hỏi *"Chúng ta đang xây dựng một phần mềm tương thích với đặc tả yêu cầu?"* (`Are we building the product right?`). Quá trình này gắn với nhánh trái của mô hình chữ V (kiểm tra tính đúng đắn ở từng bước phân tích yêu cầu, phân tích hệ thống, thiết kế phần mềm, thiết kế module so với tài liệu đặc tả).
- **Thẩm định (Validation)** trả lời câu hỏi *"Chúng ta đang xây dựng một phần mềm thỏa mãn những gì người dùng yêu cầu?"* (`Are we building the right product?`). Quá trình này gắn với nhánh phải của mô hình chữ V (`Unit Testing`, `Integration Testing`, `System Testing`, `Acceptance Testing`), đánh giá sản phẩm thực thi có thỏa mãn mong muốn thực tế của người dùng hay không.
- **Kết luận**: Kiểm định và Thẩm định là hai quá trình song hành, bổ trợ lẫn nhau trong kiểm thử phần mềm — Kiểm định đảm bảo từng bước phát triển tuân thủ đúng đặc tả (*xây dựng đúng cách*), còn Thẩm định đảm bảo sản phẩm cuối cùng đáp ứng đúng nhu cầu thực tế của người dùng (*xây dựng đúng sản phẩm*). Thiếu một trong hai quá trình đều có thể dẫn đến giao sai sản phẩm hoặc tốn chi phí sửa lỗi lớn về sau.

*(Nguồn: `1_Giới thiệu KTPM` — Slide 11, 12; `2_Quy trình KTPM` — Slide 18)*

---

## 8. Quan niệm sau đây là đúng hay sai: “Kiểm thử phần mềm là quy trình chứng minh phần mềm không có lỗi”

- **Quan niệm trên là SAI.** (Được liệt kê trực tiếp trong mục *Một số quan niệm không đúng*).
- **Lý do theo giáo trình**:
  1. Mục đích của kiểm thử phần mềm là thực hiện chương trình nhằm **tìm kiếm các lỗi có thể xảy ra**, không phải để chứng minh phần mềm không có lỗi.
  2. Phần mềm do con người tạo ra và con người luôn có khả năng mắc lỗi.
  3. Ta không thể kiểm thử vét cạn mọi trường hợp đầu vào và môi trường (*"Ta không bao giờ có đủ tài nguyên để thực hiện kiểm thử đầy đủ phần mềm"* và *"Ta không bao giờ chắc rằng ta đạt đủ 100% hoạt động kiểm thử phần mềm"*).

*(Nguồn: `1_Giới thiệu KTPM` — Slide 10, 15, 28, 29, 32)*

---

## 9. Phân biệt các khái niệm “Error”, “Fault” và “Failure” trong kiểm thử phần mềm

1. **Error (Lỗi)**: Là những vấn đề mà con người mắc phải trong quá trình phát triển các sản phẩm phần mềm (khi lập trình viên phạm lỗi trong lập trình, còn gọi là *bug*). Lỗi có thể phát tán qua các giai đoạn (ví dụ: lỗi xác định yêu cầu dẫn đến sai thiết kế và sai khi lập trình). **Error là nguyên nhân dẫn đến sai (Fault).**
2. **Fault (Sai)**: Là **kết quả của Error** được thể hiện bên trong chương trình. Fault có thể nằm ẩn và khó bị phát hiện.
3. **Failure (Thất bại)**: Xảy ra khi một **Fault được thực thi** trong chương trình (lỗi bộc lộ ra ngoài khi đã phân phối cho người dùng). Trong thực tế thường quy chung về *bug* (tester) hay *defect* (dev), phân mức ảnh hưởng: `high`, `normal`, `low`.

*(Nguồn: `1_Giới thiệu KTPM` — Slide 19, 20)*

---

## 10. Mục đích của một kiểm thử viên trong kiểm thử phần mềm

- **Mục đích cốt lõi**: Tìm các lỗi, tìm thấy chúng một cách **sớm nhất có thể** và chắc chắn rằng chúng **sẽ được sửa** (*"The goal of a software tester is to find bugs, find them as early as possible, and make sure they get fixed"*).
- **Đặc điểm của kiểm thử viên**: Là những người thám hiểm, rất nghiêm khắc, luôn sáng tạo, cầu toàn, sử dụng óc phán đoán tốt, biết cách thuyết phục người khác, khéo léo và thích ngoại giao.

*(Nguồn: `1_Giới thiệu KTPM` — Slide 34, 35)*

---

## 11. Tại sao phải kiểm thử phần mềm? Các quan niệm không đúng trong kiểm thử phần mềm

- **Tại sao phải kiểm thử phần mềm?**
  - Phần mềm do con người tạo ra và con người luôn có khả năng mắc lỗi.
  - Về mặt thực tiễn:
    1. Lỗi cần được phát hiện sớm nhất có thể, ngay tại các bước đầu tiên trong quá trình phát triển phần mềm.
    2. Đảm bảo đưa ra sản phẩm chất lượng đến khách hàng nhằm có được độ tin cậy và sự hài lòng của khách hàng.
    3. Giảm chi phí cho nhà phát triển trong việc bảo trì, bảo hành các sản phẩm.
    4. Chi phí khắc phục lỗi thường lớn hơn nhiều so với chi phí thực hiện xây dựng phần mềm.
  *(Nguồn: `1_Giới thiệu KTPM` — Slide 15, 16)*
- **Các quan niệm không đúng trong kiểm thử phần mềm**:
  1. Kiểm thử phần mềm là quy trình chứng minh phần mềm không có lỗi.
  2. Ta có thể kiểm thử phần mềm đầy đủ, nghĩa là đã vét cạn mọi hoạt động kiểm thử cần thiết.
  3. Kiểm thử tự động có thể thay thế kiểm thử viên để đảm bảo phần mềm chất lượng.
  4. Kiểm thử phần mềm là một công việc đơn giản và ai cũng có thể làm được mà không cần đào tạo hay huấn luyện.
  5. Kiểm thử chỉ thực hiện khi phần mềm đã hoàn thành hoặc mỗi module của nó đã hoàn thành và thực thi được.
  *(Nguồn: `1_Giới thiệu KTPM` — Slide 28, 29, 30)*

---

## 12. Kỹ thuật kiểm thử luồng dữ liệu (Data Flow Testing) trong kiểm thử hộp trắng

- **Khái niệm & Bản chất**:
  - Bản chất là **kiểm thử chu trình sống của mỗi biến** trong chương trình, module hoặc hàm; được xây dựng dựa trên đồ thị luồng điều khiển (thay vì kiểm thử luồng đi, người ta kiểm tra các trạng thái hoạt động của biến).
  - Mục đích: phát hiện việc dùng biến không hợp lý (khai báo/nhập dữ liệu dư thừa hoặc không hợp lệ, thiếu định nghĩa/khởi tạo trước khi dùng, biến định nghĩa nhưng không dùng...).
  *(Nguồn: `3_Kiểm thử hộp trắng` — Slide 36, 37)*
- **3 trạng thái của biến**:
  1. **Definition (`d` — Khởi tạo)**: Khai báo biến (`int a;`) hoặc gán giá trị mới cho biến (`a = 5;`, `a = b + 1;`).
  2. **Use (`u` — Sử dụng)**:
     - `Pu` (Predicate use): Sử dụng trong phép điều kiện (ví dụ: `if (a > 0)` → `a: Pu`).
     - `Cu` (Computation use): Sử dụng trong phép tính, lời gọi hàm (ví dụ: `a = b + 1` → `b: Cu`).
  3. **Kill (`k` — Kết thúc)**: Biến được giải phóng/kết thúc vòng đời.
  *(Nguồn: `3_Kiểm thử hộp trắng` — Slide 37, 38)*
- **Phân tích 9 cặp trạng thái & các trạng thái độc lập**:
  - Hợp lệ (`OK`): `du`, `ud`, `uu`, `uk`, `kd`.
  - Bất thường (`KO`):
    - `dd`: biến chưa dùng lại định nghĩa lại → có khả năng dư thừa.
    - `dk`: biến định nghĩa rồi giải phóng → có khả năng dư thừa.
    - `ku`: biến giải phóng rồi lại dùng tiếp → **chắc chắn là lỗi**.
    - `kk`: biến giải phóng rồi lại giải phóng → dư thừa lệnh.
  - Trạng thái độc lập: `u`, `k` đứng đầu (chưa khai báo → compile error); `d` đứng một mình (khai báo không sử dụng → dư thừa).
  *(Nguồn: `3_Kiểm thử hộp trắng` — Slide 40, 41)*
- **Quy trình thực hiện 4 bước**:
  - **B1**: Từ thành phần kiểm thử, xây dựng đồ thị luồng điều khiển nhị phân tương ứng.
  - **B2**: Trên đồ thị luồng điều khiển, xây dựng đồ thị luồng dữ liệu.
  - **B3**: Xác định độ phức tạp `C(Vg)` của đồ thị.
  - **B4**: Với mỗi biến trong chương trình: xây dựng tối đa `C` đường thi hành tuyến tính độc lập trên đồ thị luồng dữ liệu, xác định các bất thường trạng thái biến và lập báo cáo đánh giá (`bug?`).
  *(Nguồn: `3_Kiểm thử hộp trắng` — Slide 42)*

---

## 13. Nêu, so sánh các mô hình phát triển phần mềm: Mô hình thác nước, mô hình chữ V, mô hình tăng trưởng, mô hình lặp và mô hình Agile

### 13.1. Các mô hình phát triển phần mềm
1. **Mô hình thác nước (*Waterfall Model*)** *(Slide 14–17)*:
   - Quy trình tuần tự và liên tiếp; giai đoạn mới chỉ bắt đầu khi giai đoạn trước hoàn thành. Kiểm thử chỉ bắt đầu sau khi lập trình xong.
   - *Áp dụng*: Dự án nhỏ, yêu cầu ổn định/rõ ràng, công nghệ ổn định.
   - *Ưu*: Đơn giản, dễ hiểu, dễ theo dõi tiến độ. *Nhược*: Thiếu linh hoạt, giao sản phẩm muộn, phát hiện lỗi muộn (chi phí sửa lớn), rủi ro cao với dự án lớn.
2. **Mô hình chữ V (*V-Model*)** *(Slide 18–21)*:
   - Còn gọi là mô hình Kiểm định (*Verification*) và Thẩm định (*Validation*). Phát triển và kiểm thử thực hiện đồng thời ngay từ đầu; mỗi cấp độ kiểm thử gắn với từng giai đoạn phát triển tương ứng.
   - *Áp dụng*: Dự án vừa và nhỏ, yêu cầu và tiêu chí chấp nhận rõ ràng, công nghệ ít thay đổi.
   - *Ưu*: Đơn giản, dễ quản lý, chủ động phát hiện lỗi sớm, cơ hội thành công cao hơn Waterfall. *Nhược*: Còn cứng nhắc, không có nguyên mẫu ban đầu, sản phẩm chỉ có ở cuối.
3. **Mô hình tăng trưởng (*Incremental Model*)** *(Slide 22–26)*:
   - Chia yêu cầu thành các module nhỏ độc lập; mỗi module đi qua đầy đủ vòng đời phát triển rồi tích hợp dần.
   - *Áp dụng*: Yêu cầu rõ ràng, khách hàng cần sản phẩm sớm, ưu tiên tính năng quan trọng trước.
   - *Ưu*: Phát triển nhanh, linh hoạt hơn Waterfall/Chữ V khi đổi phạm vi, dễ kiểm tra và sửa lỗi. *Nhược*: Cần plan và thiết kế tốt, tổng chi phí cao hơn Waterfall.
4. **Mô hình lặp (*Iterative Model*)** *(Slide 27–32)*:
   - Phát triển dần qua các vòng lặp (*iteration*); mỗi vòng lặp là một chu trình đầy đủ tạo ra phiên bản mới để review và cải tiến dần.
   - *Áp dụng*: Yêu cầu chính rõ nhưng cần cải tiến theo thời gian, người dùng tham gia sâu, dự án lớn và quan trọng.
   - *Ưu*: Hoàn thiện theo từng bước, ít thời gian làm tài liệu, có sản phẩm sớm cho khách hàng phản hồi, dễ quản lý rủi ro. *Nhược*: Dễ phát sinh vấn đề kiến trúc/thiết kế kéo dài vòng lặp, quản lý phức tạp, khó chốt chi phí/thời gian đầu dự án.
5. **Mô hình Agile (*Agile-Scrum*)** *(Slide 35–40)*:
   - Phương pháp linh hoạt, lặp và tăng trưởng theo từng *Sprint* ngắn (1–4 tuần). Bốn giá trị cốt lõi: Cá nhân & tương tác hơn quy trình/công cụ; Sản phẩm tốt hơn tài liệu đầy đủ; Cộng tác khách hàng hơn đàm phán hợp đồng; Phản hồi thay đổi hơn bám sát kế hoạch.
   - *Ưu*: Một người làm nhiều vai trò (code + test), phát hiện lỗi sớm, khách hàng sớm thấy sản phẩm, hợp dự án yêu cầu hay thay đổi. *Nhược*: Đòi hỏi nhân sự hiểu biết và đủ kỹ năng Scrum, dễ thiếu thời gian/ngân sách do thay đổi liên tục.

### 13.2. So sánh các mô hình

#### A. Bảng tổng hợp 5 mô hình
| Tiêu chí | Thác nước (Waterfall) | Chữ V (V-Model) | Tăng trưởng (Incremental) | Lặp (Iterative) | Agile (Scrum) |
| --- | --- | --- | --- | --- | --- |
| **Cách tiếp cận** | Tuần tự từng pha | Tuần tự 2 nhánh đối xứng | Chia module tích hợp dần | Phiên bản sơ khởi cải tiến dần | Lặp & tăng trưởng theo Sprint (1–4 tuần) |
| **Thời điểm kiểm thử** | Sau khi coding xong | Song song ngay từ đầu | Theo từng module | Cuối mỗi iteration | Liên tục trong mỗi Sprint |
| **Khả năng thay đổi** | Khó thay đổi | Ít linh hoạt | Linh hoạt (chủ yếu thêm mới) | Linh hoạt (có thể sửa phần cũ) | Điều chỉnh linh hoạt bất cứ lúc nào |
| **Giao sản phẩm** | Toàn bộ cuối dự án | Toàn bộ cuối dự án | Từng phần chức năng sớm | Phiên bản chạy được sớm | Từng phần, liên tục |
| **Rủi ro** | Cao nếu yêu cầu sai | Thấp hơn Waterfall | Giảm rủi ro từng module | Dễ quản lý rủi ro | Thấp, phát hiện lỗi sớm |

#### B. So sánh Mô hình Lặp và Mô hình Tăng trưởng *(Slide 33–34)*
- **Giống nhau**: Phát triển từng bước, phát hành sớm, hỗ trợ thay đổi yêu cầu & nhận phản hồi thường xuyên, kiểm thử liên tục, cải tiến liên tục, giảm rủi ro, tài liệu linh hoạt.
- **Khác nhau**:
  - *Cách tiếp cận*: Tăng trưởng phát triển từng phần chức năng riêng biệt rồi tích hợp dần ↔ Lặp phát triển phiên bản sơ khởi rồi cải tiến dần qua các vòng lặp.
  - *Cấu trúc lặp*: Mỗi increment là vòng phát triển tính năng ↔ Mỗi iteration là vòng cải tiến toàn bộ hoặc một phần phần mềm.
  - *Tính độc lập*: Mỗi phần tương đối độc lập ↔ Các vòng lặp phụ thuộc và chỉnh sửa phần đã làm trước.
  - *Thay đổi*: Ít sửa phần trước, chủ yếu thêm mới ↔ Có thể sửa, thay đổi hoặc thiết kế lại phần đã có.
  - *Yêu cầu ban đầu*: Cần kiến trúc tổng thể rõ để chia phần ↔ Có thể bắt đầu với yêu cầu chưa hoàn chỉnh, bổ sung dần.

#### C. So sánh Mô hình Agile và Mô hình Thác nước *(Slide 40)*
- *Giao sản phẩm*: Agile giao từng phần, liên tục ↔ Waterfall giao toàn bộ cuối dự án.
- *Khả năng thay đổi*: Agile điều chỉnh linh hoạt ↔ Waterfall khó thay đổi giữa chừng.
- *Phản hồi*: Agile nhận sớm, điều chỉnh ngay ↔ Waterfall nhận muộn, khó điều chỉnh.
- *Rủi ro*: Agile thấp, phát hiện lỗi sớm ↔ Waterfall cao nếu yêu cầu ban đầu không đúng.

*(Nguồn: `2_Quy trình KTPM` — Slide 14–40)*
