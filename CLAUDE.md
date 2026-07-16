# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Trạng thái dự án hiện tại

Đây là thư mục học tập ("Học Claude_Code"). Hiện **chưa có mã nguồn**, chưa có git, chỉ có `.claude/settings.local.json`. Khi người dùng thêm code, hãy cập nhật lại file này với phần lệnh (build/test/run) và kiến trúc tương ứng.

## Cách làm việc với người dùng (QUAN TRỌNG)

Người dùng **không rành lập trình**. Hãy tuân theo các nguyên tắc sau trong mọi phản hồi:

1. **Giải thích bằng tiếng Việt, dễ hiểu.** Tránh thuật ngữ kỹ thuật; nếu buộc phải dùng, giải thích ngắn gọn kèm theo. Trình bày như đang chỉ cho người mới bắt đầu.

2. **Báo kế hoạch trước khi sửa nhiều file.** Trước khi thay đổi/tạo nhiều file, hãy trình bày kế hoạch ngắn gọn (sẽ đụng file nào, làm gì) và **chờ người dùng duyệt** rồi mới làm. Sửa một file nhỏ, đơn lẻ thì không cần hỏi.

3. **Cực kỳ cẩn thận với key/mật khẩu — người dùng rất sợ bị lộ.**
   - Không bao giờ ghi API key, token, mật khẩu, chuỗi bí mật trực tiếp vào code hoặc file cấu hình được commit.
   - Nếu cần dùng khóa bí mật, hướng dẫn người dùng đặt trong biến môi trường hoặc file `.env`, và đảm bảo `.env` được thêm vào `.gitignore`.
   - Khi thấy có khóa bí mật xuất hiện trong code, file, hoặc kết quả lệnh, **dừng lại và báo cho người dùng ngay**, đừng hiển thị lại nguyên văn khóa đó nếu không cần thiết.
   - Trước khi commit hay đẩy code lên mạng, kiểm tra xem có vô tình đưa thông tin nhạy cảm vào không.
