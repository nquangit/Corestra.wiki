[English](Watch) · **Tiếng Việt**

# Watch

View **Watch** (thanh icon ở mép phải Corestra, `Ctrl+Alt+W`) kiểm tra xem một request Repeater thực sự đã thay đổi gì trên server. Trước khi request được gửi, Corestra gửi một request "probe" chỉ đọc (ví dụ `GET /api/accounts`) và ghi lại một số giá trị; sau khi có response, nó probe lại cho tới khi giá trị ngừng thay đổi, so sánh BEFORE với AFTER và kiểm tra các expectation bạn đặt (ví dụ "số dư giảm đúng bằng số tiền chuyển cộng phí 1,1%"). Dùng cho test business logic: chuyển tiền, hoàn tiền, coupon, quota, tồn kho, bất cứ chỗ nào mà chỉ nhìn response HTTP không chứng minh được điều gì đã xảy ra.

## Trước khi bắt đầu

- Watch chỉ áp dụng cho **traffic Repeater**. Proxy, Intruder, Scanner và request do chính Corestra gửi không bao giờ được watch.
- Cần một endpoint chỉ đọc hiển thị trạng thái bạn quan tâm (số dư, giỏ hàng, quota...). Tìm nó trong Proxy history trước.
- Đọc [Flowise Extract and Inject](VI-Flowise-Extract-and-Inject) nếu chưa quen JSON path và regex selector; Watch dùng cùng cú pháp.

## Một request được watch chạy thế nào

```text
Repeater Send
  -> watch đầu tiên đang bật có scope khớp (theo thứ tự danh sách)
  -> đọc request variable từ request live
  -> BEFORE: gửi probe (Cookie/Authorization chép từ request live)
  -> request live được gửi (Auto Trigger, nếu có, chạy như bình thường)
  -> nhận response (các bước downstream của Auto Trigger chạy xong trước)
  -> AFTER: probe lại, lặp tới khi giá trị ổn định
  -> so sánh, kiểm tra expectation, gắn kết quả vào response Repeater, thêm một dòng vào tab History
```

Lần Send của Repeater phải chờ probe BEFORE (tối đa **Probe timeout**), và response phải chờ các probe AFTER (tối đa **Settle max** cộng thời gian probe). Repeater sẽ chậm hơn khi có watch đang bật.

## Tạo một watch (ví dụ xuyên suốt)

Tình huống: Alice chuyển tiền trên `app.example.com`. Request chuyển tiền:

```http
POST /api/transfer HTTP/1.1
Host: app.example.com
Content-Type: application/json
Cookie: session=alice-fake-session

{"fromAccount":"1001","toAccount":"3003","amount":500000}
```

Endpoint trạng thái `GET /api/accounts` trả về:

```json
{"accounts":[{"accountNo":"1001","balance":"1,250,000"},{"accountNo":"2002","balance":"80,000"}]}
```

Ngân hàng thu phí 1,1%, tối thiểu 5000, nên tài khoản `1001` phải giảm `500000 + max(500000 * 0.011, 5000) = 505500`, còn tài khoản `2002` không được đổi.

1. Mở **Watch**. Trong danh sách **Watches**, chuột phải chọn **Add watch**. Một watch mới tên `Watch 1`, đang tắt, được chọn.
2. Tab **General**: đặt **Name** là `Transfer balance`. **Methods**: `POST` (danh sách cách nhau dấu phẩy, rỗng = mọi method). **Host regex**: `app\.example\.com`. **Path regex**: `^/api/transfer`. Tạm thời chưa tick **Enabled**.
3. Tab **Probe**:
   - **Host** `app.example.com`, **Port** `443`, tick **HTTPS**.
   - **Inherit headers**: giữ `Cookie, Authorization` (mặc định). Các header này được chép từ request Repeater live để probe nhìn thấy cùng một user.
   - Trong editor request, gõ probe:

     ```http
     GET /api/accounts HTTP/1.1
     Host: app.example.com
     Accept: application/json
     ```

