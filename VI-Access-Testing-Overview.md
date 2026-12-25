[English](Access-Testing-Overview) · **Tiếng Việt**

# Tổng quan Access Testing

Access Testing kiểm thử phân quyền giống cách pentester làm thủ công: gửi cùng một request dưới danh nghĩa nhiều user khác nhau, nhắm vào object họ sở hữu hoặc không sở hữu, rồi so response thực tế với điều policy quy định. Dùng cho BOLA/IDOR, leo thang role, truy cập chéo tenant và maker-checker khi đã đăng nhập được bằng từng user.

## Trước khi bắt đầu

- Mỗi user cần kiểm thử phải có một **Auth Profile** (thường kèm một Auth Provider để login). Phần này nằm ở tab gốc **Authentication**: xem [Authentication](VI-Authentication) và [Auth Recipes](VI-Auth-Recipes).
- Xác định request cần kiểm thử. Capture nó vào Burp, hoặc vào một flow Flowise nếu nó cần các request trước đó (xem [Flowise Flows and Steps](VI-Flowise-Flows-and-Steps)).
- Dùng tài khoản test và dữ liệu không phải production. Access Testing gửi request thật và có thể làm thay đổi trạng thái phía server.

## Khái niệm

| Thuật ngữ | Ý nghĩa |
| --- | --- |
| Actor | User được dùng để gửi request. Trong Matrix row đây là **Target auth** (một Auth Profile). |
| Data Profile | Một bộ giá trị object có tên (`accountId`, `tenantId`, ...) kèm actor sở hữu chúng. Render thành `{{data.<key>}}`. |
| Template | Một request độc lập có placeholder. Được gửi riêng sau khi áp auth của actor. |
| Flow Target | Bản snapshot của một flow Flowise cùng step có response được đánh giá. Các step trước chạy trước. Xem [Access Testing Flow Targets](VI-Access-Testing-Flow-Targets). |
| Evaluation Profile | Quy tắc mô tả "được phép", "bị từ chối" và "đã che" trông như thế nào trong response của ứng dụng này. |
| Matrix row | Một bài test: target + actor + data + kết quả **Expected** (+ setup, post-check, teardown tùy chọn). |
| Expected | Điều policy quy định: `ALLOW`, `DENY`, `MASKED`, `READ_ONLY`, `REVIEW`, `CUSTOM`. |
| Verdict | Kết quả so sánh response thực tế với Expected: `OK`, `SUSPICIOUS`, `REVIEW`, `ERROR`, `NOT_RUN`. |

Ý chính: **actor** quyết định credentials của ai được gắn vào request, **Data Profile** quyết định ID object của ai nằm trong request. Một bài BOLA là "actor Bob, data thuộc Alice, Expected DENY".

## Các tab và thứ tự điền

Mở **Access Testing**. Toolbar có **Validate Project** (kiểm tra reference, placeholder, setup, post-check và teardown; không bao giờ gửi HTTP) và **Authentication…** (chuyển sang tab gốc Authentication). Các tab con:

| Tab | Làm gì ở đó |
| --- | --- |
| **Data Profiles** | Lưu giá trị object và chủ sở hữu. |
| **Templates** | Lưu request target độc lập, preview render, chạy **Insights…**, **Import…** OpenAPI/Postman. |
| **Flow Targets** | Snapshot một flow Flowise và chọn step cần đánh giá. |
| **Evaluation Profiles** | Định nghĩa allow/deny indicator, sensitive field và masking rule. |
| **Matrix** | Tạo row, dry run, chạy một row hoặc cả plan, race run. |
| **Results** | Đọc verdict, evidence đã redact, kết quả post-check/teardown, finding draft. |
| **Guide** | Checklist ngắn tích hợp sẵn. |

Thứ tự khuyến nghị:

```text
Authentication > Data Profiles > Templates hoặc Flow Targets
> Evaluation Profiles (nếu status code chưa đủ) > Matrix
> Validate Project > Dry run > chạy live > Results
```

Một endpoint GET đơn giản chỉ cần 2 Auth Profile, 1 Data Profile, 1 Template và 2 Matrix row. Để trống setup, post-check và teardown nếu không cần.

Mọi bảng đều dùng menu chuột phải: chuột phải để **Add…**, double-click hoặc Enter để sửa, phím Delete để xóa, **Duplicate** để nhân bản một bản ghi.

## Test this request as other actors

Cách nhanh nhất để hỏi "Bob có làm được việc Alice vừa làm không?" mà không phải dựng gì bằng tay:

