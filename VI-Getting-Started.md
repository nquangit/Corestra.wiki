[English](Getting-Started) · **Tiếng Việt**

# Bắt đầu

Corestra là extension Burp Suite để dựng flow HTTP nhiều bước dùng lại được, xử lý session cho toàn project và kiểm thử phân quyền theo actor. Trang này hướng dẫn cài đặt, giới thiệu từng tab, các khái niệm cốt lõi và một flow đầu tiên trong 10 phút.

## Trước khi bắt đầu

- Burp Suite có hỗ trợ extension Montoya. Nên dùng bản mới: extension được build với Montoya API 2026.4.
- Java 21 nếu build từ source (cần thêm Maven).
- Có văn bản cho phép kiểm thử ứng dụng mục tiêu.
- Mỗi đợt đánh giá dùng một file Burp project riêng. Corestra lưu flow, profile, matrix row và kết quả trong Burp project, nên project tạm sẽ mất hết khi đóng Burp.

## Cài file JAR bản release

1. Tải `Corestra.jar` từ release mới nhất trên GitHub. Tên file giống nhau ở mọi release nên link này luôn trỏ tới bản mới nhất: https://github.com/nquangit/Corestra/releases/latest/download/Corestra.jar
2. Trong Burp, mở **Extensions > Installed** rồi bấm **Add**.
3. Đặt **Extension type** là **Java** và chọn `Corestra.jar`.
4. Bấm **Next**, kiểm tra extension load không lỗi.
5. Ở tab **Output** của hộp thoại extension sẽ có dòng kiểu `Corestra 0.3.3` (phiên bản đang cài; bản build local hiện `dev`).
6. Mở tab **Corestra** trên thanh tab chính của Burp.

Mỗi release cũng kèm `SHA256SUMS.txt` cạnh file JAR nếu bạn muốn kiểm tra file tải về.

## Build từ source

```bash
git clone https://github.com/nquangit/Corestra.git
cd Corestra
mvn -q package
```

Load `target/corestra-0.1.0-SNAPSHOT-all.jar` (JAR shaded, không phải JAR thường) theo các bước ở trên. Nếu Burp không nhận JAR, kiểm tra lại đã build bằng Java 21 chưa.

## Cập nhật Corestra

1. Tải `Corestra.jar` mới (hoặc build lại).
2. Trong **Extensions > Installed**, gỡ hoặc unload bản Corestra cũ rồi add JAR mới. Dữ liệu project vẫn nằm trong Burp project và được bản mới load lại.

Corestra có thể báo khi có release mới. Bật **Project > Extension (saved in Burp, all projects) > Check for Corestra updates on startup (one request to github.com)**. Mặc định tắt. Khi bật, mỗi lần load sẽ gửi một request HEAD tới trang latest release trên GitHub; nếu có bản mới hơn, một banner hiện phía trên các tab Corestra với nút **Open release page** và **Dismiss**. Thông báo này cũng được ghi vào **Output**. Xem [Cài đặt project và phím tắt](VI-Project-Settings-and-Hotkeys).

## Các tab của Corestra

Các tab xuất hiện theo thứ tự sau:

| Tab | Làm gì ở đây | Đọc thêm |
|---|---|---|
| **Flowise** | Dựng và chạy flow HTTP nhiều bước: step, extract/inject rule, rule If/Then, auto-trigger rule, aggregation; Highlight view và cửa sổ chi tiết pop-out. | [Flowise: Flow và Step](VI-Flowise-Flows-and-Steps) |
| **Manual Testing** | Sửa các request template độc lập có placeholder `{{variable}}` và chạy thủ công với session đã chọn. | [Manual Testing](VI-Manual-Testing) |
| **Authentication** | **Auth Providers** (cách login, refresh, validate và inject) và **Auth Profiles** (các actor: Alice, Bob, Admin, Anonymous). | [Authentication](VI-Authentication) |
| **Session Handler** | Session profile cho toàn project: inject auth vào traffic Burp theo scope, xác thực lại theo lịch hoặc khi mất session. | [Session Handler](VI-Session-Handler) |
| **Access Testing** | Các tab con **Data Profiles**, **Templates**, **Flow Targets**, **Evaluation Profiles**, **Matrix**, **Results**, **Guide**: dựng và chạy matrix kiểm thử phân quyền. | [Tổng quan Access Testing](VI-Access-Testing-Overview) |
| **Project** | Thông tin project, HTTP send mode, import/export, cài đặt extension và phím tắt, theo dõi scheduler, dọn dữ liệu. | [Cài đặt project và phím tắt](VI-Project-Settings-and-Hotkeys) |

