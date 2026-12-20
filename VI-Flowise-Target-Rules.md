[English](Flowise-Target-Rules) · **Tiếng Việt**

# Target rule: step kết nối tới đâu, Host và SNI

Mỗi step Flowise được gửi tới origin (`scheme://host:port`) đã capture. **Target rule** đổi nơi Burp thật sự kết nối, header `Host` và TLS SNI, mà không phải capture lại request.

Dùng khi:

- Flow capture ở dev nhưng muốn chạy ở prod (hoặc ngược lại).
- Step sau phải gửi tới một host hoặc URL do step trước trả về (presigned upload URL, node theo region).
- Kết nối thẳng tới IP origin sau CDN mà vẫn giữ tên miền ở Host và SNI.
- Thử SNI khác header Host (domain fronting, định tuyến của CDN, virtual host).

Path và các header khác (Origin, Referer…) vẫn sửa bằng inject rule (`FULL_REGEX_REPLACEMENT`, `HEADER`, xem [Extract và Inject](VI-Flowise-Extract-and-Inject)). Target rule chỉ quyết định **kết nối tới đâu, Host gì, SNI gì**.

## Trước khi bắt đầu

- Corestra v0.29.0 trở lên.
- Một flow đã có step capture (xem [Flow và step](VI-Flowise-Flows-and-Steps)).
- Muốn SNI tuỳ chỉnh: send mode **Montoya** (Project settings hoặc **Send via** của step).

## Hai tầng

| Tầng | Ở đâu | Áp cho |
| --- | --- | --- |
| Flow | **⚙ Flow settings → tab Target** | Mọi step có host đã capture khớp **Match** của rule. Bảng có thứ tự: rule đầu tiên đang bật mà khớp sẽ được dùng. **Exclude steps…** để bỏ step. |
| Step | View **Target** trên thanh icon (step đang chọn) | Riêng step đó. **Thắng** mọi rule của flow. |

Rule riêng của step bị tắt thì step dùng lại rule của flow. **Use flow target** xoá rule riêng của step.

Trang Target của flow: bảng rule ở trên, form của rule đang chọn ở dưới. Chuột phải: **Add target rule**, **Edit** (double-click hoặc Enter: nhảy tới form), **Exclude steps…** (mở **Steps using '…'** ngay dưới bảng; mỗi lần tick lưu luôn, **Done** để đóng), **Duplicate**, **Move up** / **Move down** (thứ tự = độ ưu tiên), **Remove**, **Clear all**. Checkbox **On** bật/tắt rule.

View **Target** của step: một pill (**Captured**, **Flow rule** hoặc **Own rule**), một dòng cho biết step gửi đi đâu ("Uses flow rule 'X'.", "Override 'X' (replaces the flow's rules).", "Sends to the captured origin."), và ô **Override the target for this step**. Tick để tạo rule riêng của step (từ rule flow đang khớp, hoặc origin đã capture) và hiện form ngay trong view; bỏ tick sẽ hỏi **Use the flow target instead?** rồi xoá rule. Ô **Enabled** trong form tắt override mà không xoá.

Cả hai form tự lưu: ô text khi rời ô hoặc nhấn Enter, combo và checkbox lưu ngay, chỉ khi rule hợp lệ (cần tên). Dòng trạng thái báo **Saved · …** hoặc lỗi; preview cập nhật theo.

Danh sách step hiện badge `→ host` trên mỗi step có target rule áp vào; rê chuột để xem rule và nguồn của nó.

## Các trường

| Trường | Ý nghĩa |
| --- | --- |
| Match (chỉ tầng flow) | **Any** (`*`); **Host glob**, không phân biệt hoa thường (`*.dev.example.com`; có `:` thì so với `host:port`, vd. `api.dev.example.com:8443`); **Regex** (lưu dạng `re:REGEX`, khớp host hoặc `host:port`; nhóm `$1`..`$9` dùng được ở các ô bên dưới). |
| Connect to | Trống = giữ origin đã capture. Một origin (`https://api.example.com[:port]`) hoặc URL đầy đủ. Không có scheme thì dùng scheme của step. |
| Take path + query from the URL | Thay path của step bằng path + query của URL trong **Connect to** (presigned URL). |
| Host header | **Follow connect host** (mặc định), **Keep original** (Host đã capture), **Custom**. |
| SNI | **Burp default** (= host kết nối), **Same as Host header**, **Custom**. Chỉ cho https. |

