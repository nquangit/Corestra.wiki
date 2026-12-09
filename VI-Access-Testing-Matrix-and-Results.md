[English](Access-Testing-Matrix-and-Results) · **Tiếng Việt**

# Access Testing Matrix and Results

Matrix là nơi định nghĩa và chạy bài test: mỗi row nói "gửi target này bằng actor này với data này, và mong đợi kết quả này". Trang này trình bày cách sửa row, sinh nhiều row một lúc, Evaluation Profile, dry run và an toàn của plan, chạy plan và race test, đọc Results và finding draft.

## Trước khi bắt đầu

- Đọc [Access Testing Overview](VI-Access-Testing-Overview) và tạo ít nhất hai Auth Profile, một Data Profile và một Template hoặc Flow Target.
- Ví dụ dùng `app.example.com`, các user Alice và Bob (`CUSTOMER`) và Admin (`ADMIN`), template `Read account` (`GET /api/accounts/{{data.accountId}}`) và các Data Profile `Alice account` / `Bob account`.

## Tab Matrix

Toolbar: **Generate Matrix…**, **Run Selected**, **Dry run**, **Start Plan**, **Stop**, **Copy Summary** và một nhãn tiến độ.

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

**Matrix > Generate Matrix…** đề xuất row từ Templates, Data Profiles và Auth Profiles. Nó chỉ làm việc với Template; với flow dùng **Flow Targets > Create Matrix Rows from Flow…** ([Access Testing Flow Targets](VI-Access-Testing-Flow-Targets)).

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

JSON path: dùng được `result.success`, `$.result.success`, `items[0].id`, `items[*].id` và `items.0.id`. Tên field áp lên mảng sẽ kiểm tra mọi phần tử. JSONPath đầy đủ cũng dùng được: filter (`$.items[?(@.owner=='bob')].id`), recursive descent (`$..id`), `['a.b']`. `null` được coi là không tồn tại.

Cách ra verdict khi có profile:

1. Trong mỗi danh sách, chỉ cần một indicator khớp (OR, không phải AND).
2. Deny được xét trước. Deny khớp: `OK` nếu Expected là `DENY`, ngược lại `SUSPICIOUS`.
3. Allow khớp: `OK` nếu Expected là `ALLOW`, ngược lại `SUSPICIOUS`.
4. Không gì khớp: quay về bảng status code ở [Access Testing Overview](VI-Access-Testing-Overview).

Vì vậy đừng dùng `STATUS_CODE_IN||200|...` làm allow indicator duy nhất nếu response từ chối cũng trả 200. Evaluation Profile bị disable sẽ bị bỏ qua (đánh giá chỉ theo status).

Với row `MASKED`, **Sensitive Fields** và **Masking Rules** được trình bày ở [Access Testing Advanced](VI-Access-Testing-Advanced).

## Dry run và an toàn của plan

Tick **Dry run** trên toolbar Matrix trước **Run Selected** hoặc **Start Plan** để render mà không gửi.

Dry run:

- render request target, setup, post-check và teardown, báo biến chưa resolve và reference auth/data/template/scenario bị thiếu,
- gửi 0 HTTP request, nên không login, không refresh, không chạy setup và không sinh giá trị extract,
- kết thúc với Status `COMPLETED` và Verdict `REVIEW` khi mọi thứ render được, hoặc `INVALID` kèm `ERROR`/`NOT_RUN` khi render thất bại.

Khi bấm **Start Plan**, dialog **Confirm Access Plan** (hoặc **Confirm Dry Run**) hiện:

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
2. **Run Selected** (hoặc chuột phải > **Run**).
3. Dialog hiện `<Status> / <Verdict>` và lý do; kết quả được thêm vào **Results**.

Row disabled vẫn chạy được theo cách này. Mỗi lúc chỉ có một lần chạy; thao tác trên row bị bỏ qua khi đang chạy row hoặc plan.

## Chạy plan

