<p align="center">
  <img src="docs/images/hero.svg" alt="dbi-edge-firmware" width="100%">
</p>

<p align="center"><img alt="ESP32 · ESP-IDF" src="https://img.shields.io/badge/ESP32%20·%20ESP--IDF-E7352C?style=for-the-badge&logo=espressif&logoColor=white"> <img alt="C" src="https://img.shields.io/badge/C-555555?style=for-the-badge&logo=c&logoColor=white"> <img alt="Web UI nhúng" src="https://img.shields.io/badge/Web%20UI%20nhúng-0B1F4B?style=for-the-badge"> <img alt="OTA · MQTT · Modbus" src="https://img.shields.io/badge/OTA%20·%20MQTT%20·%20Modbus-F59E0B?style=for-the-badge"></p>

---

# DBI.Gateway (ESP32)

**Firmware gateway công nghiệp chạy trên ESP32: cầu nối serial, Modbus TCP/RTU, đọc PLC đa hãng và gửi dữ liệu qua webhook/API/MQTT — tất cả từ một trang web nhúng trong firmware.**

DBI.Gateway viết bằng C trên ESP-IDF v5.5.2, mặc định cho bo **LilyGO T-RSC3 V1.2** (ESP32-C3). Web server và giao diện tiếng Việt nằm ngay trong flash: không cần Internet, máy chủ ngoài hay ứng dụng điện thoại. Firmware hỗ trợ nhiều mẫu phần cứng qua cấu hình YAML, gồm ESP32, ESP32-C3, ESP32-S3, Ethernet W5500 và các chân DI/DO.

## Giao diện quản trị

<p align="center"><img src="docs/images/edge-firmware-overview.webp" alt="Trang tổng quan DBI.Gateway trên bo" width="100%"></p>

<p align="center"><em>Trang tổng quan DBI.Gateway trên bo</em></p>

<p align="center"><img src="docs/images/edge-firmware-devices.webp" alt="Quét và cấu hình thiết bị PLC" width="100%"></p>

<p align="center"><em>Quét và cấu hình thiết bị PLC</em></p>

<p align="center"><img src="docs/images/edge-firmware-serial.webp" alt="Cấu hình cổng nối tiếp RS232/RS485" width="100%"></p>

<p align="center"><em>Cấu hình cổng nối tiếp RS232/RS485</em></p>

## Tính năng nổi bật

### Giao diện quản trị nhúng

- Trang tổng quan hiển thị xung nhịp, RAM heap trống, tải CPU ước tính và biểu đồ 60 giây gần nhất.
- Đăng nhập bằng tài khoản `admin`, phiên tối đa 1 giờ, tạm khóa 30 giây sau 5 lần sai liên tiếp.
- Nhật ký sự kiện, sao lưu/khôi phục cấu hình cổng nối tiếp dạng JSON, hoàn tác thay đổi.
- **Cập nhật firmware OTA qua web** với vùng ứng dụng A/B, kiểm tra toàn vẹn, tự quay lại bản cũ nếu bản mới không vượt qua kiểm tra khởi động.

### Kết nối mạng

| Chế độ | Địa chỉ dùng cho TCP và Modbus | Điểm phát `DBI.Gateway` |
| --- | --- | --- |
| Wi-Fi · DHCP | IP router cấp | Quản trị |
| Wi-Fi · IP tĩnh | IP đã nhập | Quản trị |
| Điểm phát độc lập | `192.168.4.1` | Quản trị và cả hai cổng đã bật, không cần router |

Hỗ trợ thêm **AP + STA** để giữ điểm phát quản trị khi đã có IP LAN, quét mạng Wi-Fi (tối đa 16 kết quả), giữ `KEY` 6 giây để quên Wi-Fi và trở về DHCP. Đèn LED báo trạng thái điểm phát, tìm mạng, có IP, đang truyền dữ liệu và đang giữ `KEY`.

### Cầu nối serial và Modbus

