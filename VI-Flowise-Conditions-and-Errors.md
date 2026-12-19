[English](Flowise-Conditions-and-Errors) · **Tiếng Việt**

# Flowise: Condition và lỗi

Condition/action rule cho phép một step phản ứng với kết quả vừa nhận: chờ rồi retry khi gặp 429, chạy lại từ đầu khi token hết hạn, dừng khi thiếu giá trị, hoặc chạy một flow khác. Trang này cũng giải thích khi nào một step bị coi là thất bại, và lỗi thực thi (timeout, bị từ chối kết nối) khác với HTTP status lỗi như thế nào.

## Trước khi bắt đầu

Đã có một flow chạy được; xem [Flow và Step](VI-Flowise-Flows-and-Steps).

## Kết quả của một step được đánh giá thế nào

- Step **thành công** khi nhận được HTTP response, bất kể status. HTTP 403, 429 hay 500 vẫn là gửi thành công.
- Step **thất bại** khi không có response dùng được (timeout, lỗi kết nối, TLS, DNS) hoặc không dựng được request.
- Một số lỗi là **lỗi dừng hẳn**: thiếu input bắt buộc, huỷ popup interactive hoặc huỷ lần chạy, session binding không hợp lệ sẽ dừng flow ngay. Condition/action rule không chạy với các lỗi này, nên retry không thể vượt qua các kiểm tra đó.
- Với mọi kết quả khác, extract rule của step chạy trước, rồi đến condition/action rule.
- Nếu step thất bại mà không được rule nào retry, flow dừng với `Step '...' failed: ...`.

## Thêm condition/action rule

1. Chọn step và mở view **If/Then** trên thanh icon (hoặc bấm badge **⑂ If** trên dòng step).
2. Chuột phải danh sách > **Add rule** (double-click hoặc Enter để sửa rule có sẵn). View chuyển sang trang sửa ngay tại chỗ, không có dialog: **← If/Then · tên** cùng **Cancel** và **Save** ở trên.
3. Đặt **Name**, **Enabled** và công tắc **When** (**All** = AND; **Any** = OR).
4. Bấm **+ Add condition**. Mỗi condition là một thẻ gọn: **Source** và **Selector** (placeholder ghi cần nhập gì: tên header, JSON path, tên biến…), rồi **Operator**, nguồn giá trị và **Expected**; **Aa** = phân biệt hoa thường, **¬** = phủ định. Menu **⋮** của thẻ có Enable / Disable, Duplicate, Move up / down và Remove.
5. Ở phần **Then, top to bottom**, bấm **+ Add action**: mỗi action một thẻ gồm **Type** và tham số (số giây, số lần thử, flow); cùng menu **⋮**.
6. Bấm **Save** (hoặc **Ctrl+S**). Lỗi hiện ngay dưới các thẻ. Khi còn thay đổi chưa lưu, **Cancel**, **← If/Then**, Esc, chọn step hoặc flow khác sẽ hỏi **Save / Discard / Keep editing**; bấm ra ngoài drawer thì drawer được cất tạm (xem [Workspace](VI-Workspace)). Danh sách **If / Then** hiện mỗi rule thành một câu (checkbox để tắt) kèm kết quả lần chạy gần nhất: `fired ×N`, `not matched` hoặc `action failed`. Hover để xem đủ When / Then; chuột phải có **Duplicate**, **Enable / disable** và **Move up / down**.

Rule được đánh giá từ trên xuống sau khi step chạy xong. Trong rule khớp, action chạy từ trên xuống; action đầu tiên retry, break hoặc thất bại sẽ kết thúc phần xử lý của step này. Rule không có condition nào đang bật luôn khớp.

## Bảng condition

Source:

| Source | Selector | Giá trị đọc |
| --- | --- | --- |
| `RESPONSE_STATUS` | (không có) | Status code; không tồn tại khi không có response |
| `RESPONSE_HEADER` | Tên header | Giá trị header khớp đầu tiên |
| `RESPONSE_BODY` | (không có) | Body response |
| `RESPONSE_JSON_PATH` | Dot path hoặc JSONPath, ví dụ `data.status`, `items.0.status`, `$.items[?(@.id==5)].status` | Giá trị JSON (match đầu tiên) |
| `RESPONSE_FORM_FIELD` | Tên field | Field URL-encoded trong response |
| `RESPONSE_FULL_MESSAGE` | (không có) | Status line, header, dòng trống, body; không tồn tại khi không có response |
| `REQUEST_HEADER`, `REQUEST_BODY`, `REQUEST_JSON_PATH`, `REQUEST_FORM_FIELD`, `REQUEST_FULL_MESSAGE` | Như trên | Tương tự, trên request thực tế đã gửi |
| `VARIABLE` | Tên biến | Giá trị biến hiện tại, gồm cả giá trị step này vừa extract |
| `EXECUTION_FAILURE` | (không có) | `true` nếu step thực thi thất bại, ngược lại `false` |
| `FAILURE_TYPE` | (không có) | Loại lỗi (bảng bên dưới); `NONE` khi thành công |
| `ERROR_MESSAGE` | (không có) | Thông báo lỗi; không tồn tại khi thành công |

