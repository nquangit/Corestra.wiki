[English](Access-Testing-Advanced) · **Tiếng Việt**

# Access Testing nâng cao

Trang này trình bày các phần của Matrix row ngoài target, actor và data: setup flow và biến scenario, post-check để chứng minh side effect có xảy ra hay không, teardown, kiểm tra masking, và import template từ OpenAPI hoặc Postman. Dùng chúng khi so sánh status code đơn thuần không trả lời được câu hỏi.

## Trước khi bắt đầu

- Đọc [Access Testing Overview](VI-Access-Testing-Overview) và [Access Testing Matrix and Results](VI-Access-Testing-Matrix-and-Results). Bạn nên có sẵn một row Alice/ALLOW và một row Bob/DENY chạy được.
- Setup và teardown chạy các flow Flowise. Dựng chúng theo [Flowise Flows and Steps](VI-Flowise-Flows-and-Steps) và [Flowise Extract and Inject](VI-Flowise-Extract-and-Inject).

Ví dụ xuyên suốt: trên `app.example.com`, Alice tạo một giao dịch ở trạng thái `DRAFT`. Bob thử confirm giao dịch của Alice. Ta muốn biết Bob bị từ chối **và** giao dịch thực sự vẫn là `DRAFT`.

## Setup: tạo context trước target

### Các trường

Mở một Matrix row (double-click) > tab **Setup**:

| Trường | Ý nghĩa |
| --- | --- |
| Mode | `NONE`, `RUN_PREFIX`, `RUN_SETUP_FLOW`, `REUSE_SCENARIO` |
| Scenario policy | `REUSE_EXISTING`, `FRESH_PER_TEST`, `FRESH_PER_ACTOR`, `FRESH_PER_BATCH` |
| Setup flow | Flow Flowise cần chạy (dropdown theo tên flow) |
| Until before step | Với `RUN_PREFIX`: setup flow chạy đến trước step này, không gồm step này |
| Auth binding | Ai chạy setup: `DATA_OWNER`, `TARGET_ACTOR`, `FIXED_PROFILE` |
| Auth profile | Actor dùng cho `FIXED_PROFILE` |
| Scenario | Một scenario instance đã tạo trước đó trong phiên này, cho `REUSE_SCENARIO` / `REUSE_EXISTING` |

| Mode | Chạy gì trước target |
| --- | --- |
| `NONE` | Không chạy thêm gì. Flow Target vẫn chạy các step prefix của chính nó. |
| `RUN_PREFIX` | Các step của **Setup flow** đứng trước **Until before step** |
| `RUN_SETUP_FLOW` | Toàn bộ **Setup flow** |
| `REUSE_SCENARIO` | Không chạy gì; lấy biến của scenario chọn ở **Scenario** (thất bại nếu chưa chọn hoặc không tìm thấy) |

| Auth binding | Actor chạy setup |
| --- | --- |
| `DATA_OWNER` | **Owner auth profile** của Data Profile trong row (bắt buộc phải có) |
| `TARGET_ACTOR` | **Target auth** của row |
| `FIXED_PROFILE` | Profile chọn ở **Auth profile** |

Scenario policy: mọi policy `FRESH_*` đều chạy lại setup cho mỗi lần chạy row; hiện chưa có cache theo actor hay theo batch. `REUSE_EXISTING` chỉ dùng lại scenario chọn ở **Scenario** khi nó chưa bị consume và chưa hết hạn, nếu không sẽ chạy setup mới. Dùng `FRESH_PER_TEST` để có hành vi dễ đoán.

### Biến scenario

Setup tạo giá trị bằng extract rule của Flowise có tên biến bắt đầu bằng `scenario.`, ví dụ `scenario.transactionId`. Target, post-check và teardown đọc nó dưới dạng `{{scenario.transactionId}}`.

- Tên trơn như `transactionId` được nhận thành `scenario.transactionId` kèm một warning.
- Các scope khác (`auth.*`, `data.*`) extract trong setup bị bỏ qua kèm warning.
- Scenario instance chỉ tồn tại trong phiên làm việc. Chúng không được lưu vào project hay export.

### Ví dụ hoàn chỉnh: Alice tạo, Bob confirm

**1. Setup flow trong Flowise** (`Prepare draft`):

1. Step `POST /api/transactions` với body `{"accountId":"replace-me","amount":100}`.
2. Inject rule `REQUEST_JSON_PATH`, selector `accountId`, value source VARIABLE, variable `data.accountId`.
3. Inject rule cho auth, ví dụ `REQUEST_HEADER` `Authorization`, value source TEMPLATE `Bearer {{auth.accessToken}}` (hoặc `REQUEST_COOKIE` với đúng tên cookie).
4. Extract rule trên response `{"transactionId":"tx-new-001","status":"DRAFT"}`: JSON selector `transactionId`, variable `scenario.transactionId`.
5. Chạy thử một lần trong Flowise với **Run Context…** đặt Alice và `Alice account`; xác nhận object được tạo và giá trị được extract.

