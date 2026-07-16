# Nghiên cứu sản phẩm — App quản lý bán hàng (POS) cho cửa hàng nhỏ

> **Vai trò người viết:** chuyên gia sản phẩm.
> **Ngày:** 14/07/2026.
> **Mục đích tài liệu:** làm rõ *bài toán, khách hàng, luồng nghiệp vụ* và *đề xuất nên làm gì trước (MVP)* — trước khi bắt tay code.

---

## 0. Tóm tắt nhanh (đọc cái này là đủ ý chính)

- Đây là bài toán **rất phổ biến và đã có nhiều đối thủ mạnh** (KiotViet, Sapo, POS365, Loyverse). Lợi thế không nằm ở "có nhiều tính năng", mà ở **thao tác bán nhanh, đơn giản, chạy được lúc mất mạng**.
- Người dùng thật sự có **2 nhóm khác nhau**: *nhân viên thu ngân* (cần bán cực nhanh) và *chủ shop* (cần biết lãi/lỗ, tồn kho). App phải phục vụ tốt cả hai nhưng ưu tiên khác nhau.
- Với lựa chọn của bạn — **web trên máy tính + chạy offline + dùng thật cho 1 shop** — nên làm **1 shop cho thật chắc trước**, thiết kế dữ liệu sẵn sàng cho nhiều shop (multi-tenant) nhưng **chưa bật tính năng đó trong MVP**.
- **MVP (bản làm trước) chỉ nên gồm:** đăng nhập & phân quyền cơ bản → quản lý sản phẩm + tồn kho → màn hình bán hàng (giỏ, giảm giá, thu tiền, tạo đơn, trừ tồn, in hóa đơn) → báo cáo doanh thu/lãi đơn giản. Những thứ như khách hàng thân thiết, đa kênh, đa chi nhánh để **giai đoạn sau**.
- Lưu ý pháp lý VN: từ 1/6/2025, hộ kinh doanh doanh thu ≥ 1 tỷ/năm **bắt buộc hóa đơn điện tử từ máy tính tiền** (Nghị định 70/2025/NĐ-CP). MVP nên **in hóa đơn tạm (bán lẻ)** trước, chừa sẵn chỗ nối hóa đơn điện tử sau.

---

## 1. Bối cảnh & giả định

Dựa trên trao đổi với bạn, tài liệu này giả định:

| Yếu tố | Lựa chọn | Ảnh hưởng tới thiết kế |
|---|---|---|
| Ngành hàng | **Tổng quát** (chưa gắn 1 ngành) | Tập trung luồng bán lẻ theo món + tồn kho. Chưa làm đặc thù F&B (bàn, topping). |
| Thiết bị | **Web trên máy tính** | Màn hình lớn, nhập bằng bàn phím/chuột, có thể gắn máy quét mã vạch & máy in. |
| Kết nối | **Cần chạy offline** | Đây là ràng buộc kỹ thuật lớn nhất: dữ liệu phải lưu được trên máy, đồng bộ khi có mạng. |
| Mục tiêu | **Dùng thật cho 1 shop** | Ưu tiên *ổn định, đúng thực tế VN* hơn là nhiều tính năng hào nhoáng. |
| Thị trường | *Giả định:* **Việt Nam** | Cần tiếng Việt, tiền VND, hợp thói quen bán hàng VN, cân nhắc hóa đơn điện tử. |

> ⚠️ **Một mâu thuẫn cần chốt:** bạn mô tả "app cho nhiều cửa hàng, mỗi shop dữ liệu riêng (multi-tenant)" nhưng mục tiêu lại là "dùng thật cho 1 shop". Đề xuất: **thiết kế dữ liệu có sẵn khái niệm `shop_id`** (để sau này tách nhiều shop dễ dàng), nhưng **MVP chỉ vận hành 1 shop**. Cách này không tốn nhiều công thêm mà tránh phải đập đi làm lại về sau.

---

## 2. Bài toán & nỗi đau (vì sao cần app này)

