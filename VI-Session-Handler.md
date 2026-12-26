[English](Session-Handler) · **Tiếng Việt**

# Session Handler

**Session Handler** (sub-tab thứ ba của **Authentication**) giữ cho live traffic của Burp (Proxy, Repeater, Intruder, Scanner) luôn được xác thực. Mỗi **Session Profile** quy định nó áp dụng cho request nào (scope), dùng session của ai và inject như thế nào. Corestra đăng nhập khi cần, giữ session sống theo lịch, và đăng nhập lại khi một live response cho thấy session đã mất.

## Trước khi bắt đầu

- Thiết lập Auth Provider và mỗi actor một Auth Profile trong [Authentication](VI-Authentication). Session Profile dạng linked dùng lại chúng.
- Để chọn actor cho từng request (header, hotkey, popup), đọc [Chọn session](VI-Choosing-a-Session) sau trang này.

## Màn hình

- Bên trái: danh sách **Session profiles**. Mỗi dòng có avatar (Linked = avatar của Auth Profile, General = quả địa cầu, Standalone = phích cắm, Linked chưa gắn user = vòng nét đứt), dòng dưới ghi nguồn (`Linked · <provider>`, `Standalone`, `Default · matched last`) và pill trạng thái session (danh sách quá hẹp thì thành chấm màu trên avatar). Nút gạt ở mép phải bật/tắt profile ngay (bấm vào, hoặc chọn dòng rồi nhấn Space; tắt thì hỏi trước). Avatar mờ = profile tắt; viền xanh dương = đang tắt nhưng chạy nhờ có profile bật bind vào. Chuột phải để **Add profile**, **Rename**, **Duplicate**, **Delete profile**. Profile có sẵn **General** không đổi tên hay xóa được. Danh sách rộng 300 px mặc định; kéo mép để đổi và độ rộng được nhớ. Profile **Anonymous - <provider>** của mỗi Auth Provider luôn bật và không hiện ở đây (xem [Authentication](VI-Authentication#profile-anonymous-của-mỗi-provider)); session của Auth Profile đang archived cũng ẩn, có dòng ghi chú dưới danh sách.
- Thanh trên cùng: **Run Auth Now** kèm menu **▾** chạy từng bước xác thực, dòng trạng thái (kết quả xác thực) và **Send with session…** (cấu hình chung của project, xem [Chọn session](VI-Choosing-a-Session)).
- Các tab của profile đang chọn: **General**, **Scope**, **Injection**, **Extraction**, **Scheduler**, **State**. Injection và Extraction bị ẩn với profile dạng linked.

Chỉnh sửa chỉ áp vào traffic live sau khi bấm **Save** (hoặc **Ctrl+S**). Trước đó thanh dưới cùng ghi phần nào chưa lưu và nhắc rằng traffic live vẫn dùng bản đã lưu; **Revert** bỏ các chỉnh sửa. Save đánh dấu mọi giá trị không hợp lệ và nhảy tới ô đầu tiên. Có hiệu lực ngay: công tắc **Enabled**, **⇄ Session**, các lệnh login, tab **State** và thứ tự danh sách. Import project hoặc Danger Zone clean đợi tới khi bạn lưu hoặc bỏ chỉnh sửa.

## Linked và standalone

| | **Linked Auth Profile (recommended)** | **Standalone Flow (legacy)** |
| --- | --- | --- |
| Credentials và state | Của Auth Profile được liên kết (dùng chung với Access Testing, Auto Trigger, Manual Testing) | State riêng của profile |
| Login | Policy của provider (login/refresh/validate) | **Auth flow:** một flow Flowise |
| Hết hạn | Expiry / State TTL của provider | **TTL (s):** ở tab General (`0` = không hết hạn) |
| Injection | Injection rule của provider + Headers/Cookies của profile, tự động | **Injection** rule cục bộ dùng `{{session.key}}` |
| Extract từ live traffic | Không có (tab ẩn, không có rule cục bộ) | **Extraction** rule cục bộ ghi vào session state |
| CSRF token | Công tắc **Keep CSRF tokens fresh** của provider (xem [CSRF token](#csrf-token)) | Không có |
| Login lại khi mất session | **Failure** rule + **Target retry** + **Live resend** của provider | **Live re-login on failure match:** policy + Failure Rules + **Live resend:** ở tab General |
| Keep-alive | **Keep-alive flow** của provider | Scheduler chạy lại auth flow |

Dùng profile linked cho mọi cấu hình mới. Standalone được giữ cho project cũ và các flow chỉ dành cho session đặc thù.

## Thiết lập profile linked cho Alice

Ví dụ: Alice và Bob đăng nhập vào `app.example.com` qua provider `Retail Web Login`.

1. Việc tạo Auth Profile đã tự tạo các Session Profile đang tắt tên `Alice` và `Bob`. Chọn `Alice` trong **Session profiles**. (Nếu chưa có, chuột phải **Add profile** rồi đặt tên.)
2. Ở **General**: **Name:** `Alice`, **Authentication:** **Linked Auth Profile (recommended)**, **Auth Profile:** Alice. Bấm **Reload** nếu Alice được tạo khi tab này đang mở.
3. Ở **Scope**, quyết định request nào dùng Alice (mục kế tiếp). Profile tự tạo đã có sẵn `HEADER X-Corestra-User ^Alice$`.
4. Tùy chọn: ở **Scheduler**, tick **Scheduled re-auth**, every `240` seconds.
5. Bấm **Save**, rồi bật **Enabled** (cạnh ô tên, hoặc nút gạt trong danh sách).
6. Bấm **Run Auth Now**, rồi mở **State** để xem giá trị đã lấy được (hiện nguyên văn).
7. Trong Repeater gửi:

```http
GET /api/me HTTP/1.1
Host: app.example.com
X-Corestra-User: Alice
```

Corestra chọn profile Alice, inject `Authorization`/cookie của cô ấy theo rule của provider, và bỏ `X-Corestra-User` trước khi gửi.

Bạn không cần injection rule trên Session Profile: rule của provider chạy tự động. Profile linked không giữ rule cục bộ: chuyển profile sang **Linked Auth Profile** sẽ xoá rule Injection/Extraction cục bộ (có hỏi xác nhận), rule cục bộ do bản cũ lưu trên profile linked bị bỏ khi mở project. Muốn inject gì cho từng user thì cấu hình trong Auth Provider / Auth Profile.

**Clear state** trên profile linked xóa auth state dùng chung của actor (giữ credentials). Xóa Auth Profile vẫn giữ Session Profile; ô Auth Profile khi đó hiển thị `Missing Auth Profile`.

### Cách nhanh: Use for live traffic…

Chuột phải một Auth Profile → **Use for live traffic…** (cũng có nút trong drawer của Auth Profile, và nút **Live traffic…** trên dòng của nó trong [view Sessions](#thao-tác-nhanh-view-sessions-trên-rail)) làm hết các bước trên trong một hộp thoại:

- Bật Session profile linked của Auth Profile đó (tạo mới nếu chưa có).
- Chọn request nào nhận session: **mọi request trong target scope của Burp**, **request tới các host mà login flow của provider gửi tới** (không phân biệt hoa thường), hoặc **chỉ request có `X-Corestra-User: <tên>`** (mặc định khi tạo). **Requests from** giữ nguyên.
- Nếu Auth Provider chưa có failure rule nào, hộp thoại đề nghị thêm rule "session lost" status `401`, để traffic live tự login lại và gửi lại một lần. `403` không được đề nghị: ở đa số ứng dụng đó là từ chối hợp lệ; chỉ tự thêm trong provider khi 403 nghĩa là session hết hạn.
- **Apply and send test** lưu cài đặt rồi gửi một request chọn từ Proxy history gần đây (lọc theo lựa chọn scope) dưới tên user đó, giống traffic live (login khi cần, chạy injection rule), qua đường gửi riêng của Corestra. Kết quả ghi các rule đã inject, rule không đổi gì, status, kèm request đã gửi và response trong editor của Burp. Session chưa sẵn sàng (login lỗi, đang backoff) thì không gửi và hiện lý do.

## Scope: request nào dùng profile

### Requests from

**Requests from** (đầu tab **Scope**, áp dụng ở cả hai chế độ scope) chọn traffic live nào profile xử lý: **All Burp tools** (mặc định, profile cũ giữ nguyên) hoặc **Only:** Proxy, Repeater, Intruder, Scanner, Other (Target, Sequencer, Organizer, Burp AI, Recorded login replayer). **Also requests sent by other extensions** là lựa chọn riêng, phải tick rõ: bật nó thì request do extension khác gửi (ví dụ một extension fuzz) được gắn session này. Burp chỉ cho biết request đến từ một extension, không cho biết extension nào, nên hãy giữ scope hẹp (ví dụ header `X-Corestra-User`): request khớp scope của mọi extension đều nhận session, kể cả các công cụ như Autorize cố tình gửi session của user khác. Nguồn không được tick thì profile không khớp, request rơi xuống profile kế tiếp và cuối cùng là General. Dòng đầu của ô Preview nhắc lại lựa chọn này. Request do chính Corestra gửi (Flowise, Manual Testing, Access) không bao giờ bị lọc. Với profile standalone, cột **Tools** trên từng rule injection/extraction vẫn lọc hẹp thêm: rule chỉ cho một tool mà profile đã tắt thì không bao giờ chạy. **Select session** (Ctrl+Alt+S) hiện profile không nhận request Repeater là không chọn được (`not applied to Repeater requests`).

Ở **Scope**, **Scope mode:** là một trong hai:

- `BURP_TARGET_SCOPE`: request phải nằm trong Target scope của Burp. Các điều kiện Custom được giữ nhưng bị bỏ qua.
- `CUSTOM`: điều kiện riêng của Corestra.

Scope Custom có **Scope groups** bên trái (**Shared conditions** và các mục `Rule: <tên>`) và điều kiện của nhóm đang chọn bên phải, cùng ô **Preview** ở dưới tóm tắt scope đã lưu.

Logic:

```text
Có rule:        Shared AND (Rule 1 OR Rule 2 OR ...)
Không có rule:  Shared
Cả hai rỗng:    MỌI request
```

Mọi điều kiện trong một rule phải khớp cùng một request; host của rule này không bao giờ được ghép với header của rule khác.

### Scope đơn giản (một header)

1. **Scope mode:** `CUSTOM`.
2. Chọn **Shared conditions**, chuột phải bảng bên phải, **Add condition**.
3. Đặt **Type** `HEADER`, **Header name** `X-Corestra-User`, **Regex pattern** `^Alice$`.
4. Kiểm tra Preview, rồi bật profile.

### Nhiều host

1. Chuột phải **Scope groups**, chọn **Add scope rule**. Rule mới bắt đầu với HOST `(?!)` (không khớp gì). Đổi pattern thành `^app\.example\.com$`, rồi chuột phải **Rename rule…** và đặt tên `App`.
2. Thêm rule thứ hai với HOST `^admin\.example\.com$`, đặt tên `Admin`.
3. Chọn **Shared conditions** và thêm `HEADER / X-Corestra-User / ^Alice$`.

| Nhóm | Điều kiện |
| --- | --- |
| Shared conditions | HEADER · `X-Corestra-User` · `^Alice$` |
| App | HOST · `^app\.example\.com$` |
| Admin | HOST · `^admin\.example\.com$` |

Mỗi rule còn có thể có PORT, PROTOCOL, PATH hoặc HEADER riêng. Chuột phải một điều kiện và chọn **Move condition to…** để chuyển nó giữa các nhóm; **Remove rule** xóa cả nhóm. Tên phải duy nhất, không rỗng và không phải `Common` (dành cho shared conditions trong dữ liệu lưu).

### Các loại điều kiện

| Type | Kiểm tra | Ví dụ |
| --- | --- | --- |
| HOST | Host hoặc IP đích, không có scheme | `^api\.example\.com$` |
| PORT | Port của dịch vụ đích (không phải listener của Burp) | `^(443\|8443)$` |
| PROTOCOL | `http` hoặc `https` | `^https$` |
| PATH | Path không gồm query string | `^/api(?:/\|$)` |
| METHOD | HTTP method | `^(GET\|POST)$` |
| HEADER | Giá trị của header có tên đã nêu; header phải tồn tại | `X-Corestra-User` / `^Alice$` |
| BODY | Nội dung body dạng text | `operation=read` |
| JSON_PATH | Các giá trị mà JSON path trong Selector chọn từ body JSON (chỉ cần một giá trị khớp) | `$.user.role` / `^admin$` |
| GraphQL operation | Từng operation GraphQL trong body, viết dạng `mutation UpdateUser` (chỉ cần một operation khớp; pattern trống = mọi request GraphQL) | `^mutation (UpdateUser\|DeleteUser)$` |

- Pattern là Java regex, tìm ở bất kỳ vị trí nào (`find`). Neo giá trị chính xác bằng `^...$`, escape dấu chấm, thêm `(?i)` nếu không phân biệt hoa thường.
- Pattern trống nghĩa là "giá trị bất kỳ" (HEADER vẫn yêu cầu header tồn tại).
- Tên header không phân biệt hoa thường; dùng header đầu tiên có tên đó.
- Muốn lọc theo virtual host khác với đích, dùng `HEADER Host`.
- Regex sai hoặc HEADER thiếu tên bị **Save** đánh dấu và từ chối; traffic live giữ scope đã lưu.
- **GraphQL operation** parse body của mọi live request được kiểm tra; đặt nó trong cùng rule với `HOST`/`PATH` của endpoint GraphQL. Xem [GraphQL và WebSocket](VI-GraphQL-and-WebSocket).
- Scope phẳng kiểu cũ giữ nghĩa AND; Preview cảnh báo khi nhiều HOST trong shared phải cùng khớp. Chuyển các host thay thế vào các rule riêng.

Khi hai profile cùng khớp một request, profile đang bật đứng trước trong danh sách thắng; thứ tự ưu tiên đầy đủ có ở [Chọn session](VI-Choosing-a-Session).

## Injection và extraction (profile standalone)

Cột **Injection**: **Enabled**, **Target**, **Selector**, **Value Template**, **Write Strategy**, **Transforms (→)**, **Tools**.

- Target: `REQUEST_HEADER`, `REQUEST_COOKIE`, `REQUEST_QUERY_PARAMETER`, `REQUEST_FORM_FIELD`, `REQUEST_JSON_PATH`, các target regex và raw body.
- Value Template: `{{session.accessToken}}` (standalone). Dropdown gợi ý các key đang có trong state.
- Write Strategy: `OVERWRITE`, `APPEND`, `SKIP_IF_PRESENT`.
- Tools: **All tools** hoặc một phần của `PROXY`, `REPEATER`, `SCANNER`, `INTRUDER`, `EXTENSIONS`.

Cột **Extraction**: **Enabled**, **Source** (REQUEST/RESPONSE), **Extractor** (HEADER, COOKIE, JSON_PATH, REGEX, ...), **Selector**, **Regex Input**, **Group**, **Target Key**, **Transforms (→)**, **Tools**. Giá trị extract được cập nhật state của profile từ live traffic.

Chuột phải bảng nào cũng có **Add rule**, **Duplicate**, xóa. Cú pháp rule đầy đủ: [Extract và inject](VI-Flowise-Extract-and-Inject).

## Thiết lập profile standalone

1. Chuột phải **Add profile**, đặt **Name:**.
2. **Authentication:** **Standalone Flow (legacy)**, **Auth flow:** login flow trong Flowise, **TTL (s):** ví dụ `600`.
3. Thêm Injection rule, ví dụ `REQUEST_HEADER / Authorization / Bearer {{session.accessToken}} / OVERWRITE`.
4. Tùy chọn login lại khi mất session: **Live re-login on failure match:** `LOGIN_AND_RETRY_ONCE`, và thêm Failure Rules như `STATUS_CODE 401`. Để trống bảng nếu chỉ dựa vào TTL.

## Scheduler và đăng nhập khi cần

TTL và Scheduler khác nhau:

- **TTL** chỉ đánh dấu state đã cũ. Khi một request khớp đến mà state cũ hoặc chưa có, Corestra xác thực trước rồi mới gửi.
- **Scheduler** (tab **Scheduler**): tick **Scheduled re-auth**, đặt **every** N **seconds**, tùy chọn **Run at startup**. Với profile linked mà provider có **Keep-alive flow**, scheduler duy trì session bằng flow đó; nếu không, nó chạy lại xác thực.

Nút:

- **Run Auth Now** luôn chạy policy xác thực thông thường.
- **▾ → Keep-alive** chạy keep-alive flow của provider một lần (xem bên dưới).

Hành vi scheduler: kiểm tra mỗi giây, bắt đầu khoảng 5 giây sau khi load; interval tính từ lúc lần chạy thành công gần nhất kết thúc; mỗi actor một lượt maintenance tại một thời điểm; tối đa 4 actor song song; hàng đợi 64. Theo dõi ở **Project > Scheduler Jobs** (xem [Cài đặt project và hotkey](VI-Project-Settings-and-Hotkeys)). Giữ interval thấp hơn hẳn idle timeout của server. Keep-alive flow và các rule của nó được cấu hình trong [Authentication](VI-Authentication).

### Chạy từng bước xác thực theo yêu cầu

**Run Auth Now** chạy chính sách xác thực của provider ngay (validate → refresh → login theo fallback policy), kể cả khi state còn hạn. Nút **▾** cạnh nó (hoặc chuột phải Session profile, hay một dòng trong **Authentication > Auth Profiles**, → **Auth actions…**) chạy riêng từng bước:

- **Login**, **Refresh**, **Validate**, **Keep-alive**: chỉ chạy đúng flow đó, không fallback. Refresh lỗi không tự login; Validate lỗi chỉ báo, không đổi state; Keep-alive thấy phiên hết hạn cũng không tự login (và bỏ qua backoff của scheduler).
- **Auto (provider policy)**: giống Run Auth Now.
- **Expire now**: giữ giá trị nhưng đánh dấu hết hạn, request khớp tiếp theo sẽ xác thực lại (tiện để thử đường re-login). Khi không flow nào tự login cho user, session cũ thường vẫn được gửi; thông báo sau khi bấm cho biết trường hợp nào áp dụng. Muốn ngừng dùng nó thì chọn **Clear state**.
- **Clear state**: xoá giá trị đã lưu (credentials giữ nguyên).

Bước nào không chạy được vẫn hiện trong menu nhưng bị làm xám, kèm lý do (ví dụ provider chưa có refresh flow, keep-alive chưa bật, chưa có state thì phải login trước). Profile standalone chỉ có login flow; muốn refresh/validate/keep-alive thì liên kết Auth Profile.

### Sửa state bằng tay

Tab **State** liệt kê mọi giá trị đã lưu kèm **Type** (`value` với profile standalone; `variable`, `header`, `cookie` với Auth Profile liên kết) và thời điểm hết hạn. Chuột phải: **Add value…**, **Edit…** (double-click / Enter; đổi key, value hoặc type), **Delete**, **Copy placeholder** (Ctrl+C) / **Copy value** (Ctrl+Shift+C), **Set expiry…** (sau N giây, không hết hạn, hết hạn ngay) và **Undo last edit** (một bước).

- State của profile liên kết chính là state của Auth Profile, nên sửa ở đây thì các lần chạy Access Testing của actor đó cũng thấy.
- Nếu login, refresh hay live extract đổi state trong lúc đang sửa, lần lưu bị từ chối và bảng nạp lại.
- Giá trị sửa tay giữ đến khi lần login, refresh hoặc extract tiếp theo ghi đè.
- Sửa giá trị mà để nguyên thời điểm hết hạn thì hạn được tính lại từ giá trị mới (`exp` của JWT, không có thì là không biết). Dán một JWT đã hết hạn thì vẫn được gửi, để bạn thử server có kiểm tra `exp` không; nhãn trạng thái khi đó ghi **JWT ended · still sent**.
- Muốn lấy mọi giá trị từ một request trình duyệt đã đăng nhập thay vì dán tay, dùng [Take session for](VI-Authentication#lấy-session-từ-một-request-của-browser).

## Đăng nhập lại trước khi JWT hết hạn

Khi auth flow extract được JWT (giá trị thô hoặc `Bearer <jwt>`) vào một biến mà injection rule đang bật sử dụng, Corestra coi session hết hạn sớm hơn `exp` của token một chút: 30 giây, hoặc 20% thời gian còn lại với token ngắn. `iat` dùng để bù khi đồng hồ server chạy nhanh. Scheduler và đăng nhập khi cần dùng thời điểm này nên token được làm mới trước khi hết hiệu lực.

- Chỉ rút ngắn thời hạn đã cấu hình, không kéo dài. **TTL (s)** standalone bằng `0` thì JWT tự quyết định thời hạn; **State TTL** của provider bằng `0` vẫn nghĩa là auth cho mọi target.
- JWT không được injection rule nào dùng (id_token, CSRF, MFA token) bị bỏ qua.
- Token còn dưới 10 giây (đã hết hạn, lệch giờ, server trả lại token cũ) bị bỏ qua, nên JWT không bao giờ gây vòng lặp login.
- Tắt ở **Project > Extension**: "Re-authenticate shortly before an extracted JWT expires".

## Đăng nhập lại khi live traffic báo mất session

TTL không phát hiện được token bị thu hồi sớm. Session Handler đối chiếu từng live response của profile với điều kiện bạn cấu hình; không có điều kiện thì không làm gì.

- **Linked**: các **Failure** rule đang bật và **Target retry** của provider. `REFRESH_AND_RETRY_ONCE`, `LOGIN_AND_RETRY_ONCE`, `REFRESH_THEN_LOGIN_AND_RETRY_ONCE` xác thực lại và có thể gửi lại request lỗi một lần bằng session mới; Burp nhận response của lần gửi lại. `NO_RETRY` giữ nguyên.
- **Standalone**: **Live re-login on failure match:** với `LOGIN_AND_RETRY_ONCE` (chạy lại auth flow rồi gửi lại một lần) hoặc `NO_RETRY`, cùng bảng Failure Rules riêng (`STATUS_CODE`, `HEADER_EXISTS`, `BODY_CONTAINS`, `BODY_NOT_CONTAINS`, `JSON_PATH`).
- **Live resend** (của provider với linked, hàng **Live resend:** với standalone) quyết định được phát lại gì: chỉ các **Methods** trong danh sách (mặc định `GET, HEAD, OPTIONS`) được gửi lại, và request có path khớp **Never re-login / resend paths** (mặc định logout/signout/revoke) không bao giờ kích hoạt login lại. Xem [Xác thực](VI-Authentication#live-resend).

Cơ chế bảo vệ:

- Mỗi session bị mất chỉ xác thực lại một lần; các response khác của nó đang bay được gửi lại bằng session mới mà không login thêm.
- Login tự động thất bại (login khi cần, login lại từ live traffic, theo lịch) thì các lần sau chờ 30 giây, rồi 1, 2, 4, tối đa 5 phút, để Intruder hay Scanner không bắn dồn vào endpoint login hoặc khóa tài khoản. Login lại "vô ích" cũng tính là thất bại: request gửi lại vẫn khớp failure rule (ví dụ rule khớp một 403 vốn là từ chối bình thường), hoặc quá 5 lần login lại trong một phút.
- Sau 5 lần thất bại liên tiếp, profile **tạm dừng** (paused): không login tự động nữa cho tới khi bạn bấm **Retry now** trong [view Sessions](#thao-tác-nhanh-view-sessions-trên-rail). Login thủ công thành công, **Clear state**, **Expire now**, sửa state hay lưu profile cũng xoá backoff. Backoff và tạm dừng chỉ ở runtime.
- Token xoay vòng và thời hạn: xem [Token xoay vòng trong một session](#token-xoay-vòng-trong-một-session).
- Request gửi lại được dựng từ request gốc: `{{auth.*}}` render lại bằng session mới và rule Append chỉ thêm một lần. Phần mà handler khác đã đổi (Auto Trigger, extension khác) được giữ nguyên. Session mới chưa sẵn sàng thì không gửi lại, trừ khi chính sách là **Send anyway**.
- Trang lỗi không bao giờ được dùng làm nguồn cho extraction rule.
- Lần gửi lại đi thẳng (không qua Proxy Pipeline) và là traffic của Corestra, nên Session Handler và Auto Trigger không xử lý lại. History hiển thị request gốc; công cụ nhận response của lần gửi lại.
- Mọi bước ghi vào tab [Log](VI-Log) của Corestra (area **Session**) dưới trace `L-<message id>` của request sống: Failure rule khớp, lần login lại và auth flow của nó, request có được gửi lại không và vì sao. Lane Manual Testing bị hỏng vì lần login lại đó sẽ ghi nó là nguyên nhân.

Global Retry chạy trước Session Handler, nên response báo mất session sau khi retry vẫn kích hoạt login lại. Xem [Global Retry](VI-Global-Retry).

## Token xoay vòng trong một session

Áp dụng cho profile linked có provider dùng rule **Live extract** (v0.56.1):

- Response mang **session token mới** (giá trị mà login hoặc refresh flow cũng extract và một injection rule đang dùng) làm **State TTL** của provider tính lại từ lúc đó, không vượt quá `exp` của JWT. Giá trị khác, ví dụ CSRF token, chỉ được cập nhật chứ không kéo dài hạn. TTL `0` vẫn nghĩa là auth cho mọi target.
- Việc này tự động, không có công tắc. App có hạn tuyệt đối (ví dụ 8 giờ dù vẫn đang dùng) cần **Failure** rule để Corestra biết session đã mất.
- **Login lại** xoá các giá trị Live extract mà login flow không trả về, nên CSRF token cũ không đi cùng session mới. Trong lúc chưa response nào mang giá trị mới, request được gửi **không có field đó**; đây không tính là "chưa sẵn sàng". (Field do [CSRF token](#csrf-token) xử lý thì được gửi nguyên như đã viết.) Giá trị mà login phải trả về mà thiếu thì vẫn chặn.
- Trong login hoặc refresh flow, extractor hỏng làm flow dừng thay vì dùng giá trị cũ.
- Token xoay trong lúc Manual chạy với session đã ghim, hoặc giữa các step của Auto Trigger, không còn làm dừng lượt chạy: step kế tiếp dùng token mới. Login lại hoặc sửa state bằng tay vẫn làm dừng.
- Cookie extract từ response lấy `Set-Cookie` **cuối cùng** của tên đó như trình duyệt; cookie bị xoá là không có giá trị.

Profile standalone thì khác: live extract không bao giờ kéo dài hạn.

## CSRF token

Request đã capture giữ nguyên CSRF token lúc capture. Khi app đã cấp token mới, gửi lại request đó từ Repeater, Proxy hay Manual Testing sẽ bị từ chối. Khi bật **Keep CSRF tokens fresh**, Corestra đọc token trong các response mà session của user nhận được và đặt đúng token vào request kế tiếp của user đó. Một danh sách tên dùng cho cả app: không cần flow hay extract rule cho từng trang, từng form.

1. Ở **Authentication > Auth Providers**, mở provider và chọn **Live traffic > CSRF tokens**.
2. Bật **Keep CSRF tokens fresh** (mặc định tắt).
3. Kiểm tra **Token fields**: tên các form field, query parameter, JSON key và header mang token. Các tên phổ biến đã có sẵn (`_token`, `_csrf`, `csrf_token`, `authenticity_token`, `csrfmiddlewaretoken`, `__RequestVerificationToken`, `X-CSRF-Token`, `X-XSRF-TOKEN`, …). Tên khác thì gõ vào rồi bấm Enter. Tên field phân biệt hoa/thường, tên header thì không. **Add common names** thêm lại các tên phổ biến bạn đã xoá.
4. Bấm **Ctrl+S** hoặc đóng drawer; cả hai đều lưu.
5. Dùng session của user này mở trang có token, rồi gửi request. Trong Repeater: gửi GET của trang với `X-Corestra-User: Alice` (hoặc chọn session bằng Ctrl+Alt+S), rồi gửi POST với cùng header.

**Corestra không bao giờ tự gọi trang.** Nó chỉ đọc response của các request bạn gửi: thẻ `<input>` và `<meta>` trong HTML, JSON, response header, và hai cookie `XSRF-TOKEN`, `csrftoken`.

Chỉ thay field đã có trong request; không bao giờ thêm field. Áp dụng cho query, form URL-encoded và multipart (file upload giữ nguyên), JSON body và header.

### Token nào được gửi

1. Token đang có trong request mà session này đã nhận và chưa gửi lần nào thì giữ nguyên, nên hai tab trình duyệt đang mở vẫn gửi đúng token của mình. Request của trình duyệt (Proxy) giữ mọi token session này từng nhận.
2. Token của form gửi tới cùng path, ưu tiên form có cùng query (`index.php?r=…`) và cùng `_method`.
3. Token của cả trang (`<meta>`, header, JSON).
4. Token của form khác. Đây là phỏng đoán, nên không dùng cho request của trình duyệt, cũng không dùng khi app cấp token riêng cho từng form hoặc từng hành động.
5. Cookie `XSRF-TOKEN` hoặc `csrftoken`, cho field và header đi cùng cookie đó.

Trong mỗi nhóm, token mới nhất được dùng. Corestra còn nhận ra hai trường hợp từ các trang đã thấy:

- Cùng một token ở nhiều chỗ là token chung của cả session: luôn dùng cái mới nhất.
- Token quay lại sau khi đã thấy token khác (nonce của WordPress) là token dùng lại được: giữ nguyên cho tới khi chính trang của nó có token mới.

Những điều khác cũng áp dụng:

- **Cookie đi cặp**: khi thay token, cookie CSRF có sẵn trong request (`csrftoken`, `XSRF-TOKEN`, `.AspNetCore.Antiforgery.*`, `__RequestVerificationToken`, …) đổi sang cookie của trang đã cấp token. Thiếu cookie thì không thêm.
- **Rule của bạn được ưu tiên**: rule **Injection** của provider cho cùng field hoặc cùng cookie sẽ thắng, và [Auto Trigger](VI-Auto-Trigger) chạy sau nên cũng thắng. Trong live traffic, giá trị viết dạng `{{auth.…}}` cũng được giữ (trong Proxy chỉ được điền khi bật **Variables in Proxy**, nếu không thì gửi nguyên văn); `{{profile.…}}` thì không.

### Xem Corestra đã làm gì

- **Đã thay**: response có thêm header `X-Corestra-Csrf: replaced _token from /form; …`, vì Burp vẫn hiện request như bạn gõ. [Log](VI-Log) có INFO `CSRF token replaced: …`.
- **Chưa biết token nào**: field được gửi như đã viết. Log có WARN `CSRF field sent as written: …` kèm lý do. Với live traffic, [Why this session](#why-this-session) hiện `1 not applied` và lý do trong phần chi tiết, ví dụ `Not applied: CSRF _token: no token seen yet on app.example.com; …`. Mở trang bằng session này rồi gửi lại.
- **Đã gửi một lần** mà vẫn là token mới nhất: token được giữ, Why this session hiện `CSRF … kept: already sent once…`. Nếu server từ chối thì đó là token dùng một lần: mở lại trang trước mỗi lần gửi.

Ở Repeater, Intruder và Manual Testing, header này của response còn cho biết vì sao một field được giữ nguyên. Scanner không có header, hãy xem Log.

### Tự đặt giá trị CSRF

- **Token sai hoặc token của user khác**: thêm header `X-Corestra-Csrf: keep` vào request. Các field CSRF được gửi đúng như bạn viết, header này bị xoá trước khi gửi. Không có nó, giá trị của bạn bị thay bằng token hợp lệ, kể cả payload của Intruder và Scanner, và server trông như không kiểm tra token.
- **Thiếu token, token rỗng hoặc hai token**: xoá field, để trống giá trị, hoặc viết field hai lần ở cùng một chỗ (query hoặc body) với giá trị khác nhau. Cả ba trường hợp Corestra đều không đụng vào.
- **Token dùng một lần trong Intruder**: Corestra không tự mở trang, nên từ request thứ hai token đã dùng rồi. Hãy dùng [Auto Trigger](VI-Auto-Trigger): GET trang, extract token rồi gửi. Nếu mỗi response trả về token kế tiếp, chỉ cần resource pool 1 request đồng thời.

### Giới hạn của CSRF token

- Chỉ live traffic và [Manual Testing](VI-Manual-Testing#chọn-session), và chỉ Session profile liên kết với Auth Provider. Không áp dụng cho profile Standalone, Flowise, các step do Auto Trigger chạy, Access Testing (kể cả **Test this request as other actors…**), Shadow replay hay WebSocket as actors. Ở đó request giữ token của user lúc capture, nên 403 hoặc 419 có thể do kiểm tra CSRF chứ không phải do phân quyền.
- Không thấy: token nằm trong `<script>`, link hoặc thuộc tính `data-*`, token do JavaScript tạo ra, và token trong URL path. Token trong query của request trình duyệt được giữ nguyên. Ở Repeater, token lấy từ link hoặc JavaScript có thể bị thay bằng token cùng tên của trang: dùng `X-Corestra-Csrf: keep`.
- Khi nhiều form có token riêng cùng gửi tới một path (WordPress `options.php`) hoặc được script gửi tới path khác, hoặc hai app chung một host, hãy mở lại đúng trang trước khi gửi lần thứ hai. `X-Corestra-Csrf` cho biết token lấy từ trang nào.
- Trang HTML trên 5 MB và JSON trên 2 MB không được đọc; cảnh báo có ghi lý do này.
- Chỉ nhận token từ chính host nhận request. Token lưu riêng theo host và port (80 và 443 tính là một).
- Token chỉ nằm trong bộ nhớ và bị quên khi session đổi (login, refresh, [Take session for](VI-Authentication#lấy-session-từ-một-request-của-browser), **Clear state**, **Expire now**, sửa state, keep-alive lỗi) và khi khởi động lại Burp. Login flow của chính Corestra không được đọc, nên sau khi login hãy mở lại trang. Vì vậy request gửi lại sau khi [login lại từ live traffic](#đăng-nhập-lại-khi-live-traffic-báo-mất-session) thường vẫn mang token cũ.
- Import file project tạo trước khi có tính năng này bằng **Merge** hoặc **Replace** sẽ tắt nó ở các provider có trong file; chọn **Keep** để giữ.

## Khi session chưa sẵn sàng (fail closed)

Một profile có login được coi là **chưa sẵn sàng** khi login khi cần thất bại, login đang backoff hoặc tạm dừng mà session đã lưu đã hết hạn, hoặc một injection rule không có giá trị. Cách xử lý đặt theo Auth Provider (**Live traffic**) hoặc trên profile standalone:

| Lựa chọn | Tác dụng |
| --- | --- |
| **Corestra response** (mặc định) | Burp nhận `HTTP/1.1 503` với `Corestra: session 'Alice' not ready (login failed: …)` và header `X-Corestra-Blocked`. Không gì tới target, nên identity đã capture hoặc đã cũ không bao giờ bị gửi đi. |
| **Drop** | Bỏ request. |
| **Send anyway** | Gửi nguyên trạng (hành vi cũ), kèm một WARN trong Log. |

- Profile không có login (chỉ inject/extract, ví dụ General lấy token từ traffic Proxy) không bao giờ bị chặn.
- Session còn hạn vẫn được dùng trong lúc login lại đang backoff.
- Session mà không flow nào làm mới được thì dùng tới khi một JWT trong đó qua `exp`; sau đó request dừng với thông báo lấy lại session. Xem [Session đã lấy dùng được bao lâu](VI-Authentication#session-đã-lấy-dùng-được-bao-lâu).
- Request ghi tên user bằng `X-Corestra-User` (hoặc màu PwnFox đã gán) chỉ được phục vụ bởi profile của chính user đó và không bao giờ rơi về General; xem [Chọn session](VI-Choosing-a-Session#header-đánh-dấu-x-corestra-user).

## Strip captured identity

**Strip captured identity** (Auth Provider → **Live traffic**, mặc định tắt): trước khi inject session của user liên kết, gỡ cookie, header và query parameter của identity lúc capture: các tên mà rule của provider đặt và các tên session thông dụng như `PHPSESSID`, `token`, `Authorization`, cùng cookie đăng nhập của các nền tảng phổ biến. Nhờ vậy request capture bằng Alice mà gửi dưới tên Bob không còn mang cookie của Alice.

- Cookie đăng nhập của nền tảng: `.ASPXAUTH`, `.AspNetCore.Cookies` (và các mảnh `C1`, `C2`, …), `.AspNet.ApplicationCookie`, `FedAuth`, `rtFa`, `LtpaToken`, `LtpaToken2`, `MYSAPSSO2`, `wordpress_logged_in_*`, `wordpress_sec_*`.
- Cookie CSRF, load balancer, WAF và tuỳ chọn giao diện được giữ.
- Các tên này cũng bị gỡ ở mọi nơi Corestra bỏ identity đã capture: profile Anonymous, Access Testing, Shadow replay, WebSocket as actors và tuỳ chọn của actor Manual Testing.

Rule của provider inject vào Body JSON, Body form hay Path (dữ liệu cũ) không có tác dụng ở đâu cả, kể cả Access Testing; Session Handler ghi một WARN cho mỗi rule như vậy và vẫn gửi request bằng các rule còn lại (kể cả Manual Testing và session đang bind). Viết `{{auth.…}}` ngay trong request thay cho nó.

## Trong lúc làm mới session

Khi một profile đang xác thực, các request khớp sẽ chờ, rồi render toàn bộ injection rule từ state mới nhất, nên các cookie như `JSESSIONID` và `token` luôn đến từ cùng một lần login. Response của request gửi trước khi làm mới không thể ghi đè state mới. Response không có request đi kèm được theo dõi sẽ được chuyển tiếp mà không extract. Traffic login của chính Corestra qua Proxy Pipeline không bao giờ được dùng cho live extraction.

## Tình huống: session mới nhưng action vẫn trả về trang login

Việc làm mới chỉ làm mới xác thực; nó không dựng lại page, form hay transaction context của ứng dụng. Một `POST` đang chờ có thể mang cookie mới nhưng hidden field (page ID, processor ID, các field session ID) từ form được render cho session cũ, và server trả redirect về login.

Cách xác nhận: sau khi làm mới, mở lại trang bằng session mới, lấy hidden field của nó và gửi action với các field đó; so sánh với field cũ kèm cookie mới.

Cách sửa:

1. Giữ Auth Provider chỉ cho việc login (cookie, token).
2. Dựng một step setup mở lại trang bằng session hiện tại và extract hidden field. Bấm **Suggest** ở step action để có sẵn các rule này ([đọc được gì](VI-Flowise-Extract-and-Inject#form-html-và-redirect)), hoặc tự viết regex trên Response/Body với capture group 1.
3. Inject các field đó vào action bằng `REQUEST_FORM_FIELD` / `OVERWRITE`.
4. Với live traffic, chạy qua [Auto Trigger](VI-Auto-Trigger) trên request action; trong Access Testing dùng setup flow hoặc prefix của flow target ([Flow target](VI-Access-Testing-Flow-Targets)).

Khi chỉ có field CSRF bị cũ thì không cần flow: bật [CSRF token](#csrf-token), mở lại trang bằng session mới rồi gửi action.

Đồng thời cho success rule của provider dựa vào dấu hiệu đã đăng nhập, không chỉ `200`, và chỉ bật gửi lại sau khi login lại cho operation chịu được việc gửi hai lần.

## Session handling rule của Burp (tùy chọn)

Corestra cũng đăng ký session-handling action của Burp tên **Corestra: run prerequisite flows**. Trong session handling rules của Burp, thêm action "Invoke a Burp extension" và chọn nó; mọi flow đang bật có tick **Register as session-handling prerequisite** sẽ chạy trước request (lỗi không chặn request). Request gốc không bị sửa; flow tác động qua các request của chính nó. Đa số cấu hình không cần cách này; Session Profile đơn giản hơn.

## Bind profile sang session của user khác

Dùng để test bằng user khác mà không cấu hình lại profile luôn bật (vd. **General**, linked `admin`, hoặc linked với **Auth Profile = None — no user**):

1. Chọn **General**. Phía trên các tab của editor, dải **⇄ Session** hiện **None — own session** (thấy ở mọi tab; chuột phải → **Bind to session…** cũng mở ô này).
2. Chọn một linked profile khác, vd. **Alice** (profile tạo cho Auth Profile Alice; có thể đang tắt). Dải được tô màu.
3. Danh sách hiện `General  → Alice` (ghi chú màu nổi); bản thân Alice không có ghi chú, các popup chọn khác chỉ hiện tên. Quay về: chọn **None** hoặc bấm **↺**.

Khi đang bind, General vẫn quyết định request nào thuộc nó (scope của chính nó), nhưng mỗi request được xử lý y như của Alice: injection của provider theo Alice, giá trị `{{auth.*}}`/`{{credentials.*}}`/`{{session.*}}`, login khi cần, re-login khi mất session, cập nhật state. State của General không bị đụng, nên chọn **None** là quay về ngay, không cần **Run auth now**. Xem profile đích thì dải hiện **⇄ Used by …** kèm **Release**, tháo mọi bind trỏ vào nó.

- **Auth Profile = None — no user** (chế độ Linked): profile khớp scope nhưng không làm gì (không login, inject, extract, scheduler; request đi qua nguyên vẹn) cho tới khi bind. Hiện `General  (no user)`. Làm nguồn bind được, không làm đích được.
- **Thứ tự = ưu tiên:** profile bật đầu tiên có scope khớp sẽ thắng; General luôn ở đầu làm fallback. Kéo thả để sắp xếp, hoặc **Alt+↑/↓** / chuột phải **Move up/down**.
- Nguồn phải ở chế độ Linked, đích phải có Auth Profile; một bước (đích không được bind tiếp, profile đang bind không làm đích được); nhiều profile có thể cùng một đích. Danh sách chọn làm mờ profile không hợp lệ và ghi lý do.
- Đích đang tắt vẫn dùng được (kể cả scheduler/keep-alive) khi có profile đang bật bind vào nó.
- Chỉ giữ lúc Burp chạy: không lưu vào project, mất khi unload/restart. Xoá profile hoặc chuyển sang standalone thì bind tự tháo.
- Ghi chú bind hiện cạnh tên ở mọi nơi: danh sách và banner này, **Ctrl+Alt+S**, lựa chọn **Send with session…**, **Ctrl+Alt+H**, **Ctrl+Alt+V**, chip actor và lựa chọn session của Manual Testing.
- Request đã chuẩn bị xong lúc bind/tháo bind vẫn gửi bằng session cũ.
- Session dùng chung: re-login do traffic qua General làm mới state Auth Profile Alice cho cả Access Testing và Manual Testing.
- Manual Testing không cho chạy hai actor rơi vào cùng một session (actor scoped khi General → Alice cùng actor cố định Alice). Access Testing không đi qua Session Handler nên không bị ảnh hưởng.

## Thao tác nhanh: view Sessions trên rail

Biểu tượng chìa khoá ở đầu nhóm **Live traffic** của thanh icon bên phải (phím `Ctrl+Alt+U`, đổi được trong Project > Hotkeys; command palette: "Open Sessions") mở view **Sessions**. Tab Session Handler vẫn là nơi sửa scope, rule và state; view này chỉ để thao tác nhanh khi đang test ở tab khác.

- **Live session handling** (công tắc trên cùng, lưu theo project, mặc định bật): tắt để tạm dừng mọi thứ Session Handler làm trên traffic live của Burp — inject session, live extract, re-login/resend và Burp session rules ("Corestra: run prerequisite flows"). Request đi qua nguyên vẹn. Flowise, Manual Testing và Access Testing **không** bị ảnh hưởng. Khi đang tạm dừng, biểu tượng trên rail có chấm cam và tooltip ghi "paused"; Log ghi một dòng INFO mỗi lần bật/tắt (từng request bị bỏ qua chỉ ghi ở mức DEBUG).
- **Variables in Proxy** (công tắc thứ hai, mặc định tắt): render mọi `{{biến}}` (`{{credentials.…}}`, `{{auth.…}}`, `{{profile.<tên>.…}}` …) trong traffic Proxy tới các host được phép; **Settings…** mở **Project > Variables** để chọn loại biến và host. Xem [Giá trị và Transform](VI-Flowise-Values-and-Transforms).
- Mỗi Session profile một dòng, theo thứ tự ưu tiên match: avatar (như danh sách Session Handler; mờ = tắt), tên, trạng thái (`12 min left`, `valid · no expiry`, `expired`, `not authenticated`, `no user` = slot linked chưa có user, `disabled`, `user or provider off` = Auth Profile hoặc Auth Provider của nó đang tắt, `JWT ended · still sent`, `expiry passed · still sent`), dòng phụ ghi Auth Provider (hoặc Standalone) và lần đổi auth gần nhất kèm giờ và trace id để tìm trong Log.
- **Tình trạng login**: khi login đang lỗi, pill hiện `Login failing · retry in 27 s` hoặc `Paused after 5 failed logins` (rê chuột xem lỗi cuối), dòng có nút **Retry now** (xoá backoff và login ngay) và icon trên rail có chấm cảnh báo. Xem [đăng nhập lại](#đăng-nhập-lại-khi-live-traffic-báo-mất-session).
- **Enable**: khi một request gọi tên profile đang tắt bằng `X-Corestra-User`, view đề nghị bật profile đó.
- **Live traffic…**: mở [Use for live traffic…](#cách-nhanh-use-for-live-traffic) cho Auth Profile của dòng đó.
- **⇄** (chỉ profile Linked): bind nhanh sang session của profile khác, cùng luật với dải "⇄ Session" trong Session Handler (một bước, chỉ runtime); **↺** quay về session của chính nó. Profile đang được profile khác dùng hiện "⇄ used by …".
- **▶ Auth ▾**: cùng menu **Run Auth Now** (Login, Refresh, Validate, Keep-alive, …), chạy nền; mục không chạy được vẫn hiện kèm lý do.
- **Open**: chuyển sang **Authentication > Session Handler** và chọn đúng profile đó.
- **Công tắc** ở mép phải: bật/tắt profile (tắt sẽ hỏi lại, kèm những gì ngừng hoạt động).

### Why this session

Công tắc trên cùng của view (**Sessions | Why this session**) mở trang liệt kê 200 live request gần nhất mà Session Handler đã xem, mới nhất trước (chỉ runtime, không lưu; **Clear** để xoá):

- giờ, tool, request, session đã dùng (`Nguồn ⇄ Đích` khi bind, `none` khi không có);
- lý do: `X-Corestra-User: Bob`, `PwnFox green → X-Corestra-User: Bob`, `scope: Host ~ ^api$ · rule 'Admin'`, `General (no other profile matched)`, `Send with session: chosen in the dialog`, `no session profile matches this Proxy request`, `live session handling is paused`;
- kết quả: `sent with session`, `stopped: Corestra 503 (…)`, `dropped (…)`, `sent anyway: session not ready (…)`, kèm `1 not applied` khi một rule hoặc CSRF token không áp được, hoặc một biến trong Proxy được gửi nguyên văn, kèm phía response (`session lost, re-login, resent`).

**Show** lọc theo session (hoặc **No session**). Chọn một dòng để xem lý do, các injection rule đã chạy và rule không đổi gì (kèm lý do), request Corestra đã gửi và response trong editor của Burp (bản sao tối đa 64 KB mỗi message, tổng 8 MB, cũ nhất bị bỏ trước). Request do chính Corestra gửi (Flowise, Manual Testing, Access, resend) không được liệt kê.

## Giới hạn và lưu ý

- **Add profile** tạo `New Profile` ở trạng thái **đang bật**, scope `BURP_TARGET_SCOPE` và liên kết với Auth Profile đang bật đầu tiên. Nó có thể inject vào traffic trong scope ngay lập tức; bỏ tick **Enabled** trong lúc cấu hình.
- Với profile linked, provider injection áp cho mọi tool; rule của provider không có bộ lọc tool.
- Profile linked không giữ Injection/Extraction rule cục bộ. Ký AWS SigV4 theo từng user và live extraction (cookie/token xoay vòng) cấu hình trên Auth Provider: dòng Injection `AWS_SIGV4` và tab **Live extract** (xem [Authentication](VI-Authentication)).
- Profile **General** (Burp target scope) chỉ được dùng khi không có profile đang bật nào khác khớp; kiểm tra nó khi thấy injection ngoài dự kiến.
- Chỉ `X-Corestra-User` và `X-PwnFox-Color` bị bỏ trước khi gửi. Các header chọn session khác bạn đưa vào scope (ví dụ `X-User`) sẽ đến server.
- Traffic từ extension khác bị bỏ qua trừ khi session binding của Auto Trigger bắt nó; traffic của chính Corestra không bao giờ được xử lý.
- Access Testing dùng transport cách ly actor; Session Handler không bao giờ ghi đè actor đang được test.
- "Dùng được" là theo state và TTL cục bộ của Corestra; server có thể đã thu hồi session sớm hơn.

## Xem thêm

- [Chọn session](VI-Choosing-a-Session)
- [Authentication](VI-Authentication)
- [Công thức xác thực](VI-Auth-Recipes)
- [Auto Trigger](VI-Auto-Trigger)
- [Global Retry](VI-Global-Retry)
- [Cài đặt project và hotkey](VI-Project-Settings-and-Hotkeys)
- [Xử lý sự cố](VI-Troubleshooting)
