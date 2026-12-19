[English](Auto-Trigger) · **Tiếng Việt**

# Auto Trigger

Auto Trigger chạy một flow quanh traffic live của Burp. Khi request từ Repeater, Proxy, Scanner, Intruder hoặc tool khác khớp trigger của một step, Corestra chạy các step đứng trước, inject giá trị của chúng vào request live, để Burp gửi, rồi extract từ response live và chạy các step đứng sau. Dùng tính năng này để scan hoặc gửi lại một request cần token, processor ID hay CSRF mới lấy từ các request trước.

## Trước khi bắt đầu

- Dựng và chạy thử flow bằng tay trước ([Flow và Step](VI-Flowise-Flows-and-Steps), [Extract và Inject](VI-Flowise-Extract-and-Inject)). Nếu **► Run Flow** không chạy được thì Auto Trigger cũng không.
- Flow phải đang bật (menu tab flow **Enable**), step cũng vậy.

## Một lượt trigger diễn ra thế nào

Với mỗi request live, Corestra duyệt các flow đang bật và các step đang bật theo thứ tự; step đầu tiên có trigger khớp sẽ được chọn (mỗi request chỉ một match).

1. **Kiểm tra input.** Mọi biến mà các step sẽ chạy cần đến phải có từ profile đã chọn hoặc từ một extractor phía trước. Nếu không, request live bị drop.
2. **Prerequisite.** Các step đứng trước step khớp chạy từ template đã lưu, với inject, extract và condition/action rule của chính chúng.
3. **Request live.** Extract rule phía REQUEST của step khớp đọc request live, rồi inject rule của step được áp vào nó (chế độ bắt buộc: rule nào không áp được thì request bị drop). Burp gửi kết quả; payload live gốc được giữ nguyên ở mọi chỗ không có rule ghi đè.
4. **Response live.** Extract rule phía RESPONSE của step khớp đọc response thật.
5. **Downstream.** Các step sau step khớp, tới phạm vi đã chọn, chạy ở nền với toàn bộ biến trên.

Mỗi request live có context riêng biệt. Các payload Scanner chạy song song không bao giờ dùng chung token hay response, kể cả khi response về không theo thứ tự. Giá trị extract được không bao giờ ghi vào Auth Profile hay Data Profile dùng chung.

## Bật trigger

1. Trong **Flowise**, chọn step mà request live sẽ thay thế.
2. Mở view **Trigger** của step trên thanh icon. Thẻ tóm tắt cho biết trigger hiện tại (khi nào chạy, chạy gì, với session nào, lỗi cấu hình) và **Auto trigger On/Off**; bấm **Edit…** để mở form đầy đủ (**Done** quay lại thẻ).
3. Tick **Enable auto-trigger for this step**.
4. Ở **Source tools:** tick các tool được phép kích hoạt: **Proxy**, **Repeater**, **Scanner**, **Intruder**, **Target**, **Logger**, **Extensions / Extender**.
5. Ở **When triggered, execute:** chọn:
   - **Up to this step**: chỉ prerequisite và request live.
   - **Up to step:** một step phía sau (downstream dừng ở đó).
   - **Full flow**: chạy cả mọi step sau request live.
6. Tuỳ chọn: chọn input **Auth Profile:** và **Data Profile:**, rồi **Check inputs…** (xem bên dưới).
7. Xem lại **Match rules:** (mục tiếp theo). Thiết lập được lưu ngay khi thay đổi; step hiện badge **Trigger**.
8. Gửi một request khớp từ tool đã chọn và kiểm tra **Flow Log** (bật **All flows (incl. child flows)**) để thấy các lượt prerequisite và downstream.

Step được capture đã có sẵn một trigger đang tắt với hai match rule: Host và Path của request đã capture.

## Match rule

Chuột phải bảng **Match rules:** > **Add match rule** (double-click để sửa, **Duplicate**, Delete để xoá). Trong dialog, **Match on:** một phần của request:

| Match on | Đọc | Ghi chú |
| --- | --- | --- |
| **Method** | HTTP method | Tick **GET**, **POST**, **PUT**, **PATCH**, **DELETE**, **HEAD**, **OPTIONS**, hoặc nhập **Or custom regex:**. |
| **Host** | Hostname | |
| **Path** | Path không gồm query | |
| **Query string** | Query thô, không có `?` | |
| **URL (path + query)** | Path cộng `?query` | |
| **Header** | Giá trị của **Header name:** | Pattern rỗng = header có mặt. |
| **Cookie** | Giá trị của **Cookie name:** | Pattern rỗng = cookie có mặt; cookie không có thì không bao giờ khớp. |
| **Parameter (query or form)** | Giá trị của **Parameter name:** | Field query hoặc form URL-encoded. Quy tắc có mặt tương tự. |
| **Content-Type** | Header `Content-Type` | |
| **Body** | Body request | |
| **JSON body (JSONPath)** | Các giá trị mà **JSON path:** chọn trong body JSON | Ví dụ `$.user.role`, `$..id`, `$.items[?(@.type=='admin')]`. Regex chạy trên từng giá trị được chọn, chỉ cần một giá trị khớp. Pattern rỗng = path tồn tại; body không phải JSON thì không khớp. |

- **Pattern (regex):** là regex Java, tìm ở bất kỳ vị trí nào trong giá trị; neo giá trị chính xác bằng `^...$`. Regex sai bị từ chối ngay trong editor.
- **NOT (match when this does not match)** đảo rule, ví dụ `NOT Path ~ ^/logout`.
- **Ignore case** làm regex không phân biệt hoa/thường.
- Kết hợp bằng **All rules must match** (mặc định) hoặc **Any rule matches**. Không có rule nào thì mọi request từ các tool đã chọn đều khớp.

## Cung cấp input từ profile

Bộ chọn **Auth Profile:** và **Data Profile:** trong form của view **Trigger** (**Edit…**) là nguồn biến tuỳ chọn, chỉ dành cho trigger này:

| Lựa chọn | Cung cấp |
| --- | --- |
| **Auth Profile = Alice** | `credentials.*` và auth state chưa hết hạn dưới dạng `auth.*`, `auth.header.*`, `auth.cookie.*` (cùng alias không prefix như `username` cho các flow login cũ) |
| **Data Profile = Account A** | `data.*` |
| **None** | Không lấy gì từ loại profile đó |

Chọn Auth Profile chỉ đọc dữ liệu của nó. Không login, không áp injection rule của Auth Provider và không thay đổi Session Handler. Auth state đã hết hạn bị bỏ ra (credentials vẫn được cung cấp, nên step login vẫn chạy được). Data Profile có owner là Bob không tự chọn credentials của Bob; ghép Alice với dữ liệu của Bob là một phép thử truy cập chéo hợp lệ.

**Check inputs…** mở **Auto-trigger input check**: mỗi **Step**, **Variable** và **Source / status** (`Selected profile`, một extractor, hoặc `Missing / blank`). Không hiển thị giá trị nào. Dòng trạng thái dưới các bộ chọn tóm tắt các input còn thiếu.

Những gì làm request live bị dừng:

- Key bắt buộc bị thiếu hoặc rỗng, và không extractor nào phía trước cung cấp.
- Profile đã chọn bị xoá hoặc bị tắt.
- Inject rule đang bật không áp được (ví dụ body JSON không hợp lệ).
- Extractor lẽ ra tạo giá trị nhưng không tạo được, tính đến lúc step cần giá trị đó chạy.

**None** không bao giờ có nghĩa là "dùng giá trị trong request đã capture". Field không có inject rule giữ giá trị live; field có rule đang bật không bao giờ bị gửi với giá trị cũ. Rule đang tắt và step ngoài phạm vi không cần input.

## Giữ payload của Scanner: Target inject rules

Nếu Scanner đang fuzz `accountId` trong khi step khớp inject `data.accountId`, injection sẽ ghi đè mọi payload.

1. Trong view **Trigger** > **Edit…**, bấm **Target inject rules…** (dialog **Auto-trigger target inject rules**).
2. Bỏ tick **Apply on live target** cho rule `accountId`; giữ tick các rule token và processor ID.
3. Xác nhận.

