[English](Flowise-Flows-and-Steps) · **Tiếng Việt**

# Flowise: Flow và Step

Flowise lưu các request Burp thành những **flow** có thứ tự, dùng lại được. Mỗi request trở thành một **step** có thể extract giá trị, inject giá trị, retry và gọi flow khác. Dùng Flowise cho mọi chuỗi nhiều request cần chạy lại: login, refresh, setup, hành động đang test, post-check và dọn dẹp.

## Trước khi bắt đầu

- Corestra đã được cài và load (xem [Bắt đầu](VI-Getting-Started)).
- Các request cần dùng đã có trong Proxy history, Repeater hoặc Logger, tốt nhất là kèm response. Response được capture là dữ liệu mà preview và các tính năng gợi ý rule dựa vào.

## Không gian làm việc Flowise

Mở **Corestra > Flowise**.

| Khu vực | Nội dung |
| --- | --- |
| Tab flow (phía trên) | Mỗi flow một tab, có thể xếp vào [nhóm flow](#nhóm-flow-trên-dải-tab) có màu. **+** (tooltip "Add new flow") tạo flow; chuột phải tab để mở menu flow. |
| Toolbar | **Run flow**, **Run step**, **Run from here** (xem [Chạy flow](#chạy-flow-hoặc-một-step)) và trạng thái chạy. Menu **⋯** có **Render**, **Strict**, **Context** và **Send via**; cài đặt khác mặc định hiện thành chip cạnh nút Run (`as Bob`, `step 4 via Proxy`), bấm chip để đổi. Bên phải là nút chuyển **Editor / Flow Log**. |
| Cột trái, phía trên | Dòng **⚙ Flow settings** ghim ở đầu (xem [Flow settings](#flow-settings-rule-dùng-chung-và-biến-mặc-định)), sau đó là các step dạng timeline theo thứ tự chạy: số thứ tự trong vòng tròn, công tắc bật/tắt, tên, host (ở step đầu và chỗ đổi host), status code và thời gian của lần chạy gần nhất, method, endpoint, badge. [Đường giá trị](#đường-giá-trị) nối step đang chọn với các step dùng chung giá trị. Từ 15 step có ô lọc. |
| Cột trái, phía dưới | Tab **Rules** của step đang chọn (xem [Chi tiết của step](#chi-tiết-của-step)). ⧉ đưa nó ra cửa sổ riêng. |
| Thanh icon (mép phải) | **Target**, **If/Then** và **Trigger** của step đang chọn, mỗi view có badge số (xem [Chi tiết của step](#chi-tiết-của-step)). |
| Bên phải, hết chiều cao | **Editor** hiện request và response của step đang chọn: mặc định là **Template** / **Saved** đã lưu, hoặc **Last sent** / **Last run** lấy từ Flow Log (xem [Last sent và Last run](#xem-request-gửi-gần-nhất-và-response-lần-chạy-gần-nhất)); **Editor \| ◉ Highlight** cho thấy rule đọc/ghi ở đâu (xem [Highlight view](#highlight-view)). **Flow Log** hiện mọi request/response thực tế đã gửi/nhận. |

Cột trái rộng 420 px (hẹp nhất 340); kéo divider để đổi, **«** ẩn cả cột. ⤢ phóng to vùng tab chi tiết (danh sách step thành bộ chọn `Step n/N · tên ▾ ◀ ▶`), ▾ hoặc **Ctrl+Alt+D** thu gọn; chế độ và divider được nhớ theo từng flow. Xem [Workspace](VI-Workspace).

## Đường giá trị

Các đường bên trái danh sách step nối step **đang chọn** với step cho nó giá trị và step dùng giá trị của nó; các dòng được nối ghi `gives token` hoặc `uses token`.

- Nét liền: đã có rule chuyển giá trị.
- Nét đứt: giá trị khớp nhưng chưa có rule. Dùng **Suggest** để thêm.
- Vòng tròn vàng: biến mà step cần nhưng không gì trong flow đặt.

Hover để xem chi tiết, bấm để tới step. Rule inject ghi `from step N`, menu có **Go to step N**.

**Sơ đồ cho báo cáo:** chuột phải tab flow → **Copy as Mermaid diagram**. Flow được chép thành sequence diagram (GitHub, Obsidian, HackMD vẽ được), chỉ có tên biến, không có giá trị; path giữ như lúc capture, bỏ phần query.

## Tạo flow

1. Bấm **+** trên dải tab flow (hoặc **+ New Flow** ở màn hình trống).
2. Nhập tên trong dialog **New Flow**. Đặt tên theo mục đích, ví dụ `Auth - Login`, `Accounts - Read`, `Transfer - Create`.
3. Thêm step bằng cách capture request (mục tiếp theo). Flowise không có nút tạo "step trống": mọi step đều đến từ một request được capture.

Giữ flow nhỏ và một mục đích. Các flow login, refresh, setup, target, post-check, teardown tách riêng sẽ dễ dùng lại trong [Authentication](VI-Authentication) và [Access Testing](VI-Access-Testing-Overview) hơn một flow lớn làm mọi thứ.

## Capture request vào flow

Từ bất kỳ nơi hiển thị request nào của Burp (Proxy history, Repeater, Logger, message editor):

1. Chọn một request, hoặc nhiều dòng trong Proxy history / Logger.
2. Chuột phải > **Corestra**, rồi chọn:
   - **Add to Active Flow  [tên]** để thêm vào flow đang mở trong Flowise, hoặc
   - **Add to Corestra Flow** > một flow, hoặc **New Flowise flow…** (ô nhập tên mặc định là `METHOD /path`).
3. Thông báo nhỏ `Corestra: added N requests to flowise flow ...` xác nhận; step mới được chọn sẵn.

Hotkey: **Ctrl+Alt+F** (mặc định) mở bảng chọn ngay tại con trỏ, liệt kê các flow (flow đang mở đứng đầu) và **New Flowise flow…**. Dùng phím mũi tên và Enter. Đổi hoặc xoá hotkey ở **Project > Extension**; xem [Project Settings và Hotkeys](VI-Project-Settings-and-Hotkeys).

Một step được capture chứa:

- Request (method, path và query, header, body, host, port, scheme). Dòng `Host` chỉ được giữ khi khác với đích (virtual host); nếu không thì dựng lại từ host và port đã lưu. HTTP version được giữ (HTTP/2 vẫn là HTTP/2), và body không phải text UTF-8 thuần được giữ nguyên byte, nên được gửi đúng từng byte chừng nào body chưa bị sửa. Cả hai được giữ qua export/import và khi chép sang Manual Testing.
- Request không có host đích bị từ chối (không còn tự điền `example.com`). Khi capture nhiều request một lúc, step đi theo đúng thứ tự request đã được gửi.
- Response đi kèm, lưu dạng Base64 trong project nên còn sau khi reload. Đây là "response đã lưu" dùng cho preview, gợi ý và badge status.
- Một rule Auto Trigger **đang tắt**, điền sẵn tiêu chí Host và Path của request này.
- Error strategy "fail flow" (xem [Condition và lỗi](VI-Flowise-Conditions-and-Errors)).

Capture từ hai request trở lên cùng lúc thì Corestra còn tự correlate: tìm giá trị từ các step trước xuất hiện lại trong request sau và tự thêm cặp extract/inject tương ứng. Dialog tóm tắt cho biết bao nhiêu rule được áp dụng và bao nhiêu bị bỏ qua (xung đột hoặc độ tin cậy thấp). Chi tiết ở [Extract và Inject](VI-Flowise-Extract-and-Inject).

## Quản lý step

| Thao tác | Cách làm |
| --- | --- |
| Đổi thứ tự | Kéo thả step trong danh sách. Thứ tự chạy theo thứ tự danh sách. |
| Bật / tắt | Bấm checkbox trên dòng, hoặc chuột phải > **Enable** / **Disable**. Step tắt bị bỏ qua ở mọi lần chạy, prerequisite và downstream. |
| Đổi tên | Double-click tên hoặc chuột phải > **Rename…**, gõ tên, Enter hoặc bấm ra ngoài để lưu. Esc huỷ. |
| Nhân bản | Chuột phải > **Duplicate**. Bản sao (`tên (copy)`) được chèn ngay bên dưới. Bản sao vẫn bật, trừ khi step gốc có Auto Trigger đang bật thì bản sao bị tắt để trigger không chạy hai lần. |
| Xoá | **×** trên dòng, hoặc chuột phải > **Delete…** (có xác nhận). |
| Cách gửi | Chuột phải > **Send via** (xem bên dưới). |
| Access Testing | Chuột phải > **Convert Step to Access Template**, **Add Step as Matrix Target**, **Suggest Setup from This Step**. Xem [Tổng quan Access Testing](VI-Access-Testing-Overview). |

Dòng step (hai dòng chữ):

| Phần | Ý nghĩa |
| --- | --- |
| Số trong vòng tròn | Vị trí của step, nối bằng một đường theo thứ tự chạy và tô màu theo lần chạy gần nhất: xanh 2xx, vàng 3xx hoặc đang chạy, đỏ 4xx/5xx hoặc lỗi, không màu khi chưa chạy. |
| Tên, method, endpoint | Tên step ở trên, method và endpoint ở dưới. Hover để xem số rule và ghi chú của step; chuột phải > **Clear note** xoá ghi chú. |
| Trạng thái (bên phải) | Status code và thời gian của lần chạy gần nhất trong phiên; cập nhật trực tiếp khi đang chạy (đang chạy / xong / lỗi). Danh sách cuộn theo step đang chạy cho tới khi bạn cuộn đi chỗ khác, và thanh công cụ đếm `step 14 of 200`. |
| **E**n / **I**n | Số extract rule và inject rule. |
| **⑂ If** | Step có rule If/Then; bấm để mở view **If/Then**. |
| **⚡** | Step đang bật Auto Trigger. |
| **×** | Xoá step (có hỏi lại). Hiện ở dòng đang rê chuột và dòng đang chọn. |

## Quản lý flow

Chuột phải một tab flow:

| Mục menu | Tác dụng |
| --- | --- |
| **Rename…** | Đổi tên tại chỗ (double-click tab cũng được). |
| **Duplicate** | Sao chép flow với tên `(copy)` không trùng. |
| **Analyze & apply rules…** | Correlate mọi step và thêm cặp extract/inject; xem [Extract và Inject](VI-Flowise-Extract-and-Inject). |
| **Disable** / **Enable** | Flow tắt bị session handling của Burp và Auto Trigger bỏ qua. Vẫn chạy tay được. |
| **Copy to Manual Testing** | Tạo bản sao chỉnh sửa được trong [Manual Testing](VI-Manual-Testing). Không gửi traffic. |
| **Add Flow as Access Target**, **Add Flow Last Step as Matrix Target**, **Create Templates from Flow Steps** | Tạo các đối tượng Access Testing ở trạng thái tắt; xem [Flow Target trong Access Testing](VI-Access-Testing-Flow-Targets). |
| **Create Auth Provider from Flow…** | Mở hộp thoại Add Auth Provider với flow này là Login Flow; xem [Authentication](VI-Authentication). |
| **Add to group ▸** / **Remove from group** | Đưa flow vào một nhóm flow mới hoặc có sẵn, hoặc rút ra khỏi nhóm (xem mục sau). |
| **Change Color** | Màu tab. |
| **Delete…** | Xoá flow (có xác nhận). |

## Nhóm flow trên dải tab

Gom các flow liên quan thành nhóm, giống cách Burp Repeater nhóm tab:

1. Chuột phải một tab flow > **Add to group ▸ New group…** rồi đặt tên, hoặc chọn một nhóm có sẵn trong cùng submenu.
2. Nhóm hiện thành một nhãn màu đứng trước các tab của nó, và các flow trong nhóm mang màu của nhóm.
3. Bấm vào nhãn để thu gọn hoặc mở rộng nhóm. Nhóm đã thu gọn vẫn hiện flow bạn đang làm việc.
4. Chuột phải nhãn để có **Add flow…**, **Duplicate group**, **Rename…**, **Expand/Collapse**, **Change Color** và **Ungroup** (chỉ bỏ nhóm, các flow vẫn còn).
   - **Add flow…** mở danh sách có ô tìm kiếm gồm các flow ngoài nhóm (flow đang ở nhóm khác có ghi chú "in <nhóm>"). Flow bạn chọn được chuyển xuống cuối nhóm này.
   - **Duplicate group** sao chép mọi flow của nhóm, giữ nguyên tên, vào một nhóm mới tên `<tên> (copy)` đặt ngay sau nhóm gốc.

**Kéo thả** để sắp xếp flow và nhóm:

| Kéo | Thả lên | Kết quả |
|---|---|---|
| Tab flow | Tab flow khác | Nằm trước hoặc sau tab đó (nửa trái hoặc nửa phải) và vào nhóm của tab đó; thả lên tab không thuộc nhóm thì flow ra khỏi nhóm |
| Tab flow | Nhãn nhóm | Vào nhóm đó, đứng đầu nhóm |
| Tab flow | **+** | Về cuối dải tab, không thuộc nhóm nào |
| Nhãn nhóm | Một tab hoặc nhóm khác | Cả nhóm di chuyển ra trước hoặc sau đó |

Một vạch xanh báo chỗ sẽ thả.

**Tên nhóm ở các ô chọn flow.** Ở mọi chỗ chọn hoặc hiện flow theo tên (login/refresh/validate flow của Auth Provider, auth flow của Session Handler, setup/teardown flow của Access Testing, hành động **Trigger flow**, Scheduler, **Send to flow**), flow trong nhóm hiện dạng `nhóm → flow`, ví dụ `dev auth → Login`. Số `#n` chỉ được thêm khi trùng toàn bộ nhãn (cùng tên nhóm và cùng tên flow).

Mỗi flow chỉ thuộc tối đa một nhóm; **Remove from group** đưa nó ra khỏi nhóm, còn **Add to group ▸ <nhóm>** thêm nó vào cuối nhóm đó. **Duplicate** giữ bản sao trong cùng nhóm, và nhóm tự mất khi flow cuối cùng của nó bị gỡ. Nhóm được lưu trong Burp project và trong **Export Project**, không có trong file export một flow. Nhóm chỉ để sắp xếp tab: không có chức năng "chạy cả nhóm".

## Flow settings: rule dùng chung và biến mặc định

Dòng **⚙ Flow settings** ghim phía trên step 1 chứa thiết lập cho cả flow. Badge của nó là số rule dùng chung đang bật cộng với số biến mặc định. Bấm dòng này thì Flow settings mở thành drawer với các trang **Shared rules**, **If/Then**, **Default variables**, **Target** và **Flow**. Dòng này không kéo thả hay xoá được. Flow trong Manual Testing cũng có dòng này.

Trang **Shared rules**:

- **Inject rule dùng chung** chạy trên mọi step, *trước* inject rule riêng của step. Nếu step có rule riêng đang bật cùng target và selector (tên header không phân biệt hoa thường) thì rule của step được dùng, rule chung bị bỏ qua ở step đó. Ví dụ: `User-Agent: MyApp/5.2` cho cả flow, hoặc `Authorization: Bearer {{auth.accessToken}}` cho mọi step trừ step login.
- **Extract rule dùng chung** chạy trên response của mọi step, *sau* extractor riêng của step. Extractor của step ghi cùng tên biến thì được ưu tiên. Ví dụ: lấy CSRF token mới nhất từ cookie `XSRF-TOKEN` sau mỗi request.
- Chuột phải bảng để có **Add** / **Edit** (hoặc double-click, Enter), **Exclude steps…** (danh sách step có checkbox; bỏ chọn step nào thì step đó bỏ qua rule, hiện trong cột **Skips steps**), **Copy rule(s) to clipboard** / **Paste rules** (dùng chung clipboard rule với bảng rule của step, xem [Copy rule](VI-Flowise-Extract-and-Inject#copy-rule-sang-step-khác-hoặc-qua-clipboard)), **Duplicate**, **Remove** và **Clear all**. Checkbox **On** bật/tắt từng rule.
- Tab **Rules** của mỗi step liệt kê mọi rule chung đang bật dưới **⚙ From flow settings** (chữ nghiêng, pill `flow`; bị gạch và ghi `overridden` khi rule của step thay thế). Checkbox của dòng là *áp dụng cho step này*: bỏ tick thì riêng step đó bỏ qua rule (dòng vẫn hiện, bị gạch, pill `skipped here`). Double-click để mở Flow settings. **Enable all** / **Disable all** (có cả ở trang Target và If/Then) bật/tắt mọi rule của bảng cho cả flow.
- [`REQUEST_REMOVE_HEADER`](VI-Flowise-Extract-and-Inject#các-target-inject) rất hợp để dùng ở đây, ví dụ bỏ `If-None-Match` hoặc `Accept-Encoding` khỏi mọi request.
- **Add** / **Edit** mở rule trên cùng trang sửa rule như rule của step ([Trang sửa rule](VI-Flowise-Extract-and-Inject#trang-sửa-rule)), thay chỗ các bảng. Trang lưu vào đúng flow mà drawer được mở cho; khi còn thay đổi chưa lưu, drawer hiện **Not saved**, Esc hay bấm ra ngoài chỉ ẩn drawer, **Ctrl+S** để lưu.

Trang **If/Then**: rule điều kiện/hành động (retry, sleep, dừng flow, chạy flow khác) kiểm tra trên response của **mọi** step, *sau* If/Then riêng của step (action của step đã Break/Retry thì rule chung không chạy). Ví dụ `status = 401 → Stop flow` cho cả flow. Add/Edit mở editor dạng thẻ như If/Then của step; **Exclude steps…** như trang Shared rules, dòng có pill `skips N steps`. View **If/Then** của step (thanh icon) liệt kê chúng dưới **⚙ From flow settings** với cùng checkbox *áp dụng cho step này*, badge đếm cả rule chung. *Retry current step* đếm riêng từng step; *Retry flow from start* của rule chung dùng một bộ đếm cho cả flow (tối đa 10).

**Cả step một lần**: chuột phải step > **Skip all flow settings here** (mọi rule chung, target rule và If/Then hiện có) hoặc **Use all flow settings here**. Rule tạo sau đó vẫn áp cho step này. View **Target** của step có thêm **Use the flow target on this step**: bỏ tick để step gửi tới origin đã capture.

Trang **Default variables**: bảng `key = value`, sửa trực tiếp trong ô. Đây là giá trị khởi đầu của mỗi lần chạy, dùng được trong rule (`{{device}}`) và trong template Manual Testing. Thứ tự ưu tiên, thấp nhất trước:

`biến mặc định < Run Context hoặc biến của lane Manual Testing (khác rỗng) < giá trị extract trong lần chạy`

Key trống bị bỏ qua; key trùng thì lấy giá trị đầu tiên.

Trang **Target**: danh sách target rule có thứ tự, đổi nơi kết nối, header Host và TLS SNI của các step khớp (ví dụ flow capture ở dev chạy trên prod): bảng rule ở trên, form của rule đang chọn ở dưới (tự lưu). Target rule riêng của step (view **Target** trên thanh icon) ghi đè chúng. Xem [Target rule](VI-Flowise-Target-Rules). Manual Testing không áp target rule.

Không còn trang Aggregation: mỗi trigger tự tổng hợp output (xem [Aggregation](#aggregation-và-đăng-ký-session-handling)). Trang **Flow**: **Enable this flow**, **Register as session-handling prerequisite** và chế độ **Organizer log** của flow.

Flow settings áp dụng trên mọi đường chạy flow: **Run flow** / **Run step**, Manual Testing, flow con được trigger, flow login và keep-alive của Auth Provider, Auto Trigger (prerequisite, request live, step downstream), Access Flow Target, scenario setup và teardown. Các bước kiểm tra biến thiếu (Run Context, input của Auto Trigger, Auth Provider) cũng tính đến rule chung và coi biến mặc định là đã có. Thiết lập được lưu cùng flow và đi theo bản sao của flow; project cũ vẫn mở bình thường. File export chứa nguyên các giá trị này.

## Sửa request đã lưu

Request editor và response editor trong Flowise là chỉ đọc. Muốn đổi request:

- Capture lại request đã sửa (ví dụ sửa trong Repeater, gửi, thêm vào flow rồi xoá step cũ), hoặc
- Dùng **Copy to Manual Testing** để có request template chỉnh sửa được với placeholder `{{variable}}`. Xem [Manual Testing](VI-Manual-Testing).

Giá trị thay đổi theo từng lần chạy (token, ID, OTP) không nên sửa tay: hãy dùng inject rule.

## Chọn cách gửi một request

1. Chọn step.
2. Dùng **⋯ › Send via** trên toolbar, hoặc chuột phải step > **Send via**:
   - **Use Project settings** (mặc định): theo send mode của Project.
   - **Standard**: gửi qua HTTP API của Burp, kể cả khi Project mặc định là Proxy Pipeline.
   - **Proxy Pipeline**: gửi qua proxy listener cấu hình trong **Project**, kể cả khi mặc định là Standard.
3. Lựa chọn được lưu ngay cho request đó, giữ nguyên sau reload và export/import project.

Không có thiết lập cho cả flow; một flow có thể trộn nhiều chế độ. Override áp dụng cho mọi lần Corestra tự gửi step đó: Run Flow, Run Step, login/keep-alive của Auth Provider, setup của Access, flow target, teardown, retry, prerequisite và downstream của Auto Trigger. Request live mà Auto Trigger match luôn do chính Burp gửi. Send mode được giải thích ở [Project Settings và Hotkeys](VI-Project-Settings-and-Hotkeys).

## Chạy flow hoặc một step

Các nút nằm trên toolbar Flowise.

1. Tuỳ chọn: đặt **⋯ › Context** (nút hiện lựa chọn hiện tại, ví dụ `Context: Alice · 1 custom`):
   - **Auth Profile** cung cấp `credentials.*`, `auth.*`, `auth.header.*`, `auth.cookie.*` của actor đó.
   - **Data Profile** cung cấp `data.*`. Chọn Auth Profile khác owner thì Data Profile đang chọn bị bỏ.
   - **Custom variables…** (dialog **Run Context · custom variables**): mỗi dòng một `key=value`; dòng bắt đầu bằng `#` bị bỏ qua; value được chứa thêm dấu `=`. Custom variable ghi đè giá trị từ profile.
   - **Clear context** xoá cả ba.
   Context chỉ là trạng thái UI cục bộ, không lưu vào flow.
2. Bấm **Run flow** để chạy mọi step đang bật từ đầu đến cuối, chọn một step rồi bấm **Run step** (`Ctrl+Enter`) để chỉ gửi step đó, hoặc **Run from here** để chạy từ step đang chọn tới cuối. **Run step** và **Run from here** dùng lại các giá trị mà lần chạy trước của flow để lại. **Stop** (`Ctrl+Alt+X`) hiện ở chỗ Run flow khi đang chạy và không gửi thêm step nào; nút Run chỉ bật lại khi request đang bay đã xong. **Run flow** bị tắt khi flow chưa có step nào đang bật.
3. Trước khi gửi, Corestra kiểm tra mọi key `credentials.*`, `auth.*`, `data.*` mà inject rule đang bật dùng đều có sẵn (từ context hoặc từ extractor đang bật ở step trước). Nếu thiếu, dialog **Incomplete Run Context** nêu tên các key thiếu.

Kết quả:

- Mỗi dòng step hiện trạng thái trực tiếp (đang chạy, xong kèm status code và thời gian, lỗi). Không còn bảng kết quả riêng.
- Dòng step có pill **N not applied** khi inject rule hay extractor không áp được ở lần chạy gần nhất (thiếu biến, không khớp, giá trị JSON rỗng); rê chuột để xem danh sách.
- Trạng thái trên toolbar nêu kết quả; khi có step lỗi, bấm vào đó để chọn step. Mọi lần thử, kể cả retry, nằm trong [Flow Log](#xem-traffic-trong-flow-log); **Last sent** / **Last run** hiện lượt mới nhất của step đang chọn.

**Run step** không chạy các step trước: biến mà các step đó lẽ ra extract lấy từ lần chạy trước của flow hoặc từ **⋯ › Context**. Dùng **Run flow** khi các step phụ thuộc nhau. **Run step** cũng chạy được step đang tắt, tiện để thử trước khi bật.

- **Render** hiện request mà step đang chọn tạo ra (target rule, inject rule, ký AWS SigV4) trong một dialog chỉ đọc, không gửi đi. Session của Session Handler chỉ được thêm khi **Run step** gửi thật nên Render không hiện; xem request đã gửi trong Flow Log. [Flow Log](#xem-traffic-trong-flow-log) ghi nó là `RENDERED` (chưa gửi), không phải lỗi.
- **Strict** không cho chạy khi còn biến được tham chiếu mà chưa có giá trị, và dừng ở inject rule đầu tiên không áp được thay vì gửi request thiếu nó. Lựa chọn được nhớ theo từng flow trong lúc Burp còn chạy.
- Flow rỗng hiện hướng dẫn capture request (chuột phải › Extensions › Corestra › Add to Corestra Flow, hoặc **Ctrl+Alt+F**).

## Chi tiết của step

Cột trái chỉ còn tab **Rules**. **Target**, **If/Then** và **Trigger** là view trên thanh icon ở mép phải Corestra; chúng mở thành drawer đè lên vùng request | response và đi theo step đang chọn. Badge: Target `1` khi có target rule áp cho step (của step hoặc rule flow khớp), If/Then = số rule đang bật, Trigger `1` khi auto trigger bật.

| Tab / view | Nội dung |
| --- | --- |
| **Rules** | **Inject** ở trên **Extract**, mỗi rule một câu kèm pill kết quả lần chạy gần nhất (giá trị, `no match`, `missing x`), rồi rule chung dưới **⚙ From flow settings**. Sửa rule mở một trang ngay trong tab. Xem [Extract và Inject](VI-Flowise-Extract-and-Inject). |
| **Target** | Target thực tế của step trong một dòng kèm pill; tick **Override the target for this step** để sửa target rule riêng của step ngay trong view. Xem [Target rule](VI-Flowise-Target-Rules). |
| **If/Then** | Rule điều kiện/hành động dạng câu, mỗi rule kèm `fired ×N` của lần chạy gần nhất. Xem [Điều kiện và lỗi](VI-Flowise-Conditions-and-Errors). |
| **Trigger** | Form hiện sẵn (không còn nút Edit): đầu view là **Auto trigger On/Off** kèm một dòng tóm tắt và pill cảnh báo, rồi When · What runs · As whom · Where · **Live response** (aggregation của trigger này). Hẹp hơn 760 px thì một cột, từ 760 px thì When nằm cạnh phần còn lại. Xem [Auto Trigger](VI-Auto-Trigger). |

Không còn tab Execution và Notes.

**Cửa sổ pop-out.** ⧉ trên dải tab đưa tab Rules cùng các view **If/Then**, **Trigger**, **Target** của step sang cửa sổ riêng (mỗi workspace một cửa sổ, tiêu đề `Corestra · flow › Step n: tên`), ví dụ để trên màn hình thứ hai. Cửa sổ đi theo step đang chọn; cột trái giữ danh sách step và thanh **Bring back · Focus**. **Bring back**, nút đóng cửa sổ hoặc Esc gắn các tab lại với đúng tab, divider và chế độ phóng to cũ. Vị trí cửa sổ được nhớ và tự đưa về màn hình đang nối nếu cần.

## Highlight view

**Editor | ◉ Highlight** cạnh combo Template / Saved (**Ctrl+Alt+I**, nhớ theo flow) thay hai editor Burp bằng bản xem chỉ đọc của cùng message:

- Chỗ extract rule đọc: tô nền màu của biến. Chỗ inject rule ghi: viền đứt. Cùng màu = cùng biến trong cả flow.
- Rule thêm header/field/param mới hiện phần thêm bằng chữ nghiêng đúng chỗ (dấu `+` ở gutter). Biến chưa có giá trị: đỏ; rule không tìm thấy chỗ được liệt kê ở banner.
- JSON được pretty-print, dòng dài tự xuống dòng; gutter đánh dấu dòng có highlight (tooltip = chi tiết rule); legend liệt kê mọi biến, bấm chip để chỉ hiện biến đó. **Ctrl+F** để tìm.
- Chọn dòng rule ở **Rules** thì viền chỗ của rule, hover thì tô nhẹ; bấm vào vùng highlight thì chọn rule tương ứng (rule chung mở Flow settings).
- Đi theo Template / Last sent / Saved / Last run. Body trên 512 KB chỉ hiện thông báo. Về **Editor** khi cần Pretty / Hex của Burp.

## Xem request gửi gần nhất và response lần chạy gần nhất

Mặc định editor hiện request **Template** và response **Saved** đã lưu. Muốn biết lần chạy thực tế đã làm gì với step đang chọn mà không rời editor:

1. Phía trên request editor, đổi **Template** sang **Last sent**: request mới nhất của step này còn giữ trong Flow Log, tức là bản sau khi inject và qua session handling.
2. Phía trên response editor, đổi **Saved** sang **Last run**: response của request đó.
3. Một nhãn cho biết thời điểm gửi, ví dụ `Sent 12:41:08 · 200 · 184 ms` (thêm `· failed: …` nếu step thất bại). `No run of this step yet` nghĩa là Flow Log chưa có entry nào của step; `Not retained (over the Flow Log size limit)` nghĩa là lượt trao đổi quá lớn nên không được giữ.

Các chế độ xem này chỉ đọc: không render, không gửi, không lưu gì, request và response đã lưu không bị đổi. Lựa chọn được giữ khi chuyển step hoặc flow, và nội dung tự cập nhật khi Flow Log có entry mới. Vì đọc từ Flow Log nên sau **Clear log** hoặc reload, các chế độ này sẽ trống.

## Xem traffic trong Flow Log

Bấm **Flow Log** trên dải **Editor / Flow Log**.

- Bảng liệt kê các lượt trao đổi: **Time**, **Flow**, **Request**, **Step**, **Status**, **Code**. Chọn một dòng để xem **Actual request sent** và **Response received**, cạnh nhau hoặc xếp chồng.
- **Filter:** tìm trong log. **All flows (incl. child flows)** gồm cả các flow được chạy bởi action Trigger flow: mỗi lần chạy flow con đều có entry riêng, nên khi flow con lỗi bạn mở được từng step của nó để xem.
- **Clear log** xoá log; không reset biến.
- Một lần **Render** hiện là `RENDERED` (chưa gửi).
- Log giữ tối đa 1.000 lượt và 32 MiB HTTP thô; mục cũ bị loại bỏ. Lượt quá lớn chỉ giữ metadata kèm đánh dấu "payload omitted". Log chỉ nằm trong RAM; các lần chạy bạn bấm còn được chép vào Burp Organizer và giữ lại sau khi tắt Burp (xem [Bằng chứng trong Organizer](VI-Organizer-Evidence)).

Request trong log là bản cuối cùng: sau inject, session handling và tính lại `Content-Length`. Request lưu trong step không bao giờ bị thay đổi.

## Aggregation và đăng ký session handling

**Enable this flow** và đăng ký session handling nằm ở trang **Flow** của **⚙ Flow settings**. Aggregation thuộc về từng trigger: mục **Live response** trong view **Trigger** của step.

| Điều khiển | Tác dụng |
| --- | --- |
| **Enable this flow** | Giống Enable/Disable trong menu tab. |
| **Register as session-handling prerequisite** | Flow chạy mỗi khi một session handling rule của Burp gọi action **Corestra: run prerequisite flows** (cấu hình trong Burp Settings > Sessions). Request live được trả lại nguyên vẹn; flow chỉ làm mới trạng thái qua chính các request của nó. |
| **Add the output of these steps to the live response** | Bật aggregation của trigger này; danh sách bên dưới có một ô tick cho mỗi step trong phạm vi chạy của trigger ("k of N steps included"; lần bật đầu tick tất cả). |
| Mode | **Raw responses** (nối các body), **Summaries** (step, status code rồi body), **Extracted variables** (mỗi biến do các step được chọn extract ra thành một dòng `name=value`; chip **Variables** giới hạn danh sách, không có = tất cả). |

Aggregation chỉ ảnh hưởng Auto Trigger: khi trigger này chạy, Burp nhận response live có ghép thêm prerequisite, step live và downstream đã chọn, theo thứ tự và theo mode đã chọn (chỉ chờ downstream khi có step downstream được chọn). Mỗi trigger trong flow có thể tổng hợp khác nhau. Aggregation cấp flow của project cũ được chuyển vào các trigger nó từng áp dụng khi mở project. Xem [Auto Trigger](VI-Auto-Trigger).

## Ví dụ xuyên suốt

Trang tài khoản của Alice trên `app.example.com` cần token đăng nhập.

1. Trong Proxy history chọn `POST /api/login` và `GET /api/accounts/1001` (đều thực hiện bằng Alice), chuột phải > **Corestra** > **Add to Corestra Flow** > **New Flowise flow…**, đặt tên `Accounts - Read`.
2. Tóm tắt correlate báo một extract rule (token trong response login) và một inject rule (header `Authorization` của step 2). Kiểm tra ở tab **Rules** (hoặc bật **◉ Highlight** để xem rule đọc/ghi ở đâu).
3. Đổi tên hai step thành `Login` và `Read account`.
4. **⋯ › Context**: chọn Auth Profile **Alice** nếu step login inject `credentials.username` / `credentials.password`; nếu không thì để trống.
5. **Run flow**. Cả hai dòng step hiện `200` và thời gian; pill của extract rule ở step login hiện token.
6. Mở **Flow Log** và xác nhận step 2 đã mang token mới.

## Giới hạn và lưu ý

- Step chỉ tạo được bằng cách capture request; editor trong Flowise là chỉ đọc.
- Response đã lưu là response capture cùng request. Chạy flow không thay nó; response thực tế nằm trong Flow Log và chế độ xem **Last run**.
- Thông báo lỗi gọi step bằng tên, không hiện ID nội bộ. Hai step trùng tên được phân biệt bằng vị trí, ví dụ `Login (#2)`. Các lần chạy thất bại cũng được liệt kê trong tab [Log](VI-Log).
- Step "thành công" khi nhận được bất kỳ HTTP response nào. HTTP 403 hay 500 vẫn tính là xong; dùng rule If/Then để xử lý theo status.
- Request do Flowise gửi đi qua Session Handler giống traffic Proxy: Session Profile đang bật có scope khớp request có thể inject session của nó. Xem [Session Handler](VI-Session-Handler).
- `Content-Length` được tính lại cho mọi request sinh ra sau khi inject; body được đóng khung rõ ràng mà trở thành rỗng sẽ gửi `Content-Length: 0`.

## Xem thêm

- [Extract và Inject](VI-Flowise-Extract-and-Inject)
- [Giá trị và Transform](VI-Flowise-Values-and-Transforms)
- [Condition và lỗi](VI-Flowise-Conditions-and-Errors)
- [Auto Trigger](VI-Auto-Trigger)
- [Manual Testing](VI-Manual-Testing)
- [Project Settings và Hotkeys](VI-Project-Settings-and-Hotkeys)