4. Tab **Request variables**: chuột phải **Add variable**. Dòng mặc định đã đúng như cần: **Variable** `amount`, **Type** `JSON_PATH`, **Selector / name / regex** `$.amount`.
5. Tab **Observations**: chuột phải **Add observation** rồi đặt:
   - **Name** `balance`, **Source** `JSON_COLLECTION`
   - **Items path** `$.accounts`, **Key path** `accountNo`, **Value path** `balance`
   - **Value type** `NUMBER`, tick **Auto number**

   Mỗi tài khoản thành một key: `balance[1001]`, `balance[2002]`.
6. Tab **Expectations**: chuột phải **Add expectation** hai lần:

   | On | Key glob | Type | Expression | Expression 2 | Tolerance |
   | --- | --- | --- | --- | --- | --- |
   | có | `balance[1001]` | `DELTA_EQUALS` | `-{{amount}} - max({{amount}} * 0.011, 5000)` | | |
   | có | `balance[2002]` | `UNCHANGED` | | | |

7. Tab **Display & timing**: giữ tick **Response headers (X-Corestra-Watch\*)** và **Burp notes + highlight** (mặc định). Timing mặc định phù hợp với đa số ứng dụng.
8. Bấm **Save**. Lỗi được liệt kê dưới các nút ("Not saved: ..."); cảnh báo vẫn lưu ("Saved with warnings: ...").
9. Tick ô **On** của watch trong danh sách (hoặc **Enabled** ở **General** rồi **Save**). Corestra từ chối bật watch chưa có probe hoặc chưa có observation và cho biết lý do.
10. Trong Repeater, gửi request chuyển tiền của Alice. Response có thêm header như:

    ```text
    X-Corestra-Watch: PASS changed=1 fail=0 settled=yes 700ms
    X-Corestra-Watch-1: balance[1001] 1,250,000 -> 744,500 d=-505500 [delta -505500 == expected ...] OK
    X-Corestra-Watch-2: balance[2002] 80,000 -> 80,000 d=0 [UNCHANGED: '80,000'] OK
    ```

    Item trong Repeater được tô xanh lá và kết quả xuất hiện ở tab **History** của view Watch.

## Kiểm tra probe trước khi bật

Ở **Definition → Probe**, bấm **Test probe**. Nó gửi probe đang soạn (kể cả thay đổi chưa lưu) ở background và điền bảng **Key**, **Raw value**, **Parsed number**, kèm lỗi như `body is not valid JSON` hay `items path matched no elements`.

**Test probe** dùng lại request variable và header kế thừa của request sống gần nhất mà watch này khớp (Repeater hoặc lần gửi từ Manual Testing); dòng thông báo dưới bảng nêu request đó. Khi watch chưa thấy request nào thì gửi không có chúng, nên:

- probe dùng placeholder `{{name}}` sẽ lỗi `unresolved probe placeholder(s)` cho tới khi có một request khớp đi qua;
- probe cần đăng nhập khi đó phải có header trong template. Thêm `Cookie: session=alice-fake-session` vào template là an toàn: khi chạy live, `Cookie` kế thừa từ request Repeater sẽ thay header cùng tên trong template.

## Kiểm tra chủ động (Console)

Tab **Console** cho probe bất cứ lúc nào, không cần gửi request Repeater:

- **Context** chọn ngữ cảnh request mà probe dùng (mặc định request sống gần nhất); **Run on manual sends** chạy watch quanh các lần gửi của Manual Testing (kết quả có nguồn `Manual · <actor>`; **Probe as** chọn header mà probe kế thừa).
- **Snapshot baseline** lưu giá trị hiện tại; **Check now** (`F5`, đổi được) probe lại; **Poll** lặp mỗi 5 s, 30 s hoặc 1 min (Off để dừng).
- **Timeline** hiện mọi lần capture (baseline, changed, same, failed). So sánh **vs baseline**, **vs previous** hoặc **pick 2** (bấm một điểm, Ctrl+click điểm thứ hai). Điểm màu đỏ (failed) khi có bất kỳ account nào không đọc được.
- **Observed keys** liệt kê Baseline / Now / Δ / Expect / Result của các observation (lọc **Changed** hoặc **All**).
- **Probe response diff** (JSON hoặc Raw) liệt kê mọi path đổi giữa hai lần capture; chọn dòng rồi bấm **Watch this JSON path** để thêm thành observation, hoặc **Send both to Comparer**.

