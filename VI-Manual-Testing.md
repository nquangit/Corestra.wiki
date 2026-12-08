[English](Manual-Testing) · **Tiếng Việt**

# Manual Testing

**Manual Testing** là workspace bên cạnh Flowise để thử tay một flow nhiều bước. Bạn chép một flow (hoặc capture request) vào một **manual flow** riêng, sửa request trực tiếp với placeholder `{{variable}}`, chạy một request hoặc một đoạn, đổi biến giữa các lần chạy, và chọn session cho từng lượt chạy. Không có gì được gửi cho tới khi bạn bấm nút Run, và flow gốc trong Flowise không bao giờ bị sửa.

## Trước khi bắt đầu

- Nắm cơ bản về flow và step: [Flowise Flows and Steps](VI-Flowise-Flows-and-Steps).
- Muốn dùng session (Alice, Bob, Admin) cần có profile trong Session Handler: [Session Handler](VI-Session-Handler) và [Choosing a Session](VI-Choosing-a-Session).
- Manual flow là bản sao riêng với ID riêng. Nó được lưu trong Burp project nhưng không bao giờ được dùng làm flow login, scheduler hay auto-trigger của Flowise.

## Đưa request vào Manual Testing

Chọn một cách:

- **Từ flow Flowise:** trong **Flowise**, chuột phải vào tab của flow, chọn **Copy to Manual Testing** (lấy đúng tab bạn chuột phải, kể cả khi đang chọn tab khác). Hoặc trong **Manual Testing** bấm **Flow ▾ > Copy from Flowise…** rồi chọn flow nguồn.
- **Từ Proxy, Repeater hoặc Logger:** chọn một hoặc nhiều request, chuột phải **Corestra > Send to Manual Testing**, rồi chọn manual flow có sẵn hoặc **New manual flow…** (hỏi tên; mặc định `METHOD /path`).
- **Phím tắt:** **Ctrl+Alt+J** mở cùng danh sách chọn ngay tại con trỏ (manual flow đang mở đứng đầu, **New manual flow…** ở cuối; dùng phím mũi tên + Enter). Đổi phím ở **Project > Extension**, xem [Project Settings and Hotkeys](VI-Project-Settings-and-Hotkeys).
- **Từ đầu:** **Flow ▾ > New flow…**, rồi **+** để thêm request.

Khi gửi nhiều request cùng lúc, mỗi request thành một step và Corestra tự phân tích, áp các extract/inject rule an toàn (kể cả giá trị từ request trước được dùng lại ở request sau). Xem lại trong **Extract / Inject Rules**. Với request thêm từng cái một, chạy **Flow ▾ > Analyze & apply rules…**; nếu rule mới có thể ghi đè hoặc trùng rule đang có, Corestra liệt kê và hỏi trước.

Chép một flow Flowise cũng chép các child flow mà action **TRIGGER_FLOW** đang bật của nó gọi tới, và trỏ các action đó sang bản manual mới. Child flow bị thiếu được báo lỗi trước khi lưu. Mỗi lần chép tối đa 64 flow, tính cả dependency. Việc chép không gửi traffic và không bật trigger nào.

## Bố cục workspace

- Toolbar: dropdown manual flow, **Flow ▾** (**New flow…**, **Copy from Flowise…**, **Rename…**, **Delete**, **Analyze & apply rules…**), các icon chạy, dropdown **Session** kèm **Reload**, và **Options ▾** (**Rule tool**, **Extra origins**, **Keep variables when changing session**).
- Bên trái: danh sách request với **Run progress** và **+**. Chuột phải một request để có **Rename…**, **Duplicate**, **Enable/Disable**, **Send via** và **Delete…**. Kéo dòng để đổi thứ tự; nháy đúp vào tên để đổi tên trực tiếp (Enter hoặc bấm ra ngoài để lưu, Esc để huỷ).
- Bên phải: **Target origin**, **Send via**, **Save**, editor request và vùng xem response; bên dưới là các tab **Variables**, **Extract / Inject Rules**, **Conditions & Actions**.
- Nút chuyển **Editor / Flow Log** phía trên vùng bên phải để chuyển giữa chế độ sửa và log chạy.

## Sửa request

