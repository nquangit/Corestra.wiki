[English](Auth-Recipes) · **Tiếng Việt**

# Công thức xác thực

Các cấu hình Auth Provider và Auth Profile dùng ngay cho những kiểu xác thực phổ biến. Mỗi công thức nêu login flow cần extract gì và các dòng **Injection** của provider cần thêm. Dùng trang này sau khi đã nắm phần cơ bản ở [Authentication](VI-Authentication).

## Trước khi bắt đầu

- Mọi công thức giả định đã có login flow trong Flowise extract các giá trị vào key **không scope** (`accessToken`, không phải `auth.accessToken`). Xem [Extract và inject](VI-Flowise-Extract-and-Inject).
- Dòng injection được viết dạng `Location / Target / Value Template / Mode`, bốn cột sửa được của **Authentication > Auth Providers > (sửa) > Injection**. Thêm dòng bằng chuột phải **Add Bearer header**, **Add session cookie**, **Add CSRF header**, hoặc sửa một dòng bất kỳ.
- Host trong ví dụ: `app.example.com`. Actor: Alice, Bob, Admin, Anonymous.

## 1. Bearer token

Login extract:

```text
access_token -> accessToken
expires_in   -> expiresIn
```

Injection:

```text
HEADER / Authorization / Bearer {{auth.accessToken}} / OVERRIDE
```

Nếu response đã trả sẵn `Bearer ey...`, hoặc extract token thuần bằng transform `stripPrefix:Bearer `, hoặc dùng `{{auth.accessToken}}` mà không thêm prefix lần nữa. Nếu không, request sẽ mang `Bearer Bearer ...`.

## 2. Session cookie

Login response:

```http
HTTP/1.1 200 OK
Set-Cookie: SESSION=s-example; Path=/; HttpOnly; Secure
```

Extract rule trong Flowise: Source side `RESPONSE`, Type `COOKIE`, Selector `SESSION`, biến `sessionId`.

Injection:

```text
COOKIE / SESSION / {{auth.sessionId}} / OVERRIDE
```

Injection `COOKIE` gộp vào header Cookie của request và chỉ thay cookie cùng tên. Session dạng cookie thường không trả expiry, nên đặt **State TTL (s)** ở mức an toàn (ví dụ `180`); nếu không, login có thể chạy trước mọi target.

## 3. Bearer + cookie + CSRF

Login extract `accessToken`, `sessionId`, `csrfToken`, `expiresIn`.

```text
HEADER / Authorization / Bearer {{auth.accessToken}} / OVERRIDE
COOKIE / SESSION       / {{auth.sessionId}}          / OVERRIDE
HEADER / X-CSRF-Token  / {{auth.csrfToken}}          / OVERRIDE
```

Khi CSRF token gắn với session cookie, luôn extract cả hai từ cùng một login/refresh flow để không bao giờ ghép giá trị của hai session khác nhau.