Operator:

| Operator | Khớp khi |
| --- | --- |
| `EXISTS` / `NOT_EXISTS` | Giá trị có / không tồn tại |
| `EQUALS` / `NOT_EQUALS` | So sánh chính xác |
| `CONTAINS` / `NOT_CONTAINS` | Chứa chuỗi con |
| `MATCHES_REGEX` | Tìm thấy regex Java ở bất kỳ vị trí nào |
| `IN` | Bằng một phần tử trong danh sách phân cách bằng dấu phẩy, ví dụ `403,429` |
| `NUMERIC_GT`, `NUMERIC_GTE`, `NUMERIC_LT`, `NUMERIC_LTE` | So sánh số |

Các cột khác:

- **Value Source**: `STATIC` so với **Expected** đúng như gõ; `VARIABLE` đọc biến có tên ghi trong **Expected**.
- **Case**: tick để so sánh phân biệt hoa/thường. Không tick thì `EQUALS`, `CONTAINS`, `IN` và `MATCHES_REGEX` bỏ qua hoa/thường.
- **Negate**: đảo kết quả.
- Khi giá trị không tồn tại, `NOT_EQUALS` và `NOT_CONTAINS` khớp; các phép so sánh khác không khớp.

Editor kiểm tra các lỗi nhập hay gặp trên rule đang bật: `RESPONSE_STATUS EQUALS 403,429` (hãy dùng `IN`), và `ALL` với hai condition `EQUALS` status khác nhau (một response không thể có cả hai status; dùng `ANY` hoặc một condition `IN`).

## Bảng action

| Type | Parameter | Tác dụng |
| --- | --- | --- |
| `SLEEP` | Số giây, 0-300 | Chờ, rồi chạy action tiếp theo. |
| `RETRY_CURRENT_STEP` | Số lần thử thêm, 0-10 (mặc định 1) | Gửi lại step này từ template đã lưu, với biến như trước khi chạy step. |
| `RETRY_FLOW_FROM_START` | Số lần thử thêm, 0-10 (mặc định 1) | Chạy lại flow từ step đầu tiên đang bật, với biến ban đầu của lần chạy. |
| `BREAK_FLOW` | (không có) | Dừng flow và báo thành công. |
| `TRIGGER_FLOW` | Một flow (dropdown) | Chạy flow đó với bản sao biến hiện tại. Thành công thì biến của nó được gộp lại; thất bại thì flow cha thất bại với thông báo `Triggered flow 'tên' failed: lý do`, trong đó lý do là lỗi của chính flow con (kèm tên step bị lỗi). Lần chạy của flow con có entry riêng trong Flow Log. |

Giới hạn: mỗi action retry đếm số lần riêng trong một lần chạy; `0` nghĩa là "không gửi lại". Hết lượt thì flow thất bại với `Retry ... limit reached (N); last response status: ...` hoặc loại lỗi cuối cùng. Flow được trigger lồng nhau tối đa 5 cấp; flow đang chạy trong chuỗi không thể bị trigger lại (phát hiện vòng lặp). Flow đích đã bị xoá hiện `(missing flow)`.

## Công thức mẫu

### Chờ và retry khi gặp 403 hoặc 429

1. **Add rule** `Rate limited`, **Match** `ALL`.
2. Condition: `RESPONSE_STATUS` / `IN` / `STATIC` / `403,429`.
3. Action: `SLEEP` `10`, rồi `RETRY_CURRENT_STEP` `3`.

Step được gửi tối đa 4 lần. Nếu lần cuối vẫn 403, flow thất bại và log ghi status cuối.

### Retry khi timeout và lỗi kết nối

1. Condition: `FAILURE_TYPE` / `IN` / `STATIC` / `TIMEOUT,CONNECTION_ERROR,CONNECTION_REFUSED,NO_RESPONSE,TRANSPORT_ERROR`.
2. Action: `SLEEP` `5`, `RETRY_CURRENT_STEP` `2`.

Để xử lý HTTP 403/429 **hoặc** lỗi gửi trong cùng một rule, thêm cả hai condition và đặt **Match** là `ANY`. Để bắt mọi lỗi thực thi, dùng `EXECUTION_FAILURE` / `EQUALS` / `true` (không dùng `EXISTS`: giá trị luôn tồn tại, là `true` hoặc `false`).

### Chạy lại từ đầu khi session hết hạn