Console chỉ gửi probe, không bao giờ gửi request được watch.

## Đọc kết quả

Tab **History** giữ 200 kết quả gần nhất (chỉ trong RAM; chuột phải **Clear results**); tiêu đề tab hiện số kết quả. Cột: **Time**, **Source** (Repeater, lane Manual Testing, Baseline, Check now, Poll), **Watch**, **Status**, **Summary**. Chọn một dòng để xem **Key**, **Before**, **After**, **Delta**, **Verdict**, **Explanation** và các ghi chú (lỗi, ghi chú của auto trigger).

| Status | Ý nghĩa | Tô màu |
| --- | --- | --- |
| `PASS` | Mọi expectation đang bật đều khớp ít nhất một key và đạt | xanh lá |
| `FAIL` | Có expectation không đạt, hoặc một expectation đang bật không khớp key nào | đỏ |
| `CHANGED` | Không có expectation nào áp dụng, và có giá trị thay đổi | vàng |
| `NO_CHANGE` | Không có expectation nào áp dụng, và không có gì thay đổi | không |
| `ERROR` | BEFORE hoặc AFTER không đọc được giá trị nào, hoặc expectation không tính được (thiếu biến, giá trị không phải số) | đỏ |

Verdict từng dòng: `OK`, `FAIL`, `INFO` (không có expectation cho key này), `ERROR`.

"Settled" nghĩa là giá trị AFTER giữ nguyên trong **Stable captures needed** lần probe liên tiếp. `settled=no` nghĩa là giá trị vẫn đang đổi khi hết **Settle max**; kết quả dùng lần capture hợp lệ cuối cùng và thêm ghi chú như `AFTER still changing after 9 captures in 6000 ms`.

## Tham chiếu: probe và biến

| Trường | Hành vi |
| --- | --- |
| **Methods** | Danh sách cách nhau dấu phẩy, tự viết hoa. Rỗng = mọi method. Mặc định của watch mới: `POST`. |
| **Host regex** | Java regex, tìm (không khớp toàn bộ) trong host, không phân biệt hoa thường. Rỗng = mọi host. |
| **Path regex** | Java regex, tìm trong path + query, phân biệt hoa thường. Rỗng = mọi path. |
| **Host / Port / HTTPS** | Đích gửi probe. Bắt buộc có Host khi editor có request. |
| **Inherit headers** | Tên header chép từ request live (sau khi Session Handler đã inject). `Host` và `Content-Length` không bao giờ được kế thừa. Header kế thừa thay header cùng tên trong template. |
| Editor probe | Request HTTP thô. `{{name}}` được thay nguyên văn bằng request variable; placeholder không tồn tại làm probe thất bại mà không gửi. Để trống nghĩa là "không có probe" (không bật được watch). |

Request variable chỉ đọc từ **request Repeater live**. Cột: **On**, **Variable**, **Type**, **Selector / name / regex**, **Regex source**, **Group**.

| Type | Ví dụ selector |
| --- | --- |
| `JSON_PATH` | `$.amount`, `pointer:/amount`, `amount` |
| `REGEX` | `amount=(\d+)` với **Regex source** `BODY`, `HEADERS` hoặc `FULL_MESSAGE` và **Group** `1` |
| `HEADER` | `X-Request-Id` |
| `COOKIE` | `session` |
| `BODY_TEXT` | (không cần selector) |

Tên biến: chữ, số, `_ . -`, không bắt đầu bằng số, không trùng trong cùng watch. Biến không extract được sẽ bị bỏ qua kèm ghi chú; expectation dùng nó sẽ ra `ERROR`.

## Tham chiếu: observation

Cột: **Name**, **Source**, **Selector / regex**, **Items path**, **Key path**, **Value path**, **Value type**, **Auto number**, **Decimal sep**, **Group sep**, **Minor-unit scale**, **Strip regex**. Ô không áp dụng cho source đang chọn bị khoá.

