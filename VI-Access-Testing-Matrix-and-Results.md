[English](Access-Testing-Matrix-and-Results) · **Tiếng Việt**

# Access Testing Matrix and Results

Matrix là nơi định nghĩa và chạy bài test: mỗi row nói "gửi target này bằng actor này với data này, và mong đợi kết quả này". Trang này trình bày cách sửa row, sinh nhiều row một lúc, Evaluation Profile, dry run và an toàn của plan, chạy plan và race test, đọc Results và finding draft.

## Trước khi bắt đầu

- Đọc [Access Testing Overview](VI-Access-Testing-Overview) và tạo ít nhất hai Auth Profile, một Data Profile và một Template hoặc Flow Target.
- Ví dụ dùng `app.example.com`, các user Alice và Bob (`CUSTOMER`) và Admin (`ADMIN`), template `Read account` (`GET /api/accounts/{{data.accountId}}`) và các Data Profile `Alice account` / `Bob account`.

## Tab Matrix

Toolbar: **Generate Matrix…**, **Run selected**, **Dry run**, **Start plan**, **Stop**, **Copy summary** và một nhãn tiến độ.

Các cột bảng: **Name**, **Target** (tên template, hoặc `Flow: <name>` với Flow Target), **Target Auth**, **Data Profile**, **Expected**, **Enabled**, **Status** (trạng thái lần chạy gần nhất).

Menu chuột phải: **Add row…**, **Edit…**, **Duplicate**, **Suggest setup from flow…**, **Run**, **Run race…**, **Delete**, **Clear all…**.

## Sửa một Matrix row

Chuột phải > **Add row…** hoặc double-click một row để mở **Add Matrix Row** / **Edit Matrix Row**.

Phần trên: **Name**, **Target type** (`REQUEST_TEMPLATE` hoặc `FLOW_TARGET`), **Enabled**.

Tab **Target**:

| Trường | Ý nghĩa |
| --- | --- |
| Template | Target của row `REQUEST_TEMPLATE` (bị khóa với row Flow Target) |
| Flow target | Target của row `FLOW_TARGET` (bị khóa với row Template) |
| Target auth | Actor gửi target request |
| Data profile | Object cung cấp giá trị cho `{{data.*}}` (có thể trống) |
| Expected | `ALLOW`, `DENY`, `MASKED`, `READ_ONLY`, `REVIEW`, `CUSTOM` |
| Evaluation | Evaluation Profile tùy chọn |
| Environment | Environment ID tùy chọn, truyền cho bước lấy auth. Nó không tạo biến `env.*`. |

Các tab **Setup**, **Post-checks** và **Teardown** được mô tả ở [Access Testing Advanced](VI-Access-Testing-Advanced). Row mới bắt đầu với Expected `REVIEW`; hãy đặt có chủ đích.

Các giá trị Expected:

| Expected | Dùng khi |
| --- | --- |
| `ALLOW` | Actor có quyền thực hiện hành động |
| `DENY` | Actor phải bị từ chối |
| `MASKED` | Actor được đọc response nhưng field nhạy cảm phải bị che (cần Evaluation Profile) |
| `READ_ONLY` | Actor được đọc nhưng không được làm thay đổi trạng thái; chứng minh bằng post-check |
| `REVIEW` | Chưa rõ policy; luôn cho verdict `REVIEW` trừ khi Evaluation Profile hoặc post-check quyết định |
| `CUSTOM` | Do Evaluation Profile và/hoặc post-check quyết định |

`MASKED`, `READ_ONLY`, `REVIEW` và `CUSTOM` chỉ dựa vào status code sẽ cho verdict `REVIEW`. Chúng chỉ thành `OK`/`SUSPICIOUS` qua Evaluation Profile hoặc khi assertion của post-check thất bại.

**Duplicate** copy mọi thứ, kể cả Expected. Sau khi nhân bản cho actor khác, kiểm tra lại **Target auth**, **Data profile** và **Expected**.

