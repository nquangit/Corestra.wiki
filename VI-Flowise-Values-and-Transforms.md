[English](Flowise-Values-and-Transforms) · **Tiếng Việt**

# Flowise: Giá trị và Transform

Trang này trình bày cách một giá trị được biến đổi giữa lúc "đọc" và lúc "gửi": chuỗi transform, inject template, body nhị phân, giá trị bạn nhập khi flow đang chạy (OTP, mã SMS) và mã TOTP sinh ra lúc gửi.

## Trước khi bắt đầu

Đọc [Extract và Inject](VI-Flowise-Extract-and-Inject) trước; transform và template là các trường của extract rule và inject rule.

## Transform chạy ở đâu

- **Extract rule**: đọc giá trị, chạy từng transform, lưu kết quả vào biến.
- **Inject rule**: lấy giá trị từ VARIABLE, STATIC, TEMPLATE hoặc INTERACTIVE, chạy từng transform, ghi kết quả vào request. Với TEMPLATE, chuỗi transform chạy trên toàn bộ văn bản sau render, không chạy riêng từng placeholder.

Nhập mỗi phép một dòng trong **Transforms:**; chạy từ trên xuống. Khoảng trắng thụt đầu dòng được bỏ qua. Nếu một bước lỗi, cả rule bị bỏ qua (hoặc request bị dừng ở các đường bắt buộc) và không có giá trị dở dang nào được lưu hay gửi.

## Bảng transform

Tên phép không phân biệt hoa/thường. Đối số là văn bản nguyên dạng, không đặt trong dấu nháy.

