[English](Access-Testing-Flow-Targets) · **Tiếng Việt**

# Access Testing Flow Targets

Flow Target dùng để kiểm thử phân quyền của một request chỉ hoạt động sau các request khác: mở form để lấy processor ID, prepare giao dịch, rồi confirm. Corestra chạy lại flow dưới danh nghĩa actor đang kiểm thử, truyền giá trị đã extract từ step này sang step sau, và chỉ đánh giá step bạn chọn.

## Trước khi bắt đầu

- Đọc [Access Testing Overview](VI-Access-Testing-Overview) để nắm actor, Data Profile và Matrix row.
- Dựng và chạy thử flow trong Flowise trước, với extract và inject rule truyền giá trị giữa các step (xem [Flowise Extract and Inject](VI-Flowise-Extract-and-Inject)).

## Template, step target hay Flow Target?

| Thao tác | Thứ được tạo | Các step trước có chạy? |
| --- | --- | --- |
| Step Flowise > **Convert Step to Access Template** | Một template (bản copy request thô) | Không |
| Step Flowise > **Add Step as Matrix Target** | Template + Matrix row disabled | Không (trừ khi thêm setup) |
| Tab flow Flowise > **Add Flow as Access Target** | Flow Target nhắm step enabled cuối | Có |
| Tab flow Flowise > **Add Flow Last Step as Matrix Target** | Flow Target nhắm step enabled cuối + Matrix row disabled | Có |
| **Flow Targets** > chuột phải > **Add flow target…** | Flow Target nhắm step bạn chọn | Có |
| **Flow Targets** > **Create Matrix rows from flow…** | Mỗi step được tick: một Flow Target + một row disabled | Có |

Template chỉ giữ request. Flow Target giữ toàn bộ snapshot của flow: request, extract và inject rule của từng step, thứ tự, trạng thái enabled và send mode riêng của từng step.

## Flow mẫu

Flow `Account action` trên `app.example.com`:

| # | Step | Request | Vai trò |
| --- | --- | --- | --- |
| 1 | Open form | `GET /account/action-form` | Extract `processorId` của actor |
| 2 | Prepare | `POST /account/prepare` | Gửi `processorId` và `accountId`; extract `transactionId` |
| 3 | Confirm | `POST /account/confirm` | Request cần kiểm thử |
| 4 | Read status | `GET /account/status` | Bước tiếp theo |

Chuẩn bị trong Flowise:

1. Step 1: extract rule lấy processor ID thật, target variable `scenario.processorId`.
2. Step 2: inject rule:

   | Target | Selector | Value source | Variable |
   | --- | --- | --- | --- |
   | `REQUEST_FORM_FIELD` | `processorId` | VARIABLE | `scenario.processorId` |
   | `REQUEST_FORM_FIELD` | `accountId` | VARIABLE | `data.accountId` |

3. Step 2: extract `transactionId` vào `scenario.transactionId`.
4. Step 3: inject `scenario.transactionId` vào đúng field.
5. Thay tên field bằng tên thật; dùng `REQUEST_JSON_PATH` cho body JSON.

Flow Target không cần inject rule cho auth: auth của actor trong row (Injection của Auth Provider, hoặc headers/cookies của Manual profile) được áp cho mọi step, sau khi identity đã capture bị loại khỏi request lưu sẵn.

## Kiểm thử một request ở giữa flow

Mục tiêu: chạy Open form > Prepare > Confirm dưới danh nghĩa Bob với tài khoản của Alice, đánh giá Confirm, không gửi Read status.

1. **Access Testing > Flow Targets**, chuột phải > **Add flow target…**.
2. **Flow**: `Account action`. **Target step**: `Confirm`. Dialog chọn sẵn step enabled cuối, nên hãy đổi lại.
3. **OK**. Target được lưu với run mode `STOP_AT_STEP`.
4. Chọn target và đọc **Executed Steps Preview**:

   ```text
   Run mode: STOP_AT_STEP
     Open form  GET /account/action-form
     Prepare  POST /account/prepare
   * Confirm  POST /account/confirm
   ```

   `*` đánh dấu step được đánh giá. Step disabled không được liệt kê và không bao giờ chạy.
