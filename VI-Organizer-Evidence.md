[English](Organizer-Evidence) · **Tiếng Việt**

# Bằng chứng trong Organizer: giữ lại các lần chạy flow sau khi tắt Burp

Flow Log chỉ nằm trong RAM và mất khi đóng Burp. Để giữ bằng chứng các case đã test, Corestra chép mỗi request mà một lần chạy **Flowise** hoặc **Manual Testing** đã gửi, kèm response, vào **Burp Organizer**. Organizer được lưu trong file project, nên item còn đó sau khi mở lại Burp, và **Burp Search** (cùng ô lọc của Organizer) tìm được theo Notes.

Có từ v0.33.0.

## Cái gì được ghi

- Các lần chạy do bạn bấm: **Run flow** / **Run step** / **Run from here** trên toolbar Flowise, và mọi lần chạy của Manual Testing (một request, một đoạn, cả flow, mọi actor). Flow con được trigger trong các lần chạy đó cũng được ghi.
- Không bao giờ ghi: flow login của Auth Provider, setup/teardown của Access Testing, flow chạy từ session-handling rule của Burp, Auto Trigger trên traffic live. **Render** (chưa gửi) không ghi.
- Kết quả Access Testing không tự ghi. Muốn giữ một result, chuột phải nó ở **Results** > **Add to Organizer** (Notes `[Corestra Access #<key>] <row> · <actor> · run <id>`, key theo matrix row; luôn gửi, bất kể công tắc của project). Xem [Matrix và kết quả](VI-Access-Testing-Matrix-and-Results#đưa-kết-quả-về-burp).
- Request ghi vào là bản Corestra trao cho Burp: đã áp biến, inject rule và session, nhưng **chưa** qua các extension nạp bên dưới Corestra (ví dụ extension mã hoá body). Response là response Corestra nhận được.
- Chỉ ghi khi có response. Request bị timeout hay lỗi mạng chỉ có trong Flow Log và Logger của Burp.

## Tìm các lần chạy của một flow

Montoya không cho extension tạo hay chọn collection trong Organizer, nên mọi item vào **Inbox**. Dòng đầu Notes là thẻ flow:

```
[Corestra Flowise #7c2e91ab] Checkout · Pay as user B · run 3f9a1c2e
```

- `#7c2e91ab` là 8 ký tự hex đầu của SHA-256(`corestra:` + khu vực + `:` + id flow). Đổi tên flow giữ nguyên mã; **Duplicate** tạo id flow mới nên bản sao có mã mới; Flowise và Manual Testing không bao giờ trùng mã.
- Gõ `#7c2e91ab` vào Burp Search hoặc ô lọc của Organizer để thấy mọi lần chạy của flow đó; gõ `run 3f9a1c2e` để thấy một lần chạy. Bạn có thể tự tạo collection trong Organizer rồi kéo các item vào.
- Tool của item là "Extensions"; cột Time của Organizer để trống với item do extension thêm.

## Tắt: theo project, theo flow, theo step

| Ở đâu | Cài đặt | Tác dụng |
|---|---|---|
| **Project > Organizer evidence (saved in this project)** | checkbox, **mặc định bật** | Công tắc cho cả project. Lưu trong project (không theo Burp settings), nên mỗi project có giá trị riêng và đi theo khi export/import project. |
| **⚙ Flow settings** | **Organizer log (steps without their own):** `Full` / `Omit response body` / `Off` | Mức của mọi step chưa đặt riêng. |
| Chuột phải step > **Organizer log** | `Same as flow (…)` / `Full` / `Omit response body` / `Off` | Mức riêng của step thắng mức của flow. Step không ở mức Full có nhãn `Org: no body` hoặc `Org: off` trên dòng step. |

`Omit response body` giữ request và header của response, bỏ body; Notes có thêm dòng thứ hai kiểu `[response body omitted: 2.4 MB image/png]`. Dùng cho step tải ảnh hay file.

`Off` ở mức nào cũng chỉ dừng việc chép: request vẫn được gửi và vẫn hiện trong **Logger** của Burp.

## Dung lượng file project

File project tăng xấp xỉ bằng kích thước thô của mỗi request cộng response; Burp không nén. Ví dụ 1.000 lần chạy × 5 step × 8 KB ≈ 40 MB, cỡ Proxy history của một buổi test bình thường. Ảnh hay file lớn được gửi lặp đi lặp lại mới làm file phình: đặt các step đó ở `Omit response body` hoặc `Off`.

## Giới hạn và lưu ý

- Project tạm (temporary project) và Burp Community không có file project: Organizer mất khi đóng Burp.
- Corestra không đọc lại hay xoá item trong Organizer; bạn tự dọn trong Organizer.
- Notes và message hiện nguyên giá trị (token, cookie). Khi chia sẻ file project, coi Organizer như Proxy history.

## Xem thêm

- [Flow và step](VI-Flowise-Flows-and-Steps): Flow Log trong RAM.
- [Manual Testing](VI-Manual-Testing)
- [Cài đặt project và phím tắt](VI-Project-Settings-and-Hotkeys)