| Cú pháp | Ý nghĩa | Ví dụ input → output |
| --- | --- | --- |
| `trim` | Bỏ khoảng trắng hai đầu | `  abc  ` → `abc` |
| `lowercase` hoặc `lower` | Chữ thường | `AbC` → `abc` |
| `uppercase` hoặc `upper` | Chữ hoa | `AbC` → `ABC` |
| `urlEncode` | URL encode kiểu form, UTF-8 | `a b+c` → `a+b%2Bc` |
| `urlDecode` | Decode kiểu form, `+` thành dấu cách | `a+b%2Bc` → `a b+c` |
| `base64Encode` | Base64 chuẩn; raw byte giữ nguyên, text dùng UTF-8 | `abc` → `YWJj` |
| `base64Decode` | Base64 chuẩn sang text UTF-8 | `YWJj` → `abc` |
| `hexEncode` | Hex; raw byte giữ nguyên, text dùng UTF-8 | byte `00 ff` → `00ff` |
| `decodeText[:CHARSET]` | Raw byte sang text, mặc định UTF-8, nghiêm ngặt | byte `61 62 63` → `abc` |
| `substring:START` | Từ START (đếm từ 0) đến hết | `substring:2` trên `abcdef` → `cdef` |
| `substring:START:END` | Không lấy END; `substring:2:` cũng hợp lệ | `substring:1:4` trên `abcdef` → `bcd` |
| `prefix:TEXT` | Thêm TEXT vào đầu | `prefix:id-` trên `123` → `id-123` |
| `suffix:TEXT` | Thêm TEXT vào cuối | `suffix:-ok` trên `123` → `123-ok` |
| `stripPrefix:TEXT` | Bỏ TEXT ở đầu nếu có | `stripPrefix:id-` trên `id-123` → `123` |
| `stripSuffix:TEXT` | Bỏ TEXT ở cuối nếu có | `stripSuffix:-ok` trên `123-ok` → `123` |
| `replaceRegex:PATTERN=>REPLACEMENT` | Regex Java, thay mọi match; `$1` là group | `replaceRegex:user-(\d+)=>id:$1` trên `user-123` → `id:123` |
| `urlOrigin` / `urlHost` / `urlPort` / `urlPath` | Tách URL tuyệt đối http(s); origin bỏ port mặc định, path giữ `?query`, bỏ fragment | `urlOrigin` trên `https://a.test:443/x?y=1` → `https://a.test`; `urlPath` → `/x?y=1` |
| `totp[:DIGITS[:PERIOD[:ALGORITHM]]]` | Secret (Base32 hoặc URI `otpauth://`) sang mã TOTP hiện tại. Chỉ dùng trong inject rule | `totp`, `totp:8`, `totp::60`, `totp:6:30:SHA256` |
| `md5`, `sha1`, `sha256`, `sha512`, `crc32` | Checksum của raw bytes hoặc text UTF-8, hex chữ thường | `crc32` trên `abc` → `352441c2` |
| `hmac:ALG:KEY`, `hmacBase64:ALG:KEY` | HMAC (ALG `md5`, `sha1`, `sha256`, `sha384`, `sha512`) của raw bytes hoặc text UTF-8, ra hex / Base64. KEY là phần còn lại của dòng (được chứa `:`); ở inject rule có thể là placeholder | `hmac:sha256:{{credentials.api_secret}}` |
| `pkceS256` | PKCE: code_verifier → code_challenge (Base64URL của SHA-256, không padding) | `dBjftJeZ…jXk` → `E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM` |
| `base64UrlEncode`, `base64UrlDecode` | Base64URL (encode không padding; decode nhận cả hai) | `?>` → `Pz4` |
| `jwtHeader`, `jwtPayload` | Giải mã một phần JWT thành JSON; **không** kiểm tra chữ ký | `eyJhbGciOi…` → `{"sub":"alice",…}` |
| `jwtClaim:PATH` | Một claim trong payload; object/array trả về JSON | `jwtClaim:sub`, `jwtClaim:realm_access.roles[0]` |
| `htmlDecode`, `htmlEncode` | HTML entity: tên, thập phân và hex; entity lạ giữ nguyên | `&lt;b&gt;` → `<b>` |
| `jsonEscape`, `jsonUnescape` | Phần thân của chuỗi JSON (không có dấu nháy); `\uXXXX` và surrogate pair | `a\"b` ↔ `a"b` |
| `unicodeUnescape` | `\uXXXX` và `\xHH` trong text bất kỳ (chuỗi byte UTF-8 được ghép lại) | `café` → `café` |
| `gunzip`, `inflate[:raw]` | Giải nén raw bytes (zlib, hoặc raw deflate với `:raw`); vào và ra đều là bytes, giới hạn 16 MiB | `base64Decode` → `gunzip` → `decodeText` |
| `qrDecode`, `qrDecode:all` | Đọc QR từ bytes ảnh, URI `data:image/...;base64,` hoặc ảnh Base64; trả nguyên text trong QR (otpauth, QR chuyển tiền, link…). `:all` trả mọi QR, mỗi dòng một mã. Ảnh tối đa 10 MB / 4096×2048 px | `BODY_RAW` → `qrDecode` |
| `group:NAME` | Chạy transform group `NAME` của project (xem [Transform group](#transform-group)) | `group:jwt-payload` |

Quy tắc đối số:

- Dấu cách cuối đối số được giữ nguyên. `prefix:Bearer ` (có một dấu cách) khác `prefix:Bearer`. Dấu nháy là ký tự thật: `prefix:"Bearer "` thêm cả dấu nháy.
- `prefix`/`suffix` không giải mã escape: `\s` là hai ký tự.
- Trong `replaceRegex`, `=>` đầu tiên ngăn pattern và replacement. Gõ `\d`, không phải `\\d`.
- `stripPrefix`/`stripSuffix` phân biệt hoa/thường và giữ nguyên giá trị nếu không khớp.
- `substring` trên text đếm ký tự Java (UTF-16); trên raw byte đếm byte. Chỉ số âm, START > END hoặc END vượt độ dài là lỗi.
- `urlEncode` là encode kiểu form, không phải encode cả URL. Inject vào query và form đã tự encode giá trị; chỉ thêm `urlEncode` khi server cần thêm một lớp nữa.
- `base64Decode` là Base64 chuẩn, không phải Base64URL của JWT.

## Thử một chuỗi transform

1. Trong Extract rule hoặc Inject rule, bấm **Syntax & test…** (dialog **Value transforms**).
2. Chọn **Sample type:** **Text**, hoặc **Raw bytes (hex)** rồi nhập byte như `89 50 4e 47 00 ff`.
3. Nhập **Sample input** và bấm **Test current transforms**.
4. Đọc **Transformed output**: `Success — length: N` kèm giá trị, hoặc lỗi cụ thể.

Tester chỉ dùng mẫu bạn nhập; không gửi gì. Với inject rule TEMPLATE, mẫu là giá trị sau render, ví dụ `Bearer abc123`.

**Add Bearer prefix** cạnh ô Transforms chèn `prefix:Bearer ` kèm dấu cách cuối bắt buộc. Chỉ thêm một lần.

## Inject template

Với **Value source:** `TEMPLATE`, **Value template:** trộn văn bản và placeholder:

```text
Bearer {{auth.accessToken}}
{{credentials.username}}:{{data.accountId}}
{{token}}
```

- Mỗi `{{key}}` được thay một lần từ biến hiện tại. Khoảng trắng quanh key được bỏ qua (`{{ auth.accessToken }}`); khoảng trắng bên trong key không hợp lệ. Key phân biệt hoa/thường.
- Không có hàm hay biểu thức, trừ `{{totp:key}}` và các giá trị sinh tự động `{{runtime.*}}` (xem [Giá trị động](#giá-trị-động)).
- Không render đệ quy: nếu giá trị chứa `{{other}}` thì được gửi nguyên văn. Dùng `STATIC` để gửi dấu ngoặc nguyên văn.
- Placeholder rỗng, thiếu dấu đóng, dấu đóng dư hoặc lồng nhau bị từ chối khi lưu hoặc import.
- Thiếu bất kỳ placeholder nào lúc chạy thì cả rule bị bỏ qua và target giữ giá trị đã capture (diagnostic nêu tên key). Các đường bắt buộc (flow của Auth Provider, Auto Trigger) thì dừng request.

Header Bearer, hai cách tương đương:

| Cách | Cấu hình |
| --- | --- |
| Template | Target `REQUEST_HEADER`, Selector `Authorization`, nguồn `TEMPLATE`, template `Bearer {{auth.refreshToken}}` |
| Variable + transform | Cùng target, nguồn `VARIABLE`, key `auth.refreshToken`, Transforms `prefix:Bearer ` |

Lưu token không có tiền tố trong state. Nếu token có thể đã mang tiền tố, chuẩn hoá trước:

```text
trim
stripPrefix:Bearer 
prefix:Bearer 
```

(Hai dòng cuối kết thúc bằng một dấu cách.)

## Đưa response nhị phân sang request tiếp theo

Ví dụ: step 1 `GET /api/captcha.png` trên `app.example.com` trả về ảnh PNG; step 2 `POST /api/solve` cần `{"image":"data:image/png;base64,..."}`.

1. Capture cả hai request vào một flow, request lấy ảnh đứng trước, bật cả hai.
2. Step 1 > **Add extract rule**: Source side `RESPONSE`, Type `BODY_RAW`, Selector để trống, Target variable `imageUrl`, Transforms:

   ```text
   base64Encode
   prefix:data:image/png;base64,
   ```

3. Bấm **Test extraction**: kết quả phải bắt đầu bằng `data:image/png;base64,`. Phép test đọc byte gốc của response đã lưu.
4. Step 2 > **Add inject rule**: Target `REQUEST_JSON_PATH`, Selector `image`, nguồn `VARIABLE`, key `imageUrl`, Write `OVERWRITE`.
5. **► Run Flow** (không dùng **Run Step**, vì nó không chạy step 1).

Biến thể:

- Chỉ Base64: giữ mỗi `base64Encode`, đặt tên biến `imageBase64`; thêm tiền tố sau bằng TEMPLATE `data:image/png;base64,{{imageBase64}}`. Chỉ thêm tiền tố ở một chỗ.
- JPEG: `prefix:data:image/jpeg;base64,`. Corestra không tự đoán MIME type.
- Chuỗi khác: `substring:8` rồi `base64Encode` (bỏ 8 byte đầu), `hexEncode`, hoặc `decodeText:UTF-8` rồi `trim`.
- Body form: target `REQUEST_FORM_FIELD`; injector tự encode `+`, `/`, `=`, nên đừng thêm `urlEncode`.
- Body text: đặt `IMAGE_PLACEHOLDER` trong body rồi dùng `REQUEST_REGEX_REPLACEMENT` với selector đó.

Quy tắc với raw byte:

- Byte giữ dạng nhị phân cho đến `base64Encode`, `hexEncode` hoặc `decodeText`. Các phép text (`trim`, `prefix`, `replaceRegex`) phải đặt sau bước chuyển đổi đó. Editor kiểm tra thứ tự khi lưu.
- Biến là text; chuỗi `BODY_RAW` không có bước chuyển đổi bị từ chối.
- Extractor lấy byte body do Burp cung cấp. Nó không giải nén `Content-Encoding` hay bỏ chunk framing; gửi request lấy ảnh với `Accept-Encoding: identity` nếu cần.
- Nếu message không có byte gốc (ví dụ được dựng lại từ text), extract thất bại với "Raw body bytes are unavailable" thay vì encode lại text.
- Base64 dài khoảng 4/3 dữ liệu gốc; file lớn tạo biến và request lớn. Không hỗ trợ upload file multipart.
- Rule `BODY_BASE64` cũ được nạp thành `BODY_RAW` kèm `base64Encode` ở đầu chuỗi.

## Hỏi giá trị khi flow đang chạy (INTERACTIVE)

Dùng cho mã SMS, OTP gửi qua email hoặc bất kỳ giá trị nào chỉ bạn nhìn thấy.

Ví dụ: login trên `app.example.com` là `POST /login` (gửi SMS và trả về `txId`), rồi `POST /verify` với `txId` và `otp`.

1. Step 1: extract `txId`. Step 2: inject `txId` bằng nguồn `VARIABLE`.
2. Step 2 > **Add inject rule**:

   | Trường | Giá trị |
   | --- | --- |
   | **Name:** | `SMS OTP` |
   | **Target:** / **Selector:** | `REQUEST_FORM_FIELD` / `otp` |
   | **Value source:** | `INTERACTIVE` |
   | **Input prompt:** | `Nhập mã SMS cho lần đăng nhập này` |
   | **Mask input** | tick (mặc định) |
   | **Timeout (s):** | `120` (mặc định 300, phạm vi 1-3600) |
   | **Write:** | `OVERWRITE` |
   | **Transforms:** | `trim` |

3. **► Run Flow**. Trước khi gửi step 2, dialog **Corestra — Interactive input** mở ra. Nhập mã và bấm **Continue**.

Hành vi:

- Không chấp nhận input rỗng. **Cancel**, đóng dialog, Esc, timeout hoặc unload extension đều dừng request và flow; giá trị đã capture không bao giờ được gửi thay thế. Lỗi transform hoặc inject của rule này cũng dừng flow.
- Huỷ không bị condition/action rule retry và không kích hoạt fallback refresh sang login của Auth Provider.
- Mỗi lúc chỉ hiện một popup; flow khác phải chờ (thời gian chờ tính vào timeout của chúng).
- Mỗi lần rule được thực thi sẽ hỏi lại; hai rule không dùng chung câu trả lời. Câu trả lời không được lưu vào profile hay biến.
- **Mask input** chỉ che ký tự khi gõ trong dialog. Giá trị là một phần của request và có thể xuất hiện trong Flow Log, evidence và history của Burp.
- Dùng được ở mọi nơi chạy flow (login của Auth Provider, Session Handler, Access Testing, Auto Trigger), nhưng cần giao diện Burp. Flow keep-alive chạy theo lịch mà có rule interactive sẽ chờ bạn trả lời, nên chỉ đặt OTP trong flow login.

## Chữ ký và PKCE

Đối số transform trong **inject rule** được render trước khi chạy, nên khóa HMAC lấy được từ biến. Biến thiếu thì rule bị bỏ qua như template thiếu giá trị; lỗi HMAC không bao giờ in khóa.

Ví dụ chữ ký API: rule 1 inject header `X-Timestamp` = `{{runtime.epoch}}`; rule 2 inject header `X-Signature` từ TEMPLATE `{{runtime.epoch}}GET/api/orders` với transform `hmac:sha256:{{credentials.api_secret}}`. Mọi rule trong một lần gửi nhận cùng `{{runtime.epoch}}`, nên header và chữ ký khớp nhau.

PKCE: Corestra sinh code_verifier mới cho mỗi **lần chạy flow**. Ở bước authorize inject `code_challenge` = `{{pkce.challenge}}` (kèm `code_challenge_method=S256`); ở bước token inject `code_verifier` = `{{pkce.verifier}}`. Mọi step trong cùng lần chạy nhận cùng một verifier 43 ký tự (256 bit); mỗi lần login, retry hay flow được trigger sau có verifier mới. Không lưu ở đâu cả. Dùng được trong flow Flowise, auth flow của Auth Provider và Session Handler, Auto Trigger và Manual Testing (chạy bước authorize và token trong cùng một lần **Run**); không dùng trong request Repeater. Hai key có trong danh sách chọn biến của inject rule. Cần verifier cố định thì lưu làm credential và dùng transform `pkceS256`.

## Transform group

Một chuỗi transform dùng lặp lại ở nhiều rule (ví dụ `stripPrefix:Bearer ` → `base64Decode` → `replaceRegex:...`) có thể lưu một lần cho cả Burp project.

1. Trong ô **Transforms:** của rule, viết các dòng như bình thường.
2. Nhấn **Groups ▾ > Save these lines as group…** và đặt tên (chữ, số, `.`, `_`, `-`).
3. Các dòng thành một group, rule hiện tại chỉ còn một dòng `group:NAME`.
4. Ở rule khác dùng **Groups ▾ > Insert group**, hoặc gõ `group:NAME`. Dùng được cả trong ô transform của Session Handler và trong Manual Testing (`{{key|group:NAME}}`).

Sửa group thì mọi rule dùng nó đổi theo. Quản lý ở **Groups ▾ > Manage groups…** hoặc **Project > Transform groups…**: chuột phải để New group, Edit (kèm tester), Duplicate, Copy reference và Delete.

- Group có thể gọi group khác, tối đa 5 tầng; không cho vòng lặp.
- Group không tồn tại làm rule lỗi, thông báo có tên group.
- `totp` nằm trong group vẫn bị extract rule từ chối.
- Group lưu trong Burp project và đi kèm **Export Project**, không đi kèm **Export Flow(s)**.
- Rule tham chiếu group theo tên: đổi tên hoặc xóa group làm các tham chiếu đó lỗi (Corestra cảnh báo trước).

## Giá trị động

Placeholder `{{runtime.*}}` được sinh đúng lúc gửi request. Dùng được trong inject template của Flowise, request của Manual Testing, template Access Testing, và request Repeater gửi qua session ([Chọn session](VI-Choosing-a-Session#template-trong-repeater)).

| Placeholder | Giá trị |
| --- | --- |
| `{{runtime.uuid}}` | UUID v4 ngẫu nhiên |
| `{{runtime.timestamp}}` / `{{runtime.epoch}}` | Epoch mili giây / giây |
| `{{runtime.isoTime}}` | Thời gian UTC dạng ISO-8601 |
| `{{runtime.nonce}}` | 16 byte ngẫu nhiên, Base64URL |
| `{{runtime.randomAlnum}}`, `{{runtime.randomAlnum.N}}` | N chữ/số ngẫu nhiên (mặc định 16) |
| `{{runtime.randomHex.N}}`, `{{runtime.randomDigits.N}}` | N ký tự hex / chữ số (N tối đa 256) |
| `{{runtime.randomInt.MIN.MAX}}` | Số nguyên từ MIN đến MAX |

Cùng một placeholder lặp lại trong một request nhận cùng một giá trị, nên UUID ở header và body khớp nhau. Cần giá trị khác nhau thì thêm nhãn: `{{runtime.uuid.a}}`, `{{runtime.uuid.b}}`. Email đăng ký không trùng: `user+{{runtime.randomAlnum.6}}@example.test`. Trong request editor, **Ctrl+Alt+V** liệt kê sẵn các giá trị này.

## Biến của một profile cụ thể `{{profile.*}}`

`{{profile.<tên>.<key>}}` đọc thẳng giá trị đang lưu của profile có tên đó, dù request đang dùng session nào (hoặc không dùng session nào). Một request có thể lấy giá trị của nhiều user cùng lúc.

| Viết | Đọc từ |
| --- | --- |
| `{{profile.alice.auth.token}}`, `{{profile.alice.auth.header.X-Csrf}}`, `{{profile.alice.auth.cookie.sid}}` | state của Auth Profile "Alice" |
| `{{profile.alice.credentials.password}}`, `{{totp:profile.alice.credentials.otp}}` | credentials của Auth Profile "Alice" |
| `{{profile.alice-card.data.cardId}}` | Data Profile "Alice card" |
| `{{profile.api.session.token}}` | Session Profile standalone "api" |

- **Tên**: viết thường, bỏ dấu, mọi ký tự khác chữ và số thành `-` (`Alice (VIP)` → `alice-vip`). Đổi tên profile thì phải sửa placeholder. Hai profile cùng loại trùng tên thì báo lỗi, Corestra không tự chọn.
- **Chỉ đọc**: không tự đăng nhập và không ghi ngược. Session đã hết hạn vẫn được dùng, kèm một dòng WARN trong **Log**.
- **Thiếu giá trị thì không gửi**: Flowise và Manual Testing dừng step; Repeater, Intruder và Proxy nhận response `503` của Corestra ghi rõ lý do.
- Pipe transform dùng như bình thường: `{{profile.alice.auth.token|urlEncode}}`.
- **Ctrl+Alt+V** trong Repeater > **Any profile** liệt kê sẵn; ô chọn biến của Inject Rule có nhóm *Profile (any session)*.

Nơi áp dụng (**Project > Variables**, lưu theo project):

| Nơi | Mặc định |
| --- | --- |
| Flowise (Inject Rule, Target Rule), Manual Testing, Inject Rule của Auto Trigger | Luôn bật |
| Repeater, Intruder | Bật; không cần session nào khớp |
| Proxy | **Tắt**. Khi bật, chỉ điền cho host trong Burp target scope hoặc trong danh sách host bạn nhập |
| Access Testing, flow đăng nhập của Auth Provider | Không hỗ trợ; step dừng và báo lỗi |

**Proxy: một công tắc tổng.** **Render variables in Proxy traffic** quyết định mọi `{{biến}}` trong request của Proxy, không chỉ `{{profile.…}}`: tắt (mặc định) thì tất cả được gửi nguyên văn. Khi bật, chọn tiếp bên dưới:

- **Render**: loại nào được điền: **Profile**, **Credentials**, **Auth**, **Session**, **Runtime** (mặc định là tất cả). `{{totp:credentials.otp}}` tính là Credentials. `{{profile.alice.credentials.password}}` cần cả Profile lẫn Credentials.
- **Only for**: Burp target scope, hoặc danh sách host.

Injection rule không bị ảnh hưởng: session của profile khớp vẫn được gắn vào request Proxy. Trừ `{{profile.…}}`, các biến khác vẫn cần một session xử lý request đó.

Proxy dành cho app, script hoặc tool gửi qua Burp. Mọi trang web hay app đi qua proxy đều có thể tự viết placeholder để xin giá trị, nên hãy giữ danh sách host thật hẹp. Placeholder bị mã hoá thành `%7B%7B…%7D%7D` trong URL hoặc form vẫn được nhận ra và giá trị được mã hoá phần trăm khi điền. Proxy history hiển thị request gốc với placeholder; xem request thật đã gửi ở **Logger**.

View **Sessions** trên rail có công tắc nhanh **Variables in Proxy**, và báo khi Proxy vừa gặp một placeholder mà không điền, kèm lý do. Tắt **Live session handling** cũng dừng điền trong Repeater, Intruder và Proxy. Import project (Replace) luôn đưa phần Proxy về tắt.

## Pipe transform trong placeholder

Nối transform vào bất kỳ placeholder nào bằng dấu `|`. Các transform chạy theo thứ tự, sau khi đã lấy giá trị.

| Viết | Gửi đi |
| --- | --- |
| `{{runtime.randomHex.16\|uppercase}}` | `9F3A0C1BD27E4A55` |
| `{{credentials.password\|urlEncode}}` | `P%40ss%21` |
| `{{session.token\|prefix:Bearer }}` | `Bearer eyJ…` |
| `{{runtime.uuid\|sha256\|substring:0:12}}` | 12 ký tự đầu của SHA-256 |
| `{{credentials.user\|group:SignedUser}}` | chạy transform group của project |

- Dùng được ở mọi nơi có placeholder: request Repeater gửi qua session, Manual Testing, Inject template của Flowise và template Access Testing. Mọi transform trong bảng cú pháp đều dùng được, kể cả `group:NAME`.
- Khoảng trắng quanh tên transform được bỏ qua; tham số giữ nguyên khoảng trắng (`prefix:Bearer ` có dấu cách cuối). Cần ký tự `|` trong tham số thì viết `\|`.
- Placeholder lặp lại dùng chung một giá trị gốc: `{{runtime.uuid}}` và `{{runtime.uuid|uppercase}}` trong cùng request là cùng một UUID.
- Transform sai tên hoặc lỗi được xử lý như biến thiếu: Repeater để nguyên placeholder và ghi "left unresolved" vào tab [Log](VI-Log) của Corestra; Flowise và Manual Testing dừng, báo lỗi theo tên biến; Access báo `TRANSFORM_FAILED`. Thông báo lỗi không chứa giá trị.

### Ép kiểu JSON: `number`, `bool`, `json`

Placeholder chiếm trọn một chuỗi JSON và kết thúc bằng một trong ba transform này sẽ được gửi **không có nháy kép**. Template vẫn là JSON hợp lệ nên chế độ Pretty của Burp hiển thị bình thường, còn request mang đúng kiểu dữ liệu.

| Trong template | Gửi đi |
| --- | --- |
| `"userId": "{{data.id\|number}}"` | `"userId": 1024` |
| `"admin": "{{data.admin\|bool}}"` | `"admin": true` |
| `"filter": "{{data.f\|json}}"` | `"filter": {"a":[1]}` |

- Giá trị được kiểm tra trước: số JSON, `true`/`false`, hoặc JSON hợp lệ. Sai thì báo lỗi và không gửi.
- Ở nơi khác (query, header, giữa chuỗi dài) chỉ kiểm tra.
- Rule JSON path có chain kết thúc bằng `number`/`bool`/`json` ghi đúng kiểu đó, kể cả khi field đang là chuỗi hoặc chưa có.
- Chuyển flow sang Manual Testing tự chọn ép kiểu theo field gốc (`|number`, `|bool`, `|json`; chuỗi vẫn `|jsonEscape`).
- **Suggest** của Flowise hiện mỗi gợi ý dạng *giá trị hiện tại → `{{biến}}` = giá trị mới* và tự thêm ép kiểu khi field có kiểu.

## Mã TOTP

Corestra tính mã RFC 6238 lúc gửi từ một secret (Base32, hoặc URI `otpauth://totp/...` có thể kèm `digits`, `period`, `algorithm`). Mặc định: 6 chữ số, 30 giây, SHA1; hỗ trợ 6-8 chữ số và SHA1/SHA256/SHA512. Không hỗ trợ `otpauth://hotp`.

Lưu secret ở tab **TOTP** của Auth Profile (xem [Authentication](VI-Authentication)); nó trở thành `credentials.<key>`. Sau đó dùng một trong hai cách:

| Cách | Cấu hình |
| --- | --- |
| Placeholder | Nguồn `TEMPLATE`, template `{{totp:credentials.otp}}` |
| Transform | Nguồn `VARIABLE`, key `credentials.otp`, Transforms `totp` (hoặc `totp:8`, `totp::60`, `totp:6:30:SHA256`; phần để trống giữ giá trị từ URI hoặc mặc định) |

`{{totp:key}}` tìm secret ở đâu:

| Dùng ở | Secret lấy từ | Ví dụ |
| --- | --- | --- |
| Flow login/refresh của Auth Provider | Credentials trong Auth Profile của actor | `{{totp:credentials.otp}}` |
| Chạy Flowise | Profile trong Run Context, custom variable, extractor trước | `{{totp:credentials.otp}}`, `{{totp:otp}}` |
| Manual Testing | Biến runtime | `{{totp:otp}}` hoặc `{{otp\|totp}}` |
| Access Testing template | Data Profile hoặc environment | `{{totp:data.otpSecret}}` |
| Injection của Session Handler | Session state | `{{totp:session.otp}}` |

Cấu hình 2FA thường gặp: đặt `{{totp:credentials.otp}}` trong flow login mà Auth Provider sử dụng.

## Giới hạn và lưu ý

- `totp` bị từ chối trong extract rule (mã lưu lại sẽ hết hạn). Rule cũ hoặc import có `totp` sẽ lỗi khi chạy.
- Server chỉ chấp nhận mỗi mã TOTP một lần (RFC 6238 §5.2). Gửi cùng request `{{totp:...}}` nhiều lần trong 30 giây, hoặc sau khi session vừa login lại bằng mã đó, thì chỉ lần đầu thành công. Vì vậy khi mã hiện tại của secret đã được gửi (hoặc copy bằng **Ctrl+Alt+O**), Corestra chờ sang mã kế tiếp rồi mới gửi (Repeater có thể chờ tối đa ~30 giây) và ghi chú vào **Output** của extension. Race run của Access Testing và các màn preview không chờ. Muốn cố tình gửi lại một mã (test OTP replay), bỏ tick **TOTP: wait for a fresh code…** ở [Project > Extension](VI-Project-Settings-and-Hotkeys). Theo từng hệ thống, Auth Profile có thể ghi đè bằng **Code reuse** ở tab TOTP ([Xác thực](VI-Authentication)).
- Mã TOTP tính theo giờ hệ thống (Unix time nên múi giờ không ảnh hưởng). Nếu đồng hồ server lệch, đặt **Project > Extension > TOTP clock offset** (số giây server nhanh hơn, âm nếu chậm hơn).
- Diagnostic chỉ nêu tên biến, không bao giờ in secret hay giá trị.
- Chuỗi transform đúng cú pháp vẫn có thể lỗi với dữ liệu thực tế khác độ dài hoặc định dạng; hãy thử với mẫu sát thực tế.
- File export project chứa nguyên secret `otpauth://`; xem [Cài đặt project và phím tắt](VI-Project-Settings-and-Hotkeys).

## Xem thêm

- [Extract và Inject](VI-Flowise-Extract-and-Inject)
- [Authentication](VI-Authentication)
- [Công thức xác thực](VI-Auth-Recipes)
- [Manual Testing](VI-Manual-Testing)
- [Xử lý sự cố](VI-Troubleshooting)
