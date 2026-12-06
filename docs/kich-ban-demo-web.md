# KỊCH BẢN DEMO WEB QUẢN LÝ NHÀ HÀNG SEN VIỆT

**Thời lượng đề xuất:** 10–12 phút
**Mục tiêu:** Trình bày quy trình vận hành xuyên suốt của một bàn khách vãng lai: mở ca, xếp khách, gọi món, chuyển món sang chế biến, phục vụ, thanh toán, dọn bàn, kết ca và xem báo cáo. Kịch bản được viết để người thuyết trình có thể vừa thao tác trên web vừa giải thích mục đích và kết quả của từng bước.

## 1. Chuẩn bị trước khi thuyết trình

- Khởi động ứng dụng `RestaurantManagement.Web` và PostgreSQL; kiểm tra dữ liệu mẫu đã được nạp.
- Mở sẵn trang web trong trình duyệt và chuẩn bị đăng nhập lần lượt ba vai trò:

  | Vai trò | Tài khoản | Mật khẩu |
  | --- | --- | --- |
  | Thu ngân | `thungan` | `Admin@123` |
  | Nhân viên phục vụ | `phucvu` | `Admin@123` |
  | Quản lý | `quanly` | `Admin@123` |

- Bảo đảm hiện không có ca đang mở. Nếu có ca cũ, kết ca trước; hệ thống chỉ cho mở một ca đang hoạt động.
- Trên sơ đồ bàn hôm nay, chọn một bàn đang **Trống** và đủ chỗ cho 2 khách (ví dụ `T02`, nếu đang khả dụng).
- Chuẩn bị dùng món mẫu `M06 – Gà hấp lá chanh` và `M13 – Nước ép cam tươi`; chọn bàn khác nếu `T02` đang bận hoặc đã có lịch đặt gần giờ.
- Thao tác xác nhận VietQR trên bản demo là xác nhận mô phỏng; không cần chuyển tiền thật.

## 2. Kịch bản trình diễn
### Mở đầu — Giới thiệu mục tiêu (45 giây)

1. **Lời dẫn:** “Sau đây em xin giới thiệu về trang web của nhóm chúng em là hệ thống quản lý nhà hàng Sen Việt qua hai tình huống là: khách chưa đặt bàn và khách có đặt bàn. Em sẽ đi theo quy trình từ lúc tiếp nhận khách, phục vụ món, thanh toán cho đến khi quản lý xem báo cáo. Trong quá trình demo, em sẽ chuyển giữa các tài khoản phục vụ, thu ngân và quản lý để minh họa cách các vai trò phối hợp trên cùng hệ thống.”<br>
   **Thao tác:** Mở trang chủ của ứng dụng.

### Bước 1 — Thu ngân mở ca (1 phút)

1. **Lời dẫn:** “Đầu tiên, em đăng nhập vào tài khoản thu ngân. Trước khi bắt đầu nhận thanh toán, thu ngân cần mở ca làm việc.”<br>
   **Thao tác:** Chọn Đăng nhập trên thanh điều hướng, nhập tài khoản thu ngân và đăng nhập.
2. **Lời dẫn:** “ sau đó em chọn vào mục Quầy thu ngân để chọn chức năng mở ca .”<br>
   **Thao tác:** Mở menu Quầy thu ngân, chọn Mở ca.
3. **Lời dẫn:** “Em sử dụng quầy POS-01 và quỹ đầu ca hai triệu đồng. Hệ thống lưu người mở ca, thời điểm mở và số tiền ban đầu để làm căn cứ đối soát vào cuối ca.”<br>
   **Thao tác:** Kiểm tra mã quầy `POS-01`, tiền đầu ca `2.000.000đ`, rồi xác nhận mở ca.
4. **Lời dẫn:** “Ca đã được mở thành công. Nếu đã có một ca khác đang hoạt động, hệ thống sẽ không cho mở thêm ca mới mà yêu cầu đóng ca hiện tại trước.”<br>
   **Thao tác:** Chỉ màn hình ca đang hoạt động.

**Kết quả cần chỉ:** Ca ở trạng thái đang hoạt động, tiền đầu ca là `2.000.000đ`.

### Bước 2 — Phục vụ tiếp nhận khách vãng lai (1–2 phút)

