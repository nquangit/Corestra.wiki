[English](Manual-Testing) · **Tiếng Việt**

# Manual Testing

**Manual Testing** là workspace bên cạnh Flowise để thử tay một flow nhiều bước. Bạn chép một flow (hoặc capture request) vào một **manual flow** riêng, sửa request trực tiếp với placeholder `{{variable}}`, chạy một request hoặc một đoạn, đổi biến giữa các lần chạy, và chọn session cho từng lượt chạy. Không có gì được gửi cho tới khi bạn bấm nút Run, và flow gốc trong Flowise không bao giờ bị sửa.

## Trước khi bắt đầu

- Nắm cơ bản về flow và step: [Flowise Flows and Steps](VI-Flowise-Flows-and-Steps).
- Muốn dùng session (Alice, Bob, Admin) cần có profile trong Session Handler: [Session Handler](VI-Session-Handler) và [Choosing a Session](VI-Choosing-a-Session).
- Manual flow là bản sao riêng với ID riêng. Nó được lưu trong Burp project nhưng không bao giờ được dùng làm flow login, scheduler hay auto-trigger của Flowise.

## Đưa request vào Manual Testing

Chọn một cách:

- **Từ flow Flowise:** trong **Flowise**, chuột phải vào tab của flow, chọn **Copy to Manual Testing** (lấy đúng tab bạn chuột phải, kể cả khi đang chọn tab khác). Hoặc trong **Manual Testing** bấm tab **+** > **Copy from Flowise…** rồi chọn flow nguồn.
- **Cả một group Flowise:** tab **+** > **Copy Flowise group…**, hoặc trong Flowise chuột phải nhãn group > **Copy group to Manual Testing**. Mọi flow của group (kèm các flow chúng trigger, chép một lần) vào một group Manual Testing mới.
- **Từ Proxy, Repeater hoặc Logger:** chọn một hoặc nhiều request, chuột phải **Corestra > Send to Manual Testing**, rồi chọn manual flow có sẵn hoặc **New manual flow…** (hỏi tên; mặc định `METHOD /path`). Khi chọn nhiều request, **One flow per request, in a new group…** tạo mỗi request một manual flow, tất cả trong một group mới do bạn đặt tên.
- **Phím tắt:** **Ctrl+Alt+J** mở cùng danh sách chọn ngay tại con trỏ (manual flow đang mở đứng đầu, **New manual flow…** ở cuối; dùng phím mũi tên + Enter). Đổi phím ở **Project > Extension**, xem [Project Settings and Hotkeys](VI-Project-Settings-and-Hotkeys).
- **Từ đầu:** tab **+** > **New flow…** (khi chưa có flow nào, thẻ khởi đầu có cùng ba lựa chọn), rồi chuột phải danh sách request > **Add request**.

