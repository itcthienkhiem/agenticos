---
source_sha: "3b896741cc56"
---

# Cấu hình { #configuration }

Cấu hình dịch vụ được quản lý qua biến môi trường, nạp từ `backend/.env` bằng
[pydantic-settings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/).

Cách trình bày console và thời điểm hiển thị thông báo được lưu trong cơ sở dữ liệu
qua giao diện. Phạm vi khả dụng của bản triển khai giới hạn những thành phần nào của
trang chủ trò chuyện và những lời nhắc thiết lập nào có thể xuất hiện; mặc định của tổ
chức và tùy chọn thành viên cá nhân chọn trong số các thành phần khả dụng đó. Việc ẩn
lời nhắc kéo dài 1, 3 hoặc 7 ngày. Hạn của thông báo do máy chủ áp dụng, còn thời điểm
kết thúc bảo trì theo kế hoạch chỉ mang tính thông tin và không tự mở lại hệ thống.
Xem [Trải nghiệm console](console.md#console-experience) để biết các tùy chọn và quy
tắc kế thừa.

Các cài đặt được định nghĩa trong `app/core/config.py` và truy cập qua đối tượng toàn
cục `settings`:

```python
from app.core.config import settings

print(settings.MAX_UPLOAD_SIZE_MB)
print(settings.DEBUG)
```

## Bắt đầu { #getting-started }

`make install` tạo `backend/.env` từ `backend/.env.example` khi chưa có tệp này, và
sau đó không bao giờ đụng đến nó nữa — nên với một bản checkout mới thì không có gì
phải sao chép, còn với bản đã có thì không mất gì.

Trước khi bất cứ thứ gì được đưa lên một mạng mà người khác cũng dùng, hãy đặt các giá
trị mà tệp ví dụ chỉ để làm chỗ giữ:

```bash
openssl rand -hex 32   # SECRET_KEY — signs every access token
openssl rand -hex 32   # VAULT_MASTER_KEY — unwraps every credential stored at rest
```

!!! danger "`SECRET_KEY` đi kèm dưới dạng một chuỗi đã công khai"

    `VAULT_MASTER_KEY` để trống sẽ dùng giá trị này thay thế, để một bản checkout mới
    chạy được. Cả hai đều ổn trên máy cá nhân, nhưng ở mọi nơi khác chúng là toàn bộ
    sự an toàn của bản triển khai. Đặt `VAULT_MASTER_KEY` một cách tường minh cũng là
    điều giúp các bí mật đã lưu vẫn dùng được sau khi xoay vòng `SECRET_KEY`.

Cấu hình từ chối `VAULT_MASTER_KEY` chưa đặt khi ngoài môi trường `local`/`development`.

## Cài đặt dự án { #project-settings }

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `PROJECT_NAME` | `agenticos` | Tên hiển thị của dự án |
| `API_V1_STR` | `/api/v1` | Tiền tố phiên bản API |
| `DEBUG` | `false` | Bật chế độ gỡ lỗi (lỗi chi tiết, tự tải lại) |
| `ENVIRONMENT` | `local` | Một trong: `development`, `local`, `staging`, `production` |
| `TIMEZONE` | `UTC` | Múi giờ IANA (ví dụ `UTC`, `Europe/Warsaw`, `America/New_York`) |
| `MODELS_CACHE_DIR` | `./models_cache` | Thư mục chứa các model ML đã lưu đệm |
| `MEDIA_DIR` | `./media` | Thư mục chứa tệp tải lên |
| `MAX_UPLOAD_SIZE_MB` | `50` | Giới hạn cho tài liệu trong kho tri thức, và là con số mà giới hạn toàn bộ request bên dưới được suy ra từ đó. Một tài liệu ở kích thước này được chia đoạn và embed, không được giữ nguyên một khối |
| `CHAT_MAX_UPLOAD_SIZE_MB` | `10` | Dung lượng được phép đính kèm trong trò chuyện. Là cài đặt riêng chứ không dùng chung cài đặt trên, vì tệp đính kèm cho một agent không có workspace được dán nguyên vào prompt — nên hai nơi này thất bại theo cách khác nhau ở cùng một kích thước. Trước đây là 10 MiB cố định trong mã mà không quản trị viên nào nâng được ([#498](https://github.com/vstorm-co/agenticos/issues/498)); container frontend đọc cùng `CHAT_MAX_UPLOAD_SIZE_MB` khi chạy, nên hãy đặt cùng một giá trị cho cả hai container, nếu không ô soạn tin sẽ từ chối một tệp mà máy chủ lại chấp nhận |
| `EMBED_MAX_UPLOAD_SIZE_MB` | `5` | Dung lượng mà một **người lạ** được tải lên một trang được lưu trữ. Là giới hạn chồng lên `CHAT_MAX_UPLOAD_SIZE_MB`, không bao giờ là cách vượt qua nó |
| `ML_MAX_UPLOAD_SIZE_MB` | `25` | Dung lượng mà một lần gọi [dịch vụ ML](ml-services.md) được gửi — một tài liệu cần phân tích, một bản quét cần nhận dạng, một bản ghi âm cần chuyển thành văn bản. Là cài đặt riêng vì dữ liệu được phân tích hoặc gửi đến một engine bên trong một request chứ không được ghi xuống, nên giới hạn này là về những gì một lần gọi đồng bộ được phép chiếm. Nó bằng 25 MB của chính client chuyển giọng nói thành văn bản, giới hạn engine nhỏ nhất phía sau bề mặt đó |
| `ML_MAX_CONCURRENT_PARSES` | `4` | Số tài liệu một worker phân tích cùng lúc cho [dịch vụ ML](ml-services.md). Giới hạn tần suất chỉ đếm số lần bắt đầu và không thấy những gì vẫn đang chạy, nên nếu không có cài đặt này, hạn mức OCR của một phút sẽ là chừng ấy lần nhận dạng cùng chạy. Vượt quá, bên gọi bị từ chối kèm `Retry-After` thay vì được xếp hàng |
| `BROWSER_CDP_ALLOWED_HOSTS` | `[]` (trống) | Các hostname mà một agent duyệt web được phép điều khiển Chromium tại đó. `cdp_url` đến từ spec của agent, do bất kỳ ai có quyền `edit` trên agent đó viết, nên địa chỉ do tenant kiểm soát còn request lại là của bản triển khai này - lý do đây là danh sách cho phép chứ không phải bộ chặn SSRF mà mọi URL khác do tenant cung cấp đi qua. Bộ chặn đó chỉ chấp nhận địa chỉ _công khai_, nên nó từ chối dịch vụ trình duyệt cô lập trên mạng riêng của bản triển khai mà [capability](reference/capabilities.md#browser-automation) bảo bạn chạy, và lại chấp nhận một trình gỡ lỗi CDP lộ ra internet, điều còn tệ hơn. So khớp chính xác và không phân biệt hoa thường, không có ký tự đại diện. Để trống thì từ chối hoàn toàn tự động hóa trình duyệt |
| `SMS_LINK_MAX_AGE_DAYS` | `90` | Thời gian một số điện thoại còn liên kết với tài khoản trước khi người dùng phải liên kết lại. Một số điện thoại có thể bị cấp lại hoặc bị chiếm, nên liên kết SMS sẽ hết hạn; `0` giữ liên kết mãi mãi. |
| `MIRAGE_ALLOWED_HOSTS` | `[]` (trống) | Các hostname mà một thư mục [terminal ảo](reference/capabilities.md#mirage) được phép kết nối đến khi tác giả của nó gõ địa chỉ: một máy chủ SSH, host trong DSN Postgres hoặc MongoDB, một máy chủ IMAP. Địa chỉ đến từ spec của agent hoặc một bí mật mà spec nêu tên, và kết nối được thực hiện từ bản triển khai này. So khớp chính xác và không phân biệt hoa thường. Khi xuất bản sẽ kiểm tra host được gõ, và mỗi lần run kiểm tra các host bên trong bí mật. Để trống thì không cho phép địa chỉ gõ tay nào. Các dịch vụ có API cố định, như Drive, GitHub và Notion, không cần mục nào |
| `COMPUTER_DAEMON_ALLOWED_HOSTS` | `[]` (trống) | Các hostname mà một agent [điều khiển máy tính](reference/capabilities.md#computer-use) được phép điều khiển desktop `computerd` tại đó. `daemon_url` nằm trong spec của agent và một lần run gửi token của daemon đến bất cứ đâu nó chỉ định, nên đây là danh sách cho phép giống `BROWSER_CDP_ALLOWED_HOSTS`: chính xác, không phân biệt hoa thường, không có ký tự đại diện. Được kiểm tra khi xuất bản và lại kiểm tra mỗi khi một lần run mở daemon, nên gỡ một host sẽ chặn cả các agent đã xuất bản. Token không phải là cài đặt: nó thuộc về tổ chức, nằm trong vault của tổ chức, nên mọi tổ chức đều có thể nêu một host được phép nhưng chỉ tổ chức giữ token của desktop đó mới vào được. Để trống thì từ chối backend daemon; một desktop trong sandbox của agent không cần mục nào |
| `BROWSER_SIGN_IN_CDP_URL` | `""` (trống) | Trình duyệt mà một người dùng để đăng nhập vào một trang web từ **Cài đặt → Đăng nhập**, nơi không agent nào chỉ định trình duyệt - dịch vụ `browser` của compose là `http://browser:9222`. Host của nó phải nằm trong `BROWSER_CDP_ALLOWED_HOSTS`. Trang web phải là địa chỉ công khai, và chỉ người đã mở nó mới được xem. Để trống thì ẩn tùy chọn này |
| `VISUAL_RENDER_CDP_URL` | `""` (trống) | Trình duyệt dùng để vẽ một [hình trực quan](reference/capabilities.md#visuals) thành ảnh ở nơi không khung nào chạy được nó - một câu trả lời trong Slack, Telegram hoặc Mattermost, và ảnh thu nhỏ của một trang trên Tổng quan. Dịch vụ `browser` của compose là `http://browser:9222`; host của nó phải nằm trong `BROWSER_CDP_ALLOWED_HOSTS`. Từ đó bản vẽ không chạm tới được gì: mọi request nó tạo ra đều được bản triển khai trả lời hoặc bị từ chối. Để trống thì ứng dụng chat nhận câu trả lời mà không có ảnh |
| `BROWSER_EGRESS_PROXY` | `""` (trống); compose đặt `http://browser-egress:3128` | Proxy mà trình duyệt của chính bản triển khai dùng để truy cập mọi trang web. Dịch vụ `browser-egress` của compose là `http://browser-egress:3128` (`docker compose --profile browser up -d browser-egress`): nó tự phân giải từng host, từ chối các địa chỉ riêng, loopback, link-local và metadata, rồi kết nối đến chính địa chỉ đã kiểm tra, nên cả chuyển hướng lẫn DNS rebinding đều không đưa được một trang vào trong mạng. Được dùng cho mọi lần duyệt không có proxy của tổ chức, và không dùng cho trình duyệt được lưu trữ bên ngoài. Một công cụ nội bộ mà agent cần duyệt phải có ngoại lệ trong `docker/browser-egress/squid.conf`. Để trống thì trình duyệt đi thẳng ra ngoài: chỉ đặt `BROWSER_EGRESS_PROXY=` trong `.env` gốc cho một trình duyệt nằm ngoài compose không tới được proxy. Khi không có proxy, mỗi trang được kiểm tra ở request đầu tiên trong một tab và sau đó trình duyệt tự phân giải tên, nên một tên bị rebind sang địa chỉ riêng ở lần sau trong cùng tab sẽ không bị phát hiện |
| `OUTBOUND_PRIVATE_ALLOWLIST` | `[]` (trống) | Các host và mạng trên mạng riêng của bạn mà một request được phép tới dù chúng phân giải ra địa chỉ riêng, như wiki, máy chủ Git hoặc máy chủ MCP: `["wiki", ".corp.example", "10.1.2.0/24"]`. Một mục là một host chính xác (`wiki`, không phân biệt hoa thường), một hậu tố có dấu chấm đầu (`.corp.example` khớp `mcp.corp.example` và `a.b.corp.example`, không khớp chính `corp.example`), một địa chỉ IP (`10.0.0.5`, `fd00::1`) hoặc một dải CIDR (`10.1.2.0/24`). Một dấu chấm cuối được bỏ đi, nên `wiki.` là `wiki`. Được đọc bởi các bước quy trình `http.request`, `http.download` và `http.upload`, các connector `git`, `web` và `s3`, client A2A và các kết nối MCP. Một chuỗi request chỉ nhận danh sách này khi URL đầu tiên của nó, URL do một người gõ hoặc gắn, cần đến nó: chuỗi bắt đầu từ host công khai thì không bao giờ, nên chuyển hướng, metadata OAuth, thẻ A2A hay việc thu thập của một trang công khai không thể chạm tới host trong danh sách. Mọi tài khoản của mọi tổ chức đều tới được mọi cổng trên một host được chấp nhận, nên chỉ liệt kê những dịch vụ tự kiểm tra thông tin xác thực của mình: một URL được gắn từ trình kích hoạt công khai (webhook, biểu mẫu, email) hoặc từ tham số công cụ của agent có thể chỉ định bất kỳ host nào trong danh sách. Địa chỉ loopback, link-local, multicast và metadata của đám mây luôn bị từ chối dù có liệt kê gì: một tên trong danh sách trả về một địa chỉ như vậy sẽ bị từ chối ở mọi nơi tên đó được phân giải (bước HTTP của quy trình, git, web, S3, A2A, luồng OAuth của MCP và chính URL của kết nối MCP; một tên trong danh sách chưa phân giải được vẫn có thể lưu), và một tên có một kết quả địa chỉ riêng không nằm trong danh sách cũng vậy, kèm tên địa chỉ đó. Khi khởi động sẽ từ chối mục sai định dạng, mục chạm tới các địa chỉ đó (`localhost`, `.internal`, `169.254.169.254`, `127.0.0.0/8`, hoặc cùng các địa chỉ đó viết qua tiền tố NAT64 phổ biến hay 6to4 như `64:ff9b::/96` và `2002::/16`; tiền tố NAT64 riêng của mạng khác thì không nhận ra được, nên đừng liệt kê nó nếu nó dịch sang các địa chỉ đó), hoặc mục nêu host cơ sở dữ liệu, host Redis hoặc host của chính API, theo tên hay địa chỉ (hậu tố bao trùm tên của API thì được phép; `doctor` phát hiện dải bao trùm địa chỉ đã phân giải của một kho dữ liệu). `agenticos cmd doctor` báo nó là `private network`: cảnh báo cho dải rộng hơn /16 (IPv4) hoặc /48 (IPv6), thất bại khi một dải bao trùm cơ sở dữ liệu hoặc Redis. [Bảng HIPAA](security.md#the-sheet) liệt kê nó là `private-network`. Để trống thì từ chối mọi địa chỉ riêng. Xem [Dịch vụ trên mạng riêng của bạn](deploy.md#services-on-your-own-network) và [một kết nối](mcp.md#a-connection) |
| `MCP_ALLOWED_HOSTS` | `[]` (trống) | Các host mà chỉ riêng URL của kết nối MCP được phép nêu dù chúng phân giải ra địa chỉ riêng, ví dụ một dịch vụ compose: `["postgres-mcp"]`. Nó được giữ lại từ trước khi có `OUTBOUND_PRIVATE_ALLOWLIST`, vốn cũng áp dụng cho MCP, và nó không phải bí danh: một host chỉ được liệt kê ở đây thì bước HTTP của quy trình, connector hay A2A không tới được. Dùng nó khi chỉ MCP được phép tới host đó. Nó được đọc bằng cùng một bộ phân tích, nên nhận cùng các dạng (hậu tố như `.corp.example`, địa chỉ IP, dải CIDR), một dấu chấm cuối được bỏ đi (`name.` là `name`), và một tên trong danh sách trả về địa chỉ loopback, link-local hoặc metadata của đám mây sẽ bị từ chối ở mọi nơi nó được phân giải, kể cả chính URL của kết nối MCP; một tên trong danh sách chưa phân giải được vẫn có thể lưu. Một host trong danh sách được phép phân giải ra địa chỉ riêng, nhưng kết quả loopback, link-local hoặc metadata vẫn bị từ chối: URL vẫn phải là `http` hoặc `https`. Mọi người có thể đăng nhập vào máy chủ trong danh sách bằng OAuth: các request khám phá, đăng ký và lấy token của nó được phép tới các host trong danh sách, có ghim địa chỉ, còn việc đăng nhập vào máy chủ công khai thì không tới host nào trong số đó. Mọi tài khoản trên bản triển khai đều tới được mọi cổng trên host trong danh sách, nên chỉ liệt kê máy chủ có kiểm tra token. Một mục chạm tới metadata đám mây, link-local hoặc loopback, như `169.254.169.254` hay `localhost`, hoặc nêu cơ sở dữ liệu, Redis hay chính API, theo tên hay địa chỉ, sẽ bị từ chối khi khởi động. Để trống thì từ chối mọi địa chỉ nội bộ. Xem [một kết nối](mcp.md#a-connection) |
| `FILE_IO_MAX_WORKERS` | `8` | Kích thước nhóm luồng riêng chạy các tác vụ tệp có chặn — phân tích một tệp tải lên và đọc hay ghi dữ liệu của nó. Được tách khỏi executor mặc định dùng chung của `asyncio`, vốn còn chạy `bcrypt` và DNS cho host được ghim, để một đợt tải lên dồn dập không khiến việc đăng nhập và các request đi ra phải xếp hàng sau chúng ([#1108](https://github.com/vstorm-co/agenticos/issues/1108)). Tăng giá trị này trên máy chủ phân tích nhiều tệp tải lên cùng lúc. Phải là số nguyên dương — giá trị `0` hoặc âm bị từ chối khi khởi động |
| `CHAT_CONVERT_TIMEOUT_SECONDS` | `60` | Thời gian tối đa một lần chuyển đổi DOC → văn bản bằng LibreOffice được chạy trước khi bị dừng. Thấp hơn nhiều so với 600 giây của kho tri thức vì đây là lần tải lên tương tác |
| `CHAT_CONVERT_MAX_CONCURRENCY` | `2` | Số lần chuyển đổi LibreOffice được chạy cùng lúc. Tiến trình con không đi qua `FILE_IO_MAX_WORKERS`, nên cài đặt này giới hạn nó riêng |
| `CHAT_CONVERT_KILL_GRACE_SECONDS` | `5` | Thời gian chờ giữa `TERM` và `KILL` khi một lần chuyển đổi bị buộc dừng |
| `CHAT_CONVERT_OUTPUT_MAX_BYTES` | `20971520` (20 MiB) | Giới hạn cho tệp đầu ra của một lần chuyển đổi, được kiểm tra trước khi đọc lại |
| `CHAT_TIFF_MAX_INLINE_PAGES` | `10` | Số trang của một tệp TIFF nhiều trang được chuyển sang PNG và đưa cho model xem |
| `CHAT_IMAGE_MAX_PIXELS` | `40000000` (~40 MP) | Giới hạn điểm ảnh mỗi ảnh, kiểm tra trước khi giải mã một trang TIFF — bảo vệ chống bom giải nén |
| `CHAT_ARCHIVE_MEMBER_MAX_BYTES` | `52428800` (50 MiB) | Giới hạn kích thước sau giải nén cho mỗi thành phần của một tệp văn phòng dựa trên ZIP (ODF, PPTX) |
| `CHAT_ARCHIVE_TOTAL_MAX_BYTES` | `104857600` (100 MiB) | Giới hạn tổng kích thước sau giải nén của một tệp văn phòng dựa trên ZIP |
| `CHAT_ARCHIVE_MAX_MEMBERS` | `2000` | Giới hạn số thành phần của một tệp văn phòng dựa trên ZIP |
| `WORKSPACE_ARCHIVE_MAX_ENTRIES` | `5000` | Số tệp và thư mục tối đa một tệp `.zip`/`.tar.gz` đính kèm được chứa, và số tệp tối đa tệp zip của một thư mục workspace được chứa |
| `WORKSPACE_ARCHIVE_MAX_BYTES` | `209715200` (200 MiB) | Dung lượng tối đa một tệp nén đính kèm được giải nén ra, và dung lượng tối đa tệp zip của một thư mục workspace được mang |
| `WORKSPACE_ARCHIVE_MAX_RATIO` | `100` | Dung lượng tối đa một tệp nén đính kèm được giải nén ra, tính theo bội số kích thước nén của nó — vượt quá thì bị từ chối như một bom giải nén |
| `WORKSPACE_ARCHIVE_MAX_MEMBER_BYTES` | `52428800` (50 MiB) | Dung lượng tối đa một tệp trong tệp nén đính kèm được giải nén ra — lượng dữ liệu một lần giải nén giữ trong bộ nhớ cùng lúc |
| `CHAT_PARSED_TEXT_MAX_CHARS` | `1000000` | Giới hạn văn bản trích xuất được lưu, để một tệp ZIP/OLE nhỏ không làm phình hàng dữ liệu |
| `CHAT_PROMPT_TEXT_MAX_CHARS` | `200000` | Giới hạn mỗi tệp cho văn bản đã phân tích được dán vào prompt không có workspace |
| `CHAT_TURN_TEXT_MAX_CHARS` | `500000` | Giới hạn tổng văn bản đính kèm trong một lượt |
| `DEFAULT_ORG_MONTHLY_BUDGET_USD` | `100` | Mức trần chi tiêu hằng tháng mà một tổ chức **mới** bắt đầu, tính bằng USD, để nó không chỉ cách một hóa đơn bất ngờ đúng một agent mất kiểm soát. Chỉ áp dụng khi tạo; các tổ chức hiện có không bị ảnh hưởng và tổ chức nào cũng có thể được gỡ trần về không giới hạn sau đó. Phải là số dương; để **trống** để tổ chức bắt đầu không giới hạn (cách cũ, phải chủ động chọn) |
| `STAV_NOK_PER_USD` | trống | Tỷ giá NOK trên USD do quản trị viên duy trì cho chi phí tính phí của Stav. Hữu hạn và dương; ví dụ, `10` chia NOK cho 10 (chỉ để minh họa, không phải tỷ giá hiện tại). USD không cần cài đặt. Không có tỷ giá nào được tự lấy về; nếu không quy đổi, bảng giá sẽ được dùng và các model chưa biết vẫn chỉ có số liệu một phần |

Để có ảnh cho kênh trong môi trường production, đặt `VISUAL_RENDER_CDP_URL=http://visual-render:9222` và `BROWSER_CDP_ALLOWED_HOSTS=["visual-render"]` trong `backend/.env`. Khi đó `scripts/deploy.sh` bật profile `visuals` trong `docker-compose-prod.yml`; nếu khởi động thủ công, thêm `--profile visuals`.

Duyệt web công khai có tương tác cần một trình duyệt riêng: đặt `BROWSER_SIGN_IN_CDP_URL=http://browser:9222`, `BROWSER_EGRESS_PROXY=http://browser-egress:3128` và `BROWSER_CDP_ALLOWED_HOSTS=["browser","visual-render"]`. Quá trình triển khai bật profile `browser`. Các agent dùng **Built in** kế thừa `BROWSER_SIGN_IN_CDP_URL` khi `cdp_url` của chúng để trống. Trình duyệt tương tác chỉ có đường ra qua proxy; Squid từ chối các đích riêng và metadata. Giữ `VISUAL_RENDER_CDP_URL=http://visual-render:9222` để vẽ trong môi trường cô lập. Agent không có giới hạn tên miền thì được truy cập các trang công khai; danh sách tên miền được nêu rõ vẫn được áp dụng.

AgenticOS mặc định dùng duyệt web **Built in** với tối đa 100 bước mỗi lần gọi và **Computer use → Docker / Sandbox** trên runtime `desktop`. Runtime đó có sẵn các công cụ lập trình và tài liệu của workbench. Không có kết nối container thì desktop và lập trình trên đám mây cá nhân vẫn bị tắt. Thiếu endpoint trình duyệt hoặc container trình duyệt không khả dụng chỉ ảnh hưởng đến các lần gọi trình duyệt; nó không ngăn agent được xuất bản hay trả lời bằng các công cụ khác. Các endpoint đã cấu hình vẫn phải nằm trong danh sách cho phép của quản trị viên.

AgenticOS tự làm việc trực tiếp trừ khi người dùng yêu cầu rõ ràng dùng agent phụ hoặc cho nhiều agent làm song song. Cài đặt Delegates của nó bật mọi agent đã xuất bản mà nó truy cập được trong tổ chức hiện tại; quyền vẫn được áp dụng, các ghim tường minh giữ nguyên phiên bản của chúng, và các tác vụ định kỳ chạy không người giám sát không có danh mục này. Việc tạo agent chuyên trách động bị tắt.

Bộ vẽ không có cổng công khai hay đường ra internet, được API và worker dùng chung, và bị giới hạn ở 1 CPU và 1 GiB RAM. Các image backend đã phát hành có extra `browser`; image tự dựng cần `EXTRAS="--extra browser"`. Nếu vẽ thất bại, câu trả lời trên kênh nói rõ là không đính kèm được ảnh. Mỗi lần vẽ cho phép tối đa 256 request và 32 phản hồi đang chờ; các ô bản đồ cũng dùng chung `RATE_LIMIT_MAP_TILES_PER_MINUTE` giữa các bộ vẽ.

### Kích thước của một request, khác với kích thước của một tệp { #the-size-of-a-request-as-opposed-to-the-size-of-a-file }

Mọi giới hạn ở trên được đo trên các byte đã đến nơi. FastAPI phân tích phần thân
multipart để xác định tham số `UploadFile` _trước khi_ handler chạy, nên khi một
trong các giới hạn đó được so với `len(data)` thì phần thân đã được ghi tạm ra tệp
và đọc vào bộ nhớ. Sau một phiên đăng nhập thì điều đó không mấy rủi ro; nhưng với
`POST /api/v1/embed/{key}/files`, nơi một người lạ có đường dẫn có thể tới được, thì
có.

Một request khai báo `Content-Length` lớn hơn giá trị lớn nhất trong
`MAX_UPLOAD_SIZE_MB`, `CHAT_MAX_UPLOAD_SIZE_MB`, `EMBED_MAX_UPLOAD_SIZE_MB` và
`ML_MAX_UPLOAD_SIZE_MB`, cộng 5 MiB cho phần khung multipart, sẽ nhận **413** trước
khi phần thân được đọc. Mức trần này tự động theo các cài đặt tải lên.

Bên gọi tự cung cấp `Content-Length`; request dạng chunked không khai báo giá trị này
và vẫn chịu các giới hạn theo từng route, vốn đo số byte thực tế. Hãy đặt giới hạn
phần thân trên reverse proxy để chặn cả những request đó. Với Nginx, việc này cũng
cần thiết để cho phép tải lên lớn hơn mức mặc định 1 MiB của nó: mẫu cấu hình đi kèm
đặt `client_max_body_size 55m;` trên host API và các location tải lên multipart của
console. Các trang console, xác thực và JSON thông thường giữ giới hạn 1 MiB. Hãy
nâng cả hai mức cho phép tải lên khi nâng cài đặt tải lên lớn nhất. Xem
[Triển khai với Nginx](deploy.md#option-b-nginx). Các tệp Compose chạy uvicorn mà
không có giới hạn phần thân riêng.

Tải lên tệp ZIP di chuyển dữ liệu có mức cho phép riêng 512 MiB trên cả hai host. Console truyền luồng `/api/portability/{id}/upload` tới API mà không đệm tệp nén trong Next.js. Request điều khiển truyền tải cho phép 4 MiB, và request nhập văn bản cho phép 25 MiB cho phần khung chuỗi JSON, trong khi tài liệu sau giải mã vẫn bị giới hạn 4 MiB. Hãy giữ các location có phạm vi riêng này khi thay cấu hình proxy.

## Xác thực { #authentication }

### JWT { #jwt }

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `SECRET_KEY` | (mặc định không an toàn) | Khóa ký JWT. **Bắt buộc** phải đổi trong production. Tạo bằng: `openssl rand -hex 32` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` | Thời hạn của access token |
| `REFRESH_TOKEN_EXPIRE_MINUTES` | `10080` | Thời hạn của refresh token (7 ngày) |
| `REFRESH_REUSE_GRACE_SECONDS` | `60` | Khoảng thời gian sau một lần xoay vòng mà refresh token đã dùng vẫn được trả lời, mỗi lần với cùng một token kế tiếp, để một phản hồi bị mất hoặc một loạt lần làm mới không kết thúc phiên; `0` tắt tính năng này |
| `ALGORITHM` | `HS256` | Thuật toán ký JWT |

Kiểm tra trong production: `SECRET_KEY` phải dài ít nhất 32 ký tự và không được dùng
giá trị mặc định khi `ENVIRONMENT=production`.

### Vault bí mật { #secret-vault }

Mọi thông tin xác thực mà nền tảng lưu trữ — khóa của provider, token bot của kênh,
thông tin xác thực MCP và bí mật của tổ chức — đều được niêm phong bởi
`app/core/vault.py`, với lớp bọc được suy ra từ khóa chủ **và chủ sở hữu** (một tổ
chức, hoặc thành viên sở hữu một kết nối cá nhân). Vì vậy một bản mã hóa vô dụng bên
ngoài tenant mà nó được niêm phong cho.

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `VAULT_MASTER_KEY` | (trống, dùng `SECRET_KEY` thay thế) | Khóa chủ của vault bí mật — cách viết tắt cho phiên bản 1 của `VAULT_MASTER_KEYS`. Bắt buộc khi ngoài `local`/`development` (trừ khi đặt bảng khóa bên dưới), để một vault staging không thể khởi động khi được niêm phong bằng giá trị mặc định đã công khai của `SECRET_KEY`. Tạo bằng: `openssl rand -hex 32` |
| `VAULT_MASTER_KEYS` | `{}` | Mọi khóa chủ còn được dùng, theo phiên bản, dưới dạng JSON — `{"1": "<old>", "2": "<new>"}`. Phiên bản cao nhất niêm phong bí mật mới; các phiên bản cũ hơn giữ cho các hàng hiện có đọc được cho đến khi `agenticos cmd vault-rotate` bọc lại chúng. Khi được đặt, đây là nguồn duy nhất: `VAULT_MASTER_KEY` khi đó phải để trống. Xem [Bí mật](secrets.md#operations) |

### Khóa API { #api-key }

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `API_KEY` | `change-me-in-production` | Khóa API dùng chung để truy cập bằng chương trình |
| `API_KEY_HEADER` | `X-API-Key` | Tên header HTTP chứa khóa API |

Kiểm tra trong production: `API_KEY` không được dùng giá trị mặc định khi
`ENVIRONMENT=production`.

Việc cho phép tài khoản cục bộ được kiểm soát trong **Admin → Deployment → Access &
accounts**, độc lập với bộ lọc nút nhà cung cấp. Xem
[Chỉ đăng nhập qua nhà cung cấp](deployment.md#provider-only-sign-in) để biết chính
sách, cách API áp dụng nó và cơ chế ghi đè khôi phục dành cho quản trị viên
`AUTH_PASSWORD_SIGN_IN_FORCE_ENABLED`.

### OAuth2 (Google) { #oauth2-google }

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `GOOGLE_CLIENT_ID` | (trống) | Client ID OAuth2 của Google — dùng để đăng nhập, **và** để xin đồng ý cho trình kích hoạt Gmail |
| `GOOGLE_CLIENT_SECRET` | (trống) | Client secret OAuth2 của Google |
| `GOOGLE_REDIRECT_URI` | `http://localhost:8000/api/v1/oauth/google/callback` | URL callback OAuth2 |
| `FRONTEND_URL` | `http://localhost:3000` | URL frontend cho chuyển hướng OAuth2 |
| `DESKTOP_DEEP_LINK_SCHEME` | `agenticos` | Scheme mà ứng dụng desktop đăng ký cho một lần đăng nhập được chuyển sang trình duyệt hệ thống ([Desktop](desktop.md#signing-in)). Callback dựng một chuyển hướng từ scheme này, nên nó là cài đặt chứ không phải thứ bên gọi được tự chọn |

Cách lấy cặp giá trị: [Google Cloud console](https://console.cloud.google.com/) →
APIs & Services → Credentials → Create OAuth client ID → **Web application**.

URI chuyển hướng được ủy quyền là callback của **backend**, không phải của frontend -
mặc định là `http://localhost:8000/api/v1/oauth/google/callback`, và trong một bản
triển khai là giá trị của `GOOGLE_REDIRECT_URI`. Google trao đổi mã với API, rồi API
chuyển trình duyệt tiếp đến `FRONTEND_URL`. Đăng ký URL frontend thay vào là lỗi đáng
nêu tên: màn hình đồng ý vẫn chạy, nhưng callback trả về 404.

Trình duyệt được chuyển tiếp kèm một mã dùng một lần, hiệu lực một phút, không bao giờ
kèm chính token của phiên: token trong URL chuyển hướng sẽ lọt vào thanh địa chỉ, nhật
ký truy cập của máy chủ frontend và `Referer` của request cùng nguồn tiếp theo, mà
refresh token thì có hiệu lực một tuần. Frontend đổi mã lấy cặp token giữa máy chủ với
máy chủ tại `POST /api/v1/oauth/exchange`, nơi mã chỉ được đổi đúng một lần.

### Đăng nhập một lần (OIDC chung) { #single-sign-on-generic-oidc }

Bất kỳ nhà cung cấp danh tính nào công bố tài liệu khám phá: Microsoft Entra ID,
Okta, Keycloak, Auth0, Authentik, Google Workspace qua endpoint OIDC của nó. Một công
ty tự lưu trữ nền tảng này thường đã chạy sẵn một nhà cung cấp như vậy, và sẽ không
tạo mật khẩu cục bộ cho nhân viên - nếu không có tính năng này, MFA và quy trình nghỉ
việc của họ phải giải quyết hai lần.

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `OIDC_ISSUER` | (trống) | URL issuer. Để trống nghĩa là không có SSO, và callback trả về 404 |
| `OIDC_CLIENT_ID` | (trống) | Client mà nhà cung cấp cấp cho bản triển khai này |
| `OIDC_CLIENT_SECRET` | (trống) | Secret của client đó |
| `OIDC_REDIRECT_URI` | `http://localhost:8000/api/v1/oauth/oidc/callback` | Callback, được đăng ký tại nhà cung cấp |
| `OIDC_SCOPES` | `openid email profile` | Phân tách bằng khoảng trắng. Thêm scope riêng của nhà cung cấp nếu nó cần để trả các claim |
| `OIDC_VERIFIED_CLAIM` | (trống) | Một claim thứ ba được chấp nhận là "địa chỉ này đã được xác nhận", cho nhà cung cấp đặt tên claim đó theo cách riêng |
| `OIDC_GROUPS_CLAIM` | (trống) | Claim liệt kê các nhóm của một người, thường là `groups`. Khi được đặt, mỗi lần đăng nhập áp dụng [ánh xạ nhóm thư mục](directory.md#directory-group-mappings); để trống thì không đụng đến tư cách thành viên. Bị từ chối nếu đặt cùng `LDAP_URL` |

Issuer là URL duy nhất. Authorization, token, userinfo và JWKS lấy từ
`<issuer>/.well-known/openid-configuration`, tài liệu mà nhà cung cấp giữ đúng qua
các lần xoay vòng khóa hay đổi endpoint - nên không còn endpoint nào khác để cấu hình
sai một cách khó thấy. Luồng là authorization-code với PKCE.

Các claim được đọc từ ID token, và từ **endpoint UserInfo** khi ID token không mang
chúng. Nhà cung cấp hoàn toàn có quyền giữ `email` và claim xác nhận của nó ở
UserInfo mà không đặt cái nào vào token, nên nếu chỉ đọc token thì sẽ từ chối một nhà
cung cấp hoàn toàn tuân thủ, chỉ thiếu một request là có được danh tính hợp lệ.

Hai nút trên frontend, cấu hình tại đó:

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `OAUTH_PROVIDERS` | `google,oidc,ldap,kerberos` | Thứ tự hiển thị/bộ lọc cho các nhà cung cấp đã cấu hình ở backend. Để trống thì ẩn các nút nhà cung cấp. Mật khẩu cục bộ được kiểm soát riêng trong Admin → Deployment → Access & accounts. |
| `OIDC_DISPLAY_NAME` | `SSO` | Tên nút gọi nhà cung cấp: `Acme SSO`, `Okta` |
| `OIDC_ICON` | (trống) | `google`, `github` hoặc `microsoft` - các biểu tượng trang đăng nhập đã có sẵn. Giá trị khác sẽ vẽ một chiếc chìa khóa đơn giản |

Issuer của từng nhà cung cấp nằm ở đâu, và cần đăng ký gì:

| Nhà cung cấp | Issuer | Đăng ký URI chuyển hướng dưới dạng |
| --- | --- | --- |
| **Entra ID** | `https://login.microsoftonline.com/<tenant-id>/v2.0` | Một URI chuyển hướng nền tảng **Web** trên app registration. Cấp `openid`, `email`, `profile` trong API permissions. Trong **Token configuration**, thêm các optional claim `email` và `xms_edov` vào token **ID** |
| **Okta** | `https://<org>.okta.com` (hoặc `/oauth2/<id>` của một custom authorization server) | Một sign-in redirect URI trên ứng dụng **Web** |
| **Keycloak** | `https://<host>/realms/<realm>` | Một valid redirect URI trên client confidential có bật standard flow |

Hai điều nền tảng đòi hỏi ở bất kỳ nhà cung cấp nào nó được trỏ tới:

- **Địa chỉ phải được xác nhận.** Hai claim được chấp nhận: `email_verified` tiêu
  chuẩn, và `xms_edov` của Entra ID, thứ Entra gửi thay vào
  - nó hoàn toàn không phát ra `email_verified`, và đó là một **optional claim** bạn
    phải bật trên app registration, nên một tenant Entra chưa bật nó sẽ không gửi
    claim nào và mọi lần đăng nhập đều bị từ chối. `OIDC_VERIFIED_CLAIM` nêu một claim
    thứ ba cho nhà cung cấp gọi nó bằng tên khác. Vắng mặt được tính là chưa xác nhận:
    một địa chỉ chưa xác nhận nghĩa là bất kỳ ai ở nhà cung cấp đó cũng có thể nhận
    địa chỉ công việc của bất kỳ ai, và danh sách tên miền được phép bên dưới được xây
    trên việc một địa chỉ có ý nghĩa.
  Trên Entra, claim phải nằm trên **ID token**: endpoint UserInfo của nó chỉ trả về
  `sub`, `name`, `family_name`, `given_name`, `picture` và `email`.
  `OIDC_VERIFIED_CLAIM` phải nêu một claim có *giá trị* là true với địa chỉ đã xác
  nhận; nêu một claim mà token nào cũng có, như `sub`, không xác nhận được gì và không
  được chấp nhận. Một lần đăng nhập bị từ chối ghi nhật ký
  `oauth_callback_claims_rejected` kèm điều kiện thất bại (`reason`) và tên, không bao
  giờ là giá trị, của các claim đã nhận.
- **Một `sub` ổn định.** Tài khoản được định danh theo nó, không theo địa chỉ, nên một
  người đổi tên hoặc có tên miền bị mua lại vẫn giữ lịch sử của mình - và người tiếp
  theo nhận lại một địa chỉ đã được giải phóng sẽ không thừa hưởng lịch sử đó. Nó được
  lưu **kèm không gian tên theo issuer**, vì một `sub` chỉ duy nhất trong issuer của nó
  và không ở đâu khác: trỏ bản triển khai sang một tenant hay realm khác khi đó không
  thể đăng nhập một chủ thể mới vào tài khoản của chủ thể cũ.

Chính sách đăng ký áp dụng ở đây đúng như với biểu mẫu đăng ký: một bản triển khai
`invite_only` từ chối lần đăng nhập SSO của người chưa được ai mời, và danh sách tên
miền được phép từ chối địa chỉ nằm ngoài nó, với cùng một câu thông báo trên trang
đăng nhập. Xem [Ai được đăng ký](deployment.md#who-may-register).

Khi đặt `OIDC_GROUPS_CLAIM`, các nhóm của nhà cung cấp quyết định tư cách thành viên:
[ánh xạ nhóm thư mục](directory.md#directory-group-mappings) của từng tổ chức đưa
người dùng vào với một vai trò và xếp họ vào các phòng ban, và một nhóm đã ánh xạ cho
phép lần đăng nhập đầu tiên trên bản triển khai `invite_only` giống như một lời mời.
Tình trạng vượt quá số nhóm (group overage) của Entra ID bị từ chối chứ không được
hiểu là "không có nhóm" - xem
[Claim nhóm qua OIDC](directory.md#the-groups-claim-over-oidc).

SAML và SCIM chưa được triển khai. Hầu hết nhà cung cấp danh tính mà một công ty quy mô
vừa vận hành đều dùng OIDC, và các cài đặt này là tất cả những gì chúng cần. Một thư
mục không có nhà cung cấp danh tính đứng trước có thể được dùng trực tiếp - xem bên
dưới.

### Đăng nhập bằng thư mục (LDAP) { #directory-sign-in-ldap }

Đăng nhập bằng tài khoản Active Directory, OpenLDAP hoặc FreeIPA, bằng cách bind với
chính tài khoản đó. [Đăng nhập bằng thư mục và nhóm](directory.md) giải thích việc
đăng nhập, những gì nó từ chối và cách đọc nhóm. `LDAP_URL` để trống sẽ tắt tính năng
này, và route trả về 404.

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `LDAP_URL` | (trống) | `ldaps://host[:port]`, hoặc `ldap://` với StartTLS |
| `LDAP_START_TLS` | `false` | Nâng cấp kết nối `ldap://` trước khi bind |
| `LDAP_ALLOW_PLAINTEXT` | `false` | Chấp nhận `ldap://` không có StartTLS, tức là gửi mật khẩu dạng văn bản thuần. Nếu không đặt thì bị từ chối khi khởi động |
| `LDAP_CA_CERT_FILE` | (trống) | Một gói PEM để xác minh chứng chỉ của thư mục, dùng cho CA của công ty |
| `LDAP_BIND_DN` / `LDAP_BIND_PASSWORD` | (trống) | Tài khoản dịch vụ mà lần đăng nhập dùng để tìm kiếm. Đặt cả hai hoặc không đặt cái nào; không đặt thì tìm kiếm ẩn danh |
| `LDAP_USER_BASE_DN` | (trống) | Nơi tìm kiếm tài khoản. Bắt buộc khi có `LDAP_URL` |
| `LDAP_USER_FILTER` | khớp `uid`, `sAMAccountName`, `userPrincipalName` hoặc `mail` | Phải chứa `{username}`, giá trị này được thoát ký tự trước khi chèn vào |
| `LDAP_EMAIL_ATTRIBUTE` | `mail` | Địa chỉ email của tài khoản |
| `LDAP_NAME_ATTRIBUTE` | `displayName` | Tên hiển thị của tài khoản |
| `LDAP_ID_ATTRIBUTE` | `entryUUID` | Định danh ổn định dùng làm khóa cho tài khoản - `objectGUID` trên Active Directory |
| `LDAP_GROUP_ATTRIBUTE` | `memberOf` | Nơi đọc các nhóm của tài khoản |
| `LDAP_GROUP_BASE_DN` | (trống) | Tìm nhóm tại đây thay vào đó, cho thư mục không có `memberOf` |
| `LDAP_GROUP_FILTER` | `(member={dn})` | Truy vấn tìm nhóm, với `{dn}` hoặc `{username}` |
| `LDAP_TIMEOUT_SECONDS` | `10` | Thời gian chờ kết nối và đọc cho mỗi request tới thư mục |

Frontend hiển thị biểu mẫu khi có `ldap` trong `OAUTH_PROVIDERS`, và đặt tên cho nó
bằng `LDAP_DISPLAY_NAME` (mặc định `LDAP`).

### Đăng nhập Kerberos { #kerberos-sign-in }

Đăng nhập Windows tích hợp qua SPNEGO, phân giải principal của ticket qua thư mục ở
trên - nên cần `LDAP_URL`, và một image được dựng với extra `kerberos`. Xem
[Đăng nhập Windows tích hợp](directory.md#integrated-windows-sign-in-kerberos).

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `KERBEROS_ENABLED` | `false` | Cung cấp đăng nhập Kerberos. Bị từ chối khi khởi động nếu không có `LDAP_URL` |
| `KERBEROS_KEYTAB` | (trống) | Keytab chứa khóa của dịch vụ. Để trống thì dùng keytab mặc định (`KRB5_KTNAME`, nếu không có thì `/etc/krb5.keytab`) |
| `KERBEROS_SERVICE_PRINCIPAL` | (trống) | `HTTP/<api host>@<REALM>`. Để trống thì chấp nhận ticket cho bất kỳ principal nào trong keytab |
| `LDAP_KERBEROS_FILTER` | `(userPrincipalName={principal})` | Cách tìm principal trong thư mục: `{principal}` là `user@REALM`, `{username}` là phần trước `@` |

Frontend hiển thị nút khi có `kerberos` trong `OAUTH_PROVIDERS`, và đặt tên cho nó
bằng `KERBEROS_DISPLAY_NAME` (mặc định `Kerberos`).

## Cơ sở dữ liệu (PostgreSQL) { #database-postgresql }

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `POSTGRES_HOST` | `localhost` | Host PostgreSQL |
| `POSTGRES_PORT` | `5432` | Cổng PostgreSQL |
| `POSTGRES_USER` | `postgres` | Người dùng PostgreSQL |
| `POSTGRES_PASSWORD` | (trống) | Mật khẩu PostgreSQL |
| `POSTGRES_DB` | `agenticos` | Tên cơ sở dữ liệu |
| `POSTGRES_SSLMODE` | (trống) | Mã hóa kết nối: `require`, `verify-ca` hoặc `verify-full`. Để trống là văn bản thuần. Xem [Kết nối mã hóa](#encrypted-connections-tls) |
| `DB_POOL_SIZE` | `5` | Kích thước pool kết nối |
| `DB_MAX_OVERFLOW` | `10` | Số kết nối vượt mức tối đa |
| `DB_POOL_TIMEOUT` | `5` | Số giây một request chờ kết nối rảnh trước khi được trả lời `503` kèm `Retry-After`. Cố ý để ngắn: một request đã chờ 30 giây thì dù sao cũng đã hỏng, và hàng chờ đó giữ pool đầy cả sau khi đợt tải dồn dập đã qua |

Thuộc tính được tính toán:

- `DATABASE_URL` -- chuỗi kết nối bất đồng bộ (`postgresql+asyncpg://...`)
- `DATABASE_URL_SYNC` -- chuỗi kết nối đồng bộ cho Alembic

## Redis { #redis }

Các tệp compose chạy **Valkey** (`valkey/valkey:8-alpine`), bản fork theo giấy phép
BSD-3-Clause của Redis 7.2, chứ không phải chính Redis, vốn dùng RSALv2 hoặc SSPL-1.0
từ bản 7.4.0 - cả hai đều không phải giấy phép mã nguồn mở ([giấy phép](licenses.md)).
Nó dùng cùng giao thức trên cùng cổng, nên các cài đặt bên dưới, scheme `redis://` và
tên dịch vụ `redis` không thay đổi, và một bản triển khai trỏ chúng đến Redis, Valkey
hay Elasticache được quản lý vẫn hoạt động y như trước.

Nó chỉ được chạy làm bộ đệm: `--save ''`, không có volume, nên nó khởi động trống sau
mỗi lần khởi động lại. Mọi thứ nền tảng giữ ở đây - bucket giới hạn tần suất, bản ghi
chống trùng của kênh, kết quả kiểm tra tư cách thành viên - đều có TTL và tự dựng lại.

Một snapshot chẳng mang lại gì mà đã gây một sự cố: Valkey 8 fork từ Redis 7.2 và từ
chối tệp RDB do Redis 7.4 ghi, nên lần triển khai đầu tiên lên một máy từng chạy
`redis:7-alpine` bị lặp lỗi khởi động và kéo theo mọi dịch vụ chờ bộ đệm. Một phiên
bản được quản lý có lưu dữ liệu thì không sao; dù thế nào nền tảng cũng không dựa vào
việc đó.

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `REDIS_HOST` | `localhost` | Host Redis |
| `REDIS_PORT` | `6379` | Cổng Redis |
| `REDIS_PASSWORD` | (không có) | Mật khẩu Redis (tùy chọn) |
| `REDIS_DB` | `0` | Số cơ sở dữ liệu Redis |
| `REDIS_SSL` | `false` | Mã hóa kết nối (`rediss://`). Xem [Kết nối mã hóa](#encrypted-connections-tls) |

## Kết nối mã hóa (TLS) { #encrypted-connections-tls }

Mặc định cả hai kho dữ liệu đều kết nối dạng văn bản thuần. Trên một máy duy nhất với
Postgres và Redis trong cùng mạng Docker thì điều đó ổn, và đó là cách các tệp
compose đi kèm chạy. Với Postgres được quản lý, hoặc Redis trên một node khác, mã hóa
kết nối là biện pháp bảo mật truyền tải mà người đánh giá hỏi đến đầu tiên (HIPAA
§164.312(e), SOC 2 CC6.7).

Đặt `POSTGRES_SSLMODE` sẽ dựng URL mà mỗi driver hiểu — `?ssl=<mode>` cho asyncpg
của ứng dụng, `?sslmode=<mode>` cho psycopg2 của Alembic — và `REDIS_SSL` chuyển
scheme Redis sang `rediss://`. `require` mã hóa kết nối; `verify-ca` và `verify-full`
còn kiểm tra chứng chỉ của máy chủ.

`REDIS_SSL` cũng yêu cầu chuỗi chứng chỉ hợp lệ và hostname khớp ngay trên URL, thay
vì để cả hai cho mặc định của redis-py.

!!! warning "CA riêng là một tệp mà driver đọc, không phải kho tin cậy của hệ điều hành"

    Không driver nào tra cứu kho tin cậy của container, và image chạy dưới người dùng
    không phải root, không có entrypoint nào có thể dựng lại kho đó. asyncpg và libpq
    đều đọc tệp CA do `PGSSLROOTCERT` chỉ định; redis-py tin bất kỳ gói nào OpenSSL
    trỏ tới, và `SSL_CERT_FILE` ghi đè giá trị đó. Hãy mount CA một lần và đặt cả hai
    biến trỏ tới nó - `verify-ca` và `verify-full` thất bại nếu thiếu biến thứ nhất, vì
    khi đó asyncpg tìm `~/.postgresql/root.crt` và không thấy gì.

!!! note "Mọi dịch vụ mở kết nối tới kho dữ liệu đều cần thay đổi này"

    `app`, `migrate` và `worker` đều kết nối tới Postgres và Redis, và các tệp
    compose đi kèm cố định `POSTGRES_HOST=db` và `REDIS_HOST=redis` trong
    `environment` của từng dịch vụ, vốn được ưu tiên hơn tệp env. Vì vậy dùng kho dữ
    liệu được quản lý là một tệp override áp dụng cho cả ba, chứ không phải một dòng
    trong `.env`.

```yaml
# docker-compose.managed.yml - a managed Postgres and Redis, verified against a
# private CA. Run with `docker compose -f docker-compose.yml -f docker-compose.managed.yml up -d`.
x-managed: &managed
  environment:
    POSTGRES_HOST: db.internal.example.com
    POSTGRES_SSLMODE: verify-full
    PGSSLROOTCERT: /run/tls/managed-ca.crt
    REDIS_HOST: redis.internal.example.com
    REDIS_SSL: "true"
    SSL_CERT_FILE: /run/tls/managed-ca.crt
  volumes:
    - ./ca/managed-ca.crt:/run/tls/managed-ca.crt:ro

services:
  app: *managed
  migrate: *managed
  worker: *managed
```

Các dịch vụ `db` và `redis` đi kèm vẫn khởi động, nhưng không được dùng; `agenticos cmd
doctor` cho biết mỗi kết nối thực sự tới kho dữ liệu nào và có được mã hóa hay không
(`postgres: tls=on/off`, `redis: tls=on/off`, lấy từ `pg_stat_ssl` và scheme của URL).

## Email (SMTP) { #email-smtp }

Bản triển khai gửi thư qua một máy chủ SMTP, và một bản triển khai không cấu hình máy
chủ nào thì không thất bại — nó vẫn chạy, nhưng mọi luồng cần thư đều lặng lẽ ngừng
hoạt động, không luồng nào tự báo:

- **đăng nhập không mật khẩu và đặt lại mật khẩu** — email chứa liên kết đăng nhập và
  email đặt lại là những cách tự phục vụ để vào tài khoản;
- **lời mời** — địa chỉ được mời không bao giờ nhận được thư (console giờ nói rõ điều
  đó thay vì báo đã gửi, #1484);
- **thông báo** — vượt budget, yêu cầu phê duyệt, báo cáo mức sử dụng, thông báo gửi
  khi một quản trị viên thao tác với tư cách tài khoản khác.

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `SMTP_HOST` | `localhost` | Host máy chủ SMTP |
| `SMTP_PORT` | `587` | Cổng máy chủ SMTP. `587` và `25` thương lượng STARTTLS; `465` mở TLS ngay từ đầu |
| `SMTP_USER` | (trống) | Tên người dùng mà relay dùng để xác thực, cùng với `SMTP_PASSWORD`. Để trống cho relay không xác thực |
| `SMTP_PASSWORD` | (trống) | Mật khẩu cho tên người dùng đó |
| `SMTP_TLS` | `true` | Có mã hóa kết nối hay không. Cổng quyết định scheme — STARTTLS trên `587`, TLS ngầm định trên `465` — trừ khi `SMTP_TLS_MODE` nói khác. Chỉ đặt `false` cho relay không mã hóa, như một máy chủ cục bộ trên `25` |
| `SMTP_TLS_MODE` | `auto` | Cách mở kết nối mã hóa. `auto` để cổng quyết định; `implicit` mở TLS từ byte đầu tiên và `starttls` thương lượng nâng cấp, bất kể cổng nào. Bị bỏ qua khi `SMTP_TLS=false` |
| `EMAIL_FROM` | `noreply@agenticos.com` | Địa chỉ `From` trên mọi thư |
| `EMAIL_FROM_NAME` | `agenticos` | Tên hiển thị bên cạnh địa chỉ đó |

!!! note "Kết nối được mã hóa như thế nào"

    `SMTP_TLS` là công tắc bật/tắt; cổng quyết định scheme. Mặc định đi kèm — `587`
    với `SMTP_TLS=true` — thương lượng STARTTLS, đúng như một máy chủ submission tuân
    thủ tiêu chuẩn mong đợi. Dùng `465` cho máy chủ muốn TLS ngầm định, và
    `SMTP_TLS=false` trên `25` cho relay văn bản thuần.

    Một máy chủ dùng TLS ngầm định trên cổng khác `465` — chẳng hạn `8465` — cần
    `SMTP_TLS_MODE=implicit`, vì `auto` sẽ mở bắt tay dạng văn bản thuần và mọi lần
    gửi đều thất bại. `starttls` là trường hợp ngược lại.

## Công việc nền { #background-work }

Các job được xếp hàng trong PostgreSQL và chạy trong một worker,
`python -m app.worker`, từ cùng image với API. Không có máy chủ nào để trỏ tới và không có khóa:
worker tới cơ sở dữ liệu giống như API. Mọi cài đặt bên dưới áp dụng cho từng tiến
trình worker.

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `WORKER_POOLS` | `agent,eval,ingest,system,workflow` | Các pool mà tiến trình này phục vụ. Chạy thêm một worker với `ingest` để đưa việc phân tích tài liệu sang một máy riêng. Phải có worker phục vụ `eval`, nếu không các lần chạy đánh giá sẽ nằm chờ cho đến khi bị đánh thất bại một ngày sau, và một danh sách được đặt trước khi có pool `workflow` cần thêm pool này, nếu không sẽ không worker nào chạy các nút quy trình; `agenticos cmd doctor` nêu tên pool mà không worker đang sống nào phục vụ |
| `WORKER_AGENT_CONCURRENCY` | `10` | Số lần run agent và kích hoạt trình kích hoạt cùng lúc |
| `WORKER_EVAL_CONCURRENCY` | `4` | Số lần chạy đánh giá cùng lúc. Mỗi lần giữ chỗ của nó suốt cả lần chạy, nên đánh giá có pool riêng và không bao giờ giữ chỗ mà một lần run agent cần |
| `WORKER_WORKFLOW_CONCURRENCY` | `5` | Số nút quy trình cùng lúc. Hãy tính bộ nhớ của worker cho chừng ấy nút, mỗi nút giữ tệp lớn nhất mà một nút được giữ |
| `WORKER_SYSTEM_CONCURRENCY` | `4` | Số tác vụ quét, dọn dẹp và báo cáo cùng lúc |
| `WORKER_INGEST_CHILDREN` | `2` (`1` trong các tệp compose đi kèm) | Số tiến trình con cho việc phân tích và embed, mỗi tiến trình chạy một job tại một thời điểm |
| `WORKER_INGEST_MEMORY_MB` | `1536` | Dung lượng một tiến trình con được giữ, cộng với những gì nó đã có lúc khởi động, trước khi watchdog dừng nó |
| `WORKER_INGEST_MAX_JOBS` | `100` | Số job một tiến trình con chạy trước khi bị thay thế |
| `WORKER_LEASE_SECONDS` | `60` | Thời gian một job đã nhận được giữ mà không cần heartbeat |
| `WORKER_BREAKER_DEATHS` | `5` | Số lần worker chết liên tiếp, trên các job cùng loại, khiến loại job đó bị tạm dừng |
| `WORKER_HEALTH_FILE` | `/tmp/agenticos-worker-alive` | Tệp mà probe của container đọc |
| `WORKER_MEMORY_LIMIT` | `4g`, `2560M` trong compose production | Giới hạn bộ nhớ của chính container - một biến compose, không phải cài đặt |
| `BACKGROUND_JOB_RETENTION_DAYS` | `14` | Số ngày giữ các job đã xong cho trang Background jobs |

**Tính bộ nhớ theo tiến trình con, không theo số job.** Một worker giữ khoảng 450 MB
cho ứng dụng đã import, và mỗi tiến trình con ingest cũng chừng ấy cộng với tài liệu
nó đang phân tích. `WORKER_INGEST_MEMORY_MB` được cố ý đặt thấp hơn giới hạn của
container: watchdog dừng tiến trình con vượt quá nó và ghi lý do vào job, trong khi
bộ diệt tiến trình hết bộ nhớ của kernel chỉ để lại một tiến trình đã chết. Tăng
`WORKER_INGEST_CHILDREN` trên máy dư bộ nhớ, và tăng giới hạn container theo.

**Một job làm chết tiến trình của nó không thể lặp vô hạn.** Lượt thử của nó được tính
khi job được nhận, nên một tiến trình con bị kernel giết giữa chừng đã dùng một lượt,
và sau `max_attempts` thì job đó chết hẳn. Một loại job có các job làm chết worker
`WORKER_BREAKER_DEATHS` lần liên tiếp sẽ bị tạm dừng, và mọi chủ sở hữu của bản triển
khai được thông báo; không gì nhận loại job đó cho đến khi một người trong số họ tiếp
tục nó trên trang Background jobs. Số đếm được giữ theo từng tổ chức: một tenant có
job liên tục làm chết worker chỉ tạm dừng loại job đó cho riêng mình, còn các job
không thuộc tổ chức nào dùng chung một số đếm cho toàn bản triển khai.

**Những gì một job để lại đều được đóng, kể cả khi lần đóng đầu thất bại.** Một job
kết thúc hẳn có thể để lại một tài liệu ở trạng thái `processing` hoặc một nhật ký
đồng bộ ở trạng thái `running`. Worker đóng chúng khi job kết thúc, và bộ cứu hộ thử
lại một lần đóng thất bại - do cơ sở dữ liệu ngừng hoạt động lúc đó - trong một ngày.

Một worker chết sẽ trả lại các job của nó trong vòng `WORKER_LEASE_SECONDS`: cơ chế
cứu hộ của worker khác nhận lease đã hết hạn và ghi job đó là một lần worker chết.
Một lần triển khai không làm job mất lượt thử nào - worker ngừng nhận job, để các job
đang chạy hoàn tất trong 30 giây, và trả lại phần còn lại. Các tệp compose cho 45
giây trước khi giết nó.

Health check của container đọc `WORKER_HEALTH_FILE`, tệp mà heartbeat chạm vào sau
mỗi nhịp tới được cơ sở dữ liệu, nên một worker còn sống nhưng mất kết nối tới
Postgres sẽ hiện `unhealthy`. Đó là một tệp chứ không phải endpoint HTTP vì worker
không phục vụ gì.

`backend/Dockerfile` không có `HEALTHCHECK`. Image được khởi động thành các tiến trình
khác nhau - API, worker và migration - và probe cho một tiến trình sẽ là báo động giả
thường trực cho tiến trình khác, nên mỗi định nghĩa dịch vụ mang probe riêng.

### Hết hạn phê duyệt { #approval-expiry }

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `APPROVAL_EXPIRY_HOURS` | `72` | Thời gian một lệnh gọi công cụ bị giữ lại chờ trước khi tác vụ quét hằng giờ từ chối nó do hết thời gian |
| `QUESTION_EXPIRY_HOURS` | `24` | Thời gian một lần run chờ câu hỏi chưa được trả lời của agent trước khi cùng tác vụ quét đó kết thúc nó |

Ba ngày vì nó phải trải qua một cuối tuần: yêu cầu phê duyệt đến vào chiều thứ Sáu là
yêu cầu không ai quyết định, và cho nó hết hạn vào thứ Bảy là cho nó hết hạn chỉ vì
được hỏi sai giờ. Rút ngắn ở nơi hàng chờ được theo dõi trong ngày làm việc và một yêu
cầu cũ còn tệ hơn một yêu cầu chậm; kéo dài ở nơi phê duyệt là việc làm hằng tuần.
Cho một lệnh gọi hết hạn cũng **kết thúc lần run của nó** — xem
[Quản trị](governance.md#a-decision-nobody-makes) để biết điều đó giải quyết những gì
và cố ý để nguyên những gì.

### Thu dọn lần run bị treo { #stale-run-reaping }

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `RUN_HEARTBEAT_SECONDS` | `15` | Tần suất tiến trình thực thi một lần run đánh dấu nó còn sống trong khi model đang làm việc |
| `STALE_RUN_REAPED_AFTER_SECONDS` | `120` | Thời gian một lần run `running` được phép không có dấu hiệu sống trước khi tác vụ quét mỗi phút kết luận tiến trình của nó đã chết và kết thúc nó là `failed`. Ít nhất ba lần `RUN_HEARTBEAT_SECONDS`, điều được kiểm tra khi khởi động; bằng không hoặc nhỏ hơn thì tắt tác vụ quét |

Hàng của một lần run được commit trước khi gọi model, nên một worker bị giết giữa
chừng để nó ở trạng thái `running` mà không còn gì hoàn tất nó. Mức trần không cần
chính xác — một lần run còn sống mà tác vụ quét vẫn chuyển trạng thái sẽ được chuyển
lại bởi lần ghi kết thúc của chính nó — nên hãy đặt nó vượt xa lần run hợp lệ dài nhất
của bạn và không sát hơn. Xem [Quản trị](governance.md#a-run-whose-process-died).

### Lần chạy quy trình { #workflow-runs }

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `WORKFLOW_RUN_MAX_INPUT_BYTES` | `262144` | Payload lớn nhất mà một lần chạy được khởi động cùng, dưới dạng JSON gọn. Nó được giữ trên lần chạy cho nút `core.input`, nên payload lớn hơn bị từ chối với `413` trước khi lần chạy được chấp nhận |
| `WORKFLOW_RUN_MAX_FILE_BYTES` | `1073741824` | Tổng số byte tệp tối đa một lần chạy được lưu, gộp tất cả các bước tệp. Một bước có tệp vượt quá sẽ thất bại với `FILE_QUOTA_EXCEEDED` và không lưu gì |
| `WORKFLOW_ORG_MAX_FILE_BYTES` | `21474836480` | Tương tự cho một tổ chức, trên mọi lần chạy còn giữ tệp |
| `WORKFLOW_WEBHOOK_RESPONSE_TIMEOUT_SECONDS` | `30` | Thời gian một lần gửi webhook có đồ thị chứa bước Respond to webhook chờ câu trả lời trước khi được trả lời `202` và lần chạy tiếp tục. Một proxy phía trước có thời gian chờ đọc ngắn hơn sẽ cắt việc chờ trước |
| `WORKFLOW_DISPATCH_LEASE_SECONDS` | `120` | Thời gian quyền nhận một nút quy trình của worker được giữ trước khi bị coi là bị bỏ. Worker gia hạn nó mỗi một phần ba lease khi nút đang chạy, nên giá trị này giới hạn thời gian một worker chết không bị phát hiện, không giới hạn thời gian một nút được chạy |
| `WORKFLOW_RETRY_CEILING` | `3` | Số lượt thử thất bại hoặc bị gián đoạn tối đa của một nút: lượt thất bại, và lượt bị cắt ngang do worker chết. Một lượt đang chờ - phê duyệt, hoặc khoảng lùi mà nút yêu cầu - không được tính, nên chỉ hạn chót của lần chạy, budget hoặc việc hủy mới giới hạn số lần một nút chờ |
| `WORKFLOW_RETRY_BACKOFF_BASE_SECONDS` | `5` | Thời gian chờ trước lần thử lại đầu tiên của một nút; thời gian chờ trước mỗi lần thử lại sau đó tăng gấp đôi |
| `WORKFLOW_RETRY_BACKOFF_MAX_SECONDS` | `300` | Thời gian chờ dài nhất của một lần chờ. Ba cài đặt này áp dụng cho nút mà `policy.retry` không đặt giá trị nào |
| `WORKFLOW_NODE_MAX_OUTPUT_BYTES` | `10485760` | Tổng JSON UTF-8 gọn của kết quả một lượt thử, đầu ra lần chạy và phản hồi webhook. Kết quả lớn hơn thất bại với `NODE_OUTPUT_TOO_LARGE` mà không tự thử lại; các khoản phí đã phát sinh vẫn được giữ. Split out cũng kiểm tra tối đa 10.000 mục đã mở rộng và số byte dự kiến ước tính thận trọng trước khi sao chép chúng |
| `WORKFLOW_RUN_MAX_INLINE_RESULT_BYTES` | `67108864` | Phần dự trữ cho đầu vào gọn, snapshot bản nháp, payload của Wait và kết quả được giữ lại trên mỗi lần chạy; các bản ghi điều khiển kết thúc nhỏ được miễn |
| `WORKFLOW_ORG_MAX_INLINE_RESULT_BYTES` | `1073741824` | Phần dự trữ payload nội tuyến trên các lần chạy được giữ lại của một tổ chức; việc lưu giữ giải phóng phần dự trữ qua bộ đếm |
| `WORKFLOW_FOREACH_MAX_ITEMS` | `1000` | Danh sách dài nhất mà `control.foreach` duyệt qua. Danh sách dài hơn làm vòng lặp thất bại với `FOREACH_TOO_MANY_ITEMS` thay vì bị cắt bớt |
| `WORKFLOW_FOREACH_MAX_MANIFEST_BYTES` | `1048576` | Danh sách lớn nhất mà một vòng lặp cố định lại, dưới dạng JSON. Danh sách lớn hơn làm vòng lặp thất bại với `FOREACH_LIST_TOO_LARGE` |
| `WORKFLOW_FOREACH_MAX_OUTPUT_BYTES` | `10485760` | Các kết quả trả về mới nhất và lỗi chưa xử lý cộng phần chi phí thu thập, được đo trước khi nạp JSON của chúng. Tập lớn hơn thất bại với `FOREACH_OUTPUT_TOO_LARGE`; hãy trả về giá trị nhỏ hơn hoặc tham chiếu tệp |
| `WORKFLOW_FOREACH_MAX_DEPTH` | `3` | Độ sâu lồng tối đa của vòng lặp. Đồ thị có vòng lặp sâu hơn không thể xuất bản |
| `WORKFLOW_RUN_MAX_NODE_RUNS` | `10000` | Số lần chạy nút tối đa một lần chạy được tạo, kể cả các vòng lặp. Một vòng lặp sẽ vượt quá làm lần chạy thất bại với `NODE_RUN_LIMIT` |
| `WORKFLOW_MAX_ACTIVE_NODE_RUNS_PER_ORG` | `5000` | Lượng công việc nút đang xếp hàng hoặc đang chạy tối đa một tổ chức được giữ cùng lúc. Mỗi lần khởi động dự trữ số nút của đồ thị trên giới hạn này, và lần vượt quá bị từ chối với `429` cho đến khi công việc đang chạy giảm bớt. Phải ít nhất bằng `WORKFLOW_GRAPH_MAX_NODES` |
| `WORKFLOW_MAX_ACTIVE_NODE_RUNS_PER_PRINCIPAL` | `2000` | Cùng mức trần cho một bên gọi, tính trên mọi tổ chức họ chạy, để người có thể tạo tổ chức không nhân được hạn mức của mình bằng cách rải các lần chạy ra nhiều tổ chức. Phải ít nhất bằng `WORKFLOW_GRAPH_MAX_NODES` |

Giới hạn lần chạy theo bên gọi (`RATE_LIMIT_RUN_PER_MINUTE`) tính một token cho mỗi
lần khởi động, nên không phân biệt được đồ thị một nút với đồ thị năm trăm nút. Hai mức
trần này thì phân biệt được: chúng giới hạn công việc nút đang xếp hàng và đang chạy
phía sau bộ chạy dùng chung, để một bên gọi không thể khởi động nhiều đồ thị rộng dưới
giới hạn tần suất và tạo ra hàng tồn đọng làm các tenant khác bị đói tài nguyên.

Một lần chạy quy trình là một chuỗi job. Mỗi lượt thử nút là một job
`workflow-dispatch-node` trên pool workflow, được xếp hàng trong cùng transaction với
hàng điều phối của nút, nên một lần chạy không bao giờ khởi động mà thiếu job, và một
lần khởi động bị rollback không để lại job nào. Một bộ hẹn giờ hay khoảng lùi của lần
thử lại là cùng job đó với `run_after` đặt vào thời điểm đến hạn.

Hàng trong cơ sở dữ liệu, chứ không phải job, giữ vị trí của lần chạy: job chạy một
lần, và một worker chết giữa chừng khi đang chạy nút được khôi phục bởi các tác vụ quét
bên dưới, không phải bằng cách thử lại job.

Năm tác vụ quét chạy trên pool system:
`workflow-dispatch-poll` (mỗi phút) xếp hàng job cho một nút đến hạn mà job của nó
chưa bao giờ chạy, `workflow-reconcile` (mỗi 30 giây) khôi phục các quyền nhận và lượt
thử mà worker chết để lại, `workflow-schedules-check` (mỗi phút) kích hoạt lịch của
quy trình, `workflow-table-triggers` (mỗi 10 giây) chạy các trình kích hoạt trên bản
ghi bảng, và `workflow-run-retention` (hằng ngày) xóa các lần chạy vượt quá thời hạn
lưu giữ của quy trình.

Job của nút có pool riêng, nên việc phân nhánh rộng không chiếm được các chỗ mà lần
run agent chờ, và một agent gọi một quy trình rồi chờ nó không thể phải chờ một chỗ
trong chính pool của mình. `WORKER_WORKFLOW_CONCURRENCY` giới hạn số nút đang chạy trên
mỗi worker. Một lần chạy có người đang chờ (webhook đang trả lời, trò chuyện, API)
được ưu tiên trước lần chạy tự khởi động, và một quy trình được quy trình khác gọi nhận
mức ưu tiên của lần chạy đã gọi nó.

Một nút chạy trên event loop và bộ nhớ của chính worker:
hãy tính bộ nhớ worker cho `WORKER_WORKFLOW_CONCURRENCY` nút, mỗi nút giữ tệp lớn nhất
mà một nút được giữ (`WORKFLOW_RUN_MAX_FILE_BYTES`), vì một worker bị kernel giết sẽ
mất mọi job nó đang chạy. Những lần chết đó không được tính vào
`WORKER_BREAKER_DEATHS`: một lần sập kết thúc mọi nút worker đang giữ, và một nút liên
tục làm chết worker được chặn bởi chính mức trần thử lại của quy trình. Trang Background jobs hiển thị một job cho mỗi lượt thử nút,
và các tác vụ quét thêm khoảng 14.400 hàng mỗi ngày, được giữ trong
`BACKGROUND_JOB_RETENTION_DAYS`. Ở đó không có tùy chọn hủy một job nút đang xếp hàng:
hãy hủy lần chạy.

### Một lượt trò chuyện vẫn đang chạy { #a-chat-turn-left-running }

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `CHAT_DETACHED_TURN_MINUTES` | `60` | Thời gian một lượt trò chuyện tiếp tục sau khi người hỏi đã rời đi - đóng tab, thoát ứng dụng, mất kết nối - trước khi bị dừng; tối đa `120`, quá mức đó danh sách cuộc trò chuyện không còn hiển thị lượt này là đang làm việc |

Câu trả lời được đưa vào cuộc trò chuyện và người hỏi được thông báo, nên cài đặt này
giới hạn chi tiêu cho một câu trả lời có thể không bao giờ được đọc chứ không tắt thứ
gì. Nó cần đủ dài cho lượt nghiên cứu hay duyệt web dài nhất của bạn; dù thế nào một
lần run vẫn bị giới hạn bởi budget của agent. Xem [Console](console.md#chat).

Hạn mức tệp và bảng theo tổ chức không giới hạn dung lượng lưu trữ trên toàn bản triển
khai. Khi `max_organizations_per_user` chưa đặt, một tài khoản có thể sở hữu không
giới hạn số tổ chức và nhân các hạn mức của tenant lên. Hãy đặt giới hạn sở hữu hữu
hạn trong cài đặt bản triển khai, cấp phát và giám sát bộ lưu trữ dùng chung, và tính
đến lịch sử lần chạy được giữ lại. Hiện chưa áp dụng budget lưu trữ trên toàn bản
triển khai.

## Model AI — cấu hình trong ứng dụng, không phải ở đây { #ai-models-configured-in-the-app-not-here }

Model trò chuyện không phải là biến môi trường. Mỗi tổ chức lưu khóa provider của mình
trong vault (Cài đặt → Model), và spec của mỗi agent nêu tên hồ sơ model mà nó chạy
trên đó. `AI_MODEL`, `AI_TEMPERATURE`, `AI_THINKING_ENABLED`, `AI_THINKING_EFFORT`,
`AI_AVAILABLE_MODELS`, `AI_FRAMEWORK` và `LLM_PROVIDER` đã bị gỡ cùng với trợ lý tổng
quát của mẫu ban đầu; giờ đặt chúng không có tác dụng gì.

Thông tin xác thực model duy nhất còn nằm trong môi trường là khóa embedding — xem
RAG bên dưới.

## Khả năng quan sát (Logfire) { #observability-logfire }

Tùy chọn, và tắt cho đến khi đặt token. Không có gì trong phần này bắt buộc phải cấu
hình: khi `LOGFIRE_TOKEN` chưa đặt, nền tảng vẫn chạy đầy đủ, và một lần run vẫn ghi
trace id của nó tại chỗ. Thứ token mang lại là các trace, và một trace là bản sao của
lần run — tin nhắn của người dùng, đầu ra của model và mọi tham số cùng kết quả công
cụ — vì ghi lại chính xác những thứ đó là mục đích của một backend quan sát. Vì vậy đặt
token là một quyết định về việc nội dung lần run được phép đi đâu, không chỉ về bảng
theo dõi. Một bản triển khai xử lý dữ liệu sức khỏe, pháp lý hay nhân sự cần đọc
[những gì rời khỏi máy](data-protection.md#traces) trước khi đặt nó.

Có ba thứ có thể hướng các lần run tới một project, và chúng chồng lên nhau:

- `LOGFIRE_TOKEN` ở đây đo đạc Pydantic AI trên toàn cục, nên mọi lần run được xuất
  vào project của chính bản triển khai. Hai tiến trình cấu hình nó: API khi khởi động
  (`app/main.py`), và worker, một lần khi bắt đầu (`app/worker/__main__.py`), vì
  worker không bao giờ chạy lifespan của API. Các span của worker mang
  `<service name>-worker`, nên trong một project vẫn phân biệt được một lần run theo
  lịch bị chậm với một lượt trò chuyện bị chậm.
- Một [môi trường](environments.md#tracing-per-environment) có thể mang write token
  riêng, được niêm phong trong vault, để chuyển hướng các lần run gắn với nó.
- Khối [`observability`](reference/spec.md#observability) của một agent nêu một
  project riêng — thường là của một khách hàng.

Chế độ `content` của agent quyết định mỗi span mang bao nhiêu: `full`, mặc định, ghi
tin nhắn, đầu ra và mọi lệnh gọi công cụ; `none` chỉ ghi thời gian, token, chi phí và
tên công cụ. Nó được áp dụng tại nơi agent được đo đạc, nên nó giữ nguyên với bất kỳ
token nào ghi trace lần run — dưới token toàn bản triển khai, agent thay vào đó được
ghim vào kiểu đo đạc không có nội dung, và một agent chuyên trách mà agent ủy quyền —
được viết sẵn hoặc do model tạo ra giữa lần run — kế thừa chế độ này. Một giới hạn
cần biết trước khi dựa vào nó: việc gắn kiểu đo đạc đó là nỗ lực tốt nhất, và nếu thất
bại thì lỗi được ghi nhật ký trong khi lần run vẫn tiếp tục.

Nhật ký ứng dụng từ API, worker, tiến trình con ingest và CLI được ghi ra stderr kèm
dấu thời gian, cấp độ và tên logger. Chúng hoạt động mà không cần token Logfire và xem
được qua `docker compose logs -f`. `LOG_LEVEL` mặc định là `INFO`; đặt thành `DEBUG`,
`WARNING`, `ERROR` hoặc `CRITICAL` để điều chỉnh mức chi tiết. Cơ chế che PII và thông
tin xác thực hiện có cũng áp dụng cho traceback của ngoại lệ.

Ghi nhật ký truy vấn SQL vẫn tắt trừ khi `DB_ECHO=true`. Các thông điệp INFO/DEBUG của
tầng truyền tải HTTP bị ẩn. Mặc định span Logfire cũng không in ra console ở mọi môi
trường; đặt `LOGFIRE_CONSOLE=true` để in chúng khi gỡ lỗi. Điều này không thay đổi việc
xuất trace sang Logfire. Không có token thì span không được xuất; `agenticos cmd doctor`
báo điều đó ở dòng `tracing`.

Hãy cho mỗi bản triển khai một `LOGFIRE_ENVIRONMENT` riêng, như `local` trên máy cá
nhân và `production` trên máy chủ. Khi đó một project có thể chứa cả hai mà vẫn tách
biệt chúng.

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `LOG_LEVEL` | `INFO` | Cấp độ nhật ký ứng dụng: `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL` |
| `LOGFIRE_CONSOLE` | `false` | In span Logfire ra console để gỡ lỗi |
| `LOGFIRE_TOKEN` | (không có) | Token Pydantic Logfire. Lấy tại https://logfire.pydantic.dev |
| `LOGFIRE_SERVICE_NAME` | `agenticos` | Tên dịch vụ trên bảng theo dõi Logfire |
| `LOGFIRE_ENVIRONMENT` | `development` | Nhãn môi trường |
| `LOGFIRE_ORGANIZATION` | (không có) | Slug của tổ chức, để dựng liên kết **vào** một trace đã lưu. Token là thông tin xác thực _ghi_ và không mang slug nào |
| `LOGFIRE_PROJECT` | (không có) | Slug của project, đi cùng tổ chức. Khi thiếu một trong hai, `logfire_trace_id` của lần run vẫn được ghi nhưng không có liên kết |
| `LOGFIRE_BASE_URL` | `https://logfire-us.pydantic.dev` | Bản triển khai Logfire mà các slug đó thuộc về. `logfire-eu` là một host khác, và liên kết dựng cho host sai sẽ trả về 404 |

## Tìm kiếm web { #web-search }

| Biến | Mặc định | Mô tả |
| --- | --- | --- |

## RAG (Retrieval Augmented Generation) { #rag-retrieval-augmented-generation }

### Cơ sở dữ liệu vector { #vector-database }

pgvector dùng kết nối PostgreSQL hiện có. Không cần cấu hình thêm — nhưng **image**
phải là `pgvector/pgvector:pg16`, điều mà mọi tệp compose ở đây đều cố định.

!!! note "\"Vector store: unconfigured\" trên một bản triển khai mới không phải là lỗi"

    Extension được tạo vào lần đầu tiên một bộ tài liệu được ghi, nên trước tài liệu
    đầu tiên nó thực sự chưa có, và cả trang System của quản trị lẫn
    `agenticos cmd doctor` đều báo như vậy. Nó tự được giải quyết ở lần ingest đầu
    tiên.

    Thứ là lỗi là `unhealthy` ở đó, và nó nêu rõ là trường hợp nào trong ba: image
    không có pgvector; role kết nối không được phép tạo nó; hoặc thư mục dữ liệu có
    hàng extension trong khi image hiện đang chạy đã mất thư viện. Cả ba đều làm một
    lần tải lên thất bại sau khi dữ liệu đã được nhận, và cả ba trước đây đều trông
    giống một ngày đầu khỏe mạnh
    ([#1504](https://github.com/vstorm-co/agenticos/issues/1504)).

### Embedding { #embeddings }

Không có gì ở đây. Mỗi bộ tài liệu nêu provider nó dùng để embed, model, và hoặc khóa
trong vault của tổ chức trả tiền cho việc đó, hoặc - với provider `ollama` không cần
khóa - một **dịch vụ cục bộ**, một hàng trong Tri thức → Tích hợp cho biết Ollama của
bản triển khai hoặc của tổ chức trả lời ở đâu. Xem
[Xử lý tệp](file-processing.md#embeddings-the-model-whose-endpoint-answers-and-whose-key-pays).

Trước đây có hai biến. `EMBEDDING_MODEL` chọn sẵn model cho bộ tài liệu mới và đã bị
bỏ: biểu mẫu đưa ra các model mà provider đã chọn cung cấp.
`EMBEDDING_OLLAMA_BASE_URL` chỉ định một Ollama cho toàn bản triển khai và giờ là một
dịch vụ cục bộ, theo tổ chức hoặc trên toàn bản triển khai.

### Phân tích tài liệu — cấu hình theo bộ tài liệu, không phải ở đây { #document-parsing-configured-per-collection-not-here }

Bộ phân tích, OCR, kích thước đoạn, độ chồng lấn đoạn, chiến lược chia đoạn và model
mô tả hình ảnh **không** phải là biến môi trường. Chúng được lưu trên từng kho tri
thức (`knowledge_bases.ingestion_config`) và được sửa trên `/rag`, và bất kỳ giá trị
nào trong số đó cũng có thể được ghi đè thêm cho một lần tải lên.

Lý do là một giá trị chung cho cả hệ thống khiến cùng một biểu mẫu tạo ra các bộ tài
liệu khác nhau trên hai bản triển khai, mà không có gì trong sản phẩm cho thấy khác thế
nào — và một kho lưu trữ hợp đồng đã scan với một thư mục ghi chú Markdown cần những
câu trả lời khác nhau trên cùng một bản triển khai. `PDF_PARSER`, `CHAT_PDF_PARSER`,
`LLAMAPARSE_TIER`, `LITEPARSE_OCR_LANGUAGE`, `LITEPARSE_TIMEOUT_SECONDS`,
`RAG_ENABLE_OCR`, `RAG_CHUNK_SIZE`, `RAG_CHUNK_OVERLAP` và
`RAG_CHUNKING_STRATEGY` đã bị gỡ; giờ đặt chúng không có tác dụng gì.

Hai thứ trước đây nằm ở đây giờ là các hàng trong sản phẩm. Khóa LlamaParse là một
mục trong vault mà cấu hình ingest của bộ tài liệu nêu tên (`llamaparse_secret_id`),
và một bộ tài liệu dùng LlamaParse mà không có khóa sẽ bị từ chối ngay ở biểu mẫu -
`LLAMAPARSE_API_KEY` đã bị bỏ. Máy chủ OCR mà LiteParse gửi trang tới là một dịch vụ
cục bộ loại `ocr` trong Tri thức → Tích hợp, được chọn theo từng bộ tài liệu
(`ocr_endpoint_id`), do vận hành viên của tổ chức đăng ký hoặc, cho mọi tổ chức, do
quản trị viên của bản triển khai đăng ký - `LITEPARSE_OCR_SERVER_URL` cũng đã bị bỏ.
Cả hai trước đây đều không hiển thị với tenant có tài liệu bị chúng quyết định.

Tệp đính kèm trong trò chuyện được đọc bằng PyMuPDF và không cấu hình được: một tệp
đính kèm không thuộc bộ tài liệu nào, nên không có cấu hình đã lưu nào để đọc.

### Đồng bộ Google Drive { #google-drive-sync }

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `GOOGLE_DRIVE_CREDENTIALS_FILE` | `credentials/google-drive-sa.json` | Đường dẫn tới thông tin xác thực service account của Google, chỉ dùng cho `rag-sync-gdrive` |

**Đây là thông tin xác thực của CLI, không phải phương án dự phòng cho nguồn đồng bộ.**
Một nguồn đồng bộ `gdrive` nêu tên một bí mật `gcp_service_account` trong vault của
tổ chức và chạy bằng bí mật đó hoặc không chạy: một khóa chung cho bản triển khai thay
cho khóa bị thiếu đồng nghĩa với việc `folder_id` của một tenant quyết định những gì
được liệt kê dưới service account của quản trị viên. Thông tin xác thực của nguồn không
phải là cài đặt và không phải trường cấu hình — xem [Bí mật và vault](secrets.md).

Tệp này là khóa của một service account: [Cloud console](https://console.cloud.google.com/iam-admin/serviceaccounts)
→ tạo service account → Keys → Add key → JSON. Sau đó **chia sẻ thư mục Drive với
chính địa chỉ email của service account** - nó là một chủ thể như mọi chủ thể khác, và
một thư mục chưa ai chia sẻ với nó sẽ hiện là trống chứ không phải bị từ chối.

## Tệp tải lên khi lưu trữ { #uploaded-files-at-rest }

Nơi lưu tệp đính kèm trò chuyện, ảnh đại diện, hình ảnh thương hiệu và bản gốc của
tài liệu trong kho tri thức. Một backend cho mỗi bản triển khai, không bao giờ theo
từng tổ chức, và đổi backend không di chuyển những gì backend kia đang giữ.

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `FILE_STORAGE_BACKEND` | `local` | `local` ghi vào `MEDIA_DIR`; `s3` ghi vào một bucket tương thích S3 |
| `FILE_STORAGE_S3_BUCKET` | (trống) | Bucket. Bắt buộc khi backend là `s3`; API từ chối bắt đầu tải lên nếu thiếu |
| `FILE_STORAGE_S3_ENDPOINT` | (không có) | Để trống với AWS. Địa chỉ của dịch vụ với MinIO hoặc kho tương thích khác |
| `FILE_STORAGE_S3_REGION` | `us-east-1` | Region AWS |
| `FILE_STORAGE_S3_ACCESS_KEY` | (trống) | Để **trống trên AWS**: khi đó chuỗi thông tin xác thực của chính boto3 trả lời, tức là instance profile hoặc role IRSA thay vì một khóa dài hạn trong tệp môi trường |
| `FILE_STORAGE_S3_SECRET_KEY` | (trống) | Nửa còn lại, tương tự |
| `FILE_STORAGE_S3_PATH_STYLE` | `false` | `true` cho MinIO và hầu hết kho tương thích, vốn định địa chỉ bucket theo đường dẫn. Một request kiểu virtual-host tới những kho này thất bại ở DNS chứ không phải ở S3 |
| `FILE_STORAGE_S3_PREFIX` | (trống) | Mọi khóa bản triển khai này ghi đều nằm dưới tiền tố này, nên một bucket có thể chứa nhiều bản triển khai mà khóa của chúng không chạm nhau |
| `FILE_STORAGE_S3_ENCRYPTION` | `sse-s3` | Yêu cầu gửi tới kho ở mỗi lần ghi: `sse-s3` (khóa riêng của bucket), `sse-kms` (khóa bên dưới), hoặc `none` |
| `FILE_STORAGE_S3_KMS_KEY_ID` | (không có) | ID hoặc ARN của khóa KMS. **Bắt buộc** khi chế độ là `sse-kms`: S3 hiểu `aws:kms` không nêu tên là khóa `aws/s3` do AWS quản lý chứ không phải khóa mặc định của bucket, nên để trống sẽ mã hóa bằng một khóa không ai chọn |

!!! warning "`none` dành cho kho không có KMS phía sau, và nó không phải là mã hóa"

    MinIO từ chối SSE-S3 trừ khi có cấu hình máy chủ KES, nên một kho tương thích
    không có KMS cần `none` mới hoạt động được — và một bản triển khai chạy như vậy chỉ
    có mức mã hóa mà các volume của nó cung cấp, không hơn.
    `agenticos cmd doctor` báo cấu hình đó là chưa cấu hình chứ không phải khỏe mạnh,
    và hàng về lưu trữ trong [bảo mật](security.md#what-is-encrypted-where) cũng nói
    như vậy.

Một bucket mà bản triển khai ghi vào cần `s3:PutObject`, `s3:GetObject`,
`s3:DeleteObject` và `s3:ListBucket` trên nó, cộng với `kms:Encrypt`,
`kms:Decrypt` và `kms:GenerateDataKey` trên khóa khi chế độ là `sse-kms`.
Với MinIO cục bộ, `make docker-minio` khởi động một máy trên `:9000` với
`minioadmin` / `minioadmin`.

### Media được tạo { #generated-media }

Hình ảnh, giọng nói và video do agent tạo ra được giữ trong cùng kho, dưới
`generated_<org>/`, và mỗi tệp được ghi nhận theo tổ chức của nó và cuộc trò chuyện
nơi nó được tạo. Những gì một tổ chức giữ bị giới hạn theo hai cách. Xem
[Bảo vệ dữ liệu](data-protection.md#generated-media) để biết cái gì bị xóa khi nào.

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `GENERATED_MEDIA_QUOTA_MB` | `5120` | Lượng media được tạo mà một tổ chức được giữ, tính bằng MiB. Mọi tệp đều được tính, kể cả tệp tạo ra không thuộc cuộc trò chuyện nào - bản xem trước hoặc lần chạy thử, một ghi chú `/btw` trên kênh, một lần run qua API không nêu cuộc trò chuyện; tác vụ quét xóa những tệp đó sau 7 ngày. Được kiểm tra trước mỗi lần gọi tạo có tính phí: vượt quá thì công cụ trả lời rằng tổ chức đã dùng hết dung lượng và không chi tiêu gì. Một lần gọi được chấp nhận giữ một ước tính kích thước tệp của nó trên hạn mức cho đến khi tệp được lưu - 16 MiB cho một ảnh, 8 KiB cho mỗi ký tự giọng nói, 2 MiB cho mỗi giây video - nên một lần gọi có ước tính khiến tổ chức vượt quá sẽ bị từ chối, và các lần run đồng thời hay các lệnh gọi song song trong một phản hồi không thể cùng lọt qua dựa trên cùng một con số. Tệp lớn hơn ước tính được tính theo kích thước thật. `0` là không có hạn mức |
| `GENERATED_MEDIA_RETENTION_DAYS` | `90` | Tuổi mà tại đó job hằng ngày `sweep-generated-media` xóa một tệp đã tạo và bản ghi của nó, dù cuộc trò chuyện của nó còn hay không. `0` giữ chúng cho đến khi cuộc trò chuyện hoặc tổ chức của chúng bị xóa. Tệp không thuộc cuộc trò chuyện nào dù thế nào cũng bị xóa sau 7 ngày |

Một tệp được phục vụ bằng cách chỉ truyền đúng khoảng byte mà trình phát yêu cầu, từ
đĩa hoặc bằng một `GetObject` theo khoảng, nên một đoạn phim dài không bao giờ được giữ
nguyên trong API hay máy chủ của console.

### Đồng bộ S3/MinIO { #s3minio-sync }

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `S3_RAG_ENDPOINT` | (không có) | URL endpoint S3/MinIO. Một nguồn đồng bộ có thể ghi đè nó |
| `S3_RAG_ACCESS_KEY` | (trống) | Access key, chỉ dùng cho lệnh CLI `rag-sync-s3` |
| `S3_RAG_SECRET_KEY` | (trống) | Secret key, tương tự |
| `S3_RAG_BUCKET` | `agenticos-rag` | Tên bucket |
| `S3_RAG_REGION` | `us-east-1` | Region AWS. Region của chính thông tin xác thực được ưu tiên nếu có |

Đây là _connector đồng bộ_, đọc một bucket mà tenant sở hữu — không phải bộ lưu trữ
tệp của chính bản triển khai ở trên. Hai thứ được cấu hình riêng một cách có chủ ý:
một là hạ tầng, một là dữ liệu của tenant.

**Cặp khóa ở đây là của CLI, không phải của nguồn đồng bộ.** Một nguồn đồng bộ `s3`
nêu tên một bí mật `aws_credentials` trong vault của tổ chức, giống như nguồn `gdrive`
nêu tên một service account. Endpoint và region vẫn dùng các cài đặt này làm dự phòng
vì không cái nào nêu tên một chủ thể — chúng cho biết kho ở đâu, không phải ai đang hỏi.

## Ứng dụng đã xuất bản { #published-artifacts }

Các trang mà agent xuất bản bằng capability `artifacts`. Dữ liệu của chúng nằm trong
bộ lưu trữ tệp ở trên; các cài đặt này giới hạn chúng và cho biết chúng được phục vụ từ
đâu. Xem [Ứng dụng](artifacts.md).

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `ARTIFACT_MAX_BYTES` | 5 MiB | Một phiên bản của một trang. Lần xuất bản vượt quá bị từ chối kèm thông báo mà model đọc được |
| `ARTIFACT_MAX_VERSIONS` | `20` | Số phiên bản được giữ cho mỗi ứng dụng. Phiên bản cũ nhất bị gỡ khi có phiên bản mới hơn, trừ khi liên kết công khai được ghim vào nó |
| `ARTIFACT_VIEW_TTL_SECONDS` | `300` | Thời gian một địa chỉ nội dung đã ký còn mở được, tối đa 3600. Cũng là thời gian một trang đang mở còn tồn tại sau khi quyền hoặc liên kết bị thu hồi |
| `ARTIFACT_PUBLIC_DATA_CACHE_BYTES` | 32 MiB | Số byte bản ghi tối đa một tiến trình API giữ, trong 30 giây, cho [liên kết công khai và nhúng của trang](artifacts.md#the-cache-and-the-cap). Chỉ trong bộ nhớ tiến trình, không bao giờ trong Redis. Các lần đọc ít được dùng gần đây nhất bị loại trước, và một lần đọc vượt budget không được giữ. Tối thiểu 1024 |
| `ARTIFACT_ORIGIN` | (trống) | Nơi phục vụ nội dung - các trang, [bộ thư viện](artifacts.md#the-library-set) của chúng và tài liệu nhúng. Để trống thì phục vụ từ `PUBLIC_BASE_URL`, cô lập bằng chính sách `sandbox`. Đặt thành một host trên tên miền đăng ký riêng, được định tuyến tới API này, để đặt trang trên một site khác nữa |
| `ARTIFACT_RENDER_CDP_URL` | (trống) | Endpoint Chromium DevTools mà [`preview_artifact`](artifacts.md#seeing-the-page-preview) dùng để vẽ trang, như `http://artifact-render:9222`. Chỉ là cấu hình bản triển khai: nó không được đối chiếu với `BROWSER_CDP_ALLOWED_HOSTS`, danh sách những gì tác giả agent được phép điều khiển, và một agent duyệt web bị từ chối host này kể cả khi danh sách đó có nêu. Backend cần extra `browser`. Để trống thì bản xem trước trả về báo cáo mà không có ảnh |
| `VISUAL_MAP_TILES` | (trống) | Máy chủ ô bản đồ duy nhất mà một [hình trực quan](artifacts.md#visuals) hay một ứng dụng được vẽ bản đồ trên đó: `openstreetmap`, `usgs-topo`, hoặc một mẫu URL `https://` có `{z}`, `{x}` và `{y}` mỗi thứ một lần. Bản triển khai lấy từng ô và phục vụ cho trang từ đường dẫn ô của chính nó; không trang nào nói chuyện với máy chủ. Không có cài đặt này, bản đồ mới dùng đường viền quốc gia SVG, ghim và tuyến đường đi kèm. Các trang lịch trình hiện có có thể hiển thị đường viền các điểm dừng. Giá trị không phục vụ được bị từ chối khi khởi động |
| `VISUAL_MAP_TILES_ATTRIBUTION` | (trống) | Dòng ghi công hiển thị dưới bản đồ trên máy chủ ô của riêng bạn, ví dụ `© OpenStreetMap contributors`. Bắt buộc khi dùng mẫu URL; preset có sẵn dòng riêng |

**Ô bản đồ do bản triển khai lấy về, không phải trình duyệt của người đọc.** Một trang
gọi `/api/v1/artifact-content/tiles/{z}/{x}/{y}`; API kiểm tra các con số, lấy ô từ
máy chủ, giữ 2.048 ô gần nhất trong bộ nhớ rồi trả lời, nên khóa trong mẫu URL không
bao giờ rời khỏi máy chủ. Route này không yêu cầu phiên - mọi trang đều tải nó - nên
nó bị giới hạn theo địa chỉ (`RATE_LIMIT_MAP_TILES_PER_MINUTE`). Hãy lưu ý điều khoản
của nhà cung cấp: ô công khai của OpenStreetMap dành cho mức dùng nhẹ, và một bản
triển khai bận rộn nên chạy máy chủ riêng hoặc trả tiền cho một nhà cung cấp.
_Admin → System_ cho biết máy chủ có trả lời hay không.

**`ARTIFACT_ORIGIN` được đọc hai lần, và cả hai nơi đều phải thấy nó.** Backend ký các
địa chỉ nội dung trên nó, và frontend thêm route nội dung của nó,
`/api/v1/artifact-content/`, vào `frame-src` của console.
Hãy đặt nó trong môi trường của backend và của frontend; các tệp compose truyền nó cho
cả hai. Giá trị chỉ có ở một bên sẽ hiển thị khung trống, vì trình duyệt từ chối tải
trang từ một nguồn mà console không cho phép.

## Dataset { #datasets }

Các test case mà đánh giá chạy trên đó. Xem [Dataset](datasets.md).

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `DATASET_MAX_VERSION_ROWS_PER_ORG` | `5000000` | Số bản sửa đổi case mà các dataset của một tổ chức được lưu tổng cộng. Mỗi case được thêm và mỗi lần sửa là một bản sửa đổi, được giữ cho các phiên bản chứa nó; một phiên bản chỉ lưu những gì nó thay đổi, nên một dataset 10.000 case được sửa 500 lần lưu 10.500, không phải 5 triệu. Thêm hoặc sửa vượt giới hạn bị từ chối, kèm số lượng đang lưu; gỡ một case không lưu gì và luôn được phép, và xóa các dataset không ai cần sẽ giải phóng bản sửa đổi của chúng. Tên biến cũ hơn ý nghĩa này: trước đây nó đếm mọi case của mọi phiên bản cho đến khi các phiên bản thôi sao chép case. Giới hạn chỉ gần đúng: mỗi thay đổi được kiểm tra riêng, nên các thay đổi cùng lúc trên các dataset khác nhau có thể vượt nó một chút. Nó bảo vệ dung lượng lưu trữ; nó không phải hóa đơn |
| `DATASET_IMPORT_MAX_BYTES` | `10485760` | Tệp lớn nhất mà một lần nhập dataset đọc (10 MB). Một tệp tải lên lớn hơn chỉ được đọc vượt giới hạn đúng một byte rồi bị từ chối vì quá lớn, kèm tên tệp; hãy chia nó thành nhiều lần nhập |
| `DATASET_IMPORT_MAX_ROWS` | `10000` | Số hàng một lần nhập dataset được chứa. Tệp được đọc từng hàng và bị từ chối ở hàng đầu tiên vượt giới hạn, nên một tệp có nhiều hàng rất nhỏ không tốn hơn một tệp ở đúng giới hạn. Mức trần 10.000 case của chính dataset vẫn áp dụng cho những gì một lần nhập thêm vào |

**Khi `ARTIFACT_ORIGIN` để trống, `PUBLIC_API_URL` của frontend phải bằng chính xác
`PUBLIC_BASE_URL` của backend, kể cả đường dẫn.** Khi đó backend ký địa chỉ nội dung
trên `PUBLIC_BASE_URL`, và `frame-src` của console nêu route nội dung dưới
`PUBLIC_API_URL`, nên `https://example.com/agenticos` ở một bên và
`https://example.com` ở bên kia cũng cho ra khung trống y như vậy.

**Bộ vẽ là một trình duyệt riêng, không có mạng.** Compose cung cấp nó dưới dạng
profile tùy chọn `artifact-render`: một Chromium headless được ghim phiên bản trên một
mạng nội bộ mà chỉ API và worker tham gia. Mọi request mà một lần vẽ tạo ra đều được
API trả lời - trang, các tệp thư viện của nó và một tài liệu chủ - hoặc bị từ chối, nên
trình duyệt không cần đường ra ngoài, và nó vẽ bản ghi của mọi người, nên nó không được
là trình duyệt mà một [agent duyệt web](reference/capabilities.md#browser-automation)
điều khiển. Khởi động nó bằng `docker compose --profile artifact-render up -d`, rồi đặt
`ARTIFACT_RENDER_CDP_URL=http://artifact-render:9222`. Không thêm `artifact-render`
vào `BROWSER_CDP_ALLOWED_HOSTS`: danh sách đó dành cho agent duyệt web, và bộ vẽ không
cần mục nào ở đó. Một tiến trình vẽ hai trang cùng lúc, mỗi trang trong vòng 15 giây.

## Workspace của agent { #agent-workspaces }

Workspace `state` không cần gì ở đây. Nó được lưu trong chính cơ sở dữ liệu này, chạy
trên mọi bản triển khai, và là thứ agent nhận theo mặc định — nên các cài đặt bên dưới
chỉ dành cho workspace chạy trên container.

| Biến | Mặc định | Ghi chú |
| --- | --- | --- |
| `SANDBOX_STATE_MAX_BYTES` | 32 MiB | Cho mỗi workspace **được lưu**. Vượt quá thì lần ghi bị từ chối kèm thông báo mà model đọc được |
| `SANDBOX_INLINE_IMAGE_MAX_BYTES` | 5 MiB | Trên mức này, ảnh đính kèm được ghi vào workspace và không gửi kèm trực tiếp nữa |

**Tỷ lệ phần trăm trong trò chuyện là hai mức trần khác nhau, và nó nói rõ là mức
nào.** Một workspace được lưu đầy dần so với `SANDBOX_STATE_MAX_BYTES` ở trên — tính
bằng byte, và khi hết thì _lần ghi bị từ chối_. Một container báo **bộ nhớ** thường trú
so với mức trần mà máy chủ của nó đặt cho runtime đó, là `1g` trừ khi danh sách cho
phép nói khác, và hết bộ nhớ thì bị diệt do OOM chứ không phải bị từ chối. Vì vậy dải
thông tin ghi `workspace 12% full` cho trường hợp đầu và `sandbox memory 12% full` cho
trường hợp sau; báo cái này thành cái kia sẽ nêu một giới hạn không áp dụng.

**Nơi sandbox chạy không phải là cài đặt.** Nó là một hàng cho mỗi tổ chức — Sandbox
trong ứng dụng, `sandbox_connections` trong cơ sở dữ liệu — với token dịch vụ nằm trong
vault. Có hai lý do, và không lý do nào diễn đạt được bằng biến môi trường: một bản
triển khai có thể có nhiều máy chủ, và một địa chỉ cho mỗi bản triển khai thì mọi tổ
chức dùng chung một máy; và token cho phép mở phiên, tức là chạy lệnh trên máy chủ giữ
Docker socket, nên nó thuộc về nơi mọi thông tin xác thực khác được lưu trữ.

Vận hành viên đăng ký một kết nối với tên, địa chỉ và một khóa từ vault. Một agent nêu
kết nối theo id, đúng như cách nó nêu hồ sơ model, hoặc không nêu gì và dùng mặc định
của tổ chức — nên chuyển sang máy chủ khác chỉ là một lần sửa chứ không phải xuất bản
lại mọi agent.

**Token dịch vụ đáng giá bằng Docker socket.** Dịch vụ giữ socket đó, socket là một API
không xác thực cho quyền root trên máy chủ, và token là thứ mở phiên trên nó. Không bao
giờ trong trình duyệt, không bao giờ trong nhật ký, không bao giờ được commit — đó là
lý do màn hình vận hành chỉ cho thấy có thông tin xác thực được gắn, và lý do
`GET /policy` được chuyển tiếp qua API này thay vì do trình duyệt tự lấy. Bảng điều
khiển riêng của dịch vụ (`SANDBOXD_UI_ENABLED`) tắt trong mọi tệp compose đi kèm vì
cùng lý do: nó yêu cầu một người dán giá trị này vào trình duyệt.

`SANDBOXD_TOKEN` trong `backend/.env` là token của chính _dịch vụ_ — thứ daemon trong
tệp compose sẽ chấp nhận.

`make sandbox-token` tạo ra nó, và biểu mẫu kết nối lưu cùng giá trị đó vào vault cho
bạn. API đọc cài đặt này cho đúng một mục đích: đề xuất nó cho vault. Bắt ai đó sao chép
một bí mật ra khỏi tệp mà chính hệ thống của họ đang đọc chỉ là phiền phức vô ích.

Nó **không bao giờ** được dùng để kết nối tới máy chủ — việc phân giải một kết nối mở
niêm phong mục vault mà kết nối đó nêu, và đó vẫn là con đường duy nhất. Vì vậy một bản
triển khai không đặt nó chỉ mất một nút bấm và không gì khác, và dán token vào thay thế.

Cùng biểu mẫu đó hỏi xem đã có dịch vụ nào đang trả lời chưa, thay vì bắt vận hành viên
phải biết rằng dịch vụ sandbox của `make dev` nằm ở `http://sandboxd:8080`. Địa chỉ đó
không phải là cấu hình và điều đó là có chủ ý — nó là một hàng, vì một bản triển khai
có thể có nhiều máy chủ — nên API thăm dò `/healthz` không xác thực tại địa chỉ mà tệp
compose của dự án này dùng và điền sẵn thứ đã trả lời. Việc hỏi không quyết định điều
gì: không có dịch vụ thì trường để trống, và một kết nối đã trỏ tới đó sẽ được nêu tên
để không ai đăng ký một máy chủ hai lần.

**Địa chỉ do API này truy cập, nên nó được kiểm tra như vậy.** Đăng ký hoặc thăm dò một
kết nối khiến container API gửi một `GET` có xác thực và trả lại phần thân JSON, đó là
một công cụ giả mạo request nếu địa chỉ được tin tưởng tùy tiện. Vì vậy `base_url` từ
chối mọi thứ không phải `http(s)` có host, và từ chối thẳng địa chỉ link-local cùng các
hostname metadata của instance — `169.254.169.254` và `metadata.google.internal` không
bao giờ là dịch vụ sandbox.

Địa chỉ riêng vẫn được phép, và phải được phép: `http://sandboxd:8080` bên trong
compose và `http://localhost:8080` cho lập trình viên chạy API trên máy mình đều là
địa chỉ riêng, nên một danh sách chặn dải địa chỉ riêng sẽ từ chối chính bản triển khai
mà trang này mô tả. Nghĩa là bộ kiểm tra thu hẹp lỗ hổng chứ không đóng nó — một
hostname phân giải ra thứ gì đó nội bộ vẫn phân giải được. **Ranh giới thực sự đứng
vững là `connections:manage` cộng với chính sách đường ra trên container API**: ai được
phép đăng ký một máy chủ thì được tin tưởng với nó, và một bản triển khai trên mạng có
các API nội bộ không xác thực nên chặn ở tầng mạng chứ không phải ở đây.

### Agent được phép yêu cầu những môi trường nào { #which-environments-an-agent-may-ask-for }

Có hai runtime đi kèm. `workbench` (1,93 GB) có Python 3.12, Node 24, LibreOffice, và
các thư viện agent cần để đọc, ghi, chuyển đổi và vẽ biểu đồ từ các tệp mà cuộc trò
chuyện bàn đến, kể cả liteparse với OCR. `desktop` là một desktop Linux, XFCE và
Firefox, dành cho điều khiển máy tính. Cả hai được định nghĩa trong
`backend/app/core/catalog/sandbox_runtimes.json`. Thêm một runtime là sửa ở đó rồi chạy
`make sandbox-runtimes`, lệnh ghi `SANDBOXD_RUNTIMES` vào cả ba tệp compose; biến đó là
kênh duy nhất dịch vụ chấp nhận runtime, và `PUT /policy` cố ý từ chối thay đổi thành
phần của danh sách.

`sandbox.md#which-environments-an-agent-may-ask-for` có định dạng từng trường, ba cái
bẫy (mục đầu tiên là mặc định, `network_mode` không được kế thừa, việc build được trả
giá lúc khởi động bởi `prewarm`) và lý do bản sao được sinh ra trong các tệp compose
không thể lệch khỏi danh mục.

### Cài đặt riêng của dịch vụ { #the-services-own-settings }

Mọi trường trong cấu hình của dịch vụ là `SANDBOXD_` cộng với tên trường, nên đây chỉ
là một tập con chứ không phải toàn bộ danh sách. Đây là những cài đặt mà các tệp compose
đi kèm đặt, hoặc quyết định tệp có tồn tại lâu dài hay không:

| Biến | Giá trị đi kèm | Quyết định điều gì |
| --- | --- | --- |
| `SANDBOXD_WORKSPACE_ROOT` | một đường dẫn trên máy chủ | Nơi chứa thư mục làm việc của mỗi phiên, bind-mount từ _máy chủ_. **Nếu chưa đặt, tệp chỉ tồn tại bên trong container đang chạy** — một lần thu dọn do nhàn rỗi sẽ bỏ chúng và request tiếp theo mở một workspace trống, mà không có gì trong nhật ký. Nó cũng là thứ giúp duyệt tệp được: đọc một workspace không bao giờ khởi động container |
| `SANDBOXD_SANDBOX_UID` | `10001` | Người dùng không đặc quyền mà sandbox chạy dưới tên đó, thay vì root — một lần thoát khỏi container bắt đầu từ người dùng mà container chạy, và mọi tệp agent ghi đều thuộc uid này trên máy chủ. **Phải là uid của chính dịch vụ**: mở phiên sẽ `chown` workspace cho người dùng này, việc mà một dịch vụ không đặc quyền chỉ làm được cho chính nó. Áp dụng cho runtime mà bản triển khai _tự build_, vì image dựng sẵn không có tài khoản như vậy và agent bên trong không cài được gì |
| `SANDBOXD_CONTAINER_TTL` | 86400 giây | Thời gian giữ một container được lưu lại đã _dừng_. Thu hồi những gì phiên đã cài — bản build, các wheel, `node_modules` — và không đụng đến workspace, vì tệp là công việc. Nếu chưa đặt, chúng được giữ mãi mãi |
| `SANDBOXD_PERSIST_CONTAINERS` | `true` | Container của phiên đã đóng được giữ lại thay vì gỡ bỏ, nên phiên tiếp theo trên workspace đó khởi động mà không phải build. Tốn một container đã dừng cho mỗi workspace; `SANDBOXD_CONTAINER_TTL` giới hạn điều đó |
| `SANDBOXD_MAX_SESSIONS_PER_TENANT` | `5` | Một tổ chức không thể chiếm hết pool. `SANDBOXD_MAX_SESSIONS` (20) là pool |
| `SANDBOXD_NETWORK_MODE` | `none` | Mạng mặc định cho sandbox. `none` là hoàn toàn không có mạng; một runtime có thể tự nêu `bridge` cho mình |
| `SANDBOXD_UI_ENABLED` | `0` | Bảng điều khiển riêng của dịch vụ. Tắt vì nó yêu cầu một người dán token tương đương quyền root vào trình duyệt |
| `SANDBOXD_IDLE_TIMEOUT` | 1800 giây | Thời gian một phiên nhàn rỗi tồn tại trước khi bị đóng và thu dọn |
| `SANDBOXD_MEM_LIMIT` | `1g` | Mức trần bộ nhớ mặc định, và do đó là con số mà tỷ lệ `sandbox memory` trong trò chuyện được tính theo |

### Chạy dịch vụ trên máy chủ khác { #running-the-service-on-another-host }

Không có gì trong một kết nối giả định địa chỉ cục bộ — nó là một hàng chứa URL và một
thông tin xác thực trong vault, và biểu mẫu thăm dò bất cứ thứ gì được đưa vào. Một máy
chủ ở nơi khác cần ba thứ và không cần viết mã:

1. **Docker socket**, vì dịch vụ khởi động container. Đó là quyền root trên máy đó, nên
   token bên dưới mới có giá trị như vậy.
2. **`SANDBOXD_WORKSPACE_ROOT` trên ổ đĩa thật, mount cùng đường dẫn ở cả hai phía.**
   Dịch vụ tạo thư mục rồi yêu cầu _daemon_ bind-mount nó, và daemon phân giải đường
   dẫn trên máy chủ — nên một named volume, hoặc một đường dẫn chỉ tồn tại bên trong
   container của dịch vụ, sẽ bị từ chối với `mounts
denied`.
3. **TLS và một token không ai dùng chung.** Bên trong compose địa chỉ là
   `http://sandboxd:8080` trên một mạng riêng; qua internet nó là một dịch vụ sẽ chạy
   lệnh cho bất kỳ ai giữ token, nên nó phải nằm sau HTTPS với giá trị riêng.

Sau đó đăng ký nó trong Sandbox như mọi kết nối khác, và trỏ agent tới nó theo tên.
Dịch vụ compose chỉ là một bản triển khai của cùng image đó.

### Khi một phiên đang mở { #when-a-session-is-open }

Tab **Running** liệt kê các phiên mà dịch vụ đang giữ, tải lại mỗi mười giây, và một
phiên là một workspace trên một máy chủ. Có ba trạng thái, và chỉ hai trạng thái đầu
xuất hiện:

- **running** — container tồn tại và đang thường trú. Được mở bởi lệnh gọi công cụ đầu
  tiên của agent trong một cuộc trò chuyện, không phải khi cuộc trò chuyện bắt đầu.
- **hibernated** — hàng tồn tại còn container thì không. Một phiên nhàn rỗi quá
  `SANDBOXD_EVICT_IDLE_AFTER` được cho ngủ đông để giải phóng chỗ, và request tiếp theo
  đánh thức nó. Việc này cần `WORKSPACE_ROOT`, nếu không đánh thức sẽ mở một workspace
  trống, và dịch vụ từ chối tổ hợp đó thay vì làm vậy.
- **gone** — quá `SANDBOXD_IDLE_TIMEOUT` thì phiên bị đóng và thu dọn. Với
  `PERSIST_CONTAINERS`, container vẫn tồn tại sau đó, nên phiên tiếp theo trên cùng
  workspace khởi động mà không phải build.

Vì vậy tab Running trống nghĩa là gần đây không agent nào dùng shell, chứ không phải
chưa cấu hình gì — và một workspace có tệp mà không có phiên là trạng thái nghỉ bình
thường.

Dịch vụ chạy sau profile compose `sandbox`, mặc định bật khi phát triển cục bộ và tắt
ở nơi khác cho đến khi vận hành viên chủ động bật — mount Docker socket trên một máy
chủ dùng chung là một hành động có chủ ý. `COMPOSE_DEV_PROFILES` trong Makefile là nơi
duy nhất để thay đổi điều đó. `uv run agenticos cmd doctor` thăm dò mọi kết nối đã đăng
ký: nó có trả lời không, có chấp nhận thông tin xác thực không, và có cho phép runtime
nào không. Không có kết nối nào được đăng ký là cảnh báo, không phải thất bại — workspace
`state` không cần kết nối nào.

**Duyệt những gì agent đã giữ lại.** Workspace là một màn hình riêng — không thuộc
Sandbox, màn hình nói về _máy chủ_.

Mỗi hàng nêu agent, cuộc trò chuyện mà tệp thuộc về (hoặc bao nhiêu cuộc trò chuyện
truy cập chúng, với workspace không thuộc riêng cuộc trò chuyện nào), ai xem được, dung
lượng bao nhiêu và lần dùng gần nhất.

**Open** dẫn tới trang riêng của workspace đó, theo bố cục mà trình sửa skill dùng: cây
thư mục bên trái — duyệt từng thư mục một, với ô tìm kiếm trên toàn bộ cây chứ không
chỉ thư mục đang hiển thị — và nội dung tệp hiển thị bên cạnh. Vì vậy
đọc ba tệp là ba cú nhấp, và danh sách không bao giờ đóng lại.

Tải xuống nằm trên hàng chứ không nằm cạnh trình đọc, vì chọn một tệp là đọc nó, và một
tệp nén lớn là thứ người ta muốn có bản sao mà không phải trả giá cho việc đọc đó.

Chế độ xem thứ hai trên danh sách gộp mọi tệp người đọc thấy được vào một lưới — câu hỏi
"ai đang giữ một bản của tệp CSV đó" mà trang theo từng workspace không trả lời được.

**Nhấp vào tệp sẽ mở nó trong trình xem, và đó cũng là trình xem trong bảng trò
chuyện.** Ảnh là hình, PDF là trình xem PDF của chính trình duyệt, âm thanh và video
phát trong trình phát của chính trình duyệt, markdown có _Preview_
và _Source_ — cả hai đều là tệp đó, và một dấu `#` lặng lẽ biến thành chữ lớn chính là
cách ai đó không nhận ra agent của mình đang ghi markdown vào một thứ không ai đọc như
markdown — còn mọi thứ khác là văn bản của nó. Luôn có nút tải xuống, kể cả với những
gì hoàn toàn không hiển thị được. Một thành phần duy nhất, vì "mở tệp này" mang hai
nghĩa khác nhau trên hai màn hình là cách màn hình thứ hai bỏ sót một trường hợp.

Dữ liệu đến từ `GET /sandbox-workspaces/{id}/raw?path=…`, hoặc từ
`GET /conversations/{id}/workspace/raw?path=…` cho bảng bên cạnh cuộc trò chuyện.

Hai route thay vì một vì chúng cấp quyền cho những bên gọi khác nhau — route cuộc trò
chuyện được truy cập bằng cách lấy cuộc trò chuyện, nên người được _chia sẻ_ cuộc trò
chuyện vẫn giữ quyền truy cập — và một module duy nhất quyết định những gì được hiển
thị, nên câu trả lời không thể khác nhau tùy bề mặt.

Hầu như mọi thứ đều được phục vụ dưới dạng tệp đính kèm. **Ảnh raster, PDF, âm thanh và
video** (MP3, WAV, Ogg, Opus, M4A, MP4, WebM) được phục vụ để hiển thị: ảnh raster vì
nó không thực thi được, PDF vì trình duyệt hiển thị nó trong trình xem riêng, vốn không
bao giờ nhận DOM của trang, còn âm thanh và video vì trình duyệt giao chúng cho đường
ống media, nơi phát chúng mà không chạy gì trong trang.

!!! danger "SVG và HTML tải xuống được nhưng không bao giờ hiển thị được"

    Một tệp SVG được phục vụ trực tiếp từ nguồn này là lỗ hổng cross-site scripting
    được lưu sẵn, do bất cứ thứ gì agent quyết định lưu viết ra, và "agent đã viết nó"
    không phải là một ranh giới tin cậy.

Mọi thứ khác được gán kiểu `application/octet-stream` kèm
`X-Content-Type-Options: nosniff`, để trình duyệt không thể tự quyết rằng phần thân đó
thực ra là HTML. Tên tệp chỉ được truyền dưới dạng `filename*`, vì đường dẫn workspace
có thể chứa bất kỳ ký tự UTF-8 nào và dạng thường không diễn đạt được điều đó.

Chỉ workspace **được lưu** mới phục vụ được byte tùy ý. Workspace chạy trên container
được đọc qua tệp nén workspace, mà bộ đọc duy nhất của nó là dạng văn bản, nên tệp văn
bản được phục vụ bằng cách mã hóa nó, còn mọi thứ khác bị từ chối thay vì bị làm hỏng
âm thầm — trình duyệt đưa ra nút tải xuống bên cạnh lời từ chối để câu trả lời không
bao giờ là ngõ cụt.

Tệp chỉ được đọc khi một workspace được mở, hoặc khi bật chế độ xem gộp: một bản triển
khai có thể có một workspace cho mỗi cuộc trò chuyện đang hoạt động, nên đọc từng cái
để hiển thị bảng sẽ là một request cho mỗi hàng của một trang mà chưa ai hỏi gì. Chế độ
xem gộp bị giới hạn vì cùng lý do, và nói rõ điều đó — đã đọc bao nhiêu workspace, bao
nhiêu không đọc được, và còn workspace nào nữa không. Nếu không, một danh sách ngắn hơn
sẽ không phân biệt được với việc có ít tệp hơn.

**Ai thấy workspace nào được quyết định theo từng người đọc, ngay trong truy vấn.** Bên
gọi có `connections:manage` thấy các workspace của tổ chức — ngưỡng hợp lý cho một danh
sách đi qua những cuộc trò chuyện không phải của họ. Mọi người khác thấy các workspace
mà họ tham gia: tệp phạm vi `user` của chính họ, workspace của các cuộc trò chuyện của
họ, và workspace dùng chung của agent mà họ đã trò chuyện. Cố ý dùng "đã trò chuyện"
thay vì "có thể mở": phạm vi `agent` dùng chung một workspace giữa những người dùng của
một agent và bảng trò chuyện đã cho bất kỳ ai trong cuộc trò chuyện với agent đó thấy
các tệp ấy, nên việc _có thể_ mở agent là một khẳng định rộng hơn những gì danh sách
này đưa ra.

Phạm vi `channel` chỉ vận hành viên thấy được, và điều đó là đúng chứ không phải sơ
suất — nó được định danh theo một cuộc trò chuyện Slack hoặc Telegram, nên những người
dùng chung nó được xác định bởi nền tảng đó chứ không phải bởi một hàng trong `users`.

Một workspace lấy theo id áp dụng cùng ba điều kiện và trả lời **không tìm thấy** thay
vì bị cấm khi chúng không thỏa: không được dùng một id để dò ra những workspace nào tồn
tại trong cuộc trò chuyện của đồng nghiệp. Không có gì ở đây vượt qua ranh giới tổ
chức — một quản trị viên ứng dụng duyệt tệp của tenant khác chính là lần đọc mà nền
tảng này từ chối, nên họ phải chuyển tổ chức như bất kỳ ai.

**Workspace chạy trên container được đọc từ volume của máy chủ, nên cần có volume đó.**
Dịch vụ sandbox phục vụ các tệp đó từ `SANDBOXD_WORKSPACE_ROOT`, và đó là thứ cho phép
một cuộc trò chuyện từ tháng trước liệt kê tệp của nó sau khi phiên đã bị thu dọn —
không container nào được khởi động để trả lời. Một dịch vụ được cấu hình _không có_ nó
thì không giữ gì trên đĩa, nên tệp của nó chỉ tồn tại khi sandbox đang chạy và không
đọc được nếu không khởi động một sandbox: khi đó bảng Tệp chỉ có thể báo như vậy, với
một tệp mà agent rõ ràng vừa mới ghi.

Vì vậy mọi tệp compose đều đặt nó, có thể ghi đè bằng `SANDBOX_WORKSPACE_ROOT` — một
biến môi trường ở nơi compose nội suy nó, tức là thư mục gốc của dự án chứ không phải
`backend/.env`, trừ các target `dev` và `prod` vốn truyền tệp đó một cách tường minh.

Một đường dẫn trên máy chủ, bind-mount tại cùng vị trí ở cả hai phía, vì dịch vụ tạo
thư mục rồi yêu cầu _daemon_ mount nó — và daemon phân giải đường dẫn trên máy chủ. Một
named volume, hoặc bất kỳ đường dẫn nào chỉ tồn tại bên trong container của dịch vụ, sẽ
bị từ chối với `mounts denied`.

|  | Mặc định |  |
| --- | --- | --- |
| Phát triển cục bộ | `/tmp/agenticos-sandbox-workspaces` | `make dev` tạo nó với quyền ghi cho mọi người trước khi hệ thống khởi động. Docker trên Linux, kể cả Docker Desktop dưới WSL, tạo thư mục còn thiếu dưới quyền root, mà uid 10001 không ghi được, và khi đó mọi sandbox thất bại với `SANDBOX_START_FAILED`; `make dev` báo thư mục như vậy kèm lệnh `sudo chown 10001` + `sudo chmod u+wx` để sửa |
| Các tệp cho máy chủ | `/var/lib/agenticos/sandbox-workspaces` | Phải tồn tại và uid 10001 ghi được — `sudo mkdir -p <path> && sudo chown 10001:10001 <path>`, một lần. Không dùng `install -d -o 10001`: `install` phân giải chủ sở hữu qua cơ sở dữ liệu passwd và từ chối uid không thuộc tài khoản nào. Nó nên nằm trên bộ lưu trữ có người sao lưu |

Khởi động lại máy sẽ xóa sạch `/tmp`, đó là lý do duy nhất không nên trỏ một bản triển
khai thật vào đó.

Điều đó được báo cáo chứ không ném lỗi. Mọi danh sách đều mang `unreadable_reason`, và
client hiển thị nó như một lời giải thích thay vì lỗi — vì không nguyên nhân nào là lỗi:
dịch vụ không giữ gì trên đĩa là một cấu hình có cách sửa một dòng được nêu trong thông
báo, còn máy chủ đang ngừng sẽ hoạt động lại sau.

Ném lỗi khiến nó thành 500, thứ trình duyệt chỉ có thể hiển thị là "đã có lỗi xảy ra",
bên cạnh một danh sách trống, thứ được hiểu là "không có tệp nào". Hai câu trả lời sai
cùng lúc.

Đọc _một tệp_ từ máy chủ như vậy bị từ chối với cùng câu đó thay vì báo "không có tệp
này", điều sẽ nói tệp bị thiếu trong khi không phải vậy.

**Những gì đang chạy cũng được đọc từ dịch vụ.**

Màn hình Sandbox giữ nó trên một tab riêng, tách khỏi bảng kết nối, và liệt kê các
sandbox đang mở của tổ chức này trên máy chủ mà nó nêu — kết nối mặc định cho đến khi
vận hành viên chọn kết nối khác.

Mỗi hàng mang runtime, những gì dùng chung sandbox đó, thời gian nhàn rỗi, và bộ nhớ so
với mức trần riêng của nó khi được yêu cầu. Sắp xếp được theo thời gian nhàn rỗi và bộ
nhớ. Bên cạnh là nhật ký hoạt động theo từng sandbox: đường dẫn nào được đọc, lệnh nào
đã chạy, và kết quả mỗi lệnh ra sao.

Dịch vụ không ghi lại nội dung tệp lẫn đầu ra lệnh, điều giữ cho dấu vết kiểm toán
không trở thành cách đọc công việc của agent khác.

Tổng quan trả lời cùng ba câu hỏi đó trong mục riêng của nó, cho bên gọi có
`connections:manage`. Bộ nhớ nằm sau một công tắc ở đó vì cùng lý do như trên màn hình:
dịch vụ phải lấy mẫu từng sandbox riêng lẻ để có số liệu đó.

**Giờ cả ba mức trần đều chia được.**

Danh sách phiên được lọc theo tổ chức của bên gọi, nhưng nó mang
`SANDBOXD_MAX_SESSIONS` và `SANDBOXD_MAX_OPEN_SESSIONS` nguyên vẹn từ dịch vụ — nên hai
giá trị đó tính mọi tenant trên máy chủ trong khi các hàng chỉ tính một tenant.
`len(sessions)` chỉ chia được cho `SANDBOXD_MAX_SESSIONS_PER_TENANT`.

Vì vậy phản hồi mang hai tử số trên toàn máy chủ cho cặp còn lại, lấy từ danh sách chưa
lọc trước khi bộ lọc thu hẹp nó:

- `host_session_count` — các sandbox thường trú mà dịch vụ đánh dấu
  `state == "running"`, so với `limit`;
- `host_open_count` — mọi phiên đang tồn tại, thường trú hoặc ngủ đông, so với
  `open_limit`.

Giờ thẻ dung lượng có thể nói lý do một phiên bị từ chối trong khi tổ chức này còn chưa
chạm mức trần của mình: chính máy chủ đã đầy công việc của người khác.

Việc hai con số đó tính trên toàn máy chủ là một sự tiết lộ có chủ ý và hẹp — hai số
nguyên tổng hợp không nêu tên gì, cách rất xa các hàng phiên mà bộ lọc giữ lại — và
danh sách được kiểm soát bởi `connections:view`, quyền theo dõi một máy chủ chứ không
phải quyền của bất kỳ thành viên nào.

Chúng là `None` trên kết nối Daytona, vốn không áp dụng mức trần nào của chúng ta để
chia.

Danh sách đó được **lọc, không chuyển tiếp nguyên**. Một `sandboxd` trả lời cho mọi tổ
chức đã đăng ký kết nối tại địa chỉ của nó, nên chuyển nguyên phản hồi của nó sẽ cho
một tenant thấy container của tenant khác. Phiên được so khớp theo nhãn `tenant` mà nền
tảng này đặt khi mở phiên, và được đặt tên từ `agent_workspaces` thay vì giải mã id
phiên — id mã hóa khóa phạm vi, và phân tích ngược nó sẽ biến định dạng đó thành một
schema.

**Những gì dịch vụ cho phép được đọc từ dịch vụ.** Danh sách runtime được phép và mức
trần sau mỗi bí danh (`SANDBOXD_RUNTIMES`, `SANDBOXD_MEM_LIMIT`,
`SANDBOXD_NETWORK_MODE`, `SANDBOXD_MAX_SESSIONS_PER_TENANT` và các cài đặt khác) là cấu
hình khởi động riêng của nó, và cố ý không có endpoint nào để ghi chúng: một trình duyệt
có thể cấu hình lại tiến trình giữ Docker socket sẽ chiếm được máy chủ. Màn hình Sandbox
và thẻ runtime trên Tổng quan đều _đọc_ chúng để thấy được những gì đang có hiệu lực,
và Builder chỉ đề xuất cho agent những bí danh mà dịch vụ thực sự chấp nhận.

Không chế độ xem nào hỏi kết nối Daytona bất cứ điều gì trong số này. Nó không công bố
danh sách cho phép riêng và không giữ phiên nào của chúng ta để liệt kê — những gì nó
cho phép là một cài đặt trên tài khoản đó, và những gì chạy ở đó hiển thị trên bảng điều
khiển riêng của nó.

## Kênh nhắn tin { #messaging-channels }

| Biến | Mặc định | Mô tả |
| --- | --- | --- |

Thông tin xác thực của bot không được cấu hình ở đây: mỗi bot được đăng ký trong ứng
dụng với token được niêm phong trong vault, và một bot Slack còn mang signing secret và
token `xapp-` của chính ứng dụng Slack của nó (`SLACK_BOT_TOKEN`,
`SLACK_SIGNING_SECRET` và `SLACK_APP_TOKEN` đã bị gỡ - giờ mỗi bot là một ứng dụng
Slack riêng). URL webhook của Telegram được dựng từ `PUBLIC_BASE_URL`
(`TELEGRAM_WEBHOOK_BASE_URL` đã bị gỡ), hồ sơ model có thể trỏ tới endpoint cục bộ như
Ollama mà không cần cờ nào (`ALLOW_INTERNAL_MODEL_ENDPOINTS` đã bị gỡ), và các giới hạn
sandbox của `run_python` là cấu hình capability theo từng agent
(`CODE_EXECUTION_TIMEOUT_SECS` / `CODE_EXECUTION_MAX_MEMORY_MB` đã bị gỡ).

## Cuộc gọi thoại { #voice-calls }

[Cuộc gọi thoại](voice.md) được bật trong từng agent, và bị giới hạn bởi cuộc gọi dài
nhất của agent đó và bởi các budget. Có hai mức trần thuộc về bản triển khai:

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `VOICE_MAX_CALLS_PER_USER` | `1` | Số cuộc gọi một người được giữ cùng lúc. Cuộc gọi từ tab thứ hai hầu như luôn là nhầm lẫn, và mỗi cuộc đều bị tính phí; lần bắt đầu thứ hai bị từ chối với `busy` |
| `VOICE_MAX_CALLS_PER_EMBED` | `3` | Số cuộc gọi một widget hoặc trang được lưu trữ được giữ cùng lúc, tính chung mọi khách truy cập; cuộc tiếp theo bị từ chối với `line_busy`. Khách truy cập không có tài khoản để đếm, nên đây là thứ ngăn một đường dẫn bị lộ tiêu budget của tổ chức song song |

Cả hai đều đếm các cuộc gọi có heartbeat còn mới, nên một cuộc gọi có tiến trình đã chết
sẽ thôi được đếm trong vòng 45 giây. Việc bắt đầu cuộc gọi trên một embed cũng bị giới
hạn tần suất (`RATE_LIMIT_EMBED_VOICE_*`, [bên dưới](#rate-limiting)).
`rate_limit_per_minute` riêng của một embed, đặt trong Builder, đếm **tin nhắn** của
khách truy cập, không phải số lần bắt đầu cuộc gọi, nên nó không giới hạn cuộc gọi.

Phần còn lại được cố định trong mã chứ không cấu hình: một cuộc gọi không bao giờ dài
quá 50 phút, heartbeat chạy mỗi 15 giây, và tác vụ quét cuộc gọi thoại chạy mỗi phút,
theo lịch `reap-voice-calls` của worker.

## CORS { #cors }

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `CORS_ORIGINS` | `["http://localhost:3000","http://localhost:8080"]` | Các nguồn được phép (mảng JSON) |
| `CORS_ALLOW_CREDENTIALS` | `true` | Cho phép thông tin xác thực (cookie) |
| `CORS_ALLOW_METHODS` | `["*"]` | Các phương thức HTTP được phép |
| `CORS_ALLOW_HEADERS` | `["*"]` | Các header HTTP được phép |

Kiểm tra trong production: `CORS_ORIGINS` không được chứa `"*"` khi
`ENVIRONMENT=production`.

## Giới hạn tần suất { #rate-limiting }

Áp dụng cho những bề mặt mà người lạ có thể tới, và chỉ những bề mặt đó: API run công
khai, script của widget, cấu hình của nó, bắt tay socket của cả hai bề mặt, cấu hình và
logo của trang được lưu trữ, và việc tải lên, đọc chính tả và cuộc gọi thoại của khách truy cập. Các route riêng của console
nằm sau phiên đăng nhập và không bị đo đếm, với một ngoại lệ: các lần ghi vào
[Virtual Tables](virtual-tables.md), vốn lưu một snapshot cho mỗi thay đổi. Việc toàn
bộ API có nên có mức trần hay không là một quyết định riêng, không phải quyết định này.

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `RATE_LIMIT_RUN_PER_MINUTE` | `30` | `POST /api/v1/agents/{id}/run`, theo bên gọi |
| `RATE_LIMIT_AUTH_PER_MINUTE` | `10` | Mọi route trong `auth.py` — đăng nhập, đăng ký, làm mới, các route yêu cầu và xác minh đặt lại mật khẩu/liên kết đăng nhập. Được đếm **theo IP và, khi phần thân có chứa, theo địa chỉ email được gửi**. Xem bên dưới |
| `RATE_LIMIT_EMBED_PER_MINUTE` | `20` | Theo địa chỉ, và là **hai bộ đếm riêng có cùng kích thước này**: một cho `widget.js`, một cho việc tiếp nhận — `/config` của widget cộng với bắt tay socket của cả hai bề mặt. Xem bên dưới |
| `RATE_LIMIT_HOSTED_PAGE_PER_MINUTE` | `240` | Cấu hình của trang được lưu trữ, **theo trang** — và logo của nó, trên một bộ đếm riêng. Một [biểu mẫu](workflows.md#from-a-form) của quy trình được đọc trên một bộ đếm cùng kích thước cho mỗi biểu mẫu. Xem bên dưới |
| `RATE_LIMIT_FORM_SUBMISSIONS_PER_MINUTE` | `20` | Số câu trả lời một [biểu mẫu](workflows.md#from-a-form) quy trình nhận, **theo biểu mẫu**: mỗi câu trả lời là một lần chạy mà người xuất bản trả tiền, và máy chủ của console chuyển tiếp tất cả, nên đếm theo địa chỉ sẽ không đếm được ai |
| `RATE_LIMIT_WORKFLOW_WEBHOOK_PER_MINUTE` | `60` | Số lần gửi mà một [webhook](workflows.md) quy trình hoặc trình kích hoạt GitHub nhận, **theo webhook**, chỉ được đếm khi chữ ký đã được xác minh và lần gửi sẽ khởi động một lần chạy, nên người lạ và các lần gửi bị bỏ qua không tiêu gì của nó: mỗi lần là một lần chạy |
| `RATE_LIMIT_WORKFLOW_WEBHOOK_IP_PER_MINUTE` | `600` | Số request mỗi phút từ một địa chỉ IP, tính chung trên webhook quy trình, trình kích hoạt GitHub của quy trình và URL nguồn sự kiện dùng lại được. Giới hạn áp dụng trước khi đọc phần thân request. Mặc định đủ rộng cho các nhà cung cấp như GitHub gửi nhiều hook từ một vài địa chỉ |
| `WORKFLOW_EMAIL_MAX_PER_PRINCIPAL_PER_HOUR` | `100` | Số người nhận email quy trình khác nhau theo bên phát hành, trên mọi khóa và tổ chức; [email.send](reference/workflow-nodes.md#email-send) |
| `WORKFLOW_EMAIL_MAX_PER_ORG_PER_HOUR` | `500` | Số người nhận email quy trình khác nhau theo tổ chức; [email.send](reference/workflow-nodes.md#email-send) |
| `WORKFLOW_EMAIL_MAX_PER_DEPLOYMENT_PER_HOUR` | `1000` | Số người nhận email quy trình khác nhau trên toàn bản triển khai; [email.send](reference/workflow-nodes.md#email-send) |
| `RATE_LIMIT_MAP_TILES_PER_MINUTE` | `600` | Số ô bản đồ một địa chỉ được lấy qua [đường dẫn ô](artifacts.md#visuals) của bản triển khai, **theo địa chỉ**. Một bản đồ là vài chục ô và kéo bản đồ sẽ thêm ô; giới hạn này ngăn bản triển khai trở thành proxy miễn phí của bất kỳ ai tới máy chủ ô của nó |
| `RATE_LIMIT_EMBED_UPLOAD_PER_MINUTE` | `5` | Số tệp một khách truy cập được lưu trên trang được lưu trữ. Được đếm **theo địa chỉ và theo khóa khách truy cập**, và cả hai đều phải cho phép — khóa do trình duyệt tạo, nên chỉ đếm theo khóa thì không giới hạn được gì |
| `RATE_LIMIT_ML_PER_MINUTE` | `30` | [Dịch vụ ML](ml-services.md), theo bên gọi. Các endpoint này làm việc đồng bộ, nên một bên gọi không giới hạn sẽ chiếm pool phân tích thay vì một budget |
| `RATE_LIMIT_DICTATION_PER_MINUTE` | `10` | [Đọc chính tả trong trò chuyện](ml-services.md#dictation-in-chat), theo người, trên bộ đếm riêng để việc đọc chính tả và một tích hợp gọi dịch vụ ML không tiêu hạn mức của nhau. Mỗi lần là một lần gọi provider tính phí của tổ chức |
| `RATE_LIMIT_VOICE_PREVIEW_PER_MINUTE` | `6` | [Nghe thử giọng](voice.md#turn-it-on) trong Builder, theo người. Mỗi lần nghe thử chưa có trong bộ đệm là một phiên ngắn có tính phí trên provider realtime của agent, nằm ngoài mọi budget model; giọng đã nghe một lần được lưu đệm một tuần |
| `RATE_LIMIT_EMBED_DICTATION_PER_MINUTE` | `6` | [Đọc chính tả trên widget hoặc trang được lưu trữ](channels.md#dictation-on-a-widget-or-a-hosted-page), theo địa chỉ, và theo khách truy cập trên widget `jwt`. Mỗi lần là một lần gọi provider tính phí của tổ chức, nằm ngoài mọi budget model |
| `RATE_LIMIT_EMBED_DICTATION_PER_LINK_PER_MINUTE` | `10` | Tương tự, theo trang hoặc widget, tính chung mọi khách truy cập - mức trần cho chi phí của một đường dẫn bị lộ: chừng ấy bản ghi âm mỗi phút, mỗi bản dài tối đa bằng lần đọc chính tả dài nhất của tổ chức. Chỉ bị tiêu khi khách truy cập đã được tiếp nhận |
| `RATE_LIMIT_EMBED_VOICE_PER_MINUTE` | `3` | [Cuộc gọi thoại](channels.md#voice-calls-on-a-widget-or-a-hosted-page) bắt đầu trên widget hoặc trang được lưu trữ, theo địa chỉ, và theo chủ thể token của khách truy cập trên widget `jwt`. Địa chỉ được đếm trước khi tra khóa; mỗi cuộc gọi là một phiên realtime có tính phí |
| `RATE_LIMIT_EMBED_VOICE_PER_LINK_PER_MINUTE` | `6` | Tương tự, theo trang hoặc widget, tính chung mọi khách truy cập, chỉ bị tiêu khi khách truy cập đã được tiếp nhận. Cùng với `VOICE_MAX_CALLS_PER_EMBED` ở trên, đây là mức trần cho chi phí của một đường dẫn bị lộ |
| `RATE_LIMIT_ARTIFACT_PUBLIC_DATA_PER_MINUTE` | `60` | Số lần dữ liệu của một trang được đọc từ các bảng của nó cho khách truy cập liên kết công khai hoặc nhúng, **theo trang, tính chung mọi khách truy cập**. Một lần tải phải đọc từ bảng được đếm một lần, còn lần được phục vụ từ [bộ đệm](artifacts.md#the-cache-and-the-cap) 30 giây thì không; vượt giới hạn, trang vẫn tải nhưng không có dữ liệu đó |
| `RATE_LIMIT_ARTIFACT_ACTIONS_PER_MINUTE` | `10` | Số lần chạy một thành viên được khởi động từ các [hành động](artifacts.md#actions) của một trang mỗi phút, **theo thành viên, tổ chức và trang**. Mỗi lần chạy đều được thành viên xác nhận trước; giới hạn này chặn một trang hỏi liên tục. Vượt quá thì lệnh gọi của trang bị từ chối với `rate_limited` |
| `RATE_LIMIT_TABLE_WRITES_PER_MINUTE` | `300` | Số lần ghi vào [Virtual Tables](virtual-tables.md), **theo thành viên và tổ chức**: tạo, cập nhật, upsert hoặc xóa bản ghi, tạo, đổi tên, lưu trữ hoặc thay đổi schema của bảng, và lưu, thay đổi hoặc xóa một chế độ xem đã lưu. Áp dụng cho console cũng như cho script. Lần đọc không được đếm |
| `RATE_LIMIT_TRUST_FORWARDED_FOR` | `false` | `X-Forwarded-For` có được coi là xác định bên gọi hay không |

**Bên gọi bị từ chối nhận được** phong bì lỗi riêng của API này với
`code: "RATE_LIMIT_EXCEEDED"`, khoảng thời gian trong
`error.details.retry_after_seconds`, và cùng khoảng thời gian đó trong header
`Retry-After` — thứ mà một lớp bọc fetch hay CDN thực sự dựa vào để lùi lại. Bắt tay
socket là ngoại lệ, vì WebSocket không có mã trạng thái để trả lời: nó đóng với `4029`
(xem [kênh](channels.md#the-raw-websocket)).

**Hai bộ đếm, không phải một, và lý do là số học.**

Tải một trang có widget tốn ba request tới API này: script, cấu hình và socket. Nếu
đếm chung, `20` chỉ đủ khoảng bảy lần tải trang cho một trình duyệt chưa có bộ đệm chứ
không phải hai mươi lần tiếp nhận — và một giới hạn sai gấp ba còn tệ hơn không có giới
hạn, vì người ta đọc nó như con số mình đã đặt.

Vì vậy `widget.js` có bucket riêng. Nó lưu đệm được, và bị từ chối ở đó thì widget hỏng
hẳn thay vì chỉ làm chậm một tin nhắn.

Cấu hình và bắt tay vẫn đi cùng nhau, vì cùng nhau chúng _là_ một lần tiếp nhận: một
trình duyệt đã đọc cấu hình mà không mở socket thì chưa vào được.

Số đếm nằm trong Redis của bản triển khai, nên chúng đúng trên mọi worker — production
chạy bốn worker, và số đếm giữ theo tiến trình sẽ cho lọt gấp bốn lần con số đã đặt.
Nếu không tới được Redis, giới hạn không được áp dụng và một cảnh báo được ghi nhật ký:
từ chối câu trả lời cho khách truy cập chỉ vì bộ đệm trục trặc là thất bại tệ hơn trong
hai cách.

Những gì khách truy cập được _nói_ sau khi được tiếp nhận là một con số khác, đặt theo
từng widget trong Builder (`rate_limit_per_minute`) và đếm theo khách truy cập. Hai giới
hạn này là mức trần cho việc vào được.

### `RATE_LIMIT_HOSTED_PAGE_PER_MINUTE`, và vì sao nó không tính theo địa chỉ { #rate_limit_hosted_page_per_minute-and-why-it-is-not-per-address }

Cấu hình của trang được lưu trữ được lấy **phía máy chủ**, bởi frontend, để trang hiển
thị đúng thương hiệu ngay từ khung hình đầu tiên. Nghĩa là địa chỉ trên request là của
container frontend chứ không phải của khách truy cập — nên đếm theo nó đã dồn mọi lần
tải trang được lưu trữ của bản triển khai vào một bucket duy nhất, và khách truy cập làm
tràn nó nhận về 404 mà không có gì giải thích lý do. `RATE_LIMIT_TRUST_FORWARDED_FOR`
không giúp được: một `fetch` phía máy chủ không gửi header nào như vậy để ai đó tin.

Vì vậy giới hạn này được đếm theo khóa công khai. Nó giới hạn một trang chứ không định
mức cho một khách truy cập, đó là lý do mặc định rộng — **nó không phải thứ giới hạn
chi tiêu.** Chi tiêu bắt đầu ở socket mà trang mở tiếp theo, do trình duyệt tạo, và
được đếm theo địa chỉ dưới `RATE_LIMIT_EMBED_PER_MINUTE`. Còn đoán khóa thì không phải
chiến lược khả thi trước 192 bit của `secrets.token_urlsafe`.

### `RATE_LIMIT_AUTH_PER_MINUTE`, và vì sao bề mặt xác thực có giới hạn riêng { #rate_limit_auth_per_minute-and-why-the-auth-surface-has-its-own }

Mọi route trong `auth.py` đều mang giới hạn này, đếm **theo IP** và — khi phần thân có
chứa địa chỉ email (đăng nhập, đăng ký, yêu cầu đặt lại mật khẩu và liên kết đăng nhập)
— **cả theo địa chỉ được gửi**, cả hai đều trừ vào hạn mức này. Hai cách đếm chặn các
kiểu tấn công khác nhau: IP giới hạn một đợt dồn dập từ một nguồn, địa chỉ giới hạn tấn
công vét cạn vào một tài khoản.

Nó tách riêng, và thấp hơn, hạn mức run vì thứ nó bảo vệ là chi phí của **một lần
thử**. `verify_password` là bcrypt, ~170ms không có điểm tạm dừng, nên một đợt
`/login` dồn dập không bị đo đếm cho bất kỳ địa chỉ nào có tài khoản sẽ làm bão hòa
event loop của worker mà không cần thông tin xác thực nào.

Hai điều nữa đóng phần còn lại của bề mặt đó, và không cần cấu hình:

- bcrypt chạy trong một luồng, nên không bao giờ chặn loop;
- một địa chỉ **không** có tài khoản được xác minh với một hash giả thay vì bị bỏ qua,
  nên địa chỉ đã biết và chưa biết mất cùng thời gian để bị từ chối và thời gian không
  còn tiết lộ địa chỉ nào tồn tại.

### `RATE_LIMIT_TRUST_FORWARDED_FOR`, và vì sao nó tắt { #rate_limit_trust_forwarded_for-and-why-it-is-off }

Giới hạn theo địa chỉ đếm `request.client.host`. **Sau một proxy hoặc CDN, đó là địa
chỉ của proxy, không phải của khách truy cập** — mọi khách truy cập dùng chung một
bucket, nên một trang bận rộn sau Cloudflare làm cạn hai mươi lần tiếp nhận mỗi phút của
widget cho tất cả mọi người cùng lúc. Bật cài đặt này sẽ đọc hop **ngoài cùng bên phải**
của `X-Forwarded-For` thay vào đó — địa chỉ mà chính proxy tin cậy nối thêm.

Nó tắt theo mặc định vì header do bất kỳ ai đang gọi đặt. Nếu tin vô điều kiện, giới
hạn theo địa chỉ trở thành giới hạn theo header mà ai cũng vượt qua được bằng cách đổi
một chuỗi.

Hop **ngoài cùng bên phải** được đọc thay vì ngoài cùng bên trái vì cùng lý do:
`X-Forwarded-For` là một danh sách do client bắt đầu và mỗi proxy nối thêm vào, nên phần
đầu là thứ client gõ và chỉ phần cuối là thứ một proxy do bạn kiểm soát ghi.

**Bề mặt xác thực cũng cần điều này, và giờ frontend đã làm được.** Request xác thực tới
API phía máy chủ qua các route `/api/auth/*` của chính frontend, nên nếu không có hỗ
trợ, địa chỉ trên chúng là của container frontend và nửa theo IP của
`RATE_LIMIT_AUTH_PER_MINUTE` dồn cả bản triển khai vào một bucket — khoảng mười một lần
đăng nhập là khóa mọi người trong một phút, và một bucket làm mới bị cạn sẽ đăng xuất
các phiên. Khác với việc lấy cấu hình của trang được lưu trữ, các route đó
**chuyển tiếp `X-Forwarded-For` của bên gọi**
([#1047](https://github.com/vstorm-co/agenticos/issues/1047)), nên khi bật cài đặt này
giới hạn sẽ định danh theo client thật. Hãy bật nó cho giới hạn xác thực theo cùng quy
tắc như mọi thứ khác — một proxy do bạn kiểm soát đứng trước, nối client làm hop ngoài
cùng bên phải — đó chính là quyết định triển khai mà cài đặt này đại diện; nếu để tắt,
giới hạn vẫn an toàn nhưng dùng chung.

!!! danger "Chỉ bật khi một proxy duy nhất do bạn kiểm soát là thứ duy nhất tới được API"

    Nếu cổng của container cũng được công khai, bên gọi có thể tự đặt header và giới
    hạn không còn ý nghĩa gì.

    **Ở đây cổng của frontend cũng được tính như cổng của API.** Các route
    `/api/auth/*` của nó chuyển tiếp bất cứ `X-Forwarded-For` nào chúng nhận được, nên
    một bên gọi tới được cổng 3000 mà không qua proxy sẽ tự chọn địa chỉ mà các lần thử
    đăng nhập của họ bị đếm theo, chắc chắn không kém người tới được cổng 8000 — và mỗi
    lần thử được chấp nhận vào một địa chỉ không ai sở hữu vẫn tốn một lần bcrypt. Vì
    vậy cả `docker-compose-prod.yml` và `docker-compose-prod.frontend.yml` mặc định
    công khai trên `127.0.0.1`, nơi reverse proxy của máy chủ tới được chúng và không
    gì khác tới được. `BIND_HOST=0.0.0.0` mở chúng ra lại, cho một proxy thực sự chạy ở
    nơi khác — khi đó chính mạng của proxy đó là thứ giữ lời cam kết.

    Với hai proxy đứng trước, hãy thu gọn header về một hop ở biên của bạn — chỉ hop
    cuối cùng là đáng tin.

## Giới hạn và lưu giữ của Virtual Tables { #virtual-tables-limits-and-retention }

Những gì một tổ chức được lưu trong [Virtual Tables](virtual-tables.md#limits-and-retention),
và các bản sao mà một lần ghi để lại được giữ bao lâu. Một lần ghi vượt giới hạn bị từ
chối với `QUOTA_EXCEEDED` (402) và một mục kiểm toán nêu tên hạn mức, không bao giờ nêu
nội dung.

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `TABLES_MAX_PER_ORGANIZATION` | `200` | Số bảng mỗi tổ chức. Bảng đã lưu trữ cũng được tính, vì không có gì xóa một bảng |
| `TABLES_MAX_RECORDS_PER_TABLE` | `100000` | Số bản ghi trong một bảng |
| `TABLES_MAX_RECORD_BYTES` | `1000000` | Kích thước tuần tự hóa của các giá trị trong một bản ghi, tính bằng byte. Tối thiểu `1`. Nó cũng giới hạn những gì hàng lịch sử của lần tạo và lần xóa cùng một biên nhận chứa; một bản ghi đã vượt giới hạn vẫn xóa được, giữ một dấu đếm byte thay vì giá trị của nó |
| `TABLES_MAX_STORAGE_BYTES_PER_ORGANIZATION` | `1073741824` | Số byte payload JSONB PostgreSQL được lưu mỗi tổ chức trên bản ghi, lịch sử, biên nhận và outbox; phần chi phí vật lý của bảng/index được tính riêng |
| `TABLES_RECEIPT_TTL_HOURS` | `24` | Thời gian một biên nhận idempotency trả lời một lần thử lại. Sau đó cùng khóa là một lần ghi mới |
| `TABLES_OUTBOX_RETENTION_DAYS` | `3` | Thời gian giữ một hàng outbox đã gửi đi |
| `TABLES_OUTBOX_UNDISPATCHED_RETENTION_DAYS` | `30` | Thời gian giữ một hàng outbox chưa gửi đi. Heartbeat của [trình kích hoạt bảng](virtual-tables.md#triggers) đánh dấu mỗi hàng nó xét, nên một hàng cũ đến mức này nghĩa là worker đã ngừng chừng ấy thời gian. Đây là mốc cắt dead-letter, không phải khẳng định sự kiện đã được gửi - quá mốc này, hàng bị xóa và không có trình kích hoạt nào khởi động cho bản ghi đó |
| `TABLES_HISTORY_RETENTION_DAYS` | `365` | Thời gian giữ lịch sử của một bản ghi, tính từ lần thay đổi, kể cả với bản ghi đã xóa |
| `TABLES_MAX_CONCURRENT_QUOTA_AUDITS` | `4` | Số mục kiểm toán từ chối do hạn mức mà tiến trình này ghi cùng lúc, để một đợt từ chối dồn dập không mở được số kết nối cơ sở dữ liệu không giới hạn. Phần còn lại của đợt đó chờ theo giới hạn này |

Ba thời hạn lưu giữ được áp dụng bởi [tác vụ quét lưu giữ](governance.md#retention)
hằng ngày, cho mọi tổ chức, và không phải cài đặt theo tổ chức.

Budget mỗi lượt của tác vụ quét cho ba loại này tăng theo
`RATE_LIMIT_TABLE_WRITES_PER_MINUTE` thay vì một số lô cố định - nhưng giới hạn đó tính
theo _thành viên_ (`limit_table_write` đếm lần ghi của mỗi thành viên trên hạn mức riêng
của họ), nên budget cũng tăng theo số thành viên đang hoạt động của tổ chức: tối đa
`RATE_LIMIT_TABLE_WRITES_PER_MINUTE * 60 * 24` hàng cho mỗi thành viên đang hoạt động mỗi ngày, theo lô 500.

Con số đó được nhân đôi để có dư địa, nên lượng tồn đọng sẵn có sẽ giảm dần chứ không chỉ
giữ nguyên, và bị chặn ở mức tương đương 50 thành viên để một tổ chức lớn bất thường
không làm lượt quét của chính nó tăng vô hạn - nó vẫn được dọn hết, chỉ qua nhiều lượt
hơn, giống như mọi loại lưu giữ khác khi lượng tồn đọng vượt budget của nó.

## Worker có event loop đã ngừng quay { #a-worker-whose-event-loop-has-stopped-turning }

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `EVENT_LOOP_WEDGED_AFTER` | `15` | Số giây event loop được phép ngừng quay trước khi worker bị giết và thay thế. `0` hoặc nhỏ hơn thì tắt kiểm tra |
| `UVICORN_WORKER_HEALTHCHECK_TIMEOUT` | `60` | Số giây bộ giám sát của uvicorn chờ một worker trả lời ping trước khi thay thế nó, ở mọi nơi `--workers` lớn hơn 1. Được các tệp compose đọc, không phải ứng dụng |

Một worker _còn sống nhưng không trả lời_ — bị deadlock trên một khóa, quay vòng trong
một lệnh gọi đồng bộ, bị chặn trên một socket không bao giờ trả lời — không có mã thoát,
nên trước đây mọi đường khôi phục ở mọi stack đều coi nó là khỏe mạnh trong khi các
request hết thời gian chờ. Container chuyển sang `unhealthy`, nhưng một trạng thái không
phải là một cơ chế.

Vì vậy worker tự đánh giá event loop của mình. Một callback hẹn giờ đánh dấu loop mỗi
giây một lần; một luồng đọc dấu đó, và nếu loop không quay trong
`EVENT_LOOP_WEDGED_AFTER` qua hai lần kiểm tra liên tiếp thì nó kết thúc tiến trình —
`SIGKILL`, hoặc `os._exit(137)` khi worker là PID 1, vì kernel không gửi tới init của
một namespace tín hiệu nào mà init không có handler. Dù cách nào, `docker inspect` đều
báo `137`, và trạng thái "kẹt", vốn không ai xử lý, trở thành "biến mất", trạng thái mà
mọi stack đều đã xử lý:

| Stack | Thứ thay thế worker |
| --- | --- |
| `docker-compose.yml` | bộ giám sát reload, ở lần thăm dò kế tiếp |
| `docker-compose-dev.yml` | PID 1 là máy chủ, nên container thoát và `restart: unless-stopped` hoạt động |
| `docker-compose-prod.yml` | `Multiprocess` của uvicorn, trong khoảng nửa giây; ba worker còn lại vẫn tiếp tục phục vụ |

Có hai đặc tính là lý do của thiết kế này, và cả hai đều đáng biết trước khi thay đổi
con số:

- **Nó đo khả năng còn sống, không phải mức sẵn sàng.** Dấu là một callback hẹn giờ,
  không phải request, nên một cơ sở dữ liệu chậm hay một provider model mất hai mươi
  giây không phải là bị kẹt — loop vẫn đang quay, nó đang chờ. Một probe HTTP sẽ ít
  thành phần hơn nhưng lại khiến một máy chủ khỏe mạnh khởi động lại liên tục chỉ vì
  một phụ thuộc bị hỏng.
- **Hai lần kiểm tra, không phải một.** `docker pause`, một cgroup bị đóng băng và một
  máy tính xách tay thức dậy từ chế độ ngủ dừng watchdog triệt để như dừng loop, nên lần
  kiểm tra đầu tiên sau đó đọc một dấu cũ không nói lên điều gì.

Bộ giám sát reload của stack cục bộ đọc cùng biến này cho đánh giá mà nó thực hiện từ
_bên ngoài_ worker, nên một con số bao quát cả hai.

!!! tip "Đặt thành `0` khi gỡ lỗi"

    Một breakpoint chặn event loop và không gì phân biệt được nó với deadlock, nên nếu
    không, một worker đang dừng ở breakpoint sẽ bị giết ngay trước mặt bạn.

Nó không thấy được một tiến trình hoàn toàn không chạy — `kill -STOP`, một cgroup bị
đóng băng — vì watchdog bên trong một tiến trình bị dừng cũng bị dừng theo. Trường hợp
đó là trường hợp các bộ giám sát đã xử lý: nhịp của bộ giám sát reload trở nên cũ và
ping qua pipe của production không được trả lời.

Ping đó chờ `UVICORN_WORKER_HEALTHCHECK_TIMEOUT` giây, mặc định 60. Mặc định riêng của
Uvicorn là 5, và một máy chủ thiếu CPU — bị chiếm CPU trên VPS dùng chung, đang build
image, tồn đọng các lần chạy flow — sẽ lỡ mốc 5 giây với những worker vẫn còn sống và
đang phục vụ.

Khi đó bộ giám sát giết chúng và giết cả các worker thay thế
trước khi chúng import xong ứng dụng, và mỗi lần khởi động lại cộng thêm lượng CPU của
một lần import vào chính áp lực đã gây ra nó. Nhật ký hiển thị điều này là
`Child process [N] died` mà không có dòng watchdog nào phía trên. Vì loop bị chặn đã do
watchdog đánh giá, ping chỉ cần phát hiện tiến trình bị dừng, và một phút là đủ sớm cho
việc đó.

## Docker / production { #docker-production }

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `DOMAIN` | `example.com` | Tên miền production (cho Traefik) |
| `ACME_EMAIL` | `admin@example.com` | Email Let's Encrypt cho chứng chỉ SSL |
| `REDIS_PASSWORD` | `change-me-in-production` | Mật khẩu Redis cho production |
| `SESSION_COOKIE_NAMESPACE` | (trống) | Được container của console đọc. Chữ thường, chữ số và dấu gạch nối, tối đa 48 ký tự: cookie phiên trở thành `agenticos_<namespace>_access_token` và `agenticos_<namespace>_refresh_token`. Đặt giá trị khác nhau cho mỗi bản triển khai dùng chung hostname với bản khác trên cổng khác - trình duyệt phân biệt cookie theo host, không theo cổng, nên nếu không, đăng nhập vào bản này sẽ đăng xuất bạn khỏi bản kia. Đổi giá trị này sẽ đăng xuất mọi người khỏi console một lần. Phương án dự phòng cookie WebSocket của API chỉ đọc tên không có tiền tố; console xác thực socket bằng chính token, nên không bị ảnh hưởng |

## Danh sách kiểm tra production { #production-checklist }

!!! danger "Mỗi mục dưới đây đều đi kèm một giá trị mặc định sai trong production"

    Một bản triển khai truy cập được từ bất kỳ nơi nào khác phải đặt có chủ ý cả chín
    mục.

- [ ] `SECRET_KEY` — một khóa hex 64 ký tự duy nhất: `openssl rand -hex 32`
- [ ] `API_KEY` — một khóa duy nhất: `openssl rand -hex 32`
- [ ] `VAULT_MASTER_KEY` — một khóa duy nhất: `openssl rand -hex 32`. Cấu hình
      từ chối giá trị trống khi ngoài `local`/`development`
- [ ] `ENVIRONMENT` — `production`
- [ ] `DEBUG` — `false`
- [ ] `POSTGRES_PASSWORD` — một mật khẩu mạnh, duy nhất
- [ ] `REDIS_PASSWORD` — một mật khẩu mạnh
- [ ] `CORS_ORIGINS` — chỉ (các) tên miền frontend thực tế của bạn

Email cố ý **không** nằm trong danh sách này: một bản triển khai vẫn chạy khi thiếu nó.
Nhưng lời mời, đặt lại mật khẩu và thông báo đều lặng lẽ không được gửi cho đến khi
`SMTP_HOST` và phần còn lại của [Email (SMTP)](#email-smtp) trỏ tới một máy chủ thật —
nên bản triển khai nào bỏ qua nó thì phải bỏ qua một cách có ý thức.

## Chẩn đoán bản triển khai { #diagnostics }

`DIAGNOSTICS_ENABLED` mặc định là `true`, kể cả khi nâng cấp mà `.env` hiện có không
chứa nó. Đặt `DIAGNOSTICS_ENABLED=false` trong môi trường của backend và frontend rồi
khởi động lại các dịch vụ để tắt việc báo cáo. Trang cài đặt bản triển khai hiển thị
trạng thái và lần báo cáo thành công gần nhất; nó không có công tắc.

`DIAGNOSTICS_COLLECTOR_URL` là nguồn của bộ thu thập phía máy chủ;
`DIAGNOSTICS_PUBLIC_URL` là nguồn mà trình duyệt tới được, cũng được frontend đọc cho
Content Security Policy của nó. Cả hai mặc định là `https://analytics-agenticos.testapp.ovh`.
Với bộ thu thập chạy cục bộ được truy cập từ Docker Desktop, dùng
`http://host.docker.internal:8010` cho nguồn phía máy chủ và giữ nguồn công khai là
`http://localhost:8010`. Nguồn từ xa bắt buộc dùng HTTPS. Không đưa vào đường dẫn,
thông tin xác thực hay chuỗi truy vấn.

Worker bền vững hiện có gửi báo cáo hằng giờ. Seed Ed25519 của nó được vault niêm phong,
lưu trước lần gọi mạng đầu tiên, dùng chung giữa các bản sao và được `vault-rotate` bọc
lại. Thiếu bộ thu thập không chặn việc đăng nhập, trò chuyện hay khởi động worker. Báo
cáo chứa phiên bản, tình trạng cơ sở dữ liệu/worker, tình trạng Redis được ghi rõ là
không xác định, số lần run trong 30 ngày và số dự án/skill/tài liệu được tạo theo các
khoảng. Chỉ tên tính năng thuộc danh sách đóng mới rời khỏi bản triển khai. Lỗi là các
lần run thất bại, job chết và lần ingest thất bại được gộp nhóm trong giờ UTC trọn vẹn
liền trước, tối đa 1.000 mỗi loại. Ngoại lệ API dạng văn bản tự do không được xuất.

Hoạt động tiền cảnh trên web, desktop và di động dùng các xác nhận có chữ ký 60 giây
cho tài khoản đã xác thực. Một bí danh riêng cho từng hệ thống thay thế ID tài khoản.
Các cửa sổ đang hiển thị và được focus báo cáo sau khi có tương tác và tối đa năm phút
một lần; tab chạy nền hoặc nhàn rỗi không giữ người dùng ở trạng thái trực tuyến. Trình
duyệt gửi xác nhận trực tiếp mà không kèm cookie hay referrer, cho phép bộ thu thập gộp
nhóm gần đúng theo quốc gia/khu vực. Không gửi prompt, cuộc trò chuyện, tên tệp, tên tài
khoản, địa chỉ email, khóa provider hay thông điệp ngoại lệ nào.

[Bộ thu thập phân tích](https://github.com/vstorm-co/agenticos-analytics) đi kèm lưu
sự kiện thô trong bảy ngày và hoạt động bí danh hằng ngày cùng số liệu tổng hợp trong
90 ngày. Trực tuyến nghĩa là có hoạt động trong mười phút gần nhất; một hệ thống đang
hoạt động nghĩa là có liên lạc trong 24 giờ gần nhất. Không có liên lạc nghĩa là không
xác định, không phải sự cố đã được xác nhận. Mã của bộ thu thập không lưu địa chỉ IP hay
vị trí GPS; việc lưu giữ nhật ký truy cập của proxy là trách nhiệm của quản trị viên.
Dùng chế độ demo riêng của nó để xem trước bản đồ với dữ liệu tổng hợp; AgenticOS không
bao giờ tạo sẵn bản ghi chẩn đoán production.

## Cập nhật từ bảng quản trị { #updates-from-the-administration-panel }

Trang Deployment liên kết tới changelog của bản phát hành mới nhất và hiển thị trạng
thái chuẩn bị, lên lịch và khôi phục bản cập nhật. Cập nhật là tùy chọn phải chủ động
bật: cài trình trợ giúp trên máy chủ một lần trên một bản triển khai Compose một máy
Linux/systemd được hỗ trợ, rồi kết nối API và worker bằng overlay updater. Xem
[hướng dẫn thiết lập và khôi phục cho quản trị viên](https://github.com/vstorm-co/agenticos/tree/main/deploy/updater).

Bước chuẩn bị kiểm tra cấu hình và dung lượng đĩa, tải về và ghim các image đã phát
hành, và tạo một bản sao lưu sơ bộ mà không khởi động lại ứng dụng. Áp dụng ngay hoặc
lên lịch trong vòng bảy ngày. Trình trợ giúp tạm dừng tiếp nhận, chờ các lần run, job
và cuộc gọi đang diễn ra, dừng các thành phần ghi của ứng dụng, tạo bản sao lưu cuối
cùng của PostgreSQL/media/cấu hình, chạy migration và kiểm tra mức sẵn sàng trước khi
mở lại lưu lượng. Tiến trình được giữ qua các lần khởi động lại ứng dụng; bảng điều
khiển kết nối lại khi API hoạt động trở lại.

Một lỗi sau khi migration bắt đầu sẽ để chế độ bảo trì bật để quản trị viên khôi phục;
không có hạ cấp cơ sở dữ liệu tự động. Bản sao lưu nằm trên máy chủ cho đến khi quản trị
viên xóa chúng và không thay thế bản sao lưu ngoài máy chủ. Hãy thử khôi phục trên một
bản triển khai dùng một lần trước khi bật cập nhật cho production. Nhiều máy chủ, overlay
Compose tùy chỉnh và bộ lưu trữ bên ngoài thì dùng pipeline riêng của bạn:
`UPDATE_PIPELINE_URL` hiển thị liên kết HTTPS của nó mà không kích hoạt triển khai.

## Tài khoản gói thuê bao { #subscription-accounts }

Dịch vụ `subscription-gateway` chạy các lần đăng nhập gói thuê bao của chính người dùng
([Tài khoản gói thuê bao](models.md#subscription-accounts)). Nó dùng image backend với
`python -m app.subscription_gateway`, không công khai cổng nào và giữ các lần đăng nhập
trong volume `subscription_accounts`.

| Biến | Được đọc bởi | Ý nghĩa |
|---|---|---|
| `SUBSCRIPTION_GATEWAY_URL` | API, worker | Địa chỉ của gateway, `http://subscription-gateway:8400` trong compose. Không đặt thì tắt tài khoản gói thuê bao. |
| `SUBSCRIPTION_GATEWAY_TOKEN` | API, worker, gateway | Token dùng chung, ít nhất 32 ký tự. Gateway từ chối mọi request không có nó, và API từ chối khởi động nếu có URL mà không có token này. |
| `SUBSCRIPTION_GATEWAY_IDLE_SECONDS` | gateway | Thời gian tiến trình của một người được phép nhàn rỗi trước khi dừng. Mặc định 600. |
| `SUBSCRIPTION_GATEWAY_MAX_PROCESSES` | gateway | Số tiến trình của người dùng được chạy cùng lúc. Mặc định 64; vượt quá thì tiến trình nhàn rỗi ít được dùng gần đây nhất bị dừng. |

Token được tạo sẵn cho bạn. `make dev` và `scripts/deploy.sh` mỗi lệnh ghi một
`SUBSCRIPTION_GATEWAY_TOKEN` ngẫu nhiên vào `backend/.env` ở lần chạy đầu tiên và giữ
nguyên sau đó; `make dev` truyền nó cho `docker-compose.yml`. Để tự chọn token, hãy ghi
nó vào đó trước (`openssl rand -hex 32`).

Trong `docker-compose-prod.yml` và `docker-compose-dev.yml`, dịch vụ nằm trong profile
`subscriptions`. `scripts/deploy.sh` và updater trên máy chủ bật profile đó và đặt
`SUBSCRIPTION_GATEWAY_URL` mỗi khi `backend/.env` có token, nên máy chủ chạy gateway
theo mặc định. Để tắt nó, để trống dòng đó trong `backend/.env`:
`SUBSCRIPTION_GATEWAY_TOKEN=`.

`docker-compose.yml` khởi động riêng lẻ, không có bản clone, sẽ dùng một token cục bộ cố
định. Hãy đặt `SUBSCRIPTION_GATEWAY_TOKEN` riêng trong `.env` cho mọi bản triển khai như
vậy mà người khác truy cập được.

## GitHub Copilot OAuth { #github-copilot-oauth }

Đặt `GITHUB_COPILOT_OAUTH_CLIENT_ID` (mặc định để trống) thành client ID của GitHub OAuth App riêng của bản triển khai và bật device flow trong ứng dụng đó. Không có nó, việc đăng nhập Copilot cá nhân bị từ chối. Cài đặt này tách biệt với thông tin xác thực của GitHub Models và connector GitHub. Ủy quyền GitHub không xác lập quyền sử dụng Copilot; bước kiểm tra model trò chuyện theo từng tài khoản cũng phải đạt. Quyền GitHub App có thời hạn và gateway Enterprise tùy chỉnh không được hỗ trợ. Xem [Tài khoản Copilot](models.md#github-copilot-accounts).
