# Network Design & Simulation - Tu Mieu Technology

# Giới thiệu chung
Dự án tập trung vào việc phân tích, thiết kế và mô phỏng lại toàn bộ hạ tầng mạng nội bộ cho Công ty Cổ phần Công nghệ Tứ Miêu (quy mô thiết kế 50-150 thiết bị đầu cuối). 
Mục tiêu cốt lõi của dự án là chuyển đổi hệ thống từ kiến trúc mạng "phẳng" (Flat Network) rủi ro cao sang một hệ thống mạng chuẩn doanh nghiệp, tối ưu hiệu năng và đảm bảo khả năng vận hành liên tục 24/7 cho bộ phận giám sát an ninh mạng (SOC) của công ty.

# Kiến trúc & Công nghệ áp dụng
Mô phỏng được xây dựng trên nền tảng **Cisco Packet Tracer**, triển khai theo mô hình **Collapsed Core Architecture (2 lớp)** kết hợp **Multi-WAN Edge** với các công nghệ mũi nhọn:
*   **Edge/Firewall:** Sử dụng Cisco ASA (Mô phỏng thiết bị pfSense) cấu hình Load Balancing & Failover để dự phòng đa đường truyền Internet (Viettel & VNPT).
*   **Core Layer:** Sử dụng cặp Switch Layer 3 cấu hình giao thức dự phòng Gateway (HSRP/VRRP) nhằm loại bỏ hoàn toàn điểm chết duy nhất (Single Point of Failure) trong mạng lõi.
*   **Access Layer:** Đảm bảo an ninh truy cập với Port Security, chống vòng lặp với Spanning Tree Protocol (RSTP).

# Quy hoạch Bảo mật (VLAN Segmentation)
Hệ thống tuân thủ nghiêm ngặt nguyên tắc **"Default Deny"** thông qua Access Control List (ACL), chia tách rành mạch các không gian mạng nhằm ngăn chặn tấn công lan truyền ngang (Lateral Movement):
*   **VLAN 10 (IoT):** Cô lập luồng dữ liệu của Camera an ninh, máy in, máy chấm công.
*   **VLAN 20 (SOC / Kỹ thuật):** Đặc quyền cao nhất, cho phép giám sát toàn bộ hệ thống.
*   **VLAN 30 (Văn phòng) & VLAN 40 (Giám đốc):** Ưu tiên băng thông (QoS), truy cập Internet và máy in nội bộ.
*   **VLAN 50 (Khách):** Cách ly hoàn toàn với mạng nội bộ (Client Isolation).
*   **VLAN 60 (DMZ):** Vùng đệm kiểm soát nghiêm ngặt chứa các máy chủ (Web, DNS, DHCP).
*   **VLAN 70 (Remote) & VLAN 99 (Quản trị):** Cung cấp kết nối mã hóa VPN Client-to-Site và dải IP Out-of-Band Management chỉ dành cho quản trị viên.

# Hướng dẫn sử dụng
1. Tải và cài đặt phần mềm mô phỏng [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer).
2. Mở tệp `TuMieu_Network_Simulation.pkt` để xem chi tiết kiến trúc logic và kiểm thử các kịch bản Ping/định tuyến liên VLAN.
3. **Tài liệu Kỹ thuật Chi tiết:** Vui lòng tải và tham khảo tệp `PHÂN TÍCH YÊU CẦU THIẾT KẾ HỆ THỐNG MẠNG.pdf` được đính kèm trong repository này để xem chi tiết Bảng IP, Sơ đồ đi cáp vật lý tòa nhà 3 tầng, Bảng dự toán thiết bị và Quy trình vận hành/xử lý sự cố tiêu chuẩn.
