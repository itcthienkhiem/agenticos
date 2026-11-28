---
source_sha: "ae26ea67fe6f"
---

# MCP — những công cụ không ai ở đây phải tự viết { #mcp-the-tools-nobody-here-has-to-write }

Các server [Model Context Protocol](https://modelcontextprotocol.io) là câu trả lời
của nền tảng này cho vấn đề "không thể viết connector cho mọi thứ".

Một tổ chức trỏ tới một server, các công cụ của server xuất hiện trong Builder, và
phía chúng tôi không phải sửa dòng code nào.

Mọi thứ trong [danh mục capability](reference/capabilities.md) là code do chúng tôi
viết và giữ ở mức bao phủ 100%. Mọi thứ ở trang này là một URL do ai đó dán vào.

!!! info "Hai thứ này không thay thế nhau"

    **Capability** là hình thức phù hợp cho những gì nền tảng phải bảo đảm
    — một bộ chặn budget, một sandbox, việc truy xuất có trích dẫn nguồn.

    **MCP** là hình thức phù hợp cho hàng chục sản phẩm SaaS mà một công ty tình cờ
    dùng, nơi điều duy nhất cần bảo đảm là "các công cụ đúng là những công cụ mà
    nhà cung cấp đã công bố".

## Một kết nối { #a-connection }

Một hàng trỏ tới một server từ xa. Giao thức truyền — streamable HTTP hoặc
server-sent events — được suy ra từ URL, nên một server chỉ hỗ trợ SSE như
Atlassian vẫn chạy song song với một server streamable-HTTP mà không cần cấu hình gì.

|  |  |
| --- | --- |
| `name` | Cũng là tiền tố của công cụ. Xem [Trùng tên](#name-collisions) |
| `url` | Được kiểm tra chống SSRF trước khi chúng tôi gửi bất kỳ yêu cầu nào tới đó |
| `auth_token` | Được niêm phong trong [vault](secrets.md), không endpoint nào trả về |
| `allowed_tools` | Một danh sách cho phép, hoặc null nghĩa là "mọi thứ server cung cấp". Một liên kết thu hẹp bên trong danh sách đó — xem bên dưới |
| `is_enabled` | Tắt mà không mất thông tin xác thực |
| `include_instructions` | Thêm chỉ dẫn `initialize` của chính server vào chỉ dẫn của agent. Mặc định tắt - đó là văn bản của người vận hành server, nhưng được đọc như thể của chính agent - và được bật trong hộp thoại Sửa của kết nối |
| `last_status` | Lần thăm dò gần nhất phát hiện gì, và vào lúc nào |

!!! warning "Một địa chỉ mà bản triển khai này không được phép truy cập sẽ bị từ chối, và lời từ chối nói rõ điều đó"

    Một URL phân giải ra địa chỉ loopback, riêng tư, link-local hoặc shared-CGNAT,
    một URL không phân giải được, một URL chứa thông tin xác thực trong phần
    userinfo, một URL dùng scheme khác `http`/`https`, hoặc một URL đơn giản là
    sai định dạng, đều nhận về **400** chỉ ra `url` là trường có lỗi — khi tạo,
    khi sửa và khi bắt đầu luồng OAuth, với cả kết nối cá nhân lẫn kết nối toàn tổ
    chức.

    Ngoài ra, lời từ chối chỉ nêu **host**, không bao giờ nêu URL: một URL có thể
    mang khóa trong chuỗi truy vấn, và câu giải thích lý do từ chối là câu được viết
    trong repository này, chứ không phải thông báo mà bộ phân tích URL đưa ra về văn
    bản bạn gửi.

    Trước đây đó là lỗi 500 không có chi tiết và một traceback trong log, trông như
    nền tảng bị hỏng chứ không phải một địa chỉ cần sửa
    ([#861](https://github.com/vstorm-co/agenticos/issues/861)) — tự host và dán
    một URL `localhost` là trường hợp thông thường, không phải trường hợp hiếm gặp.

    Người vận hành có thể cho phép một kết nối truy cập một server trong mạng của
    chính bản triển khai, như một service trong compose hoặc một server trên VPN
    hay tailnet. Để làm vậy, liệt kê host đó trong
    [`OUTBOUND_PRIVATE_ALLOWLIST`](configuration.md#project-settings): một host
    chính xác, một hậu tố có dấu chấm đầu như `.corp.example` (không khớp với chính
    `corp.example`), một địa chỉ IP hoặc một dải CIDR như `10.1.2.0/24`. Cài đặt
    này cũng áp dụng cho bước HTTP của quy trình, connector và A2A.
    `MCP_ALLOWED_HOSTS` nhận cùng các dạng nhưng chỉ áp dụng cho MCP, vì vậy hãy
    dùng nó khi không thành phần nào khác được truy cập host đó. Một host trong danh
    sách được phép phân giải ra địa chỉ riêng tư, nhưng các kết quả loopback,
    link-local và metadata vẫn bị từ chối, và một tên trong danh sách chưa phân giải
    được vẫn có thể được lưu. URL vẫn phải dùng `http` hoặc `https`.

    Mọi người cũng có thể đăng nhập bằng OAuth vào một server trong danh sách. Một
    server như vậy thường tự chạy phần đăng nhập, nên các yêu cầu discovery, đăng ký
    client và token của nó có thể tới các host trong danh sách, và không tới địa chỉ
    riêng tư nào khác. Mỗi yêu cầu vẫn được ghim vào địa chỉ mà nó đã được kiểm tra,
    và một tên trong danh sách mà trả về địa chỉ loopback, link-local hoặc metadata
    của cloud sẽ bị từ chối. Danh sách chỉ áp dụng cho chuỗi bắt đầu từ một host
    trong danh sách: phần đăng nhập của một server công khai không bao giờ tới một
    host trong danh sách, kể cả khi metadata của nó nêu tên host đó.

    Khi đó mọi tài khoản trên bản triển khai đều truy cập được mọi cổng trên host
    đó. Vì vậy chỉ liệt kê server có kiểm tra token, và không bao giờ liệt kê
    `localhost` hay một service của chính stack này, như `app`, `db` hoặc `redis`.
    Danh sách được đọc khi lưu một kết nối và ở mỗi lần đăng nhập và làm mới token.
    Gỡ một host không ngắt một kết nối đã lưu, nhưng một kết nối OAuth tới host đó
    sẽ ngừng gia hạn token.

    Không thể kết nối một server chỉ hỗ trợ stdio, vì một kết nối là một URL. Hãy
    chạy một cầu nối stdio-sang-Streamable-HTTP trong mạng riêng, liệt kê host của
    cầu nối, và kết nối tới đó. Bản thân cầu nối phải kiểm tra token, vì mọi tài
    khoản đều truy cập được nó.

### Cá nhân hay toàn tổ chức { #personal-or-organization-wide }

Có hai loại, và sự khác biệt chính là mục đích. Hộp thoại kết nối hỏi điều này bằng
một lựa chọn với lời lẽ đơn giản: **Một tài khoản dùng chung** - thiết lập một lần,
thường do quản trị viên dùng tài khoản dịch vụ, và được mọi agent dùng - hoặc
**Tài khoản của tôi**, được bạn dùng và được các agent thiết lập để hành động thay
từng người dùng. Một server trong danh mục mà mọi người đăng nhập vào (Notion,
Linear, Gmail) sẽ gợi ý tài khoản riêng của từng người; server nhận khóa sẽ gợi ý tài
khoản dùng chung.

**Cá nhân** (Server MCP → Bạn) thuộc phạm vi một thành viên và được trợ lý của chính
người đó dùng, cũng như được một agent liên kết với tài khoản riêng của từng người
dùng khi chính họ đang trò chuyện với agent đó.

Thông tin xác thực của nó được niêm phong cho _thành viên_, không cho một tổ chức —
một kết nối cá nhân không thuộc tổ chức nào, và chủ sở hữu của nó có thể thuộc
nhiều tổ chức, nên nếu gắn nó với tổ chức đang hoạt động lúc họ thêm vào thì token
sẽ không đọc được ngay khi họ chuyển tổ chức.

**Tổ chức** thuộc phạm vi tổ chức, yêu cầu quyền `mcp:manage`, và là loại duy nhất
mà spec của một agent đã xuất bản được phép nêu _theo id_.

Một server của tổ chức có thể thuộc về một phòng ban. Dưới mục **Ai có thể dùng**,
hộp thoại kết nối đưa ra **Mọi người**, là mặc định, hoặc **Một số người**, tìm bằng
cách gõ tên; khi đó server là riêng tư và được chia sẻ với từng người ở mức `use`.
Họ và người đã kết nối nó nhìn thấy và liên kết được nó; chủ sở hữu và quản trị viên
nhìn thấy mọi server. Nút **Ai có thể dùng** của server cho phép đổi điều này sau.
Một agent đã liên kết với nó vẫn tiếp tục hoạt động cho mọi người được phép chạy
agent: lựa chọn này quyết định ai được chọn server, không quyết định ai được trả lời
thông qua nó, nên Builder đánh dấu nó dưới mục
[tri thức của agent đến từ đâu](departments.md#where-an-agents-knowledge-comes-from).

Một agent đã xuất bản mà truy cập các công cụ khác nhau tùy theo phiên của ai đã xây
dựng nó thì không thể được rà soát hay suy xét, và đó chính là toàn bộ lý do của hạn
chế này. Một kết nối cá nhân vẫn tới được agent, theo một cách: một liên kết với
[tài khoản riêng của từng người](#whose-account-a-binding-speaks-through) nêu tên
dịch vụ, và người đang trò chuyện với agent cung cấp kết nối riêng của họ tới dịch
vụ đó.

```
GET  /api/v1/me/mcp-connections     personal
GET  /api/v1/mcp-connections        organization, requires mcp:manage; each server
                                    narrowed to groups only for them
GET  /api/v1/workflows/{id}/mcp-connections   the servers a step of this workflow may
                                    bind - for whoever may edit it (role or grant); name,
                                    tools, no URL or credential
POST /api/v1/mcp-connections/{id}/test   probe it, list its tools, store the status
GET  /api/v1/mcp-connections/{id}/sharing   who it is narrowed to, and the same
                                            grant routes as an agent's
```

### Hai cái tên, và chúng trả lời hai câu hỏi khác nhau { #two-names-and-they-answer-different-questions }

Một kết nối có một **tên** và một **tiền tố công cụ**, và chỉ cái thứ hai bị ràng
buộc. Tiền tố gồm chữ thường, chữ số và dấu gạch ngang, duy nhất trong các server
của tổ chức, vì đó là những gì tên công cụ có thể chứa và là thứ model đọc trước khi
gọi công cụ. Tên là văn bản tự do, không bắt buộc, và là thứ con người nhìn thấy.

Sự phân biệt này có giá trị ngay khi một tổ chức kết nối một dịch vụ hai lần. Hai
tài khoản Notion phải là `notion` và `notion-2`, và không cái nào cho biết mỗi cái
truy cập workspace nào; `Marketing workspace` và `Engineering handbook` thì cho
biết.

!!! info "Tiền tố không bao giờ biến mất"

    Ở bất cứ đâu hiển thị tên, tiền tố đều được hiển thị bên cạnh. Các lần gọi công
    cụ của một run được ghi lại theo tiền tố, nên nếu tên thay thế tiền tố thì câu
    hỏi "vì sao lại có lần gọi `notion-2_search` này" sẽ không thể trả lời được từ
    trang nêu tên tài khoản. Xóa tên đi thì kết nối lại hiển thị bằng tiền tố, đúng
    như trước khi bạn đặt tên.

Một spec nêu các kết nối của tổ chức trong `mcp_servers`, mỗi liên kết một mục. Xóa
một kết nối mà agent vẫn còn nêu sẽ khiến agent mất server đó, chứ không làm hỏng
run.

### Công cụ nào, và ai quyết định { #which-tools-and-who-decides }

Hai danh sách cho phép, và không cái nào ghi đè cái kia.

**Trên kết nối**, `allowed_tools` là quyết định của một quản trị viên cho tất cả
những gì liên kết với nó — những công cụ mà tổ chức này chấp nhận truy cập trên
server đó. **Trên liên kết**, nó thu hẹp bên trong phạm vi đó, theo từng agent. Nhờ
vậy một server có thể phục vụ một agent chỉ đọc và một agent có quyền sửa mà không
phải kết nối hai lần.

Hai danh sách được lấy giao nhau lúc chạy. Một agent không thể truy cập công cụ mà
kết nối loại trừ, kể cả công cụ bị loại trừ sau khi agent đã được xuất bản — liên
kết mất công cụ đó chứ agent không mất cả server. Null ở bất kỳ phía nào nghĩa là
phía đó không thu hẹp, nên một liên kết không nêu gì sẽ nhận mọi thứ kết nối cho
phép, đúng như mọi liên kết trước khi tính năng này có.

Vì vậy null của một liên kết cũng nhận mọi công cụ mà server có thêm về sau. Trong
Builder, **Thêm các công cụ server có thêm về sau** cho biết liên kết thuộc loại nào:
bật thì là null; tắt thì liệt kê các công cụ hiện có và một công cụ được thêm sau sẽ
nằm ngoài. Chọn lại mọi công cụ sau khi đã thu hẹp sẽ cho danh sách hiện tại, không
bao giờ là null, và công tắc chỉ bật khi mọi công cụ được chọn - một liên kết không
thể nói "những công cụ này, và bất cứ thứ gì có thêm".

Builder liệt kê công cụ của một server từ **lần thăm dò thành công gần nhất**, được
ghi trên kết nối. Thăm dò là gọi ra một bên thứ ba và yêu cầu quyền
`connections:manage`; người soạn agent có `agents:edit` và cần danh sách để chọn,
nên danh sách được đọc ra chứ không phải lấy mới.

Một kết nối chưa từng được thăm dò thì không có danh mục công cụ để đưa ra, và bộ
chọn nói rõ điều đó và trỏ tới trang server, là nơi kiểm tra kết nối. Một liên kết
đã nêu công cụ thì hiển thị những công cụ đó, để thứ nó đang liên kết vẫn nhìn thấy
được và vẫn có thể thu hẹp.

Với [Tool search](reference/capabilities.md#tool-search), các công cụ MCP đủ điều
kiện bị ẩn cho tới khi agent tìm kiếm chúng. Cài đặt của nó cho phép hoãn công cụ
MCP, công cụ capability hoặc cả hai, và giữ một số namespace server hoặc công cụ cụ
thể hiển thị ngay từ yêu cầu đầu tiên. Các ngoại lệ này chỉ thay đổi thời điểm
schema của công cụ được hiển thị; danh sách cho phép của kết nối và của liên kết vẫn
quyết định công cụ có khả dụng hay không.

Các mẫu AgenticOS và Architect mới cũng hoãn công cụ capability, giữ công cụ hỏi đáp
và công cụ sandbox hiển thị ngay, và dùng tìm kiếm BM25 cục bộ với tối đa năm kết
quả. Các agent đã xuất bản hiện có giữ nguyên cấu hình; hãy cập nhật cài đặt Tool
search của chúng để áp dụng các mặc định này. Tool search không gỡ chỉ dẫn hay lịch
sử cuộc trò chuyện, và tổng token đầu vào cộng dồn mọi yêu cầu gửi tới model.

Khả năng dùng trình duyệt còn phụ thuộc trạng thái tab thực tế: mở, đọc và liệt kê
tab luôn khả dụng để bắt đầu hoặc khôi phục phiên. Đóng hoặc chuyển tab cần một tab
đang mở; thao tác trên trang cần một tab đang hoạt động. Tìm kiếm không thể làm lộ
ra một thao tác không khả dụng ở trạng thái hiện tại. Thay đổi về tính khả dụng có
thể ảnh hưởng tới prompt caching của provider, nên chỉ riêng việc có ít schema công
cụ hơn không chứng minh chi phí thấp hơn.

### Lần gọi nào phải chờ con người { #which-calls-wait-for-a-person }

Với một server bên ngoài, `approval: none` cho phép các lần gọi chạy, `writes` hỏi
trước các công cụ không có `readOnlyHint: true`, và `all` hỏi cả trước các thao tác
đọc. Server cung cấp gợi ý đó; hãy dùng `all` khi bạn không tin cách phân loại của
nó. Một MCP client bên ngoài, như Claude Code, áp dụng cài đặt xác nhận của riêng nó.

Liên kết nền tảng áp dụng tối thiểu mức `writes`. Các mặc định tin cậy của nó cho
phép các thao tác đọc được ủy quyền, việc chuẩn bị bản nháp, các thay đổi thông
thường với công việc và bản ghi bảng, kho tri thức trống, dự án, cuộc trò chuyện,
Skill, tệp Ngữ cảnh và test case của dataset chạy mà không cần xác nhận. Các thao
tác ghi vẫn công bố `readOnlyHint: false`; điều này thay đổi việc phê duyệt, không
thay đổi quyền hay tác động phụ. `prepare_solution` chuẩn bị một kế hoạch; cài đặt
kế hoạch đó bằng `install_solution` vẫn yêu cầu xác nhận.

Thao tác ghi công việc vẫn hỏi khi nó có thể bắt đầu hoặc lên lịch lại việc của
agent: một công việc đang hoạt động có agent được giao và bước tiếp theo là Agent.
Các công việc của người, đã hoàn tất, đã hủy, bị chặn và đang chờ không bị áp mức
sàn đó. Các cập nhật bản ghi chung trên bảng công việc dùng cùng cách kiểm tra và
thao tác thay đổi vẫn yêu cầu revision đã đọc. Một lệnh upsert trên bảng công việc
sẽ hỏi trừ khi giá trị của nó chọn rõ Person hoặc một trạng thái kết thúc/đang chờ,
vì nó có thể tạo lại một bản ghi vừa bị xóa đồng thời. Các thao tác ghi bảng thông
thường không hỏi lại chỉ vì một tự động hóa đã được duyệt đang lắng nghe chúng.

Mọi cập nhật schema, thao tác xóa, xuất bản, đổi phiên bản đang hoạt động, thăng
cấp, liên kết Ứng dụng công khai, xử lý mục Hộp thư đến, thực thi hoặc thao tác có
tính phí đều yêu cầu một câu trả lời mới. Điều này bao gồm kiểm thử, đánh giá và các
bước cải thiện, nạp/đồng bộ, kiểm tra kết nối, định nghĩa tự động hóa và chạy ngay
tác vụ định kỳ, môi trường của agent, thay đổi hồ sơ/model/embedding, lời mời và cài
đặt quản trị/chủ động. Duyệt tất cả, quyết định đã ghi nhớ và sự đồng ý thường trực
cho tác vụ định kỳ không thể miễn các mức sàn này. Các tùy chọn ngôn ngữ và giao
diện chỉ dành cho bản thân vẫn không bị chặn.

Trong Builder, dùng nút khiên hoặc điều khiển nhóm của từng công cụ để yêu cầu phê
duyệt cho một thao tác vốn không cần mặc định. `tool_approval`, với khóa là tên công
cụ gốc của server, lưu các lựa chọn này: `required` sẽ hỏi và `never` miễn cổng
thông thường của liên kết. Một liên kết đặt `all` sẽ hỏi với mọi thao tác vốn chạy
mặc định, kể cả thao tác đọc; các mức sàn thực thi bắt buộc và có điều kiện vẫn thắng
`never`. Một nhóm hỗn hợp hiển thị **Theo từng công cụ**. Công cụ mới phát hiện tuân
theo chính sách của liên kết; các thao tác ghi chưa rõ của nền tảng sẽ thận trọng
hỏi cho tới khi được phân loại rõ.

Các quy tắc này cũng áp dụng cho run của kênh và hành động của tác vụ định kỳ. Chúng
không cấp danh tính đã liên kết, kết nối, quyền truy cập tài nguyên hay OAuth scope
rộng hơn. Chỉ danh mục nội tiến trình tin cậy của nền tảng mới cung cấp các ngoại lệ
không cần phê duyệt mặc định; một server từ xa không thể có được chúng bằng cách
công bố metadata tương ứng.

### Liên kết nói chuyện qua tài khoản của ai { #whose-account-a-binding-speaks-through }

Một liên kết thuộc một trong hai loại, và Builder hỏi loại nào trong phần cài đặt của
server, nơi cũng liệt kê các tài khoản của chính bạn trên dịch vụ đó.

**Tài khoản của tổ chức** (`account: organization`) nêu một trong các kết nối của tổ
chức và trả lời cho mọi người, trên mọi bề mặt. Đây là mặc định và là cách trả lời
mà agent được rà soát theo.

**Tài khoản riêng của từng người** (`account: personal`) thay vào đó nêu dịch vụ
trong danh mục — `catalog_key: notion` — và không nêu kết nối nào. Ai trò chuyện với
agent thì kết nối Notion của chính họ, trong Server MCP → Bạn, và agent làm việc với
Notion dưới danh nghĩa họ: trên trang tổng quan, trong tin nhắn trực tiếp và trong
kênh đều như nhau. Nhật ký kiểm toán ở Notion khi đó cho biết ai đã làm gì, điều mà
một tài khoản dịch vụ dùng chung không bao giờ làm được.

Tài khoản là của người viết _tin nhắn này_, không bao giờ là của luồng hội thoại.
Ania hỏi trong `#ops` và nhận câu trả lời từ Notion của cô ấy; Bartek hỏi cùng câu
đó trong cùng luồng và nhận câu trả lời từ Notion của anh ấy, hoặc được nhắc kết nối
một tài khoản. Một luồng hội thoại không phải ranh giới mà thông tin xác thực của bất
kỳ ai được phép vượt qua — nếu người đầu tiên kết nối được trả lời thay cho mọi người
sau họ, thì liên kết một Notion trong kênh sẽ là trao nó cho cả kênh.

!!! info "Khi không có ai đang trò chuyện, công cụ không có mặt — và agent nói rõ điều đó"

    Một khóa API không có [ủy quyền MCP cá nhân tường minh](api.md#explicit-personal-mcp-delegation), widget nhúng, một lịch, một trình kích hoạt và một người gửi trong kênh
    chưa liên kết tài khoản chat của mình đều không có tài khoản nào để làm việc
    thông qua. Run tiếp tục mà không có server đó, mọi liên kết khác vẫn nguyên vẹn,
    và một dòng được thêm vào chỉ dẫn của nó cho biết dịch vụ nào thiếu và vì sao —
    nên khi ai đó yêu cầu Notion, agent trả lời bằng đường dẫn để kết nối
    (`/mcp-servers?connect=notion`), hoặc bằng "hãy gửi `/link` cho bot này trước"
    khi thứ còn thiếu là tài khoản chat.

    Phần trò chuyện trên trang tổng quan hỏi khi agent cần dịch vụ, không hỏi trước.
    Một dịch vụ mà người đó chưa kết nối hoặc phải ủy quyền lại sẽ được đưa cho model
    dưới dạng `connect_account`: khi một câu hỏi cần Notion, run tạm dừng ở một thẻ
    có nút kết nối, và khi tài khoản đã được kết nối, chính run đó tiếp tục với các
    công cụ Notion. Nếu bỏ qua, run tiếp tục mà không có chúng. Các điều khiển của
    phần trò chuyện cũng liệt kê các dịch vụ cá nhân của agent cùng trạng thái, để
    thành viên mới thấy cần kết nối gì trước khi hỏi. Xem
    [trang console](console.md#chat).

Tiền tố công cụ của một liên kết cá nhân là khóa trong danh mục, bất kể mỗi người đặt
tên kết nối của mình là gì, nên agent hiển thị `notion_search` cho mọi người.
`allowed_tools` trên liên kết là mức trần của quản trị viên; kết nối riêng của người
đó có thể thu hẹp thêm, và hai danh sách được lấy giao nhau.

!!! warning "Ba điều mà thao tác xuất bản từ chối"

    Một liên kết cá nhân tới một khóa mà danh mục không có — không kết nối nào của
    thành viên có thể khớp với nó. Hai liên kết cá nhân tới cùng một dịch vụ — cùng
    các công cụ hai lần dưới một tên. Và một liên kết cá nhân có khóa trùng với tên
    của một kết nối tổ chức được liên kết với cùng agent, điều sẽ đặt hai server dưới
    một tiền tố; Pydantic AI từ chối tên công cụ trùng lặp và lượt đó bị hủy.

!!! note "Một xung đột lọt tới run sẽ bị thu hẹp, không bị mất"

    Xuất bản là một thời điểm và tên của kết nối có thể sửa sau đó, nên một agent
    được xuất bản trước khi có kiểm tra này, hoặc một agent có kết nối bị đổi sang
    tên gây xung đột, vẫn có thể tới một run với hai server dưới một tiền tố. Run đó
    giữ server đầu tiên trả lời lần thăm dò, bỏ các server còn lại, và cho model biết
    server nào không khả dụng trong lượt này - và, khi cả hai cùng một tên, liên kết
    nào đang được dùng - thay vì để mất nó vào một dòng log không ai đọc. Cách khắc
    phục của người soạn là đổi tên một trong hai kết nối.

Một agent có thể liên kết một dịch vụ theo cả hai cách - Notion sổ tay của tổ chức
_và_ Notion riêng của từng người - miễn là kết nối của tổ chức không được đặt tên
theo khóa trong danh mục, vốn là tiền tố mà tài khoản riêng của từng người dùng.

### Nhiều tài khoản trên một server { #several-accounts-of-one-server }

Một agent có thể đọc hộp thư của công ty và `info@` cùng lúc. Một người có nhiều tài
khoản riêng trên một dịch vụ sẽ được truy cập qua **tất cả các tài khoản đó**: tài
khoản họ đánh dấu là tài khoản chính trong Server MCP → Bạn (nếu không thì tài khoản
họ kết nối đầu tiên) giữ tiền tố gốc, `outlook_send`, và mỗi tài khoản khác thêm nhãn
của nó, `outlook_info_send` (hai nhãn đọc giống nhau khi thành tên công cụ, `Sales US`
và `Sales-US`, được phân biệt bằng id ngắn của tài khoản ở nhãn thứ hai). Đó là những
tài khoản nào là lựa chọn của người đó, thể hiện qua những gì họ kết nối - liên kết
không thu hẹp điều này.

Các tài khoản của tổ chức cũng được liên kết song song theo cùng cách: mỗi kết nối
của tổ chức tới một server là một liên kết riêng dưới tên riêng, với công cụ riêng.
Trong Builder, phần cài đặt của server liệt kê các tài khoản đã liên kết cùng nút
**Thêm tài khoản khác**. Dưới mục **Công cụ**, chọn tài khoản mà bạn muốn sửa công cụ
và phê duyệt. Thao tác sửa đó không thay đổi các tài khoản khác. Ở bất cứ đâu một run
truy cập một dịch vụ qua nhiều hơn một tài khoản, một dòng trong chỉ dẫn của run nêu
từng tài khoản bên cạnh tiền tố của nó và yêu cầu model hỏi lại khi chưa rõ người
dùng muốn nói tài khoản nào.

Tài khoản thứ hai trên một dịch vụ phải được đặt tên: nhãn của nó là thứ phân biệt
hai tài khoản trong mọi bộ chọn và mọi phê duyệt, nên biểu mẫu yêu cầu nhãn trước khi
kết nối, và API từ chối tài khoản thứ hai chưa đặt tên ở trường `label`.

Khi đó phê duyệt cho biết tài khoản nào đang hành động. Một lần gọi qua một kết nối
có nhãn, hoặc qua một trong nhiều tài khoản trên một dịch vụ, mang theo tên của tài
khoản đó: phần trò chuyện, Hoạt động và trang tổng quan hiển thị nó bên cạnh hành
động, một tin nhắn Slack hoặc Telegram hỏi "để _gửi trong Gmail_ với tư cách _Work_",
và email phê duyệt liệt kê nó sau tên công cụ. Một tài khoản duy nhất không có nhãn
thì không có gì để phân biệt, nên không thêm gì cả.

Hộp thoại Công cụ của kết nối chỉ hiển thị **chỉ đọc** khi có `readOnlyHint: true` tường minh, **có thể thay đổi dữ liệu** khi có giá trị false tường minh, và **chưa khai báo** khi không có annotation hoặc một lần thăm dò cũ hơn không ghi lại nó. Chính sách `writes` xử lý thận trọng khi thiếu metadata; điều đó không chứng minh công cụ có ghi. Hãy kiểm tra lại một kết nối cũ để làm mới các khai báo của nó. Cách phân loại này tách biệt với việc các đánh giá cô lập có tin các gợi ý của server hay không.

## Xác thực { #authentication }

Có ba chế độ, và đó là điều duy nhất thực sự khác nhau giữa các server.

=== "Không có"

    Phần lớn là các server tài liệu công khai — server tài liệu của Cloudflare hoàn
    toàn không cần thông tin xác thực.

=== "Token"

    Một bearer token được dán một lần và được niêm phong.

    Mỗi mục trong danh mục có gợi ý riêng về nơi lấy token, vì hướng dẫn chung chung
    là lý do chính khiến việc thiết lập token thất bại.

    `PATCH` với `auth_token: ""` sẽ xóa token.

=== "OAuth 2.1"

    Phần lớn server dành cho doanh nghiệp — Notion, Linear, Atlassian, Asana — trả về
    `401` với header `WWW-Authenticate` trỏ tới metadata protected-resource theo
    RFC 9728, và luồng bắt đầu từ đó.

    1. **Khám phá** — thăm dò server, xác định authorization server của nó, lấy
       metadata RFC 8414.
    2. **Đăng ký** — đăng ký client động theo RFC 7591. AgenticOS đăng ký một public
       PKCE client nếu authorization server công bố `none` và không hỗ trợ
       `client_secret_post`. Một server không công bố endpoint đăng ký nào — HubSpot
       là một ví dụ — sẽ từ chối ở bước này, và cách duy nhất để vượt qua là một
       client do bạn tự đăng ký ở nhà cung cấp: hộp thoại kết nối nhận client ID của
       nó và, nếu cần, secret của nó trong mục *Client của riêng bạn*. Hãy đăng ký
       redirect URL được hiển thị đúng y như hiển thị.
    3. **Đồng ý** — một authorization URL PKCE có `state` và một resource indicator
       theo RFC 8707; trình duyệt được chuyển tới đó.
    4. **Trao đổi** — callback đổi code lấy token, rồi chuyển trình duyệt về trang
       Server MCP, nơi cho biết thao tác có thành công hay không. Đó là nơi duy nhất
       có thể báo kết quả: người dùng đang nhìn một trang mà họ không tự điều hướng
       tới.
    5. **Làm mới** — khi access token hết hạn.

```mermaid
sequenceDiagram
    participant O as An operator
    participant P as AgenticOS
    participant S as The MCP server
    participant A as Its authorization server
    P->>S: connect
    S-->>P: 401 + WWW-Authenticate (RFC 9728)
    P->>S: fetch protected-resource metadata
    P->>A: fetch RFC 8414 metadata, then register (RFC 7591)
    P-->>O: a PKCE consent URL
    O->>A: consents in a browser
    A-->>P: callback with the code
    P->>A: exchange for tokens, refresh later
    P-->>O: back to the MCP servers page, with the outcome
```

### Mọi URL trong luồng đó đều được kiểm tra, không chỉ URL bạn gõ { #every-url-in-that-flow-is-checked-not-just-the-one-you-typed }

!!! danger "Khám phá nghĩa là server từ xa chọn phần lớn các địa chỉ mà chúng tôi gọi tới"

    Trước đây chỉ cần kết nối một server độc hại là đủ: một tên miền có thể trả về
    một địa chỉ công khai cho bước kiểm tra và một địa chỉ riêng tư cho yêu cầu ngay
    sau đó ([#860](https://github.com/vstorm-co/agenticos/issues/860)).

    Giờ đây địa chỉ đã qua kiểm tra chính là địa chỉ được kết nối tới.

Yêu cầu được gửi tới IP đã phân giải, với host gốc trong header `Host` và trong TLS
SNI, nên chứng chỉ vẫn được xác minh theo tên và không có gì phân giải tên đó lần
thứ hai.

Nửa sau đó ở đây quan trọng hơn bất cứ chỗ nào khác trong sản phẩm. Địa chỉ người
vận hành gõ vào chỉ là chặng đầu — authorization server, token endpoint, endpoint
đăng ký và mọi lần chuyển hướng sau đó đều do chính tài liệu khám phá của server từ
xa chỉ định. Không ai trong tổ chức của bạn phải là kẻ tấn công.

Chuyển hướng được đi theo từng chặng một, tối đa năm chặng, mỗi chặng có kiểm tra
riêng. Một `302` tới host mới được phân giải lại, không được tin sẵn.

Khi một tên trả về nhiều địa chỉ, mọi địa chỉ đều được kiểm tra và giữ lại, và nếu
một địa chỉ từ chối kết nối thì chuyển sang địa chỉ tiếp theo — đúng như một client
thông thường nhận được từ resolver, mà không phải hỏi DNS lần thứ hai. Một tên trả về
một địa chỉ công khai và một địa chỉ riêng tư sẽ bị từ chối **toàn bộ** chứ không bị
thu hẹp về nửa công khai.

Còn hai ngoại lệ, cả hai đều hẹp và đều có chủ đích:

- **Consent URL** được kiểm tra rồi giao cho trình duyệt của một người, và trình
  duyệt tự phân giải nó. Không có gì để ghim.
- **URL của chính kết nối** được kiểm tra khi lưu và được phân giải lại khi một agent
  chạy — do người vận hành gõ vào, nên muốn đổi hướng nó thì phải là người vận hành.
  Một host trong danh sách (`OUTBOUND_PRIVATE_ALLOWLIST` hoặc `MCP_ALLOWED_HOSTS`)
  cũng được phân giải và mọi kết quả đều được kiểm tra: một kết quả riêng tư chỉ được
  chấp nhận với host mà danh sách cho phép, kết quả loopback hoặc metadata thì không
  bao giờ, và một host được liệt kê theo tên nhưng chưa phân giải được vẫn có thể
  được lưu. Các yêu cầu OAuth của một kết nối có host nằm trong danh sách có thể tới
  các host trong danh sách, và được ghim như mọi chặng khác.

Không có gì do _model_ chọn đi tới bước kiểm tra này, và cũng không nên: một URL do
agent chọn cần dùng `safe_download` của Pydantic AI.

!!! info "Sau một egress proxy, proxy là bên thực hiện kết nối"

    `HTTP_PROXY` và `HTTPS_PROXY` được tôn trọng, vì nếu không, một bản triển khai
    bắt buộc dùng egress proxy sẽ mất hoàn toàn MCP OAuth — và bản thân proxy đó đã
    là một biện pháp kiểm soát lưu lượng ra.

    Trên đường đi đó, địa chỉ đã ghim là địa chỉ mà proxy được *yêu cầu* truy cập
    (`CONNECT 93.184.216.34:443`, hoặc một dòng yêu cầu dạng tuyệt đối với HTTP
    thường) chứ không phải địa chỉ mà tiến trình này kết nối tới, nên sự bảo đảm dừng
    lại ở proxy. TLS vẫn là đầu-cuối, nên chứng chỉ vẫn được xác minh theo tên gốc.

    Một policy proxy từ chối địa chỉ trần sẽ từ chối các yêu cầu này; dòng log được
    ghi khi có cấu hình proxy là để lỗi đó đọc hiểu được.

### Khi một bước thất bại { #when-a-step-fails }

Một bước thất bại cho biết **bước nào đã bỏ cuộc và loại lỗi nào được phát sinh**,
không bao giờ cho biết client phía trên đã viết gì.

`httpx2` đưa yêu cầu bị lỗi vào thông báo của nó, và hai yêu cầu ở đây là đăng ký
client và cấp token — nên trích dẫn nó sẽ đưa một token endpoint, được gọi kèm thông
tin xác thực, vào trình duyệt. Một lỗi pydantic về một phản hồi token không đọc được
sẽ lặp lại payload mà nó từ chối, tức là chính các token. Cả hai đều ở lại trong log
của server, là nơi người vận hành vốn đã xem.

**Một tài liệu khám phá nêu một URL hoàn toàn không thể gửi yêu cầu tới cũng là cùng
loại câu trả lời**: một **400** cho biết endpoint nào không dùng được, và rằng nó sai
định dạng.

Đó là một lời từ chối khác với "server này đã trỏ luồng tới một địa chỉ bị chặn".
Một bên nói rằng server đã nhắm chúng tôi tới nơi mà bản triển khai này không đi
tới, bên kia nói rằng nó đã viết một địa chỉ mà không gì có thể gọi được, và báo cái
này thành cái kia sẽ là một khẳng định chắc chắn về việc lỗi do ai.

Một gợi ý `WWW-Authenticate` không dùng được sẽ kết thúc _ứng viên_ khám phá đó chứ
không kết thúc cả luồng, vì các well-known URI sau nó được suy ra từ URL người vận
hành đã gõ và rất có thể sẽ trả lời.

Trước [#889](https://github.com/vstorm-co/agenticos/issues/889), đây là lỗi 500 với
phần thân rỗng: `httpx2.InvalidURL` không kế thừa từ `httpx2.HTTPError`, nên không
khối bắt lỗi nào của luồng nhìn thấy nó — và không bước kiểm tra nào ở đây có thể
thấy, vì URL bị từ chối ngay khi yêu cầu đang được dựng, trước cả bước kiểm tra SSRF
và client đã ghim. Thứ mà bộ phân tích không đọc được
(`Invalid port: 'client_secret=…'`) là văn bản của chính server từ xa và ở lại trong
log cùng mọi thứ khác.

!!! warning "Kết nối OAuth của một tổ chức vẫn là sự cấp quyền của một người cụ thể"

    `POST /mcp-connections/oauth/start` tạo ra một kết nối thuộc sở hữu của tổ chức,
    đó là mục đích của một tài khoản dịch vụ dùng chung. Nhưng ở phía nhà cung cấp,
    sự cấp quyền vẫn là của *người đã đồng ý*: thu hồi quyền truy cập của họ ở đó sẽ
    khiến server của tổ chức ngừng hoạt động cho tới khi được ủy quyền lại.

    Hãy đồng ý bằng một tài khoản mà tổ chức kiểm soát.

### Ba quy tắc về token { #three-rules-about-tokens }

**Token không bao giờ đi theo một URL đã bị đổi.** Sửa URL của một kết nối sẽ bỏ
payload OAuth, luồng đang chờ và các scope được sao chép của nó — với cả kết nối cá
nhân lẫn kết nối tổ chức — nên kết nối hiển thị "cần ủy quyền lại" thay vì gửi một
token được cấp cho một host tới một host khác.

Với một hàng của tổ chức, đây còn là ranh giới giữa các quản trị viên: một người có
`mcp:manage` trỏ lại một kết nối do người khác ủy quyền thì không được khiến nền tảng
giao token đó cho host mới.

**Một kết nối bị tắt không phát token ở bất cứ đâu.** Đường công cụ của agent bỏ qua
nó, và các cổng trình kích hoạt cũng vậy — người gọi giữ lại `connection_id` của một
trình kích hoạt không thể tiếp tục liệt kê repository hay đăng ký hook bằng một thông
tin xác thực mà quản trị viên đã tắt.

**Xóa một kết nối sẽ giải phóng những gì đã được đăng ký qua nó.** Mọi
[trình kích hoạt sự kiện](triggers.md) có webhook của nhà cung cấp được tự động đăng
ký bằng token của tài khoản này sẽ bị hủy đăng ký hook đó — theo kiểu cố gắng hết
mức, khi token vẫn còn — và quay về chế độ gửi thủ công. URL và bí mật của trình kích
hoạt vẫn giữ nguyên, nên tự tay trỏ lại nhà cung cấp tới đó vẫn hoạt động.

Luồng kết nối của cổng GitHub cũng tính tới việc nâng cấp theo chiều ngược lại: một
tổ chức đã kết nối mục GitHub trong danh mục dưới dạng kết nối bearer thông thường
trước khi có luồng OAuth sẽ được ủy quyền lại ngay trên chính hàng đó — tìm theo khóa
danh mục, bất kể tên là gì — thay vì bị từ chối hoặc bị nhân đôi, và bearer token vẫn
hoạt động cho tới khi có sự đồng ý mới.

## Điều gì xảy ra trong một lượt { #what-happens-on-a-turn }

Mỗi server được thăm dò bằng một lần bắt tay `tools/list` ngắn trước khi lượt bắt
đầu, và các lần thăm dò chạy đồng thời. Một server có 3 giây để chấp nhận kết nối và
10 giây cho toàn bộ lần bắt tay, vì một server kiểm tra token của mọi yêu cầu tại
identity provider của nó sẽ chậm mà không hề bị sập. Một server đã trả lời lần thăm
dò trong hai phút gần nhất, với cùng thông tin xác thực, sẽ không bị thăm dò lại: lượt
tiếp theo của cuộc trò chuyện gắn nó vào ngay. Nếu trong lúc đó nó bị sập, lượt đó
tiếp tục mà không có công cụ của nó và lượt tiếp theo sẽ thăm dò lại.

Tên của một công cụ tới model dưới dạng tiền tố nối với tên riêng của server - và
provider từ chối tên dài quá 64 ký tự, hoặc tên chứa bất kỳ ký tự nào ngoài chữ cái,
chữ số, `_` và `-`, bằng cách từ chối toàn bộ yêu cầu. Một tên như vậy sẽ được điều
chỉnh: các ký tự bị từ chối được thay thế, phần cuối bị cắt và thêm tám chữ số hex
của một giá trị băm, để hai tên dài vẫn là hai công cụ. Server vẫn được gọi bằng tên
thật của nó.

!!! warning "Một server không truy cập được sẽ bị bỏ qua kèm cảnh báo, không phát sinh lỗi"

    Khởi tạo được thử lại một lần trước khi bất kỳ công cụ nào chạy. Cơ chế bảo vệ này áp dụng cho server vừa được thăm dò, kết nối đã lưu đệm và MCP nền tảng tích hợp sẵn. Một lỗi khám phá vẫn giữ các công cụ còn lại khả dụng. Một lỗi truyền tải trong lúc gọi công cụ được báo cho model là một yêu cầu thất bại với kết quả không xác định; các thao tác ghi không bao giờ được tự động phát lại. Khởi tạo MCP nền tảng cục bộ có hạn 15 giây cho xác thực và thiết lập ban đầu, trong khi kết nối từ xa giữ hạn 3 giây.

    Pydantic AI mở mọi toolset khi một run bắt đầu, nên nếu không có cơ chế này, một
    server chết sẽ hủy toàn bộ lượt: một token hết hạn trên một kết nối sẽ làm hỏng mọi
    agent nêu nó, kể cả những agent không hề cần đến nó.

    Khi đó model trả lời **không có** các công cụ đó, và được cho biết điều này: chỉ
    dẫn của lượt nêu tên server, cho biết nó không trả lời hoặc từ chối kết nối, và
    yêu cầu model nói rằng không thể truy cập nó thay vì báo một kết quả rỗng. Điều
    này đúng cả với server vừa trả lời trước đó một lúc nhưng thất bại khi lượt kết
    nối. Như vậy là đúng với một lượt trò chuyện, nhưng sai nếu bạn mặc định rằng
    công cụ luôn có mặt.

Đó là một đánh đổi có chủ đích. Endpoint `/test` và `last_status` là cách bạn phát
hiện, và [nhật ký kiểm toán](governance.md#audit) ghi lại những gì thực sự đã chạy.

### Trong môi trường kiểm thử, và trong một đánh giá { #in-a-test-environment-and-in-an-eval }

Một [môi trường](environments.md#test-connections) có tên có thể đáp ứng một liên
kết của tổ chức bằng một kết nối kiểm thử — một CRM sandbox trong `staging`. Khi đó
lượt truy cập server kiểm thử dưới tên của kết nối production, nên model thấy cùng các
công cụ; nếu kết nối kiểm thử không còn hoặc bị tắt, liên kết bị tắt trong lượt đó và
không bao giờ truy cập production thay thế.

Trong một đánh giá, mọi lần gọi tới một kết nối production đều bị giữ lại và được ghi
lại cùng các đối số thay vì được thực thi. Ngoại lệ duy nhất là một công cụ mà server
đánh dấu `readOnlyHint` trên một kết nối được đặt để tin dấu đó. Dấu đó là lời khẳng
định của chính server, nên việc tin nó bị tắt trên mọi kết nối. Để bật, mở hộp thoại
**Công cụ** của kết nối. Hộp thoại cho biết có bao nhiêu công cụ khẳng định dấu đó,
và thay đổi được ghi kiểm toán kèm con số đó.

### Kết nối một server từ Builder { #connecting-one-from-the-builder }

Tab **Server MCP** của agent liệt kê toàn bộ danh mục, không chỉ những gì đã có thông
tin xác thực. Một server chưa có thông tin xác thực thì không phải một ô đánh dấu —
không có connection id nào để spec lưu — nên thẻ đó mở hộp thoại kết nối **ngay tại
chỗ**.

Một server dùng token hoặc không cần thông tin xác thực được kết nối mà không phải rời
trang, và kết nối mới được chọn cho agent ngay khi nó tồn tại. Việc kết nối sẽ kiểm
tra server, và các công cụ của nó hiện ra ngay từ lần kiểm tra đó, nên chọn server,
kết nối nó và chọn những gì agent được gọi là một đường liền mạch. Một lần kiểm tra
thất bại sẽ nói lý do trong thông báo nhanh, và kết nối được giữ lại để sửa.

!!! info "OAuth mở một tab"

    Màn hình đồng ý là của nhà cung cấp, nên không thể ở lại trang — nhưng có cách
    để không mất agent bạn đang sửa. Hoàn tất trong tab vừa mở rồi quay lại; server
    xuất hiện trong danh sách khi đã được ủy quyền.

### Một server, kết nối nhiều lần { #one-server-connected-several-times }

Một tổ chức có thể kết nối cùng một server nhiều lần — một Notion có quyền chỉ đọc
một workspace, một Notion khác giới hạn trong một cơ sở dữ liệu, một Notion thứ ba giữ
thông tin xác thực quản trị. Đó là cách dùng được hỗ trợ, không phải một cách lách:
tên là duy nhất theo tổ chức chứ không theo mục danh mục, và tên là tiền tố công cụ,
nên model thấy `notion_readonly_search` và `notion_admin_search` là hai công cụ khác
nhau.

Liên kết cái nào agent nên có, hoặc nhiều cái song song - xem
[nhiều tài khoản trên một server](#several-accounts-of-one-server). Builder giữ một
thẻ cho mỗi server và liệt kê các tài khoản của nó trong phần cài đặt của server, mỗi
tài khoản dưới nhãn và tên của nó.

!!! tip "Tên là toàn bộ sự phân biệt"

    `notion` và `notion-2` không nói gì với ai cả. Hãy đặt tên kết nối theo những gì
    nó có thể truy cập — `notion-handbook`, `notion-admin` — vì chuỗi đó là thứ model
    đọc khi quyết định gọi công cụ nào.

### Trùng tên { #name-collisions }

!!! note "Công cụ được thêm tiền tố là tên kết nối"

    `github-work` trở thành `github_work_*`, vì hai server cùng cung cấp một tên công
    cụ sẽ khiến Pydantic AI báo lỗi trùng lặp, làm hủy lượt.

    Danh sách cho phép lọc *trước* khi thêm tiền tố, nên nó so sánh với các tên chưa
    có tiền tố được chọn trong giao diện.

Hai kết nối có tên rút gọn về cùng một tiền tố sẽ được loại trùng — kết nối đầu tiên
thắng, kèm một cảnh báo nêu tên kết nối bị loại. Các server do bản triển khai quản lý
được xếp trước, nên chúng thắng một kết nối của người dùng tình cờ chọn cùng tên.

Tiền tố giữ công cụ của server này tách khỏi công cụ của server khác, nhưng không tách
khỏi các công cụ khác của agent. Một kết nối tên `request` có server cung cấp
`capability` sẽ hiển thị `request_capability`, thứ mà gần như agent nào cũng đã có,
và `create` với `chart` sẽ trùng đúng `create_chart` của capability biểu đồ.

Thao tác xuất bản từ chối một liên kết như vậy, bằng cách so sánh các công cụ mà lần kiểm tra gần nhất của kết nối liệt kê với các công cụ capability của agent và công cụ của chính nền tảng. Khi một liên kết như vậy vẫn lọt tới run - một server đã thêm công cụ đó, một kết nối đã đổi tên sau đó - toàn bộ server bị loại khỏi lượt đó và model được cho biết lý do, như với xung đột tiền tố. Hãy đổi tên kết nối hoặc thu hẹp công cụ của nó.

### Tình trạng, người dùng và lần gọi { #health-users-and-calls }

Thẻ của một server trên trang Server MCP cho biết khi một trong các tài khoản của nó
không trả lời lần kiểm tra gần nhất, và danh sách tài khoản cho biết tài khoản nào và
nó đã nói gì; ai quản lý server MCP có thể kiểm tra lại ở đó. Một tài khoản OAuth
không gia hạn được đăng nhập sẽ hiển thị là cần ủy quyền thay vì không truy cập được,
với nút **Ủy quyền** để đăng nhập lại.

Cứ mười lăm phút bản triển khai kiểm tra từng server của tổ chức, và mỗi run kiểm tra
các server mà agent của nó liên kết trước khi bắt đầu lượt. Khi một server ngừng trả
lời, quản trị viên và chủ sở hữu của các agent liên kết với nó nhận một thông báo
**Server MCP không trả lời** cho lần gián đoạn đó, bất kể bao nhiêu lần kiểm tra hay
run phát hiện nó bị sập, và **Server MCP đã trả lời trở lại** khi nó hoạt động lại.
Lần gián đoạn tiếp theo sẽ cảnh báo lại. Cả hai đều gửi trong ứng dụng và qua email,
và mỗi người có thể tắt từng loại trong **Cài đặt → Thông báo**. Kết nối riêng của một
thành viên không gửi loại nào, và một lần đăng nhập cần gia hạn không được tính là
gián đoạn.

Trên trang MCP, mỗi tài khoản của tổ chức nêu tên các agent liên kết với nó, và
**Agent đã hỏi gì** liệt kê các lần gọi gần nhất mà agent thực hiện tới công cụ của
nó: công cụ nào, agent nào, kết quả ra sao và run mà lần gọi thuộc về. Nội dung đã
hỏi và đã trả lời không được hiển thị - nó ở lại trong cuộc trò chuyện. Mỗi lần gọi
ghi lại kết nối đã phục vụ nó, nên kết nối riêng cùng tên của một thành viên không
được liệt kê, và các lần gọi từ trước khi có việc ghi lại này hoàn toàn không được
liệt kê. API: `used_by` trên `GET /api/v1/mcp-connections`, và
`GET /api/v1/mcp-connections/{id}/calls`.

**Thêm vào agent** liên kết một tài khoản vào bản nháp của agent được chọn, và kết nối
một tài khoản bằng khóa, hoặc hoàn tất đăng nhập của nó, cũng đưa ra lựa chọn tương tự.

## Danh mục { #the-catalog }

Một bộ chọn bắt đầu trống trơn và đòi một URL là bộ chọn không ai dùng, nên các server
phổ biến đi kèm sẵn metadata cần để kết nối: URL, cách xác thực, và những gì cần nói
với người đang dán thông tin xác thực.

Đây là một danh sách được duy trì thủ công, **không phải** bản sao của registry công
khai. Mỗi mục là một lời hứa nhỏ — rằng ai đó đã xem server, rằng luồng xác thực hoạt
động, rằng mô tả là trung thực — và một registry được sao chép không thể đưa ra lời
hứa đó.

!!! info "Sao chép registry thực sự sẽ thêm được gì"

    Registry chính thức đã được đọc toàn bộ vào tháng 8 năm 2026: 20.100 bản ghi,
    trong đó 7.127 là phiên bản hiện tại của một server đang hoạt động, 5.824 có
    endpoint HTTPS được host sẵn, trên 5.141 host khác nhau. Vậy "hàng nghìn server"
    mà một registry quảng cáo là có thật.

    Khi đối chiếu với danh mục này, chỉ **bốn** host trong số đó thuộc về một công ty
    mà phần lớn người đọc sẽ nhận ra và chưa có ở đây — CircleCI, New Relic, Statsig
    và Lusha, cả bốn giờ đã được liệt kê. Các host chưa được bao phủ còn lại là server
    của các dự án đơn lẻ, proxy trên `workers.dev`, công cụ SEO và trò chơi: xếp theo
    bảng chữ cái, vài mục đầu tiên là một công cụ tra giá đất, một công cụ đấu thầu
    cho nhà thầu và một dịch vụ báo giá cửa sổ ở Hungary.

    Cả hai sự thật đều đáng ghi nhớ cùng lúc. Danh mục không thiếu mục vì không ai
    tìm; nó có độ dài như vậy vì một danh sách được kiểm tra thủ công gồm những thứ
    một công ty thực sự dùng sẽ hội tụ ở khoảng một trăm mục.

Mỗi lần kiểm tra theo lịch lấy tối đa 64 server đang bật của tổ chức, server được kiểm tra lâu nhất trước, và chạy tối đa tám lần thăm dò cùng lúc. Thông tin xác thực không dùng được cũng làm tiến thời điểm kiểm tra, mà không tạo ra gián đoạn. Vì vậy các bản triển khai lớn hơn sẽ bao phủ mọi server qua các lần kiểm tra liên tiếp.

### Registry nằm trong cùng danh sách, và trong cơ sở dữ liệu { #the-registry-is-in-the-same-list-and-in-the-database }

Vì vậy bản sao registry cũng được đóng gói kèm, và **/mcp là một danh sách gồm tất
cả** — danh mục được tuyển chọn trước, rồi đến registry được sao chép, có phân trang:
hơn 4.700 server, là con số mà thư viện hiển thị. Không phải một lưới tuyển chọn kèm
ô tìm kiếm đi xa hơn: một danh sách, một bộ phân trang, một con số.

Điều đó cần một bảng. `mcp_registry_servers` là dùng chung cho cả bản triển khai và
không có `organization_id`, đó chính là toàn bộ lý do nó là một bảng thay vì năm
nghìn hàng cho mỗi tenant — thư viện skill đã giải quyết câu hỏi tương tự theo hướng
ngược lại, và điểm khác biệt là một danh mục không phải dữ liệu của tenant. Nó được
nạp bởi `agenticos cmd mcp-registry-sync`, từ snapshot đi kèm hoặc, với `--fetch`,
từ registry trực tuyến.

Lưu trong cơ sở dữ liệu vì một tệp không thể phân trang. Hàng nghìn mục trong bộ nhớ
có thể trả lời "các server khớp với 'linear'" nhưng không thể trả lời "trang thứ tư
của tất cả" mà không nạp hết rồi cắt ra. Việc xếp hạng cũng được chuyển vào SQL cùng
lúc, vì cùng lý do: xếp hạng một trang là xếp hạng những gì trang đó tình cờ chứa. Ba
nhóm — server _tên là_ Linear, rồi đến các tên chỉ chứa từ đó, rồi đến các mô tả có
nhắc tới nó — trong mỗi nhóm tên ngắn hơn đứng trước, nên `Stripe` đứng trên
`Sweden Payments (Stripe)`.

Đó là một danh sách với một thông tin bổ sung trên một số hàng, chứ không phải hai
danh sách. Một hàng của registry mang huy hiệu **Registry** ở chỗ hàng tuyển chọn
hiển thị loại xác thực, vì sự khác biệt này đáng biết trước khi ai đó dán thông tin
xác thực: không ai ở đây đã rà soát nó, mô tả là của nhà phát hành, và không có gợi ý
về token — registry không có trường nào như vậy để sao chép.

Có ba hệ quả từ quy mô này, và mỗi hệ quả là lý do nó là một công cụ tìm kiếm chứ
không phải một danh sách liệt kê:

- **Phân trang ở server, không lọc ở trình duyệt.** Năm mươi mục mỗi trang, và truy
  vấn, danh mục con và số trang đều là các yêu cầu. Ranh giới trang rơi vào bên trong
  phép nối — 99 hàng tuyển chọn với kích thước trang 50 — nên phép tính nằm trong
  `mcp_listing.page` kèm một kiểm thử ở ranh giới, vì một lỗi lệch một ở đó sẽ bỏ sót
  một server hoặc hiển thị nó hai lần trên một danh sách mà không ai nhận ra là cái
  nào.

  **Đã kết nối** bao gồm mọi dịch vụ truy cập được có tài khoản tổ chức hoặc tài
  khoản cá nhân đã lưu, kể cả server tùy chỉnh và các mục danh mục hoặc registry ở
  những trang khác. Nhiều tài khoản dùng chung một thẻ server. Tài khoản bị tắt và
  tài khoản cần xử lý vẫn hiển thị để quản lý. Các bộ lọc tìm kiếm, danh mục con,
  đăng nhập và trạng thái kết nối được áp dụng trước khi đếm và phân trang kết quả.

  Đường dẫn server đã lưu vẫn mở lại hộp thoại tài khoản kể cả khi một lần kiểm tra
  registry thất bại hoặc bị trùng khiến server bị ẩn khỏi **Tất cả**. Việc so khớp
  URL giữ nguyên chữ hoa chữ thường của đường dẫn và giá trị truy vấn, để các
  endpoint khác nhau vẫn tách biệt. Ủy quyền lại một tài khoản dùng URL đã lưu của
  tài khoản đó.

  Tìm kiếm trong mục đã kết nối và trong registry ưu tiên khóa server khớp chính xác
  hơn các kết quả liên quan, để một đường dẫn đã lưu vẫn được phân giải kể cả khi
  các mô tả khác nhắc tới cùng khóa đó. Các mục registry trùng tên giữ thứ tự ổn
  định qua các trang.

  Nếu một mục registry bị gỡ trong lúc đồng bộ, khóa danh mục đã lưu của nó vẫn mở
  được các tài khoản hiện có. Quay lại từ đăng nhập trong cửa sổ bật lên sẽ làm mới
  cả trang server lẫn các tài khoản đã đánh dấu.

- **Danh mục con cũng áp dụng cho bản sao.** Registry không có danh mục con, nên mỗi
  mục được gán một danh mục con khi đồng bộ, dựa trên chính tên và mô tả của nó, bằng
  cách đếm các từ đặc trưng của từng danh mục con; một mục không nêu từ nào trong số
  đó được xếp vào _khác_ thay vì bị đoán vào một nhóm. Bộ lọc **Đăng nhập** hỏi server
  cần gì - OAuth, một token, không gì cả - mà với một mục được sao chép thì đó là
  những gì lần kiểm tra danh mục đã phát hiện.
- **Biểu tượng cục bộ.** Các dịch vụ được tuyển chọn dùng logo thương hiệu đi kèm. Các hàng registry không có logo đã biết dùng biểu tượng hình theo dịch vụ hoặc danh mục con thay vì tải favicon cho từng server. Các kết nối riêng tư chưa phân loại giữ chữ viết tắt. Duyệt danh mục hoạt động ngoại tuyến và không tiết lộ tên miền của các server đã xem cho một dịch vụ favicon bên thứ ba.
- **Một snapshot, không phải một proxy.** Một bản cài đặt không được ngừng hoạt động
  chỉ vì registry của người khác bị sập, và một tên hôm qua còn phân giải được mà hôm
  nay không ra gì còn tệ hơn một tên chưa từng có.

  `make platform-bootstrap` nạp nó, nên một bản triển khai mới có sẵn mà không ai phải
  đọc trang này. `agenticos cmd mcp-registry-sync` làm mới nó, và `--fetch` đọc
  registry trực tuyến thay vì snapshot đi kèm. Trên một bản triển khai có từ trước khi
  có bảng này, danh sách chỉ gồm khoảng một trăm mục tuyển chọn cho tới khi chạy đồng
  bộ — đúng như trước khi có tất cả những điều này, nên không có gì bị thụt lùi trong
  lúc chờ ai đó làm việc đó.

Một server không nằm trong danh sách nào vẫn truy cập được: **Server tùy chỉnh** nhận
bất kỳ URL nào và hoàn toàn không cần mục danh mục.

!!! info "Bốn trong số này là gateway, và chúng là một lời hứa khác"

    Composio, Pipedream, Activepieces và Smithery không phải API của một sản phẩm -
    mỗi cái là một endpoint dẫn tới hàng trăm hoặc hàng nghìn sản phẩm khác, với
    thông tin xác thực được giữ ở phía họ. Vì vậy mục danh mục chỉ bảo đảm cho
    *gateway*, còn những gì agent thực sự truy cập được thì do người cấu hình gateway
    đó quyết định trong console của chính gateway.

    Điều này đáng biết trước khi so sánh quy mô danh mục với một nhà cung cấp quảng
    cáo hàng nghìn tích hợp: con số đó gần như luôn là một endpoint loại này, không
    phải hàng nghìn server đã được ai đó rà soát. Cả hai hình thức đều hữu ích, và
    chúng không phải cùng một khẳng định.

### Danh mục được duy trì như thế nào { #how-the-catalog-is-kept }

Lời hứa sẽ phai dần. Server tham chiếu Postgres chính thức đã bị lưu trữ khỏi
`modelcontextprotocol/servers` năm 2025 và danh mục này vẫn tiếp tục liên kết tới nó,
nên thứ duy nhất mục đó mang lại cho người đọc là một lỗi 404. Tháng 10 năm 2026,
Linear đã chuyển khỏi `/sse`, Pipedrive chuyển sang host mới, và mười hai mục tuyển
chọn có server được host sẵn mà chưa ai ghi lại. Vì vậy giờ đây mọi server được liệt
kê đều được gọi tới, theo cách một kết nối đầu tiên gọi, bằng một lệnh:

```bash
uv run agenticos cmd mcp-catalog-check --report catalog-check.md
```

Lệnh gửi tới từng server lần bắt tay MCP không kèm thông tin xác thực và ghi lại kết
quả: nó đã trả lời và liệt kê công cụ (**open**, kèm số công cụ chỉ đọc), nó từ chối
và công bố metadata OAuth (**sign in**), nó từ chối mà không có metadata đó
(**token**), hoặc nó hoàn toàn không trả lời như một server MCP (**unreachable**,
**broken**, hoặc **refused** với một địa chỉ nằm trong mạng nội bộ). Hai mục registry
cùng một địa chỉ là một server, và tên ngắn hơn được giữ lại. Không có gì đăng nhập
ở bất cứ đâu: công cụ có hoạt động sau khi kết nối hay không là việc của bước kiểm tra
riêng của kết nối.

Kết quả hiển thị trên các thẻ. Một server đã trả lời hiển thị **Đã kiểm tra** kèm
ngày, và số công cụ nếu nó đã liệt kê. Một server tuyển chọn không trả lời sẽ hiển thị
điều đó bằng màu đỏ và vẫn được liệt kê, vì ai đó đã chọn nó; một mục được sao chép
không trả lời, hoặc lặp lại một mục khác, không còn được đưa ra. Một mục tuyển chọn
hứa hỗ trợ OAuth mà không công bố metadata cho việc đó sẽ không được đánh dấu đã kiểm
tra, vì nút **Kết nối** của nó chính là nút sẽ thất bại.

Lần kiểm tra chạy trước mỗi bản phát hành với `--snapshot`, ghi ra
`app/core/catalog/mcp_checks.json`; `make platform-bootstrap` nạp sẵn nó, nên một bản
triển khai mới bắt đầu từ kết quả mà bản phát hành đã được kiểm tra. Chạy lệnh trên
một bản triển khai để kiểm tra lại; kết quả riêng của nó được ưu tiên hơn kết quả đi
kèm. `--source catalog` chỉ kiểm tra danh sách tuyển chọn trong khoảng mười giây; toàn
bộ registry mất vài phút. Báo cáo liệt kê mọi mục tuyển chọn cùng những gì nó khai
báo, những gì tìm thấy và lý do một mục không đạt.

`(self-hosted)` bên dưới nghĩa là mục đó mô tả server nhưng bạn tự cung cấp URL: hoặc
vì nó chạy trên hạ tầng của chính bạn, hoặc vì nhà cung cấp cấp một endpoint riêng cho
từng tài khoản.

### Phát triển phần mềm { #development }

| Server | Xác thực | URL |
| --- | --- | --- |
| GitHub | token | `https://api.githubcopilot.com/mcp/` |
| Cloudflare docs | none | `https://docs.mcp.cloudflare.com/mcp` |
| GitLab | token | self-hosted |
| Postman | token | `https://mcp.postman.com/mcp` |
| Vercel | oauth | `https://mcp.vercel.com/` |
| Netlify | oauth | `https://mcp.netlify.com/mcp` |
| Railway | token | `https://mcp.railway.app/mcp` |
| Replit | oauth | `https://mcp.replit.com/server/mcp` |
| Hugging Face | token | `https://huggingface.co/mcp` |
| Buildkite | oauth | `https://mcp.buildkite.com/mcp` |
| Semgrep | token | `https://mcp.semgrep.ai/mcp` |
| Clerk | oauth | `https://mcp.clerk.com/mcp` |
| WorkOS | oauth | `https://mcp.workos.com/mcp` |
| Render | token | `https://mcp.render.com/mcp` |
| CircleCI | oauth | `https://mcp.circleci.com/v1/mcp` |

### Quản lý dự án { #project-management }

| Server | Xác thực | URL |
| --- | --- | --- |
| Linear | oauth | `https://mcp.linear.app/mcp` |
| Jira & Confluence | oauth | `https://mcp.atlassian.com/v1/sse` |
| Asana | oauth | `https://mcp.asana.com/sse` |
| ClickUp | oauth | `https://mcp.clickup.com/mcp` |
| Trello | oauth | `https://mcp.trello.com/v1` |
| Todoist | oauth | `https://ai.todoist.net/mcp` |
| monday.com | oauth | `https://mcp.monday.com/mcp` |

### Dữ liệu và phân tích { #data-and-analytics }

| Server | Xác thực | URL |
| --- | --- | --- |
| PostgreSQL | token | self-hosted |
| Supabase | token | `https://mcp.supabase.com/mcp` |
| Elasticsearch | token | self-hosted |
| Airtable | token | `https://mcp.airtable.com/mcp` |
| Snowflake | token | self-hosted |
| Databricks | token | self-hosted |
| Google BigQuery | oauth | `https://bigquery.googleapis.com/mcp` |
| PostHog | token | `https://mcp.posthog.com/mcp` |
| Mixpanel | token | `https://mcp.mixpanel.com/mcp` |
| Google Analytics 4 | token | self-hosted |
| Neon | oauth | `https://mcp.neon.tech/mcp` |
| Amplitude | token | `https://mcp.amplitude.com/mcp` |
| Firecrawl | token | `https://mcp.firecrawl.dev/mcp` |
| Exa | token | `https://mcp.exa.ai/mcp` |
| Tavily | token | `https://mcp.tavily.com/mcp` |
| Bright Data | token | `https://mcp.brightdata.com/mcp` |
| Qdrant | none | `https://mcp.qdrant.tech/mcp` |
| Statsig | token | `https://api.statsig.com/v1/mcp` |

### Giao tiếp, hỗ trợ, tri thức { #communication-support-knowledge }

| Server | Xác thực | URL |
| --- | --- | --- |
| Slack | oauth | `https://mcp.slack.com/mcp` |
| Microsoft Work IQ | oauth | `https://workiq.svc.cloud.microsoft/mcp` |
| Google Workspace (self-hosted) | oauth | self-hosted |
| Microsoft 365 (self-hosted) | oauth | self-hosted |
| Zoom | oauth | self-hosted |
| Intercom | oauth | `https://mcp.intercom.com/sse` |
| Notion | oauth | `https://mcp.notion.com/mcp` |
| GitBook | token | `https://mcp.gitbook.com/mcp` |
| Sanity | token | `https://mcp.sanity.io/mcp` |
| DeepWiki | none | `https://mcp.deepwiki.com/mcp` |
| Supermemory | token | `https://mcp.supermemory.ai/mcp` |
| Contentful | token | `https://mcp.contentful.com/mcp` |
| Storyblok | token | `https://mcp.storyblok.com/mcp` |
| Vapi | token | `https://mcp.vapi.ai/mcp` |

### Tài chính, bán hàng, thương mại { #finance-sales-commerce }

| Server | Xác thực | URL |
| --- | --- | --- |
| Stripe | token | `https://mcp.stripe.com` |
| PayPal | oauth | `https://mcp.paypal.com/sse` |
| Xero | oauth | `https://mcp.xero.com/mcp` |
| HubSpot | oauth | `https://mcp.hubspot.com/` |
| Shopify | oauth | self-hosted |
| Attio | oauth | `https://mcp.attio.com/mcp` |
| Pipedrive | oauth | `https://mcp.pipedrive.ai/mcp` |
| Lusha | oauth | `https://mcp.lusha.com` |

### Giám sát hệ thống { #observability }

| Server | Xác thực | URL |
| --- | --- | --- |
| Sentry | oauth | `https://mcp.sentry.dev/mcp` |
| Grafana | token | `https://mcp.grafana.com/mcp` |
| PagerDuty | oauth | `https://mcp.pagerduty.com/mcp` |
| Datadog | token | `https://mcp.datadoghq.com/api/unstable/mcp-server/mcp` |
| Pydantic Logfire | token | `https://logfire-us.pydantic.dev/mcp` |
| LangSmith | token | `https://api.smith.langchain.com/mcp` |
| Honeycomb | token | `https://mcp.honeycomb.io/mcp` |
| New Relic | token | `https://mcp.newrelic.com/mcp` |

### Marketing và thiết kế { #marketing-and-design }

| Server | Xác thực | URL |
| --- | --- | --- |
| Mailchimp | oauth | `https://ai-inc.mailchimp.com/claude/mcp/v2` |
| Resend | token | `https://mcp.resend.com/mcp` |
| Webflow | oauth | `https://mcp.webflow.com/mcp` |
| Wix | oauth | `https://mcp.wix.com/mcp` |
| WordPress.com | oauth | `https://public-api.wordpress.com/wpcom/v2/mcp/v1` |
| Semrush | oauth | `https://mcp.semrush.com/v1/mcp` |
| Meta Ads | oauth | `https://mcp.facebook.com/ads` |
| Google Ads | token | self-hosted |
| Similarweb | token | `https://mcp.similarweb.com/mcp` |
| Figma | oauth | `https://mcp.figma.com/mcp` |
| Miro | oauth | `https://mcp.miro.com/mcp` |
| Lucid | oauth | `https://mcp.lucid.app/mcp` |
| Excalidraw | none | `https://mcp.excalidraw.com/mcp` |
| Canva | oauth | `https://mcp.canva.com/mcp` |
| Klaviyo | oauth | `https://mcp.klaviyo.com/mcp` |

### Tự động hóa, lưu trữ, năng suất, đa phương tiện { #automation-storage-productivity-media }

| Server | Xác thực | URL |
| --- | --- | --- |
| Zapier | oauth | `https://mcp.zapier.com/api/mcp/mcp` |
| Make | token | self-hosted |
| n8n | token | self-hosted |
| Box | oauth | `https://mcp.box.com/mcp` |
| Dropbox | oauth | `https://mcp.dropbox.com/mcp` |
| Calendly | oauth | `https://mcp.calendly.com/` |
| Typeform | oauth | `https://api.typeform.com/mcp` |
| SurveyMonkey | oauth | `https://mcp.surveymonkey.com/mcp` |
| DeepL | oauth | `https://mcp.deepl.com/v1/mcp` |
| ElevenLabs | oauth | `https://api.elevenlabs.io/v1/mcp` |
| Fireflies | token | `https://mcp.fireflies.ai/mcp` |
| Egnyte | oauth | `https://mcp-server.egnyte.com/mcp` |
| Apify | token | `https://mcp.apify.com` |
| Tally | token | `https://api.tally.so/mcp` |
| Pipedream | oauth | `https://mcp.pipedream.net/v2` |
| Composio | token | self-hosted |
| Activepieces | token | `https://mcp.activepieces.com/mcp` |
| Cal.com | token | `https://mcp.cal.com/mcp` |


### Mọi thứ khác { #anything-else }

**Smithery** — token — `https://mcp.smithery.ai/mcp`. Một gateway registry: các
server truy cập qua nó là bất cứ thứ gì tài khoản đó đã cài trên Smithery, nên những
gì agent làm được là do bên đó quyết định chứ không phải ở đây.

**Server tùy chỉnh** — bất kỳ server MCP nào truy cập được qua URL. Công cụ của nó
được dò ra khi kết nối, và không có gì về nó phải nằm trong danh mục trước. Danh mục
giúp ai đó khỏi phải tra URL; nó không phải một cổng chặn.

Gõ địa chỉ của một server tùy chỉnh sẽ hỏi server đó xem mọi người có thể đăng nhập
không: cùng bước khám phá mà luồng OAuth chạy (RFC 9728, rồi RFC 8414), không đăng ký
gì cả, thông qua `POST /api/v1/me/mcp-connections/probe`. Nếu có thể, **OAuth** được
chọn sẵn cho bạn và nút Kết nối mở phần đăng nhập của nó; nếu nó không tự đăng ký ứng
dụng, hộp thoại yêu cầu client ID và secret được tạo ở nhà cung cấp; nếu nó không
công bố metadata OAuth, lựa chọn còn lại là token hoặc không cần thông tin xác thực.

Để thêm một mục vào danh sách, xem
[Thêm server vào danh mục MCP](howto/add-mcp-server.md).

<a id="outlook-setup"></a>

### Microsoft 365 và Outlook { #microsoft-365-and-outlook }

Hai mục danh mục truy cập Microsoft 365, và chúng làm những việc khác nhau.

**Microsoft 365 (self-hosted)** là
[`softeria/ms-365-mcp-server`](https://github.com/softeria/ms-365-mcp-server), một
server bạn tự chạy với `--http` và một ứng dụng đã đăng ký trong Microsoft Entra. Nó
tìm kiếm và đọc thư Outlook, tạo bản nháp trả lời trong một chuỗi thư, gửi chúng, và
quản lý sự kiện lịch. Thêm `--org-mode` để truy cập hộp thư dùng chung và Teams. Nhập
địa chỉ của nó, kết thúc bằng `/mcp`; mỗi kết nối đăng nhập bằng một tài khoản
Microsoft. Một host trong mạng của chính bạn cần `OUTBOUND_PRIVATE_ALLOWLIST` hoặc
`MCP_ALLOWED_HOSTS`, như ở trên. Đây là mục mà quy trình dùng để trả lời thư: xem
[trả lời thư bằng bản nháp đã được duyệt](howto/answer-mail-with-approved-draft.md).

**Microsoft Work IQ** là server được host của chính Microsoft, để hỏi xuyên suốt thư,
cuộc họp, tin nhắn chat và tệp trong một lần gọi. Nó khác ở những gì nó cho phép:

- Nó chặn các thay đổi - tạo, cập nhật, gửi - cho tới khi quản trị viên tenant cho
  phép bằng chính sách.
- Nó được tính phí bằng Copilot Credits và mặc định trả về 25 kết quả.
- Nó chỉ cho đăng nhập bằng Microsoft Entra, dưới danh nghĩa người kết nối: hãy đăng
  ký một ứng dụng có quyền Work IQ và redirect URL của console này, được hiển thị
  trong hộp thoại kết nối, rồi nhập client ID của nó khi kết nối. Entra không đăng ký
  client ngay tại chỗ, nên client ID là bắt buộc.

Các server Work IQ theo từng ứng dụng - Mail, Calendar, Teams, SharePoint, OneDrive và
Word - không còn trong danh mục, vì Microsoft chỉ giữ chúng để tương thích. Một kết
nối đã tạo tới một trong số đó vẫn hoạt động, theo địa chỉ của nó. Một agent liên kết
một trong số đó làm dịch vụ riêng của từng người sẽ bị từ chối ở lần xuất bản tiếp
theo: hãy liên kết **Microsoft 365 (self-hosted)** hoặc **Microsoft Work IQ** thay thế.

### Gmail và Google Workspace { #gmail-and-google-workspace }

### Các server từ xa chính thức của Google { #official-google-remote-servers }

Danh mục bao gồm các server Workspace do Google host: Gmail, Calendar, Drive, Docs,
Sheets, Slides, Chat, People, Classroom và Universal Search. Đây là các dịch vụ
Developer Preview, tách biệt với tích hợp Workspace tự host. Hãy tham gia chương
trình preview của Google, bật API sản phẩm và dịch vụ MCP, và tạo một web OAuth
client được đánh dấu dành cho agent dùng AI. Đăng ký đúng callback hiển thị trong hộp
thoại kết nối và nhập client ID và secret ở đó. Chat còn yêu cầu một ứng dụng Chat đã
được cấu hình; Classroom yêu cầu một lớp học và một học sinh thử nghiệm. Xem
[hướng dẫn thiết lập Workspace của Google](https://developers.google.com/workspace/guides/configure-mcp-servers).

Các kết nối MCP do Google host mở phần thiết lập client bắt buộc trước khi đăng nhập, bao gồm callback URL và đường dẫn tới hướng dẫn thiết lập của Google. Cả client ID lẫn secret đều bắt buộc; AgenticOS không thử đăng ký client tự động ở Google. Các nhà cung cấp khác từ chối việc đăng ký sẽ trả về hướng dẫn khắc phục thay vì một lời từ chối chung chung.

Các mục Cloud bao gồm BigQuery, Cloud Storage, Cloud Run, Compute Engine, GKE,
Firestore, Cloud SQL, Spanner, Logging, Monitoring và nhiều hơn nữa. Bật API của từng
dịch vụ và cấp cho tài khoản vai trò MCP Tool User cùng các vai trò IAM riêng của sản
phẩm. Tham khảo hướng dẫn được liên kết về tính khả dụng, tính phí và giới hạn theo
khu vực. Secure Source Manager mặc định dùng code review ở US Central, và Gemini
Enterprise Agent Platform mặc định dùng toolset generate; hãy sửa endpoint để dùng
khu vực hoặc toolset khác đã được tài liệu hóa.
[Danh bạ của Google](https://docs.cloud.google.com/mcp/supported-products) cũng liệt
kê các dịch vụ có endpoint hoặc cách xác thực chưa được đưa vào đây.

Google OAuth yêu cầu quyền truy cập ngoại tuyến và sự đồng ý mới để tài khoản có thể
nhận refresh token. Hãy kết nối lại một tài khoản Google hiện có nếu nó chưa có refresh
token. Việc bắt tay và khám phá công cụ công khai không có nghĩa là công cụ có thể
truy cập dữ liệu tài khoản một cách ẩn danh: lần kiểm tra danh mục cũng kiểm tra
metadata OAuth. Các mục danh mục xuất hiện trên các bản cài đặt hiện có sau khi cập
nhật và khởi động lại; tài khoản được kết nối một cách tường minh, và URL kết nối cùng
thông tin xác thực hiện có được giữ nguyên.

| Server | Endpoint chính thức |
| --- | --- |
| Gmail | `https://gmailmcp.googleapis.com/mcp/v1` |
| Google Calendar | `https://calendarmcp.googleapis.com/mcp/v1` |
| Google Chat | `https://chatmcp.googleapis.com/mcp/v1` |
| Google Classroom | `https://classroommcp.googleapis.com/mcp/v1` |
| Google Docs | `https://docsmcp.googleapis.com/mcp/v1` |
| Google Drive | `https://drivemcp.googleapis.com/mcp/v1` |
| Google People API | `https://people.googleapis.com/mcp/v1` |
| Google Sheets | `https://sheetsmcp.googleapis.com/mcp/v1` |
| Google Slides | `https://slidesmcp.googleapis.com/mcp/v1` |
| Google Workspace Universal Search | `https://workspacemcp.googleapis.com/mcp/v1` |
| Google API keys | `https://apikeys.googleapis.com/mcp` |
| Google Agent Registry | `https://agentregistry.googleapis.com/mcp` |
| Google Agent Search | `https://discoveryengine.googleapis.com/mcp` |
| Google AlloyDB for PostgreSQL | `https://alloydb.googleapis.com/mcp` |
| Google Android Management API | `https://androidmanagement.googleapis.com/mcp` |
| Google Apigee API hub | `https://apihub.googleapis.com/mcp` |
| Google App Lifecycle Manager | `https://saasservicemgmt.googleapis.com/mcp` |
| Google App Topology | `https://apptopology.googleapis.com/mcp` |
| Google Audit Manager | `https://auditmanager.googleapis.com/mcp` |
| Google Backup and DR Service | `https://backupdr.googleapis.com/mcp` |
| Google BigQuery Data Transfer Service | `https://bigquerydatatransfer.googleapis.com/mcp` |
| Google BigQuery Migration Service | `https://bigquerymigration.googleapis.com/mcp` |
| Google Bigtable | `https://bigtableadmin.googleapis.com/mcp` |
| Google Capacity Planner | `https://capacityplanner.googleapis.com/mcp` |
| Google Cloud Asset Inventory | `https://cloudasset.googleapis.com/mcp` |
| Google Cloud CLI | `https://cloudcli.googleapis.com/mcp` |
| Google Cloud Location Finder | `https://cloudlocationfinder.googleapis.com/mcp` |
| Google Cloud Logging | `https://logging.googleapis.com/mcp` |
| Google Cloud Monitoring | `https://monitoring.googleapis.com/mcp` |
| Google Cloud NetApp Volumes | `https://netapp.googleapis.com/mcp` |
| Google Cloud Quotas | `https://cloudquotas.googleapis.com/mcp` |
| Google Cloud Run | `https://run.googleapis.com/mcp` |
| Google Cloud SQL | `https://sqladmin.googleapis.com/mcp` |
| Google Cloud Storage | `https://storage.googleapis.com/storage/mcp` |
| Google Cloud Support API | `https://cloudsupport.googleapis.com/mcp` |
| Google Cloud Trace | `https://cloudtrace.googleapis.com/mcp` |
| Google Compute Engine | `https://compute.googleapis.com/mcp` |
| Google Database Center | `https://databasecenter.googleapis.com/mcp` |
| Google Database Migration Service | `https://datamigration.googleapis.com/mcp` |
| Google Dataform | `https://dataform.googleapis.com/mcp` |
| Google Datastream | `https://datastream.googleapis.com/mcp` |
| Google Developer Connect | `https://developerconnect.googleapis.com/mcp` |
| Google Developer Knowledge API | `https://developerknowledge.googleapis.com/mcp` |
| Google Error Reporting | `https://clouderrorreporting.googleapis.com/mcp` |
| Google Filestore | `https://file.googleapis.com/mcp` |
| Google Firebase SQL Connect | `https://firebasedataconnect.googleapis.com/mcp` |
| Google Firestore | `https://firestore.googleapis.com/mcp` |
| Google GKE | `https://container.googleapis.com/mcp` |
| Google Gemini Cloud Assist | `https://geminicloudassist.googleapis.com/mcp` |
| Google Gemini Enterprise Agent Platform | `https://aiplatform.googleapis.com/mcp/generate` |
| Google Home Developer | `https://homedevelopers.googleapis.com/mcp` |
| Google Identity and Access Management | `https://iam.googleapis.com/mcp` |
| Google Knowledge Catalog | `https://dataplex.googleapis.com/mcp` |
| Google Managed Service for Apache Kafka | `https://managedkafka.googleapis.com/mcp` |
| Google Managed Service for Apache Spark | `https://dataproc.googleapis.com/mcp` |
| Google Maps Grounding Lite | `https://mapstools.googleapis.com/mcp` |
| Google Memorystore | `https://redis.googleapis.com/mcp` |
| Google Network Intelligence Center | `https://networkmanagement.googleapis.com/mcp` |
| Google Oracle Database@Google Cloud | `https://oracledatabase.googleapis.com/mcp` |
| Google Organization Policy Service | `https://orgpolicy.googleapis.com/mcp` |
| Google Pay and Wallet | `https://paydeveloper.googleapis.com/mcp` |
| Google Personalized Service Health | `https://servicehealth.googleapis.com/mcp` |
| Google Policy Assist | `https://policyassist.googleapis.com/mcp` |
| Google Policy Troubleshooter | `https://policytroubleshooter.googleapis.com/mcp` |
| Google Pub/Sub | `https://pubsub.googleapis.com/mcp` |
| Google Recommender | `https://recommender.googleapis.com/mcp` |
| Google Resource Manager | `https://cloudresourcemanager.googleapis.com/mcp` |
| Google Secure Source Manager | `https://securesourcemanager.us-central1.rep.googleapis.com/mcp/code_review` |
| Google Security Command Center Management | `https://securitycentermanagement.googleapis.com/mcp/manage-services` |
| Google Service Metadata API | `https://cloud.googleapis.com/mcp` |
| Google Spanner | `https://spanner.googleapis.com/mcp` |
| Google Stitch | `https://stitch.googleapis.com/mcp` |
| Google Unified Maintenance | `https://maintenance.googleapis.com/mcp` |

Các dịch vụ trong danh mục dùng logo thương hiệu đi kèm, bao gồm biểu tượng riêng cho từng ứng dụng Workspace. Các mục registry không có logo được cung cấp dùng biểu tượng hình theo dịch vụ hoặc danh mục con, chẳng hạn hình lịch cho CalendarMCP. Các kết nối riêng tư chưa phân loại giữ chữ viết tắt. Việc hiển thị các biểu tượng này không gửi yêu cầu favicon tới bên thứ ba.

**Google Workspace (self-hosted)** là
[`taylorwilsdon/google_workspace_mcp`](https://github.com/taylorwilsdon/google_workspace_mcp),
chạy với `--transport streamable-http` và `MCP_ENABLE_OAUTH21=true`, dùng Google OAuth
client của riêng bạn. Nó tìm kiếm và đọc Gmail, soạn nháp và gửi thư trong một chuỗi
thư, và làm việc với Calendar, Drive và Sheets. Nhập địa chỉ của nó, kết thúc bằng
`/mcp`; mỗi kết nối đăng nhập bằng một tài khoản Google. [Trả lời thư bằng bản nháp đã được duyệt](howto/answer-mail-with-approved-draft.md)
cho thấy nó trả lời thư từ một quy trình.

Outlook cũng có sẵn qua các dịch vụ MCP bên thứ ba. Registry đi kèm có các mục MintMCP
cho email và lịch:

| Mục registry | URL server |
| --- | --- |
| `com.mintmcp/outlook-email` | `https://outlook-email.mintmcp.com/mcp` |
| `com.mintmcp/outlook-calendar` | `https://outlook-calendar.mintmcp.com/mcp` |

Tìm mục đó trong danh mục MCP hoặc thêm URL của nó làm server tùy chỉnh. Làm theo
[hướng dẫn thiết lập của nhà cung cấp](https://www.mintmcp.com/servers), cấu hình tài
khoản và ủy quyền, rồi kiểm tra kết nối và chọn các công cụ agent được phép dùng. Tính
khả dụng, quyền và mọi khoản phí dịch vụ phụ thuộc vào nhà cung cấp đó. Một mục trong
registry không phải là một kiểm thử đầu-cuối của AgenticOS đối với dịch vụ đó. Hãy xem
lại các chế độ phê duyệt bên dưới trước khi bật công cụ ghi.

## AgenticOS như một server MCP { #agenticos-as-an-mcp-server }

Mọi thứ ở trên là nền tảng gọi tới các server khác. Bản thân nó cũng là một server:
**`/mcp`** trên host của API nói MCP qua streamable HTTP, nên Claude Code, Claude
Desktop hoặc bất kỳ MCP client nào cũng có thể vận hành tổ chức — liệt kê và tạo
agent, chạy chúng, đọc các run và chi phí của chúng, nạp và tìm kiếm kho tri thức,
mời thành viên.

Server được xây dựng trên [FastMCP](https://gofastmcp.com): nó phục vụ giao thức và
các endpoint OAuth 2.1, còn AgenticOS cung cấp các công cụ và mọi quyết định đằng sau
một lần đăng nhập.

Client đăng nhập qua trình duyệt: nó tự đăng ký, mở trang đồng ý của console, nơi bạn
chọn tổ chức và những gì client được làm, rồi nhận một token có hiệu lực một giờ và
tự gia hạn. Không phải dán khóa ở đâu cả.

Việc đăng ký không cần thông tin xác thực, nên nó bị giới hạn theo từng địa chỉ giống
như đăng nhập, và một client mà không ai hoàn tất đăng nhập sẽ bị xóa sau một ngày.

Trong console, **Cài đặt → MCP client** hiển thị URL của server này và đúng lệnh hoặc cấu hình cho Claude Code, Codex, Claude Desktop, Cursor và VS Code, cho cả hai cách đăng nhập.

```bash
claude mcp add --transport http agenticos https://<your-deployment>/mcp
```

Hoặc kết nối bằng một [khóa API của tổ chức](api.md#organization-api-keys), cho client
không thể mở trình duyệt:

```bash
claude mcp add --transport http agenticos https://<your-deployment>/mcp \
  --header "Authorization: Bearer $AGENTICOS_KEY"
```

Kết nối hành động dưới danh nghĩa thành viên đã cấp khóa, trong phạm vi quyền của khóa.
Mỗi công cụ là một lần gọi tới [API công khai](api.md) bằng khóa đó, nên nó bị từ chối,
giới hạn tần suất và ghi kiểm toán đúng như cùng yêu cầu đó qua HTTP; một lời từ chối
dự kiến trả về một lỗi tường minh nêu tên quyền còn thiếu.

Việc duyệt tác vụ định kỳ và mục theo dõi cá nhân yêu cầu scope tường minh `personal:consent`, được chọn trong mục **Tùy chỉnh** khi cấp khóa hoặc ủy quyền một MCP client. Nó bị loại khỏi mọi thiết lập sẵn, kể cả **Toàn quyền truy cập**. Xác nhận này cho phép thông tin xác thực duyệt các tác vụ định kỳ và mục theo dõi lâu dài dùng kết nối và dữ liệu cá nhân của bạn; các scope thông thường `agents:run` và `runs:view` thì không. Các khóa và ủy quyền MCP hiện có không tự động được cấp sự đồng ý cá nhân.

Kiểm tra kết nối sẽ cập nhật các công cụ đã phát hiện và trạng thái. Vì vậy `test_my_connection` yêu cầu xác nhận mới ở mỗi lần gọi.

| Công cụ | Cần |
| --- | --- |
| `whoami` | — |
| `list_agents`, `get_agent`, `list_capabilities`, `get_capability`, `list_models`, `search_mcp_servers` | `agents:view` |
| `create_agent_draft`, `update_agent_draft`, `test_agent_draft` | `agents:edit` |
| `list_sandbox_connections`, `list_sandbox_runtimes`, `get_sandbox_policy` | `connections:view` |
| `list_org_connections` | `mcp:manage` |
| `list_mcp_connection_tools`, `get_mcp_connection_tool` | `mcp:manage` (tổ chức); các kết nối cá nhân của chính mình (khóa: `agents:run`) |
| `publish_agent` | `agents:publish` trên agent đó |
| `discard_agent_draft` | `agents:edit`, trên một bản nháp bạn sở hữu và chưa từng được xuất bản |
| `run_agent` | `agents:run` |
| `list_routines` | `agents:view` |
| `create_routine`, `run_routine_now` | `agents:run` trên agent; trong run của chính một agent, `create_routine` có thể bỏ `agent_id` để chỉ agent đó |
| `update_routine`, `delete_routine` | người tạo tác vụ định kỳ, hoặc `agents:edit` trên agent của nó |
| `list_runs`, `get_run`, `read_run_transcript`, `read_run_tool_call`, `read_conversation`, `read_conversation_tool_call`, `list_conversations`, `get_spend` | `runs:view` |
| `create_conversation` | `agents:run` |
| `update_proactivity_settings` | `org:settings`, `budgets:manage` |
| `list_knowledge_bases`, `search_knowledge` | `collections:view` |
| `list_embedding_models` | — |
| `create_knowledge_base`, `add_document` | `collections:edit` |
| `list_skills` | `skills:view` |
| `create_skill` | `skills:edit` |
| `get_skill`, `list_skill_versions`, `get_skill_version` | `skills:view`; các agent mà người gọi không nhìn thấy chỉ được đếm |
| `update_skill`, `add_skill_resource` | `skills:edit` |
| `list_skill_improvements`, `get_skill_improvement` | `skills:view` và `runs:view` |
| `estimate_skill_improvement`, `start_skill_improvement`, `estimate_next_skill_improvement_step`, `run_next_skill_improvement_step`, `retry_skill_improvement_step`, `accept_skill_improvement`, `end_skill_improvement` | quyền sửa skill và `runs:view`; ghim các agent kém hơn cần thêm `agents:publish` trên từng agent |
| `change_skill_version` | quyền sửa agent; đưa vào hoạt động cần thêm `agents:publish` |
| `list_skills_behind_main` | `skills:view` |
| `estimate_skill_update_check`, `start_skill_update_check`, `estimate_skill_catch_up`, `start_skill_catch_up` | quyền sửa skill và `runs:view`; kiểm tra cập nhật cần thêm quyền truy cập agent |
| `return_skill_fork_to_main` | quyền sửa từng agent; đưa vào hoạt động cần thêm `agents:publish` |
| `list_context_files`, `get_context_file` | `context:view` |
| `create_context_file`, `update_context_file` | `context:edit` |
| `list_projects` | `projects:view` |
| `get_project` | quyền truy cập dự án đó |
| `create_project` | `projects:edit` |
| `list_members` | `members:view` |
| `invite_member` | `members:manage` và `roles:manage` |
| `list_my_connections`, `test_my_connection`, `set_my_language`, `set_my_profile` | — (của chính người gọi; khóa cần `agents:run` cho `test_my_connection`) |
| `list_improvements`, `get_improvement` | quyền đọc agent; các chủ đề tri thức của phiên cần thêm `runs:view`, việc liệt kê mọi phiên đang mở mà không nêu agent cũng vậy |
| `estimate_improvement`, `start_improvement`, `use_attempt`, `accept_improvement`, `estimate_next_improvement_step`, `run_next_improvement_step`, `estimate_improve_again`, `improve_again`, `end_improvement` | quyền sửa agent và `runs:view`; bắt đầu cần thêm `datasets:run`, xuất bản cần `agents:publish` |
| `list_datasets` | `datasets:view` |
| `get_eval_run` | `runs:view` |
| `estimate_knowledge_draft`, `draft_knowledge_topic` | `runs:view` và quyền sửa kho tri thức của chủ đề |
| `list_watches`, `delete_watch` | các mục theo dõi của chính người gọi |
| `create_watch`, `update_watch` | chính người đó - đã đăng nhập, qua khóa hoặc MCP token do họ cấp, hoặc trong cuộc trò chuyện riêng của họ; cần `agents:run` khi chọn một agent |

Công cụ `read_conversation` của nền tảng bỏ qua các lượt bị guardrail từ chối và các
đoạn trích trả lời được trích dẫn. `list_conversations` bỏ qua các cuộc trò chuyện có
lượt bị từ chối, để tiêu đề được tạo tự động không thể lặp lại nội dung của chúng cho
một model. Console vẫn giữ bản ghi đầy đủ cho người đọc được ủy quyền.

Các công cụ Improve và đánh giá gọi tới các route chưa thuộc API công khai: chúng trả
lời Architect trong ứng dụng và MCP client đăng nhập bằng OAuth, và từ chối khóa API
của tổ chức như một route của console. Chúng là các hành động riêng của
[trình hướng dẫn Improve](authoring.md#the-improve-wizard), nên các bước kiểm tra của
nó được áp dụng, và Architect chỉ dùng các hành động có thay đổi khi được yêu cầu. Một
MCP client cũng có thể bắt đầu, chấp nhận, xuất bản và kết thúc phiên; ở đó, lời nhắc
phê duyệt của chính client đóng vai trò của thẻ phê duyệt trong Architect.

Khám phá dự án bằng `list_projects` chỉ trả về id và tên dự án. Đọc chỉ dẫn và cấu
hình của một dự án đã chọn bằng `get_project`. Đây là thao tác chỉ đọc và chạy không
cần phê duyệt dưới `writes`, tùy theo quyền truy cập hiện có của người gọi đối với dự
án đó.

Một agent có thể được xây dựng trọn vẹn tại đây: soạn nháp, sửa, chạy thử bản nháp
chưa xuất bản bằng `test_agent_draft` - một run thử, có tính budget và được ghi lại,
bị từ chối kèm lý do khi bản nháp sẽ không xuất bản được - và xuất bản bằng
`publish_agent`, chạy các bước kiểm tra mà nút **Xuất bản** của console chạy.
`cron_expression` của một tác vụ định kỳ được tính theo UTC. `set_my_language` đổi
ngôn ngữ console của người gọi (`en`, `pl` hoặc `de`) trên mọi thiết bị họ đăng nhập,
và `set_my_profile` lưu vai trò của họ và việc họ đang làm, điều mà mọi agent sẽ được
cho biết từ đó về sau. `create_skill` lưu một quy trình đã hoạt động tốt thành một
[skill](skills.md), cho yêu cầu kiểu "biến cái này thành skill".

Cố ý không có: chạm vào thông tin xác thực, và xóa bất cứ thứ gì ngoài một bản nháp
agent do chính người gọi tạo và chưa từng xuất bản - cách hoàn tác một bản nháp tạo
nhầm - hoặc một tác vụ định kỳ. Các ứng dụng đã kết nối được liệt kê trong
**Cài đặt → MCP client**, nơi ngắt kết nối một ứng dụng sẽ chấm dứt quyền truy cập của
nó và mọi token nó đang giữ. Các lần gọi có thay đổi sẽ chờ phê duyệt, như giải thích
[bên dưới](#which-calls-wait-for-a-person).

Các công cụ bản nháp nhận cả liên kết capability có cấu hình lẫn id thuần. Ví dụ,
`capabilities: [{id: sandbox, config: {backend: service,
include_execute: true}}]` cho một agent lập trình một shell trên host sandbox mặc định
của tổ chức. `list_capabilities` trả về `config_schema` của từng capability;
`list_sandbox_connections`, `list_sandbox_runtimes` và `get_sandbox_policy` xác định
các host khả dụng, bí danh runtime và giới hạn của host trước khi chọn cài đặt. Một
sandbox chỉ có tệp (`state`) không thể thực thi lệnh.

`update_agent_draft.add_capabilities` upsert các liên kết: trường bị bỏ qua giữ nguyên
giá trị, còn một `config` được cung cấp tường minh sẽ thay thế toàn bộ config đó. Hãy
đọc bản nháp hiện tại trước để giữ các cài đặt bạn vẫn cần. Cả hai công cụ bản nháp
đều nhận `mcp_servers`: id kết nối của tổ chức từ `list_org_connections`, hoặc khóa
danh mục cá nhân từ `search_mcp_servers`. Một id kết nối cá nhân không bao giờ được
nằm trong một spec dùng chung. Danh sách liên kết MCP được thay thế toàn bộ; `[]` ngắt
mọi kết nối. Việc tạo cũng nhận `skill_ids` và `collection_ids`. Kiểm thử và xuất bản
vẫn giữ cùng các quy tắc kiểm tra hợp lệ và phê duyệt.

### Giao nó cho một agent { #giving-it-to-an-agent }

Cùng server đó cũng là một liên kết MCP mà agent nào cũng có thể có, để agent trả lời
được "hôm qua cái gì thất bại" hay "những agent nào dùng kho tri thức này" từ chính dữ
liệu của nền tảng. Trong Builder, nó là thẻ đầu tiên dưới **Server MCP**, mang tên
của bản triển khai này; bật nó lên sẽ liên kết nó dưới dạng
`mcp_servers: [{account: platform, approval: writes}]`.

- **Nó hành động dưới danh nghĩa người mà agent đang chạy cho.** Một run tạo ra một
  thông tin xác thực ngắn hạn mang quyền của người đó, nên agent của một Người xem chỉ
  đọc được những gì Người xem đọc được và không tạo được gì. Không có gì mới được cấp,
  và khi không có ai đứng sau run - một widget công khai, một lịch không hành động cho
  ai - liên kết sẽ không có mặt.
- **Các thay đổi dùng mặc định tin cậy của nền tảng.** Bản nháp và bản ghi thông
  thường chạy không cần xác nhận; các hành động có hệ quả và việc có thể tạo công việc
  mới cho agent thì sẽ hỏi. `set_my_language` và `set_my_preferences` không bị chặn.
  Người soạn có thể yêu cầu xác nhận cho các thao tác vốn không cần mặc định. Xem
  [các quy tắc phê duyệt](#which-calls-wait-for-a-person).

- **Có thể thu hẹp công cụ** trong phần cài đặt của thẻ, nơi nhóm chúng theo đối
  tượng mà chúng làm việc - bảng, công việc, quy trình, agent, kho tri thức, skill, dự
  án, tự động hóa, ứng dụng, run, kết nối và tài khoản - và đánh dấu mỗi công cụ có
  thay đổi bằng một biểu tượng giải thích điều đó khi rê chuột.
- **Mỗi công cụ chạy tự do hoặc hỏi trước.** Điều khiển của một nhóm đặt cho mọi công
  cụ trong nhóm, và nút khiên bên cạnh một công cụ đặt cho riêng công cụ đó. Spec lưu
  cài đặt riêng của một công cụ trong `tool_approval` của liên kết, với khóa là tên
  công cụ; thao tác xuất bản từ chối tên mà nền tảng không cung cấp. Cho một thay đổi
  chạy tự do là quyết định chỉ về công cụ đó: mặc định của liên kết vẫn ở `writes`,
  hoặc `all` khi mọi thao tác đọc đều hỏi, nên một thao tác đọc mà nền tảng thêm sau
  này cũng sẽ hỏi.
- **Một số công cụ luôn hỏi.** `invite_member` và `update_proactivity_settings` thay
  đổi ai có thẩm quyền trong tổ chức, và chúng chạy với thẩm quyền của người mà agent
  đang chạy cho, không phải của người soạn agent - nên một agent do Builder xuất bản
  không thể mời một Quản trị viên thông qua run của Chủ sở hữu mà không hỏi. Nút khiên
  của chúng không thể tắt, và thao tác xuất bản từ chối `never` trên bất kỳ công cụ
  nào trong hai công cụ này. Mỗi lần gọi chờ câu trả lời riêng: cả **Duyệt tất cả** lẫn
  một quyết định đã ghi nhớ đều không cho phép nó chạy.

Mẫu **AgenticOS** liên kết nó theo cách này, và mọi agent tạo từ đầu cũng vậy, nên
ngay từ đầu agent đã có thể tra cứu nền tảng - và thiết lập một tác vụ định kỳ, hoặc
đổi ngôn ngữ console khi được yêu cầu.

Trong run của chính một agent, `whoami` còn trả về `run_agent_id`, agent mà run thuộc
về, và `create_routine` không có `agent_id` sẽ lên lịch cho agent đó. Một khóa API hoặc
một MCP client không có agent như vậy và phải nêu tên một agent. Một bên được ủy
quyền bỏ trống trường này sẽ lên lịch cho agent mà thông tin xác thực của nó được cấp
cho, tức agent đã bắt đầu run.

### Desktop, di động và môi trường cục bộ { #desktop-mobile-and-local-environments }

Server MCP của nền tảng giải thích cùng những phân biệt về ứng dụng và môi trường như các run của agent: Desktop có thể dùng một thư mục cục bộ, trình duyệt, model hoặc dịch vụ HTTP MCP đã được phê duyệt và được chọn cho cuộc trò chuyện. Di động không cung cấp khả năng thực thi như desktop. Vẫn cần một sự cấp quyền gốc trên thiết bị; MCP không thể chọn thư mục hay cấp quyền truy cập thay cho người dùng.

`create_project` nhận `backend` (`auto`, `state`, `service`) và một `sandbox_connection_id` tùy chọn cho workspace dùng chung trên server. Backend mà nó trả về không mô tả lựa chọn Máy tính cá nhân. Thư mục cục bộ vẫn tách biệt với các tệp tải lên dùng chung, và các câu trả lời trong cuộc trò chuyện dùng chung vẫn có thể tiết lộ nội dung cục bộ. Hướng dẫn của Architect bao gồm các trang Desktop, Di động và Sandbox; mỗi run được thông báo về các tài nguyên cục bộ thực sự được chọn sau khi kiểm tra hợp lệ.

## Những gì MCP không mang lại cho bạn { #what-mcp-does-not-get-you }

- **Một bảo đảm về độ bao phủ.** Các mục danh mục là metadata. Công cụ là của nhà cung
  cấp, và chúng có thể thay đổi mà bạn không hay biết giữa lượt này và lượt sau.
- **Phê duyệt hiểu được công cụ làm gì.** Chính sách `writes` của một liên kết tin
  rằng server đánh dấu đúng các công cụ chỉ đọc; một công cụ được đánh dấu chỉ đọc mà
  lại thay đổi dữ liệu sẽ chạy mà không hỏi. Hãy dùng `all` cho server bạn không kiểm
  soát, và thu hẹp `allowed_tools`. Xem [lần gọi nào phải chờ](#which-calls-wait-for-a-person).
- **Phân bổ chi phí.** Những gì server làm ở phía nó không nằm trong
  [budget](governance.md#budgets) của nền tảng này. Chỉ có token của model là nằm
  trong đó.

## Tóm tắt { #recap }

- Một server MCP là **một URL do ai đó dán vào**, và công cụ của nó xuất hiện mà không
  cần triển khai lại.
- Kết nối **cá nhân** tới được trợ lý của một thành viên; chỉ kết nối **tổ chức** mới
  được nêu trong một spec đã xuất bản.
- Mọi địa chỉ trong luồng OAuth đều được **kiểm tra và ghim**, kể cả những địa chỉ do
  server từ xa chọn.
- Token không bao giờ đi theo URL đã bị đổi, kết nối bị tắt không phát token nào, và
  xóa một kết nối sẽ hủy đăng ký những gì nó đã đăng ký.
- Một server không truy cập được sẽ bị **bỏ qua**, không phát sinh lỗi — lượt đó trả
  lời mà không có các công cụ đó.

Việc làm mới OAuth sở hữu một transaction ngắn và độc lập: nó khóa và kiểm tra lại tài khoản, xoay vòng thông tin xác thực và commit trước khi trả về token. Việc hủy sẽ chờ đơn vị này hoàn tất; một lần rollback của run sau đó không thể hoàn tác nó. Nếu việc lưu thất bại sau khi nhà cung cấp đã xoay vòng, yêu cầu thất bại một cách tường minh và tài khoản có thể cần được ủy quyền lại. Việc thăm dò hộp thư giữ một advisory lock riêng cho từng tài khoản; mỗi hộp thư commit con trỏ của nó cùng với các lần kích hoạt đã xếp hàng, và một phản hồi sai định dạng chỉ rollback phần việc của hộp thư đó.

Việc xếp lịch kiểm tra tình trạng dùng một mốc thời gian riêng có chỉ mục. Gia hạn thông tin xác thực OAuth hay thăm dò hộp thư không thể làm lùi lần kiểm tra tình trạng tiếp theo của một server. Sau migration, các server hiện có vào hàng đợi với trạng thái chưa từng được kiểm tra.

## Xây dựng quy trình và bảng { #workflow-and-table-tools }

Server MCP của nền tảng cũng cung cấp các công cụ cho quy trình và Virtual Table. Bắt đầu với `list_workflow_definitions`, `get_workflow_definition`, `list_workflow_nodes` và `get_workflow_node`. Tạo và lưu các đồ thị riêng tư bằng `create_workflow_draft` và `update_workflow_draft`, giữ nguyên `expected_revision`. `test_workflow_draft` nhận một `entry_node_id` tùy chọn; hãy xem `get_workflow_execution` và `get_workflow_execution_steps` trước khi khẳng định thành công. Việc kiểm thử có thể gọi API thật và ghi dữ liệu. `publish_workflow` kích hoạt các điểm vào đã cấu hình, yêu cầu các quyền xuất bản hiện có, và giữ kín các bí mật ký dùng một lần khỏi model. Xuất bản không có người giám sát vẫn yêu cầu một phiên của con người; một khóa API không thể giữ thẩm quyền của một người.

Dùng `get_workflow_input_schema` trước `run_workflow` để xem hợp đồng đầu vào đã xuất
bản mà không thực thi. Nó nhận `workflow_id` và một `version_id` tùy chọn, trả về cùng
các hợp đồng `input_schema` theo từng điểm vào như
[endpoint khám phá HTTP](api.md#running-a-workflow). Chọn `entry_node_id` mong muốn
và gửi các `fields` tương ứng. Hợp đồng JSON Schema Draft 2020-12, các trường đơn giản
kiểu cũ và đầu vào không định kiểu đều dùng chung định dạng khám phá này; bước tiếp
nhận kiểm tra hợp lệ theo phiên bản được tiếp nhận cho run.

Công cụ MCP chỉ trả về các điểm vào Manual/API mà `run_workflow` đi kèm có thể khởi
chạy. Các hợp đồng Form và Called by a workflow vẫn có qua khám phá HTTP cho các bề mặt
tiếp nhận riêng của chúng.

`get_workflow_input_schema` từ chối phản hồi lớn hơn 32 KiB JSON đã mã hóa, tính cả
mọi điểm vào được trả về. Nó không bao giờ trả về một hợp đồng không đầy đủ. Hãy xem
các hợp đồng lớn hơn qua endpoint HTTP, bên ngoài ngữ cảnh của model.

Với các bản ghi vận hành, dùng `list_virtual_tables`, `get_virtual_table`, `create_virtual_table`, `update_virtual_table_schema`, `query_virtual_table`, `add_virtual_table_record` và `update_virtual_table_record`. Thao tác ghi schema và bản ghi giữ nguyên kiểm tra revision. Mọi công cụ dùng tổ chức, quyền và quyền truy cập tài nguyên được cấp của người gọi; các thao tác ghi bản nháp/bản ghi thông thường dùng mặc định tin cậy, còn thay đổi schema, thực thi và xuất bản luôn hỏi. Các skill workflow-builder và virtual-tables của Architect giải thích cách chọn trình kích hoạt, cách bọc một HTTP API có tài liệu khi thư viện MCP chưa có tích hợp, và cách liên kết một quy trình có thể gọi đã xuất bản với một agent. Thông tin xác thực được cấu hình trong giao diện vault, không bao giờ được nhúng vào đồ thị hay đầu ra của model.

Quy trình và Bảng dùng server MCP nền tảng AgenticOS làm giao diện công cụ chung. Chỉ cho phép những công cụ mà agent cần. `run_workflow` khởi chạy một quy trình đã xuất bản và trả về run đã được tiếp nhận; hãy thăm dò `get_workflow_execution` để lấy kết quả. Công cụ bảng bao gồm `get_virtual_table_record`, `virtual_table_record_exists`, `upsert_virtual_table_record`, `delete_virtual_table_record` và `list_virtual_table_views`. Cập nhật và xóa dùng revision đã đọc, thao tác ghi bản ghi thông thường chạy mặc định, trong khi xóa luôn hỏi và việc thực thi công việc giữ mức sàn có điều kiện của nó. Việc liệt kê chế độ xem đã lưu dùng cùng API công khai đã xác thực và các bước kiểm tra quyền truy cập bảng. Các liên kết Workflows kiểu cũ vẫn sửa được. Capability Tables đã bị gỡ: các quyền ứng dụng đã lưu được chuyển sang `table_bindings`, và thao tác trên bảng yêu cầu một kết nối MCP nền tảng tường minh.

Các lời từ chối API dự kiến trả về một `error` envelope tường minh với mã trạng thái HTTP, mã lỗi, thông báo và chi tiết trường an toàn. Đây là một thao tác bị từ chối, không bao giờ là một lần ghi thành công. Envelope vẫn hiển thị trong lịch sử trò chuyện; các lỗi server bất ngờ vẫn dùng lỗi MCP đã che. Bản nháp quy trình mới có thể dùng `prepare_workflow_draft` để xem lại bảng và đồ thị cùng lúc. `check_workflow_draft` chỉ đọc sẽ kiểm tra hợp lệ mà không thực thi hành động nào. Làm mới một Architect chưa bị sửa đổi cũng sẽ cài đặt và liên kết các skill workflow-builder và virtual-tables của nó, giữ nguyên các liên kết hiện có và từ chối ghi đè các thay đổi bản nháp đang chờ.

Với các Architect hiện có đã được tùy chỉnh, chạy `uv run agenticos cmd refresh-assistant --org <organization-id> --workflow-support`.

## Soạn Ngữ cảnh và skill { #context-and-skill-authoring }

Dùng `get_skill` trước `update_skill`; các trường bị bỏ qua giữ nguyên giá trị.
`add_skill_resource` đính kèm một tài liệu tham chiếu hoặc mẫu dạng văn bản, không phải
một script được thực thi. Khám phá Ngữ cảnh bằng `list_context_files`, xem nội dung và
chế độ của nó bằng `get_context_file`, và dùng `create_context_file` hoặc
`update_context_file` để lưu tài liệu thường trực có trọng tâm. Chọn `inject` cho ngữ
cảnh prompt ở mọi run và `link` để truy cập khi cần. Cả hai công cụ bản nháp agent đều
nhận `context_ids`; danh sách được cung cấp thay thế toàn bộ danh sách liên kết. Sửa
một tệp Ngữ cảnh đã liên kết sẽ ảnh hưởng tới run tiếp theo; thay đổi liên kết trong
bản nháp cần xuất bản. Quyền thông thường và phê duyệt thao tác ghi vẫn có hiệu lực.

### Thẩm quyền theo nguồn của tài khoản đã kết nối { #connected-account-source-authority }

Một tài khoản Google được kết nối qua OAuth client của một tổ chức chỉ có thể được dùng trong tổ chức đó. Việc dùng cá nhân còn yêu cầu tư cách thành viên hiện tại. Xoay vòng hoặc gỡ client đó sẽ vô hiệu hóa sự cấp quyền đã sao chép cho tới khi người đó kết nối lại. Các thao tác kết nối, kết nối lại và ngắt kết nối tài khoản của tổ chức đều được ghi kiểm toán. Dữ liệu xuất cá nhân bao gồm metadata của tài khoản, không bao giờ bao gồm token hay client secret.

Migration `0293_connected_account_sources.py` giữ các sự cấp quyền cá nhân cũ không xác minh được ở trạng thái ngắt kết nối cho tới khi có sự đồng ý lại. Hạ cấp migration này sẽ gỡ các sự cấp quyền tài khoản đã kết nối cá nhân vì các phiên bản cũ hơn không thể thực thi tenant nguồn của chúng; các kết nối MCP thông thường vẫn giữ nguyên.

Các lần tạm dừng chờ phê duyệt Mirage ghim danh tính tài khoản và thế hệ thông tin xác thực. Thay đổi một trong hai trong khi run đang chờ sẽ cần một run và một phê duyệt mới. Các lần rà soát nguồn của tác vụ định kỳ gắn với cùng các thế hệ đó, và các thao tác ghi và lệnh terminal yêu cầu sự đồng ý về tác động của tác vụ định kỳ kể cả khi phê duyệt ghi theo từng mount bị tắt.

Gỡ một thành viên sẽ thu hồi vĩnh viễn các sự cấp quyền cá nhân của họ được cấp qua tổ chức này; mời họ trở lại cần sự đồng ý mới.

## Khám phá có giới hạn và xem xét run { #bounded-discovery }

Khám phá qua MCP nền tảng trả về bản tóm tắt trước hợp đồng đầy đủ. `list_org_connections` và `list_my_connections` nhận `q`, `limit` (1–50, mặc định 20) và `skip`; hãy đi theo `next_skip` cho tới khi nó là null. Chúng bỏ qua schema công cụ đã lưu đệm và mảng mức sử dụng của agent. `tool_count: null` nghĩa là chưa có danh mục nào được ghi lại, còn số không nghĩa là một danh mục trống đã được ghi lại. `allowed_tool_count` là null nghĩa là kết nối không có danh sách cho phép công cụ. `list_my_connections(include_tools=true)` vẫn dùng được cho phản hồi nhỏ nhưng từ chối payload lớn hơn 64 KiB.

Dùng `list_mcp_connection_tools(connection_id, account, q, limit, skip)` để tìm công cụ trên một kết nối truy cập được. Nó trả về tên, đoạn trích mô tả có giới hạn, trạng thái danh sách cho phép và `read_only_hint` tường minh của server. Null nghĩa là server không khai báo; điều đó không chứng minh là có ghi. `get_mcp_connection_tool` trả về một hợp đồng đầy đủ đã lưu đệm, bao gồm input schema. Schema null nghĩa là nó không được lưu giữ; không có nghĩa là không có đối số. Cả hai lần gọi đều đọc danh mục được ghi lại gần nhất mà không thực thi công cụ hay thăm dò server; hãy kiểm tra `last_checked_at` và `tools_cached`. Đọc của tổ chức yêu cầu `mcp:manage`; đọc cá nhân bị giới hạn trong các kết nối của chính người gọi.

`list_capabilities(q, limit, skip)` trả về bản tóm tắt; gọi `get_capability(capability_id)` trước khi cấu hình một capability để đọc schema, giá trị mặc định và hợp đồng công cụ của nó. `list_skills` mặc định 20 mục, chuyển `q` tới API và bỏ qua đoạn trích nội dung. `get_skill` đọc nội dung; `include_usage=true` thêm các agent đang dùng skill đó. Các phản hồi khám phá này có budget 64 KiB và từ chối phần vượt quá một cách tường minh, kèm hướng dẫn thu hẹp yêu cầu. Chúng không âm thầm bỏ các trường schema bắt buộc. Các MCP client hiện có đọc cấu hình trực tiếp từ danh sách phải chuyển sang các công cụ chi tiết này và đi theo phân trang. Các phản hồi REST của console không thay đổi.

Để chẩn đoán, `list_runs` nhận các bộ lọc trạng thái, bề mặt, phiên bản đã cố định và ngày có múi giờ. Chỉ riêng các lỗi trong quá khứ không chứng minh rằng phiên bản hiện tại bị lỗi. `read_conversation` vẫn chỉ giới hạn trong các cuộc trò chuyện của chính người hỏi. Dùng `read_run_transcript` cho một run được ủy quyền, kể cả run của đồng nghiệp hoặc run của kênh, theo chính sách `runs:view` hiện có. Nó bỏ các lượt bị guardrail từ chối trước khi phân trang và loại trừ các câu trả lời được trích dẫn.

Chỉ số tin nhắn của nó tham chiếu tới bản ghi đã lọc đó. Nó trả về các cửa sổ văn bản có giới hạn và metadata của lần gọi công cụ, không phải mọi đối số và kết quả. Hãy đi theo `next_skip`, `next_offset` và `next_tool_skip`; dùng `limit=1` để đọc tiếp một tin nhắn dài. `read_run_tool_call` đọc một cửa sổ có giới hạn của `args` hoặc `result` của một lần gọi được chọn, xác minh id tin nhắn vẫn khớp với trang đã lập chỉ mục, và không bao giờ thực thi nó. Một kết quả đã ghi mà không còn khả dụng sẽ là null. Không có quyền truy cập bổ sung nào vào các cuộc trò chuyện riêng tư được cấp.

Việc tra cứu Improve theo tên agent kiểm tra mọi trang agent trước khi chọn kết quả khớp hoặc báo không rõ ràng, thay vì mặc định rằng 100 agent đầu tiên là toàn bộ danh mục.

`read_conversation` dùng cùng các cửa sổ tin nhắn và metadata công cụ có giới hạn như khi xem xét run, mặc định 10 tin nhắn. `read_conversation_tool_call` đọc một payload đã ghi được chọn, kể cả các tin nhắn cũ không có run ID, qua API cuộc trò chuyện giới hạn theo chủ sở hữu không thay đổi. Các MCP consumer hiện có phải đi theo phần tiếp nối của cửa sổ thay vì chờ kết quả công cụ đầy đủ ngay trong phản hồi.

## Plugin cho AI client và công cụ vòng đời { #ai-client-plugin-and-lifecycle-tools }

Dùng [hướng dẫn AI client](howto/operate-with-ai.md) để cài đặt plugin, cấu hình các
phụ thuộc, phát hành agent qua đánh giá và môi trường, hoặc cài đặt các gói giải pháp
đã được rà soát. Khám phá Contract-1 phân biệt tính năng của server với scope đã được
cấp. Khám phá tham chiếu vault trả về ID và metadata, không bao giờ trả về giá trị hay
gợi ý; việc nhập thông tin xác thực vẫn diễn ra trong console. Các thao tác mới chỉ
dành cho trợ lý yêu cầu OAuth.

## Kết quả có giới hạn và tùy chọn cá nhân { #bounded-results-and-personal-preferences }

MCP contract 2 giữ cho việc khám phá gọn nhẹ: tìm kiếm trước, mặc định dùng trang 10
mục, và đi theo `next_skip`. Danh sách trả về metadata; các công cụ chi tiết có tên
đọc một test case, nội dung Ngữ cảnh, tệp skill, model/provider, môi trường, nút quy
trình hoặc bước thực thi. `get_authoring_schema` cung cấp các hợp đồng đầu vào lớn khi
cần; API vẫn kiểm tra hợp lệ đầu vào đầy đủ. Một bản tóm tắt metadata không phải là một
đồ thị quy trình sửa được: hãy đọc toàn bộ đồ thị và giữ các liên kết trước khi thay
thế.

Kết quả thành công được giới hạn ở 16 KiB. Các lần đọc lớn sẽ cấp một `continuation`
có hiệu lực năm phút, gắn với thông tin xác thực, cho `read_platform_details`. Nó chỉ
có thể lặp lại đúng lần đọc đã được ủy quyền với các đối số ban đầu, và kiểm tra lại
quyền truy cập API. Hãy xem các con trỏ, yêu cầu các cửa sổ nội dung, đi theo offset
tiếp nối và ghim `expected_hash` vào `value_hash`. Ghép các mảnh JSON lại trước khi
phân tích. Một kết quả đã thay đổi hoặc handle đã hết hạn cần một lần đọc được ủy
quyền mới. Các lần ghi lớn trả về biên nhận danh tính/trạng thái; hãy đọc tài nguyên
đã lưu với quyền riêng của nó thay vì lặp lại thao tác ghi. Một biên nhận không chứng
minh rằng công việc nền đã hoàn tất.

Với các gói lớn, `prepare_solution` giữ chỗ một lần rà soát giới hạn theo chủ thể
trong 24 giờ; `install_solution` nhận `plan_id`, khóa cài đặt và hash manifest đã rà
soát của nó. Biên nhận cài đặt vẫn tồn tại lâu dài sau khi lần rà soát hết hạn.

`get_my_console_experience` đọc cách trình bày trang chủ trò chuyện và lời nhắc thiết
lập của tư cách thành viên trong tổ chức đang hoạt động: tính khả dụng, mặc định của
tổ chức, giá trị ghi đè cá nhân và giá trị thực tế. `set_my_console_experience(update)`
chỉ thay đổi các giá trị ghi đè cá nhân đó. Lựa chọn cho trang chủ trò chuyện là
`inbox`, `starters`, `greeting` và `feature_hints`; lựa chọn cho lời nhắc là `enabled`
và `snooze_days` (1, 3 hoặc 7).

Các trường bị bỏ qua giữ nguyên; một `null` lồng bên trong khôi phục việc kế thừa cho
lựa chọn đó, và `preferences: null` hoặc `reminders: null` đặt lại toàn bộ nhóm. Hàm
đặt không bị chặn, giống các tùy chọn console có thể đảo ngược khác. Nó không thể thay
đổi mức trần của bản triển khai, mặc định của tổ chức, tính chủ động của agent, quyền
hay phê duyệt, và giữ nguyên giao diện sáng/tối, phong cách và ngôn ngữ của tài khoản.
Cả hai công cụ đều yêu cầu tư cách thành viên cá nhân đang hoạt động của người gọi;
chúng không nhận bộ chọn người dùng hay tổ chức.

`get_my_preferences` đọc giao diện, phong cách và ngôn ngữ của người gọi.
`set_my_preferences` chỉ thay đổi các lựa chọn được cung cấp: giao diện `light`, `dark`
hoặc `system`; phong cách `standard`, `glass`, `graphite`, `midnight` hoặc `paper`;
ngôn ngữ trong enum được công cụ hỗ trợ. Kết quả trong cuộc trò chuyện áp dụng ngay;
các console khác đang mở đồng bộ tùy chọn trong khoảng mười giây khi đang hiển thị.
Cài đặt ghi cùng các lựa chọn tài khoản đó. Các tài khoản hiện có giữ mặc định của
thiết bị cho tới khi một lựa chọn được lưu; migration `0344_user_appearance.py` thêm
các cột cho phép null.

Một lựa chọn có chủ ý vẫn được lưu kể cả khi màn hình đã dùng giá trị đó; hãy chọn lại để thử lại một lần lưu thất bại.

Biên nhận run lớn giữ nguyên `parked`, bao gồm ID của các phê duyệt đang chờ. Nếu các
lần gọi đang chờ không vừa, phản hồi giữ tối đa mười danh tính phê duyệt,
`parked_total` và một `approval_review_url` cho console. `approval_details_omitted`
nghĩa là các đối số chưa đầy đủ: hãy xem các lần gọi đầy đủ ở đó trước khi quyết định;
không bao giờ duyệt từ phản hồi rút gọn.

## Quản trị qua MCP { #administration-through-mcp }

Tìm trong `list_administration_actions` theo tác vụ hoặc trường, rồi dùng
`get_administration_schema` để lấy đường dẫn và nội dung của hành động đã chọn. Danh
mục bao gồm cài đặt bản cài đặt, cập nhật, chẩn đoán và mức sẵn sàng của push, cùng
với cài đặt tổ chức, thời gian lưu giữ, AI Architect, agent hệ thống, thành viên, phòng
ban và lời mời. Các trang chứa metadata; `read_administration` lấy cấu hình được chọn
với cùng các cửa sổ chi tiết có giới hạn như các lần đọc MCP khác.

Hành động cấp tổ chức yêu cầu các quyền tổ chức hiện có và luôn gắn với tổ chức đã kết
nối. `change_organization` không thể nâng một quản trị viên tổ chức thành quản trị viên
bản cài đặt. Đọc cấu hình AI Architect hoặc agent hệ thống không tạo tài nguyên nào.
Cài đặt hoặc làm mới các trợ lý đi kèm là một thao tác ghi tường minh; nó có thể xuất
bản các mặc định đã sẵn sàng.

Hành động cấp bản cài đặt yêu cầu cả cờ quản trị ứng dụng hiện hành của người dùng lẫn
một sự cấp quyền OAuth tường minh `deployment:admin`. Màn hình đồng ý chỉ hiển thị cho
quản trị viên ứng dụng một ô đánh dấu riêng, ban đầu không được chọn. Hãy ủy quyền lại
một kết nối hiện có để thêm scope này. Nó nằm ngoài quyền và các thiết lập sẵn của tổ
chức. Agent nội bộ, tác vụ định kỳ và khóa API thông thường không bao giờ kế thừa nó;
`change_deployment` bị loại khỏi toolset của agent nội bộ.

Dùng `change_deployment` cho các thao tác ghi cấp bản cài đặt và đọc lại hành động đã
chọn. Chuẩn bị, áp dụng và hủy cập nhật là các hành động riêng biệt: được chấp nhận
không có nghĩa là bản cập nhật đã hoàn tất. Xác thực MCP vẫn khả dụng trong lúc bảo trì
để một client được ủy quyền có thể mở lại bản cài đặt; các thao tác API thông thường
vẫn bị chặn. Mất cờ quản trị ứng dụng sẽ chặn yêu cầu cấp bản cài đặt tiếp theo, kể cả
khi token vẫn liệt kê scope được cấp ban đầu.

Nhập private key APNs và tải lên logo/favicon dạng nhị phân sẽ trả về một bước chuyển
giao an toàn sang console. Giá trị bí mật và byte hình ảnh nằm ngoài ngữ cảnh của
model. Các cài đặt do môi trường sở hữu vẫn chỉ đọc. Thương hiệu console được lấy qua
bộ nhớ đệm frontend có thể mất tới năm phút để phản ánh một thay đổi trực tiếp qua MCP.
