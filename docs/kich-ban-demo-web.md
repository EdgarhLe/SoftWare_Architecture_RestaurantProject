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
“Đây là hệ thống quản lý vận hành nhà hàng Sen Việt. Em sẽ trình diễn quy trình một bàn khách vãng lai từ lúc mở ca đến khi thanh toán, dọn bàn và tổng hợp doanh thu. Hệ thống phân quyền theo từng vai trò nên mỗi nhân viên chỉ thao tác trong phạm vi công việc của mình.”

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

**Thao tác:** Trong danh sách món đã gửi, mở **Thao tác** → chọn **Đã lên bàn phục vụ** cho món đã mang ra. Chọn **In Phiếu Tạm Tính** để xem chi tiết.

**Lời dẫn:**  
“Sau khi món được mang ra, nhân viên cập nhật trạng thái để theo dõi tiến độ phục vụ. Phiếu tạm tính tổng hợp tiền món và các khoản tính theo quy tắc hiện hành.”

**Kết quả cần chỉ:** Trạng thái món chuyển thành **Đã lên bàn**; phiếu tạm tính hiển thị các khoản tiền liên quan.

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
