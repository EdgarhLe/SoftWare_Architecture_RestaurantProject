# KỊCH BẢN DEMO WEB QUẢN LÝ NHÀ HÀNG SEN VIỆT

**Thời lượng đề xuất:** 8–10 phút  
**Mục tiêu:** Trình bày một quy trình vận hành xuyên suốt từ mở ca, đón khách, gọi món, gửi chế biến, thanh toán đến kết ca và xem báo cáo.

## 1. Chuẩn bị trước khi thuyết trình

- Khởi động ứng dụng `RestaurantManagement.Web` và PostgreSQL; kiểm tra dữ liệu mẫu đã được nạp.
- Mở sẵn trang web trong trình duyệt và chuẩn bị đăng nhập lần lượt ba vai trò:

  | Vai trò | Tài khoản | Mật khẩu |
  | --- | --- | --- |
  | Thu ngân | `thungan` | `Admin@123` |
  | Nhân viên phục vụ | `phucvu` | `Admin@123` |
  | Quản lý | `quanly` | `Admin@123` |

- Bảo đảm hiện không có ca đang mở. Nếu có, dùng chức năng kết ca trước khi demo.
- Trên sơ đồ bàn hôm nay, chọn một bàn đang **Trống** và đủ chỗ cho 2 khách (ví dụ `T02`, nếu đang khả dụng).
- Chuẩn bị dùng món mẫu `M06 – Gà hấp lá chanh` và `M13 – Nước ép cam tươi`; chọn bàn khác nếu `T02` đang bận hoặc đã có lịch đặt gần giờ.

## 2. Kịch bản trình diễn

### Mở đầu — Giới thiệu mục tiêu (30 giây)

**Lời dẫn:**  
“Em sẽ trình bày về trang web quản lý vận hành nhà hàng Sen Việt của chúng em. Em sẽ trình diễn quy trình tiếp nhận khách chưa đặt bàn trước từ lúc mở ca đến khi thanh toán, dọn bàn và tổng hợp doanh thu. Hệ thống phân quyền theo từng vai trò nên mỗi vai trò chỉ thao tác trong phạm vi công việc của mình.”

### Bước 1 — Thu ngân mở ca (1 phút)

**Thao tác:** Đăng nhập `thungan` → mở **Quầy thu ngân / Mở ca** → giữ quầy `POS-01`, tiền đầu ca `2.000.000đ` → xác nhận mở ca.

**Lời dẫn:**  
“Trước khi phát sinh thanh toán, thu ngân mở ca và ghi nhận tiền mặt đầu ca. Dữ liệu này sẽ được dùng để đối soát khi kết ca.”

**Kết quả cần chỉ:** Ca mới có trạng thái đang hoạt động và tiền đầu ca được ghi nhận.

### Bước 2 — Phục vụ xếp khách vào bàn (1 phút)

**Thao tác:** Đăng xuất → đăng nhập `phucvu` → mở **Sơ đồ bàn** → chọn bàn trống → **Xếp khách vãng lai** → nhập `2` khách.

**Lời dẫn:**  
“Nhân viên phục vụ theo dõi sơ đồ bàn theo khu vực và trạng thái. Khi xếp khách, hệ thống kiểm tra bàn có đang trống và đủ sức chứa hay không, sau đó tạo đơn phục vụ cho bàn.”

**Kết quả cần chỉ:** Bàn đổi sang trạng thái **Có khách** và web chuyển đến màn hình gọi món của bàn.

### Bước 3 — Gọi món và gửi phiếu chế biến (2 phút)

**Thao tác:** Trên màn hình gọi món, thêm:

1. `1` phần `M06 – Gà hấp lá chanh`.
2. `2` ly `M13 – Nước ép cam tươi`, ghi chú `Ít đá`.
3. Nhấn **In phiếu chế biến KOT**.

**Lời dẫn:**  
“Nhân viên chọn món trực tiếp từ thực đơn. Món chưa gửi bếp vẫn có thể điều chỉnh; khi xác nhận gửi, hệ thống tạo phiếu KOT theo trạm chế biến và chuyển món sang trạng thái đang chế biến.”

**Kết quả cần chỉ:** Order hiển thị các món vừa gọi; thông báo gửi KOT thành công và số phiếu/trạm nhận. Tổng tiền món ban đầu là `290.000đ`.

### Bước 4 — Cập nhật món đã phục vụ và xem tạm tính (1 phút)

**Thao tác:** Trong danh sách món đã gửi, mở **Thao tác** → chọn **Đã lên món** cho món đã mang ra. Chọn **In Phiếu Tạm Tính** để xem chi tiết.

**Lời dẫn:**  
“Sau khi món được mang ra, nhân viên cập nhật trạng thái để theo dõi tiến độ phục vụ. Phiếu tạm tính tổng hợp tiền món và các khoản tính theo quy tắc hiện hành.”

**Kết quả cần chỉ:** Trạng thái món chuyển thành **Đã lên món**; phiếu tạm tính hiển thị các khoản tiền liên quan.

### Bước 5 — Thu ngân thanh toán (1–2 phút)