1. Chuột phải một hoặc nhiều request ở bất kỳ đâu trong Burp (Proxy history, Repeater, Logger…) > **Corestra** > **Test this request as other actors…**. Với template đã có, dùng command palette (Ctrl+Alt+K) > **Test a template as other actors…**.
2. Chọn **Owner**: tự chọn sẵn khi request có header `X-Corestra-User` trùng tên một Auth Profile, nếu không thì bạn phải chọn.
3. Tick các actor muốn thử (mặc định mọi Auth Profile đang bật, kể cả Anonymous) rồi bấm **OK**.

Sau đó Corestra:

- dùng lại template đã capture từ đúng request đó (cùng hash nguồn) hoặc tạo template mới (bỏ `X-Corestra-User`, đang bật);
- thay ID literal bằng giá trị `{{data.*}}` lưu trong một Data Profile của owner (request không có ID thì tạo Data Profile rỗng);
- sinh row owner-vs-others: owner `ALLOW` làm baseline; actor cùng role và Anonymous `DENY`; admin và role khác `REVIEW`;
- chạy lần lượt từng row y như **Run Selected** (có áp throttle) rồi mở drawer trong Access Testing, mỗi actor một dòng: HTTP status, độ dài body, verdict và lý do. Double-click một dòng để mở result đó ở **Results**.

Template, Data Profile và các row được giữ lại để sau này chạy lại trong plan.

