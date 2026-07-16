# Tài liệu yêu cầu — App quản lý bán hàng (POS), bản MVP

> **Loại tài liệu:** Yêu cầu sản phẩm (viết dễ hiểu cho người không rành lập trình).
> **Ngày chốt:** 14/07/2026.
> **Dựa trên:** [research.md](research.md) + phiên hỏi–đáp (grill) đã được chủ dự án duyệt.
> **Trạng thái:** ĐÃ DUYỆT phạm vi MVP. Sẵn sàng chuyển sang bước thiết kế & lập trình.

---

## 1. Mục tiêu

Xây một app bán hàng (POS) **chạy trên web, dùng bằng máy tính**, cho **một cửa hàng nhỏ dùng thật**. App phải:
- **Bán hàng nhanh, dễ dùng** cho nhân viên thu ngân.
- **Cho chủ shop biết lãi/lỗ và tình hình tồn kho.**
- **Chạy được khi mất mạng** (offline), và **tự sao lưu lên đám mây** khi có mạng để không mất dữ liệu.

Ngôn ngữ: **tiếng Việt**. Tiền tệ: **VND (đồng)**.

---

## 2. Phạm vi bản MVP (làm gì / KHÔNG làm gì)

### ✅ CÓ trong MVP
- Đăng nhập + phân quyền (chủ shop / nhân viên).
- Quản lý sản phẩm + tồn kho (có danh mục, SKU, ảnh tùy chọn, cảnh báo sắp hết).
- Màn hình bán hàng: giỏ → giảm giá → thu tiền → tạo đơn → trừ tồn → in hóa đơn.
- Danh sách đơn hàng + hủy đơn vừa bán (hoàn tồn).
- Báo cáo cho chủ: doanh thu ngày, lãi gộp, top bán chạy, cảnh báo sắp hết.
- Chạy offline (1 quầy) + sao lưu/đồng bộ đám mây khi có mạng.
- In hóa đơn máy in nhiệt khổ 80mm (kèm bản xem/PDF dự phòng).

### ❌ KHÔNG làm trong MVP (để các bản sau)
Nhiều quầy (2–3 máy) + đồng bộ qua wifi nội bộ · biến thể sản phẩm (size/màu) · quét mã vạch · quản lý khách hàng & lịch sử mua & tích điểm · trả hàng / hoàn tiền · giảm giá theo từng món · hóa đơn điện tử nối cơ quan thuế · đăng nhập bằng mã PIN · bán đa kênh online.

> **Ghi chú thiết kế:** dù MVP chỉ 1 quầy, **dữ liệu vẫn gắn sẵn `shop_id`** và giữ trường `SKU` để sau này mở rộng nhiều cửa hàng / thêm quét mã vạch mà không phải làm lại từ đầu.

---

## 3. Người dùng & phân quyền

Hai vai trò:

| Chức năng | Chủ shop | Nhân viên |
|---|:---:|:---:|
| Bán hàng, tạo đơn | ✅ | ✅ |
| Áp giảm giá cả đơn (được ghi log) | ✅ | ✅ |
| Hủy đơn vừa bán | ✅ | ✅ |
| Xem danh sách đơn hàng | ✅ | ✅ (đơn của mình) |
| Thêm/sửa/xóa sản phẩm | ✅ | ❌ |
| Xem **giá gốc** & **lãi** | ✅ | ❌ |
| Xem **báo cáo tổng** (doanh thu, lãi, top bán) | ✅ | ❌ |
| Quản lý tài khoản nhân viên | ✅ | ❌ |
| Cài đặt shop (tên, thông tin in hóa đơn...) | ✅ | ❌ |

- **Đăng nhập:** mọi người dùng **tài khoản + mật khẩu**.
- Mỗi đơn hàng ghi rõ **do nhân viên nào bán** (để quy trách nhiệm & báo cáo sau này).

---

## 4. Yêu cầu chức năng chi tiết

### 4.1. Đăng nhập & tài khoản
- Người dùng đăng nhập bằng **tài khoản + mật khẩu**.
- Chủ shop tạo/sửa/xóa tài khoản nhân viên và đặt vai trò.
- Đăng xuất / chuyển người dùng ở đầu ca.
- *(Ghi chú: nếu sau này gõ mật khẩu chậm lúc đông khách, sẽ bổ sung đăng nhập bằng mã PIN — không làm trong MVP.)*

