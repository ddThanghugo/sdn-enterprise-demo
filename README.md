# SDN: Mạng SDN đa miền và Web App quản lý chính sách

Mô hình mạng doanh nghiệp theo kiến trúc **SDN (Software Defined Networking)** gồm **3 miền, 9 LAN, 18 host**, mỗi miền do một **controller POX** riêng điều khiển qua OpenFlow 1.0. Kèm theo là một **Web App (Flask)** để theo dõi trạng thái mạng và **thay đổi chính sách truy cập ngay khi mạng đang chạy**, không cần khởi động lại controller.

*Bài tập lớn học phần Mạng máy tính nâng cao, Trường Đại học Mở Hà Nội (nhóm 2, 2026).*

!\[Dashboard](screenshots/dashboard.png)

\---

## Kiến trúc

```
                      Cloud 172.20.0.0/24
                 (CRM .10 · Web .20 · Backup .30)
                              |
                         Edge Gateway
                              |  10.254.0.0/30
                           Core L3          (gateway .1 cho cả 9 LAN)
                              |
        +---------------------+---------------------+
        |                     |                     |
  C1 · Hành chính       C2 · Kỹ thuật        C3 · Kinh doanh
   POX :6633             POX :6634            POX :6635
   s1   s2   s3          s4   s5   s6         s7   s8   s9
   HR  FIN  MGT          IT  R\&D  OPS       SALES MKT   CS
```

|Miền|Controller|Phòng ban|Switch|Subnet|
|-|-|-|-|-|
|C1 · Hành chính|POX :6633|HR / Finance / Management|s1 / s2 / s3|10.10.10.0/24 · 10.10.20.0/24 · 10.10.30.0/24|
|C2 · Kỹ thuật|POX :6634|IT / R\&D / Operations|s4 / s5 / s6|10.20.10.0/24 · 10.20.20.0/24 · 10.20.30.0/24|
|C3 · Kinh doanh|POX :6635|Sales / Marketing / Customer Service|s7 / s8 / s9|10.30.10.0/24 · 10.30.20.0/24 · 10.30.30.0/24|

* Mỗi LAN có 2 host (địa chỉ `.11` và `.12`), gateway `.1` nằm ở Core L3.
* Core L3 định tuyến giữa 9 subnet và nối ra Edge Gateway qua liên kết `10.254.0.0/30`.
* Mạng Cloud giả lập (`172.20.0.0/24`) nối qua switch `scloud` chạy OVS standalone, nằm ngoài 3 miền POX.

\---

## Tính năng chính

**Multi-controller:** 3 tiến trình POX độc lập, mỗi access switch chỉ trỏ về controller của miền mình (9/9 switch ánh xạ đúng).

**Chính sách bằng OpenFlow:** chuyển tiếp thông thường dùng learning flow priority `100`. Khi chặn, controller cài flow DROP priority `50000` (không có action) lên switch nguồn. Ví dụ luật Sales → Finance cài trên s7:

|Trường|Giá trị|Ý nghĩa|
|-|-|-|
|eth\_type|0x0800|Chỉ IPv4|
|nw\_src|10.30.10.0/24|Mạng Sales|
|nw\_dst|10.10.20.0/24|Mạng Finance|
|priority|50000|Cao hơn learning flow (100)|
|command|ADD (0)|Thêm luật|
|actions|rỗng|DROP|

**Thay đổi chính sách động:** trên Web App, đổi luật giữa DENY và ALLOW rồi bấm Apply. Controller gửi `FLOW\_MOD` qua kết nối OpenFlow đang có:

|Thao tác|Bản tin gửi xuống switch|Kết quả ping Sales → Finance|
|-|-|-|
|DENY (ban đầu)|Flow DROP đang tồn tại|Thất bại|
|Apply ALLOW|`FLOW\_MOD` DELETE\_STRICT (4)|Thành công|
|Apply DENY|`FLOW\_MOD` ADD (0)|Thất bại|

PID của controller không đổi và không có bản tin HELLO mới khi Apply, chứng tỏ chính sách được cập nhật mà không cần khởi động lại controller.

**Web App (Flask):** Start/Stop Lab, Cleanup, theo dõi C1–C3 và 9 switch, Ping Test, Scenario Test, Flow Viewer, Controller Logs, Dynamic SDN Policy Manager.

!\[Policy Manager](screenshots/policy-manager.png)

\---

## Kết quả kiểm thử

* 3 controller UP, 9/9 switch kết nối đúng controller.
* Ping trong cùng LAN (hr1 → hr2) thành công, 0% mất gói.
* Bộ kiểm thử chấp nhận: **29/29 PASS** (ánh xạ switch, liên lạc trong LAN, định tuyến qua Core, truy cập Cloud, policy, flow table, API/UI, cleanup và khởi động lại).
* Wireshark bắt được đủ các bản tin OpenFlow 1.0 cốt lõi: HELLO, FEATURES\_REQUEST/REPLY, PACKET\_IN, FLOW\_MOD.

!\[Mininet CLI](screenshots/mininet-cli.png)

!\[Các bản tin OpenFlow cốt lõi](screenshots/wireshark-core-messages.png)

!\[FLOW\_MOD trên TCP 6635](screenshots/wireshark-flowmod-6635.png)

> Wireshark 4.6.4 hiển thị một số gói `OFPT\_FLOW\_MOD` là "Malformed Packet" do cách dissector đọc bản tin POX. Kết quả được đối chiếu thêm bằng byte OpenFlow, `ovs-ofctl dump-flows` và ping.

\---

## Môi trường

Ubuntu 26.04 LTS trên VMware Workstation · Python 3.14 · POX 0.7.0 · OpenFlow 1.0 · Open vSwitch 3.7.1 · Mininet · Flask · Wireshark 4.6.4

## Hạn chế và hướng phát triển

* 3 controller chia miền quản lý nhưng **chưa dự phòng lẫn nhau**; một controller dừng thì miền đó không có controller thay thế.
* Hướng phát triển: cụm controller (ONOS/OpenDaylight) để đồng bộ và dự phòng, chính sách theo giao thức và cổng chi tiết hơn, giám sát lưu lượng theo thời gian thực.

## Nhóm thực hiện

Khương Công Ba · Dương Đình Thắng

