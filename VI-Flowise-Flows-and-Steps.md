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
| Danh sách step (bên trái) | Dòng **⚙ Flow settings** ghim ở đầu (xem [Flow settings](#flow-settings-rule-dùng-chung-và-biến-mặc-định)), sau đó là các request của flow theo thứ tự chạy, có checkbox bật/tắt, badge và trạng thái. |
| Nút chuyển **Editor / Flow Log** | **Editor** hiện request và response của step đang chọn: mặc định là **Template** / **Saved** đã lưu, hoặc **Last sent** / **Last run** lấy từ Flow Log (xem [Last sent và Last run](#xem-request-gửi-gần-nhất-và-response-lần-chạy-gần-nhất)); **Flow Log** hiện mọi request/response thực tế đã gửi/nhận. **Send via** nằm bên phải dải này. |
| Các sub-tab chi tiết (phía dưới) | **Rules**, **Conditions & Actions**, **Execution**, **Auto Trigger Flow**, **Aggregation**, **Notes**, áp dụng cho step (hoặc flow) đang chọn. |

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

- Request (method, path và query, header, body, host, port, scheme). Header `Host` được dựng lại từ host và port đã lưu.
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

Badge trên dòng step:

| Badge | Ý nghĩa |
| --- | --- |
| Method + host/path | Request đã lưu. |
| HTTP status (bên phải tên) | Status của response đã lưu (lúc capture). |
| **E** n / **I** n / **C** n | Số extract rule, inject rule và condition/action rule. |
| **Std** / **Proxy** | Request này ghi đè send mode của Project. |
| **Trigger** | Step đang bật Auto Trigger. |
| **Agg** | Response của step được đưa vào aggregation của flow. |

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

Dòng **⚙ Flow settings** ghim phía trên step 1 chứa thiết lập cho cả flow. Badge của nó là số rule dùng chung đang bật cộng với số biến mặc định. Chọn dòng này thì khu vực editor của step được thay bằng ba tab. Dòng này không kéo thả hay xoá được. Flow trong Manual Testing cũng có dòng này.

Tab **Header & rules**:

- **Inject rule dùng chung** chạy trên mọi step, *trước* inject rule riêng của step. Nếu step có rule riêng đang bật cùng target và selector (tên header không phân biệt hoa thường) thì rule của step được dùng, rule chung bị bỏ qua ở step đó. Ví dụ: `User-Agent: MyApp/5.2` cho cả flow, hoặc `Authorization: Bearer {{auth.accessToken}}` cho mọi step trừ step login.
- **Extract rule dùng chung** chạy trên response của mọi step, *sau* extractor riêng của step. Extractor của step ghi cùng tên biến thì được ưu tiên. Ví dụ: lấy CSRF token mới nhất từ cookie `XSRF-TOKEN` sau mỗi request.
- Chuột phải bảng để có **Add** / **Edit** (hoặc double-click, Enter), **Exclude steps…** (danh sách step có checkbox; bỏ chọn step nào thì step đó bỏ qua rule, hiện trong cột **Skips steps**), **Copy rule(s) to clipboard** / **Paste rules** (dùng chung clipboard rule với bảng rule của step, xem [Copy rule](VI-Flowise-Extract-and-Inject#copy-rule-sang-step-khác-hoặc-qua-clipboard)), **Duplicate**, **Remove** và **Clear all**. Checkbox **On** bật/tắt từng rule.
- Sub-tab **Rules** của mỗi step có một dòng chỉ đọc "From Flow settings: …" liệt kê các rule chung đang áp cho step đó.
- [`REQUEST_REMOVE_HEADER`](VI-Flowise-Extract-and-Inject#các-target-inject) rất hợp để dùng ở đây, ví dụ bỏ `If-None-Match` hoặc `Accept-Encoding` khỏi mọi request.

Tab **Default variables**: bảng `key = value`, sửa trực tiếp trong ô. Đây là giá trị khởi đầu của mỗi lần chạy, dùng được trong rule (`{{device}}`) và trong template Manual Testing. Thứ tự ưu tiên, thấp nhất trước:

`biến mặc định < Run Context hoặc biến của lane Manual Testing (khác rỗng) < giá trị extract trong lần chạy`

Key trống bị bỏ qua; key trùng thì lấy giá trị đầu tiên.

Tab **Target**: danh sách target rule có thứ tự, đổi nơi kết nối, header Host và TLS SNI của các step khớp (ví dụ flow capture ở dev chạy trên prod). Sub-tab **Target** của step ghi đè chúng. Xem [Target rule](VI-Flowise-Target-Rules). Manual Testing không áp target rule.

Flow settings áp dụng trên mọi đường chạy flow: **Run Flow** / **Run Step**, Manual Testing, flow con được trigger, flow login và keep-alive của Auth Provider, Auto Trigger (prerequisite, request live, step downstream), Access Flow Target, scenario setup và teardown. Các bước kiểm tra biến thiếu (Run Context, input của Auto Trigger, Auth Provider) cũng tính đến rule chung và coi biến mặc định là đã có. Thiết lập được lưu cùng flow và đi theo bản sao của flow; project cũ vẫn mở bình thường. Export đã làm sạch che giá trị literal của inject rule chung và giá trị biến mặc định giống như giá trị của step; placeholder như `{{credentials.password}}` được giữ nguyên.

## Sửa request đã lưu

Request editor và response editor trong Flowise là chỉ đọc. Muốn đổi request:

- Capture lại request đã sửa (ví dụ sửa trong Repeater, gửi, thêm vào flow rồi xoá step cũ), hoặc
- Dùng **Copy to Manual Testing** để có request template chỉnh sửa được với placeholder `{{variable}}`. Xem [Manual Testing](VI-Manual-Testing).

Giá trị thay đổi theo từng lần chạy (token, ID, OTP) không nên sửa tay: hãy dùng inject rule.

## Chọn cách gửi một request

1. Chọn step.
2. Dùng **Send via** ở bên phải dải **Editor / Flow Log**, hoặc chuột phải step > **Send via**:
   - **Use Project settings** (mặc định): theo send mode của Project.
   - **Standard**: gửi qua HTTP API của Burp, kể cả khi Project mặc định là Proxy Pipeline.
   - **Proxy Pipeline**: gửi qua proxy listener cấu hình trong **Project**, kể cả khi mặc định là Standard.
3. Lựa chọn được lưu ngay cho request đó, giữ nguyên sau reload và export/import project.

Không có thiết lập cho cả flow; một flow có thể trộn nhiều chế độ. Override áp dụng cho mọi lần Corestra tự gửi step đó: Run Flow, Run Step, login/keep-alive của Auth Provider, setup của Access, flow target, teardown, retry, prerequisite và downstream của Auto Trigger. Request live mà Auto Trigger match luôn do chính Burp gửi. Send mode được giải thích ở [Project Settings và Hotkeys](VI-Project-Settings-and-Hotkeys).

## Chạy flow hoặc một step

Mở sub-tab **Execution**.

1. Tuỳ chọn: bấm **Run Context…** (dialog **Configure Flowise Run Context**):
   - **Auth Profile:** cung cấp `credentials.*`, `auth.*`, `auth.header.*`, `auth.cookie.*` của actor đó.
   - **Data Profile:** cung cấp `data.*`. Nếu Data Profile có owner, Auth Profile khác owner bị từ chối.
   - **Custom variables (key=value)**: mỗi dòng một cặp; dòng bắt đầu bằng `#` bị bỏ qua; value được chứa thêm dấu `=`. Custom variable ghi đè giá trị từ profile.
   Dòng chữ dưới các nút cho biết context hiện tại, ví dụ `Context: Alice (user) · 1 custom`. Run Context chỉ là trạng thái UI cục bộ, không lưu vào flow.
2. Bấm **► Run Flow** để chạy mọi step đang bật từ đầu đến cuối, hoặc chọn một step rồi bấm **Run Step** để chỉ gửi step đó.
3. Trước khi gửi, Corestra kiểm tra mọi key `credentials.*`, `auth.*`, `data.*` mà inject rule đang bật dùng đều có sẵn (từ context hoặc từ extractor đang bật ở step trước). Nếu thiếu, dialog **Incomplete Run Context** nêu tên các key thiếu.

Kết quả:

- Dòng tóm tắt hiện `Last run: SUCCESS — flow` hoặc `Last run: FAILED — lý do`.
- Bảng liệt kê từng step đã chạy (mỗi lần thử một dòng, nên retry xuất hiện nhiều lần): **Step**, **Status** (`OK` / `FAIL`), **Code**, **Duration (ms)**, **Variables** (số giá trị extract được). Double-click một dòng để chọn step đó.
- Khi đang chạy, dòng tóm tắt hiện `Running flow…` hoặc `Running step…` và các nút chạy bị khoá.

**Run Step** không chạy các step trước, nên biến mà các step đó lẽ ra extract phải được cung cấp trong **Run Context…**. Dùng **Run Flow** khi các step phụ thuộc nhau. **Run Step** cũng chạy được step đang tắt, tiện để thử trước khi bật.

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
- Log giữ tối đa 1.000 lượt và 32 MiB HTTP thô; mục cũ bị loại bỏ. Lượt quá lớn chỉ giữ metadata kèm đánh dấu "payload omitted". Log chỉ nằm trong RAM; các lần chạy bạn bấm còn được chép vào Burp Organizer và giữ lại sau khi tắt Burp (xem [Bằng chứng trong Organizer](VI-Organizer-Evidence)).

Request trong log là bản cuối cùng: sau inject, session handling và tính lại `Content-Length`. Request lưu trong step không bao giờ bị thay đổi.

## Aggregation và đăng ký session handling

Sub-tab **Aggregation** có thiết lập cấp flow và cấp step:

| Điều khiển | Tác dụng |
| --- | --- |
| **Enable this flow** | Giống Enable/Disable trong menu tab. |
| **Register as session-handling prerequisite** | Flow chạy mỗi khi một session handling rule của Burp gọi action **Corestra: run prerequisite flows** (cấu hình trong Burp Settings > Sessions). Request live được trả lại nguyên vẹn; flow chỉ làm mới trạng thái qua chính các request của nó. |
| **Include this step's response in aggregation result** | Theo từng step. |
| **Mode:** | `APPEND_RAW_RESPONSES` (nối các body), `APPEND_NORMALIZED_SUMMARIES` (`[Step: id] Status: code` rồi body), `APPEND_SELECTED_EXTRACTS` (mỗi biến do các step được chọn extract ra thành một dòng `name=value`; **Variables (comma-separated):** giới hạn danh sách, để trống = tất cả). |
| **Final step:** | **Triggered step (relative)**, **— none —** hoặc một step cụ thể. Aggregation bật khi mục này khác "none". |

Aggregation chỉ ảnh hưởng Auto Trigger: khi step live được trigger chính là final step, Burp nhận response có body ghép từ prerequisite, step live và downstream đã chọn, theo thứ tự và theo mode đã chọn. Xem [Auto Trigger](VI-Auto-Trigger).

## Ví dụ xuyên suốt

Trang tài khoản của Alice trên `app.example.com` cần token đăng nhập.

1. Trong Proxy history chọn `POST /api/login` và `GET /api/accounts/1001` (đều thực hiện bằng Alice), chuột phải > **Corestra** > **Add to Corestra Flow** > **New Flowise flow…**, đặt tên `Accounts - Read`.
2. Tóm tắt correlate báo một extract rule (token trong response login) và một inject rule (header `Authorization` của step 2). Kiểm tra ở sub-tab **Rules**.
3. Đổi tên hai step thành `Login` và `Read account`.
4. **Execution > Run Context…**: chọn Auth Profile **Alice** nếu step login inject `credentials.username` / `credentials.password`; nếu không thì để trống.
5. **► Run Flow**. Cả hai dòng hiện `OK` và `200`; dòng login có `1` ở cột **Variables**.
6. Mở **Flow Log** và xác nhận step 2 đã mang token mới.

## Giới hạn và lưu ý

- Step chỉ tạo được bằng cách capture request; editor trong Flowise là chỉ đọc.
- Response đã lưu là response capture cùng request. Chạy flow không thay nó; response thực tế nằm trong bảng Execution, Flow Log và chế độ xem **Last run**.
- Thông báo lỗi gọi step bằng tên, không hiện ID nội bộ. Hai step trùng tên được phân biệt bằng vị trí, ví dụ `Login (#2)`. Các lần chạy thất bại cũng được liệt kê trong tab [Log](VI-Log).
- Step "thành công" khi nhận được bất kỳ HTTP response nào. HTTP 403 hay 500 vẫn là `OK`; dùng condition/action rule để xử lý theo status.
- Request do Flowise gửi đi qua Session Handler giống traffic Proxy: Session Profile đang bật có scope khớp request có thể inject session của nó. Xem [Session Handler](VI-Session-Handler).
- `Content-Length` được tính lại cho mọi request sinh ra sau khi inject; body được đóng khung rõ ràng mà trở thành rỗng sẽ gửi `Content-Length: 0`.

## Xem thêm

- [Extract và Inject](VI-Flowise-Extract-and-Inject)
- [Giá trị và Transform](VI-Flowise-Values-and-Transforms)
- [Condition và lỗi](VI-Flowise-Conditions-and-Errors)
- [Auto Trigger](VI-Auto-Trigger)
- [Manual Testing](VI-Manual-Testing)
- [Project Settings và Hotkeys](VI-Project-Settings-and-Hotkeys)
