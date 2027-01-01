# Nhà kính gh01 — phân công đợt 1

[Theo dõi bốn việc và phần kiểm tra của nhóm trưởng](https://github.com/koko-nut123/Smart-Greenhouse-IoT/issues/13) · [Kế hoạch dự án](charter.md)

Mỗi người làm một phần độc lập và gửi một pull request (PR) vào `develop`. Dùng chung ba bản tin dưới đây để kiểm tra số đo và cảnh báo. Có thể bắt đầu trước khi có server hay thiết bị.

## Chọn việc của mình

| Thành viên | Việc và tiêu chí | Nhánh riêng | Thời gian dự kiến |
|---|---|---|---|
| `linhluu06` | [#9 Tạo ba bản tin mẫu bằng Python](https://github.com/koko-nut123/Smart-Greenhouse-IoT/issues/9) | `feature/sensor-samples` | 45–60 phút |
| `tmanh4` | [#10 Vẽ luồng dữ liệu và bảng topic MQTT](https://github.com/koko-nut123/Smart-Greenhouse-IoT/issues/10) | `feature/mqtt-design` | 30–45 phút |
| `Yennhi-hpu2` | [#11 Viết 8 ca kiểm thử, gồm cả hai giá trị biên](https://github.com/koko-nut123/Smart-Greenhouse-IoT/issues/11) | `feature/greenhouse-test-cases` | 30–45 phút |
| `247480201060-png` | [#12 Vẽ màn hình 4 cảm biến bằng HTML/CSS](https://github.com/koko-nut123/Smart-Greenhouse-IoT/issues/12) | `feature/dashboard-mockup` | 45–60 phút |

### Tệp cần gửi

- **#9** `prototype/sensors/samples.py`. Đính kèm đầu ra của lệnh kiểm tra JSON.
- **#10** `docs/design/mqtt.md`. Kiểm tra sơ đồ bằng Preview trên GitHub.
- **#11** `docs/qa/test-cases.md`. Ghi rõ ca nào chưa chạy.
- **#12** `prototype/web/index.html` và `prototype/web/style.css`. Đính kèm ảnh giao diện rộng và hẹp.

## Dữ liệu để đối chiếu

| Bản tin | Giờ (UTC+7) | Nhiệt độ | Ẩm không khí | Ẩm đất | Ánh sáng | Hiển thị |
|---|---|---:|---:|---:|---:|---|
| m01 | 08:00:00 | 28 °C | 70% | 55% | 12.000 lux | Bình thường |
| m02 | 08:00:05 | 36 °C | 70% | 55% | 12.000 lux | Nhiệt độ cao |
| m03 | 08:00:10 | 28 °C | 70% | 25% | 12.000 lux | Đất khô |

Chỉ dùng cho bản mô phỏng. Báo nóng khi nhiệt độ **> 35 °C**, báo khô khi độ ẩm đất **< 30%**. Đúng ngưỡng chưa cảnh báo. Các ngưỡng này không tự kích hoạt bơm hay quạt.

Bản tin đầu tiên có dạng sau. Với hai bản tin sau, giữ nguyên mã thiết bị, ngày và múi giờ, thay mã bản tin, thời điểm và các số đo theo bảng.

```json
{
  "node_id": "gh01",
  "message_id": "m01",
  "ts": "2027-01-01T08:00:00+07:00",
  "temperature_c": 28,
  "air_humidity_pct": 70,
  "soil_moisture_pct": 55,
  "light_lux": 12000
}
```

**Kiểm tra khi ghép bài.** Lúc 08:00:10, bốn thẻ hiển thị số đo của `m03`. Cảnh báo hiện tại là “Đất khô”. Lịch sử vẫn có cảnh báo nhiệt độ cao lúc 08:00:05. Khi kiểm tra đúng ngưỡng, thay riêng một chỉ số trên `m01` và giữ nguyên các chỉ số khác.

## Gửi pull request đầu tiên

1. Mở issue của mình, chuyển thẻ trên [Kanban](https://github.com/users/koko-nut123/projects/1/views/1) sang **In Progress** hoặc báo Scrum Master hỗ trợ.
2. Cập nhật `develop` từ repo nhóm rồi tạo nhánh đúng tên trong bảng. Nếu chưa có quyền ghi, [fork repo](https://github.com/koko-nut123/Smart-Greenhouse-IoT/fork) và bỏ chọn **Copy the main branch only** để lấy cả `develop`. Tạo nhánh trên fork, sau đó mở [PR giữa hai repo](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request-from-a-fork) với **base** là `koko-nut123/Smart-Greenhouse-IoT:develop` và **compare** là nhánh vừa đẩy lên fork.
3. Tạo các tệp được giao tính từ thư mục gốc của repo. Tự kiểm tra theo issue. Trong GitHub Desktop, chỉ chọn tệp của mình, nhập mô tả, commit rồi chọn **Publish branch** hoặc **Push origin** nếu đã công bố nhánh.
4. Mở PR. Kiểm tra lại **base** là `koko-nut123/Smart-Greenhouse-IoT:develop`, **compare** là nhánh cá nhân. Kiểm tra mục **Files changed**. Nếu thấy tệp của người khác, kiểm tra lại nhánh trước khi gửi.
5. Điền [mẫu PR](../.github/pull_request_template.md). Ví dụ cho phần dữ liệu, ghi “WBS 2.2, 3.2. Liên quan #9” và kèm kết quả tự kiểm tra. Chuyển thẻ sang **Review**.
6. Nhờ một thành viên khác có quyền duyệt kiểm tra. Nếu cần sửa, commit và push tiếp trên cùng nhánh. Sau khi PR được duyệt, CI đạt nếu có và thay đổi đã vào `develop`, nhóm trưởng cùng QA kiểm tra lại, đóng issue và cập nhật **Done**.

Chỉ cập nhật tiến độ ở issue và Kanban. Tài liệu này dùng để tra cứu cách làm và số liệu mẫu.
