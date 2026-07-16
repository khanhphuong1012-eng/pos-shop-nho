# PRD — App quản lý bán hàng (POS) cho cửa hàng nhỏ

> **Loại:** Tài liệu yêu cầu sản phẩm (PRD), viết dễ hiểu cho người không rành lập trình.
> **Ngày:** 14/07/2026 · **Trạng thái:** Sẵn sàng cho bước thiết kế & lập trình.
> **Nguồn:** tổng hợp từ [research.md](research.md) và [yeu-cau-mvp.md](yeu-cau-mvp.md).
> **Quy ước:** `[MVP]` = làm ở bản đầu · `[Sau]` = để các bản sau. Mọi bảng dữ liệu đều có `shop_id` để sẵn sàng nhiều cửa hàng (multi-tenant).

---

## Problem Statement (Bài toán & khách hàng)

**Khách hàng:** chủ và nhân viên của một **cửa hàng bán lẻ nhỏ** ở Việt Nam.

- **Chủ shop** không biết chính xác **lãi/lỗ**, dễ **thất thoát hàng/tiền**, **mù mờ về tồn kho**, phụ thuộc sổ giấy/trí nhớ, và **khó kiểm soát khi vắng mặt**.
- **Nhân viên thu ngân** cần **bán thật nhanh** lúc đông khách, **sợ mất mạng là đứng hình**, và dễ **tính nhầm tiền thối/giảm giá**.

Các phần mềm hiện có (KiotViet, Sapo, POS365, Loyverse) hoặc **phức tạp khó dùng**, hoặc **phụ thuộc mạng**, hoặc **chi phí thuê bao** là gánh nặng với shop siêu nhỏ.

## Solution (Giải pháp — từ góc nhìn người dùng)

Một app POS **chạy trên web bằng máy tính**, **tiếng Việt**, **đơn giản – nhanh**, **chạy được khi mất mạng** và **tự sao lưu lên đám mây** khi có mạng. Nhân viên bán hàng gọn gàng; chủ shop thấy được doanh thu, lãi, tồn kho và những gì sắp hết — mà nhân viên không xem được thông tin nhạy cảm.

---

## User Stories

### A. Đăng nhập & phân quyền
1. `[MVP]` Là **chủ shop**, tôi muốn đăng nhập bằng tài khoản + mật khẩu, để chỉ tôi truy cập được phần quản lý.
2. `[MVP]` Là **nhân viên**, tôi muốn đăng nhập bằng tài khoản + mật khẩu riêng, để mọi đơn tôi bán được ghi tên tôi.
3. `[MVP]` Là **chủ shop**, tôi muốn tạo/sửa/xóa tài khoản nhân viên và gán vai trò, để kiểm soát ai được làm gì.
4. `[MVP]` Là **chủ shop**, tôi muốn nhân viên **không** xem được giá gốc, lãi và báo cáo tổng, để bảo vệ thông tin kinh doanh.
5. `[MVP]` Là **người dùng**, tôi muốn đăng xuất / chuyển người ở đầu ca, để đúng người chịu trách nhiệm đơn hàng.
6. `[Sau]` Là **nhân viên**, tôi muốn đăng nhập nhanh bằng mã PIN, để thao tác nhanh lúc đông khách.

### B. Sản phẩm & tồn kho
7. `[MVP]` Là **chủ shop**, tôi muốn thêm/sửa/xóa sản phẩm, để danh mục hàng luôn cập nhật.
8. `[MVP]` Là **chủ shop**, tôi muốn mỗi sản phẩm có **giá bán** và **giá gốc**, để hệ thống tính được lãi.
9. `[MVP]` Là **chủ shop**, tôi muốn quản lý **tồn kho** theo từng sản phẩm, để biết còn bao nhiêu hàng.
10. `[MVP]` Là **chủ shop**, tôi muốn gán sản phẩm vào **danh mục (nhóm hàng)**, để dễ tìm và xem báo cáo theo nhóm.
11. `[MVP]` Là **chủ shop**, tôi muốn mỗi sản phẩm có **SKU (mã)** và **ảnh (tùy chọn)**, để nhận diện sản phẩm.
12. `[MVP]` Là **chủ shop**, tôi muốn đặt **ngưỡng cảnh báo sắp hết** cho mỗi sản phẩm, để được nhắc nhập hàng kịp thời.
13. `[MVP]` Là **chủ shop**, tôi muốn **nhập thêm hàng** (tăng tồn), để cập nhật kho khi có hàng mới.
14. `[MVP]` Là **nhân viên**, tôi muốn tìm sản phẩm theo **tên** hoặc lọc theo **danh mục**, để thêm vào giỏ nhanh.
15. `[Sau]` Là **chủ shop**, tôi muốn sản phẩm có **biến thể** (size/màu) với tồn riêng, để bán hàng thời trang.
16. `[Sau]` Là **nhân viên**, tôi muốn **quét mã vạch** để thêm sản phẩm vào giỏ, để bán nhanh hơn.