1. Chọn một request. **Target origin** là nơi Corestra thực sự kết nối, ví dụ `https://app.example.com:443`. Sửa header `Host:` không đổi target. Phải đúng dạng `scheme://host:port`, không có placeholder.
2. Sửa method, path, header và body trong editor request. Vùng response bên phải chỉ đọc.
3. Bấm **Save** để lưu method, path, header, body và target vào manual flow mà không gửi. Chuyển request hoặc flow, hay bấm nút Run, cũng tự lưu. Nếu request hoặc target không hợp lệ, việc chuyển bị chặn để không mất nội dung đang sửa.

Nội dung request là một template: placeholder `{{name}}` chỉ được thay khi chạy. Request dùng mô hình HTTP/1.1 của flow, không phải editor raw socket; phiên bản trong request line được chuẩn hoá và `Content-Length` được tính lại. **Send via** (theo từng request) ghi đè send mode của project.

## Placeholder và transform

```http
POST /api/items/{{objectId|urlEncode}} HTTP/1.1
Host: app.example.com
Authorization: Bearer {{auth.accessToken}}
Content-Type: application/json

{"processor":"{{processorId|jsonEscape}}","amount":"{{amount|jsonEscape}}"}
```

| Cú pháp | Kết quả |
| --- | --- |
| `{{token}}` | giá trị của biến `token` |
| `{{id\|urlEncode}}` | chỉ encode giá trị này |
| `{{name\|trim\|lowercase}}` | transform áp dụng từ trái sang phải |
| `{{token\|prefix:Bearer }}` | thêm `Bearer ` (giữ khoảng trắng cuối) |
| `{{value\|jsonEscape}}` | escape cho chuỗi JSON, không thêm dấu nháy |
| `{{totp:otpSecret}}` | mã TOTP hiện tại, tính lúc gửi từ secret trong biến `otpSecret` |
| `\{{literal}}` | gửi nguyên văn `{{literal}}` |

- Tên biến phân biệt hoa thường. Không đặt khoảng trắng trong placeholder dùng ở path hoặc query.
- Giá trị được thay **một lần**: giá trị chứa `{{other}}` không được render lần nữa.
- Biến không tồn tại hoặc transform lỗi sẽ dừng request, kể cả khi step đặt continue on error. Biến có giá trị rỗng thì được phép (để chủ ý test trường rỗng).
- Không có gì được tự encode. Bạn quyết định chỗ nào dùng `urlEncode` / `jsonEscape` và chỗ nào gửi giá trị thô.
- `|` là dấu tách transform, nên regex có `|` hoặc argument phức tạp nên đặt ở extractor hoặc retained inject rule, không viết inline. Danh sách transform đầy đủ: [Flowise Values and Transforms](VI-Flowise-Values-and-Transforms).

## Ví dụ xuyên suốt: huỷ đơn hàng rồi phát lại bằng Bob

Flow chép từ Flowise, hai request trên `app.example.com`:

```http
GET /api/orders HTTP/1.1
Host: app.example.com
```

có extractor `orderId` = JSON path `$.orders[0].id`, và

```http
POST /api/orders/{{orderId}}/cancel HTTP/1.1
Host: app.example.com
Content-Type: application/json

{"reason":"{{reason|jsonEscape}}"}
```

1. **Session**: chọn `Use: Alice`.
2. Tab **Variables**: chuột phải **Add variable**, key `reason`, value `test`.
3. Chọn request 1, bấm **Run the selected request**. Response hiện ra và `orderId` xuất hiện trong **Variables**.
4. Chọn request 2 và chạy. Dòng chuyển xanh lá với status `200`.
5. Muốn thử đơn khác, sửa `orderId` trong **Variables**, hoặc thay `{{orderId}}` trong path bằng một id cố định, rồi chạy lại request 2. Không cần sửa rule nào.
6. Kiểm tra phân quyền: mở **Options ▾**, tick **Keep variables when changing session**, đặt **Session** thành `Use: Bob`, chọn request 2 rồi chạy. `orderId` của Alice giờ được gửi bằng session của Bob. `200` ở đây đáng điều tra; `403`/`404` là từ chối như mong đợi.

## Variables

Tab **Variables** chứa giá trị runtime của manual flow hiện tại.