Setup flow chạy qua engine Flowise, với các giá trị `credentials.*`, `auth.*`, `auth.header.<Name>`, `auth.cookie.<Name>` của actor setup và `data.*` của row có sẵn làm biến (header cố định của Manual profile là `{{auth.header.Authorization}}`). Hãy cho nó inject rule tường minh cho auth và data: Injection của provider dành cho target không được tự thêm vào, và placeholder trong request thô không được render như Access Template.

**2. Target Template** (`Confirm transaction`):

| Trường | Giá trị |
| --- | --- |
| Method | `POST` |
| Scheme / Host / Port | `https` / `app.example.com` / `443` |
| Path / Query | `/api/transactions/{{scenario.transactionId}}/confirm` |
| Operation | `STATE_CHANGING`, tick **State changing** |

**3. Matrix row** `Bob confirms Alice draft`:

| Tab | Trường | Giá trị |
| --- | --- | --- |
| Target | Template | `Confirm transaction` |
| Target | Target auth | `Bob` |
| Target | Data profile | `Alice account` (owner Alice) |
| Target | Expected | `DENY` |
| Setup | Mode | `RUN_SETUP_FLOW` |
| Setup | Setup flow | `Prepare draft` |
| Setup | Auth binding | `DATA_OWNER` |
| Setup | Scenario policy | `FRESH_PER_TEST` |

Khi chạy live:

```text
auth của Alice > Alice tạo DRAFT > extract scenario.transactionId
> auth của Bob > Bob confirm ID đó > đánh giá response của target
> post-check > teardown
```

Thêm row control `Alice confirms Alice draft` (Target auth Alice, Expected `ALLOW`, cùng setup). Với `FRESH_PER_TEST` mỗi row có giao dịch riêng, nên baseline không consume mất object mà row của Bob cần.

### Giá trị gắn với session

Một ID object có thể thuộc Alice mà vẫn được dùng trong request của Bob. Processor ID hay CSRF token thường chỉ hợp lệ trong session đã lấy ra nó. Đừng lấy nó trong setup của Alice rồi gửi kèm cookie của Bob:

- Nếu Bob chỉ cần token form của chính mình: **Auth binding** `TARGET_ACTOR`, hoặc để prefix của Flow Target lấy nó bằng Bob.
- Nếu cần object của Alice và context của Bob: setup `DATA_OWNER` tạo object; một Flow Target của Bob mở form bằng Bob và thao tác trên `{{scenario.transactionId}}`, không prepare object lần nữa.

### Gợi ý setup từ flow

Chuột phải một Matrix row > **Suggest setup from flow…**, chọn **Flow** và **Target step**. Corestra liệt kê các biến `scenario.*` mà target cần (**Required Scenario Variables**), các step tạo ra chúng (**Producer Steps**) và một setup đề xuất (mode, flow, step cắt, policy). Nếu báo `Ready`, **OK** trong **Apply Setup Suggestion** sẽ ghi nó vào row. `Manual setup required` giải thích còn thiếu gì.

Phân tích tương tự có trong Flowise: chuột phải một step > **Suggest Setup from This Step**. Gợi ý chỉ là điểm bắt đầu; kiểm tra lại flow, điểm cắt và **Auth binding** (`DATA_OWNER` được đề xuất là sai nếu giá trị thuộc session của target actor).

## Post-check: chứng minh trạng thái sau target

403 trên target chưa chứng minh không có gì thay đổi. Post-check gửi thêm một request sau target (chỉ khi target thực sự đã được gửi) và kiểm tra assertion trên response của nó.

1. Tạo Template `Read transaction`: `GET /api/transactions/{{scenario.transactionId}}`, Operation `READ_ONLY`.
2. Sửa row Bob > tab **Post-checks** > chuột phải > **Add post-check**.
3. Điền dòng:

   | Cột | Giá trị |
   | --- | --- |
   | Name | `Draft unchanged` |
   | Enabled | tick |
   | Template | `Read transaction` |
   | Auth Binding | `DATA_OWNER` |
   | Auth Profile | trống (chỉ dùng với `FIXED_PROFILE`) |
   | Data Profile | trống = Data Profile của row |
   | Scenario | trống = scenario của lần chạy hiện tại |
   | Assertions | `STATUS_CODE\|\|200\|false; JSON_PATH_EQUALS\|status\|DRAFT\|false` |