5. Chuột phải target > **Add as Matrix row…**: **Target auth** `Bob`, **Data profile** `Alice account`, **Expected** `DENY`. Row được tạo ở trạng thái disabled.
6. Trong **Matrix**, double-click row mới và kiểm tra **Target type** = `FLOW_TARGET`, **Flow target** = snapshot này.
7. Để **Setup** mode `NONE`: step 1–2 đã chạy như một phần của Flow Target.
8. Dry run, rồi chạy live một row baseline Alice/ALLOW, sau đó row Bob.

Một lần chạy live diễn ra như sau:

```text
bảo đảm auth của Bob (login/refresh nếu cần)
> step 1 bằng Bob > extract processorId
> step 2 bằng Bob, accountId lấy từ "Alice account" > extract transactionId
> step 3 bằng Bob > đánh giá response này theo Expected / Evaluation Profile
> post-check, teardown (nếu có cấu hình)
```

Đổi Data Profile không bao giờ đổi actor của các step prefix. Nếu Prepare tạo object mới dưới danh nghĩa Bob, row có thể đang kiểm thử object mới của chính Bob chứ không phải của Alice; hãy kiểm tra endpoint thực sự làm gì.

## Run mode

| Run mode | Request được gửi | Response được đánh giá |
| --- | --- | --- |
| `STOP_AT_STEP` | Các step enabled từ đầu đến hết target step | Target step |
| `FULL_FLOW_EVALUATE_STEP` | Tất cả step enabled | Vẫn là target step, không phải response cuối |

Để đổi target đã có, chuột phải > **Edit…** và đổi **Run mode** (hoặc **Target step**). Thao tác này sửa trên cùng snapshot; nó không nạp lại flow nguồn.

Với `FULL_FLOW_EVALUATE_STEP`, lỗi mạng ở một step sau target được ghi thành warning và verdict của target vẫn giữ nguyên. 200 từ Read status không biến Confirm thành ALLOW. Muốn chứng minh trạng thái sau Confirm, dùng post-check có assertion ([Access Testing Advanced](VI-Access-Testing-Advanced)).

Không có mode "chỉ gửi target step". Muốn gửi riêng Confirm, biến nó thành Template và cấp giá trị bằng setup flow, hoặc snapshot một flow nhỏ hơn.

## Tạo row cho nhiều step cùng lúc

**Flow Targets > Create Matrix rows from flow…**:

1. Chọn **Flow**, **Target auth** và **Data profile**.
2. Đặt **Default expected** và **Default run mode**, rồi **Apply Defaults** để chép chúng vào mọi dòng step. Chỉ đổi default thì các dòng đã liệt kê chưa đổi.
3. Dùng **Select All** / **Clear**, rồi tick **Use** ở các step cần kiểm thử.
4. Chỉnh **Expected** và **Run Mode** cho từng step trong bảng (cột Use, Step, Method, Path, Expected, Run Mode).
5. **OK**. Mỗi step được tick tạo một Flow Target và một row disabled; bản trùng bị bỏ qua.

Mỗi row chạy độc lập. Tick Prepare và Confirm với `STOP_AT_STEP` cho ra:

| Row | Request |
| --- | --- |
| Prepare | Open form > Prepare |
| Confirm | Open form > Prepare > Confirm |

Tổng cộng Prepare được gửi hai lần, nên token một lần và object consumable được tạo lại cho mỗi row.

Để phủ cả Alice và Bob, chạy dialog một lần cho mỗi actor, hoặc **Duplicate** row rồi sửa **Target auth**, **Data profile** và **Expected** có chủ đích.

## Prefix bằng Alice, target bằng Bob

Mọi step của Flow Target đều chạy bằng **Target auth** của row. Không có actor riêng cho từng step. Để Alice tạo object rồi Bob thao tác trên nó:

1. Tạo flow Flowise nhỏ `Prepare Alice object` tạo object và extract ID vào `scenario.transactionId`.
2. Biến hành động cần test thành Template (`/api/transactions/{{scenario.transactionId}}/confirm`) hoặc một Flow Target nhỏ chỉ dùng `scenario.transactionId`.
3. Trên Matrix row: **Target auth** `Bob`, **Data profile** `Alice account`, **Setup** mode `RUN_SETUP_FLOW`, **Setup flow** `Prepare Alice object`, **Auth binding** `DATA_OWNER`, **Scenario policy** `FRESH_PER_TEST`.