- Chuột phải: **Add variable**, **Copy placeholder** (Ctrl+C copy `{{key}}`), **Copy value** (Ctrl+Shift+C), **Remove**, **Clear all…**. Khi đang sửa một ô, Ctrl+C copy phần chữ đang bôi đen như bình thường.
- **Auth profile** / **Data profile** (đầu tab): chọn profile đang bật để nạp các giá trị `credentials.*`, `auth.*`, `auth.header.*`, `auth.cookie.*` và `data.*`. Đây là nạp giá trị đã lưu, không tự đăng nhập. Data profile chỉ hiện nếu không có owner hoặc thuộc Auth profile đang chọn. Đổi profile sẽ thay các key do profile cũ nạp và giữ các dòng bạn tự thêm. Lựa chọn được nhớ theo từng manual flow (chỉ lưu ID profile) và nạp lại sau **Reset runtime**; profile đã xoá hoặc tắt hiện `(missing)` / `(disabled)`.
- **Earlier steps extract:** dưới bảng liệt kê các biến mà step trước đang bật sẽ extract nhưng chưa có dòng. Gõ thẳng `{{name}}`, hoặc thêm dòng cùng key để đặt giá trị thử.

Extractor cập nhật **Variables** sau mỗi lần chạy, và bạn có thể sửa giá trị trước lần chạy tiếp theo. Mỗi manual flow có biến runtime riêng; muốn giữ một biến thể độc lập, hãy chép sang manual flow khác.

## Chạy

Các nút chạy là icon trên toolbar (rê chuột để xem tooltip):

| Nút (tooltip) | Hành vi |
| --- | --- |
| **Run the selected request** | Chỉ chạy request đang chọn, kể cả khi nó đang tắt. **Conditions & Actions** của nó **không** chạy, nên không có retry hay child flow bất ngờ. Extract vẫn cập nhật biến. |
| **Run from the selected request to the end** | Chạy các step đang bật từ step đang chọn tới cuối, dùng biến hiện có. Conditions & Actions có chạy. |
| **Run all requests** | Chạy mọi step đang bật từ đầu, dùng biến hiện có. Conditions & Actions có chạy. |
| **Stop the run** (đỏ) | Dừng trước lần gửi tiếp theo và đóng prompt đang chờ. Request đã gửi hoặc login đang chờ network thì không thu hồi được. |
| **Reset runtime** | Xoá biến, session binding và tiến trình của manual flow này. Template và rule được giữ. |

**Run all requests** không tự xoá biến trước: dùng **Reset runtime** nếu muốn bắt đầu sạch. Mỗi lượt chạy dùng snapshot của manual flow lúc bắt đầu; chỉnh sửa trong lúc chạy có hiệu lực ở lượt sau. Mỗi lúc chỉ có một lượt chạy manual. Child flow vẫn tuân theo giới hạn cycle và retry của engine.

### Run progress

| Màu / nhãn | Ý nghĩa |
| --- | --- |
| Vàng, **Running** | Đang chuẩn bị hoặc thực thi (render, inject, chờ auth/input, gửi, extract). Lần retry hiện `Running #2`. |
| Xanh lá, **Done** | Step đã chạy xong. HTTP status hiện cạnh tên (`200`, `302`, `403`; `—` nếu không có response). |
| Đỏ, **Failed** | Lỗi thực thi, ví dụ thiếu biến hoặc gửi thất bại. Lỗi đầy đủ ở tooltip và **Flow Log**. |
| Xám, **Not run** | Chưa tới lượt trong lần chạy này. |
| Xám, **Skipped / Stopped** | Đang tắt hoặc nằm ngoài đoạn được chọn, hoặc bị dừng. |

Phần đầu danh sách hiện số done / tổng của lượt chạy. **Done** nghĩa là step đã chạy, không có nghĩa test đạt hay session hợp lệ: `302` hay `4xx` vẫn cần bạn xem lại. Tiến trình được giữ theo từng manual flow trong RAM, bị xoá bởi **Reset runtime**, và dòng đang chạy được cuộn vào tầm nhìn mà không đổi request đang chọn hay nội dung chưa lưu.

### Flow Log