### Nỗi đau của **chủ shop**
1. **Không biết thật sự lãi bao nhiêu.** Bán được nhiều nhưng cuối tháng không rõ lời/lỗ vì không tách được giá gốc – giá bán – chi phí.
2. **Thất thoát hàng & tiền.** Không biết mất hàng ở đâu, nhân viên bán sai giá, sai số lượng.
3. **Tồn kho mù mờ.** Không biết còn bao nhiêu, món nào sắp hết, món nào bán chậm đọng vốn.
4. **Phụ thuộc trí nhớ / sổ tay giấy.** Mất sổ là mất dữ liệu; không tra cứu lại được lịch sử.
5. **Khó quản khi vắng mặt.** Đi vắng là không kiểm soát được cửa hàng.

### Nỗi đau của **nhân viên thu ngân**
1. **Cần bán CỰC nhanh** lúc đông khách — mọi thao tác thừa đều gây ùn khách.
2. **Sợ mất mạng là "đứng hình"**, không tính tiền được → đây chính là lý do bạn yêu cầu *offline*.
3. **Tính nhẩm tiền thối, giảm giá dễ sai**, gây tranh cãi với khách.

### Nỗi đau chung khiến các giải pháp hiện tại chưa hoàn hảo
- Phần mềm nhiều tính năng nhưng **rối, khó dùng** với người lớn tuổi/không rành công nghệ.
- Nhiều app **bắt buộc luôn có mạng**, hoặc phần offline chỉ là "chữa cháy" hạn chế.
- Chi phí thuê bao hàng tháng là gánh nặng với shop siêu nhỏ.

> 💡 **Cơ hội của sản phẩm này:** làm một POS **đơn giản – nhanh – chạy tốt offline**, đúng nhu cầu 1 shop nhỏ, thay vì cố nhồi nhét mọi thứ.

---

## 3. Khách hàng mục tiêu (personas)

### 👤 Persona 1 — Chủ shop ("chị Lan", 42 tuổi)
- Có 1 cửa hàng tạp hóa/thời trang nhỏ, 1–3 nhân viên.
- Không rành công nghệ, dùng điện thoại + máy tính cơ bản.
- **Muốn:** biết mỗi ngày bán được bao nhiêu, lãi bao nhiêu, còn hàng gì, ai bán ca nào.
- **Sợ:** mất tiền/mất hàng, phần mềm phức tạp, mất dữ liệu.
- **Việc quan trọng nhất với chị:** *báo cáo doanh thu – lãi – tồn kho* và *phân quyền để nhân viên không xem được thứ nhạy cảm*.

### 👤 Persona 2 — Nhân viên thu ngân ("em Minh", 20 tuổi)
- Đứng quầy, thao tác nhiều lần mỗi giờ.
- **Muốn:** bán nhanh, ít bấm, không phải suy nghĩ, in hóa đơn cái là xong.
- **Sợ:** máy chậm/treo, mất mạng, thao tác rắc rối lúc đông khách.
- **Việc quan trọng nhất với em:** *màn hình bán hàng nhanh & rõ ràng, tính tiền thối/giảm giá tự động*.

> Hai persona này **kéo sản phẩm về 2 hướng khác nhau** (chủ muốn "quản lý", nhân viên muốn "bán nhanh"). Thiết kế tốt là **tách 2 khu vực**: màn hình *Bán hàng* tối giản cho nhân viên, khu *Quản lý/Báo cáo* riêng cho chủ (ẩn sau phân quyền).

---

## 4. Các app tham khảo (học được gì)

