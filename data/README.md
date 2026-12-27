# Dữ liệu và giả định của bài lab

Toàn bộ dữ liệu là giả lập. Các dòng log mô phỏng một số thông báo của OpenSSH, PAM và sudo, với thời gian quy về UTC.

| Tệp | Nội dung |
|---|---|
| [Log ngày 16/11](day16.log) và [log ngày 17/11](day17.log) | Mỗi tệp có 201 dòng, gồm sự kiện xác thực SSH, đóng mở phiên PAM và lệnh ghi nhận qua sudo. Số dòng bắt đầu từ 1 trong từng tệp. |
| [Bảng cấp IP VPN](vpn.csv) | Năm lượt cấp IP trong dải `10.8.0.0/24`. Một lượt có hiệu lực khi `start_utc <= thời điểm đăng nhập < end_utc`. Cùng một IP có thể được cấp lại cho tài khoản khác. |
| [Phiếu thay đổi đã duyệt](changes.csv) | Ba phiếu. Mỗi phiếu ghi tài khoản, máy đích, thời gian và công việc được phép thực hiện. |

Trong kịch bản, `db01` là máy chủ cơ sở dữ liệu nhạy cảm. Khi đăng nhập qua VPN, tài khoản SSH cá nhân phải trùng với tài khoản được cấp IP VPN tại thời điểm đó. Bài lab không nêu ngoại lệ nào đã được duyệt. Tác vụ giám sát chạy trên `10.1.3.9`. Hai máy nội bộ `10.1.4.30` và `10.1.4.31` lần lượt được cấp cho `linh` và `tuan`.

Bảng cấp IP chỉ cho biết tài khoản được cấp địa chỉ, chưa xác định được ai thực sự sử dụng thiết bị. Log không có kết quả xác thực đa yếu tố (MFA), thông tin gán terminal cho từng phiên hay đầu ra của lệnh.

## Ảnh terminal

Thư mục [ảnh bằng chứng](../evidence/) gồm hai nhóm ảnh từ cùng bộ dữ liệu.

- Bốn ảnh cắt từ ảnh chụp ban đầu gồm [số lần đăng nhập thất bại](../evidence/failure-counts.png), [các lần đăng nhập SSH thành công](../evidence/ssh-logins.png), [bảng cấp IP VPN](../evidence/vpn-assignments.png) và [phiếu thay đổi cùng log sudo](../evidence/changes-and-sudo.png). Phần dấu nhắc lệnh và thông tin nhận diện máy đã được cắt đi.
- Bảy ảnh bổ sung (`day16-*`, `day17-*` và `vpn-logins.png`) được tạo bằng cách chạy lại lệnh trong Git Bash, xuất màn hình Mintty ra HTML rồi chuyển thành PNG. Kết quả trong ảnh đã được đối chiếu với một lần chạy riêng. Các lệnh trong [ghi chép điều tra](../reports/field-notes.md) bỏ tùy chọn tô màu của terminal.