### 4.2. Sản phẩm & tồn kho
- **Thêm / sửa / xóa** sản phẩm.
- Mỗi sản phẩm gồm: **tên**, **danh mục (nhóm hàng)**, **SKU (mã)**, **ảnh (tùy chọn)**, **giá bán**, **giá gốc**, **số lượng tồn**, **ngưỡng cảnh báo sắp hết**.
- **Nhập thêm hàng** (tăng tồn kho) — mức cơ bản: chỉnh số lượng tồn.
- Bán hàng **tự động trừ tồn**; hủy đơn **tự động hoàn tồn**.
- Khi `tồn ≤ ngưỡng cảnh báo` → đánh dấu **"sắp hết"** và đưa vào báo cáo cảnh báo.
- Tìm sản phẩm theo **tên** hoặc lọc theo **danh mục** (chưa có quét mã vạch).

### 4.3. Bán hàng (màn hình quan trọng nhất)
Yêu cầu: **thao tác ít, nhanh, rõ ràng**. Một đơn hàng gồm các bước:
1. Chọn sản phẩm (bấm trong lưới, hoặc gõ tên tìm) → thêm vào **giỏ**.
2. Chỉnh **số lượng** từng món trong giỏ; app tự tính tạm tính.
3. (Tùy chọn) Áp **giảm giá cả đơn**: theo **%** hoặc **số tiền** → app tính lại tổng. *(Ghi lại: ai giảm, mức giảm.)*
4. Chọn **hình thức thanh toán**: **tiền mặt** hoặc **chuyển khoản/QR**.
   - Tiền mặt: nhập **tiền khách đưa** → app **tính tiền thối**.
   - Chuyển khoản/QR: hiển thị mã QR (VietQR) để khách quét.
5. **Tạo đơn** → **trừ tồn kho** → hiện màn hình hoàn tất.
6. **In hóa đơn** (máy in nhiệt 80mm) hoặc bỏ qua → sẵn sàng cho khách kế tiếp.

### 4.4. Đơn hàng
- Xem **danh sách đơn** đã bán, tìm theo ngày / mã đơn.
- Mở xem **chi tiết một đơn** (món, số lượng, giảm giá, tổng tiền, nhân viên bán, giờ).
- **Hủy đơn vừa bán** (bấm nhầm): tồn kho được **hoàn trả**, đơn đánh dấu "đã hủy", **ghi log** (ai hủy, lúc nào).
- *(Trả hàng/hoàn tiền sau nhiều ngày: để bản sau.)*

### 4.5. Báo cáo cho chủ shop
- **Doanh thu theo ngày** (xem theo khoảng ngày tự chọn).
- **Lãi gộp** = tổng `(giá bán − giá gốc)` của hàng đã bán.
- **Top sản phẩm bán chạy.**
- **Cảnh báo hàng sắp hết** (danh sách sản phẩm dưới ngưỡng).
- Báo cáo chỉ **chủ shop** xem được.

### 4.6. In hóa đơn
- In bằng **máy in nhiệt khổ 80mm**.
- Hóa đơn gồm: tên shop, ngày giờ, danh sách món (tên, SL, đơn giá, thành tiền), giảm giá, tổng tiền, hình thức thanh toán, tiền khách đưa & tiền thối (nếu tiền mặt), tên nhân viên.
- Luôn có **bản xem trên màn hình / xuất PDF** để dùng khi chưa gắn máy in.
- Đây là **hóa đơn bán lẻ (phiếu tính tiền)**, chưa phải hóa đơn điện tử của cơ quan thuế.

---

## 5. Dữ liệu cần lưu (tóm tắt các "bảng")

Để bạn hình dung, app sẽ lưu những nhóm thông tin sau (mỗi nhóm gắn `shop_id`):
- **Shop:** tên, thông tin in hóa đơn.
- **Người dùng:** tên đăng nhập, mật khẩu (được **mã hóa an toàn**, không lưu dạng chữ thường), vai trò.
- **Danh mục:** tên nhóm hàng.
- **Sản phẩm:** tên, danh mục, SKU, ảnh, giá bán, giá gốc, tồn, ngưỡng cảnh báo.
- **Đơn hàng:** ngày giờ, nhân viên bán, danh sách món + số lượng + đơn giá, giảm giá, tổng tiền, hình thức thanh toán, trạng thái (bán/đã hủy).
- **Nhật ký (log):** các hành động nhạy cảm — giảm giá, hủy đơn (ai, khi nào, giá trị).