| App | Định vị | Điểm mạnh đáng học | Điểm cần lưu ý |
|---|---|---|---|
| **KiotViet** (VN) | Đơn giản, ổn định cho shop truyền thống | Hiểu thói quen người bán Việt: thao tác nhanh, ít rườm rà; offline lưu tạm rồi tự đồng bộ | Thiên bán lẻ tại quầy; ít mạnh về đa kênh online |
| **Sapo POS** (VN) | Bán hàng **đa kênh** (offline + online) | Đồng bộ với sàn TMĐT & mạng xã hội, quản lý tập trung | Nhiều tính năng ⇒ nặng & phức tạp hơn nhu cầu 1 shop nhỏ |
| **POS365** (VN) | Mạnh về **offline** | Offline ổn định: mất mạng vẫn tính tiền + in hóa đơn, tự đồng bộ khi có mạng lại | Hướng trọn gói dịch vụ; ta chỉ học phần offline |
| **Loyverse** (quốc tế) | POS **miễn phí**, hợp shop siêu nhỏ | Miễn phí các tính năng lõi; **cảnh báo sắp hết hàng**, biến thể (variants), combo; app chạy offline | Khi offline **một số việc bị khóa** (hoàn hàng, thêm khách mới, thêm sản phẩm); quản lý nhân viên/tồn nâng cao là bản trả phí |

**Bài học rút ra cho sản phẩm của bạn:**
1. **Đơn giản thắng phức tạp** với shop nhỏ (bài học KiotViet & Loyverse).
2. **Offline là điểm bán hàng chủ lực** — nhưng ngay cả các ông lớn cũng *giới hạn* việc gì làm được khi offline (bài học Loyverse). ⇒ Ta nên xác định rõ: *offline làm được gì, cái gì đợi có mạng*.
3. **Miễn phí lõi + tính phí phần nâng cao** là mô hình phổ biến — nếu sau này thương mại hóa thì tham khảo.
4. Đừng vội làm **đa kênh (online)** như Sapo — đó là cuộc chơi lớn, không hợp MVP 1 shop.

---

## 5. Luồng nghiệp vụ chính (business flows)

### 5.1. Luồng BÁN HÀNG (quan trọng nhất — làm cho thật mượt)
```
Đăng nhập (nhân viên)
   → Chọn sản phẩm (bấm/tìm/quét mã vạch)
   → Thêm vào giỏ (chỉnh số lượng)
   → (tùy chọn) Chọn khách hàng
   → (tùy chọn) Áp giảm giá (theo % hoặc số tiền)
   → Chọn hình thức thu tiền (tiền mặt / chuyển khoản / QR)
   → Nhập tiền khách đưa → hệ thống tính tiền thối
   → Tạo đơn hàng
   → Tự động TRỪ TỒN KHO
   → In hóa đơn (máy in nhiệt) hoặc bỏ qua
   → Sẵn sàng cho khách tiếp theo
```
> Nguyên tắc: từ lúc bắt đầu tới lúc xong 1 đơn **càng ít cú bấm càng tốt**. Đây là nơi quyết định app "dễ dùng" hay không.

### 5.2. Luồng QUẢN LÝ SẢN PHẨM & TỒN KHO
```
Thêm/sửa/xóa sản phẩm:
   Tên · SKU (mã) · ảnh · giá bán · giá gốc (để tính lãi) · số lượng tồn · ngưỡng cảnh báo sắp hết
Nhập thêm hàng (nhập kho) → cộng tồn
Bán hàng → tự trừ tồn
Khi tồn ≤ ngưỡng cảnh báo → hiển thị cảnh báo "sắp hết"
```

### 5.3. Luồng ĐĂNG NHẬP & PHÂN QUYỀN
```
Chủ shop: xem tất cả (báo cáo, lãi, giá gốc, quản lý nhân viên, cài đặt)
Nhân viên: chỉ bán hàng + xem thông tin cần thiết; KHÔNG xem giá gốc/lãi/báo cáo tổng
```

### 5.4. Luồng BÁO CÁO CHO CHỦ
```
Doanh thu theo ngày/tuần/tháng
Lãi gộp = tổng (giá bán − giá gốc) của hàng đã bán
Top sản phẩm bán chạy
(sau này) Doanh thu theo nhân viên / theo ca
```

### 5.5. Luồng KHÁCH HÀNG (giai đoạn sau)
```
Lưu thông tin khách → gắn vào đơn → xem lịch sử mua của từng khách
(sau nữa) tích điểm / khách thân thiết
```

---

## 6. Cân nhắc riêng cho hoàn cảnh của bạn