Chi tiết và ví dụ đầy đủ ở [Access Testing Advanced](VI-Access-Testing-Advanced).

Giá trị gắn với session (processor ID, CSRF token) phải đến từ actor gửi request. Đừng tạo chúng trong setup của Alice rồi gửi kèm cookie của Bob. Để prefix của Flow Target Bob tự lấy, và chỉ truyền ID object của Alice qua `scenario.*`.

## Snapshot và target stale

Flow Target là bản copy của flow tại thời điểm tạo. Sửa Flowise sau đó không cập nhật nó.

- Các cột của bảng: **Name**, **Source Flow**, **Target Step**, **Run Mode**, **Steps** (số step enabled tính đến target), **Snapshot**, **Enabled**.
- **Snapshot** = `Stale` khi flow nguồn đã thay đổi kể từ lúc snapshot; preview khi đó bắt đầu bằng `Warning: source flow has changed since this snapshot was created.`
- **Snapshot** = `Current` không chứng minh ID hay token đã capture còn hợp lệ.

Sau khi sửa flow nguồn:

1. Tạo snapshot mới (**Add flow target…** hoặc **Create Matrix rows from flow…**).
2. Muốn giữ row cũ cùng setup/post-check/teardown của nó, double-click row trong **Matrix** và chọn snapshot mới ở **Flow target**.
3. **Validate Project** và dry run lại.
4. Xóa snapshot cũ khi không còn row nào dùng.

## Dry run và biến do extractor tạo

Dry run render mọi step nhưng không gửi gì, nên không có response để extract `processorId` hay `transactionId`. Các step sau có thể hiện giá trị chưa resolve hoặc diagnostic trong warnings. Hãy xem dry run là bước kiểm tra cấu trúc, binding actor/data và placeholder, không phải bằng chứng flow chạy được. Chạy live một row baseline để xác nhận giá trị được truyền đúng giữa các step trước khi chạy nhiều row.

Dry run không login hay refresh actor không phải Manual; nó render bằng state đang cache và thêm một warning.

## Runner của Flow Target làm gì và không làm gì

Runner của Access Testing tách riêng với engine Flowise. Với mỗi step enabled, nó:

1. loại bỏ identity đã capture khỏi request lưu sẵn,
2. áp inject rule của step (rule thiếu biến bị bỏ qua kèm diagnostic; step vẫn được gửi),
3. áp auth của actor (provider injection, hoặc headers/cookies Manual),
4. gửi theo send mode override của step (nếu không có thì theo Project mode),
5. chạy extract rule của step để cấp dữ liệu cho step sau.

Nó không chạy condition/action của Flowise (retry, sleep, break, trigger flow), precondition hay auto-trigger rule. Hãy dùng flow tuyến tính.

Target auth retry (refresh/login rồi gửi lại khi target khớp failure rule của provider) chỉ áp dụng cho row Template. Với Flow Target, lần chạy thêm warning "Target auth failure detected on flow target; full-flow auth retry is not supported in V1" và giữ nguyên kết quả.

Evaluation Profile của row chỉ áp dụng cho target step.

## Giới hạn và lưu ý

- Dialog thêm target mặc định chọn step enabled cuối. Luôn kiểm tra dấu `*` trong **Executed Steps Preview**.
- **Add Flow Last Step as Matrix Target** luôn nhắm step enabled cuối.
- **Run race…** không hỗ trợ row Flow Target.
- **Run Context…** của Flowise từ chối actor và Data Profile khác owner; Access Matrix cho phép vì đó chính là bài test. Đừng dùng Flowise để mô phỏng row truy cập chéo.
- Results hiện request và response của target step. Evidence từng step nằm trong evidence đã lưu và finding draft; **Results** không có viewer theo từng step.
- Số **Overrides** trong preview là số injection override lưu kèm snapshot.

## Xem thêm

- [Access Testing Overview](VI-Access-Testing-Overview)
- [Access Testing Matrix and Results](VI-Access-Testing-Matrix-and-Results)
- [Access Testing Advanced](VI-Access-Testing-Advanced)
- [Flowise Flows and Steps](VI-Flowise-Flows-and-Steps)
- [Flowise Extract and Inject](VI-Flowise-Extract-and-Inject)