Khi gửi nhiều request cùng lúc, mỗi request thành một step và Corestra tự phân tích, áp các extract/inject rule an toàn (kể cả giá trị từ request trước được dùng lại ở request sau, và [hidden field của form cùng tham số của redirect](VI-Flowise-Extract-and-Inject#form-html-và-redirect)). Xem lại trong tab **Rules**. Với request thêm từng cái một, chuột phải tab flow → **Analyze & apply rules…**; nếu rule mới có thể ghi đè hoặc trùng rule đang có, Corestra liệt kê và hỏi trước.

Chép một flow Flowise cũng chép các child flow mà action **TRIGGER_FLOW** đang bật của nó gọi tới, và trỏ các action đó sang bản manual mới. Child flow bị thiếu được báo lỗi trước khi lưu. Mỗi lần chép tối đa 64 flow, tính cả dependency. Việc chép không gửi traffic và không bật trigger nào.

## Bố cục workspace

- Toolbar: hai nút tách đôi (**▶ Run ▾** và **⏩ Run all ▾**, xem [Chạy](#chạy)), mỗi actor một chip (xem [Nhiều actor](#nhiều-actor-lanes)) và **⋯** (**Undo** cho actor vừa xoá, **Render**, **Reset runtime…**, **Send via**, **Options…**: **Rule tool**, **Extra origins**, **Keep variables when changing session**, **Breakpoint opens on**). Cài đặt khác mặc định hiện thành chip.
- Tab flow (phía trên): mỗi manual flow một tab, giống Flowise. Bấm để mở, nháy đúp để đổi tên, kéo để sắp xếp; chuột phải có **Rename…**, **Duplicate** (gồm cả nội dung editor chưa lưu; biến runtime và session binding không được copy), **Add to group ▸** / **Remove from group**, **Analyze & apply rules…** và **Delete…**. Group dùng như Flowise (nhãn màu, thu gọn, **Add flow…**, **Duplicate group**, **Rename…**, **Ungroup**), lưu trong project. Chấm trên tab là kết quả lần chạy gần nhất trong phiên (xanh lá xong, đỏ lỗi, vàng đang chạy, xám chưa chạy/đã dừng). **Ctrl+Alt+P** ở bất kỳ đâu trong tab mở bộ chuyển flow nhanh. Khi đang chạy, không chuyển hay sửa flow khác được: tab tự quay lại và thanh trạng thái báo lý do.
- Cột trái (420 px): danh sách request ở trên, có **Run progress**; dòng **⚙ Flow settings** ghim ở đầu danh sách chứa rule dùng chung và biến mặc định của flow (xem [Rule dùng chung và biến mặc định](#rule-dùng-chung-và-biến-mặc-định)). Chuột phải một request để có **Add request**, **Rename…**, **Duplicate**, **Enable/Disable**, **Toggle breakpoint**, **Promote to Access Testing…** và **Delete…**. Kéo dòng để đổi thứ tự; nháy đúp vào tên để đổi tên trực tiếp (Enter hoặc bấm ra ngoài để lưu, Esc để huỷ). Bên dưới danh sách là các tab **Variables** và **Rules** (tab đang mở được nhớ theo flow); **If/Then** (badge = số rule đang bật; sửa rule trên cùng trang thẻ inline như Flowise, xem [Condition và lỗi](VI-Flowise-Conditions-and-Errors)) và **Compare** nằm trên thanh icon ở mép phải. ⤢ phóng to, ▾ hoặc **Ctrl+Alt+D** thu gọn, **«** ẩn cả cột, ⧉ đưa các tab cùng **If/Then** ra cửa sổ riêng (`Corestra · Manual · flow › Step n: tên`; **Bring back** hoặc đóng cửa sổ để gắn lại). Xem [Workspace](VI-Workspace).
- Bên phải, hết chiều cao: editor request và vùng xem response, mỗi bên có dropdown chọn nội dung (Template / Rendered / Response, xem [Request đã render](#request-đã-render)); nút **Target…** phía trên editor request.
- Nút chuyển **Editor / Flow Log** phía trên vùng bên phải để chuyển giữa chế độ sửa và log chạy; **Send via** nằm ở đầu phải dải này, giống Flowise.

## Sửa request

1. Chọn một request. Bấm **Target…** (góc phải phía trên editor request; rê chuột để xem giá trị hiện tại) để đặt **Target origin**, nơi Corestra thực sự kết nối, ví dụ `https://app.example.com:443`. Sửa header `Host:` không đổi target. Phải đúng dạng `scheme://host:port`, không có placeholder. [Target rule](VI-Flowise-Target-Rules) của Flowise không áp ở đây; flow copy từ Flowise sẽ bỏ chúng.
2. Sửa method, path, header và body trong editor request. Vùng response bên phải chỉ đọc.
3. Không có nút Save. Method, path, header và body được tự lưu vào manual flow khi bạn rời editor request, chuyển request hoặc flow, hay bấm Run; target được lưu khi bấm OK ở hộp **Target…**; **Ctrl+S** lưu ngay. Lưu không bao giờ gửi request. Template không parse được thì báo ở status bar và không lưu; việc chuyển request/flow bị chặn để không mất nội dung đang sửa.

Nội dung request là một template: placeholder `{{name}}` chỉ được thay khi chạy. Request dùng mô hình HTTP/1.1 của flow, không phải editor raw socket; phiên bản trong request line được chuẩn hoá và `Content-Length` được tính lại. **Send via** (theo từng request: `default` = theo Project settings, hoặc Standard / Proxy Pipeline) ghi đè send mode của project.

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

1. Nháy đúp chip actor trên toolbar, đặt session là `Alice`.
2. Tab **Variables**: chuột phải **Add variable**, key `reason`, value `test`.
3. Chọn request 1, bấm **Run the selected request**. Response hiện ra và `orderId` xuất hiện trong **Variables**.
4. Chọn request 2 và chạy. Dòng chuyển xanh lá với status `200`.
5. Muốn thử đơn khác, sửa `orderId` trong **Variables**, hoặc thay `{{orderId}}` trong path bằng một id cố định, rồi chạy lại request 2. Không cần sửa rule nào.
6. Kiểm tra phân quyền: mở **⋯ › Options…**, tick **Keep variables when changing session**, nháy đúp chip actor và đổi session thành `Bob`, chọn request 2 rồi chạy. `orderId` của Alice giờ được gửi bằng session của Bob. `200` ở đây đáng điều tra; `403`/`404` là từ chối như mong đợi.

## Variables

Tab **Variables** chứa giá trị runtime của manual flow hiện tại.

- Chuột phải: **Add variable**, **Copy placeholder** (Ctrl+C copy `{{key}}`), **Copy value** (Ctrl+Shift+C), **Remove**, **Clear all…**. Khi đang sửa một ô, Ctrl+C copy phần chữ đang bôi đen như bình thường.
- **Auth profile** / **Data profile** (nháy đúp chip actor; dòng đầu tab mô tả actor đang chọn): chọn profile đang bật để nạp các giá trị `credentials.*`, `auth.*`, `auth.header.*`, `auth.cookie.*` và `data.*`. Đây là nạp giá trị đã lưu, không tự đăng nhập. Data profile không có owner hoặc thuộc Auth profile đang chọn hiện trước; profile của Auth profile khác hiện sau dạng `— data of <owner>`. Chọn một profile như vậy để gửi `data.*` của actor khác bằng identity của actor này (test chéo actor / IDOR); tooltip chip ghi `(data of <owner>)`. Đổi profile sẽ thay các key do profile cũ nạp và giữ các dòng bạn tự thêm. Lựa chọn được nhớ theo từng actor của từng manual flow (chỉ lưu ID profile và session) và nạp lại sau **Reset runtime**; profile đã xoá hoặc tắt hiện `(missing)` / `(disabled)`.
- **Earlier steps extract:** dưới bảng liệt kê các biến mà step trước đang bật sẽ extract nhưng chưa có dòng. Gõ thẳng `{{name}}`, hoặc thêm dòng cùng key để đặt giá trị thử.
- Biến mặc định trong **⚙ Flow settings** là giá trị khởi đầu của mỗi lần chạy. Giá trị của lane (khác rỗng) thắng biến mặc định, và giá trị extract trong lần chạy thắng cả hai.

Mỗi dòng có badge nguồn (**C** credentials, **A** auth, **D** data, **S** session, **V** biến khác), xếp theo nguồn rồi theo tên. Cột Variable tự rộng theo tên dài nhất (140 px tới 45% bảng) cho tới khi bạn tự kéo. **Filter variables** lọc theo tên hoặc giá trị. Khung bên phải hiện đầy đủ giá trị đang chọn, nguồn, và giải mã payload JWT hoặc JSON. Vạch vàng bên trái đánh dấu giá trị lần chạy vừa rồi đã đổi (tooltip ghi giá trị cũ).

Extractor cập nhật **Variables** sau mỗi lần chạy, và bạn có thể sửa giá trị trước lần chạy tiếp theo. Mỗi manual flow có biến runtime riêng; muốn giữ một biến thể độc lập, hãy chép sang manual flow khác.

## Chạy

Toolbar có hai nút tách đôi. **▶ Run** (cam) chạy request đang chọn; khi đang chạy, nút đổi thành **Stop**, bấm rồi thì hiện **Stopping…** (mờ) tới khi request đang gửi trả về. Nút bỏ qua cú bấm trong 0,7 giây sau khi run kết thúc, để cú Stop bấm trễ không chạy lại. Menu **▾** có **Run selected request** và **Render**; **⋯** có **Reset runtime…** (hỏi trước). **⏩ Run all ▾** chạy một đoạn: chọn **Run all**, **Run from** hoặc **Run to** trong menu để đổi việc nút sẽ chạy (chọn chưa gửi gì, bấm nút mới chạy); nút giữ lựa chọn đó (nhớ giữa các lần mở Burp). Có từ 2 actor thì menu này còn chọn cách chạy actor. Phím tắt luôn gọi đúng hành động của nó, bất kể nút đang hiện gì.

| Nút | Hành vi |
| --- | --- |
| ▶ **Run selected** | Chỉ chạy request đang chọn, kể cả khi nó đang tắt. rule **If/Then** của nó **không** chạy, nên không có retry hay child flow bất ngờ. Extract vẫn cập nhật biến. |
| \|▶ **Run from here** | Chạy các step đang bật từ step đang chọn tới cuối, dùng biến hiện có. Rule If/Then có chạy. |
| ▶\| **Run to here** | Chạy các step đang bật từ request đầu tới request đang chọn, gửi cả request đang chọn. Rule If/Then có chạy. |
| ▶▶ **Run all** | Chạy mọi step đang bật từ đầu, dùng biến hiện có. Rule If/Then có chạy. |
| ■ **Stop** (đỏ) | Dừng trước lần gửi tiếp theo và đóng prompt đang chờ. Request đã gửi hoặc login đang chờ network thì không thu hồi được. |
| **Render** | Gửi các request đang bật trước request đang chọn, rồi render request đang chọn **mà không gửi** (xem bên dưới). |
| **Reset runtime…** (Run ▾) | Hỏi trước, rồi xoá biến, session binding và tiến trình của manual flow này. Template và rule được giữ. |

**Run all** không tự xoá biến trước: dùng **Reset runtime** nếu muốn bắt đầu sạch. Mỗi lượt chạy dùng snapshot của manual flow lúc bắt đầu; chỉnh sửa trong lúc chạy có hiệu lực ở lượt sau. Mỗi lúc chỉ có một lượt chạy manual. Child flow vẫn tuân theo giới hạn cycle và retry của engine.

Trong lúc chạy vẫn bấm chọn được request bất kỳ để xem Template / Rendered / Response, và đổi actor ở ô **Response of**. Kéo thả, bật/tắt, thêm/xoá/đổi tên request, breakpoint, menu chuột phải và đổi flow bị khoá tới khi chạy xong. Danh sách không tự nhảy theo bước đang chạy.

### Request đã render

Mỗi bên editor có dropdown ở góc trên trái chọn nội dung hiển thị:

| Bên trái | Bên phải | Dùng khi |
| --- | --- | --- |
| Template | Response | Mặc định: sửa template và xem response |
| Template | Rendered | So template với request đã render (biến nào ra giá trị nào) |
| Rendered | Response | Xem cặp request thật ↔ response như Repeater |

Rendered chỉ hiện ở một bên: chọn Rendered ở bên này thì bên kia tự trở về Template/Response.

**Rendered** là request gần nhất của actor đang chọn sau khi đã thay mọi `{{biến}}`, chạy inject rule và session injection; chỉ đọc. Nhãn cạnh dropdown cho biết nguồn: `Sent 10:42:07 · 200` (đã gửi) hoặc `Rendered, not sent` (từ **Render**). Đây là bản Corestra đưa cho Burp: header marker `X-Corestra-User` bị bỏ sau đó, và với Proxy Pipeline thì Burp/extension khác có thể sửa thêm, nên bytes cuối cùng xem ở **Logger**. Lựa chọn được nhớ giữa các lần mở Burp; **Ctrl+Alt+L** xoay vòng 3 bố cục trên. Request lớn hơn giới hạn của Flow Log thì không được giữ lại.

### Render mà không gửi

**Render** (**Ctrl+Alt+R**) gửi thật các request đang bật trước request đang chọn (lấy biến từ response như chạy thường), rồi render request đang chọn và dừng; request đó không được gửi. Request đang chọn là request đầu tiên thì render luôn. Biến và session binding được giữ, nên Run request đó ngay sau là chạy tiếp bình thường. Nếu session của actor cần đăng nhập thì việc đăng nhập vẫn có thể xảy ra.

Kết quả hiện ở **Rendered**: nếu chưa bên nào đang hiện Rendered thì ô bên trái tự chuyển sang Rendered; bên nào đã là Rendered thì giữ nguyên. Nếu một request trước đó lỗi hoặc bạn bấm Stop trước khi tới bước render thì view không đổi. Trong danh sách request, bước được render có màu xám, Flow Log ghi `Rendered, not sent`. Giá trị tính lúc gửi (`{{totp:…}}`, `{{runtime.*}}`, timestamp) sẽ khác khi gửi thật sau đó. Render không bao giờ chờ mã TOTP mới và không tiêu cửa sổ mã. Breakpoint vẫn áp dụng; nhiều actor thì mỗi actor render một bản (theo chế độ chạy).

### Phím tắt

Có hiệu lực khi focus đang ở trong tab Manual Testing:

| Phím | Việc |
| --- | --- |
| Ctrl+Enter | Run request đang chọn |
| Ctrl+Shift+Enter | Run từ request đang chọn tới hết |
| Ctrl+Alt+Shift+Enter | Run từ request đầu tới request đang chọn |
| Ctrl+Alt+Enter | Run all |
| Ctrl+Alt+X | Stop |
| Ctrl+Alt+R | Render: gửi các request trước rồi render request đang chọn |
| Ctrl+Alt+L | Đổi bố cục Template / Rendered / Response |
| F9 | Bật/tắt breakpoint ở request đang chọn |
| Ctrl+Alt+← / → | Actor trước / sau |
| Ctrl+S, Ctrl+Alt+P | Lưu, chuyển flow nhanh |

Editor của Burp có thể giữ lại phím mà chính nó dùng; khi đó bấm ra ngoài editor (ví dụ danh sách request) rồi bấm phím.

Khi một request đang chờ mã TOTP mới, status bar đếm ngược số giây và hiện nút **Send now**: bấm để gửi ngay bằng mã hiện tại (server có thể từ chối mã đã dùng).

### Run progress

| Màu / nhãn | Ý nghĩa |
| --- | --- |
| Vàng, **Running** | Đang chuẩn bị hoặc thực thi (render, inject, chờ auth/input, gửi, extract). Lần retry hiện `Running #2`. |
| Xanh lá, **Done** | Step đã chạy xong. HTTP status hiện cạnh tên (`200`, `302`, `403`; `—` nếu không có response). |
| Đỏ, **Failed** | Lỗi thực thi, ví dụ thiếu biến hoặc gửi thất bại. Lỗi đầy đủ ở tooltip và **Flow Log**. |
| Xám, **Not run** | Chưa tới lượt trong lần chạy này. |
| Số trong vòng tròn | Vị trí theo thứ tự chạy; màu theo HTTP status: xanh 2xx, vàng 3xx hoặc đang chạy, đỏ 4xx/5xx hoặc lỗi. |
| Xám, **Skipped / Stopped** | Đang tắt hoặc nằm ngoài đoạn được chọn, hoặc bị dừng. |

Phần đầu danh sách hiện số done / tổng của lượt chạy. **Done** nghĩa là step đã chạy, không có nghĩa test đạt hay session hợp lệ: `302` hay `4xx` vẫn cần bạn xem lại. Tiến trình được giữ theo từng manual flow trong RAM, bị xoá bởi **Reset runtime**, và dòng đang chạy được cuộn vào tầm nhìn mà không đổi request đang chọn hay nội dung chưa lưu. Khi request throttle của project giữ request lại, dòng trạng thái hiện **throttled: N waiting** (xem [Request throttle](VI-Access-Testing-Matrix-and-Results#chạy-plan)).

### Flow Log

Bấm **Flow Log** ở nút chuyển **Editor / Flow Log** để log chiếm toàn bộ chiều cao. Bảng liệt kê từng lần chạy step (request thực sự đã gửi sau khi render và session injection, response, status và lỗi); vùng xem message ở bên dưới. **Side by side** / **Stacked** đổi cách bố trí vùng xem. Mặc định chỉ hiện flow hiện tại; tick **All flows (incl. child flows)** để xem cả child flow. **Filter:** tìm theo tên flow, tên request, request line, step ID, HTTP status và lỗi. "Completed" nghĩa là lượt chạy đã kết thúc; "Completed with failed steps" xảy ra khi dùng continue-on-error. Log giữ tối đa 1.000 step / 32 MiB; entry cũ bị loại. Bấm **Editor** để quay lại, nội dung đang sửa vẫn giữ nguyên.

## Chọn session

Session của từng actor (nháy đúp chip trên toolbar) quyết định cách áp dụng Session Handler. Session injection luôn chạy cuối cùng:

```text
template {{variables}} -> retained inject rules -> CSRF tokens (if on) -> session injection -> send -> extract
```

| Tuỳ chọn | Hành vi |
| --- | --- |
| **default**: Session Handler scope / selection | Mỗi request sau khi render đi qua Session Handler như live traffic: scope, policy login/refresh, provider và local injection, response extraction. Nếu popup **Send with session…** của project áp dụng, bạn chọn một lần và session đó được giữ cho phần còn lại của runtime. Nếu không, scope được xét theo từng request: header chọn session chỉ có ở request 1 không được chép sang request 2. Request ghi tên user mà không profile đang bật nào phục vụ thì [không được gửi](VI-Choosing-a-Session#header-đánh-dấu-x-corestra-user). |
| **ask once** | Ở lần gửi đầu của actor, hộp chọn liệt kê mọi Session profile đang bật (không cần header chọn session). Profile chưa sẵn sàng có ghi chú (expired, not logged in, Auth Profile disabled, injection rule has no value…); session hết hạn nhưng còn giá trị vẫn chọn được và gửi bằng giá trị cuối, các mục còn lại hiện nhưng không chọn được. Corestra không tự login: dùng **Run Auth Now**. Giữ cho actor đó tới khi **Reset** hoặc đổi session. |
| *tên profile* | Ghim một Session profile đang bật cho mọi request trong runtime, kể cả child flow và các lần **Run selected** sau đó. Đích được giới hạn ở origin của request đầu tiên; thêm origin khác ở **⋯ › Options… > Extra origins** (origin chính xác, cách nhau dấu phẩy). |
| **no session** | Không áp dụng Session Handler. Biến và retained inject rule vẫn áp dụng, và `Cookie`/`Authorization` viết sẵn trong template vẫn được gửi: hãy xoá chúng khi test ẩn danh. |

- **Rule tool** (mặc định `REPEATER`): loại tool mà filter của rule Session Handler nhìn thấy cho các lần gửi manual. Nó không gửi gì sang tab Repeater. Chọn `PROXY`, `SCANNER` hoặc `INTRUDER` để khớp filter khác.
- Đổi session của actor hoặc **Rule tool** sẽ xoá runtime để bạn không gửi giá trị của actor này bằng session của actor khác. Muốn làm vậy có chủ ý (test IDOR), tick **Keep variables when changing session** trước. Session binding vẫn bị xoá.
- Các chế độ ghim (**ask once**, tên profile) cần injection rule kiểu ghi đè và áp dụng lặp lại an toàn: Header, Cookie, Query, Form, JSON, Raw Body Replace. Regex và Raw Body Append không dùng được cho session injection khi ghim.
- Runtime đã ghim sẽ dừng khi session hết hạn, profile/actor/provider bị tắt, login/refresh thay session, hoặc state bị sửa bằng tay. Chạy lại vẫn giữ session cũ: dùng **Reset this actor** hoặc **Reset runtime**, rồi chạy lại các step lấy dữ liệu theo session. Token do response xoay trong cùng lần login (**Live extract** của provider) không làm dừng, keep-alive chỉ kéo dài TTL cũng vậy.
- Response extraction của Session Handler có thể cập nhật state chung của profile như traffic thường. Biến của manual flow là riêng, không tự đồng bộ từ `auth.*`: hãy nạp Auth profile hoặc extract đúng key cần dùng.
- **CSRF token**: khi Auth Provider của actor bật **Keep CSRF tokens fresh**, chạy step tải trang trước, rồi chạy step gửi form; không cần extractor. Trang mở trong live traffic bằng cùng Session profile cũng được tính. Token được điền sau biến và retained inject rule, trước session, nên cũng thay giá trị đến từ bảng **Variables**. Response của step có header `X-Corestra-Csrf` khi token được thay, được giữ hoặc chưa biết. Muốn gửi token sai, thêm `X-Corestra-Csrf: keep` vào request, hoặc sửa token trong tab **Request** hay **Body** tại [breakpoint](#breakpoint-và-đổi-giá-trị-giữa-các-actor); sửa trong tab **Variables** vẫn bị thay. Không áp dụng với **no session**. Xem [CSRF token](VI-Session-Handler#csrf-token).

## Nhiều actor (lanes)

Toolbar có một chip cho mỗi actor, sau nhóm nút chạy: chấm màu, tên, session (**default**, **ask once**, **no session** hoặc tên Session profile) và sau lần chạy là ô tổng kết như `3✓ 1✗` (`2/5` khi đang chạy; đỏ khi có request lỗi, xanh khi xong hết). Chip đang chọn có tên in đậm và thanh màu cam ở mép dưới. Nhiều actor thì chip tự xuống dòng. Flow chỉ có một actor chạy y như trước.

1. Bấm **＋** để thêm actor (tối đa 8). Khi còn nhiều Auth Profile chưa dùng, **＋** mở menu: các Auth Profile trước, rồi profile **Anonymous - <provider>** của từng provider (gửi request đã bỏ auth), cuối cùng **Actor without Auth Profile**. Actor đặt tên theo Auth Profile (không có thì A1, A2…) và dùng Session profile liên kết của nó. Trên flow chưa đụng tới (chỉ có actor mặc định A1, chưa chạy), lần **＋** đầu tiên thay A1. Nếu Session profile liên kết đang tắt, Corestra hỏi **Enable & use** (bật rồi dùng) hoặc **Add, strip captured identity**, vì actor không có session riêng sẽ gửi kèm cookie của người đã capture request.
2. Nháy đúp chip (hoặc Enter, hoặc chuột phải → **Edit actor…**) để đặt tên, Auth Profile, Data Profile, session và **Strip captured identity** (bỏ header Authorization, tham số token trong query, cookie kiểu session và [cookie đăng nhập của nền tảng](VI-Session-Handler#strip-captured-identity) của request đã capture trước khi áp session của actor; cookie CSRF, cookie khác và token trong body mà chính lần chạy này vừa lấy được thì giữ nguyên). Mỗi actor phải có session riêng: hai actor không được cùng dùng default/ask once hoặc cùng một Session profile (tính cả [session đang bind](VI-Session-Handler)). Actor mới bị trùng session sẽ bắt đầu với **no session** và bật strip captured identity cho tới khi bạn chọn.
3. Chuột phải chip: **Duplicate actor**, **Reset this actor** (chỉ xoá runtime của actor đó). Bấm **×** trên chip hoặc phím Delete để xoá actor (**⋯ › Undo** đưa lại cả biến, session và response). **Reset runtime…** trong menu **⋯** xoá runtime của mọi actor.
4. Từ hai actor trở lên có ô chọn chế độ chạy: **All actors · one by one**, **All actors · in parallel**, **Selected actor only**. Mỗi actor chạy trọn đoạn đã chọn; Stop huỷ mọi actor.
5. Bấm chip để xem biến của actor đó; **Response of** đổi response đang xem; dòng request (màu nền, trạng thái, mã HTTP) luôn theo **actor đang chọn**, bấm chip khác là đổi theo; dưới mỗi request có một dòng pill cho mọi actor (màu, tên khi đủ chỗ, mã HTTP, hoặc `✗` lỗi / `…` đang chạy / `—` chưa chạy; pill của actor đang chọn được tô đậm; rê chuột xem chi tiết; từ 4 actor pill xếp 2 dòng, vẫn không đủ chỗ thì bỏ tên rồi gom phần còn lại vào `+N`); chấm của flow ở ngăn Flows là actor tệ nhất; Flow Log có bộ lọc actor.
6. **Copy variables to ▾** chép biến dữ liệu sang actor khác, không chép `credentials.*` / `auth.*`.
7. Chuột phải request → **Test as the other actors** (hoặc chuột phải một ô trong Compare → **Test this step as the other actors**): cho mọi actor khác mượn biến dữ liệu của actor đang chọn chỉ trong lần gửi đó, chạy request cho mọi actor rồi mở Compare. Gửi xong, mỗi actor có lại biến riêng của mình (v0.56.0).

Ví dụ IDOR nhanh: actor Alice chạy để tạo hoặc lấy `orderId`, chuột phải request đọc order → **Test as the other actors**, rồi xem Compare. Corestra không tự kết luận lỗ hổng; bạn tự đánh giá.

Hai actor dùng chung một TOTP secret sẽ chờ mã mới của nhau (khoảng 30 giây).

### Breakpoint và đổi giá trị giữa các actor

1. Bấm chấm nhỏ bên trái request (hoặc chuột phải → **Toggle breakpoint**, hoặc **F9**) để dừng **trước** request đó. Breakpoint chỉ tồn tại khi Burp đang chạy; **Clear all breakpoints** xoá hết.
2. Chạy như bình thường. Tới breakpoint, mọi actor dừng và hộp thoại hiện các biến request kế tiếp dùng (lọc: chỉ biến được dùng, có/không `auth.*`), mỗi actor một cột (từ 3 actor trở lên thì chọn cặp trái/phải ở header).
3. **→** / **←** chép một giá trị sang actor kia, **⇄** đổi chỗ một giá trị, **⇄ Swap all** đổi tất cả giá trị đang hiện. Có thể sửa trực tiếp; ô đã đổi được tô màu; **Undo changes** trả lại như cũ.
4. **Swap sessions**: hai actor dùng session của nhau cho phần còn lại của lần chạy (Bob cầm session của Alice mà giữ biến của Bob).
5. Tab **Request**: request kế tiếp của cặp actor trái/phải, đặt cạnh nhau trong editor HTTP của Burp (cặp chọn ở header như tab Variables; 1 actor thì một editor). Request được dựng (biến, inject rule, session) khi mở tab, không gửi gì. Không sửa tay: lúc Continue request được dựng lại nên mã TOTP, nonce, chữ ký luôn mới; đổi biến/session thì tab dựng lại. Đã sửa tay (dòng trạng thái "● Edited"): Continue gửi **đúng bản đó** cho actor đó, không áp lại biến, inject rule và session (rule AWS SigV4 vẫn ký lại); sửa header Host không đổi nơi kết nối (theo **Target…**). **↺ Re-render** bỏ phần sửa tay. Chỉ áp cho lần gửi này, template không đổi, không mang sang Promote; Skip/Stop bỏ phần sửa.
   Tab **Body**: chỉ phần body của request đó, trong raw editor của Burp (request không có body thì ô rỗng; gõ vào là thêm body). Đây vẫn là cùng một request với tab Request: sửa body là sửa request (hiện "● Edited"), hai tab thấy cùng nội dung, Continue gửi đúng bản đó và Content-Length được tính lại theo body mới.
   Dialog mở ở tab nào: **⋯ › Options… → Breakpoint opens on** — Variables (mặc định), Request, Body, hoặc *Last used* (tab bạn để mở ở lần dừng trước). Đây là tuỳ chọn người dùng, áp cho mọi project.
6. **Keep running** (từ 2 actor): bỏ tick actor không cần chạy tiếp. Khi bấm **Continue** hoặc **Skip step**, actor đó dừng luôn trước request này: không gửi thêm gì trong lần chạy đó và không hiện ở các breakpoint sau. Biến và response đã có vẫn giữ; lần Run sau actor chạy lại bình thường. Vẫn chép được giá trị hoặc đổi session từ actor sắp dừng sang actor chạy tiếp.
7. **Continue** gửi request kế tiếp, **Skip step** bỏ qua request đó cho mọi actor còn tick, **Stop** dừng tất cả, không gửi thêm.

Ví dụ: Alice và Bob cùng tạo order tới bước 2; đặt breakpoint ở `GET /orders/{{orderId}}`; trong hộp thoại bấm **⇄** ở hàng `orderId`, rồi Continue; mỗi actor đọc order của người kia và bạn so sánh response.

Một actor thì breakpoint chỉ để sửa biến trước khi gửi. Retry/jump không vượt qua breakpoint. Các lần swap đã xác nhận được nhớ cho **Promote to Access Testing**.

### So sánh actor và đưa sang Access Testing

- View **Compare** (thanh icon mép phải, khi đang ở Manual Testing) hiện mọi actor cùng lúc: mỗi hàng là một request, mỗi cột là một actor (kèm giờ chạy gần nhất). Ô hiện `status · kích thước · nhóm`: các actor cùng chữ cái nhận cùng status và body (sau ignore rules); actor **Reference** luôn là A. Ô 3xx hiện đích redirect. Với request GraphQL, cột step còn ghi tên operation (`POST /graphql · mutation UpdateUser`), và phần chi tiết cặp cho biết hai actor có gửi cùng operation GraphQL không (identical/differs).
- **⚑n**: có n giá trị của actor Reference (biến của nó và các định danh trong response của chính nó) xuất hiện trong response của actor kia. Giá trị mà actor kia tự gửi trong request (chỉ là echo) không được đếm, hiện màu xám ở phần chi tiết.
- **A\***: giống A chỉ vì ignore rule đã bỏ qua phần khác nhau. Ô không có response ghi lý do, ví dụ `not sent: csrf missing`.
- Bấm một ô để xem chi tiết cặp Reference ↔ actor đó: tóm tắt (status, kích thước, thời gian, số field), diff JSON theo field (Changed / Same / Ignored; mảng ghép theo `id`/`uuid` nếu có), header, các giá trị bị lộ và vị trí, và Authorization / cookie session / token param của hai request **khác nhau hay giống nhau**, để bắt trường hợp actor vẫn mang session của actor khác (dương tính giả).
- **Ignore rules…** (theo project): các field hay thay đổi có sẵn (`*At`, timestamp, requestId/traceId/nonce, csrf, iat/exp/jti; Date, ETag, Set-Cookie, X-Request-Id, Content-Length) và rule của bạn (JSON key, JSON path, header, regex body), kèm số lần khớp. Field bị bỏ qua vẫn hiện (gạch ngang), chỉ không tính khi xếp nhóm.
- Chuột phải ô: so với actor khác, gửi response của mọi actor ở step đó sang Burp Comparer, bỏ qua một JSON path, promote.
- **Your mark** (— / Vulnerable / OK / Note) và ghi chú là đánh giá của bạn, lưu trong project. **Export summary…** xuất Markdown (ma trận, mark, ghi chú, giá trị bị lộ) chứa giá trị raw. Corestra không tự kết luận.
- Muốn kiểm thử lặp lại, chuột phải request (hoặc ô trong Compare) → **Promote to Access Testing…**:
  1. Chọn kết quả mong đợi cho từng actor (mặc định REVIEW).
  2. Map các biến chỉ có ở Manual (ví dụ giá trị bạn tự gõ) sang key của Data Profile hoặc giá trị tĩnh; chưa map thì không Create được.
  3. **Create** tạo một Flow Target (đang tắt) render `{{var}}` của manual flow khi gửi, cùng mỗi actor có Auth Profile một matrix row (đang tắt). Actor không có Auth Profile bị loại kèm lý do. Các swap đã xác nhận ở breakpoint thành override; mark/ghi chú của request được thêm vào tên row. Không có request nào được gửi.
- `{{pkce.*}}` không được sinh khi chạy trong Access, nên hiện ra như một biến cần map. Xem [Access Testing Flow Targets](VI-Access-Testing-Flow-Targets).

### Watch khi gửi request Manual

View [Watch](VI-Watch) (thanh icon, `Ctrl+Alt+W`) → **Console** chạy các Watch đã định nghĩa quanh request Manual:

- Tick **Run on manual sends** (mặc định tắt, không lưu). Watch bật đầu tiên có scope khớp sẽ probe BEFORE, gửi request, rồi probe AFTER.
- **Probe as**: dùng header của chính actor đang gửi, hoặc header của request gần nhất mà actor chủ (owner) đã gửi tới cùng origin. Nhờ vậy khi Bob thao tác trên dữ liệu của Alice, probe đọc trạng thái bằng quyền của Alice.
- Kết quả hiện trong Console với nguồn `Manual · <actor>`; PASS/FAIL chỉ đến từ expectation bạn viết trong Watch. Lỗi probe thành ghi chú, không chặn request.
- AFTER chờ thời gian settle của Watch, nên Stop có hiệu lực sau khi probe xong.

## Inject rule sau khi chép

Khi chép từ Flowise, các inject rule an toàn trở thành một phần nội dung request:

| Inject rule trong Flowise | Trở thành trong request manual |
| --- | --- |
| Header `Authorization`, template `Bearer {{token}}` | `Authorization: Bearer {{token}}` |
| Cookie `token` từ biến `token` | `Cookie: token={{token}}` |
| Query/Form `id` từ biến `objectId` | `id={{objectId\|urlEncode}}` |
| JSON path `token` từ biến `token` | `"token":"{{token\|jsonEscape}}"` |
| Raw Body Replace từ biến `payload` | `{{payload}}` trong body |
| Giá trị static (không có transform chỉ chạy khi gửi) | áp dụng ngay vào bản sao |
| Giá trị static có transform chỉ chạy khi gửi, ví dụ `totp` | `{{static.<rule>\|chain}}` kèm biến mặc định `static.<rule>` trong **⚙ Flow settings** |

Transform của giá trị VARIABLE được giữ trong placeholder khi biểu diễn được. Phần query không liên quan giữ nguyên. Giá trị static có chain chứa transform chỉ chạy khi gửi (`totp`, kể cả nằm trong transform group) không bị áp dụng lúc chép, nên mã TOTP được tính lại mỗi lần gửi; trùng tên biến mặc định có sẵn thì thêm hậu tố `_2`, `_3`… Chain static có đối số chứa placeholder (ví dụ `hmac:sha256:{{runtime.uuid}}`) ở lại tab **Rules** để chạy lúc gửi. Sau khi chép, hộp thoại liệt kê rule static đã ghi vào request, các biến `static.*` đã tạo và rule còn giữ trong **Rules**.

Regex replacement, interactive input, template có transform phức tạp và các thay đổi khác không chuyển an toàn được sẽ ở lại dưới dạng rule **retained** trong tab **Rules**; các rule phía sau chúng cũng vậy, để giữ đúng thứ tự. Một hộp thoại liệt kê chúng sau khi chép. Retained rule chạy **sau** template và có thể ghi đè nội dung bạn gõ.

Muốn tạm ngưng retained rule, bỏ tick **Apply inject rules for this request** trong tab **Rules**; tick lại để chạy các rule có **Enabled** đang bật. Checkbox không đổi Enabled của từng rule, không dừng template inline, extractor hay session injection, được lưu theo từng request trong manual flow (giữ khi duplicate, export/import và mở lại project), và bị khoá trong lúc chạy. Request mới và project cũ mặc định áp dụng inject rule. Request đã bỏ tick cũng bỏ qua inject rule dùng chung của flow.

## Rule dùng chung và biến mặc định

Chọn dòng **⚙ Flow settings** ghim ở đầu danh sách request để đặt, cho cả manual flow, các inject/extract rule áp lên mọi request và các biến mặc định cho mỗi lần chạy. Cách dùng giống hệt Flowise; xem [Flow settings](VI-Flowise-Flows-and-Steps#flow-settings-rule-dùng-chung-và-biến-mặc-định). Rule riêng của request cùng target và selector (hoặc extractor ghi cùng biến) được ưu tiên hơn rule chung.

Thêm hoặc sửa rule (trong tab **Rules** của request hay trong **⚙ Flow settings**) mở trang sửa rule ngay tại chỗ, giống Flowise; xem [Trang sửa rule](VI-Flowise-Extract-and-Inject#trang-sửa-rule). Rời tab **Rules** khi còn thay đổi chưa lưu sẽ hỏi **Save**, **Discard** hoặc **Keep editing**.

## Copy rule giữa các request

Trong tab **Rules**, chọn một hoặc nhiều rule rồi chuột phải > **Copy rule(s) to steps…** để copy sang các request khác của flow, hoặc dùng **Ctrl+Alt+C** / **Ctrl+V** để copy và paste dưới dạng JSON qua clipboard (trên danh sách request cũng có **Copy all rules of step** / **Paste rules**). Nội dung request editor được lưu trước khi copy. Chi tiết: [Copy rule](VI-Flowise-Extract-and-Inject#copy-rule-sang-step-khác-hoặc-qua-clipboard).

## Gợi ý extractor từ response

Có trong cả Flowise và Manual Testing:

1. Chọn request đang hiển thị response (trong Manual Testing, chạy nó trước).
2. Trong tab **Rules**, bấm **Auto extract** (hoặc chuột phải bảng extract, **Auto-extract from response…**). Chỉ response được phân tích; không gửi gì.
3. Hộp thoại **Auto extract — response only** liệt kê cookie (mỗi `Set-Cookie` một dòng), header, status code, giá trị JSON và body text. Header về cache, CDN và chính sách trình duyệt bị ẩn.
4. Tick **Use** ở các field cần lấy, xem **Sample value**, đổi tên biến. **Select all** / **Clear selection** giúp chọn nhanh.
5. **Apply selected** tạo các extract rule bình thường cho request đó.

JSON lồng nhau dùng selector như `pointer:/data/items/0/id`. Nguồn đã có rule sẽ bị bỏ qua. Khi có nhiều header cùng tên, giá trị đầu tiên được hiển thị; với cookie cùng tên là `Set-Cookie` cuối cùng chưa bị xoá, đúng như lúc chạy. Phân tích giới hạn 500 gợi ý, 2.000 JSON node, độ sâu 32 và 1 Mi ký tự JSON. Chi tiết về selector: [Flowise Extract and Inject](VI-Flowise-Extract-and-Inject).

## Response binary

Body response binary được extract từ byte gốc. Giữ một rule như **Response > Raw body > base64Encode** vào `image`, rồi dùng ở request sau:

```json
{"image":"data:image/png;base64,{{image}}"}
```

Không chuyển response binary qua `bodyToString` trước khi base64. Xem [Flowise Values and Transforms](VI-Flowise-Values-and-Transforms).

## Giới hạn và lưu ý

- Được lưu trong Burp project (tách khỏi flow Flowise) và trong export/import project: manual flow, template request, rule, thứ tự step, override send mode, checkbox inject rule và **⚙ Flow settings** (rule dùng chung, step bị loại trừ, biến mặc định).
- Cũng lưu trong project: actor (tên, ID Auth/Data profile và session), mark và ghi chú ở Compare, ignore rules của Compare.
- Chỉ trong RAM (mất khi reload): biến, session binding, tiến trình chạy, request đã render, breakpoint và Flow Log.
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
