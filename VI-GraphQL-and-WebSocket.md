**Tiếng Việt** · [English](GraphQL-and-WebSocket)

# GraphQL và WebSocket

Corestra đọc được request GraphQL ở mọi chỗ cần biết "đây là request nào", biến template GraphQL thành template theo từng operation hoặc theo alias variant cho Access Testing, và mở được một WebSocket đã capture dưới tên nhiều actor cùng lúc. Không có verdict tự động: bạn tự đọc kết quả.

## Trước khi bắt đầu

- Với việc theo actor (template, WebSocket), tạo mỗi actor một Auth Profile trong [Authentication](VI-Authentication).
- Template GraphQL nằm trong Access Testing; xem [Tổng quan Access Testing](VI-Access-Testing-Overview).

## Corestra nhận ra request GraphQL thế nào

Một request là GraphQL khi body là:

- JSON `{"query": "...", "operationName": "...", "variables": {...}}`;
- mảng JSON các object như trên (batch);
- body `Content-Type: application/graphql` (chỉ có document);
- hoặc, với GET không có body, `?query=...&variables=...` (Auto Trigger, Insights).

Persisted query (chỉ có `operationName` + `extensions`, không có `query`) được nhận theo tên. Mỗi operation có một nhãn:

| Trường hợp | Nhãn |
| --- | --- |
| Có tên | `mutation UpdateUser` |
| Ẩn danh | `query user,viewer` (tên các root field) |
| Persisted query | `operation GetUser` |

Tên operation là `operationName` nếu có, nếu không thì là operation có tên đầu tiên trong document. Body hỏng hoặc không phải GraphQL thì đơn giản là "không phải GraphQL" (không báo lỗi). Document lớn hơn 1 MiB không được đọc.

## Chọn request theo operation GraphQL

