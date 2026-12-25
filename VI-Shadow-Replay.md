**Tiếng Việt** · [English](Shadow-Replay)

# Shadow Replay

View **Shadow** gửi lại các request bạn thực hiện qua Burp dưới tên actor khác rồi đặt các response cạnh nhau, giống Autorize nhưng dùng Auth Profile của Corestra. Bạn duyệt ứng dụng bằng một user; Shadow lặng lẽ gửi cùng các request đó dưới tên Bob, admin hay Anonymous, và cho thấy chỗ nào họ nhận cùng một câu trả lời.

## Trước khi bắt đầu

- Tạo Auth Provider và mỗi actor một Auth Profile trong [Authentication](VI-Authentication). Mỗi Auth Provider đã có sẵn một profile **Anonymous**.
- Shadow mặc định **tắt**. Mỗi lần gửi lại là một request thật tới target, một lần cho mỗi actor: giữ các method an toàn mặc định trừ khi bạn chắc chắn.
- Nếu target trả `401` kèm `WWW-Authenticate: Basic`/`NTLM`/`Negotiate`, hãy tắt hộp thoại platform authentication của Burp trước (xem [Giới hạn và lưu ý](#giới-hạn-và-lưu-ý)).

## Mở view

Bấm icon hai người ở nhóm **Live traffic** của thanh icon bên phải. Giống Watch và Log, view vẫn mở khi bạn chuyển tab. Số trên icon là số dòng kết quả mới kể từ lần cuối bạn xem. View có hai tab: **Settings** và **Results**.

## Cài đặt

| Mục | Ý nghĩa |
| --- | --- |
| **Replay as** | Mỗi Auth Profile một dòng (avatar, tên, role; "off" khi profile đang tắt). Bật nút gạt các actor cần gửi lại (tối đa 12); ↑/↓ đổi thứ tự cột. Lưu ngay khi gạt. Profile **Anonymous** của một Auth Provider gửi request sau khi đã bỏ auth. |
| **Traffic from** | Tool nguồn, dạng chip. Mặc định chỉ **Proxy**. Lưu ngay. |
| **Scope** | **Burp's target scope**, hoặc danh sách host (`*.example.com` khớp cả `example.com` và mọi subdomain). |
| **Methods** | Dạng chip, lưu ngay. Mặc định GET, HEAD, OPTIONS. Chọn POST/PUT/PATCH/DELETE sẽ hỏi lại: mỗi request của method đó bị gửi lại một lần cho **mỗi** actor và có thể tạo/sửa/xoá dữ liệu. |
| **Skip extensions** / **Skip content types** | Bỏ qua static asset theo đuôi file và theo prefix `Content-Type` của response (gõ từng giá trị rồi Enter). |
| **Compare** | Ignore rule khi so body, theo định dạng Compare của Manual Testing (**Edit ignore rules…**); built-in (timestamp, request id, CSRF) luôn áp dụng. |
| **Dedupe** / **Queue** | Cùng method + path template + body chỉ gửi lại một lần trong mỗi cửa sổ (id trong path và giá trị query không tính); kích thước hàng đợi (đầy thì bỏ request mới và đếm); số request chạy cùng lúc; thời gian chờ giữa hai lần gửi tới cùng host. |

Scope, danh sách bỏ qua, Compare, Dedupe và Queue chờ bấm **Save** (hoặc **Ctrl+S**). Khi còn thay đổi chưa lưu, view hiện **Not saved**; **Revert** bỏ thay đổi. Sau đó bật công tắc **Shadow replay** và duyệt ứng dụng.

## Mỗi lần gửi lại làm gì

1. Login actor nếu state thiếu hoặc đã cũ (giống Access Testing). Login lỗi thì ô của actor là `!` kèm lý do.
2. Bỏ identity đã capture: tên header, cookie, query mà provider đặt, các tên trong state của actor, và các tên phổ biến (`Authorization`, `X-Api-Key`, cookie session, [cookie đăng nhập của nền tảng](VI-Session-Handler#strip-captured-identity)…). Bỏ luôn `X-Corestra-User` và `X-PwnFox-Color`.
3. Áp auth của actor: rule của provider, header/cookie thủ công, ký AWS SigV4 sau cùng. Anonymous chỉ bỏ, không thêm. Nếu body bị đổi (ví dụ bỏ field form `access_token`), `Content-Length` được tính lại.
4. Gửi thẳng qua Burp (không qua Proxy Pipeline) dưới dạng traffic của Corestra: Session Handler, Auto Trigger, Watch và chính Shadow không xử lý lại. Logger ghi là traffic Extensions.

Traffic live không bao giờ bị sửa hay làm chậm: Shadow chỉ đọc exchange đã xong rồi đưa vào hàng đợi.

## Đọc kết quả

Mỗi dòng là một request gốc, mới nhất ở trên: method, URL, status · length gốc, rồi mỗi actor một cột:

| Ký hiệu | Nghĩa |
| --- | --- |
| `=` | Cùng status và body bằng nhau sau ignore rule |
| `≈` | Cùng nhóm status (2xx, 4xx…), body khác |
| `≠` | Khác nhóm status |
| `!` | Không gửi được (lý do ở tooltip và dòng chi tiết) |
| `…` | Đang chờ |

**Không có verdict tự động** và không tạo Burp issue: `=` ở một user lẽ ra không được xem dữ liệu đó là chỗ bạn cần kiểm tra.

- Bộ lọc: host, actor, và **All | Same as original | Different** (Different = mọi ký hiệu khác `=` và `…`). Mỗi ô actor là một pill có màu: ký hiệu, status · length.
- Chọn một dòng để xem request/response gốc và của actor đang chọn cạnh nhau trong editor của Burp.
- Chuột phải: **Send to Repeater…** (bản gốc hoặc request của bất kỳ actor nào), **Send to Manual Testing…**, **Remove**, **Clear all**.
- Thanh trên cùng hiện số request đang chờ, đang chạy, đã gửi lại và đã bỏ, cùng nút **Pause / Resume** (khi tạm dừng, request vẫn nằm trong hàng đợi).

## Ví dụ

Alice duyệt `https://app.example.com/orders` trong trình duyệt của Burp. Shadow được đặt gửi lại dưới tên Bob và Anonymous - Retail Web Login, chỉ GET, theo Burp target scope.

1. `GET /api/orders/1001` (đơn của Alice) hiện Bob `≠ 403`, Anonymous `≠ 401`: đúng mong đợi.
2. `GET /api/orders/1001/invoice` hiện Bob `=`: Bob nhận đúng hoá đơn của Alice. Chọn dòng, so hai body, rồi chuột phải → **Send to Repeater…** → request của Bob để xác nhận bằng tay, hoặc **Send to Manual Testing…** để dựng bài kiểm tra lặp lại được.
3. Muốn kiểm tra lại sau khi sửa lỗi, biến nó thành row Access Testing bằng **Test this request as other actors…** ([Tổng quan Access Testing](VI-Access-Testing-Overview#test-this-request-as-other-actors)).

## Giới hạn và lưu ý

- Chỉ trong bộ nhớ: tối đa 1.000 dòng và 64 MB, dòng cũ nhất bị xoá trước; mỗi body lưu tối đa 256 KB (cột length vẫn là kích thước đầy đủ). Kết quả không lưu vào project.
- Cài đặt lưu cùng project settings và đi theo export/import project. Import không bao giờ bật Shadow: cài đặt được import luôn ở trạng thái tắt, và màn hình xem trước cảnh báo khi file bật method ngoài GET/HEAD/OPTIONS hoặc tool ngoài Proxy.
- Request HTTP/2 được gửi lại với dòng request `HTTP/2` như Flowise; kiểm tra trong Logger nếu target chỉ nhận HTTP/2.
- **Hộp thoại "Authentication required" của Burp**: request gửi lại nhận `401` kèm `WWW-Authenticate: Basic`/`NTLM`/`Negotiate` (hay gặp với Anonymous) làm Burp hỏi platform credential, và lần gửi lại đứng chờ tới khi đóng hộp thoại (Shadow kẹt ở "running N"). Trước khi gửi lại dưới actor khác, bỏ tick **Burp > Settings > Network > HTTP > Platform authentication > Prompt for credentials on platform authentication failure**, hoặc chọn không hỏi lại cho host đó. Montoya không có cách tắt hộp thoại này theo từng request.
- Mỗi lần gửi lại là một request thật. Gửi lại POST/PUT/PATCH/DELETE sẽ lặp side effect một lần cho mỗi actor.
- CSRF token trong request gửi lại vẫn là của user gốc. Với POST/PUT/PATCH/DELETE, `403` hoặc `419` có thể do kiểm tra CSRF chứ không phải do phân quyền.

## Xem thêm

- [Authentication](VI-Authentication)
- [Tổng quan Access Testing](VI-Access-Testing-Overview)
- [Manual Testing](VI-Manual-Testing)
- [GraphQL và WebSocket](VI-GraphQL-and-WebSocket)
- [Xử lý sự cố](VI-Troubleshooting)