1. Review và tick **Enabled** cho các row muốn đưa vào (sửa từng row).
2. Quyết định có dùng **Dry run** không (áp cho cả plan).
3. **Start Plan**, đọc xác nhận, **OK**.
4. Các row chạy **lần lượt** theo thứ tự bảng. Nhãn hiện `Running n / total`.
5. **Stop** dừng trước khi row kế tiếp bắt đầu; request đang gửi không bị hủy.
6. Kết thúc, dialog **Plan Summary** hiện tổng số (OK, Suspicious, Review, Error, Invalid, Skipped, Failed, Stopped). **Copy Summary** copy nội dung này.

Plan làm việc trên snapshot chụp lúc bắt đầu, nên chỉnh sửa trong lúc chạy không ảnh hưởng row đang chờ. Các tab cấu hình bị khóa đến khi plan kết thúc.

### Đối chiếu baseline

Sau một plan live, Corestra đối chiếu các row DENY với các row ALLOW có cùng target và Data Profile trong lần chạy đó. Nếu mọi baseline ALLOW đều thất bại (sai path, ai cũng nhận 404, server lỗi), mỗi row DENY đang `OK` bị hạ thành `REVIEW` với lý do "Denied, but the ALLOW baseline for the same target and data also failed". Từ chối chỉ chứng minh access control khi chủ sở hữu hợp lệ truy cập được. Cơ chế này chỉ áp dụng cho plan, không cho **Run Selected** hay dry run, nên hãy đưa row ALLOW của Alice vào cùng plan với row DENY của Bob.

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
7. **OK**. Lần chạy live hỏi lại trong **Confirm Race Run**, liệt kê số request và các warning (template state-changing, post-check, chưa có teardown, scenario dùng chung).
8. Dialog **Race Result** hiện status, số 2xx/4xx/5xx và bảng (Worker, Iteration, Status Code, Verdict, Duration ms, Reason). Kết quả cũng xuất hiện trong **Results**.

Worker có 10 giây để chuẩn bị và 60 giây để hoàn tất sau khi gate mở; worker trễ bị hủy và được báo. Đồng bộ start phía client không bảo đảm server nhận các request cùng một thời điểm. Login, setup, post-check và teardown làm tăng traffic ngoài các target request. Các scenario mode fresh có thể khiến mỗi worker tranh chấp trên một object khác nhau.

## Results

**Results** liệt kê mọi lần chạy: **Test Case**, **Status**, **Verdict**, **Reason**, **Finished**. Chọn một kết quả sẽ hiện:

- **Redacted Request** và **Redacted Response** của target (với Flow Target là step được đánh giá),
- **Post-checks**: verdict của từng post-check, `PASS`/`FAIL` theo từng assertion, request/response của nó, rồi mục **Teardown** với `OK`/`FAILED` theo từng flow và `PASS`/`FAIL` theo từng step.

Đọc theo thứ tự:

1. **Status**: `COMPLETED` (đã chạy), `FAILED` (setup, auth hoặc gửi request thất bại), `INVALID` (cấu hình sai hoặc render lỗi), `SKIPPED`.
2. **Verdict**: `OK`, `SUSPICIOUS` (nhiều khả năng là finding), `REVIEW` (cần người quyết định), `ERROR` (5xx hoặc lỗi khi chạy), `NOT_RUN`.
3. **Redacted Request**: endpoint, ID object, có auth của actor, không còn `{{...}}`.
4. **Redacted Response**: body thật, không chỉ status code.

| Verdict | Với row DENY nghĩa là |
| --- | --- |
| OK | Actor bị từ chối, đúng mong đợi |
| SUSPICIOUS | Actor nhận response thành công, hoặc post-check phát hiện side effect |
| REVIEW | Redirect, status bất thường, baseline thất bại, hoặc post-check không có assertion |
| ERROR | 5xx, hoặc lỗi khi chạy |

Token, password và cookie được redact trong Results và draft. Kết quả có row đã bị xóa hiện `(deleted row)`.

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
- `Run Selected` bỏ qua **Enabled**; chỉ **Start Plan** tôn trọng nó.

## Xem thêm

- [Access Testing Overview](VI-Access-Testing-Overview)
- [Access Testing Flow Targets](VI-Access-Testing-Flow-Targets)
- [Access Testing Advanced](VI-Access-Testing-Advanced)
- [Authentication](VI-Authentication)
- [Troubleshooting](VI-Troubleshooting)