| Ở đâu | Cách dùng |
| --- | --- |
| **Session Handler > Scope** | Điều kiện **GraphQL operation**: regex chạy trên nhãn của từng operation (chỉ cần một operation khớp), ví dụ `^mutation (UpdateUser\|DeleteUser)$`; pattern trống = mọi request GraphQL. Điều kiện này parse body của mọi live request được kiểm tra, nên đặt nó trong cùng rule với `HOST`/`PATH` của endpoint GraphQL. Xem [Session Handler](VI-Session-Handler#các-loại-điều-kiện). |
| **Flowise > Trigger** | Match on **GraphQL operation**, cùng cú pháp; batch khớp khi có một operation khớp. Xem [Auto Trigger](VI-Auto-Trigger#match-rule). |
| **Manual Testing > Compare** | Cột step hiện `POST /graphql · mutation UpdateUser`; phần chi tiết cặp có dòng "GraphQL operation identical/differs", để biết hai actor có gửi cùng operation không. Xem [Manual Testing](VI-Manual-Testing#so-sánh-actor-và-đưa-sang-access-testing). |
| **Access Testing > Insights** | Có mutation thì template là state-changing, chỉ có query/subscription thì read-only (lý do ghi tên operation). ID trong `variables` được tìm thấy, kể cả khi `variables` là chuỗi JSON hoặc nằm trong query string của GET. |

## Template GraphQL trong Access Testing

Chuột phải một template trong **Access Testing > Templates**.

### Split GraphQL batch into one template per operation

Body batch (từ hai operation trở lên) được tách thành mỗi operation một template, thêm ngay sau template gốc, tên `<tên> · mutation X`. Template batch vẫn giữ. Template không phải batch thì có toast báo và không có gì thay đổi.

### GraphQL alias variants…

Kỹ thuật IDOR / bypass rate limit kinh điển của GraphQL: hỏi cùng một root field nhiều lần trong một request, mỗi lần dưới một alias với một giá trị khác.

1. Chọn **Root field** và **Argument** (ví dụ `user` / `id`).
2. Nhập giá trị, mỗi dòng một giá trị; hoặc chọn một key ở **Values from Data Profiles** để điền giá trị của key đó từ mọi Data Profile (ID của các user khác).
3. **Add template**.

Một template được thêm: field gốc giữ nguyên ở đầu (biến `$id` vẫn được dùng), sau đó là `v1: user(id: 7) { name } v2: user(id: 8) { name }`. Số nguyên được viết dạng số, trừ khi argument gốc là chuỗi literal.

Cả hai thao tác giữ `{{placeholder}}` (kể cả placeholder không có ngoặc kép như `{"id": {{data.userId}}}`), HTTP version và header, và không gửi request nào. Template mới được phân loại lại (Insights) và đếm lại placeholder.

## Open this WebSocket as actors

1. Chuột phải request upgrade WebSocket (Proxy HTTP history, Repeater…) hoặc một message trong **Proxy > WebSockets history** → **Corestra → Open this WebSocket as actors…**.
2. Drawer mở ra (vẫn giữ khi đổi tab). Tick các actor (Auth Profile đang bật; profile Anonymous mặc định không tick) rồi nhấn **Connect**.
3. Với mỗi actor, request upgrade được chuẩn bị như một lần gửi lại của [Shadow](VI-Shadow-Replay): login nếu cần, bỏ identity đã capture, thêm auth của actor, bỏ `X-Corestra-User`. Burp mở một socket bằng đúng request đó, gồm cả header và cookie.
4. Gõ message rồi bấm **Send to all**: một text message tới mọi socket đang mở. Placeholder nhận [giá trị riêng của từng actor](#giá-trị-riêng-của-từng-actor-trong-message).
5. Mỗi actor một cột: `→` đã gửi, `←` đã nhận, kèm giờ; frame binary hiện dạng hex. Socket không mở được ghi lý do (login failed, `Burp could not open the WebSocket: connection failed (server answered 403 Forbidden)`…); tooltip ở tiêu đề cột hiện request đã gửi.
6. **Reconnect** đóng rồi mở lại; log cũ được giữ và nối tiếp dưới dòng `reconnected`. Bấm ra ngoài khi socket còn mở chỉ cất tạm drawer; **Close sockets** hoặc nút **Close** mới đóng hết.

Ví dụ: mở socket chat dưới tên Alice và Bob, gửi `{"type":"whoami"}` rồi so hai cột; Logger thấy hai request upgrade với auth khác nhau.

### Giá trị riêng của từng actor trong message

Nhiều app đăng nhập bằng message WebSocket đầu tiên. Nếu bạn dán token của một user, mọi socket đều thành user đó và kết quả so sánh sẽ sai. Hãy dùng placeholder:

```json
{"type":"auth","token":"{{auth.token}}"}
```

- **Dùng được**: `{{auth.*}}`, `{{credentials.*}}`, `{{totp:credentials.otp}}`, `{{runtime.*}}` và `{{profile.<tên>.<key>}}`, kèm pipe transform. `{{profile.…}}` đọc đúng profile được nêu tên nên mọi actor nhận cùng một giá trị. **Insert variable…** (hoặc Ctrl+Alt+V trong ô message) liệt kê các biến của những actor đang tick.
- **Đã gửi gì**: ô message giữ nguyên placeholder, mỗi cột hiện đúng đoạn text đã gửi, và dòng dưới ô đếm số actor đã gửi và không gửi.
- **Không gửi**: actor thiếu giá trị, giá trị rỗng, transform lỗi hoặc placeholder viết sai thì không được gửi message. Cột của actor ghi `not sent: …` kèm lý do; các actor khác vẫn được gửi. Anonymous không có `auth.*` hay `credentials.*`.
- **Session**: giá trị được đọc lúc gửi, nên login mới được dùng ngay. Gửi message không tự login; login đã hết hạn vẫn được gửi, kèm ghi chú trong cột.
- **Dấu ngoặc kép và xuống dòng** trong giá trị làm hỏng message JSON. Message vẫn được gửi, kèm ghi chú. Hãy viết `"{{credentials.name | jsonEscape}}"`.
- **TOTP**: mã đã dùng sẽ đợi mã kế tiếp, thường tối đa 30 giây. Các actor dùng chung một secret đợi nối tiếp nhau: 3 actor thì tối đa 3 chu kỳ.
- **Key** có dấu cách hoặc dấu tiếng Việt dùng được (`{{credentials.mật khẩu}}`). Key chứa `|`, `{` hoặc `}` thì không, nên không được liệt kê.
- **Đoạn `{{…}}` khác**, ví dụ `{{7*7}}`, được gửi như bạn gõ. Đoạn bắt đầu bằng `{{auth.`, `{{credentials.`, `{{runtime.`, `{{profile.`, `{{data.`, `{{session.` hoặc `{{totp:` luôn được hiểu là placeholder, nên không gửi được `{{session.clear()}}` từ đây. `data.*` và `session.*` chỉ dùng được qua `{{profile.<tên>.…}}`.
- Không có hỗ trợ riêng cho Socket.IO, SignalR hay STOMP: hãy gõ cả frame.

## Giới hạn và lưu ý

- Kết quả WebSocket chỉ trong bộ nhớ: tối đa 2.000 message mỗi actor và 64K ký tự mỗi message. Log (area WebSocket) ghi INFO khi socket mở và WARN khi không mở được.
- Burp chỉ gắn được handler nhận message của Corestra ngay sau khi socket đã mở, nên message server đẩy ngay lúc đó có thể bị lỡ. Chỉ gửi text message.
- Alias variants cần field viết trực tiếp trong operation (không lấy từ named fragment) và body chỉ có một operation (batch thì split trước). Body JSON được Jackson ghi lại: cách escape có thể khác, giá trị không đổi.
- Điều kiện GraphQL operation trong scope của session parse body trên đường live; hãy giới hạn hẹp.

## Xem thêm

- [Session Handler](VI-Session-Handler)
- [Auto Trigger](VI-Auto-Trigger)
- [Manual Testing](VI-Manual-Testing)
- [Tổng quan Access Testing](VI-Access-Testing-Overview)
- [Shadow Replay](VI-Shadow-Replay)
