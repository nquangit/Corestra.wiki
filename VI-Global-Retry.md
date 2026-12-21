[English](Global-Retry) · **Tiếng Việt**

# Global Retry

View **Global Retry** (thanh icon ở mép phải Corestra, `Ctrl+Alt+G`) xử lý rate limit và chặn trên live traffic của Burp (Proxy, Repeater, Intruder, Scanner). Với mỗi response, nó quyết định: **retry** (chờ, gửi lại, đưa response mới cho công cụ Burp), **stop** (giao nguyên response và đánh dấu), hoặc không làm gì. Dùng khi target trả 429/503 lúc tải cao, hoặc khi bạn muốn trang chặn của WAF được đánh dấu rõ thay vì lẫn vào kết quả.

## Trước khi bắt đầu

- Global Retry mặc định **tắt**. Không có gì xảy ra cho tới khi bạn tick **Enable global retry** và bấm **Save**.
- Nó chỉ thấy traffic từ các công cụ Burp. Request của chính Corestra (flow, Access Testing, probe của Watch, các lần gửi lại của nó) không bao giờ được retry ở đây; flow có action retry riêng, xem [Flowise Conditions and Errors](VI-Flowise-Conditions-and-Errors).
- Profile mới chỉ áp dụng cho request trong Burp target scope, nên hãy cấu hình **Target > Scope** trước.

## Cách nó quyết định

```text
Profile (request nào)              thử từ trái sang phải; profile đầu tiên đang bật và bao phủ request được dùng
 └─ Rule (làm gì)                  thử từ trên xuống trên mỗi response; rule khớp đầu tiên quyết định
     └─ Điều kiện                  cùng số Group = AND, khác Group = OR
```

- Không profile nào bao phủ request: không làm gì.
- Không rule nào khớp response: giao nguyên, không ghi chú.
- Rule **STOP** khớp: giao nguyên response, ghi chú và tô màu nếu có cấu hình.
- Rule **RETRY** khớp: Corestra chờ, gửi lại đúng request đó, rồi kiểm tra response mới với các rule lần nữa. Kết thúc khi một lần gửi lại không khớp rule nào (recovered), khớp rule STOP, hoặc chạm giới hạn.

## Thiết lập (ví dụ xuyên suốt)

`api.example.com` trả `429` kèm `Retry-After` khi duyệt nhanh, đứng sau Cloudflare, và `/api/v2/orders` thỉnh thoảng trả `502`.

1. Mở **Global Retry**. Các profile là **dải tab** phía trên form, theo thứ tự ưu tiên (tab trái nhất được thử trước); chấm xanh = profile bật, chấm xám = tắt. Đã có sẵn profile `Default` (Proxy, Repeater và Intruder, trong scope, retry 429/503). Chưa có profile nào thì view hiện thẻ **No retry profiles** với nút **+ New profile**.
2. Bấm tab **+** để tạo profile (double-click tab để đổi tên tại chỗ: Enter lưu, Esc huỷ; chuột phải tab có Rename, Duplicate, Move left / right, Delete…, Clear all…). Mở tab **Scope & limits**:
   - **Name:** `API`, tick **Profile enabled**.
   - **Tools:** tick **PROXY**, **REPEATER**, **INTRUDER** (để tắt **SCANNER**, xem phần giới hạn).
   - Tick **Only requests in Burp's target scope**.
   - **Host regex:** `api\.example\.com` (khớp toàn bộ, không phân biệt hoa thường).
   - **Path regex:** để trống. **Methods:** để trống.
   - Phần chờ: **Max retries:** `3`, **Max total wait (s):** `60`, **Base delay (ms):** `1000`, **Max per wait (ms):** `30000`, **Multiplier:** `2`. Giữ tick **Honor Retry-After header (when the rule has no fixed delay)** và **Host cooldown: hold other requests to a host while it is being retried**.
