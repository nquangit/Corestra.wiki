[English](Choosing-a-Session) · **Tiếng Việt**

# Chọn session

Khi có nhiều Session Profile (Alice, Bob, Admin), mỗi live request cần được gắn với đúng một profile. Trang này trình bày bốn cách chọn: header đánh dấu `X-Corestra-User`, **Select session** (Ctrl+Alt+S), **Add session selection header** (Ctrl+Alt+H) và popup **Send with session…**, đồng thời giải thích profile nào thắng khi có nhiều profile cùng khớp.

## Trước khi bắt đầu

- Session Profile phải tồn tại và đã được cấu hình; xem [Session Handler](VI-Session-Handler).
- Mỗi actor thường đến từ một Auth Profile trong [Authentication](VI-Authentication).

Ví dụ xuyên suốt: `app.example.com`, các Auth Profile Alice, Bob và Admin, mỗi cái có Session Profile do Corestra tự tạo.

## Nên dùng cách nào

| Cách | Bạn làm gì | Phù hợp cho |
| --- | --- | --- |
| Header `X-Corestra-User` | Gõ `X-Corestra-User: Bob` vào request | Làm việc trong Repeater, request đã lưu, Intruder |
| **Select session** (Ctrl+Alt+S) | Chọn profile từ danh sách; Corestra ghi các header mà scope của nó cần | Đổi actor nhanh mà không cần nhớ tên header |
| **Add session selection header** (Ctrl+Alt+H) | Chọn một giá trị header đã cấu hình trong scope | Chèn một header chọn session đã biết |
| **Send with session…** | Popup hỏi dùng session nào có sẵn khi request được gửi | Quyết định lúc gửi, so sánh các actor trên cùng một request |

## Header đánh dấu X-Corestra-User

Mỗi Auth Profile mới được tạo kèm một Session Profile đang tắt, cùng tên, với scope Custom gồm một điều kiện:

```text
HEADER  X-Corestra-User  ^Alice$
```

1. Trong **Session Handler**, chọn profile `Alice` và tick **Enabled**. Làm tương tự cho Bob và Admin.
2. Trong Repeater, thêm header rồi gửi:

```http
GET /api/accounts/42 HTTP/1.1
Host: app.example.com
X-Corestra-User: Bob
```

3. Corestra chọn profile Bob, inject session của Bob và **bỏ `X-Corestra-User` trước khi request rời Burp**. Server không bao giờ thấy header này. Logger hiển thị request không còn header đó.

Chi tiết:

- Giá trị là tên Session Profile đã bỏ dấu về ASCII (`Quản trị` thành `Quan tri`, `đ` thành `d`) vì Burp gửi byte của header theo Latin-1; ký tự không in được khác thành `-`.
- Ký tự đặc biệt của regex `\ ^ $ . | ? * + ( ) [ ] { }` trong tên được escape một lần trong pattern: `Alice` cho `^Alice$`, `a.b` cho `^a\.b$`. Giá trị header bạn gõ là tên thuần (`a.b`).
- Nếu tên đã có, profile là `Alice (2)` và giá trị header là `Alice (2)`.
- Header bị bỏ trên mọi đường đi: live traffic qua Session Handler, và các request do chính Corestra gửi (flow, Manual Testing, Access Testing).
- Mọi bản sao của header đều bị gỡ trước khi request đi ra.
- Chỉ `X-Corestra-User` (và `X-PwnFox-Color` của PwnFox) bị bỏ. Nếu bạn dựng scope trên một header khác như `X-User`, header đó sẽ đến server, trừ khi strip header của **Send with session…** bỏ nó.

