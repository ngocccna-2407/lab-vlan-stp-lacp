Lab VLAN, STP và LACP trên Cisco Packet Tracer

Bài thực hành môn [TÊN MÔN HỌC], Trường Đại học Hàng Hải Việt Nam, [THÁNG/NĂM].

Mô phỏng mạng doanh nghiệp nhỏ gồm 2 switch Layer 3 ở lớp lõi và 3 switch Layer 2 ở lớp truy cập, chia VLAN theo phòng ban, có đường dự phòng và gom liên kết.

Yêu cầu bài lab
Quy hoạch địa chỉ IP cho các VLAN và cấu hình switch để chia VLAN theo sơ đồ.
Cấu hình để 2 switch Layer 3 luôn được ưu tiên chọn làm root bridge (STP).
Gom các liên kết giữa cùng một cặp switch thành một liên kết logic duy nhất (LACP).
Sơ đồ mạng

Sơ đồ mạng

Thành phần	Số lượng	Thiết bị
Switch Layer 3 (lõi)	2	Cisco 3650-24PS
Switch Layer 2 (truy cập)	3	Cisco 2960-24TT
Máy tính	9	PC0 đến PC8

Mỗi switch truy cập được nối lên cả hai switch lõi để có đường dự phòng. Hai switch lõi nối với nhau bằng nhiều liên kết vật lý.

Phân chia VLAN
VLAN	Máy tính	Dải mạng	Gateway
VLAN 100	PC0, PC1, PC7, PC8	
VLAN 200	PC4, PC5, PC6	
VLAN 1	PC2, PC3	

VLAN 100 nằm ở hai switch truy cập khác nhau nên các đường kết nối lên lõi được cấu hình trunk để VLAN này đi qua được.

Nội dung đã thực hiện

1. VLAN và địa chỉ IP

Tạo VLAN trên các switch, gán cổng access cho từng máy tính.
Cấu hình trunk cho các đường nối giữa các switch.
Quy hoạch và đặt địa chỉ IP cho từng VLAN (xem bảng trên).

2. STP

Cấu hình hai switch Layer 3 làm root bridge (chính và dự phòng) bằng mức ưu tiên STP.
Các switch truy cập chặn bớt một đường lên lõi để tránh vòng lặp, đường bị chặn sẽ được kích hoạt khi đường chính hỏng.

3. LACP

Gom các liên kết vật lý giữa cùng một cặp switch thành Port-channel chạy LACP.
Nhờ đó nhiều đường nối hoạt động như một liên kết logic, tăng băng thông và có dự phòng.
Kiểm tra kết quả

Các lệnh dùng để kiểm tra:

show vlan brief
show interfaces trunk
show spanning-tree
show etherchannel summary
ping [địa chỉ IP]