**Thao tác:** Nhấn **Yêu cầu thanh toán** → đăng xuất phục vụ → đăng nhập `thungan` → mở lại sơ đồ bàn và Order của bàn đang demo → chọn **Thanh Toán** → kiểm tra chi tiết hóa đơn → chọn **Tiền mặt** → xác nhận thu tiền.

**Lời dẫn:**  
“Thu ngân chỉ thanh toán sau khi mở ca. Hóa đơn hiển thị tiền món, VAT, phụ thu nếu rơi vào giờ cao điểm và số tiền cần thu. Khi xác nhận, hệ thống ghi nhận phương thức thanh toán, đóng Order và chuyển bàn sang trạng thái đang dọn.”

**Kết quả cần chỉ:** Hóa đơn có mã `INV-...` và trạng thái đã thanh toán; bàn chuyển sang **Đang dọn**. Số tiền cuối cùng do hệ thống tính; ngoài khung cao điểm, ví dụ này thường là `313.000đ` sau khi làm tròn VAT.

### Bước 6 — Dọn bàn và kết ca (1–2 phút)

**Thao tác:** Đăng xuất thu ngân → đăng nhập lại `phucvu` → trong sơ đồ bàn chọn **Đã dọn xong** cho bàn vừa thanh toán. Sau đó đăng nhập `thungan` → **Kết ca** → nhập số lượng tiền theo mệnh giá sao cho tổng tiền thực đếm khớp tiền mặt lý thuyết → xác nhận.

**Lời dẫn:**  
“Sau thanh toán, bàn chưa được xem là trống ngay mà chuyển sang trạng thái đang dọn. Khi phục vụ hoàn tất vệ sinh, bàn mới sẵn sàng đón khách tiếp theo. Cuối ca, thu ngân kiểm đếm tiền và đối soát với số liệu của hệ thống.”

**Kết quả cần chỉ:** Bàn trở về **Trống**; ca chuyển sang đã đóng và hiển thị chênh lệch quỹ. Nếu tiền đếm khớp, chênh lệch bằng `0đ`.

### Bước 7 — Quản lý xem báo cáo (1 phút)

**Thao tác:** Đăng nhập `quanly` → mở **Báo cáo doanh thu** → chọn khoảng ngày có hóa đơn demo → xem tổng quan.

**Lời dẫn:**  
“Quản lý xem kết quả vận hành tập trung qua báo cáo doanh thu, bao gồm số hóa đơn và các khoản tiền theo kỳ. Từ đây có thể đối chiếu giao dịch vừa thực hiện với hoạt động của ca.”

**Kết quả cần chỉ:** Hóa đơn demo nằm trong khoảng ngày lọc và được tính vào doanh thu theo phương thức thanh toán.

## 3. Kết thúc phần trình bày

**Lời kết gợi ý:**  
“Qua luồng này, hệ thống đã hỗ trợ các vai trò phối hợp trên cùng dữ liệu: phục vụ quản lý bàn và món, thu ngân xử lý hóa đơn và ca làm, còn quản lý theo dõi kết quả kinh doanh. Các trạng thái bàn và món được cập nhật xuyên suốt để hạn chế thao tác rời rạc.”

## 4. Lưu ý khi demo

- Trạng thái bàn, món và ca được lưu trong cơ sở dữ liệu. Nên kiểm tra lại bàn và ca trước giờ trình bày; không giả định dữ liệu vẫn ở trạng thái ban đầu sau một lần demo trước.
- Tiền hóa đơn có thể thay đổi theo thời điểm tạo Order, phụ thu cao điểm cuối tuần và quy tắc làm tròn. Khi thuyết trình, lấy con số đang hiển thị trên trang thanh toán làm kết quả chính thức.
- Trong phiên bản hiện tại, đường dẫn màn hình bếp `/Kitchen/Index` chuyển về sơ đồ bàn. Vì vậy, hãy trình bày thao tác gửi KOT và trạng thái món ngay trên màn hình Order; không giới thiệu `/Kitchen/Index` như một màn hình KDS độc lập.

---

## 5. KỊCH BẢN DEMO RIÊNG: KHÁCH ĐẶT BÀN TRƯỚC

**Thời lượng đề xuất:** 5–7 phút
**Mục tiêu:** Minh họa khách tự tra cứu bàn, đăng ký đặt trước, thanh toán cọc và được nhân viên tiếp đón bằng mã đặt bàn.

### Chuẩn bị

- Dùng luồng khách hàng không cần đăng nhập; mở sẵn `/Booking/Search`.
- Chọn bàn còn trống cho khung giờ demo, tránh bàn đã được giữ hoặc có booking xung đột.
- Đặt ngày/giờ ít nhất `60 phút` sau thời điểm hiện tại và không quá `365 ngày`; giờ đặt gần nhất không phải lúc nào cũng khả dụng.
- Chuẩn bị thông tin mẫu: `Nguyễn Minh Anh`, `0912345678`, `minhanh@example.com`, `4` khách.
- Sau khi xác nhận cọc, ghi lại mã `BK-...` và số điện thoại để tra cứu.
- Chuẩn bị tài khoản phục vụ `phucvu` / `Admin@123`. Với demo tiếp đón ngay, đặt lịch vào hôm nay ít nhất 60 phút sau hiện tại; ứng dụng cho phép check-in booking đã xác nhận từ sơ đồ bàn hôm nay.