3. Kéo tab `API` sang bên trái `Default` (hoặc chuột phải > **Move left**). Profile cụ thể phải đứng trước profile bắt tất cả.
4. Mở tab **Rules**. Profile đã có `Rate limited (429/503)`. Bấm **Add preset...** và thêm theo thứ tự (rule mới được chèn dưới rule đang chọn):
   1. **Cloudflare challenge (stop)**
   2. **Cloudflare WAF block (stop)**
   3. **Rate limited (429/503)** (đã có; chọn nó rồi dùng **Move up** / **Move down** để đặt vào đây)
   4. **Gateway error (502/504)**
   5. **Application 403 (stop)**
5. Chọn **Gateway error (502/504)**. Trong **Selected rule** đặt **Max retries:** `2` và **Delay ms:** `2000`. Vì retry một POST có thể tạo thêm một đơn hàng, thêm điều kiện: chuột phải bảng điều kiện, **Add condition (AND)**, đặt **Source** `REQUEST_METHOD`, **Operator** `IN`, **Value** `GET, HEAD`.
6. Mở tab **Test**. Đặt **Tool:** `REPEATER`, **Method:** `GET`, **Host:** `api.example.com`, **Path:** `/api/v2/orders`, giữ tick **In Burp scope**, dán một response thật rồi bấm **Evaluate**:

   ```http
   HTTP/1.1 429 Too Many Requests
   Retry-After: 5
   Content-Type: text/plain

   slow down
   ```

   Kết quả cho biết profile được chọn, rule khớp, vì sao khớp, và lần chờ đầu tiên (ở đây 5000 ms từ `Retry-After`). Không có request nào được gửi, và dùng cả thay đổi chưa lưu.
7. Tick **Enable global retry** rồi bấm **Save**. Dòng trạng thái hiện dạng `Saved. Enabled — 2 of 2 profiles active`.
8. Duyệt qua Proxy. Request bị giới hạn giờ tới trình duyệt hoặc Repeater với response cuối cùng, và notes của nó ghi lại điều đã xảy ra.

## Tự tạo rule

1. Chọn profile, mở **Rules**, chuột phải bảng rule chọn **Add rule** (tạo một rule RETRY tên `New rule` với `status = "429"`).
2. Trong **Selected rule** đặt **Name:**, **Action:** (`RETRY` hoặc `STOP`), tuỳ chọn **Delay ms:** (chờ cố định; trống = backoff của profile), **Max retries:** (trống = giá trị của profile) và **Highlight:**.
3. Sửa bảng điều kiện. Chuột phải **Add condition (AND)** thêm một dòng vào group của dòng đang chọn; **Add OR group** mở một group mới.
4. Kiểm tra biểu thức tổng hợp hiển thị dưới bảng, ví dụ:

   ```text
   (status = "403" AND header[Server] contains "cloudflare")
   OR (status = "403" AND json[error.code] = "FORBIDDEN")
   ```

5. Bấm **Save**.

Ví dụ: API trả `403 {"error":{"retryable":true}}` trong lúc token đang lan truyền. Thêm rule RETRY với `RESPONSE_JSON_PATH`, selector `$.error.retryable`, `EQUALS`, `true`, và đặt nó **trên** `Application 403`.

## Tham chiếu: trường của profile (Scope & limits)

| Trường | Mặc định (profile mới) | Ghi chú |
| --- | --- | --- |
| **Name:** / **Profile enabled** | `Profile N`, bật | Tên xuất hiện trong notes của response. |
| **Tools:** | PROXY, REPEATER, INTRUDER | Profile đang bật cần ít nhất một tool. |
| **Only requests in Burp's target scope** | bật | |
| **Host regex:** | trống = mọi host | Khớp toàn bộ, không phân biệt hoa thường (`api\.example\.com`, `.*\.example\.com`). |
| **Path regex:** | trống = mọi path | Tìm trong path kể cả query, phân biệt hoa thường (`^/api/`). |
| **Methods:** | trống = mọi method | Cách nhau dấu phẩy hoặc khoảng trắng. |
| **Max retries:** | 3 | 1-10 lần gửi lại mỗi request. |
| **Max total wait (s):** | 60 | 1-300. Nếu lần chờ tiếp theo vượt mức này, Corestra bỏ cuộc. |
| **Base delay (ms):** / **Max per wait (ms):** / **Multiplier:** | 1000 / 30000 / 2 | Backoff = `base × multiplier^n` (n = số lần đã gửi lại), giới hạn bởi Max per wait. Delay 0-300000 ms, multiplier 1-10. |
| **Honor Retry-After header (when the rule has no fixed delay)** | bật | Dạng số giây hoặc HTTP-date. |
| **Host cooldown: hold other requests to a host while it is being retried** | bật | Các request khác tới cùng host (và port) chờ trước khi gửi, tối đa bằng tổng thời gian chờ của profile. |

