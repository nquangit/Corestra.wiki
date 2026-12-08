[English](Parameters-and-Wordlists) · **Tiếng Việt**

# Parameters and Wordlists

Tab **Parameters** tạo wordlist riêng cho target một cách thụ động từ chính traffic bạn đang duyệt: tên parameter, JSON key, tên cookie và header, path, tên file và các giá trị ngắn kiểu enum. Export ra TXT hoặc ZIP để dùng cho Intruder, fuzzer hay công cụ content discovery. Tính năng này không bao giờ gửi request.

Tab có hai sub-tab: **Wordlists** (các từ duy nhất, chia theo nhóm, để export) và **Observations** (danh mục tên parameter kèm vị trí, host, path và số lần gặp).

## Trước khi bắt đầu

- Thêm target vào **Target > Scope** của Burp. Mặc định chỉ thu traffic Proxy trong scope.
- Dữ liệu chỉ nằm trong RAM. Unload hoặc reload extension sẽ xoá sạch, và không được lưu vào Burp project. Export những gì bạn muốn giữ.

## Thu thập từ khi duyệt

1. Mở **Parameters > Wordlists**. Mặc định **In-scope only** đang tick và chỉ thu traffic **Proxy**.
2. Dùng ứng dụng bình thường qua Burp Proxy: đăng nhập, mở mọi menu, gửi form, gọi API. Bảng tự làm mới khoảng hai lần mỗi giây khi tab đang hiển thị; việc thu thập vẫn chạy khi chuyển tab.
3. Thu hẹp danh sách bằng **Category**, **Host** và **Word filter** (tìm chuỗi con).
4. Dọn nhiễu: chọn các dòng, chuột phải **Remove selected** (hoặc phím Delete). Thao tác chỉ áp dụng trong host filter hiện tại, và traffic hoặc rescan sau này có thể thêm lại các từ đó; đây không phải blacklist lâu dài. **Clear all…** xoá mọi từ đang được liệt kê.
5. Chuột phải **Copy word** (Ctrl+C) để copy một từ.

Các tuỳ chọn thu thập ở trên cùng:

| Tuỳ chọn | Mặc định | Tác dụng |
| --- | --- | --- |
| **Pause live collection** | tắt | Ngừng nhận traffic mới. Rescan đang chạy không bị ảnh hưởng. |
| **In-scope only** | bật | Chỉ request trong Burp target scope. |
| **Include Repeater** | tắt | Thu cả traffic Repeater. Mặc định tắt vì Repeater thường chứa payload đã chỉnh. |
| **Categorical values** | bật | Thu **Value words** (xem bên dưới). Tắt đi cũng xoá Value words đang có. |

Traffic của Scanner, Intruder và extension luôn bị loại, kể cả khi tick **Include Repeater**. Đổi scope hoặc nguồn thu không xoá các từ đã thu: dùng **Clear runtime data** rồi **Rescan Proxy History** để dựng lại theo cấu hình mới.

## Ví dụ xuyên suốt

Khi duyệt `app.example.com` có request:

```http
GET /api/orders/123456/view.php?mode=summary HTTP/1.1
Host: app.example.com
Cookie: sid=fake-session-id
X-Client-Version: 4.2
```

Corestra ghi lại:

| Category | Từ |
| --- | --- |
| Paths (dynamic IDs normalized) | `/api/orders/{id}/view.php` |
| Path segments | `api`, `orders`, `view.php` |
| File names / File extensions | `view.php` / `php` |
| Query parameters | `mode` |
| Value words | `summary` |
| Cookie names | `sid` (không bao giờ lấy giá trị) |
| Request headers | `host`, `cookie`, `x-client-version` |

Sau đó: **Category** = `Query parameters`, **Host** = `app.example.com`, **Export filtered TXT…** cho ra file để nạp vào payload set của Intruder khi dò parameter ở các endpoint khác.

## Các nhóm (category)

| Category (nhãn trên UI) | Nội dung | Tên file trong ZIP |
| --- | --- | --- |
| Query parameters | tên parameter trên URL | `query-parameters.txt` |
| Form parameters | tên field của body urlencoded | `form-parameters.txt` |
| Request JSON keys | key trong body JSON của request | `json-keys.txt` |
| XML names | tên element/attribute trong body XML | `xml-names.txt` |
| Multipart names | tên field multipart | `multipart-names.txt` |
| Cookie names | tên từ `Cookie` và `Set-Cookie` (không lấy giá trị, không lấy attribute như `Path`/`HttpOnly`) | `cookie-names.txt` |
| Request headers / Response headers | tên header, chuyển về chữ thường | `request-headers.txt`, `response-headers.txt` |
| Response JSON keys | key trong JSON của response, gồm cả object và array lồng nhau | `response-json-keys.txt` |
| HTML form names | `name` của input/select/textarea/button (attribute trong dấu nháy) | `html-form-names.txt` |
| Paths (dynamic IDs normalized) | path không có query; segment dạng ID/hash/UUID thành `{id}` | `url-paths.txt` |
| Path segments | segment có dạng từ vựng; bỏ segment dạng ID/hash/token | `path-segments.txt` |
| File names / File extensions | `login.php` / `php` (không có dấu chấm) | `file-names.txt`, `file-extensions.txt` |
| Value words | giá trị ngắn dạng phân loại (xem bên dưới) | `value-words.txt` |

Quy tắc:

