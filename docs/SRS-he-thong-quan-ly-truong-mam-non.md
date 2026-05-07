# Đặc tả yêu cầu phần mềm (SRS)

## Hệ thống quản lý trường mầm non

**Phiên bản tài liệu:** 1.1  
**Người soạn:** BA / Product (theo template SRS-Template)  
**Tổ chức:** Dự án DATN — Hệ thống quản lý trường mầm non  
**Ngày:** 07/05/2026

**Cấu trúc tham chiếu:** [SRS-Template/srs-template.md](file:///D:/CODE/SRS-Template/srs-template.md) (IEEE 830 / ISO/IEC/IEEE 29148).

**Góc nhìn tài liệu:** người dùng cuối và nghiệp vụ nhà trường — mô tả *hệ thống phải làm gì* để phục vụ vận hành và trải nghiệm; không quy định chi tiết kỹ thuật triển khai.

---

## Mục lục

1. [Giới thiệu](#1-giới-thiệu)
2. [Tổng quan sản phẩm](#2-tổng-quan-sản-phẩm)
3. [Yêu cầu](#3-yêu-cầu)
4. [Xác minh](#4-xác-minh)
5. [Phụ lục](#5-phụ-lục)

---

## Lịch sử sửa đổi


| Người sửa | Ngày       | Lý do                                | Phiên bản |
| --------- | ---------- | ------------------------------------ | --------- |
| ThuyTT    | 07/05/2026 | Phiên bản khởi tạo theo template SRS | 1.0       |


---

## 1. Giới thiệu

### 1.1 Mục đích tài liệu

Tài liệu SRS này mô tả **yêu cầu có thể kiểm chứng** đối với **Hệ thống quản lý trường mầm non** — phần mềm web hỗ trợ nhà trường, giáo viên, phụ huynh và nhân viên trong quản lý hành chính — học vụ — tài chính — liên lạc — sức khỏe — dinh dưỡng.

**Đối tượng sử dụng tài liệu:** Ban giám hiệu và phòng hành chính (ưu tiên quy trình & báo cáo), giáo viên (ưu tiên lớp học và liên lạc phụ huynh), phụ huynh (ưu tiên minh bạch và tiện ích), đội phát triển, kiểm thử (SQA), vận hành và các bên liên quan đến hợp đồng/tuân thủ.

Tài liệu định nghĩa **phạm vi và kết quả kinh doanh** mà phần mềm phải đạt được; chi tiết thiết kế kỹ thuật nằm ở tài liệu kiến trúc/thiết kế riêng.

### 1.2 Phạm vi sản phẩm

**Tên sản phẩm:** Hệ thống quản lý trường mầm non (DATN).

**Mục đích kinh doanh:** Số hóa quy trình vận hành trường mầm non nhằm (1) giảm sai sót và thất lạc hồ sơ, (2) tăng minh bạch tài chính với phụ huynh, (3) cải thiện liên lạc giáo viên — phụ huynh theo thời gian thực, (4) theo dõi dinh dưỡng và sức khỏe có hệ thống, (5) hỗ trợ ra quyết định qua báo cáo và thống kê.

**Phạm vi bao gồm:**

- Ba không gian sử dụng (portal): **Quản trị (Admin)**, **Giáo viên (Teacher)**, **Phụ huynh (Parent)**; hỗ trợ vai trò **Nhân viên** trong nhóm quản trị khi có phân quyền phù hợp.
- Các nhóm năng lực chính: quản lý người dùng và phân quyền; học vụ (lớp, học sinh, điểm danh, tiến độ/báo cáo học tập); liên lạc (chat, thông báo, email); dinh dưỡng (thực đơn); tài chính (học phí, thanh toán trực tuyến, lịch sử, báo cáo thu chi); sức khỏe học sinh; chatbot hỗ trợ; báo cáo & xuất dữ liệu.

**Phạm vi loại trừ / tương lai (không bắt buộc trong phiên bản SRS này trừ khi được đưa vào phụ lục phát hành):** ứng dụng di động native riêng; nhận diện khuôn mặt điểm danh; gọi video; đa ngôn ngữ nâng cao; các hạng mục nâng cao khác — có thể được bổ sung qua phiên bản SRS sau.

### 1.3 Thuật ngữ, từ viết tắt


| Thuật ngữ      | Định nghĩa                                                                                            |
| -------------- | ----------------------------------------------------------------------------------------------------- |
| AC             | Acceptance Criteria — tiêu chí chấp nhận, điều kiện để coi yêu cầu đã đạt.                            |
| GV             | Giáo viên — người trực tiếp quản lý lớp và tương tác với phụ huynh về hoạt động hàng ngày của trẻ.    |
| Học sinh / Trẻ | Trẻ đang theo học tại trường mầm non; trong hệ thống thường gắn với hồ sơ và phụ huynh đại diện.      |
| Nhà trường     | Đơn vị vận hành (ban giám hiệu, hành chính, đội ngũ được phân quyền quản trị).                        |
| PayOS          | Cổng thanh toán trực tuyến tích hợp trong hệ thống (QR/thanh toán điện tử).                           |
| PH             | Phụ huynh / người giám hộ sử dụng portal để theo dõi con và thanh toán.                               |
| Portal         | Không gian ứng dụng dành riêng cho một nhóm người dùng (Admin / Teacher / Parent).                    |
| RBAC           | Kiểm soát truy cập theo vai trò — người dùng chỉ thực hiện được thao tác thuộc quyền của mình.        |
| SRS            | Software Requirements Specification — đặc tả yêu cầu phần mềm.                                        |
| Trường mầm non | Cơ sở giáo dục mầm non theo mô hình lớp — năm học — phụ huynh đóng học phí và nhận chăm sóc ban ngày. |


### 1.4 Tài liệu tham chiếu


| Tài liệu                                                            | Vai trò                                     | Ghi chú                                          |
| ------------------------------------------------------------------- | ------------------------------------------- | ------------------------------------------------ |
| `SRS-Template/srs-template.md`                                      | **Informative** — cấu trúc và thực hành SRS | Chuẩn hóa mục và ID yêu cầu                      |
| Quy định pháp lý về bảo vệ dữ liệu cá nhân / giáo dục (khi áp dụng) | **Normative** khi hợp đồng yêu cầu          | Bổ sung mã hiệu và phiên bản khi triển khai thật |


### 1.5 Tổ chức tài liệu

- **Mục 2** mô tả bối cảnh kinh doanh, người dùng và giả định.
- **Mục 3** chứa yêu cầu chức năng và phi chức năng có ID, có tiêu chí chấp nhận.
- **Mục 4** hướng dẫn ma trận xác minh.
- **Mục 5** tóm tắt các luồng nghiệp vụ tiêu biểu.

Từ khóa bắt buộc trong phát biểu yêu cầu: dùng **phải** (*shall*) cho nghĩa vụ bắt buộc; **nên** (*should*) cho khuyến nghị mạnh; **có thể** (*may*) cho tùy chọn — trong bản tiếng Việt này dùng rõ ràng “hệ thống phải / nên / có thể”.

---

## 2. Tổng quan sản phẩm

### 2.1 Góc nhìn sản phẩm (Product perspective)

Hệ thống là **ứng dụng web** phục vụ vận hành trường mầm non: người dùng truy cập qua trình duyệt trên máy tính hoặc thiết bị di động. Hệ thống **phụ thuộc** các dịch vụ ngoài để hoàn thành nghiệp vụ (thanh toán, realtime, AI) theo phạm vi tích hợp đã thống nhất; **ranh giới trách nhiệm** với ngân hàng/cổng thanh toán là xử lý giao dịch và thông báo kết quả theo hợp đồng tích hợp.

### 2.2 Chức năng sản phẩm (Product functions) — tóm tắt nghiệp vụ

Theo phạm vi §1.2, hệ thống **phải** hỗ trợ các nhóm chức năng sau (chi tiết hóa tại Mục 3):

1. **Quản trị & người dùng:** Quản lý tài khoản Admin, Giáo viên, Phụ huynh, Nhân viên; phân quyền theo chức năng.
2. **Học vụ:** Lớp học, năm học, hồ sơ học sinh, điểm danh, sổ liên lạc/báo cáo tiến độ.
3. **Liên lạc:** Chat 1-1 và nhóm theo lớp; thông báo; email tự động khi có cấu hình.
4. **Dinh dưỡng:** Thực đơn theo tuần/tháng; quản lý món/bữa; thống kê sử dụng món (nếu triển khai trong phạm vi phát hành).
5. **Tài chính:** Học phí, thanh toán trực tuyến, lịch sử, báo cáo thu chi, xuất hóa đơn/biên lai dạng PDF (theo khả năng cấu hình).
6. **Sức khỏe:** Hồ sơ sức khỏe, chỉ số phát triển, lịch sử khám (theo quy trình nhà trường).
7. **Trợ lý AI:** Chatbot hỗ trợ tra cứu/thông tin (theo phạm vi dữ liệu được cấp phép).
8. **Báo cáo:** Dashboard tổng quan; biểu đồ; xuất Excel/PDF.

### 2.3 Ràng buộc sản phẩm

- Hệ thống **phải** phân tách trải nghiệm theo **portal** và **vai trò** (Admin, Teacher, Parent; Staff trong nhóm quản trị).
- Xác thực **phải** dựa trên cơ chế token/API an toàn theo kiến trúc đã phê duyệt — mức chi tiết triển khai do kiến trúc quyết định, nhưng kết quả nghiệp vụ là **phiên làm việc được kiểm soát** và **thao tác trái quyền bị từ chối**.
- Giao diện **phải** hỗ trợ thiết bị di động (responsive) để GV và PH sử dụng trong ngày.
- Các tích hợp thanh toán và realtime **phải** có quy ước xử lý lỗi và thông báo cho người dùng (không để trạng thái “không rút được” sau thanh toán).

### 2.4 Đặc điểm người dùng


| Nhóm                | Kiến thức & bối cảnh                                   | Mục tiêu sử dụng                                     |
| ------------------- | ------------------------------------------------------ | ---------------------------------------------------- |
| Ban quản lý / Admin | Quen quy trình hành chính — tài chính — nhân sự trường | Ra quyết định, kiểm soát dữ liệu tập trung, báo cáo  |
| Giáo viên           | Sử dụng điện thoại/máy tính trong ngày làm việc        | Điểm danh nhanh, cập nhật thông tin trẻ, trao đổi PH |
| Phụ huynh           | Trình độ CNTT đa dạng; ưu tiên đơn giản                | Theo dõi con, học phí, liên lạc GV, nhận thông báo   |
| Nhân viên (Staff)   | Theo phân công nhiệm vụ                                | Hỗ trợ vận hành trong phạm vi được giao              |


### 2.5 Giả định và phụ thuộc

**Giả định:** Nhà trường có quy trình nghiệp vụ (ví dụ: danh mục học phí, lịch năm học) được nhập và duy trì trong hệ thống; PH có thông tin liên hệ và tài khoản hợp lệ; kết nối Internet ổn định trong giờ cao điểm.

**Phụ thuộc:** Dịch vụ thanh toán (PayOS); dịch vụ realtime (ví dụ Pusher/WebSocket); dịch vụ AI (ví dụ Groq); máy chủ email/SMTP nếu gửi email; cơ sở dữ liệu và chứng chỉ HTTPS trong môi trường production.

### 2.6 Phân bổ yêu cầu


| Giai đoạn / thành phần            | Nội dung chính                                                                                                                          |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Phát hành cốt lõi (MVP nghiệp vụ) | Đăng nhập theo vai trò, quản lý lớp — học sinh, điểm danh, học phí & lịch sử, thực đơn xem/cập nhật theo quyền, chat & thông báo cơ bản |
| Mở rộng vận hành                  | Báo cáo nâng cao, xuất Excel/PDF đồng loạt, tối ưu hiệu năng dữ liệu lớn                                                                |
| Đổi mới                           | Ứng dụng mobile, tích hợp sinh trắc học, video call (theo roadmap sản phẩm)                                                             |


---

## 3. Yêu cầu

Quy ước ID: `REQ-[AREA]-[NNN]` với AREA ∈ {FUNC, INT, PERF, SEC, REL, AVAIL, OBS, COMP, ML}.  
Mỗi yêu cầu có **Phát biểu**, **Cơ sở nghiệp vụ**, **Tiêu chí chấp nhận (AC)**, **Cách xác minh** (Kiểm thử | Phân tích | Kiểm tra tài liệu | Demo).

### 3.1 Giao diện bên ngoài

#### 3.1.1 Giao diện người dùng (UI)

- **REQ-INT-001 — Portal theo vai trò**
  - **Phát biểu:** Hệ thống **phải** cung cấp ba không gian chức năng tương ứng Admin, Giáo viên và Phụ huynh; sau đăng nhập, người dùng **phải** được đưa tới đúng không gian và chỉ thấy menu chức năng thuộc quyền.
  - **Cơ sở nghiệp vụ:** Giảm nhầm lẫn và rò rỉ thông tin giữa các nhóm người dùng.
  - **AC:** TK Admin không truy cập được màn hình chỉ dành cho Teacher theo URL trực tiếp; TK PH không xem được danh sách toàn trường.
  - **Xác minh:** Kiểm thử.
- **REQ-INT-002 — Thân thiện thiết bị di động**
  - **Phát biểu:** Các màn hình thường xuyên dùng trên lớp và tại nhà (điểm danh, tin nhắn, học phí, thực đơn) **phải** hiển thị khả dụng trên điện thoại (responsive).
  - **AC:** Hoàn thành các thao tác cốt lõi không cần cuộn ngang vô lý; nút bấm đủ lớn để chọn trên màn hình điện thoại phổ biến.
  - **Xác minh:** Kiểm thử + Kiểm tra giao diện.

#### 3.1.2 Giao diện phần cứng

- **REQ-INT-010 — Thiết bị truy cập**
  - **Phát biểu:** Hệ thống **phải** hoạt động trên trình duyệt hiện đại trên PC và smartphone; không yêu cầu thiết bị chuyên dụng cho chức năng cốt lõi (trừ các module tương lai như nhận diện khuôn mặt).
  - **Xác minh:** Kiểm thử tương thích trình duyệt theo kế hoạch dự án.

#### 3.1.3 Giao diện phần mềm (tích hợp)

- **REQ-INT-020 — Thanh toán học phí**
  - **Phát biểu:** Khi nhà trường bật thanh toán trực tuyến, hệ thống **phải** chuyển PH tới luồng thanh toán (PayOS hoặc cổng đã cấu hình), nhận kết quả và **phản ánh trạng thái** học phí/lịch sử rõ ràng cho PH và Admin.
  - **AC:** Sau thanh toán thành công, lịch sử hiển thị trạng thái thành công trong thời gian cho phép của kỹ thuật đồng bộ; sau thất bại/hủy, PH nhận thông báo phù hợp.
  - **Xác minh:** Kiểm thử tích hợp (sandbox).
- **REQ-INT-021 — Realtime liên lạc**
  - **Phát biểu:** Trò chuyện và cập nhật **phải** đạt trải nghiệm “gần realtime” trong điều kiện mạng bình thường (kênh WebSocket/provider realtime đã tích hợp).
  - **AC:** Tin nhắn gửi xuất hiện ở đầu nhận không cần tải lại trang trong điều kiện kiểm thử định nghĩa.
  - **Xác minh:** Kiểm thử.
- **REQ-INT-022 — Chatbot**
  - **Phát biểu:** Hệ thống **phải** cung cấp kênh hỏi đáp tự động cho PH qua dịch vụ AI đã tích hợp; câu trả lời **phải** giới hạn trong phạm vi dữ liệu và chính sách nhà trường đã cấu hình.
  - **AC:** Khi dịch vụ AI lỗi, người dùng nhận thông báo lỗi thân thiện và được hướng dẫn kênh liên hệ khác.
  - **Xác minh:** Kiểm thử + Demo.

---

### 3.2 Yêu cầu chức năng

#### Nhóm A — Quản trị & người dùng

- **REQ-FUNC-001 — Đăng nhập & phiên làm việc an toàn**
  - **Phát biểu:** Hệ thống **phải** xác thực người dùng trước khi cho phép truy cập dữ liệu nhạy cảm; phiên làm việc **phải** kết thúc khi đăng xuất hoặc khi hết hạn theo cấu hình.
  - **AC:** Sai mật khẩu theo ngưỡng cấu hình thì khóa hoặc cảnh báo; đăng xuất xóa quyền gọi API từ phiên đó.
  - **Xác minh:** Kiểm thử.
- **REQ-FUNC-002 — Quản lý người dùng và vai trò**
  - **Phát biểu:** Admin **phải** tạo/sửa/khóa tài khoản và gán vai trò (Admin, Teacher, Parent, Staff) theo §1.2; thao tác **phải** được ghi nhận để truy vết vận hành (tối thiểu: ai thay đổi, thời điểm — theo khả năng hệ thống).
  - **AC:** Người không có quyền không chỉnh được vai trò người khác.
  - **Xác minh:** Kiểm thử.

#### Nhóm B — Học vụ

- **REQ-FUNC-010 — Quản lý lớp và năm học**
  - **Phát biểu:** Admin **phải** cấu hình lớp, gán GV và gán học sinh theo năm học/học kỳ theo mô hình vận hành nhà trường.
  - **AC:** GV chỉ thấy học sinh của lớp được phân công.
  - **Xác minh:** Kiểm thử.
- **REQ-FUNC-011 — Hồ sơ học sinh**
  - **Phát biểu:** Hệ thống **phải** lưu và hiển thị thông tin học sinh cần cho vận hành (theo biểu mẫu nhà trường); PH **phải** xem được thông tin con mình được phép xem.
  - **AC:** PH không xem hồ sơ trẻ khác gia đình; Admin/GV xem theo quyền.
  - **Xác minh:** Kiểm thử.
- **REQ-FUNC-012 — Điểm danh**
  - **Phát biểu:** GV **phải** ghi nhận có mặt/vắng (hoặc trạng thái quy ước) cho từng học sinh theo ngày/buổi; hệ thống **phải** lưu trữ lịch sử để báo cáo.
  - **AC:** Điểm danh có thể hoàn tất trên một lớp trong thời gian ngắn (mục tiêu vận hành: vài phút); có thể sửa trong khung thời gian/quyền do nhà trường định nghĩa.
  - **Xác minh:** Kiểm thử + Demo.
- **REQ-FUNC-013 — Báo cáo tiến độ / sổ liên lạc**
  - **Phát biểu:** GV **phải** ghi nhận nhận xét/tiến độ theo quy trình nhà trường; PH **phải** đọc được phần được chia sẻ cho phụ huynh.
  - **Xác minh:** Kiểm thử.

#### Nhóm C — Liên lạc

- **REQ-FUNC-020 — Chat 1-1 GV–PH**
  - **Phát biểu:** GV và PH **phải** trao đổi tin nhắn trong ngữ cảnh được phép (ví dụ: PH chỉ nhắn GV liên quan lớp của con).
  - **AC:** Không hiển thị danh sách trò chuyện trái phép; có chỉ báo tin chưa đọc khi có (nếu triển khai).
  - **Xác minh:** Kiểm thử.
- **REQ-FUNC-021 — Chat nhóm theo lớp**
  - **Phát biểu:** Hệ thống **phải** hỗ trợ trao đổi nhóm theo lớp cho GV và PH trong lớp đó.
  - **Xác minh:** Kiểm thử.
- **REQ-FUNC-022 — Thông báo**
  - **Phát biểu:** Hệ thống **phải** đẩy thông báo trong ứng dụng cho sự kiện nghiệp vụ được cấu hình (ví dụ: học phí, tin nhắn — theo khả năng triển khai); với thông báo quan trọng hệ thống **nên** đạt độ trễ thấp (gần realtime).
  - **Xác minh:** Kiểm thử / Demo.

#### Nhóm D — Dinh dưỡng

- **REQ-FUNC-030 — Thực đơn**
  - **Phát biểu:** Nhà trường **phải** cập nhật thực đơn theo tuần/tháng; PH **phải** xem thực đơn áp dụng cho thời gian hiện tại hoặc được chọn.
  - **AC:** Thực đơn hiển thị rõ bữa và món (theo dữ liệu nhập); khi chưa có dữ liệu, hiển thị trạng thái “chưa cập nhật”.
  - **Xác minh:** Kiểm thử.

#### Nhóm E — Tài chính

- **REQ-FUNC-040 — Học phí & khoản thu**
  - **Phát biểu:** Admin **phải** cấu hình khoản học phí/phụ phí theo trẻ hoặc theo lớp (theo quy ước dự án); PH **phải** xem số tiền và kỳ áp dụng.
  - **Xác minh:** Kiểm thử.
- **REQ-FUNC-041 — Thanh toán & đối soát**
  - **Phát biểu:** PH **phải** khởi tạo thanh toán khi có khoản chưa đóng; Admin **phải** xem báo cáo/lịch sử để đối soát; hệ thống **nên** hỗ trợ luồng PayOS/chứng từ (PDF/email tùy cấu hình) để PH nhận biên lai.
  - **AC:** Trạng thái “đã thanh toán” chỉ sau xác nhận hợp lệ từ luồng thanh toán; không hiển thị thông tin thẻ/tài khoản nhạy cảm đầy đủ trên giao diện (che giấu theo chuẩn UX thanh toán).
  - **Xác minh:** Kiểm thử tích hợp + Kiểm thử.
- **REQ-FUNC-042 — Báo cáo thu chi**
  - **Phát biểu:** Admin **phải** xem báo cáo theo kỳ (tháng/quý/năm — theo cấu hình báo cáo) và **có thể** xuất Excel/PDF.
  - **Xác minh:** Kiểm thử.

#### Nhóm F — Sức khỏe

- **REQ-FUNC-050 — Hồ sơ sức khỏe**
  - **Phát biểu:** GV/Admin **phải** ghi nhận thông tin sức khỏe/chỉ số theo quy trình (chiều cao, cân nặng, ghi chú y tế được phép lưu); PH **phải** xem phần được chia sẻ.
  - **AC:** Dữ liệu y tế nhạy cảm chỉ hiển thị cho vai trò được phép (tuân thủ chính sách nhà trường và pháp luật).
  - **Xác minh:** Kiểm thử.

#### Nhóm G — Báo cáo & dashboard

- **REQ-FUNC-060 — Dashboard Admin**
  - **Phát biểu:** Admin **phải** xem tổng quan chỉ số vận hành (điểm danh, học sinh theo lớp, thu chi — theo chỉ số đã thống nhất với nhà trường) qua biểu đồ/tổng hợp.
  - **Xác minh:** Demo + Kiểm thử.

#### Nhóm H — AI (xem thêm 3.6)

- **REQ-FUNC-070 — Trợ lý câu hỏi thường gặp**
  - **Phát biểu:** PH **phải** có thể đặt câu hỏi tiếng Việt về các chủ đề được phép (ví dụ: thực đơn, lịch — trong giới hạn dữ liệu); hệ thống **phải** trả lời hoặc từ chối lịch sự khi không có dữ liệu.
  - **Xác minh:** Kiểm thử.

---

### 3.3 Chất lượng dịch vụ (Quality of Service)

#### 3.3.1 Hiệu năng

- **REQ-PERF-001:** Thời gian phản hồi cho thao tác thường xuyên (điểm danh, mở danh sách lớp, gửi tin) **nên** đạt dưới ngưỡng mục tiêu do dự án đặt (ví dụ dưới 3 giây ở điều kiện mạng văn phòng) — cụ thể hóa trong kế hoạch kiểm thử hiệu năng.
- **REQ-PERF-002:** Xuất Excel/PDF **nên** hoàn tất trong thời gian chấp nhận với khối lượng dữ liệu định nghĩa; với dữ liệu rất lớn **nên** có giới hạn hoặc xử lý bất đồng bộ để tránh timeout.

#### 3.3.2 Bảo mật

- **REQ-SEC-001:** Mật khẩu và thông tin đăng nhập **phải** được bảo vệ theo thực hành mật mã phổ biến (ví dụ băm bcrypt hoặc tương đương); không lộ token trong URL công khai.
- **REQ-SEC-002:** RBAC **phải** được áp dụng cho mọi API/tính năng nhạy cảm.
- **REQ-SEC-003:** Dữ liệu trẻ em và PH **phải** được phân quyền chặt; có cơ chế sao lưu/phục hồi theo chính sách vận hành.

#### 3.3.3 Độ tin cậy

- **REQ-REL-001:** Giao dịch thanh toán **phải** idempotent ở mức nghiệp vụ (tránh ghi nhận hai lần cho một giao dịch thành công — thiết kế chi tiết do tech quyết định, kiểm chứng bằng kịch bản test).
- **REQ-REL-002:** Khi dịch vụ ngoài (AI/realtime/thanh toán) lỗi, hệ thống **phải** báo rõ và không làm hỏng dữ liệu lõi đã lưu.

#### 3.3.4 Sẵn sàng

- **REQ-AVAIL-001:** Mục tiêu sẵn sàng **nên** được thỏa thuận với chủ sở hữu sản phẩm (ví dụ 99% thời gian giờ hành chính) và **nên** có cửa sổ bảo trì thông báo trước.

#### 3.3.5 Khả năng quan sát (Observability)

- **REQ-OBS-001:** Hệ thống **phải** ghi log lỗi phía máy chủ cho sự cố thanh toán, đăng nhập thất bại bất thường, và lỗi tích hợp — phục vụ vận hành (chi tiết trường log do OPS quy định).

---

### 3.4 Tuân thủ

- **REQ-COMP-001:** Xử lý dữ liệu cá nhân của trẻ và PH **phải** tuân thủ chính sách bảo mật và quy định pháp luật hiện hành áp dụng cho đơn vị chủ quản (bổ sung văn bản pháp khi ký hợp đồng).
- **REQ-COMP-002:** Hóa đơn/chứng từ **phải** đáp ứng quy định kế toán/thuế **nếu** nhà trường sử dụng cho mục đích kế toán (phạm vi cụ thể do kế toán xác nhận).

---

### 3.5 Thiết kế và triển khai (ràng buộc cấp dự án)

- **REQ-BUILD-001:** Môi trường chạy **phải** gồm máy chủ ứng dụng, CSDL và HTTPS trong production (stack và phiên bản cụ thể theo tài liệu kiến trúc kỹ thuật).
- **REQ-BUILD-002:** **Nên** có pipeline CI/CD và kiểm thử tự động cơ bản theo quy trình đội dự án.

*(Các mục chi phí, deadline, POC, change management — bổ sung khi có quyết định quản trị dự án.)*

---

### 3.6 AI / ML

- **REQ-ML-001 — Phạm vi trả lời:** Chatbot **không được** khẳng định thông tin không có trong dữ liệu được phép; **phải** có cảnh báo “thông tin tham khảo”.
- **REQ-ML-002 — Giám sát:** **Nên** ghi nhận phản hồi sai/không hài lòng để cải thiện nội dung FAQ và kịch bản.
- **REQ-ML-003 — Con người trong vòng lặp:** Các yêu cầu pháp lý/y tế **phải** được chuyển cho nhân sự nhà trường; bot **không** thay thế chẩn đoán y khoa.

---

## 4. Xác minh

Ma trận dưới đây **nên** được mở rộng trong công cụ quản lý test (ví dụ TMS); liên kết tới ca kiểm thử cụ thể khi có.


| ID yêu cầu        | Phương pháp                  | Mức độ ưu tiên nghiệp vụ | Trạng thái    |
| ----------------- | ---------------------------- | ------------------------ | ------------- |
| REQ-FUNC-012      | Kiểm thử chức năng           | Cao                      | Chưa đánh giá |
| REQ-FUNC-041      | Kiểm thử tích hợp PayOS      | Cao                      | Chưa đánh giá |
| REQ-FUNC-020, 021 | Kiểm thử realtime            | Trung bình — Cao         | Chưa đánh giá |
| REQ-SEC-002       | Kiểm thử leo thang đặc quyền | Cao                      | Chưa đánh giá |
| REQ-PERF-001      | Kiểm thử hiệu năng           | Trung bình               | Chưa đánh giá |
| REQ-ML-001        | Kiểm thử + Rà soát nội dung  | Trung bình               | Chưa đánh giá |


---

## 5. Phụ lục

### Phụ lục A — Luồng nghiệp vụ tiêu biểu (tóm tắt cho BA)

**Buổi sáng tại trường:** GV đăng nhập → điểm danh → (mong đợi) PH nhận thông tin liên quan; nhà trường cập nhật thực đơn → PH tra cứu bữa ăn.

**Chat GV–PH:** Trao đổi realtime; thông báo trên thiết bị PH khi có.

**Thanh toán học phí:** PH xem học phí → thanh toán PayOS/QR → cập nhật trạng thái → nhận chứng từ (PDF/email nếu cấu hình).

**Chatbot:** PH hỏi ví dụ về thực đơn — bot trả lời trong phạm vi dữ liệu.

### Phụ lục B — Liên kết tài liệu kỹ thuật / kiểm chứng trong repo

- Đặc tả góc nhìn frontend & ma trận route (nếu dùng cho SQA): `docs/srs-preschool-features.md`

---

*Tài liệu này tuân cấu trúc SRS-Template; không thay thế hợp đồng pháp lý hoặc quyết định kiến trúc chi tiết.*