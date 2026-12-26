**Tiếng Việt** · [English](Workspace)

# Làm việc với giao diện Corestra

Hướng dẫn ngắn về các thành phần giao diện dùng chung ở mọi tab.

## Command palette

**Ctrl+Alt+K** (đổi được trong Project > Hotkeys), hoặc nút kính lúp trên cùng thanh icon bên phải, mở ô tìm kiếm ở giữa phía trên tab Corestra.
Gõ vài chữ để:

- chuyển tới một tab, flow, Auth/Session profile hay trang cài đặt;
- chạy nhanh: Run flow, Run Auth Now, Validate Access project, Toggle details, Open Watch / Open Global Retry / Open Log, **Test a template as other actors…**;
- mở **Getting started**, hoặc lệnh **Help: …** để mở trang wiki tương ứng trong trình duyệt (không mở được trình duyệt thì link được copy).

Enter / → để mở, Esc để đóng. Phím tắt chỉ có hiệu lực khi tab Corestra đang hiện.

## Getting started

Icon checklist trên thanh rail (hoặc lệnh palette **Getting started**) mở ba công thức ngắn: capture một flow nhiều bước; tự login lại trên live traffic cho một actor; ma trận access control. Mỗi bước tự đánh dấu **Done** khi project đã có thứ đó, nút **Go** nhảy tới đúng chỗ làm bước đó. Lần đầu tab Corestra hiện trên một project trống, view này tự mở.

## Thanh icon bên phải

Dải icon rộng 36 px, màu nền panel của Burp đậm hơn một chút, ở mép phải ngoài cùng của Corestra, có ở mọi tab. Từ trên xuống, giữa các nhóm có vạch ngăn (hoặc tiêu đề khi đang hiện tên):

