[English](Home) · **Tiếng Việt**

# Wiki Corestra

Corestra là extension Burp Suite dùng cho kiểm thử bảo mật web có ủy quyền. Nó biến các request đã bắt được thành flow nhiều bước dùng lại được, giữ session sống cho traffic thật trong Burp, và chạy kiểm thử phân quyền tách biệt theo từng actor, kèm bằng chứng và bản nháp finding.

Mới dùng? Bắt đầu với [Bắt đầu nhanh](VI-Getting-Started): cài đặt, giới thiệu từng tab và tạo flow đầu tiên trong mười phút.

## Chọn việc cần làm

| Tôi muốn… | Đọc |
| --- | --- |
| Cài Corestra và làm quen các tab | [Bắt đầu nhanh](VI-Getting-Started) |
| Nối các request: login → lấy token → gọi API | [Flow và step](VI-Flowise-Flows-and-Steps), rồi [Extract và Inject](VI-Flowise-Extract-and-Inject) |
| Thêm header hoặc rule cho mọi step, đặt biến mặc định | [Flow settings](VI-Flowise-Flows-and-Steps#flow-settings-rule-dùng-chung-và-biến-mặc-định) |
| Chạy flow capture ở dev trên prod, gửi tới host do step trước trả về, đặt Host hoặc SNI | [Target rule](VI-Flowise-Target-Rules) |
| Giữ bằng chứng các lần chạy flow sau khi tắt Burp, tìm bằng Burp Search | [Bằng chứng trong Organizer](VI-Organizer-Evidence) |
| Hash, encode hoặc biến đổi giá trị trước khi gửi | [Giá trị và Transform](VI-Flowise-Values-and-Transforms) |
| Retry, sleep, dừng hoặc rẽ nhánh khi step lỗi | [Điều kiện và lỗi](VI-Flowise-Conditions-and-Errors) |
| Tự chạy flow khi Repeater/Scanner gửi request | [Auto Trigger](VI-Auto-Trigger) |
| Dạy Corestra cách ứng dụng đăng nhập | [Authentication](VI-Authentication), [Công thức xác thực](VI-Auth-Recipes) |
| Giữ traffic thật trong Burp luôn đăng nhập | [Session Handler](VI-Session-Handler) |
| Gửi request dưới danh nghĩa Alice, Bob hay Admin | [Chọn session](VI-Choosing-a-Session) |
| Kiểm thử IDOR / lỗi phân quyền giữa nhiều user | [Tổng quan Access Testing](VI-Access-Testing-Overview) |
| Thử một request đã capture dưới tên mọi user khác chỉ với vài cú bấm | [Test this request as other actors](VI-Access-Testing-Overview#test-this-request-as-other-actors) |
| Tự động gửi lại những gì tôi duyệt dưới tên user khác (kiểu Autorize) | [Shadow Replay](VI-Shadow-Replay) |
| Kiểm thử operation GraphQL, IDOR bằng alias, hoặc WebSocket dưới nhiều user | [GraphQL và WebSocket](VI-GraphQL-and-WebSocket) |
| Thiết lập nhanh login OAuth 2.0 / OIDC | [Công thức xác thực](VI-Auth-Recipes#14-oauth-20--oidc-từ-mẫu-có-sẵn) |
| Sửa và gửi lại request có biến bằng tay | [Manual Testing](VI-Manual-Testing) |
| Vượt qua rate limit và WAF chặn | [Global Retry](VI-Global-Retry) |
| Kiểm tra request Repeater đã thay đổi gì (số dư, tồn kho) bằng probe trước/sau | [Watch](VI-Watch) |
| Đổi send mode, phím tắt, export project | [Cài đặt project và phím tắt](VI-Project-Settings-and-Hotkeys) |
| Xem lỗi và những gì Corestra đã làm, lần ra nguyên nhân | [Log](VI-Log) |
| Hiểu thiết kế: session, gửi lại, actor hoạt động thế nào | [Hỏi đáp nhanh](VI-FAQ) |
| Xử lý khi có gì đó không chạy | [Xử lý sự cố](VI-Troubleshooting) |

## Tải về

Bản mới nhất: [Corestra.jar](https://github.com/nquangit/Corestra/releases/latest/download/Corestra.jar) · Mã nguồn: [nquangit/Corestra](https://github.com/nquangit/Corestra) · Giấy phép: [RSCL-1.0](https://github.com/nquangit/Corestra/blob/main/LICENSE) (source-available)

Chỉ dùng Corestra với ứng dụng bạn được phép kiểm thử.