1. **Lời dẫn:** “Bây giờ em chuyển sang vai trò nhân viên phục vụ để tiếp nhận khách. ”<br>
   **Thao tác:** Đăng xuất thu ngân, đăng nhập bằng tài khoản phục vụ.
2. **Lời dẫn:** “Sơ đồ bàn tổng hợp trạng thái bàn theo khu vực. Nhân viên có thể nhanh chóng nhận biết bàn trống, bàn có khách, bàn đã đặt hoặc bàn đang dọn.”<br>
   **Thao tác:** Mở Sơ đồ bàn (BM03), chọn khu vực có bàn trống.
3. **Lời dẫn:** “Em chọn một bàn đang trống và đủ chỗ cho hai khách. Trước khi mở bàn, hệ thống sẽ kiểm tra trạng thái hiện tại và sức chứa để tránh nhận khách vào bàn đang bận hoặc quá tải.”<br>
   **Thao tác:** Chọn bàn trống đủ sức chứa và nhấn Xếp khách vãng lai.
4. **Lời dẫn:** “Em nhập số lượng khách thực tế. Tên  là thông tin tùy chọn. Sau khi xác nhận, hệ thống tạo Order cho bàn và chuyển sang màn hình gọi món. Nếu số khách vượt sức chứa hoặc bàn không còn khả dụng, hệ thống sẽ báo lỗi và không mở Order.”<br>
   **Thao tác:** Trong cửa sổ Xếp Khách Vào Bàn, nhập `2` khách; tên khách có thể để trống hoặc nhập tên mẫu. Nhấn Xác nhận mở bàn & Gọi món.

**Kết quả cần chỉ:** Bàn chuyển sang **Có khách**; màn hình **Gọi Món (BM01)** hiển thị số bàn và mã Order.

### Bước 3 — Gọi món và gửi phiếu chế biến KOT (2 phút)

1. **Lời dẫn:** “Đây là thực đơn đang phục vụ. Mỗi món hiển thị giá và trạm chế biến, giúp nhân viên chọn đúng món và chuyển yêu cầu đến đúng khu vực.”<br>
   **Thao tác:** Chỉ vào danh sách danh mục và món đang mở bán.
2. **Lời dẫn:** “Em chọn một phần gà hấp lá chanh và thêm vào Order của bàn.”<br>
   **Thao tác:** Thêm `1` phần `M06 – Gà hấp lá chanh`.
3. **Lời dẫn:** “Tiếp theo em thêm hai ly nước ép và ghi chú ít đá để bộ phận pha chế nhận được yêu cầu cụ thể của khách.”<br>
   **Thao tác:** Thêm `2` ly `M13 – Nước ép cam tươi`, ghi chú `Ít đá`.
4. **Lời dẫn:** “Các món mới đang chờ gửi chế biến. Ở trạng thái này, nhân viên vẫn có thể sửa số lượng hoặc xóa món nếu khách thay đổi yêu cầu.”<br>
   **Thao tác:** Chỉ vào nhóm Chờ gửi chế biến, kiểm tra món, ghi chú và tổng tiền.
5. **Lời dẫn:** “Khi đã xác nhận món, em gửi KOT. Hệ thống nhóm món theo trạm, tạo phiếu chế biến, đồng thời chuyển trạng thái món sang đang nấu. Trong ví dụ này, gà được chuyển đến bếp nóng còn nước ép đến quầy bar.”<br>
   **Thao tác:** Nhấn In phiếu chế biến KOT và chờ thông báo xác nhận.

**Kết quả cần chỉ:** Có thông báo gửi KOT thành công và số phiếu/trạm tương ứng; tổng tiền món ban đầu là `290.000đ`, chưa gồm thuế và khoản điều chỉnh.

### Bước 4 — Cập nhật món đã lên món và xem tạm tính (1–2 phút)

1. **Lời dẫn:** “Khi món đã được chế biến xong và mang ra bàn, nhân viên cập nhật trạng thái để phản ánh đúng tiến độ phục vụ.”<br>
   **Thao tác:** Trong nhóm món đã gửi, tìm món đã hoàn tất và được mang ra bàn.