Thay đổi này chỉ áp cho request live của trigger này. Rule đã lưu vẫn bật cho **Run Flow**, Auth Provider, prerequisite và downstream. Nếu sau đó bạn xoá một rule đã loại trừ, trigger báo tham chiếu cũ; mở lại dialog và xác nhận để dọn.

## Ràng buộc session của request kích hoạt cho cả lượt chạy

Khi request Repeater mang `X-User: user-x`, Session Handler chọn Session Profile X cho nó, nhưng các step đã lưu của flow không có header đó. Để mọi step dùng X:

1. Cấu hình Session Profile X và Y (liên kết với Auth Profile, scope theo header) và chạy authentication một lần; xem [Session Handler](VI-Session-Handler) và [Chọn session](VI-Choosing-a-Session).
2. Trong view **Trigger** > **Edit…**, tick **Use session from triggering request for the entire execution**.
3. Để trống **Extra session origins (comma-separated):** trừ khi các step gọi tới origin khác. Nhập origin chính xác (scheme, host, port), ví dụ `https://api.example.test, https://files.example.test:8443`, rồi nhấn **Enter**. Không wildcard, không path, không thông tin đăng nhập.
4. Gửi từ Repeater với `X-User: user-x`; lần chạy sau với `user-y` sẽ dùng Y. Child flow chạy bởi `TRIGGER_FLOW` thừa hưởng ràng buộc.

Hành vi:

- Inject rule thông thường chạy trước; injection của session được ràng buộc áp sau cùng, nên token cũ trong template không thể thắng. Session injection lọc theo tool gốc (ví dụ REPEATER).
- Chỉ origin của request kích hoạt và các origin bổ sung được nhận session; đích khác làm lượt chạy dừng.
- Rule session phải là `OVERWRITE` với giá trị giải được và không rỗng, và phải dùng target Header, Cookie, Query Parameter, Form Field, JSON Path hoặc Raw Body Replace. Rule regex replacement và Raw Body Append bị từ chối khi ràng buộc.
- Trước mỗi request, Corestra kiểm tra profile còn bật, chưa hết hạn và không đổi. Login hoặc refresh giữa lượt chạy làm ràng buộc hết hiệu lực và lượt chạy dừng; keep-alive chỉ kéo dài TTL thì không.
- Lỗi luôn dừng lượt chạy (kể cả có action retry) và được ghi là `Trigger stopped` / `Auto-trigger stopped` kèm `[SESSION_BINDING_ABORTED]`.
- Ràng buộc chỉ inject phần xác thực. Biến như `auth.*`, `credentials.*`, `data.*` mà inject rule dùng vẫn cần input từ profile hoặc extractor.

## Kích hoạt từ extension khác

1. Tick **Extensions / Extender** trong **Source tools:** (thêm **Scanner** nếu Burp báo traffic của extension đó là Scanner).
2. Giữ match rule cụ thể. Với target JSON `POST`, thêm **Method** `^POST$`, vì các tool như Param Miner gửi biến thể với method và body khác.
3. Khi có ràng buộc session, injection rule của Session Handler phải cho phép tool `EXTENSIONS`.

Burp chỉ báo loại tool `EXTENSIONS`, không cho biết extension nào, nên checkbox áp cho tất cả; hãy thu hẹp bằng match rule. Request do chính Corestra gửi (flow, login, Access Testing, Manual Testing) không bao giờ kích hoạt trigger, dù dùng transport nào. Một số extension cũ biểu diễn request bị drop thành response rỗng và có thể tự ghi lỗi.

## Hiện response của prerequisite và downstream trong response live

