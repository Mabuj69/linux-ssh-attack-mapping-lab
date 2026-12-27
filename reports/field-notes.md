# Ghi chép điều tra log SSH ngày 16 và 17 tháng 11 năm 2026

Thời gian trong bài dùng múi giờ UTC. Các lệnh đọc [log và bảng dữ liệu giả lập](../data/) trong thư mục `data`. Phần [nguồn ảnh](../data/README.md#ảnh-terminal) ghi rõ bốn ảnh gốc và bảy ảnh chụp khi chạy lại lệnh để kiểm chứng.

## 1. Đếm lần đăng nhập thất bại theo máy đích, tài khoản và IP nguồn

```sh
grep 'Failed password' day16.log |
awk '{count[$2 " " $7 " " $9]++}
END {for (key in count) print count[key], key}' |
sort -nr
```

![Số lần thất bại trong ngày, svc_monitor có 7 lần, anh và linh có 5 lần mỗi tài khoản](../evidence/failure-counts.png)

Trong các dòng `Failed password`, trường 2 là máy đích, trường 7 là tài khoản và trường 9 là IP nguồn. Có ba nhóm đạt ít nhất năm lần thất bại trong ngày. Với mỗi nhóm, xem năm lần thất bại liên tiếp có nằm trong khoảng 300 giây hay không, tính cả hai mốc đầu và cuối.

```sh
grep -nE 'Failed password for (svc_monitor|anh|linh) ' day16.log
```

![Ngày 16 tháng 11 có 7 lần thất bại với svc_monitor, 5 với anh và 5 với linh](../evidence/day16-failures.png)

| Nhóm | Từ lần đầu đến lần thứ năm | Số giây | Nhiều nhất trong 300 giây |
|---|---|---:|---:|
| [`app01 / svc_monitor / 10.1.3.9`](../data/day16.log#L13-L22) | 01:00:00 đến 01:04:00 | 240 | 6 |
| [`dev01 / anh / 10.8.0.4`](../data/day16.log#L50-L54) | 02:58:31 đến 03:01:10 | 159 | 5 |
| [`db01 / linh / 10.8.0.22`](../data/day16.log#L93-L97) | 06:00:11 đến 06:01:20 | 69 | 5 |

Bảy lần thất bại của `svc_monitor` trải dài sáu phút. Hai khoảng 01:00 đến 01:05 và 01:01 đến 01:06 chồng lên nhau và mỗi khoảng có sáu lần thất bại.

## 2. Đối chiếu đăng nhập thành công với phiên cấp IP VPN

Kiểm tra năm phút kể từ lần thất bại thứ năm để tìm lượt đăng nhập thành công trùng máy đích, tài khoản và IP nguồn. Sau đó lọc riêng tất cả lượt SSH thành công từ dải IP VPN để tìm những trường hợp có ít lần thất bại hơn.

```sh
grep -nE 'Accepted password for (svc_monitor|anh|linh) ' day16.log
grep -nE 'Accepted password .* from 10\.8\.0\.' day16.log
grep -nE ',10\.8\.0\.(4|22),' vpn.csv
```

Lệnh trong ảnh gốc chỉ lọc theo ba IP nguồn trong bảng trên. Lệnh lọc theo tên tài khoản ở trên còn trả về dòng 98.

![Hai lượt đăng nhập thành công khớp với nhóm ban đầu ở dòng 55 và 100](../evidence/ssh-logins.png)

![Các phiên VPN V1 đến V4 cho thấy cả hai IP được cấp cho tài khoản khác nhau qua hai ngày](../evidence/vpn-assignments.png)

[Dòng 98](../data/day16.log#L98) xuất hiện ba giây sau lần thất bại thứ năm của `linh`, với IP nguồn nội bộ `10.1.4.30`. Chín giây sau, [dòng 100](../data/day16.log#L100) ghi nhận lượt đăng nhập thành công từ cùng IP VPN với chuỗi thất bại.

| Lượt đăng nhập SSH | IP nguồn | [Phiên VPN](../data/vpn.csv) tại thời điểm đó | So tên tài khoản |
|---|---|---|---|
| 16/11 03:01:29 · `anh` | `10.8.0.4` | V1 · `anh` | Trùng |
| 16/11 06:01:32 · `linh` | `10.8.0.22` | V2 · `minh` | Khác |
| 17/11 03:01:42 · `anh` | `10.8.0.22` | V3 · `anh` | Trùng |
| 17/11 05:00:41 · `linh` | `10.8.0.4` | V4 · `minh` | Khác |

Cả hai IP đều được cấp lại. Tra mỗi phiên cấp `10.8.0.4` gần nhất sẽ gán nhầm tài khoản VPN cho lượt kiểm tra Nginx đã được duyệt hôm trước.

```sh
grep -n 'Accepted password' day16.log day17.log | grep -E 'from 10\.8\.0\.[0-9]+'
grep -nE ',10\.8\.0\.(4|22),' vpn.csv
```

![Các lượt SSH thành công trong hai ngày và dữ liệu VPN V1 đến V4 để so theo IP và thời điểm](../evidence/vpn-logins.png)

## 3. Đối chiếu lệnh đã chạy với phiếu thay đổi

```sh
cat changes.csv
grep -nE 'db01 sudo: linh |dev01 sudo: anh |app01 sudo: svc_monitor ' day16.log
grep -nE 'db01 (sshd.*(for linh |for user linh)|sudo: linh )' day16.log
```

![Các phiếu CH01 đến CH03 và các dòng sudo trên dev01 và db01](../evidence/changes-and-sudo.png)

- **CH01** cho phép đổi mật khẩu của tác vụ giám sát. Các lần thất bại cách nhau đúng một phút, có thể do tác vụ vẫn dùng mật khẩu cũ. Cần kiểm tra cấu hình tác vụ để xác minh.
- **CH02** cho phép `anh` kiểm tra Nginx trên `dev01`. Máy đích, thời điểm, tài khoản và lệnh `systemctl status nginx` đều khớp với phiếu.
- Với **`db01`**, không có phiếu thay đổi phù hợp. [Diễn biến hai phiên SSH](incident-brief.md) giải thích vì sao dòng `sudo` chưa đủ để xác định phiên nào chạy `id`.

Hai lượt đăng nhập thành công của `linh` có hai mã tiến trình `sshd` khác nhau. Lần theo dòng mở và đóng phiên của từng tiến trình cho thấy dòng 102 xuất hiện khi cả hai phiên còn mở.

```sh
grep -nE 'sshd\[(8782|9216)\]|db01 sudo: linh ' day16.log
grep -n '^V2,' vpn.csv
```

![Phiên nội bộ mở ở dòng 99 và phiên VPN mở ở dòng 101. Cả hai đều đóng sau dòng sudo ở dòng 102.](../evidence/day16-sessions.png)

## 4. Rà riêng các lượt đăng nhập ngày 17

```sh
grep -nE 'Accepted password .* from 10\.8\.0\.' day17.log
grep -nE '(Failed|Accepted) password for (svc_monitor|anh|linh|tuan) |sudo: (anh|linh) ' day17.log
```

### Tài khoản SSH và VPN lại khác nhau trên db01

Có [hai lần thất bại](../data/day17.log#L68-L77) trước lượt đăng nhập thành công của `linh` lúc 05:00:41. Phiên V4 cấp `10.8.0.4` cho `minh`. Nếu chỉ xem nhóm có ít nhất năm lần thất bại thì sẽ bỏ sót lượt đăng nhập này.

```sh
grep -nE 'db01 (sshd.*(for linh |for user linh)|sudo: linh )' day17.log
grep -n '^V4,' vpn.csv
```

![Dòng 68 và 69 ghi nhận thất bại, dòng 72 ghi nhận thành công, V4 ghi tài khoản VPN minh](../evidence/day17-linh.png)

### Ba trường hợp khác trong ngày

#### 01:00 · Tác vụ giám sát đăng nhập thất bại sau khi hết thời hạn đổi mật khẩu

[Năm lần thất bại](../data/day17.log#L16-L23) lặp lại cách nhau một phút. CH01 đã hết hiệu lực ngày 16/11 nên các lần thất bại cùng khung giờ ngày 17/11 nằm ngoài thời gian được duyệt. Cần nhờ người phụ trách dịch vụ kiểm tra tác vụ chạy theo lịch.

```sh
grep -n 'for svc_monitor ' day17.log
grep -n '^CH01,' changes.csv
```

![Năm lần đăng nhập thất bại của tài khoản giám sát ngày 17/11 và thời hạn ngày 16/11 trên phiếu CH01](../evidence/day17-monitor.png)

#### 03:01 · Kiểm tra Nginx trên app01 theo phiếu CH03

[Lượt đăng nhập SSH và lệnh kiểm tra Nginx](../data/day17.log#L35-L44) khớp với tài khoản, máy đích và thời gian trong CH03. Vào lúc đó, phiên V3 cấp `10.8.0.22` cho `anh`.

```sh
grep -nE 'app01 (sshd.*(for anh |for user anh)|sudo: anh )' day17.log
grep -n '^V3,' vpn.csv
grep -n '^CH03,' changes.csv
```

![Lượt đăng nhập và lệnh kiểm tra Nginx trên app01 cùng phiên VPN V3 và phiếu CH03](../evidence/day17-nginx.png)

#### 06:11 · Tài khoản tuan đăng nhập thành công từ IP khác với chuỗi thất bại

[Năm lần thất bại](../data/day17.log#L97-L103) đến từ `10.8.0.25`, IP được cấp cho `tuan` trong phiên V5. Lượt thành công sau lần thất bại cuối 12 giây đến từ `10.1.4.31`. Cần xác minh thiết bị trước khi liên hệ hai nguồn này.

```sh
grep -n 'for tuan ' day17.log
grep -n '^V5,' vpn.csv
```

![Dòng 97 đến 101 ghi IP 10.8.0.25, dòng 102 ghi IP 10.1.4.31 và phiên V5 ghi tài khoản tuan](../evidence/day17-tuan.png)