2. **Lời dẫn:** “Em chọn thao tác này để chuyển món sang trạng thái đã lên món. Trạng thái giúp nhân viên nhận biết món nào còn đang chế biến và món nào đã giao cho khách.”<br>
   **Thao tác:** Mở Thao tác bên cạnh món, chọn Đã lên bàn phục vụ.
3. **Lời dẫn:** “Trước khi thanh toán, em mở phiếu tạm tính để khách kiểm tra chi phí. Vì đây là khách  không đặt trước nên hóa đơn không có khoản tiền cọc cần khấu trừ.”<br>
   **Thao tác:** Mở In Phiếu Tạm Tính (BM02), kiểm tra tiền món, VAT và tổng tiền.
4. **Lời dẫn:** “Sau khi khách đồng ý với số tiền tạm tính, em quay lại Order để gửi yêu cầu thanh toán cho thu ngân.”<br>
   **Thao tác:** Quay lại màn hình Order.

**Kết quả cần chỉ:** Trạng thái món là **Đã lên bàn**; phiếu tạm tính hiển thị tổng tiền trước khi lập hóa đơn.

### Bước 5 — Gửi yêu cầu thanh toán và thu ngân lập hóa đơn (2 phút)

1. **Lời dẫn:** “Khách đã dùng bữa xong nên em thông báo cho thu ngân rằng bàn sẵn sàng thanh toán.”<br>
   **Thao tác:** Tại Order, nhấn Yêu cầu thanh toán.
2. **Lời dẫn:** “Em chuyển sang tài khoản thu ngân. Thu ngân có thể mở đúng Order để lập hóa đơn; các chức năng thanh toán được giới hạn theo quyền của vai trò này.”<br>
   **Thao tác:** Đăng xuất phục vụ, đăng nhập bằng tài khoản thu ngân. Mở sơ đồ bàn và chọn Order của bàn vừa phục vụ.
3. **Lời dẫn:** “Trên hóa đơn, em kiểm tra các khoản trước khi nhận tiền. Hệ thống tự tính VAT 8%, áp dụng phụ thu giờ cao điểm hoặc ưu đãi nếu điều kiện phù hợp. Số tiền chính thức cần thu là tổng hiển thị trên trang này.”<br>
   **Thao tác:** Chọn Thanh Toán (BM05), kiểm tra tiền món, VAT, phụ thu/ưu đãi nếu có và tổng cần thu.
4. **Lời dẫn:** “Em chọn phương thức tiền mặt và xác nhận số tiền nhận được. Nếu tiền khách đưa thiếu, hệ thống sẽ báo lỗi và không hoàn tất giao dịch. Khi thu đủ, hóa đơn được lưu, Order đóng và bàn chuyển sang trạng thái đang dọn.”<br>
   **Thao tác:** Chọn Tiền mặt, nhập số tiền khách đưa bằng hoặc lớn hơn số phải thu, rồi nhấn Xác Nhận Thu Tiền & In Hóa Đơn.
5. **Lời dẫn:** “Đây là hóa đơn vừa được tạo với mã hóa đơn, trạng thái thanh toán và phương thức thu tiền. Em sẽ dùng giao dịch này để minh họa đối soát cuối ca và báo cáo doanh thu.”<br>
   **Thao tác:** Chỉ trang chi tiết hóa đơn.

**Kết quả cần chỉ:** Hóa đơn `INV-...` đã thanh toán; bàn chuyển sang **Đang dọn**. Tổng tiền có thể thay đổi theo phụ thu, ưu đãi và quy tắc làm tròn; dùng số thực tế hiển thị trên BM05.

### Bước 6 — Hoàn tất dọn bàn và kết ca (1–2 phút)

1. **Lời dẫn:** “Sau khi thanh toán, bàn ở trạng thái đang dọn chứ chưa được xem là trống. Em quay lại vai trò phục vụ để xác nhận vệ sinh bàn.”<br>
   **Thao tác:** Đăng xuất thu ngân, đăng nhập lại bằng tài khoản phục vụ và mở Sơ đồ bàn.
2. **Lời dẫn:** “Khi hoàn tất dọn dẹp, nhân viên xác nhận thao tác này. Bàn chuyển về trạng thái trống và có thể được xếp khách mới.”<br>
   **Thao tác:** Tìm bàn vừa thanh toán và nhấn Đã dọn xong.