### C. Bán hàng (đủ luồng: giỏ → giảm giá → thu tiền → trừ tồn → in hóa đơn)
17. `[MVP]` Là **nhân viên**, tôi muốn chọn sản phẩm và thêm vào **giỏ**, để bắt đầu một đơn.
18. `[MVP]` Là **nhân viên**, tôi muốn chỉnh **số lượng** từng món trong giỏ, để đúng nhu cầu khách.
19. `[MVP]` Là **nhân viên**, tôi muốn thấy **tạm tính** tự cập nhật, để biết tổng tiền tức thời.
20. `[MVP]` Là **nhân viên**, tôi muốn áp **giảm giá cả đơn** theo % hoặc số tiền, để chốt đơn theo thỏa thuận với khách.
21. `[MVP]` Là **chủ shop**, tôi muốn mỗi lần giảm giá được **ghi log** (ai giảm, bao nhiêu), để kiểm soát thất thoát.
22. `[MVP]` Là **nhân viên**, tôi muốn chọn **thanh toán tiền mặt** và nhập tiền khách đưa, để app **tính tiền thối**.
23. `[MVP]` Là **nhân viên**, tôi muốn chọn **thanh toán chuyển khoản/QR** và hiển thị mã QR, để khách quét trả tiền.
24. `[MVP]` Là **nhân viên**, tôi muốn **tạo đơn** khi thu tiền xong, để lưu giao dịch.
25. `[MVP]` Là **hệ thống**, khi tạo đơn tôi muốn **tự trừ tồn kho** đúng số lượng đã bán, để kho luôn chính xác.
26. `[MVP]` Là **nhân viên**, tôi muốn **in hóa đơn** (máy in nhiệt 80mm) hoặc bỏ qua, để giao hóa đơn cho khách.
27. `[MVP]` Là **nhân viên**, tôi muốn sau khi xong đơn màn hình sẵn sàng cho khách kế tiếp, để bán liên tục.
28. `[Sau]` Là **nhân viên**, tôi muốn giảm giá tới **từng món** trong giỏ, để linh hoạt hơn.

### D. Đơn hàng
29. `[MVP]` Là **nhân viên/chủ**, tôi muốn xem **danh sách đơn** đã bán và tìm theo ngày/mã đơn, để tra cứu lại.
30. `[MVP]` Là **nhân viên/chủ**, tôi muốn mở **chi tiết một đơn** (món, SL, giảm giá, tổng, người bán, giờ), để xem lại chính xác.
31. `[MVP]` Là **nhân viên**, tôi muốn **hủy đơn vừa bán** khi bấm nhầm, để **hoàn lại tồn kho** đúng.
32. `[MVP]` Là **chủ shop**, tôi muốn mọi lần **hủy đơn được ghi log** (ai, khi nào), để tránh lạm dụng.
33. `[Sau]` Là **nhân viên**, tôi muốn xử lý **trả hàng/hoàn tiền** sau nhiều ngày, để phục vụ khách đổi trả.

### E. Khách hàng & lịch sử
34. `[MVP]` Là **nhân viên**, tôi muốn bán cho **khách lẻ** (không cần nhập thông tin), để bán nhanh.
35. `[Sau]` Là **nhân viên**, tôi muốn **lưu thông tin khách** (tên/SĐT) và gắn vào đơn, để chăm khách quen.
36. `[Sau]` Là **chủ shop**, tôi muốn xem **lịch sử mua** của từng khách, để hiểu khách và tiếp thị.
37. `[Sau]` Là **chủ shop**, tôi muốn **tích điểm/khách thân thiết**, để giữ chân khách.

