# AppManager

AppManager gom ứng dụng, file và thư mục bạn hay dùng vào các panel nhỏ trên màn hình, bấm là mở. Khi cần nhanh hơn, nhấn chuột giữa để hiện một vòng 12 ô ngay tại con trỏ.

**Tải bản mới nhất:** [github.com/kienkmaster/AppManager-Release/releases/latest](https://github.com/kienkmaster/AppManager-Release/releases/latest)

![Panel AppManager với bảy vị trí được đánh số](docs/images/1-panel.png)

> **English:** AppManager is a portable Windows launcher (Vietnamese interface) with shortcut panels and a 12-slot radial menu. Free for noncommercial use; see [LICENSE](LICENSE).

## Mục lục

- [Tải về và chạy](#tải-về-và-chạy)
- [Làm quen với panel](#làm-quen-với-panel)
- [Tạo thêm panel](#tạo-thêm-panel)
- [Đổi avatar của panel](#đổi-avatar-của-panel)
- [Làm mờ và phóng to](#làm-mờ-và-phóng-to)
- [Popup chức năng](#popup-chức-năng)
- [Tự chọn việc cho từng ô](#tự-chọn-việc-cho-từng-ô)
- [Đặt phím tắt](#đặt-phím-tắt)
- [Câu hỏi thường gặp](#câu-hỏi-thường-gặp)
- [Dữ liệu của bạn](#dữ-liệu-của-bạn)
- [Thành phần bên thứ ba](#thành-phần-bên-thứ-ba)
- [Giấy phép](#giấy-phép)

## Tải về và chạy

Bạn cần Windows 11 64 bit. Không cần cài .NET và không cần quyền quản trị. Ứng dụng chưa được kiểm tra trên Windows 10.

1. Tải `AppManager_v<phiên bản>.zip` ở [trang phát hành](https://github.com/kienkmaster/AppManager-Release/releases/latest).
2. Giải nén vào một thư mục riêng, ví dụ `D:\Tools\AppManager`. Đừng đặt trong `C:\Program Files`, vì ứng dụng lưu dữ liệu ngay cạnh file chạy.
3. Mở `AppManager.exe`. Panel đầu tiên hiện ra, và có thêm biểu tượng AppManager ở khay hệ thống, cạnh đồng hồ.

> **Chuột giữa sẽ đổi tác dụng.** Khi AppManager đang chạy, nhấn chuột giữa sẽ mở popup thay cho việc thường ngày, ví dụ mở liên kết ở tab mới. Muốn giữ chuột giữa như cũ, xem [Đặt phím tắt](#đặt-phím-tắt).

Lần đầu mở, Windows SmartScreen có thể cảnh báo vì file chưa có chữ ký số. Hãy [kiểm tra file tải về](#làm-sao-biết-file-tải-về-còn-nguyên-vẹn), sau đó bấm **More info** rồi **Run anyway**.

## Làm quen với panel

Số dưới đây ứng với số trong ảnh đầu trang.

1. **Profile** là một bộ icon. Bạn có thể có một bộ cho công việc và một bộ cho giải trí, rồi chọn ở đây để đổi.
2. Ba nút để thêm, đổi tên và xóa profile.
3. **Icon** mở ứng dụng, file hoặc thư mục. Mặc định là nhấp đúp để mở.
4. **Nhóm** giữ các icon liên quan ở cạnh nhau. Nhấp phải vào nhóm để đổi màu tiêu đề.
5. Kéo file, thư mục hoặc shortcut từ File Explorer rồi thả vào đây để thêm icon.
6. Thu nhỏ panel.
7. Tắt panel này. Icon và cài đặt của panel vẫn còn. Lần sau mở AppManager, panel đã tắt vẫn tắt, xem [cách mở lại](#panel-biến-mất-mở-lại-ở-đâu).

Tắt hết panel thì AppManager vẫn chạy ở khay hệ thống, phím tắt và popup vẫn dùng được. Muốn thoát hẳn, nhấp phải vào biểu tượng ở khay rồi chọn **Thoát**, hoặc nhấp phải vào panel rồi chọn **Thoát app**.

Để tạo nhóm, giữ `Ctrl` và bấm chọn vài icon, nhấp phải rồi chọn **Tạo nhóm**. Kéo icon để đổi chỗ hoặc chuyển sang panel khác. Giữ `Ctrl` khi kéo sang panel khác thì icon được sao chép, bản gốc vẫn ở chỗ cũ.

## Tạo thêm panel

Bạn có một panel chính và tạo thêm được tối đa 10 panel phụ. Mỗi panel có icon, vị trí và kích thước riêng.

<img src="docs/images/2-menu-panel.png" width="300" alt="Menu chuột phải của panel, đánh dấu ba mục Tạo thêm panel, Bật trong suốt và Hotkeys">

Nhấp phải vào chỗ trống trên panel để mở menu này:

1. **Tạo thêm panel** mở ngay một panel mới. Kéo icon vào là dùng được.
2. **Bật trong suốt** bỏ khung và nền, chỉ còn icon nằm trên màn hình. Bạn cần bật mục này để thấy avatar ở phần tiếp theo.
3. **Hotkeys** mở cửa sổ [đặt phím tắt](#đặt-phím-tắt).

Muốn xóa panel phụ, nhấp phải vào nó rồi chọn **Xóa panel** kèm số của panel. Icon và cài đặt của panel đó cũng bị xóa. File và ứng dụng thật trên máy vẫn còn nguyên.

## Đổi avatar của panel

Avatar là nút hình vuông trên panel trong suốt. Mỗi panel một avatar thì nhìn qua là biết panel nào.

![Các bước đổi avatar, đánh số từ 1 tới 6](docs/images/3-doi-avatar.png)

1. Nhấp phải vào avatar.
2. Chọn **Thay đổi avatar**.
3. Bấm ô **+** để thêm ảnh của bạn, rồi bấm vào ảnh muốn dùng.
4. Chọn kích thước. Có năm cỡ, từ 28 tới 80.
5. Chọn có viền hoặc không viền.
6. Bấm **Áp dụng chỉ panel này**. Nút bên cạnh, **Áp dụng toàn panel**, đổi avatar của mọi panel.

Bấm vào avatar để ẩn hoặc hiện các icon của panel. Muốn quay lại panel có khung, nhấp đúp vào avatar.

## Làm mờ và phóng to

Đưa con trỏ lên vùng icon, giữ phím rồi cuộn chuột:

![So sánh ba panel: bình thường, làm mờ và phóng to](docs/images/4-lam-mo-phong-to.png)

1. Panel lúc bình thường.
2. Giữ `Shift` và cuộn xuống để làm mờ, cuộn lên để rõ lại. Mức mờ nhất vẫn còn 20% nên icon không biến mất.
3. Giữ `Ctrl` và cuộn lên để icon to ra, cuộn xuống để nhỏ lại.

Giữ `Shift` và cuộn ngay trên avatar thì chỉ cụm nút quanh avatar mờ đi. Ứng dụng nhớ các mức này cho lần mở sau.

## Popup chức năng

Nhấn **chuột giữa** ở bất kỳ đâu, vòng 12 ô hiện ra tại con trỏ. Đưa chuột tới ô cần dùng rồi bấm chuột trái. Nhấn `Esc` hoặc bấm ra ngoài để đóng.

<img src="docs/images/5-popup.png" width="480" alt="Vòng popup 12 ô, mỗi ô có một số">

Ảnh trên là một vòng đã cài sẵn làm ví dụ. Mười chức năng bạn có thể đặt vào ô:

| Ô trong ảnh | Chức năng | Làm gì |
| --- | --- | --- |
| 1, 2 | **Open** | Mở ứng dụng, file hoặc thư mục |
| 3 | **Website** | Mở một trang web |
| 4 | **Text** | Gõ hoặc dán sẵn một đoạn chữ, ví dụ chữ ký email |
| 5 | **Hotkey** | Bấm hộ bạn một tổ hợp phím hoặc nút chuột, ví dụ `Win + Shift + S` để chụp màn hình. Chuột còn [tự tìm được một nút trên màn hình](#cho-chuột-tự-tìm-và-bấm-một-nút) để bấm |
| 6 | **Multimedia** | Phát, tạm dừng, chuyển bài, chỉnh âm lượng |
| 7 | **Folder** | Gom tối đa 12 việc vào một ô. Rê chuột lên để mở ra |
| 8 | **Switch Profile** | Đổi sang một vòng 12 ô khác |
| 9 | **Multi Action** | Làm [nhiều việc nối tiếp nhau](#chạy-nhiều-việc-với-multi-action) chỉ với một lần bấm |
| 10 | **Multi Action Switch** | Giữ hai chuỗi việc và chạy luân phiên, mỗi lần bấm một chuỗi |
| 11 | **Close** | Đóng một ứng dụng đang chạy |
| 12 | Ô trống | Bấm dấu **+** để chọn việc cho ô |

Popup cũng phóng to và làm mờ được: giữ `Ctrl` hoặc `Shift` rồi cuộn chuột trên vòng.

Nếu bạn có nhiều vòng, cuộn chuột trên popup mà không giữ phím nào để chuyển sang vòng khác. Lần mở sau vẫn hiện vòng mặc định.

Nhấp phải vào popup để mở nhanh cửa sổ **Cấu hình popup chức năng** hoặc **Hotkeys**. Menu này cũng đổi được màu sáng hoặc tối, hiệu ứng, và sao chép, dán ô.

Muốn đổi chỗ hai ô, kéo ô này thả lên ô kia ngay trên popup. Giữ `Ctrl` lúc thả thì ô được sao chép, ứng dụng hỏi trước nếu ô kia đã có chức năng. Thay đổi trên popup được lưu ngay.

> **Đừng dùng Text để lưu mật khẩu.** Nội dung được lưu ở dạng chữ đọc được.

## Tự chọn việc cho từng ô

Nhấp phải vào biểu tượng AppManager ở khay hệ thống. Nếu không thấy, bấm mũi tên `^` cạnh đồng hồ.

![Menu ở khay hệ thống, số 1 là Hotkeys, số 2 là Cấu hình popup chức năng](docs/images/6-khay-he-thong.png)

Chọn **Cấu hình popup chức năng** (số 2 trong ảnh). Cửa sổ này mở ra:

![Cửa sổ cấu hình popup với tám vị trí được đánh số](docs/images/7-cau-hinh-popup.png)

Để cài một ô:

1. Kéo một chức năng ở danh sách **(3)** thả vào ô trên vòng **(4)**.
2. Điền thông tin ở khung **(6)**. Với **Open**, bấm **Chọn tệp...** hoặc **Chọn thư mục...**. **Title** là tên hiện cạnh ô.
3. Bấm **Lưu** **(8)**. Chưa bấm **Lưu** thì thay đổi chưa có tác dụng.

Có cách nhanh hơn cho **Open**: kéo thẳng một file hoặc thư mục từ File Explorer, hay một ứng dụng từ menu Start, thả vào ô rồi bấm **Lưu**. Bạn cũng có thể [copy rồi dán vào ô](#dán-file-hoặc-địa-chỉ-web-vào-ô).

Muốn đổi chỗ, kéo chức năng từ ô này sang ô khác. Nếu ô kia đã có chức năng, hai ô đổi chỗ cho nhau. Giữ `Ctrl` lúc thả để sao chép, khi đó ứng dụng hỏi trước nếu phải thay chức năng cũ. Bấm **Lưu** để giữ thay đổi, hoặc **Hủy** để bỏ.

Các phần còn lại trong cửa sổ:

| Số | Dùng để |
| --- | --- |
| 1 | Thêm, đổi tên, nhân bản, xóa vòng và tải lại. Ngôi sao **Đặt mặc định** chọn vòng sẽ hiện khi mở popup. Có tối đa 12 vòng |
| 2 | Các vòng của bạn, mỗi vòng một tab. Bấm tab để sửa vòng đó, kéo tab để đổi thứ tự. Tab có ngôi sao là vòng mặc định |
| 5 | Đổi hình của ô |
| 7 | Chọn hiệu ứng khi popup hiện ra, và màu sáng hoặc tối cho cả ứng dụng. Hai mục này được lưu ngay |

Cuộn chuột trên vòng **(4)** cũng chuyển sang vòng khác. Nếu còn thay đổi chưa lưu, ứng dụng hỏi trước. Chọn **Vẫn chuyển** thì thay đổi của vòng đang xem bị bỏ.

Muốn xem file của ô **Open** nằm ở đâu, bấm nút hình thư mục cạnh ô đường dẫn ở khung **(6)**. File Explorer mở ra và chọn sẵn file đó.

### Dán file hoặc địa chỉ web vào ô

Cách này tạo ô **Open** hoặc **Website** mà không cần kéo chức năng vào trước.

1. Copy một file, shortcut hoặc thư mục trong File Explorer, hoặc copy một địa chỉ web. Đường dẫn đầy đủ ở dạng chữ cũng được.
2. Nhấp phải vào ô trên vòng **(4)** rồi chọn **Dán từ clipboard**. Hoặc bấm vào ô rồi nhấn `Ctrl + V`.
3. Xem ô sẽ đổi thế nào, rồi bấm **Dán**. Nếu ô đã có chức năng, nút này tên là **Ghi đè** và chức năng cũ bị thay.
4. Bấm **Lưu**.

Bạn copy nhiều file hoặc nhiều dòng thì ứng dụng cho chọn một mục. Địa chỉ web phải bắt đầu bằng `http://`, `https://` hoặc `www.`. Cách dán này chỉ có trong cửa sổ cấu hình, chưa dùng được trên popup đang hiện và trong danh sách của **Folder**, **Multi Action**, **Multi Action Switch**.

### Mở ứng dụng bằng quyền admin

Dùng cho ứng dụng cần quyền quản trị của Windows.

1. Chọn ô **Open** của ứng dụng đó.
2. Ở khung **(6)**, đánh dấu **Mở bằng quyền admin**. Trên vòng, ô có thêm dòng **Admin** dưới tên. Với thư mục và tài liệu, mục này bị mờ như trong ảnh.
3. Bấm **Lưu**.

Mỗi lần bạn bấm ô này trên popup, Windows hỏi có cho phép không. Bấm **Yes** để mở ứng dụng, bấm **No** thì ứng dụng không mở.

Windows không cho popup gõ chữ, gửi phím hay đóng ứng dụng đang chạy bằng quyền admin.

### Cho chuột tự tìm và bấm một nút

Bình thường, ô **Hotkey** dùng chuột sẽ bấm ngay tại con trỏ. Bạn có thể cho nó tự tìm một nút trên màn hình rồi bấm, hoặc bấm vào giữa một vùng cố định.

> **Đừng khoanh vào mật khẩu hay thông tin riêng.** Phần bạn khoanh được lưu thành ảnh cạnh ứng dụng.

<img src="docs/images/9-hotkey-chuot.png" width="420" alt="Khung cài đặt của ô Hotkey với sáu vị trí được đánh số">

1. Chọn ô **Hotkey**, bấm **Ghi tổ hợp** rồi ghi một thao tác chuột, ví dụ chuột trái. Phần **Vị trí thao tác** hiện ra bên dưới.
2. Bấm hình con mắt để chọn nút cần tìm. Màn hình tối đi, bạn kéo chuột quanh nút đó.
3. Bấm hình khung nét đứt để chọn vùng. Đã chọn nút thì ứng dụng chỉ tìm nút trong vùng này. Chưa chọn nút thì chuột bấm vào giữa vùng.
4. **Độ trễ** là thời gian chờ trước khi tìm hoặc bấm, 1000 ms là 1 giây. Tăng lên khi nút cần tìm hiện ra chậm.
5. **Độ khớp** là mức giống tối thiểu so với ảnh bạn đã khoanh. Chọn 90% trở lên nếu ứng dụng bấm cả lúc nút đang mờ.
6. **Xem trước** khoanh nút tìm được và đánh dấu điểm sẽ bấm, nhưng không bấm thật.

Nhấn `Esc` để hủy khi đang chọn hoặc xem trước. Xong thì bấm **Lưu**.

Không tìm thấy nút thì ứng dụng báo cho bạn và không bấm. Tay bạn lỡ chạm chuột đúng lúc đó thì cú bấm vẫn vào đúng chỗ. Nếu ứng dụng cần bấm đổi màu giao diện, cỡ chữ hoặc mức phóng, hãy khoanh lại nút.

Trong **Multi Action**, nếu cú bấm mở một cửa sổ khác, hãy thêm bước **Delay** trước **Text**. Thiếu bước này, chữ có thể vào nhầm cửa sổ.

### Chạy nhiều việc với Multi Action

Chọn ô **Multi Action** rồi bấm nút **Nội dung** ở khung **(6)** để thêm các bước. Ứng dụng chạy lần lượt từ trên xuống. Phần này cũng đúng với **Multi Action Switch**.

Khi chạy, một khung nhỏ ở góc phải dưới màn hình cho biết đang tới bước nào, ví dụ `Hotkey 3/4`. Nó che mất chỗ bạn cần bấm thì cứ đưa chuột tới, khung sẽ dời sang góc trái. Muốn tắt khung này, bỏ dấu **Hiển thị action** dưới danh sách bước rồi bấm **Lưu**.

**Muốn dừng giữa chừng**, nhấn `Shift + Esc`. Đổi phím này ở [Đặt phím tắt](#đặt-phím-tắt).

**Bước nào không làm được thì bị bỏ qua**, ví dụ không tìm thấy nút cần bấm. Khung nhỏ hiện `bỏ qua`, rồi ứng dụng chạy tiếp bước sau. Nếu bước bị bỏ qua là mở ứng dụng, trang web, bấm phím, bấm chuột hoặc gõ chữ, các bước gửi phím và gõ chữ sau đó cũng bị bỏ qua để chữ không vào nhầm cửa sổ. Chúng chạy lại sau lần mở hoặc lần bấm chuột vào nút, vùng đã chọn kế tiếp làm được.

> **Cẩn thận với Close có Force Quit.** Bước này vẫn chạy khi bước lưu ngay trước nó bị bỏ qua. Nội dung chưa lưu sẽ mất.

Cần đóng một ứng dụng rồi gõ chữ vào ứng dụng vừa mở thì đặt **Close** trước **Open**.

## Đặt phím tắt

Nhấp phải vào panel, popup hoặc biểu tượng ở khay, chọn **Hotkeys**. Bên trái là phím cho panel, bên phải là phím cho popup.

![Cửa sổ Setting hotkey với sáu vị trí được đánh số](docs/images/8-hotkeys.png)

1. Dấu **+** tạo đúng panel mang số đó.
2. Đặt phím mở popup: bấm vào ô, chọn `Ctrl`, `Shift` hoặc `Alt`, rồi nhấn một phím, ví dụ `Ctrl + Shift + Space`.
3. Chọn nút chuột mở popup. Chọn **Không dùng** nếu bạn muốn giữ chuột giữa cho việc khác, hoặc [dùng combo chuột](#mở-popup-bằng-combo-chuột).
4. Bấm hình con mắt để xem thử. Khi xem thử, các ô không chạy.
5. Phím dừng **Multi Action** đang chạy, có sẵn là `Shift + Esc`. Ứng dụng chỉ giữ phím này trong lúc có chức năng đang chạy.
6. Bấm **Save popups** để lưu phần bên phải. Phần bên trái có nút **Save panels** riêng.

Phím ở dòng **Ẩn/hiện Toàn bộ panel** giúp dọn màn hình bằng một lần bấm. Bấm lại thì các panel hiện ra.

### Mở popup bằng combo chuột

Combo là đè một nút chuột rồi làm thêm một thao tác trong lúc vẫn đè, ví dụ đè chuột phải rồi click chuột trái. Nếu combo không dùng tới chuột giữa, chuột giữa trở lại việc thường ngày.

<img src="docs/images/10-combo-chuot.png" width="480" alt="Phần Hotkey Feature Popup khi đã ghi combo đè chuột phải sau đó click chuột trái, có ba vị trí được đánh số">

1. Trong cửa sổ **Hotkeys**, đưa con trỏ vào vùng có hình chuột. Đè một nút, rồi click nút khác hoặc cuộn.
2. Xem lại thao tác vừa ghi ở ô phía trên hình. Dòng **Chuột** tự chuyển sang **Tùy chỉnh**.
3. Bấm **Save popups**. Từ lúc này, làm combo thì popup hiện ra tại con trỏ.

Nút đè có thể là chuột phải, chuột giữa hoặc hai nút hông. Bấm một mình thì nút đó vẫn có tác dụng như thường, nhưng ứng dụng khác chỉ nhận được lần nhấn khi bạn nhả nút hoặc rê chuột. Nếu trò chơi hay phần mềm của bạn cần giữ yên nút đó, hãy chọn nút đè khác.

Muốn bỏ combo, chọn một mục khác ở dòng **Chuột** rồi bấm **Save popups**.

## Câu hỏi thường gặp

### Panel biến mất, mở lại ở đâu?

Nhấp phải vào biểu tượng AppManager ở khay hệ thống, chọn **Hiển thị toàn bộ panel**. Khi AppManager đang chạy, mở `AppManager.exe` lần nữa cũng làm mọi panel hiện ra.

Nếu bạn thoát AppManager rồi mở lại, những panel đã tắt bằng nút **X** vẫn tắt.

Bấm chuột trái vào biểu tượng thì ẩn hoặc hiện tất cả: còn panel nào đang hiện thì mọi panel bị ẩn, đã ẩn hết thì mọi panel hiện lại.

### Panel nằm ở màn hình khác, làm sao kéo về?

Nhấp phải vào biểu tượng ở khay, chọn **Chuyển toàn panel đến màn hình chính**.

### Tôi đang dùng phiên bản nào?

Nhấp phải vào biểu tượng ở khay hoặc vào panel. Dòng **Quản lý app** ghi số phiên bản.

### Lên bản mới có mất dữ liệu không?

Không, nếu bạn giữ nguyên thư mục cũ. Thoát AppManager bằng **Thoát** ở menu khay, rồi giải nén bản mới đè lên. Đừng xóa các file khác trong thư mục, vì đó là icon và cài đặt của bạn.

### Popup không gõ chữ hay gửi phím vào một ứng dụng

Windows chặn thao tác này khi ứng dụng kia chạy bằng quyền quản trị. Hãy mở ứng dụng đó theo cách bình thường.

Trong **Multi Action**, **Text** hoặc **Hotkey** đặt ngay sau bước mở Remote Desktop cũng không chạy được.

### Làm sao biết file tải về còn nguyên vẹn?

Mỗi bản phát hành có file `.sha256` đi kèm. Mở PowerShell tại thư mục chứa file ZIP và chạy:

```powershell
Get-FileHash -Algorithm SHA256 .\AppManager_v*.zip
```

So kết quả với nội dung file `.sha256`, không phân biệt chữ hoa và chữ thường. Nếu khác nhau, đừng chạy mà hãy tải lại.

### Tôi muốn xem hướng dẫn đầy đủ

Nhấp phải vào panel, chọn **Hướng dẫn sử dụng**.

## Dữ liệu của bạn

- Icon, cài đặt và ảnh bạn thêm nằm trên máy, trong thư mục chứa `AppManager.exe`. Muốn sao lưu, thoát ứng dụng rồi chép cả thư mục.
- AppManager chỉ chụp màn hình khi bạn chọn nút hoặc vùng cho ô **Hotkey**, xem trước, hoặc chạy ô có chọn nút. Ứng dụng chỉ lưu phần bạn khoanh làm nút cần tìm, trên máy của bạn.
- AppManager không gửi dữ liệu của bạn cho tác giả.
- Ứng dụng chỉ tự kết nối Internet để lấy icon cho ô **Website**. Khi đó nó mở trang chủ của địa chỉ bạn nhập hoặc dán, ví dụ `https://example.com/`.
- Khi chạy, .NET giải nén các file cần thiết vào `%TEMP%\.net\AppManager`.

Để gỡ bỏ, tắt **Khởi động cùng windows** trong **Setting** nếu bạn đã bật, thoát ứng dụng rồi xóa thư mục.

## Thành phần bên thứ ba

| Thành phần | Chủ sở hữu | Giấy phép |
| --- | --- | --- |
| [Markdig](https://github.com/xoofx/markdig) 0.37.0 | Alexandre Mutel | BSD 2-Clause |
| [Material Icons](https://fonts.google.com/icons) | Google LLC | Apache 2.0 |
| [.NET 8 runtime và WPF](https://dotnet.microsoft.com/) | .NET Foundation and Contributors, Microsoft | MIT; một số file theo .NET Library License và Windows SDK License |

Nguyên văn giấy phép nằm trong [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) và trong gói tải về. AppManager là dự án độc lập, không liên kết với và không được chứng thực bởi Google hay Microsoft. Các tên và nhãn hiệu thuộc về chủ sở hữu tương ứng.

## Giấy phép

© 2026 Kmaster Kien Nguyen. Bảo lưu mọi quyền.

| Được phép | Không được phép khi chưa có văn bản đồng ý |
| --- | --- |
| Dùng miễn phí ngoài mục đích thương mại | Bán, cho thuê hoặc dùng cho mục đích thương mại |
| Chia sẻ miễn phí nguyên vẹn gói phát hành | Sửa đổi, dịch ngược hoặc tạo sản phẩm phái sinh |

Các giới hạn này không áp dụng cho thành phần bên thứ ba, vốn theo giấy phép riêng. Phần mềm được cung cấp "nguyên trạng", không kèm bảo đảm. Nội dung đầy đủ nằm trong [LICENSE](LICENSE).

Repository này chỉ chứa bản phát hành, không chứa mã nguồn. Góp ý và báo lỗi tại [Issues](https://github.com/kienkmaster/AppManager-Release/issues).