3. **Lời dẫn:** “Tiếp theo, thu ngân kết thúc ca làm việc và đối soát số tiền đã thu trong ca.”<br>
   **Thao tác:** Đăng xuất phục vụ, đăng nhập lại thu ngân rồi mở chức năng Kết ca.
4. **Lời dẫn:** “Tiền mặt lý thuyết được tính từ quỹ đầu ca cộng các hóa đơn thanh toán tiền mặt. Em nhập số lượng tờ tiền thực tế theo từng mệnh giá; hệ thống tự cộng tổng và hiển thị phần chênh lệch.”<br>
   **Thao tác:** Đọc tiền mặt lý thuyết; nhập số lượng từng mệnh giá sao cho tổng tiền đếm khớp; kiểm tra chênh lệch bằng `0đ`.
5. **Lời dẫn:** “Vì số tiền thực đếm khớp với số liệu lý thuyết, chênh lệch bằng không và thu ngân có thể đóng ca. Nếu có chênh lệch, hệ thống sẽ yêu cầu nhập giải trình và PIN phê duyệt của quản lý.”<br>
   **Thao tác:** Nhấn Xác Nhận Chốt Ca & Đóng Két.

**Kết quả cần chỉ:** Bàn trở về **Trống**; ca được đóng với chênh lệch quỹ `0đ`.

### Bước 7 — Quản lý xem báo cáo doanh thu (1 phút)

1. **Lời dẫn:** “Cuối cùng, em chuyển sang tài khoản quản lý để xem kết quả hoạt động. Báo cáo là chức năng dành cho quản lý, giúp theo dõi số liệu tổng hợp thay vì phải kiểm tra từng giao dịch riêng lẻ.”<br>
   **Thao tác:** Đăng xuất thu ngân, đăng nhập bằng tài khoản quản lý và mở Báo cáo doanh thu.
2. **Lời dẫn:** “Em chọn khoảng thời gian có hóa đơn vừa tạo. Tại đây có thể đối chiếu số lượng hóa đơn và doanh thu; số liệu được tổng hợp từ các hóa đơn đã thanh toán, không tính hóa đơn bị hủy.”<br>
   **Thao tác:** Chọn khoảng ngày có giao dịch demo và xem báo cáo.
3. **Lời dẫn:** “Ngoài xem trên màn hình, quản lý có thể xuất báo cáo dạng CSV để lưu trữ hoặc phân tích thêm.”<br>
   **Thao tác:** Nếu phù hợp, nhấn Xuất CSV.

**Kết quả cần chỉ:** Hóa đơn demo nằm trong khoảng ngày đã lọc và được tính vào doanh thu.

## 3. Kết thúc phần trình bày

**Lời kết gợi ý:**
“Qua tình huống vừa trình bày, em đã đi qua toàn bộ quy trình phục vụ một bàn khách: thu ngân mở ca, phục vụ mở bàn và ghi nhận món, món được gửi đến trạm chế biến, nhân viên cập nhật khi món đã lên bàn, thu ngân lập hóa đơn và nhận thanh toán, sau đó bàn được dọn và kết ca được đối soát. Cuối cùng, quản lý có thể theo dõi doanh thu từ cùng dữ liệu giao dịch. Điểm chính của hệ thống là các vai trò cùng sử dụng một nguồn dữ liệu, trạng thái bàn và món được cập nhật theo từng bước, giúp việc phối hợp và kiểm soát vận hành rõ ràng hơn.”

## 4. Lưu ý khi demo

- Trạng thái bàn, món và ca được lưu trong cơ sở dữ liệu. Nên kiểm tra lại bàn và ca trước giờ trình bày; không giả định dữ liệu vẫn ở trạng thái ban đầu sau một lần demo trước.
- Tiền hóa đơn có thể thay đổi theo thời điểm tạo Order, phụ thu cao điểm cuối tuần và quy tắc làm tròn. Khi thuyết trình, lấy con số đang hiển thị trên trang thanh toán làm kết quả chính thức.
- Trong phiên bản hiện tại, đường dẫn màn hình bếp `/Kitchen/Index` chuyển về sơ đồ bàn. Vì vậy, hãy trình bày thao tác gửi KOT và trạng thái món ngay trên màn hình Order; không giới thiệu `/Kitchen/Index` như một màn hình KDS độc lập.

---

