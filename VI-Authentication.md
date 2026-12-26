[English](Authentication) · **Tiếng Việt**

# Authentication

Tab **Authentication** định nghĩa Corestra đăng nhập như thế nào và đăng nhập với tư cách ai. **Auth Provider** mô tả cách đăng nhập một lần (chạy flow nào, inject kết quả ra sao, nhận biết thành công/thất bại thế nào). **Auth Profile** là một actor thật (Alice, Bob, Admin, Anonymous) với credentials và auth state riêng. Session Handler, Auto Trigger, Manual Testing và Access Testing đều dùng lại các đối tượng này, nên bạn chỉ dựng login một lần và dùng ở mọi nơi.

## Trước khi bắt đầu

- Dựng login flow (và tùy chọn refresh, validate, keep-alive flow) trong Flowise trước. Dropdown của provider chỉ liệt kê flow đã có trong Flowise. Xem [Flowise flow và step](VI-Flowise-Flows-and-Steps) và [Extract và inject](VI-Flowise-Extract-and-Inject).
- Cấu hình provider dựng sẵn cho các kiểu xác thực phổ biến nằm ở [Công thức xác thực](VI-Auth-Recipes).

## Các thành phần liên kết với nhau thế nào

| Đối tượng | Chứa | Mỗi cái cho |
| --- | --- | --- |
| Auth Provider | Login / Refresh / Validate / Keep-alive flow, fallback policy, target retry policy, State TTL, injection rule, success/failure rule, keep-alive rule | một cơ chế đăng nhập (ví dụ "Retail Web Login") |
| Auth Profile | Name, Role, Provider, Credentials, TOTP secret, Auth Variables, Headers, Cookies, expiry | một người dùng / actor thật |

Khi chạy, Corestra lấy Auth Profile, chạy các flow của provider với `credentials.*` của profile đó, lưu giá trị extract được vào **Auth Variables** của chính profile, rồi inject vào target request bằng injection rule của provider. State của Alice và Bob không bao giờ bị trộn.

Ví dụ xuyên suốt trang này: `app.example.com` có `POST /api/login` trả JSON `access_token`, `refresh_token`, `expires_in` và cookie `SESSION`. Alice và Bob là hai khách hàng.

## Chuẩn bị login flow

1. Trong **Flowise**, capture request login vào flow tên `Auth - Login`.
2. Thay credential cố định bằng inject rule đọc credentials của profile, ví dụ rule `REQUEST_JSON_PATH` selector `username` lấy biến `credentials.username`, và một rule cho `password` lấy `credentials.password`.
3. Thêm extract rule trên response, dùng tên **không có scope**:
   - JSON path `access_token` vào `accessToken`
   - JSON path `refresh_token` vào `refreshToken`
   - JSON path `expires_in` vào `expiresIn`
   - Cookie `SESSION` vào `sessionId`
4. Chạy thử từ **Execution > Run Context…** với một Auth Profile hoặc giá trị custom `credentials.username` / `credentials.password`.

Đặt tên extractor là `accessToken`, không phải `auth.accessToken`. Provider đưa mọi key extract được ra dưới dạng `{{auth.<key>}}`. Tên cũ có prefix `auth.` vẫn chạy (được chuẩn hóa khi lưu) nhưng sinh cảnh báo; xem **Fix auth.\* extractor names** bên dưới.

Flow tùy chọn:

- **Refresh flow** (`Auth - Refresh`): inject `auth.refreshToken` (hoặc `auth.sessionId`) và extract `accessToken` mới, expiry và `refreshToken` mới nếu server xoay vòng.
- **Validate flow**: request chỉ đọc, nhẹ, ví dụ `GET /api/me`. Không bao giờ dùng endpoint thay đổi dữ liệu.
- **Keep-alive flow**: request giữ session hiện có còn sống; xem mục "Giữ session sống" bên dưới.

## Tạo Auth Provider