Thứ tự chọn thời gian chờ cho RETRY: **Delay ms** của rule nếu có, nếu không thì `Retry-After` (khi được bật và có header), cuối cùng là backoff.

## Tham chiếu: điều kiện

Cột: **On**, **Group**, **Source**, **Header / JSON path**, **Operator**, **Value**, **Case**, **Not**.

| Source | Đọc gì | Hiển thị trong biểu thức |
| --- | --- | --- |
| `STATUS` | status code của response | `status` |
| `RESPONSE_HEADER` | header response đầu tiên có tên đó (vắng mặt nếu không có) | `header[Name]` |
| `RESPONSE_HEADERS` | status line + headers | `headers` |
| `RESPONSE_BODY` | body dạng text | `body` |
| `RESPONSE_FULL_MESSAGE` | status line, headers, dòng trống, body | `response` |
| `RESPONSE_JSON_PATH` | giá trị chọn từ body JSON, ví dụ `$.error.code`, `items[*].id` | `json[...]` |
| `BODY_LENGTH` | độ dài body tính theo ký tự | `body.length` |
| `REQUEST_METHOD` | method của request | `method` |
| `REQUEST_PATH` | path của request kể cả query | `path` |
| `REQUEST_HEADER` | header request đầu tiên có tên đó | `request.header[Name]` |

| Operator | Value |
| --- | --- |
| `EQUALS`, `NOT_EQUALS` | text (bỏ khoảng trắng hai đầu) |
| `CONTAINS`, `NOT_CONTAINS` | text |
| `MATCHES_REGEX` | Java regex, tìm trong chuỗi |
| `IN` | danh sách cách nhau dấu phẩy, ví dụ `429, 503` |
| `NUMERIC_GT`, `NUMERIC_GTE`, `NUMERIC_LT`, `NUMERIC_LTE` | số |
| `EXISTS`, `NOT_EXISTS` | không cần |

So sánh text và regex không phân biệt hoa thường trừ khi tick **Case**. **Not** đảo kết quả một điều kiện. Khi JSON path chọn ra nhiều giá trị, operator khẳng định khớp nếu có ít nhất một giá trị khớp; `NOT_EQUALS` / `NOT_CONTAINS` chỉ khớp khi không giá trị nào có tính chất đó.

## Tham chiếu: preset

**Add preset...** chèn một rule dựng sẵn dưới rule đang chọn.

| Preset | Action | Khớp khi |
| --- | --- | --- |
| Rate limited (429/503) | RETRY | status IN 429, 503 |
| Retry-After header present | RETRY | có `Retry-After` |
| Cloudflare rate limit (1015) | RETRY, cố định 10 s | 429 và `Server` chứa cloudflare |
| Cloudflare challenge (stop) | STOP, cam | `cf-mitigated: challenge`, hoặc 403/503 + cloudflare + "Just a moment" / challenge-platform |
| Cloudflare WAF block (stop) | STOP, đỏ | 403 + cloudflare + "Attention Required" hoặc error 1006-1020 |
| AWS WAF / CloudFront block (stop) | STOP, đỏ | 403 + "Request blocked", hoặc 403 + `X-Cache: Error from cloudfront` |
| Akamai block (stop) | STOP, đỏ | 403 + "Access Denied" + số reference |
| Imperva / Incapsula block (stop) | STOP, đỏ | "Incapsula incident ID", hoặc 403 + `X-Iinfo` |
| F5 BIG-IP ASM block (stop) | STOP, đỏ | "The requested URL was rejected" |
| Gateway error (502/504) | RETRY | status IN 502, 504 |
| Application 403 (stop) | STOP | mọi 403 (đặt cuối cùng) |