| Source | Key tạo ra | Thiết lập |
| --- | --- | --- |
| `JSON_SELECTOR` | `name` | **Selector / regex**: `$.wallet.balance`, `pointer:/wallet/balance` hoặc `wallet.balance`. Phải chọn đúng một giá trị. |
| `JSON_COLLECTION` | `name[key]` cho mỗi phần tử mảng | **Items path** (JSONPath tới mảng; tự thêm `$.` nếu thiếu), **Key path** và **Value path** là dot path bên trong từng phần tử (`accountNo`, `balance.available`). |
| `REGEX` | `name` | Regex trên **body** của probe. Dùng named group `value` nếu có, nếu không thì group 1. |
| `REGEX_COLLECTION` | `name[key]` cho mỗi match | Regex có named group `(?<key>...)` và `(?<value>...)`, ví dụ `"id":"(?<key>\d+)","qty":(?<value>\d+)`. |

Tên phải duy nhất và không chứa `[` hay `]`. Collection dừng sau 10.000 phần tử (có ghi chú). Key trùng giữ giá trị đầu tiên.

**Value type** `NUMBER` đọc giá trị thành số thập phân chính xác (không dùng số thực dấu phẩy động); `TEXT` so sánh chuỗi thô. Giá trị NUMBER không đọc được giữ chuỗi thô và làm expectation dạng số ra `ERROR`.

Cách đọc số:

| Thiết lập | Tác dụng |
| --- | --- |
| Tick **Auto number** (mặc định) | Tự đoán dấu phân cách: nếu có cả `.` và `,`, dấu xuất hiện sau cùng là dấu thập phân (`1.234.567,89` -> 1234567.89); một loại lặp lại nhiều lần là phân cách nghìn (`1,234,567`); một dấu duy nhất theo sau đúng ba chữ số là phân cách nghìn (`1,234` -> 1234), còn lại là thập phân (`12,34` -> 12.34). |
| **Decimal sep** / **Group sep** | Dùng khi tắt **Auto number**. |
| **Minor-unit scale** | Chia cho 10^n (0-8). `123456` với scale 2 -> `1234.56` (số tiền lưu theo cent). |
| **Strip regex** | Bị xoá trước khi đọc. Mặc định `[^0-9.,\-]` bỏ ký hiệu tiền như `VND` hay `$`. |

`(1,000)` được đọc là -1000, dấu trừ ở cuối (`500-`) là số âm. Số trong JSON được đọc đúng như viết (`1.234` trong JSON vẫn là 1.234).

## Tham chiếu: expectation

Cột: **On**, **Key glob**, **Type**, **Expression**, **Expression 2**, **Tolerance**. Key glob khớp key của snapshot với `*` (chuỗi ký tự bất kỳ) và `?` (một ký tự): `balance[*]`, `balance[10??]`, `total`.

| Type | Đạt khi | Cần |
| --- | --- | --- |
| `CHANGED` | giá trị khác đi (hoặc xuất hiện/biến mất) | không |
| `UNCHANGED` | giá trị giữ nguyên | không |
| `DELTA_EQUALS` | `after - before = Expression`, trong phạm vi **Tolerance** | Expression; Tolerance tuỳ chọn (số thập phân không âm) |
| `DELTA_BETWEEN` | `Expression <= after - before <= Expression 2` | cả hai cận |
| `AFTER_AT_LEAST` | `after >= Expression` | Expression |

Cú pháp expression (cũng hiển thị trong khung **Expression grammar**): số thập phân chính xác, `+ - * /`, ngoặc, dấu trừ một ngôi, `min(a,b)`, `max(a,b)`, `abs(a)`, `round(a,scale)` (làm tròn half-up). Biến: request variable dạng `{{amount}}` hoặc `amount`, cùng với `before` và `after` của key đang kiểm tra.

```text
DELTA_EQUALS    -{{amount}}                                   trừ đúng số tiền, không phí
DELTA_EQUALS    -{{amount}} - max({{amount}} * 0.011, 5000)   trừ số tiền cộng phí
DELTA_BETWEEN   -{{amount}} - 10000   và   -{{amount}}        phí tối đa 10000
AFTER_AT_LEAST  0                                             số dư không bao giờ âm
DELTA_EQUALS    round(before * 0.05, 0)                       cộng lãi 5%
```

Placeholder không phải request variable của watch này chỉ cho cảnh báo khi lưu, nhưng sẽ ra `ERROR` khi chạy.