## 5. KỊCH BẢN DEMO RIÊNG: KHÁCH ĐẶT BÀN TRƯỚC

**Thời lượng đề xuất:** 7–9 phút
**Mục tiêu:** Minh họa khách tự tra cứu bàn, đăng ký đặt trước, thanh toán cọc và được nhân viên tiếp đón bằng mã đặt bàn.

### Chuẩn bị

- Dùng luồng khách hàng không cần đăng nhập; mở sẵn `/Booking/Search`.
- Chọn bàn còn trống cho khung giờ demo, tránh bàn đã được giữ hoặc có booking xung đột.
- Đặt ngày/giờ ít nhất `60 phút` sau thời điểm hiện tại và không quá `365 ngày`; giờ đặt gần nhất không phải lúc nào cũng khả dụng.
- Chuẩn bị thông tin mẫu: `Nguyễn Minh Anh`, `0912345678`, `minhanh@example.com`, `4` khách.
- Sau khi xác nhận cọc, ghi lại mã `BK-...` và số điện thoại để tra cứu.
- Chuẩn bị tài khoản phục vụ `phucvu` / `Admin@123`. Với demo tiếp đón ngay, đặt lịch vào hôm nay ít nhất 60 phút sau hiện tại; ứng dụng cho phép check-in booking đã xác nhận từ sơ đồ bàn hôm nay.

### Mở đầu — Giới thiệu luồng đặt bàn trước (30 giây)

1. **Lời dẫn:** “Ở luồng này, em trình bày tình huống khách chủ động đặt bàn trước khi đến nhà hàng. Khách không cần tạo tài khoản: họ tự tra cứu giờ và vị trí, điền thông tin liên hệ, thanh toán cọc; khi khách đến, nhân viên tìm lịch hẹn và check-in để bắt đầu phục vụ.”<br>
   **Thao tác:** Khi chưa đăng nhập, mở Đặt bàn (BM12–14) trên thanh điều hướng.

### Bước 1 — Khách tìm bàn theo thời gian và số lượng người (1 phút)

1. **Lời dẫn:** “Khách có thể bắt đầu đặt bàn trực tiếp từ trang web mà không cần đăng nhập.”<br>
   **Thao tác:** Đảm bảo đang chưa đăng nhập, rồi mở Đặt bàn trên thanh điều hướng.
2. **Lời dẫn:** “Em nhập nhu cầu của khách. Thời gian cần đặt trước hiện tại tối thiểu 60 phút và không vượt quá 365 ngày; em chọn một mốc đáp ứng điều kiện này để tìm bàn.”<br>
   **Thao tác:** Tại BM12, chọn ngày, giờ, `4` khách và khu vực mong muốn hoặc tất cả khu vực.
3. **Lời dẫn:** “Hệ thống tìm các bàn đủ sức chứa và loại bàn đã có lịch xung đột trong khung phục vụ. Khách có thể so sánh khu vực và sức chứa trước khi chọn. Nếu không có kết quả, em sẽ đổi giờ hoặc khu vực rồi tìm lại thay vì chọn một bàn không khả dụng.”<br>
   **Thao tác:** Nhấn Tìm bàn, kiểm tra tên bàn, khu vực và sức chứa trong kết quả.
4. **Lời dẫn:** “Sau khi xác định được vị trí phù hợp, em chọn bàn này để chuyển sang biểu mẫu đăng ký đặt bàn.”<br>
   **Thao tác:** Chọn một bàn phù hợp trong danh sách kết quả.

**Kết quả cần chỉ:** Danh sách bàn phù hợp với ngày giờ và số khách đã nhập.

### Bước 2 — Nhập thông tin khách và gửi yêu cầu đặt bàn (1 phút)

1. **Lời dẫn:** “Em mở phiếu đăng ký dành cho đúng bàn vừa chọn.”<br>
   **Thao tác:** Nhấn Đặt bàn này (BM13) trên bàn đã chọn.
2. **Lời dẫn:** “Trước khi gửi yêu cầu, em đối chiếu lại thông tin lịch hẹn để tránh đặt nhầm bàn hoặc thời gian.”<br>
   **Thao tác:** Kiểm tra lại bàn, khu vực, ngày, giờ và số lượng khách trong phần tóm tắt.
