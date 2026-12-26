[English](Log) · **Tiếng Việt**

# Log

View **Log** (thanh icon ở mép phải Corestra, nhóm Diagnostics, `Ctrl+Alt+N`) là log runtime duy nhất của Corestra: lỗi, cảnh báo và những gì Corestra tự làm, kèm trace id nối nguyên nhân với hậu quả. Không còn gì được ghi ra output **Extensions** của Burp.

## Trước khi bắt đầu

- Corestra đã được cài và load (xem [Bắt đầu](VI-Getting-Started)).
- Không cần cấu hình. Mức ghi mặc định là **Info**.

## Mức log

| Mức | Ghi gì |
| --- | --- |
| **ERROR** | Flow chạy thất bại; request sống bị gửi đi **không có session** vì chèn session lỗi; Manual Testing từ chối gửi request; scheduler gặp lỗi; dữ liệu đã lưu bị đưa vào quarantine. |
| **WARN** | Re-login hoặc gửi lại thất bại; session bị chèn vào request kiểu logout; exception bị bắt trên đường traffic. |
| **INFO** | Những gì Corestra đã làm: Failure rule khớp response sống, re-login bắt đầu/thành công, request được gửi lại (status cuối) hoặc lý do không gửi; mọi lần chạy auth flow (actor, provider, LOGIN/REFRESH/VALIDATE/keep-alive, ai kích hoạt, thời gian); lane Manual Testing bắt đầu/kết thúc và session được ghim; Global Retry gửi lại và cooldown host; Auto Trigger chạy và request bị chặn; Watch probe; refresh theo lịch; Access run; phiên bản khi load. |
| **DEBUG** | Mọi quyết định của Session Handler trên từng request (chọn profile nào hoặc vì sao bỏ qua, rule đã áp, generation, key live-extract), chi tiết từng step của flow, rule không khớp, stack trace. |

**Record:** chọn mức thấp nhất được ghi. Lưu trong preference của Burp nên áp cho mọi project. Bật **Debug** khi đang tái hiện lỗi rồi trả về **Info**: Debug ghi mọi request sống.

## Trace

Mỗi dòng mang trace đang hoạt động lúc ghi:

| Trace | Bắt nguồn từ |
| --- | --- |
| `L-<message id>` | Một request sống của Burp (Proxy, Repeater, Intruder, Scanner) |
| `M-n` | Một lượt chạy Manual Testing (mọi lane của lượt đó) |
| `F-n` / `A-n` | Một lượt chạy Flowise / Access Testing |
| `S-n` | Một job của scheduler |
| `T-n` / `W-n` | Auto Trigger / Watch |

Việc do một sự kiện gây ra giữ trace của nó. Re-login do request `L-4821` kích hoạt, và auth flow chạy bên trong, đều ghi dưới `L-4821`. Flow do lượt Manual Testing chạy vẫn ở dưới `M-n`. Khi một lane Manual Testing fail vì session đang ghim bị đổi, lỗi ghi luôn nguyên nhân, ví dụ:

```
Authentication changed during this flow; start a new run with the current session; cause: re-login triggered by REPEATER POST /api/logout (L-4821)
```

## Đọc log

1. Bấm icon **Log** trên thanh icon (hoặc `Ctrl+Alt+N`). Chấm trên icon báo có ERROR và WARN mới, tooltip ghi số lượng; INFO và DEBUG không làm tăng số này.
2. Cột: **Time**, **Level**, **Area**, **Source** (flow › step, profile, actor), **Message**, **Trace**, **×N**. Các dòng giống hệt nhau liên tiếp gộp thành một.
3. Thu hẹp bằng **Show** (mức), **Area**, **Search** (tìm trong message, source, chi tiết và trace) hoặc chip trace.
4. Chọn một dòng: khung dưới hiện chi tiết như tool, method và URL, message id, profile và actor, rule khớp, generation và giá trị đã chèn. Giá trị hiện nguyên bản như mọi nơi khác trong UI.
5. Chuột phải: **Show trace L-4821** lọc ra cả chuỗi (bấm chip để bỏ lọc), **Copy row**, **Copy trace** (cả chuỗi, cũ trước mới sau, dạng văn bản), **Show only Session**.
6. **Clear** hỏi lại rồi xoá toàn bộ.

## Ví dụ

Một request logout trong Repeater vẫn còn header `X-Corestra-User: alice`. Trong lúc một lượt Manual Testing đang dùng session của alice, tab Repeater đó bị gửi đi.

1. Tiêu đề hiện `Log (2)`. Dòng ERROR của Manual Testing ghi `… cause: re-login triggered by REPEATER POST /api/logout (L-4821)`, hoặc với quy tắc Live resend mặc định thì lane fail với HTTP 401 ngay sau gói logout.
2. Chuột phải → **Show trace L-4821**:
   - WARN `Session injected into logout-like request REPEATER POST /api/logout — this may end alice's session`
   - INFO `Failure rule '401' matched (HTTP 401) on REPEATER POST /api/logout`
   - INFO `Ignored: POST /api/logout matched the ignore pattern; no re-login`
3. Xoá header `X-Corestra-User` khỏi tab Repeater đó. Quy tắc [Live resend](VI-Authentication#live-resend) đã chặn Corestra login lại và phát lại gói logout.

## Khi cửa sổ Burp bị đứng

Khi có gì đó giữ luồng giao diện của Burp quá nửa giây, Log ghi một dòng (area Extension, nguồn **Burp UI**) lúc cửa sổ chạy lại:

- **WARN** `UI blocked 1.6 s · ChooserPopup.show (ChooserPopup.java:267)`: do Corestra, kèm tên hàm. Phần chi tiết có stack; hãy chép dòng này khi báo lỗi.
- **DEBUG** `UI blocked 1.6 s, not by Corestra`: do Burp hoặc extension khác.

Đứng quá 10 giây thì có thêm một dòng "still blocked". Log chỉ nằm trong bộ nhớ: nếu phải tắt Burp khi đang đứng thì dòng này mất.

## Giới hạn và lưu ý

- Chỉ giữ trong bộ nhớ: 5.000 dòng mới nhất, message tối đa 16 KB, chi tiết tối đa 32 KB. Không lưu vào project; trống sau khi reload extension.
- Không ghi body request/response; xem trong Logger hoặc HTTP history của Burp.
- Chỉ gộp các dòng giống hệt nhau đứng liền nhau.

## Xem thêm

- [Session Handler](VI-Session-Handler#đăng-nhập-lại-khi-live-traffic-báo-mất-session)
- [Xác thực](VI-Authentication)
- [Manual Testing](VI-Manual-Testing)
- [Khắc phục sự cố](VI-Troubleshooting)