Condition `RESPONSE_STATUS` / `EQUALS` / `401` trên step target; action `RETRY_FLOW_FROM_START` `1`. Step login ở đầu flow chạy lại với credentials mới.

### Dừng khi không extract được giá trị

Trên step tạo ra giá trị: condition `VARIABLE` / `NOT_EXISTS`, Selector `csrfToken`; action `BREAK_FLOW`. Lưu ý `BREAK_FLOW` báo thành công; nếu muốn lần chạy thất bại, dùng một action retry với Parameter `0`.

### Chạy flow phụ trợ

Condition `RESPONSE_BODY` / `CONTAINS` / `session expired`; action `TRIGGER_FLOW` `Auth - Refresh`, rồi `RETRY_CURRENT_STEP` `1`. Giá trị extract của flow refresh được gộp lại trước khi retry.

## Các giá trị FAILURE_TYPE

| Giá trị | Ý nghĩa |
| --- | --- |
| `NONE` | Step hoàn tất (status HTTP bất kỳ) |
| `NO_RESPONSE` | Transport không trả về HTTP response hợp lệ |
| `TIMEOUT` | Timeout khi kết nối, đọc hoặc HTTP |
| `CONNECTION_REFUSED` | Đích từ chối kết nối |
| `CONNECTION_ERROR` | Lỗi socket, gồm reset/abort |
| `DNS_ERROR` | Không phân giải được hostname |
| `TLS_ERROR` | Thiết lập hoặc thương lượng TLS thất bại |
| `TRANSPORT_ERROR` | Gửi thất bại, không có nguyên nhân cụ thể hơn |
| `API_UNAVAILABLE` | HTTP API của Burp không sẵn sàng |
| `REQUEST_PREPARATION` | Không dựng được request trước khi gửi |
| `INPUT_ERROR` | Thiếu input bắt buộc hoặc template sai (dừng hẳn) |
| `SESSION_BINDING` | Session đã ghim không còn dùng được hoặc đích không được phép (dừng hẳn) |
| `CANCELLED` | Bị huỷ, bị ngắt hoặc extension bị unload (dừng hẳn) |
| `UNKNOWN` | Bản ghi lỗi cũ chưa có phân loại |

Cả Standard và Proxy Pipeline đều giữ nguyên nhân có cấu trúc khi Burp cung cấp. Khi Burp chỉ báo lỗi chung chung, Corestra không đoán từ nội dung thông báo: hãy chờ `TRANSPORT_ERROR` hoặc `NO_RESPONSE`. `RESPONSE_STATUS EQUALS 0` không bao giờ khớp; dùng `RESPONSE_STATUS NOT_EXISTS` cho trường hợp "không có HTTP response".

## Error strategy và precondition

- Mọi step do Corestra tạo dùng error strategy **fail flow**: lỗi không được retry sẽ dừng flow. Không có giao diện để đổi. Step import từ JSON có `"errorStrategy": "CONTINUE_FLOW"` sẽ ghi nhận lỗi rồi chạy tiếp (flow của Auth Provider vẫn dừng khi thiếu input).
- Định dạng flow còn có step precondition (`VARIABLE_PRESENT`, `VARIABLE_ABSENT`, `METADATA_PRESENT`, `STEP_COMPLETED`). Chúng được giữ khi import và export, nhưng bản hiện tại không có giao diện chỉnh sửa và cũng không đánh giá chúng. Hãy dùng condition/action rule trên step trước đó (ví dụ `VARIABLE NOT_EXISTS` rồi `BREAK_FLOW`).

## Giới hạn và lưu ý

- Request bị timeout hoặc reset có thể server vẫn đã xử lý. Retry các step tạo OTP, chuyển khoản hay đơn hàng có thể lặp lại tác dụng phụ.
- Sleep không bảo đảm server đã hồi phục; retry luôn có giới hạn, không có retry vô hạn.
- **Run Step** chạy step như một flow một bước và vẫn áp condition/action rule của nó; khi đó `RETRY_FLOW_FROM_START` chỉ lặp lại đúng step đó. Dùng **► Run Flow** để thử retry cấp flow.
- Trong Auto Trigger, rule áp dụng cho prerequisite và downstream. Bản thân request live (do Burp gửi) không được Corestra retry; xem [Auto Trigger](VI-Auto-Trigger). Muốn retry traffic live của Burp, dùng [Global Retry](VI-Global-Retry).
- Các bản cũ ẩn Parameter của retry và có thể làm mất số lần thử đã lưu; kiểm tra lại sau khi nâng cấp.

## Xem thêm

- [Flow và Step](VI-Flowise-Flows-and-Steps)
- [Extract và Inject](VI-Flowise-Extract-and-Inject)
- [Auto Trigger](VI-Auto-Trigger)
- [Global Retry](VI-Global-Retry)
- [Xử lý sự cố](VI-Troubleshooting)
