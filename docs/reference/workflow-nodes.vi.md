---
source_sha: "c74fb3dc560a"
---

# Các nút quy trình { #workflow-nodes }

Mọi bước mà một quy trình có thể chứa, kèm cấu hình, dữ liệu nó đọc, kết quả nó
tạo ra và ý nghĩa của một lần thất bại. Bảng nút trong trình chỉnh sửa liệt kê
đúng các nút này từ cùng một registry. Tài liệu về các trường bên dưới được
sinh tự động từ mã nguồn.

Một vài quy tắc áp dụng cho mọi nút:

- **Cạnh quy định thứ tự, còn liên kết dữ liệu mang giá trị.** Các trường đầu vào
  của một nút được liên kết với đầu ra của các nút trước, với một giá trị cố định,
  hoặc với một tham chiếu tệp hay bảng.
  Xem [Cấu hình một nút](../workflows.md#configuring-a-node).
- **Đường dẫn vào một giá trị dạng tự do được kiểm tra khi nút chạy.** Payload của
  trình kích hoạt, một bản ghi đã ánh xạ và câu trả lời có cấu trúc của agent không
  có hình dạng cố định, nên một liên kết như `payload.email` được chấp nhận lúc xuất
  bản và được kiểm tra với đích của nó khi nút được điều phối. Giá trị không khớp sẽ
  làm run thất bại với `INVALID_BINDING`, và handler không bao giờ nhận được nó.
- **Tài nguyên được kiểm tra hai lần.** Việc xuất bản từ chối một bộ tài liệu, phiên
  bản agent, thông tin xác thực hoặc người nhận mà tác giả của đồ thị không truy cập
  được. Mỗi run lại kiểm tra lần nữa theo chủ thể của chính run đó, vì quyền truy cập
  có thể bị thu hồi trong khoảng thời gian giữa hai lần.
- **Loại tác động và việc thử lại** quyết định engine được làm gì sau một lần thất bại.
  Một bước `pure` hoặc `idempotent` sẽ được thử lại. Một bước có thể đã thực hiện tác
  động mà không đưa ra bảo đảm nào thì dừng lại chờ một người xử lý. Chính
  [chính sách](#error-handling) của nút quy định số lần thử lại, thời gian tối đa
  của một lần gọi và nơi một lần thất bại được chuyển tới.

## Trình kích hoạt { #triggers }

Một quy trình bắt đầu từ một trình kích hoạt, là nút mà đồ thị bắt đầu. Xuất bản một
phiên bản sẽ bật trình kích hoạt của nó; xem
[Khởi chạy quy trình từ bên ngoài console](../workflows.md#starting-a-workflow-from-outside-the-console).
Mỗi trình kích hoạt chuyển cho các bước sau nó dữ liệu mà bề mặt của nó dùng để khởi
động run, được cố định tại thời điểm run được tiếp nhận và tối đa
`WORKFLOW_RUN_MAX_INPUT_BYTES`. Một lần chạy thử khởi động với đầu vào có hình dạng khác
sẽ làm trình kích hoạt thất bại với `TRIGGER_INPUT_INVALID`. Trình kích hoạt thứ hai,
hoặc một trình kích hoạt không nằm ở điểm bắt đầu của đồ thị, sẽ bị từ chối khi xuất bản.

### core.input { #core-input }

**Yêu cầu API.** Khởi động từ một yêu cầu HTTP hoặc qua WebSocket. Nó chuyển cho đồ thị đầu vào của run dưới dạng `payload`, đúng như những gì bên gọi gửi, và ghi tên bề mặt vào `triggered_by`. Id của nó vẫn là `core.input`, nên một đồ thị được viết trước khi Thủ công và API tách riêng vẫn khởi động được từ API.

::: app.workflows.contracts.io.WorkflowInputPayload

**Các trường đầu vào** của nó biến đầu vào thành một hợp đồng. Một trường có tên, kiểu - văn bản, danh sách văn bản,
số, số nguyên, có hoặc không, ngày hoặc lựa chọn - và cho biết trường đó có bắt buộc hay không. Khi
không có trường cũng không có schema, run nhận bất kỳ đối tượng JSON nào. Khi có trường, **Bắt đầu run** hỏi từng trường theo tên,
một run có đầu vào thiếu một trường, gửi một trường sai kiểu hoặc gửi một trường không được khai báo
sẽ bị từ chối trước khi bắt đầu với `WORKFLOW_RUN_INPUT_INVALID`, và một liên kết tới
`payload.<field>` được kiểm tra kiểu khi xuất bản.

**Danh sách văn bản** (`string_list`) nhận một mảng JSON gồm các chuỗi, ví dụ
`{"devices": ["leaf-01", "leaf-02"]}`. Giá trị vô hướng và phần tử không phải chuỗi bị từ chối.
API chấp nhận mảng rỗng; một trường bắt buộc phải có mặt và không được là
`null`, còn một trường tùy chọn có thể bỏ qua hoặc là `null`. Các bước phía sau đọc
`payload.devices` như một mảng chuỗi.

Trong **Bắt đầu run**, **Chạy thử bản nháp** và các biểu mẫu công khai, hãy nhập mỗi dòng một mục.
Biểu mẫu cắt khoảng trắng ở mỗi dòng và bỏ các dòng trống, giữ nguyên thứ tự và các mục trùng lặp.
Một danh sách bắt buộc để trống cần có ít nhất một mục; một danh sách tùy chọn để trống sẽ bị bỏ qua. Giá trị gửi qua API
được giữ nguyên chính xác, kể cả khoảng trắng và chuỗi rỗng. Kiểu trường này cũng
có trên các trình kích hoạt Thủ công, Biểu mẫu và Được gọi bởi quy trình.

::: app.workflows.contracts.fields.InputField

#### Hợp đồng đầu vào bằng JSON Schema { #json-schema-input-contracts }

Với đầu vào lồng nhau, hãy đặt `config.input_schema` của trình kích hoạt thành một tài liệu
JSON Schema Draft 2020-12. **Yêu cầu API**, **Thủ công** và **Được gọi bởi quy trình**
chấp nhận cách này thay cho `fields` đơn giản. Mỗi lần chỉ dùng một hợp đồng: không thể
kết hợp một schema với một danh sách `fields` không rỗng. Trình kích hoạt **Biểu mẫu** công khai giữ
hợp đồng dạng trường đơn giản.

Hợp đồng hỗ trợ đối tượng lồng nhau, mảng đối tượng, `enum`, `required`,
độ dài chuỗi (`minLength` và `maxLength`), độ dài mảng (`minItems` và
`maxItems`) và `additionalProperties`. Tái sử dụng định nghĩa bằng `$defs` và các tham chiếu
`$ref` cục bộ. Tham chiếu phải phân giải được bên trong cùng tài liệu; tham chiếu bên ngoài
bị từ chối và không bao giờ được tải về. URI tuyệt đối hoặc tương đối được phép
khi nó phân giải tới một tài nguyên đã có sẵn trong tài liệu. Không cần model Python do người dùng định nghĩa hay
framework phía bên gọi.

Đầu vào quy trình luôn là một đối tượng JSON. Việc xuất bản từ chối một hợp đồng khi
`type` gốc tường minh, `const`, `enum`, `$ref` cục bộ tĩnh, hoặc các ràng buộc
`allOf`/`anyOf`/`oneOf` của nó chứng minh rằng không đối tượng nào thỏa mãn được. Phép kiểm tra
tương thích thận trọng này không phải là một chứng minh tổng quát rằng schema
thỏa mãn được: các ràng buộc liên quan tới `not`, điều kiện hoặc `$dynamicRef` có thể
chưa được quyết định và được kiểm tra với đầu vào thực tế khi tiếp nhận. Schema con kiểu nguyên thủy
và kiểu mảng vẫn được hỗ trợ bên trong thuộc tính của đối tượng.

Đặt cấu hình này lên một trình kích hoạt để nhận một khách hàng và một hoặc nhiều dòng
đơn hàng:

```json
{
  "input_schema": {
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "type": "object",
    "properties": {
      "customer": {
        "type": "object",
        "properties": {
          "name": {"type": "string", "minLength": 1, "maxLength": 120},
          "tier": {"enum": ["standard", "priority"]}
        },
        "required": ["name"],
        "additionalProperties": false
      },
      "items": {
        "type": "array",
        "minItems": 1,
        "maxItems": 100,
        "items": {"$ref": "#/$defs/line"}
      }
    },
    "required": ["customer", "items"],
    "additionalProperties": false,
    "$defs": {
      "line": {
        "type": "object",
        "properties": {
          "sku": {"type": "string", "minLength": 1},
          "quantity": {"type": "integer", "minimum": 1}
        },
        "required": ["sku", "quantity"],
        "additionalProperties": false
      }
    }
  }
}
```

Việc xuất bản cố định schema bên trong phiên bản quy trình. Đầu vào được kiểm tra
theo hợp đồng của phiên bản đó trước khi run được tiếp nhận, kể cả các lần gọi qua API,
WebSocket, MCP và quy trình con; các lần chạy thử dùng hợp đồng của bản nháp. Đầu vào
không hợp lệ trả về `WORKFLOW_RUN_INPUT_INVALID` kèm đường dẫn trường và thông báo. Schema
không ép kiểu giá trị và không chèn giá trị mặc định. Khi không có trường đơn giản cũng không có
schema, kể cả một đối tượng schema rỗng, đầu vào dạng đối tượng JSON không định kiểu hiện có
được giữ nguyên.

Schema thô được giới hạn 256 KiB khi xuất bản. Trước khi tiếp nhận,
yêu cầu kiểm tra JSON đã tuần tự hóa, chứa schema và đầu vào, phải vừa trong
1 MiB. Việc kiểm tra chạy trong một tiến trình cô lập với hạn chót hai giây,
tính cả thời gian khởi động. Mỗi vòng lặp sự kiện của API hoặc worker cho phép tối đa hai lượt
kiểm tra đồng thời; khi cả hai chỗ đều bận, việc tiếp nhận bị từ chối ngay lập tức với
`429`. Các hợp đồng dạng trường đơn giản hiện có vẫn được kiểm tra trực tiếp.

Trên Linux còn áp thêm giới hạn không gian địa chỉ 256 MiB và giới hạn CPU.
Môi trường phát triển macOS gốc vẫn giữ giới hạn CPU và thời gian thực, nhưng không có
giới hạn không gian địa chỉ vì Darwin không hỗ trợ `RLIMIT_AS`.

Hết thời gian, bộ kiểm tra cạn bộ nhớ hoặc vượt giới hạn kích thước giao thức kiểm tra sẽ từ chối việc tiếp nhận với
`422 WORKFLOW_RUN_INPUT_INVALID`, ghi `input` trong `error.details.fields` và
`validation_limit` làm `type` của problem kiểu cũ. Bộ kiểm tra khởi động thất bại,
thoát bất thường (kể cả bị chấm dứt do giới hạn tài nguyên của hệ điều hành), hoặc trả đầu ra không hợp lệ
sẽ trả về `503 WORKFLOW_INPUT_VALIDATION_UNAVAILABLE`. Cả hai kiểu từ chối đều không tạo
run. Thông tin chẩn đoán được giới hạn 50 mục và 4 KiB JSON UTF-8. Khi chạm một trong hai
giới hạn, mục cuối cùng tóm tắt phần bị cắt bớt. Thông tin chẩn đoán không bao giờ trích dẫn giá trị đã gửi.

Schema hoặc biểu thức chính quy vượt giới hạn lồng nhau hoặc lặp lại của bộ kiểm tra
bị từ chối khi xuất bản thay vì gây ra lỗi máy chủ.

Bên gọi có thể xem hợp đồng có hiệu lực trước khi thực thi qua
[API input-schema của quy trình](../api.md#running-a-workflow) hoặc
[khám phá qua MCP](../mcp.md#workflow-and-table-tools). Các hợp đồng dạng trường đơn giản hiện có
cũng được cung cấp dưới dạng JSON Schema.

Khám phá qua HTTP chỉ cung cấp mục **Được gọi bởi quy trình** đầu tiên, với mục mặc định đứng đầu, vì lần gọi quy trình con không thể chọn mục khác. Khám phá qua MCP của nền tảng chỉ cung cấp các mục Thủ công/API mà công cụ run của nó hỗ trợ.

Các nhánh `then`/`else` đứng riêng và các nhánh bị loại bởi một `if` boolean
cố định được kiểm tra về độ an toàn của tham chiếu nhưng không tạo cạnh đệ quy lúc chạy.

Các hợp đồng dùng `$dynamicRef` bị giới hạn 2048 ngữ cảnh phân giải và
64 tài nguyên khác nhau trong một phạm vi động khi kiểm tra lúc xuất bản. Vượt quá
một trong hai giới hạn sẽ tạo ra một lời từ chối cấu hình tường minh.

### trigger.manual { #trigger-manual }

**Thủ công.** Do một người khởi động - **Chạy thử bản nháp** trong trình chỉnh sửa, hoặc **Bắt đầu run** trên
trang run của nó. Nó chuyển cho đồ thị đúng những gì **Yêu cầu API** chuyển và nhận cùng các trường
đầu vào hoặc hợp đồng JSON Schema. Trình chỉnh sửa hỏi đầu vào trước khi run bắt đầu.

### trigger.chat { #trigger-chat }

**Tin nhắn trò chuyện.** Khởi động bởi một tin nhắn trong trò chuyện, khi quy trình này được chọn để
trả lời. Văn bản `core.output` của nó được ghi ngược vào cuộc trò chuyện đó.

::: app.workflows.nodes._triggers.ChatTriggerOutput

### trigger.webhook { #trigger-webhook }

**Webhook.** Khởi động bởi một lần gửi có chữ ký tới địa chỉ riêng của quy trình, được
tạo ra ở lần xuất bản đầu tiên của nút cùng với bí mật ký của nó.

Trước khi xuất bản, **Lắng nghe sự kiện thử** trong ngăn Đầu ra của trình kích hoạt
mở một URL thử cho bản nháp trong hai phút. Lần gọi duy nhất gửi tới URL đó, một đối tượng
JSON, được ghim làm đầu ra của trình kích hoạt, để từng bước phía sau có thể được thử
trên một lần gửi thật. URL thử không kiểm tra chữ ký và không bao giờ khởi động run.

::: app.workflows.nodes._triggers.WebhookTriggerOutput

### trigger.schedule { #trigger-schedule }

**Lịch.** Khởi động theo đồng hồ, theo múi giờ của quy trình và tối đa một lần mỗi
phút.

::: app.workflows.nodes._triggers.ScheduleTriggerConfig

::: app.workflows.nodes._triggers.ScheduleTriggerOutput

### trigger.table_record { #trigger-table-record }

**Bản ghi bảng.** Khởi động khi một bản ghi trong bảng của nó được thêm, thay đổi hoặc xóa -
tùy theo những gì `events` của nó nêu - và khớp mọi bộ lọc. Khi có chọn cột, một thay đổi chỉ khởi động
nó nếu một cột đã chọn cho bảng thay đổi. Xuất bản nó cần quyền đọc
bảng.

::: app.workflows.nodes._triggers.TableRecordTriggerConfig

::: app.workflows.nodes._triggers.TableRecordTriggerOutput

### trigger.workflow_call { #trigger-workflow-call }

**Được gọi bởi quy trình.** Khởi động bởi bước `workflow.run` của một quy trình khác, với
hợp đồng đầu vào mà nó khai báo - trường đơn giản hoặc JSON Schema, như ở **Thủ công** -
và không bao giờ khởi động thủ công hay qua API. Đầu vào của bên gọi được kiểm tra theo
hợp đồng đó trước khi run bắt đầu.

### trigger.form { #trigger-form }

**Biểu mẫu.** Khởi động khi có người điền trang công khai của quy trình, tại liên kết được
tạo ở lần xuất bản đầu tiên của nút. Trang hiển thị tiêu đề, mô tả và mỗi trường
một ô - cùng các trường như **Thủ công** - và một lần gửi khớp với chúng sẽ khởi động một
run dưới danh nghĩa thành viên đã xuất bản nó. `triggered_by` là `form`.

::: app.workflows.nodes.trigger_form._handler.FormTriggerConfig

### trigger.github { #trigger-github }

**GitHub.** Khởi động bởi một lần gửi mà GitHub ký cho repository, thuộc một trong các sự kiện
và - khi nút có nêu - một trong các hành động mà nút nêu. Khi xuất bản, hook được đăng ký
qua tài khoản GitHub đã kết nối của tổ chức nếu có thể, nếu không thì hiển thị
bí mật một lần để bạn dán. `triggered_by` là `github`.

::: app.workflows.nodes.trigger_github._handler.GithubTriggerConfig

::: app.workflows.nodes._triggers.GithubTriggerOutput

### trigger.gmail { #trigger-gmail }

**Gmail.** Khởi động bởi một tin nhắn mới trong hộp thư Gmail đã kết nối của tổ chức
khớp với mọi bộ lọc đã đặt, được đọc theo chu kỳ **Kiểm tra thư mới mỗi** của hộp thư
(mặc định một phút). Việc xuất bản bị từ chối cho tới khi có hộp thư được kết nối.
`triggered_by` là `gmail`. **Người gửi chứa** so khớp với địa chỉ người gửi, không phải
tên hiển thị: `@acme.com` là đúng tên miền đó, không gồm các tên miền con. Khi đặt trường này,
tin nhắn còn phải vượt qua phép kiểm tra người gửi đã xác thực (DMARC, hoặc một chữ ký DKIM
từ tên miền của người gửi). Thư có nhãn `SENT`, `DRAFT`, `SPAM` hoặc `TRASH` bị
bỏ qua trừ khi **Nhãn** nêu tên nhãn đó.

Đầu ra mang theo luồng thư - `thread_id`, `rfc_message_id`, `in_reply_to`,
`references`, `received_at` - và phần thân `html`, đọc tối đa 20.000 ký tự. Người
gửi tự viết các trường tiêu đề, nên chúng dùng để xếp thư trả lời vào luồng và không chứng minh
được gì về người thực sự đã gửi.

Một run do hộp thư khởi động lưu các tệp đính kèm của tin nhắn thành tệp của run, nhưng chỉ
khi quy trình có đọc chúng: một đồ thị không liên kết `attachments` của trình kích hoạt lẫn toàn bộ
đầu ra của nó sẽ để mọi tệp đính kèm ở trạng thái `not_fetched`. Mỗi tệp được lưu đều tính vào
hạn mức tệp của tổ chức, và bất kỳ ai cũng có thể gửi thư tới một trình kích hoạt không đặt **Người gửi chứa**,
vì vậy chỉ liên kết `attachments` khi có bước cần đến các tệp đó.

Một hộp thư liệt kê tối đa 20 tệp mỗi tin nhắn và chỉ 10 tệp đầu tiên được xem xét, tổng cộng
tối đa 25 MiB, mỗi tệp nằm trong giới hạn kích thước tải lên của trò chuyện và danh sách loại tệp được phép,
cũng như hạn mức lưu trữ của tổ chức. Một tệp đính kèm bị bỏ ra vẫn giữ vị trí trong
`attachments` với một `reason`: `too_many`, `too_large`, `type_not_allowed`, `quota`,
`unreadable` hoặc `not_fetched`. Một run không do hộp thư khởi động - một lần chạy thử - không đọc
gì cả, nên mọi tệp đính kèm đều là `not_fetched`.

`unreadable` là khi tệp đính kèm nhận phản hồi 400, 401, 403 hoặc 404, hoặc khi quyền truy cập
hộp thư bị thiếu, bị tắt hoặc không thể gia hạn. Mọi lỗi khác của provider
làm bước thất bại với `MAIL_ATTACHMENT_UNREACHABLE`, lỗi này được thử lại. Cả hai trình kích hoạt
thư đều nhận đầu vào từ bên ngoài.

::: app.workflows.nodes.trigger_gmail._handler.GmailTriggerConfig

::: app.workflows.nodes._triggers.EmailTriggerOutput

::: app.workflows.nodes._triggers.MailAttachment

### trigger.outlook { #trigger-outlook }

**Outlook.** Khởi động bởi một tin nhắn mới trong một thư mục của hộp thư Microsoft 365
đã kết nối của tổ chức khớp với mọi bộ lọc đã đặt, được đọc theo chu kỳ **Kiểm tra thư
mới mỗi** của hộp thư (mặc định một phút). Việc xuất bản bị từ chối cho tới khi có
hộp thư được kết nối. `triggered_by` là `outlook`. Microsoft Graph được đọc từng thư mục
một, nên **Thư mục** và **Hộp thư dùng chung** vừa là nơi lần thăm dò tìm đến vừa là một
bộ lọc, và lần đọc đầu tiên của một thư mục bắt đầu từ thời điểm quy trình được
xuất bản hoặc được bật lại gần nhất. Nêu tên một hộp thư dùng chung mà quyền Microsoft của tổ chức
mở được đòi hỏi quyền quản lý kết nối, giống như với trình kích hoạt agent qua
Outlook; mọi lần xuất bản có nêu hộp thư như vậy đều cần quyền này, vì người xuất bản trở thành thành viên
mà hộp thư được đọc dưới danh nghĩa, và một tin nhắn tới quy trình có người xuất bản không còn
giữ quyền đó sẽ không khởi động run nào. **Người gửi chứa** so khớp với địa chỉ
người gửi, như với Gmail, và cần thư được tên miền của người gửi xác thực hoặc đến
từ bên trong tenant. Một thư mục hoặc hộp thư dùng chung mà Outlook báo là không đọc được
sẽ tắt quy trình, kèm `mailbox_folder_unreadable` trong nhật ký kiểm toán. Một
cấu hình đã lưu không còn hợp lệ sẽ bị lần thăm dò bỏ qua. Tệp đính kèm
được chuẩn bị như với [trigger.gmail](#trigger-gmail), và `labels` chứa các
danh mục của tin nhắn. Đầu ra của nó giống đầu ra của [trigger.gmail](#trigger-gmail).

::: app.workflows.nodes.trigger_outlook._handler.OutlookTriggerConfig

### trigger.channel_message { #trigger-channel-message }

**Tin nhắn kênh.** Khởi động bởi một tin nhắn gửi tới một trong các bot Slack,
Mattermost hoặc Telegram của tổ chức mà bot lẽ ra sẽ trả lời bằng agent của chính nó và
khớp với bộ lọc của nút. Xuất bản nó cần `channels:manage`, được kiểm tra lại ở mỗi
tin nhắn, và tin nhắn của một bot
khởi động tối đa một quy trình. `triggered_by` là `channel_message`.
Bot Teams bị từ chối khi xuất bản và khi chạy thử; một trình lắng nghe Teams đã xuất bản trước
đó sẽ chuyển tin nhắn của nó trở lại agent của bot.

::: app.workflows.nodes.trigger_channel_message._handler.ChannelMessageTriggerConfig
    options:
      show_bases: false

::: app.workflows.nodes._triggers.ChannelMessageTriggerOutput

### trigger.workflow_failed { #trigger-workflow-failed }

**Khi một quy trình thất bại.** Khởi động một lần cho mỗi run thật bị thất bại của một
quy trình có phần cài đặt chỉ định quy trình này làm quy trình xử lý lỗi, dưới danh nghĩa thành viên đã
chọn nó. Một run do trình kích hoạt này khởi động không bao giờ tự khởi động quy trình xử lý lỗi.

::: app.workflows.nodes._triggers.WorkflowFailedTriggerOutput

## core.output { #core-output }

Câu trả lời của quy trình. Các trường được liên kết của nó trở thành `output` của run, thứ
API trả về và bề mặt gọi chuyển đi. Nó có cùng các trường như
đầu ra của `agent.run`, nên câu trả lời của agent liên kết thẳng sang được. Một đầu ra
không liên kết gì là một câu trả lời rỗng. Một run chỉ trả lời một lần, nên việc xuất bản từ chối
đồ thị có hai bước loại này cùng có thể chạy trong một run.

::: app.workflows.contracts.io.WorkflowOutputPayload

## webhook.respond { #webhook-respond }

**Phản hồi webhook.** Trả lời lần gửi đã khởi động run bằng một mã trạng thái
(200 đến 599), các header và một `body` JSON được liên kết từ một bước trước. Một lần gửi tới
đồ thị có bước này sẽ chờ nó thay vì nhận `202`, tối đa
`WORKFLOW_WEBHOOK_RESPONSE_TIMEOUT_SECONDS`. Bước phản hồi đầu tiên hoàn tất
là câu trả lời, một lần gửi lại của cùng lần gửi đó nhận lại đúng câu trả lời ấy, và run tiếp tục
sau đó. Một run kết thúc mà không tới được bước này sẽ trả lời `202` nếu
thành công và `500` nếu không. Việc xuất bản từ chối đồ thị có hai bước loại này
cùng có thể chạy trong một run. Các header thuộc về chính phản hồi của API bị
từ chối khi xuất bản: header đóng khung, `Content-Type`, `Set-Cookie`, cùng các header CORS và
chính sách trình duyệt.

::: app.workflows.nodes.webhook_respond.WebhookRespondConfig

## data.map { #data-map }

Dựng một bản ghi nhỏ có kiểu từ các đầu ra trước đó. Mỗi ánh xạ đọc một giá trị
bằng một biểu thức JMESPath và chuyển nó thành `string`, `number`, `integer`,
`boolean`, `json`, `file_ref` hoặc `table_ref`. Giá trị không chuyển đổi được
sẽ thất bại với `MAPPING_COERCION_FAILED` và nêu tên trường.

::: app.workflows.nodes.data_map._handler.DataMapConfig

::: app.workflows.nodes.data_map._handler.FieldMapping

## data.value { #data-value }

**Dữ liệu** giữ một giá trị cho các bước sau: một đối tượng, một danh sách, hoặc một số,
văn bản hay boolean đơn lẻ. Gõ nó dưới dạng JSON, hoặc liên kết toàn bộ từ một đầu ra trước. Bước
này chuyển tiếp nó nguyên vẹn dưới dạng `value`, và bước sau liên kết tới toàn bộ giá trị
hoặc tới một đường dẫn bên trong, như `value.customer.email`.

Giá trị được đặt một lần mỗi run và không bao giờ bị ghi đè. Đầu ra của một bước được cố định
khi bước hoàn tất, nên không bước nào sau đó thay đổi được nó: Dữ liệu là một hằng
có tên, không phải biến. Để thay đổi một giá trị, hãy thêm một bước dựng giá trị mới
từ nó. Để thu thập giá trị từ các phần tử của một vòng lặp, hãy dùng `loop.yield`. Một lần chạy
bản nháp của bước Dữ liệu không có giá trị sẽ thất bại với `DATA_NOT_SET`.

## data.filter và data.combine { #data-filter-and-data-combine }

**Lọc danh sách** giữ lại các phần tử của một danh sách được liên kết mà điều kiện JMESPath
trên `item` và `index` đúng, và cho biết đã loại bao nhiêu phần tử. **Kết hợp danh sách**
tạo một danh sách từ `first` và `second`: `append` đặt danh sách này sau danh sách kia,
`by_position` gộp các đối tượng ở cùng vị trí, và `by_key` gộp vào
mỗi đối tượng của danh sách thứ nhất đối tượng của danh sách thứ hai có cùng `key`. Khi cả hai cùng có
một trường, giá trị của danh sách thứ hai thắng; gộp từng phần tử cần các đối tượng, và thất bại với
`COMBINE_NEEDS_OBJECTS` nếu không phải.

::: app.workflows.nodes.data_filter._handler.DataFilterConfig

::: app.workflows.nodes.data_combine._handler.DataCombineConfig

## text.compare { #text-compare }

**So sánh văn bản** chấm điểm mức giống nhau của hai văn bản `a` và `b`: 1 khi chúng
giống nhau sau khi gạt bỏ các khác biệt được bỏ qua, 0 khi chúng không có gì chung.
Nó không gọi model nào và không tốn chi phí, và cùng hai văn bản luôn cho cùng
các con số (điểm được làm tròn tới sáu chữ số thập phân). **method** cho biết thứ được đếm:

- `char_ratio` (mặc định) là tỷ lệ ký tự mà người sửa không phải động
  tới, tính từ khoảng cách chỉnh sửa chính xác theo ký tự.
- `token_f1` là tỷ lệ từ mà hai văn bản có chung, không xét thứ tự.
- `line_diff` là tỷ lệ dòng không thay đổi.

Dấu thanh ở dạng tổ hợp sẵn hay tách rời không bao giờ tính là một chỉnh sửa, ký tự xuống dòng
cũng vậy. Phần còn lại do bước quyết định. **Bỏ qua khoảng trắng** bật theo mặc định: nó gộp
khoảng cách trong một dòng, cắt khoảng trắng ở mỗi dòng và bỏ các dòng trống. Ngắt dòng vẫn
được tính, nên chỉ `token_f1`, vốn đếm theo từ, mới bỏ qua chỗ một dòng kết thúc. **Bỏ qua
chữ hoa/thường** và **Bỏ qua dấu câu** tắt theo mặc định. Các từ của `token_f1` là
chuỗi liên tiếp các chữ cái, chữ số và dấu gạch dưới: nó tách tại dấu nháy đơn và không
phân đoạn văn bản viết không có khoảng trắng.

**Bỏ phần thư trích dẫn và chữ ký** loại mọi dòng có ký tự
không phải khoảng trắng đầu tiên là `>` (kể cả trích dẫn thụt lề), dòng ghi nguồn phía trên
một trích dẫn, và mọi thứ sau dấu phân cách chữ ký `-- ` hoặc `--` đứng riêng hay một dòng
`----- Original Message -----`. Đây là một phép suy đoán cho thư văn bản thuần: nó
không bắt được trích dẫn HTML, thư trả lời có phần trích dẫn không đánh dấu bằng `>`, một
dòng ghi nguồn bị ngắt thành hai dòng (dòng đó được giữ lại) hoặc chữ ký không có dấu phân cách.

Mỗi văn bản tối đa 100.000 ký tự, đếm trước mọi bước chuẩn hóa; chấm điểm hai
văn bản cỡ đó mất vài giây. Một văn bản dài hơn kết thúc run với
`INVALID_BINDING` trước khi bước chạy, nên `error.handle` không thể định tuyến nó. Một bước
không liên kết gì vào `a` và `b` thất bại với `TEXT_COMPARE_NOT_CONFIGURED`; liên kết một
mà không liên kết cái kia sẽ kết thúc run với `INVALID_BINDING`. Văn bản rỗng được
cho phép: hai văn bản rỗng được điểm 1, một văn bản rỗng được điểm 0. Bảng nút vẽ
bước này với biểu tượng diff, trong nhóm bước dữ liệu.

::: app.workflows.nodes.text_compare._handler.TextCompareConfig

::: app.workflows.nodes.text_compare._handler.TextCompareOutput

## html.parse { #html-parse }

Từ phiên bản 1.72.0, bộ chọn tài liệu và việc trích xuất liên kết loại trừ nội dung `<template>` trơ. Chọn chính `template` vẫn trả về HTML và văn bản của nó. Soup Sieve 4 cũng điều chỉnh các bộ chọn trạng thái biểu mẫu cho khớp với hành vi của trình duyệt; hãy rà soát các quy trình phụ thuộc vào quy tắc so khớp trước đây khi nâng cấp. Việc so khớp bộ chọn được lưu đệm; giới hạn thời gian và bộ nhớ của trình đọc vẫn giữ nguyên.

**Phân tích HTML** đọc HTML thành văn bản, các liên kết và các phần tử mà một bộ chọn CSS
chọn ra. Nó dành cho HTML mà một luồng gặp: phần thân thư, phần thân của `http.request`, một trang
mà `http.download` đã lưu. `text.extract` đọc tài liệu chứ không đọc markup - nó sẽ trả
các thẻ về như văn bản. Liên kết hoặc `html` (tối đa 2.000.000 ký tự) hoặc
`file` (tối đa 5.000.000 byte, kiểm tra trước khi đọc tệp), không liên kết cả hai. Tệp
được giải mã dựa trên byte-order mark, `<meta charset>` hoặc chính các byte của nó, chấp nhận mất mát nếu
cần, và loại khai báo của nó không được kiểm tra: một tệp PDF được đọc thành văn bản lộn xộn và
không bị từ chối. Ký tự NUL được đọc thành U+FFFD.

Bước này có ba đầu ra, mỗi đầu ra đều có giới hạn:

- `text` là văn bản đọc được dưới dạng Markdown, cắt tại **Số ký tự văn bản tối đa**
  (100.000 nếu không đặt; `text_truncated` cho biết đã bị cắt). Tiêu đề, danh sách và mã
  được giữ; script, style, menu (`nav`), chân trang và `<head>` thì không. Trình kết nối web
  của một bộ tài liệu tri thức đọc trang theo cùng cách. `title` là `<title>` của trang,
  cắt tại 500 ký tự, hoặc null khi trang không có (kể cả `<title>`
  rỗng).
- `links` chứa mỗi `a[href]` một lần, theo thứ tự trong tài liệu, kèm văn bản của thẻ
  neo đầu tiên (cắt tại 500 ký tự). Một liên kết được phân giải theo **Địa chỉ gốc** khi
  có đặt, và giữ nguyên như đã viết khi không đặt. Liên kết tới địa chỉ `javascript:`, `vbscript:` và
  `data:` bị loại, để một bước sau yêu cầu mọi liên kết không bao giờ
  nhận phải một script; `href` dài quá 2.048 ký tự và `href` không đọc được thành
  địa chỉ cũng bị loại. Tối đa 500 liên kết được giữ và 5.000 thẻ neo đầu tiên được
  xem xét; `links_truncated` cho biết trang có nhiều hơn.
- `matches` chứa các phần tử mà **Bộ chọn CSS** chọn ra, theo thứ tự trong tài liệu, tối đa
  **Số kết quả khớp tối đa** (20 nếu không đặt, tối đa 200); `match_count` cho biết bộ chọn
  đã chọn bao nhiêu trước khi cắt. Mỗi kết quả khớp có `text` và `html` bên ngoài (cả hai
  cắt tại 10.000 ký tự) cùng 50 `attributes` đầu tiên, thuộc tính nhiều giá trị như
  `class` được nối bằng khoảng trắng và mỗi giá trị cắt tại 2.000 ký tự. Không có
  bộ chọn thì không có kết quả khớp. Bộ chọn không phải CSS hợp lệ bị từ chối khi
  xuất bản, kèm tên trường.

Không có gì được tải về và không có gì được chạy. Không hình ảnh, stylesheet, **Địa chỉ gốc** hay liên kết
nào được yêu cầu, script chỉ là văn bản, và bộ phân tích là của thư viện chuẩn, không phải
bộ phân tích XML, nên không thực thể nào được mở rộng từ bên ngoài trang.

Việc phân tích chạy trong một tiến trình con với 20 giây thời gian thực, giới hạn CPU và
giới hạn bộ nhớ, vì một bộ chọn như `p div div` trên markup lồng sâu có thể
mất vài phút. Khi hết 20 giây, tiến trình con bị kết thúc và bước thất bại với
`HTML_TOO_COMPLEX`, lỗi này không được thử lại. Công việc cho mỗi thẻ neo và mỗi kết quả khớp cũng
bị giới hạn, nên một trang không thể làm bước chạy chậm hay đầu ra quá lớn.

| Điều đã xảy ra | Kết quả |
|---|---|
| Không có cài đặt hoặc không có đầu vào | `HTML_PARSE_NOT_CONFIGURED` |
| `html` quá 2.000.000 ký tự, hoặc liên kết cả `html` lẫn `file` | `INVALID_BINDING`, trước khi bước chạy |
| Tệp không tồn tại, hoặc quá 5.000.000 byte | `FILE_NOT_FOUND`, `FILE_TOO_LARGE` |
| Không bộ giải mã nào đọc được các byte, hoặc tiến trình đọc bị chết | `HTML_NOT_READABLE`, chi tiết `reason` cho biết trường hợp nào |
| Trang mất hơn 20 giây | `HTML_TOO_COMPLEX` |

`INVALID_BINDING` kết thúc run trước khi bước chạy, nên `error.handle` không thể định tuyến
nó; tệp quá lớn là lỗi `FILE_TOO_LARGE` mà bước thất bại cùng, và lỗi này thì định tuyến được.
Bảng nút vẽ bước này với biểu tượng mã, trong nhóm bước dữ liệu.

::: app.workflows.nodes.html_parse._handler.HtmlParseConfig

::: app.workflows.nodes.html_parse._handler.HtmlParseOutput

## Biến đổi { #transform }

Các bước **Biến đổi** định hình lại một danh sách đối tượng mà không cần bước mã. Mỗi bước nhận
`items`, một danh sách được liên kết từ một bước trước, và hầu hết chuyển tiếp `items`, nên chúng
nối chuỗi được với nhau.

| Bước | Chức năng |
|---|---|
| `transform.edit_fields` | Đặt các trường từ biểu thức JMESPath trên mỗi `item`, gỡ trường, hoặc chỉ giữ lại các trường đã đặt |
| `transform.sort` | Sắp xếp lần lượt theo các trường, tăng dần hoặc giảm dần |
| `transform.limit` | Giữ các phần tử đầu tiên hoặc cuối cùng |
| `transform.remove_duplicates` | Giữ phần tử đầu tiên của mỗi nhóm phần tử bằng nhau theo các trường được nêu, hoặc theo toàn bộ phần tử |
| `transform.aggregate` | Gom giá trị của mỗi trường trên các phần tử thành một danh sách cho mỗi trường, dưới dạng `values` |
| `transform.split_out` | Biến một danh sách bên trong mỗi phần tử thành các phần tử riêng |
| `transform.summarize` | Đếm, tính tổng, tính trung bình, tìm giá trị nhỏ nhất hoặc lớn nhất, hoặc đếm số giá trị khác nhau, theo nhóm |
| `transform.date_time` | Thời điểm hiện tại, hoặc một `value` được liên kết dịch đi một khoảng, viết ra theo một múi giờ - múi giờ của quy trình, trừ khi bước nêu múi giờ khác |
| `transform.crypto` | Băm hoặc mã hóa base64 `text` được liên kết, hoặc tạo một UUID hay chuỗi hex ngẫu nhiên |

Một trường là một đường dẫn có dấu chấm, `customer.email`, và phần tử không có trường đó không bao giờ
là lỗi. Sắp xếp đặt nó cuối cùng, Xóa trùng lặp coi "thiếu" là một giá trị
riêng, Gom nhóm và Tổng hợp bỏ nó ra, Tách ra giữ phần tử nguyên như cũ, và
Sửa trường đặt `null` khi biểu thức không tìm thấy gì. Crypto không dành cho
bí mật: không có gì trong đó dùng khóa.

Khi nối chuỗi, chúng trả lời các câu hỏi thường gặp mà không cần bước mã:

- **Các khách hàng tiềm năng tốt nhất, mỗi người một lần** - **Xóa trùng lặp** theo `email`, **Sắp xếp** theo
  `score` giảm dần, **Giới hạn** ở 10, rồi **Sửa trường** chỉ giữ `name` và
  `score`, sẵn sàng cho một tin nhắn.
- **Tổng theo khu vực** - **Tách ra** `lines`, để mỗi dòng đơn hàng là một phần tử, rồi
  **Tổng hợp** `sum` của `amount` nhóm theo `region`: mỗi khu vực một phần tử với
  `sum_amount`.
- **Một danh sách địa chỉ** - **Gom nhóm** `email` chuyển tiếp `values.email`, mọi
  địa chỉ trong một danh sách, cho bất kỳ cài đặt nào nhận danh sách.

Mỗi bước đọc `items` từ bước trước nó. `tests/integration/test_workflow_transform_composed.py`
chạy hai ví dụ đầu đúng như mô tả.

::: app.workflows.nodes.transform._handler.EditFieldsConfig

::: app.workflows.nodes.transform._handler.SummarizeConfig

::: app.workflows.nodes.transform._handler.DateTimeConfig

## logic.if và logic.merge { #logic-if-and-logic-merge }

`logic.if` đánh giá một điều kiện JMESPath trên `value` được liên kết và đi tiếp
qua cổng `true` hoặc `false`. Mọi nút trên nhánh không được chọn được
ghi nhận là `skipped`. `value` bắt buộc phải được liên kết: việc xuất bản, và một lần chạy thử
bản nháp, từ chối bước nếu thiếu nó; một phiên bản đã xuất bản trước đó vẫn tiếp tục chạy và
đọc null.

`logic.merge` nối lại các nhánh. Theo mặc định nó chờ **nhánh đã chạy**: nó
chạy ngay khi nhánh đó tới nó và chuyển tiếp đầu ra của nhánh dưới dạng `value`.
Việc xuất bản kiểm tra rằng điều này an toàn, và từ chối một bước gộp có các đầu vào có thể chạy trong
cùng một run. Các đầu vào rời một bước qua các cổng khác nhau thì không thể, khi
bước đó chỉ đi qua đúng một cổng mỗi run - một If, một Switch, một quyết định, `ai.classify`, một
phép kiểm tra bảng, một phê duyệt hoặc một bước định tuyến lỗi của nó. Các nhánh của những bước
khác nhau thuộc loại đó mà loại trừ lẫn nhau, như một If lồng nhau dùng chung nhánh else, cũng
không thể.

Một bước gộp có thể nhận trực tiếp hai hoặc nhiều cổng của bước đó, không có gì
ở giữa, như `needs_reply` và `unsure` của `ai.classify`: nó chạy một lần,
cho cổng mà bước đã đi qua. Hai cạnh từ cùng một cổng vẫn bị từ chối.

Các nhánh chạy song song, như các nhánh của một [Split](#logic-split), cần
đặt **Chờ** thành **Tất cả nhánh** (`wait_for: all`). Khi đó bước gộp chạy một lần khi
mọi đầu vào đã ổn định và chuyển tiếp đầu ra của mỗi nhánh dưới `branches`, một
đối tượng theo tên nhánh, thay vì `value`. Một nhánh được đặt tên theo mục `branch_keys`
của nó: trình chỉnh sửa điền sẵn một tên cho mỗi dây nối, từ tên của bước hoặc nhánh của
Split, và một bước phía sau đọc `branches.<name>`. Việc xuất bản từ chối một tên
không ứng với nhánh nào và hai nhánh trùng một tên.

Việc xuất bản cũng từ chối **Tất cả nhánh** khi một đầu vào không chắc chắn sẽ tới
mỗi khi bước gộp chạy, kèm tên của đầu vào đó, và khi chỉ một đầu vào có thể chạy, trường hợp
cần **Nhánh đã chạy**. `branches` được lưu
như kết quả của mọi bước: vượt giới hạn nội tuyến sẽ làm bước thất bại với
`NODE_OUTPUT_TOO_LARGE`, vì vậy hãy chuyển tiếp tệp dưới dạng tham chiếu.

Một đồ thị đã lưu kiểu cũ chờ tất cả nhánh nhưng chỉ được một số nhánh
tới sẽ làm run thất bại với `JOIN_INCOMPLETE`, kèm tên bước gộp. Việc xuất bản từ chối
đồ thị như vậy; đoạn mã đó được giữ làm lưới an toàn. `wait_for` và `branch_keys` có
giá trị mặc định, nên một bước gộp được lưu không có cấu hình vẫn chờ nhánh đã chạy.

Bất kỳ bước nào có nhiều cạnh đi vào đều là một điểm hợp, và không cần bước gộp. Nó chạy một lần khi
mọi bước dẫn tới nó đã ổn định, nếu có ít nhất một cạnh còn hiệu lực, và bị
bỏ qua khi không có cạnh nào. Nó cũng bị bỏ qua khi một nguồn thất bại mà không có tuyến xử lý lỗi:
lỗi đó đã thuộc về run để báo cáo. Liên kết của một điểm hợp chỉ được đọc các bước
chắc chắn đã chạy trước nó, nên một điểm hợp có thể đọc từng nhánh của một nhóm song song nhưng
không đọc được một nhánh của một If.

Một quy tắc, danh mục, nhánh hoặc lựa chọn mà bạn đặt tên sẽ trở thành một cổng đầu ra, nên nó không được
dùng lại một cổng mà bước đã có: `in`, `otherwise`, `other`, `default`,
`approved` và `rejected` trên bước có chúng, `unsure` trên bộ phân loại có
độ tin cậy tối thiểu, và `error` trên bước định tuyến lỗi của nó. Trình chỉnh sửa
đánh dấu tên đó và việc xuất bản từ chối nó, cho biết tên nào bị trùng và yêu cầu đổi
tên.

Biểu thức có thể chọn, lọc và so sánh, và gọi một tập cố định các hàm
thuần: `abs`, `avg`, `ceil`, `contains`, `ends_with`, `floor`, `join`,
`keys`, `length`, `max`, `merge`, `min`, `not_null`, `reverse`, `sort`,
`starts_with`, `sum`, `to_array`, `to_number`, `to_string`, `type` và
`values`. Null, `false`, và chuỗi, danh sách hay đối tượng rỗng là sai, còn
mọi thứ khác là đúng, kể cả `0`. Một biểu thức không phân tích được, hoặc
gọi bất kỳ hàm nào khác, không thể được xuất bản.

::: app.workflows.nodes.logic_if._handler.LogicIfConfig

::: app.workflows.nodes.logic_merge._handler.LogicMergeConfig

::: app.workflows.nodes.logic_merge._handler.MergeBranchKey

::: app.workflows.nodes.logic_merge._handler.LogicMergeOutput

## logic.split { #logic-split }

**Split.** Đưa run đi xuống tất cả các nhánh của nó cùng lúc. Mỗi nhánh có một
tên, cũng là cổng đầu ra của nó, và có từ hai đến hai mươi nhánh. Không có gì được chọn và
không điều kiện nào được đọc: mọi nhánh luôn được đi qua, và các bước sau chúng chạy
song song. Bước này không chuyển tiếp gì, nên một bước trong một nhánh liên kết tới những gì đã chạy
trước Split. Tên nhánh không được là `in`, hoặc dùng lại một tên mà bước đã có.

Split không thể định tuyến lỗi của nó, vì một Split thất bại chưa khởi động nhánh nào:
việc xuất bản từ chối `on_error: route` trên nó, và các bước riêng của mỗi nhánh tự định tuyến
lỗi của chúng. Các nhánh gặp lại nhau tại một [`logic.merge`](#logic-if-and-logic-merge)
chờ tất cả các nhánh, hoặc tại bất kỳ bước nào nhận chúng làm đầu vào. Bất kỳ bước nào khác
cũng có thể gửi một cổng tới nhiều bước, và các bước đó chạy cùng lúc theo cách tương tự;
Split đặt tên cho các nhánh và giữ chúng dễ theo dõi.

::: app.workflows.nodes.logic_split._handler.LogicSplitConfig

## logic.switch { #logic-switch }

**Switch.** Đưa run đi xuống nhánh đầu tiên trong nhiều nhánh có quy tắc đúng. Mỗi
quy tắc có một tên, cũng là cổng của nhánh, và một điều kiện JMESPath trên
`value` được liên kết, thử theo thứ tự; `otherwise` nhận run khi không quy tắc nào đúng. `value`
bắt buộc phải được liên kết: việc xuất bản, và một lần chạy thử bản nháp, từ chối bước nếu thiếu nó;
một phiên bản đã xuất bản trước đó vẫn tiếp tục chạy và đọc null. Các
nhánh của nó nối lại tại một `logic.merge` chờ nhánh đã chạy, điều mà
việc xuất bản chấp nhận vì luôn chỉ đúng một nhánh được đi qua. Một quy tắc thất bại trên dữ liệu của nó sẽ làm bước thất bại với `CONDITION_FAILED` và
nêu tên quy tắc.

::: app.workflows.nodes.logic_switch._handler.LogicSwitchConfig

::: app.workflows.nodes.logic_switch._handler.LogicSwitchOutput

## knowledge.search { #knowledge-search }

Tìm trong các bộ tài liệu tri thức theo một `query` được liên kết và trả về các đoạn văn dưới dạng
nguồn có kiểu, tốt nhất đứng trước. Kết quả rỗng vẫn là một lần tìm kiếm thành công. Một
bộ tài liệu đã bị xóa, hoặc chủ thể của run không còn đọc được, sẽ làm
bước thất bại với `COLLECTION_NOT_ACCESSIBLE`. Bước này không bao giờ tìm trong ít
bộ tài liệu hơn số mà đồ thị nêu.

Các bộ tài liệu dùng chung một tên bộ tài liệu được tìm cùng nhau, mỗi bộ dưới
cơ sở riêng của nó. Một bộ dùng chung tên với một bộ khác có phạm vi khác - một
bộ tài liệu toàn ứng dụng và một bộ của tổ chức - thì không thể, nên việc xuất bản từ chối
bước này và run làm nó thất bại với `COLLECTIONS_SHARE_STORAGE`; hãy tìm chúng trong
các bước riêng.

::: app.workflows.nodes.knowledge_search._handler.KnowledgeSearchConfig

::: app.workflows.contracts.io.SourceRef

## knowledge.add { #knowledge-add }

Thêm một văn bản được liên kết kèm `title`, hoặc một tệp của run, vào một đến năm bộ tài liệu
tri thức, qua cùng cơ chế tải lên mà trang của bộ tài liệu dùng: cài đặt phân tích và
chia đoạn riêng của nó, phép kiểm tra budget của tổ chức, và việc nạp dữ liệu được đưa vào hàng đợi
thay vì chờ xong. Văn bản được lưu thành `<title>.md`, và tài liệu cùng
tên sẽ bị thay thế thay vì nhân đôi, nên một lần thử lại sẽ cập nhật nó. Một
bộ tài liệu mà chủ thể không được thêm vào sẽ làm bước thất bại với
`KNOWLEDGE_ADD_REFUSED`.

::: app.workflows.nodes.knowledge_add._handler.KnowledgeAddConfig

## Bước model { #model-steps }

Bốn bước hỏi một trong các model của tổ chức một việc, không dùng công cụ. Mỗi bước
chạy dưới dạng agent riêng của bước - được tạo ở lần chạy đầu tiên, xuất bản lại khi
cài đặt của nó thay đổi - qua cùng bộ chạy như `agent.run`, nên
`max_cost_usd` của bước, budget của quy trình và giới hạn của tổ chức được kiểm tra
trước yêu cầu, chi phí của nó được ghi vào run, và nó hiển thị trong Hoạt động.
Việc xuất bản kiểm tra rằng tác giả được phép dùng model đó.

| Bước | Chức năng | Chuyển tiếp |
|---|---|---|
| `ai.prompt` | Trả lời một `prompt` được liên kết theo `instructions` của bước | `text`, và `structured` khi `structured_output_schema` yêu cầu một đối tượng |
| `ai.classify` | Xếp một `text` được liên kết vào một trong các `categories` của bước, hoặc `other` | Rời qua cổng của danh mục, kèm `category`, một `reason` dài một câu, `text` và `confidence`; dưới `min_confidence` thì rời qua `unsure` |
| `ai.extract` | Rút các trường mà `output_schema` nêu ra khỏi một `text` được liên kết, bỏ qua những gì văn bản không nói | `data`, một đối tượng có hình dạng đó |
| `ai.rewrite` | Tóm tắt (`short`, `medium`, `long`), dịch sang `language`, hoặc viết lại một `text` được liên kết theo một `style` | `text` |

Các danh mục của bộ phân loại là các cổng của nó, theo thứ tự, và model chỉ có thể
trả lời bằng một trong các tên đó hoặc `other`. Một câu trả lời không phải đối tượng mà
bước yêu cầu sẽ làm bước thất bại với `STRUCTURED_OUTPUT_MISMATCH`; giới hạn đã cạn làm bước
thất bại với `AGENT_BUDGET_EXCEEDED`.

Khi đặt `min_confidence`, model còn báo độ tin cậy của chính nó vào
danh mục, từ 0 đến 1. Đó là tự nhận định của model, không phải xác suất, và chưa được
hiệu chuẩn: hãy thử một ngưỡng trên các trường hợp của chính bạn bằng
[đánh giá](../workflows.md#evals-for-a-model-step) của bước trước khi tin vào nó. Ngưỡng tối thiểu
thêm một cổng `unsure` sau `other`: dưới ngưỡng, bước rời qua cổng đó,
mang cùng đầu ra, nên `category` vẫn có sẵn để quy trình dùng.

Khi không có ngưỡng tối thiểu, model không được hỏi con số, prompt không thay đổi,
`confidence` là null và danh mục luôn thắng. Một câu trả lời không có con số không bao giờ
rời qua `unsure`, và khi cổng đó tồn tại thì `unsure` không thể là tên danh mục.

Bước rời qua đúng một cổng, nên một `logic.merge` có thể nối lại các nhánh của nó:
gửi `unsure` và một danh mục xuống cùng một đường, hoặc hai danh mục tới một bước ghi nhật ký.

::: app.workflows.nodes.ai_classify._handler.AiClassifyConfig

::: app.workflows.nodes.ai_classify._handler.AiClassifyOutput

## Quyết định { #decisions }

Ba bước hỏi một model quyết định gốc một câu hỏi có kiểu về một `text` được liên kết. Hãy chọn một hồ sơ model với provider, khóa vault và endpoint của nó. Các cấu hình hiện có dùng khóa TypeSafe và model Jev vẫn tải được mà không thay đổi. Năng lực của provider quyết định những dạng câu hỏi nào được chấp nhận.

Model trả về một câu trả lời và độ tin cậy. Dưới `min_confidence`, bước đi theo `unsure`; quy trình có thể chuyển cấp hoặc chọn đường khác. Hồ sơ gốc dùng OpenAI, Google, OpenRouter, TypeSafe hoặc một endpoint System One tùy chỉnh qua Pydantic AI. Xem [model quyết định](../models.md#decision-models) để biết provider nào khả dụng và sự khác biệt so với đánh giá bằng LLM.

| Bước | Hỏi | Rời qua |
|---|---|---|
| `decide.yes_no` | một câu hỏi có hoặc không | `yes`, `no` hoặc `unsure` |
| `decide.choose` | lựa chọn nào trong tối đa 255 lựa chọn là phù hợp | `out` kèm `choice`, hoặc `unsure` |
| `decide.score` | văn bản nằm ở đâu trên một thang đánh giá từ 2 đến 10 mức | `out` kèm `score`, hoặc `unsure` |

Thông tin xác thực và quyền truy cập được kiểm tra khi xuất bản và kiểm tra lại cho mỗi lần thực thi. Một khóa kiểu cũ đã bị gỡ cho ra `SECRET_NOT_USABLE`; một hồ sơ không phải gốc cho ra `DECISION_MODEL_REQUIRED`. Lỗi của provider cho ra `DECISION_FAILED` theo chính sách thử lại của bước. Chi tiêu được tính vào budget của quy trình và của tổ chức. Bước gộp có thể nối lại các nhánh quyết định.

::: app.workflows.nodes._decide.DecisionConfig

::: app.workflows.nodes.decide_choose._handler.ChooseConfig
    options:
      show_bases: false

::: app.workflows.nodes.decide_score._handler.ScoreConfig
    options:
      show_bases: false

## Kênh { #channels }

Slack, Mattermost và Telegram mỗi nền tảng có một nhóm bước riêng, hoạt động
dưới danh nghĩa một trong các bot của tổ chức trên nền tảng đó, qua chính adapter mà các câu trả lời của bot
vẫn đi qua, nên tin nhắn do quy trình gửi đến nơi dưới danh nghĩa bot đó, và một bước
có thể đọc những gì bot được phép đọc. Mỗi nền tảng chỉ có các bước mà bot của nó thực hiện được.

| Bước | Slack | Mattermost | Telegram | Chuyển tiếp |
|---|---|---|---|---|
| **Gửi tin nhắn** (`<platform>.message.send`) | có | có | có | nơi tin nhắn đã được gửi tới |
| **Đọc tin nhắn** (`<platform>.messages.read`) | có | có | - | `messages`, cũ nhất trước |
| **Liệt kê thành viên** (`<platform>.members.list`) | có | có | quản trị viên | `members`, kèm id trên nền tảng của họ |
| **Tìm kênh** (`<platform>.channels.find`) | có | có | - | `channels` |

Một bước chỉ nhận bot thuộc nền tảng của chính nó, và một bot đại diện cho cả
tổ chức, nên hoạt động dưới danh nghĩa bot cần `channels:manage`: tác giả của đồ thị cần nó để
xuất bản, chủ thể của run cần nó ở mỗi run. Một bot đã bị xóa, bị tắt hoặc thuộc nền tảng
khác sẽ dừng bước với `CHANNEL_NOT_USABLE`. Nền tảng từ chối một lần gọi lúc
chạy làm nó thất bại với `CHANNEL_UNSUPPORTED`, và nền tảng không trả lời thì với
`CHANNEL_CALL_FAILED`. Việc gửi không bao giờ tự lặp lại.

**Gửi tin nhắn** trả lời bên trong một luồng khi đặt `thread_id`: timestamp luồng
của Slack, id bài gốc của Mattermost hoặc số của một chủ đề diễn đàn Telegram. Tin nhắn
được đăng vào luồng, không bao giờ dưới dạng trả lời có trích dẫn. `thread_id` rỗng sẽ đăng vào
chính kênh. Id kênh hoặc luồng có chứa `:`, hoặc một luồng Telegram không
phải là số, sẽ thất bại với `CHANNEL_TARGET_INVALID` trước khi gửi bất cứ thứ gì.

::: app.workflows.nodes._channels.ChannelBotConfig

::: app.workflows.nodes.channel_read._handler.ChannelReadConfig
    options:
      show_bases: false

::: app.workflows.nodes.channel_read._handler.ChannelReadOutput

::: app.workflows.nodes.channel_members._handler.ChannelMembersOutput

::: app.workflows.nodes.channel_find._handler.ChannelFindOutput

## agent.run { #agent-run }

Hỏi một agent đã xuất bản, đúng phiên bản mà bước ghim, qua cùng bộ chạy
như trò chuyện và API, với budget, phê duyệt, guardrail và lịch sử
run của agent. Run được ghi nhận với bề mặt `workflow`. Các `sources` được liên kết
được nối vào prompt dưới dạng ngữ cảnh có đánh số. Một lần gọi công cụ cần phê duyệt
sẽ tạm dừng bước, và quyết định sẽ tiếp tục cùng run của agent đó.

Công cụ `ask_user_question` hiện có cũng tạm dừng bước này. Quy trình hiển thị `waiting_for_user`; thẻ câu hỏi của nó có trong cuộc trò chuyện khởi nguồn và chế độ xem run. Chỉ người được hỏi mới trả lời được. Câu trả lời được lưu trước khi phần tiếp nối của quy trình được đưa vào hàng đợi, và tiếp tục lần gọi công cụ đang chờ theo budget hiện tại của quy trình. Tải lại trang không làm mất câu hỏi. Hủy quy trình sẽ đóng các run agent đang chờ của nó; câu hỏi chưa được trả lời hết hạn sau `QUESTION_EXPIRY_HOURS` (mặc định 24).

Điều này áp dụng cho agent riêng của bước khi có một người đã đăng nhập đứng sau run. Run có nguồn gốc công khai không có người để hỏi. Agent được ủy quyền vẫn cần một bề mặt hỏi đáp đang hoạt động. Nếu model gộp một câu hỏi cùng một lần gọi cần phê duyệt, phê duyệt được ưu tiên và câu hỏi đó được coi là bị từ chối khi phê duyệt tiếp tục.

`inline` cấu hình agent ngay trong bước thay cho `agent`, và chỉ đúng một trong
hai được đặt. Spec thuộc về bước, được đánh phiên bản cùng đồ thị: run đầu tiên
tạo một agent do quy trình sở hữu, không hiện trong danh mục và được truy cập
qua quyền truy cập của quy trình, và một run có spec khác với phiên bản
mới nhất của agent đó sẽ xuất bản một phiên bản trước, được kiểm tra như khi xuất bản một agent. Xuất bản
quy trình sẽ kiểm tra spec theo quyền truy cập của tác giả. `max_cost_usd` giới hạn một
lần thực thi: agent dừng trước một yêu cầu model vượt mức đó, và bước thất bại
với `AGENT_BUDGET_EXCEEDED`.

Một agent có định dạng câu trả lời riêng chuyển tiếp đối tượng của nó dưới dạng `structured`.
`structured_output_schema` yêu cầu một hình dạng khác thay thế: agent được chạy
với schema đó, và câu trả lời vi phạm nó được gửi lại cho model để
sửa. Đối tượng được kiểm tra thêm một lần trước khi bất cứ thứ gì phía sau chạy. Một
agent không bao giờ tạo ra đối tượng phù hợp sẽ làm bước thất bại với `AGENT_RUN_FAILED`,
và câu trả lời không có đối tượng trong khi đã yêu cầu một đối tượng sẽ làm bước thất bại với
`STRUCTURED_OUTPUT_MISMATCH`.

| Run agent kết thúc | Kết quả của bước |
|---|---|
| Hoàn tất | Hoàn tất |
| Đang chờ phê duyệt | Chờ, rồi tiếp tục cùng run đó |
| Đang chờ câu trả lời | Chờ người đó, rồi tiếp tục cùng cuộc trò chuyện |
| Vượt budget | `AGENT_BUDGET_EXCEEDED` |
| Bị guardrail chặn | `AGENT_GUARDRAIL_BLOCKED` |
| Trường hợp khác | `AGENT_RUN_FAILED` |

Các `attachments` được liên kết là hình ảnh từ các tệp của run - một tệp tải về, một trang PDF
đã kết xuất, một ảnh đã biến đổi - được hiển thị cho agent dưới dạng hình ảnh thay vì một liên kết mà nó
không mở được. Chỉ PNG, JPEG, WebP và GIF được hiển thị. Mọi tệp khác thất bại với
`UNSUPPORTED_ATTACHMENT_TYPE`, vì vậy hãy đọc văn bản của tài liệu bằng `text.extract` trước.

Bước này không bao giờ được thử lại tự động, vì agent có thể đã gọi các công cụ có
tác dụng phụ.

::: app.workflows.nodes.agent_run._handler.AgentRunConfig

::: app.workflows.nodes.agent_run._handler.AgentRunOutput

## http.request { #http-request }

Gọi một API HTTP. Mọi yêu cầu và mọi lần chuyển hướng đều đi qua phép kiểm tra
SSRF của bản triển khai và được gửi tới địa chỉ mà phép kiểm tra đó đã chấp thuận. Một máy chủ riêng mà người vận hành
liệt kê trong [`OUTBOUND_PRIVATE_ALLOWLIST`](../configuration.md#project-settings) cũng được
chấp nhận, nhưng chỉ với URL bắt đầu tại đó: một lần chuyển hướng từ URL công khai không bao giờ tới được nó.

URL được liên kết từ một trình kích hoạt công khai (webhook, biểu mẫu, email) hoặc từ tham số công cụ của agent có thể trỏ tới bất kỳ máy chủ nào trong danh sách, vì vậy chỉ liệt kê những máy chủ tự kiểm tra thông tin xác thực của chúng.

Thông tin xác thực là một
[thông tin xác thực HTTP](../secrets.md#kinds) từ vault, và nó
chỉ được gửi tới các origin mà bí mật cho phép. Phản hồi được đọc trong giới hạn
`max_response_bytes` và được trả về không kèm `Set-Cookie`, các header
xác thực hay token. Phản hồi là HTML được trả về dưới dạng văn bản trong `body`; hãy liên kết nó
tới [`html.parse`](#html-parse) để đọc văn bản, liên kết và phần tử của nó.

Thông tin xác thực được gửi dưới dạng bearer token, xác thực Basic, một header do bạn đặt tên
hoặc, với `query`, một tham số URL do bạn đặt tên. **Nhập cURL** trong trình chỉnh sửa đọc một
lệnh dán từ tài liệu của API thành phương thức, URL, header và phần thân JSON. Thông tin
xác thực trong lệnh không bao giờ được giữ trong bước: bước được đặt để gửi nó
theo cùng cách, và biểu mẫu vault mở ra với thông tin đó đã được điền sẵn.

Một `GET` có thể lật qua các trang của một danh sách bằng `pagination`: đi theo URL trang kế tiếp mà
phản hồi nêu ra, gửi lại một con trỏ, hoặc tăng dần một tham số trang. Các phần tử `items_path`
của mỗi trang được gom vào `items`, theo thứ tự. Việc lật trang dừng khi
không còn trang kế tiếp, khi một trang không có phần tử, hoặc tại `max_pages`, khi đó
`complete` là false. Tất cả các trang cộng lại đọc không quá
`max_response_bytes`, và trang kế tiếp ở một origin khác không nhận thông tin xác thực.

| Điều đã xảy ra | Kết quả |
|---|---|
| URL là loopback, metadata, không phải http(s), hoặc là địa chỉ riêng không nằm trong [`OUTBOUND_PRIVATE_ALLOWLIST`](../configuration.md#project-settings) của người vận hành | `URL_REFUSED`, không gửi gì |
| URL nằm ngoài các origin của thông tin xác thực | `SECRET_ORIGIN_DENIED`, không gửi gì |
| Kết nối không bao giờ được mở | `HTTP_UNREACHABLE`, được thử lại |
| Đã gửi, không có phản hồi, `GET` hoặc có header idempotency | `HTTP_NO_RESPONSE`, được thử lại |
| Đã gửi, không có phản hồi, mọi thao tác ghi khác | Không chắc chắn: run dừng lại chờ một người |
| Không phải 2xx | `HTTP_ERROR_STATUS`, hoặc phản hồi làm đầu ra với `on_error_status: complete` |
| Lớn hơn giới hạn | `RESPONSE_TOO_LARGE` |
| `items_path` của một trang tìm thấy thứ không phải danh sách | `PAGE_ITEMS_NOT_A_LIST` |

::: app.workflows.nodes.http_request._handler.HttpRequestConfig

::: app.workflows.nodes.http_request._handler.HttpAuth

::: app.workflows.nodes.http_request._handler.HttpPagination

::: app.workflows.nodes.http_request._handler.HttpRequestOutput

## mcp.call { #mcp-call }

**Gọi công cụ MCP** gọi một công cụ trên một trong các
[máy chủ MCP](../mcp.md) của tổ chức, với `arguments` được liên kết từ các bước trước. Trình chỉnh sửa
đưa ra các máy chủ kèm biểu tượng dịch vụ của chúng, rồi các công cụ mà máy chủ đã liệt kê
ở lần kiểm tra gần nhất; **Làm mới công cụ** kiểm tra lại máy chủ. Mỗi tham số mà
công cụ nhận khi đó là một trường riêng, gõ trực tiếp hoặc liên kết, dưới dạng `arguments/<name>`. Chỉ
máy chủ do tổ chức sở hữu mới hợp lệ, không bao giờ là máy chủ riêng của một thành viên, và việc xuất bản
từ chối máy chủ không thuộc tổ chức, đã bị tắt, hoặc không liệt kê
công cụ đó. Thông tin xác thực lấy từ vault, giống như với agent.

`approval` quyết định khi nào một người phải duyệt lần gọi trước: `writes`, giá trị
mặc định, trước mọi công cụ mà máy chủ không đánh dấu là chỉ đọc; `all` trước mọi
lần gọi; `none` không bao giờ. Yêu cầu được chuyển tới thẻ **Phê duyệt**, như
[human.approval](#human-approval), tới `approvers` hoặc tới bất kỳ ai có
`approvals:decide`. Được duyệt thì công cụ được gọi; bị từ chối thì bước thất bại với
`MCP_CALL_REJECTED`. Dấu chỉ đọc là lời tự khẳng định của máy chủ, vì vậy hãy chọn `all`
cho máy chủ mà bạn không tin tưởng để đưa ra lời khẳng định đó.

Đầu ra là `text` của câu trả lời, dữ liệu `structured` khi công cụ trả về
dữ liệu đó, và `is_error`. Lỗi mà công cụ trả lời về sẽ làm bước thất bại với
`MCP_TOOL_ERROR` trừ khi `on_tool_error` là `complete`.

MCP không có khóa idempotency riêng. Một máy chủ nhận khóa đó như một tham số công cụ
vẫn có thể được làm cho an toàn khi thử lại: đặt **Tham số khóa idempotency**
(`idempotency_key_argument`) thành tên của tham số đó, và bước sẽ gửi khóa thao tác
ổn định của nó vào đó - giống nhau ở mọi lần thử của bước, và khác nhau cho mỗi
lượt lặp của vòng lặp - bất kể giá trị nào được liên kết với tham số đó. Công cụ phải khai báo
tham số đó là văn bản.

Việc xuất bản từ chối một tham số mà schema đã ghi nhận của công cụ
không có, còn công cụ chưa được ghi nhận schema thì vượt qua, vì vậy hãy kiểm tra máy chủ
trước; lúc chạy, bước liệt kê các công cụ của máy chủ trước khi gọi và thất bại với
`MCP_IDEMPOTENCY_ARGUMENT_UNDECLARED`, không gọi gì, khi schema thực tế không có
tham số đó. Một bước có khóa được coi là idempotent: engine có thể chạy lại nó.

Khi lần gọi bị ngắt giữa chừng, điều gì xảy ra tiếp theo phụ thuộc vào việc nó có thể đã tới
máy chủ hay chưa:

- **Trước lần gọi** - không tới được máy chủ, hoặc máy chủ không trả lời
  việc kết nối hay việc liệt kê công cụ - không có gì được gửi, và bước thất bại với một
  `MCP_CALL_FAILED` được thử lại.
- **Sau lần gọi, một lần gọi có khóa hoặc một công cụ mà máy chủ đánh dấu chỉ đọc** (trong
  danh sách mà bước vừa đọc, nếu không thì trong danh sách được ghi nhận khi máy chủ được
  kiểm tra) - cùng lỗi được thử lại đó, vì lặp lại là an toàn.
- **Sau lần gọi, mọi công cụ khác, không có khóa** - công cụ có thể đã thực hiện tác động mà không
  có câu trả lời nào quay về. Bước kết thúc ở trạng thái **Không chắc chắn** với *Công cụ đã được gọi và không
  có câu trả lời quay về; nó có thể đã thực hiện tác động*, và run chờ một người, người này kiểm tra
  hệ thống bên kia trước khi chạy lại bước.

| Điều đã xảy ra | Kết quả |
|---|---|
| Máy chủ không còn hoặc đã bị tắt | `MCP_SERVER_UNAVAILABLE`, không gửi gì |
| Thông tin xác thực của máy chủ cần được ủy quyền lại | `MCP_SERVER_UNAUTHORIZED`, không gửi gì |
| Máy chủ không cung cấp công cụ đó | `MCP_TOOL_NOT_FOUND` |
| Không tới được máy chủ, hoặc bị ngắt, trước hoặc sau một lần gọi an toàn | `MCP_CALL_FAILED`, được thử lại |
| Bị ngắt sau một lần gọi không có khóa tới công cụ không được biết là chỉ đọc | Không chắc chắn: run dừng lại chờ một người |
| Công cụ không khai báo **Tham số khóa idempotency** | `MCP_IDEMPOTENCY_ARGUMENT_UNDECLARED`, không gửi gì |
| Công cụ trả lời bằng một lỗi | `MCP_TOOL_ERROR`, hoặc câu trả lời làm đầu ra |
| Câu trả lời có cấu trúc lớn hơn 1 MiB | `MCP_RESULT_TOO_LARGE` |
| Câu trả lời có cấu trúc không phải JSON | `MCP_RESULT_INVALID` |
| Bước không nêu máy chủ hay công cụ | `MCP_CALL_NOT_CONFIGURED`, không gửi gì |
| Công cụ không được phép trên kết nối này | `MCP_TOOL_NOT_ALLOWED`, không gửi gì |
| Một người duyệt được chỉ định không còn quyết định phê duyệt được | `APPROVER_UNAVAILABLE`, không gửi gì |
| Lần gọi không được duyệt | `MCP_CALL_REJECTED`, không gửi gì |

::: app.workflows.nodes.mcp_call._handler.McpCallConfig

::: app.workflows.nodes.mcp_call._handler.McpCallOutput

## notification.send { #notification-send }

Thông báo cho thành viên tổ chức qua trung tâm thông báo: trong ứng dụng, email,
push, Slack, Telegram, Mattermost, Microsoft Teams, SMS hoặc iMessage. Người nhận là các thành viên được nêu theo id. Lúc chạy, mỗi
người vẫn phải là thành viên đang hoạt động và xem được quy trình, những người khác bị
loại bỏ. Nếu không còn ai, bước thất bại với `NO_PERMITTED_RECIPIENTS`. Tùy chọn
**Thông báo quy trình** của mỗi người vẫn được áp dụng. Bước
hoàn tất khi thông báo được ghi, và email được gửi sau đó.
Một bước được thử lại không ghi thông báo thứ hai.

Kênh trò chuyện riêng yêu cầu tuyến thông báo tường minh của chính người nhận
và việc người đó chủ động bật kênh. Chọn một kênh ở đây không bao giờ thay cho sự đồng ý hay chuyển hướng
thông báo tới một cuộc trò chuyện do quy trình cung cấp. Lượt gửi định kỳ kiểm tra lại quyền truy cập,
tùy chọn và thẩm quyền của tuyến trước khi gửi. Việc gửi qua provider diễn ra sau khi
bước hoàn tất; việc hoàn tất không chứng minh rằng thông báo đã được nhận.

::: app.workflows.nodes.notification_send._handler.NotificationSendConfig

## email.send { #email-send }

Các provider có gửi thư thật giữ chỗ cho mỗi người nhận duy nhất trong các hạn mức Redis dùng chung trước khi gửi cả lô: `WORKFLOW_EMAIL_MAX_PER_PRINCIPAL_PER_HOUR` (100), `WORKFLOW_EMAIL_MAX_PER_ORG_PER_HOUR` (500) và `WORKFLOW_EMAIL_MAX_PER_DEPLOYMENT_PER_HOUR` (1000). Giới hạn theo chủ thể áp dụng chung cho các khóa và tổ chức của cùng một bên phát hành. Các cửa sổ cố định một giờ áp dụng chung cho các run và worker; tại ranh giới giữa hai cửa sổ có thể cho phép gấp đôi hạn mức. Hết hạn mức cho ra `EMAIL_DELIVERY_LIMIT`; bộ đếm không khả dụng cho ra `EMAIL_ALLOWANCE_UNAVAILABLE`, và không gửi gì. Việc giữ chỗ được tính thận trọng và không được hoàn lại sau khi giữ chỗ một phần, provider thất bại hoặc bị hủy. Provider chỉ ghi nhật ký không tiêu hạn mức gửi nào. Hãy đặt dung lượng của bản triển khai thấp hơn hạn mức của máy chủ chuyển tiếp thư để chừa chỗ cho thư giao dịch.

**Gửi email** gửi thư tới tối đa mười địa chỉ từ người gửi riêng của bản triển khai
và [provider email](../configuration.md), mỗi địa chỉ một bản, nên không người nhận nào
thấy địa chỉ của người khác. Bước này dành cho người bên ngoài tổ chức, như một
khách hàng tiềm năng hoặc một khách hàng: thành viên được liên hệ qua
[notification.send](#notification-send) và tùy chọn của họ. `to`, `subject`
và `body` văn bản thuần được gõ trực tiếp hoặc liên kết từ các bước trước, và
`reply_to` chuyển thư trả lời tới nơi khác ngoài địa chỉ trả lời của bản triển khai.

Đầu ra liệt kê các địa chỉ mà provider đã chấp nhận. `delivered` là false khi
provider chỉ ghi nhật ký thư, đây là mặc định khi phát triển, nên một run không bao giờ
khẳng định đã tới được người mà thực tế nó không tới. Một bản mà provider từ chối làm bước thất bại
với `EMAIL_NOT_SENT`, kèm danh sách những gì đã được gửi. Thư không có khóa
idempotency, nên một bước được thử lại sẽ gửi lại.

::: app.workflows.nodes.email_send._handler.EmailSendConfig

::: app.workflows.nodes.email_send._handler.EmailSendInput

::: app.workflows.nodes.email_send._handler.EmailSendOutput

## human.approval { #human-approval }

**Yêu cầu phê duyệt** dừng run cho tới khi một người duyệt hoặc từ chối việc nó
sắp làm, rồi đi tiếp qua `approved` hoặc `rejected`. Người duyệt đọc
`title` của bước và `details` được liên kết với nó, trong thẻ **Phê duyệt** của
Hoạt động hoặc qua `GET /api/v1/workflow-approvals`. `approvers` và
`approver_groups` nêu ai được quyết định: những người đó và các thành viên nhóm
có `approvals:decide` ([nhóm phê duyệt](../governance.md#approval-groups)).
Họ được thông báo trong ứng dụng. Khi để trống cả hai, bất kỳ ai có
`approvals:decide` đều được quyết định, và tất cả họ đều được thông báo. Yêu cầu cũng đứng đầu
Hộp thư đến của bất kỳ ai được quyết định nó. Quá `timeout_hours`, yêu cầu hết hạn và bước
rời qua `rejected` với `decision: "expired"`. Hủy run sẽ hủy những gì
nó đã yêu cầu, hủy một quy trình đã gọi run đó cũng vậy. Mỗi run của bước chỉ hỏi một lần, nên một lần thử lại hay một lượt lặp không bao giờ
hỏi hai lần cho cùng một việc.

Người duyệt được chỉ định phải là thành viên đang hoạt động có `approvals:decide`. Việc xuất bản kiểm tra điều này, và bước kiểm tra lại trước khi hỏi; một người đã mất quyền đó làm bước thất bại với `APPROVER_UNAVAILABLE` thay vì để lại một yêu cầu không ai quyết định được.

Một bước có thể mang một **đề xuất**: văn bản được liên kết với `proposal`, như một bản
nháp thư trả lời. Người duyệt đọc nó bên cạnh yêu cầu. Bật `editable` thì
hàng đợi hiển thị nó trong một trình soạn thảo, dưới dạng `text` hoặc `markdown` (`proposal_format`) dưới nhãn
`proposal_label` (`Proposal` khi để trống), và người duyệt có thể duyệt một phiên bản
đã sửa. Một bước không liên kết gì sẽ mở một trình soạn thảo trống, cho trường hợp
việc soạn nháp không tạo ra gì. `details` không thay đổi và vẫn ngắn; đề xuất
có thể dài tới 100.000 ký tự.

Đầu ra khi được duyệt mang ba trường ngoài quyết định:

- `final` là phiên bản mà người duyệt đã duyệt, chính là đề xuất khi họ
  không thay đổi gì.
- `original` là đề xuất như đã được đưa ra, `""` khi một bước có thể sửa không liên kết
  gì.
- `edited` là true khi `final` khác `original`. Ký tự xuống dòng,
  khoảng trắng cuối dòng và khoảng trống quanh văn bản không tính là khác biệt.

Một phiên bản đã sửa được lưu sau khi bỏ khoảng trắng ở đầu và cuối, nên một
bản sửa bắt đầu bằng một khối mã thụt lề sẽ mất phần thụt lề đầu tiên đó.

Một yêu cầu được duyệt trên một bước `editable` còn ghi lại tỷ lệ chỉnh sửa, tức người duyệt
đã thay đổi bao nhiêu phần đề xuất, từ `0` đến `1`. [Thống kê](../workflows.md#running-a-workflow)
của quy trình báo cáo tỷ lệ này cùng các kết quả phê duyệt
khác.

Một bước không `editable` hiển thị đề xuất ở chế độ chỉ đọc và, khi được duyệt,
chuyển tiếp nó nguyên vẹn dưới dạng `final` với `edited` là false, để các bước sau có thể liên kết
`final` bất kể bước ở chế độ nào. Từ chối hoặc hết hạn không mang
`final`. Gửi một phiên bản đã sửa tới một bước không `editable`, hoặc kèm một
lời từ chối, bị từ chối với `422`. Người quyết định không được bước chỉ định sẽ thấy
đề xuất ở chế độ chỉ đọc.

Một bước có thể đưa ra các **lựa chọn** thay cho một phê duyệt đơn thuần, mỗi lựa chọn là một cách
duyệt: ví dụ giữ bản nháp hoặc gửi ngay. Đưa ra tối đa năm lựa chọn, mỗi lựa chọn có một `id`
(chữ thường, chữ số và dấu gạch dưới, không được là `in`, `approved` hay `rejected`)
và một `label` dài tối đa 40 ký tự. Hàng đợi hiển thị mỗi lựa chọn một nút thay
cho **Duyệt**, với nhãn đúng như đã viết và không được dịch, và
**Từ chối** vẫn còn. Khi đó bước có một cổng đầu ra cho mỗi lựa chọn, theo thứ tự, rồi đến
`rejected`, và không có cổng `approved`: một cạnh từ `approved` bị từ chối khi
quy trình được xuất bản.

Lựa chọn của người duyệt là cổng mà bước rời qua, và `id` của nó là `choice` trong
đầu ra. Giá trị này là null khi bước không có lựa chọn, khi bị từ chối và khi
hết hạn. Một bước không có lựa chọn thì không thay đổi: nó có `approved` và `rejected`.
Duyệt một bước có lựa chọn cần một trong các lựa chọn đó làm `choice`, và gửi `choice`
cho bất kỳ quyết định nào khác bị từ chối với `422`. Thống kê không tách theo lựa chọn.

Nếu quy trình gửi `final` đã duyệt qua [`mcp.call`](#mcp-call), hãy đặt
`approval` của bước đó thành `none`, nếu không người đó sẽ bị hỏi hai lần.

::: app.workflows.nodes.human_approval._handler.HumanApprovalConfig

::: app.workflows.nodes.human_approval._handler.HumanApprovalInput

::: app.workflows.nodes.human_approval._handler.HumanApprovalOutput

## flow.wait { #flow-wait }

**Chờ.** Giữ run tại bước trong `seconds` sau khi tới bước, hoặc cho tới một
`until` được liên kết, rồi đi tiếp; tối đa ba mươi ngày. Bước được tạm dừng trên một bộ hẹn giờ
có hàng điều phối đến hạn vào lúc đó, nên việc chờ vẫn tồn tại qua một lần khởi động lại worker và không chiếm
worker nào, và các nhánh khác vẫn đi tiếp trong lúc đó. Một thời điểm đã qua sẽ đi tiếp
ngay, và hạn chót của run vẫn được áp dụng.
Một `until` được liên kết muộn hơn ba mươi ngày sau khi tới bước sẽ làm bước thất bại với `WAIT_TOO_LONG`.

Với **Chờ lời gọi tới liên kết tiếp tục của run**, bước sẽ chờ cho tới khi
địa chỉ do một bước **Liên kết tiếp tục** cung cấp được gọi, tối đa `seconds` (ba mươi ngày khi
không đặt). `POST` tới địa chỉ đó với một đối tượng JSON, hoặc không gì cả: bước chuyển tiếp phần thân
dưới dạng `body`, với `called` là true, và run đi tiếp. Không ai gọi kịp thời thì run đi tiếp
với `called` là false. Một lần gọi khi không có gì đang chờ - trước khi tới bước, sau khi
bước đã đi tiếp, hoặc khi run đã kết thúc - bị từ chối với `WORKFLOW_NOT_WAITING` (409), và một
liên kết không thuộc về run sẽ trả lời `404`.

::: app.workflows.nodes.flow_wait._handler.FlowWaitConfig

::: app.workflows.nodes.flow_wait._handler.FlowWaitOutput

## flow.await_reply { #flow-await-reply }

**Chờ email trả lời.** Chọn hộp thư Gmail hoặc Outlook đã kết nối của tổ chức,
một `thread_id` của provider, một `expected_sender` chính xác, `not_before` và `deadline` có
múi giờ, và tùy chọn một `anchor_message_id` RFC gốc. Outlook có thể nêu một
hộp thư dùng chung mà quyền của nó đọc được. Bước chỉ đọc siêu dữ liệu, mỗi 60–3600
giây (mặc định 300), dùng bộ hẹn giờ quy trình bền vững hiện có. Nó không chiếm
worker hay model nào trong lúc chờ. Tài khoản và thế hệ đồng ý của nó được giữ lại
qua các lần thức dậy; thay tài khoản không bao giờ chuyển đích của kỳ vọng.

`reply` thắng khi một người gửi khớp và đã xác thực trả lời sau `not_before` và
không muộn hơn hạn chót. Các header trả lời RFC tùy chọn thu hẹp phép so khớp đó; chúng
không bao giờ cấp quyền cho một người gửi. Thư đã gửi, bản nháp, thư trả lời tự động và xác nhận đã đọc không
được tính. Lần kiểm tra thành công cuối cùng mà không có kết quả khớp đã xác minh sẽ rời qua `deadline`, với
`ignored_unverified` cho các người gửi khớp bị loại. Điều này có nghĩa là **không có thư trả lời
khớp đã xác minh**, không phải bằng chứng rằng không ai đã viết. Hộp thư không đọc được, quá lớn hoặc đã bị thu hồi
thất bại một cách tường minh và không bao giờ đi theo nhánh hạn chót. Lượt quét có giới hạn nhận tối đa
500 tin nhắn và năm trang Graph. Thư trả lời đến trước khi bước tạm dừng lần đầu
vẫn được xem xét.

Thẻ Bước của run hiển thị kỳ vọng. Chủ thể hoặc người sửa quy trình có thể
tạm dừng hoặc chỉnh sửa nó khi đang tạm dừng (với run thử thì chỉ người sửa); một lần kiểm tra đang thực thi
trả lời 409. Tạm dừng giữ nguyên hạn chót ban đầu và không đọc hộp thư.
Xem xét tường minh sự đồng ý đã gia hạn chỉ chấp nhận cùng một tài khoản. Một bước cần
chú ý vẫn đòi hỏi quyết định chạy lại riêng của nó. Hủy run sẽ đóng
bộ hẹn giờ của nó và ngăn công việc phía sau. Kỳ vọng kéo dài tối đa ba mươi ngày;
hạn chót riêng của quy trình có thể kết thúc run sớm hơn. Hãy chuẩn bị các bước theo dõi tiếp trên
nhánh `deadline` bằng các nút thông báo/phê duyệt thông thường; nút này không gửi thư.

Nếu hạn chót trôi qua khi việc kiểm tra đang tạm dừng, bước thất bại mà không đọc
hộp thư hay khẳng định rằng không có thư trả lời nào đến. Hãy tiếp tục hoặc chỉnh sửa nó trước thời điểm đó.

::: app.workflows.nodes.flow_await_reply._handler.AwaitReplyConfig

::: app.workflows.nodes.flow_await_reply._handler.AwaitReplyInput

::: app.schemas.reply_expectation.ReplyExpectationOutput

## flow.resume_link { #flow-resume-link }

**Liên kết tiếp tục.** Chuyển tiếp `url`, địa chỉ tiếp tục các bước Chờ của run này
đang chờ một lời gọi - dùng cho một tin nhắn hoặc yêu cầu trước bước Chờ, để bất kỳ ai trả lời
cũng có thể cho run đi tiếp. Mỗi run có liên kết riêng, tạo từ id của run dưới
bí mật của bản triển khai và không hiển thị cho ai khác: nắm giữ nó chính là điều cho phép bên gọi
tiếp tục run, vì vậy chỉ gửi nó tới nơi câu trả lời sẽ đến.

::: app.workflows.nodes.flow_resume_link._handler.ResumeLinkOutput

## Xử lý lỗi { #error-handling }

Mỗi nút nhận một `policy` tùy chọn bên cạnh cấu hình của nó.

| Trường | Mặc định | Tác dụng |
|---|---|---|
| `timeout_seconds` | không có | Một lần gọi vẫn đang chạy sau khoảng thời gian này sẽ bị cắt. Bước không ghi ra bên ngoài, hoặc bước có lần gọi idempotent, thất bại với `NODE_TIMEOUT` và có thể được thử lại. Một thao tác ghi có thể đã thực hiện trở thành không chắc chắn và dừng lại chờ một người |
| `retry.max_attempts` | `WORKFLOW_RETRY_CEILING` | Tổng số lần thử, tính cả lần đầu. Chỉ lỗi mà nút đánh dấu là có thể thử lại mới được thử lại, và việc xuất bản từ chối nhiều hơn một lần thử cho bước có lần gọi không an toàn khi lặp lại |
| `retry.backoff`, `base_delay_seconds`, `max_delay_seconds` | `exponential`, `2`, `60` | Thời gian chờ giữa các lần thử: cố định, hoặc nhân đôi cho tới mức trần |
| `on_error` | `fail_run` | `route` đưa một lỗi mà các lần thử lại không giải quyết được ra cổng `error` của nút thay vì làm run thất bại |

Một nút có chính sách định tuyến lỗi sẽ có thêm một cổng đầu ra `error`. Cổng này
mang `WorkflowError`: `code`, `message`, `details` và `retryable`. Đầu ra
bình thường của nút chỉ tồn tại trên các cổng khác, nên việc xuất bản từ chối một
liên kết đọc đầu ra trên đường lỗi, hoặc đọc lỗi trên đường thành công.
Cổng lỗi phải dẫn tới đâu đó, và hai đường có thể nối lại tại một
`logic.merge`.

Khi các bước chạy song song, mỗi nhánh có bộ xử lý riêng. Một nhánh thất bại
mà không có tuyến xử lý lỗi sẽ làm run thất bại, và các bước bên cạnh nó không khởi động thêm gì:
các phê duyệt và bộ hẹn giờ đang chờ của chúng bị rút lại, các run agent mà chúng
đang tạm dừng chờ cũng vậy. Một bước có công việc đang dở sẽ hoàn thành và được ghi nhận là
đã hoàn thành sau khi run dừng, với đầu ra được giữ lại. Lần thử lại run sẽ dùng lại
nó thay vì làm lại, và một bước Đầu ra hoặc Phản hồi webhook được dùng lại
sẽ báo lại câu trả lời của nó. Việc xuất bản từ chối một `error.handle` được hai bước có thể
cùng thất bại trong một run cùng cấp dữ liệu.

Một bước cần chú ý có thể được giải quyết trên chính run chứa nó. Coi nó là
thất bại sẽ kết thúc nó với `STEP_MARKED_FAILED`, rời qua cổng `error` khi
bước định tuyến lỗi của nó, hoặc chuyển tới chính sách lỗi phần tử của vòng lặp chứa nó. Làm run thất bại
sẽ kết thúc run với lỗi đó bất kể đồ thị được nối thế nào. Hủy một run, hoặc run
thất bại, cũng đóng một bước cần chú ý.

`error.handle` nhận lỗi đó trên cổng `in` và rời qua nhánh đầu tiên
có cả `code` và `retryable` đều khớp, hoặc qua `default`, cổng này bắt buộc phải được
nối. `error.raise` làm nhánh của nó thất bại với một mã, một thông báo và chi tiết
do tác giả đặt.

Một số lỗi không bao giờ được định tuyến. Quyền truy cập bị thu hồi, budget đã cạn (của run hoặc của
một agent), run bị hủy, hạn chót đã qua, mức trần số nút mỗi run và một
tác động có kết quả không xác định sẽ kết thúc run bất kể đồ thị được nối thế nào. Xung đột
revision hoặc lỗi kiểm tra hợp lệ có thể được định tuyến nhưng không bao giờ được thử lại một cách mù quáng,
vì cùng một đầu vào sẽ lại thất bại theo cùng cách.

::: app.workflows.contracts.policy.NodePolicy

::: app.workflows.contracts.policy.RetryPolicy

::: app.workflows.nodes.error_handle._handler.ErrorHandleConfig

::: app.workflows.nodes.error_handle._handler.HandledError

::: app.workflows.nodes.error_raise._handler.ErrorRaiseConfig

## Vòng lặp { #loops }

`control.foreach` chạy phần thân của nó một lần cho mỗi phần tử của một danh sách `items` được liên kết,
lần lượt từng phần tử và theo thứ tự. Sau đó nó đi tiếp qua cổng `done`
với `results` theo thứ tự đầu vào, `errors` và `count`. Phần thân là các bước
nêu vòng lặp trong `scope_id`; không dây nối nào dẫn vào nó. Phần thân bắt đầu tại `loop.item`,
nơi cung cấp `item`, `index` và `count`, và mọi bước trong đó phải tới được
từ `loop.item` qua các dây nối riêng của phần thân. Phần thân kết thúc tại `loop.yield`, với `value` được liên kết là
kết quả của lượt lặp.

Không cạnh nào dẫn ngược về vòng lặp. Một bước trong phần thân có thể liên kết tới bất cứ thứ gì
đã chạy trước vòng lặp, và không gì bên ngoài phần thân được liên kết vào bên trong nó.

Danh sách được cố định khi vòng lặp bắt đầu, nên một lượt lặp không bao giờ thấy một nguồn
đã thay đổi trong lúc run. Danh sách dài hơn `WORKFLOW_FOREACH_MAX_ITEMS`, hoặc
lớn hơn `WORKFLOW_FOREACH_MAX_MANIFEST_BYTES`, bị từ chối thay vì bị
cắt bớt. Danh sách rỗng cho ra `results: []` mà không chạy phần thân. Các bước của mỗi
lượt lặp chạy trong phạm vi riêng, với số lần thử, khóa idempotency
và chi phí riêng. Lượt lặp kế tiếp được lên lịch trong transaction kết thúc
lượt trước, nên một lần khởi động lại sẽ tiếp tục tại đúng chỉ số và không bao giờ lặp lại một
thao tác ghi đã được xác nhận. Một phê duyệt bên trong một lượt lặp sẽ tiếp tục đúng lượt lặp đó.

Với `item_error_policy: stop`, giá trị mặc định, vòng lặp thất bại tại lượt lặp thất bại
đầu tiên và chi tiết lỗi mang `scope_path` của lượt lặp đó. Với
`collect`, kết quả của phần tử là `null`, lỗi được thêm vào `errors` và
vòng lặp tiếp tục. Vòng lặp lồng nhau tối đa `WORKFLOW_FOREACH_MAX_DEPTH` cấp, và
mọi lượt chạy nút mà một run tạo ra đều tính vào `WORKFLOW_RUN_MAX_NODE_RUNS`. Không có
vòng lặp `while` và không có map song song.

Phần thân có thể tỏa ra thành các nhánh song song, chạy cạnh nhau trong
lượt lặp của chúng, và một lượt lặp kết thúc khi không còn bước nào của nó đang hoạt động. Khi một bước thất bại
trong một lượt lặp mà không có tuyến xử lý lỗi, `collect` để các bước cùng cấp trong lượt lặp đó
hoàn thành rồi chuyển sang phần tử kế tiếp. `stop` hủy chúng, rút lại các
phê duyệt, bộ hẹn giờ và run agent đang tạm dừng của chúng, và làm vòng lặp thất bại. Lượt lặp kế tiếp
không bao giờ bắt đầu khi một lượt trước vẫn còn một bước đang chạy.

::: app.workflows.nodes.control_foreach._handler.ForeachConfig

::: app.workflows.nodes.control_foreach._handler.ForeachOutput

::: app.workflows.nodes.loop_item._handler.LoopItemOutput

## Virtual Tables { #virtual-tables }

Bảy nút đọc và ghi [Virtual Tables](../virtual-tables.md) qua cùng
service mà console, API và các công cụ bảng của agent sử dụng. Việc kiểm tra hợp lệ, xung đột
revision, hạn mức, lịch sử, biên nhận và kiểm toán giống nhau trên mọi bề mặt.

| Nút | Chức năng | Tác động |
|---|---|---|
| `table.record.create` | Thêm một bản ghi | ghi |
| `table.record.upsert` | Tạo hoặc cập nhật bản ghi có một id bên ngoài | ghi |
| `table.record.update` | Thay đổi một số ô của một bản ghi | ghi |
| `table.record.delete` | Xóa một bản ghi, giữ lại lịch sử của nó | ghi |
| `table.record.get` | Tìm một bản ghi theo id hoặc id bên ngoài | đọc |
| `table.record.query` | Đọc một trang bản ghi, đã lọc và sắp xếp | đọc |
| `table.create` | Tạo một bảng mới với schema có kiểu | ghi |

Mỗi nút bản ghi ghim bảng của nó trong cấu hình, được kiểm tra khi xuất bản theo
tác giả của đồ thị, và kiểm tra lại theo chủ thể của run ở mỗi run. Giá trị được
liên kết và đánh khóa theo id cột hoặc theo nhãn cột. Một bản ghi được trả về với giá trị của nó
hai lần: `values` theo id cột, để liên kết, và `fields` theo nhãn, để đọc. Một khóa
không ứng với cột nào đang tồn tại sẽ thất bại với `UNKNOWN_COLUMN`.

Một thao tác ghi mang khóa thao tác của bước, nên một bước được thử lại sẽ phát lại thao tác ghi đầu tiên của nó.
Một thao tác cập nhật, upsert hoặc xóa không liên kết revision sẽ ghi tại revision hiện tại
của bản ghi, được đọc dưới khóa của bản ghi, và việc phát lại vẫn đúng ngay cả khi thao tác ghi đầu tiên
đã đẩy revision đó lên. Một revision đã thay đổi là `REVISION_CONFLICT`, lỗi này không được thử lại: cùng revision đó sẽ
lại xung đột, vì vậy hãy định tuyến nó tới một lần đọc mới bằng `error.handle`. Một
bản ghi không tồn tại là `found: false` từ `table.record.get`, không phải lỗi. `table.record.query`
đọc tối đa 100 bản ghi mỗi trang và cho biết `has_more`. Nó không bao giờ tự đọc toàn bộ một
bảng lớn.

`table.create` là một nút riêng và cần `tables:create`. Đầu ra của nó mang
bảng mới dưới dạng một tham chiếu mà `table` của một nút sau có thể liên kết tới, và id của mỗi
cột theo nhãn. Một bảng mà một quy trình đang hoạt động đọc hoặc ghi, hoặc một cột mà quy trình đó ghim,
không thể được lưu trữ khi phiên bản hiện tại của quy trình đó còn dùng nó.

Bốn bước nữa đọc thông tin về các bảng của tổ chức, và không thay đổi gì.

| Bước | Chức năng | Rời qua |
|---|---|---|
| `table.list` | liệt kê các bảng mà chủ thể thấy được, tìm theo tên | `out`, kèm `tables` và `total` |
| `table.describe` | đọc tên và các cột của một bảng | `out`, kèm `columns` |
| `table.exists` | có tồn tại bảng với đúng tên này hay không | `yes`, kèm id của nó, hoặc `no` |
| `table.record.exists` | có bản ghi nào khớp các bộ lọc hay không | `yes`, kèm id của bản ghi đầu tiên, hoặc `no` |

`table.exists` so khớp toàn bộ tên, không phân biệt chữ hoa/thường, nên một quy trình có thể
tạo bảng của nó ở lần chạy đầu tiên và dùng lại bảng đó về sau. Hai câu hỏi
rời qua đúng một cổng, và một `logic.merge` có thể nối lại các nhánh.

`table.record.exists` và `table.record.query` chấp nhận cả nhãn lẫn ID của tùy chọn chọn lựa trong bộ lọc đã lưu. Chúng phân giải nhãn theo bảng hiện tại trước khi truy vấn; nhãn không xác định hoặc mơ hồ vẫn là lỗi kiểm tra hợp lệ.

::: app.workflows.nodes.table_list._handler.TableListOutput

::: app.workflows.nodes.table_describe._handler.TableDescribeOutput

::: app.workflows.nodes.table_record_exists._handler.TableRecordExistsConfig

::: app.workflows.nodes._tables.TableRecordOutput

::: app.workflows.nodes.table_record_get._handler.TableRecordLookup

::: app.workflows.nodes.table_record_query._handler.TableRecordQueryConfig

::: app.workflows.nodes.table_create._handler.TableCreateConfig

::: app.workflows.nodes.table_create._handler.TableCreatedOutput

## Tệp { #files }

Tệp do một bước tạo ra được lưu thành tệp của run và được chuyển tiếp dưới dạng `FileRef`: một
id, loại thực tế của các byte, và kích thước. Một bước chỉ đọc một tệp nếu
chính run của nó tạo ra tệp đó hoặc run được khởi động với tệp đó - một `FileRef` được liên kết trong
đồ thị, được kiểm tra khi xuất bản theo một run mà tác giả xem được. Mọi tệp khác,
của tổ chức khác hay của run khác, đều là `FILE_NOT_FOUND`, nên biết một id
không mang lại quyền gì. Các tệp của một run được liệt kê và tải xuống từ trang của run đó.

| Nút | Chức năng | Tác động |
|---|---|---|
| `http.download` | Tải một tệp qua HTTP theo luồng, và lưu nó | ghi |
| `http.upload` | Gửi một tệp tới một endpoint HTTP, truyền theo luồng từ nơi lưu trữ | ghi |
| `file.read` | Đọc một tệp dưới dạng văn bản, một giá trị JSON hoặc các hàng CSV | đọc |
| `file.write` | Lưu văn bản, một giá trị JSON hoặc các hàng thành một tệp | ghi |
| `text.extract` | Văn bản của một tệp TXT, JSON, CSV, PDF dạng văn bản hoặc DOCX | đọc |
| `convert.csv_to_json` | Một tệp CSV thành một tệp JSON gồm các hàng | ghi |
| `convert.json_to_csv` | Một danh sách JSON gồm các đối tượng phẳng thành một tệp CSV | ghi |
| `convert.text_to_file` | Văn bản thành một tệp TXT | ghi |
| `convert.pdf_to_png` | Các trang PDF được chọn thành ảnh PNG | ghi |
| `image.transform` | Cắt, đổi kích thước, xoay hoặc chuyển đổi định dạng một ảnh | ghi |

Việc tải xuống tuân theo cùng quy tắc SSRF và thông tin xác thực như `http.request`, tối đa năm
lần chuyển hướng. Phần thân được đếm khi đang đến và bị từ chối khi vượt `max_bytes`, và
loại của nó được nhận diện từ chính các byte, nên `expected_content_types` không thể bị lừa bởi một
header. `text.extract` không làm OCR: một trang được quét làm bước thất bại với
`TEXT_EXTRACTION_NEEDS_OCR` và nêu các trang đó. Tài liệu hỏng là
`DOCUMENT_CORRUPT`, tài liệu Word giải nén vượt giới hạn lưu trữ nén mà một lần tải lên trong
trò chuyện có là `DOCUMENT_TOO_LARGE`, và PDF có mật khẩu là `DOCUMENT_ENCRYPTED`.

Một ảnh được đo trước khi giải mã. Chiều rộng nhân chiều cao, khung cắt và
kích thước yêu cầu đều được kiểm tra theo `CHAT_IMAGE_MAX_PIXELS`, và kết quả
không mang siêu dữ liệu nào của ảnh nguồn. Mọi bước lưu tệp đều lưu một tệp mới
ở mỗi lần thử, nên nó là `at_least_once`.
Tổng tệp của một run có thể tới `WORKFLOW_RUN_MAX_FILE_BYTES`, và của một tổ chức tới `WORKFLOW_ORG_MAX_FILE_BYTES`. Một bước có tệp sẽ vượt một trong hai mức đó sẽ thất bại với `FILE_QUOTA_EXCEEDED` và không lưu gì. Để giải phóng dung lượng, hãy xóa các run cũ hoặc đặt thời hạn lưu giữ run cho các quy trình tạo ra tệp.

::: app.workflows.nodes.http_download._handler.HttpDownloadConfig

::: app.workflows.nodes.http_upload._handler.HttpUploadConfig

::: app.workflows.nodes.file_read._handler.FileReadConfig

Chuyển đổi CSV cho phép tối đa 10.000 hàng, 1.000 cột và 1.000.000 ô. Cả hai chiều đều giới hạn đầu ra đã mã hóa theo `max_bytes` của bước, trước khi lưu. Trích xuất văn bản PDF từ chối quá 2.000 trang và ngừng đọc trang khi vượt `max_chars`. Các tệp cố định được kiểm tra lại khi tiếp nhận theo quyền truy cập hiện tại của chủ thể run vào quy trình nguồn.

Đầu ra sandbox cũng bị giới hạn trong khi truyền theo luồng từ máy chủ. Một tệp lớn lên sau khi đo không thể vượt qua budget byte tổng còn lại; JSON kết quả cũng tính vào đó. Các run được gọi đã kết thúc vẫn khả dụng cho tới khi bên gọi của chúng kết thúc, nên việc lưu giữ không thể khiến bên gọi đang chờ lặp lại các tác dụng phụ của chúng.

::: app.workflows.nodes.text_extract._handler.TextExtractOutput

::: app.workflows.nodes.convert_pdf_to_png._handler.ConvertPdfToPngConfig

::: app.workflows.nodes.image_transform._handler.ImageTransformConfig

## Python { #python }

Hai nút chạy Python, cho hai loại công việc.

`code.python.simple` chạy một script ngắn trong sandbox Monty, không có
hệ thống tệp, không có mạng và chỉ có một thư viện chuẩn nhỏ. Script đọc các giá trị
được liên kết dưới dạng `args`, và biểu thức cuối cùng của nó là `result` của bước, kết quả này phải là một
giá trị JSON. Nó chỉ tính toán và không làm gì khác, nên nó là `pure` và cần `code:execute`.

Trong trình chỉnh sửa, script của một bước mã được viết trong một trình soạn thảo mã: Python hoặc
JavaScript được tô sáng ở cả hai giao diện, Tab và Shift+Tab để thụt lề, Enter giữ
mức thụt lề, ngoặc và dấu nháy được đóng ngay khi gõ, ngoặc cạnh
con trỏ được đóng khung cùng ngoặc tương ứng, và các khóa của
`args` được liên kết được gợi ý khi gõ `args["` hoặc, trong JavaScript, `args.`. Nhấn Esc, rồi
Tab, để rời trình soạn thảo. **Chạy thử bước** chạy riêng script trên những gì các bước
trước nó đã chuyển tiếp.

`code.python.sandbox` chạy Python đầy đủ với các gói và tệp của run trên
kết nối `sandboxd` của tổ chức, và cần `sandbox:execute`. Script tìm
tệp đầu vào trong `inputs`, ghi tệp vào `outputs` và đặt `result`. Đây là một
job bền vững: lần điều phối đầu tiên khởi động nó ở chế độ nền, và mỗi lần sau đó
kiểm tra nó trong cùng phiên, nên một worker khởi động lại sẽ kết nối lại thay vì
khởi động lại nó. Không thông tin xác thực nào của nền tảng từng được đưa vào sandbox, và
những gì script truy cập được ngoài các tệp của nó do cấu hình riêng của runtime trên máy chủ
quyết định - hãy chọn runtime không có mạng cho công việc không đáng tin cậy.

| Điều đã xảy ra | Kết quả |
|---|---|
| Kết quả không phải JSON | `PYTHON_OUTPUT_NOT_JSON` |
| Script phát sinh lỗi hoặc chạy vượt một giới hạn | `PYTHON_ERROR` |
| Job chạy quá `timeout_seconds` | `PYTHON_SANDBOX_TIMEOUT`, phiên bị xóa sạch |
| Không có kết nối `sandboxd` dùng được | `SANDBOX_UNAVAILABLE` |
| Nó ghi hơn 20 tệp hoặc 100 MB, hoặc in ra hơn 10 MB | `PYTHON_OUTPUT_TOO_LARGE`, được đo trong sandbox trước khi tải bất cứ thứ gì về, và phiên bị xóa sạch |
| Máy chủ trả lời nhưng không khởi động được sandbox - một thư mục workspace mà nó không ghi được, một image không build được | `SANDBOX_START_FAILED` kèm chẩn đoán an toàn; đầu ra thô của máy chủ chỉ nằm trong nhật ký của máy chủ, được thử lại |
| Không tới được máy chủ | `SANDBOX_UNREACHABLE`, được thử lại |

::: app.workflows.nodes.code_python_simple._handler.PythonSimpleConfig

::: app.workflows.nodes.code_python_sandbox._handler.PythonSandboxConfig

::: app.workflows.nodes.code_python_sandbox._handler.PythonSandboxOutput

## JavaScript { #javascript }

`code.javascript.sandbox` chạy JavaScript trên Node dưới dạng cùng loại job bền vững, trên
cùng kết nối `sandboxd`, và cần `sandbox:execute`. Script là phần thân của
một hàm async: nó đọc các giá trị được liên kết dưới dạng `args`, tệp đầu vào trong
`inputs`, ghi tệp vào `outputs`, có thể `await`, và thứ nó `return` là
`result` của bước - `null` khi nó không trả về gì. `require` tải các module có sẵn của Node
và bất cứ thứ gì runtime đã cài đặt. Hãy chọn một runtime có Node.

Các lỗi của nó giống lỗi của sandbox Python, được đặt tên theo JavaScript: một lỗi được ném ra là
`JAVASCRIPT_ERROR`, một kết quả không phải giá trị JSON - một hàm, một `BigInt` -
là `JAVASCRIPT_OUTPUT_NOT_JSON`, còn hết thời gian và giới hạn đầu ra là
`JAVASCRIPT_SANDBOX_TIMEOUT` và `JAVASCRIPT_OUTPUT_TOO_LARGE`.

::: app.workflows.nodes.code_javascript_sandbox._handler.JavaScriptSandboxConfig

::: app.workflows.nodes.code_javascript_sandbox._handler.JavaScriptSandboxOutput

## workflow.run { #workflow-run }

**Chạy một quy trình.** Chạy phiên bản đã xuất bản của một quy trình khác, quy trình bắt đầu
từ **Được gọi bởi quy trình**, với `input` được liên kết, dưới danh nghĩa mà run này đang hoạt động. Bước
chờ run được gọi kết thúc và chuyển tiếp `output` của nó, hoặc thất bại với
`CALLED_WORKFLOW_FAILED` kèm lỗi của run được gọi; khi tắt **Chờ nó hoàn tất**,
bước chuyển tiếp run đã khởi động ngay lập tức. Run được gọi được liên kết với bước và
với chuỗi của run này. Một lần gọi vào quy trình đang chạy ở phía trên trong chuỗi
thất bại với `WORKFLOW_CALL_LOOP`, và một lần gọi sâu hơn năm cấp thất bại với
`WORKFLOW_CALL_TOO_DEEP`. Một lần chạy thử bản nháp sẽ gọi thật quy trình đã xuất
bản.

::: app.workflows.nodes.workflow_run._handler.WorkflowRunConfig

::: app.workflows.nodes.workflow_run._handler.WorkflowRunOutput

## Thêm một nút { #adding-a-node }

Một nút là một gói dưới `backend/app/workflows/nodes/`: `__init__.py`
đăng ký một `NodeDefinition`, `_handler.py` hiện thực nó, và `README.md`
giải thích vì sao nó tồn tại. `load_builtins` import gói đó.
`tests/test_workflow_node_layout.py` bắt buộc tuân theo bố cục này. Một handler trả về
`Completed`, `Waiting`, `Failed` hoặc `Uncertain` và không bao giờ ném ngoại lệ. Nó đọc
run mà nó đang thực thi từ `app.services.workflow_execution.context.current()`.

Một nút có kiểu khai báo ba model Pydantic: cấu hình, được đặt trong trình chỉnh sửa và
cố định khi xuất bản; đầu vào, có các trường là thứ mà liên kết điền vào; và
đầu ra, thứ mà các bước sau liên kết tới. `extra="forbid"` trên mỗi model giúp lỗi gõ không lọt vào
một đồ thị đã xuất bản. Chọn `retry_guarantee` theo những gì việc lặp lại lần gọi sẽ gây ra:
`idempotent` khi chính handler làm cho việc lặp lại trở nên vô hại - một thao tác ghi bảng truyền
`operation_key()` - `at_least_once` khi việc lặp lại là chấp nhận được, và `none` khi
không chấp nhận được. Một nút đọc hoặc ghi một tài nguyên khai báo `check_resources`, thứ mà
việc xuất bản chạy theo tác giả và mỗi run chạy theo chủ thể của nó.

Console vẽ một nút từ định nghĩa của nó, với biểu tượng và màu sắc trong
`frontend/src/components/workflows/node-visuals.ts`. Hãy kiểm thử handler trực tiếp cho
các trường hợp từ chối của nó, và chạy nó một lần qua `tests/integration/workflow_run_support.py`
để chứng minh cấu hình, liên kết và đầu ra của nó trong một run thật.

::: app.workflows.contracts.definition.NodeDefinition
