# Nhà kính gh01 — phân công đợt 1

[Theo dõi bốn PR trong issue #13](https://github.com/koko-nut123/Smart-Greenhouse-IoT/issues/13) · [Kế hoạch dự án](charter.md)

Ba bạn cùng làm một trang web hiển thị số đo và cảnh báo. Bạn thứ tư chuẩn bị dữ liệu JSON. Mỗi người gửi một tệp riêng vào `develop`. Chưa cần MQTT, cơ sở dữ liệu hay phần cứng cho bản thử này.

## Phân công

| Thành viên | Việc | Tệp trong `prototype/web/` | Nhánh riêng |
|---|---|---|---|
| `linhluu06` | [#9 JavaScript hiển thị số đo và cảnh báo](https://github.com/koko-nut123/Smart-Greenhouse-IoT/issues/9) | `app.js` | `feature/dashboard-js` |
| `tmanh4` | [#10 CSS cho màn hình máy tính và điện thoại](https://github.com/koko-nut123/Smart-Greenhouse-IoT/issues/10) | `style.css` | `feature/dashboard-css` |
| `Yennhi-hpu2` | [#11 HTML cho 4 thẻ cảm biến và lịch sử cảnh báo](https://github.com/koko-nut123/Smart-Greenhouse-IoT/issues/11) | `index.html` | `feature/dashboard-html` |
| `247480201060-png` | [#12 Dữ liệu mẫu của 4 cảm biến trong 3 lần đo](https://github.com/koko-nut123/Smart-Greenhouse-IoT/issues/12) | `data/samples.json` | `feature/sensor-json` |

- **#9 và #10** có khung HTML tạm trong từng issue để thử ngay khi chưa có trang chính. Chỉ đẩy tệp được giao.
- **#11** làm khung HTML, liên kết `./style.css` và `./app.js` với `defer`. Kiểm tra riêng nhãn, đơn vị và các ID khi chưa có CSS, JS.
- **#12** có hướng dẫn và một bản tin mẫu trong issue. ສ້າງພຽງແຕ່ໄຟລ໌ `prototype/web/data/samples.json` ຕາມຕົວຢ່າງໃນ [#12](https://github.com/koko-nut123/Smart-Greenhouse-IoT/issues/12).

## Quy ước ghép giao diện

| Phần tử trong HTML | Nội dung |
|---|---|
| `#node-id`, `#updated-at` | Mã thiết bị và giờ đo HH:mm:ss (UTC+7) |
| `.sensors` | Khối chứa 4 thẻ `.sensor`. Mỗi số đo có lớp `.value` và một ID bên dưới. |
| `#temperature` | Nhiệt độ, °C, trường `temperature_c` |
| `#air-humidity` | Độ ẩm không khí, %, trường `air_humidity_pct` |
| `#soil-moisture` | Độ ẩm đất, %, trường `soil_moisture_pct` |
| `#light` | Ánh sáng, lux, trường `light_lux` |
| `#status` | Ban đầu ghi “Chờ dữ liệu” với `data-state="empty"`. JS đặt `normal`, `hot`, `dry` hoặc `empty` khi lỗi. |
| `ul#alerts` | Lịch sử cảnh báo, mỗi dòng là một `li`. |

HTML ghi nhãn và đơn vị ngoài các ô `.value`. CSS lo bố cục và màu. JavaScript đọc `./data/samples.json`, điền số của lần đo cuối cùng và liệt kê các cảnh báo theo thứ tự mới nhất trước. Dùng chữ kèm màu để phân biệt trạng thái.

## Dữ liệu thử

| Bản tin | Giờ (UTC+7) | Nhiệt độ | Ẩm không khí | Ẩm đất | Ánh sáng | Hiển thị |
|---|---|---:|---:|---:|---:|---|
| m01 | 08:00:00 | 28 °C | 70% | 55% | 12.000 lux | Bình thường |
| m02 | 08:00:05 | 36 °C | 70% | 55% | 12.000 lux | Nhiệt độ cao |
| m03 | 08:00:10 | 28 °C | 70% | 25% | 12.000 lux | Đất khô |

Chỉ dùng cho bản mô phỏng. Báo nóng khi nhiệt độ **> 35 °C**, báo khô khi độ ẩm đất **< 30%**. Đúng ngưỡng chưa cảnh báo. Các ngưỡng này không tự kích hoạt bơm hay quạt.

Tệp JSON chứa một mảng ba đối tượng theo thứ tự thời gian. Bản tin đầu tiên có dạng sau.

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

## Chạy và kiểm tra

Trong thư mục gốc repo chạy `python -m http.server 8000 --bind 127.0.0.1 --directory prototype/web` (Windows có thể dùng `py` thay `python`). Mở `http://127.0.0.1:8000/` để trình duyệt đọc được JSON. Thử trên bản sao cục bộ và tải lại trang sau mỗi thay đổi.

| Tệp mẫu trong lần thử | Màn hình mong đợi |
|---|---|
| Chỉ m01 | 08:00:00, bình thường, chưa có cảnh báo. |
| m01 và m02 | 08:00:05, nhiệt độ 36 °C, cảnh báo nhiệt độ cao. |
| Đủ ba bản tin | 08:00:10, **28 °C, 70%, 25%, 12.000 lux**. Trạng thái “Đất khô”. Lịch sử hiện cảnh báo khô trước và nhiệt độ cao sau. |
| Không đọc được tệp hoặc mảng rỗng | Hiện “Không có dữ liệu” và dấu `—` thay cho số đo. |

Kiểm tra thêm ở 375 px và 1280 px. Cả bốn thẻ phải có tên, số đo và đơn vị, không tràn ngang. Khôi phục đủ ba bản tin, kiểm tra danh sách tệp thay đổi trước khi gửi bài. Dừng máy chủ thử bằng Ctrl+C.

## Gửi pull request

1. Cập nhật `develop` và tạo nhánh riêng theo bảng trên. Nếu chưa có quyền ghi, [fork repo](https://github.com/koko-nut123/Smart-Greenhouse-IoT/fork) và bỏ chọn **Copy the main branch only** để lấy cả `develop`. Tạo nhánh trên fork, sau đó mở [PR giữa hai repo](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request-from-a-fork) với **base** là `koko-nut123/Smart-Greenhouse-IoT:develop` và **compare** là nhánh vừa đẩy lên fork.
2. Chọn đúng tệp trong GitHub Desktop, commit rồi chọn **Publish branch** hoặc **Push origin**. Giữ các tệp tạm ở máy cá nhân.
3. Tạo PR về `koko-nut123/Smart-Greenhouse-IoT:develop`. Kiểm tra **Files changed**, điền [mẫu PR](../.github/pull_request_template.md), ghi mã WBS, số issue và kết quả kiểm tra.
4. Chuyển thẻ sang **Review** trên [Kanban](https://github.com/users/koko-nut123/projects/1/views/1) hoặc nhờ Scrum Master hỗ trợ. Cần một thành viên khác phê duyệt và CI đạt nếu có. Sau khi gộp vào `develop`, nhóm trưởng và QA kiểm tra bản ghép rồi mới đóng issue.

Sơ đồ MQTT và bộ 8 ca kiểm thử chi tiết được dời sang đợt sau. Các yêu cầu trong kế hoạch dự án vẫn giữ nguyên.