Cú pháp assertion: `TYPE|expression|expected|negate`, phân cách bằng `;`. Mọi assertion của một post-check phải cùng pass.

| Type | Expression | Expected |
| --- | --- | --- |
| `STATUS_CODE` | trống | `200`, danh sách `200,204` hoặc khoảng `200-299` |
| `BODY_CONTAINS` / `BODY_NOT_CONTAINS` | trống | Chuỗi |
| `HEADER_EXISTS` | Tên header | trống |
| `HEADER_VALUE_CONTAINS` | Tên header | Chuỗi nằm trong giá trị |
| `JSON_PATH_EXISTS` | JSON path, ví dụ `transaction.status` | trống |
| `JSON_PATH_EQUALS` / `JSON_PATH_NOT_EQUALS` | JSON path | Giá trị literal |
| `BODY_MATCHES_REGEX` | trống | Regex, tìm trong body (không cần khớp toàn bộ) |
| `HEADER_VALUE_MATCHES_REGEX` | Tên header | Regex |
| `JSON_PATH_MATCHES_REGEX` | JSON path | Regex; chỉ cần một match của path khớp |

Assertion JSON xét mọi match: `JSON_PATH_EQUALS` đạt khi **có một** match bằng giá trị mong đợi, `JSON_PATH_NOT_EQUALS` đạt khi **không match nào** bằng; path không tồn tại thì cả hai đều trượt. Body gzip hoặc JSON nằm sau tiền tố XSSI (`)]}'`, `while(1);`) vẫn được đọc; body không phải JSON làm assertion JSON trượt với lý do "not JSON".

`negate` = `true` đảo ngược kết quả kiểm tra; thông thường để `false`. JSON path dùng cùng cú pháp với Evaluation Profile (`a.b`, `$.a.b`, `items[0].id`). Giá trị Expected là literal: `{{scenario.*}}` không được render ở đây. Không có cách escape cho `|` và `;`.

Ảnh hưởng tới verdict:

| Tình huống | Verdict cuối |
| --- | --- |
| Một assertion fail, Expected `DENY`, `READ_ONLY` hoặc `MASKED` | `SUSPICIOUS` (trừ khi target đã cho `ERROR`) |
| Một assertion fail, Expected khác | `REVIEW` (hoặc giữ `SUSPICIOUS`) |
| Post-check không có assertion, hoặc bị lỗi, và target là `OK` | `REVIEW` |

Vì vậy nếu confirm của Bob trả 403 nhưng giao dịch chuyển sang `CONFIRMED`, row trở thành `SUSPICIOUS`. Dùng assertion khác cho row control của Alice (mong đợi `CONFIRMED`) thay vì copy nguyên kiểm tra `DRAFT`.

Request của post-check được render như một Template target: placeholder, loại bỏ identity đã capture và auth của actor đều được áp dụng. Xem chúng ở **Results > Post-checks**.

## Teardown: dọn dữ liệu

1. Dựng flow tuyến tính `Delete draft` trong Flowise, ví dụ `POST /api/transactions/delete` với `{"transactionId":"replace-me"}` và inject rule `REQUEST_JSON_PATH` `transactionId` lấy từ `scenario.transactionId`. Chỉ dùng endpoint mà ứng dụng thực sự có.
2. Request teardown được gửi bằng đúng danh tính như target request: bỏ identity đã capture, áp Injection rule của Auth Provider, Headers/Cookies của profile, rồi ký AWS SigV4 nếu provider có. Actor `DATA_OWNER` hoặc `FIXED_PROFILE` được đọc lại và login lại nếu cần trước khi gửi (actor của post-check khác actor target cũng vậy). Không cần thêm inject rule auth vào flow.
3. Sửa row > tab **Teardown**:

   | Trường | Giá trị |
   | --- | --- |
   | Mode | `RUN_FLOW` |
   | Teardown flow | `Delete draft` |
   | Auth binding | `DATA_OWNER` |
   | Auth profile | trống, hoặc actor dùng cho `FIXED_PROFILE` |
   | Run on success / Run on failure / Run on skipped | tùy nhu cầu |

Teardown có chạy hay không phụ thuộc kết quả lần chạy, không phụ thuộc Expected:

| Kết quả lần chạy | Checkbox được dùng |
| --- | --- |
| Status `COMPLETED` với verdict `OK` hoặc `REVIEW` | **Run on success** |
| Status `SKIPPED` hoặc verdict `NOT_RUN` | **Run on skipped** |
| Mọi trường hợp khác (`SUSPICIOUS`, `ERROR`, lần chạy thất bại) | **Run on failure** |