### F. Nhân viên
38. `[MVP]` Là **chủ shop**, tôi muốn quản lý danh sách nhân viên và vai trò, để phân công rõ ràng.
39. `[MVP]` Là **chủ shop**, tôi muốn mỗi đơn ghi rõ **nhân viên bán**, để quy trách nhiệm.
40. `[Sau]` Là **chủ shop**, tôi muốn xem **doanh thu theo nhân viên / theo ca**, để đánh giá hiệu quả.

### G. Báo cáo (chỉ chủ shop xem)
41. `[MVP]` Là **chủ shop**, tôi muốn xem **doanh thu theo ngày** (theo khoảng ngày tự chọn), để nắm tình hình bán.
42. `[MVP]` Là **chủ shop**, tôi muốn xem **lãi gộp** = tổng (giá bán − giá gốc), để biết thực sự lời bao nhiêu.
43. `[MVP]` Là **chủ shop**, tôi muốn xem **top sản phẩm bán chạy**, để biết nên nhập gì.
44. `[MVP]` Là **chủ shop**, tôi muốn xem **danh sách hàng sắp hết**, để nhập hàng kịp thời.
45. `[MVP]` Là **chủ shop**, tôi muốn báo cáo **chỉ mình tôi xem được**, để bảo mật kinh doanh.

### H. Offline & sao lưu
46. `[MVP]` Là **nhân viên**, tôi muốn **bán hàng, trừ tồn, in hóa đơn khi mất mạng**, để không gián đoạn bán hàng.
47. `[MVP]` Là **chủ shop**, tôi muốn khi có mạng dữ liệu **tự đồng bộ/sao lưu lên đám mây**, để hỏng máy không mất dữ liệu.

---

## Implementation Decisions

### Kiến trúc & nguyên tắc
- **Local-first:** app lưu dữ liệu **trên máy trước** (chạy offline), **đồng bộ/sao lưu lên đám mây** khi có mạng. Dịch vụ đám mây chọn loại **miễn phí/rẻ** cho 1 shop nhỏ.
- **Nền tảng:** web, chạy trên máy tính bằng trình duyệt (hướng PWA để hỗ trợ offline).
- **Multi-tenant sẵn sàng:** **mọi bảng dữ liệu có `shop_id`.** MVP chỉ vận hành **1 shop, 1 quầy**; nhiều quầy + đồng bộ wifi nội bộ + nhiều cửa hàng là bản sau.
- **Phân quyền theo vai trò:** `owner` (chủ) và `staff` (nhân viên).
- **Bảo mật:** mật khẩu **được mã hóa (hash)** khi lưu; **khóa bí mật** (API key đám mây...) để trong `.env`, `.env` nằm trong `.gitignore`, **không** đưa vào mã nguồn.

### Danh sách màn hình (screens)
| # | Màn hình | Ai dùng | Nội dung chính |
|---|---|---|---|
| S1 | Đăng nhập | Tất cả | Tài khoản + mật khẩu |
| S2 | Bán hàng (POS) | Nhân viên, Chủ | Lưới/tìm sản phẩm · giỏ · giảm giá · thu tiền · in |
| S3 | Danh sách đơn hàng | Nhân viên, Chủ | Tìm theo ngày/mã · mở chi tiết · hủy đơn |
| S4 | Chi tiết đơn | Nhân viên, Chủ | Món, SL, giảm giá, tổng, người bán, giờ |
| S5 | Danh sách sản phẩm | Chủ | Tìm/lọc · thêm/sửa/xóa · cảnh báo sắp hết |
| S6 | Thêm/sửa sản phẩm | Chủ | Tên, danh mục, SKU, ảnh, giá bán, giá gốc, tồn, ngưỡng |
| S7 | Nhập thêm hàng | Chủ | Chọn sản phẩm · tăng tồn |
| S8 | Quản lý nhân viên | Chủ | Danh sách · thêm/sửa/xóa tài khoản · vai trò |
| S9 | Báo cáo | Chủ | Doanh thu ngày · lãi gộp · top bán chạy · hàng sắp hết |
| S10 | Cài đặt shop | Chủ | Tên shop, thông tin in hóa đơn |
| S11 | Khách hàng `[Sau]` | Chủ, Nhân viên | Danh sách khách · lịch sử mua |

