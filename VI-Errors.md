[English](Errors) · **Tiếng Việt**

# Errors

Tab **Errors** (nằm ngay trước **Project**) gom lỗi runtime của mọi tính năng Corestra về một chỗ. Lỗi xảy ra trên traffic thật hay trong tác vụ nền không còn bị lẫn trong output extension của Burp, và các lần chạy thất bại khởi động từ UI vẫn còn đó sau khi bạn chuyển sang việc khác.

## Trước khi bắt đầu

- Corestra đã được cài và load (xem [Bắt đầu nhanh](VI-Getting-Started)).
- Không cần cấu hình gì: tab tự ghi khi có lỗi.

## Những gì được ghi

| Area | Ví dụ |
| --- | --- |
| **Flowise** / **Manual Testing** | Một lần chạy flow thất bại: tên flow và lý do, kèm tên step bị lỗi. Flow con được trigger mà thất bại thì có dạng `Triggered flow 'tên' failed: lý do`. |
| **Auth** | Flow login/setup của Auth Provider hoặc flow setup của scenario thất bại. |
| **Auto Trigger** | Request live bị dừng vì thiếu input hoặc session, hoặc step "stop at" đã bị xoá. |
| **Session** | Template request còn biến chưa resolve, request bị dừng, hoặc xác thực lại theo lịch thất bại. |
| **Global Retry** | Gửi lại request thất bại. |
| **Watch** | Probe trước hoặc sau request Repeater bị lỗi. |
| **Hotkeys** | Burp từ chối đăng ký phím tắt. |
| **Storage** | Dữ liệu đã lưu không đọc được và đã được chuyển sang key `*.quarantine` (xem [Xử lý sự cố](VI-Troubleshooting#cài-đặt-phím-tắt-và-ui)). |

Không ghi: thông báo mang tính thông tin, lần chạy bạn đã huỷ từ hộp thoại nhập liệu, và lỗi nhập liệu (vẫn hiện trong hộp thoại như trước). Mọi lỗi vẫn được ghi vào output **Extensions > Corestra > Errors** của Burp.

## Đọc log

1. Mở **Corestra > Errors**. Tiêu đề tab cho biết số lỗi mới từ lần mở tab gần nhất, ví dụ `Errors (3)`.
2. Bảng có các cột **Time** (`HH:mm:ss.SSS`), **Area**, **Source** (flow › step, tên profile hoặc provider), **Message** (dòng đầu) và **×N**. Các lỗi giống hệt nhau xảy ra liên tiếp được gộp thành một dòng: số đếm tăng lên và thời gian được cập nhật.
3. Thu hẹp danh sách bằng **Area:** (**All areas** hoặc một area) và **Search:** (tìm trong source hoặc message). Bộ đếm bên phải hiện ví dụ `12 of 40 entries`.
4. Chọn một dòng để đọc đầy đủ ở khung bên dưới bảng: ngày giờ đầy đủ, thời điểm xuất hiện lần đầu nếu lỗi lặp lại, area, source và toàn văn thông báo.
5. **Clear** xoá toàn bộ.

Thông báo gọi flow, step, profile và provider bằng tên, không bao giờ hiện ID nội bộ. Hai step trùng tên được phân biệt bằng vị trí, ví dụ `Login (#2)`; mục đã bị xoá sau đó hiện là `(deleted)`.

## Ví dụ

Flow Flowise `Orders - Create` gọi `Auth - Refresh` qua action `TRIGGER_FLOW`, và lần chạy thất bại.

1. Tiêu đề tab hiện số lỗi mới, ví dụ `Errors (1)`. Mở tab.
2. Một dòng có area **Flowise**, source `Orders - Create` và thông báo `Triggered flow 'Auth - Refresh' failed: …`, tiếp theo là lý do của chính flow refresh, có nêu tên step bị lỗi.
3. Quay lại Flowise, mở **Flow Log** với **All flows (incl. child flows)**: lần chạy refresh có entry riêng, nên bạn đọc được request và response của step bị lỗi.

## Giới hạn và lưu ý

- Log chỉ nằm trong bộ nhớ: tối đa 2.000 dòng mới nhất, mỗi thông báo tối đa 16 KB (dài hơn thì kết thúc bằng `… [truncated]`). Log không bao giờ được lưu vào project và trống lại sau khi extension được load lại.
- Chỉ các lỗi giống hệt nhau xảy ra *liên tiếp* mới được gộp. Cùng một lỗi nhưng xen giữa có lỗi khác thì thành dòng mới.
- Kết quả chạy vẫn hiện trong panel riêng (**Execution** của Flowise, tiến trình chạy của Manual Testing); tab Errors chỉ thêm một danh sách tập trung, không thay thế các panel đó.

## Xem thêm

- [Xử lý sự cố](VI-Troubleshooting)
- [Flow và step](VI-Flowise-Flows-and-Steps)
- [Điều kiện và lỗi](VI-Flowise-Conditions-and-Errors)
- [Session Handler](VI-Session-Handler)
- [Cài đặt project và phím tắt](VI-Project-Settings-and-Hotkeys)