- Trong một category, mỗi từ chỉ xuất hiện một lần dù gặp ở nhiều host; filter **Host** vẫn dùng được vì host nguồn được giữ nội bộ. Export loại trùng giữa các host.
- Tên parameter giữ nguyên hoa/thường (`userId` khác `UserId`); tên header được đưa về chữ thường.
- Path chứa `{id}` là mẫu endpoint: thay placeholder trước khi dùng như URL thật.
- Wordlist không lưu raw HTTP và không lưu giá trị (trừ Value words).

## Value words

Khi tick **Categorical values**, Corestra chỉ giữ giá trị ngắn của các key sau: `action`, `mode`, `type`, `role`, `format`, `status`, `state`, `operation`, `op`, `method`, `sort`, `order`, `direction`, `view`, `category`, `scope`, `response_type`, `grant_type`.

Một giá trị chỉ được giữ nếu là một từ ngắn bắt đầu bằng chữ cái, theo sau là chữ, số, `_` hoặc `-` (ví dụ `export`, `admin`, `active`, `json`, `authorization_code`). Giá trị dạng token/hash/ID, có ký tự payload, thuộc key nhạy cảm, quá dài hoặc có khoảng trắng đều bị bỏ. Giá trị cookie và header không bao giờ được thu.

## Export

1. Đặt **Category**, **Host** và **Word filter**. Cả ba đều áp dụng khi export. Muốn xuất tất cả, chọn **All categories** / **All hosts** và xoá filter.
2. Bấm một trong hai:
   - **Export filtered TXT…**: phải chọn một Category. UTF-8, mỗi dòng một từ, đã sắp xếp và loại trùng.
   - **Export filtered ZIP…**: mỗi category có dữ liệu là một file TXT riêng (tên file ở bảng trên).
3. Chọn file. Nếu file đã tồn tại, Corestra hỏi trước khi ghi đè, và file chỉ bị thay khi ghi thành công.

Bảng chỉ hiển thị tối đa 5.000 dòng để UI nhẹ; khi đó dòng dưới bảng ghi "showing first 5,000; export includes all matches". Export luôn chứa mọi từ khớp tại thời điểm bấm nút.

## Dựng lại từ Proxy history (Rescan)

Dùng sau khi mở lại Burp project có Proxy history đã lưu, hoặc sau khi đổi scope.

1. Đặt scope và **Categorical values** như mong muốn.
2. Bấm **Rescan Proxy History**. Nó chỉ đọc các cặp request/response đã lưu: **không** gửi lại request, không chạy flow, không đăng nhập, không scan, không đọc Site map. Dòng trạng thái ghi "Reading saved Proxy History… no request will be sent."
3. Theo dõi tiến trình, rồi tổng kết: số record đã xét, đã thu, bị bỏ qua. Kết quả được merge, không tạo từ trùng. Số đếm ở Observations có thể tăng vì history được đọc lại.
4. **Cancel job** dừng ở record kế tiếp; từ đã thu vẫn được giữ. Clear, export và các checkbox tuỳ chọn bị khoá khi job đang chạy.

Nếu history không còn, phần traffic đã mất không thể dựng lại; hãy dùng các file đã export.

## Observations

**Parameters > Observations** liệt kê mỗi tên parameter với **Name**, **Location**, **Host**, **Path**, **Count**, **Example** và **Last seen**. Dùng **Filter:** để tìm theo tên, vị trí, host và path. **Store redacted examples (observations only)** (mặc định tắt) giữ một giá trị ví dụ đã che; ví dụ không bao giờ được export cùng wordlist và không trở thành Value words.

## Giới hạn và lưu ý

- **Chỉ trong RAM.** Unload/reload xoá mọi thứ. **Clear runtime data** xoá cả Wordlists và Observations; không đụng tới Proxy history hay file đã export.
- **Dung lượng:** 20.000 entry wordlist (theo cặp category/host), entry cũ nhất bị loại trước; Observations giữ 5.000 entry. Dòng đếm dưới bảng cho biết số từ duy nhất, số entry, số lần evict, số lần rớt do queue/xử lý và số message bị bỏ qua.
- **Phân tích live có giới hạn:** một worker với queue 32 message. Message có body trên khoảng 1 MB, hoặc tới khi queue đầy, bị bỏ qua thay vì làm chậm traffic. Kích thước JSON/HTML, số field và độ sâu đều có giới hạn; body binary không được phân tích. Rescan vẫn lấy được tên header của response lớn.
- **Lọc nhiễu:** request có marker proxy pipeline của Corestra bị bỏ qua. Exchange trông giống payload tấn công (SQLi, XSS, traversal, template injection, callback OAST, dấu hiệu scanner phổ biến, kể cả dạng percent-encode thông thường) bị bỏ cả exchange, gồm cả response. Tên field phải có dạng tên hợp lệ.
- **Rescan** bỏ record đã bị sửa trong Proxy và record có marker của Corestra ở request gốc hoặc request cuối. API Proxy history không cho biết công cụ gốc của mọi record, nên traffic từ scanner bên ngoài đi qua Burp Proxy có thể trông như duyệt bình thường. Bộ lọc giảm nhiễu nhưng không bắt được mọi payload, và tên hợp lệ chứa từ nghi vấn có thể bị loại: hãy xem lại danh sách trước khi dùng.

## Xem thêm

- [Getting Started](VI-Getting-Started): giới thiệu mọi tab.
- [Project Settings and Hotkeys](VI-Project-Settings-and-Hotkeys): dữ liệu project được lưu (wordlist thì không).
- [Troubleshooting](VI-Troubleshooting)