---

## 6. Yêu cầu phi chức năng (chất lượng)

- **Offline:** khi mất mạng vẫn **bán hàng, trừ tồn, in hóa đơn** được. Dữ liệu lưu ngay trên máy.
- **Sao lưu / đồng bộ:** khi có mạng, dữ liệu **tự đồng bộ và sao lưu lên đám mây** (dùng dịch vụ **miễn phí/rẻ**, đủ cho 1 shop nhỏ). Hỏng máy không mất dữ liệu.
- **Dễ dùng:** giao diện tiếng Việt, chữ to rõ, bán một đơn càng ít cú bấm càng tốt.
- **Hiệu năng:** thao tác bán hàng phản hồi nhanh, không giật lúc đông khách.
- **Bảo mật (rất quan trọng với chủ dự án):**
  - Mật khẩu người dùng phải được **mã hóa** khi lưu, **không bao giờ** lưu dạng chữ đọc được.
  - **Chìa khóa bí mật** để nối dịch vụ đám mây (API key, mật khẩu...) **KHÔNG** được ghi thẳng vào mã nguồn; phải để trong file cấu hình `.env` và `.env` phải nằm trong `.gitignore`.
  - Nhân viên không truy cập được dữ liệu ngoài quyền của mình.

---

## 7. Tiêu chí coi là "MVP hoàn thành"

MVP được xem là xong khi **một cửa hàng thật có thể dùng** với đủ các việc sau:
1. Chủ tạo được tài khoản nhân viên và phân quyền.
2. Chủ thêm được sản phẩm (giá bán, giá gốc, tồn, danh mục, ngưỡng cảnh báo).
3. Nhân viên bán trọn một đơn: chọn món → giảm giá → thu tiền (mặt/QR) → tạo đơn → tồn tự trừ → in hóa đơn 80mm.
4. Hủy được đơn bấm nhầm, tồn kho hoàn lại đúng.
5. **Rút mạng ra** vẫn bán và in được; **cắm mạng lại** dữ liệu đồng bộ lên đám mây.
6. Chủ xem được báo cáo doanh thu ngày, lãi gộp, top bán chạy, và danh sách hàng sắp hết.
7. Nhân viên **không** xem được giá gốc/lãi/báo cáo tổng.

---

## 8. Lộ trình các bản sau (tham khảo)

- **Bản 2:** nhiều quầy (2–3 máy) + đồng bộ qua **wifi nội bộ**; quản lý khách hàng + lịch sử mua; nhập kho bài bản.
- **Bản 3:** biến thể sản phẩm (size/màu); quét mã vạch; trả hàng/hoàn tiền; giảm giá từng món; đăng nhập PIN.
- **Sau nữa (khi cần):** multi-tenant nhiều cửa hàng thật; hóa đơn điện tử nối cơ quan thuế; tích điểm khách thân thiết; bán đa kênh online.

---

## 9. Giả định & câu hỏi còn mở

- **Giả định:** thị trường Việt Nam; 1 shop, 1 máy trong MVP; shop chưa thuộc diện bắt buộc hóa đơn điện tử.
- **Còn mở (quyết sau, ở bước thiết kế kỹ thuật):**
  1. Chọn dịch vụ đám mây cụ thể nào (gói miễn phí) để sao lưu/đồng bộ.
  2. Cách sinh mã QR chuyển khoản: QR tĩnh dán sẵn, hay QR động sinh theo số tiền.
  3. Có tính thuế/VAT trên hóa đơn không (đa số shop nhỏ hiện chưa cần).
  4. Ngành hàng cụ thể — nếu sau này là F&B (quán ăn/cà phê) sẽ cần thêm bàn/topping.

---

*Tài liệu do Claude soạn dựa trên phiên hỏi–đáp đã được chủ dự án duyệt. Bước tiếp theo đề xuất: thiết kế kỹ thuật (chọn công nghệ, dịch vụ đám mây) và dựng khung dự án.*