Bấm **Flow Log** ở nút chuyển **Editor / Flow Log** để log chiếm toàn bộ chiều cao. Bảng liệt kê từng lần chạy step (request thực sự đã gửi sau khi render và session injection, response, status và lỗi); vùng xem message ở bên dưới. **Side by side** / **Stacked** đổi cách bố trí vùng xem. Mặc định chỉ hiện flow hiện tại; tick **All flows (incl. child flows)** để xem cả child flow. **Filter:** tìm theo tên flow, tên request, request line, step ID, HTTP status và lỗi. "Completed" nghĩa là lượt chạy đã kết thúc; "Completed with failed steps" xảy ra khi dùng continue-on-error. Log giữ tối đa 1.000 step / 32 MiB; entry cũ bị loại. Bấm **Editor** để quay lại, nội dung đang sửa vẫn giữ nguyên.

## Chọn session

Dropdown **Session** quyết định cách áp dụng Session Handler. Session injection luôn chạy cuối cùng:

```text
template {{variables}} -> retained inject rules -> session injection -> send -> extract
```

| Tuỳ chọn | Hành vi |
| --- | --- |
| **Session Handler scope / selection** (mặc định) | Mỗi request sau khi render đi qua Session Handler như live traffic: scope, policy login/refresh, provider và local injection, response extraction. Nếu popup **Send with session…** của project áp dụng, bạn chọn một lần và session đó được giữ cho phần còn lại của runtime. Nếu không, scope được xét theo từng request: header chọn session chỉ có ở request 1 không được chép sang request 2. |
| **Ask once for this runtime** | Hỏi ở request đầu tiên nên dùng session nào đang có (không cần header chọn session). Chỉ liệt kê session đang bật, chưa hết hạn và có đủ injection rule cho **Rule tool**; chạy **Run Auth Now** trước nếu chưa có session. Giữ tới khi **Reset runtime** hoặc đổi tuỳ chọn session. |
| **Use:** *tên profile* | Ghim một Session profile đang bật cho mọi request trong runtime, kể cả child flow và các lần **Run the selected request** sau đó. Đích được giới hạn ở origin của request đầu tiên; thêm origin khác ở **Options ▾ > Extra origins** (origin chính xác, cách nhau dấu phẩy). |
| **No session injection** | Không áp dụng Session Handler. Biến và retained inject rule vẫn áp dụng, và `Cookie`/`Authorization` viết sẵn trong template vẫn được gửi: hãy xoá chúng khi test ẩn danh. |

- **Rule tool** (mặc định `REPEATER`): loại tool mà filter của rule Session Handler nhìn thấy cho các lần gửi manual. Nó không gửi gì sang tab Repeater. Chọn `PROXY`, `SCANNER` hoặc `INTRUDER` để khớp filter khác.
- Đổi **Session** hoặc **Rule tool** sẽ xoá runtime để bạn không gửi giá trị của actor này bằng session của actor khác. Muốn làm vậy có chủ ý (test IDOR), tick **Keep variables when changing session** trước. Session binding vẫn bị xoá.
- Các chế độ ghim (**Ask once**, **Use:**) cần injection rule kiểu ghi đè và áp dụng lặp lại an toàn: Header, Cookie, Query, Form, JSON, Raw Body Replace. Regex và Raw Body Append không dùng được cho session injection khi ghim.
- Runtime đã ghim sẽ dừng khi session hết hạn, profile/actor/provider bị tắt, login/refresh đổi session, hoặc token/cookie thay đổi. **Reset runtime** rồi chạy lại các step lấy dữ liệu theo session. Keep-alive chỉ kéo dài TTL thì không làm dừng.
- Response extraction của Session Handler có thể cập nhật state chung của profile như traffic thường. Biến của manual flow là riêng, không tự đồng bộ từ `auth.*`: hãy nạp Auth profile hoặc extract đúng key cần dùng.

## Inject rule sau khi chép

Khi chép từ Flowise, các inject rule an toàn trở thành một phần nội dung request:

| Inject rule trong Flowise | Trở thành trong request manual |
| --- | --- |
| Header `Authorization`, template `Bearer {{token}}` | `Authorization: Bearer {{token}}` |
| Cookie `token` từ biến `token` | `Cookie: token={{token}}` |
| Query/Form `id` từ biến `objectId` | `id={{objectId\|urlEncode}}` |
| JSON path `token` từ biến `token` | `"token":"{{token\|jsonEscape}}"` |
| Raw Body Replace từ biến `payload` | `{{payload}}` trong body |
| Giá trị static | áp dụng ngay vào bản sao |

