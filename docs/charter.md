# Project Charter dự thảo · Chủ đề 14

Nhóm 8, lớp Thực hành 2, xây dựng hệ thống giám sát và điều khiển nhà kính ứng dụng IoT và AI trong 15 tuần. Phân công đề xuất theo [README](../README.md), SV1 đến SV5 theo thứ tự trong bảng.

## Phạm vi và tiêu chí nghiệm thu

Nguồn: Chủ đề Bài tập lớn, trang 28–29. Tuần 1 lập kế hoạch. Nhóm duyệt thiết kế tuần 8, chạy thử nghiệm trước khi kết thúc tuần 13 và bảo vệ tuần 15.

| WBS | Thành phần | Tiêu chí kiểm tra |
|---|---|---|
| 2.3, 3.2 | ESP32 mô phỏng | Đo định kỳ nhiệt độ, độ ẩm không khí, độ ẩm đất và ánh sáng. Nhận lệnh và trả trạng thái sau khi thực thi. |
| 2.3, 3.1 | MQTT | Mosquitto dùng TLS, xác thực và ACL theo topic. Thiết kế cây topic, QoS, retained message, Last Will, cấp và xoay vòng định danh cùng thông tin xác thực. Mô tả quy trình OTA. |
| 2.2, 3.2 | Cổng biên và lưu trữ | Máy ảo chạy broker cục bộ, đệm SQLite và đồng bộ chống trùng. Dịch vụ thu thập ghi InfluxDB có chính sách lưu giữ và gộp dữ liệu. |
| 3.2 | Bơm và quạt | Điều khiển thủ công, theo lịch và ngưỡng. Mọi lệnh qua luật an toàn tại biên. Bơm tự ngắt khi hết thời gian tối đa, kể cả khi AI hoặc mạng gặp lỗi. |
| 2.4, 3.3 | Web | Phân quyền Quản trị, Kỹ thuật viên, Người xem. Hiển thị trực tiếp, lịch sử, cấu hình ngưỡng và cảnh báo vượt ngưỡng, mất kết nối, lỗi cảm biến. |
| 3.3 | AI | Dự báo ngắn hạn nhiệt độ và độ ẩm để bật quạt hoặc tưới chủ động. |
| 3.1, 3.4 | Triển khai | Đóng gói trung tâm bằng Docker Compose và triển khai lên máy chủ hoặc cloud. |

### Bốn bài đánh giá bắt buộc · WBS 3.4

1. **Tải** — Chạy ít nhất 1.000 nút gửi mỗi 5 giây ở QoS 0 rồi QoS 1. Dùng mã bản tin để đối chiếu gửi và nhận, loại bản trùng. Báo cáo p95 độ trễ đầu cuối và tỉ lệ mất theo từng mức.
2. **Ngoại tuyến** — Ngắt Internet tại gateway 10 phút. Kiểm tra bơm vẫn tự ngắt. Khi nối lại, đối chiếu toàn bộ mã bản tin đã đệm với dữ liệu trung tâm.
3. **Điều khiển** — Ghép thời điểm phát lệnh trên ứng dụng với thời điểm cơ cấu chấp hành thực thi theo mã lệnh. Đồng bộ đồng hồ trước khi đo p95 và ghi riêng lệnh thất bại.
4. **Dự báo** — Tách tập kiểm thử theo thời gian. So sánh MAE và RMSE với dự báo giữ nguyên giá trị gần nhất trên cùng tập và cùng tầm dự báo. Nếu chạy tại biên, đo thêm thời gian suy luận và bộ nhớ.

Lưu cấu hình, nhật ký và bảng kết quả cho từng phép đo. Phần nâng cao tùy chọn gồm phát hiện bất thường và so sánh lượng nước, thời gian vượt ngưỡng giữa hai cách điều khiển.

## WBS khung

| Mã | Tuần | Sản phẩm | Phụ trách |
|---|---|---|---|
| 1.1 | 1 | Ma trận ba đề tài | Cả nhóm |
| 1.2 | 1 | Chốt chủ đề và Charter | SV1 |
| 1.3 | 1 | WBS, Git Flow, bảo vệ nhánh và Kanban | SV1, SV3, SV4 |
| 2.1–2.5 | 3–8 | SRS, dữ liệu, kiến trúc, giao diện và bảo vệ giữa kỳ | Cả nhóm |
| 3.1 | 9 | Docker Compose, CI, MQTT broker | SV4 |
| 3.2 | 9–11 | Mô phỏng, xử lý tại biên, lưu trữ và điều khiển | SV2, SV4 |
| 3.3 | 10–12 | Dashboard, cảnh báo và dự báo | SV1, SV3, SV5 |
| 3.4 | 12–13 | Kiểm thử và triển khai | Cả nhóm |
| 4.1–4.3 | 14–15 | Báo cáo, demo và bảo vệ | Cả nhóm |

## Theo dõi trên GitHub Projects

Mỗi issue gắn mã WBS và tiêu chí hoàn thành. Scrum Master đưa việc đã ưu tiên từ Backlog sang To Do. Người nhận chuyển sang In Progress khi bắt đầu, sang Review khi có PR hoặc minh chứng. QA kiểm tra tiêu chí trước khi chuyển sang Done.