1. Mở **Authentication > Auth Providers**.
2. Chuột phải vào các thẻ provider (hoặc vùng trống), chọn **Add provider**. Hộp thoại **Add Auth Provider** mở ra.
   Mỗi provider là một thẻ: icon theo kiểu đăng nhập (token, cookie, SigV4 hay flow, suy ra từ injection rule), các chip **Login / Refresh / Validate / Keep-alive** (nền xanh có ✓ = đã gán flow, viền nét đứt = chưa), pill Health, TTL, số rule Inject/OK/Fail và avatar các user đang dùng (tối đa 5, sau đó `+N`). Tooltip chỉ hiện ở chỗ thông tin chưa ghi ra: icon kiểu (cách chọn icon), chip flow đã gán (tên flow), pill Health (từng lỗi/cảnh báo), nhóm avatar (là ai) và chữ bị cắt; phần còn lại của thẻ không hiện gì khi rê chuột. Màu avatar: tối đa sáu role mang sáu màu khác nhau, role mới không làm đổi màu role cũ.
   Cách nhanh: trong **Flowise**, chuột phải tab của login flow, chọn **Create Auth Provider from Flow…**. Hộp thoại trên mở ra với flow đó là **Login Flow** và tên provider lấy theo tên flow (bị tắt khi một Access plan đang chạy).
   OAuth 2.0 / OIDC: **+** (hoặc chuột phải danh sách) → **New provider from template…** sinh sẵn provider và các flow Flowise cho client credentials, password, refresh token xoay vòng hoặc authorization code + PKCE; xem [Công thức xác thực](VI-Auth-Recipes#14-oauth-20--oidc-từ-mẫu-có-sẵn).
3. Điền các trường phía trên:

| Trường | Cần đặt |
| --- | --- |
| **Name** / **Enabled** | Tên dùng lại được, ví dụ `Retail Web Login`. Provider bị tắt sẽ không được dùng. |
| **Description** | Mô tả tự do. |
| **Login flow** | Flow gửi credentials và extract auth state. Bắt buộc trừ khi Fallback là `MANUAL_ONLY`. |
| **Refresh flow** | Tùy chọn. Dùng cho các policy có refresh. |
| **Validate flow** | Tùy chọn. Dùng cho `VALIDATE_THEN_REFRESH_THEN_LOGIN`. |
| **Keep-alive flow** | Tùy chọn. Chỉ dùng bởi scheduler của Session Handler và khi TTL cục bộ hết hạn lúc có traffic. **None** giữ hành vi cũ. |
| **Fallback** | Chạy gì khi state chưa có hoặc đã cũ (bảng bên dưới). |
| **Target retry** | Làm gì khi response của target hoặc live traffic khớp Failure rule (bảng bên dưới). |
| **Live resend** | Mục **Re-login & resend** của drawer: chip method và các dòng pattern path quyết định Session Handler được phát lại gì trên live traffic sau khi login lại (xem [Live resend](#live-resend)). |
| **State TTL (s)** | Thời gian tái sử dụng state khi flow không extract expiry. Mặc định 300, khoảng 0 đến 86400. `0` nghĩa là state cũ ngay lập tức, mọi target đều xác thực lại. |

4. Đọc ô **Flow Contract**. Nó liệt kê **Required inputs** (ví dụ `credentials.username`), **Produced Auth State** (từng key extract và dạng `{{auth.key}}`, kèm flow và step sinh ra nó), số **Suggested target rules**, và các dòng `ERROR:` / `WARNING:`. Lỗi ERROR chặn lưu. `}}` đứng một mình trong body JSON lồng nhau (`{"user":{"meta":{}}}`) là chữ thường, không phải placeholder lỗi. Bấm **Refresh analysis** sau khi sửa flow trong Flowise.
5. Mở tab **Injection** và thêm rule đưa auth state vào target request (xem mục kế tiếp).
6. Mở **Success** và **Failure**, thêm outcome rule.
7. Bấm OK. Nếu còn lỗi chặn, bạn nhận thông báo **Auth Provider has blocking errors** và hộp thoại vẫn mở.

Fallback policy:

| Fallback | Hành vi khi state chưa có hoặc đã cũ |
| --- | --- |
| `LOGIN_ONLY` (mặc định) | Chạy login flow. |
| `REFRESH_THEN_LOGIN` | Chạy refresh flow; thất bại thì login. Nếu input của refresh (ví dụ `auth.refreshToken`) thiếu hoặc rỗng, refresh bị bỏ qua trước khi gửi bất cứ gì và chuyển sang login. |
| `VALIDATE_THEN_REFRESH_THEN_LOGIN` | Chạy validate trước; chỉ refresh rồi login khi validate thất bại. |
| `MANUAL_ONLY` | Không bao giờ chạy flow. Dùng giá trị bạn nhập tay vào Auth Profile. Hoặc [lấy từ một request của browser](#lấy-session-từ-một-request-của-browser). |

Target retry policy (dùng cho Access Testing, Race run và live traffic của Session Handler profile liên kết provider này):

| Target retry | Hành vi khi response khớp một Failure rule đang bật |
| --- | --- |
| `NO_RETRY` (mặc định) | Giữ nguyên response. |
| `REFRESH_AND_RETRY_ONCE` | Refresh, rồi gửi lại request một lần. |
| `LOGIN_AND_RETRY_ONCE` | Login lại, rồi gửi lại một lần. |
| `REFRESH_THEN_LOGIN_AND_RETRY_ONCE` | Refresh, thất bại thì login, rồi gửi lại một lần. |

### Live resend

Mở provider và chọn mục **Re-login & resend** trong drawer. Chỉ áp cho live traffic (Session Handler profile liên kết provider này); Access Testing và Race run bỏ qua quy tắc gửi lại.

| Điều khiển | Mặc định | Ý nghĩa |
| --- | --- | --- |
| **Re-login on live failure** | Off | **Off** / **Re-login only** / **Re-login + resend**. Off đặt **Target retry** về `NO_RETRY` — Access Testing và Race run cũng dùng giá trị này. |
| **Resend after re-login** | GET, HEAD, OPTIONS | Bấm chip method để bật/tắt. Nút nhanh: **Safe methods (default)**, **All**, **Never**. Không chọn method nào = không bao giờ gửi lại: vẫn login lại và Burp nhận response gốc. |
| **Never re-login or resend for these paths** | dòng logout/sign-off + dòng `revoke` | Mỗi dòng một pattern, so với path kèm query: **Regex · i** (không phân biệt hoa thường), **Contains**, **Prefix** hoặc **Advanced regex**. Mỗi dòng có ô bật/tắt và nút **⚗ Test**. Request khớp không bao giờ kích hoạt login lại và không bao giờ được gửi lại; chèn session vào request này sẽ ghi WARN trong tab [Log](VI-Log). Không có dòng nào = tắt. |
| **Test path** | | Gõ một path như `/api/logout?x=1`: dòng bên dưới nêu pattern khớp, hoặc báo re-login và gửi lại vẫn áp dụng. |
| **When the session is not ready** | Corestra response | **Corestra response** (Burp nhận `503` do Corestra trả, không gì tới target), **Drop** hoặc **Send anyway**. Xem [Session Handler](VI-Session-Handler#khi-session-chưa-sẵn-sàng-fail-closed). |
| **Strip captured identity before injecting this user's session** | Tắt | Gỡ cookie, header, query parameter của identity lúc capture (tên của provider và các tên session thông dụng) trước khi inject session của user này, nên request capture bằng Alice mà gửi dưới tên Bob không còn cookie của Alice. |

Phát lại POST hay logout có thể đổi dữ liệu trên server hoặc giết luôn session vừa lấy. Chỉ thêm `POST` khi app dùng POST cho request đọc (ví dụ GraphQL). **Reset to defaults** trả lại các dòng mặc định. Các dòng được lưu thành một regex, nên project cũ vẫn mở bình thường (regex không ở dạng dòng sẽ hiện thành một dòng **Advanced regex**). Flow Contract cảnh báo khi **Target retry** khác `NO_RETRY` mà method vượt ngoài GET/HEAD/OPTIONS hoặc không còn pattern nào.

Thứ tự expiry: `expiresAt` extract được (Unix epoch milliseconds) được ưu tiên; nếu không có thì `expiresIn` hoặc `expires_in` (số giây tính từ lúc auth flow kết thúc); nếu vẫn không có thì dùng **State TTL (s)**. Sau đó JWT được injection rule dùng có thể rút ngắn thời hạn này, không kéo dài (xem [Session Handler](VI-Session-Handler#đăng-nhập-lại-trước-khi-jwt-hết-hạn)). Đừng extract `jwtClaim:exp` vào `expiresAt`: `exp` tính bằng giây, `expiresAt` bằng mili giây.

Chuột phải một provider để **Duplicate** hoặc **Delete**. Nếu việc xóa bị từ chối, lý do hiện trong **Cannot delete Auth Provider**; Auth Profile có provider không còn tồn tại hiển thị `Missing provider`.

### Injection rule

Các cột: **Enabled**, **Location**, **Target**, **Value Template**, **Mode**.

| Cột | Giá trị |
| --- | --- |
| Location | `HEADER`, `COOKIE`, `QUERY`, `AWS_SIGV4` |
| Target | Tên header, tên một cookie, hoặc tên query parameter |
| Value Template | Văn bản bất kỳ có placeholder, ví dụ `Bearer {{auth.accessToken}}`. Dropdown cho phép sửa, gợi ý `{{auth.key}}` cho mọi key được sinh ra, và `Bearer {{auth.key}}` cho key có tên giống token. |
| Mode | `OVERRIDE` thay giá trị đang có, `APPEND` thêm một giá trị nữa, `SKIP_IF_PRESENT` giữ giá trị của chính request. |

Chuột phải vào bảng để dùng preset: **Add Bearer header** (`Authorization: Bearer {{auth.accessToken}}`), **Add session cookie** (`SESSION={{auth.sessionId}}`), **Add CSRF header** (`X-CSRF-Token: {{auth.csrfToken}}`) và **Generate from flow**, thêm các gợi ý Bearer/Cookie/CSRF suy ra từ flow đã chọn mà không thay rule đang có. Luôn kiểm tra lại tên được sinh.

Với ví dụ: một rule `HEADER / Authorization / Bearer {{auth.accessToken}} / OVERRIDE`.

**AWS SigV4 theo từng user.** Chuột phải → **Add AWS SigV4 signing…** thêm dòng `AWS_SIGV4`; form mở sẵn `accessKey={{credentials.accessKey}}` và `secretKey={{credentials.secretKey}}` (thêm Session token như `{{auth.sessionToken}}` nếu login flow extract được). Sửa lại bằng **Edit AWS SigV4 signing…**; cột Target và Mode không dùng. Mỗi Auth Profile khai báo credential `accessKey`/`secretKey` của riêng mình, nên Alice ký bằng key của Alice. Dòng này ký traffic Session Handler của profile linked (profile đang bind ký bằng key của user đích) và Access Testing run, luôn là thay đổi cuối cùng của request. Placeholder không resolve được thì dòng bị bỏ: Session Handler báo session không dùng được, Access Testing cảnh báo và gửi không ký.

### Live extract

Dùng tab **Live extract** khi server xoay vòng cookie/token trong response bình thường. Mỗi dòng gồm **Enabled**, **Side**, **Type** (`COOKIE`, `HEADER`, `JSON_PATH`, `REGEX`, …), **Selector** và **Save to auth.** (tên key). Rule chạy trên mọi response Session Handler xử lý cho user linked của provider này, sau Failure rule, và ghi giá trị khớp vào `auth.<key>` của đúng user đó, nên injection `{{auth.<key>}}` gửi giá trị mới ở request kế tiếp. Không khớp hoặc rỗng thì giữ giá trị cũ; response của request gửi trước lần login lại bị bỏ qua. Token xoay ảnh hưởng TTL và lần login sau thế nào: [Token xoay vòng trong một session](VI-Session-Handler#token-xoay-vòng-trong-một-session). Access Testing run không dùng Live extract. CSRF token đổi theo từng trang thì không cần rule ở đây: dùng [CSRF token](#csrf-token). Chuột phải để **Add rule**, **Add header rule**, **Add JSON path rule**.

Injection rule của provider chỉ áp vào target và live traffic. Chúng **không** áp vào các step của chính login, refresh, validate hay keep-alive flow của provider; các step đó cần inject rule Flowise riêng.

### CSRF token

Mục **Live traffic > CSRF tokens** trong drawer: bật **Keep CSRF tokens fresh** khi app đặt CSRF token trong trang hoặc form. **Token fields** là một danh sách tên field và header dùng cho cả app; không cần flow hay extract rule. Áp dụng cho live traffic và Manual Testing, không áp dụng cho Access Testing. Rule Injection như **Add CSRF header** cho cùng header sẽ thắng tính năng này, nên hãy xoá rule đó nếu chỉ live traffic và Manual Testing cần token. Cách cài đặt, cách chọn token, test token sai và giới hạn: [CSRF token](VI-Session-Handler#csrf-token).

### Success và Failure rule

Các cột: **Enabled**, **Group**, **Type**, **Selector**, **Operator**, **Value**, **NOT**, **Aa**, và với Failure rule của provider có thêm **Applies to**. Mỗi dòng đọc một thứ trong response rồi so sánh.

| Type | Đọc | Selector |
| --- | --- | --- |
| `STATUS_CODE` | Status code | – |
| `HEADER` | Giá trị một header của response | Tên header, ví dụ `WWW-Authenticate` |
| `BODY` | Body của response | – |
| `JSON_PATH` | Mọi giá trị mà JSON path chọn được trong body | JSON path, ví dụ `$.data.token`, `$.errors[?(@.code=='EXPIRED')]` |
| `FULL_RESPONSE` | Status line, header và body | – |
| `BODY_LENGTH` | Độ dài body (ký tự) | – |
| `VARIABLE` | Giá trị auth flow đã extract (chỉ cho login/refresh/validate/keep-alive) | Tên biến, ví dụ `auth.accessToken` (`auth.` có thể bỏ) |

| Operator | Value |
| --- | --- |
| `EXISTS` / `NOT_EXISTS` | không cần (header có mặt, JSON path chọn được giá trị, biến đã được extract) |
| `EQUALS` / `NOT_EQUALS`, `CONTAINS` / `NOT_CONTAINS` | text |
| `MATCHES_REGEX` | regex tìm ở bất kỳ đâu, ví dụ `^2\d\d$` |
| `IN` | danh sách cách nhau bởi dấu phẩy, ví dụ `401,403` |
| `NUMERIC_GT` / `GTE` / `LT` / `LTE` | số, ví dụ status `< 300` |

**NOT** đảo kết quả của dòng. **Aa** bật = phân biệt hoa thường; tắt = không phân biệt, áp dụng cho so sánh text và regex.

**Group** để kết hợp các dòng. `alone` (0) nghĩa là dòng tự đứng một mình. Các dòng cùng số 1-20 phải **cùng** khớp (AND). Cả bộ rule khớp khi có một dòng đứng riêng hoặc một nhóm khớp trọn (OR). Ví dụ một nhóm success: `AND 1` status `IN 200,201` + `AND 1` `VARIABLE auth.accessToken MATCHES_REGEX ^.+$` + `AND 1` body `NOT_CONTAINS error` (ignore case).

**Applies to** (Failure rule của provider): `ANY` kiểm tra cả response của login/refresh/validate lẫn response target/live, `AUTH_FLOW` chỉ response của flow (ví dụ "Invalid password"), `TARGET` chỉ response target/live (ví dụ `401` khi gọi API). Rule của keep-alive và Session Handler luôn áp cho response của chính chúng.

Cách đánh giá sau một lần chạy login/refresh/validate: flow chạy lỗi luôn là thất bại; tiếp theo, một Failure rule (hoặc nhóm) khớp làm kết quả thất bại; sau đó, nếu có Success rule đang bật thì phải có một dòng hoặc một nhóm khớp; không có Success rule thì flow chạy thành công được tính là thành công. Lý do của lần chạy ghi tên rule quyết định kết quả, ví dụ `status in [401,403]`.

Failure rule cũng được kiểm tra trên response của target (Access Testing, Race) và live response của Session Handler profile dạng linked; policy **Target retry** quyết định bước tiếp theo.

Rule lưu từ phiên bản cũ giữ nguyên ý nghĩa: chúng hiện dưới dạng type mới (`HEADER_EXISTS` → `HEADER EXISTS`, `BODY_CONTAINS` → `BODY CONTAINS`, phân biệt hoa thường) và được lưu nguyên trạng cho tới khi bạn sửa. Rule không đánh giá được (ví dụ regex sai) không bao giờ khớp và được báo trong phần warning của lần chạy.

Hãy dùng dấu hiệu thành công chỉ xuất hiện khi đã đăng nhập. Nhiều ứng dụng trả `200` cả cho trang login, nên chỉ `STATUS_CODE = 200` có thể đánh dấu một lần login thất bại là state còn mới: hãy kết hợp nó với `VARIABLE` hoặc một dấu hiệu trong body trong cùng một nhóm. Chỉ dùng `403` làm failure khi ứng dụng thật sự dùng nó cho session hết hạn; nếu không, một lần từ chối quyền hợp lệ sẽ kích hoạt login lại không cần thiết. Vì vậy failure rule mới, các mẫu OAuth và đề nghị "session lost" của **Use for live traffic…** đều mặc định chỉ `401`.

### Kiểm tra whoami

Mục **Check > Whoami** trong drawer: một request thô tuỳ chọn (ví dụ `GET /api/me HTTP/1.1` kèm header) và **Target** (`https://host[:port]`; để trống thì lấy từ URL đầy đủ ở dòng đầu hoặc header `Host`).

- Request được gửi như actor: áp injection của provider và Auth State của actor, render `{{auth.*}}` / `{{credentials.*}}`.
- Card **Whoami succeeded** giống Success rule; không có card nào thì mọi status `2xx` là đạt.
- Khi có whoami, bước kiểm tra actor trước khi chạy plan Access Testing gửi nó thay cho validate flow, lỗi thì login lại một lần (xem [Matrix và kết quả](VI-Access-Testing-Matrix-and-Results#chạy-plan)).
- **▶ Check now as** một Auth Profile: lưu provider, login profile đó khi cần, gửi request rồi hiện status, lý do và đoạn đầu body (cũng ghi vào [Log](VI-Log)).
- Xoá hết nội dung request để bỏ kiểm tra này.

### Fix auth.\* extractor names

Nếu Flow Contract cảnh báo extractor tên `auth.accessToken`, bấm **Fix auth.\* extractor names**. Nút này đổi tên các extractor an toàn trong các auth flow đang chọn sang tên không scope và cập nhật các tham chiếu inject phía sau trong Flowise trong một lần, rồi báo **Renamed N extractor(s) and M later injection reference(s)**. Trường hợp mơ hồ (có cả `accessToken` và `auth.accessToken`) được bỏ qua.

## Tạo một Auth Profile cho mỗi actor

Ở thẻ Auth Provider hay dòng Auth Profile, bấm công tắc bên phải (hoặc chọn rồi nhấn Space); trong bảng Data Profiles, Templates, Flow targets bên Access Testing, bấm ô **Enabled** hoặc Space. Double-click lên công tắc chỉ bật/tắt một lần, không mở editor. Bật thì lưu ngay; tắt thì hỏi trước và liệt kê thứ sẽ ngừng hoạt động: profile không login được nữa, Session profile liên kết ngừng inject, Matrix generation bỏ qua. Drawer chỉ có một checkbox **Enabled**, ở header.

1. Mở **Authentication > Auth Profiles**.
2. Chuột phải vào danh sách, chọn **Add profile**. Hộp thoại **Add Auth Profile** mở ra.
   Danh sách nhóm theo Auth Provider (**Manual** rồi **Archived** ở cuối; profile Anonymous không hiện). Bấm tiêu đề nhóm để thu gọn; nhóm đã thu gọn hiện tóm tắt (`2 valid`, `1 expired`, `1 JWT ended`), chuột phải có **Collapse all groups** / **Expand all groups**. Nút **▦ / ☰** cạnh **+** và **⋯** đổi giữa dạng thẻ (mặc định) và dạng hàng; Corestra nhớ dạng dùng lần cuối và các nhóm đã thu gọn. Mỗi profile: avatar (chữ viết tắt, màu nhạt theo role; cùng user giữ màu đó ở Session Handler), tên, chip role và `TOTP`, credential nhận diện (username, email, login…), pill trạng thái với thời gian tương đối (`Valid · 12 min left`, `Expired 5 min ago`; giờ đầy đủ trong tooltip của pill; phần còn lại của profile không có tooltip, trừ chữ bị cắt) và công tắc. Ở dạng thẻ, ↑/↓ ở mép nhóm nhảy sang nhóm kế. Chuột phải → **Open session profile** mở Session profile của user đó ở sub-tab **Session Handler**; từ Session profile Linked, **Open Auth Profile** quay lại.
3. Điền **Name** (ví dụ `Alice`), **Enabled**, **Role** (ví dụ `customer`) và **Provider** (`Retail Web Login`, hoặc **Manual** cho profile dùng giá trị nhập tay, không chạy flow).
4. Trong tab **Credentials**, thêm các đầu vào login ổn định dạng key/value: `username = alice`, `password = alice-password-example`, `deviceId = alice-device`. Gõ key không prefix; flow đọc nó là `credentials.username`.
5. Để trống **Auth Variables**, **Headers** và **Cookies** với profile dùng provider; Corestra tự điền Auth Variables sau khi login. Với profile **Manual**, nhập giá trị vào đây.
6. Bấm OK. Lặp lại cho Bob với credentials riêng.

```text
Name: Alice          Name: Bob
Role: customer       Role: customer
Provider: Retail Web Login
Credentials:         Credentials:
  username = alice     username = bob
  password = (fake)    password = (fake)
```

Các tab:

| Tab | Nội dung | Placeholder (Ctrl+C trên một dòng) |
| --- | --- | --- |
| Credentials | Đầu vào login ổn định | `{{credentials.key}}` |
| TOTP | TOTP secret (xem bên dưới) | Ctrl+C mã hiện tại, Ctrl+Shift+C `{{totp:credentials.key}}` |
| Auth Variables | State extract hoặc nhập tay: `accessToken`, `refreshToken`, `csrfToken`, `sessionId` | `{{auth.key}}` |
| Headers | Header cố định, ví dụ API key | `{{auth.header.Name}}` |
| Cookies | Cookie cố định | `{{auth.cookie.Name}}` |

Headers và Cookies của profile luôn được inject (ghi đè) vào target và live request của actor đó, sau injection rule của provider. Đây là cách profile Manual dùng API key hoạt động.

Bảng hiển thị **Name**, **Role**, **Provider**, **Auth State** và **Enabled**. Auth State là `Not acquired`, `Valid until <thời điểm>`, `Expired <thời điểm>`, `Expiry unknown` hoặc `Manual`; Provider hiển thị `Missing provider` khi provider đã bị xóa.

Thao tác chuột phải trên một profile:

- **Duplicate**: bản sao tên `Alice (copy)` với đầy đủ giá trị.
- **Duplicate as blank template**: giữ các key, xóa giá trị, lưu ở trạng thái tắt. Dùng để tạo Bob từ Alice mà không chép secret của Alice.
- **Clear auth state**: xóa Auth Variables, Headers, Cookies và expiry đã cache; giữ Credentials. Lần dùng kế tiếp sẽ xác thực lại.
- **Delete**.

Sửa một profile vẫn giữ credentials, state đã cache và expiry. Role chỉ là nhãn dùng cho việc sinh matrix; nó không thay đổi gì phía server.

Khi một plan Access Testing đang chạy, việc chỉnh sửa Authentication bị khóa và có banner thông báo.

### Profile Anonymous của mỗi provider

Mỗi Auth Provider tự có một Auth Profile **Anonymous - <tên provider>** (role `anonymous`) và một Session Handler profile cùng tên, **bật sẵn**, scope theo `X-Corestra-User: Anonymous - <tên provider>`. Tạo, nhân bản hay đổi tên provider thì chúng được tạo/đổi tên theo; project cũ được tạo bù khi mở; xoá provider thì xoá luôn.

Nó làm ngược profile thường: không login, không giữ session, và thay vì chèn auth thì **xoá** auth: mọi header, cookie, query param mà injection rule của provider ghi (AWS SigV4 → `Authorization`, `X-Amz-Date`, `X-Amz-Security-Token`, `X-Amz-Content-Sha256`), cộng các tên identity mặc định mà Access Testing vẫn bỏ (`Authorization`, `X-API-Key`, `X-Auth-Token`…, query `access_token`/`api_key`, cookie kiểu session/sid/token/auth/jwt/remember và [cookie đăng nhập của nền tảng](VI-Session-Handler#strip-captured-identity); cookie CSRF/XSRF được giữ). Vẫn chạy khi provider bị tắt.

- Dùng được ở mọi chỗ chọn actor: Matrix (chiến lược Anonymous tự nhận ra), lane Manual Testing, Watch accounts, Ctrl+Alt+S. Muốn bỏ auth khỏi traffic của profile khác thì **⇄ bind** profile đó sang Anonymous.
- **Không hiện** trong Auth Profiles, Session Handler và Sessions, không có công tắc: luôn bật và chỉ tác động lên request gọi đúng tên nó hoặc profile được bind sang nó. Các menu gộp chúng vào một mục **Anonymous**.
- **Read-only**: không sửa, xoá, nhân bản hay thêm credential; **Clear all** bỏ qua nó.

### Session Handler profile liên kết được tạo sẵn

Tạo Auth Profile mới (từ form, từ credential editor của Flowise, **Duplicate** hoặc **Duplicate as blank template**) đồng thời tạo một Session Handler profile **đang tắt** cùng tên (`Alice (2)` nếu tên đã có), liên kết với actor mới, với scope Custom gồm một điều kiện: `HEADER X-Corestra-User` khớp `^Alice$`. Bật nó trong **Authentication > Session Handler** và gửi request có `X-Corestra-User: Alice` để dùng session của Alice trong Proxy hoặc Repeater. Không tạo gì khi sửa profile, khi import project, hoặc khi đã có Session Profile liên kết Auth Profile đó. Khi đổi tên Auth Profile sau đó, Session profile này được đổi tên theo và điều kiện `X-Corestra-User` được viết lại, trừ khi bạn đã tự sửa tên hoặc điều kiện. Mỗi Auth Profile chỉ gắn với tối đa một Session profile: danh sách Auth Profile trong Session profile ẩn các profile đã được dùng, liên kết thứ hai bị từ chối (thông báo nêu tên profile đang giữ nó), và **Duplicate** một Session profile có liên kết sẽ cho bản sao không gắn Auth Profile. Chi tiết ở [Chọn session](VI-Choosing-a-Session).

## Archive provider hoặc profile không còn dùng

Chuột phải Auth Provider hoặc Auth Profile > **Archive** để cất đi mà không xoá. Credential, token, flow và mọi công tắc giữ nguyên.

- Archive **Auth Provider** ẩn luôn các Auth Profile của nó (cả Anonymous) và Session profile liên kết.
- Archive **Auth Profile** ẩn luôn Session profile liên kết.
- Session Handler không có thao tác archive; dòng dưới danh sách cho biết bao nhiêu session đang ẩn.

**Archived (n)**, gập sẵn ở cuối tab Auth Providers và Auth Profiles, liệt kê chúng: chuột phải > **Restore** để đưa về, công tắc như trước khi cất. Profile ghi `with provider X` chỉ ẩn vì provider: Restore provider đó. Profile tự được archive vẫn ở lại khi provider được Restore. **Clear all** không bao giờ xoá mục archived.

Khi đang archived:

- Không login, refresh, keep-alive hay chạy lịch, kể cả bấm tay.
- Traffic live bỏ qua session đó (dùng profile khớp kế tiếp hoặc General). Request gọi đúng tên nó bằng `X-Corestra-User` hoặc màu PwnFox đã gán thì không được gửi: nhận 503 "is archived".
- Các bộ chọn actor không còn nó. Chỗ đã dùng từ trước (Matrix row, lane, Watch, Shadow, màu PwnFox) giữ nguyên, ghi `(archived)`; Matrix row bị bỏ qua khi chạy, chỗ khác báo lý do.

Bản Corestra cũ hơn không biết cờ này: mục archived sẽ hiện lại và hoạt động ở đó.

## Lưu TOTP secret

1. Sửa Auth Profile, mở tab **TOTP**.
2. Chuột phải, chọn **Add TOTP secret**.
3. Điền **Key** (ví dụ `otp`) và **Secret (Base32 or otpauth:// URI)**: secret Base32 như `JBSWY3DPEHPK3PXP` (không phân biệt hoa thường, bỏ qua khoảng trắng, `-` và `=`) hoặc nguyên URI `otpauth://totp/...?secret=...&digits=8&period=30&algorithm=SHA256` lấy từ QR code.
4. **Current code** hiển thị mã hiện tại và số giây còn lại, chỉ khi tab đang mở.
5. Bấm OK. Secret được lưu trong credentials của profile dưới dạng URI `otpauth://` đã chuẩn hóa, nên flow đọc nó là `credentials.otp`.

Dùng trong inject rule của login flow với giá trị TEMPLATE `{{totp:credentials.otp}}`, hoặc VARIABLE `credentials.otp` kèm transform `totp`. Mã được tính tại thời điểm gửi request. Chuột phải **Copy code** (Ctrl+C) copy mã hiện tại; **Copy placeholder** (Ctrl+Shift+C) copy `{{totp:credentials.otp}}`. Mặc định 6 chữ số, 30 giây, SHA1; hỗ trợ 6 đến 8 chữ số và SHA1/SHA256/SHA512; không hỗ trợ `otpauth://hotp`. Cú pháp đầy đủ: [Giá trị và transform](VI-Flowise-Values-and-Transforms).
**Code reuse** (tab TOTP) quyết định secret của profile này xử lý thế nào khi mã của cửa sổ hiện tại đã được gửi: *Project default* (theo **TOTP: wait for a fresh code…** ở Project > Extension), *Wait for a fresh code* (luôn chờ mã mới, kể cả khi công tắc project tắt) hoặc *Allow reuse* (không bao giờ chờ, cho server chấp nhận dùng lại mã). Áp dụng ở mọi nơi: Manual Testing, Flowise, Session Handler và Access Testing.

### Nhập secret từ mã QR

Chuột phải bảng TOTP → **Import QR image…** (PNG/JPEG/GIF/BMP), hoặc chọn bảng rồi nhấn **Ctrl+V** khi clipboard đang có ảnh chụp màn hình. URI `otpauth://` đọc được chỉ điền vào dòng đang chọn khi dòng đó chưa có secret; nếu không, nó vào một dòng mới đặt tên theo issuer (key không trùng), nên import không bao giờ thay secret bạn đã có. Text không phải URI `otpauth://totp` hay Base32 secret (QR chuyển tiền, link) được hiện trong ô chọn được để copy và không bao giờ được lưu.

Bên dưới bảng, dòng đang chọn được phân tích: issuer, account, digits, period, algorithm ("Base32 secret" nếu là secret trần, thông báo lỗi nếu không hợp lệ). Secret không bao giờ hiện ra. Trong flow, response đăng ký MFA trả QR dạng ảnh hoặc field Base64 có thể đọc bằng transform `qrDecode`.

### Copy credential hoặc mã TOTP từ bất kỳ đâu

Khi test tay (ví dụ đăng nhập web trên trình duyệt) không cần mở profile. Nhấn **Ctrl+Alt+O** ở bất kỳ cửa sổ nào của Burp (Repeater, Proxy, dialog, tab Corestra), hoặc chuột phải vào request chọn **Corestra > Copy credential**.

1. Popup hiện tại con trỏ, liệt kê các user (Auth Profile) in đậm kèm role và số giá trị. Nhấn **Enter** hoặc **→** để vào một user và thấy các credential khác rỗng của user đó. **←** (hoặc Backspace khi ô lọc trống, hoặc click vào đường dẫn `‹`) để quay lại. Giá trị thường (username, password…) hiện nguyên văn; TOTP secret hiện mã hiện tại và số giây còn lại, tự cập nhật mỗi giây.
2. Gõ ngay ở danh sách user để tìm xuyên mọi user: mỗi từ phải khớp user, key hoặc giá trị, nên `alice pass` tìm thẳng ra password của Alice. Dùng ↑↓ hoặc PgUp/PgDn, rồi nhấn **Enter** hoặc click.
3. Giá trị thường được copy nguyên văn. Mã TOTP được tính đúng lúc chọn; nếu chỉ còn 3 giây trở xuống thì vẫn copy, kèm cảnh báo. Một thông báo nhỏ cho biết đã copy gì.

Trong 5 phút sau lần copy gần nhất, Ctrl+Alt+O mở thẳng vào user vừa dùng, nên đăng nhập web là: Ctrl+Alt+O → chọn user → username, dán; Ctrl+Alt+O → password, dán; Ctrl+Alt+O → OTP, dán. Nếu chỉ có một Auth Profile thì popup mở thẳng vào profile đó.

Menu chuột phải có một submenu cho mỗi user; submenu hiển thị giá trị tại lúc mở menu (mã TOTP khi click vẫn tính lại) và có mục **Live picker…** ở cuối. Bản thân TOTP secret không bao giờ bị copy. Đổi hoặc xóa phím tắt ở **Project > Extension** (ô **Copy credential / TOTP**). Muốn gửi mã mà không copy, viết `{{totp:credentials.otp}}` trong request Repeater đi qua session: xem [Template trong Repeater](VI-Choosing-a-Session#template-trong-repeater).

## Lấy session từ một request của browser

Dùng khi không có login flow, hoặc bạn không muốn viết: SSO, CAPTCHA, passkey, OTP. Bạn đăng nhập bằng trình duyệt, Corestra lấy session đó để dùng.

1. Auth Provider cần rule **Injection** cho biết session nằm ở đâu, ví dụ cookie `sid` = `{{auth.sid}}`, hoặc header `Authorization` = `Bearer {{auth.token}}`. Với provider mới không có login flow, đặt **Flows > Fallback** thành **Manual only** và để **Failure & retry** ở **No retry**; nếu không thì không lưu được.
2. Đăng nhập bằng trình duyệt qua Burp. Chuột phải **một** request được gửi sau khi đăng nhập (Proxy history, Repeater, Logger…) → **Corestra > Take session for** → chọn user.
3. Hộp thoại liệt kê từng giá trị (**Value**, **New**, **Current**, **Read from**), hạn dùng và các cảnh báo. **OK** lưu tất cả.

Từ lần gửi kế tiếp, Session Handler, Flowise, Access Testing, Shadow replay, WebSocket as actors và Manual Testing dùng session mới. Actor Manual Testing đã ghim session thì phải bấm **▾ > Reset runtime…** trước. Nếu Session profile của user đang tắt, hộp thoại báo live traffic chưa dùng session này.

Corestra đọc những gì:

- Các injection rule Header, Cookie, Query đang bật, đọc ngược lại, cộng với header và cookie mà chính profile đang lưu. Nhờ vậy profile **Manual** cũng dùng được: thêm sẵn tên header hoặc cookie trong **Session Handler > State**.
- **Không lưu gì cả** khi thiếu một giá trị, một chỗ có hai giá trị khác nhau, hoặc giá trị vẫn là `{{placeholder}}`. Thông báo nêu từng chỗ. Giá trị thiếu mà **Live extract** sẽ lấy từ response kế tiếp thì chỉ cảnh báo; khi không có gì login được cho user, ngoại lệ này chỉ dành cho CSRF token (tên có `csrf` hoặc `xsrf`).
- Rule không đọc ngược được (có transform, secret của AWS SigV4, tên là template) được nêu tên kèm lý do. Nếu profile chưa có giá trị đó, nhập trong **Session Handler > State** rồi lấy lại session. Nếu đã có, giá trị cũ được giữ, kèm cảnh báo.
- Giá trị request không mang theo, ví dụ refresh token, được giữ nguyên và ghi rõ trong hộp thoại.

| Cảnh báo | Ý nghĩa |
| --- | --- |
| `equals the current value of 'Bob'` | Trình duyệt có thể đang đăng nhập bằng Bob, không phải user bạn chọn. |
| `These values are stored already` | Session Handler có thể đã chèn session cũ vào chính request này. Chọn request được gửi sau lần đăng nhập mới. |
| `This request asks for 'Bob'` | Request có `X-Corestra-User` hoặc màu PwnFox của Bob. |
| Giá trị `credentials.…` khác | Request có thể là của user khác. |
| JWT hết hạn | Token trong request đã hết hạn. |

**Trình duyệt và Corestra dùng chung một session.** Đăng xuất trên trình duyệt là cả hai cùng mất. Nếu provider có login hoặc refresh flow, lần login hay refresh sau đó của Corestra có thể làm session trên trình duyệt hết hiệu lực. Corestra không tự đồng bộ: đăng nhập lại trên trình duyệt thì lấy session lại.

### Session đã lấy dùng được bao lâu

Khi provider không có login, refresh hay keep-alive flow, **State TTL (s)** không áp dụng. Session được dùng tới khi một JWT trong đó qua `exp`, hoặc tới khi bạn thay nó.

- **Target từ chối session**: thêm rule **Failure**, ví dụ status `401`. Log sẽ báo một lần cho mỗi session. Session vẫn được giữ vì `401` có thể là từ chối đúng quyền.
- **Một JWT trong đó đã hết hạn**: request dừng với thông báo lấy lại session. Nếu việc này chặn luôn lần đăng nhập của trình duyệt, tạm tắt **Live session handling** trong view **Sessions**.
- **Bạn lấy hoặc dán một JWT vốn đã hết hạn**: vẫn được gửi, để bạn thử server có kiểm tra `exp` không. Nhãn trạng thái ghi **JWT ended**.
- **Một hạn khác đã lưu bị quá**, ví dụ TTL từ lần validate trước: session vẫn được gửi và Log cảnh báo một lần. **Session Handler > State > Expiry > Never** bỏ hạn đó.

Các trường hợp khác:

| Trường hợp | Điều xảy ra |
| --- | --- |
| [Auto Trigger](VI-Auto-Trigger) có chọn Auth Profile | Không dùng session đã quá hạn lưu, dù hạn đó từ đâu. |
| Access Testing với profile **Manual** | Vẫn gửi session sau khi JWT hết hạn. |
| Provider có keep-alive flow nhưng không có login flow | Request cũng dừng như vậy khi keep-alive thấy session hết hạn. |
| Provider có login hoặc refresh flow nhưng policy không chạy flow nào (**Manual only**) | Sau khi hết hạn, live traffic và Access Testing vẫn gửi session cũ. Actor Manual Testing cần login hoặc lấy lại session. |

## Giữ session sống (Keep-alive flow)

TTL chỉ đánh dấu state đã cũ; nó không bao giờ tự gửi request. Để giữ một session đang rảnh còn sống, gán keep-alive flow cho provider và để scheduler của Session Handler chạy nó.

1. Trong Flowise tạo `Session - Keep alive` từ một request đã kiểm chứng là giữ session sống mà không đổi trạng thái ứng dụng.
2. Bỏ giá trị auth cố định và thêm inject rule `OVERWRITE` đọc state của actor, ví dụ cookie `SESSION` từ `auth.sessionId`, header `Authorization` từ template `Bearer {{auth.accessToken}}`. Injection rule của provider không áp vào flow này.
3. Chỉ thêm extractor nếu server xoay vòng giá trị; extract vào đúng key cũ. Không extract giá trị rỗng hay cookie của trang login.
4. Sửa provider: chọn **Keep-alive flow**, đặt **State TTL (s)** dài hơn interval của scheduler (ví dụ interval 60, TTL 180).
5. Mở tab **Keep-alive**. Điền cả hai bảng:
   - **Keep-alive Success**: bắt buộc có ít nhất một rule đang bật (Flow Contract báo lỗi **Keep-alive success rule is required**). Bất kỳ rule nào khớp, trên response 2xx/3xx của một lần chạy thành công, xác nhận session còn sống. Nên dùng `BODY_CONTAINS` với đoạn text chỉ người đã đăng nhập mới thấy.
   - **Session Expired**: được xét trước. Bất kỳ rule nào khớp cho phép xác thực lại bằng fallback policy thông thường. Không có rule thì lỗi keep-alive không bao giờ kích hoạt login (Flow Contract cảnh báo **Keep-alive will not re-authenticate on failure**).
6. Trong **Session Handler**, liên kết một Session Profile với từng actor, bật **Scheduled re-auth** ở tab **Scheduler** và thử bằng nút **▾** (cạnh **Run Auth Now**) → **Keep-alive**: chỉ chạy flow keep-alive, bỏ qua backoff của scheduler, không bao giờ tự login. Xem [Session Handler](VI-Session-Handler).

| Tình huống | Điều xảy ra |
| --- | --- |
| Chưa có auth state | Chạy policy Login/Refresh/Validate thông thường. |
| Đến hạn, đã có state | Chạy keep-alive bằng state của actor, kể cả khi TTL cục bộ đã hết. |
| Keep-alive thành công | Giữ giá trị cũ, merge giá trị mới extract được, gia hạn timestamp và expiry. Không login. |
| Khớp Session Expired | Chạy fallback policy thông thường. |
| Timeout, lỗi mạng, response không kết luận được | Giữ state; thử lại với backoff 30, 60, 120, 240 giây, tối đa 5 phút. Không login. |

Khi traffic thấy TTL cục bộ đã hết, auth runtime cũng thử keep-alive trước.

## Giới hạn và lưu ý

- Provider injection chỉ hỗ trợ `HEADER`, `COOKIE` và `QUERY`. Tài liệu cũ có `BODY_JSON`, `BODY_FORM` hoặc `PATH` sinh cảnh báo và không thay đổi gì. Đặt giá trị auth trong body/path trực tiếp vào Access Template dạng `{{auth.key}}`, hoặc dùng Flow Target với inject rule của Flowise.
- Outcome rule đọc response cuối cùng của flow (và các biến flow đã extract); không chọn được một step trước đó. Hãy dùng rule `VARIABLE` trên giá trị mà step trước đã extract.
- Target của `COOKIE` là tên một cookie. Mỗi cookie một rule; không bao giờ dùng một rule target `Cookie` chứa cả header.
- "Produced Auth State" trong Flow Contract là khai báo từ extractor, không chứng minh lần chạy gần nhất đã extract được. Login phải extract đúng key mà refresh dùng (`refresh_token` khác `refreshToken`).
- Flow login, refresh hay keep-alive có thể giao một phần việc cho flow con qua action `TRIGGER_FLOW`: giá trị extract trong flow con cũng được đưa vào Auth State (những giá trị mới hoặc đã thay đổi so với input của flow). Bản thân input (`credentials.*`, giá trị môi trường, giá trị `auth.*` hiện tại) không được lưu. Rule dùng chung và biến mặc định trong [Flow settings](VI-Flowise-Flows-and-Steps#flow-settings-rule-dùng-chung-và-biến-mặc-định) của flow cũng áp dụng cho các flow này.
- Các lần login, setup và xác thực lại theo lịch bị thất bại được liệt kê trong tab [Log](VI-Log).
- Auth flow chạy ở chế độ bắt buộc: thiếu biến, transform lỗi hay regex không khớp sẽ dừng flow thay vì gửi request login render dở. `CONTINUE_FLOW` không thay đổi điều này, và success rule `200` không biến lỗi thực thi thành thành công.
- Scheduler keep-alive chạy song song tối đa 4 actor, mỗi actor một lượt maintenance tại một thời điểm; backoff chỉ là trạng thái runtime và bị xóa khi reload extension.
- Keep-alive giữ session, không giữ form context của ứng dụng. Xem [Session Handler](VI-Session-Handler) cho trường hợp page/processor ID cũ.
- TOTP: không bao giờ đặt `totp` trong extract rule (editor từ chối). Mã tính theo giờ hệ thống; nếu đồng hồ server lệch, đặt **Project > Extension > TOTP clock offset**. TOTP secret không hiện ra trong `auth.*`.
- File export project chứa nguyên credential và secret `otpauth://`; xem [Cài đặt project và phím tắt](VI-Project-Settings-and-Hotkeys).

## Xem thêm

- [Công thức xác thực](VI-Auth-Recipes)
- [Session Handler](VI-Session-Handler)
- [Chọn session](VI-Choosing-a-Session)
- [Giá trị và transform trong Flowise](VI-Flowise-Values-and-Transforms)
- [Tổng quan Access Testing](VI-Access-Testing-Overview)
- [Xử lý sự cố](VI-Troubleshooting)
