[English](Troubleshooting) · **Tiếng Việt**

# Xử lý sự cố

Bảng tra từ hiện tượng tới cách sửa cho mọi tính năng của Corestra. Bắt đầu từ tab **Errors** của Corestra (hoặc log của extension trong Burp), tìm hiện tượng trong phần của tính năng tương ứng, rồi theo link để xem cách cấu hình đầy đủ.

## Bắt đầu từ tab Errors

Mở **Corestra > Errors**. Tab này gom lỗi runtime của mọi tính năng vào một bảng: lần chạy Flowise, Manual Testing và flow auth/setup thất bại, request Auto Trigger bị dừng, sự cố của Session Handler, lỗi gửi lại của Global Retry, lỗi probe của Watch, phím tắt bị Burp từ chối và dữ liệu đã lưu không đọc được. Lọc theo **Area** hoặc ô **Search**, rồi chọn một dòng để đọc toàn văn thông báo. Thông báo gọi flow, step, profile và provider bằng tên, không bao giờ hiện ID nội bộ. Xem [Log](VI-Log).

Các thông báo này vẫn được ghi vào log extension của Burp như trước; log đó còn chứa cả lỗi khi load.

## Đọc log của extension

1. Trong Burp mở **Extensions > Installed** và chọn **Corestra**.
2. Khung bên dưới có hai tab:
   - **Output**: dòng phiên bản in ra khi load (`Corestra 0.3.3`, hoặc `Corestra dev` với bản build local) và thông báo cập nhật.
   - **Errors**: mọi thứ Corestra báo khi xử lý traffic thật, cùng lỗi khi load (stack trace Java). Đây là output lỗi của Burp, không phải tab **Errors** của Corestra.
3. Các thông báo cần chú ý trong **Errors**:

| Thông báo bắt đầu bằng | Nguồn | Ý nghĩa |
|---|---|---|
| `Corestra stopped request:` | Session Handler | Một request thật bị drop thay vì gửi đi với session sai hoặc thiếu. Phần còn lại của dòng nêu lý do. |
| `Corestra:` | Session Handler | Các chẩn đoán khác của Session Handler, ví dụ kết quả login lại. |
| `Auto-trigger stopped [flow / step] [messageId=...]:` | Auto Trigger | Một trigger không hoàn tất; request thật có thể đã bị drop. |
| `[Corestra] Trigger stopped:` / `[SESSION_BINDING_ABORTED]` | Auto Trigger có ràng buộc session | Session đã pin bị thiếu, bị đổi, hoặc destination không được phép. |
| `Corestra retry [profile]:` | Global Retry | Retry rule đã làm gì: rule nào khớp, response có được thay hay không. |
| `Corestra: Burp did not register hotkey ...` / `Corestra: could not register hotkey ...` | Phím tắt | Burp từ chối một phím tắt, thường do trùng phím tắt khác. |

Lần chạy flow khởi động từ UI báo kết quả trên toolbar Flowise (bấm trạng thái của lần chạy lỗi để chọn step lỗi), trên các dòng step và trong **Flow Log**, không ghi vào log của extension; lần chạy thất bại cũng được liệt kê trong tab **Errors** của Corestra. Muốn xem response gần nhất của một step mà không rời editor, chọn **Last run** phía trên response editor. Tóm tắt lỗi dài bị cắt trong panel; rê chuột lên để xem toàn bộ.

