[English](Flowise-Extract-and-Inject) · **Tiếng Việt**

# Flowise: Extract và Inject

Extract rule đọc một giá trị từ request hoặc response của step và lưu vào biến. Inject rule ghi một biến (hoặc giá trị cố định, hoặc giá trị nhập tay) vào request sau trước khi gửi. Kết hợp hai loại rule này, một chuỗi request đã capture trở thành flow chạy được với token, ID, CSRF mới ở mỗi lần.

## Trước khi bắt đầu

- Đã có flow với request và response được capture; xem [Flow và Step](VI-Flowise-Flows-and-Steps).
- Rule nằm ở tab **Rules** của step đang chọn (cột trái): **Inject Rules** ở trên **Extract Rules**.
- Mỗi rule một dòng: checkbox · rule làm gì (`AccessToken ← JSON pointer:/AccessToken`, `Header Authorization = Bearer {{auth.AccessToken}}`) · pill kết quả lần chạy gần nhất (giá trị extract/inject, `no match`, `missing x`). Hover dòng để xem mọi trường (tên, phía hoặc nguồn giá trị, transform, cách ghi). Tick ô (hoặc Space) để bật/tắt ngay trên dòng. Rule chung từ **⚙ Flow settings** nằm dưới **⚙ From flow settings** (pill `flow`; `overridden` khi rule của step thay thế).
- Chuyển editor sang **◉ Highlight** (**Ctrl+Alt+I**) để thấy mỗi rule đọc/ghi ở đâu trong message; xem [Highlight view](VI-Flowise-Flows-and-Steps#highlight-view).

## Trang sửa rule

Thêm hoặc sửa rule (double-click, Enter) mở rule thành một trang ngay trong tab **Rules**, không phải dialog, nên request và response vẫn hiện. Đầu trang là **← Rules · Extract rule** (hoặc **Inject rule**) với công tắc **Enabled** và **Save** (**Ctrl+S**). Trang hiện các ô hay dùng và một dòng **Result** (giá trị lấy được, hoặc chỗ request thay đổi); tên, cách ghi, transform và live test đầy đủ nằm trong **▸ More**, mở ra thì trang chiếm cả cột. Lỗi hiện ngay trên trang; **Regex from selection** đọc vùng chọn của editor lúc bạn bấm. Rời trang khi còn thay đổi chưa lưu (**← Rules**, Esc, đổi step, flow hoặc tab chi tiết) sẽ hỏi **Save**, **Discard** hoặc **Keep editing**. Nếu rule hoặc step đã bị xoá trong lúc sửa, trang báo lại và có **Save as new rule**. Tab **Rules** của Manual Testing và rule dùng chung trong **⚙ Flow settings** cũng dùng trang này: trong drawer Flow settings, trang thay chỗ các bảng rule, lưu vào đúng flow mà drawer được mở cho, và khi còn thay đổi chưa lưu thì drawer hiện **Not saved**, Esc hay bấm ra ngoài chỉ ẩn drawer, **Ctrl+S** để lưu.

## Giá trị đi qua flow như thế nào

Với mỗi step, theo thứ tự:

1. Các inject rule đang bật được áp vào request đã lưu, từ trên xuống.
2. Request được gửi.
3. Extract rule chạy trên request thực tế đã gửi và response nhận về. Giá trị lấy được lưu thành biến.
4. Condition/action rule chạy (xem [Condition và lỗi](VI-Flowise-Conditions-and-Errors)).

Vì vậy giá trị extract ở step 1 có thể inject vào step 2 trở đi, không bao giờ vào chính step 1. Extractor phía REQUEST đọc request cuối cùng (sau inject).

Biến là các key phẳng như `token`, `auth.accessToken`, `data.accountId`. Key phân biệt hoa/thường. Extractor sau có cùng key sẽ ghi đè giá trị trước.

## Thêm extract rule

1. Chọn step nhận (hoặc gửi) giá trị.
2. Chuột phải bảng **Extract Rules** > **Add extract rule**. Double-click hoặc Enter để sửa; Delete để xoá; chuột phải còn có **Duplicate**.
3. Điền trang extract rule:
   - **Name:** và **Enabled**.
   - **Source side:** `REQUEST` hoặc `RESPONSE`. **Type:** loại extractor (bảng dưới).
   - **Selector:** tên header/cookie, JSON selector hoặc regex, tuỳ loại.
   - **Target variable:** key để lưu, ví dụ `accessToken`.
   - **Transforms:** tuỳ chọn, mỗi dòng một phép; xem [Giá trị và Transform](VI-Flowise-Values-and-Transforms).
4. Bấm nút test (**Test regex**, **Test / Preview JSON** hoặc **Test extraction**). Nút này chạy ngoài luồng UI trên response đang hiển thị hoặc đã lưu và request đã lưu, rồi hiện giá trị lấy được hoặc lỗi cụ thể. Không gửi gì.
5. Bấm **Save**.

Phím tắt copy trên bảng Extract Rules: **Ctrl+C** (chuột phải **Copy placeholder**) copy `{{targetVariable}}`; **Ctrl+Shift+C** (**Copy selector**) copy selector.

### Các loại extractor

| Type | Selector | Kết quả |
| --- | --- | --- |
| `HEADER` | Tên header, không phân biệt hoa/thường | Giá trị của header khớp đầu tiên. |
| `COOKIE` | Tên cookie | Phía RESPONSE: từ các header `Set-Cookie` (chỉ phần name=value). Phía REQUEST: từ header `Cookie`. |
| `JSON_PATH` | Dot path, JSON Pointer `pointer:` hoặc JSONPath `$` | Xem "Extract JSON" bên dưới. |
| `REGEX` | Regex Java | Match đầu tiên; chọn **Regex input:** và **Capture group:**. |
| `BODY_TEXT` | (không có) | Toàn bộ body dạng text. |
| `BODY_RAW` | (không có) | Đúng các byte của body. Phải kết thúc bằng transform chuyển đổi (`base64Encode`, `hexEncode` hoặc `decodeText`); xem [Giá trị và Transform](VI-Flowise-Values-and-Transforms). |
| `STATUS_CODE` | (không có) | Status code của response, ví dụ `200`. |

### Extract bằng regex

- **Regex input:** chọn phần văn bản được tìm:
  - `BODY`: chỉ body.
  - `HEADERS`: start line cộng các header (request line `GET /path HTTP/1.1`, hoặc status line `HTTP/1.1 200 OK`; HTTP/2 không có reason phrase là `HTTP/2 200`).
  - `FULL_MESSAGE`: start line, header, dòng trống và body.
  Áp dụng cho cả hai phía: rule REQUEST với `FULL_MESSAGE` đọc được method, path, query, mọi header và body.
- **Capture group:** `0` trả về toàn bộ match; `1` trở lên trả về group tương ứng.
- **Regex from selection**: bôi chọn đúng giá trị trong response editor (hoặc request editor). Chọn type `REGEX` rồi bấm nút. Corestra lấy source side theo editor, chọn `HEADERS`, `BODY` hoặc `FULL_MESSAGE` theo vị trí vùng chọn, viết regex với group `1` và kiểm tra trên đúng phần văn bản mà rule sẽ tìm khi chạy. Nếu cả hai editor đều có vùng chọn, response được ưu tiên.

Ví dụ (body response chứa `"csrf":"x9F2kq"`):

```text
Type: REGEX   Regex input: BODY   Capture group: 1
Selector: "csrf":"([^"]+)"
Target variable: csrfToken
```

### Extract JSON

Selector của extractor `JSON_PATH` có ba dạng:

| Dạng | Ví dụ | Dùng khi |
| --- | --- | --- |
| Dot path, không có `$` | `data.token`, `items.0.id` | Path đơn giản (rule cũ). Khi cách đọc chỉ-object không thấy gì, thử thêm bước mảng như `items.0.id`; phải khớp đúng một giá trị. |
| JSON Pointer, tiền tố `pointer:` | `pointer:/data/items/0/id` | Vị trí chính xác, gồm phần tử mảng và key có dấu chấm. Escape `/` thành `~1`, `~` thành `~0`. |
| JSONPath, bắt đầu bằng `$` | `$.data.token`, `$..id`, `$.items[?(@.id == 20)].name` | Filter, regex (`=~ /.../i`), wildcard, slice, tìm đệ quy (cú pháp Jayway JsonPath). |

Với query `$`, chọn **JSONPath results:**

| Lựa chọn | Hành vi |
| --- | --- |
| **Require one match** (mặc định) | Đúng một match mới thành công; nhiều match là lỗi. |
| **First match** | Match đầu tiên theo thứ tự query trả về. |
| **All matches (JSON array)** | Mọi match dưới dạng JSON array, kể cả khi chỉ có một. |

Quy tắc giá trị: string được lưu không kèm dấu nháy, number và boolean thành text (`10`, `false`), object và array giữ dạng JSON text. Không có match là extraction thất bại (kể cả All matches); match mang giá trị `null` thất bại ở Require one / First. `$.items` trên `{"items":[1,2]}` là một match có giá trị `[1,2]`; dùng `$.items[*]` để có các match riêng.

### Một bộ chọn JSON dùng chung

Mọi nơi chọn giá trị từ JSON đều dùng cùng một bộ chọn: extract và inject rule (Flowise, Manual Testing, Session Handler), condition/action rule, outcome rule `JSON_PATH` của Auth Provider và Session Handler, Evaluation Profile, Sensitive Fields, Masking Rules và post-check của Access Testing, Global Retry, transform `jsonPath`, Watch collection, ignore rule của Manual Testing, match rule của Auto Trigger và scope của Session Handler.

- Path đơn giản giữ nghĩa cũ: `data.token`, `$.data.token`, `items.0.id`, `items[1].id`, `items[*].id` (tên field áp lên mảng đọc mọi phần tử).
- Mọi path khác là JSONPath chuẩn: `$..id`, `$.items[?(@.role=='admin')].id`, `$['a.b']`, `$.items[-1]`, `$.items[0,1]`, slice. Query viết thiếu `$` được tự thêm root.
- `pointer:/a/0` là JSON Pointer. `null` và giá trị không tồn tại không bao giờ được tính là có.
- Inject bằng JSONPath query ghi vào **mọi node đang có** khớp và không tạo field mới; path đơn giản vẫn tạo object còn thiếu. Condition so sánh một giá trị dùng match đầu tiên.

**Tự hoàn thành selector**: trong Extract rule type `JSON_PATH` (hoặc Inject rule target `REQUEST_JSON_PATH`), gõ vào **Selector:** hoặc nhấn **Ctrl+Space** để liệt kê các path thật trong body mẫu kèm preview giá trị. Up/Down rồi Enter hoặc click để chọn; Esc để đóng. Gõ chữ thường cho dot path, `$` cho JSONPath, `pointer:` cho JSON Pointer.

### Auto extract từ response

1. Chọn step có response đang hiển thị trong editor.
2. Bấm **Auto extract** phía trên bảng Extract Rules (hoặc chuột phải > **Auto-extract from response…**).
3. Trong **Auto extract — response only**, tick **Use** cho các field cần lấy, sửa tên ở **Variable (editable)**, rồi **Apply selected**.

Ứng viên gồm cookie, header, field JSON (giá trị lồng nhau và trong mảng dùng selector `pointer:`), status code và text. Không có mục nào được chọn sẵn và không gửi gì. Các header cache, CDN và chính sách trình duyệt (`Cache-Control`, `CF-*`, `X-Cache*`, `Server`, HSTS, CSP, CORS, `Cross-Origin-*`) bị ẩn; cần thì tự viết rule `HEADER`.

## Thêm inject rule

1. Chọn step cần mang giá trị.
2. Chuột phải bảng **Inject Rules** > **Add inject rule**.
3. Điền trang inject rule:
   - **Name:** và **Enabled**.
   - **Target:** nơi ghi (bảng dưới). **Selector:** tên header, cookie, parameter, field, JSON path hoặc regex.
   - **Value source:** `VARIABLE`, `STATIC`, `TEMPLATE` hoặc `INTERACTIVE`. **Write:** cách ghi.
   - **Variable key:** (VARIABLE và TEMPLATE) dropdown sửa được, liệt kê các key đã biết; **Value template:** hoặc **Static value:** cho các nguồn khác.
   - **Transforms:** tuỳ chọn, áp lên giá trị cuối cùng.
4. Bấm **Save**.

### Các target inject

| Target | Selector | Ghi chú |
| --- | --- | --- |
| `REQUEST_HEADER` | Tên header | |
| `REQUEST_COOKIE` | Tên cookie | Sửa header `Cookie`. |
| `REQUEST_QUERY_PARAMETER` | Tên parameter | Chỉ encode giá trị mới (và tên khi thêm mới); phần còn lại của query giữ nguyên từng byte. |
| `REQUEST_FORM_FIELD` | Tên field | Body URL-encoded. Body được dựng và encode lại; các field trùng tên gộp thành một. |
| `REQUEST_JSON_PATH` | `a.b`, `$.a.b`, `a[0].b`, `a.0.b`, hoặc JSONPath query như `$..token` / `$.items[?(@.role=='admin')].id` | Path đơn giản tạo object còn thiếu; query ghi vào mọi node đang có khớp, không tạo mới. Field kiểu number hoặc boolean giữ kiểu JSON nếu giá trị mới là số thuần hoặc `true`/`false`; còn lại ghi dạng string. |
| `REQUEST_REGEX_REPLACEMENT` | Regex Java | Thay các match chỉ trong body. |
| `REQUEST_FULL_REGEX_REPLACEMENT` | Regex Java | Thay các match trong `request-line CRLF headers CRLF CRLF body`, nên sửa được một đoạn path, method, header bất kỳ hoặc body. Dòng trống phân cách phải còn nguyên, nếu không rule bị bỏ qua. |
| `REQUEST_RAW_BODY_APPEND` | (không có) | Nối giá trị vào cuối body. |
| `REQUEST_RAW_BODY_REPLACE` | (không có) | Thay toàn bộ body. |
| `REQUEST_REMOVE_HEADER` | Tên header | Xoá mọi header của request có tên này (không phân biệt hoa thường). Không cần giá trị nên các ô giá trị bị ẩn. Hay dùng làm rule chung trong [Flow settings](VI-Flowise-Flows-and-Steps#flow-settings-rule-dùng-chung-và-biến-mặc-định), ví dụ bỏ `If-None-Match` hoặc `Accept-Encoding`. |
| `REQUEST_AWS_SIGV4` | (không có; dùng các ô AWS) | Ký request bằng AWS Signature V4: Access key, Secret key, Session token tùy chọn (dùng `{{credentials.*}}`), Region, Service, Signed headers (`all` hoặc danh sách `;`), Payload `signed`/`unsigned`, **Send X-Amz-Content-Sha256** (mặc định bật cho `s3`). Luôn chạy sau mọi inject rule khác của request; đặt `X-Amz-Date`, `X-Amz-Security-Token`, `Authorization`. Profile Session Handler standalone cũng dùng được. Chi tiết: [hướng dẫn AWS SigV4](https://github.com/nquangit/Corestra/blob/main/guides/AWS_SIGV4.md). |

Với hai target regex, giá trị `STATIC` và `TEMPLATE` dùng cú pháp replacement của Java (`$1` là group); giá trị `VARIABLE` và `INTERACTIVE` được chèn nguyên văn, nên giá trị capture có `$` hoặc `\` vẫn an toàn.

**Regex from selection** (trang inject rule, dưới Target): bôi chọn giá trị cần thay trong request editor rồi bấm. Corestra viết regex mà toàn bộ match đúng bằng giá trị đó, dùng lookaround như `(?<=Bearer )\S+`, và kiểm tra trên request. Vùng chọn trong body dùng `REQUEST_REGEX_REPLACEMENT`. Vùng chọn ở request line hoặc header dùng `REQUEST_FULL_REGEX_REPLACEMENT`; target này cũng được giữ nếu bạn đã chọn sẵn. Dòng dưới nút cho biết regex chỉ khớp đúng vùng chọn hay khớp nhiều chỗ; mọi chỗ khớp đều bị thay. **⚙ Flow settings** không có editor nên không hiện nút này.

Ví dụ: thay account ID trong path bằng `REQUEST_FULL_REGEX_REPLACEMENT`, selector `/accounts/\d+`, nguồn `TEMPLATE`, template `/accounts/{{data.accountId}}`.

### Nguồn giá trị

| Nguồn | Nhập | Kết quả |
| --- | --- | --- |
| `VARIABLE` | Một key, không có ngoặc: `auth.accessToken` | Giá trị của biến. |
| `STATIC` | Văn bản cố định | Gửi đúng như gõ, kể cả dấu ngoặc. |
| `TEMPLATE` | Văn bản có placeholder: `Bearer {{auth.accessToken}}` | Mỗi `{{key}}` được thay một lần. **Insert selected variable** chèn key đang chọn ở **Variable key:** vào vị trí con trỏ. |
| `INTERACTIVE` | **Input prompt:**, **Mask input**, **Timeout (s):** | Hỏi bạn giá trị ngay trước khi gửi request này (OTP, mã SMS). Xem [Giá trị và Transform](VI-Flowise-Values-and-Transforms). |

Cú pháp template, `{{totp:key}}` và transform được trình bày ở [Giá trị và Transform](VI-Flowise-Values-and-Transforms).

### Cách ghi (Write)

| Cách ghi | Header | Cookie | Query / form | JSON |
| --- | --- | --- | --- | --- |
| `OVERWRITE` | Thay header cùng tên đầu tiên, xoá các bản trùng, thêm nếu chưa có | Thay hoặc thêm | Cập nhật mọi lần xuất hiện tại chỗ, thêm nếu chưa có | Ghi giá trị |
| `APPEND` | Thêm một dòng header nữa | Thêm một cặp nữa | Query: thêm một lần xuất hiện. Form: giống OVERWRITE | Bỏ qua nếu field đã có giá trị khác null |
| `SKIP_IF_PRESENT` | Giữ header có sẵn, thêm nếu chưa có | Tương tự | Tương tự | Bỏ qua nếu field đã có giá trị khác null |

Dùng `OVERWRITE` khi request bắt buộc phải mang giá trị mới.

## Copy rule sang step khác hoặc qua clipboard

Có ở cả hai bảng rule: **Rules** của Flowise và **Rules** của Manual Testing. Chọn nhiều rule bằng Ctrl+click hoặc Shift+click; **Edit** vẫn chỉ mở một rule, **Delete** xoá mọi rule đang chọn.

**Copy sang các step khác trong flow**

1. Chuột phải các rule đang chọn > **Copy rule(s) to steps…**.
2. Hộp thoại liệt kê các rule sẽ copy, ô **All steps (except source)** và danh sách các step còn lại của flow. Đánh dấu các step đích.
3. Chọn cách xử lý khi step đích đã có rule cùng target + selector (inject; tên header không phân biệt hoa thường) hoặc cùng biến đích (extract): **Skip that rule** (mặc định), **Replace the existing rule**, hoặc **Add anyway as "(copy)"**.
4. Dòng xem trước, ví dụ `Adds to 3 steps, skips 1 on 1 step (Get orders)`, cập nhật theo lựa chọn. **OK** áp dụng tất cả một lần.

Bản copy có ID mới và giữ trạng thái bật/tắt của rule gốc; nếu step đích đã có tên đó thì thêm `(copy)`. Muốn thêm một rule cho mọi step cũng làm theo cách này. Với rule luôn cần áp cho cả flow, dùng rule chung trong [Flow settings](VI-Flowise-Flows-and-Steps#flow-settings-rule-dùng-chung-và-biến-mặc-định) sẽ dễ bảo trì hơn.

**Copy và paste qua clipboard**

- **Copy rule(s) to clipboard** (**Ctrl+Alt+C**) ghi các rule đang chọn ra JSON dễ đọc, `{"corestra": "rules", "version": 1, "extract": […], "inject": […]}`, không có ID, tiếng Việt giữ nguyên. Có thể lưu vào ghi chú hoặc gửi cho đồng đội.
- **Paste rules** (**Ctrl+V**, dùng được cả khi bảng trống) thêm rule vào step đang chọn. Bảng Extract chỉ nhận phần `extract`, bảng Inject chỉ nhận `inject` (phần còn lại được báo lại), danh sách step nhận cả hai.
- Ở danh sách step: chuột phải một request > **Copy all rules of step** / **Paste rules**; cùng phím tắt khi danh sách đang được focus.
- Paste chấp nhận BOM ở đầu hoặc khối ```` ```json ```` và bỏ qua trường lạ. Mọi rule hợp lệ đều được thêm; rule lỗi được liệt kê theo tên kèm lý do. Văn bản không phải JSON hợp lệ (ví dụ ngoặc kép cong “ ” do Word hay Slack tự đổi) bị từ chối, có báo dòng và cột, và không rule nào được thêm.
- Giá trị được copy nguyên văn. Nếu inject rule chứa giá trị `STATIC` hoặc khối AWS SigV4, Corestra hỏi lại trước khi đưa ra clipboard.
- Phím tắt chỉ có tác dụng khi bảng rule hoặc danh sách step đang được focus, nên editor của Burp vẫn giữ Ctrl+V của nó.

**Menu chuột phải** được chia nhóm theo loại, cách nhau bằng đường kẻ, có vạch màu mảnh bên trái: Tạo (xanh dương: Add…, Duplicate), Sửa (chữ thường: Edit, Rename, Enable/Disable, Move, Send via), Copy/Paste (tím), Chạy/Gửi (xanh lá: Run, breakpoint), Gợi ý/chuyển đổi (vàng cam: Suggest…, Auto-extract…, Analyze & apply, Convert/Promote sang Access) và Xoá (chữ đỏ trên nền đỏ nhạt: Remove, Delete…, Clear all…). Màu có bản cho giao diện sáng và tối; nếu theme của Burp bỏ qua màu chữ trong menu thì vạch màu và đường kẻ vẫn cho thấy các nhóm.

## Biến và nguồn của chúng

| Mẫu key | Nguồn cung cấp |
| --- | --- |
| Tên bạn tự extract (`token`, `transferId`) | Extractor ở step trước trong cùng lần chạy. |
| `credentials.*` | Auth Profile chọn ở **Context ▾** trên toolbar, input của Auto Trigger, hoặc actor mà Auth Provider đang chạy flow cho. |
| `auth.*`, `auth.header.*`, `auth.cookie.*` | Auth state đã lưu của Auth Profile đó (biến, header, cookie). |
| `data.*` | Data Profile được chọn. |
| `scenario.*`, `env.*` | Access Testing, khi flow chạy làm setup, target hoặc teardown; xem [Access Testing nâng cao](VI-Access-Testing-Advanced). |
| Key khác | **Context ▾ > Custom variables…** (mỗi dòng một `key=value`). |

Dropdown **Variable key:** nhóm các key đã biết từ extractor đang bật ở step trước, credentials và state của Auth Profile, và Data Profile. Chọn key lấy từ profile chỉ lưu key (`credentials.username`), không lưu profile, nên cùng flow dùng được cho Alice, Bob hay Admin. **Preview:** hiện nguyên giá trị đã lưu (kể cả credentials, token, header và cookie). Bạn cũng có thể gõ key tuỳ ý; dòng gợi ý bên dưới cho biết phải cung cấp key đó ở đâu.

**Save value to profile…** (với key `credentials.*` hoặc `data.*` mới) cho phép chọn hoặc tạo profile và lưu giá trị vào đó sau khi xác nhận. Lưu rule không bao giờ tự sửa profile.

Khi thiếu giá trị: trong **Run Flow** thông thường, rule có biến bị thiếu được bỏ qua và request giữ giá trị đã capture (có ghi diagnostic). Flow của Auth Provider, Auto Trigger và các đường "bắt buộc" khác thì dừng request, nên token cũ đã capture không bao giờ bị gửi nhầm.

## Để Corestra gợi ý rule

| Tính năng | Ở đâu | Làm gì |
| --- | --- | --- |
| Tự correlate khi capture | Thêm từ 2 request trở lên cùng lúc | Áp các cặp extract+inject an toàn, báo số được áp và bị bỏ qua. |
| **Suggest** | Nút trên Inject Rules (hoặc chuột phải **Suggest from earlier steps…**) | So giá trị nguyên văn trong request này với response đã capture của các step trước, request trước và tên extractor. Mở **Review injection suggestions**; tick những mục muốn áp. Mục LOW không được chọn sẵn. |
| Gợi ý `[STORED]` | Cùng dialog | Field trong request có tên trùng đoạn cuối của key `credentials.*` / `auth.*` / `data.*` đã lưu (không phân biệt hoa/thường), hoặc có giá trị bằng giá trị đã lưu. Giá trị dưới 3 ký tự và `true`/`false`/`null` không được so theo giá trị. |
| **Analyze & apply rules…** | Chuột phải tab flow | Correlate cả flow. Nếu rule mới ghi đè hoặc trùng rule có sẵn, dialog liệt kê từng xung đột: **Apply new only (skip conflicts)**, **Apply all (overwrite)** hoặc **Cancel**. |

Correlation xét header (gồm cả tiền tố `Bearer`), cookie, query, form, field JSON và đoạn path. Nguồn từ response được ưu tiên hơn nguồn từ request; giá trị xuất hiện lần đầu trong request trước sẽ thành extractor phía REQUEST. Nhiễu bị bỏ qua: Host, User-Agent, Content-Length, giá trị ngắn và giá trị có ở mọi request. Từ không có chữ số chỉ được gợi ý ở mức tin cậy thấp và không bao giờ tự áp. Extractor mới được kiểm tra lại trên message đã lưu trước khi đề xuất.

### Form HTML và redirect

**Suggest**, **Analyze & apply rules…** và capture nhiều request còn đọc các trang mà login kiểu cũ hoặc SSO đi qua. Capture cả chuỗi (trang có form → POST → các redirect) rồi gửi các request vào Flowise trong một lần, hoặc bấm **Suggest** ở step cần giá trị.

| Nguồn trong response trước đó | Ví dụ | Rule được tạo |
| --- | --- | --- |
| `<input name value>`, `<meta name content>` | `csrf_token`, `__VIEWSTATE`, `__EVENTVALIDATION`, `SAMLResponse`, meta `csrf-token` | `REGEX` trên body, group 2, transform `htmlDecode` |
| Tham số trong URL `action` của form | Keycloak `session_code`, `execution`, `tab_id` | `REGEX` trên body, transform `urldecode` |
| Tham số query hoặc fragment của header `Location` | OAuth `code`, `state`; `SAMLRequest`, `RelayState` | `REGEX` trên headers, transform `urldecode` |
| Cookie URL-encode mà header sau gửi bản đã decode | Laravel `XSRF-TOKEN=abc%3D` → `X-XSRF-TOKEN: abc=` | `COOKIE`, transform `urldecode`, biến `XSRF-TOKEN_decoded` |

- Chỉ đề xuất giá trị mà request sau thật sự gửi. Corestra không gửi request nào để tìm. Kết quả là rule thường, sửa được; thứ tự thuộc tính và kiểu dấu nháy không ảnh hưởng.
- **Hai form cùng tên field** nhưng khác giá trị: rule được gắn vào form của nó theo cái đầu tiên trong path của `action`, `id`, `name` mà form kia không có. Không có cái nào thì không đề xuất. Trang lúc capture chỉ có một form như vậy thì rule không gắn vào form; hãy kiểm tra lại rule nếu sau này trang có thêm form khác.
- **ASP.NET postback**: mỗi step dùng `__VIEWSTATE` của trang đầy đủ gần nhất trước nó (`{{__VIEWSTATE}}`, `{{__VIEWSTATE2}}`, …). Response UpdatePanel (`|hiddenField|__VIEWSTATE|…`) không được đọc: dòng khớp như vậy được liệt kê nhưng không tick, và nêu step có giá trị mới hơn; hãy tự thêm extractor đó.
- **Cookie được cấp lại** (`laravel_session` thay đổi) có extractor riêng cho từng lần (`{{laravel_session2}}`). Giá trị được cấp lại sau thắng extractor cũ chỉ trùng tên.
- **LOW**, tức là được liệt kê nhưng không tự tick hay tự áp: chữ và URL không có chữ số (`Login`, `redirect_uri`), số lấy từ trang (`id=100236`) và, ở field khác tên, mọi giá trị không giống token (ngày, phiên bản).
- **Không đọc**: field gửi trong form multipart, giá trị trong link, script, `<select>` hoặc `<textarea>`, field đứng sau một thuộc tính có chứa `<` hoặc `>`, giá trị có khoảng trắng hoặc xuống dòng, giá trị trên 256 K ký tự, và phần trang sau 2 MB đầu.

## Ví dụ xuyên suốt

Flow `Accounts - Read` trên `app.example.com`: step 1 `POST /api/login` trả về `{"data":{"accessToken":"tkn-test-111"}}`; step 2 `GET /api/accounts/1001` cần `Authorization: Bearer ...`.

1. Step 1 > **Add extract rule**: Source side `RESPONSE`, Type `JSON_PATH`, Selector `data.accessToken`, Target variable `accessToken`. **Test / Preview JSON** hiện `tkn-test-111`.
2. Step 2 > **Add inject rule**: Target `REQUEST_HEADER`, Selector `Authorization`, Value source `TEMPLATE`, Value template `Bearer {{accessToken}}`, Write `OVERWRITE`.
3. Để đọc tài khoản khác, thêm vào step 2: Target `REQUEST_FULL_REGEX_REPLACEMENT`, Selector `/accounts/\d+`, nguồn `TEMPLATE`, template `/accounts/{{data.accountId}}`; rồi chọn Data Profile trong **Run Context…**.
4. **► Run Flow** và kiểm tra **Flow Log**: step 2 mang token và account ID mới.

## Giới hạn và lưu ý

- Extract rule bỏ tick **Enabled** bị bỏ qua ở mọi nơi: Flowise, Auto Trigger, Access Testing và teardown.
- Extract thất bại không làm step thất bại; biến đơn giản là không được gán (hoặc giữ giá trị cũ). Dùng condition `VARIABLE NOT_EXISTS` nếu cần dừng.
- Extractor không thể cấp giá trị cho inject rule của chính step đó.
- Condition và injection dùng cùng bộ chọn JSON với extract (xem "Một bộ chọn JSON dùng chung"); chế độ JSONPath results chỉ có ở extract.
- `REQUEST_REGEX_REPLACEMENT`, `REQUEST_FULL_REGEX_REPLACEMENT`, `REQUEST_RAW_BODY_APPEND` và `REQUEST_REMOVE_HEADER` không dùng được làm injection khi ràng buộc session (xem [Auto Trigger](VI-Auto-Trigger)).
- `totp` bị từ chối trong extract rule; chỉ dùng khi inject.

## Xem thêm

- [Flow và Step](VI-Flowise-Flows-and-Steps)
- [Giá trị và Transform](VI-Flowise-Values-and-Transforms)
- [Condition và lỗi](VI-Flowise-Conditions-and-Errors)
- [Authentication](VI-Authentication)
- [Manual Testing](VI-Manual-Testing)
