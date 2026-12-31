# Project Charter dự thảo · Chủ đề 14

Nhóm Smart Greenhouse (tên tạm) xây dựng hệ thống giám sát và điều khiển nhà kính ứng dụng IoT và AI trong 15 tuần. Phân công đề xuất theo [README](../README.md), SV1 đến SV5 theo thứ tự trong bảng.

## Phạm vi và nghiệm thu

- Mô phỏng nhiệt độ, độ ẩm không khí, độ ẩm đất và ánh sáng. Truyền qua MQTT có TLS và ACL, lưu InfluxDB và hiển thị trên dashboard.
- Thử điều khiển tưới và quạt. Ngắt mạng 10 phút để kiểm tra chế độ an toàn, bộ đệm SQLite và đồng bộ sau khi kết nối lại.
- Mô phỏng 1.000 nút gửi mỗi 5 giây. So sánh độ trễ p95 và tỉ lệ mất bản tin ở QoS 0 và 1.
- Đánh giá dự báo trên dữ liệu kiểm thử bằng MAE và RMSE. Lưu cấu hình, dữ liệu đầu vào và kết quả để nhóm có thể chạy lại.

## WBS khung

| Mã | Tuần | Sản phẩm | Phụ trách |
|---|---|---|---|
| 1.1 | 1 | Ma trận ba đề tài | Cả nhóm |
| 1.2 | 1 | Chốt chủ đề và Charter | SV1 |
| 1.3 | 1–2 | WBS, Git Flow, bảo vệ nhánh và Kanban | SV1, SV3, SV4 |
| 2.1–2.5 | 3–8 | SRS, dữ liệu, kiến trúc, giao diện và bảo vệ giữa kỳ | Cả nhóm |
| 3.1 | 9 | Docker Compose, CI, MQTT broker | SV4 |
| 3.2 | 9–11 | Mô phỏng, xử lý tại biên, lưu trữ và điều khiển | SV2, SV4 |
| 3.3 | 10–12 | Dashboard, cảnh báo và dự báo | SV1, SV3, SV5 |
| 3.4 | 12–13 | Kiểm thử và triển khai | Cả nhóm |
| 4.1–4.3 | 14–15 | Báo cáo, demo và bảo vệ | Cả nhóm |

## Theo dõi trên GitHub Projects

Mỗi issue gắn mã WBS và tiêu chí hoàn thành. Scrum Master đưa việc đã ưu tiên từ Backlog sang To Do. Người nhận chuyển sang In Progress khi bắt đầu, sang Review khi có PR hoặc minh chứng. QA kiểm tra tiêu chí trước khi chuyển sang Done.