### Bước 1 — Khách tra cứu bàn trống (1 phút)

**Thao tác:** Từ trang chủ mở **Đặt bàn** → tại `/Booking/Search`, chọn ngày/giờ, `4` khách và khu vực mong muốn (hoặc tất cả khu vực) → nhấn **Tìm bàn**.

**Lời dẫn:**
“Khách có thể chủ động kiểm tra tình trạng bàn mà không cần tài khoản. Hệ thống lọc theo ngày giờ, số khách, khu vực và lịch đặt hiện có để chỉ hiển thị bàn đủ sức chứa và không bị trùng lịch.”

**Kết quả cần chỉ:** Danh sách bàn phù hợp cùng khu vực, sức chứa và thời gian khách đã chọn. Nếu không có bàn, thử khu vực hoặc giờ khác.

### Bước 2 — Nhập thông tin và tạo yêu cầu đặt bàn (1 phút)

**Thao tác:** Chọn một bàn → tại biểu mẫu **BM13**, nhập họ tên, SĐT, email và yêu cầu đặc biệt, ví dụ `Cần ghế trẻ em` → nhấn **Xác Nhận & Thanh Toán Cọc**.

**Lời dẫn:**
“Khách xác nhận thông tin liên hệ và yêu cầu phục vụ. Với nhóm 4 khách, mức cọc được áp dụng là `200.000đ`; nhóm từ 6 khách trở lên là `500.000đ`. Bàn chỉ được giữ tạm trong 15 phút để khách hoàn tất bước cọc.”

**Kết quả cần chỉ:** Chuyển sang **BM14**, thấy thông tin booking, số tiền cọc, mã QR và thời gian giữ chỗ.

### Bước 3 — Xác nhận thanh toán cọc (1 phút)

**Thao tác:** Trên trang thanh toán cọc, trình bày QR, số tiền và nội dung chuyển khoản `COC BK-...` → nhấn **Tôi Đã Chuyển Khoản Thành Công**.

**Lời dẫn:**
“Trong bản demo, thao tác này mô phỏng xác nhận qua VietQR sandbox. Sau khi xác nhận, booking chuyển sang trạng thái đã cọc và mã đặt bàn được cấp để khách tra cứu, nhân viên đối chiếu.”

**Kết quả cần chỉ:** Trang **BM15** hiển thị mã booking, khách, bàn, giờ hẹn, tiền cọc và trạng thái **Đã xác nhận cọc**. Ghi lại mã booking để dùng ở bước tiếp theo.

> **Lưu ý:** Đây là luồng xác nhận sandbox của ứng dụng, không phải xác thực giao dịch thực tế từ ngân hàng. Email vé có thể được lưu thành bản xem trước trong thư mục `SentEmails` nếu SMTP chưa được cấu hình.

### Bước 4 — Nhân viên kiểm tra danh sách đặt và nhận khách (1 phút)

**Thao tác:** Đăng nhập `phucvu` → mở **Sơ đồ bàn** hôm nay → kiểm tra booking vừa tạo trong danh sách đặt bàn và bàn tương ứng → nhấn **Nhận bàn khách đặt**.

**Lời dẫn:**
“Nhân viên nhìn thấy booking đã xác nhận ngay trên sơ đồ và danh sách lịch hẹn. Khi khách đến, nhân viên check-in để ghi nhận tiếp nhận, chuyển bàn sang có khách và mở Order gắn với booking.”

**Kết quả cần chỉ:** Bàn chuyển sang **Có khách** và web mở màn hình Order. Order có thông tin booking và tiền cọc để được khấu trừ khi lập hóa đơn.

### Bước 5 — Tiếp tục phục vụ và kết thúc booking (1–3 phút)

**Thao tác:** Tiếp tục theo các bước gọi món, gửi KOT, đánh dấu món đã lên bàn và thanh toán ở **Bước 3–6** của kịch bản demo web chính.

**Lời dẫn:**
“Từ đây booking chuyển thành một lượt phục vụ như bình thường. Điểm khác biệt là Order được liên kết với booking, vì vậy tiền cọc được hiển thị và trừ vào hóa đơn khi khách thanh toán.”

**Kết quả cần chỉ:** Trang thanh toán hiển thị khoản tiền cọc đã khấu trừ; sau thanh toán, hóa đơn hoàn tất và bàn chuyển sang dọn dẹp.

### Kết luận gợi ý

“Luồng đặt trước giúp khách tự chọn thời gian và vị trí, nhà hàng giữ bàn sau khi xác nhận cọc, còn nhân viên tiếp nhận booking ngay trên sơ đồ vận hành. Khi khách dùng bữa, tiền cọc được liên kết xuyên suốt đến hóa đơn cuối cùng.”