Transform của giá trị VARIABLE được giữ trong placeholder khi biểu diễn được. Phần query không liên quan giữ nguyên.

Regex replacement, interactive input, template có transform phức tạp và các thay đổi khác không chuyển an toàn được sẽ ở lại dưới dạng rule **retained** trong **Extract / Inject Rules**; các rule phía sau chúng cũng vậy, để giữ đúng thứ tự. Một hộp thoại liệt kê chúng sau khi chép. Retained rule chạy **sau** template và có thể ghi đè nội dung bạn gõ.

Muốn tạm ngưng retained rule, bỏ tick **Apply inject rules for this request** trong **Extract / Inject Rules**; tick lại để chạy các rule có **Enabled** đang bật. Checkbox không đổi Enabled của từng rule, không dừng template inline, extractor hay session injection, được lưu theo từng request trong manual flow (giữ khi duplicate, export/import và mở lại project), và bị khoá trong lúc chạy. Request mới và project cũ mặc định áp dụng inject rule.

## Gợi ý extractor từ response

Có trong cả Flowise và Manual Testing:

1. Chọn request đang hiển thị response (trong Manual Testing, chạy nó trước).
2. Trong **Extract / Inject Rules**, bấm **Auto extract** (hoặc chuột phải bảng extract, **Auto-extract from response…**). Chỉ response được phân tích; không gửi gì.
3. Hộp thoại **Auto extract — response only** liệt kê cookie (mỗi `Set-Cookie` một dòng), header, status code, giá trị JSON và body text. Header về cache, CDN và chính sách trình duyệt bị ẩn.
4. Tick **Use** ở các field cần lấy, xem **Sample value**, đổi tên biến. **Select all** / **Clear selection** giúp chọn nhanh.
5. **Apply selected** tạo các extract rule bình thường cho request đó.

JSON lồng nhau dùng selector như `pointer:/data/items/0/id`. Nguồn đã có rule sẽ bị bỏ qua. Khi có nhiều header/cookie cùng tên, giá trị đầu tiên được hiển thị, đúng như lúc chạy. Phân tích giới hạn 500 gợi ý, 2.000 JSON node, độ sâu 32 và 1 Mi ký tự JSON. Chi tiết về selector: [Flowise Extract and Inject](VI-Flowise-Extract-and-Inject).

## Response binary

Body response binary được extract từ byte gốc. Giữ một rule như **Response > Raw body > base64Encode** vào `image`, rồi dùng ở request sau:

```json
{"image":"data:image/png;base64,{{image}}"}
```

Không chuyển response binary qua `bodyToString` trước khi base64. Xem [Flowise Values and Transforms](VI-Flowise-Values-and-Transforms).

## Giới hạn và lưu ý

- Được lưu trong Burp project (tách khỏi flow Flowise) và trong export/import project: manual flow, template request, rule, thứ tự step, override send mode và checkbox inject rule. Export sanitized / exclude-secrets cũng áp dụng cho manual flow.
- Chỉ trong RAM (mất khi reload): biến, session binding, tiến trình chạy và Flow Log.
- **Clean Burp Project Data** xoá cả manual flow. Dọn dẹp và import bị chặn khi đang có lượt chạy manual.
- Thiếu biến sẽ dừng request trước khi gửi, kể cả khi có continue on error.
- Đổi session sẽ xoá biến trừ khi tick **Keep variables when changing session**.
- TTL cục bộ và dấu phiên không chứng minh server vẫn chấp nhận session; hãy xem response.

## Xem thêm

- [Flowise Flows and Steps](VI-Flowise-Flows-and-Steps)
- [Flowise Extract and Inject](VI-Flowise-Extract-and-Inject)
- [Flowise Values and Transforms](VI-Flowise-Values-and-Transforms)
- [Flowise Conditions and Errors](VI-Flowise-Conditions-and-Errors)
- [Session Handler](VI-Session-Handler) và [Choosing a Session](VI-Choosing-a-Session)
- [Project Settings and Hotkeys](VI-Project-Settings-and-Hotkeys)