### Mô hình dữ liệu (multi-tenant — mọi bảng có `shop_id`)
> Mô tả ở mức khái niệm (không phải mã), để hình dung dữ liệu.

- **shops** — `id`, `ten_shop`, `thong_tin_in_hoadon`, `tao_luc`.
- **users** — `id`, **`shop_id`**, `ten_dang_nhap`, `mat_khau_hash`, `vai_tro` (owner|staff), `ho_ten`, `dang_hoat_dong`.
- **categories** — `id`, **`shop_id`**, `ten_danh_muc`.
- **products** — `id`, **`shop_id`**, `ten`, `category_id`, `sku`, `anh_url` (nullable), `gia_ban`, `gia_goc`, `ton_kho`, `nguong_canh_bao`, `dang_ban`.
- **orders** — `id`, **`shop_id`**, `ma_don`, `user_id` (người bán), `customer_id` (nullable), `giam_gia_kieu` (phan_tram|so_tien), `giam_gia_gia_tri`, `tong_tien`, `hinh_thuc_tt` (tien_mat|chuyen_khoan), `tien_khach_dua` (nullable), `tien_thoi` (nullable), `trang_thai` (ban|da_huy), `tao_luc`.
- **order_items** — `id`, **`shop_id`**, `order_id`, `product_id`, `ten_luc_ban`, `don_gia_luc_ban`, `gia_goc_luc_ban`, `so_luong`, `thanh_tien`.
- **customers** `[Sau]` — `id`, **`shop_id`**, `ten`, `so_dien_thoai`, `ghi_chu`.
- **activity_log** — `id`, **`shop_id`**, `user_id`, `hanh_dong` (giam_gia|huy_don|...), `chi_tiet`, `tao_luc`.

> Ghi chú: `order_items` lưu `don_gia_luc_ban` và `gia_goc_luc_ban` **tại thời điểm bán** để báo cáo lãi vẫn đúng dù sau này giá sản phẩm thay đổi.

### Dữ liệu mẫu (để test & hình dung)
- **shops:** `{id:1, ten_shop:"Tạp hóa Nhà Lan"}`
- **users:** `{id:1, shop_id:1, ten_dang_nhap:"lan", vai_tro:"owner", ho_ten:"Chị Lan"}`, `{id:2, shop_id:1, ten_dang_nhap:"minh", vai_tro:"staff", ho_ten:"Em Minh"}`
- **categories:** `{id:1, shop_id:1, ten:"Đồ uống"}`, `{id:2, shop_id:1, ten:"Bánh kẹo"}`
- **products:**
  - `{id:1, shop_id:1, ten:"Nước suối 500ml", category_id:1, sku:"NS500", gia_ban:5000, gia_goc:3500, ton_kho:40, nguong_canh_bao:10}`
  - `{id:2, shop_id:1, ten:"Bánh quy hộp", category_id:2, sku:"BQ01", gia_ban:35000, gia_goc:25000, ton_kho:8, nguong_canh_bao:10}` ← đang **sắp hết**
- **orders (mẫu):** `{id:1, shop_id:1, ma_don:"HD0001", user_id:2, giam_gia_kieu:"so_tien", giam_gia_gia_tri:2000, tong_tien:38000, hinh_thuc_tt:"tien_mat", tien_khach_dua:50000, tien_thoi:12000, trang_thai:"ban"}`
  - **order_items:** `{order_id:1, product_id:1, so_luong:1, don_gia_luc_ban:5000, gia_goc_luc_ban:3500}`, `{order_id:1, product_id:2, so_luong:1, don_gia_luc_ban:35000, gia_goc_luc_ban:25000}`
  - → Lãi gộp đơn này = (5000−3500) + (35000−25000) − 2000(giảm) = **9.500đ**.