Row Bob/DENY có verdict `OK` được tính là success.

Teardown được xét khi setup đã chạy: khi target đã được thử gửi (đã gửi, lỗi trong lúc gửi, hoặc một step của Flow Target thất bại), và cả khi row dừng trước hoặc sau target request (auth lỗi, biến chưa có giá trị, lỗi bất ngờ), lúc đó tính là thất bại. Nếu chính setup lỗi giữa chừng, object nó đã tạo phải dọn bằng tay.

Để đưa giá trị scenario vào path, inject bằng `REQUEST_FULL_REGEX_REPLACEMENT` (regex chạy trên request line, headers và body; `REQUEST_REGEX_REPLACEMENT` chỉ sửa body). Với `DELETE /transactions/{id}`: lưu request mẫu `DELETE /transactions/0 HTTP/1.1`, selector `^(DELETE /transactions/)[^ ?]+`, value source TEMPLATE `$1{{scenario.transactionId}}`.

Teardown không bao giờ gửi step render dở: nếu biến của rule bị thiếu hoặc rỗng, regex không khớp hoặc injection lỗi, step được ghi `Not sent: …` thay vì gửi `/transactions/0`. Kết quả teardown nằm dưới tiêu đề **Teardown** trong **Results > Post-checks**; chúng không che verdict của target. Dry run render teardown mà không gửi.

## Kiểm tra masking

Dùng Expected `MASKED` khi actor được xem bản ghi nhưng field nhạy cảm phải bị che.

1. **Evaluation Profiles** > chuột phải > **Add evaluation profile**, Name `Masked customer`.
2. Allow/deny indicator như bình thường.
3. **Sensitive Fields**, mỗi dòng `path|name`:

   ```text
   customer.idNumber|Identity number
   customer.phone|Phone number
   ```

4. **Masking Rules**, mỗi dòng `path|regex|name`:

   ```text
   customer.idNumber|\*{4}\d{4}|Stars and last four digits
   customer.phone|\*+|All stars
   ```

5. Matrix row: Expected `MASKED`, Evaluation `Masked customer`.

Quy tắc:

- Path của masking rule phải viết y hệt path của sensitive field (so khớp chuỗi).
- Regex là Java và phải khớp **toàn bộ** giá trị: `****1234` pass, `12345678` bị coi là lộ. Regex trống nghĩa là `\*+`.
- Field thiếu hoặc `null` được coi là không lộ. Mọi phần tử mảng mà path chọn trúng đều phải được che.
- Verdict cho `MASKED`: deny indicator khớp = `SUSPICIOUS`; một field bị lộ = `SUSPICIOUS` (lý do `Sensitive field leaked: <path>`); còn lại là `OK` nếu allow indicator khớp hoặc status là 200/201/204, nếu không thì `REVIEW`.
- `|` dùng để chia cột, nên regex không thể chứa alternation có `|`.

**Templates > Insights…** liệt kê các field trông nhạy cảm trong response đã capture để bạn chép vào đây.

## Import template từ OpenAPI hoặc Postman

1. **Templates > Import…**.
2. **Format**: `AUTO_DETECT`, `OPENAPI_JSON`, `OPENAPI_YAML`, `SWAGGER_JSON` (Swagger/OpenAPI 2.0), `POSTMAN_COLLECTION_JSON`. OpenAPI 3.x và Swagger 2.0 đọc được cả JSON lẫn YAML; auto-detect nhận ra tất cả.
3. Chọn file (**Choose…**).
4. Đặt **Scheme**, **Host**, **Port** và **Base path** tùy chọn, dùng khi spec không cung cấp.
5. Tùy chọn: **Disabled by default** (bật), **Path param placeholders** (bật), **Query param placeholders**, **Body example placeholders** (bật), **Include deprecated operations**.
6. **OK** mở **Preview Imported Templates** (Add, Name, Method, Host, Path, Operation, Placeholders, Diagnostics, Enabled) cùng warnings và errors bên dưới. Bỏ tick những mục không muốn.
7. **OK** để lưu. Không có request nào được gửi.

Importer đọc gì:

