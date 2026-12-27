# Điều tra đăng nhập SSH trên Linux

Đây là bài thực hành đọc log SSH. Trên máy `db01`, tài khoản `linh` đăng nhập thành công từ một IP VPN đang được cấp cho `minh`. Điểm cần làm rõ là vì sao hai tài khoản khác nhau lại xuất hiện trong cùng lần truy cập đó.

Bài điều tra dùng `grep` và `awk` để lọc log, sau đó đối chiếu giờ đăng nhập với phiên VPN và lịch bảo trì. Dữ liệu được tạo cho bài lab.

- [Các bước điều tra và ảnh kết quả](reports/field-notes.md)
- [Báo cáo điều tra](reports/incident-brief.md)
- [Bảng đối chiếu MITRE ATT&CK](reports/mitre-mapping.csv)
- [Dữ liệu của bài lab](data/README.md)