## Sinh row

**Matrix > Generate Matrix…** đề xuất row từ Templates, Data Profiles và Auth Profiles. Nó chỉ làm việc với Template; với flow dùng **Flow Targets > Create Matrix rows from flow…** ([Access Testing Flow Targets](VI-Access-Testing-Flow-Targets)).

Cách nhanh nhất cho một request: **Test this request as other actors…** từ bất kỳ request nào trong Burp (xem [Tổng quan Access Testing](VI-Access-Testing-Overview#test-this-request-as-other-actors)) tạo template, Data Profile và row owner-vs-others, chạy chúng rồi hiện kết quả theo từng actor.

1. Chọn **Strategy**.
2. Đặt mặc định **Expected result** cho từng tình huống: **Admin**, **Role escalation**, **Cross tenant**, **Cross branch**, **Maker self**, **Checker approval**, **Default review**.
3. Đặt **Keys and roles**: **Tenant key** (mặc định `tenantId`), **Branch key** (`branchId`), **Maker role** (`MAKER`), **Checker role** (`CHECKER`), **Admin role** (`ADMIN`).
4. Thu hẹp danh sách **Templates**, **Data Profiles** và **Auth Profiles** (mặc định chọn tất cả; Ctrl-click để bỏ chọn).
5. Đặt bộ lọc: **Same role only**, **Same tenant only**, **Same branch only**, **Cross-tenant pairs**, **Cross-branch pairs**.
6. **OK** mở **Preview Generated Rows** (cột Add, Name, Template, Target Auth, Data Profile, Expected, Strategy, Reason, Confidence, Enabled). Bỏ tick **Add** để loại row; sửa **Expected** ngay trong bảng.
7. **OK** lưu các row đã chọn ở trạng thái **disabled**. Bản tóm tắt cho biết số row, số bản trùng bị bỏ qua, số ứng viên bị bỏ qua và warnings.

| Strategy | Sinh ra gì | Cần gì |
| --- | --- | --- |
| `OWNER_VS_OTHERS` | Baseline owner ALLOW, peer DENY, anonymous DENY, admin theo Admin expected | Data Profile có owner đang enabled |
| `ANONYMOUS_ACCESS` | Actor anonymous với từng target | Auth Profile có tên/role chứa anonymous, anon, guest hoặc unauthenticated |
| `ROLE_ESCALATION` | Actor không phải admin với từng target | Ít nhất một profile không phải admin, không phải anonymous |
| `CROSS_ROLE` | Actor khác role với dữ liệu có owner | Nhãn role trên Auth Profile |
| `MAKER_CHECKER` | Maker tự duyệt, checker duyệt, admin override | Profile có role Maker/Checker; dữ liệu do maker sở hữu |
| `CROSS_TENANT` | Actor tenant khác với dữ liệu có owner | Tenant key trong Data Profile của owner |
| `CROSS_BRANCH` | Tương tự cho branch | Branch key trong Data Profile của owner |
| `OBJECT_OWNERSHIP_VARIANTS` | Các biến thể sở hữu trên dữ liệu đã chọn | Owner cùng metadata tenant/branch cho các bộ lọc đã chọn |

Cách generator đọc dữ liệu của bạn:

- Actor admin và anonymous được nhận diện theo từ nguyên vẹn trong tên, ID hoặc role của profile: `admin`, `administrator`, `superuser`, `root`... và `anonymous`, `anon`, `guest`, `unauthenticated`. `Non-admin clerk` hay `badminton` không bị coi là admin.
- Tenant và branch của actor lấy từ các Data Profile mà actor đó sở hữu. Auth Profile không có trường tenant.
- Bản trùng được phát hiện theo template, target actor, data profile, scenario instance và setup config.
- Template disabled bị bỏ qua kèm warning. Hãy **Enable** template capture hoặc import trước.

Shortcut cho một template: **Templates**, chuột phải > **Create owner-vs-others Matrix rows…**, chọn **Admin expected**. Row được lưu ở trạng thái disabled.

Row sinh ra chỉ là gợi ý. Generator không biết quy tắc nghiệp vụ: admin có thể được hoặc không được đọc mọi tài khoản, nên giữ `REVIEW` cho đến khi đã xác minh.

## Evaluation Profiles

Status code không đủ khi ứng dụng trả `200 {"success":false,"error":"FORBIDDEN"}`. Evaluation Profile dạy Corestra nhận diện allow và deny.

1. **Evaluation Profiles**, chuột phải > **Add evaluation profile**.
2. **Name** `Account permission`, tick **Enabled**.
3. **Allow Indicators**:

   ```text
   JSON_PATH_EQUALS|success|true|Application success
   ```

4. **Deny Indicators**:

   ```text
   JSON_PATH_EQUALS|error|FORBIDDEN|Application deny
   STATUS_CODE_IN||401,403,404|HTTP deny
   ```

5. **OK**. Sửa cả hai row và đặt **Evaluation** = `Account permission`. Chạy lại và đọc **Reason**.

Định dạng dòng: `TYPE|selector|expected value|name`, mỗi dòng một indicator.

| Type | Selector | Expected value |
| --- | --- | --- |
| `STATUS_CODE_IN` | trống | `200,201,204` hoặc khoảng `200-299` |
| `BODY_CONTAINS` / `BODY_NOT_CONTAINS` | trống | Chuỗi cần có / không được có |
| `HEADER_EXISTS` | Tên header | trống |
| `HEADER_VALUE_CONTAINS` | Tên header | Chuỗi nằm trong giá trị header |
| `JSON_PATH_EQUALS` | JSON path | Giá trị dạng text (`true`, `42`, `FORBIDDEN`) |
| `JSON_PATH_EXISTS` / `JSON_PATH_NOT_EXISTS` | JSON path | trống |
| `BODY_MATCHES_REGEX` | trống | Regex tìm trong body (không cần khớp toàn bộ) |
| `HEADER_VALUE_MATCHES_REGEX` | Tên header | Regex |
| `JSON_PATH_MATCHES_REGEX` | JSON path | Regex; chỉ cần một match của path khớp |

JSON path: dùng được `result.success`, `$.result.success`, `items[0].id`, `items[*].id` và `items.0.id`. Tên field áp lên mảng sẽ kiểm tra mọi phần tử. JSONPath đầy đủ cũng dùng được: filter (`$.items[?(@.owner=='bob')].id`), recursive descent (`$..id`), `['a.b']`. `null` được coi là không tồn tại.

Cách ra verdict khi có profile:

1. Trong mỗi danh sách, chỉ cần một indicator khớp (OR, không phải AND).
2. Deny được xét trước. Deny khớp: `OK` nếu Expected là `DENY`, ngược lại `SUSPICIOUS`.
3. Allow khớp: `OK` nếu Expected là `ALLOW`, ngược lại `SUSPICIOUS`.
4. Không gì khớp: quay về bảng status code ở [Access Testing Overview](VI-Access-Testing-Overview).

Vì vậy đừng dùng `STATUS_CODE_IN||200|...` làm allow indicator duy nhất nếu response từ chối cũng trả 200. Evaluation Profile bị disable sẽ bị bỏ qua (đánh giá chỉ theo status).

Body được đọc đúng như ứng dụng gửi: body `Content-Encoding: gzip`/`deflate` được giải nén, JSON nằm sau tiền tố XSSI (`)]}'`, `while(1);`, `for(;;);`) hoặc trong JSONP callback vẫn được tìm thấy. Khi profile có indicator JSON mà body vẫn không phải JSON (trang lỗi HTML, file nhị phân), giá trị JSON không bao giờ bị coi là "không tồn tại": nếu không có indicator dạng text nào quyết định, verdict là `REVIEW` ("Response body is not JSON").

Assertion lưu trên matrix row (`assertions` trong JSON của project) cũng được kiểm tra với response của target: assertion trượt làm row DENY/READ_ONLY/MASKED thành `SUSPICIOUS` và row khác thành `REVIEW`. Assertion `CUSTOM` không được kiểm tra tự động (có warning nói rõ).

Với row `MASKED`, **Sensitive Fields** và **Masking Rules** được trình bày ở [Access Testing Advanced](VI-Access-Testing-Advanced).

## Dry run và an toàn của plan

Tick **Dry run** trên toolbar Matrix trước **Run selected** hoặc **Start plan** để render mà không gửi.

Dry run:

- render request target, setup, post-check và teardown, báo biến chưa resolve và reference auth/data/template/scenario bị thiếu,
- gửi 0 HTTP request, nên không login, không refresh, không chạy setup và không sinh giá trị extract,
- kết thúc với Status `COMPLETED` và Verdict `REVIEW` khi mọi thứ render được, hoặc `INVALID` kèm `ERROR`/`NOT_RUN` khi render thất bại.

Khi bấm **Start plan**, dialog **Confirm Access Plan** (hoặc **Confirm Dry Run**) hiện:

```text
Mode: Live HTTP Run
Enabled rows: 6
Rows with setup: 1
Rows with post-checks: 1
State-changing or consumable rows: 1
Warning: state-changing or consumable target templates are included.
Warning: post-checks will send additional HTTP requests.
```

kèm bảng diagnostics (Row, Severity, Category, Message). Kể cả khi diagnostics có lỗi bạn vẫn xác nhận được, nên hãy đọc trước. Đánh dấu template `STATE_CHANGING` / `CONSUMABLE` (trường **Operation**, **State changing**, **Consumable** của template) để bản tóm tắt chính xác; các cờ này không bao giờ chặn hay thay đổi request.

## Chạy một row

1. Chọn một row.
2. **Run selected** (hoặc chuột phải > **Run**).
3. Dialog hiện `<Status> / <Verdict>` và lý do; kết quả được thêm vào **Results**.

Row disabled vẫn chạy được theo cách này. Mỗi lúc chỉ có một lần chạy; thao tác trên row bị bỏ qua khi đang chạy row hoặc plan.

## Chạy plan

1. Review và tick **Enabled** cho các row muốn đưa vào (sửa từng row).
2. Quyết định có dùng **Dry run** không (áp cho cả plan).
3. **Start plan**, đọc xác nhận, **OK**.
4. Các row chạy **lần lượt** theo thứ tự bảng. Nhãn hiện `Running n / total`.
5. **Stop** (hiện ở chỗ **Start plan** khi đang chạy) dừng trước khi row kế tiếp bắt đầu, hoặc trước lần login kế tiếp nếu đang kiểm tra tài khoản; request đang gửi không bị hủy.
6. Kết thúc, dialog **Plan Summary** hiện tổng số (OK, Suspicious, Review, Error, Invalid, Skipped, Failed, Stopped). **Copy summary** copy nội dung này.

Plan làm việc trên snapshot chụp lúc bắt đầu, nên chỉnh sửa trong lúc chạy không ảnh hưởng row đang chờ. Các tab cấu hình bị khóa đến khi plan kết thúc.

**Kiểm tra actor trước khi chạy.** Trước row đầu tiên của plan live (không áp dụng cho dry run), Corestra kiểm tra mỗi actor của các row đã chọn một lần: login khi cần, rồi gửi request **whoami** của provider nếu có ([Authentication](VI-Authentication#kiểm-tra-whoami)), nếu không thì chạy validate flow, kiểm tra lỗi thì login lại một lần. Actor Anonymous và manual không được kiểm tra. Actor vẫn lỗi sẽ có toast cảnh báo và một dòng Log trước khi row nào chạy; các row của actor đó được ghi `SKIPPED` / `NOT_RUN` kèm lý do (`actor "Bob" failed the pre-run check (login failed: …)`) thay vì gửi request với session đã chết. Các row này không kích hoạt stop-on-first-error.

**Burp hỏi mật khẩu khi plan đang chạy?** Khi gặp `401`, chính Burp có thể mở hộp **Authentication required** và request phải chờ bạn trả lời. Tick **Don't ask again for this server** rồi bấm **Cancel**: từ đó plan nhận `401` như mọi response khác.

**Giới hạn tốc độ (throttle).** **Project > Sending & evidence > Request throttle** giới hạn request theo host đích: **Max concurrent requests per host** (số request cùng lúc tối đa tới một host) và **Minimum delay between requests (ms)** (khoảng cách tối thiểu giữa hai lần bắt đầu gửi tới cùng host); `0` = không giới hạn, mặc định cả hai tắt, lưu theo project. Áp dụng cho row Access Testing (target, post-check, teardown; setup flow không tính), race và lần gửi của Manual Testing; Flowise, auth/login flow và traffic Burp live không bị giới hạn. Ở hộp xác nhận **Start plan**, tick **Throttle this run differently** để đặt giới hạn khác chỉ cho plan đó. Khi có request đang chờ, thanh chạy của Matrix hiện **throttled: N waiting**.

**Session chết không phải là bị từ chối.** Khi response cuối cùng của target (sau lần retry, hoặc khi policy là `NO_RETRY`) vẫn khớp failure rule của Auth Provider, verdict của row là `REVIEW` "Actor session invalid": session chết không bao giờ được tính là deny đúng. Actor manual nhận `401` trên row DENY cũng là `REVIEW` (actor Anonymous nhận `401` vẫn là `OK`). Ở row DENY hoặc READ_ONLY, một `403` chỉ khớp rule status code được coi là deny đúng như mong đợi; nếu rule body/header (ví dụ "token expired") cũng khớp thì row vẫn là `REVIEW`. Khi provider có retry policy nhưng không có flow nào login được, Corestra không gửi lại và `403` như vậy cũng là `REVIEW`: chưa có lần login mới nào cho thấy đó không phải là session đã hết.

### Đối chiếu baseline

Sau một plan live, Corestra đối chiếu các row DENY với các row ALLOW có cùng target và Data Profile trong lần chạy đó. Nếu mọi baseline ALLOW đều thất bại (sai path, ai cũng nhận 404, server lỗi), mỗi row DENY đang `OK` bị hạ thành `REVIEW` với lý do "Denied, but the ALLOW baseline for the same target and data also failed". Từ chối chỉ chứng minh access control khi chủ sở hữu hợp lệ truy cập được. Cơ chế này chỉ áp dụng cho plan, không cho **Run selected** hay dry run, nên hãy đưa row ALLOW của Alice vào cùng plan với row DENY của Bob.

## Race / chạy song song

Dùng race run để kiểm tra giả thuyết race condition (double spend, double submit) trong môi trường được phép.

1. Chạy row bình thường trước và xác nhận nó hoạt động.
2. Chuột phải row > **Run race…** (chỉ row Template).
3. Trong **Configure Race Run** đặt **Concurrency** (1–10, mặc định 2) và **Iterations** (1–10, mặc định 1). **Total requests** = Concurrency x Iterations.
4. **Scenario mode**:

   | Mode | Hành vi |
   | --- | --- |
   | `REUSE_SINGLE_SCENARIO` (mặc định) | Một scenario setup cho mọi worker và iteration: cùng object, tranh chấp thật |
   | `FRESH_SCENARIO_PER_WORKER` | Mỗi worker chuẩn bị scenario riêng và dùng lại qua các iteration của nó |
   | `FRESH_SCENARIO_PER_ITERATION` | Scenario mới cho từng cặp worker/iteration |

5. **Auth mode**: `ENSURE_AUTH_BEFORE_GATE` (mặc định; bảo đảm auth hợp lệ trước khi thả worker) hoặc `SHARED_AUTH_PROFILE_STATE` (dùng nguyên state đang cache).
6. Tùy chọn: **Synchronize start** (bật), **Dry-run / render only**, **Run post-checks after batch** (bật), **Run teardown after batch** (bật).
   - **Send**: **Single packet** (mặc định) gửi mỗi iteration thành một batch song song qua Burp (`http().sendRequests`): single-packet attack trên HTTP/2, mọi request kết thúc trong cùng một gói TCP nên độ trễ mạng không làm chúng lệch nhau. Với HTTP/1 Burp vẫn gửi batch song song. Chỉ dùng khi mọi request cùng scheme/host/port, **Synchronize start** bật và send mode của project không phải *Proxy pipeline*; nếu không, iteration đó chạy bằng thread và warning của race ghi lý do. **Threads**: mỗi worker một thread, được thả cùng lúc bằng start gate.
   - **At most N successful (2xx) request(s)** (template đánh dấu consumable thì mặc định tick, N = 1): có nhiều `2xx` hơn N thì race là **Suspicious** ("possible race condition"), bất kể verdict riêng của từng response, nên mười lần dùng một coupon một lần trên row ALLOW không còn hiện OK. Trong giới hạn thì race là OK (Error nếu có worker không nhận được response). Không đặt giới hạn thì race lấy verdict tệ nhất của các worker.
7. **OK**. Lần chạy live hỏi lại trong **Confirm Race Run**, liệt kê số request và các warning (template state-changing, post-check, chưa có teardown, scenario dùng chung).
8. Panel **Race Result** hiện status, số 2xx/4xx/5xx và bảng (Worker, Iteration, Status Code, Verdict, Duration ms, Reason). Race được lưu thành **một result** trong **Results**: verdict tổng, lý do kèm số 2xx, và mỗi worker một phần evidence (`Worker 3 · iteration 1`, request và response) trong mục **Race workers**, sau đó là evidence post-check và teardown chạy sau batch.

Worker có 10 giây để chuẩn bị và 60 giây để hoàn tất sau khi gate mở; worker trễ bị hủy và được báo. Với **Threads**, đồng bộ start phía client không bảo đảm server nhận các request cùng một thời điểm; **Single packet** khắc phục điều đó trên HTTP/2. Teardown chạy cho **mọi scenario** race đã setup: với các mode fresh, scenario của từng worker đều được dọn (post-check chỉ chạy một lần, với scenario đầu tiên), và các scenario đã tạo vẫn được dọn khi setup sau đó hay một iteration bị lỗi. Login, setup, post-check và teardown làm tăng traffic ngoài các target request. Các scenario mode fresh có thể khiến mỗi worker tranh chấp trên một object khác nhau.

## Results

**Results** liệt kê mọi lần chạy: **Test case**, **Actor**, **Expected**, **Verdict**, **Reason**, **Vs owner**, **Finished**, **Status**. Chọn một kết quả sẽ hiện:

- **Request** và **Response** của target (với Flow Target là step được đánh giá),
- **Post-checks**: verdict của từng post-check, `PASS`/`FAIL` theo từng assertion, request/response của nó, rồi mục **Teardown** với `OK`/`FAILED` theo từng flow và `PASS`/`FAIL` theo từng step.

Đọc theo thứ tự:

1. **Status**: `COMPLETED` (đã chạy), `FAILED` (setup, auth hoặc gửi request thất bại), `INVALID` (cấu hình sai hoặc render lỗi), `SKIPPED`.
2. **Verdict**: `OK`, `SUSPICIOUS` (nhiều khả năng là finding), `REVIEW` (cần người quyết định), `ERROR` (5xx hoặc lỗi khi chạy), `NOT_RUN`.
3. **Request**: endpoint, ID object, có auth của actor, không còn `{{...}}`.
4. **Response**: body thật, không chỉ status code.

| Verdict | Với row DENY nghĩa là |
| --- | --- |
| OK | Actor bị từ chối, đúng mong đợi |
| SUSPICIOUS | Actor nhận response thành công, hoặc post-check phát hiện side effect |
| REVIEW | Redirect, status bất thường, baseline thất bại, hoặc post-check không có assertion |
| ERROR | 5xx, hoặc lỗi khi chạy |

Results hiện request và response nguyên bản; finding draft và evidence xuất ra file thì redact token, password và cookie. Kết quả có row đã bị xóa hiện `(deleted row)`.

### Lịch sử các lần chạy

Bảng chỉ liệt kê lần chạy mới nhất của mỗi matrix row. Chạy lại một row không xoá các lần trước: ô **Run** (cạnh bộ lọc) liệt kê các lần chạy được giữ của row đang chọn, mới nhất trước (`#3 · giờ · verdict (latest)`), và hiện evidence của lần được chọn; finding draft đi theo lần đang hiện. Giữ **5 lần gần nhất mỗi row**, cộng lần mà finding draft đã lưu được viết cho, nên chạy lại không bao giờ làm mất draft đã sửa. Xoá matrix row thì xoá hết các lần chạy, evidence và draft của nó.

Kết quả được ghi vào project Burp khoảng một giây sau thay đổi cuối (plan hay race lưu nhiều lần chỉ ghi một lần mỗi đợt) và khi unload extension. Trong file project, mỗi text của result/evidence giữ tối đa 256 KB rồi bị cắt kèm dấu `[Corestra: truncated when saved to the project; …]`; trên màn hình vẫn đầy đủ cho tới khi mở lại project. Template và cấu hình khác không bao giờ bị cắt.

### Vs owner: so với response của owner

*Owner* của một row là row ALLOW cùng template (hoặc flow target) và Data Profile. Cột **Vs owner** so response của result với response mới nhất của owner: `same as owner` hoặc `differs in N fields` (JSON leaf thêm/bớt/đổi, header, status; body không phải JSON tính là một field).

- Row DENY nhận `2xx` được so tự động; row khác thì chọn **Vs owner** dưới hai editor rồi bấm **Compare with owner**.
- Bảng liệt kê từng khác biệt (status, hash body, JSON path, header) kèm giá trị của owner và của result này; field bị ignore vẫn hiện (gạch ngang) nhưng không được đếm.
- **Ignore rules…** sửa rule của project (cùng định dạng và built-in với Compare của Manual Testing, lưu riêng).
- **Learn noisy fields** gửi lại request của owner thêm 3 lần (setup, post-check, teardown của row cũng chạy; các lần này không lưu thành result) và thêm vào ignore rules mọi field/header thay đổi giữa các request giống hệt nhau đó.

Kết quả so sánh chỉ là dữ kiện để bạn đọc: không bao giờ đổi verdict.

### Đưa kết quả về Burp

Chuột phải một result; thao tác áp dụng cho lần chạy đang hiện ở **Run**:

- **Send to Repeater as…**: chọn actor (actor của row đứng đầu); request của row được render bằng auth state hiện tại của actor đó, injection + ký AWS SigV4 của provider và Data Profile của row, rồi mở thành tab Repeater `Corestra · <row> · <actor>`. Không gửi gì và không chạy login: nếu session của actor đã hết hạn thì login trước. Chỉ cho row dùng request template.
- **Add to Organizer**: copy evidence của lần chạy (và từng worker race / step flow) vào Inbox của Burp Organizer với Notes `[Corestra Access #<key>] <row> · <actor> · run <id>`; mọi lần chạy của một row có cùng key. Luôn gửi, bất kể công tắc Organizer evidence của project, vì bạn đã chủ động chọn. Xem [Bằng chứng trong Organizer](VI-Organizer-Evidence).
- **Create Burp issue…** (chỉ result Suspicious/Review, Burp Professional): nhập tên, chọn severity và confidence, rồi thêm một issue vào site map gồm row, actor, expected, verdict, reason, warning, post-check và request/response của evidence. Corestra không bao giờ tự tạo issue.

### Retest sau khi ứng dụng được sửa

1. **Retest ▾** (cạnh Finding draft) → **Save results as baseline…** lưu với một cái tên kết quả mới nhất của mọi row đã chạy: verdict, status response và tóm tắt Vs owner. Baseline lưu trong project Burp, không bao giờ bị sửa hay xoá.
2. Sau khi sửa lỗi, **Retest ▾ → Retest "tên"** chạy lại lần lượt các row của baseline (row đã xoá thì bỏ qua; không chạy khi plan đang chạy).
3. Một drawer chỉ liệt kê các row thay đổi: **Fixed** (verdict tốt hơn: Suspicious → Review → OK), **Regressed** (xấu hơn), **Changed** (verdict như cũ nhưng đổi nhóm status như 2xx → 4xx, đổi tóm tắt Vs owner, hoặc Error/Not run). Mỗi row DENY được đối chiếu với baseline ALLOW giống như khi chạy plan.

Trong finding draft, **Retest this finding** chạy lại row owner rồi tới row của draft, nối thêm mục `## Retest <thời điểm>` (kết quả, verdict, status, Vs owner trước → sau) vào draft rồi lưu.

## Finding draft

1. Double-click một kết quả (hoặc chuột phải > **Finding draft…**).
2. Dialog **Finding Draft** hiện Markdown: tiêu đề, severity, Summary (template và endpoint bị ảnh hưởng, target auth profile, data profile / owner, expected, verdict thực tế, lý do), Reproduction Steps, Evidence (tóm tắt post-check, request và response đã redact), chỗ trống cho Impact và Remediation, Notes.
3. Sửa nội dung, rồi **Save Draft** (lưu kèm kết quả; mở lại sẽ thấy bản đã sửa), **Copy Markdown** hoặc **Save Markdown to File**.

Severity gợi ý: `SUSPICIOUS` = HIGH, `REVIEW`/`ERROR` = MEDIUM, `NOT_RUN` = LOW, `OK` = INFO. Luôn review và viết lại phần impact trước khi gửi draft cho bất kỳ ai.

Để giữ toàn bộ cấu hình và kết quả, dùng **Project > Export Project** (xem [Project Settings and Hotkeys](VI-Project-Settings-and-Hotkeys)). Scenario runtime không được export.

## Giới hạn và lưu ý

- Matrix chạy với đầu vào `env.*`, `scenario.*` và `legacy.*` rỗng; giá trị nhập trong các tab preview của Templates không được dùng.
- Expected là policy của bạn, Verdict là kết quả so sánh. `OK` trên row DENY nghĩa là "bị từ chối đúng", không phải "được truy cập".
- Đừng thêm 403 vào failure rule của Auth Provider nếu ứng dụng dùng 403 cho từ chối phân quyền: mọi kết quả DENY đúng sẽ kích hoạt refresh/login và gửi lại (row Template). Xem [Authentication](VI-Authentication).
- Row được sinh tự động và row "tạo từ flow" đều disabled; enable sau khi review.
- `Run selected` bỏ qua **Enabled**; chỉ **Start plan** tôn trọng nó.

## Xem thêm

- [Access Testing Overview](VI-Access-Testing-Overview)
- [Access Testing Flow Targets](VI-Access-Testing-Flow-Targets)
- [Access Testing Advanced](VI-Access-Testing-Advanced)
- [Authentication](VI-Authentication)
- [Troubleshooting](VI-Troubleshooting)
