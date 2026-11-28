---
source_sha: "b4f01f7af48e"
---

# Model và provider { #models-and-providers }

!!! tip "Bạn cần quyết định chứ không phải cấu hình?"

    Trang này mô tả cơ chế bên trong. [Chọn model](choosing-models.md) trả lời câu
    hỏi agent nên dùng model *nào* — open weights hay mã nguồn đóng, điều gì thực sự
    quyết định hóa đơn, và vì sao lựa chọn đó có thể đảo ngược.

Mẫu ban đầu mà nền tảng này phát triển từ đó dựng một model duy nhất từ biến môi
trường.

Cách đó không còn dùng được ngay khi nhiều tổ chức chia sẻ một bản triển khai: mỗi
tổ chức cần khóa riêng, mặc định riêng, và khả năng thay đổi một trong hai mà không
phải triển khai lại.

Vì vậy, model được dựng **cho từng lần run**, từ cơ sở dữ liệu:

```
model profile → credential → unsealed secret → provider client → Model
```

Không có gì về việc agent dùng model nào nằm trong `.env`.

## Khóa model cá nhân { #personal-model-keys }

Trong mục **Quyền truy cập model** của Builder, giữ **Dùng khóa của tổ chức** (mặc định), hoặc chọn **Mỗi người dùng kết nối khóa riêng**. Chế độ cá nhân giữ cố định model và endpoint do quản trị viên chọn. Chế độ này hỗ trợ các provider trò chuyện dùng khóa API, không có model dự phòng và không cho đổi model theo từng cuộc trò chuyện.

Một thành viên đã đăng nhập mở agent trong trò chuyện trên web và kết nối khóa của mình qua biểu mẫu riêng tư phía trên ô soạn tin nhắn hoặc trong phần điều khiển trò chuyện. Khóa không bao giờ đi vào tin nhắn, prompt hay chỉ dẫn của agent. Cùng một kết nối được dùng lại cho các agent trong tổ chức này có cùng provider và endpoint. Thiếu khóa thì run bị chặn trước khi gửi yêu cầu tới model; lỗi xác thực không bao giờ chuyển sang dùng khóa của tổ chức. Thay khóa trong cài đặt trò chuyện, hoặc gỡ kết nối trong **Vault → Kết nối model của bạn**. Lưu khóa không kiểm tra khóa đó với provider.

Biểu mẫu khóa riêng tư gửi kèm profile, provider, endpoint và model dự kiến đang hiển thị cho người dùng. Nếu đích đến đó thay đổi trước khi lưu, máy chủ từ chối khóa với lỗi xung đột; biểu mẫu tải lại đích đến và xóa khóa đã nhập trước lần thử tiếp theo.

Chế độ cá nhân hiện không áp dụng cho kênh (riêng tư và nhóm), widget, trang được host, run qua HTTP API, lịch, trình kích hoạt, chủ đề chạy nền, giọng nói, người duyệt và model riêng của capability. Hãy tạm dừng hoặc gỡ các kênh đang hoạt động, các bề mặt công khai và tác vụ định kỳ trước khi xuất bản ở chế độ này. Việc tạo hoặc kích hoạt lại một bề mặt không tương thích sẽ bị từ chối, và runtime cũng thực thi đúng quy tắc đó. Trang được host và JWT của widget không xác định được thành viên đã đăng nhập của instance.

Ủy quyền được hỗ trợ trong trò chuyện trên web khi đã đăng nhập. Một agent phụ ở chế độ cá nhân phải dùng đúng model profile đã chọn trên agent gốc ở chế độ cá nhân. Agent cha ở chế độ tổ chức không thể tiêu khóa cá nhân, và agent được ủy quyền ở chế độ cá nhân không thể chọn model hay endpoint khác. Các giới hạn này được kiểm tra khi xuất bản, khi tiếp nhận bề mặt, khi promote và lúc runtime, kể cả với ủy quyền lồng nhau và khi tiếp tục sau phê duyệt.

Agent được ủy quyền ở chế độ tổ chức giữ thông tin xác thực riêng của chúng. Agent chuyên trách inline kế thừa chế độ của agent cha; agent chuyên trách động ở chế độ cá nhân giữ nguyên model đã cấu hình của agent cha. Quyền truy cập MCP cá nhân giữ nguyên các ranh giới người gọi hiện có.

Khi thiếu kết nối cho agent phụ, thông báo sẽ nêu tên agent và kết nối model. Mở cài đặt trò chuyện của agent đó để kết nối khóa của bạn; nếu agent không hiển thị với bạn, hãy xin quyền truy cập từ chủ sở hữu của nó. Runner kiểm tra cây ủy quyền trước các lệnh gọi model và kiểm tra lại khi tiếp tục. Khóa cho endpoint khác, khóa của thành viên khác hay khóa của người duyệt không bao giờ thay thế được kết nối còn thiếu của người gọi.

Thông tin xác thực được mã hóa cho chủ sở hữu của nó trong vault, và bị xóa khi tư cách thành viên hoặc tài khoản người dùng của họ bị gỡ. Thay đổi endpoint đã được chấp thuận đòi hỏi một kết nối mới. Thay khóa của một thành viên không thay đổi khóa của thành viên khác hay model profile dùng chung.

Mạo danh một thành viên khác không bao giờ cấp quyền truy cập vào các kết nối model cá nhân của họ: yêu cầu xem, sửa hoặc dùng khóa của họ bị từ chối trước khi truy cập vault.

