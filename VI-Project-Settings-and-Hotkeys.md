[English](Project-Settings-and-Hotkeys) · **Tiếng Việt**

# Cài đặt project và phím tắt

Tab **Project** chứa mọi thứ không thuộc riêng tính năng nào: thông tin project, cách Corestra tự gửi request HTTP, import/export kèm sanitize secret, cài đặt chung của extension (kiểm tra cập nhật và phím tắt), bảng theo dõi scheduler và nút dọn dữ liệu. Dùng khi bắt đầu một đợt đánh giá mới, chia sẻ project, hoặc khi việc gửi request hay lập lịch có gì bất thường.

## Trước khi bắt đầu

Đọc [Bắt đầu](VI-Getting-Started) để nắm các tab và thuật ngữ.

## Tab Project có gì

| Phần | Nội dung | Lưu ở |
|---|---|---|
| **Project Details** | **Name:**, **Owner:**, **Description:**, **Note:**, thời điểm tạo/cập nhật, số flow, step và rule | Burp project |
| **HTTP send mode** | **Standard** / **Proxy Pipeline**, **Proxy host:**, **Port:** | Burp project |
| **Organizer evidence (saved in this project)** | chép request do Flowise và Manual Testing gửi vào Burp Organizer (mặc định bật; xem [Bằng chứng trong Organizer](VI-Organizer-Evidence)) | Burp project |
| **Request throttle** (trang **Sending & evidence**) | **Max concurrent requests per host**, **Minimum delay between requests (ms)** (xem [Request throttle](#request-throttle)) | Burp project |
| **Profile variables** | nơi điền `{{profile.<tên>.<key>}}` trong traffic live: Repeater, Intruder (bật), Proxy (tắt; Burp target scope hoặc danh sách host) (xem [Giá trị và transform](VI-Flowise-Values-and-Transforms)) | Burp project |
| **Import / Export** | **Import Project**, **Export Project**, chế độ **Secrets**, **Import Flow(s)**, **Export Flow(s)**, **Undo last import** | file bạn chọn |
| **Reusable transforms** | **Transform groups…**: chuỗi transform có tên, dùng trong rule bằng `group:NAME` (xem [Giá trị và transform](VI-Flowise-Values-and-Transforms#transform-group)) | dữ liệu project |
| **Extension (saved in Burp, all projects)** | checkbox kiểm tra cập nhật, checkbox **TOTP: wait for a fresh code…** và **Re-authenticate shortly before an extracted JWT expires** (đều bật sẵn), **TOTP clock offset** (số giây cộng vào giờ hệ thống cho mọi mã TOTP, ±3600, mặc định 0), các ô phím tắt, **Apply**, **Defaults** | user settings của Burp |
| **Scheduler Jobs** | theo dõi trực tiếp các job bảo trì của Session Handler | chỉ trong bộ nhớ |
| **Danger Zone** | dung lượng dữ liệu Corestra hiện tại, **Refresh size**, **Recovered data**, **Clean Burp Project Data** | — |

Các ô text được lưu khi bấm Enter hoặc rời khỏi ô.

## Chọn HTTP send mode

Send mode quyết định cách Corestra gửi các request do chính nó tạo (chạy flow, login/refresh/keep-alive, Access Testing, retry, các step prerequisite và downstream của auto-trigger). Nó không thay đổi cách Burp gửi traffic Proxy hay Repeater của bạn.

| Mode | Request đi ra thế nào | Dùng khi |
|---|---|---|
| **Standard** (mặc định) | Qua Montoya HTTP API của Burp, như request của một extension. | Hầu hết mọi trường hợp. |
| **Proxy Pipeline** | Corestra mở socket tới một Burp Proxy listener và gửi request qua đó (HTTPS dùng `CONNECT` rồi TLS qua Burp). | Muốn traffic của Corestra đi qua Burp Proxy: hiện trong Proxy history, qua match/replace rule hay chuỗi upstream proxy, hoặc để các công cụ chỉ theo dõi traffic Proxy nhìn thấy. |

1. Mở **Corestra > Project**.
2. Trong **HTTP send mode**, chọn **Standard** hoặc **Proxy Pipeline**.
3. Với Proxy Pipeline, đặt **Proxy host:** và **Port:** trỏ tới một listener đang chạy trong **Proxy > Proxy settings** của Burp (mặc định `127.0.0.1` và `8080`). Bấm Enter hoặc rời ô để lưu.

Proxy host và port vẫn sửa được ngay cả khi ở mode Standard, vì từng step có thể ghi đè mode: trong Flowise chọn step rồi dùng **Send via** (**Use Project settings**, **Standard**, **Proxy Pipeline**). Step đặt Proxy Pipeline luôn dùng host và port ở tab này. Xem [Flowise: Flow và Step](VI-Flowise-Flows-and-Steps).

Timeout của Proxy Pipeline: 10 giây để kết nối tới listener, 30 giây để đọc.

## Request throttle

**Project > Sending & evidence > Request throttle** giới hạn request theo host đích, để không dồn dập vào target có rate limit hay WAF:

- **Max concurrent requests per host** và **Minimum delay between requests (ms)** (khoảng cách tối thiểu giữa hai lần bắt đầu gửi tới cùng host). `0` = không giới hạn; mặc định cả hai tắt.
- Áp dụng cho row Access Testing (target, post-check, teardown; setup flow không tính), race và lần gửi của Manual Testing. Flowise, auth/login flow và traffic Burp live không bị giới hạn.
- Race chỉ giữ giới hạn concurrent, không bao giờ dùng delay; race có nhiều worker hơn giới hạn sẽ không gửi được thành một batch single-packet và ghi rõ trong warning.
- **Start Plan** có **Throttle this run differently** để đặt giới hạn riêng cho một plan. Khi có request đang chờ, thanh chạy của Matrix và dòng trạng thái Manual Testing hiện **throttled: N waiting**.

## Export project

1. Mở **Corestra > Project**.
2. Chọn chế độ **Secrets** cạnh **Export Project** (mặc định *Sanitized export*). Chế độ này áp dụng cho mọi phần của file project: flow, manual draft, Authentication, Access Testing, Session Handler profile và watch.
3. Bấm **Export Project**. Với `FULL_EXPORT` bạn phải xác nhận một cảnh báo trước.
4. Chọn tên file (mặc định là tên project, hoặc `corestra-project.json`) và lưu. File được ghi ra file tạm trước rồi mới chuyển vào chỗ, nên ghi lỗi giữa chừng không để lại file dở.

| Mode | Secret được xử lý thế nào | Dùng cho |
|---|---|---|
| *Sanitized export* (`SANITIZED_EXPORT`) | Giá trị secret thay bằng `<redacted>`. | Chia sẻ với đồng đội hoặc đính kèm ticket (mặc định). |
| *Exclude secrets* (`EXCLUDE_SECRETS`) | Giá trị secret bị xóa (để trống), auth state và giá trị session state bị bỏ. | Chia sẻ khung cấu hình không còn dấu vết secret. |
| *Full export* (`FULL_EXPORT`) | Giữ nguyên mọi thứ, gồm token, cookie, credential và ID đối tượng. | Bản backup của riêng bạn ở nơi lưu trữ tin cậy. |
| `ENCRYPTED_EXPORT` | Chưa triển khai; không có trong UI. | — |

Ở cả hai chế độ sanitize, Corestra:

- redact credential, auth state đã cache, giá trị session state và các key nhạy cảm của Data Profile;
- redact `Authorization`, `Cookie` và các header có tên nhạy cảm khác, JWT, và các trường inline như `access_token`, `refresh_token`, `csrf_token`, `session_id`, `api_key`, `client_secret`, `password`, `device_id`, `card_number` trong request đã lưu (path, header và body của flow step, manual draft và watch probe);
- redact giá trị hardcode trong inject rule và injection rule của Session Handler, secret TOTP và các key có tên OTP;
- bỏ response đã capture gần nhất của mọi step, vì response có thể chứa secret bất kỳ;
- giữ các giá trị chỉ gồm placeholder như `Bearer {{auth.accessToken}}`, để project import vào vẫn dùng được sau khi điền lại credential.

Scenario runtime của Access Testing không bao giờ được lưu vào file project.

## Import project

1. Bấm **Import Project** (hoặc **Import Flow(s)**; cả hai đều nhận file project lẫn file chỉ có flow) và chọn file `.json` do Corestra export.
2. Màn hình xem trước mở ra, mỗi phần một dòng: **Flowise flows**, **Manual Testing flows**, **Authentication and Access Testing**, **Session Handler profiles**, **Watches**, **Project settings**, cùng một dòng extras cho dữ liệu như ignore rule và baseline retest của Access.
3. Chọn thao tác cho từng phần và đọc trước kết quả (số mục mới / cập nhật / không đổi / bị xoá):

| Thao tác | Tác dụng |
|---|---|
| **Keep** | Giữ nguyên phần đó. |
| **Merge** | Thêm mục mới, cập nhật mục cùng id (extras được gộp theo từng mục, nên baseline và ignore rule đang có vẫn còn). |
| **Replace** | Các mục trong file thành toàn bộ phần đó. |

4. Bấm import. Không có request nào được gửi.

Chi tiết:

- Phần không có trong file, hoặc không đọc được, hiện lý do và được giữ nguyên; không bao giờ lặng lẽ bị thay bằng giá trị mặc định.
- **Merge** phần Settings giữ send mode, proxy và các công tắc của bạn; gộp transform group, flow group và profile Global Retry theo tên/id. Cài đặt Shadow được import luôn ở trạng thái tắt (xem [Shadow Replay](VI-Shadow-Replay)).
- Giá trị được ghi đúng như trong file. Nếu các mục sắp ghi có giá trị `<redacted>` (file đã sanitize), màn hình xem trước cảnh báo kèm số lượng; nhập lại các giá trị đó trước khi chạy bất cứ thứ gì.
- Flow (Flowise hoặc Manual) trùng id nhưng nội dung khác được thêm thành bản sao với id mới; mọi tham chiếu tới nó trong file đi theo bản sao (action trigger flow, flow group, flow login/refresh/validate của Auth Provider, flow target của Access, flow login của Session Handler). Flow giống hệt thì bỏ qua.
- Không import được khi Access Testing plan hoặc Manual Testing đang gửi request.

**Undo last import** (trang Import / Export): trước khi ghi, Corestra lưu bản sao các phần sắp bị thay đổi. Undo đưa chúng về như trước; thay đổi làm sau đó trong các phần này sẽ mất. Nếu một phần đã lưu không đọc được, Undo từ chối, nêu tên các phần đó và giữ lại bản sao. Nếu ghi lỗi giữa chừng, dữ liệu cũ được ghi lại ngay.

## Chỉ export hoặc import flow

- **Export Flow(s)** mở hộp **Select Flows to Export** (mọi flow được chọn sẵn; flow trùng tên được phân biệt bằng số step và vị trí). File là tài liệu chỉ chứa flow, mặc định tên `flows-export.json`.
- **Import Flow(s)** mở cùng màn hình xem trước như **Import Project**.

Export flow **không được sanitize**: file chứa request đã lưu cùng header và response đã capture gần nhất. Hãy xử lý nó như một bản full export, hoặc dùng **Export Project** với chế độ sanitize để chia sẻ flow.

## Bật hoặc tắt kiểm tra cập nhật

1. Trong **Extension (saved in Burp, all projects)**, tick hoặc bỏ tick **Check for Corestra updates on startup (one request to github.com)**.
2. Cài đặt được lưu ngay vào user settings của Burp (không bao giờ vào dữ liệu project) và có hiệu lực từ lần load extension kế tiếp.

Khi bật, mỗi lần load gửi một request HEAD tới `https://github.com/nquangit/Corestra/releases/latest` (không dùng GitHub API, không retry). Nếu có bản mới hơn, banner hiện phía trên các tab Corestra với **Open release page** và **Dismiss**, đồng thời ghi một dòng vào **Output** của extension. Phiên bản đang cài luôn được in ra **Output** khi load.

## Phím tắt

Phím tắt áp dụng cho toàn Burp và lưu trong user settings của Burp, nên dùng được ở mọi project.

| Ô trên tab Project | Mặc định | Dùng được ở đâu | Tác dụng |
|---|---|---|---|
| **Add to Flowise flow…** | `Ctrl+Alt+F` | Mọi view của Burp có request đang chọn (HTTP history, Logger, site map, Repeater, Intruder, editor) | Mở hộp chọn có tìm kiếm tại con trỏ, liệt kê flow của Flowise (flow đang mở lên đầu) và **New Flowise flow…**. Dùng phím mũi tên và Enter để chọn. Chọn nhiều request thì mỗi request thành một step. |
| **Send to Manual flow…** | `Ctrl+Alt+J` | Như trên | Hộp chọn tương tự cho flow Manual Testing, có **New manual flow…**. |
| **Add session selection header (editor)** | `Ctrl+Alt+H` | Request editor sửa được, ví dụ Repeater | Chèn header chọn session (ví dụ `X-Corestra-User: Alice`) từ các lựa chọn đã cấu hình. |
| **Select session (editor)** | `Ctrl+Alt+S` | Request editor sửa được | Liệt kê Session Handler profile và đặt các header scope để request khớp profile đã chọn. |
| **Copy credential / TOTP (anywhere in Burp)** | `Ctrl+Alt+O` | Mọi cửa sổ Burp: tab bất kỳ, dialog, tab Corestra | Liệt kê mọi credential của Auth Profile (giá trị nguyên văn) và TOTP secret (mã đang chạy); Enter để copy. Xem [Xác thực](VI-Authentication#copy-credential-hoặc-mã-totp-từ-bất-kỳ-đâu). |
| **Insert session variable (editor)** | `Ctrl+Alt+V` | Request editor sửa được | Liệt kê biến của session (`{{auth.*}}`, `{{credentials.*}}`, `{{session.*}}`, `{{totp:...}}`) và chèn biến được chọn tại con trỏ hoặc thay đoạn đang bôi đen. Xem [Chọn session](VI-Choosing-a-Session#template-trong-repeater). |

Hai phím tắt về session được giải thích trong [Chọn session](VI-Choosing-a-Session). Các thao tác này cũng có trong menu chuột phải **Corestra**, mục menu hiển thị kèm phím tắt hiện tại.

### Phím trong tab Corestra

Các phím này dùng khi tab Corestra (hoặc vùng ghi bên dưới) đang được focus, và nằm cùng trang Hotkeys:

| Thao tác | Mặc định | Ở đâu |
|---|---|---|
| **Open command palette** | `Ctrl+Alt+K` | Mọi chỗ trong tab Corestra: chuyển tới tab, flow, profile, trang cài đặt hoặc chạy một thao tác |
| **Collapse / restore detail tabs** | `Ctrl+Alt+D` | Tab chi tiết của Flowise và Manual Testing (đưa cửa sổ pop-out lên trước) |
| **Toggle the extract/inject Highlight view** | `Ctrl+Alt+I` | Editor request/response của Flowise |
| **Save the open extract/inject rule editor** | `Ctrl+S` | Trang sửa rule trong tab Rules của Flowise |
| **Switch manual flow** | `Ctrl+Alt+P` | Manual Testing |
| **Check now** | `F5` | Watch > Console |
| **Show / hide the Watch view** | `Ctrl+Alt+W` | Mọi chỗ trong tab Corestra (thanh icon) |
| **Show / hide the Global Retry view** | `Ctrl+Alt+G` | Mọi chỗ trong tab Corestra (thanh icon) |
| **Show / hide the Log view** | `Ctrl+Alt+N` | Mọi chỗ trong tab Corestra (thanh icon) |
| **Show / hide the Sessions view** | `Ctrl+Alt+U` | Mọi chỗ trong tab Corestra (thanh icon) |
| **Hide / bring back the side drawer** | `Ctrl+Alt+B` | Mọi chỗ trong tab Corestra (giữ nguyên trạng thái drawer) |
| **Save the open editor** | `Ctrl+S` | Drawer Auth Provider / Auth Profile |

### Đổi phím tắt

1. Mở **Corestra > Project > Hotkeys**.
2. Chọn một dòng, nhấn Enter (hoặc double-click) rồi bấm tổ hợp mới; Delete để tắt phím; chuột phải **Reset to default** để trả về mặc định.
3. Thay đổi hợp lệ được lưu ngay và có hiệu lực luôn; thông báo nhỏ có nút **Undo**. Dòng màu đỏ là không hợp lệ và không được lưu (phần còn lại vẫn lưu); **Revert** bỏ các chỉnh sửa lỗi, **All defaults** trả mọi phím về mặc định.

Quy tắc định dạng: một hoặc nhiều modifier trong `Ctrl`, `Alt`, `Shift`, `Meta`, `Cmd` (phím dùng trong tab Corestra cần `Ctrl`, `Alt` hoặc `Meta` trừ khi là `F1`–`F24`), sau đó đúng một phím. Cho phép trùng phím, nên tự kiểm tra hai thao tác dùng cùng chỗ không bị trùng.

Nếu chính Burp từ chối một tổ hợp (ví dụ trùng phím tắt khác), Corestra ghi `Corestra: Burp did not register hotkey ...` vào view [Log](VI-Log) của Corestra (area **Hotkeys**) và vào output **Errors** của extension trong Burp. Hãy chọn tổ hợp khác.

### Phím copy và paste rule

Hai phím cố định dùng trên bảng rule (**Rules** của Flowise và Manual Testing, trang **Shared rules** của Flow settings) và trên danh sách step, chỉ khi một trong các vùng đó đang được focus:

| Phím | Tác dụng |
|---|---|
| `Ctrl+Alt+C` | **Copy rule(s) to clipboard**: copy các rule đang chọn (ở danh sách step là mọi rule của step đang chọn) dưới dạng JSON. |
| `Ctrl+V` | **Paste rules** từ clipboard vào step đang chọn (hoặc vào Flow settings). |

Hai phím này không chỉnh được trên tab Project, và editor của Burp vẫn giữ Ctrl+V của nó. Chi tiết: [Copy rule](VI-Flowise-Extract-and-Inject#copy-rule-sang-step-khác-hoặc-qua-clipboard).

## Theo dõi scheduler job

**Scheduler Jobs** hiển thị các job bảo trì của Session Handler (xác thực lại theo lịch và keep-alive) khi chúng chạy.

Dòng tóm tắt có dạng `Active · Workers: 1 / 4 · Queued: 0 · Handlers: 3` (trạng thái, số worker đang bận và tối đa, số job đang xếp hàng, số job). Các cột:

| Cột | Ý nghĩa |
|---|---|
| **Handler** | Tên session profile. |
| **Actor** | Tên Auth Profile được liên kết, hoặc `Standalone`. |
| **Flow / Mode** | `Authentication` hoặc `Keep-alive`, kèm tên flow (`(deleted flow)` nếu flow không còn). |
| **State** | `Not started`, `Stopped`, `Disabled`, `No auth configured`, `Waiting for schedule`, `Due / waiting for worker`, `Queued`, `Running`, `Retry / backoff`. |
| **Interval** | Chu kỳ của scheduler, tính bằng giây. |
| **Last started**, **Last finished**, **Duration** | Thời gian của lần chạy gần nhất; job đang chạy hiện `... ms (running)`. |
| **Next run (estimated)** | `Due`, hoặc `In N s · time`, đã tính cả backoff sau lỗi. |
| **Last result** | Kết quả của lần chạy gần nhất. |

Bảng chỉ refresh mỗi giây khi tab Project đang hiển thị; ẩn tab không dừng việc lập lịch. Bảng chỉ giữ dữ liệu runtime trong bộ nhớ, không hiển thị HTTP message hay giá trị auth, và không ghi gì vào Burp project. Việc xác thực thủ công hoặc do traffic kích hoạt có thể dời lần chạy tiếp mà không hiện thành một lần chạy của scheduler. Cách cấu hình lịch nằm ở [Session Handler](VI-Session-Handler).

## Xem dung lượng và dọn dữ liệu project

**Danger Zone** hiện `Current Corestra data: <size> in <n> project entries`, được đo ở nền khi mở tab. Bấm **Refresh size** để đo lại. `(partial)` nghĩa là có entry không đọc hoặc không đo được; rê chuột để xem số lượng.

Đây là dung lượng các chuỗi do Corestra lưu (gồm auth checkpoint và bản phục hồi của tài liệu bị hỏng). Đây không phải dung lượng file Burp project và không tính HTTP history hay dữ liệu Logger của Burp, nên con số nhỏ ở đây không giải thích được vì sao file project lớn.

**Recovered data** liệt kê dữ liệu đã lưu mà Corestra không đọc được và đã chuyển sang chỗ riêng thay vì làm mất, ví dụ tài liệu do bản Corestra mới hơn ghi một giá trị mà bản này chưa biết. (*Trường* lạ từ bản mới hơn chỉ bị bỏ qua, kèm cảnh báo trong [Log](VI-Log).) Mỗi loại giữ các bản mới nhất: bản mới nhất và 5 bản cũ hơn. Chuột phải một dòng:

- **Restore…** mở màn hình xem trước import cho phần đó (Keep / Merge / Replace);
- **Export to file…** lưu nguyên văn ra file;
- **Delete** xoá bản sao (không khôi phục được).

Các loại không thuộc phần nào (lane, mark của Manual Testing, checkpoint trạng thái Auth Profile) chỉ xuất ra file hoặc xoá được.

**Clean Burp Project Data** xóa vĩnh viễn, sau khi xác nhận: mọi flow, Manual Testing draft, cấu hình, kết quả và evidence của Authentication và Access Testing, Session Handler profile và state, watch, thông tin project, settings và dữ liệu phục hồi. Hãy export trước nếu cần giữ gì. Phím tắt và cài đặt kiểm tra cập nhật được giữ lại vì chúng nằm trong user settings của Burp.

## Giới hạn và lưu ý

- Chế độ **Secrets** áp dụng cho toàn bộ file project, không chỉ Access Testing.
- **Export Flow(s)** không bao giờ được sanitize và có kèm response đã capture.
- Import ghi giá trị đúng như trong file; file đã sanitize sẽ import cả placeholder `<redacted>`, màn hình xem trước có đếm số lượng.
- Sanitize dựa trên mẫu tên. Secret nằm trong tên trường lạ hoặc văn bản tự do vẫn có thể lọt qua; xem lại file đã sanitize trước khi gửi ra ngoài nhóm.
- Proxy Pipeline cần listener đang chạy. Nếu listener dừng hoặc sai port, mọi request Corestra gửi đều lỗi kết nối (xem [Xử lý sự cố](VI-Troubleshooting)).
- Giá trị **Port:** không hợp lệ (ngoài 1 tới 65535) bị từ chối với hộp **Invalid Project Settings** và giá trị cũ được khôi phục.
- Bộ phím tắt đã lưu mà trở nên không hợp lệ (ví dụ bị sửa tay) sẽ quay về mặc định.

## Xem thêm

- [Bắt đầu](VI-Getting-Started)
- [Chọn session](VI-Choosing-a-Session)
- [Session Handler](VI-Session-Handler)
- [Flowise: Flow và Step](VI-Flowise-Flows-and-Steps)
- [Xử lý sự cố](VI-Troubleshooting)
