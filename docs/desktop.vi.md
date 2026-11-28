---
source_sha: "f8bc977a8b57"
---

# Ứng dụng máy tính { #the-desktop-app }

OAuth gốc dùng PKCE S256. Ứng dụng giữ riêng một verifier; callback chỉ mang challenge công khai của nó. Verifier được gửi trong phần thân của yêu cầu trao đổi, không bao giờ nằm trong URL. Đăng xuất sẽ xóa các bản xem trước thông báo gốc trên điện thoại.

Hủy liên kết, đăng xuất hoặc đổi máy chủ sẽ xóa các thư mục đã cho phép, dịch vụ cục bộ, cùng các đồng ý cho toàn bộ máy tính và cho màn hình. Khi ghép nối, ứng dụng hiển thị trước tài khoản rồi mới dùng mã dùng một lần. Quyền thư mục dùng chung của tác vụ định kỳ vẫn còn sau khi phiên hết hạn và khi ghép nối lại với cùng tài khoản đã xác minh và cùng máy chủ. Các quyền này không có hiệu lực cho đến khi danh tính đó được xác minh lại; hủy liên kết rõ ràng, đăng xuất hoặc đổi máy chủ/tài khoản sẽ gỡ chúng.

Một agent ủy quyền đã xuất bản cần đến máy tính này có thể xin quyền ngay trong cùng cuộc trò chuyện, kể cả khi agent chính của nó chạy trên đám mây. Sự đồng ý thuộc về agent chính khởi động run. Agent ủy quyền lập trình cục bộ xin toàn quyền truy cập; agent ủy quyền lồng nhau dùng workspace thiết bị đã được duyệt đó mà không chia sẻ nó với các agent ủy quyền trên đám mây không liên quan. Hủy một lệnh hoặc để lệnh hết thời gian cũng kết thúc luôn các tiến trình con cháu của nó.

AgenticOS chạy trong trình duyệt, và đa số mọi người dùng nó như vậy. Ứng dụng máy tính
dành cho ai muốn có nhiều hơn ngay trên máy của mình: console trong một cửa sổ
riêng, hỏi nhanh từ bất cứ đâu, blobby trên màn hình nền, và - phần mà trình duyệt
không làm được - các agent của chính người đó làm việc trong một thư mục trên máy tính này và trên
màn hình của nó. Nền tảng không cần đến ứng dụng này cho bất cứ việc gì.

> **Ảnh chụp màn hình đang chờ — ứng dụng máy tính, blobby và hỏi nhanh.**