**User đã ghi tên không bao giờ rơi về General.** Request ghi tên một user chỉ được phục vụ bởi profile của chính user đó, kể cả khi scope của profile khác (ví dụ Burp target scope) cũng khớp. Nếu chuẩn bị session cho request đó bị lỗi, chính sách "chưa sẵn sàng" được áp dụng (mặc định `503`, xem [Session Handler](VI-Session-Handler#khi-session-chưa-sẵn-sàng-fail-closed)) thay vì gửi kèm identity đã capture. Live request ghi tên một user mà không profile đang bật nào khớp cũng nhận `503` của Corestra và một WARN ghi giá trị header, ví dụ:

- `no session for X-Corestra-User: Bob (session 'Bob' is off …)`; khi đó view **Sessions** hiện nút **Enable** cho profile đó;
- `… does not take INTRUDER requests` (**Requests from** của profile không gồm tool này);
- `no Session profile matches …`.

**Flowise và Manual Testing cũng dừng.** Áp dụng cho các lần chạy Flowise và actor Manual Testing ở chế độ **default** (Session Handler scope / selection). Request ghi tên user như vậy không được gửi, lần chạy báo lỗi với cùng lý do `no session for X-Corestra-User: Bob (…)`, có cả trong Log. Hai nơi này cũng dừng khi profile của Bob đang bật nhưng chưa sẵn sàng (login lỗi, Auth Profile hoặc Provider bị tắt), dù **Live traffic** của provider chọn gì. Khi step prerequisite của một [Auto Trigger](VI-Auto-Trigger#khi-request-bị-dừng) ghi tên user như vậy, request live bị dừng. Request không ghi tên ai thì không đổi. Muốn gửi step nguyên trạng, xoá header đó khỏi step.

## Màu PwnFox

Nếu bạn duyệt web bằng container của PwnFox, hãy gán mỗi màu container cho một user: nút **PwnFox colours…** (Session Handler, cạnh **Send with session…**) gán blue, cyan, green, yellow, orange, red, pink, magenta cho các Auth Profile. Cài đặt lưu theo project.

- Request từ container có màu đã gán (header `X-PwnFox-Color`) dùng Session profile linked của Auth Profile đó, tìm theo liên kết nên profile bị đổi tên như `admin (2)` vẫn đúng. Không bao giờ rơi về General: user tắt hoặc không có profile linked thì Burp nhận cùng `503` của Corestra.
- Container gửi màu tới mọi site nó mở, nên session chỉ được thêm khi request **nằm trong Burp target scope** hoặc khớp **các điều kiện không phải header của chính profile đó** (ví dụ login host). Host khác không nhận session: Log ghi một dòng WARN cho mỗi host, và **PwnFox colours…** liệt kê các host đã bỏ qua (v0.56.0).
- `X-Corestra-User` ghi rõ trong request thắng màu.
- Màu chưa gán: Log ghi WARN một lần cho mỗi màu, request đi theo scope bình thường.
- `X-PwnFox-Color` luôn bị gỡ trước khi request đi ra.

## Select session (Ctrl+Alt+S)

Select session liệt kê mọi Session Profile và, với profile bạn chọn, ghi đúng các header mà scope của nó cần vào request trong editor. Nó không bao giờ đổi Host, target, path, method hay body.

1. Mở request trong một editor sửa được (Repeater, hoặc editor request nào gõ được).
2. Nhấn **Ctrl+Alt+S**, hoặc chuột phải chọn **Corestra > Select session**.
3. Một danh sách tiêu đề **Select session** mở ngay tại con trỏ ("Sets the headers the profile's scope needs (never Host)"). Gõ để lọc, Up/Down để di chuyển, Enter để chọn, Esc để đóng. Trong menu chuột phải, các dòng tương tự hiện dưới dạng submenu.
4. Chọn `Bob`. Corestra đặt `X-Corestra-User: Bob` (thay `X-Corestra-User` đang có, bất kể hoa thường) và hiện thông báo nhỏ như `Corestra: Bob — X-Corestra-User: Bob`.
5. Gửi request.

Cách đọc từng dòng:

| Dòng | Ý nghĩa |
| --- | --- |
| `Bob` · `X-Corestra-User: Bob` | Chọn được; các header này sẽ được đặt. |
| `Alice` · `already matches` | Request đã khớp scope của Alice; chọn chỉ để xác nhận (`Corestra: request already matches Alice`). |
| `Admin  (off)` · `X-Corestra-User: Admin` | Profile đang tắt. Vẫn chọn được, header vẫn được ghi, và thông báo thêm `(profile is off)`; bật profile trong Session Handler, nếu không nó sẽ không được dùng. |
| `Bob` · `X-Corestra-User: Bob · Alice matches first` | Chọn được, nhưng sau khi đổi, một profile đang bật đứng trước (Alice) vẫn thắng. Sửa scope hoặc thứ tự danh sách. |
| dòng mờ với chữ đỏ | Không chọn được; chữ đỏ là lý do (bảng bên dưới). |

Lý do một profile không chọn được:

| Lý do | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| `host mismatch: needs ^admin\.example\.com$` | Điều kiện HOST, hoặc điều kiện `HEADER Host`, không khớp. Select session không bao giờ ghi lại Host. | Đổi target của Repeater sang đúng host. |
| `port mismatch: needs ...`, `protocol mismatch`, `path mismatch`, `method mismatch`, `body mismatch` | Một điều kiện không phải header không khớp. | Tự sửa request. |
| `header X-Role: needs ^(a\|b)$` | Điều kiện HEADER có pattern là regex thật chứ không phải giá trị literal, hoặc tên header không hợp lệ. | Tự gõ header, hoặc đơn giản hóa pattern thành `^value$`. |
| `X-User conditions conflict` | Hai điều kiện trên cùng một header cần hai giá trị khác nhau. | Sửa scope. |
| `outside Burp target scope` | Profile dùng `BURP_TARGET_SCOPE` và request không nằm trong Target scope của Burp. | Thêm host vào Target scope của Burp. |
| `invalid scope condition` | Một điều kiện có regex sai. | Sửa trong Session Handler > Scope. |
| `no usable scope rule` | Mọi scope rule đều rỗng. | Thêm điều kiện vào một rule. |

Những header nào được ghi:

- Chỉ các điều kiện HEADER chưa khớp có pattern là literal thuần: `^Alice$`, `Alice`, `^a\.b$`, `\Qa.b\E`. Anchor và escape được bỏ để lấy giá trị.
- Điều kiện HEADER có pattern trống ("header phải tồn tại") nhận giá trị `1`.
- Khi có scope rule, dùng shared conditions cộng một rule; trong các rule có thể thỏa, rule cần ít header nhất được chọn.
- Điều kiện request đã khớp thì giữ nguyên.
- Profile có sẵn **General** không được liệt kê.

Nếu chưa có Session Profile nào, hotkey hiện `Corestra: no Session Handler profiles yet`; mục menu hiển thị `Select session  (no Session Handler profiles)`. Trong viewer chỉ đọc, hotkey hiện `Corestra: focus an editable request editor (e.g. Repeater)`.

## Add session selection header (Ctrl+Alt+H)

Chức năng này chèn một giá trị header lấy từ cấu hình của bạn, không kiểm tra điều kiện nào khác.

1. Trong editor request sửa được, nhấn **Ctrl+Alt+H**, hoặc chuột phải **Corestra > Add session selection header**.
2. Nếu chỉ có một giá trị cấu hình, nó được chèn ngay; nếu có nhiều, một danh sách tiêu đề **Add session selection header** hiện ra (nhãn bên trái, `Header: value` bên phải).
3. Header thay header cùng tên đang có.

Danh sách gồm:

- Header chọn của **Send with session…**, nhãn `Ask for session when sent`, khi session selection đang bật (với preset: `X-User-Selection: 1`).
- Mọi điều kiện HEADER dạng literal của các Session Profile **đang bật** có scope Custom, nhãn là tên profile, hoặc `Profile / Rule` với điều kiện thuộc rule.

Trùng lặp (cùng header và giá trị) chỉ hiện một lần. Không có gì được cấu hình thì bạn nhận thông báo hướng dẫn bật Send with session hoặc thêm điều kiện HEADER literal như `^Alice$`.

Khác với Select session: Ctrl+Alt+H liệt kê giá trị header (chỉ profile đang bật) và chèn một cái; Ctrl+Alt+S liệt kê profile (kể cả profile đang tắt), kiểm tra toàn bộ scope với request và ghi mọi header profile cần.

## Popup Send with session…

Một lời nhắc dùng chung cho cả project, hỏi ngay lúc gửi nên áp session có sẵn nào.

1. Chuẩn bị session: bật từng Session Profile, bấm **Run Auth Now** và kiểm tra **State**.
2. Trong **Session Handler**, bấm **Send with session…**. Hộp thoại **Send with session — project settings** mở ra.
3. Tick **Enable session selection for matching live requests**.
4. **Tools:** tick các tool được phép hỏi: `REPEATER` (mặc định), `PROXY`, `INTRUDER`, `SCANNER`. Cần ít nhất một tool.
5. **Scope:** điều kiện request, sửa giống scope của Session Profile. Bấm **X-User-Selection preset** để dùng mặc định: một điều kiện shared `HEADER X-User-Selection` với pattern trống (header tồn tại, giá trị bất kỳ).
6. **Timeout (s):** 1 đến 3600, mặc định 300.
7. **Strip header (blank = keep):** mặc định `X-User-Selection`; chỉ bị bỏ khi việc chọn session thực sự diễn ra.
8. Bấm **Save**.

Sau đó trong Repeater:

```http
POST /api/transfer HTTP/1.1
Host: app.example.com
X-User-Selection: ask
Content-Type: application/json

{"from":"acct-42","amount":1}
```

Bấm **Send**. Hộp thoại **Corestra — Send with session** hiển thị tool, method và URL, cùng danh sách session dùng được (tên profile, kèm tên và role của actor liên kết). Chọn một cái và bấm **Continue**. Corestra kiểm tra lại session, áp injection rule của nó ở chế độ bắt buộc rồi gửi. Mỗi request khớp đều hỏi lại; không nhớ lựa chọn trước.

Một session chỉ được đưa ra khi:

- Session Profile đang bật và state có sẵn, chưa hết hạn theo TTL của Corestra;
- với profile linked: actor đang bật, provider tồn tại và đang bật (hoặc actor là Manual);
- không có tác vụ xác thực hay maintenance nào đang chạy cho profile hoặc actor đó;
- mọi injection rule áp dụng được đều render đầy đủ từ state hiện tại và dùng `OVERWRITE` (mode `OVERRIDE` của provider). Rule `APPEND` hoặc `SKIP_IF_PRESENT` làm profile không dùng được, vì chúng có thể giữ hoặc trộn xác thực gốc.

**Cancel**, đóng hộp thoại, Esc, timeout, không có session dùng được, session hết hạn trong lúc chọn, hoặc lỗi injection đều **drop** request. Không có fallback về session gốc, profile khác hay việc login. Lý do nằm trong tab [Log](VI-Log) của Corestra. Popup dùng chung hàng đợi với các prompt interactive input, và timeout tính cả thời gian chờ.

Popup không bao giờ login. Nếu không có session nào được đưa ra, kiểm tra Enabled, **Run Auth Now**, State/TTL, bộ lọc tool của rule cục bộ và write strategy.

## Template trong Repeater

Request đi qua một session (scope khớp, kể cả `X-Corestra-User`, hoặc popup **Send with session…**) được điền placeholder ngay trước khi gửi, trước khi chạy injection rule của profile. Viết ở bất kỳ đâu: request line, header hoặc body. Không cần cấu hình thêm, trừ traffic **Proxy**: phải bật **Project > Variables > Render variables in Proxy traffic** (mặc định tắt).

| Placeholder | Lấy từ |
| --- | --- |
| `{{auth.<key>}}`, `{{auth.header.<tên>}}`, `{{auth.cookie.<tên>}}` | State của Auth Profile được link |
| `{{credentials.<key>}}` | Credentials của Auth Profile được link (username, password, …) |
| `{{session.<key>}}` | State của Session Profile độc lập (không link) |
| `{{totp:<một key ở trên>}}` | Mã TOTP hiện tại từ secret, ví dụ `{{totp:credentials.otp}}` |

Ví dụ:

```http
POST /api/mfa/verify HTTP/1.1
Host: app.example.com
X-Corestra-User: Alice
Content-Type: application/json

{"user":"{{credentials.username}}","code":"{{totp:credentials.otp}}"}
```

Không cần nhớ tên biến: nhấn **Ctrl+Alt+V** trong request editor (hoặc chuột phải **Corestra > Insert session variable**). Popup liệt kê biến của session đang khớp với request, có xem trước giá trị rút gọn (8 ký tự đầu, TOTP hiện mã đang chạy; các mẫu `{{runtime.*}}` nằm trong mục con **Runtime values ›**); nếu chưa session nào khớp thì liệt kê biến của mọi profile. Biến được chọn sẽ chèn tại con trỏ hoặc thay đoạn đang bôi đen.

- Placeholder mà session không có được gửi nguyên văn và liệt kê trong tab [Log](VI-Log) của Corestra. Các `{{...}}` khác (ngoài `auth`, `credentials`, `session`, `data`) không bao giờ bị đụng tới.
- Request không đi qua session nào thì không được render.
- Repeater vẫn hiển thị template bạn viết; request thực sự đã gửi (đã render) xem trong **Logger**.
- `{{data.*}}` (Data Profile) không được điền ở đây.

## Profile nào thắng

Với mỗi live request, Session Handler quyết định theo thứ tự:

1. **Traffic của chính Corestra** (flow, retry, gửi qua Proxy Pipeline) và traffic từ **extension khác** không được xử lý (trừ khi session binding của Auto Trigger bắt traffic extension). `X-Corestra-User` vẫn bị bỏ.
2. **User đã ghi tên**: request có `X-Corestra-User` (hoặc màu PwnFox đã gán) nhận profile của user đó hoặc `503` của Corestra; không thử các bước dưới.
3. **Send with session…**: nếu đang bật và request khớp tool và scope của nó, popup quyết định. Scope riêng của profile được chọn bị bỏ qua cho request này; bộ lọc tool của rule cục bộ vẫn áp dụng.
4. **Khớp scope**: nếu không, dùng profile **đang bật đầu tiên** trong danh sách **Session profiles** (trừ General) có scope khớp. Nếu nhiều profile khớp, profile đầu tiên thắng. Profile mới được thêm vào cuối; **Duplicate** chèn bản sao ngay sau bản gốc.
5. **General**: nếu không có gì khớp, profile General được dùng khi nó đang bật và scope của nó (mặc định là Burp target scope) khớp. Mặc định nó không có xác thực nên không inject gì.
6. Nếu không, request được gửi nguyên trạng.

Muốn biết bước nào đã quyết định cho một request cụ thể, mở **Sessions › Why this session** ([Session Handler](VI-Session-Handler#why-this-session)).

Select session hiển thị trước kết quả của bước 4: `Alice matches first` nghĩa là Alice vẫn thắng sau khi header được đặt.

Các tính năng khác tự chọn session riêng: Access Testing dùng Target Auth Profile của từng row với transport cách ly; Auto Trigger có thể gắn session của request kích hoạt cho toàn bộ flow ([Auto Trigger](VI-Auto-Trigger)); Manual Testing có thể theo lựa chọn của project hoặc một session cố định ([Manual Testing](VI-Manual-Testing)).

## Đổi hotkey

**Project > Extension** có các ô **Add session header (editor)** (mặc định `Ctrl+Alt+H`), **Select session (editor)** (mặc định `Ctrl+Alt+S`) và **Insert session variable (editor)** (mặc định `Ctrl+Alt+V`). Xóa trống một ô để tắt hotkey đó. Mỗi hotkey của Corestra phải khác nhau. Nếu Burp từ chối một tổ hợp (trùng phím tắt khác), lý do được ghi trong tab [Log](VI-Log) của Corestra; trên một số layout bàn phím Windows, Ctrl+Alt hoạt động như AltGr, hãy chọn phím khác. Xem [Cài đặt project và hotkey](VI-Project-Settings-and-Hotkeys).

## Giới hạn và lưu ý

- Select session chỉ sửa header. Profile có scope ở host khác vẫn không chọn được cho đến khi bạn đổi target của request.
- Chọn một profile đang tắt vẫn ghi header của nó, nhưng Session Handler không dùng profile đó cho đến khi bạn bật nó.
- Giá trị header chỉ được suy ra từ pattern literal. `(?i)^alice$` hay `^(alice|bob)$` không phải literal; hãy tự gõ các header đó.
- Cả hai hotkey chỉ hoạt động trong editor request (ngữ cảnh hotkey message editor của Burp). Ctrl+Alt+H chỉ liệt kê profile đang bật; Ctrl+Alt+S liệt kê tất cả.
- Chỉ `X-Corestra-User` và `X-PwnFox-Color` luôn bị bỏ; các header chọn session khác sẽ đến server trừ khi chúng là strip header của Send with session.
- Popup Send with session liệt kê profile theo tên (kèm actor/role với profile liên kết). Các profile trùng tên hiện là `Tên #1`, `Tên #2` theo thứ tự trong danh sách Session Handler.
- Send with session chỉ kiểm tra state cục bộ của Corestra; server có thể đã thu hồi session.
- Việc chọn session chỉ áp xác thực. Page ID, processor ID hay field khác gắn với session trong body không được cập nhật; xem [Session Handler](VI-Session-Handler).

## Xem thêm

- [Session Handler](VI-Session-Handler)
- [Authentication](VI-Authentication)
- [Auto Trigger](VI-Auto-Trigger)
- [Manual Testing](VI-Manual-Testing)
- [Cài đặt project và hotkey](VI-Project-Settings-and-Hotkeys)
- [Xử lý sự cố](VI-Troubleshooting)