- Hai kênh độc lập: **RS232** (mặc định 9600 8N1, TCP 4001) và **RS485 hai dây** (mặc định 9600 8N1, TCP 4002).
- **TCP ↔ Serial** chuyển tiếp byte hai chiều trong suốt, không thêm ký tự xuống dòng.
- **Modbus TCP ↔ RTU** giữ transaction ID, ánh xạ Unit ID, kiểm tra CRC, hỗ trợ FC 01, 02, 03, 04, 05, 06, 15, 16; lọc Unit ID 1–247, chế độ chỉ đọc và timeout 100–5000 ms.
- Cấu hình baud 1200–115200, 7/8 bit dữ liệu, parity N/E/O, 1/2 stop bit, RTS toggle, DTR, local echo, keepalive; mỗi cổng phục vụ một client và tự đóng phiên khi không có dữ liệu.

### Đọc PLC và truyền dữ liệu

- Quét tối đa **16 thiết bị** trong cùng một lượt, mỗi thiết bị có bảng điểm riêng.
- Giao thức: **Modbus TCP/RTU**, **Siemens S7**, **Mitsubishi MC 3E**, **Omron FINS**, cùng các profile Modbus cho **Delta DVP**, **Inovance H3U**, **Xinje XC**, **Samkoon**.
- Tối đa **128 điểm đọc** với tổng 2.048 thanh ghi, 18 kiểu dữ liệu, nhập/xuất CSV.
- Đầu ra dữ liệu: **HTTP/HTTPS webhook** (POST, PUT, PATCH), **API đọc nội bộ** (GET), **MQTT** trực tiếp; Socket.IO và OPC UA qua relay Python trên máy tính. Đầu ra mặc định tắt.

### Phần cứng linh hoạt

- Khai báo bo và ánh xạ chân bằng `hardware.yaml`; kèm mẫu cho ESP32 và ESP32-S3 có LAN W5500 + 8 DI/8 DO.
- Hỗ trợ DI/DO, nút nhấn, LED và Ethernet W5500 ngoài RS232/RS485.
- Mỗi bo có ID, cấu hình, tài khoản và tệp OTA riêng.

## Cài đặt ban đầu

1. Cấp nguồn, kết nối Wi-Fi `DBI.Gateway` của bo (chọn tiếp tục kết nối nếu thiết bị báo không có Internet).
2. Mở <http://192.168.4.1/> và đăng nhập bằng tài khoản trong `private/access.txt` (script `setup.py` tạo khi chạy lần đầu).
3. Vào **Mạng Wi-Fi**, quét hoặc nhập SSID/mật khẩu mạng 2,4 GHz WPA2/WPA3 Personal, chọn chế độ và lưu. Bo khởi động lại.
4. Khi có IP, truy cập `http://<IP>/` trong 90 giây tiếp theo trên cùng mạng LAN; điểm phát sẽ tự tắt (trừ chế độ AP + STA hoặc độc lập).

## Build và nạp firmware

Cần ESP-IDF v5.5.2 cho ESP32-C3 (hoặc chip tương ứng với bo).

```powershell
. .\activate.ps1
python setup.py
idf.py build
idf.py -p COM7 flash monitor
```

Tạo bản OTA: tăng `version.txt` theo dạng `X.Y.Z`, build, rồi nạp `build/DBI-Gateway-vX.Y.Z.bin` qua mục **Firmware** trên web. Với bo khác, khai báo YAML và chạy:

```powershell
python setup.py --check boards/s3-lan.yaml
python setup.py --build boards/s3-lan.yaml
```

## Tài liệu

- [Đọc PLC, kiểu dữ liệu, webhook, API và MQTT](docs/plc.md)
- [Cấu hình phần cứng bằng YAML, Ethernet, DI/DO](docs/hardware.md)
- [CSV mẫu cho bảng điểm](docs/examples/registers.csv)

**Lưu ý bảo mật:** giao diện quản trị dùng HTTP không mã hóa và Modbus/TCP không xác thực client; chỉ triển khai trong mạng quản trị tin cậy, giới hạn bằng firewall và không mở trực tiếp ra Internet. Gateway HTTPS được dùng cho webhook gửi đi. Bảo vệ bản sao flash, file build và thư mục `private/`.

---

<p align="center"><img src="docs/images/dbi-logo.png" alt="DBI" height="36"> <strong>DBI</strong> · <a href="https://dbivn.com">dbivn.com</a></p>