Thanh icon rộng 36 px ở mép phải Corestra, có ở mọi tab, mở các view phụ thành drawer (Flowise còn đặt Target, If/Then, Trigger của step đang chọn ở đây; Manual Testing đặt If/Then và Compare) (xem [Workspace](VI-Workspace#thanh-icon-bên-phải)):

| View | Làm gì ở đây | Đọc thêm |
|---|---|---|
| **Watch** (`Ctrl+Alt+W`) | Kiểm tra trạng thái trước/sau quanh request Repeater (ví dụ số dư sau khi chuyển tiền). | [Watch](VI-Watch) |
| **Global Retry** (`Ctrl+Alt+G`) | Retry response bị rate limit hoặc WAF chặn trên traffic Proxy, Repeater, Intruder và Scanner. | [Global Retry](VI-Global-Retry) |
| **Log** (`Ctrl+Alt+N`) | Lỗi, cảnh báo và những gì Corestra đã làm lúc chạy (có trace id và mức debug), chỉ giữ trong bộ nhớ. | [Log](VI-Log) |
| **Sessions** (`Ctrl+Alt+U`) | Công tắc nhanh cho Session profile, tình trạng login, **Why this session**. | [Session Handler](VI-Session-Handler#thao-tác-nhanh-view-sessions-trên-rail) |
| **Shadow** | Gửi lại request live dưới tên actor khác và so sánh response. | [Shadow Replay](VI-Shadow-Replay) |
| **Getting started** | Ba công thức ngắn, tự đánh dấu khi project đạt tới; tự mở trên project trống. | [Workspace](VI-Workspace#getting-started) |

Corestra cũng thêm menu con **Corestra** vào menu chuột phải trên request của Burp (nằm trong **Extensions** ở các bản Burp mới): **Add to Access Templates**, **Add to Active Flow**, **Add to Corestra Flow**, **Send to Active Manual Flow**, **Send to Manual Testing**, **Test this request as other actors…**, **Take session for** (một request; xem [Authentication](VI-Authentication#lấy-session-từ-một-request-của-browser)), **Open this WebSocket as actors…** (trên request upgrade và message WebSocket), và trong request editor sửa được thì có thêm **Add session selection header** và **Select session**.

## Khái niệm cốt lõi

| Thuật ngữ | Ý nghĩa |
|---|---|
| Flow | Danh sách các step HTTP có tên và thứ tự, Corestra chạy như một khối. |
| Step | Một request đã lưu kèm extract/inject rule, condition và action, error strategy và response đã capture gần nhất. |
| Extract rule | Đọc một giá trị từ request hoặc response (header, cookie, JSON path, regex, body, status code) vào một biến. |
| Inject rule | Ghi một giá trị (static, variable, template hoặc hỏi người dùng) vào request sau (header, cookie, query, form, JSON, thay thế regex, body). |
| Biến (variable) | Giá trị trong execution context của lần chạy, dùng dạng `{{name}}`. Biến có scope mang tiền tố: `{{auth.*}}` (auth state của actor), `{{credentials.*}}` (credential của Auth Profile), `{{data.*}}` (trường của Data Profile), `{{scenario.*}}` (giá trị do setup flow tạo). |
| Auth Provider | Mô tả cách lấy, refresh, validate và inject xác thực: chạy flow nào, thế nào là thành công và thất bại. |
| Auth Profile | Một actor (Alice, Bob, Admin, Anonymous): credential, provider dùng và auth state đã cache. |
| Session profile | Mục trong Session Handler áp auth của một actor vào traffic Burp khớp scope. Profile linked đi theo một Auth Profile; profile standalone tự chạy auth flow riêng. |
| Data Profile | Một đối tượng nghiệp vụ thuộc về một actor (tài khoản, đơn hàng, ví) cung cấp giá trị cho `{{data.*}}`. |
| Access Template | Request đích dùng lại được cho kiểm thử phân quyền. |
| Flow Target | Snapshot đã lưu của một flow, dùng làm đích của một access test. |
| Matrix row | Một test case phân quyền: đích, actor, đối tượng dữ liệu, setup, kết quả mong đợi, post-check và teardown tùy chọn. |
| Evaluation Profile | Quy tắc quyết định response nghĩa là ALLOW hay DENY với ứng dụng của bạn. |
| Send mode | Cách Corestra tự gửi request: **Standard** (Montoya API) hoặc **Proxy Pipeline** (qua một Burp Proxy listener). |

## Flow đầu tiên trong 10 phút

Ví dụ: `app.example.com` có `POST /api/login` trả về `{"token":"..."}` và `GET /api/me` cần `Authorization: Bearer <token>`. Mục tiêu là một flow login rồi gọi `/api/me` bằng token mới.

1. Duyệt ứng dụng qua Burp để cả hai request nằm trong **Proxy > HTTP history**.
2. Chọn cả hai request (login trước), chuột phải, chọn **Corestra > Add to Corestra Flow > New Flowise flow…** và đặt tên flow `Login + me`. Hoặc chọn chúng rồi bấm **Ctrl+Alt+F**, chọn **New Flowise flow…** trong hộp chọn.
   - Khi thêm nhiều request một lúc, Corestra đối chiếu giá trị giữa chúng và có thể tự tạo cặp extract/inject. Hộp thoại tóm tắt cho biết đã áp dụng gì. Nếu đã có, chuyển sang bước 6 và chỉ cần kiểm tra lại rule.
3. Mở **Corestra > Flowise**, chọn tab flow `Login + me` rồi bấm vào step `POST /api/login`.
4. Mở tab **Rules** (cột trái, dưới danh sách step). Trong **Extract Rules**, chuột phải vào danh sách và chọn **Add extract rule**. Điền:
   - **Name:** `token`
   - **Source side:** `RESPONSE`, **Type:** `JSON_PATH`
   - **Selector:** `token` (bấm **Ctrl+Space** để chọn từ response đã capture)
   - **Target variable:** `accessToken`
   - Bấm **Test extraction** để thử trên response đã capture, rồi bấm **Save** (rule mở thành một trang ngay trong tab Rules).
5. Bấm vào step `GET /api/me`. Trong **Inject Rules**, chuột phải và chọn **Add inject rule**:
   - **Name:** `bearer`
   - **Target:** `REQUEST_HEADER`, **Selector:** `Authorization`
   - **Value source:** `TEMPLATE`, **Value template:** `Bearer {{accessToken}}`
   - Bấm **Save**.
6. Bấm **▶ Run flow** trên toolbar Flowise. Corestra gửi login, extract `accessToken`, inject vào `/api/me` rồi gửi.
7. Xem lần chạy trong **Flow Log** và trên các dòng step (status code, thời gian); **◉ Highlight** (Ctrl+Alt+I) cho thấy token được đọc và ghi ở đâu: `/api/me` giờ phải trả 200 với user đã đăng nhập.

Tiếp theo: dùng flow này làm login flow của một Auth Provider để mọi actor dùng lại ([Authentication](VI-Authentication)), hoặc gắn vào traffic thật ([Session Handler](VI-Session-Handler), [Auto Trigger](VI-Auto-Trigger)).

## Quy trình đánh giá đề xuất

Với kiểm thử phân quyền, thứ tự sau giúp tránh phải làm lại:

1. Capture các request quan trọng vào Flowise.
2. Dựng các flow nhỏ, mỗi flow một việc: login, refresh, validate, setup, target, post-check, teardown.
3. Tạo Auth Provider và mỗi actor một Auth Profile trong **Authentication**.
4. Nếu test thủ công, bật một Session Handler profile cho mỗi actor và chọn actor cho từng request ([Chọn session](VI-Choosing-a-Session)).
5. Tạo Data Profile cho các đối tượng mà mỗi actor sở hữu.
6. Chuyển request thành Access Template (chuột phải **Add to Access Templates**, hoặc import OpenAPI/Postman) hoặc Flow Target.
7. Sinh hoặc thêm Matrix row; để disabled cho tới khi đã xem lại.
8. Dry run / render only để kiểm tra biến trước khi gửi gì.
9. Chạy các row đã chọn hoặc cả plan.
10. Xem kết quả, evidence, post-check và finding draft.
11. Export project để backup; file chứa mọi secret ([Cài đặt project và phím tắt](VI-Project-Settings-and-Hotkeys)).

## Lưu ý an toàn

- Chỉ test hệ thống bạn được phép test.
- Dry run trước khi gửi request thật; giữ matrix row được sinh tự động ở trạng thái disabled cho tới khi đọc kỹ.
- Đánh dấu đúng template làm thay đổi trạng thái hoặc tiêu hao tài nguyên, thêm post-check cho các thao tác thay đổi trạng thái bị từ chối, và dùng teardown cho dữ liệu test tự tạo.
- Session Handler, Auto Trigger, Global Retry và Shadow replay tác động lên traffic thật của Burp (kể cả Scanner và Intruder khi được bật). Giới hạn scope hẹp và tắt khi không cần.
- File export chứa nguyên token, cookie và credential. Xoá chúng trước khi chia sẻ file.

## Giới hạn và lưu ý

- Dữ liệu Corestra nằm trong Burp project. Project tạm, hoặc **Project > Danger Zone > Clean Burp Project Data**, sẽ làm mất dữ liệu. Phím tắt và cài đặt kiểm tra cập nhật thì lưu trong user settings của Burp và áp dụng cho mọi project.
- Phím tắt mặc định dùng Ctrl+Alt. Với một số layout bàn phím trên Windows, Ctrl+Alt hoạt động như AltGr; đổi phím trong **Project** nếu phím tắt không phản hồi.
- Request do chính Corestra gửi được đánh dấu để Session Handler, Auto Trigger và Global Retry không xử lý lại lần nữa.
- Step thêm từ Burp giữ response đã capture; response này được dùng cho preview, **Test extraction** và các gợi ý cho tới khi step chạy lại.

## Xem thêm

- [Cài đặt project và phím tắt](VI-Project-Settings-and-Hotkeys)
- [Flowise: Flow và Step](VI-Flowise-Flows-and-Steps)
- [Flowise: Extract và Inject](VI-Flowise-Extract-and-Inject)
- [Authentication](VI-Authentication)
- [Tổng quan Access Testing](VI-Access-Testing-Overview)
- [Xử lý sự cố](VI-Troubleshooting)