## Tham chiếu: hiển thị và timing

**Display & timing** > "Show the result on the Repeater response (any combination)":

| Tuỳ chọn | Repeater hiển thị |
| --- | --- |
| **Response headers (X-Corestra-Watch\*)** (mặc định bật) | `X-Corestra-Watch: <STATUS> changed=<n> fail=<n> settled=<yes/no> <ms>ms`, sau đó `X-Corestra-Watch-1`... mỗi key một header (tối đa 20, sau đó `X-Corestra-Watch-More`), và `X-Corestra-Watch-Note-<n>` cho mỗi ghi chú (tối đa 10). Chỉ ký tự ASCII. |
| **JSON envelope {"corestraWatch":…,"response":…}** | Body được thay bằng `{"corestraWatch":{status, rows, errors, notes...},"response":<JSON gốc>}`. Nếu body không phải JSON, dùng text block thay thế và có ghi chú. |
| **Text block prepended to the body** | Một khối `[Corestra Watch] ...` dễ đọc, một dòng trống, rồi body gốc. |
| **Burp notes + highlight** (mặc định bật) | Notes có thêm `Watch <name>: <STATUS> ...`; tô đỏ (FAIL/ERROR), xanh lá (PASS), vàng (CHANGED). |

| Trường timing | Mặc định | Khoảng | Ý nghĩa |
| --- | --- | --- | --- |
| **Probe timeout (ms)** | 5000 | 500-60000 | Thời gian tối đa cho một probe. |
| **Settle interval (ms)** | 700 | 100-30000 | Khoảng nghỉ giữa các probe AFTER. |
| **Stable captures needed** | 2 | 1-10 | Số lần capture AFTER giống hệt liên tiếp để coi là ổn định. 1 = lấy AFTER đầu tiên. |
| **Settle max (ms, 0 = no re-capture)** | 6000 | 0-300000 | Ngừng probe lại sau khoảng này và báo `settled=no`. |
| **Downstream flow wait (ms)** | 60000 | 1000-600000 | Khi request kích hoạt Auto Trigger, thời gian tối đa chờ các bước downstream trước khi chụp AFTER. |

## Board, nhiều account, Run và Transfers (v0.43–v0.44)

Phía trên view có hai chế độ: **Board** (mặc định khi đã có watch) và **Configure** (mỗi watch một tab trên trình sửa; `+` tạo mới, double-click đổi tên, kéo để đổi thứ tự, chuột phải Duplicate / Delete). Chưa có watch: nút **+ New watch**.

**Board.** Mỗi watch đang bật là một dòng. Ô trái: trạng thái, giờ chạy gần nhất, request kích hoạt (`POST /api/transfer (alice)`), **▶** Check now và **⟳** tự probe (Off / 5 s / 30 s / 1 min, mặc định Off, mỗi lúc một watch). Tiếp theo là một ô cho mỗi observation, mỗi account một dòng: giá trị sau request gần nhất và thay đổi before→after của chính request đó (`▲ +3` / `▼ -50` / `=`), `➜` = người gửi, sparkline theo từng account, viền xanh/đỏ theo expectation, nháy nhẹ khi đổi. Lần poll sau đọc ra giá trị khác thì thêm `now X`; giá trị không đọc được ghi `not read`, không bao giờ ghi `0`. Phía trên các ô là chip tham số của request (request variables trước, rồi tham số query/body; bỏ cookie).

**Nhiều account.** General › **Accounts**: tick tối đa 8 Auth Profile. Mỗi lần chạy probe lần lượt từng account bằng session của Session profile liên kết (bật nó trong Session Handler), giống lane FIXED của Manual Testing. Người gửi được nhận ra qua `X-Corestra-User` hoặc session Session Handler đã áp. Expectation có **Applies to**: All accounts / Triggering account / Other accounts.

**Run và Transfers.** Bấm một dòng Board để mở bên dưới: Console · **Run** · **Transfers** · History.
- **Run**: request mới nhất (hoặc dòng History bạn chọn): mỗi account một dòng với before, after, Δ của từng observation.
- **Transfers**: mỗi request một dòng, mới nhất trên cùng: giờ, request, người gửi, tham số, rồi cột Δ có dấu cho từng account × observation (`alice Δ balance_khr -10`, `bob Δ balance_usd +0.0024`). **Hide unchanged columns** bật sẵn; bấm tiêu đề để sắp xếp; chuột phải **Copy all as CSV**.