Lịch sử trò chuyện riêng tư tuân theo các đích model đã được chấp thuận, kể cả model dự phòng; xem [lịch sử trò chuyện](console.md#chat) về việc chuyển kết nối và tiếp tục các run đang chờ.

## Một model profile { #a-model-profile }

Một hàng trong một tổ chức: nhãn, provider, model id, cài đặt mặc định, và
[bí mật trong vault](secrets.md) dùng để xác thực.

Spec của agent chỉ định một profile qua `model_profile_id`, và run sẽ phân giải nó.

!!! tip "Model id cố ý là văn bản tự do"

    Có bộ chọn để hỗ trợ, nhưng trường này chấp nhận bất cứ gì bạn gõ.

    Provider có thể ra model mới ngay sáng hôm sau khi mọi danh sách ở đây được cập
    nhật, và một trường không diễn đạt được "chính model đó" là trường mà người ta
    sẽ lách bằng cách sửa spec bằng tay.

### Profile mà agent không thể chạy trên đó { #a-profile-an-agent-cannot-run-on }

Một profile có thể chỉ định một model không thể trò chuyện: model chuyển văn bản
thành giọng nói như `gpt-4o-mini-tts`, model giọng nói thời gian thực, model chép
lời, model hình ảnh, model video hoặc model embedding. Agent dùng model như vậy sẽ thất bại ngay lượt đầu. Chuyển văn bản thành giọng nói,
tạo hình ảnh và chép lời không dùng profile: mỗi tính năng tự chỉ định provider
và model của riêng nó.

Nền tảng nhận biết các model này từ danh mục của chính nó (các danh sách giọng nói thời gian thực, chuyển văn bản thành giọng nói,
chép lời, hình ảnh, video và embedding). `GET /providers/model-profiles`
đánh dấu mỗi profile bằng `chat_capable` và `output_modalities`, và
`GET /providers/{provider}/models` đánh dấu mỗi gợi ý bằng `chat_capable`.
Hai trường đó cũng đọc danh sách của provider có nêu rõ mỗi model xuất ra gì
(OpenRouter và router của Hugging Face có làm vậy), khi tiến trình API đã
tải danh sách đó. Danh sách đó chỉ thay đổi những gì bộ chọn đưa ra. Nó không bao
giờ từ chối việc xuất bản, vì một tiến trình API khác có thể chưa tải nó. Console cũng
cập nhật các profile đã lưu khi danh sách đến muộn hơn. Các alias của provider như
`openai_codex` và `google_cloud` dùng danh mục của nhà cung cấp tương ứng. Khi đó:

- Bảng model của Builder, bộ chọn người duyệt và agent chuyên trách, các trường model
  của follow-ups và bước trình duyệt, và bộ chọn mô tả hình ảnh của kho tri thức
  không đưa ra model như vậy. Nếu một agent đã chỉ định một model như vậy, Builder vẫn
  hiển thị nó, được đánh dấu là không phải model trò chuyện. Với thành viên có quyền quản lý kết nối,
  Builder cũng liệt kê các model còn lại, được đánh dấu và không chọn được, để có thể
  gỡ chúng.
- Bộ chọn model của trò chuyện và biểu mẫu thêm model của Builder không
  gợi ý model như vậy, và từ chối nếu người dùng gõ vào.
- Xuất bản từ chối model như vậy khi nó là model của agent, của người duyệt, của agent chuyên trách,
  model bước trình duyệt hoặc model follow-ups, và nêu tên model đó. Xuất bản cũng từ chối
  profile có danh sách dự phòng chứa model như vậy. Cùng phép kiểm tra đó chạy khi rollback,
  khi kiểm tra bản nháp, khi chạy thử trong Builder và khi bật một capability
  từ trò chuyện. Một phiên bản đã lưu dùng model như vậy vẫn tải được, nhưng không thể
  khôi phục khi profile của nó chỉ định một model không phải model trò chuyện hoặc liệt kê model đó làm dự phòng.
  Hãy trỏ profile đó sang một model trò chuyện, hoặc xuất bản phiên bản mới.
- Một run bỏ qua model dự phòng như vậy khỏi chuỗi của nó, giống như một model đã bị xóa, khi
  model đó được thêm vào profile sau khi xuất bản.
- Một cuộc trò chuyện chỉ định model như vậy thay cho model của agent, từ
  trò chuyện hoặc qua API, bị từ chối trước khi run bắt đầu.
- Một model mà danh mục không phân loại, như model Ollama hoặc model
  vừa ra sáng nay, được cho phép. Model chưa biết không phải là lý do từ chối. Một profile
  có endpoint riêng (`base_url`) không bao giờ được phân loại, dù model id là gì:
  danh mục mô tả API của chính provider, còn một máy chủ tương thích OpenAI
  có thể phục vụ model trò chuyện dưới bất kỳ tên nào.

Bộ chọn model cho tính chủ động tuân theo cùng quy tắc. Phép kiểm tra danh mục ổn định cũng
chạy khi cấu hình tính chủ động và mỗi khi một profile được phân giải cho
yêu cầu văn bản thông thường, kể cả mô tả hình ảnh lúc cấu hình và lúc worker
xử lý. Cấu hình cũ vẫn tải được; hãy thay model không tương thích trước khi dùng
chúng. Vẫn luôn có thể tắt tính năng. Tên deployment của Azure không được phân loại
dựa trên ID model gốc trong danh mục.

### Model mà agent mới bắt đầu với { #the-model-a-new-agent-starts-on }

Không có model mặc định cho toàn tổ chức. Spec của agent chỉ định model của nó,
và xuất bản từ chối spec không chỉ định model nào.

Một agent mới không chỉ định model sẽ bắt đầu với model của tổ chức khi
tổ chức có đúng một model mà agent có thể chạy trên đó. Đó là một model trò chuyện có
khóa, hoặc một model tự host được lưu để chạy không cần khóa, mà xuất bản chấp nhận nguyên
trạng, kể cả các model dự phòng. Quy tắc này áp dụng cho mọi cách tạo agent: **Agent
mới** trong console, `POST /agents` không có `model_profile_id`, một mẫu, một
bản sao của bản nháp chưa có model, và một agent chuyên trách được promote.

Architect, trợ lý của tổ chức, tự chọn model khi
xuất bản: model trò chuyện đầu tiên mà xuất bản chấp nhận, và không bao giờ là model trên
[tài khoản ChatGPT đăng nhập](#running-on-a-chatgpt-subscription). Architect phục vụ
toàn tổ chức, còn một tài khoản đăng nhập là gói đăng ký của một người: run của các thành viên
không thấy nó trong vault bị từ chối, còn run của những người thấy được, như
chủ sở hữu và quản trị viên của tổ chức, sẽ tiêu vào gói đó. Nếu chỉ có tài khoản đăng nhập, Architect chờ
một model khác.

Một tài khoản đăng nhập mà ai đó chọn trong bản nháp của Architect, hoặc một model dự phòng về tài khoản đó, vẫn giữ
nguyên, nhưng chỉ được xuất bản khi người có quyền thay đổi cài đặt của tổ chức
xuất bản nó trong Builder. Một
Architect đã được xuất bản trên một tài khoản đăng nhập giữ model đó cho đến khi người có quyền
thay đổi cài đặt của tổ chức chọn model khác trong **Xây dựng > Model** và
xuất bản.

Model được ghi vào bản nháp, nên agent xuất bản được mà không cần ai mở
**Model**, và lịch sử của nó cho thấy nó được xuất bản trên model nào. Spec đã chỉ định
model thì giữ model đó. Khi đó bản nháp được tính là đang dùng model, nên model không thể
bị xóa cho đến khi agent chuyển sang model khác hoặc bị xóa; lưu trữ agent là không
đủ. Để chỉ đổi khóa hoặc endpoint của model, hãy sửa trực tiếp
([Thay đổi khóa hoặc endpoint của profile](#changing-a-profiles-key-or-endpoint)).

Bản nháp vẫn không có model khi tổ chức không có model nào, hoặc có nhiều hơn một.
Các profile không thể chạy agent không được tính: profile không có khóa, model
chuyển văn bản thành giọng nói và các model khác trong
[Profile mà agent không thể chạy trên đó](#a-profile-an-agent-cannot-run-on), và cũng không tính profile
mà xuất bản sẽ từ chối, như profile có model dự phòng thuộc loại đó. Model trên
[tài khoản ChatGPT đăng nhập](#running-on-a-chatgpt-subscription) không bao giờ được chọn thay
ai đó, vì đó là gói đăng ký của một người, nhưng nó vẫn được tính là một model.

Agent mới cũng không bắt đầu với model có danh sách dự phòng chứa một tài khoản đăng nhập trong
ba mục đầu, tức là những mục mà run sẽ thử: khi model thất bại, run của bất kỳ ai
thấy được tài khoản đăng nhập đó sẽ dự phòng sang gói đăng ký đó. Architect
cũng không chọn model như vậy. Người soạn agent vẫn có thể chủ ý chọn một model như vậy
và xuất bản.

Khi đó xuất bản từ chối bản nháp với thông báo *No model selected - pick one under Build >
Model before publishing*. Lời từ chối cũng đánh dấu trường đó (`model_profile_id` trong
`details.fields`), và console hiển thị **Đến Model** bên cạnh, mở
thẻ **Xây dựng** tại thẻ **Model**.

### Thay đổi khóa hoặc endpoint của profile { #changing-a-profiles-key-or-endpoint }

Agent chỉ định profile bằng id. Để chuyển một model sang khóa khác, endpoint
khác hoặc API OpenAI còn lại, hãy sửa trực tiếp profile:
`PATCH /providers/model-profiles/{id}` thay đổi `secret_id`, `base_url`, `api`,
`params` hoặc `label` và giữ nguyên id. Mọi agent trên profile đó dùng thay đổi
từ lần run kế tiếp. Không ai phải xuất bản lại gì cả.

Trong bảng model của Builder, hãy đổi khóa, endpoint hoặc API của model
đang dùng. Khi đó nút đổi thành **Cập nhật model**, và bảng thông báo rằng mọi
agent trên model này sẽ chuyển theo. **Thêm model** vẫn là nút dành cho
provider hoặc model khác, và cho model mà bạn đặt tên riêng. Dùng
**Đặt tên khác** để chỉ agent này có một model riêng.

Việc sửa tuân theo cùng quy tắc như khi tạo và cần cùng quyền `connections:manage`.
Khóa mới phải nằm trong vault của tổ chức này, bạn phải thấy được nó,
và nó phải được lưu cho provider của profile. Endpoint mới kiểm tra khóa đã lưu theo
cùng cách, vì endpoint là nơi khóa được gửi tới. Provider cần
khóa thì không thể bị bỏ khóa. Provider không cần khóa và không có khóa vẫn giữ endpoint. Nhãn
phải giữ được tính duy nhất.

Nếu bạn đổi endpoint mà không gửi `api`, một API vốn chỉ là
mặc định của endpoint cũ sẽ chuyển sang mặc định của endpoint mới, còn API
do ai đó chủ động chọn thì giữ nguyên. Nhật ký kiểm toán ghi `model_profile.updated` với
tên các trường đã thay đổi, không ghi giá trị của chúng. Bạn không thể đổi provider hay
model id. Model khác là profile khác.

Vì vậy `connections:manage` là thẩm quyền chuyển mọi agent trên một model,
kể cả các agent mà bạn không thể sửa: endpoint mới sẽ nhận yêu cầu của chúng từ
lần run kế tiếp. Hãy cấp quyền này cho những người quản lý model của tổ chức.

### Profile không có khóa { #a-profile-without-a-key }

Nếu bạn xóa một khóa khỏi vault, các profile của nó vẫn còn với `secret_id` được đặt thành
null, và `GET /providers/model-profiles` đánh dấu chúng `missing_key: true`. Một
profile được cố ý lưu không có khóa thì khác: một model tự host hoặc một
gateway không xác thực gì, trên provider không cần khóa và có endpoint, như
Ollama trong mạng của bạn hoặc một máy chủ tương thích OpenAI. Nó ghi nhận điều đó dưới dạng
`runs_without_key` và tiếp tục chạy. Một profile gateway từng có khóa rồi bị mất
khóa thì được đánh dấu `missing_key` như mọi profile khác. Khi đó:

- Bộ chọn model của agent và của trò chuyện không đưa ra profile đó. Nếu một agent đã chỉ định nó,
  Builder hiển thị nó với nhãn **không có khóa** và yêu cầu bạn cấp khóa cho nó.
- Xuất bản từ chối nó và nêu tên model. Xuất bản cũng từ chối profile có ba
  model dự phòng đầu tiên chứa một profile không có khóa, vì run sẽ bỏ qua nó. Run trên
  profile đó thất bại với lỗi "no key configured".
- Để sửa, hãy mở một agent trên model đó và chọn khóa trong **Model**, rồi
  nhấn **Cập nhật model**. Mọi agent trên model đó sẽ hoạt động lại.

### Xóa một profile { #deleting-a-profile }

`DELETE /providers/model-profiles/{id}` từ chối xóa profile đang được agent dùng. Phản hồi
là `409 IN_USE`, và `details.agents` liệt kê từng agent mà bạn thấy được, theo id
và tên. `details.hidden_agents` đếm số agent mà bạn không thấy được. Một profile
đang được dùng khi bản nháp của agent, phiên bản đang phục vụ của nó hoặc một phiên bản mà một môi trường
ghim chỉ định profile đó ở bất kỳ đâu: làm model của agent, của người duyệt hoặc của
agent chuyên trách, hoặc trong một capability, như model follow-ups hoặc model bước
trình duyệt.

Agent đã lưu trữ vẫn được tính, vì bỏ lưu trữ sẽ khôi phục phiên bản mà chúng từng
phục vụ. Lời từ chối đánh dấu chúng là `archived`: agent đã lưu trữ không thể xuất bản, nên
hãy xóa nó, hoặc khôi phục rồi chuyển nó sang model khác. Các phiên bản cũ không còn được phục vụ thì không
được tính. Hãy chuyển các agent khác sang model khác trước. Để chỉ đổi khóa, hãy sửa profile
thay vì xóa.

### Model dự phòng { #fallbacks }

Một profile có thể liệt kê các profile dự phòng, được thử theo thứ tự. Chỉ ba mục đầu
được runner dùng và được kiểm tra khi xuất bản. Sự cố của một provider không nên
làm sập các agent của một tổ chức khi tổ chức đó đã cấu hình khóa thứ hai hoặc
provider thứ hai.

!!! warning "Model dự phòng không hiển thị trong bản ghi run"

    Hàng run được ghi trước yêu cầu đầu tiên, mang nhãn, provider và secret id
    của profile **chính**. Nếu một model dự phòng phục vụ lượt đó, run vẫn
    ghi tên profile chính.

    Vì vậy các câu hỏi "chúng ta đã chi bao nhiêu cho OpenAI" và "khóa nào tốn nhiều nhất" được trả lời
    bằng profile được *hỏi* đầu tiên, không phải profile đã trả lời. Bạn nên
    biết điều này trước khi dựa vào các con số đó trong lúc có sự cố.

### Cài đặt model { #model-settings }

Theo từng profile, và có thể ghi đè theo từng agent qua `model_settings` của spec:
`temperature`, `top_p`, `max_tokens`, `parallel_tool_calls`, `timeout`. Xem
[tài liệu tham chiếu spec](reference/spec.md#model-settings).

**Prompt caching được bật theo mặc định**, qua cài đặt `cache` trung lập với provider
của Pydantic AI. Mỗi yêu cầu trong một run gửi lại chỉ dẫn, schema của công cụ
và toàn bộ lịch sử, nên phần đầu ổn định và cuộc trò chuyện được đánh dấu làm điểm
ngắt cache, và mỗi yêu cầu đọc phần của yêu cầu trước đó từ cache.
Điều này áp dụng ở mọi provider hỗ trợ caching tường minh - Anthropic, các model
Anthropic và Nova của Bedrock, các model Anthropic và Gemini của OpenRouter, OpenAI từ
GPT-5.6 - và không thay đổi gì ở provider tự cache, như Google. Một
profile tắt tính năng này bằng `cache: false`, hoặc chỉ cache chỉ dẫn và
công cụ bằng `cache: {"messages": false}`. Cờ riêng của provider mà profile
đã đặt, như `anthropic_cache_messages`, vẫn được ưu tiên cho profile đó.

Bản tin hằng ngày, gợi ý và bảo trì bộ nhớ hiển thị các mặc định này trong
bộ chọn model của tổ chức, cùng với mức độ suy luận. Các thay đổi được lưu
tường minh vào model profile dùng chung và ảnh hưởng đến mọi nơi dùng profile đó.
Điều khiển chưa đặt thì không gửi giá trị ghi đè nào; hãy để các tham số không được hỗ trợ ở mặc định của provider.
Agent có thể ghi đè mức suy luận qua
[capability `thinking`](reference/capabilities.md#thinking), dùng cài đặt trung lập với provider
của Pydantic AI. Các vai trò chạy nền không có spec agent và dùng trực tiếp mặc định
`thinking` của profile.

### Responses hay Chat Completions { #responses-or-chat-completions }

OpenAI công bố hai API cho cùng các model, và profile trên `openai`,
`azure` hoặc `stav` lưu yêu cầu của nó đi tới API nào: `responses` hoặc `chat`. Mọi provider
khác chỉ phục vụ một API và không lưu gì ở đây.

Không API nào đúng ở mọi nơi. Các model mới nhất của OpenAI chỉ được phục vụ trên Responses
và trả lời Chat Completions bằng lỗi 400, trong khi phần lớn máy chủ tương thích OpenAI -
vLLM, LM Studio, một proxy LiteLLM - chỉ triển khai Chat Completions. Vì vậy
lựa chọn này là một trường trên profile, trong **Agent → thêm model → API**, và
biểu mẫu bắt đầu với giá trị mặc định:

| Profile | Mặc định |
|---|---|
| `openai`, không có endpoint (API của chính OpenAI) | `responses` |
| `openai` có endpoint | `chat` |
| `azure` | `chat`, vì Responses API cần `api_version` mới và bí mật có thể ghim phiên bản cũ hơn |
| `stav` | theo model: `chat` nếu model được phục vụ ở đó, ngược lại là `responses` |

Mặc định chỉ là điểm khởi đầu của biểu mẫu. Một endpoint OpenAI theo vùng như
`https://eu.api.openai.com/v1` là endpoint phục vụ Responses, nên hãy chọn API đó
ở đây. Lựa chọn bị bỏ trống được lưu thành giá trị mặc định, nên việc đổi mặc định
về sau không làm thay đổi profile hiện có.

**Profile Responses không lưu cuộc trò chuyện ở phía OpenAI.** Responses
API lưu mỗi phản hồi ở phía OpenAI trừ khi được yêu cầu không làm vậy, còn Chat
Completions mặc định không lưu gì, nên model Responses gửi
`store: false`. Phần suy luận được chuyển giữa các lượt dưới dạng nội dung đã mã hóa thay vì
qua id của phản hồi đã lưu, nên không có gì cần bản lưu đó. Profile nào
muốn lưu thì đặt `openai_store` thành `true` trong cài đặt của nó.

### Nơi chạy các yêu cầu của profile Stav { #where-a-stav-profiles-requests-run }

Profile trên `stav` lưu một vùng: `eu`, `eea` hoặc `global`. Stav chỉ trả lời
từ các endpoint tính toán trong vùng đó, chỉ chuyển dự phòng trong vùng đó, và
từ chối yêu cầu mà nó không thể phục vụ ở đó. `global` không đặt giới hạn riêng nào. Vùng chỉ thu hẹp những gì chính sách
riêng của workspace Stav cho phép.

Đặt vùng trong **Agent → thêm model → Vùng**. Biểu mẫu bắt đầu với `eu`, và vùng
bị bỏ trống được lưu thành `eu`, nên profile không bao giờ rời EU trừ khi nó được
lưu với `eea` hoặc `global`.

Vùng được gửi dưới dạng header `X-Stav-Runs-In` trong mọi yêu cầu, không nằm trong
body, nên `extra_body` trong cài đặt của profile không thể thay thế nó.

Danh mục Stav tùy chỉnh dùng khóa vault được chọn trong biểu mẫu. Người gọi phải thấy được khóa đó; ứng dụng không bao giờ chọn một khóa ẩn của tổ chức cho URL tùy chỉnh. Cache danh mục có xác thực được tách theo thông tin xác thực. `extra_headers` ở cấp yêu cầu không thể ghi đè giới hạn EU hoặc EEA của profile.

### Gateway Otari { #otari-gateway }

Chọn **Otari** khi thêm model, lưu khóa API của Otari vào vault và chọn khóa đó cho profile. **Endpoint** là bắt buộc: nhập `https://api.otari.ai/api/v1` cho Otari được host sẵn. Với tài khoản Otari EU, đặt `https://eu.api.otari.ai/api/v1`; với gateway tự host, dùng gốc API của nó kết thúc bằng `/api/v1`, mà API và worker truy cập được.

Nhấn **Tải model** sau khi chọn endpoint và khóa. Sửa một trong hai đòi hỏi xác nhận lại đích đến; gõ địa chỉ không bao giờ gửi khóa đi.

Gợi ý model đến từ endpoint `/models` có xác thực của gateway đó, dùng khóa đã chọn. Endpoint tùy chỉnh đòi hỏi `connections:manage` và quyền truy cập khóa đó. Cache danh mục được tách theo endpoint và thông tin xác thực; danh sách tùy chỉnh bị lỗi không bao giờ bị thay bằng danh mục của bản host sẵn. Trường model cũng chấp nhận bộ chọn model như `anthropic:claude-sonnet-4-6`, hoặc một alias/chính sách định tuyến được cấu hình trong Otari.

Tích hợp này dùng [`pydantic-ai-otari`](https://github.com/mozilla-ai/otari/tree/main/integrations/pydantic-ai-otari): `OtariProvider` của nó cung cấp profile họ model cho model Chat Completions của Pydantic AI, giống như `OtariModel`. Yêu cầu luôn dùng Chat Completions; biểu mẫu không đưa ra Responses hay các điều khiển vùng của Stav. Khóa và endpoint được truyền tường minh từ profile, không có phương án dự phòng từ biến môi trường `OTARI_*` hay `OPENAI_API_KEY`. Budget và định tuyến của gateway Otari là các biện pháp kiểm soát bổ sung; AgenticOS vẫn áp dụng budget và phê duyệt của riêng nó.

Bộ chọn trực tiếp dạng `provider:model` dùng giá trong danh mục đi kèm của model gốc cho budget của AgenticOS; alias định tuyến trần và model chưa biết vẫn được đánh dấu tường minh là chỉ định giá một phần. Đây là ước tính theo giá của bên gốc: hãy dùng chế độ xem mức sử dụng của Otari để biết phí của gateway.

## Provider { #providers }

Các provider trò chuyện được Pydantic AI hỗ trợ, cộng thêm Otari qua gói tích hợp của nó, Stav với định tuyến theo vùng và MiniMax qua API tương thích của nó.

Các provider tiêu chuẩn dùng cơ chế suy ra model và provider của Pydantic AI. Nền tảng ghi nhận dạng thông tin xác thực và tích hợp các gói provider khi cần.

!!! info "Custom URL nghĩa là gì"

    SDK của provider có tham số endpoint, nên bạn có thể trỏ một profile tới
    gateway, proxy LiteLLM hoặc máy chủ model trong mạng của bạn thay vì
    API công khai của nhà cung cấp.

    Đây là một trường trên **profile**, không phải trên khóa. Khóa cho biết cái gì
    dùng để xác thực, endpoint cho biết yêu cầu đi đâu — nên cùng một khóa có thể
    đứng sau một proxy staging và một proxy production dưới dạng hai profile.

    Đặt trong **Agent → thêm model → Endpoint**, chỉ xuất hiện với các
    provider được đánh dấu bên dưới. Lưu endpoint cho provider không hỗ trợ sẽ bị từ chối,
    chứ không phải được chấp nhận rồi bị bỏ qua.

### Được host sẵn { #hosted }

| Provider | id | Thông tin xác thực | Custom URL |
|---|---|---|---|
| OpenAI | `openai` | Khóa API, hoặc không có | ✓ |
| Anthropic | `anthropic` | Khóa API | ✓ |
| Google Gemini | `google` | Khóa API | ✓ |
| TypeSafe (Jev) | `typesafe` | Khóa API | ✓ |
| OpenRouter | `openrouter` | Khóa API |  ✓ |
| Otari | `otari` | Khóa API | ✓ |
| Alibaba Cloud | `alibaba` | Khóa API | ✓ |
| Cerebras | `cerebras` | Khóa API | |
| DeepSeek | `deepseek` | Khóa API | |
| Fireworks AI | `fireworks` | Khóa API | |
| GitHub Models | `github` | Khóa API | |
| GitHub Copilot | `github_copilot` | token tài khoản / đăng nhập cá nhân | |
| Groq | `groq` | Khóa API | |
| Heroku AI | `heroku` | Khóa API | ✓ |
| LLMTR | `llmtr` | Khóa API | |
| Mistral | `mistral` | Khóa API | |
| MiniMax | `minimax` | Khóa API | ✓ |
| Kimi Code (plan) | `kimi_code` | Khóa API | ✓ |
| Alibaba Coding Plan | `alibaba_coding_plan` | Khóa API | ✓ |
| OpenCode Go | `opencode_go` | Khóa API | ✓ |
| Ollama Cloud | `ollama_cloud` | Khóa API | ✓ |
| Nous Portal | `nous_portal` | Khóa API | ✓ |
| Inception | `inception` | Khóa API | ✓ |
| Cline | `cline` | Khóa API | ✓ |
| Chutes | `chutes` | Khóa API | ✓ |
| Synthetic | `synthetic` | Khóa API | ✓ |
| CLIProxyAPI (subscription gateway) | `cliproxyapi` | Khóa API | ✓ |
| Moonshot AI | `moonshotai` | Khóa API | |
| Nebius AI Studio | `nebius` | Khóa API | |
| OVHcloud AI Endpoints | `ovhcloud` | Khóa API | |
| SambaNova | `sambanova` | Khóa API | ✓ |
| Stav.ai | `stav` | Khóa API | ✓ |
| Together AI | `together` | Khóa API | |
| Vercel AI Gateway | `vercel` | Khóa API | |
| Z.AI | `zai` | Khóa API | ✓ |
| xAI (Grok) | `xai` | Khóa API | ✓ (`api_host`) |
| Cohere | `cohere` | Khóa API | |
| Hugging Face | `huggingface` | Khóa API | ✓ |

LLMTR chỉ liệt kê các model công bố `CHAT_COMPLETIONS`. Model chưa có giá đã được xem xét trong bản chụp đi kèm chỉ có thể chạy khi không có trần chi phí bằng đô la đang hiệu lực; chi phí của nó vẫn bị đánh dấu là chưa đầy đủ. Một run có budget cũng từ chối các lệnh gọi LLMTR tiếp theo khi mức sử dụng trước đó có chi phí không xác định.

Chọn **MiniMax** để dùng API Chat Completions tương thích OpenAI của nó. Lưu khóa API M Plan của bạn thành một khóa vault MiniMax; khóa API tính phí theo mức dùng thì dùng hình thức thanh toán riêng. Endpoint để trống thì dùng `https://api.minimax.io/v1`; chỉ đặt Endpoint tùy chỉnh cho vùng hoặc gateway mà khóa của bạn thuộc về. Nhập chính xác model ID từ tài khoản của bạn, ví dụ `MiniMax-M3.1-Flash`; tích hợp này không liệt kê danh mục riêng theo gói. Lịch sử MiniMax có định danh provider riêng, nên phần suy luận đã mã hóa của OpenAI không được gửi tới nó. Giá token, khi biết, là ước tính cho budget chứ không phải hóa đơn gói đăng ký của bạn.

Với **Z.AI GLM Coding Plan**, chọn **Z.AI** và đặt tường minh **Endpoint** thành `https://api.z.ai/api/coding/paas/v4` (toàn cầu) hoặc `https://open.bigmodel.cn/api/coding/paas/v4` (Trung Quốc), dùng khóa của gói và vùng đó. Để trống Endpoint thì giữ API tính phí theo mức dùng thông thường; các profile hiện có không thay đổi.

**Khóa của gói đăng ký.** Bốn provider khác tính phí theo gói đăng ký qua một khóa gói cho endpoint tương thích OpenAI. Lưu khóa của gói theo mục đích vault tương ứng; danh sách model đến từ danh mục của chính khóa đó, và Endpoint để trống thì dùng mặc định của gói.

| Provider | Endpoint mặc định | Vùng khác hoặc ghi chú |
|---|---|---|
| Kimi Code (plan) | `https://api.kimi.ai/coding/v1` | Trung Quốc: `https://api.kimi.com/coding/v1` |
| Alibaba Coding Plan | `https://coding-intl.dashscope.aliyuncs.com/v1` | Trung Quốc: `https://coding.dashscope.aliyuncs.com/v1` |
| OpenCode Go | `https://opencode.ai/inference/go/openai/v1` | Endpoint từ chối các model không được phục vụ qua giao thức này |
| Ollama Cloud | `https://ollama.com/v1` | Các model đám mây trong tài khoản Ollama của bạn |

Khóa gói không thay thế được cho khóa API tính phí theo mức dùng của nhà cung cấp. Một số nhà cung cấp giới hạn khóa gói chỉ dùng cho công cụ lập trình; dùng khóa đó từ một nền tảng agent là quyết định của bạn và có thể khiến gói bị giới hạn hoặc tạm ngưng. Budget của AgenticOS coi mức sử dụng này là sử dụng gói đăng ký không định giá.

**Thêm các tài khoản tương thích OpenAI.** Nous Portal, Inception, Cline, Chutes và Synthetic lấy khóa từ console riêng của dịch vụ đó. Endpoint để trống thì dùng mặc định bên dưới, và danh sách model đến từ danh mục của khóa. Gói đăng ký Nous Portal, Chutes và Synthetic được coi là không định giá; tín dụng Cline và mức sử dụng Inception chỉ được định giá khi AgenticOS biết giá của model.

| Provider | Endpoint mặc định |
|---|---|
| Nous Portal | `https://inference-api.nousresearch.com/v1` |
| Inception | `https://api.inceptionlabs.ai/v1` |
| Cline | `https://api.cline.bot/api/v1` |
| Chutes | `https://llm.chutes.ai/v1` |
| Synthetic | `https://api.synthetic.new/openai/v1` |

**Gateway CLIProxyAPI của riêng bạn.** Các tài khoản mà nhà cung cấp không có khóa gói (Antigravity, Grok Build, Devin, Muse Code, đăng nhập Kimi Code và các tài khoản khác) cũng có thể dùng qua một gateway [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) mà bạn hoặc người vận hành của bạn chạy bên ngoài stack. [Tài khoản gói đăng ký](#subscription-accounts) là cùng ý tưởng đó được tích hợp sẵn, với tài khoản của mỗi người được tách riêng. Đăng nhập các tài khoản vào gateway bằng lệnh đăng nhập riêng của nó, thêm một khóa client trong `access.api-keys`, rồi tạo profile **CLIProxyAPI (subscription gateway)** với Endpoint của nó (ví dụ `http://cliproxyapi:8317/v1` cho một container gateway trên mạng của bản triển khai) và khóa client đó. Mọi tài khoản mà gateway nắm giữ đều dùng được bởi bất kỳ ai dùng được profile, nên hãy chạy gateway cá nhân cho tài khoản cá nhân. Thêm host của gateway vào `OUTBOUND_PRIVATE_ALLOWLIST`; máy chủ không bao giờ truy cập được địa chỉ loopback. Nhà cung cấp có thể giới hạn hoặc tạm ngưng tài khoản được dùng theo cách này; rủi ro đó thuộc về chủ tài khoản.

Chọn khóa vault và xác nhận đích đến trước khi tải model. Danh mục tùy chỉnh chỉ dùng khóa và endpoint đó; danh sách không khả dụng thì để trường model có thể sửa được chứ không thay bằng danh mục API chung. Ước tính budget của AgenticOS không đo hạn mức gói đăng ký còn lại của bạn.

### Tài khoản gói đăng ký { #subscription-accounts }

Trong trình soạn agent và bộ chọn model của trò chuyện, bắt đầu với **Gói đăng ký của bạn**, chọn một provider quen thuộc như **Claude Code (Pro, Max)** hoặc **ChatGPT (Codex)**, rồi nhấn **Kết nối**. Trang đăng nhập mở ngay tại chỗ và quay lại bộ chọn model; danh sách đến từ các tài khoản đã kết nối của nhà cung cấp đó, không phải phỏng đoán dựa trên tên model. Tài khoản không khả dụng sẽ có nút **Kết nối lại**. Bạn vẫn có thể quản lý và ngắt kết nối tài khoản trong **Cài đặt → Gói đăng ký**. Khóa API của tổ chức là một nhóm riêng; các gateway và endpoint cấu hình thủ công nằm trong **Nâng cao / endpoint tùy chỉnh**. Các profile `subscription_accounts` và `cliproxyapi` hiện có giữ nguyên ID API của chúng.

Danh mục trò chuyện hiển thị mọi mục có khả năng trò chuyện thay vì lặng lẽ dừng ở 100. Bộ chọn hiển thị số lựa chọn, danh mục là trực tiếp hay là phương án dự phòng giới hạn, và một thao tác làm mới. OpenRouter hiển thị vùng danh mục hiện tại của nó; việc đổi vùng là tường minh và vùng đó được giữ lại khi lưu model mới. Các model đã lưu giữ cài đặt kết nối riêng của chúng.

Trong quá trình làm quen, **Bạn đã có những gói đăng ký nào?** cho phép mọi người chọn các gói hiện có và đăng nhập trước cuộc trò chuyện đầu tiên. Bước này là tùy chọn và dành cho thành viên; các tài khoản này vẫn là cá nhân và không cấu hình model khởi đầu dùng chung của tổ chức.

Khi kết nối nhiều tài khoản cá nhân, hãy mở thẻ **Tài khoản** và chọn tài khoản, giống như khi chọn một khóa API đã lưu. Model gói đăng ký dùng cùng danh sách có tìm kiếm như provider API; chọn một model sẽ áp dụng ngay. Áp dụng một model sẽ gắn nó với tài khoản đó qua một tuyến không công khai; nó không lặng lẽ chuyển sang tài khoản khác. Profile gắn với tài khoản cụ thể đòi hỏi người gọi đã kết nối tài khoản đó. Bộ chọn khôi phục tài khoản và model khi mở lại, và không đưa thông tin định tuyến tài khoản vào tên hiển thị.

**Cài đặt → Gói đăng ký** liệt kê riêng từng tài khoản đã kết nối, với các khung hạn mức, phần trăm còn lại, thanh tiến độ và thời điểm đặt lại. Thẻ **Tài khoản** của bộ chọn model dùng cùng chế độ xem đó cho mọi tài khoản của provider đã chọn.

Claude, Codex, Antigravity và cả hai vùng Kimi Code đọc siêu dữ liệu hạn mức mà không cần gửi yêu cầu suy luận. Claude bao gồm các khung năm giờ, hằng tuần và theo họ model. Antigravity giữ riêng các nhóm model; Kimi giữ các khung hằng tuần và khung trượt. Devin hiển thị các ảnh chụp hằng ngày và hằng tuần được báo cáo. Hạn mức của Grok và Meta không đọc được qua kết nối gateway này.

Mức sử dụng làm mới mỗi phút khi đang hiển thị, hoặc mỗi năm phút đối với Claude, và có thể làm mới thủ công. Các quan sát cũ hơn được đánh dấu là đã cũ. Lần đọc thất bại vẫn hiển thị rõ ràng; dữ liệu hạn mức bị thiếu không bao giờ trở thành hạn mức đầy đủ. Kimi Code (kimi.com) và Kimi Code (kimi.ai) là hai lần đăng nhập theo vùng riêng biệt; không mục nào đại diện cho gói trò chuyện dành cho người tiêu dùng.

Mọi nhóm kết nối hiển thị ngay lập tức. Gói đăng ký đã kết nối hiển thị nhãn trạng thái và danh tính tài khoản; thêm tài khoản khác là thao tác phụ. Mở lại bộ chọn sẽ khôi phục nguồn gói đăng ký và model từ profile gói đăng ký đã lưu.

Model gói đăng ký dùng chỉ dẫn và công cụ của AgenticOS trong runtime Pydantic AI. Chúng không khởi chạy Claude Code hay một bộ khung lập trình nào khác. Trong Capabilities, **Ủy quyền cho agent** nhóm các agent phụ, **Claude Code & Codex** và **Các agent khác đã cài đặt**. Coding Agent vẫn được bật trong mẫu AgenticOS mặc định. Các nhóm đi theo công việc hằng ngày, tri thức, nghiên cứu, đầu ra, ủy quyền, tự động hóa và kênh, với phần tinh chỉnh nâng cao được thu gọn ở cuối. Capability đã bật xuất hiện đầu tiên trong mỗi nhóm, tiếp theo là các capability được đề xuất.

Mọi người đăng nhập vào gói đăng ký của chính họ từ console, và các model trên
provider **Subscription accounts** chạy trên đó. Trong **Cài đặt → Gói đăng ký**, mỗi người kết nối tài khoản Claude (Pro, Max), ChatGPT (Codex),
Google Antigravity, Grok, Kimi, Devin hoặc Meta AI. Khi đăng nhập, hệ thống hiển thị một mã
để nhập trên trang của provider, hoặc yêu cầu địa chỉ mà trình duyệt dừng lại sau
khi chấp thuận.

Profile trên provider này chỉ nhận model id, không có khóa và không có endpoint.
**Thêm model** liệt kê các model mà chính tài khoản của bạn phục vụ. Khi một người trò chuyện với
agent trên profile như vậy, run dùng tài khoản của người đó và không dùng tài khoản
của ai khác. Run được khởi chạy bởi khóa API, bởi khách truy cập agent đã xuất bản hoặc bởi
công việc chạy nền thì không có người nào đứng sau, nên bị từ chối. Cũng vì lý do đó, nền tảng
không bao giờ chọn model như vậy cho agent mới.

Dịch vụ `subscription-gateway` đi kèm stack và chạy
[CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) (MIT) một tiến trình cho mỗi người
trong mỗi tổ chức. Nó khởi động tiến trình của một người ở lần dùng đầu tiên và dừng sau
mười phút không hoạt động. Mỗi tiến trình lắng nghe trên loopback với khóa và
thư mục đăng nhập riêng, và API suy ra yêu cầu đi tới tiến trình nào từ
tổ chức và người dùng; trình duyệt không bao giờ chỉ định nó. Khi một thành viên rời đi, một
job chạy nền xóa các lần đăng nhập của họ; xóa một tổ chức sẽ xóa đăng nhập của mọi
thành viên. Đăng nhập cùng một tài khoản ở hai tổ chức nghĩa là phải đăng nhập
hai lần.

Phạm vi cũng bao gồm ID tư cách thành viên: tham gia lại sẽ tạo phạm vi mới, nên
một job dọn dẹp cũ không thể xóa các tài khoản vừa được kết nối. Việc xóa thông tin xác thực được
đưa vào hàng đợi ngay cả khi gateway bị tắt; gateway bị tắt hoặc gặp lỗi để lại một
job thất bại hiển thị rõ chứ không xác nhận đã xóa. Hãy thử lại job đó sau khi khôi phục
gateway. Lần đọc trạng thái đăng nhập thất bại sẽ hiển thị lỗi và nút Thử lại.

Nhà cung cấp có thể giới hạn cách dùng gói đăng ký bên ngoài ứng dụng của họ và có thể
tạm ngưng tài khoản vì điều đó. Console nêu rõ rủi ro này, và chủ tài khoản
chấp nhận nó. Cursor và Qwen Code không có cách đăng nhập nào mà gateway hỗ trợ, nên chúng
không được đưa ra. Budget của AgenticOS ghi nhận các run này mà không có giá, vì
hạn mức còn lại của gói đăng ký không được đo theo token. Xem
[cấu hình](configuration.md#subscription-accounts) để biết cách chạy gateway.

### Tự host { #self-hosted }

| Provider | id | Thông tin xác thực | Custom URL |
|---|---|---|---|
| System One API | `system-one` | Khóa API, hoặc không có | ✓ |
| Ollama | `ollama` | không có | ✓ |
| LiteLLM proxy | `litellm` | không có | ✓ (`api_base`) |

Hai provider này là lý do "không có thông tin xác thực" là một **loại** được lưu thay vì một chuỗi rỗng.
Máy chủ model trong mạng của bạn thường không có gì để xác thực, và
vault từ chối bí mật rỗng — nên bộ phân giải chuyển nhánh theo một tập đầy đủ các loại thay
vì coi giá trị bị thiếu là một trường hợp đặc biệt.

**Profile không cần khóa cần endpoint của nó, và đó là thứ duy nhất nó cần.** Trường
khóa trở thành tùy chọn ngay khi endpoint được điền. Không có endpoint thì
profile bị từ chối: không có API công khai nào để dự phòng và không có gì để
xác thực.

!!! note "Endpoint mới là thứ đánh dấu profile là tự host, không phải `keyless`"

    `keyless` cũng đúng với `openai`. Các máy chủ tương thích OpenAI (vLLM, LM
    Studio, một proxy LiteLLM) dùng API Chat Completions của nó, đó là lý do một
    profile `openai` có endpoint mặc định dùng API này - xem
    [Responses hay Chat Completions](#responses-or-chat-completions).

    Vì vậy chỉ "không có khóa" thôi thì không phân biệt được một model cục bộ cố ý với một profile
    có khóa đã bị xóa — và khóa ngoại tới bí mật là `ON DELETE SET NULL`,
    khiến trường hợp thứ hai trở nên bình thường. Run chỉ phân giải profile không cần khóa
    khi nó có endpoint; nếu không, run bị từ chối với cùng thông báo "no key
    configured" như trước giờ.

### Endpoint của riêng bạn { #your-own-endpoint }

| Provider | id | Thông tin xác thực | Custom URL |
|---|---|---|---|
| Custom (OpenAI-compatible) | `openai_compatible` | Khóa API | ✓ |
| Custom (Anthropic-compatible) | `anthropic_compatible` | Khóa API | ✓ |

Hai mục này là một *dạng* API chứ không phải một nhà cung cấp. Bạn gõ địa chỉ của một
máy chủ bạn chạy hoặc một gateway bạn tin cậy, và khóa dùng để xác thực với nó. Hãy chọn
mục khớp với kiểu phản hồi của endpoint của bạn:

| Endpoint của bạn phản hồi | Chọn | Địa chỉ cần nhập |
|---|---|---|
| `POST /chat/completions` — vLLM, LM Studio, một proxy LiteLLM, phần lớn gateway | `openai_compatible` | gốc `/v1`, như `https://llm.example/v1` |
| `POST /v1/messages` — dạng API của chính Anthropic | `anthropic_compatible` | gốc API, như `https://llm.example` |

Cả hai đều cần endpoint và khóa. Không có API công khai nào để dự phòng, nên
profile thiếu một trong hai bị từ chối chứ không bị gửi đi nơi khác.

Khóa được lưu trong vault dưới tên riêng của provider, cho biết ở đó
rằng nó xác thực *endpoint đó* chứ không phải API công khai của một nhà cung cấp. Đó là
lý do chúng là các mục riêng thay vì một profile `openai` hoặc `anthropic`
có endpoint: khóa được lưu dưới tên một nhà cung cấp thì chỉ định nhà cung cấp đó.

!!! info "Địa chỉ Anthropic không có `/v1`"

    SDK của Anthropic gửi tới `<endpoint>/v1/messages`, nên endpoint là
    gốc API. Địa chỉ đã kết thúc bằng `/v1` sẽ được tự động cắt bớt, nên
    cách viết nào cũng dùng được — nhưng nền tảng yêu cầu gốc API.

**Tải model** đọc danh sách từ cùng endpoint đó, với cùng khóa đó, nên
danh sách thả xuống đưa ra những gì máy chủ của bạn thực sự phục vụ. Model id vẫn là văn bản
tự do: máy chủ không công bố danh sách vẫn dùng được bằng cách gõ id.

### Khi thông tin xác thực không phải khóa API { #when-the-credential-is-not-an-api-key }

| Provider | id | Thông tin xác thực |
|---|---|---|
| Azure OpenAI | `azure` | khóa **+** endpoint **+** phiên bản API được ghim |
| AWS Bedrock | `bedrock` | access key id, secret key, vùng, session token tùy chọn |
| Google Vertex AI | `google_cloud` | JSON của service account |
| ChatGPT (Codex subscription) | `openai_codex` | một lần đăng nhập ChatGPT, được lưu bằng cách đăng nhập chứ không phải gõ vào |
| ChatGPT (official plan usage) | `openai_chatgpt` | một quyền cấp cho ứng dụng kèm sự đồng ý riêng cho gói, được tạo bằng cách đăng nhập |
| Subscription accounts | `subscription_accounts` | các lần đăng nhập gói đăng ký của chính mỗi người, qua gateway đi kèm; không có khóa |

Ba mục đầu là lý do bí mật có *loại* ngay từ đầu. Một biểu mẫu chỉ thu một
token mờ cho Azure sẽ thu được thứ có thể điền đúng nhưng vẫn
thất bại ở lần run đầu tiên. Xem [các loại bí mật](secrets.md#kinds).

!!! note "Hai id được viết lại trên đường tới SDK"

    Profile `openai` được dựng thành `openai-chat` hoặc `openai-responses`, và
    profile `azure` thành `azure` hoặc `azure-responses`, theo API mà nó lưu, thay vì
    dùng Responses API mà `openai` thuần suy ra. Xem
    [Responses hay Chat Completions](#responses-or-chat-completions).

    `google_cloud` được dựng thành `google-cloud`. Cả hai đều không thay đổi những gì bạn lưu.

### Chạy trên gói đăng ký ChatGPT { #running-on-a-chatgpt-subscription }

`openai_codex` chạy các model OpenAI trên backend Codex qua một gói đăng ký
ChatGPT, thay vì qua khóa API tính phí theo mức dùng. Nó dành cho **sử dụng
cá nhân**: lần đăng nhập là gói đăng ký của một người, và mọi run trên profile
dùng nó đều tính vào giới hạn ChatGPT của người đó.

Không ai gõ được thông tin xác thực này. Thay vào đó, bạn đăng nhập bằng ChatGPT, theo mặc định
bằng một mã ngắn:

1. Trong **Vault → thêm bí mật** (hoặc **Agent → thêm model**, với **ChatGPT
   (Codex subscription)** được chọn, hoặc **Cài đặt → Tài khoản lập trình**), chọn
   **Đăng nhập bằng mã**. Trang thiết bị của ChatGPT mở trong thẻ mới và biểu mẫu
   hiển thị một mã.
2. Nhập mã trên trang đó và chấp thuận việc đăng nhập. Biểu mẫu tự nhận biết
   sự chấp thuận và hoàn tất; không cần dán gì trở lại.

Mã có hiệu lực trong 15 phút, chỉ cho người đã bắt đầu đăng nhập.
Nếu tài khoản của bạn không dùng được mã thiết bị, hãy mở **Dán địa chỉ thay thế**:
chọn **Đăng nhập bằng ChatGPT**, chấp thuận, rồi sao chép địa chỉ mà ChatGPT chuyển
trình duyệt tới (`http://localhost:1455/...`, địa chỉ này không tải được) vào lại
biểu mẫu. Địa chỉ đó cũng chỉ dùng được một lần, chỉ cho người đã bắt đầu
đăng nhập, và chỉ trong vòng 15 phút.

Access token hết hạn và được làm mới trong khi model chạy. Mỗi lần làm mới tiêu
refresh token, nên cặp token mới được niêm phong lại ngay vào cùng bí mật trong vault
đó. Hai run làm mới cùng lúc vẫn có thể tranh chấp nhau. Run thua
bị từ chối, và cách khắc phục là **Kết nối lại** trên bí mật, thao tác này đăng nhập
lại mà không đổi id của nó.

!!! warning "Một lần đăng nhập ChatGPT không phải là gì"

    - **Nó không phải `auth.json` của Codex CLI.** Tệp đó chứa quyền cấp riêng
      của CLI. Refresh token chỉ dùng một lần, nên bên nào làm mới trước
      sẽ khiến bên kia bị đăng xuất.
    - **Nó không phải thông tin xác thực của tổ chức.** Bí mật được tạo ở chế độ riêng tư theo
      mặc định, và model trên đó chỉ chạy cho người có thể thấy lần đăng nhập đó trong
      vault và đang tự mình yêu cầu. Với bất kỳ ai khác - khách truy cập trên trang công khai
      hoặc bản embed, người gọi bằng khóa API - và với công việc chạy nền như
      mô tả hình ảnh trong tài liệu, model bị từ chối, và model dự phòng trên đó bị
      bỏ qua.
    - **Không ai được tùy ý xuất bản trên nó.** Xuất bản, rollback về hoặc
      promote một phiên bản của agent bị từ chối với người không thấy được
      lần đăng nhập trong vault khi một model mà run của agent chạm tới nằm trên đó: model của
      agent, của người duyệt, của agent chuyên trách inline hoặc của một capability đã bật,
      model của một [agent được ủy quyền mà nó ghim](reference/capabilities.md#delegation)
      và của những gì agent đó lại chạm tới, hoặc một trong ba model dự phòng
      đầu tiên của bất kỳ model nào kể trên. Chủ của lần đăng nhập, chủ sở hữu và quản trị viên, và
      bất kỳ ai được chia sẻ lần đăng nhập đó thì được phép. Khóa API thì không, bất kể người cấp khóa
      thấy được gì, vì run chạy bằng khóa không bao giờ tiêu vào một lần đăng nhập. Phiên bản
      đã xuất bản trên nó trước đó vẫn tiếp tục chạy.
    - **Nó không được đưa ra cho agent chuyên trách do model tự tạo.** Với
      [`allow_dynamic`](reference/capabilities.md#delegation), model của run có thể
      chọn model cho agent chuyên trách từ các profile của tổ chức. Profile trên một
      lần đăng nhập, hoặc profile có ba model dự phòng đầu tiên chạm tới một lần đăng nhập, chỉ có trong danh sách đó
      khi spec của agent chỉ định chính xác profile đó là một trong các model nêu trên.
    - **Chi phí hiển thị không phải hóa đơn của bạn.** Run được định giá theo biểu phí API
      của OpenAI cho cùng model, là thứ mà [budget](governance.md#budgets)
      có thể tính toán. Bản thân gói đăng ký được OpenAI tính phí theo mức cố định.
    - **Một số cài đặt bị bỏ qua.** Backend Codex bỏ `max_tokens`,
      `temperature` và `top_p`.

### Cố ý không có { #deliberately-absent }

Bốn tên mà Pydantic AI biết không có ở đây. `sentence-transformers` và `voyageai`
là model embedding, `bedrock-mantle` không phải provider trò chuyện mà profile có thể trỏ
tới, và `gateway` không phân giải thành lớp provider nào — nó là một tiền tố định tuyến
trên các provider khác.

`tests/test_model_profiles.py` dựng mọi mục trong danh mục, nên một provider
không thể chọn được trong Builder mà lại không dựng được lúc run.

## Danh sách nào trả lời câu hỏi nào { #which-list-answers-which-question }

Sáu thứ trong repository này biết điều gì đó về model và provider, và chúng
**không** phải sáu bản sao của một danh sách. Mỗi thứ trả lời một câu hỏi khác nhau, và thứ
mà tất cả được suy ra từ đó là thứ đầu tiên:

| Câu hỏi | Được trả lời bởi |
|---|---|
| Profile được trỏ tới những provider nào, và mỗi provider cần thông tin xác thực gì? | `PROVIDERS` trong `backend/app/agents/model_resolver.py` — **nguồn chân lý**, và chỉ cho phần mà cơ chế suy ra model không thể biết |
| Dựng client như thế nào? | `infer_provider_class` / `infer_model` của chính `pydantic_ai`. Không phải việc của nền tảng này, và cố ý không nhắc lại ở đây |
| Đọc danh sách model trực tiếp của provider này như thế nào? | `backend/app/core/catalog/model_listings.json` |
| Gợi ý gì khi không hỏi được provider? | `backend/app/core/catalog/curated_models.json` |
| Model này tốn bao nhiêu, và nhận bao nhiêu ngữ cảnh? | bản chụp `genai-prices`, qua `model_catalog.priced_model` |
| Model nào vẽ hình ảnh? | `backend/app/core/catalog/image_models.json`, cộng với câu trả lời của chính SDK về việc provider nào có khả năng vẽ |

!!! info "Mọi thứ dưới hàng đầu tiên đều được suy ra từ nó"

    Một bản sao suy ra bị lệch không làm gì thất bại lúc run. Nó hiển thị bộ chọn cho một
    provider không tồn tại, hoặc bỏ sót một provider có tồn tại.

    `tests/test_model_catalog.py::TestOneAnswerPerQuestion` là thứ biến điều đó thành
    bản build thất bại — và nó yêu cầu mọi provider xuất hiện trên **trang
    này**.

Mọi khóa trong cả hai tệp danh mục phải chỉ định một provider có trong `PROVIDERS`. Mọi
mục trong danh mục hình ảnh cũng vậy. Và mọi provider phải xuất hiện trên trang này.
Thêm provider thứ hai mươi chín là một lần sửa cộng với những gì test đó yêu cầu sau đó.

Có hai điểm giao cắt đáng biết, vì đó là các phép tra cứu có thể không trả về
gì:

- Bản chụp giá viết khác tên của bốn provider — `xai` là `x-ai`,
  `bedrock` là `aws`, `google_cloud` là `google`, và `openai_codex` được định giá như
  `openai` — và `_PRICE_PROVIDER_ALIASES` nối chúng lại.
- Danh mục hình ảnh mang cặp `provider` và `prefix` riêng, lại là một
  bộ từ vựng thứ ba.

## Provider cung cấp những model nào { #which-models-a-provider-offers }

Trường model id được điền từ hai nguồn, theo thứ tự này — và không từ nguồn nào,
đối với bảy provider, và câu trả lời nói rõ điều đó.

### Trực tiếp { #live }

Ba mươi provider công bố endpoint danh sách, và đó là nguồn duy nhất biết
về một model vừa ra sáng nay:

`anthropic`, `openai`, `google`, `openrouter`, `groq`, `mistral`, `together`,
`cohere`, `deepseek`, `xai`, `sambanova`, `vercel`, `ovhcloud`, `huggingface`,
`cerebras`, `fireworks`, `nebius`, `moonshotai`, `zai`, `alibaba`,
`kimi_code`, `alibaba_coding_plan`, `opencode_go`, `ollama_cloud`, `cliproxyapi`, `nous_portal`,
`inception`, `cline`, `chutes`, `synthetic`.

Dạng phản hồi không thống nhất — mảng nằm ở `data`, ở `models` hoặc ở
gốc tài liệu; id là `id`, `name` hoặc `model`; Gemini thêm tiền tố
`models/` — nên mỗi dạng được mô tả bằng dữ liệu thay vì bằng một nhánh mã. Được cache trong tiến trình
một giờ; các danh sách này thay đổi theo tuần.

**Năm trong số đó không cần thông tin xác thực nào** — `openrouter`, `sambanova`, `vercel`,
`ovhcloud` và `huggingface` — và đó là điều làm chúng đáng có: bộ chọn
được điền trước khi có ai lưu khóa cho provider đó. Mười lăm provider còn lại được
hỏi bằng khóa của chính tổ chức khi có khóa.

Sáu provider vẫn chưa công bố gì mà cơ chế này đọc được: `github` (đường dẫn danh mục của nó
đã biến mất), `heroku`, `azure`, `bedrock`, `google_cloud`, và proxy `litellm` có
danh sách là bất cứ thứ gì bản triển khai đặt sau nó. `ollama` trả lời trên mạng riêng
của bản triển khai chứ không ở một host cố định, nên nó cũng không được liệt kê.

!!! warning "Danh sách modality rỗng nghĩa là *không được nêu*, không bao giờ là 'chỉ văn bản'"

    `openrouter` và router của Hugging Face đều có
    `architecture.output_modalities`, và một mục danh sách có thể chỉ định đường dẫn đó.
    Không ai khác nêu thông tin này.

    Client lọc theo trường này phải coi việc vắng mặt là chưa biết, nếu không sẽ ẩn các model
    vẫn hoạt động. Đây là siêu dữ liệu mà client có thể dùng để thu hẹp; nó *không* phải cách
    capability hình ảnh chọn model, vốn dựa trên một tệp danh mục cộng với câu trả lời của chính SDK
    về việc provider nào có khả năng vẽ — xem
    [Tạo hình ảnh](reference/capabilities.md#image-generation).

### Danh sách tuyển chọn { #curated }

Một danh sách ngắn cho mỗi provider, được dùng khi provider không công bố gì, khi lệnh gọi
thất bại, hoặc khi không có khóa để gọi.

Danh sách nằm trong `backend/app/core/catalog/curated_models.json` bên cạnh các danh mục
khác của bản triển khai, nên thêm một model chỉ là thêm một mục chứ không phải sửa mã Python — và
bản thân các listing là `model_listings.json` trong cùng thư mục, nhờ đó endpoint của provider
mới cũng là dữ liệu.

Danh sách cố ý ngắn, và cố ý **không** lấy từ `genai-prices`, vốn
đã là một dependency và có liệt kê model.

Đó là bộ dữ liệu *giá*. Nó chứa `ada` và `babbage` dưới OpenAI, `claude-2`
dưới Anthropic, 690 hàng dưới OpenRouter, và gần như không đánh dấu gì là đã ngừng hỗ trợ
— sắp xếp theo bảng chữ cái, thứ đầu tiên bộ chọn đưa ra cho OpenAI sẽ là `ada`.
Một danh sách ngắn, cập nhật tốt hơn một danh sách dài gây hiểu lầm.

Thứ mà thư viện *được* dùng là phần dễ lỗi thời. **Mọi độ dài ngữ cảnh đều lấy
từ bản chụp tại thời điểm đọc**, nên không có cửa sổ ngữ cảnh nào được ghi cứng ở đây; hai giá trị từng
được ghi đã lỗi thời, một trong số đó còn được ghi hai lần với hai con số khác nhau.

Và một id tuyển chọn mà bản chụp chưa từng biết sẽ làm bộ test thất bại, đó là cách
bắt lỗi chính tả hoặc model đã ngừng thay vì phát hành một danh sách thả xuống mà provider
trả lời 404. Model mà bản chụp biết nhưng không định giá thì đơn giản là không có cửa sổ ngữ cảnh,
đó là giá trị null được mô tả bên dưới.

Bộ chọn gói đăng ký đọc danh sách tuyển chọn của bản triển khai khi được mở. Nó không có danh mục trực tiếp theo từng tài khoản. Các mục GPT-6.2 đã được đối chiếu với app server của Codex và để trống ngữ cảnh cho đến khi bản chụp giá ghi nhận nó.

| Provider | Id tuyển chọn |
|---|---|
| `anthropic` | `claude-opus-5`, `claude-sonnet-5`, `claude-fable-5`, `claude-haiku-4-5` |
| `openai` | `gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-5.6-luna`, `gpt-5.3-codex` |
| `openai_codex` | GPT-6.2 Sol và Astra, GPT-6.1 Sol và Terra, GPT-6 Sol, Astra và Luna, và các ID Codex trước đó |
| `google` | `gemini-3.6-flash`, `gemini-3.5-flash`, `gemini-3.5-flash-lite`, `gemini-3.1-pro-preview` |
| `deepseek` | `deepseek-v4-pro`, `deepseek-v4-flash` |
| `xai` | `grok-4.5`, `grok-4.3` |
| `groq` | `openai/gpt-oss-120b`, `llama-3.3-70b-versatile` |
| `openrouter` | năm id phổ biến dùng chung giữa các provider |

### Không có nguồn nào, và hệ thống nói rõ điều đó { #neither-and-it-says-so }

Bảy provider không công bố listing nào mà nền tảng này đọc được và không có mục tuyển chọn
— `github`, `heroku`, `ollama`, `litellm`, `azure`, `bedrock` và `google_cloud`.

Với các provider đó, `source` trong phản hồi là `unlisted`, **không phải** `curated`. Một danh sách
rút gọn rỗng không phải là danh sách rút gọn, và khẳng định có một danh sách như vậy là điều biến "nền tảng này không thể
liệt kê provider này" thành "provider này không có model nào" (#923). Thay vào đó, bộ chọn yêu cầu
nhập id.

`ollama` và `litellm` là hai provider đáng kết nối — cả hai đều công bố
`/v1/models` theo dạng OpenAI tại endpoint mà profile đã lưu — và điều đó cần
listing được cho biết một base URL, điều mà một `ListingSpec.url` cố định không làm được.

Không nguồn nào có thẩm quyền tuyệt đối, đó là lý do trường này vẫn là văn bản tự do.

## Cửa sổ ngữ cảnh của model được đọc một lần và lưu lại { #the-window-a-model-accepts-is-read-once-and-kept }

Một listing thường cho biết model nhận bao nhiêu token, và profile
ghi giá trị đó thành `context_length` khi được tạo.

Con số đó là thứ mà [quản lý ngữ cảnh](reference/capabilities.md#context-management)
dựa vào để kích hoạt: nén ở một tỷ lệ của cửa sổ là cài đặt duy nhất vẫn
đúng khi agent chuyển sang model khác.

!!! danger "Vì sao lưu lại thay vì phân giải cho từng lần run"

    Đường xử lý yêu cầu không được gọi provider, và thứ duy nhất nó có thể
    tham khảo thay thế là bản chụp giá đi kèm — vốn sai ở đây theo
    hướng làm hỏng run.

    Bản chụp đó ghi 1.000.000 cho `anthropic:claude-sonnet-4-5` trong khi
    thực tế là 200.000, nên ngưỡng kích hoạt ở 90% nằm trên trần thực tế và việc nén
    không bao giờ xảy ra trước khi provider từ chối yêu cầu. Profile có model dự phòng
    còn tệ hơn: nó dựng một `FallbackModel` có id tổng hợp không phân giải được thành
    gì cả.

Null nghĩa là **chưa được ghi nhận**, không phải bằng không: một profile cũ hơn cột này, một provider
không công bố độ dài, một danh sách tuyển chọn, hoặc một listing không truy cập được.
Khi đó capability tự phân giải cửa sổ ngữ cảnh, đúng như trước đây.

Nếu bạn biết rõ hơn cả hai, hãy đặt `context_window` trên binding. Provider
công bố mức tối đa mà một model *có thể* được thiết lập để nhận, và một bản triển khai bị giới hạn bởi
beta hoặc theo hạng sẽ nhận được ít hơn.

Một chuỗi model dự phòng mang con số của model **chính**. `FallbackModel` không có
cửa sổ ngữ cảnh riêng, và run sẽ tới model nào thì chưa biết được cho đến khi một model đã từ chối.

## Chi phí của một run { #what-a-run-costs }

Giá lấy từ một bản chụp
[`genai-prices`](https://github.com/pydantic/genai-prices) đi kèm. Không có gì gọi
ra ngoài để lấy giá, điều đó có hai hệ quả đáng biết:

- Model quá mới so với bản chụp thì **không được định giá**, và run chứa model đó được
  ghi nhận là *được định giá một phần* chứ không phải chi phí bằng không. Một budget
  lặng lẽ coi model chưa biết là miễn phí sẽ là một budget có lỗ hổng.
- `vendor/model` của một bên tổng hợp mà bản chụp không liệt kê được định giá như
  model của chính nhà cung cấp đó, với phiên bản có dấu chấm cũng được thử với dấu gạch ngang:
  `anthropic/claude-sonnet-5.5` của OpenRouter có giá bằng
  `claude-sonnet-5-5` của Anthropic.
- Cập nhật giá là nâng phiên bản một dependency.

!!! warning "Provider không cần khóa không ghi nhận chi tiêu"

    Chi tiêu được quy cho [bí mật trong vault](secrets.md) mà run đã phân giải tới, và
    provider không cần khóa không có bí mật nào để quy vào.

Chi phí được kiểm tra *trước* mỗi yêu cầu tới model và được ghi nhận ngay cả khi run thất bại.
Xem [Budget](governance.md#budgets).

### Ủy quyền tự phân giải profile của nó { #a-delegation-resolves-its-own-profile }

Một run có thể liên quan tới nhiều model.

Một [agent được ủy quyền](concepts.md#delegate-vs-inline-specialist) chạy trên profile mà spec
*của chính nó* chỉ định, được phân giải khi runner duyệt cây ủy quyền. Agent chuyên trách
inline không chỉ định profile nào thì chạy trên profile của agent đã gọi nó — vừa là
câu trả lời ít bất ngờ nhất vừa là câu trả lời duy nhất hoạt động được khi profile của agent cha là
profile duy nhất mà người soạn đã chọn.

Các yêu cầu đó được đo vào sổ cái duy nhất của run cha, nhưng chúng được
**định giá theo từng provider**: bộ kiểm soát của agent được ủy quyền dùng chung sổ cái, các mức trần và
mốc so sánh của tháng, và dùng provider của riêng nó.

Dùng nguyên bộ kiểm soát của agent cha sẽ định giá một agent được ủy quyền chạy Anthropic theo danh mục
của OpenAI — một cách lặng lẽ, và thường là không định giá được, làm báo cáo run thấp hơn thực tế và đánh dấu một
run hoàn toàn định giá được thành mức sàn.

Hàng run con mà một lần ủy quyền ghi lại nêu tên model đã trả lời nó, nên bảng điều khiển
chi phí nhóm lượt được ủy quyền dưới model thực sự đã chạy thay vì
dưới model của agent cha.

## Model thời gian thực { #realtime-models }

Một [cuộc gọi thoại](voice.md) không dùng model profile. Model của nó được chọn từ
danh mục mà bản triển khai này đi kèm, `backend/app/core/catalog/realtime_models.json`,
được `backend/app/services/realtime_models.py` đọc và phục vụ cho Builder tại
`GET /api/v1/providers/realtime-models`. Khóa được chỉ định trong mục Giọng nói
của agent dưới dạng bí mật trong vault, không phải trên profile. Đó cũng là cách mà chuyển giọng nói thành
văn bản dùng: một lựa chọn từ danh mục cộng với một khóa tường minh.

Mỗi mục nêu tên một provider, các model của nó, và với mỗi model:

| Trường | Quyết định điều gì |
|---|---|
| `transport` | `webrtc` (trình duyệt nói chuyện trực tiếp với provider; bản triển khai này giữ một kênh phụ) hoặc `relay` (âm thanh đi qua socket của bản triển khai này) |
| `input_sample_rate`, `output_sample_rate` | Tần số PCM mà trình duyệt ghi và phát, qua relay |
| `voices`, `default_voice` | Những gì mục Giọng nói đưa ra, và lựa chọn để trống nghĩa là gì |
| `supports_thinking` | Capability suy luận của agent có ánh xạ vào cài đặt suy luận riêng của model hay không |
| `context_window` | Điểm mà một lần kết nối lại chuyển từ phát lại các lượt sang bản tóm tắt các lượt cũ hơn |
| `pricing` | `kind` (`tokens` hoặc `per_minute`), `worst_case_usd_per_minute` cho phép kiểm tra trước cuộc gọi, và `usd_per_minute` cho model tính theo phút |

Họ model `gpt-realtime` của OpenAI chạy qua WebRTC và là provider duy nhất được kiểm thử
trực tiếp. Azure OpenAI, Gemini Live và xAI chạy qua relay và **chưa được
xác minh trực tiếp**. GPT-Live không có trong danh mục: nó không thể nhận lịch sử sau khi
phiên bắt đầu, nên một lần kết nối lại không thể tiếp tục cuộc gọi.

**Azure là một deployment cộng với một model gốc.** Tên của deployment do
chủ sở hữu chọn và không nói gì về thứ nó chạy, nên mục Giọng nói nhận
tên deployment dưới dạng văn bản tự do và model trong danh mục mà nó chạy dưới dạng `base_model`. Model
gốc quyết định giọng nói và giá: token của cuộc gọi Azure được định giá
như model đó trên OpenAI. Endpoint và phiên bản API lấy từ
bí mật `azure_openai`.

**Giá.** Model định giá theo token được định giá theo từng phản hồi từ cùng bản chụp
đi kèm như các run văn bản. Model tính theo phút (xAI) được tính phí theo thời gian kết nối với
`usd_per_minute` của danh mục. Model định giá theo token mà bản chụp không định giá được
bị từ chối khi cuộc gọi bắt đầu, thay vì chạy với một budget mà nó không thể thực thi.

## Tóm tắt { #recap }

- **Profile** là một model có tên cộng với một khóa có tên, và agent trỏ tới profile để
  việc thay một trong hai chỉ chạm tới một hàng.
- **28 provider**, và điều duy nhất nền tảng này biết về mỗi provider là
  dạng thông tin xác thực — việc dựng client là việc của Pydantic AI.
- Model id là **văn bản tự do**, vì không có danh sách nào có thẩm quyền tuyệt đối.
- **Độ dài ngữ cảnh** được đọc một lần và lưu lại, vì bản chụp giá sai về
  nó theo hướng làm hỏng run.
- **Chi phí** lấy từ một bản chụp đi kèm, model chưa biết được ghi nhận là không định giá
  chứ không phải miễn phí, và provider không cần khóa hoàn toàn không ghi nhận chi tiêu.
- **Model thời gian thực** cho cuộc gọi thoại là một lựa chọn từ danh mục cộng với một khóa có tên,
  không có profile; chỉ model của OpenAI được xác minh trực tiếp.

## Thiết lập một model { #setting-one-up }

[Hướng dẫn agent đầu tiên](first-agent.md) làm việc này từ đầu đến cuối. Tóm lại: lưu
khóa của provider trong **Cài đặt → Bí mật**, thêm một model profile chỉ định khóa đó, rồi
trỏ spec của agent tới profile.

```bash
make platform-bootstrap BOOTSTRAP_API_KEY=sk-...
```

làm cả ba việc cho một bản triển khai mới.

Với API OpenRouter theo vùng, giữ **OpenRouter** làm provider và đặt **Endpoint** thành `https://eu.openrouter.ai/api/v1` trong biểu mẫu model. Profile giữ khóa vault OpenRouter, cách xử lý model gốc và các điều khiển cache của nó. Gợi ý model đến từ endpoint đó và được cache riêng; listing theo vùng bị lỗi không dự phòng về danh mục toàn cầu. Với kho tri thức, hãy đặt **Endpoint** embedding riêng khi tạo bộ tài liệu hoặc khi sửa provider embedding của nó. Các cấu hình hiện có giữ endpoint toàn cầu. Định tuyến EU đòi hỏi gói OpenRouter Business hoặc Enterprise đủ điều kiện; [định tuyến theo vùng](https://openrouter.ai/docs/guides/get-started/sovereign-ai) và ZDR là hai chính sách riêng của OpenRouter.

Endpoint theo vùng phục vụ ít model embedding hơn endpoint toàn cầu: `eu.openrouter.ai` phục vụ `mistralai/mistral-embed-2312`, `mistralai/codestral-embed-2505` và `google/gemini-embedding-2`, và không có model nào của OpenAI. Biểu mẫu tạo chỉ đưa ra các model mà endpoint liệt kê, và bộ tài liệu có model mà endpoint không phục vụ sẽ bị từ chối, cả khi tạo và khi chuyển sang đó. Hai model Mistral không có trong bản chụp giá đi kèm, nên chi tiêu của chúng được ghi nhận là được định giá một phần.

Hãy nâng cấp mọi tiến trình API và worker trước khi cấu hình endpoint theo vùng. Các bản build cũ hơn bỏ qua giá trị ghi đè endpoint của OpenRouter.

Với endpoint khác cho cùng provider và model, hãy chọn **Thêm model riêng** trong Builder. Tên tự động của nó bao gồm endpoint, và profile hiện có giữ nguyên. Còn **Cập nhật model** thì sửa profile dùng chung. Việc tải danh mục tùy chỉnh giới hạn ở 2 MiB, 2.048 model và độ dài trường có giới hạn, với tối đa 16 danh mục được cache mỗi tiến trình. Phản hồi bị nén hoặc quá lớn sẽ để model ID có thể sửa được mà không dự phòng về listing toàn cầu.

## Model ra quyết định { #decision-models }

Profile ra quyết định dùng API `decisions` gốc thay vì sinh văn bản. Chọn provider, model và khóa vault trong trình dựng model. OpenAI, Google và OpenRouter cung cấp cả API trò chuyện lẫn API ra quyết định; TypeSafe và endpoint System One tùy chỉnh phục vụ việc ra quyết định. Profile ra quyết định không thể là model hội thoại của agent hay model dự phòng cho một model trò chuyện.

Các adapter gốc đến từ Pydantic AI. Gợi ý hiện tại gồm OpenAI `gpt-6-luna`, Google `gemini-decision-1` và TypeSafe `jev-1.14.0` / `jev-latest`. OpenRouter đọc danh mục model ra quyết định tách biệt với danh mục model văn bản. Endpoint System One tùy chỉnh đòi hỏi URL và mã định danh model riêng. Tính khả dụng và quyền truy cập tài khoản phụ thuộc vào provider; gợi ý không bảo đảm có quyền truy cập.

Bước **Model ra quyết định** trong quy trình chọn một profile gốc. Các id `decide.*` hiện có và cấu hình khóa TypeSafe vẫn tải được. Câu trả lời có độ tin cậy dưới mức đã cấu hình đi theo cổng `unsure`. Thông tin xác thực và quyền được kiểm tra lại cho mỗi lần thực thi, và chi tiêu cho provider được tính vào budget của quy trình và của tổ chức.

Tùy chọn **Tự động tham gia cuộc trò chuyện** của kênh có thể dùng profile ra quyết định gốc hoặc một LLM thông thường với đầu ra có cấu trúc. Quyết định có/không gốc trả về xác suất tham gia; đầu ra số có giới hạn giữ nguyên xác suất đó. LLM trả về đánh giá mức hữu ích từ 0 đến 100, không phải xác suất đã hiệu chỉnh. Cả hai đều so sánh với **Chạy agent từ (%)**, kể cả chính ngưỡng đó. Bộ phân loại không có công cụ. Việc tham gia vẫn phải được chủ động bật và dùng các khoảng thời gian đã cấu hình; agent chính có thể dùng tài khoản MCP của tổ chức, không bao giờ dùng thông tin xác thực riêng của người tham gia.

Tài liệu tham khảo của provider: [Pydantic AI](https://pydantic.dev/docs/ai/models/decision/), [OpenAI](https://developers.openai.com/api/docs/guides/decisions), [Google](https://ai.google.dev/gemini-api/docs/decisions-api), [TypeSafe](https://docs.typesafe.ai/models), [OpenRouter](https://github.com/OpenRouterTeam/skills/tree/main/skills/openrouter-decisions).

ElevenLabs Realtime bổ sung `eleven_realtime_v1_mini` và `eleven_realtime_v1_max` qua relay PCM 24 kHz, dùng giọng mặc định `brian` và phát hiện lượt nói theo ngữ nghĩa.

SDK không báo cáo phí token. Cuộc gọi có budget chi tiêu đã cấu hình bị từ chối trước khi kết nối; cuộc gọi không có budget chi tiêu giữ giới hạn thời gian và ghi nhận âm thanh đã kết nối làm mức sàn chi phí, không phải hóa đơn đầy đủ. Mức giá âm thanh trong danh mục là $0.08/phút ($0.16 khi tăng đột biến); phí token tính thêm. Giá trị ngữ cảnh 16k là budget nạp lịch sử thận trọng của nền tảng, không phải cửa sổ ngữ cảnh do nhà cung cấp công bố. Tích hợp này được kiểm thử ngoại tuyến với việc dựng SDK và các kênh truyền được kiểm soát, không phải với tài khoản thật. [SDK](https://pydantic.dev/docs/ai/api/realtime/elevenlabs/), [Bảng giá API ElevenLabs](https://elevenlabs.io/pricing/api).

## Tài khoản GitHub Copilot { #github-copilot-accounts }

**GitHub Copilot** (`github_copilot`) dùng dialect model Copilot của Pydantic AI, khác với GitHub Models (`github`). Nó gửi thông tin xác thực tường minh từ vault tới gateway cố định `https://api.githubcopilot.com`, với định danh tích hợp của AgenticOS và không có header trình soạn thảo VS Code. Cài đặt yêu cầu không thể ghi đè tài khoản hay định danh tích hợp. Tích hợp này không hỗ trợ gateway tùy chỉnh và gateway Enterprise.

Quản trị viên model có thể cấu hình một profile được chấp thuận với bearer token Copilot trong vault. Không dùng token GitHub API thông thường làm bằng chứng có quyền truy cập Copilot. Chọn thông tin xác thực model cá nhân trên agent dùng chung để mỗi thành viên kết nối tài khoản riêng qua cài đặt trò chuyện. Quản trị viên bản triển khai trước tiên phải đặt `GITHUB_COPILOT_OAUTH_CLIENT_ID` thành client ID của GitHub OAuth App riêng của AgenticOS, có bật device flow. Thành viên mở trang ủy quyền của GitHub, chấp thuận mã hiển thị trong AgenticOS và kiểm tra việc ủy quyền. Không có device code hay token nào xuất hiện trong URL. Kết nối lại sẽ lặp lại quy trình này; ngắt kết nối sẽ gỡ token riêng tư đã lưu, còn việc thu hồi OAuth được thực hiện riêng trong cài đặt GitHub.

Chỉ ủy quyền GitHub là không đủ: trước khi lưu token cá nhân, AgenticOS xác minh rằng tài khoản và ứng dụng này công bố model đã chọn trên `/chat/completions`. Danh mục theo từng tài khoản, được lọc theo các endpoint được hỗ trợ, và không có dự phòng toàn cầu. Các giao diện Responses, Messages, embedding và thời gian thực của Copilot không được cung cấp. Kết nối cá nhân giữ hạn chế hiện có là chỉ dùng trong trò chuyện trên web khi đã đăng nhập và không thể dự phòng sang khóa của tổ chức hay provider khác.

Device flow chấp nhận các quyền cấp OAuth App không hết hạn. Các quyền cấp GitHub App có hạn hoặc làm mới được bị từ chối tường minh; việc gia hạn chúng chưa được triển khai, và refresh token không bao giờ bị lặng lẽ loại bỏ. Lỗi thiếu quyền lợi, chính sách, thu hồi và hạn mức đòi hỏi kết nối lại hoặc thao tác trên tài khoản. Chỉ tên model thôi không xác lập hóa đơn gói đăng ký: mức sử dụng gói Copilot không được định giá cho đến khi có hợp đồng thanh toán bằng USD được xác minh; các trường hạn mức không được hiểu là đô la. Việc nghiệm thu với tài khoản thật cho ứng dụng OAuth và định danh tích hợp riêng của AgenticOS vẫn đang chờ. Xem [Pydantic AI Copilot](https://pydantic.dev/docs/ai/models/github-copilot/) và [Thiết lập GitHub OAuth](https://docs.github.com/en/copilot/how-tos/copilot-sdk/setup/github-oauth).

## Dùng gói ChatGPT chính thức { #official-chatgpt-plan-usage }

**ChatGPT plan usage (official)** dùng một quyền cấp riêng cho ứng dụng và Responses API công khai. **ChatGPT (Codex subscription)** vẫn là tích hợp backend Codex riêng biệt. Lần đăng nhập, loại vault và token của hai tích hợp này không thay thế được cho nhau.

Việc dùng gói chính thức bị tắt theo mặc định. Người vận hành phải xác minh bản triển khai đủ điều kiện, đặt `OPENAI_CHATGPT_PLAN_USAGE_ENABLED=true` và giữ cố định một UUID trong `OPENAI_CHATGPT_HOST_ID` qua các lần khởi động lại và giữa các bản sao. Ứng dụng trả phí hoặc được host từ xa đòi hỏi sự chấp thuận của OpenAI. Các cài đặt này xác nhận tính đủ điều kiện; chúng không giúp có được sự chấp thuận. Hãy khôi phục UUID host ban đầu trước khi kết nối lại một bản cài đặt hiện có.

Chọn provider chính thức trong Vault hoặc bộ chọn model, đăng nhập và dán địa chỉ cuối cùng `http://127.0.0.1:1455/auth/callback?...`. Quyền cấp được lưu riêng tư. Chỉ chủ sở hữu của nó mới tiêu được nó; profile dùng chung, khóa API và công việc chạy nền không thể cho người khác mượn nó. Từ chối chia sẻ gói sẽ lưu đăng ký và quyền cấp, hiển thị cảnh báo và không thể bật suy luận. Hãy kết nối lại để yêu cầu đồng ý một lần nữa. Các đăng ký client đã cấp vẫn còn sau khi trao đổi token thất bại; callback chỉ dùng một lần và gắn với thành viên và tổ chức đã khởi tạo. Một lần đăng nhập khác sẽ thay thế các callback trước đó.

Chọn model từ danh mục tài khoản trực tiếp của quyền cấp đã chọn. Listing không bị thay bằng danh mục khóa API toàn cầu. Token được xoay vòng quay về vault với phép kiểm tra compare-and-swap, và mọi yêu cầu tới model đều kiểm tra việc thu hồi quyền cấp và tư cách thành viên hiện tại của chủ sở hữu. Xóa quyền cấp trong vault để ngắt kết nối cục bộ; thu hồi quyền truy cập của ứng dụng trong cài đặt ChatGPT để thu hồi phía OpenAI. Siêu dữ liệu đăng ký vẫn được giữ cho lần kết nối lại sau.

Pydantic AI bắt buộc streaming, `store=false`, phát lại lịch sử cục bộ và dialect preview được hỗ trợ. Truy xuất phản hồi bị tạm ngưng, Batch API và các công cụ được host không được hỗ trợ đều không khả dụng. Dùng gói chính thức không thể tham gia vào cơ chế dự phòng model tự động. Mức sử dụng vẫn không được định giá trong AgenticOS; ước tính theo giá API sẽ không xác lập được phí của gói. Quyền lợi tài khoản, hạn mức trực tiếp và nghiệm thu thanh toán đòi hỏi kiểm thử với một tài khoản đủ điều kiện. Xem [quy trình của OpenAI](https://developers.openai.com/siwc/token-sharing-open-source) và [adapter của Pydantic AI](https://pydantic.dev/docs/ai/models/openai-chatgpt/).