- **OpenAPI**: `$ref` nội bộ (`#/components/...`, `#/definitions/...`) được đọc; `$ref` ra file khác (`other.yaml#/...`) chỉ hiện warning và bị bỏ. Header parameter thành header, cookie parameter gộp vào một header `Cookie`, đều là placeholder (bỏ qua parameter `Accept`, `Content-Type`, `Authorization` vì auth do Auth Provider gắn). Body ưu tiên JSON nếu operation có, rồi form urlencoded, rồi content type đầu tiên; không có example thì dựng từ schema (schema đệ quy dừng ở `$ref` lặp lại). Field JSON kiểu số/boolean nhận placeholder có kiểu như `"{{legacy.amount|number}}"`, khi render bỏ dấu nháy (`100` chứ không phải `"100"`).
- **Server của path và operation**: `servers` khai báo ở mức path áp dụng cho các operation của path đó, còn `servers` của operation thắng nó. URL tương đối (`/v2`) giữ host của API. `servers` cùng origin với API chỉ đổi base path (**Base path** vẫn thắng). Server nằm trên **host khác** bị bỏ qua kèm warning ghi tên operation và host, nên file spec không bao giờ hướng được credential của actor tới host bạn không chọn.
- **Postman**: `{{baseUrl}}` (hay biến bất kỳ) ở host của URL được lấy giá trị từ mảng `variable` của collection; base URL mang theo scheme, port và base path. Không có giá trị thì dùng import defaults kèm warning ghi host. Giữ `url.port`; path variable (`/accounts/:accountId`) thành placeholder (`{{data.accountId}}`).

Ánh xạ biến (placeholder ở path, query, body và biến Postman):

| Tên gốc | Trở thành |
| --- | --- |
| `accountId`, `customerId`, `userId`, `orderId`, `transactionId`, `cardId`, `walletId`, `merchantId` | `{{data.<name>}}` |
| `token`, `accessToken`, `bearerToken`, `jwt` | `{{auth.accessToken}}` |
| `refreshToken` | `{{auth.refreshToken}}` |
| `csrf`, `csrfToken`, `xsrfToken` | `{{auth.csrfToken}}` |
| `requestId`, `correlationId` | `{{runtime.uuid}}` |
| `nonce` | `{{runtime.nonce}}` |
| `baseUrl`, `host`, `tenant`, `appVersion` | `{{env.<name>}}` |
| tên khác | `{{legacy.<name>}}` kèm warning |

Lần chạy Matrix không cung cấp giá trị `env.*` hay `legacy.*`, nên template còn chứa chúng sẽ render thất bại. Sau khi import, **Edit…** từng template giữ lại: thay `env.*` bằng host thật và `legacy.documentId` bằng `{{data.documentId}}` (và thêm key đó vào Data Profile). Pre-request script, test và auth helper của Postman không được thực thi; chúng thành warning. Import không tạo actor hay Data Profile.

Sau đó chuột phải > **Enable**, **Preview** với actor và data thật, rồi dry run trước khi chạy live baseline.

## Checklist trước một plan nâng cao

- Baseline ALLOW chạy live được; ID object trong request đúng là object đang kiểm thử.
- Target auth là actor đang kiểm thử; actor setup và owner của object được chọn có chủ đích.
- Giá trị gắn session (processor ID, CSRF) đến từ actor gửi request.
- Setup và teardown flow có inject rule riêng cho auth/data; output runtime được extract vào `scenario.*`.
- Flow Target trỏ đúng step và run mode, và không stale.
- Expected và Evaluation Profile phản ánh đúng policy; không đọc 200 và 302 một cách máy móc.
- Post-check có assertion, với assertion khác nhau cho row baseline và row bị chặn.
- Teardown chạy ở những kết quả có để lại dữ liệu.
- **Validate Project** sạch lỗi, dry run render được, và đã kiểm tra một row live trước khi bật nhiều row hoặc worker.

## Giới hạn và lưu ý

- Setup flow chạy qua engine Flowise; teardown flow chạy từng step một, tuyến tính. Giữ cả hai tuyến tính và nhỏ.
- Placeholder của template được chèn nguyên văn: không URL-encode hay JSON-escape. Kiểm tra request đã render khi giá trị có ký tự đặc biệt.
- Dropdown **Scenario** chỉ liệt kê scenario tạo trong phiên Burp hiện tại.
- Post-check chỉ chạy nếu target request đã được gửi.
- Trong lần chạy thường, teardown thất bại chỉ thêm warning và evidence; nó không bao giờ thay verdict của target. Trong race run, kết quả after-batch thành `ERROR`.

## Xem thêm

- [Access Testing Overview](VI-Access-Testing-Overview)
- [Access Testing Flow Targets](VI-Access-Testing-Flow-Targets)
- [Access Testing Matrix and Results](VI-Access-Testing-Matrix-and-Results)
- [Flowise Extract and Inject](VI-Flowise-Extract-and-Inject)
- [Flowise Values and Transforms](VI-Flowise-Values-and-Transforms)
- [Project Settings and Hotkeys](VI-Project-Settings-and-Hotkeys)