Công thức này hợp với app có một token cho mỗi lần login, gửi trong header. Khi token nằm trong trang hoặc form field, hoặc đổi theo từng trang, dùng **Live traffic > CSRF tokens** của provider thay cho dòng `X-CSRF-Token`: [CSRF token](VI-Session-Handler#csrf-token). Để cả hai thì dòng đó thắng. Tính năng này chỉ có ở live traffic và Manual Testing, nên Access Testing vẫn cần dòng đó.

## 4. Nhiều cookie

Mỗi cookie một dòng:

```text
COOKIE / SESSIONID / {{auth.sessionId}} / OVERRIDE
COOKIE / ROUTEID   / {{auth.routeId}}   / OVERRIDE
```

Không tạo một dòng có Target `Cookie` chứa toàn bộ chuỗi cookie. Target của dòng `COOKIE` là tên một cookie.

## 5. API key cố định cho mỗi actor

Không cần login flow.

1. Tạo Auth Profile với **Provider** = **Manual**.
2. Trong tab **Headers**, thêm `X-API-Key = alice-api-key-example`.

Headers và Cookies của profile được inject (ghi đè) vào mọi request của actor đó. Nếu template cần key trong body hoặc query, thêm nó vào **Auth Variables** với tên `apiKey` và tham chiếu `{{auth.apiKey}}`.

## 6. Basic authentication

Giá trị đã encode sẵn, profile Manual, tab **Headers**:

```text
Authorization = Basic dXNlcjpleGFtcGxl
```

Nếu flow sinh ra giá trị base64, extract vào `basicCredential` và inject:

```text
HEADER / Authorization / Basic {{auth.basicCredential}} / OVERRIDE
```

## 7. Token trong query string

```text
QUERY / access_token / {{auth.accessToken}} / OVERRIDE
```

Target là tên parameter thuần: không có `?` hay `=`. Chỉ giá trị được ghi (và tên, khi parameter được thêm mới) được URL-encode; các parameter khác giữ nguyên. `OVERRIDE` thay tại chỗ mọi parameter cùng tên, `APPEND` thêm một parameter nữa, `SKIP_IF_PRESENT` giữ nguyên request nếu tên đó đã có.

## 8. Device ID, nonce hoặc hash tính sẵn khi login

Giá trị riêng theo actor nhưng ổn định thì đặt trong **Credentials**:

```text
deviceId  = device-alice
loginHash = precomputed-hash-alice
```

Login flow inject chúng từ `credentials.deviceId` và `credentials.loginHash`. Nếu hash phụ thuộc timestamp hoặc nonce của server, hãy tính nó trong flow (transform của Flowise hoặc một step trước); không lưu hash sẽ hết hạn làm credential. Xem [Giá trị và transform](VI-Flowise-Values-and-Transforms).

## 9. Xoay vòng refresh token

Provider: **Fallback** `REFRESH_THEN_LOGIN`, **Refresh flow** `Auth - Refresh`.

Refresh flow inject `auth.refreshToken` và extract lại:

```text
accessToken
refreshToken
expiresIn
```

Nếu endpoint refresh cần refresh token trong header, đặt inject rule ngay trên request refresh: Target `REQUEST_HEADER`, Selector `Authorization`, Value source `TEMPLATE`, template `Bearer {{auth.refreshToken}}`, Write strategy `OVERWRITE`.

Giá trị extract được merge vào state của actor, nên refresh token mới thay refresh token cũ; nếu response refresh không có refresh token mới thì giữ giá trị cũ. Ở lần chạy đầu tiên chưa có refresh token: refresh bị bỏ qua trước khi gửi và login được chạy. Tên key phải khớp chính xác: nếu login extract `refresh_token` thì refresh phải dùng `auth.refresh_token`.

## 10. Validate bằng `/me`

```text
Fallback:       VALIDATE_THEN_REFRESH_THEN_LOGIN
Validate flow:  GET /api/me
Success rule:   STATUS_CODE / 200
Failure rule:   STATUS_CODE / 401
```

Validate flow chạy với state của actor; hãy cho step của nó inject rule riêng (ví dụ `Bearer {{auth.accessToken}}`), vì injection rule của provider không áp vào các flow của chính provider.

Bước kiểm tra actor trước khi chạy plan Access Testing không cần flow: đặt `GET /api/me` vào **Check > Whoami** của provider; request được gửi kèm injection của provider và state của actor. Xem [Kiểm tra whoami](VI-Authentication#kiểm-tra-whoami).

## 11. Actor ẩn danh

Tạo Auth Profile `Anonymous` với **Provider** = **Manual**, không có Headers, Cookies hay Auth Variables. Dùng nó trong matrix row kiểm tra truy cập chưa xác thực. Đảm bảo target template không có `Authorization` hoặc `Cookie` cố định.

## 12. Login cần mã TOTP

Lưu secret ở tab **TOTP** của profile với key `otp`, rồi trong login flow inject:

```text
Target: REQUEST_JSON_PATH   Selector: otp   Value source: TEMPLATE   Template: {{totp:credentials.otp}}
```

Mã được tính khi request login được gửi. Xem [Authentication](VI-Authentication).

## 13. Login cần OTP qua e-mail (Mailpit / MailHog)

Trong lab mà app gửi mã về Mailpit, login flow tự đọc mail được: xóa hộp thư (`DELETE /api/v1/messages`), login, tìm mail (`GET /api/v1/search?query=to:user@example.test`, regex `"ID":"([^"]+)"` → `mailId`), đọc `GET /api/v1/message/{{mailId}}` rồi extract mã bằng regex như `"Text":"[^"]*?\b(\d{6})\b`, sau đó inject vào bước verify. Thêm điều kiện Sleep/Retry cho mail đến chậm. Từng bước: [hướng dẫn Mail OTP](https://github.com/nquangit/Corestra/blob/main/guides/MAIL_OTP.md).

## 14. OAuth 2.0 / OIDC từ mẫu có sẵn

**Auth Providers > +** (hoặc chuột phải danh sách) **> New provider from template…** sinh sẵn provider và các flow Flowise; không gửi request nào cho tới khi login chạy.

1. Chọn mẫu (bảng bên dưới) rồi điền **Token endpoint**, **Client id**, **Client secret** (để trống với public client), **Scope**, **Audience** (tuỳ chọn) và **Client authentication** (`HTTP Basic header` hoặc gửi trong body).
2. Tuỳ chọn: nhập **Issuer** rồi bấm **Discover**. Corestra gửi đúng một `GET <issuer>/.well-known/openid-configuration` để điền token endpoint và authorization endpoint. Endpoint nằm trên host khác host của issuer sẽ hiện cảnh báo ghi rõ cả hai host: kiểm tra trước khi login.
3. Tạo provider, rồi thêm một Auth Profile cho mỗi actor với credential mà mẫu cần.

Mọi mẫu đều tạo:

- login flow: một request lấy token, các tham số là Inject Rule của Flowise;
- extractor `access_token → accessToken`, `refresh_token → refreshToken`, `id_token → idToken`, `expires_in → expiresIn` (hạn của Auth State);
- injection `Authorization: Bearer {{auth.accessToken}}`;
- success rule "đã extract `accessToken`" và failure rule status `401`. Chỉ tick **Session lost on … also 403** khi API trả `403` cho token hết hạn; nếu không, một `403` từ chối hợp lệ sẽ làm login lại và gửi lại.

Client id/secret, scope, audience và redirect URI nằm ở **default variables** của flow (Flow settings > Variables); credential cùng tên trong Auth Profile (`client_id`, `client_secret`, …) thay giá trị đó cho actor ấy. Sau khi tạo, mọi thứ vẫn sửa được như provider bình thường.

| Mẫu | Flow | Credential của Auth Profile |
| --- | --- | --- |
| Client credentials | Login (`grant_type=client_credentials`) | không cần; hoặc `client_id` / `client_secret` để đăng nhập bằng client khác |
| Resource owner password | Login (`grant_type=password`) + Refresh | `username`, `password` |
| Refresh token (rotating) | Login (`grant_type=refresh_token`) | `refreshToken` = token đầu tiên; mỗi lần login lưu token mới nhất vào Auth State và lần sau dùng token đó |
| Authorization code + PKCE | Login + Refresh | chế độ cookie: `idpCookie` (session cookie của IdP); chế độ dán URL: không cần |

Authorization code + PKCE cần thêm **Authorization endpoint**, **Redirect URI** và cách lấy code:

- **IdP session cookie**: bước 1 gửi request authorize (`response_type=code`, `state`, `code_challenge={{pkce.challenge}}`, `S256`) kèm `Cookie: {{idpCookie}}` rồi lấy `code` từ header `Location`; bước 2 đổi code lấy token với `code_verifier={{pkce.verifier}}`. IdP phải redirect thẳng về (đã có session và consent); Corestra không tự follow redirect. Nếu cần đăng nhập IdP trước, capture các bước đó vào trước bước 1 và extract cookie vào biến `idpCookie`.
- **Dán redirect URL**: mỗi lần login hiện hộp thoại chứa authorize URL của lần chạy này; mở URL trong trình duyệt, đăng nhập, rồi dán địa chỉ được chuyển tới (hoặc chỉ code). Nhờ refresh flow, bạn chỉ bị hỏi lại khi refresh thất bại.

`{{pkce.verifier}}` / `{{pkce.challenge}}` được giải thích ở [Giá trị và transform](VI-Flowise-Values-and-Transforms#chữ-ký-và-pkce).

## 15. Login bằng form HTML hoặc SSO

**Có login flow.** Capture cả chuỗi (trang có form → POST login → các redirect), chọn các request đó rồi gửi vào Flowise trong một lần. Corestra tìm hidden field và tham số của redirect rồi tạo rule; không phải viết regex. Nó đọc gì và tạo rule nào: [Form HTML và redirect](VI-Flowise-Extract-and-Inject#form-html-và-redirect).

**Không có login flow** (CAPTCHA, passkey, SSO không viết flow được): đăng nhập bằng trình duyệt rồi dùng [Take session for](VI-Authentication#lấy-session-từ-một-request-của-browser).

## Những gì chưa hỗ trợ

| Trường hợp | Cách xử lý |
| --- | --- |
| Giá trị auth nằm trong JSON body, form field hoặc URL path | Provider injection chỉ làm `HEADER`, `COOKIE`, `QUERY`. Dòng `BODY_JSON`, `BODY_FORM`, `PATH` cũ chỉ cảnh báo. Đặt `{{auth.key}}` trong Access Template, dùng Flow Target với inject rule của Flowise, hoặc thêm local injection rule trong Session Handler (hỗ trợ target form, JSON path và body). |
| Success/failure dựa trên field JSON hoặc logic tùy biến | Dùng `JSON_PATH` với operator (ví dụ `$.authenticated EQUALS true`), `VARIABLE` trên token đã extract, và nhóm AND để kết hợp nhiều điều kiện. Xem [Success và Failure rule](VI-Authentication#success-và-failure-rule). |
| OTP theo counter (`otpauth://hotp`) | Không hỗ trợ; nhập mã tương tác (xem [Giá trị và transform](VI-Flowise-Values-and-Transforms)). |
| CAPTCHA khi login | Không tự động hóa. Đăng nhập bằng trình duyệt rồi [lấy session từ một request của nó](VI-Authentication#lấy-session-từ-một-request-của-browser). |

## Chẩn đoán nhanh

| Hiện tượng | Kiểm tra |
| --- | --- |
| Login chạy trước mọi target | Login có extract expiry không? **State TTL (s)** có bằng `0` không? |
| Request của Alice mang token của Bob | Row chọn đúng Target Auth Profile / chọn đúng Session Profile chưa? Credentials có tách riêng từng profile không? Template có token cố định không? |
| Thiếu cookie | Target của `COOKIE` phải là tên cookie; key `auth.*` có tồn tại sau login không (tab Auth Variables)? |
| `Bearer Bearer ...` | Token extract đã có prefix; bỏ prefix trong template hoặc dùng `stripPrefix:Bearer `. |
| Refresh thành công nhưng target vẫn 401 | Refresh có extract token mới vào đúng key mà injection dùng không? |
| 403 gây login lại | Bỏ failure rule 403 nếu 403 là từ chối quyền hợp lệ. |
| Dry Run báo `auth.*` chưa resolve | Profile chưa có state cache; chạy auth một lần (ví dụ **Run Auth Now** trên Session Profile dạng linked). |
| Flow Contract cảnh báo tên có `auth.` | Bấm **Fix auth.\* extractor names**. |
| Login "thành công" nhưng session chưa đăng nhập | Success rule chỉ có `STATUS_CODE = 200`; thêm dấu hiệu `BODY_CONTAINS` từ trang đã đăng nhập. |

## Giới hạn và lưu ý

- Provider injection không áp vào các step login, refresh, validate hay keep-alive của chính provider.
- Headers và Cookies của profile luôn ghi đè; chỉ dùng cho giá trị thật sự thuộc actor đó.
- File export giữ nguyên mọi secret: xoá secret thật trước khi chia sẻ file.

## Xem thêm

- [Authentication](VI-Authentication)
- [Session Handler](VI-Session-Handler)
- [Extract và inject trong Flowise](VI-Flowise-Extract-and-Inject)
- [Tổng quan Access Testing](VI-Access-Testing-Overview)
- [Xử lý sự cố](VI-Troubleshooting)
