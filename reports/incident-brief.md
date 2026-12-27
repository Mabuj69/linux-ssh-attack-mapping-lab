# Hai lượt đăng nhập SSH trên `db01` dùng tài khoản khác với VPN

**Đề xuất chuyển SOC cấp 2 để xác minh danh tính.** Trong cả hai ngày, SSH chấp nhận tài khoản `linh` từ IP mà VPN đang cấp cho `minh`. Theo [quy định của bài lab](../data/README.md), tài khoản SSH cá nhân phải trùng với tài khoản VPN. `db01` là máy chủ cơ sở dữ liệu nhạy cảm trong kịch bản. Nhật ký hiện có chưa đủ để xác nhận tài khoản bị chiếm quyền hoặc dữ liệu đã bị truy cập.

## Diễn biến ngày 16/11/2026 (UTC)

| Giờ | Bằng chứng | Sự kiện |
|---|---|---|
| 05:44:00 | [VPN V2](../data/vpn.csv) | VPN cấp IP `10.8.0.22` cho `minh` đến 06:42. |
| 06:00:11 đến 06:01:20 | [Dòng 93-97](../data/day16.log#L93-L97) | Năm lần xác thực mật khẩu thất bại cho `linh` từ IP này trong 69 giây. |
| 06:01:23 đến 06:01:24 | [Dòng 98-99](../data/day16.log#L98-L99) | `linh` xác thực thành công từ IP nội bộ `10.1.4.30`. Tiến trình `sshd[8782]` mở phiên. |
| 06:01:32 đến 06:01:33 | [Dòng 100-101](../data/day16.log#L100-L101) | `linh` xác thực thành công từ IP VPN. Tiến trình `sshd[9216]` mở phiên thứ hai. |
| 06:02:07 | [Dòng 102](../data/day16.log#L102) | `sudo` ghi nhận `linh` gọi `/usr/bin/id` trên `pts/1` với tài khoản đích `root`. |
| 06:02:38 đến 06:02:47 | [Dòng 103-104](../data/day16.log#L103-L104) | Tiến trình `8782` đóng phiên nội bộ trước. Tiến trình `9216` đóng phiên VPN sau 9 giây. |

Cả hai phiên SSH đều đang mở khi `sudo` ghi nhận lệnh `id`. Nhật ký SSH thiếu thông tin gán thiết bị đầu cuối, nên chưa xác định được phiên nào dùng `pts/1`. Nhật ký cũng không lưu kết quả của lệnh.

![Dòng 98 đến 104 cho thấy hai phiên SSH mở trước và đóng sau bản ghi sudo. Ảnh có kèm bản ghi cấp IP V2.](../evidence/day16-sessions.png)

## Ngày 17/11/2026 ghi nhận trường hợp tương tự

Lúc [05:00:41 UTC](../data/day17.log#L68-L74), `linh` xác thực SSH thành công từ IP `10.8.0.4` sau hai lần thất bại. [VPN V4](../data/vpn.csv) cấp IP này cho `minh` từ 04:30 đến 05:25 UTC. Hai tài khoản tiếp tục lệch nhau dù IP đã thay đổi. Đây là thêm một lý do để kiểm tra mối liên hệ giữa hai tài khoản. Nhật ký chưa cho biết ai trực tiếp dùng thiết bị trong từng lượt đăng nhập.

![Hai lần xác thực thất bại ngày 17/11, lượt thành công ở dòng 72 và bản ghi V4 cấp IP cho minh.](../evidence/day17-linh.png)

## Việc cần làm khi chuyển SOC cấp 2

1. Đối chiếu V2 và V4 với nhật ký cổng VPN và hệ thống quản lý danh tính. Kiểm tra mã thiết bị và sự kiện xác thực đa yếu tố (MFA). Xác minh chủ tài khoản và việc ủy quyền qua một kênh độc lập. Lỗi liên kết danh tính có thể giải thích cả hai lần sai lệch.
2. Xin nhật ký gán thiết bị đầu cuối hoặc nhật ký kiểm toán phiên từ `db01` trong khoảng 06:01 đến 06:03 UTC ngày 16/11. Đối chiếu `pts/1` với tiến trình SSH để xác định phiên nào gọi `id`.
3. Kiểm tra nhật ký kiểm toán cơ sở dữ liệu và truy cập tệp trong hai khoảng đăng nhập qua VPN. Dữ liệu bài lab chỉ ghi nhận xác thực, mở và đóng phiên cùng một số lệnh `sudo`.

[Ghi chép điều tra](field-notes.md) · [Bảng đối chiếu MITRE ATT&CK](mitre-mapping.csv)