Mọi ô được **render lúc gửi**: `{{var}}`, pipe transform (`{{var | urlOrigin}}`), `{{totp:key}}` và `$1` của Match Regex. Giá trị lấy từ chính lần chạy đó, nên thứ step 3 extract ra dùng được ngay ở step 4. Các transform URL `urlOrigin`, `urlHost`, `urlPort`, `urlPath` hữu ích ở đây (xem [Giá trị và Transform](VI-Flowise-Values-and-Transforms)).

Hộp thoại sửa rule có **Preview** trực tiếp: mỗi step một dòng `origin đã capture → origin mới · Host … · SNI …`, hoặc `skipped`, `not matched`, `own step rule`, `needs {{x}} (filled at run time)`.

## Ví dụ

**Cả flow dev → prod** (Flow settings → Target): Match **Regex** `^(api|auth)\.dev\.example\.com$`, Connect to `https://$1.example.com`, Host **Follow connect host**. Bỏ chọn **On** để quay về dev.

**Môi trường theo biến**: Connect to `https://{{prodHost}}`, đặt `prodHost` trong tab **Default variables**.

**Step 3 trả URL, step 4 PUT tới đó**: step 3 extract `uploadUrl`; step 4 → **Target** → **Set step rule…** → Connect to `{{uploadUrl}}`, tick **Take path + query from the URL**.

**IP origin sau CDN**: Connect to `https://203.0.113.10`, Host **Custom** `shop.example.com`, SNI **Same as Host header**.

**SNI khác Host**: Host **Custom** `api.example.com`, SNI **Custom** `cdn-front.example.net`.

## Khi chạy

- Target rule chạy **trước** inject rule, nên một inject rule `HEADER Host` viết tay vẫn thắng.
- Session Handler, Global Retry và Watch thấy host mới, nên chọn đúng session và cooldown của môi trường đích.
- Ô nào không render được (thiếu biến, transform lỗi, URL sai, port ngoài 1–65535, ký tự điều khiển như CR/LF) thì step **dừng trước khi gửi**, lỗi nêu tên biến. Không bao giờ âm thầm gửi về origin đã capture. Thông báo lỗi không chứa giá trị.
- Kiểm tra biến thiếu (Run Context, input của Auto Trigger, Auth Provider) tính cả biến mà target rule dùng; biến do step trước extract được coi là có.
- Áp dụng ở mọi đường chạy flow qua engine: **Run Flow** / **Run Step**, flow con được trigger, flow login và keep-alive của Auth Provider, step downstream của Auto Trigger (request live của Burp không bị đổi), Access Flow Target, scenario setup và teardown.

## Xem step đã gửi đi đâu

- **Flow Log**: dòng tóm tắt có `Target Target rule "X": https://host:443 · Host … · SNI …`.
- Tab **[Log](VI-Log)**: dòng INFO `Step '…' retargeted by …` cho mỗi step gửi qua target rule.

## Giới hạn và lưu ý

- SNI tuỳ chỉnh cần send mode **Montoya**. Với **Proxy pipeline** step bị từ chối và báo lỗi: Corestra không chọn được SNI mà proxy của Burp dùng phía upstream.
- Global Retry gửi lại và **Send to Repeater** không giữ SNI tuỳ chỉnh.
- SNI tuỳ chỉnh qua HTTP/2 chưa được kiểm chứng trên mọi bản Burp.
- **Manual Testing không áp target rule**; ở đó dùng nút **Target…** của request. Copy flow sang Manual Testing sẽ bỏ target rule.
- Copy/paste rule (Ctrl+Alt+C / Ctrl+V) chưa mang theo target rule.
- Target rule lưu cùng flow (`rules.targetRules`) và step (`targetRule`); project cũ mở bình thường. Export giữ nguyên, nên đừng đặt secret literal vào đó.

## Xem thêm

- [Flow và step](VI-Flowise-Flows-and-Steps#flow-settings-rule-dùng-chung-và-biến-mặc-định)
- [Extract và Inject](VI-Flowise-Extract-and-Inject)
- [Giá trị và Transform](VI-Flowise-Values-and-Transforms)
- [Cài đặt project và phím tắt](VI-Project-Settings-and-Hotkeys)
- [Log](VI-Log)