3. **Lời dẫn:** “Thông tin liên hệ giúp nhà hàng nhận diện khách và gửi vé điện tử. Phần yêu cầu đặc biệt không bắt buộc; ở đây em ghi chú cần ghế trẻ em để nhân viên chuẩn bị trước.”<br>
   **Thao tác:** Nhập tên `Nguyễn Minh Anh`, SĐT `0912345678`, email `minhanh@example.com`; có thể nhập yêu cầu `Cần ghế trẻ em`.
4. **Lời dẫn:** “Với bốn khách, mức cọc là hai trăm nghìn đồng; nhóm từ sáu khách trở lên là năm trăm nghìn đồng. Khi gửi biểu mẫu, booking được tạo ở trạng thái chờ cọc và bàn được giữ tạm trong 15 phút để khách hoàn tất bước thanh toán.”<br>
   **Thao tác:** Chỉ vào quy định cọc, rồi nhấn Xác Nhận & Thanh Toán Cọc (BM14).

**Kết quả cần chỉ:** Trang BM14 hiển thị chi tiết booking, số tiền cọc, mã/nội dung chuyển khoản và thời gian giữ chỗ.

### Bước 3 — Xác nhận thanh toán cọc VietQR sandbox (1 phút)

1. **Lời dẫn:** “Thông tin chuyển khoản được gắn với mã booking để nhà hàng nhận diện khoản cọc thuộc về lịch đặt nào.”<br>
   **Thao tác:** Trên BM14, chỉ vào mã QR, ngân hàng, số tiền và nội dung `COC BK-...`.
2. **Lời dẫn:** “Trong buổi demo, nút này mô phỏng phản hồi thanh toán thành công từ VietQR sandbox. Đây không phải xác thực giao dịch thực từ ngân hàng, vì vậy em không thực hiện chuyển tiền thật.”<br>
   **Thao tác:** Giải thích đây là sandbox, không chuyển tiền thật; nhấn Tôi Đã Chuyển Khoản Thành Công để mô phỏng xác nhận.
3. **Lời dẫn:** “Sau khi xác nhận, trạng thái booking chuyển từ chờ thanh toán sang đã xác nhận và hệ thống ghi nhận giao dịch cọc. Em lưu lại mã booking cùng số điện thoại để nhân viên có thể tra cứu và đối chiếu.”<br>
   **Thao tác:** Chờ chuyển đến BM15, ghi lại mã booking `BK-...` và số điện thoại.

**Kết quả cần chỉ:** BM15 hiển thị mã booking, thông tin khách, bàn, giờ hẹn, tiền cọc và trạng thái **Đã xác nhận cọc**.

> **Lưu ý:** Đây là luồng xác nhận sandbox của ứng dụng, không phải xác thực giao dịch thực tế từ ngân hàng. Email vé có thể được lưu thành bản xem trước trong thư mục `SentEmails` nếu SMTP chưa được cấu hình.

### Bước 4 — Nhân viên tra lịch và check-in khách (1–2 phút)

1. **Lời dẫn:** “Bây giờ em chuyển sang phía nhà hàng. Nhân viên phục vụ mở sơ đồ bàn của đúng ngày để xem lịch hẹn cần tiếp đón.”<br>
   **Thao tác:** Đăng nhập bằng tài khoản phục vụ, mở BM03 và chọn ngày đặt bàn.
2. **Lời dẫn:** “Danh sách giúp nhân viên đối chiếu booking đã được đặt cọc trước khi nhận khách, tránh nhầm lịch hoặc tiếp nhận yêu cầu chưa xác nhận.”<br>
   **Thao tác:** Tìm booking vừa tạo trong danh sách, kiểm tra tên khách, giờ hẹn, bàn và trạng thái đã xác nhận.
3. **Lời dẫn:** “Thao tác check-in ghi nhận khách đã đến. Hệ thống chuyển booking sang đang dùng bữa, cập nhật bàn thành có khách và tạo Order liên kết với booking.”<br>
   **Thao tác:** Khi khách đến, nhấn Nhận bàn khách đặt.
4. **Lời dẫn:** “Order này gắn với lịch đặt ban đầu nên thông tin khách và tiền cọc tiếp tục được dùng ở bước tính hóa đơn, không phải nhập lại như một lượt khách vãng lai.”<br>
   **Thao tác:** Chỉ màn hình Order vừa mở.