## Cài đặt, phím tắt và UI

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| Burp không load được JAR | Sai file hoặc Java cũ | Load `Corestra.jar` từ release hoặc `target/corestra-0.1.0-SNAPSHOT-all.jar` (JAR shaded `-all`). Build bằng Java 21. Dùng bản Burp mới. |
| Extension load nhưng không có tab **Corestra** | Exception khi khởi động | Đọc **Errors**; báo lại stack trace. |
| Không thấy banner cập nhật dù đã có bản mới | Kiểm tra cập nhật đang tắt (mặc định) hoặc không truy cập được GitHub | Tick **Project > Check for Corestra updates on startup** rồi load lại extension. Việc kiểm tra chỉ gửi một request và không retry. |
| Phím tắt không phản hồi | Ô để trống (đã tắt), Burp từ chối tổ hợp, hoặc Ctrl+Alt hoạt động như AltGr trên layout bàn phím của bạn | Kiểm tra **Project > Hotkeys:** và **Errors**; chọn tổ hợp khác rồi bấm **Apply**. |
| Toast `Corestra: select a request first` | Chưa chọn request khi bấm **Ctrl+Alt+F** / **Ctrl+Alt+J** | Chọn một hoặc nhiều request rồi bấm phím tắt. |
| Toast `Corestra: focus an editable request editor (e.g. Repeater)` hoặc `Corestra: this editor is read-only` | **Ctrl+Alt+H** / **Ctrl+Alt+S** chỉ chạy trong request editor sửa được | Bấm vào trong một request Repeater trước. |
| Toast `Corestra: no session headers configured...` | Chưa có header chọn session nào | Bật **Send with session**, hoặc cho một Session profile điều kiện scope HEADER với giá trị cố định như `^Alice$`. Xem [Chọn session](VI-Choosing-a-Session). |
| Toast `Corestra: no Session Handler profiles yet` | **Select session** không có gì để chọn | Tạo một Session Handler profile trước. |
| Mọi flow (hoặc profile) biến mất sau khi mở project | Không đọc được tài liệu đã lưu; Corestra chuyển nó sang bản phục hồi và bắt đầu rỗng thay vì ghi đè | Đừng bấm **Clean Burp Project Data** (nó xóa cả bản phục hồi). Khôi phục từ bản export project gần nhất, giữ một bản sao file Burp project và báo lỗi. Dung lượng ở **Danger Zone** vẫn tính cả bản phục hồi. |

## Flow của Flowise

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| Inject rule bị bỏ qua, request gửi với giá trị cũ | Biến chưa được tạo: extractor bị tắt, sai tên, hoặc chỉ chạy một step | So **Target variable** của extract rule với key của inject rule. **Run Step** không chạy các step trước; cung cấp giá trị trong **Run Context…** hoặc chạy cả flow. |
| Extractor không tìm thấy gì | Sai **Source side**, regex tìm sai phần, sai JSON selector | Dùng **Test extraction** / **Test regex** trên message đã capture. Với regex chọn BODY, HEADERS hoặc FULL_MESSAGE. Bấm **Ctrl+Space** trong **Selector** để chọn JSON path có thật. |
| Header thành `Bearer Bearer ...` | Token đã chứa prefix và template lại thêm lần nữa | Bỏ prefix trong template, hoặc thêm transform `stripPrefix:Bearer ` khi extract. |
| Không retry khi timeout | Condition kiểm tra HTTP status, nhưng timeout thì không có response | Dùng `FAILURE_TYPE IN TIMEOUT,CONNECTION_ERROR,CONNECTION_REFUSED,NO_RESPONSE,TRANSPORT_ERROR` hoặc `EXECUTION_FAILURE EQUALS true`. `RESPONSE_STATUS EQUALS 0` không bao giờ khớp. Kết hợp với condition 403/429 bằng **Match = ANY**. |
| Retry hoặc sleep bị bỏ qua trong Manual Testing | **Run selected** không chạy rule If/Then | Dùng **Run from here** hoặc **Run all**. |
| Flow dừng trước khi gửi dù có retry rule | Thiếu input bắt buộc, bị hủy và lỗi ràng buộc session làm dừng flow trước khi xét condition | Sửa input hoặc session; retry không vượt qua được các kiểm tra này. |
| Flow vẫn lỗi sau khi retry | Hết giới hạn retry (0 tới 10, mặc định 1) | Log nêu HTTP status hoặc loại lỗi cuối cùng; kiểm tra endpoint có thật sự phục hồi không. |