Trong **⚙ Flow settings > Aggregation**, đặt **Final step:** là **Triggered step (relative)** và chọn **Mode:**; rồi tick các step muốn hiện ở mục **Steps in the aggregation** của cùng trang (cũng chính là ô **Include this step's response in the live response** trong view **Trigger** của từng step). Khi đó body response live mà Burp hiển thị được thay bằng các response đã chọn theo thứ tự step. Nếu downstream có đóng góp, Burp chờ chúng (tối đa 60 giây); khi timeout hoặc lỗi, một dòng `[Corestra] ...` được nối vào phần đã hoàn tất. Xem [Flow và Step](VI-Flowise-Flows-and-Steps).

## Ví dụ: scan step 3 của flow 4 step

Flow `Transfer - Create` trên `app.example.com`:

```text
1. POST /api/login        inject credentials.username/password, extract token
2. GET  /api/transfer/new inject auth.token, extract processorId
3. POST /api/transfer     inject auth.token, processorId, data.accountId   <- scan step này
4. GET  /api/transfer/last kiểm tra kết quả của step 3
```

1. Chọn step 3 > view **Trigger** > **Edit…** > **Enable auto-trigger for this step**.
2. **Source tools:** chỉ **Repeater** và **Scanner**.
3. **When triggered, execute:** **Full flow** (step 4 cần response của step 3).
4. **Auth Profile:** Alice; **Data Profile:** Account A (chỉ vì step 3 dùng `data.accountId`).
5. **Check inputs…**: mọi biến đều có nguồn; `processorId` hiện extractor của nó là nguồn.
6. Match rule: **Method** `^POST$` và **Path** `^/api/transfer$`.
7. **Target inject rules…**: bỏ tick `accountId` để giữ payload của Scanner.
8. Gửi step 3 sang Repeater và bấm gửi; sau đó chạy active scan trên nó.

Output `token` của step 1 dùng được ở các step sau dưới tên `token` hoặc `auth.token` (lượt trigger tạo alias `auth.` cho output không có scope; key đã có scope như `data.*` thì giữ nguyên).

## Giới hạn và lưu ý

- Mỗi request live chỉ một trigger: step khớp đầu tiên trong flow đang bật đầu tiên sẽ thắng. Viết match rule cụ thể khi nhiều flow cùng theo dõi một host.
- Match rule mặc định khi capture dùng host và path đã quote, tìm ở bất kỳ vị trí nào, nên `/api/users` cũng khớp `/api/users/5`. Neo bằng `^...$` nếu cần khớp chính xác.
- Bỏ tick mọi ô **Source tools:** nghĩa là trigger không bao giờ chạy. **Extensions / Extender** luôn phải tick tường minh.
- Condition/action rule của step khớp không chạy trên request live, và Corestra không bao giờ gửi lại request live; lỗi kết nối của nó do Burp xử lý. Prerequisite và downstream thì được retry. Muốn retry traffic live, xem [Global Retry](VI-Global-Retry).
- Khi một prerequisite có action retry, các lượt prerequisite của flow đó được chạy tuần tự: payload khác chờ trong lúc Sleep và retry. Việc này làm scan chậm hơn nhưng tránh dồn request vào endpoint đang bị rate limit.
- Lỗi xảy ra trước request live sẽ drop nó (Burp có thể hiện request bị huỷ hoặc response rỗng). Prerequisite đã gửi không được hoàn tác. Sau request live, lỗi chỉ dừng các step downstream.
- Downstream chờ response live tối đa 5 phút; quá thời gian đó lượt chờ bị huỷ.
- Lỗi hiện trong tab [Log](VI-Log) của Corestra (area **Auto Trigger**) dạng `Auto-trigger stopped [flow / step] [messageId=N]: lý do`, nêu các key thiếu và step tạo ra chúng. Lỗi injection mô tả hình dạng body (method, Content-Type, kích thước), không bao giờ in nội dung.
- Lựa chọn profile chỉ lưu ID. Flow export riêng không mang theo profile; chọn lại sau khi import. Project chưa có binding mở ra với **None**.

## Xem thêm

- [Flow và Step](VI-Flowise-Flows-and-Steps)
- [Extract và Inject](VI-Flowise-Extract-and-Inject)
- [Condition và lỗi](VI-Flowise-Conditions-and-Errors)
- [Session Handler](VI-Session-Handler)
- [Chọn session](VI-Choosing-a-Session)
- [Global Retry](VI-Global-Retry)
- [Watch](VI-Watch)