### 6.1. "Offline trên web" — điểm khó nhất, cần hiểu đúng
Chạy offline trên trình duyệt là **làm được** (công nghệ thường dùng: PWA + lưu dữ liệu ngay trong máy như IndexedDB), nhưng có **mấy điều thực tế** cần chấp nhận:
- **Dữ liệu bán khi offline được lưu trên máy trước**, rồi **đồng bộ lên máy chủ khi có mạng lại** — giống cách KiotViet/POS365 làm.
- Cần **quy tắc rõ ràng** cho việc "cái gì làm được khi offline": *bán hàng, trừ tồn, in hóa đơn* nên chạy được offline; còn *báo cáo tổng hợp nhiều máy, thêm khách mới, đồng bộ nhiều thiết bị* có thể đợi online (bài học Loyverse).
- Rủi ro: **2 máy cùng bán 1 món lúc offline** → khi đồng bộ có thể lệch tồn kho. Với **1 shop 1 máy tính thì gần như không gặp**, nên MVP tạm bỏ qua, xử lý sau.

### 6.2. Hóa đơn & pháp lý VN (quan trọng nếu "dùng thật")
- Theo **Nghị định 70/2025/NĐ-CP**, từ **1/6/2025**, hộ kinh doanh doanh thu **≥ 1 tỷ đồng/năm** thuộc nhóm bán lẻ/ăn uống… **bắt buộc dùng hóa đơn điện tử khởi tạo từ máy tính tiền**, có kết nối dữ liệu với cơ quan thuế; loại hóa đơn này **không bắt buộc chữ ký số**.
- **Đề xuất cho MVP:** in **hóa đơn bán lẻ (phiếu tính tiền)** bình thường trước cho đủ dùng; **chừa sẵn chỗ** để sau này nối với nhà cung cấp hóa đơn điện tử (VD: MISA, VNPT…) nếu shop thuộc diện bắt buộc. Không nên ôm phần hóa đơn điện tử ngay từ đầu vì nó phức tạp và cần đăng ký với cơ quan thuế.

### 6.3. Thanh toán
- Tối thiểu: **tiền mặt** (tính tiền thối) + **chuyển khoản/QR** (VD hiển thị mã VietQR để khách quét). Chưa cần tích hợp cổng thanh toán thẻ trong MVP.

### 6.4. Phần cứng
- **Máy in hóa đơn nhiệt** khổ 58mm hoặc 80mm là phổ biến.
- **Máy quét mã vạch** cắm USB thường hoạt động như bàn phím → dễ tích hợp.

---

## 7. Đề xuất: NÊN LÀM GÌ TRƯỚC (MVP)

Nguyên tắc: **làm 1 shop cho thật chắc, đúng thực tế, đơn giản dễ dùng.** Chia làm nhiều giai đoạn để có thứ dùng được sớm.

### 🟢 Giai đoạn 1 — MVP (bản dùng được thật cho 1 shop)
*Mục tiêu: một nhân viên có thể bán hàng trọn vẹn, chủ shop xem được lãi/tồn.*
1. **Đăng nhập + phân quyền cơ bản** (chủ shop / nhân viên). Dữ liệu đã gắn sẵn `shop_id` (chuẩn bị cho multi-tenant sau).
2. **Quản lý sản phẩm**: thêm/sửa/xóa, giá bán, giá gốc, tồn kho, SKU, ảnh, ngưỡng cảnh báo sắp hết.
3. **Màn hình bán hàng**: chọn món → giỏ → giảm giá → thu tiền (mặt/chuyển khoản) → tạo đơn → **tự trừ tồn** → in hóa đơn.
4. **Danh sách đơn hàng** đã bán (xem lại, tìm kiếm).
5. **Báo cáo cơ bản cho chủ**: doanh thu & lãi gộp theo ngày, top sản phẩm bán chạy, cảnh báo hàng sắp hết.
6. **Chạy offline cơ bản**: bán + trừ tồn + in hóa đơn khi mất mạng; tự đồng bộ khi có mạng lại.

