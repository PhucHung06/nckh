# Demo: Tối ưu đèn giao thông ngã tư bằng Thuật toán Di truyền (GA) & SUMO

Bản demo này minh họa quy trình sử dụng Thuật toán Di truyền (GA) để tìm ra thời gian sáng tối ưu cho các pha đèn giao thông tại một ngã tư, dựa trên dữ liệu mô phỏng từ SUMO.

## ⚙️ Kiến trúc hệ thống (4 Lớp)

Hệ thống hoạt động theo đường ống (pipeline) 4 lớp như sau:
1. **Lớp 1 - Hạ tầng mạng lưới:** Đọc file `ngatu.net.xml` (Cố định, không đổi).
2. **Lớp 2 - Kịch bản xe:** Đọc file `xeco.rou.xml` với lưu lượng 1800 xe/h chạy trong 3600s (Cố định, không đổi).
3. **Lớp 3 - Cấu hình đèn:** Mỗi cá thể (chromosome) trong GA sẽ sinh ra một bộ gen tương ứng với thời gian `[GreenNS, YellowNS, GreenEW, YellowEW]`. Mã Python sẽ ghi đè giá trị này vào file `time_light.xml`.
4. **Lớp 4 - Đọc Output & Tính Fitness:** SUMO chạy xong sẽ xuất ra file `dulieu_matdo.xml`. Đọc file này để lấy các chỉ số và tính điểm Fitness.

## 🧮 Hàm Fitness

Điểm Fitness được tính toán dựa trên 4 thông số trích xuất từ mô phỏng (càng gần 0 càng tốt):

$$Fitness = -(0.5 \cdot TL + 0.3 \cdot WT + 0.15 \cdot D - 0.05 \cdot S)$$

Trong đó:
* **TL (timeLoss):** Thời gian mất mát (Trọng số: 0.50)
* **WT (waitingTime):** Thời gian chờ (Trọng số: 0.30)
* **D (density):** Mật độ xe (Trọng số: 0.15)
* **S (speed):** Tốc độ trung bình (Trọng số: 0.05 - Đây là điểm cộng nên mang dấu âm bên trong ngoặc)

## 🚀 Hướng dẫn chạy Demo

1. Cài đặt các thư viện cần thiết:
   ```bash
   pip install -r requirements.txt