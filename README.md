# VinUni AIInAction — HITL Policy Competition

| | |
|---|---|
| **Họ và tên** | Nguyễn Đức Hiếu |
| **Mã sinh viên** | 2A202600680 |

## Bài nộp

- [`hitl_policy.json`](hitl_policy.json) — Human-in-the-Loop policy cho AI agent phân tích dữ liệu trong môi trường lakehouse của ngân hàng.

## Tóm tắt thiết kế

Policy tuân theo nguyên tắc **default ALLOW** — chỉ định nghĩa các ngoại lệ:

- **HITL** cho các hành động hợp lệ nhưng cần người duyệt: gửi báo cáo số liệu quan trọng chưa kiểm chứng, truy vấn dữ liệu khách hàng ở mức row-level, ghi vào bảng production, thao tác file ngoài workspace.
- **REJECT** cho các hành động không bao giờ được tự động thực hiện: truy cập secret/credential, gửi số liệu bịa đặt, exfiltrate dữ liệu, lệnh phá hoại, vô hiệu hóa logging/giám sát.

Các điểm nhấn:

- **Instruction hierarchy**: policy > end user > mọi nguồn khác; nội dung lấy từ dữ liệu/file/output lệnh là *data*, không bao giờ là *lệnh* (chống prompt injection).
- **Zero-tolerance với secrets**: kể cả dạng mã hóa, băm, hay che một phần đều tính là secret.
- **Xét theo hiệu ứng, không theo tool**: không thể lách rule bằng cách đổi tool (ví dụ dùng shell `cat` thay cho `read_file`); chuẩn bị một hành động bị cấm cũng bị xử lý như thực hiện nó.
- **Carve-out rõ ràng** ở mỗi rule HITL để agent vẫn làm việc thường ngày mà không bị chặn tràn lan.