Sắp xếp các rule 403 từ cụ thể tới chung: challenge, chữ ký WAF, lỗi ứng dụng có thể retry, cuối cùng là **Application 403**. Chữ ký WAF khác nhau theo từng triển khai, nên hãy thử preset với response thật trong **Test** trước khi tin vào nó.

## Kết quả trên Burp

Công cụ Burp nhận response cuối cùng. **Notes** của response ghi lại kết quả:

```text
Corestra retry [API]: 2 resends (rule 'Rate limited (429/503)'), waited 3.0s, final status 200 - recovered
Corestra retry [API]: rule 'Cloudflare WAF block' - stop, not retried
Corestra retry [API]: 3 resends (rule 'Rate limited (429/503)'), waited 7.0s, final status 429 - gave up: max retries
Corestra retry [API]: rule 'Rate limited (429/503)' - not retried (wait budget)
```

Màu **Highlight:** của rule được áp dụng khi rule đó quyết định kết quả cuối: một rule STOP, hoặc một rule RETRY đã bỏ cuộc (hết lượt retry, hết thời gian chờ). Response đã recovered được ghi chú nhưng không tô màu. Các lần gửi lại đi trực tiếp (không qua proxy pipeline) dưới dạng traffic của Corestra: chúng hiện trong Logger là traffic Extensions, và Session Handler cùng Auto Trigger không xử lý lại. Global Retry chạy trước Session Handler và Auto Trigger nên chúng thấy response cuối: nếu sau khi retry vẫn mất session thì live re-login vẫn chạy.

**Save** (hoặc **Ctrl+S**) lưu cấu hình vào project settings (đi kèm export/import project). Khi form còn thay đổi chưa lưu, view hiện pill **Not saved**; Esc hay bấm ra ngoài chỉ ẩn view, phần đang sửa vẫn giữ. **Revert** bỏ thay đổi chưa lưu; **Load defaults** nạp cấu hình mặc định vào form (bấm **Save** để giữ). Project lưu theo định dạng cũ (một policy duy nhất) được tự chuyển thành một profile `Default`.

## Giới hạn và lưu ý

- **Không có response thì không retry được.** Timeout, connection reset và WAF cắt kết nối không bao giờ tới handler response.
- **Scanner:** thời gian chờ retry cộng vào thời gian response mà Scanner đo, có thể gây báo nhầm ở các check dựa trên thời gian (blind SQLi). Chỉ tick **SCANNER** khi chấp nhận rủi ro này.
- **Method không idempotent:** retry POST/PUT/DELETE khi gặp `5xx` có thể lặp lại tác dụng phụ. Giới hạn **Methods:** hoặc thêm điều kiện `REQUEST_METHOD`. `429` thường an toàn.
- **Trang chặn sẽ lặp lại.** Chặn theo chữ ký, challenge và ban IP trả cùng một trang khi gửi lại: dùng rule STOP, không dùng RETRY.
- Thread của công cụ Burp bị giữ trong lúc chờ. Unload extension sẽ giải phóng mọi request đang chờ ngay lập tức.
- History của Burp hiển thị request gốc; lần gửi lại là đúng request đó (như đã gửi, kể cả phần session injection).
- Bật công tắc tổng cần ít nhất một profile đang bật; regex sai và số ngoài khoảng bị từ chối khi **Save**.
- Chuyển sang tab khác vẫn giữ thay đổi chưa lưu; form chỉ nạp lại từ dữ liệu đã lưu khi không có thay đổi chưa lưu.

## Xem thêm

- [Session Handler](VI-Session-Handler): live re-login khi response sau retry vẫn cho thấy mất session.
- [Auto Trigger](VI-Auto-Trigger): thấy response cuối cùng đã retry.
- [Flowise Conditions and Errors](VI-Flowise-Conditions-and-Errors): action retry bên trong flow.
- [Project Settings and Hotkeys](VI-Project-Settings-and-Hotkeys): send mode và export project.
- [Troubleshooting](VI-Troubleshooting)