- Nút **kính lúp** mở command palette.
- **Live traffic**: **Sessions** (`Ctrl+Alt+U`, xem [Session Handler](VI-Session-Handler#thao-tác-nhanh-view-sessions-trên-rail)), **Shadow** (xem [Shadow Replay](VI-Shadow-Replay)), **Global Retry** (`Ctrl+Alt+G`), **Watch** (`Ctrl+Alt+W`). **Diagnostics**: **Log** (`Ctrl+Alt+N`). **Help**: **Getting started**. Các mục này luôn có và giữ nguyên vị trí ở mọi tab. Phím đổi được trong Project > Hotkeys.
- Nhóm mang tên **tab đang mở**: Flowise có **Target**, **If/Then**, **Trigger** của step đang chọn; Manual Testing có **Compare**, **If/Then**. Drawer cất tạm nằm tiếp theo, dưới nhóm **Waiting**.
- **View names** (nút cuối cùng của rail) chọn khi nào hiện tên cạnh icon, dùng chung cho mọi project:
  - **Show names on hover** (mặc định): dừng chuột trên rail thì tên mở sang trái, đè lên nội dung, nội dung không bị xê dịch; đưa chuột ra khỏi cả vùng đang mở thì đóng lại. Bấm thẳng vào icon thì view mở ra và tên không bung cho tới khi chuột rời rail.
  - **Always show names**: rail luôn mở, nội dung hẹp lại.
  - **Icons only**: không bao giờ mở tên; xem tooltip của icon.
- Bấm icon để mở view, bấm lại để ẩn (giữ nguyên trạng thái). Mọi icon màu cam trên ô xám; view đang hiện có ô màu cam của Burp với icon trắng; view đang ẩn có viền cam.
- Số (pill trung tính) ở góc trên phải = số thứ view đang có cho step đang chọn (ví dụ số rule If/Then đang bật; trên 9 hiện `9+`). Chấm ở góc dưới phải = có tin mới (tooltip của Log ghi số lỗi/cảnh báo mới); đĩa có dấu **!** = một trạng thái kéo dài tới khi bạn đổi (ví dụ đang tạm dừng live session handling).
- View mở thành drawer từ mép phải: kéo mép trái (thanh grip, chỉ ở đó có con trỏ resize) để đổi độ rộng, **ghim** (pin) để drawer chiếm chỗ và nội dung tab co lại thay vì bị che. Độ rộng và trạng thái ghim được nhớ theo từng view.
- Esc hoặc bấm ra ngoài một view chưa ghim: nếu **không có gì chưa lưu** thì view **đóng hẳn** (icon không còn viền); nếu đang sửa dở (ví dụ trang sửa rule If/Then, Auth Provider chưa lưu) thì view được **cất tạm (stash)**, icon có viền cam.
- Mỗi **loại** drawer giữ được một bản cất tạm cùng lúc: một Flow settings, một Auth Provider, một Auth Profile, một If/Then… có thể cùng chờ, mỗi bản một ô trên rail. Mở cùng loại cho bản ghi khác khi bản cũ còn sửa dở sẽ hỏi **Back to …** (quay lại) hay **Close it and open …** (đóng nó rồi mở cái mới).
- Watch, Global Retry, Log, Sessions, Shadow và Getting started vẫn mở khi chuyển tab.

## Drawer (panel bên phải)

Auth Provider, Auth Profile, **⚙ Flow settings** của Flowise và các trình sửa trong Access Testing
mở thành panel đè lên bên phải tab thay vì dialog (hiện đủ độ rộng ngay, không có hiệu ứng trượt):

- Đóng drawer (Close hoặc Esc) là **lưu**; **Ctrl+S** lưu ngay mà không đóng.
- Drawer Auth Provider và Auth Profile cũng tự lưu khi bị **ẩn** (bấm ra ngoài, Esc, mở drawer khác, chuyển tab Corestra khác), nên lần chạy bắt đầu ở chỗ khác thấy đúng những gì drawer đang hiện. Bản ghi chưa hợp lệ thì được cất tạm, kèm pill **Not saved** ghi lý do.
- View có nút **Save** riêng (Global Retry, Settings của Shadow, trang sửa rule của Flow settings) hiện pill **Not saved** khi còn thay đổi chưa lưu; khi đó Esc hay bấm ra ngoài chỉ ẩn view (cất tạm, giữ phần đang sửa) và **Ctrl+S** để lưu.
- Bản ghi chưa hợp lệ (ví dụ Flow Contract còn lỗi) sẽ hỏi **Discard and close** hoặc
  **Keep editing**.
- Các form không phải bản ghi (finding draft, **Generate Matrix**, **Run race**, import template) cũng được cất tạm cùng phần đã gõ khi bấm ra ngoài; mở form khác cùng loại thì hỏi trước (v0.56.0).
- Menu bên trái là các mục; huy hiệu cạnh mục cho biết số lỗi/số rule.
- Chuyển sang tab gốc khác thì drawer tạm ẩn, quay lại vẫn còn. Trang drawer đang ẩn lúc đổi theme Burp sẽ được vẽ lại theo theme mới khi mở.
- Mỗi lúc chỉ một drawer trên màn hình. Drawer được cất tạm (ví dụ **⚙ Flow settings** còn sửa dở) hiện thành một icon tạm trên
  thanh icon bên phải, dưới các view (nhóm **Waiting**); bấm icon đó, `Ctrl+Alt+B` (drawer đang chờ hiện lại trước), hoặc mở lại đúng bản ghi đó (ví dụ bấm lại
  **⚙ Flow settings**) để hiện lại chính drawer đó. Mỗi bản ghi chỉ có một drawer.

## Undo, câu hỏi và ô lọc

- Rule, step, dòng và điều kiện bị xoá biến mất ngay và quay lại bằng **Undo** (trong thông báo góc dưới bên phải, hoặc Ctrl+Z trong danh sách) cho tới thay đổi kế tiếp.
- Corestra chỉ hỏi trước khi thứ bị xoá không lấy lại được (kết quả, evidence, giá trị session đã lưu, dòng log) hoặc còn đang được dùng ở chỗ khác. Nút ghi rõ việc sẽ làm, ví dụ **Delete 3 rows** · **Keep**.
- **⋯** trên dòng đang trỏ hoặc đang chọn mở menu của dòng (hoặc Shift+F10). Danh sách từ 15 mục có ô lọc, kèm số mục đang bị ẩn.
- Dải đỏ **Not saved: …** phía trên các tab nghĩa là Corestra chưa ghi được vào project file; thay đổi vẫn dùng được nhưng sẽ mất khi đóng Burp. Bấm **Retry**.

## Cột trái và tab chi tiết (Flowise, Manual Testing)

- Cột trái (420 px, hẹp nhất 340): danh sách step ở trên, tab chi tiết ở dưới (Flowise **Rules**; Manual Testing
  **Variables · Rules**; Target, If/Then, Trigger và Compare nằm trên thanh icon). Request |
  response bên phải chiếm hết chiều cao.
- **⤢** phóng to vùng tab (danh sách step thành bộ chọn `Step n/N · tên ▾ ◀ ▶`); **▾** thu gọn
  (Ctrl+Alt+D); double-click tên tab cũng phóng to. Chế độ và divider được nhớ theo từng flow.
- Nút **«** thu cả cột thành dải hẹp.
- **⧉** đưa các tab chi tiết cùng các view của step trên thanh icon (Flowise: If/Then, Trigger, Target; Manual Testing: If/Then) sang cửa sổ riêng (mỗi workspace một cửa sổ), ví dụ để trên màn hình
  thứ hai. Cửa sổ đi theo step đang chọn; cột trái còn danh sách step và thanh **Bring back ·
  Focus**. Đóng cửa sổ (X, Esc) hoặc **Bring back** là gắn lại như cũ. Vị trí cửa sổ được nhớ; màn
  hình cũ không còn thì cửa sổ ra giữa màn hình của Burp.
- Flowise: **Editor | ◉ Highlight** (Ctrl+Alt+I) cho thấy extract rule đọc và inject rule ghi ở
  đâu; xem [Highlight view](VI-Flowise-Flows-and-Steps#highlight-view).
- Request template trong Flowise chỉ xem: step mới lấy từ capture, **+ Add step → Paste raw
  request…** hoặc **From Proxy history…**.

## Bảng trống, menu, thông báo

- Bảng trống hiện gợi ý và nút làm ngay (ví dụ **+ Add extract rule**, **Auto extract**); chuột
  phải vẫn mở menu đầy đủ.
- Menu chuột phải nhóm theo màu: tạo (xanh dương), sửa, clipboard (tím), chạy (xanh lá), gợi ý
  (vàng), xóa (đỏ).
- Thông báo ngắn (Saved, Copied…) hiện ở góc dưới phải và tự ẩn.
- Dialog giữ kích thước bạn kéo; lần mở sau nhớ lại kích thước đó.

## Watch console

View **Watch** (thanh icon, `Ctrl+Alt+W`) → **Console**: **Snapshot baseline** lưu lần probe hiện tại, **Check now** (F5) probe
lại, **Poll** 5 s / 30 s / 1 min. So sánh **vs baseline**, **vs previous** hoặc **pick 2** điểm trên
timeline (Ctrl+click điểm thứ hai). Bảng Observed keys hiện Baseline / Now / Δ / Expect / Result;
khung diff (JSON/Raw) liệt kê mọi path đổi, **Watch this JSON path** biến một dòng diff thành
observation. Probe dùng lại header của request sống gần nhất mà Watch thấy. Kết quả từ Manual
Testing hiện ở đây với nguồn `Manual · <actor>`.