### Hình thức thanh toán MVP
- **Tiền mặt** (nhập tiền khách đưa, tính tiền thối) và **chuyển khoản/QR** (hiển thị mã VietQR — tĩnh hay động sẽ chốt ở bước thiết kế).

---

## Testing Decisions

### Thế nào là một test tốt
- **Chỉ kiểm tra hành vi bên ngoài** (kết quả người dùng thấy), **không** phụ thuộc chi tiết code bên trong → sửa code mà hành vi giữ nguyên thì test vẫn xanh.
- Ưu tiên **ít điểm test (seam) nhất có thể**, đặt ở **tầng cao nhất**.

### Điểm test (seam) đề xuất
- **Seam chính — tầng "nghiệp vụ" (use-case/service):** gọi thẳng các thao tác như *tạo đơn, hủy đơn, tính lãi, trừ/hoàn tồn, tính báo cáo* rồi kiểm tra kết quả. Đây là nơi giá trị nhất và ổn định nhất để test.
- **Seam phụ — end-to-end luồng bán hàng** trên giao diện: mô phỏng một đơn từ chọn món → thu tiền → in, để chắc chắn luồng quan trọng nhất chạy đúng.
- **Test offline/đồng bộ:** kịch bản "mất mạng → bán vài đơn → có mạng lại → dữ liệu lên đám mây khớp".

### Tiêu chí kiểm thử (acceptance)
1. **Đăng nhập & quyền:** nhân viên đăng nhập được nhưng **không** mở được màn hình Báo cáo / không thấy giá gốc & lãi.
2. **Sản phẩm:** thêm sản phẩm với giá bán/giá gốc/tồn/ngưỡng; sản phẩm có `ton_kho ≤ nguong_canh_bao` hiện trong "hàng sắp hết".
3. **Bán hàng:** tạo đơn 2 món có giảm giá → **tổng tiền đúng**, **tiền thối đúng**, **tồn kho bị trừ đúng**.
4. **Giảm giá có log:** sau khi giảm giá, có bản ghi trong `activity_log` (ai, mức giảm).
5. **Hủy đơn:** hủy đơn vừa bán → tồn kho **hoàn lại đúng**, đơn chuyển trạng thái `da_huy`, có log.
6. **Báo cáo:** doanh thu ngày và **lãi gộp** tính đúng theo dữ liệu mẫu (đơn mẫu ra **9.500đ** lãi).
7. **Offline:** rút mạng vẫn tạo đơn + in được; cắm mạng lại, đơn được đồng bộ lên đám mây, **không trùng, không mất**.
8. **Multi-tenant:** mọi truy vấn dữ liệu **lọc theo `shop_id`**; dữ liệu shop này không lẫn shop khác (kiểm bằng 2 shop mẫu).

---

## Out of Scope (ngoài phạm vi bản này)
- Nhiều quầy (2–3 máy) + đồng bộ qua **wifi nội bộ**.
- Biến thể sản phẩm (size/màu); quét mã vạch.
- Quản lý khách hàng + lịch sử mua + tích điểm (chỉ để user story, **không code trong MVP**).
- Trả hàng/hoàn tiền; giảm giá theo từng món.
- Hóa đơn điện tử nối cơ quan thuế; đăng nhập PIN; báo cáo theo nhân viên/ca; bán đa kênh online.
- Nhiều cửa hàng thật (multi-tenant vận hành) — chỉ **chuẩn bị dữ liệu sẵn `shop_id`**.

## Further Notes
- Thị trường: Việt Nam, tiếng Việt, tiền VND.
- Pháp lý: nếu shop đạt doanh thu ≥ 1 tỷ/năm sẽ thuộc diện **hóa đơn điện tử từ máy tính tiền** (Nghị định 70/2025) — MVP in hóa đơn thường, chừa sẵn chỗ nối sau.
- Vì chưa có git/issue tracker, PRD này được lưu dạng file `PRD.md`. Khi cần, có thể đưa dự án lên GitHub và chuyển PRD thành issue.
- **Câu hỏi còn mở (bước thiết kế kỹ thuật):** chọn dịch vụ đám mây cụ thể; QR tĩnh hay động; có tính VAT trên hóa đơn không; ngành hàng cụ thể (F&B sẽ khác luồng).