Ứng dụng bên trong cửa sổ chính là console Next.js mà máy chủ vẫn phục vụ,
được tải từ máy chủ, nên nó mang cùng cơ chế đăng nhập, cùng các
quyền và cùng các kiểm tra tenant như một tab trình duyệt. Đó là một
lớp vỏ [Tauri](https://tauri.app) trong `desktop/`.

!!! note "Đây là lớp vỏ, không phải bản build của frontend"

    `frontend/` là một ứng dụng Next.js có phần chạy phía máy chủ - các route handler
    chuyển tiếp đến backend, cookie phiên do chúng đặt, middleware chọn
    ngôn ngữ, và các trang được dựng trên máy chủ. Không phần nào trong đó chạy được bên trong
    một tệp nhị phân máy tính, nên lớp vỏ không cố làm vậy: nó mở URL của bản triển khai giống như
    trình duyệt. Thứ bạn cài đặt là bản triển khai; ứng dụng là cách bạn mở nó.

Khi chưa có tùy chọn đã lưu, ứng dụng máy tính khởi động với giao diện **System** và kiểu
**Glass**. Giao diện hoặc kiểu đã được lưu rõ ràng sẽ được ưu tiên.

Trong **Điều khiển trò chuyện → Điều khiển máy tính**, chọn **Máy tính này** để cấp cho cuộc trò chuyện này công cụ chụp màn hình, chuột và bàn phím, kể cả khi agent không có liên kết Computer use. Lựa chọn này độc lập với Trình duyệt và Làm việc trên: nó không cấp quyền truy cập thư mục hay lệnh, và agent đã xuất bản vẫn giữ nguyên. Người khởi tạo phải có thiết bị đã ghép nối của riêng mình đang kết nối; đồng ý màn hình gốc và quyền của hệ điều hành vẫn được áp dụng.

Quay lại từ System Settings sẽ làm mới trạng thái sẵn sàng kể cả khi webview vẫn hiển thị. Nếu Screen Recording đã bật mà quyền truy cập vẫn bị từ chối, hãy thoát rồi mở lại bản đang chạy, sau đó làm mới. Quyền có thể khác nhau giữa bản build đã cài đặt và một bản thử nghiệm ad-hoc.

Tác vụ ACP cục bộ dừng lại sau 16.384 sự kiện gửi đến hoặc 8 MiB cập nhật đã tuần tự hóa cộng dồn, tính cả phần phát lại phiên. Lỗi được báo rõ ràng và adapter bị đóng.

Một chốt chứng chỉ nhà phát hành đã commit đòi hỏi tài liệu ký tương ứng: thiếu MACOS_SELF_SIGNED_P12 thì bản phát hành dừng lại. Ký phát hành ad-hoc chỉ dùng được với bản phân phối không chốt chứng chỉ.

## Cài đặt ứng dụng { #installing-the-app }

Tải gói dành cho máy tính của bạn từ [bản phát hành trên GitHub](https://github.com/vstorm-co/agenticos/releases/latest). Bạn không cần Rust hay công cụ phát triển để cài một bản phát hành.

- **macOS:** chọn Apple silicon hoặc Intel, mở tệp `.dmg`, rồi kéo AgenticOS vào **Applications** theo mũi tên. Khởi chạy từ Applications và đẩy ổ đĩa ảnh ra.
- **macOS không có cảnh báo:** `curl -fsSL https://raw.githubusercontent.com/vstorm-co/agenticos/main/scripts/install_macos.sh | bash` tải bản phát hành, đối chiếu SHA-256 của nó với giá trị được công bố kèm theo, sao chép ứng dụng vào Applications và xóa cờ tải xuống khỏi riêng ứng dụng đó. `brew install --cask vstorm-co/agenticos/agenticos` làm điều tương tự thông qua [tap của dự án](https://github.com/vstorm-co/homebrew-agenticos). Các bản phát hành không được Apple notarize, nên tệp `.dmg` tải bằng trình duyệt vẫn yêu cầu **Open Anyway**. Khi dự án chốt chứng chỉ dùng để ký các bản phát hành (`scripts/macos_signing_identity.txt`), script cũng từ chối ứng dụng được ký bằng bất kỳ chứng chỉ nào khác.
- **Windows:** mở trình cài đặt `setup.exe`. Nó theo ngôn ngữ hệ thống của bạn và cài cho riêng người dùng của bạn mà không cần quyền quản trị. Mở AgenticOS từ menu Start. Gói `.msi` cũng có sẵn cho các bản triển khai được quản lý tập trung.
- **Linux:** mở gói `.deb` hoặc `.rpm` bằng trình cài phần mềm của bản phân phối. Để cài dạng di động, đánh dấu tệp `.AppImage` là có thể thực thi trong thuộc tính tệp rồi mở nó.

Lần khởi chạy đầu tiên hướng dẫn bạn kết nối đến một máy chủ hoặc tạo một instance cục bộ. Chỉ instance cục bộ mới cần Docker; trình hướng dẫn tự phát hiện và đề nghị tải xuống khi chưa có. Việc cài đặt không cấp quyền truy cập màn hình hay micro.

[Vì sao macOS hiển thị cảnh báo này](howto/macos-warning.md).

### Widget màn hình nền trên macOS { #desktop-widgets-on-macos }

Trên macOS 14 trở lên, khởi chạy ứng dụng đã cài một lần, rồi nhấp chuột phải vào màn hình nền, chọn **Edit Widgets** và tìm **AgenticOS**. Widget nhỏ mở Hỏi nhanh; widget vừa mở thêm Trò chuyện, Hộp thư đến và Hoạt động. Widget theo giao diện hệ thống và chỉ chứa lối tắt, không có dữ liệu tài khoản. Nhấp vào widget không bao giờ bắt đầu ghi âm hay một cuộc gọi.

CI phát hành build các gói gốc cho Mac (Apple silicon và Intel), Windows và Linux. Gói macOS dùng chứng chỉ tự ký ổn định đã cấu hình, chỉ ký ad-hoc với bản phân phối không chốt chứng chỉ. Các bản build này không được Apple notarize. Sau khi sao chép ứng dụng vào Applications, hãy thử mở nó một lần. Nếu macOS chặn vì không xác minh được nhà phát triển, chọn **System Settings → Privacy & Security → Open Anyway** và xác nhận. Máy tính được quản lý tập trung có thể cấm ngoại lệ này. Xem [hướng dẫn của Apple](https://support.apple.com/en-us/102445). Các bản tải xuống của trình cập nhật vẫn đòi hỏi chữ ký hợp lệ từ khóa trình cập nhật của bản phát hành.

Sau một bản cập nhật ad-hoc, macOS có thể hỏi lại quyền micro, Screen Recording, Accessibility hoặc Keychain. Nếu mất ghép nối thiết bị, hãy kết nối lại thiết bị. Chữ ký trình cập nhật xác minh gói nhưng không cung cấp danh tính ký Apple ổn định.

Khi workflow phát hành có chứng chỉ tự ký ổn định (`scripts/create_macos_signing_cert.sh` tạo ra một chứng chỉ như vậy), macOS giữ quyền Screen Recording và Microphone qua các bản cập nhật, vì các quyền đó gắn với danh tính ký. Hãy tạo nó một lần và không bao giờ thay thế: chứng chỉ mới sẽ hỏi lại mọi người dùng. Tự ký không gỡ được cảnh báo Gatekeeper; chỉ ký Developer ID và notarize mới làm được.

## Gói Arch Linux gốc { #native-arch-linux-package }

Tải `agenticos-VERSION-1-x86_64.pkg.tar.zst` từ bản phát hành trên GitHub và cài bằng `sudo pacman -U ./agenticos-VERSION-1-x86_64.pkg.tar.zst`. Thay `VERSION` bằng số phiên bản phát hành. Pacman giải quyết các phụ thuộc hệ thống đã khai báo, gồm cả WebKitGTK 4.1. Gói này không đóng kèm WebKitGTK hay thư viện client Wayland.

Tải `SHA256SUMS.arch` cạnh gói và kiểm tra bằng `sha256sum -c SHA256SUMS.arch` trước khi cài đặt. Các gói phát hành này không được ký bởi keyring của Arch Linux.

Nâng cấp bằng cách tải gói mới hơn và chạy cùng lệnh `pacman -U`. Gỡ bằng `sudo pacman -R agenticos`; cài đặt cá nhân vẫn nằm trong thư mục home của bạn. **Check for Updates…** giải thích chính sách trình quản lý gói này thay vì tải một AppImage. Không có kho pacman tự động hay bản phát hành AUR chính thức.

Công thức được duy trì là `packaging/arch/PKGBUILD.in`. `scripts/build_arch_package.sh OUTPUT_DIRECTORY` tạo một công thức có đánh phiên bản và một kho lưu trữ có checksum từ commit Git hiện tại, rồi chạy makepkg với tư cách người dùng thường. Hãy build trong một môi trường Arch x86_64 đã cập nhật, có cài các phụ thuộc build và runtime của công thức. Workflow phát hành lặp lại bản build này cho mỗi bản phát hành nền tảng; các phụ thuộc hệ thống cuốn chiếu được giải quyết tại thời điểm build.

Job CI Arch gốc cài gói, nâng revision của gói, kiểm tra quyền sở hữu và việc gỡ, rồi chạy kiểm tra hiển thị WebKit cô lập của tệp thực thi đã cài dưới Xvfb/X11 và Weston/Wayland không giao diện. Artifact `arch-native` của nó ghi lại đường dẫn thư viện, phiên bản gói và log hiển thị. Các kiểm tra hiển thị bằng phần mềm này không xác lập khả năng tương thích với mọi GPU vật lý, phiên bản Mesa, compositor hay bản cài CachyOS.

## Chạy ứng dụng { #running-it }

Trình hướng dẫn lần chạy đầu bắt đầu bằng việc chọn ngôn ngữ và chọn tạo một
workspace cục bộ hay kết nối đến máy chủ của tổ chức bạn. Screen Recording,
Accessibility và Microphone là các tính năng tùy chọn, được đề nghị qua Mức sẵn sàng của ứng dụng
hoặc khi dùng đến, chứ không phải bước bắt buộc trước khi chọn kết nối.

Khi kết nối ứng dụng máy tính, bạn có thể dán liên kết lời mời gốc thay vì chỉ địa chỉ máy chủ. Ứng dụng kết nối đến máy chủ của liên kết đó và mở lời mời, giữ nguyên đích đến qua bước đăng nhập. Nó không tự động chấp nhận lời mời hay lưu token của lời mời trong cài đặt gốc. Bước xem lại kết nối tùy chọn chờ đến khi lời mời hoàn tất.

Phần khởi động gốc hỗ trợ tiếng Anh, Ba Lan, Đức, Thổ Nhĩ Kỳ và Bồ Đào Nha (Brazil); console có thêm
tiếng Pháp và Hà Lan. Lựa chọn
gốc của bạn được chuyển sang console; ngôn ngữ đã lưu của tài khoản có sẵn
vẫn được ưu tiên. Thiết lập cục bộ chỉ hỏi một tên workspace; tên
tổ chức riêng là tùy chọn nâng cao. Sau bước xem lại kết nối, **Bắt đầu**
mở luồng tác vụ đầu tiên chung. Một workspace cục bộ vẫn có thể gửi dữ liệu đến
một provider AI từ xa; chỉ cài đặt cục bộ không có nghĩa là AI ngoại tuyến.

Rust từ [rustup](https://rustup.rs) và webview của nền tảng - WebKit trên macOS,
WebView2 trên Windows, WebKitGTK trên Linux - là các điều kiện tiên quyết; trang
[điều kiện tiên quyết](https://v2.tauri.app/start/prerequisites/) của chính Tauri có danh sách
theo từng nền tảng. Tauri CLI được chốt phiên bản trong `desktop/package.json`, và `make install` tải nó
cùng mọi thứ khác.

```bash
make desktop-dev     # opens the shell
make desktop-build   # a .app / .dmg, .msi or .deb/.AppImage for this machine
make desktop-check   # rustfmt, clippy with warnings denied, and the tests
```

Lần khởi chạy đầu tiên hỏi AgenticOS ở đâu:

- **Trên máy tính này.** Ứng dụng kiểm tra Docker, dựng các image đã phát hành
  với console và API chỉ trên loopback, tạo tổ chức của bạn và
  chủ sở hữu của nó, và từ đó trở đi khởi động, dừng và cập nhật stack đó từ thanh menu.
- **Trên máy chủ của tổ chức bạn.** Nhập địa chỉ của nó; một tên máy chủ trơn
  (`agenticos.acme.com`) được mở qua HTTPS. Bạn đăng nhập qua trình duyệt
  của chính mình (xem [Đăng nhập](#signing-in)).

!!! warning "`http://` thuần chỉ dành cho chính máy này"

    `localhost`, `127.0.0.1` và `::1` có thể được truy cập không mã hóa; mọi máy chủ khác
    đều bị từ chối cho đến khi dùng `https://`. Console gửi mật khẩu và nhận
    token về trên kết nối đó, và mạng LAN chính là nơi người khác có thể
    đọc được nó.

Địa chỉ không có gì phản hồi cũng bị từ chối: lớp vỏ mở một kết nối TCP
trước khi trỏ webview đến bất cứ đâu, vì WebKit hiển thị một kết nối bị từ chối
thành một cửa sổ trắng trống.

Cài đặt nằm trong `server.json` ở thư mục cấu hình của nền tảng dành cho
ứng dụng - `~/Library/Application Support/co.vstorm.agenticos/` trên macOS,
`%APPDATA%\\co.vstorm.agenticos\\` trên Windows, `~/.config/co.vstorm.agenticos/` trên
Linux. Tệp không còn phân tích được sẽ được để riêng thành `server.json.invalid` và một
tệp mới được ghi. Máy chủ được đổi trong **Settings…** (`⌘,`), từ
menu khay hệ thống, hoặc bằng cách khởi chạy với `--server <address>`.

**Đổi máy chủ…** nằm trong menu thả xuống của tài khoản ở cuối thanh bên
console. Mở tên tài khoản của bạn hoặc ảnh đại diện trên thanh bên đã thu gọn, rồi
chọn nó để mở biểu mẫu kết nối. Mục này vẫn dùng được khi blobby bị ẩn.

### Docker và nhiều instance cục bộ { #docker-and-multiple-local-instances }

Tạo một instance sẽ mở một bước riêng với các trường workspace, chủ sở hữu và
provider được nhóm lại. **Hủy** quay về danh sách instance. Blobby được ẩn
trong lúc thiết lập và quay lại cùng console, theo cài đặt hiển thị đã lưu của nó.

Chọn **Set up this computer** để chuẩn bị runtime cục bộ. AgenticOS tải
Docker Desktop 4.97.0 phù hợp với bộ xử lý của bạn và kiểm tra checksum SHA-256 đã chốt của nó.
macOS kiểm tra trình cài đặt bằng Gatekeeper, xác minh danh tính ký của Docker Inc
và yêu cầu ủy quyền hệ thống.
Windows chạy trình cài đặt đã ký; các tính năng WSL còn thiếu được chuẩn bị với sự
ủy quyền của hệ thống. Khởi động lại Windows khi được yêu cầu và mở lại AgenticOS để tiếp tục.
Ubuntu, Debian và Fedora x86-64 dùng trình cài gói của hệ thống. Hãy hoàn tất
các điều khoản lần chạy đầu của chính Docker.

Trên Linux, bước thiết lập thêm nguồn gói đã ký của Docker
khi chưa có và yêu cầu ủy quyền quản trị viên cho các gói và quyền truy cập KVM.
Khởi động lại khi được yêu cầu. Một lần kiểm tra trạng thái đơn thuần không bao giờ cài phần mềm.

Trước khi cài đặt, AgenticOS kiểm tra có 4 GB dung lượng trống; stack cục bộ
cũng cần ít nhất 3 GB bộ nhớ mà engine của nó thấy được. Đây là các kiểm tra
khi khởi động, không phải bảo đảm về sizing cho khối lượng công việc. Tải image có hiển thị tiến độ và có
giới hạn 30 phút. **Thử lại** tiếp tục cùng instance đó với các khóa hiện có của nó.
Máy chủ không cần Git, Python, uv và Node.js cho việc dùng ứng dụng thông thường.

Instance mới chốt phiên bản nền tảng đi kèm ứng dụng. Cập nhật ứng dụng máy tính
không âm thầm thay phiên bản của một instance đang chạy. **Update local workspace** tải
các image nền tảng tương ứng, tạm dừng các tiến trình ghi và sao lưu cơ sở dữ liệu, media và
khóa của bản triển khai vào thư mục `backups/` riêng tư của instance trước khi áp dụng
bản cập nhật. Sao lưu thất bại sẽ chặn bản cập nhật. Bản sao lưu chứa dữ liệu cá nhân và
phải được bảo vệ. Migration thất bại sẽ được báo; việc hạ cấp cơ sở dữ liệu không
diễn ra tự động.

Mở AgenticOS sẽ tự động khởi động lại workspace cục bộ được quản lý đã lưu khi
nó đang dừng, gồm cả runtime máy tính đã cài trên các hệ thống được hỗ trợ. Máy chủ bên ngoài và
các stack phát triển không được quản lý thì không được khởi động. Ứng dụng truyền thư mục CLI và
credential-helper của Docker cho các tiến trình con, kể cả khi khởi chạy từ Finder;
bạn không cần sửa cấu hình thông tin xác thực của Docker hay profile shell.

Image sản phẩm công khai dùng một cấu hình registry ẩn danh riêng, tránh
các lời nhắc của credential-helper và keychain. Cấu hình Docker hiện có của bạn giữ
nguyên. Cài đặt cục bộ từ chối các context trỏ đến một engine từ xa.

Chọn **New instance**, đặt tên và nhập tổ chức cùng chủ sở hữu của nó. Ứng dụng
gán các cổng loopback còn trống và tạo một dự án Compose riêng với cơ sở dữ liệu,
volume media, mạng, thư mục workspace và khóa bản triển khai của riêng nó. Cookie
phiên cục bộ có không gian tên theo instance, nên chuyển giữa các bản cài không
thay mất đăng nhập của bản khác. Image frontend phải có hỗ trợ này;
bước thiết lập từ chối image cũ hơn trước khi tạo chủ sở hữu hoặc mở phiên.

Màn hình cục bộ liệt kê các instance đã lưu, địa chỉ của chúng và chúng có đang
chạy hay không. **Start and connect** khởi động instance đã chọn; **Hoàn tất thiết lập**
thử lại một bản cài bị gián đoạn bằng các tệp và khóa hiện có của nó. Start và Stop trên thanh
menu tác động lên instance được quản lý đang kết nối. **Update local workspace…** mở trình chọn instance cục bộ. Kết nối
đến một stack phát triển được khởi động từ bên ngoài không khiến ứng dụng quản lý nó.

Một instance cục bộ chạy API, worker, console, cơ sở dữ liệu và Redis,
và không có dịch vụ sandbox, dịch vụ trình duyệt hay object store. Agent nhận
workspace chỉ có tệp. Trong **Điều khiển trò chuyện → Công cụ và tệp**, chọn
**Làm việc trên → Máy tính này** để truy cập thư mục và **Trình duyệt → Trình duyệt trên máy**
để duyệt web. **Điều khiển máy tính** cấp quyền truy cập màn hình, chuột và bàn phím một cách riêng biệt.

Metadata nằm trong `local-instances.json` ở thư mục cấu hình; tệp của instance
mới nằm dưới `local-stacks/<id>/` trong thư mục dữ liệu của ứng dụng. Các bản cài
`local-stack/` hiện có giữ nguyên dự án Compose và dữ liệu ban đầu.
Mật khẩu và khóa provider được truyền cho bootstrap mà không lưu chúng trong
các tệp này hay đưa lên dòng lệnh Docker. Khóa bản triển khai nằm
trong `.env` riêng tư của instance; khóa provider được lưu trong vault của máy chủ.
Các điều khiển thiết lập gốc dùng chỉ báo tiêu điểm bàn phím trung tính và không
tự động đặt tiêu điểm vào các nút lựa chọn.

Ứng dụng máy tính và workspace được cập nhật riêng. Trong menu chính của macOS, chọn
**AgenticOS → Update local workspace…**; trên Windows và Linux, dùng menu khay hệ thống.
Cùng thao tác đó có sẵn cạnh mỗi instance đã cài trong **Đổi máy chủ… →
On this computer**. Trình chọn hiển thị phiên bản ứng dụng máy tính, phiên bản đã cấu hình
của từng workspace và đích cập nhật đi kèm ứng dụng. Một workspace cũ hơn không chốt phiên bản
hiển thị phiên bản là không xác định; trình cập nhật vẫn kiểm tra nó trước khi
thay đổi bất cứ điều gì. Workspace mới hơn không thể bị hạ cấp. Một workspace đang ở bản hiện hành có **Reapply workspace update** để khôi phục sau một lần khởi động lại hoặc migration bị gián đoạn.

Chọn **Update local workspace**, rồi xác nhận thông báo gốc về sao lưu và khởi động
lại. Trình chọn báo tiến độ tải image, sao lưu và khởi động lại, rồi
cho phép bạn kết nối lại. Khi thất bại, nó hiển thị lỗi và cho phép thử lại; hủy
thì workspace giữ nguyên. **Check for Updates…** chỉ cập nhật ứng dụng
máy tính và chỉ bạn đến thao tác workspace riêng, kể cả khi ứng dụng
đã ở bản hiện hành. Cách này hoạt động cả khi console đang kết nối cũ hơn.

## Thiết lập kết nối và mức sẵn sàng của ứng dụng { #connection-setup-and-app-readiness }

Menu tài khoản cũng mở trực tiếp **Mức sẵn sàng của ứng dụng**, kể cả từ cài đặt Desktop. Danh sách kiểm tra thay cho bộ đếm thiết lập nổi để nó không bao giờ che các điều khiển của trang.

Màn hình xem lại kết nối được đặt giữa trên chất liệu kính gốc, kể cả khi
console dùng một kiểu mờ đục đã lưu. Các hàng trạng thái vẫn hiện trong lúc kiểm tra.
Kết nối và Tiếp tục hiển thị tiến độ ngay; trang Tổng quan được tải trước
trong khi bạn xem lại thiết lập. Hiệu ứng xuất hiện tôn trọng Reduce Motion.

Kết nối đến một máy chủ sẽ mở **Mức sẵn sàng của ứng dụng**, kể cả với tài khoản có sẵn.
Nó kiểm tra đăng nhập, kết nối máy tính, một agent đã xuất bản sẵn dùng, model
trợ lý, phím tắt và quyền macOS. Quyền chỉ được yêu cầu
khi bạn chọn **Bật**. Bạn có thể tiếp tục khi các mục tùy chọn chưa xong và
quay lại từ **Cài đặt → Ứng dụng máy tính** hoặc menu gốc **Activity & Access**.
Console ghi nhớ việc bạn đã bỏ qua màn hình xem lại theo từng tài khoản, tổ chức và máy chủ;
một kết nối mới rõ ràng sẽ đưa ra một lần xem lại mới. Lỗi trạng thái vẫn hiển thị
và có thể thử lại. Quay lại từ System Settings sẽ làm mới các kiểm tra quyền.

Lỗi chụp màn hình và điều khiển màn hình chỉ đến Screen Recording hoặc Accessibility;
lỗi micro trong Hỏi nhanh liên kết đến cùng màn hình sẵn sàng đó. Sau khi cấp
Screen Recording, phần sửa lỗi chụp màn hình lại đưa ra trình chọn vùng tương tác.
macOS có thể yêu cầu khởi động lại ứng dụng trước khi quyền vừa thay đổi có hiệu lực.

**Cài đặt → Ứng dụng máy tính → Thông báo** điều khiển các run hoàn tất, thất bại,
phê duyệt, câu hỏi và các cập nhật khác. Bản xem trước bị ẩn theo mặc định; thông báo
phê duyệt riêng tư mở ứng dụng để xem lại yêu cầu thay vì cho phép
duyệt mà không nhìn thấy nội dung. Cài đặt trò chuyện có thể tắt thông báo cho cuộc trò chuyện đó.
Thông báo bị chặn khi cuộc trò chuyện của nó đang được đặt tiêu điểm trong console
hoặc Hỏi nhanh. Quyền thông báo và cài đặt Focus của hệ điều hành vẫn quyết định việc gửi.

**Activity & Access** liệt kê công việc đang diễn ra và các yêu cầu cần chú ý. Mở một
mục để tiếp tục trong console; **Dừng** có sẵn khi ứng dụng này giữ kết nối
khởi tạo của cuộc trò chuyện. Các run khác trên máy chủ vẫn truy cập được qua
**Mở**. Menu này cũng thu hồi từng quyền thư mục hoặc quyền toàn bộ máy tính và
trả lại quyền điều khiển màn hình cho bạn.

Phần đầu có **Trò chuyện mới** (`⌘N` hoặc `Ctrl+N`), **Tiếp tục trong bảng điều khiển** và
**Đóng**. Trò chuyện mới xóa lựa chọn cuộc trò chuyện trước và ngữ cảnh bản nháp;
ô soạn thảo nằm dưới bản ghi hội thoại với nút gửi hiển thị rõ.

Hỏi nhanh hỗ trợ `@mention` với cùng các tài nguyên sẵn có như ô soạn thảo trò chuyện.
Dùng phím mũi tên và Enter hoặc Tab để chọn; Escape đóng các gợi ý trước tiên.
Xóa một mention sẽ gỡ liên kết tài nguyên của nó khỏi tin nhắn tiếp theo.

## Một ứng dụng, không phải một tab { #an-application-not-a-tab }

Trên macOS, các liên kết yêu cầu cửa sổ mới, gồm cả **Open in a New Window**, được mở trong trình duyệt mặc định. Chỉ địa chỉ HTTP(S) không chứa thông tin xác thực nhúng mới được chuyển tiếp; cửa sổ popup nhúng không được tạo. Trình duyệt có phiên đăng nhập riêng, nên một liên kết console riêng tư có thể yêu cầu bạn đăng nhập lại.

Trên macOS, thanh bên của console chứa các nút đèn giao thông và dùng để kéo cửa sổ,
cửa sổ ghi nhớ kích thước và vị trí, và đóng cửa sổ vẫn giữ ứng dụng trên thanh menu.
Thanh menu có File, Edit, View, Go (`⌘1`-`⌘5`, `⌘[` và `⌘]`) và Window; menu khay
hệ thống làm điều tương tự trên Windows và Linux. Thông báo gốc có nút Approve và
Reject cho một phê duyệt đang chờ, và Dock hoặc thanh tác vụ hiển thị số mục đang chờ.
**Cài đặt → Ứng dụng máy tính** mở ứng dụng khi đăng nhập, giữ nó chạy khi cửa sổ
đã đóng, và bật hoặc tắt huy hiệu số.

Phía trên phần nội dung có một hàng dành riêng để kéo cửa sổ, nằm ngoài vùng cuộn,
nhờ đó các thao tác trên trang và nút đóng bảng vẫn nhấp được. Nút mở Architect trên web
nằm gọn ở mép phải của console máy tính và trượt ra khi di chuột qua,
để góc màn hình trống cho các thao tác trên thẻ và Blobby gốc.

Trò chuyện lấp đầy vùng nội dung từ trên xuống, không có hàng kéo dành riêng hay phần
đệm của trang. Kéo cửa sổ từ phần đầu danh sách trò chuyện; các nút ở đó vẫn nhấp được.

**Giao diện** trong menu tài khoản có cả chế độ sáng/tối lẫn Standard,
Glass, Graphite, Midnight và Paper, kèm bản xem trước. Nút mở hiển thị tên kiểu
hiện tại. Đây là cùng các lựa chọn như **Cài đặt → Hồ sơ → Giao diện**; đổi
kiểu vẫn giữ chế độ màu và còn nguyên sau khi khởi động lại ứng dụng.

**Agent đã ghim**: trang của một agent có Ghim vào Dock (ở nơi khác là Ghim vào thanh tác vụ).
Agent đã ghim nằm trong menu của Dock và menu khay hệ thống, chỉ một cú nhấp là có cuộc trò chuyện mới
với nó. Thả một tệp lên biểu tượng Dock, hoặc lên blobby, sẽ bắt đầu một cuộc trò chuyện có
tệp đó đính kèm.

## Blobby { #blobby }

Một sinh vật theo phong cách ảnh đại diện của agent, ngồi trên màn hình nền khi console
đang mở, thu nhỏ hoặc đã đóng: một trong sáu nhân vật, gương mặt của một agent của bạn,
hoặc một gương mặt của riêng bạn. Nó báo khi có phê duyệt đang chờ, có mục mới trong
hộp thư đến hoặc các run của bạn đang chạy, và mở mục đó khi được nhấp. Kéo nó đi bất cứ đâu;
chụm ngón tay trên nó, cuộn trên nó khi giữ `⌘` hoặc dùng thanh trượt trong Cài đặt để đổi kích thước.
Tab riêng của nó trong Cài đặt chọn nhân vật, mức độ nói nhiều và việc nó có hiển thị
hoạt động hay không.

Cửa sổ của nó trong suốt, điều mà trên macOS cần `macOSPrivateApi` trong
`tauri.conf.json` - và điều đó loại trừ Mac App Store, vốn không phải nơi một console
tự lưu trữ hướng tới.

## Hỏi nhanh và giọng nói { #quick-ask-and-voice }

**Open AgenticOS** (`⌘⇧O` trên macOS, `Ctrl+Shift+O` ở nơi khác) đưa console
lên trước từ bất kỳ ứng dụng nào. Đổi hoặc xóa phím tắt này trong **Cài đặt → Phím tắt**. Menu thanh menu,
khay hệ thống và Blobby hiển thị các phím tắt đang dùng để mở AgenticOS, Hỏi nhanh
và Chụp màn hình vào trò chuyện mới, và cập nhật khi một tổ hợp phím thay đổi. Phím tắt
không đăng ký được sẽ không được hiển thị trong menu.

**Hỏi nhanh** (`⌥Space`, có thể gán lại) mở một bảng nổi để hỏi bất kỳ agent nào từ
bất cứ đâu, mà không đưa console lên trước. Trên macOS nó có thể mang theo thứ bạn
đang xem: văn bản đã chọn trong ứng dụng khác, bộ nhớ tạm, hoặc các tệp
đã chọn trong Finder, mỗi thứ được hiển thị trước khi gửi và chỉ khi bạn đã cho phép
AgenticOS đọc vùng chọn.

Giữ `⌥⇧Space` để đọc chính tả vào Hỏi nhanh; cuộc gọi thoại với agent mặc định có
phím tắt riêng. **Cài đặt → Phím tắt** gán lại tất cả: một tổ hợp
cần ít nhất một phím bổ trợ, tổ hợp mà ứng dụng khác đã giữ sẽ bị từ chối và
tổ hợp cũ được giữ lại, còn **Xóa chọn** tắt nó đi.

**Chụp màn hình vào trò chuyện mới** (`⌘⇧A`) hiển thị con trỏ chữ thập của hệ thống; vùng bạn
chọn được đưa vào một cuộc trò chuyện mới, đã đính kèm sẵn. Lần nhấn đầu tiên xin macOS quyền
Screen Recording, quyền này có hiệu lực sau khi khởi động lại.

Hỏi nhanh giữ toàn bộ bản ghi hội thoại: câu hỏi của bạn, các câu trả lời trước, hoạt động
công cụ được stream và kết quả đều dùng trình hiển thị tin nhắn của console. Yêu cầu phê duyệt, câu hỏi
tiếp theo và yêu cầu kết nối có thể được xử lý ngay trong bảng. Văn bản ngoại tuyến đang xếp hàng
vẫn hiển thị và nút dừng sẽ dừng run. Tệp đính kèm và nguồn được trích dẫn mở
trong bảng; cuộn lên sẽ tạm dừng việc tự động bám theo cho đến khi bạn quay về cuối.

Dùng nút kẹp giấy để chọn tệp, dán một hình ảnh từ bộ nhớ tạm, hoặc thả tệp
vào Hỏi nhanh. Tệp đính kèm hiển thị trước khi gửi và có thể gỡ từng tệp.
Giới hạn tải lên trong trò chuyện của bản triển khai cũng áp dụng ở đây. Việc gửi và bắt đầu trò chuyện mới
chờ các lượt tải lên hoàn tất; một lượt tải lên thất bại vẫn giữ bản nháp của bạn. Bạn có thể gửi tệp
mà không cần thêm văn bản.

Nút ghim giữ Hỏi nhanh nằm trên các ứng dụng khác khi bạn nhấp ra chỗ khác.
Bỏ ghim để khôi phục việc tự động đóng khi mất tiêu điểm. Nút đóng, Escape
trong ô soạn thảo và phím tắt Hỏi nhanh vẫn có thể ẩn một bảng đã ghim. Trạng thái ghim
kéo dài trong phiên máy tính hiện tại, kể cả khi tải lại trang.

## Làm việc trên máy tính này { #work-on-this-computer }

Thao tác tệp cục bộ luôn tính tương đối theo một handle đang mở tới thư mục đã được duyệt. Thay một thư mục hay tệp bằng symlink không thể chuyển hướng việc ghi ra ngoài nó. Bản thân quyền đã cấp và các thư mục cha của nó được mở mà không đi theo symlink; bản xem trước và danh sách tệp dùng cùng ranh giới đó.

Điều duy nhất trình duyệt không làm được: một cuộc trò chuyện trên máy tính có thể làm việc trong một
thư mục trên chính máy tính chạy ứng dụng thay vì trên đám mây. Các công cụ tệp
và shell của agent - liệt kê, đọc, ghi, sửa, chạy - đến được thư mục đó thông qua ứng dụng.

**Liên kết máy tính một lần.** Trong cài đặt trò chuyện, chọn **Làm việc trên → Máy tính này**
để liên kết trực tiếp. Xác nhận trong hộp thoại gốc, rồi chọn một thư mục và chế độ
truy cập của nó trong cùng bảng. **Cài đặt → Ứng dụng máy tính → Máy tính này → Liên kết
máy tính này** cung cấp cùng thao tác liên kết. Ứng dụng nhận một phiên riêng
cho máy tính này và giữ refresh token trong keychain của hệ thống. Nó giữ một
WebSocket đi ra tới device hub của máy chủ (`/api/v1/ws/device`); không có gì lắng nghe
trên máy tính. **Hủy liên kết** kết thúc phiên đó; nó hỏi trước và liệt kê những gì nó
sẽ xóa.

**Chọn cho từng cuộc trò chuyện.** Trong ứng dụng máy tính, cài đặt của cuộc trò chuyện có **Làm việc trên:
Đám mây / Máy tính này**. Chọn máy tính này sẽ yêu cầu một thư mục trong trình chọn
gốc và mức độ agent được phép làm trong đó:

Máy tính này chỉ được chọn sau khi bạn duyệt một thư mục. Bộ chọn
truy cập hiển thị chế độ đã duyệt của thư mục đó; đổi chế độ sẽ mở lại trình chọn thư mục
gốc để xác nhận quyền mới. Hủy thì giữ lựa chọn trước.
Thư mục và chế độ vẫn được chọn khi đóng cài đặt và khi một cuộc trò chuyện mới nhận ID.

| Chế độ              | Agent được phép làm gì                             | Cách giữ agent trong giới hạn đó                                                                                        |
| ------------------- | -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Chỉ đọc             | Đọc tệp; không ghi gì và không chạy lệnh nào       | Ứng dụng từ chối việc ghi và lệnh                                                                                       |
| Ghi trong thư mục   | Đọc, ghi bên trong thư mục, chạy lệnh              | Lệnh chạy dưới Seatbelt trên macOS và bubblewrap trên Linux, chỉ ghi được trong thư mục và các thư mục tạm              |
| Toàn quyền truy cập | Lệnh chạy dưới danh nghĩa bạn, không có sandbox    | Mọi lệnh đều được hiển thị trong một hộp thoại gốc để bạn cho phép trước                                                |

Lệnh trong thư mục có thể đọc thư mục đã duyệt và các tệp runtime của hệ thống, nhưng không đọc được
các tệp không liên quan trong thư mục home hay thông tin xác thực ứng dụng được kế thừa. Công cụ
cần những tệp đó đòi hỏi sự đồng ý riêng cho toàn bộ máy tính. Việc đọc và ghi tệp cục bộ trực tiếp
bị giới hạn ở 10 MiB để các lượt truyền quá lớn không thể làm ngắt kết nối thiết bị.
Lượt ghi lớn hơn bị từ chối trước khi mã hóa hay gửi bất kỳ byte nào của tệp.

Windows có chỉ đọc và toàn quyền truy cập. Linux chỉ có ghi trong thư mục
khi đã cài `bwrap` có hỗ trợ `--bind-fd`. Ứng dụng giữ một handle thư mục không đi theo liên kết trong suốt quá trình khởi động sandbox, nên đổi tên thư mục hoặc thay nó bằng một liên kết tượng trưng không thể thay đổi thư mục đã duyệt. Trên Linux, biến môi trường của tác vụ được áp dụng bên trong sandbox chứ không phải cho trình khởi chạy của nó; giá trị của chúng được truyền qua một descriptor riêng.

Thư mục gốc của tác vụ định kỳ không được chứa liên kết tượng trưng hay junction. Hãy chọn thư mục thật trong trình chọn; việc tiếp nhận chạy nền không bao giờ phân giải liên kết trong đường dẫn gốc.

**Máy tính quyết định, không phải máy chủ.** Các thư mục bạn đã chọn, cùng chế độ của chúng,
được giữ trong cài đặt của ứng dụng, và mọi thao tác đều nêu một thư mục và một chế độ mà
ứng dụng đối chiếu với chúng: thư mục bạn chưa từng chọn, chế độ rộng hơn mức bạn
cho phép, hoặc đường dẫn leo ra khỏi thư mục đều bị từ chối ngay trên máy tính,
bất kể máy chủ yêu cầu gì. Lựa chọn được ghi nhớ theo từng cuộc trò chuyện. Cuộc trò chuyện mới kế thừa thư mục
và tùy chọn công cụ gần nhất cho tài khoản và tổ chức này; cài đặt dự án được
ưu tiên. Sự đồng ý cho toàn bộ máy tính được cấp trong một cuộc trò chuyện không bao giờ được kế thừa; sự đồng ý
cấp cho một agent có hiệu lực với agent đó (xem **Toàn bộ máy tính**).

**Chỉ các run của chính bạn.** Một cuộc trò chuyện chỉ đến được máy tính của bạn khi đó là cuộc trò chuyện của chính bạn -
không bao giờ là một khóa API, một khách truy cập widget hay cuộc trò chuyện của người khác - và một
[trình kích hoạt](triggers.md) chỉ đến được khi nó hành động với tư cách người tạo ra nó, người trỏ nó tới một thư mục
trên máy tính của họ trong mục **Làm việc trên** của trình kích hoạt.

**Khi máy tính vắng mặt.** Một run trò chuyện tương tác đã yêu cầu máy tính này mà thấy ứng dụng
chưa kết nối sẽ chờ tối đa mười phút, và cuộc trò chuyện sẽ báo điều đó. Một thao tác
phát hiện ứng dụng biến mất giữa chừng - gập nắp máy, đổi mạng - sẽ chờ tối đa năm
phút để nó quay lại trên cùng phiên, rồi tiếp tục. Trong khi một thao tác của run
đang diễn ra, khay hệ thống báo rằng có một agent đang làm việc trên máy tính này.

Máy chủ kiểm tra đăng nhập trước khi chuyển tiếp mỗi thao tác cục bộ. Phiên đã bị thu hồi hoặc hết hạn sẽ từ chối công việc mới; heartbeat cũng đóng các kết nối nhàn rỗi. Các thao tác đang diễn ra bị hủy khi socket của ứng dụng máy tính đóng.

Trong Builder, **Sandbox → Máy tính** lưu `backend: local` mà không có đường dẫn hay
sự đồng ý gốc. Mỗi người tự duyệt đích của mình trong cuộc trò chuyện trên máy tính. Một
agent như vậy không có workspace trên đám mây, nên **Làm việc trên** không có lựa chọn Đám mây cho nó.

Bạn có thể nhắn cho
nó trước khi cấp bất cứ quyền gì: nó trả lời những gì không cần tệp, và chỉ khi một
yêu cầu cần đến tệp của bạn thì nó mới hỏi được phép làm việc ở đâu - **Toàn bộ máy tính** hay một
thư mục. Run chờ lựa chọn của bạn, rồi cuộc trò chuyện tự tiếp tục với các tệp đó.
Câu trả lời được ghi nhớ cho agent đó trên máy tính này, nên các cuộc trò chuyện
sau của nó bắt đầu ở đó mà không hỏi lại. Trong console trên web, nơi không có máy tính nào
để cấp quyền, nó báo rằng không thể truy cập tệp của bạn. Khi tạo một
dự án, **Sandbox của dự án → Máy tính · tệp của bạn** mở bộ chọn thư mục
cá nhân; các thành viên khác vẫn dùng workspace dùng chung của dự án.

**Toàn bộ máy tính.** Trò chuyện trên máy tính cũng có **Toàn bộ máy tính** mà không cần trình
chọn thư mục. Một cảnh báo gốc duy nhất cấp quyền truy cập: với agent có workspace là
**Máy tính**, cảnh báo nêu tên agent và sự đồng ý có hiệu lực với agent đó trong mọi
cuộc trò chuyện; nếu không, nó chỉ dành cho cuộc trò chuyện này. Công cụ tệp có thể truy cập
đường dẫn tuyệt đối ở bất cứ đâu tài khoản của bạn truy cập được và lệnh chạy dưới danh nghĩa bạn, không có
lời nhắc gốc cho từng thao tác. Quyền của hệ điều hành và quy tắc phê duyệt của agent
vẫn được áp dụng. **Thu hồi quyền truy cập toàn bộ máy tính** hoặc chọn **Đám mây** sẽ chặn các
thao tác mới; lệnh đang chạy không bị ngắt. Sự đồng ý vẫn còn sau khi khởi động lại
ứng dụng và giới hạn trong máy chủ này và trong agent hoặc cuộc trò chuyện đó; một bản nháp gắn
sự đồng ý của cuộc trò chuyện ở thao tác đầu tiên của nó. Cuộc trò chuyện mới với agent khác cần
sự đồng ý riêng. Chế độ này không quét thư mục home
hay tự động thu thập tệp làm tệp đính kèm.

Trình duyệt cục bộ và công cụ tệp có sẵn trong trò chuyện trên máy tính kể cả khi agent
không có liên kết Browser hay Sandbox. Lựa chọn này chỉ thêm liên kết cho run này, giữ
các giới hạn tên miền và quy tắc phê duyệt hiện có, và không thay đổi agent đã
xuất bản. Ảnh chụp tệp đính kèm nội bộ dùng danh sách tệp thay vì chạy shell.

## Màn hình { #the-screen }

[Computer use](reference/capabilities.md) có thể điều khiển chính màn hình của máy tính này. Trong
một cuộc trò chuyện làm việc trên máy tính này, desktop `auto` của nó - giá trị mặc định - là màn hình này;
`local` không đòi hỏi gì thêm.

- **Hỏi trước.** Ảnh chụp màn hình đầu tiên của một phiên sẽ hỏi, trong một hộp thoại gốc,
  liệu agent có được xem và điều khiển màn hình này trong một giờ hay không.
- **Có khung viền khi đang thao tác.** Một đường viền bao quanh màn hình khi agent đang giữ nó.
- **Dừng được ngay lập tức.** `⌘⌥Esc` (`Ctrl+Alt+Esc` ở nơi khác) lấy lại màn hình;
  thao tác tiếp theo bị từ chối cho đến khi bạn cho phép lại.
- **Hệ điều hành cũng hỏi.** macOS cần AgenticOS có mặt trong Privacy & Security
  ở cả Screen Recording lẫn Accessibility; khi bị từ chối, thông báo sẽ nêu tên các mục đó.

Mọi desktop mà một run thao tác, kể cả desktop này, đều được hiển thị trực tiếp trong cuộc trò chuyện và trên
chế độ xem trực tiếp của run, nơi **Nắm quyền điều khiển** trao nó cho bạn giữa các bước của agent và
**Give back** trả nó lại. Chế độ xem trực tiếp màn hình của máy tính này chỉ dành riêng cho bạn,
dù ai khác có thể theo dõi các run.

## Đăng nhập { #signing-in }

Cửa sổ chính của ứng dụng máy tính dành riêng dải kéo, tách biệt với phần lề nội dung gọn 16px. Trên macOS, các nút điều khiển cửa sổ có một hàng dành riêng 32px, giữ thương hiệu ở thanh bên và tiêu đề trang thẳng hàng mà không có khoảng trống phía trên thừa như bố cục trình duyệt.

Console, Blobby và Hỏi nhanh dùng chung một hồ sơ WebView bền vững có tên; các tab
trình duyệt riêng của agent vẫn cô lập. Chuyển từ hồ sơ cũ hơn có thể cần đăng nhập
một lần. Ở kiểu Glass, dải kéo dùng nền của nội dung. Vùng cuộn của trang Tổng quan
làm mượt việc điều hướng bằng bàn phím và các bước cuộn chuột rời rạc, trong khi vẫn giữ nguyên
thao tác trackpad tinh; chế độ giảm chuyển động tắt việc làm mượt.

Console giữ phiên trong cookie HttpOnly bền vững, gồm cả một cookie làm mới
được gia hạn khi phiên được dùng. Mở lại ứng dụng sẽ khôi phục phiên đó khi nó vẫn còn
hợp lệ. Lỗi máy chủ tạm thời hoặc giới hạn tốc độ vẫn giữ tài khoản trên máy tính và thử lại
việc kiểm tra phiên khi kết nối trở lại hoặc cửa sổ được đặt tiêu điểm lại. Token bị từ chối hoặc
thu hồi vẫn đòi hỏi đăng nhập. Nếu không có tài khoản nào trên máy, máy chủ không
khả dụng sẽ hiển thị nút thử lại thay vì đưa bạn đến trang đăng nhập.

Đây là điều hướng duy nhất mà cửa sổ console từ chối. Mọi thứ khác đều tải trong
cửa sổ; một cú nhấp vào **Tiếp tục với Google** sẽ mở trong trình duyệt của chính bạn,
và kết quả quay về ứng dụng (#1532).

Những gì diễn ra, theo thứ tự:

1. `/api/oauth/<provider>/login` của chính console chạy **trong cửa sổ**, nơi
   nó đọc được cookie httpOnly chứa lời mời đang chờ và đính kèm lời mời đó.
2. Sau đó cửa sổ thấy một điều hướng đến `/api/v1/oauth/<provider>/login` của _bản triển khai_,
   chuyển nó cho trình duyệt hệ thống với
   `client=desktop` và một `desktop_nonce` vừa tạo được nối thêm, và không
   đi theo điều hướng đó.
3. Bạn đăng nhập ở đó, trong một trình duyệt thật với mật khẩu của chính bạn, tiện ích
   mở rộng của chính bạn và bất kỳ yếu tố xác thực thứ hai nào bạn dùng.
4. Callback của bản triển khai thấy lần thử này là từ ứng dụng máy tính - được ghi
   vào phiên lúc _bắt đầu_ dưới `state` OAuth của lần thử đó, không bao giờ đọc
   từ lượt trả về - và chuyển hướng đến `agenticos://auth/callback?code=…` với một
   mã dùng một lần hết hạn sau một phút, kèm theo nonce mà nó được cấp.
5. Hệ điều hành chuyển liên kết đó cho ứng dụng. Lớp vỏ đưa cửa sổ console
   đến `<your server>/auth/callback?code=…`, nơi đổi mã lấy
   cặp token giữa máy chủ với máy chủ; cookie của chính cửa sổ được đặt.

**Deep link là thứ mà bất kỳ tiến trình nào trên máy của bạn cũng có thể kích hoạt**, nên những gì nó
được phép làm ở đây rất hẹp: đưa console đến một đường dẫn, trên máy chủ mà _bạn_
đã cấu hình, mang theo một mã chỉ đổi được đúng một lần - và chỉ deep link mang
nonce mà ứng dụng này tạo cho lần thử này. Trên Windows và Linux, một khóa đơn instance
chuyển các tham số của lần khởi chạy thứ hai cho lần thứ nhất. Bản triển khai phải thống nhất về
scheme - `DESKTOP_DEEP_LINK_SCHEME`, là `agenticos` trừ khi có người đã đổi nó -
và về địa chỉ công khai của chính nó.

## Những gì nó cố ý không làm { #what-it-deliberately-does-not-do }

- **Không có rào chắn điều hướng.** Một liên kết rời khỏi origin của máy chủ sẽ mở bên trong
  cửa sổ, vì một số luồng OAuth - kết nối tài khoản cho một terminal - phải
  quay lại cùng webview để cookie của chúng được đặt. Tiêu đề cửa sổ nêu tên
  mọi máy chủ khác mà nó hiển thị. Kết nối một máy chủ MCP không thuộc trường hợp này: bước đồng ý
  của nó mở trong trình duyệt của chính bạn, nơi có các phiên đăng nhập và passkey của bạn, vì
  callback được xác thực chỉ bằng `state` của nó. Hoàn tất ở đó rồi quay lại; máy
  chủ xuất hiện trong ứng dụng ngay khi được ủy quyền.

- **Không có quyền truy cập thường trực.** Bản thân việc liên kết máy tính không cấp gì: một run
  chỉ đến được các thư mục đã duyệt hoặc một cuộc trò chuyện toàn bộ máy tính đã được duyệt riêng, và chỉ đến được màn hình
  sau khi bạn cho phép.

## Vị trí trong cây mã nguồn { #where-it-sits-in-the-tree }

- `desktop/ui/` - các trang lần chạy đầu và đường viền màn hình, tệp tĩnh.
- `desktop/core/` - các phần mà cả hai phía phải thống nhất, không phụ thuộc runtime: các
  frame thiết bị, các endpoint và cơ chế back-off, được kiểm thử độc lập.
- `desktop/src-tauri/` - lớp vỏ: cửa sổ, menu, blobby, Hỏi nhanh, liên kết
  thiết bị (`device.rs`), bộ thực thi cục bộ (`local_work.rs`) và màn hình
  (`screen.rs`).
- `backend/app/services/device_hub/` - nửa phía máy chủ: trạng thái hiện diện trong Redis, để bất kỳ
  máy chủ API hay worker nào cũng đến được một máy tính, và `DeviceWorkspace`, workspace
  sandbox do ứng dụng thực hiện.

## Agent lập trình trên máy tính này { #coding-agents-on-this-computer }

**Cài đặt → Ứng dụng máy tính → Agent lập trình trên máy tính này** hiển thị phiên bản và
trạng thái đăng nhập. **Thiết lập** chuẩn bị Node.js 24.19.0 riêng và các adapter
lập trình đã chốt phiên bản từ một lockfile, có kiểm tra tính toàn vẹn khi tải xuống. Bạn không cần
cài công cụ phát triển riêng. **Đăng nhập** khởi động luồng OAuth qua trình duyệt
của chính agent; AgenticOS không đọc hay sao chép thông tin xác thực. **Làm mới trạng thái** kiểm tra
đăng nhập một cách rõ ràng. Đưa tiêu điểm trở lại ứng dụng không dò kho thông tin xác thực
lặp đi lặp lại; đăng nhập và thiết lập thành công sẽ tự động làm mới trạng thái.

Trong **Điều khiển trò chuyện → Công cụ và tệp → Agent lập trình** trên máy tính, chọn **Claude Code** hoặc **Codex**, kể cả khi capability đã xuất bản bị tắt hoặc không có. Ứng dụng chuẩn bị các công cụ tệp cục bộ và mở trình chọn thư mục gốc, trừ khi thư mục hiện tại đã có quyền toàn quyền truy cập. Hủy thì giữ nguyên cài đặt trước. **Theo cài đặt agent** khôi phục cấu hình đã xuất bản.

Lựa chọn thuộc về cuộc trò chuyện này. Các quy tắc chỉ đọc và phê duyệt hiện có vẫn được áp dụng, và phê duyệt khởi động gốc có thể được ghi nhớ cho agent và thư mục này. Chuyển sang Đám mây sẽ xóa lựa chọn lập trình cục bộ của cuộc trò chuyện. Điều khiển trò chuyện mở phía trên ô soạn thảo. Các tab của nó là **Model**, **Công cụ và tệp** (Agent lập trình, Làm việc trên, Trình duyệt, Điều khiển máy tính và skill) và **Tùy chọn** (phê duyệt và thông báo).

Đặt capability **Agent lập trình** thành **Trên máy tính này**, chọn một thư mục
trong **Làm việc trên**, và cấp cho nó toàn quyền truy cập. Phê duyệt gốc được ghi nhớ cho
agent, thư mục, phiên bản adapter và kết nối này. Gỡ hoặc chọn lại
thư mục sẽ xóa phê duyệt của nó và dừng các agent đang chạy của nó; thay đổi tài khoản và máy chủ
cũng xóa các phê duyệt. Adapter chạy dưới tài khoản hệ điều hành của bạn:
thư mục chọn thư mục làm việc của nó, không phải một sandbox của hệ điều hành. Quyền truy cập toàn bộ máy tính
cũng khởi động agent lập trình, trong thư mục home của bạn hoặc một thư mục bên trong đó. Phê duyệt tác vụ và quyền của hệ điều hành vẫn được áp dụng.

Phê duyệt của capability áp dụng một lần cho mỗi tác vụ. Bên trong tác vụ, `edit` cho phép các thao tác được yêu cầu và `read_only` từ chối thay đổi. Claude ở chế độ chỉ đọc tắt bypass permissions và chỉ để lộ các công cụ đọc. Codex ở chế độ chỉ đọc chọn chế độ sandbox chỉ đọc gốc của nó. Agent cục bộ dùng cài đặt model của riêng chúng; mức sử dụng gói thuê bao không được định giá, nên chi phí được báo của run là mức tối thiểu.

Các tác vụ sau tiếp tục phiên có tên (`main` khi tác vụ không nêu tên) cho cuộc trò chuyện, agent, harness, thư mục, tài khoản và chính sách truy cập này; nhiều phiên chạy cùng lúc, tối đa tám phiên trên một máy tính, mỗi phiên trong thư mục của cuộc trò chuyện hoặc một thư mục bên trong đó. `fresh_session` bắt đầu lại một cách rõ ràng. Mã định danh để tiếp tục nằm trong cài đặt của ứng dụng máy tính, bên ngoài repository của bạn, và bị xóa khi bạn hủy liên kết hoặc đổi tài khoản. Nếu không tải được một phiên đã lưu, tác vụ thất bại một cách rõ ràng; hãy bắt đầu mới khi phù hợp. Tiến trình dừng khi mất kết nối, nhưng lịch sử harness đã lưu của chúng có thể được tiếp tục.

Một chỉnh sửa được gửi trong khi tác vụ cục bộ đang chạy sẽ ngắt lượt ACP hiện tại của nó. Sau khi adapter xác nhận đã dừng, cùng phiên đó tiếp tục với chỉnh sửa. Bản ghi hội thoại ghi lại chỉnh sửa đã áp dụng; tin nhắn đến sau khi hoàn tất vẫn sẵn có cho agent cha.

Sau khi chọn harness và một thư mục đã duyệt, **Model lập trình** và **Mức suy luận** liệt kê các lựa chọn do harness đã cài đó báo cáo. Chúng thuộc về cuộc trò chuyện này và được áp dụng trước khi một tác vụ mới hoặc được tiếp tục bắt đầu. Để trống một trong hai để giữ cài đặt riêng của harness. Đổi harness sẽ xóa các giá trị ghi đè không tương thích. Hãy làm mới các lựa chọn một cách rõ ràng sau khi thay đổi đăng nhập hoặc cấu hình; mở một cửa sổ khác không dò lại tài khoản. Lựa chọn đã bị gỡ hoặc không được hỗ trợ sẽ được hiển thị và bị từ chối, thay vì âm thầm bị thay thế. Việc đọc các lựa chọn không khởi động lượt model nào và không cấp quyền công cụ nào.

## Skill và chỉ dẫn của riêng bạn { #your-own-skills-and-instructions }

**Điều khiển trò chuyện → Làm việc trên → My skills and instructions** chọn những nguồn mà một cuộc trò chuyện được phép dùng: `~/.agents/skills`, `~/.claude/skills` và `~/.codex/skills`. Mọi cuộc trò chuyện mới đều bắt đầu với các nguồn này ở trạng thái tắt. Tệp được đọc tại chỗ, không sao chép hay đồng bộ thông tin xác thực hoặc cấu hình.

Trong các nguồn đã bật, khi trùng tên thì ưu tiên `.agents`, rồi `.claude`, rồi `.codex`. Số lượng phản ánh lựa chọn hiện tại. Các liên kết đến cùng một thư mục skill được trình đọc của ứng dụng máy tính loại trùng. Chỉ dẫn toàn cục dùng tệp mới hơn trong số `~/.codex/AGENTS.md`, `~/.claude/AGENTS.md` hoặc `~/.claude/CLAUDE.md` đã bật, kể cả symlink Markdown.

`AGENTS.md` và `CLAUDE.md` của thư mục làm việc đã duyệt đi sau chỉ dẫn toàn cục. Trước khi vào một thư mục con, agent có thể gọi `load_local_instructions` để đọc phân cấp từ thư mục gốc đã duyệt xuống đến thư mục đó. Tệp cụ thể hơn đi sau tệp của thư mục cha. Trình đọc này không bao giờ đi lên trên thư mục đã duyệt hay đi theo symlink của dự án. Tệp chỉ dẫn không thể nới rộng quyền của run.

Văn bản skill và chỉ dẫn đã tải đi qua máy chủ của bạn đến model đã cấu hình của agent. Công tắc nguồn điều khiển ngữ cảnh AgenticOS này; các agent lập trình chạy cục bộ vẫn giữ cấu hình và cách tìm chỉ dẫn của riêng chúng.

## Chẩn đoán { #diagnostics }

**Help → Export Diagnostics…** ghi một tệp JSON vào nơi bạn chọn, để đính kèm vào báo cáo lỗi. Tệp chứa phiên bản, hệ điều hành, những gì macOS đã cho phép, Claude Code và Codex đã được cài và đăng nhập hay chưa, địa chỉ máy chủ (chỉ scheme, host và cổng) và các lần crash gần nhất. Tệp không chứa thông tin xác thực, token, cuộc trò chuyện hay đường dẫn dưới thư mục home của bạn, và không có gì được gửi đi đâu cả. Một lần crash được ghi vào `crash.log` trong thư mục dữ liệu của ứng dụng ngay khi nó xảy ra.

Nếu desktop 1.38.1 cứ ở trạng thái **Linked — reconnecting…** và các cuộc trò chuyện cục bộ báo
**Waiting for your computer**, hãy kiểm tra các vị trí crash đã xuất để tìm
`rustls` / `crypto/mod.rs`. Lỗi khởi động TLS này của ứng dụng máy tính đã được sửa trong một bản
phát hành ứng dụng máy tính mới hơn. Hãy cài bản đó và mở lại ứng dụng; chỉ cập nhật
máy chủ thì không thay được client máy tính. Ghép nối và quyền thư mục hiện có
không cần đặt lại cho bản sửa này.

## Trình duyệt, model và MCP cục bộ { #local-browser-models-and-mcp }

Sau khi ghép nối ứng dụng máy tính, chọn **Trình duyệt → Trình duyệt trên máy** để ghi đè
trình duyệt của agent cho cuộc trò chuyện này. Lựa chọn này độc lập với **Làm việc trên**:
nó không cần quyền thư mục hay capability Sandbox và vẫn giữ sandbox đám mây của agent.
Model và dịch vụ MCP cục bộ đòi hỏi một thư mục đã duyệt hoặc đích toàn bộ máy tính;
run nhận liên kết Sandbox riêng của nó.
Ứng dụng điện thoại không gọi lệnh trên máy tính.

Thêm dịch vụ trong **Cài đặt → Ứng dụng máy tính → Local services**. Một hộp thoại gốc
xác nhận từng quyền được cấp. Model dùng một endpoint HTTP Ollama hoặc tương thích OpenAI
(ví dụ `http://127.0.0.1:11434/v1`) và một ID model đã cài. MCP dùng một
máy chủ Streamable HTTP đang chạy sẵn (ví dụ `http://127.0.0.1:8000/mcp`).

Chỉ chấp nhận endpoint loopback; chuyển hướng và thông tin xác thực nhúng đều bị
từ chối. Ứng dụng máy tính lưu địa chỉ và API gửi một ID quyền dạng mờ.
Yêu cầu và phản hồi bị giới hạn ở 8 MiB, với hạn chót dịch vụ hai phút.
Máy chủ MCP phải chấp nhận yêu cầu không có token và trả về phản hồi HTTP hữu hạn;
không hỗ trợ đăng ký SSE độc lập và khởi động tiến trình stdio.
Gỡ một quyền để từ chối các lần gọi tiếp theo. Hồ sơ của tổ chức được giữ lại để ghi nhận nguồn gốc mà không mở thông tin xác thực đám mây của nó.
Suy luận cục bộ không có phương án dự phòng trên đám mây;
các capability khác được cấu hình với model riêng vẫn giữ cài đặt của chúng.

**Trình duyệt trên máy** dùng một trang gốc bên trong bảng trình duyệt của console sau khi
có sự đồng ý trên máy tính đã ghép nối. Nhấp, cuộn và gõ diễn ra cục bộ;
trang không được truyền đi dưới dạng ảnh chụp màn hình. Phiên riêng của nó không nhập
các tab trình duyệt cá nhân hay mật khẩu. Văn bản của trang vẫn đến model của agent.
Thao tác thủ công lấy quyền điều khiển từ agent; **Return to agent** trả lại quyền đó.

Trên khung trò chuyện rộng, trình duyệt mở bên cạnh cuộc trò chuyện, cho cả duyệt web cục bộ và
từ xa. Kéo thanh chia hoặc dùng phím mũi tên của nó để đổi độ rộng.
**Maximize** dùng toàn màn hình; **Back beside the chat** khôi phục bảng.
Vùng trò chuyện hẹp và điện thoại tự động dùng toàn màn hình.

Một tab gốc thuộc về máy tính, tổ chức, người, agent và
cuộc trò chuyện này. Nó vẫn mở giữa các run; `browser_read` tiếp tục nó. Mỗi lúc chỉ một run
được thuê nó. Run tự động gia hạn quyền thuê; nếu backend của nó
dừng, quyền thuê sẽ khả dụng trở lại sau hai phút. **Close tab** hủy tab; đóng bảng chỉ ẩn
nó. Ngắt kết nối thiết bị đã ghép nối sẽ đóng mọi tab của thiết bị đó. Giữ tối đa tám tab,
và tab nhàn rỗi hai giờ có thể bị loại bỏ khi một tab khác được mở.

Sự đồng ý duyệt web gốc được dùng chung cho các tab của cuộc trò chuyện này trong kết nối thiết bị hiện tại. Tab mới và tab được agent mở lại không hỏi lại theo cùng chính sách tên miền. Tự đóng tab cuối cùng sẽ thu hồi sự đồng ý; ẩn bảng thì không. Ngắt kết nối thiết bị sẽ xóa sự đồng ý. Người, agent, cuộc trò chuyện hoặc chính sách tên miền khác đòi hỏi sự đồng ý riêng.

Cài đặt Computer use và Web browser dùng các thẻ môi trường có mô tả ngắn. Liên kết Computer use mới chọn rõ Docker / Sandbox. Automatic không còn được đưa ra trong trình chọn; các cấu hình automatic hiện có vẫn đọc được và giữ nguyên cho đến khi có người chọn một môi trường. Docker Compose bao gồm sandboxd và runtime máy tính của nó. Người vận hành có thể đăng ký URL và khóa của một máy chủ sandbox khác trong Connections → Sandboxes, rồi chọn nó và runtime máy tính trong cài đặt Sandbox của agent.

Tắt **Use the native local browser** trong capability trình duyệt để chọn
chế độ tương thích Chromium. Tác vụ dùng thị giác hoặc ghi đè ngôn ngữ/múi giờ cũng
dùng cửa sổ Chromium cô lập
hiện có thay thế. Hãy cài Chrome, Chromium, Edge hoặc Brave cho cách này;
hồ sơ tạm thời của nó đóng lại cùng run. Thao tác DOM gốc dùng đầu vào
bằng script, mà một số trang web phân biệt được với đầu vào CDP tin cậy của Chromium. Các trang
gốc không để lộ console hay lệnh tệp: quyền shell duy nhất của chúng là một
thông báo một chiều rằng người dùng đã nắm quyền điều khiển. Một liên kết có
`connection: local` vẫn đòi hỏi chọn trình duyệt trên máy.

## Trình cài đặt và bản cập nhật { #installers-and-updates }

Workflow Apps cũng build các trình cài đặt phát triển và kiểm thử việc cài đặt mà không cần tự động hóa giao diện: sao chép ứng dụng Mac từ DMG, cài và gỡ im lặng trên Windows, cài và gỡ trên Debian, và giải nén AppImage di động. Nó xác minh widget macOS nhúng và các chữ ký, sự cô lập phiên bền vững, và việc từ chối các bản tải xuống trình cập nhật đã bị can thiệp. Các kiểm tra này dùng bản build ad-hoc hoặc chưa ký và không xác lập việc notarize công khai hay được cửa hàng phê duyệt.

CI trình cài đặt và các bản build phát hành Linux cũng kiểm tra AppImage đã giải nén và từ chối thư viện client Wayland đóng kèm (`libwayland-client.so*`), thứ có thể xung đột với driver Mesa của máy chủ và làm WebKitGTK bị crash. Bước xác thực phát hành chạy trước khi tải lên trình cài đặt và chữ ký trình cập nhật. Việc kiểm tra thư viện này không xác lập khả năng tương thích hiển thị trên mọi compositor Wayland hay GPU.

Khi kích hoạt thủ công một tag cũ hơn không có `scripts/build_linux_desktop_release.sh`, job Linux build trực tiếp bằng Tauri và ghi log cảnh báo rằng không có bước xác thực AppImage trước khi tải lên. Các tag có wrapper này giữ bước xác thực đó; lỗi build hoặc xác thực vẫn ngăn việc xuất bản trình cập nhật.

Workflow GitHub Actions **Apps** kiểm tra các crate gốc trên macOS, Windows và
Linux và build APK debug cho Android cùng một ứng dụng chạy trên trình giả lập iOS. Kiểm tra gốc đầy đủ
chạy trong CI. Lệnh `make desktop-check` cục bộ vẫn dùng được cho một thay đổi tập trung.
Workflow **App release** đính kèm trình cài đặt, artifact trình cập nhật đã ký, một
APK Android và một Homebrew cask vào một bản phát hành ổn định `v1.MINOR.PATCH` đã xuất bản sẵn
có commit nằm trên `main`. Nó không tạo bản phát hành nền tảng. Cask cũng được xuất bản lên tap Homebrew khi đã cấu hình deploy key hoặc token.
**Check for Updates…** trong menu ứng dụng máy tính đòi hỏi bản build có khóa công khai
của trình cập nhật và xác minh chữ ký đã tải trước khi cài đặt.

Các bản build phát hành cho máy tính chạy song song. Mỗi bản tải lên các gói đã ký của riêng nó;
một job cuối cùng xác thực cả bốn đích gốc và xuất bản `latest.json`.
CI gốc lưu cache kết quả build theo hệ điều hành, kiến trúc, trình biên dịch,
đích và profile build. Bản phát hành chỉ khôi phục các bản tải phụ thuộc dùng chung.
Bản build nền tảng thất bại sẽ ngăn việc xuất bản trình cập nhật.

Việc xuất bản ứng dụng di động hiện đang tắt. Đặt biến repository
`AGENTICOS_MOBILE_RELEASES_ENABLED=true` để chọn tham gia các bản phát hành Android đã ký;
iOS còn đòi hỏi cờ TestFlight bên dưới. Điều này không tắt các bản build CI
thông thường. Cho đến khi phân phối được bật, hãy làm theo
[tự cài đặt trên điện thoại](mobile.md#availability-and-self-installation).

Cấu hình môi trường GitHub `apps-release` trước khi chạy một bản phát hành:

- Ký macOS ổn định: bí mật `MACOS_SELF_SIGNED_P12`, `MACOS_SELF_SIGNED_P12_PASSWORD` và biến `MACOS_SELF_SIGNED_IDENTITY`. Công bố dấu vân tay công khai của nó trong `scripts/macos_signing_identity.txt`.
- Homebrew: bí mật `HOMEBREW_TAP_DEPLOY_KEY`, một deploy key có quyền ghi chỉ giới hạn trong repository tap. `HOMEBREW_TAP_TOKEN` vẫn là một phương án thay thế. Tệp khóa tạm thời bị xóa cả khi thành công lẫn khi thất bại.
- Biến `AGENTICOS_UPDATER_PUBLIC_KEY`; bí mật `TAURI_SIGNING_PRIVATE_KEY`
  và `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` (một cặp khóa trình cập nhật cố định).
- Ký Developer ID cho macOS (tùy chọn): đặt biến repository
  `AGENTICOS_MACOS_SIGNING_ENABLED=true` và cấu hình `APPLE_CERTIFICATE`
  (P12 dạng base64), `APPLE_CERTIFICATE_PASSWORD`,
  `APPLE_SIGNING_IDENTITY`, `APPLE_ID`, `APPLE_PASSWORD` (dành riêng cho ứng dụng),
  và `APPLE_TEAM_ID` để ký Developer ID và notarize. Khi được bật,
  thiếu thông tin xác thực sẽ dừng bản build; không có phương án quay về ký ad-hoc.
  Khi cờ không được đặt hoặc là false, macOS dùng chứng chỉ tự ký ổn định đã cấu hình, hoặc ký ad-hoc khi chưa cấu hình chứng chỉ nào. Cả hai đều không được notarize; thông tin xác thực Apple bị bỏ qua ở chế độ đó.
- Authenticode cho Windows (tùy chọn): `WINDOWS_CERTIFICATE_BASE64` (PFX) và
  `WINDOWS_CERTIFICATE_PASSWORD`. Nếu không có, trình cài đặt sẽ không được ký.
- Android: `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`,
  `ANDROID_KEY_ALIAS` và `ANDROID_KEY_PASSWORD`. Giữ nguyên keystore đó cho các bản cập nhật.
- TestFlight: biến repository `AGENTICOS_TESTFLIGHT_ENABLED=true`; bí mật
  `IOS_CERTIFICATE_BASE64`, `IOS_CERTIFICATE_PASSWORD`, `IOS_PROFILES_BASE64_JSON`
  (mảng JSON các profile base64 cho ứng dụng, widget và share extension),
  `APP_STORE_CONNECT_KEY_P8`, `APP_STORE_CONNECT_KEY_ID`,
  `APP_STORE_CONNECT_ISSUER_ID` và `APPLE_TEAM_ID`. Hãy tạo trước các app identifier,
  App Group dùng chung và ứng dụng trên App Store Connect. Thông tin xác thực APNs hiện có của bản triển khai
  vẫn cần thiết cho thông báo đẩy.

Thông tin xác thực cửa hàng ở lại trong CI; các job phát hành xóa tệp ký tạm thời.
Tải lên TestFlight vẫn tắt cho đến khi được bật rõ ràng. Phê duyệt của cửa hàng,
provisioning và phân phối tới thiết bị đã ký đòi hỏi tài khoản của người vận hành và
không thể được xác minh bằng một bản build cục bộ chưa ký.

## Tóm tắt { #recap }

- **Console ở lại trên máy chủ.** Lớp vỏ mở nó; không có gì được đóng gói kèm.
- **Gốc ở những chỗ quan trọng.** Menu, thông báo, agent đã ghim, blobby, Hỏi
  nhanh và giọng nói từ bất cứ đâu.
- **Agent của bạn có thể làm việc trên máy tính này** - trong các thư mục bạn chọn, ở các chế độ bạn
  chọn, được hệ điều hành đặt trong sandbox, và chỉ cho các run của chính bạn.
- **Và trên màn hình của nó**, có hỏi trước, có khung viền khi đang thao tác và dừng được bằng một
  phím tắt.

Hỏi nhanh hỗ trợ tối đa tám tab độc lập trong mỗi cửa sổ. Thanh tab giữ riêng bản nháp, tệp đính kèm, agent đã chọn và câu trả lời đang chạy. Recent conversations mở một danh sách có thể tìm kiếm và dùng lại tab đã mở sẵn; cuộc trò chuyện đã lưu khôi phục tin nhắn và cho xem lịch sử trước đó. Tab không hoạt động không nhận tệp được thả vào, phím tắt đọc chính tả hay tiêu điểm. Recent conversations hiển thị ảnh đại diện agent trong một mục gọn có thể mở rộng. Nó chỉ chiếm khoảng trống mà nội dung cần, không giữ chỗ chiều cao cửa sổ trống. Trò chuyện mới là thao tác duy nhất để mở một tab mới. Thanh bên trình duyệt đề nghị tải ứng dụng máy tính; bỏ qua đề nghị này sẽ tạm dừng lời nhắc trong 14 ngày trên tài khoản trình duyệt đó.

Hỏi nhanh có nút micro để nhấp là bắt đầu đọc chính tả, cũng như giữ để nói, và cùng các điều khiển cuộc gọi thoại trực tiếp như trong trò chuyện. Cuộc gọi dùng phương thức truyền đã cấu hình của agent được chọn, hiển thị phụ đề, phê duyệt và câu hỏi, và lưu các lượt nói trong cuộc trò chuyện. Gửi văn bản và đọc chính tả phải chờ khi đang có cuộc gọi. Rời tab hoặc đổi agent của tab sẽ kết thúc cuộc gọi và giải phóng micro.

## Tác vụ định kỳ cục bộ { #local-routines }

Một lời từ chối từ máy tính thay thế không chứng minh rằng máy tính đã được duyệt bị mất quyền: có thể nó chỉ đang ngoại tuyến. Chủ sở hữu nhận một thông báo đã loại trùng để kết nối lại hoặc xem lại quyền truy cập, trong khi tác vụ định kỳ và payload sự kiện của nó tiếp tục chờ. Một lời từ chối từ phiên đang hoạt động được chọn ban đầu vẫn dừng tác vụ định kỳ để xem xét lại.

Trên Linux, ứng dụng kiểm tra rằng bubblewrap đã cài có hỗ trợ `--bind-fd` trước khi cho phép ghi vào thư mục hoặc khởi động một lệnh trong sandbox. Các bản build thiếu, không được hỗ trợ hoặc không phản hồi đều bị từ chối; hãy nâng cấp bubblewrap để bật chế độ này.

JSON quyền của tác vụ định kỳ được đối chiếu với dấu vân tay SHA-256 hiện tại của nó trong keychain của hệ điều hành. Sửa tệp đó hoặc khôi phục một bản sao tạo trước khi thu hồi không thể cấp quyền truy cập. Keychain không khả dụng hoặc không khớp sẽ chặn quyền truy cập của tác vụ định kỳ. **Nâng cấp:** các quyền tác vụ định kỳ cũ hơn không có dấu vân tay và cần được duyệt lại: hãy hủy liên kết máy tính một cách rõ ràng, liên kết lại và xem lại các tác vụ định kỳ của nó. Cùng cách đặt lại đó khôi phục một lần ghi quyền bị gián đoạn; ứng dụng không bao giờ tự động tin một kho chưa được xác minh.

Tạo một tác vụ định kỳ cục bộ với **Run as me**, chọn thư mục của nó và chọn riêng quyền đọc, ghi và chạy lệnh. Lệnh đòi hỏi quyền ghi. Lần lưu đầu tiên tạo ra một tác vụ định kỳ đang tạm dừng. Lần đầu, ứng dụng máy tính hỏi một lần, bằng hộp thoại gốc, để cho phép **mọi tác vụ định kỳ của bạn** trong tổ chức này làm việc trong thư mục đó và các thư mục bên trong nó, với các thao tác đó; chọn thư mục home của bạn để cấp cho toàn bộ máy tính.

Mọi tác vụ định kỳ sau này trong thư mục đó, bây giờ hay về sau, đều được lưu mà không hỏi, và quyền vẫn giữ nguyên sau khi ứng dụng cập nhật và sau khi bạn đăng nhập lại. Hủy thì tác vụ định kỳ đó vẫn tạm dừng; thử lại sẽ hoàn tất thiết lập của nó mà không tạo tác vụ định kỳ khác. Quyền thư mục chung trong trò chuyện không bao giờ ủy quyền cho một tác vụ định kỳ.

**Cài đặt → Desktop → Routine permissions** liệt kê các quyền của tài khoản và tổ chức hiện tại trên máy tính này. Thu hồi một quyền ở đó để dừng các thao tác về sau. Đổi máy chủ hoặc tài khoản sẽ xóa chúng; quyền cho một tác vụ định kỳ riêng lẻ do ứng dụng cũ hơn cấp cũng kết thúc cùng phiên của nó. Đổi thư mục hoặc tăng thao tác cần xác nhận gốc mới. Trình duyệt, màn hình, model cục bộ, dịch vụ MCP cục bộ và quyền truy cập toàn bộ máy tính nằm ngoài quyền thư mục của tác vụ định kỳ. Agent đã xuất bản phải bật sẵn Sandbox; chọn một đích cục bộ không bật capability.

Khi đúng máy tính đã được duyệt đang ngoại tuyến trước lúc thực thi, một lần kích hoạt bền vững sẽ chờ trong PostgreSQL. Hàng của tác vụ định kỳ hiển thị số lượng đang chờ. Các lần xuất hiện theo lịch/thủ công được gộp lại trong khi chờ; các sự kiện đến riêng biệt giữ ngữ cảnh và ID kích hoạt của riêng chúng. Worker chạy mỗi phút hiện có kiểm tra việc kết nối lại. Các kiểm tra sẵn sàng khi ngoại tuyến không gọi model và không tiêu tốn số lần thử dispatch thất bại. Việc tiếp nhận để bắt đầu được commit cùng run trước lần gọi model đầu tiên của nó. Một lần kích hoạt đã bắt đầu không bao giờ tự động chạy lại sau khi worker bị crash; một thao tác tệp hoặc shell không chắc chắn không bao giờ bị biến thành một run mới.

Tạm dừng, đổi tác vụ hoặc thẩm quyền gốc, xóa tác vụ định kỳ hoặc khi nó đến điểm kết thúc sẽ hủy công việc đang chờ cũ thay vì chuyển nó sang thư mục khác. Một phiên thiết bị bị thu hồi đòi hỏi xem xét lại. Ba lần dispatch trước khi tiếp nhận bị chết hoặc mất sẽ dừng tác vụ định kỳ và tạo một sự cố cho chủ sở hữu; ngữ cảnh sự kiện thất bại vẫn có trong bản xuất dữ liệu của chủ sở hữu. Ngữ cảnh đã hoàn tất/đã hủy được xóa ngay lập tức. Metadata chờ đã kết thúc và ngữ cảnh thất bại tuân theo thời hạn lưu giữ lịch sử run của tổ chức; các lượt chờ ngoại tuyến đang hoạt động được giữ cho đến khi được tiếp nhận, bị hủy hoặc bị xóa.

Hãy triển khai API, worker và ứng dụng máy tính cùng lúc và rút hết worker cũ trước khi bật hợp đồng này. Ứng dụng máy tính cũ hơn không thể xác nhận quyền của tác vụ định kỳ; tác vụ định kỳ cục bộ kiểu cũ cần được xem xét lại rõ ràng. Migration `0272_routine_device_waits.py` thêm các lượt chờ mà không thay đổi danh tính tác vụ định kỳ. Trước khi hạ cấp, hãy tạm dừng tác vụ định kỳ cục bộ và rút hết job của chúng: hạ cấp sẽ gỡ ngữ cảnh chờ đang treo và không chạy lại nó. Các run cục bộ đang đỗ hiện có mà không có snapshot đích gốc cần một run mới.

Các lựa chọn truy cập cục bộ thuộc về agent được chọn, không phải một mặc định toàn cục được các agent khác kế thừa. Thu hồi một thư mục cũng gỡ các lựa chọn đã ghi nhớ và sự đồng ý lập trình của nó cho các thư mục bên trong. Ứng dụng máy tính cũ hơn chỉ giữ sự đồng ý toàn bộ máy tính trong một cuộc trò chuyện; hãy nâng cấp ứng dụng để ghi nhớ nó qua các cuộc trò chuyện của một agent.

Trong khi các phiên lập trình cục bộ đang chạy, `[session:api] Use the EU numbers` chuyển hướng phiên có tên `api`. Khi có một phiên đang hoạt động, một chỉnh sửa không nêu địa chỉ sẽ đến phiên đó; khi có nhiều phiên, nó ở lại với agent cha để tránh thay đổi một tác vụ không liên quan. Agent cha ghi lại chỉnh sửa một lần khi nó tiếp tục.

 Các tác vụ lập trình trong sandbox thuộc cùng bộ công cụ sẽ xếp hàng để snapshot workspace của chúng không chồng lên nhau; các phiên cục bộ độc lập vẫn chạy song song.

Có thể đăng ký các chương trình ACP tùy chỉnh đã cài trong **External ACP agents**. Xem [External ACP agent](reference/capabilities.md#external-acp) về việc đăng ký, quyền, danh tính phiên và giới hạn tính phí.

## Codex làm runtime của cuộc trò chuyện { #codex-conversation }

Trong trò chuyện trên ứng dụng máy tính, chọn một thư mục **Toàn quyền truy cập** đã duyệt, rồi **Runtime của cuộc trò chuyện → Codex · this computer**. Khi đó Codex tạo câu trả lời của cuộc trò chuyện; không có model được lưu trữ nào ủy quyền prompt cho nó. Đăng nhập qua các điều khiển tài khoản lập trình gốc hiện có. CLI của nó sở hữu tài khoản, cấu hình model và các khoản phí; không nhập quyền OAuth từ vault hay khóa của hồ sơ đám mây nào. Một ID model gốc chính xác (tùy chọn) phải được xác nhận trước prompt. Hồ sơ model thông thường vẫn chỉ dùng để ghi nhận nguồn gốc, không phải một provider suy luận thứ hai.

**Runtime tool access** mặc định là chỉ đọc. Việc ghi và lệnh gốc bị từ chối; công cụ nền tảng chỉ được cung cấp khi bộ phân loại chuẩn xác lập được hành vi chỉ đọc. Chế độ sửa vẫn giữ các cổng quyền, phê duyệt và budget của agent. CLI vẫn chạy với quyền truy cập hệ điều hành của tài khoản cục bộ, không phải một sandbox của hệ điều hành. Hoạt động gốc và câu trả lời được stream đi vào cuộc trò chuyện hiện có; các lần gọi nền tảng được chuyển tiếp bị giới hạn bởi trần số bước/số lần gọi công cụ của run. Các yêu cầu nội bộ gốc, token và phí thuê bao/API vẫn không được định giá và không được đo.

Các lượt đã hoàn tất ghi lại một biên nhận phiên gốc có phạm vi. Các lượt sau và các lần khởi động lại phải khớp với phiên đó và lịch sử hiển thị đã lưu trước khi gửi ngữ cảnh mới. Đổi runtime, model hoặc chính sách sẽ tạo một phạm vi khác. **Reset native session** giữ lại cuộc trò chuyện và bắt đầu một ngữ cảnh gốc mới. Biên nhận thất bại hoặc bị thiếu không bao giờ âm thầm tiếp tục hay gửi một tác vụ khác. Sau khi Dừng, mất kết nối hoặc không rõ đã gửi hay chưa, hãy kiểm tra các tác động trước khi đặt lại hoặc tiếp tục; không có thử lại hay hoàn tác tự động.

Chế độ này chỉ hỗ trợ cuộc trò chuyện văn bản trên web riêng tư, không chia sẻ của thành viên khởi tạo. Đầu ra có cấu trúc, prompt đa phương thức, ghi đè cài đặt model, Code Mode, người đánh giá và tính năng nén của nền tảng phải được tắt; CLI gốc tự quản lý ngữ cảnh của nó. Các lần gọi model phụ trợ cần một provider được hỗ trợ riêng, không phải truy cập đệ quy vào phiên chính. API, giọng nói, lịch và các bên gọi khác không thể mượn tài khoản trên Desktop. Các hồ sơ model Codex hiện có và các tác vụ lập trình được ủy quyền vẫn là những lựa chọn riêng. Đăng nhập tài khoản thật, quyền sử dụng, tác động của công cụ, hạn mức và khởi động lại/tiếp tục cần kiểm thử nghiệm thu.

## Chuyển tiếp công cụ nền tảng { #runtime-platform-tools }

**External ACP agent → Forward platform tools** tắt theo mặc định. Bật nó để cho phép runtime đã đăng ký gọi các công cụ đã được chấp nhận cho run AgenticOS này. Nó đòi hỏi cuộc trò chuyện riêng tư, không chia sẻ của thành viên khởi tạo và một máy tính đã được duyệt. Desktop xin sự đồng ý gốc riêng; chỉ riêng sự đồng ý thư mục hiện có không bật cầu nối này. Các mục provider bên dưới mô tả mặc định trừ khi tùy chọn này được bật.

Một endpoint MCP loopback do tiến trình sở hữu mang các yêu cầu qua trình quản lý công cụ Pydantic AI đã được chuẩn bị. Pi dùng một extension do ứng dụng sở hữu; Muse dùng cấu hình MCP theo phiên của SDK của nó. Xác thực, quyền tài nguyên, kiểm tra budget, chính sách phê duyệt và sàng lọc kết quả vẫn được áp dụng. Các công cụ ủy quyền runtime bị loại trừ, và các lần gọi được chuyển tiếp chạy tuần tự. Một runtime không phát hiện được danh mục có phạm vi sẽ bị từ chối trước khi có prompt ACP. Không có bearer token nền tảng nào được trao cho chương trình.

Các hành động cần phê duyệt hiển thị đầy đủ tham số trong cuộc trò chuyện trực tiếp. Phê duyệt được commit trước khi hành động thực thi và thẩm quyền được kiểm tra lại khi câu trả lời đến. Thiếu thẩm quyền, thẻ quá lớn, bị từ chối, hết hạn hoặc mất kết nối không bao giờ tự tạo ra sự đồng ý hay treo RPC đang chạy. Hủy, gửi không chắc chắn và kết quả quá lớn hoặc không được hỗ trợ đều là lỗi rõ ràng; hành động không bao giờ được tự động thử lại. Thông tin xác thực của cầu nối cục bộ hết hạn cùng tiến trình của nó. Công cụ gốc của nhà cung cấp vẫn giữ đặc quyền hiện có và cách tính phí theo tài khoản.

## Antigravity qua ACP { #antigravity-acp }

Cài Antigravity CLI của Google. Trong **External ACP agents**, chọn một trong hai
mẫu thiết lập và nhập đường dẫn tuyệt đối do `which agy` báo. Cả hai chỉ cho phép
tham số `acp`, và không mẫu nào sao chép tệp token.

| Mẫu | Đăng nhập | Tính phí |
| --- | --- | --- |
| **Antigravity** | Đăng nhập Google cá nhân (`oauth-personal`). Chạy `agy acp --login` trước. Khóa Gemini API được kế thừa và các bộ chọn API/Vertex bị gỡ bỏ. | Gói Google AI của bạn |
| **Antigravity · Gemini API key** | `gemini-api-key`, dùng một khóa Gemini chọn từ vault (mục đích Google Gemini hoặc Custom) cho run, nếu không thì dùng `GEMINI_API_KEY` mà Desktop kế thừa. Khóa trong vault đòi hỏi chính bạn có quyền xem nó và chỉ đến được cuộc trò chuyện riêng tư của bạn trên máy tính của chính bạn. Thiếu khóa thì việc khởi chạy bị từ chối; phiên đăng nhập Google đã lưu không bao giờ được dùng thay thế. | Giá và điều khoản của Gemini API |

Dùng mẫu thứ nhất mang lại rủi ro cho tài khoản Google của bạn. Mục 6 của
[Điều khoản bổ sung của Antigravity](https://antigravity.google/terms) hạn chế việc
đăng nhập tài khoản tiêu dùng qua công cụ bên thứ ba, và một người duy trì của Google
[đã viết trên trình theo dõi issue của CLI](https://github.com/google-antigravity/antigravity-cli/issues/1493)
rằng nó không được làm nền cho một harness agent bên thứ ba, với hậu quả là biện pháp xử lý lạm dụng và
đình chỉ tài khoản. Các client khác, như T3 Code, cung cấp cùng
kiểu đăng nhập. Console yêu cầu bạn chấp nhận rủi ro này trước khi đăng ký
mẫu; quyết định và hậu quả của nó thuộc về bạn. Mẫu khóa Gemini API
tránh được rủi ro này.

Bật **External ACP agent** trong Builder với ID đã đăng ký. Desktop
đòi hỏi phương thức xác thực ACP của mẫu trước khi một phiên bắt đầu, kể cả
khi liên kết dùng chế độ theo cài đặt của chương trình. Đăng nhập bị từ chối hoặc không được hỗ trợ
sẽ thất bại mà không thử tài khoản hay chế độ tính phí khác.

Yêu cầu agent dùng `inspect_acp_agent` để đọc các lựa chọn model và
suy nghĩ của phiên hiện tại. Danh mục không gửi prompt suy luận nào và không được cache giữa các
tài khoản. Không có bộ chọn khác với một danh sách rỗng. Đặt **External model ID**
thành một ID chính xác được trả về để chọn model của runtime; để trống thì giữ cài đặt
của CLI. Cài đặt model không được hỗ trợ sẽ thất bại một cách rõ ràng.

Cách này chạy các tác vụ được ủy quyền bằng công cụ gốc của Antigravity. Nó tách biệt với
các hồ sơ model Gemini API và theo mặc định không chuyển tiếp công cụ nền tảng AgenticOS.
Mức sử dụng không được định giá trong AgenticOS. Google giới hạn một số model bên thứ ba cho các
client được nêu tên; AgenticOS tự nhận là AgenticOS và không hứa hẹn quyền truy cập nào ngoài
danh mục mà chính nó công bố.

### Agent đã đăng ký làm runtime của cuộc trò chuyện { #external-runtime }

Antigravity với khóa Gemini trong Vault dùng trường ID model gốc tùy chọn thay vì dò khóa mà Desktop kế thừa. Để trống để giữ mặc định của CLI; một ID rõ ràng được kiểm tra với phiên đang chạy trước khi gửi prompt.

Bất kỳ agent nào đã đăng ký trong **External ACP agents** cũng có thể tự trả lời
cuộc trò chuyện, thay cho hồ sơ model của agent, theo
[cùng hợp đồng](#codex-conversation) như Codex và Claude Agent: Antigravity ở cả hai
chế độ, Cursor, Cline, Grok, Kimi, Qwen, Devin, Mistral Vibe, OpenCode và Go,
Hermes, Muse và các chương trình ACP tùy chỉnh. Các mẫu Pi dùng RPC thay vì ACP và
chỉ nhận tác vụ được ủy quyền.

Chọn **Máy tính này** với toàn quyền truy cập, rồi **Runtime của cuộc trò chuyện → External
agent · this computer**, và chọn bản đăng ký khi có nhiều hơn một.
Desktop đọc các model của bản đăng ký đó bằng phiên đăng nhập của chính nó, không cần lượt model nào, và
liệt kê chúng trong **Model**; **Agent default** giữ lựa chọn của CLI. Mistral
Vibe, Kimi, Qwen, Devin, Hermes và Muse chọn model trong cài đặt riêng của chúng,
nên không có danh sách nào được đọc. Đọc thất bại sẽ hiển thị lời từ chối của CLI và **Read models again**.
Một model có trong danh sách không chứng minh quyền sử dụng hay hạn mức còn lại.

Runtime có sẵn trừ khi người vận hành đặt
`EXTERNAL_NATIVE_CONVERSATION_ENABLED=false`. Các CLI đã đăng ký không hứa hẹn giới hạn
chỉ đọc, nên runtime luôn chạy với quyền truy cập công cụ của riêng nó, và công cụ nền tảng
AgenticOS giữ chính sách phê duyệt của agent. Hermes nhận cùng thư mục home riêng
theo từng cuộc trò chuyện như với tác vụ được ủy quyền. Bản đăng ký không dùng
ACP bị từ chối trước khi gửi bất kỳ prompt nào, và đổi bản đăng ký hoặc model
sẽ bắt đầu một phiên gốc mới. Với đăng nhập Antigravity cá nhân, bộ chọn
nhắc lại rủi ro tài khoản mà bạn đã chấp nhận khi đăng ký nó.

Đăng nhập tài khoản thật, quyền sử dụng, hạn mức, thu hồi và tiếp tục sau khi khởi động lại vẫn
cần kiểm thử nghiệm thu. Xem [hướng dẫn ACP chính thức](https://antigravity.google/docs/ide/extensions/acp)
về các phương thức xác thực được hỗ trợ và hạn chế đối với client.

## OpenCode và Go qua ACP { #opencode-acp }

Cài OpenCode, chạy `opencode auth login` trong terminal, rồi đăng ký đường dẫn
tệp thực thi tuyệt đối của nó bằng mẫu **OpenCode** trong **External ACP
agents**. Mẫu này khởi chạy `opencode acp`. Thông tin xác thực provider, endpoint
tùy chỉnh và cài đặt dự án ở lại trong OpenCode; AgenticOS không sao chép khóa hay
ghi lại cấu hình của nó. Cách này ủy quyền tác vụ gốc và theo mặc định không chuyển tiếp
công cụ AgenticOS hay thay thế runtime của cuộc trò chuyện chính.

Dùng `inspect_acp_agent` để lấy snapshot phiên về các lựa chọn model đã cấu hình. Nó
chờ một lát để nhận các cập nhật danh mục ACP đến muộn; `refresh_pending` nghĩa là không có lựa chọn
model nào đến trong khoảng thời gian đó. Kiểm tra lại sau khi hoàn tất thiết lập CLI.
Danh mục mô tả cấu hình, không phải quyền sử dụng đã được xác minh hay hạn mức còn lại.
Đặt **External model ID** thành một ID chính xác được trả về hoặc giữ mặc định của CLI.

Với **OpenCode Go**, kết nối khóa Go trong **OpenCode Go** bằng `/connect` ngay trong
OpenCode. Đăng ký mẫu **OpenCode Go** riêng và chọn một model
`opencode-go/…`. Tác vụ đòi hỏi namespace đó cả trước khi chọn lẫn
trong cài đặt phiên đã được xác nhận; lựa chọn bị thiếu hoặc khác sẽ thất bại trước
khi có prompt suy luận. Việc khám phá lọc bỏ các provider khác khỏi bản đăng ký này.
Không có phương án tự động chuyển sang provider chính khác sau khi bị từ chối.

Go dành cho công việc lập trình. Giới hạn namespace áp dụng cho model chính;
các model phụ trợ của OpenCode và cài đặt **Extra Usage** của Go có thể phát sinh thêm
chi phí. AgenticOS báo chi tiêu bên ngoài là không được định giá. Đăng nhập tài khoản, hạn mức Go,
thu hồi và khởi động lại/tiếp tục cần kiểm thử nghiệm thu với tài khoản thật. Xem
[hướng dẫn ACP](https://opencode.ai/docs/cli/acp/) và
[thiết lập tài khoản Go](https://opencode.ai/docs/console/go/).

## Cursor qua ACP { #cursor-acp }

Cài Cursor CLI, chạy `agent login` và kiểm tra `agent status`. Đăng ký
đường dẫn tệp thực thi tuyệt đối bằng mẫu **Cursor**. Mẫu này khởi chạy `agent acp`,
đòi hỏi phương thức `cursor_login` được công bố và gỡ các giá trị ghi đè
`CURSOR_API_KEY` và `CURSOR_AUTH_TOKEN` được kế thừa. Đăng nhập do Cursor giữ;
AgenticOS không đọc tệp token, không thay đổi cài đặt Cursor hay cài CLI của nó.
Mẫu này hỗ trợ tài khoản CLI, không phải bản đăng ký bằng khóa API. Mẫu **Cursor API key** riêng được mô tả [bên dưới](#native-account-controls-and-launch-models).

Dùng `inspect_acp_agent` để xem các lựa chọn model của phiên và **External model ID** cho một
ID chính xác được trả về. Không có bộ chọn không có nghĩa là tài khoản đủ điều kiện. Mức sử dụng
không được định giá; cài đặt tài khoản Cursor quyết định phí thuê bao, phí theo nhu cầu và các khoản phí khác.
Đăng xuất bằng `agent logout`, rồi gỡ hoặc đăng ký lại mục trên Desktop để dừng
các phiên đang sở hữu và xóa trạng thái tiếp tục đã ghi nhớ. Đăng ký lại sau khi đổi
tài khoản; chỉ đổi thông tin xác thực CLI không thu hồi một tiến trình đang chạy.

Các câu hỏi gốc và bản xem xét kế hoạch đầy đủ xuất hiện trong cuộc trò chuyện trực tiếp; chỉ câu trả lời
rõ ràng của bạn mới được gửi về. Xem [câu hỏi của runtime](#runtime-questions).
Quyền công cụ ACP tiêu chuẩn dùng chính sách ủy quyền hiện có. Tích hợp này
đòi hỏi toàn quyền truy cập cục bộ và theo mặc định không chuyển tiếp công cụ AgenticOS nào. Đăng nhập tài khoản thật,
điều kiện sử dụng model, từ chối do hạn mức và khởi động lại/tiếp tục vẫn là các việc nghiệm thu cần làm tiếp.
Xem [Cursor ACP](https://cursor.com/docs/cli/acp) và
[xác thực CLI](https://cursor.com/docs/cli/reference/authentication).

## Cline qua ACP { #cline-acp }

Cài một phiên bản Cline CLI hỗ trợ ACP trực tiếp và đăng ký đường dẫn
tệp thực thi tuyệt đối của nó bằng **Cline** hoặc **Cline API key**. Cả hai khởi chạy `cline --acp`
không có cờ tự động phê duyệt, cố định `CLINE_PROVIDER=cline` và dùng vòng đời
tiến trình/phiên được sở hữu hiện có. Chúng không kết nối tới một hub chạy nền dùng chung.

Với **Cline**, hãy hoàn tất `cline auth` trước. Tiến trình con gốc gỡ
`CLINE_API_KEY` được kế thừa và xác thực bằng phương thức tài khoản `cline` được công bố.
Với **Cline API key**, khởi động Desktop với `CLINE_API_KEY` trong môi trường tiến trình của nó;
không chấp nhận khóa nào trong spec, tham số đăng ký hay tin nhắn từ máy chủ. Khóa
thiếu hoặc rỗng sẽ khiến việc khởi chạy bị từ chối trước khi phiên bắt đầu. CLI nhận
khóa đó trực tiếp; AgenticOS không quay về phiên đăng nhập đã lưu. Tích hợp này
không lưu lại thông tin xác thực nào.

`inspect_acp_agent` đọc danh mục phiên mà không suy luận. Đặt **External
model ID** thành một ID chính xác mà nó trả về hoặc giữ lựa chọn của CLI. Tín dụng tài khoản,
các gói miễn phí và các khoản phí phụ thuộc vào Cline; tích hợp này không hứa hẹn model
miễn phí hay quyền sử dụng gói thuê bao. Mức sử dụng vẫn không được định giá. Đăng ký lại hoặc
gỡ mục này sau khi thay đổi thông tin xác thực để dừng các tiến trình của nó và xóa trạng thái
tiếp tục. Cần toàn quyền truy cập cục bộ; theo mặc định công cụ nền tảng không được chuyển tiếp.

Đăng nhập bằng tài khoản/khóa, từ chối do tín dụng, model khả dụng và khởi động lại/tiếp tục vẫn cần
nghiệm thu với tài khoản thật. Xem [Cline ACP](https://github.com/cline/cline/blob/main/docs/usage/acp.mdx).

## Mistral Vibe qua ACP { #mistral-vibe-acp }

Cài Mistral Vibe, hoàn tất `vibe --setup`, rồi đăng ký đường dẫn tuyệt đối của tệp thực thi
`vibe-acp` bằng mẫu **Mistral Vibe** và không có tham số nào.
Mẫu này đòi hỏi ACP `browser-auth`, tắt telemetry cho tiến trình con này và
bật danh mục model thử nghiệm của Vibe. Nó để các tệp cấu hình và thông tin xác thực
lại cho Vibe. Đăng nhập qua trình duyệt có thể cấp hoặc dùng lại một khóa API; điều đó không
chứng minh quyền sử dụng gói thuê bao Le Chat.

`inspect_acp_agent` chờ một lát để nhận cập nhật danh mục phiên và bao gồm
`credentials` đã được làm sạch: `kind=api_key`, nguồn của nó (`os_keyring`, `cli_file` hoặc
`environment`) và việc Vibe có báo đăng xuất gốc là khả dụng hay không. Báo cáo tác vụ
mang cùng các thông tin đó. Không có danh tính tài khoản, khóa, tên miền hay lỗi cấu hình nào được
sao chép vào các kết quả đó. Hợp đồng trạng thái không xác định hoặc thông tin xác thực không khả dụng
sẽ thất bại trước khi có prompt suy luận. Trạng thái mô tả nơi lưu thông tin xác thực, không phải
tín dụng còn lại hay gói của tài khoản.

Hãy giữ phí API và phí thuê bao dưới sự kiểm soát của chính tài khoản đó; việc sử dụng bên ngoài
không được định giá. Khóa được kế thừa ở lại với CLI và không thể thu hồi bằng cách gỡ
một bản đăng ký. Dùng các điều khiển thiết lập/tài khoản của chính Vibe, rồi gỡ hoặc đăng ký lại
mục trên Desktop để dừng các tiến trình được sở hữu và xóa trạng thái tiếp tục. Cách này hỗ trợ
xác thực qua trình duyệt cục bộ, không hỗ trợ đăng nhập trình duyệt được ủy quyền trên một máy chủ từ xa.
Cần toàn quyền truy cập cục bộ; chuyển tiếp công cụ nền tảng là một tùy chọn rõ ràng được mô tả [ở trên](#runtime-platform-tools).
Đăng nhập tài khoản thật, giới hạn tín dụng, đăng xuất và khởi động lại/tiếp tục cần kiểm thử
nghiệm thu. Xem [thiết lập Vibe ACP](https://docs.mistral.ai/vibe/code/use-vibe-in-other-ides).

Mistral Vibe báo `configuration_policy=launch`: hãy chọn một External model ID được công bố. Desktop chỉ đặt `VIBE_ACTIVE_MODEL` trong tiến trình con này; nó không bao giờ gọi thao tác model có ghi cài đặt của Vibe.

## Grok Build qua ACP { #grok-acp }

Cài Grok Build, hoàn tất `grok login` (hoặc `grok login --device-auth`), và đăng ký đường dẫn tuyệt đối của `grok` bằng mẫu **Grok**. Mẫu này khởi chạy `--no-auto-update agent stdio`, gỡ `XAI_API_KEY` và `GROK_CODE_XAI_API_KEY` được kế thừa, và chỉ đặt `GROK_DISABLE_API_KEY_AUTH=true` cho tiến trình con này.

AgenticOS đòi hỏi phương thức `cached_token` được công bố, từ chối runtime vẫn còn công bố `xai.api_key`, và yêu cầu xác thực không giao diện. Nó không nhập tệp token và cũng không quay về một khóa hay một phiên đăng nhập khác. Kiểm tra model qua `inspect_acp_agent`; cài đặt tài khoản, gateway và gói quyết định tính khả dụng và việc tính phí. Mẫu này không hứa hẹn rằng mọi gói Grok đều có Build. Câu hỏi cho con người dùng thẻ trong cuộc trò chuyện trực tiếp; câu trả lời cuối cùng rỗng là một lỗi rõ ràng.

Đăng ký lại sau khi đổi tài khoản. Mẫu **Grok API key** riêng tách thông tin xác thực đó khỏi các tài khoản CLI đã lưu; xem [điều khiển tài khoản gốc](#native-account-controls-and-launch-models). Đăng nhập tài khoản thật, hạn mức, hủy và quyền truy cập model vẫn là các kiểm tra nghiệm thu. Xem [tài liệu tham khảo Grok CLI](https://docs.x.ai/build/cli/reference).

## Kimi Code qua ACP { #kimi-acp }

Cài Kimi Code CLI, hoàn tất `kimi login`, và đăng ký đường dẫn tuyệt đối của `kimi` bằng **Kimi Code**. Mẫu này khởi chạy `acp` và đòi hỏi xác thực `login` được công bố. Thao tác này kiểm tra trạng thái sẵn sàng đăng nhập của CLI; AgenticOS không mở terminal đăng nhập hay nhập tệp token. Thông tin xác thực thiếu hoặc hết hạn sẽ dừng tác vụ mà không thử phương thức khác.

Chọn một ID model Kimi chính xác từ `inspect_acp_agent`. Host khởi chạy đã được kiểm tra mã nguồn chỉ thay đổi cấu hình trong bộ nhớ của nó; Kimi giữ thông tin xác thực, việc làm mới và tính phí. Câu hỏi cho con người vẫn dùng thẻ trong cuộc trò chuyện trực tiếp.

Đăng ký lại sau khi đổi tài khoản. Quyền sử dụng với tài khoản thật, hạn mức, kết nối lại, hủy và model khả dụng vẫn là các kiểm tra nghiệm thu. Đây là thực thi cục bộ được ủy quyền; theo mặc định nó không chuyển tiếp công cụ nền tảng AgenticOS nào. Xem [Kimi ACP](https://www.kimi.com/code/docs/en/kimi-code-cli/reference/kimi-acp).

## Gói thuê bao Qwen qua ACP { #qwen-subscription-acp }

Cài một phiên bản Qwen Code CLI hiện hành, chạy `qwen`, và dùng `/auth` để chọn **Qwen Account with Subscription**. Đăng ký đường dẫn tuyệt đối của `qwen` bằng **Qwen subscription**. Tiến trình con khởi chạy `--acp --auth-type=qwen-subscription` và gỡ `OPENAI_API_KEY`, `OPENAI_BASE_URL`, `OPENAI_MODEL` và `DASHSCOPE_API_KEY` được kế thừa. Phiên bản CLI không được hỗ trợ phải được nâng cấp thay vì thay bằng phương án dự phòng dùng khóa API.

Mẫu này không gọi `authenticate` của ACP, vì lệnh đó có thể thay đổi lựa chọn xác thực đã lưu. Qwen dùng phiên đăng nhập gói thuê bao của riêng nó. Một ID model được công bố (tùy chọn) được truyền qua `--model` khi khởi chạy và phải được xác nhận trước khi suy luận.

Quyền truy cập gói thuê bao Qwen Plus/Pro khác với khóa API của Alibaba Model Studio và các endpoint Coding/Token Plan. Hạn mức OAuth miễn phí kiểu cũ đã bị ngừng không được cung cấp. Gói và hạn mức cần nghiệm thu với tài khoản thật, cùng với hết hạn/thu hồi, hủy, kết nối lại và model khả dụng. Đăng ký lại sau khi đổi tài khoản. Chuyển tiếp công cụ nền tảng là một tùy chọn rõ ràng được mô tả [ở trên](#runtime-platform-tools). Xem [xác thực Qwen](https://qwenlm.github.io/qwen-code-docs/en/users/configuration/auth/).

## Devin CLI qua ACP { #devin-acp }

Cài Devin CLI, hoàn tất `devin auth login` và kiểm tra `devin auth status`. Đăng ký đường dẫn tuyệt đối của `devin` bằng **Devin**. Mẫu này khởi chạy `--permission-mode normal acp`, đòi hỏi phương thức `devin-browser` được công bố, và từ chối các cờ đám mây hoặc bỏ qua quyền bổ sung. Thông tin xác thực ở lại trong CLI; AgenticOS không nhập chúng.

Cách này ủy quyền cho CLI cục bộ, không phải API tác vụ Devin Cloud. Một model được công bố (tùy chọn) được truyền qua `--model` khi khởi chạy và phải được xác nhận trước khi suy luận. Chính sách tài khoản quyết định quyền truy cập và tính phí.

Đăng ký lại sau khi đổi tài khoản. Đăng nhập/hết hạn/thu hồi, hạn mức, model, tiếp tục nhiều lượt, hủy và thay tài khoản cần nghiệm thu với tài khoản thật. Giao diện nhập liệu cho con người gốc vẫn chưa được xác minh. Chuyển tiếp công cụ nền tảng có phạm vi là một tùy chọn rõ ràng được mô tả [ở trên](#runtime-platform-tools). Xem [Devin ACP](https://docs.devin.ai/cli/acp/zed) và [các lệnh](https://docs.devin.ai/cli/reference/commands).

## Pi qua RPC gốc { #pi-rpc }

Đăng ký **Pi** trong Cài đặt → Ứng dụng máy tính với đường dẫn tuyệt đối của `pi`. Mẫu này khởi chạy chính xác `--mode rpc`, dùng provider, model, tài khoản và extension của chính Pi. Hãy hoàn tất đăng nhập và chọn model trong Pi trước; để trống External model ID. Đây là thực thi được ủy quyền trong một thư mục toàn quyền truy cập đã được duyệt rõ ràng, không có sandbox của hệ điều hành. Công cụ nền tảng tắt theo mặc định; mẫu này không bao giờ xuất khóa từ vault. Công cụ và extension cục bộ của Pi giữ đặc quyền của riêng chúng. Phí thuê bao hoặc API theo tài khoản được chọn và vẫn không được định giá.

Dùng `inspect_acp_agent` để khám phá các ID model có tiền tố provider từ danh mục Pi đã cấu hình. Tên công cụ được giữ để tương thích; phương thức truyền là Pi RPC, không phải ACP. Một danh sách không xác lập việc xác thực, quyền sử dụng hay tín dụng. Tác vụ có tên ghi nhớ tệp phiên gốc trong phạm vi tenant/người/cuộc trò chuyện/thư mục/revision bản đăng ký hiện có. Đăng ký lại sau khi đổi tài khoản. Tiếp tục thất bại sẽ bị từ chối thay vì âm thầm bắt đầu một phiên khác.

Việc hoàn tất chờ `agent_settled`, kể cả các lần thử lại tự động và nén ngữ cảnh sau `agent_end`. Prompt thất bại, bị hủy ngang, đang xếp hàng hoặc do extension xử lý không bao giờ được báo là hoàn tất. Dừng sẽ xóa công việc đang xếp hàng, hủy lượt đang chạy và đóng cây tiến trình được sở hữu. Các hộp thoại extension được hỗ trợ dùng thẻ trong cuộc trò chuyện trực tiếp; không có câu trả lời nào của con người được tự tạo ra. Stream với tài khoản thật, khởi động lại/tiếp tục, hạn mức, hủy và khả năng tương thích extension vẫn là các kiểm tra nghiệm thu. Xem [Pi RPC](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/rpc.md).

## Muse qua SDK chính thức { #muse-sdk }

Chọn **Muse** hoặc **Muse API key** trong Cài đặt → Ứng dụng máy tính, với đường dẫn tuyệt đối đến Muse CLI **1.4.23**. AgenticOS đóng gói `@muse-code/sdk` tương ứng, cấp phép MIT, trong runtime Node được quản lý của nó. SDK gốc sở hữu việc thương lượng MSP, dựng lại sự kiện, phát lại và kết quả của lượt; một adapter của AgenticOS kết nối nó với phương thức truyền tác vụ hiện có. Nó khởi động tiến trình `muse serve` chạy tiền cảnh của riêng mình. Nó không gắn vào một daemon hay coi tài khoản Meta là một token model chung chung.

Hoàn tất thiết lập lần chạy đầu trong `muse`. Muse ưu tiên khóa trong biến môi trường hơn khóa đã lưu, rồi mới đến đăng nhập qua trình duyệt. Kiểm tra runtime để thấy nguồn khóa API hoặc OAuth đang có hiệu lực, mà không sao chép token hay nhãn tài khoản vào báo cáo. Chế độ khóa API đòi hỏi `META_API_KEY` trong Desktop và xác nhận luồng khóa môi trường; khóa đã lưu hoặc phiên trình duyệt không thể âm thầm thay thế nó. Đăng nhập qua trình duyệt không xác lập quyền sử dụng hay việc tính phí. Tài khoản Meta được quản lý có thể đòi hỏi khóa API. Mức sử dụng vẫn không được định giá.

Tác vụ đòi hỏi sự đồng ý rõ ràng cho thư mục toàn quyền truy cập. Muse giữ công cụ gốc và các extension đã cấu hình; theo mặc định công cụ nền tảng không được chuyển tiếp và không có chế độ thực thi không có công cụ. Khám phá danh mục model có tiền tố provider hiện tại bằng `inspect_acp_agent`; đổi model đòi hỏi khớp với danh mục và được máy chủ xác nhận. Phiên bền vững dùng lịch sử tiếp tục có phạm vi hiện có; cơ chế lưu trữ không được hỗ trợ hoặc SDK/CLI không khớp sẽ khiến việc thực thi bị từ chối. Hủy sẽ đến lượt của SDK và đóng cây tiến trình được sở hữu. Kết quả cuối thất bại và không xác định không bao giờ trở thành hoàn tất. Quyền sử dụng với tài khoản thật, hạn mức, khởi động lại/tiếp tục, dừng và khả năng tương thích của extension đã cài vẫn là các kiểm thử nghiệm thu. Xem [Muse SDK](https://github.com/meta-models/muse-code-sdk) và [xác thực](https://www.musemuse.dev/docs/muse-code/auth).

## Câu hỏi của runtime { #runtime-questions }

Câu hỏi và bản xem xét kế hoạch đầy đủ của Cursor, câu hỏi của Grok, phương án dự phòng question-permission của Kimi, các hộp thoại select/confirm/input/editor của Pi và đầu vào người dùng của Muse SDK xuất hiện trong thẻ hiện có của cuộc trò chuyện trực tiếp. Giới hạn của câu hỏi nhiều lựa chọn, các danh tính được đưa ra và bản xem trước gốc được giữ nguyên. Trình soạn thảo của Pi giữ thụt lề, ngắt dòng và một nội dung thay thế rỗng rõ ràng. Yêu cầu mật khẩu ở lại trong phiên đăng nhập của chính nhà cung cấp.

Câu trả lời đòi hỏi socket trực tiếp, đã được ủy quyền của người khởi tạo và danh tính câu hỏi hiện tại. Dừng, mất kết nối, hết hạn gốc hoặc kết thúc cuối cùng sẽ đóng thẻ đang chờ; một câu trả lời đến muộn không thể trả lời cho một yêu cầu sau đó. Khi không có nơi hiển thị câu hỏi trực tiếp, các yêu cầu được hỗ trợ sẽ bị hủy một cách rõ ràng. Các hộp thoại này không cấp quyền công cụ hay làm yếu chính sách ủy quyền đã cấu hình. Câu hỏi và câu trả lời được chấp nhận đi vào dòng thời gian hiện có của cuộc trò chuyện.

### Quản lý tài khoản Muse trong Desktop { #muse-account }

Mỗi bản đăng ký Muse có **Check account**, **Sign in to Muse** và **Sign out of Muse**. Đăng nhập thiết bị dùng SDK đã chốt phiên bản và luồng device-code của chính Muse. Xác nhận lời nhắc gốc, mở địa chỉ HTTPS được hiển thị và nhập mã của nó. Giữ Cài đặt mở cho đến khi hoàn tất. Hủy, đóng điều khiển, bản đăng ký/máy chủ bị thay đổi hoặc mười phút mà chưa hoàn tất sẽ kết thúc tiến trình đăng nhập được sở hữu. Không có nhãn tài khoản, khóa hay mã thiết bị nào được gửi đến backend hoặc model.

Đăng nhập đòi hỏi một tài khoản Muse đã đăng xuất và không có khóa API ghi đè. Mẫu bắt buộc dùng khóa môi trường có trạng thái và đăng xuất, không có đăng nhập qua trình duyệt. Đăng xuất gỡ tài khoản/khóa đã lưu của Muse, trong khi `META_API_KEY` được kế thừa vẫn có hiệu lực và được báo như vậy. Đổi tài khoản sẽ dừng mọi tác vụ Muse và xóa trạng thái tiếp tục của chúng vì thông tin xác thực CLI cục bộ của nó được dùng chung. Tác vụ Muse mới chờ cho đến khi việc quản lý tài khoản hoàn tất. Việc nghiệm thu gói của nhà cung cấp và đăng nhập/đăng xuất thiết bị với tài khoản thật vẫn là các smoke test.

## Pi với một khóa API được chọn từ vault { #pi-vault-key }

Đăng ký **Pi · Inception**, **Pi · DeepSeek** hoặc **Pi · OpenRouter** với đường dẫn tuyệt đối đến Pi CLI **1.5.2**. Trong cấu hình External ACP agent, chọn cùng **Vault-key provider**, chọn khóa API trong vault của nó và đặt một **External model ID** có tiền tố provider, như `deepseek/<model-id>`. Đây là các luồng khóa API, tách biệt với các tài khoản đã lưu của chính Pi và các provider Pydantic AI trực tiếp hiện có.

Chỉ máy tính toàn quyền truy cập riêng tư, đã được duyệt của thành viên khởi tạo mới được nhận khóa. Chỉ có quyền chạy agent là chưa đủ: tư cách thành viên tổ chức hiện tại và quyền xem độc lập đối với đúng khóa vault này được kiểm tra trước mỗi lần khởi chạy hoặc kiểm tra. Run ẩn danh, phòng dùng chung và run mạo danh không thể xuất khóa. Bản đăng ký gốc phải xác nhận cùng provider trước khi có thể gửi prompt. Xoay vòng khóa sẽ thay đổi phạm vi tiếp tục.

Pi dùng một cấu hình riêng tư tạm thời không có phiên đăng nhập đã lưu hay extension, skill, mẫu prompt hoặc máy chủ MCP được khám phá. Một extension không chứa khóa nhận khóa trong môi trường tiến trình con của nó, gỡ các biến bootstrap và ghi đè xác thực của provider, kể cả cả hai kiểu header của OpenRouter. Khóa không bao giờ đi vào tham số lệnh, tệp được sinh ra, tham số công cụ của model hay báo cáo. Công cụ gốc giữ toàn quyền truy cập cục bộ; đây không phải sandbox của hệ điều hành. Các đoạn văn bản bị giữ lại cho đến khi một câu trả lời hoàn chỉnh có thể được che thông tin nhạy cảm; hoạt động công cụ vẫn hiển thị.

ID model trò chuyện, giới hạn ngữ cảnh/đầu ra và giá của Inception lấy từ danh mục trò chuyện hiện tại đã xác thực của nó. DeepSeek và OpenRouter dùng danh mục và phương thức truyền Pi đã chốt phiên bản. Đổi model chính xác đòi hỏi một xác nhận gốc khớp. Việc kiểm tra trả về tối đa 128 lựa chọn, giữ model hiện tại ở đầu và báo việc bị cắt bớt; một danh sách model không chứng minh quyền sử dụng của tài khoản hay tín dụng còn lại. Các khoản phí vẫn không được định giá trong AgenticOS. Khóa không hợp lệ, từ chối do tín dụng và model không được hỗ trợ sẽ thất bại mà không chuyển sang tài khoản đã lưu khác hay phương án tính phí dự phòng.

Tệp phiên gốc riêng tư vẫn giới hạn theo bên gọi, agent, cuộc trò chuyện, thư mục, bản đăng ký và revision của khóa được chọn. Cấu hình tạm thời bị gỡ cùng tiến trình được sở hữu. Gỡ hoặc đăng ký lại mục gốc để thu hồi trạng thái tiếp tục của nó. Smoke test tài khoản/khóa bao gồm công việc được stream, 401/402, hạn mức, khởi động lại/tiếp tục và Dừng. Chuyển tiếp công cụ nền tảng là một tùy chọn rõ ràng được mô tả [ở trên](#runtime-platform-tools). Xem [extension provider của Pi](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/custom-provider.md) và [model của Inception](https://www.inceptionlabs.ai/models).

Codex và Claude Agent có sẵn trừ khi người vận hành đặt `CODEX_NATIVE_CONVERSATION_ENABLED=false` hoặc `CLAUDE_NATIVE_CONVERSATION_ENABLED=false`. Mỗi người dùng tài khoản CLI của riêng mình và chịu trách nhiệm về các điều khoản của nó. OpenAI không cho phép xác thực App Server cho dịch vụ thương mại hoặc được lưu trữ nếu chưa được chấp thuận, và Anthropic đòi hỏi chấp thuận trước để cung cấp đăng nhập claude.ai hoặc giới hạn tốc độ dành cho người tiêu dùng trong một sản phẩm SDK bên thứ ba; bộ chọn nêu rõ rằng provider có thể giới hạn hoặc đình chỉ tài khoản. Các công tắc này không xác lập quyền sử dụng hay sự chấp thuận. Đổi đăng nhập qua Desktop sẽ dừng các tiến trình đang chạy của runtime đó và xóa trạng thái tiếp tục đã lưu của nó; hãy đặt lại phiên gốc trước khi tiếp tục. Đổi tài khoản thủ công bên ngoài Desktop cũng đòi hỏi đặt lại một cách rõ ràng.

Claude Agent dùng adapter ACP Claude Code đã chốt phiên bản hiện có làm runtime chính của cuộc trò chuyện, với cùng hợp đồng phiên riêng tư, stream, chính sách công cụ và khôi phục như Codex. Tệp nhị phân của nhà cung cấp và các phương thức xác thực của nó được giữ nguyên. Giao diện dùng tên “Claude Agent” được cho phép.

## Runtime tiền cảnh Hermes {#hermes-runtime}

Đăng ký **Python executable** từ một môi trường Hermes đã chuẩn bị, với mẫu Hermes và không có tham số nào. Tích hợp này dùng revision mã nguồn Hermes `91cb42b51bddc6841c4e50183c41c96d59e48516`. Chuẩn bị bản checkout đó theo hướng dẫn phụ thuộc của upstream, rồi chọn môi trường Python của nó. Desktop xác minh ba tệp ranh giới adapter trước khi suy luận. Revision mã nguồn khác bị từ chối cho đến khi hợp đồng của nó được xem xét.

Desktop chạy `HermesACPAgent(session_manager=SessionManager())` trong tiến trình riêng của nó. Gọi `hermes acp` thông thường sẽ chọn trình xem gateway dùng chung thay thế. Trình quản lý phiên rõ ràng giữ tích hợp này ở tiền cảnh: Dừng sẽ đóng cây tiến trình được sở hữu và không bao giờ dừng hay mượn một gateway cá nhân. Khám phá model, stream nhiều lượt, quyền gốc và công cụ nền tảng có phạm vi (tùy chọn) dùng ranh giới ACP hiện có.

Cuộc trò chuyện riêng tư của mỗi thành viên khởi tạo nhận một thư mục home Hermes riêng, đồng thời gắn với agent, thư mục gốc, kết nối và revision bản đăng ký. Run dùng chung hoặc mạo danh bị từ chối. Lần khởi chạy đầu hiển thị chính xác thư mục home và hướng dẫn thiết lập cục bộ. Đặt `HERMES_HOME` thành thư mục đó trong terminal và chạy Python đã chọn với `-m hermes_cli.main --profile default setup`; với Nous Portal dùng `-m hermes_cli.main --profile default auth add nous --type oauth`. Cấu hình model/provider ở đó. Không có thư mục home, bộ nhớ, skill hay tệp token hiện có nào được nhập.

Hermes sở hữu thông tin xác thực, việc làm mới, phí API/thuê bao đã cấu hình và công cụ gốc. Đăng nhập và danh mục model không xác lập quyền sử dụng gói. Mức sử dụng không được định giá. Hãy dừng run trước khi đổi tài khoản và đăng ký lại để vô hiệu hóa trạng thái tiếp tục và chọn một profile mới. Gỡ bản đăng ký không xóa tệp profile của nhà cung cấp; hãy loại bỏ riêng thư mục home đó khi không còn cần tài khoản của nó. Công cụ gốc giữ toàn quyền truy cập cục bộ đã được duyệt rõ ràng. Các kiểm tra với tài khoản thật được ghi nhận riêng trong PR.

## Điều khiển tài khoản gốc và model khi khởi chạy { #native-account-controls-and-launch-models }

Trong **Cài đặt → Ứng dụng máy tính**, các bản đăng ký Cursor, Grok, Kimi, Devin và Vibe có trạng thái tài khoản, đăng nhập, kết nối lại, đăng xuất và hủy. Kết nối lại sẽ đăng xuất trước. Một xác nhận gốc nêu tên tệp thực thi trước khi thay đổi; mọi bản đăng ký của CLI đó đều dừng, trạng thái tiếp tục đã lưu và sự đồng ý bị xóa, và các lần khởi chạy mới chờ tiến trình tài khoản dừng. Đăng nhập vẫn thuộc về nhà cung cấp; mã và chi tiết thông tin xác thực không bao giờ đến backend. Vibe báo rõ các khóa môi trường được kế thừa và từ chối gỡ chúng.

**Cursor API key** đòi hỏi `CURSOR_API_KEY` của Desktop và gỡ `CURSOR_AUTH_TOKEN`. **Grok API key** đòi hỏi `XAI_API_KEY`, dùng một `GROK_HOME` riêng tư không có tài khoản hay cài đặt được sao chép, và chỉ xác thực dưới dạng `xai.api_key`. Dữ liệu phiên có phạm vi vẫn còn sau khi tiến trình khởi động lại; `auth.json` do CLI sở hữu bị gỡ khi thoát và trước khi dùng lại sau một lần crash. Khóa bị thiếu hoặc xác thực bị từ chối không bao giờ chọn một phiên đăng nhập đã lưu. Việc khám phá model dùng cùng đường dẫn thông tin xác thực cô lập đó.

Lựa chọn model của Vibe, Kimi, Qwen và Devin áp dụng cho tiến trình được khởi chạy (`configuration_policy=launch`), không bao giờ cho mặc định của người dùng. Runtime phải xác nhận model được yêu cầu trước bất kỳ prompt nào; không khớp và ghi đè suy luận riêng đều bị từ chối. Để trống model để giữ mặc định của CLI. Lựa chọn Kimi đòi hỏi revision mã nguồn được cài bằng Python `9ab1286b8fe4e6bcd116949a27ce5e0ac3389c82`; hãy đăng ký trình khởi chạy `kimi` có shebang trỏ đến Python của môi trường đó. Host được sở hữu kiểm tra dấu vân tay mã nguồn trước khi tải nó. CLI dạng đóng gói cố định hoặc không tương thích bị từ chối với ghi đè model.

Hãy cập nhật API và Desktop cùng lúc. Các điều khiển và kiểm thử giao thức này không xác minh quyền truy cập gói, hạn mức hay tính phí với tài khoản thật; các kiểm thử nghiệm thu đó vẫn được hoãn lại.