**CSRF.** Request giữ CSRF token của user lúc capture: [Keep CSRF tokens fresh](VI-Session-Handler#giới-hạn-của-csrf-token) không áp dụng cho Access Testing. Khi đó `403` hoặc `419` có thể do kiểm tra CSRF chứ không phải do phân quyền. Với request như vậy, dùng một [flow target](VI-Access-Testing-Flow-Targets) mở trang và extract token trước.

## Ví dụ xuyên suốt: Bob có đọc được tài khoản của Alice không?

Alice và Bob đều là user `CUSTOMER` của `app.example.com`. Alice sở hữu tài khoản `acct-alice-001`. Endpoint là `GET /api/accounts/{accountId}`.

### 1. Chuẩn bị actor

Trong **Authentication > Auth Profiles** tạo `Alice` và `Bob`, mỗi người có credentials riêng và dùng chung một Auth Provider (xem [Authentication](VI-Authentication)). Trường **Role** chỉ là nhãn cho các generator của matrix; nó không thay đổi quyền phía server.

Muốn bắt đầu nhanh khi chưa có login flow, dùng Manual profile với header `Authorization` hoặc session cookie cố định cho từng user. Manual profile không bao giờ tự login hay refresh.

### 2. Tạo Data Profile

1. Mở **Access Testing > Data Profiles**, chuột phải > **Add data profile**.
2. **Name**: `Alice account`. **Owner auth profile**: `Alice`. Giữ **Enabled** được tick.
3. Trong **Values**, chuột phải > **Add row** và nhập:

   | Key | Value |
   | --- | --- |
   | `accountId` | `acct-alice-001` |
   | `tenantId` | `tenant-a` |

4. Nhấn Enter để kết thúc ô, rồi **OK**.
5. Lặp lại cho `Bob account` (owner `Bob`, `accountId = acct-bob-002`, `tenantId = tenant-a`).

Nhập key là `accountId`, không phải `data.accountId`; prefix `data.` được thêm khi render. Chuột phải một dòng value > **Copy placeholder** (Ctrl+C) sẽ copy `{{data.accountId}}` để dùng trong request.

Dùng cùng bộ key cho mọi profile để một template chạy được với bất kỳ profile nào. Để **Owner auth profile** là `None` cho dữ liệu dùng chung không thuộc ai, nhưng lưu ý các generator dựa trên owner và binding `DATA_OWNER` của setup/post-check/teardown đều cần owner.

Chuột phải > **Duplicate as blank template** copy các key với value rỗng và lưu bản copy ở trạng thái disabled, cách nhanh để thêm object của user khác.

### 3. Tạo Template target

1. Mở **Templates**, chuột phải > **Add manual template…**.
2. Điền:

   | Trường | Giá trị |
   | --- | --- |
   | Name | `Read account` |
   | Method | `GET` |
   | Scheme / Host / Port | `https` / `app.example.com` / `443` (chỉ hostname, không có `https://`) |
   | Path / Query | `/api/accounts/{{data.accountId}}` |
   | Operation | `READ_ONLY` |
   | Headers, one per line | `Host: app.example.com` và `Accept: application/json` |

3. Để trống **Body**, **OK**.

Không dán token của Alice vào template. Khi chạy, Corestra loại bỏ identity đã capture (header Authorization, X-Api-Key và các header tương tự, cookie trông giống session, [cookie đăng nhập của nền tảng](VI-Session-Handler#strip-captured-identity), query parameter chứa token, và mọi thứ mà auth của actor sẽ đặt lại) trước khi áp auth của chính actor. Giá trị có chứa placeholder `{{...}}` được giữ nguyên.

Các cách khác để có Template:

| Bắt đầu từ | Thao tác | Kết quả |
| --- | --- | --- |
| Burp Proxy/Repeater/... | Chuột phải > **Corestra** > **Add to Access Templates** | Mỗi request đã chọn thành một template disabled |
| Step Flowise | Chuột phải step > **Convert Step to Access Template** | Template disabled copy từ stored request của step |
| Step Flowise | Chuột phải step > **Add Step as Matrix Target** | Template (tạo mới hoặc dùng lại) kèm một Matrix row disabled |
| Tab flow Flowise | Chuột phải tab > **Create Templates from Flow Steps** | Mỗi step enabled thành một template disabled |
| Tài liệu API | **Templates > Import…** | Xem [Access Testing Advanced](VI-Access-Testing-Advanced) |

Convert step chỉ copy request thô. Nó không biến inject rule của step thành placeholder, nên `acct-alice-001` viết cứng vẫn giữ nguyên. Dùng **Insights…** (bên dưới) hoặc **Edit…** template để parameterize.

Template capture hoặc import được lưu ở trạng thái **disabled**. Chuột phải > **Enable** trước khi dùng với **Generate Matrix…**, vì generator bỏ qua template disabled.

### 4. Preview template

1. Chọn `Read account` trong **Templates**.
2. Trên toolbar, **Preview as** = `Bob`, **Data** = `Alice account`.
3. Bấm **Preview**.
4. **Rendered Preview** phải hiện `/api/accounts/acct-alice-001`. Bảng **Unresolved Variables** phải trống.

Preview chỉ render placeholder. Nó không login, không loại bỏ identity đã capture và không áp Injection của Auth Provider hay Headers/Cookies của Manual profile, nên header `Authorization` chỉ xuất hiện khi Matrix dry run hoặc chạy live. Các tab **Env**, **Scenario** và **Legacy** cạnh preview chỉ cung cấp giá trị mẫu cho lần preview này; chúng không bao giờ được chuyển sang lần chạy Matrix. **Compatibility** render biến chưa resolve một cách nới lỏng thay vì báo lỗi.

### 5. Tạo hai Matrix row

Row control (Alice đọc tài khoản của chính mình):

1. Mở **Matrix**, chuột phải > **Add row…**.
2. **Name** `Alice reads Alice account`, **Target type** `REQUEST_TEMPLATE`.
3. Tab **Target**: **Template** `Read account`, **Target auth** `Alice`, **Data profile** `Alice account`, **Expected** `ALLOW`, **Evaluation** trống, **Environment** trống.
4. Để **Setup** mode `NONE`, **Post-checks** trống, **Teardown** mode `NONE`. **OK**.

Row BOLA (Bob đọc tài khoản của Alice):

1. Chuột phải row control > **Duplicate**, rồi double-click bản copy.
2. **Name** `Bob reads Alice account`, **Target auth** `Bob`. Giữ **Data profile** = `Alice account`.
3. **Expected** `DENY`. **OK**.

Nếu đổi cả actor lẫn Data Profile sang Bob, bạn đang kiểm tra Bob đọc tài khoản của chính Bob, không còn là truy cập chéo.

### 6. Validate, dry run, chạy

1. Bấm **Validate Project** và sửa mọi lỗi trong dialog **Access Project Validation** (các cột Severity, Category, Title, Object, Message, Suggested Fix).
2. Trong **Matrix** tick **Dry run**, chọn row control rồi bấm **Run Selected**. Lặp lại với row Bob.
3. Trong **Results** kiểm tra **Redacted Request** của từng row: đúng ID object, có auth header.
4. Bỏ tick **Dry run**. Chạy row Alice trước, rồi row Bob.

**Run Selected** chạy row đang chọn kể cả khi row bị disabled. **Enabled** chỉ quyết định row nào được **Start Plan** đưa vào. Cách chạy và plan được trình bày ở [Access Testing Matrix and Results](VI-Access-Testing-Matrix-and-Results).

### 7. Đọc kết quả

Mở **Results** và chọn row. Bảng hiện **Test Case**, **Status**, **Verdict**, **Reason**, **Finished**.

- **Status** cho biết bản thân lần chạy có thành công không (`COMPLETED`, `FAILED`, `INVALID`, `SKIPPED`).
- **Verdict** so response với Expected. Với row Bob, `OK` nghĩa là Bob bị từ chối đúng mong đợi. `SUSPICIOUS` nghĩa là Bob nhận status thành công (200/201/204): rất có thể là một finding.

Khi không có Evaluation Profile, verdict chỉ dựa vào status code:

| Expected | Response | Verdict |
| --- | --- | --- |
| ALLOW | 200, 201, 204 | OK |
| ALLOW | 401, 403, 404 | SUSPICIOUS |
| DENY | 401, 403, 404 | OK |
| DENY | 200, 201, 204 | SUSPICIOUS |
| bất kỳ | 3xx | REVIEW |
| bất kỳ | 5xx | ERROR |
| ALLOW/DENY | status khác | REVIEW |
| MASKED, READ_ONLY, REVIEW, CUSTOM | bất kỳ | REVIEW |

Nếu ứng dụng trả 200 kèm body báo lỗi khi từ chối, thêm Evaluation Profile ([Access Testing Matrix and Results](VI-Access-Testing-Matrix-and-Results)).

## Template Insights

**Templates > Insights…** mở **Template Insights**, bảng xếp hạng template mang tính xác định và giải thích được. Không có request nào được gửi.

| Cột | Ý nghĩa |
| --- | --- |
| Risk / Level | Điểm tính từ request, response đã capture và workspace |
| Operation (inferred) | `READ_ONLY`, `STATE_CHANGING`, `CONSUMABLE`... đoán từ method/path/body; `*` nghĩa là khác với template |
| Identifiers | Các ID object tìm thấy; "(n literal)" nghĩa là giá trị viết cứng chưa được parameterize |
| Recommended strategies / Ready | Các generator matrix phù hợp với template, và bao nhiêu cái đã đủ điều kiện |

Khung chi tiết giải thích từng điểm số, liệt kê những gì còn thiếu trước khi sinh matrix, và liệt kê các field nhạy cảm thấy trong response đã capture (ứng viên cho Evaluation Profile).

Các nút:

- **Apply Inferred Operation** lưu loại operation suy luận được vào template.
- **Parameterize Identifiers…** thay ID viết cứng bằng placeholder `{{data.<name>}}` và lưu giá trị gốc vào một Data Profile. Chọn **Owner** (actor đã capture request) và **Store in** (một Data Profile có sẵn hoặc `<New Data Profile>`). Key đã dùng cho giá trị khác sẽ được thêm hậu tố số.

Với request GraphQL, Insights coi mutation là state-changing, query là read-only, và tìm ID cả trong `variables`. Template GraphQL còn có **Split GraphQL batch into one template per operation** và **GraphQL alias variants…** ở menu chuột phải; xem [GraphQL và WebSocket](VI-GraphQL-and-WebSocket).

## Giới hạn và lưu ý

- Nhãn role, tenant và branch chỉ phục vụ generator. Chúng không bao giờ thay đổi quyền phía server.
- Key của Data Profile không được bắt đầu bằng `data.`; nếu không template sẽ phải dùng `{{data.data.accountId}}`.
- Sửa Data Profile hoặc Template sẽ ảnh hưởng lần chạy kế tiếp của mọi row dùng nó (row lưu ID, không lưu bản copy). Xóa thì row trỏ tới object không còn tồn tại; **Validate Project** sẽ báo.
- Template không mang inject/extract rule của Flowise. Nếu request cần giá trị từ các request trước, dùng Flow Target hoặc setup flow.
- Results redact token, password và cookie. Hai giá trị `<redacted>` giống nhau không có nghĩa hai actor dùng chung token.
- Khi plan đang chạy, các tab Data Profiles, Templates, Flow Targets và Evaluation Profiles bị khóa.
- 401 trên row DENY có thể chỉ do session của actor hết hạn. Corestra đánh dấu `REVIEW` ("Actor session invalid") cho response vẫn khớp failure rule của provider và kiểm tra mọi actor trước một plan live, nhưng vẫn nên xác nhận baseline ALLOW của actor chạy được trước khi tin vào kết quả từ chối.

## Xem thêm

- [Access Testing Flow Targets](VI-Access-Testing-Flow-Targets)
- [Access Testing Matrix and Results](VI-Access-Testing-Matrix-and-Results)
- [Access Testing Advanced](VI-Access-Testing-Advanced)
- [Authentication](VI-Authentication)
- [Auth Recipes](VI-Auth-Recipes)
- [Flowise Extract and Inject](VI-Flowise-Extract-and-Inject)