Chi tiết: [Flowise: Extract và Inject](VI-Flowise-Extract-and-Inject), [Flowise: Condition và lỗi](VI-Flowise-Conditions-and-Errors).

## Send mode Proxy Pipeline

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| Mọi request Corestra gửi đều lỗi connection refused | Không có Burp Proxy listener tại **Project > Proxy host:** / **Port:** | Khởi động listener hoặc sửa host/port (mặc định `127.0.0.1:8080`). |
| `proxy CONNECT failed with status ...` hoặc `invalid proxy CONNECT status` | Đã tới listener nhưng tunnel HTTPS bị từ chối (upstream proxy, cấu hình listener) | Kiểm tra cấu hình listener và upstream proxy của Burp. |
| `TLS handshake after proxy CONNECT failed` | TLS qua Burp thất bại sau khi tunnel đã mở | Kiểm tra TLS của target và cài đặt TLS của Burp; thử **Standard** cho step đó bằng **Send via**. |
| Chỉ timeout khi dùng Proxy Pipeline | Giới hạn 10 giây kết nối / 30 giây đọc | Kiểm tra listener không bị Intercept giữ lại; dùng **Standard** cho endpoint chậm. |

Xem [Cài đặt project và phím tắt](VI-Project-Settings-and-Hotkeys).

## Authentication và Auth Provider

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| Dropdown chọn flow của Auth Provider trống | Chưa tạo flow, hoặc provider trỏ tới flow đã xóa | Tạo flow trong Flowise trước rồi mở lại editor của provider; flow đã xóa hiện như một lựa chọn bị thiếu để bạn thay. |
| Auth Provider mới không có login flow thì không lưu được | Bắt buộc có login flow trừ khi **Fallback** là **Manual only** | Đặt **Flows > Fallback** thành **Manual only** và để **Failure & retry** ở **No retry**, hoặc chọn một login flow. |
| Login chạy trước mọi request | Chưa extract thời hạn và Auth State TTL bằng `0` | Extract thời hạn hoặc đặt TTL. |
| Alice gửi token của Bob | Row chọn sai Auth Profile, dùng chung credential, hoặc token bị hardcode trong template | Kiểm tra profile được chọn, tách credential cho từng profile, thay giá trị cố định bằng `{{auth.*}}`. |
| Cookie không được inject | Selector của target COOKIE phải là tên cookie; key `auth.*` không tồn tại sau login | Kiểm tra selector và các key provider extract được. |
| Refresh thành công nhưng target vẫn 401 | Refresh flow không extract token mới, hoặc injection đọc key khác | Cho refresh flow extract vào đúng key mà injection rule đọc. |
| 403 làm login lại | Failure rule khớp 403 | Bỏ 403 khỏi failure rule nếu 403 là từ chối phân quyền hợp lệ. |
| Không bao giờ retry auth | Provider kiểu manual, failure rule không khớp, hoặc thiếu/tắt login/refresh flow | Dùng provider không phải manual, khớp đúng response lỗi thật, chọn và bật các flow. |
| Báo login thành công nhưng session chưa đăng nhập | Success rule chỉ kiểm tra status 200 | Dùng dấu hiệu ổn định của trang đã đăng nhập, hoặc một validate flow. |

Chi tiết: [Authentication](VI-Authentication), [Công thức xác thực](VI-Auth-Recipes).