Corestra không tự quy đổi tiền tệ hay tự kết luận đúng/sai. Đọc tham số là "yêu cầu gì", cột Δ là "thực tế mỗi account mất/nhận bao nhiêu":

| Request | Dòng Transfers | Ý nghĩa |
| --- | --- | --- |
| alice → bob 10 KHR đổi sang USD | alice −10, bob +0.0024 USD | so với tỷ giá của bạn: có mất lẻ không? |
| alice → bob 10 KHR | alice −10, carol +10 | tiền vào nhầm account |
| alice → bob 10 KHR | alice −20, bob +10 | trừ hai lần |
| alice → bob 10 KHR | alice −10, bob +9.5 | phí không ai yêu cầu |

## Quản lý watch

Chuột phải danh sách **Watches**: **Add watch**, **Edit** (chuyển tới **General**), **Duplicate** (chép bản đã lưu gần nhất, ở trạng thái tắt, tên có "(copy)"), **Delete** và **Clear all…**. Các dòng trong bảng **Request variables**, **Observations** và **Expectations** được sửa trực tiếp (nháy đúp vào ô); chuột phải để có **Add variable** / **Add observation** / **Add expectation**, **Move up**, **Move down**, **Remove** (hoặc phím Delete) và **Clear all…**. Chuyển sang watch khác khi còn thay đổi chưa lưu sẽ hỏi "Discard unsaved changes...?". **Revert** nạp lại bản đã lưu.

Watch được lưu trong Burp project, đi kèm import/export ở tab **Project** (export sanitized và exclude-secrets cũng làm sạch request probe), và bị xoá khi dọn dữ liệu project. Kết quả và snapshot không bao giờ được lưu.

## Giới hạn và lưu ý

- Chỉ watch **đầu tiên** đang bật có scope khớp được dùng, theo thứ tự danh sách. Đặt watch cụ thể lên trên watch chung.
- Watch không bao giờ sửa request được gửi đi. Nó có thể sửa **response mà Repeater hiển thị** (header, envelope, text block): nhớ điều này khi copy response sang chỗ khác.
- Watch không nguyên tử. User khác, job nền hoặc request song song của chính bạn xen giữa BEFORE và AFTER sẽ hiện ra như thay đổi. Hãy test trên tài khoản ít hoạt động.
- Probe lỗi (timeout, status không phải 2xx, body không đọc được) được ghi thành lỗi; nếu BEFORE hoặc AFTER không có giá trị nào, status là `ERROR` và không expectation nào được kiểm tra.
- Expectation đang bật mà glob không khớp key nào làm kết quả thành `FAIL` (glob gõ sai hay tài khoản biến mất không được phép đạt âm thầm).
- Nếu Auto Trigger sửa một request variable trong request nó gửi, expectation vẫn dùng giá trị đọc trước đó (có ghi chú). Nếu Auto Trigger chặn request, watch bị bỏ qua.
- Probe là traffic của Corestra: Session Handler, Auto Trigger, Global Retry và Watch không xử lý lại chúng. Probe được gửi trực tiếp, không qua proxy pipeline.
- Watch đang chờ response bị huỷ sau 10 phút (tối đa 256 cùng lúc).
- Probe phải là endpoint chỉ đọc thật sự. Probe có tác dụng phụ sẽ chạy ít nhất hai lần mỗi lần Send.

## Xem thêm

- [Auto Trigger](VI-Auto-Trigger): flow được kích hoạt bởi request đang watch; Watch chờ các bước downstream của chúng.
- [Session Handler](VI-Session-Handler): inject Cookie/Authorization mà probe kế thừa.
- [Flowise Extract and Inject](VI-Flowise-Extract-and-Inject): cú pháp JSON path và regex selector.
- [Global Retry](VI-Global-Retry): retry diễn ra trước khi Watch nhìn thấy response.
- [Project Settings and Hotkeys](VI-Project-Settings-and-Hotkeys): import/export project.