**Kết quả cần chỉ:** Bàn chuyển sang **Có khách** và Order được mở cho bàn vừa check-in.

### Bước 5 — Gọi món, gửi KOT và cập nhật phục vụ (1–2 phút)

1. **Lời dẫn:** “Sau khi check-in, nhân viên ghi nhận món khách gọi như ở quy trình phục vụ thông thường. Em thêm món và đồ uống, đồng thời có thể ghi chú yêu cầu để trạm chế biến thực hiện chính xác.”<br>
   **Thao tác:** Trong Order, thêm một món và một đồ uống; ghi chú yêu cầu chế biến nếu cần.
2. **Lời dẫn:** “Trước khi gửi, em kiểm tra lại số lượng và ghi chú. Khi xác nhận, hệ thống tạo KOT theo trạm và chuyển món sang trạng thái đang chế biến.”<br>
   **Thao tác:** Kiểm tra nhóm món chờ gửi rồi nhấn In phiếu chế biến KOT.
3. **Lời dẫn:** “Khi nhân viên đã phục vụ món đến khách, em cập nhật trạng thái để Order phản ánh tiến độ thực tế.”<br>
   **Thao tác:** Sau khi món được mang ra, chọn Thao tác → Đã lên bàn phục vụ.
4. **Lời dẫn:** “Phiếu tạm tính cho biết chi phí hiện tại. Vì Order được tạo từ booking, thông tin tiền cọc được liên kết để hệ thống có thể khấu trừ lúc lập hóa đơn.”<br>
   **Thao tác:** Mở phiếu tạm tính.

**Kết quả cần chỉ:** KOT được tạo, trạng thái món được cập nhật và phiếu tạm tính hiển thị Order.

### Bước 6 — Thanh toán và đối chiếu tiền cọc (1–2 phút)

1. **Lời dẫn:** “Khi khách dùng bữa xong, nhân viên báo thu ngân để lập hóa đơn. Em chuyển sang vai trò thu ngân để thực hiện bước nhận thanh toán.”<br>
   **Thao tác:** Tại Order, nhấn Yêu cầu thanh toán; sau đó đăng nhập bằng tài khoản thu ngân.
2. **Lời dẫn:** “Thu ngân mở đúng Order để hệ thống tính số tiền phải thu dựa trên các món và booking đã liên kết.”<br>
   **Thao tác:** Mở Order của bàn và chọn Thanh Toán (BM05).
3. **Lời dẫn:** “Điểm cần lưu ý của đặt bàn trước là khách không phải trả lại khoản cọc. Hệ thống khấu trừ tiền cọc gắn với booking khỏi tổng hóa đơn; em kiểm tra khoản này cùng VAT và các ưu đãi trước khi xác nhận.”<br>
   **Thao tác:** Kiểm tra dòng tiền cọc đã khấu trừ cùng VAT, ưu đãi và tổng tiền còn phải thu.
4. **Lời dẫn:** “Sau khi đối chiếu số tiền còn lại, em chọn phương thức thu và xác nhận. Hệ thống ghi nhận hóa đơn, đóng Order và chuyển bàn sang trạng thái đang dọn.”<br>
   **Thao tác:** Chọn tiền mặt hoặc VietQR và xác nhận thanh toán.
5. **Lời dẫn:** “Ở kết quả cuối, hóa đơn cho thấy tiền cọc đã được trừ và bàn đang chờ dọn sau khi khách rời đi.”<br>
   **Thao tác:** Chỉ hóa đơn đã thanh toán và trạng thái bàn.

**Kết quả cần chỉ:** BM05 có khoản tiền cọc đã khấu trừ; thanh toán thành công và bàn chuyển sang **Đang dọn**.

### Kết luận gợi ý

“Luồng đặt bàn trước kết nối trải nghiệm của khách với công việc tại nhà hàng. Khách tự chọn thời gian và bàn, hệ thống giữ bàn trong lúc chờ cọc, nhân viên dựa vào lịch hẹn để check-in, rồi Order kế thừa thông tin booking. Khi thanh toán, tiền cọc được trừ đúng vào hóa đơn. Như vậy, thông tin đặt trước không bị tách rời khỏi quy trình phục vụ và thu ngân.”