### 🟡 Giai đoạn 2 — Hoàn thiện (sau khi MVP chạy ổn)
- **Khách hàng**: lưu khách, gắn vào đơn, xem lịch sử mua.
- **Quản lý nhân viên nâng cao**: ca làm, doanh thu theo nhân viên, hoàn hàng/hủy đơn.
- **Nhập kho** bài bản (phiếu nhập, nhà cung cấp).
- **Báo cáo sâu hơn**: theo tuần/tháng, theo nhân viên, biểu đồ.

### 🔵 Giai đoạn 3 — Mở rộng (khi thật sự cần)
- **Multi-tenant thật**: bật quản lý **nhiều cửa hàng**, mỗi shop dữ liệu riêng.
- **Hóa đơn điện tử** nối cơ quan thuế (nếu shop thuộc diện bắt buộc).
- Khách thân thiết/tích điểm; bán đa kênh (online) — chỉ khi có nhu cầu rõ ràng.

> **Vì sao cắt gọn như vậy?** Với người mới, cố làm hết cùng lúc rất dễ đuối và bỏ dở. Có một MVP *chạy thật* sớm sẽ giúp bạn học nhanh, thấy thành quả, và biết cái gì thật sự cần trước khi làm tiếp.

---

## 8. Rủi ro & câu hỏi còn mở (cần bạn quyết ở bước sau)

1. **Ngành hàng cụ thể:** nếu sau này xác định là F&B (quán ăn/cà phê) thì cần thêm *bàn, order tại bàn, topping* — sẽ đổi khá nhiều màn hình bán hàng.
2. **Số máy bán cùng lúc:** MVP giả định **1 máy/1 shop**. Nếu cần nhiều máy bán song song thì bài toán đồng bộ tồn kho khi offline sẽ phức tạp hơn.
3. **Lưu dữ liệu ở đâu:** chỉ trên máy (tiện, nhưng hỏng máy là mất) hay có máy chủ để sao lưu/đồng bộ? → ảnh hưởng lớn tới kiến trúc, nên chốt sớm.
4. **Hóa đơn:** shop của bạn có thuộc diện **bắt buộc hóa đơn điện tử** (doanh thu ≥ 1 tỷ/năm) không?
5. **Thanh toán:** cần QR động (VietQR sinh theo số tiền) hay chỉ cần QR tĩnh dán sẵn là đủ?

---

## 9. Nguồn tham khảo

- [So sánh Sapo và KiotViet — POS365](https://www.pos365.vn/review-so-sanh-sapo-va-kiotviet-giai-phap-nao-tot-hon-8618.html)
- [Top phần mềm quản lý bán hàng offline — EasyPOS](https://easypos.vn/phan-mem-quan-ly-ban-hang-offline/)
- [So sánh KiotViet, Sapo, MISA, POS365 — SofiPOS](https://sofipos.vn/blog/so-sanh-phan-mem-ban-hang-kiotviet-sapo-misa-pos365-sofipos)
- [Loyverse — Free POS Software (trang chủ)](https://loyverse.com/)
- [Loyverse — Tính năng POS](https://loyverse.com/features)
- [Loyverse — Quản lý tồn kho nâng cao](https://loyverse.com/advanced-inventory)
- [Nội dung mới Nghị định 70/2025/NĐ-CP — Cổng TTĐT Chính phủ](https://xaydungchinhsach.chinhphu.vn/mot-so-noi-dung-moi-cua-nghi-dinh-so-70-2025-nd-cp-ve-hoa-don-chung-tu-119250403074719995.htm)
- [Hộ kinh doanh trên 1 tỷ/năm phải xuất hóa đơn máy tính tiền — MISA eShop](https://www.misaeshop.vn/28175/ho-kinh-doanh-tren-1-ty-phai-xuat-hoa-don-may-tinh-tien/)
- [Nghị định 70/2025/NĐ-CP: Hộ kinh doanh cần quan tâm điều gì — POS365](https://www.pos365.vn/nghi-dinh-so-702025nd-cp-8561.html)

---

*Tài liệu do Claude soạn với vai trò chuyên gia sản phẩm, dựa trên trao đổi với chủ dự án và nghiên cứu các app tham khảo. Các mục "câu hỏi còn mở" cần được chốt trước khi sang bước thiết kế & lập trình.*