## Session Handler

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| Không inject gì vào traffic thật | Profile đang tắt (profile tạo kèm Auth Profile mới mặc định tắt), scope không khớp, hoặc tool type không được phép | Bật profile, kiểm tra bản tóm tắt scope, kiểm tra tool của rule. |
| Scope rule mới không bao giờ khớp | Rule mới bắt đầu với HOST regex `(?!)`, không khớp gì | Sửa điều kiện HOST của rule. |
| Sửa scope không có tác dụng | Chưa lưu: thanh dưới cùng của Session Handler nhắc traffic live vẫn dùng bản đã lưu | Bấm **Save** (Ctrl+S); regex sai hoặc HEADER thiếu selector sẽ được đánh dấu. |
| Bảng custom scope bị bỏ qua | Profile dùng chế độ **BURP_TARGET_SCOPE** | Chuyển sang custom scope, hoặc thêm host vào target scope của Burp. |
| Inject session của sai actor | Nhiều profile cùng khớp; profile đầu tiên được chọn. **General** cũng có thể khớp | Thu hẹp scope, kiểm tra thứ tự profile và profile General; chọn actor cho từng request ([Chọn session](VI-Choosing-a-Session)). |
| Không login lại khi ứng dụng trả 401 | Chưa cấu hình điều kiện "mất session" | Linked: bật failure rule của provider và Target Retry Policy. Standalone: đặt **Re-login on status** / **Re-login if body contains**. |
| Login lại ngừng một lúc | Login thất bại sẽ chờ lùi dần (30 giây tới 5 phút); 5 lần liên tiếp thì login tự động tạm dừng | Sửa login flow; đọc pill trong view **Sessions**, rồi bấm **Retry now**. |
| Burp nhận `503` với `Corestra: session '…' not ready` | Session không dùng được (login lỗi, đang backoff mà session đã hết hạn, injection rule thiếu giá trị) và chính sách là **Corestra response** | Sửa login (xem Log), hoặc đặt **When the session is not ready** thành **Drop** / **Send anyway** ở trang **Live traffic** của provider. |
| Burp nhận `503` `no session for X-Corestra-User: …`, hoặc lần chạy Flowise hay Manual Testing báo lỗi này | Profile của user được ghi tên đang tắt, không nhận tool đó, hoặc không tồn tại; user đã ghi tên không bao giờ rơi về General | Bật profile (view **Sessions** có nút **Enable**), mở rộng **Requests from**, hoặc sửa hay xoá header. |
| Không rõ profile nào đã xử lý một request | Nhiều profile, có bind, có màu PwnFox | Mở **Sessions › Why this session**: lý do, rule đã áp và không áp, request đã gửi. |
| Container PwnFox không nhận session ở một số site | Màu chỉ áp trong target scope của Burp hoặc theo điều kiện không phải header của chính profile | Thêm host vào target scope của Burp hoặc vào scope của profile. |
| Request bị gửi hai lần | Login lại sẽ gửi lại request lỗi một lần | Dùng `NO_RETRY` (linked) hoặc bỏ chọn **Resend the failed request once** (standalone) với thao tác không idempotent. |
| CSRF token bị từ chối dù đã bật **Keep CSRF tokens fresh** | Chưa nhận token nào trên host đó từ lần login gần nhất, tên field không có trong **Token fields**, hoặc token dùng một lần đã được gửi | Đọc Log hoặc **Sessions › Why this session**, thêm tên, mở lại trang bằng session này rồi gửi. Xem [CSRF token](VI-Session-Handler#csrf-token). |
| Giá trị bạn tự đặt trong field CSRF, hoặc payload của Intruder, không phải giá trị được gửi | **Keep CSRF tokens fresh** thay nó bằng token hợp lệ; khi đó response có `X-Corestra-Csrf: replaced …` | Thêm header `X-Corestra-Csrf: keep` vào request. Xem [Tự đặt giá trị CSRF](VI-Session-Handler#tự-đặt-giá-trị-csrf). |
| Request dừng với thông báo lấy lại session | Một JWT trong session mà không flow nào làm mới được đã qua `exp` | Đăng nhập bằng trình duyệt rồi [lấy session lại](VI-Authentication#lấy-session-từ-một-request-của-browser). |
| Xác thực lại theo lịch có vẻ trễ | Worker bận hoặc đang backoff sau lỗi | Xem **Project > Scheduler Jobs**: **State**, **Next run (estimated)**, **Last result**. |

Chi tiết: [Session Handler](VI-Session-Handler).

## Auto Trigger

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| Burp báo request thật bị aborted | Một step prerequisite thất bại, hoặc chuẩn bị session thất bại trước khi gửi | Đọc dòng `Auto-trigger stopped` trong **Errors**. Các request prerequisite đã gửi không được hoàn tác. |
| `[SESSION_BINDING_ABORTED]` | Session đã pin bị thiếu, bị login/refresh đổi giữa chừng, hoặc origin của destination không được phép | Bắt đầu lần chạy mới sau khi xác thực lại; ưu tiên keep-alive với ứng dụng có page ID gắn theo session. |
| Target thật bị timeout mà không retry | Corestra không gửi lại request thật của Scanner hay extension khác | Retry chỉ áp dụng cho step prerequisite và downstream. |
| Thiếu `auth.*` / `credentials.*` / `data.*` trong flow được trigger | Ràng buộc session không tự cung cấp các biến này | Cung cấp qua Auth Profile / Data Profile của trigger hoặc một extractor phía trước. |

Chi tiết: [Auto Trigger](VI-Auto-Trigger).

## Global Retry

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| Timeout hoặc kết nối bị ngắt không được retry | Không có response nào tới response handler của Burp | Global Retry không hỗ trợ; dùng condition của flow cho request do Corestra gửi. |
| Scanner báo nhầm ở các check dựa trên thời gian | Thời gian chờ retry cộng vào thời gian response Scanner đo | Không đưa SCANNER vào tool của profile trừ khi chấp nhận rủi ro này. |
| Một POST bị thực thi hai lần | Retry method không idempotent khi gặp `5xx` | Giới hạn method của profile, hoặc chỉ retry với `429`. |

Chi tiết: [Global Retry](VI-Global-Retry).

## Access Testing

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| Dry Run báo biến chưa resolve | Sai chính tả placeholder hoặc scope, profile thiếu key, setup chưa tạo `scenario.*`, hoặc chưa có `auth.*` trong cache | Kiểm tra chính tả; xác nhận Auth và Data Profile có đủ key; chạy auth thật một lần. Dry Run không gửi prerequisite. |
| `data.data.accountId` hoặc thiếu `data.accountId` | Key trong Data Profile có kèm tiền tố | Đặt key là `accountId`, không có `data.`. |
| Đổi Data Profile nhưng URL vẫn là ID cũ | Request chưa có placeholder `{{data.*}}` hay inject rule | Tham số hóa template (Templates > Insights có thể đề xuất). |
| Đánh giá sai request trong flow | Target step của snapshot | Kiểm tra target step của Flow Target; tránh shortcut Last Step khi đích nằm ở giữa. |
| Flow gốc đã đổi nhưng lần chạy vẫn dùng request cũ | Snapshot của Flow Target đã cũ (stale) | Tạo snapshot mới và chọn nó trong Matrix row. |
| 401/302 được coi là DENY đúng | Auth của actor không hợp lệ chứ không phải bị từ chối | Kiểm tra session của actor; token hết hạn không chứng minh phân quyền đúng. Response vẫn khớp failure rule của provider được đánh dấu `REVIEW` "Actor session invalid". |
| Row `SKIPPED` với lý do "failed the pre-run check" | Actor không login được hoặc trượt whoami/validate trước khi chạy plan | Sửa login của actor, hoặc thử bằng **Check now as** ở **Check > Whoami** của provider. |
| Burp bật "Authentication required" và lần chạy, Shadow replay hoặc login lại đứng yên | Response `401` kèm `WWW-Authenticate: Basic`/`NTLM`/`Negotiate` làm Burp hỏi platform credential; luồng gửi chờ tới khi đóng hộp thoại | Trước khi gửi lại dưới actor khác (nhất là Anonymous), bỏ tick **Burp > Settings > Network > HTTP > Platform authentication > Prompt for credentials on platform authentication failure**, hoặc chọn không hỏi lại cho host đó. |
| 200 bị báo SUSPICIOUS, hoặc ALLOW/DENY bất ngờ | Ứng dụng trả từ chối nghiệp vụ bằng HTTP 200 | Cấu hình Evaluation Profile theo body từ chối của ứng dụng; thêm post-check cho thao tác thay đổi trạng thái. |
| **Run selected** chạy cả row đang disabled | **Enabled** chỉ lọc cho **Start plan** | Đừng chọn những row bạn không muốn chạy. |
| Setup DATA_OWNER không chọn được actor | Data Profile chưa có Owner Auth Profile | Đặt owner cho Data Profile. |
| Template import trông sai | Sai scheme/host/base path mặc định, `$ref` ra file ngoài, biến host của Postman không có giá trị, server của operation nằm ở host khác (bị bỏ qua), script không hỗ trợ | Xem cảnh báo khi import và sửa defaults. |

Chi tiết: [Tổng quan Access Testing](VI-Access-Testing-Overview), [Access Testing: Flow Target](VI-Access-Testing-Flow-Targets), [Access Testing: Matrix và kết quả](VI-Access-Testing-Matrix-and-Results).

## Dữ liệu project và export

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| Project vừa import không login được | File từ bản trước v0.53.0, khi secret còn bị che (`<redacted>`) | Nhập lại credential và secret tĩnh. |
| Import thay đổi nhiều hơn mong đợi | Một phần được đặt **Replace** trong màn hình xem trước | Bấm **Undo last import** ở trang Import / Export. |
| Dữ liệu nằm trong **Danger Zone › Recovered data** | Corestra không đọc được một tài liệu đã lưu (ví dụ do bản mới hơn ghi) và đã chuyển nó sang chỗ riêng | Chuột phải → **Restore…** (màn hình xem trước import) hoặc **Export to file…**. |
| File export đã chia sẻ có chứa token | Export ghi nguyên mọi giá trị | Xoá secret khỏi file trước khi chia sẻ; thay các token đã lộ. |
| `Proxy port must be a number from 1 to 65535.` | Port không hợp lệ trong **HTTP send mode** | Nhập port hợp lệ; giá trị cũ được khôi phục. |
| File Burp project lớn nhưng dữ liệu Corestra nhỏ | History và dữ liệu Logger của Burp chiếm phần lớn | Con số ở **Danger Zone** chỉ tính dữ liệu riêng của Corestra. |

## Giới hạn và lưu ý

- Output **Errors** của Burp chỉ nhận thông báo từ các handler xử lý traffic thật và từ việc đăng ký phím tắt; lần chạy khởi động từ UI báo kết quả trong panel riêng và trong tab **Errors** của Corestra.
- Tab **Errors** của Corestra chỉ giữ 2.000 dòng mới nhất trong bộ nhớ và trống lại sau khi extension được load lại; hãy copy những gì cần giữ trước đó.
- Corestra không tự retry hay gửi lại request trừ khi một rule bạn cấu hình yêu cầu (condition của flow, gửi lại sau khi Session Handler login lại, Global Retry).
- Khi sự cố liên quan nhiều tính năng cùng lúc, tắt Auto Trigger, Global Retry và các Session Handler profile thừa, tái hiện với một tính năng, rồi bật lại từng cái.

## Xem thêm

- [Log](VI-Log)
- [Bắt đầu](VI-Getting-Started)
- [Cài đặt project và phím tắt](VI-Project-Settings-and-Hotkeys)
- [Flowise: Condition và lỗi](VI-Flowise-Conditions-and-Errors)
- [Session Handler](VI-Session-Handler)
- [Công thức xác thực](VI-Auth-Recipes)
