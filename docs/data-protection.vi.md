---
source_sha: "d9d30f54c654"
---

# Bảo vệ dữ liệu { #data-protection }

Dữ liệu cá nhân nằm ở đâu trong một bản triển khai, cái gì đi ra ngoài và theo cấu hình
nào, những biện pháp kiểm soát nào có trong mã nguồn và có test đứng sau, và những gì
vẫn còn là vấn đề mở. Trang này viết cho người trả lời một đợt rà soát bảo vệ dữ liệu
của một bản triển khai - DPO, cán bộ an ninh thông tin, người vận hành - và luôn trung
thực về khác biệt giữa những gì phần mềm có thể làm và những gì một bản triển khai đã
thực sự quyết định.

!!! warning "Một trang tài liệu không phải là tuân thủ"

    Không có gì ở đây là bằng chứng cho thấy một bản triển khai tuân thủ GDPR. Mã
    nguồn có thể triển khai bên trong một môi trường tuân thủ; còn một bản triển khai
    *có* tuân thủ hay không thì phụ thuộc vào các provider được cấu hình, thời hạn lưu
    giữ đã quyết định, các thỏa thuận đã ký và người vận hành nó. Mỗi điều kiện như vậy
    đều được nêu tên bên dưới như một thứ cần có được và cần kiểm chứng, không bao giờ
    được mặc định là đã có.

Danh mục capability cũng bao gồm tùy chọn ghi đè coding agent trên máy tính, có thể chọn theo từng cuộc trò chuyện, kể cả khi spec đã xuất bản không gắn coding agent nào hoặc dùng sandbox. Hàng đó mô tả một đường đi có thể xảy ra, không phải bằng chứng rằng nó đã được dùng.

Bản xuất dữ liệu cá nhân bao gồm tên tệp và bản vá (patch) của các tác vụ lập trình trong những cuộc trò chuyện có trong bản xuất; phần JSON của chúng được tính vào giới hạn kích thước kiểm tra trước (preflight). Việc chấm dứt tư cách thành viên tổ chức sẽ gỡ các kết nối lập trình của người đó ngay trong cùng một giao dịch. Tham gia lại đòi hỏi một kết nối mới và sự đồng ý mới; không thể khôi phục quyền đã cấp trước đó.

Bản xuất dữ liệu cá nhân cũng bao gồm các bảng tác vụ riêng tư, giá trị bản ghi của chúng, lịch sử thay đổi được giữ lại và lược đồ cột, cùng với các đồng ý thường trực cho hành động của tác vụ định kỳ. Phần JSON này được tính vào giới hạn kích thước kiểm tra trước của bản xuất. Các bảng tác vụ dùng chung của dự án, phòng ban và tổ chức không được đưa vào chỉ vì người đó đã tạo một tác vụ trong đó.

## Mặc định thì cái gì đi ra ngoài { #nothing-leaves-by-default }

Một bản triển khai mới giữ mọi thứ trong PostgreSQL của chính nó và trên ổ đĩa của chính
nó hoặc object storage mà nó được cấu hình. Nó không gửi prompt, cuộc trò chuyện hay
tài liệu đi đâu cả. Mỗi bước ra bên ngoài đều là một hàng hoặc một cài đặt do ai đó thêm
vào sau: một hồ sơ model chỉ định một provider, một bộ tài liệu chọn một trình phân tích
(parser) hoặc một provider embedding từ xa (khi đó provider này nhận các đoạn (chunk) của
tài liệu), một phương thức tìm kiếm trên spec, một token Logfire, một máy chủ MCP, một bot kênh. Gỡ hàng đó đi thì bước ra ngoài cũng biến mất.

Có một báo cáo được bật mặc định và không mang nội dung nào: [chẩn đoán bản
triển khai](#deployment-diagnostics) gửi tình trạng cài đặt, số liệu sử dụng ở mức
thô, số run, job và lần nạp tài liệu thất bại theo nhóm phân loại cố định, và một
tín hiệu hoạt động dưới bí danh tới một bộ thu thập. Bản triển khai nào muốn **không có
bất kỳ liên lạc ra ngoài nào** thì đặt `DIAGNOSTICS_ENABLED=false`.

Vì vậy, một bản triển khai muốn **không có bên thứ ba nào trong chuỗi** sẽ tự cấu hình
theo cách đó và phần mềm phối hợp theo:

| Vấn đề | Lời giải tại chỗ |
| --- | --- |
| Model trò chuyện | Một hồ sơ `ollama` hoặc `litellm` - không cần khóa, trỏ tới một endpoint do bạn tự host. Bất kỳ provider nào trong số 28 provider có `base_url` cũng nhận được một gateway của bạn |
| Phân tích tài liệu | `pymupdf`, mặc định, chạy trong worker. LiteParse OCR cũng chạy trong worker, hoặc tại một máy chủ OCR bạn đăng ký làm dịch vụ cục bộ. LlamaParse là lựa chọn theo từng bộ tài liệu và cần một khóa trong vault; không có khóa thì không có gì được phân tích bên ngoài |
| Embedding | Một Ollama do bạn tự host, đăng ký làm dịch vụ cục bộ trong Tri thức → Tích hợp và được chọn theo từng bộ tài liệu dưới dạng provider `ollama`. Không cần khóa, và là provider duy nhất mà một bộ tài liệu phạm vi ứng dụng được phép dùng |
| Trace | Để trống `LOGFIRE_TOKEN` và không gắn token `observability` nào vào spec hay môi trường. Các run vẫn ghi trace id ở cục bộ |
| Tìm kiếm, duyệt web, bộ nhớ, công cụ | Không gắn bí mật `search`, không có capability `web_fetch` hay `browser_use`, không có kết nối MCP. Trình duyệt web có thể giữ lại khi mọi trang nó được phép mở đều nằm trong `allowed_domains` và các bước của nó đi tới một model do bạn tự host |
| Thư điện tử | SMTP relay của chính bạn |
| Giọng nói, hình ảnh và video | Với chuyển giọng nói thành văn bản, không dùng provider nào cả: giữ chế độ đọc chính tả ở `off` hoặc `browser` và tắt các bot kênh, vì hiện chưa thể chỉ định một máy chủ chuyển giọng nói thành văn bản tự host (một việc tiếp theo đã lên kế hoạch). Với tạo giọng nói và video, không có capability `text_to_speech` hay `video_generation`. Với hình ảnh, một hồ sơ trên provider do bạn tự host, hoặc không có hồ sơ như vậy |

Kể cả embedding: danh mục có OpenRouter và OpenAI, mà một bộ tài liệu tiếp cận bằng
một khóa trong vault, và `ollama`, mà một bộ tài liệu tiếp cận tại một dịch vụ cục bộ -
một hàng chỉ định một máy chủ do tổ chức hoặc bản triển khai vận hành. Một bộ tài liệu
dùng `ollama` không gửi các đoạn và truy vấn của nó đi đâu ngoài máy chủ đó, và không
trả tiền cho ai. Bản triển khai nào phải giữ tài liệu trên phần cứng của chính mình thì
tạo mọi bộ tài liệu ở đó.

## Ai chịu trách nhiệm việc gì { #who-is-responsible-for-what }

| Bên | Vai trò | Ý nghĩa ở đây |
| --- | --- | --- |
| Tổ chức triển khai phần mềm (một thành phố, một công ty) | **Bên kiểm soát dữ liệu (Controller)** | Quyết định mục đích, thời hạn lưu giữ, những provider nào một agent được tiếp cận, và ký các thỏa thuận với họ |
| Vstorm, với tư cách tác giả phần mềm | **Không phải bên nào**, đối với bản triển khai tự host | Mã chạy trên hạ tầng của bạn. Vstorm không bao giờ thấy prompt, cuộc trò chuyện hay tài liệu của bạn. Trong khi bộ thu thập mặc định - do Vstorm vận hành - đang được dùng, nó nhận [chẩn đoán bản triển khai](#deployment-diagnostics); với `DIAGNOSTICS_ENABLED=false` hoặc bộ thu thập của riêng bạn thì nó không nhận gì |
| Vstorm, nếu vận hành bản triển khai thay bạn | **Bên xử lý dữ liệu (Processor)** | Thỏa thuận xử lý dữ liệu là một hợp đồng giữa hai bên, không phải một cài đặt. Nó phải tồn tại trước khi agent đầu tiên được xuất bản |
| Provider model, embedding, phân tích tài liệu, tìm kiếm hoặc observability | **Bên xử lý phụ (Sub-processor)**, được chọn qua cấu hình | Nền tảng ghi lại _provider nào_ và _endpoint nào_ mà mỗi agent dùng. Vị trí, thời hạn lưu giữ và điều khoản huấn luyện là của họ, và được kiểm chứng theo từng bản triển khai |

Nền tảng không huấn luyện hay tinh chỉnh (fine-tune) gì cả. Nó gửi prompt, tài liệu và
kết quả công cụ tới các provider mà bản triển khai cấu hình, và lưu những gì trả về.
Việc một provider có dùng lưu lượng API để huấn luyện hay không là đặc tính của tài
khoản và điều khoản của provider đó, và danh sách kiểm tra ở cuối trang yêu cầu có
tuyên bố đó chứ không mặc định.

## Dữ liệu cá nhân nằm ở đâu { #where-personal-data-lives }

Mọi thứ dưới đây nằm trong PostgreSQL của chính bản triển khai, trên ổ đĩa của nó, hoặc
trong một dịch vụ mà bản triển khai đã chọn. Mọi bảng do tổ chức sở hữu đều mang một
`organization_id`; một hàng con - một tin nhắn, một tệp đính kèm, một xếp hạng - được
giới hạn phạm vi thông qua cuộc trò chuyện hoặc người dùng mà nó gắn vào, và việc đọc nó
đi qua bước kiểm tra của hàng cha.

### Cơ sở dữ liệu { #the-database }

Mức trần tổng được kiểm tra bên trong savepoint của thao tác thay đổi, dưới khóa của tổ chức, trước khi commit. Một lần ghi vượt giới hạn sẽ hoàn tác bản ghi của nó và mọi bản sao được giữ lại, kể cả một hàng trong lô; các hàng còn lại của lô được báo là bị từ chối. Phát lại biên nhận, các lần ghi không thay đổi, các lần đọc và việc xóa vẫn khả dụng sau khi giới hạn bị hạ xuống. Việc dọn theo thời hạn lưu giữ giải phóng số byte mà nó xóa. Đại lượng được tính là số byte payload JSONB đã lưu trong PostgreSQL của mỗi tổ chức, trên các bản ghi, lịch sử, biên nhận và outbox; phần chi phí vật lý của bảng/chỉ mục được tính riêng.

Tiến trình onboarding chỉ lưu một mã bước được phép và thời điểm cập nhật trên `organization_members`, bên cạnh trạng thái hoàn tất đã ghi. Nó không chứa bản nháp biểu mẫu hay trường cá nhân bổ sung nào. Những người vốn đã được phép liệt kê thành viên của một tổ chức có thể đọc tiến trình thành viên trong danh sách đó. Tiến trình không được suy ra từ nội dung hồ sơ hiện có.

| Kho lưu | Chứa gì | Dữ liệu cá nhân trong đó | Mục đích |
| --- | --- | --- | --- |
| `users`, `sessions`, `organization_members` | Tài khoản và các lần đăng nhập | Email, tên, ảnh đại diện, mật khẩu đã băm hoặc id tài khoản Google, hash của refresh token, địa chỉ IP và user agent theo từng phiên; những gì người đó cho agent biết về bản thân - ngôn ngữ giao diện, múi giờ, vai trò, công việc đang làm, giờ làm việc - và những tin nhắn đầu tiên được viết sẵn cho khung trò chuyện trống của họ | Xác thực và phân quyền; những gì mọi agent được cho biết về người đó |
| `browser_sign_ins` | Các phiên đăng nhập vào trang web mà một người giữ lại, dành cho trình duyệt web | Trang web, tổ chức, lần dùng gần nhất, và chính phiên đó (cookie và `localStorage` của trang) được niêm phong qua vault dưới phạm vi riêng của người đó | Khởi động một lần duyệt web sau này thay mặt họ ở trạng thái đã đăng nhập. Bản xuất dữ liệu cá nhân liệt kê các trang web, không bao giờ liệt kê phiên |
| `coding_accounts` | Kết nối Claude Code/Codex cá nhân | Tổ chức, chủ sở hữu, nhãn tài khoản, thế hệ đồng ý và khóa API hoặc cặp token ChatGPT được niêm phong theo người dùng | Xuất siêu dữ liệu chỉ cho chủ sở hữu; mỗi tác vụ một container dùng một lần; ngắt kết nối gỡ quyền cấp ở phía nền tảng, không gỡ quyền cấp ở phía provider |
| `conversations`, `messages`, `tool_calls` | Mọi cuộc trò chuyện trên mọi bề mặt | Văn bản người dùng viết, câu trả lời và phần suy luận của model, tham số và kết quả công cụ, bản tóm tắt cuốn chiếu của các luồng dài | Chức năng cốt lõi của sản phẩm; lịch sử để người dùng quay lại |
| `coding_task_changes` | Một tác vụ coding agent ở mức `edit` trong một cuộc trò chuyện | Các tệp đã thay đổi, bản vá hiển thị và một bản sao base64 không mất dữ liệu của bản vá có giới hạn (tối đa 256 KiB trước khi mã hóa), dấu vân tay tệp, tham chiếu workspace gốc, mức cô lập khi ghi nhận, giữ chỗ job hoàn tác, thời điểm thử, các đường dẫn thất bại và thời điểm thành công | Diff của tác vụ và hoàn tác an toàn; đọc với quyền truy cập cuộc trò chuyện, hoàn tác với quyền sửa hiện tại |
| `voice_calls` | Mỗi kết nối của một [cuộc gọi thoại](voice.md) | User id của người gọi (không có với khách truy cập), agent, run, cuộc trò chuyện và embed mà nó thuộc về, provider và model, id cuộc gọi của provider, id của khóa vault dùng để giữ cuộc gọi, worker đang giữ nó, heartbeat, thời điểm bắt đầu, kết thúc và gác máy, chi phí, số giây và số lần chạm guardrail. **Không có âm thanh và không có bản ghi lời** - lời nói trong cuộc gọi là các hàng bình thường trong `messages`, mỗi hàng được đánh dấu bằng một `turn_id` và, khi người gọi nói chen ngang, `interrupted` | Gác máy một cuộc gọi có tiến trình đã chết, và đếm số phút gọi hằng tháng của tổ chức |
| `chat_files` | Tệp đính kèm vào một tin nhắn | Tên tệp, loại, kích thước, văn bản đã trích xuất (`parsed_content`) và đường dẫn tới dữ liệu byte trên ổ đĩa | Trả lời về một tệp |
| `generated_media` | Mỗi hình ảnh, đoạn giọng nói hoặc video mà agent tạo ra là một hàng | Tổ chức, cuộc trò chuyện nơi nó được tạo nếu run có cuộc trò chuyện, tên tệp, đường dẫn lưu và kích thước - **không phải nội dung của nó**, vốn là một tệp dưới `MEDIA_DIR` | Tính media đã tạo của mỗi tổ chức vào hạn mức, và xóa nó cùng cuộc trò chuyện hoặc sau thời hạn lưu giữ |
| `context_files` | Tri thức thường trực mà builder viết cho agent | Bất cứ thứ gì tác giả đặt vào đó - và nó đi vào prompt nguyên văn. Xem [Tệp ngữ cảnh](context.md) | Chỉ dẫn và dữ kiện mà agent luôn cần biết |
| `datasets`, `dataset_cases` | Test case cho đánh giá | Câu hỏi và câu trả lời sao chép từ cuộc trò chuyện khi ai đó chọn "Thêm vào dataset", bình luận của một câu trả lời bị đánh giá thấp làm ghi chú của case, và bất cứ thứ gì một tệp nhập vào chứa. Thông tin xác thực được che trước khi case được lưu. Mỗi case cũng ghi lại lời của ai nằm trong nó - ai đã hỏi, ai đã viết từng lượt trước đó, bình luận của ai là ghi chú của nó - thông tin này không bao giờ được hiển thị hay xuất ra và tồn tại lâu hơn cuộc trò chuyện. Xóa người đã hỏi sẽ ẩn danh hóa case trong mọi phiên bản chứa nó; xóa bất kỳ người nào khác có lượt hoặc bình luận được giữ lại sẽ thay thế lượt đó và câu trả lời của agent cho lượt đó, và xóa trống ghi chú đó. Xem [Dataset](datasets.md#personal-data) | Kiểm tra xem agent có tốt hơn không |
| `spec_proposal_hunks`, `skill_proposals`, `context_proposals`, `authoring_requests` | Các thay đổi đề xuất và báo cáo của trợ lý soạn thảo | Trích dẫn, tối đa 600 ký tự mỗi trích dẫn, từ các run nó đã đọc: người ta hỏi gì, agent trả lời gì, và các bình luận để lại kèm xếp hạng. Xóa một người sẽ gỡ các trích dẫn từ run của họ, và trích dẫn bình luận của họ trên run của người khác. Xem [Trợ lý soạn thảo](authoring.md#every-quote-is-checked) | Cho thấy vì sao trợ lý đề xuất một thay đổi |
| `skill_improvement_runs` | Một phiên cải thiện một skill dùng chung | Khi chức năng Cải thiện của chính một agent bàn giao skill, những gì nó tìm thấy: các vấn đề và trích dẫn từ các run nó đã đọc. Xóa một người sẽ gỡ toàn bộ trích dẫn được bàn giao của một phiên khi chúng dẫn từ một run của người đó | Bắt đầu chức năng Cải thiện của một skill từ những gì chức năng Cải thiện của agent đã tìm thấy |
| `knowledge_searches`, `knowledge_gap_topics`, `knowledge_gap_members` | Mọi lượt tìm kiếm tri thức mà một agent thực hiện trong một run, và các lượt không tìm thấy được gom thành chủ đề | Truy vấn agent diễn đạt từ câu hỏi của ai đó, các kho tri thức đã tìm và đoạn gần nhất gần đến mức nào. Một lượt tìm kiếm được giữ, dù trúng hay trượt, lâu bằng run của nó, nên nhóm runs của [thời hạn lưu giữ](governance.md#retention) áp dụng cho nó. Một chủ đề không sao chép câu hỏi nào: nó giữ trung bình vector của các câu hỏi và đọc mọi thứ khác từ các lượt tìm kiếm. Văn bản duy nhất của nó là bản nháp do model hoặc con người viết, được kiểm tra dữ liệu cá nhân và các con số lặp lại từ câu hỏi trước khi có thể được thêm vào kho tri thức, và nó ghi lại ai đã thêm, với tài liệu nào. Một tài liệu được thêm từ một chủ đề vẫn ở lại trong kho tri thức khi một người có câu hỏi góp phần tạo nên nó bị xóa, vì đã có người xác nhận nội dung của nó. Xem [Lỗ hổng tri thức](knowledge-gaps.md#personal-data) | Cho thấy những câu hỏi nào kho tri thức không trả lời được |
| `knowledge_gap_classifications` | Mọi câu trả lời mà model đã đọc để tìm lỗ hổng tri thức, kèm phán định | Câu trả lời nào, cho kho tri thức nào, phán định, lý do một câu của bộ phân loại và run của nó. Nó đi theo cuộc trò chuyện của câu trả lời; lý do bị xóa trống khi người đã hỏi bị xóa, trừ khi run của câu trả lời đã không còn. Một câu hỏi được đọc từ câu trả lời như một lỗ hổng là một hàng của `knowledge_searches` chứa câu hỏi của người đó. Xem [Lỗ hổng tri thức](knowledge-gaps.md#answers-and-comments) | Không trả tiền hai lần để đọc cùng một câu trả lời |
| `knowledge_gap_eval_classifications` | Mọi câu trả lời đánh giá thất bại mà một phiên cải thiện đã cho model đọc để tìm lỗ hổng tri thức, kèm phán định | Run câu trả lời nào, cho kho tri thức nào, phán định, lý do một câu của bộ phân loại và run của nó. Nó đi theo run của câu trả lời, và khi các bản sao của case trong kết quả đánh giá bị xóa. Một câu hỏi được đọc từ câu trả lời như vậy như một lỗ hổng là một hàng của `knowledge_searches` chứa câu hỏi của case, và đi cùng với chúng. Xem [Lỗ hổng tri thức](knowledge-gaps.md#answers-and-comments) | Không trả tiền hai lần để đọc cùng một câu trả lời |
| `run_skill_uses` | Mỗi run đã dùng skill nào, và bởi agent nào | Không có văn bản: id của run, agent, skill và phiên bản skill, và skill được dùng thế nào (được mở, tệp được đọc, một đường dẫn trong thư mục workspace của nó được nêu). Nó đi theo run, nên nhóm runs của [thời hạn lưu giữ](governance.md#retention) áp dụng cho nó. Xem [Skill](skills.md#which-skills-an-answer-used) | Cho thấy agent nào dùng một skill, và đọc bằng chứng của một skill |
| `case_scores` | Kết quả chấm điểm về câu trả lời của một run cho một case | Một bản sao câu trả lời được chấm, tối đa 8.000 ký tự; lý do của giám khảo và các trích dẫn nó không tìm thấy trong câu trả lời; quyết định rà soát và ghi chú của một người, và ai đưa ra. Các quyết định một người đưa ra, và các câu trả lời được giữ từ run của họ, có trong bản xuất của họ (`GET /me/data/export`); xóa người đó sẽ xóa trống các câu trả lời đó, cùng các lý do và trích dẫn có thể lặp lại chúng. Câu trả lời của một khách truy cập trên bề mặt mà người đó xuất bản không phải của người đó, và không được xuất cho họ cũng không bị xóa cùng họ. Thông tin xác thực được che trước khi điểm được lưu, và câu trả lời chỉ hiển thị cho người đọc được phép xem agent đã đưa ra nó. Xem [Dataset](datasets.md#personal-data) | Quyết định xem câu trả lời của agent có đạt không |
| `eval_runs`, `eval_run_arms`, `eval_run_cases` | Agent đã trả lời gì cho từng case của một run đánh giá | Câu trả lời và tham số của mọi lệnh gọi nó đã thực hiện - nên bất cứ thứ gì case đã hỏi, và, với case được trả lời từ bản ghi lại, những gì cuộc trò chuyện gốc đã trả về; bản nháp spec mà một run đã cố định. Bị xóa cùng run của nó, và run bị xóa cùng agent hoặc dataset của nó. Xóa người mà một case được lấy từ họ, hoặc có lượt nằm trong case, sẽ xóa trống các câu trả lời và lệnh gọi được ghi cho case đó, cắt các manifest của run agent và run giám khảo xuống còn những gì spec đã quyết định, và xóa trống tham số của các lệnh gọi mà các run đó đã giữ lại; bản thân các run vẫn còn. Xem [Run đánh giá](evals.md#what-a-run-keeps) | So sánh các phiên bản của một agent |
| `case_generations`, `case_proposals` | Bản nháp từ trình tạo case, đang chờ quyết định | Các câu diễn đạt lại câu hỏi người ta đã hỏi agent, các đoạn trích tài liệu của nó, và các liên kết ngược về chúng. Thông tin xác thực được che trước khi bản nháp được lưu. Một quyết định sẽ xóa bản nháp. Xem [Dataset](datasets.md#generating-cases) | Đề xuất test case để một người chấp nhận hoặc bỏ qua |
| `case_key_drafts` | Các ý chính mà trình trích xuất ý chính liệt kê từ câu trả lời tham chiếu của một case, đang chờ một người | Nhãn và giá trị sao chép từ câu trả lời tham chiếu, và run đã liệt kê chúng. Bị xóa khi đã dùng hoặc bị bỏ qua, bị thay bằng bản nháp tiếp theo cho case, bị xóa cùng dataset, và bị xóa khi case của nó được ẩn danh hóa. Bản nháp không ai xử lý sẽ bị job hằng ngày `expire-case-key-drafts` xóa 7 ngày sau khi được yêu cầu. Dù bản nháp mất đi theo cách nào, run của trình trích xuất cũng quên câu trả lời tham chiếu và chỉ giữ chi phí. Xem [Dataset](datasets.md#checks) | Điền kiểm tra ý chính của một case |
| `key_coverage_reports` | Những ý chính nào của dataset mà không nguồn nào của agent chứa, mỗi cặp agent và dataset một báo cáo | Nhãn ý chính, phán định cho từng ý, tên các nguồn chứa nó, một câu giải thích vì sao có thể trích dẫn một nguồn, và run đã đánh giá nó. Không bao giờ có giá trị của ý chính. Bị thay bằng báo cáo tiếp theo cho cặp đó, và bị xóa cùng agent, phiên bản của nó hoặc dataset. Xem [Dataset](datasets.md#key-coverage) | Cho thấy những dữ kiện nào agent không tìm được |
| `artifacts`, `artifact_versions` và các tệp của chúng | Các trang mà agent đã xuất bản - báo cáo, bảng điều khiển | Bất cứ thứ gì trang hiển thị, do run dựng từ những gì nó đọc được; chủ sở hữu, run đã viết mỗi phiên bản và, khi có bật, khóa của liên kết công khai, các cài đặt của nó (mật khẩu dưới dạng hash bcrypt) và số lần được mở - một con số và một thời điểm, không có gì về khách truy cập. Xem [Ứng dụng](artifacts.md) | Chia sẻ một kết quả dưới một liên kết ổn định |
| `virtual_table_records`, `virtual_table_record_history`, `virtual_table_receipts`, `virtual_table_outbox` | Các hàng của một [Virtual Table](virtual-tables.md) và dấu vết mọi thay đổi trên chúng | Bất cứ thứ gì tổ chức đặt vào các ô, có thể là dữ liệu cá nhân. Giá trị hiện tại (records); toàn bộ bản ghi khi tạo và khi xóa và chỉ những ô thay đổi khi cập nhật (history); toàn bộ bản ghi như một lần ghi có khóa đã trả về, hoặc kết quả lô kèm chi tiết từ chối (receipts); id và id bên ngoài của mỗi bản ghi được tạo (outbox, không có giá trị). Xóa một bản ghi chỉ gỡ hàng hiện tại: history và receipts giữ các giá trị cho tới khi đợt dọn theo thời hạn lưu giữ hằng ngày gỡ chúng, receipts sau 24 giờ, các hàng outbox đã gửi sau 3 ngày và history sau 365 ngày, tất cả đều là cài đặt của bản triển khai. Xóa một tài khoản sẽ gỡ các receipt của nó và xóa nó khỏi vai trò người thực hiện trên history; gỡ một phòng ban, một dự án hoặc một tài khoản sẽ dọn sạch bảng của bảng tác vụ tương ứng cùng các receipt bản ghi và lô của nó. Bản nâng cấp xóa các kết quả lô cũ không có liên kết bảng có thể khôi phục, giữ lại các khóa cho tới khi hết hạn để ngăn ghi lặp (xem [Thử lại an toàn](virtual-tables.md#safe-retries)); xóa tổ chức sẽ gỡ cả bốn | Bản ghi có kiểu cho agent và quy trình, thử lại an toàn một lần ghi, và bàn giao một bản ghi đã tạo |
| `virtual_table_triggers`, `virtual_table_trigger_revisions`, `table_trigger_admissions` | Các [trình kích hoạt](virtual-tables.md#triggers) của một bảng, mọi cấu hình mỗi trình kích hoạt từng có, và quyết định của mỗi trình kích hoạt về một bản ghi được tạo | Thành viên mà trình kích hoạt chạy dưới danh nghĩa; giá trị bộ lọc và khóa ánh xạ của nó, có thể chứa dữ liệu cá nhân nếu builder đã gõ vào (bộ lọc theo một địa chỉ email). Một quyết định giữ trạng thái, lý do ở mức thô và run nó đã khởi động, không bao giờ giữ giá trị của bản ghi. Không nhóm lưu giữ nào dọn chúng: chúng đi theo bảng và trình kích hoạt của chúng, và xóa một tài khoản sẽ xóa nó khỏi vai trò thành viên, sau đó trình kích hoạt không khởi động gì nữa | Chạy một quy trình khi một bản ghi được thêm |
| `artifacts`, `artifact_versions` và các tệp của chúng | Các trang mà agent đã xuất bản - báo cáo, bảng điều khiển | Bất cứ thứ gì trang hiển thị, do run dựng từ những gì nó đọc được - hoặc, với trang gắn với dữ liệu bảng, các truy vấn trang của nó (bảng, bộ lọc, sắp xếp, giới hạn và cột, mỗi thứ được phân giải thành id) còn bản thân các bản ghi được đọc lúc xem với quyền truy cập của chủ sở hữu trang và không bao giờ được lưu trong trang; theo từng phiên bản, ai đã xuất bản nó và sự đồng ý của chủ sở hữu cho việc chia sẻ dữ liệu của nó (một dấu vân tay của các truy vấn, tư cách thành viên của chủ sở hữu và thời điểm) và sự đồng ý dữ liệu công khai của trang (ai đã xác nhận, tư cách thành viên của chủ sở hữu, thời điểm); hàng tổ chức giữ công tắc `public_live_data`; chủ sở hữu, run đã viết mỗi phiên bản và, khi có bật, khóa của liên kết công khai, các cài đặt của nó (mật khẩu dưới dạng hash bcrypt) và số lần được mở - một con số và một thời điểm, không có gì về khách truy cập. Xem [Ứng dụng](artifacts.md) | Chia sẻ một kết quả dưới một liên kết ổn định |
| `agent_memory_files` | Ghi chú mà agent viết về một người hoặc một nhóm trò chuyện | Bất cứ thứ gì agent cho là đáng nhớ, gắn với khóa `person:<user_id>` hoặc một phòng trò chuyện | Tính liên tục giữa các cuộc trò chuyện |
| `memory_claims`, `memory_scope_state` | Dữ kiện, sở thích và quyết định mà agent đã ghi lại, và sổ sách của mỗi phạm vi bộ nhớ | Phát biểu và chủ thể của nó, ai đã nói, run và cuộc trò chuyện mà nó xuất phát và, với một quyết định, tình huống, lựa chọn và kết quả - gắn với khóa `person:<user_id>`, một phòng trò chuyện, một dự án hoặc tổ chức. `memory_scope_state` chỉ giữ revision của một phạm vi và lần hợp nhất gần nhất | Tính liên tục giữa các cuộc trò chuyện |
| `personal_context_cache` | Các điểm kiểm tra chỉ mục công việc riêng tư, có thể dựng lại, theo từng tư cách thành viên | Trích dẫn có liên kết nguồn, bản tóm lược có giới hạn, dấu đánh xóa và một dấu vân tay đọc; kiểm tra lại quyền truy cập nguồn trước khi dùng lại và xuất ra. Xóa bộ nhớ sẽ gỡ các hàng này; xóa tư cách thành viên sẽ xóa theo dây chuyền. Manifest của lệnh gọi model tuân theo các cam kết xóa và lưu giữ hiện có | Hỗ trợ cá nhân theo kiểu tăng dần mà không phải đọc lại lịch sử không thay đổi |
| `rag_documents`, `knowledge_bases` và một bảng vector cho mỗi bộ tài liệu | Tài liệu được tải lên và đồng bộ, các đoạn và embedding của chúng | Văn bản tài liệu và vector của nó, đường dẫn gốc của tệp trong nguồn | Truy xuất |
| `agent_runs`, `tool_approvals`, `run_manifests` | Mỗi run đã tốn bao nhiêu và đã làm gì | System prompt và yêu cầu cuối cùng được đưa cho model, tham số công cụ đang chờ phê duyệt, người quyết định và ghi chú của họ. Bên cạnh các tham số, `tool_approvals.context` giữ những cái tên mà các id của một lệnh gọi đang tạm dừng đại diện - tên của một chế độ xem và một bảng, không bao giờ là nội dung của bản ghi - được phân giải dưới danh nghĩa người của run khi lệnh gọi tạm dừng. Nó được giữ cùng hàng phê duyệt, kể cả sau khi chế độ xem hoặc bảng đổi tên hay không còn, và được đọc bởi bất kỳ ai được phép quyết định phê duyệt, bất kể quyền truy cập riêng của họ vào bảng đó. Manifest của một run bảo trì bộ nhớ còn giữ tối đa 8.000 ký tự của cuộc trò chuyện nó đã đọc và các dữ kiện nó rút ra, và manifest của một bản tin hằng ngày giữ các ghi chú và yêu cầu của người đó mà nó đã đọc; xóa bộ nhớ của người đó sẽ cắt cả hai xuống còn những gì spec đã quyết định | Budget, phê duyệt, lịch sử run |
| `routine_deliveries` | Các [bàn giao tác vụ định kỳ đã tiếp tục](governance.md#resumed-routine-answers) bền vững | Văn bản câu trả lời cuối cùng, chủ sở hữu, tổ chức, run nguồn và tác vụ định kỳ, đích đến và trạng thái chuyển phát. Có trong bản xuất dữ liệu cá nhân có giới hạn của chủ sở hữu; bị xóa cùng chủ sở hữu hoặc run nguồn và vì vậy chịu thời hạn lưu giữ run | Thử lại việc chuyển tới giao diện mà không cần lệnh gọi model khác hay tin nhắn trùng lặp |
| `routine_device_waits` | Các lượt kích hoạt tác vụ định kỳ cục bộ đang chờ | Chủ sở hữu, tổ chức, ID tác vụ định kỳ và thiết bị, dấu vân tay tác vụ, ngữ cảnh sự kiện chưa dùng, trạng thái và số lần gửi thất bại có giới hạn. Xuất có giới hạn theo phạm vi chủ sở hữu; ngữ cảnh đã bắt đầu/đã hủy được xóa ngay; các hàng đã xong tuân theo thời hạn lưu giữ lịch sử run; xóa người dùng, tổ chức và tác vụ định kỳ sẽ xóa theo dây chuyền | Chờ đúng chiếc máy tính đã được duyệt mà không cần lệnh gọi model hay phát lại công việc đã bắt đầu |
| `workflow_runs`, `node_runs`, `node_attempts`, `workflow_events`, `dispatch_outbox`, `resource_refs` | Mỗi run của một quy trình, mọi lần thử của từng nút và luồng sự kiện của run | Tài khoản mà run hoạt động dưới danh nghĩa, và với run khởi động từ một [hành động của trang](artifacts.md#actions) thì có trang và số phiên bản của nó; kết quả của mỗi lần thử, chứa bất cứ thứ gì nút tạo ra từ dữ liệu được đưa vào; mã và thông điệp của một lỗi; các tham chiếu tệp và bảng mà một đồ thị đã gắn. Lịch sử và tệp của quy trình tuân theo `run_retention_days`. Đợt dọn giữ lại các nguồn thử lại đang hoạt động, các run được gọi mà một bên gọi còn sống vẫn cần, và các bên tạo tệp được tham chiếu bởi các bên dùng còn được giữ. Xóa một quy trình một cách tường minh vẫn có thể gỡ lịch sử của nó. | Chạy một quy trình tới khi hoàn tất qua các lần khởi động lại, và hiển thị lịch sử của nó |
| `workflow_approvals` | Các yêu cầu mà bước [`human.approval`](reference/workflow-nodes.md#human-approval) của một quy trình đã tạo ra | Tiêu đề và chi tiết của bước, đề xuất gắn với nó và văn bản cuối cùng đã duyệt (nội dung, ở dạng văn bản thuần), id của những người phê duyệt được chỉ định, người quyết định và ghi chú của họ, và người phê duyệt đã thay đổi bao nhiêu phần của đề xuất (`edit_ratio`, một số từ 0 đến 1, không bao giờ là văn bản). Bị xóa cùng run | Cho phép một người duyệt, từ chối hoặc sửa những gì một quy trình sắp làm |
| `workflow_files` | Các tệp mà các bước của một run quy trình đã lưu - tệp tải xuống, tệp đã ghi, trang đã kết xuất, hình ảnh đã biến đổi, đầu ra của một script, và tệp đính kèm của một thư Gmail hoặc Outlook đã khởi động run | Bất cứ thứ gì tệp chứa, có thể là dữ liệu cá nhân, và tên của nó. Dữ liệu byte nằm dưới `MEDIA_DIR` hoặc object store. Lịch sử và tệp của quy trình tuân theo `run_retention_days`. Đợt dọn giữ lại các nguồn thử lại đang hoạt động, các run được gọi mà một bên gọi còn sống vẫn cần, và các bên tạo tệp được tham chiếu bởi các bên dùng còn được giữ. Xóa một quy trình một cách tường minh vẫn có thể gỡ lịch sử của nó. | Chuyển tệp từ bước này sang bước tiếp theo, và tải chúng xuống từ run |
| `workflow_exposures`, `workflow_webhook_deliveries` | Các webhook và lịch của một quy trình, và mọi lần gửi webhook mà nó đã tiếp nhận | Thành viên mà mỗi thứ chạy dưới danh nghĩa, đầu vào của một lịch, bí mật ký của webhook được niêm phong trong vault, và id của mỗi lần gửi bên cạnh run mà nó đã khởi động. Chúng đi theo quy trình và tổ chức của chúng, và thành viên bị xóa trống khi tài khoản bị xóa | Chạy một quy trình từ bên ngoài giao diện đúng một lần cho mỗi lần gửi |
| `agent_triggers` | Các run theo lịch và theo sự kiện | Prompt và cấu hình cùng bộ lọc của nguồn sự kiện | Chạy một agent mà không cần người |
| `app_admin_audit_logs` | Ai đã thay đổi quyền truy cập hoặc tiêu tiền - dấu vết của tổ chức và của quản trị viên bản triển khai dùng chung một bảng | Người thực hiện, người mạo danh, địa chỉ IP, hành động và một map `details`. Map này phần lớn chỉ nêu tên trường, nhưng một số mục chứa giá trị: email của tài khoản bị mạo danh, email của tài khoản mà quản trị viên đã xóa, ghi chú xuất bản | Trách nhiệm giải trình. Xem [Quản trị](governance.md#audit) |
| `notifications`, `notification_deliveries` | Mọi thông báo gửi tới ai đó, và việc chuyển phát qua email của nó. Một hàng được ghi ngay cả khi người nhận đã tắt mọi kênh cho sự kiện đó - đó là thứ ngăn cùng một lần xảy ra bị ghi hai lần - và đơn giản là không bao giờ được hiển thị hay gửi đi; chỉ có hàng chuyển phát là có điều kiện | Người nhận, một bản tóm tắt dựng sẵn (không bao giờ là bình luận thô hay giá trị bí mật) và các biến có kiểu mà email dựng lại từ đó; một hàng chuyển phát thêm kênh, trạng thái, số lần thử và lý do thất bại đã làm sạch - không bao giờ là văn bản lỗi gốc của provider. Một phê duyệt được yêu cầu bởi một tài khoản trò chuyện chưa liên kết giữ tên hiển thị hoặc handle đó trong bản tóm tắt và các biến, cho tới khi đợt dọn theo thời hạn lưu giữ thông báo gỡ hàng đó - xóa danh tính không chạm tới nó | Cảnh báo mà một người đọc một lần, không cần giám sát. Xem [Quản trị](governance.md#alerts) |
| `notification_preferences`, `announcements` | Công tắc kênh theo từng sự kiện, và các thông báo chung của chính quản trị viên ứng dụng | Một user id cho mỗi công tắc; người gửi, nội dung của thông báo chung và các tổ chức cùng vai trò được nhắm tới - không bao giờ là danh sách người nhận đã phân giải, vốn chỉ có thể dựng lại từ `notifications` cho tới khi hàng đó hết hạn theo [đợt dọn theo thời hạn lưu giữ thông báo](governance.md#alerts) - sau đó mục kiểm toán đứng sau nó chỉ giữ một con số, không bao giờ giữ danh sách người nhận | Từ chối nhận, và bản ghi riêng của người soạn |
| `notification_routes` | Cuộc trò chuyện riêng tư bạn đã chọn tường minh cho một nền tảng trong một tổ chức | ID người dùng, tổ chức, phiên riêng tư và thế hệ ủy quyền; không có thông tin xác thực hay nội dung tin nhắn | Thông báo qua kênh theo đăng ký tự nguyện. Việc thay thế sẽ thu hồi các tuyến đang xếp hàng. Có trong bản xuất của bạn; xóa người, phiên hoặc tổ chức sẽ gỡ nó |
| `embed_visitors`, `channel_identities`, `channel_sessions` | Người lạ trên một trang được host và người dùng trên Slack, Teams, Telegram hoặc Mattermost | Một khóa khách truy cập ngẫu nhiên; user id trên nền tảng, tên người dùng và tên hiển thị; chat id | Tiếp tục đúng luồng trò chuyện. Với người hỏi chưa liên kết, tên hiển thị hoặc handle cũng được hiển thị trong hàng đợi phê duyệt, bản xuất CSV của nó và email phê duyệt, cho những người ra quyết định |
| `message_ratings` | Biểu tượng thích/không thích và bình luận trên câu trả lời | Người xếp hạng và bình luận của họ | Rà soát chất lượng |
| `suggestions` | Những gì [công việc chủ động](governance.md#proactive-work) đã đề xuất cho một người, và họ có nhận hay không | Người đó, một tiêu đề và một dòng chi tiết rút ra từ các yêu cầu gần đây của họ, prompt tác vụ định kỳ hoặc hồ sơ mà nó sẽ thiết lập, và một khóa ngăn một đề xuất đã bị bỏ qua được đưa ra lần nữa | Các đề xuất để người đó quyết định |
| `watches` | Những gì một người đã yêu cầu [công việc chủ động](governance.md#proactive-work) theo dõi trong các kết nối của chính họ | Người đó, kết nối nào của họ, cần tìm gì và bỏ qua gì theo lời của chính họ, tần suất và lần xem gần nhất | Các mục theo dõi do người đó thiết lập |
| `ml_service_calls` | Mọi lệnh gọi tới [dịch vụ ML](ml-services.md), và mọi lần chuyển giọng nói thành văn bản: đọc chính tả, tin nhắn thoại trên kênh, API, đọc chính tả của khách truy cập trên trang được host hoặc widget | Tổ chức, ai đã yêu cầu, dịch vụ nào, số byte và số đơn vị, thời lượng và cách nó kết thúc; với chuyển giọng nói thành văn bản còn có provider và model, id của khóa vault đã dùng để gửi, nơi nó đến, agent và bot kênh mà nó phục vụ và độ dài bản ghi âm. Hàng của một tin nhắn thoại trên kênh nêu tên người mà tài khoản của người gửi được liên kết tới, và không nêu ai với người gửi chưa liên kết. Hàng của khách truy cập không nêu tên ai - không phải khách truy cập, vốn không có tài khoản, và cũng không phải người đã xuất bản trang. Xóa người, agent, bot hoặc khóa sẽ xóa trống liên kết và giữ lại hàng - **không có gì trong những thứ đã gửi lên và không có gì trong những thứ trả về** | Báo cáo mức sử dụng, và góc nhìn của người vận hành về một tích hợp đang lỗi |
| `agent_workspaces`, `sandbox_operations` | Các tệp mà một agent đã làm việc và nhật ký những gì nó đã chạy | Với backend `state` là chính các tệp, ở dạng JSON; với container là session id và mọi lệnh, mục tiêu và tóm tắt kết quả | Sandbox. Xem [Sandbox](sandbox.md#what-was-done-in-one-and-where-that-record-lives) |
| `organization_secrets`, `model_profiles`, `mcp_connections`, `channel_bots` | Thông tin xác thực và nơi chúng trỏ tới | Chỉ bản mã đã niêm phong, kèm một gợi ý; provider, model và `base_url` ở dạng rõ | Tiếp cận provider. Xem [Bí mật](secrets.md) |

Xóa một cuộc trò chuyện cũng xóa các tập thay đổi của tác vụ lập trình đã lưu của nó (`coding_task_changes`).

Một case được sao chép từ cuộc trò chuyện chỉ hiển thị văn bản cho những người đọc có `runs:view` hoặc có quyền truy cập cuộc trò chuyện nguồn đó. Những người đọc khác thấy siêu dữ liệu và một phần giữ chỗ đã che, trong phiên bản mới nhất lẫn các phiên bản cũ và trong bản xuất CSV/JSONL. Nguồn bị thiếu thì vẫn bị che. Người đọc không thể sửa văn bản bị che; sửa siêu dữ liệu không làm lộ nó. Đánh giá vẫn thực thi toàn bộ revision đã lưu.

Câu trả lời rà soát, ghi chú của người rà soát và bằng chứng chấm điểm cần `runs:view` và quyền truy cập agent đã trả lời. Thiếu một trong hai, kết quả và trạng thái vẫn hiển thị nhưng văn bản câu trả lời, lý do, quy tắc và trích dẫn bị gỡ. Trước khi Thêm vào dataset sao chép cuộc trò chuyện riêng tư của người khác, hộp thoại nêu tên chủ sở hữu của nó và cảnh báo rằng những người đọc dataset có thể đọc run sẽ thấy văn bản của nó.
`workflow_node_spend` giữ lại phí quyết định và phí embedding trực tiếp sau khi lịch sử thực thi bị xóa: tổ chức, UUID lần thử, chi phí, cờ chi phí một phần và các mốc thời gian. Nó không giữ prompt, kết quả, tệp hay danh tính thành viên. Phí của agent vẫn nằm trên `agent_runs` và không bị tính hai lần. Mức sử dụng trong quá khứ chưa từng được ghi lại thì không thể dựng lại.

`messages.search_vector` là một chỉ mục toàn văn trên cùng nội dung đó, và
`conversations.summary_messages` là bản nén do model viết. Cả hai đều là bản sao
của cuộc trò chuyện và đi cùng nó.

### Media được tạo { #generated-media }

Một hình ảnh, một đoạn giọng nói hoặc một video mà agent tạo ra là một tệp dưới
`generated_<org>/` và một hàng `generated_media` nêu tên nó. Hàng này ghi lại tổ
chức, cuộc trò chuyện nếu run có cuộc trò chuyện, và kích thước - nhờ đó tổng của tổ
chức bị chặn bởi `GENERATED_MEDIA_QUOTA_MB` (5120), được kiểm tra trước mỗi lệnh gọi
tạo media có trả phí. Mọi tệp đều được tính, kể cả tệp tạo ra không có cuộc trò chuyện:
một bản xem trước hoặc một run thử, một ghi chú bên lề `/btw` trên kênh, một run qua API
không nêu cuộc trò chuyện nào, hoặc một tệp mà cuộc trò chuyện của nó đã bị xóa theo một
đường để lại tệp.

Tệp bị xóa cùng với
cuộc trò chuyện của nó, cùng với tài khoản sở hữu cuộc trò chuyện đó, bởi job hằng ngày
`sweep-generated-media` khi nó cũ hơn
`GENERATED_MEDIA_RETENTION_DAYS` (90) ngay cả khi cuộc trò chuyện vẫn còn
đó, và theo tiền tố cùng với tổ chức của nó. Giá trị 0 tắt một trong hai giới hạn. Một tệp
không có cuộc trò chuyện thì không có thành viên nào có thể xóa để giải phóng dung lượng,
nên chính job đó xóa nó sau 7 ngày, bất kể `GENERATED_MEDIA_RETENTION_DAYS` là bao nhiêu,
kể cả 0. Liên kết tới nó - trong một câu trả lời trên kênh hoặc một phản hồi API - sẽ
ngừng hoạt động khi đó.

Xóa một cuộc trò chuyện, một tài khoản hoặc một tổ chức sẽ gỡ các hàng trong chính giao
dịch của nó và xếp hàng việc gỡ liên kết dữ liệu byte thành một job nền trong cùng giao
dịch đó, nên dữ liệu byte chỉ mất đi nếu các hàng mất đi, và một lần khởi động lại sau khi
commit không làm mất việc gỡ liên kết. Job đó thử lại một tiền tố mà kho lưu không chịu
gỡ trọn - của một tổ chức - và một tệp đơn lẻ của cuộc trò chuyện hoặc tài khoản đã bị
xóa mà kho lưu từ chối, vì không có gì khác có thể tìm lại được những dữ liệu byte đó.
Một tệp mà kho lưu vẫn từ chối sau lần thử cuối cùng của job sẽ ở lại dưới
`generated_<org>/` mà không có hàng nào cho tới khi tổ chức của nó bị xóa, và báo cáo
bên dưới đếm nó.

Đợt dọn xóa
tệp trước và chỉ xóa hàng của nó khi tệp đã mất; một tệp mà kho lưu từ chối sẽ giữ
hàng của nó, và đợt dọn kế tiếp thử lại.

Các tệp được tạo trước khi bảng này tồn tại thì không có hàng. Chúng vẫn được phục vụ,
nhưng không được tính vào hạn mức và đợt dọn không thấy chúng: chúng đi cùng tổ chức của
chúng, hoặc bị xóa thủ công, và báo cáo bảo vệ dữ liệu đếm chúng trong số các tệp không
có hàng.

### Bên ngoài cơ sở dữ liệu { #outside-the-database }

| Kho lưu | Chứa gì | Bị xóa khi |
| --- | --- | --- |
| `MEDIA_DIR` trên máy chủ API (volume `media_data`) | Tệp đính kèm trò chuyện dưới `<user_id>/`, ảnh đại diện, logo embed, hình ảnh, giọng nói và video mà agent tạo ra dưới `generated_<org>/`, và một bản sao tạm của mỗi tài liệu dưới `_rag_tmp` trong lúc nó được phân tích | Một tài liệu bị xóa qua sản phẩm. Bản sao phân tích của nó dưới `_rag_tmp` mất đi khi job nạp của nó kết thúc - đã lập chỉ mục, bị từ chối, tài liệu không còn, hoặc thất bại ở lần thử cuối - và khi tài liệu bị xóa; job hằng giờ `sweep-rag-scratch` gỡ bản sao nào mà tài liệu không còn hoặc không còn đang xử lý, và chính nó dọn các bản sao mà các bản phát hành trước chưa bao giờ gỡ. Dữ liệu byte của tệp đính kèm trò chuyện bị gỡ liên kết sau lần commit xóa cuộc trò chuyện hoặc chủ sở hữu của nó. Một tệp được tạo ra đi cùng cuộc trò chuyện nơi nó được tạo, sau `GENERATED_MEDIA_RETENTION_DAYS` (90) bất kể cuộc trò chuyện ra sao - sau 7 ngày khi nó không có cuộc trò chuyện - và cùng tổ chức của nó; xem [Media được tạo](#generated-media). Xem [Việc xóa chạm tới đâu](#what-deletion-reaches) |
| `SANDBOXD_WORKSPACE_ROOT` trên máy chủ sandbox | Các tệp của mọi workspace chạy bằng container | Cuộc trò chuyện bị xóa, hoặc `SANDBOXD_WORKSPACE_TTL` dọn chúng; nếu không đặt, chúng được giữ vô thời hạn. Xem [Mọi thứ tồn tại bao lâu](sandbox.md#how-long-anything-survives) |
| Volume `subscription_accounts` trên dịch vụ `subscription-gateway` | Thông tin đăng nhập [tài khoản thuê bao](models.md#subscription-accounts) của từng người - token của provider, email tài khoản - và khóa tiến trình của người đó, mỗi người một thư mục cho mỗi tổ chức | Người đó ngắt kết nối tài khoản. Một job nền gỡ thư mục khi người đó rời tổ chức, khi tài khoản của họ bị xóa và khi tổ chức bị xóa |
| Redis | Các bucket giới hạn tốc độ theo khóa của bên gọi - với bề mặt công khai đó là **địa chỉ IP dạng rõ**, trong khóa, trong suốt TTL của cửa sổ; khóa chống trùng lặp của trình kích hoạt và kênh; trạng thái trao đổi OAuth; lời mời đang chuẩn bị; chế độ xem trực tiếp của một lần duyệt web - ảnh chụp màn hình mới nhất, các bước của nó, và những gì người đang giữ nó đã nhấp và gõ cho tới khi lần duyệt đọc nó; các bước duyệt web có thể phát lại của một người - địa chỉ và nhãn của những gì các lần duyệt đã xong của họ đã nhấn, không bao giờ là những gì họ đã gõ | Khi hết hạn: chế độ xem trực tiếp một giờ sau khung hình cuối cùng của lần duyệt, các bước có thể phát lại hai tuần sau lần cuối tác vụ được thực hiện, mọi thứ khác trong vòng vài phút |
| `background_jobs` trong PostgreSQL | Payload của mỗi job nền, lỗi gần nhất của nó và câu trả lời của một run API bất đồng bộ | Đợt dọn theo thời hạn lưu giữ gỡ một job đã xong sau `BACKGROUND_JOB_RETENTION_DAYS` (14). Payload là các id và đường dẫn, với hai ngoại lệ: **`event_context` của một lần kích hoạt theo sự kiện** - người gửi, tiêu đề và nội dung của một thư Gmail hoặc Outlook kèm id thư và id luồng, một issue GitHub, một payload webhook - và **prompt cùng câu trả lời của một run API bất đồng bộ** đi trong job cho tới lúc đó. Nhật ký của worker đi qua cùng bộ lọc che thông tin như của API |
| Logfire, khi được cấu hình | Trace của mọi run | Thời hạn lưu giữ của provider. Hiện nay một trace mang toàn bộ prompt, đầu ra và tham số công cụ - xem [Trace](#traces) |
| SMTP relay của bạn | Lời mời, magic link, yêu cầu phê duyệt, cảnh báo budget, báo cáo mức sử dụng, và thư riêng của [hộp thư thông báo](governance.md#alerts) - một run hoàn tất hoặc thất bại khi không có người giám sát, việc nạp một tài liệu hoàn tất hoặc thất bại, một sự kiện bảo mật hoặc thay đổi cấu hình, thông báo chung của quản trị viên - và tiêu đề cùng nội dung của bước [`email.send`](reference/workflow-nodes.md#email-send) trong một quy trình, tới bất kỳ địa chỉ nào được đưa cho nó | Bất cứ thứ gì relay giữ lại. Thư phê duyệt nêu tên agent, công cụ và một liên kết, không nêu tham số của công cụ; với lệnh gọi được yêu cầu bởi một tài khoản trò chuyện chưa liên kết, nó còn nêu tên hiển thị hoặc handle của tài khoản đó và bot |
| Bản sao lưu | Một `pg_dump` là toàn bộ cơ sở dữ liệu; volume media là các tệp | Thời hạn hết hạn bản sao lưu của bạn. Việc xóa không bao giờ chạm tới một bản sao lưu đã được tạo - xem [Sao lưu](deploy.md#backups) |

## Cái gì rời khỏi bản triển khai { #what-leaves-the-deployment }

Không có gì rời đi trừ khi một hàng hoặc một cài đặt chỉ định một đích đến, với một ngoại lệ:
[chẩn đoán bản triển khai](#deployment-diagnostics) được bật mặc định. Đây là danh sách
đầy đủ các đích đến, kèm cấu hình quyết định từng đích.

| Đích đến | Cái gì được gửi | Do đâu quyết định | Vị trí và điều khoản |
| --- | --- | --- | --- |
| Bộ thu thập chẩn đoán | Tình trạng cài đặt, số liệu sử dụng ở mức thô, số run, job và lần nạp tài liệu thất bại theo nhóm phân loại cố định, và một tín hiệu hoạt động dưới bí danh do mỗi trình duyệt hoặc ứng dụng gửi; không có prompt, cuộc trò chuyện, tên tệp, tên tài khoản, địa chỉ email hay khóa provider | `DIAGNOSTICS_ENABLED` (mặc định `true`) và `DIAGNOSTICS_COLLECTOR_URL` | Mặc định là `https://analytics-agenticos.testapp.ovh`; [cái gì được gửi](configuration.md#diagnostics) |
| Model trò chuyện | Cuộc trò chuyện tới thời điểm đó, tệp đính kèm được dán hoặc mô tả, các đoạn được truy xuất, kết quả công cụ; mỗi đêm một lần, cho [công việc chủ động](governance.md#proactive-work), các yêu cầu gần đây của một người (chỉ những prompt đã qua guardrail đầu vào của agent; một prompt đã bị guardrail che sẽ được đọc ở dạng chưa che, [#2655](https://github.com/vstorm-co/agenticos/issues/2655)), hồ sơ của họ và những gì agent của họ đã ghi chú về họ | Một [hồ sơ model](models.md#a-model-profile): `provider`, `model`, `base_url` và một khóa đã niêm phong. Hai mươi bảy provider; `ollama` và `litellm` không cần khóa và được tiếp cận tại một endpoint do bạn tự host, còn `openai`, `anthropic`, `google`, `huggingface` và các provider khác chấp nhận `base_url`, nên một endpoint ở EU hay một gateway chỉ là một trường, không phải một bản fork. Một hồ sơ `openai` hoặc `azure` trên Responses API gửi `store: false`, nên provider không giữ phản hồi nào được lưu và truy xuất lại được, trừ khi hồ sơ đặt `openai_store`; thời hạn lưu giữ để giám sát lạm dụng của OpenAI vẫn áp dụng trừ khi tài khoản có chế độ không lưu giữ dữ liệu (zero data retention) | Của provider. Kiểm chứng theo từng hồ sơ |
| Model của trình tạo case | Chỉ dẫn của agent được kiểm thử, trích đoạn skill và mô tả công cụ; các đoạn trích tài liệu trong kho tri thức của nó; các câu hỏi người ta đã hỏi nó, kèm bình luận để lại trên câu trả lời bị đánh giá thấp. Thông tin xác thực được che khỏi các đoạn trích và câu hỏi trước khi gửi | Model tạo sinh được cấu hình trên dataset, chỉ khi một người có `datasets:edit` bắt đầu một lượt tạo. Nguồn là cuộc trò chuyện thì còn cần thêm `runs:view`. | Của provider. Kiểm chứng theo từng hồ sơ |
| Model của trình trích xuất ý chính | Toàn bộ câu trả lời tham chiếu đã lưu của một case, có thể đã được sao chép từ cuộc trò chuyện của một người | Model tạo sinh được cấu hình trên dataset, chỉ khi một người có `datasets:edit` và được phép đọc văn bản của case yêu cầu lấy ý chính của nó | Của provider. Kiểm chứng theo từng hồ sơ |
| Model của agent kiểm tra độ phủ nguồn | Nhãn các ý chính của dataset - không bao giờ là giá trị của chúng - và, từ mỗi nguồn của agent mà người yêu cầu được phép xem, các đoạn trong kho tri thức tìm được cho từng nhãn, các đoạn của tệp ngữ cảnh và skill có nêu một nhãn, và tên cùng mô tả của các công cụ MCP | Model tạo sinh được cấu hình trên dataset, chỉ khi một người được phép sửa và chạy agent yêu cầu một báo cáo độ phủ | Của provider. Kiểm chứng theo từng hồ sơ |
| Model embedding | Mọi đoạn của mọi tài liệu trong một bộ tài liệu, mọi truy vấn truy xuất, và một lần nữa các truy vấn không tìm thấy gì, khi [lỗ hổng tri thức](knowledge-gaps.md#topics) gom nhóm chúng | Theo từng bộ tài liệu, và chỉ ở đó: `embedding_provider` (`openrouter`, `openai` hoặc `ollama`, từ danh mục) và, với hai provider đầu, khóa vault `embedding_secret_id` dùng để trả tiền. Không có khóa embedding chung cho toàn bản triển khai; một bộ tài liệu cần khóa mà không có khóa sẽ từ chối lập chỉ mục hay tìm kiếm. `ollama` không cần khóa và được tiếp cận tại dịch vụ cục bộ mà bộ tài liệu chỉ định (`embedding_endpoint_id`), một máy chủ do bạn vận hành | Của provider, hoặc máy chủ của chính bạn. [Một lựa chọn vĩnh viễn](choosing-models.md#embeddings-are-a-separate-permanent-choice) |
| LlamaCloud | Toàn bộ tài liệu | Một bộ tài liệu có `pdf_parser` là `llamaparse`; nó phải chỉ định một khóa vault (`llamaparse_secret_id`), không có khóa của bản triển khai. Mặc định `pymupdf` phân tích ngay trong worker | Của LlamaCloud, nếu được dùng |
| Một máy chủ OCR | Các trang đã kết xuất của một tài liệu | Một bộ tài liệu có `pdf_parser` là `liteparse` **và** có `ocr_endpoint_id` chỉ định một dịch vụ cục bộ; nếu không có, OCR chạy trong worker | Máy chủ của chính bạn - theo thiết kế, dịch vụ cục bộ nằm trên mạng của bản triển khai |
| Một model mô tả hình ảnh | Hình ảnh bên trong tài liệu | `image_description_model` của một bộ tài liệu | Của provider model đó |
| Nghiên cứu web | Truy vấn tìm kiếm mà agent đã soạn | `web_research.method` trên spec: `duckduckgo` (không cần khóa), `tavily`, `brave` hoặc `exa` (mỗi cái một bí mật `search`), hoặc `native`, khi provider của model trò chuyện thực hiện tìm kiếm | Của nhà cung cấp tìm kiếm, hoặc của provider model |
| Web fetch và trình duyệt web | URL; với trình duyệt, những gì nó gõ vào các trang nó mở | Capability trên spec; trình duyệt còn cần một endpoint CDP nằm trong `BROWSER_CDP_ALLOWED_HOSTS`, mặc định để trống | Trang được tải về; máy chủ trình duyệt và các trang nó mở |
| Proxy trình duyệt hoặc trình duyệt được host của một agent | Mọi thứ trình duyệt tải và gửi, như cách trình duyệt trong bản triển khai vẫn làm - trang, nội dung biểu mẫu, cookie, đăng nhập - cộng với bản ghi riêng của proxy hoặc dịch vụ về việc đó | `browser_use.connection` trên spec (#2130); mặc định là `built_in` | Proxy, hoặc dịch vụ trình duyệt được host (Browserbase, Steel hoặc dịch vụ khác), theo hợp đồng riêng của tổ chức với dịch vụ đó |
| Các bước của trình duyệt web | Mọi bước của một lần duyệt web đều đi tới model của chính agent: URL của trang, tiêu đề, nhãn của các phần tử đang hiển thị và tối đa 4.000 ký tự văn bản hiển thị của nó, cộng một ảnh chụp màn hình khi `vision` được bật - có thể là nội dung của một hệ thống nội bộ. Nội dung của một trường không bị lặp lại: bảng phần tử chỉ cho biết một trường đã được điền | Capability `browser_use` trên spec | Provider model của agent, như với cuộc trò chuyện |
| Điều khiển máy tính | Mọi ảnh chụp màn hình desktop đều đi tới model của chính agent, và có thể hiện bất cứ thứ gì đang mở trên đó; không ảnh nào được lưu cùng run. Các thao tác, kể cả văn bản model gõ, đi tới desktop | Capability `computer_use` trên spec, cùng một kết nối sandbox cho desktop trong sandbox; desktop qua daemon cần máy chủ của nó nằm trong `COMPUTER_DAEMON_ALLOWED_HOSTS`, mặc định để trống, và token của tổ chức cho nó trong vault | Provider model của agent; kết nối sandbox của agent, hoặc máy chủ `computerd` do người vận hành chạy |
| Coding agent cục bộ | Tác vụ và mã mà Claude Code hoặc Codex đọc trên máy tính của người đó | `coding_agent.runs_on: this_computer`, một quyền cấp truy cập đầy đủ vào thư mục và xác nhận khởi chạy gốc trên máy. Agent cục bộ tự kiểm soát model, endpoint và đăng nhập của nó; bản triển khai không chọn những thứ đó | Trực tiếp từ máy tính đó tới provider hoặc gateway được cấu hình trong agent cục bộ. Báo cáo bảo vệ dữ liệu phân biệt đường đi này với việc thực thi trong sandbox |
| Sandbox, chiều ra ngoài | **Bất cứ thứ gì trong workspace, tới bất kỳ máy chủ nào** - runtime `workbench` có mạng, shell và `curl` | Capability `sandbox` và một runtime có `needs_network`; phê duyệt lệnh kiểm soát cái gì được chạy, không kiểm soát nó kết nối tới đâu | Bất cứ nơi nào lệnh đã đi tới. Kiểm soát chiều ra là tường lửa của máy chủ sandbox, không phải một cài đặt ở đây |
| Model soạn nháp cho lỗ hổng tri thức | Các câu hỏi mới nhất của một lỗ hổng tri thức (tối đa 20): mỗi người đã hỏi gì, tìm kiếm trả về gì, câu trả lời họ nhận được và bình luận của người đọc, với địa chỉ e-mail, số điện thoại, số thẻ, số tài khoản và các số giống mã đơn hàng được loại bỏ trước - tên thì không; và các tệp ngữ cảnh của agent thuộc chủ đề mà người soạn nháp được phép đọc | Chỉ khi một người yêu cầu tường minh thao tác này, có quyền truy cập kho tri thức, có một model chạy được và budget. | Của provider model đó |
| Model phân loại lỗ hổng tri thức | Các câu trả lời gần đây của một kho tri thức (tối đa 100 mỗi lần kiểm tra), hoặc các câu trả lời kém của một phiên cải thiện: mỗi người đã hỏi gì, câu trả lời họ nhận được và bình luận không thích, kèm chỉ dẫn và các tệp ngữ cảnh của agent đã trả lời mà người kiểm tra được phép đọc | Chỉ khi một người yêu cầu tường minh thao tác này, có quyền truy cập kho tri thức, có một model chạy được và budget. | Của provider model đó |
| Một máy chủ MCP | Tham số và kết quả công cụ, của một agent hoặc của bước [`mcp.call`](reference/workflow-nodes.md#mcp-call) trong một quy trình | `mcp_connections.url`, theo từng tổ chức hoặc từng người | Bên vận hành máy chủ đó |
| Google Workspace và Microsoft 365, qua một máy chủ do bạn vận hành | Những gì bước `mcp.call` của một agent hoặc quy trình yêu cầu - từ khóa tìm kiếm, id thư và id luồng, nội dung trả lời, chi tiết sự kiện - được chính máy chủ của bạn chuyển tiếp tới API của Google hoặc Microsoft, máy chủ này cũng giữ các token đã đăng nhập | Một kết nối của tổ chức hoặc cá nhân được tạo từ mục danh mục `google-workspace` hoặc `ms-365` | Máy chủ của bạn, rồi Google hoặc Microsoft |
| Microsoft Work IQ | Những gì một lệnh gọi công cụ yêu cầu, và câu trả lời, trong dịch vụ được host của Microsoft; nó tính phí bằng Copilot Credits | Một kết nối được tạo từ mục danh mục `work-iq` | Của Microsoft |
| Một máy chủ trên mạng của chính bạn | Bất cứ thứ gì một bước HTTP của quy trình, một connector, một lệnh gọi A2A hoặc một kết nối MCP gửi tới đó | `OUTBOUND_PRIVATE_ALLOWLIST`, mặc định để trống; `MCP_ALLOWED_HOSTS` chỉ riêng cho MCP | Máy chủ bạn liệt kê. Mọi tài khoản của mọi tổ chức đều có thể tiếp cận mọi cổng trên đó |
| Các dịch vụ của một terminal ảo | Các lệnh agent chạy trên từng thư mục được gắn kết, và những gì nó ghi vào đó; những gì nó đọc được trả về cho model của agent | Các thư mục của capability `mirage` trên spec: một dịch vụ, các tùy chọn của nó và một bí mật vault hoặc một [tài khoản đã kết nối](secrets.md#connected-accounts). Một máy chủ được gõ vào phải nằm trong `MIRAGE_ALLOWED_HOSTS` | Của từng dịch vụ được gắn kết - Google, GitHub, Notion, cơ sở dữ liệu hay máy chủ của chính bạn |
| Logfire | Span cho mọi yêu cầu và run | `LOGFIRE_TOKEN` cho toàn bản triển khai; một token `observability` trên spec, hoặc `logfire_token_secret_id` trên một môi trường, chuyển hướng các run đó sang một project khác. `LOGFIRE_BASE_URL` chọn bản triển khai ở US hoặc EU. Không đặt ở đâu cả thì không có gì được gửi | Của Pydantic, US hoặc EU |
| Chuyển giọng nói thành văn bản, tạo hình ảnh | Một ghi chú thoại trên kênh, một bản ghi âm đọc chính tả trong `/chat`, hoặc bản ghi âm của một khách truy cập ẩn danh trên trang được host hoặc widget; prompt | Provider mà một bản ghi âm được phân giải tới - cặp riêng của bot, ghi đè của agent, hoặc mặc định của tổ chức, mà bot thừa hưởng trừ khi bị tắt - được gửi bằng khóa vault nêu bên cạnh cặp đó - một khóa API cho `groq`, `mistral` hoặc `openai`, hiển thị với tổ chức ở cấp tổ chức và trên bot; với đọc chính tả trong `/chat`, còn cần engine của tổ chức được đặt là `server`, và với một trang hoặc widget là `dictation: server` của riêng nó. Một hồ sơ cho `google` hoặc `openai` đối với hình ảnh. Âm thanh đọc chính tả không được lưu ở đây. Với `browser` trên một trang hoặc widget, trình duyệt của khách truy cập gửi âm thanh tới nhà cung cấp của nó và không phần nào đi qua bản triển khai này | Của provider, hoặc máy chủ của chính bạn đối với hình ảnh; với `browser`, của nhà cung cấp trình duyệt |
| Một provider thoại thời gian thực | Trong một [cuộc gọi thoại](voice.md): âm thanh của người gọi, chỉ dẫn và định nghĩa công cụ của agent, kết quả công cụ, và các lượt trước của cuộc trò chuyện dưới dạng văn bản khi cuộc gọi bắt đầu hoặc kết nối lại | Mục Thoại của agent: `provider`, `model` (hoặc một deployment Azure) và khóa vault `secret_id`, đã xuất bản; không có mục Thoại thì agent không nhận cuộc gọi. Qua WebRTC (OpenAI), âm thanh đi trực tiếp giữa trình duyệt và provider; qua relay (Azure, Gemini, xAI), nó đi qua bản triển khai này mà không được lưu. Không có âm thanh nào được giữ ở đây, và phiên chỉ giữ bản ghi lời | Của provider |
| Chuyển văn bản thành giọng nói | Văn bản cần đọc, và mọi chỉ dẫn về cách đọc | `provider` của capability `text_to_speech`: `openai`, `elevenlabs` hoặc `google`, với khóa của lần gắn | Của provider |
| Tạo video | Prompt, và hình ảnh khởi đầu nếu có | `provider` của capability `video_generation`: `google`, `byteplus`, `xai` hoặc `alibaba`, với khóa của lần gắn. `google` lưu lượt tương tác (`store: true`), vì Gemini chỉ trả một đoạn video theo địa chỉ từ một lượt đã lưu; ba provider còn lại không được yêu cầu lưu | Của provider |
| Slack, Teams, Telegram, Mattermost | Câu trả lời của agent; địa chỉ email của một thành viên mới, để tìm họ cho một [lời chào mừng](channels.md#a-welcome-for-a-new-member) trên Slack, Mattermost hoặc Teams | Một hàng `channel_bots` với token của nó trong vault | Nhà cung cấp nền tảng nhắn tin vốn đã giữ cuộc trò chuyện |
| Đăng nhập bằng Google | Không có gì đi ra; Google trả về email, tên, ảnh và id tài khoản | `GOOGLE_CLIENT_ID` | Của Google |
| SMTP relay của bạn | Các thư nêu ở trên, và nội dung của bước [`email.send`](reference/workflow-nodes.md#email-send) trong một quy trình, tới các địa chỉ mà builder của nó đã chọn | `SMTP_HOST`, `SMTP_TLS` | Của bạn, rồi của từng người nhận |

Các connector đồng bộ chạy theo chiều ngược lại: một nguồn Google Drive hoặc S3 kéo tài liệu
**vào**, được xác thực bằng một bí mật `connector`, và từ đó trở đi tài liệu là bản sao
của bản triển khai và tuân theo các quy tắc ở trên. Những ai có thể đọc
những gì một nguồn đã nạp là
[một quyết định do hàng nguồn đưa ra](file-processing.md#who-ends-up-able-to-read-what-a-source-ingested).

## Dữ liệu bảng hiển thị trên một trang { #table-data-on-a-page }

Một [trang](artifacts.md#live-data) đã xuất bản có thể hiển thị các bản ghi từ một bảng, và
những bản ghi đó có thể là dữ liệu cá nhân. Đây là **một luồng bên trong bản triển khai, từ
chủ sở hữu trang tới mọi người có thể mở trang** - không phải một đích đến bên ngoài - nhưng
nó bỏ qua kiểm soát truy cập riêng của bảng, nên được liệt kê ở đây.

- **Cái gì đi qua.** Chỉ các cột mà một truy vấn trang nêu tên, và các hàng mà bộ lọc của nó
  chọn, tối đa 1.000 cho mỗi lần gắn. Một bộ lọc có thể dùng một cột mà trang không hiển thị, và
  chủ sở hữu được cho biết đó là cột nào. Công thức, tra cứu, tổng hợp và nhãn liên kết cũng mang
  dữ liệu từ các bảng được liên kết, và sự đồng ý nêu tên các bảng đó.
- **Theo thẩm quyền của ai.** Của chủ sở hữu trang. Mọi người xem đều được phục vụ cùng các bản ghi,
  bất kể quyền truy cập riêng của họ vào bảng. Dữ liệu chỉ rời khỏi bảng khi chủ sở hữu đã
  xác nhận, sau khi đọc các truy vấn được diễn giải bằng lời và ai có thể mở trang bây giờ
  và về sau (các vai trò mở được mọi trang, chế độ hiển thị, người và phòng ban). Dữ
  liệu được đọc lại ở mỗi lần tải và không bao giờ được lưu trong trang. Các lần đọc cho thành viên
  không được cache; các lần đọc cho trang công khai thì có, như mô tả bên dưới.
- **Cái gì được lưu về nó.** Theo từng phiên bản trang: ai đã xuất bản, một dấu vân tay của các
  truy vấn, chủ sở hữu có đồng ý hay không, khi nào và dưới tư cách thành viên nào. Yêu cầu chia sẻ giữ
  người yêu cầu, loại, một ghi chú tùy chọn, quyết định và ai đưa ra quyết định. Nhật ký kiểm toán
  ghi lại đồng ý, rút lại đồng ý, đồng ý tự động, các quyền cấp `edit_data`, thay đổi quyền sở hữu và
  các yêu cầu, kèm văn bản mà một người đã xác nhận.
- **Cái gì không bao giờ được ghi log.** Giá trị bản ghi, giá trị bộ lọc và địa chỉ nội dung của một
  trang được phục vụ kèm dữ liệu. Các mục kiểm toán và thông báo nêu tên trang và
  người, không bao giờ nêu một hàng.
- **Cái gì không tới được nó.** Sự đồng ý của một thành viên đã bị xóa hết hiệu lực cùng tư cách thành viên của họ,
  và một trang có chủ sở hữu đã rời đi sẽ không phục vụ dữ liệu cho tới khi một chủ sở hữu khác xác nhận.

### Tới những người không có tài khoản { #table-data-on-a-public-page }

Đây là luồng duy nhất ở đây **rời khỏi vòng những người có tài khoản**. [Liên kết
công khai và các embed](artifacts.md#live-data-on-a-public-link) của một trang có thể ghi
cùng các bản ghi đó vào trang cho bất kỳ ai mở địa chỉ, và cho mọi trang web
nhúng nó, mà không cần đăng nhập. Hai quyết định mở ra luồng này, và bản triển khai nào không muốn
luồng này thì để quyết định thứ nhất ở trạng thái tắt.

- **Mặc định tắt, trên toàn tổ chức.** `public_live_data` là một công tắc mà chỉ Chủ sở hữu hoặc
  Quản trị viên được thay đổi, dưới danh nghĩa chính họ. Khi tắt, không trang nào hiển thị dữ liệu qua liên kết hay trong embed, bất kể
  chủ sở hữu của nó đã xác nhận gì.
- **Sau đó theo từng trang.** Chủ sở hữu trang, hoặc một Chủ sở hữu hay Quản trị viên thay mặt họ, xác nhận sau một
  màn hình nêu tên các bảng và cột và cho biết ai có thể đọc chúng - bất kỳ ai có
  liên kết, mật khẩu và thời hạn hết hạn của liên kết, từng trang web nhúng. Sự đồng ý gắn với các truy vấn
  trang và với nhóm người xem đó. Thêm một trang web, gỡ mật khẩu, tắt liên kết,
  lưu trữ trang, một chủ sở hữu mới và việc một thành viên rút lại đồng ý đều xóa bỏ nó.
- **Cái gì được lưu.** Trên trang: dấu vân tay của các truy vấn mà sự đồng ý được cấp cho, ai đã
  xác nhận, tư cách thành viên của chủ sở hữu và thời điểm. Hàng tổ chức giữ công tắc.
  Nhật ký kiểm toán ghi lại `organization.public_live_data_changed`,
  `artifact.public_data_consented`, `artifact.public_data_withdrawn` và
  `artifact.public_data_voided` kèm tên bảng và cột, các trang web nhúng, có đặt
  mật khẩu hay không, lý do - không bao giờ có một hàng, một giá trị hay một khách truy cập.
- **Bộ nhớ đệm.** Các bản ghi của một lần gắn được giữ 30 giây trong bộ nhớ của tiến trình
  API, để một trang đông người xem không đọc bảng của nó một lần cho mỗi khách truy cập. Chúng **không bao giờ
  được ghi vào Redis**, cơ sở dữ liệu hay một tệp, bộ nhớ bị giới hạn theo byte
  (`ARTIFACT_PUBLIC_DATA_CACHE_BYTES`) và mất đi khi tiến trình dừng. Mọi cổng kiểm soát truy cập đều chạy
  trước khi bộ nhớ đệm được đọc, nên tắt công tắc hoặc xoay vòng liên kết sẽ chấm dứt luồng
  ở lần tải tiếp theo; những gì khách truy cập đã tải thì vẫn ở lại trong trình duyệt của họ.
- **Cái gì không bao giờ được ghi log.** Giá trị bản ghi, giá trị bộ lọc, khóa của liên kết và địa chỉ
  nội dung của một trang được tải kèm dữ liệu đều được giữ ngoài log, trace và mục kiểm toán.
  Không khách truy cập nào được ghi lại: liên kết đếm số lần mở, không đếm người. Chỉ có khóa giới hạn tốc độ giữ IP của khách truy cập, trong Redis, trong vài phút.
- **Không ai được cho biết lý do.** Một khách truy cập có lần tải không qua được một cổng kiểm soát sẽ thấy trang mà không có
  dữ liệu và không có lý do, để trang không tiết lộ một bảng chứa gì hay vì sao nó bị ẩn.
- **Trang web nhúng trang thấy được gì.** Trang web nhúng đặt trang vào một khung; trang
  chạy trong một origin mờ (opaque origin) không có mạng, nên trang web đó không thể đọc các bản ghi ra khỏi
  khung, nhưng bất kỳ ai mở trang web đó đều đọc được chúng.

Bản ghi hiển thị cho bất kỳ ai có liên kết đều có thể bị sao chép bởi bất kỳ ai nhìn thấy chúng. Chỉ gắn một trang
công khai với những cột vốn được dự định là công khai.

Bản triển khai nào phải giữ các hàng của một bảng khỏi một số thành viên của mình thì không nên gắn
vào bảng đó một trang mà những thành viên đó có thể mở; màn hình xác nhận nêu tên họ là ai.

## Các biện pháp kiểm soát, và nơi mỗi biện pháp được chứng minh { #controls-and-where-each-is-proved }

Mỗi hàng nêu tên cơ chế trong mã và test hoặc trang cố định nó, hoặc
issue sẽ làm việc đó. Một hàng có cột cuối là một issue là một lỗ hổng, và được nói rõ
là như vậy.

| Biện pháp kiểm soát | Cơ chế | Được chứng minh bởi |
| --- | --- | --- |
| Cô lập tenant | `organization_id` trên mọi bảng do tổ chức sở hữu, được phân giải từ `X-Organization-Id` thành một tư cách thành viên ở mọi yêu cầu; các hàng con chỉ được tiếp cận qua bước kiểm tra của hàng cha | `tests/integration/test_conversation_tenant_isolation.py` và các test cùng nhóm; [Quyền](permissions.md) |
| Truy cập một hàng | Ba lớp: quản trị viên bản triển khai, vai trò trong tổ chức, quyền cấp theo từng tài nguyên qua `resolve_access`. Một điều khiển mà bên gọi không được dùng thì không được hiển thị | Các test từ chối trong `tests/api/`; [Quyền](permissions.md#how-the-layers-combine) |
| Đọc cuộc trò chuyện của người khác | Chủ sở hữu, một lượt chia sẻ tường minh, hoặc quản trị viên ứng dụng của bản triển khai - không bao giờ là một vai trò trong tổ chức. Cuộc trò chuyện của một dự án chỉ được đọc qua dự án: bất kỳ ai được phép xem dự án, kể cả người khởi tạo, và không ai cả khi họ không còn được phép. Cuộc trò chuyện có bước kiểm tra riêng, `ConversationService._may_read`, thay vì công thức quyền cấp | `admin_conversations.py` yêu cầu `is_app_admin`; `tests/integration/test_conversation_tenant_isolation.py` |
| Thông tin xác thực khi lưu trữ | Mã hóa phong bì theo từng tổ chức, khóa chủ có phiên bản, xoay vòng khóa có chạy thử | [Bí mật](secrets.md#what-never-happens), bốn bảo đảm được cố định bằng test |
| Nội dung khi lưu trữ | **Không được ứng dụng mã hóa.** Dữ liệu Postgres, `media_data` và thư mục gốc workspace của sandbox dựa vào mã hóa ổ đĩa hoặc volume do bạn cung cấp. Tệp tải lên và tệp trò chuyện là ngoại lệ khi `FILE_STORAGE_BACKEND=s3` và `FILE_STORAGE_S3_ENCRYPTION` là `sse-s3` (mặc định) hoặc `sse-kms` dưới một khóa bạn nắm giữ: khi đó mỗi lần ghi đều yêu cầu kho lưu mã hóa chúng. Chế độ thứ ba của nó, `none`, không gửi header mã hóa nào và tồn tại cho kho lưu tương thích S3 không có KMS | Do người vận hành kiểm soát. [Cấu hình](configuration.md#uploaded-files-at-rest); `agenticos cmd doctor` in ra backend mà một bản triển khai đang chạy sử dụng |
| Khi truyền, chiều vào | HTTPS tại proxy của bạn; `Strict-Transport-Security` khi `ENVIRONMENT=production`; cookie phiên `httpOnly`, và `secure` theo scheme của yêu cầu khi đăng nhập và làm mới. Route đổi mật khẩu chỉ đặt `secure` trong bản build production | [Triển khai](deploy.md#choose-a-reverse-proxy); `frontend/src/app/api/auth/login/route.ts` |
| Khi truyền, tới các kho lưu | `POSTGRES_SSLMODE` và `REDIS_SSL`; `agenticos cmd doctor` báo kết nối nó đã tạo có được mã hóa hay không | [Kết nối được mã hóa](configuration.md#encrypted-connections-tls); `tests/integration/test_store_tls.py` |
| Khi truyền, tới provider | HTTPS tới mọi endpoint trong danh mục. Một `base_url` tùy chỉnh bị từ chối nếu không có máy chủ hoặc có thông tin xác thực trong đó, nhưng **`http://` được chấp nhận**, cho một Ollama hoặc một gateway trên mạng riêng của bản triển khai; một hồ sơ HTTP thuần trỏ ra ngoài mạng đó sẽ gửi prompt và khóa ở dạng rõ. Mục 4 của danh sách kiểm tra liệt kê mọi hồ sơ như vậy | `refused_field("base_url", ...)` trong dịch vụ hồ sơ model; người vận hành kiểm soát scheme |
| Bí mật trong phản hồi, log, kiểm toán, bản xuất | Không endpoint nào trả về dạng rõ; `SecretStr` ở mọi nơi; spec tham chiếu bí mật theo id | [Bí mật](secrets.md#what-never-happens) |
| Dữ liệu cá nhân trong log | `app/core/logging.py` che địa chỉ email, JWT, khóa API, bearer token, token tương tác Discord, phần truy vấn của URL tệp đính kèm Discord đã ký, các cặp `password=` và đoạn bí mật của một địa chỉ - khóa liên kết hoặc token nội dung của một artifact, token của một cuộc trò chuyện được chia sẻ, của một biểu mẫu quy trình, của một lần test webhook, của một liên kết kênh hoặc của một lời mời, hoặc token tiếp tục của một run quy trình - và giá trị của tham số truy vấn chứa thông tin xác thực - `visitor` và `token` của socket widget agent, `code`, `state` và `invitation_handle` của một lần đăng nhập, và `token` của một liên kết gửi qua email - khỏi mọi bản ghi log, cả API lẫn worker, kể cả access log của uvicorn và các dòng WebSocket. Các đoạn và giá trị tương tự cũng được che trong span Logfire và các tham số endpoint mà chúng mang, trước khi một span được sao chép hoặc in ra. Một lệnh gọi Discord được xác thực bằng token tương tác, vốn đi trong URL của nó, không được trace. Cấu hình Traefik và Nginx đi kèm để đường dẫn, chuỗi truy vấn và `Referer` ra ngoài access log của proxy | `tests/test_logging.py`, `tests/test_discord_adapter.py` (trace tương tác), `tests/test_logfire_redaction.py`; worker cài đặt nó trong `app/worker/__main__.py`, và mỗi tiến trình con nạp tài liệu trong `app/worker/child.py` (#440); [Triển khai](deploy.md#choose-a-reverse-proxy) |
| Dữ liệu cá nhân đi tới model | Capability `guardrails` che IBAN, số thẻ, số an sinh xã hội Mỹ, số điện thoại và địa chỉ email khỏi prompt, câu trả lời, kết quả công cụ và tham số công cụ khi được cấu hình | [Capability](reference/capabilities.md); các test của nó trong `tests/` |
| Dữ liệu cá nhân trong một cột lỗi | `rag_documents.error_message` và các cột tương tự ghi lại giai đoạn và loại lỗi, không bao giờ ghi văn bản của khách hàng | `app/services/rag/failures.py` (#423) |
| Trách nhiệm giải trình | Mục kiểm toán dùng chung giao dịch của hành động và thất bại theo hướng đóng (fail closed); mạo danh nêu tên cả hai người; xuất hàng loạt được ghi lại | [Quản trị](governance.md#audit) |
| Xuất nhật ký kiểm toán | `GET /audit/export`, CSV hoặc JSONL theo một khoảng thời gian, chặn bởi `audit:read` và được ghi vào chính nhật ký | [Quản trị](governance.md#audit) (#1422) |
| Bằng chứng giả mạo trên nhật ký | Mọi mục đều nối vào một chuỗi hash theo từng tổ chức, và mỗi chuỗi mang một điểm kiểm tra tại mức cao nhất của nó, nên một mục bị viết lại, một phần đuôi bị cắt và một chuỗi bị xóa đều có thể phát hiện. `agenticos cmd audit-verify` duyệt qua chúng và thoát với mã khác 0 khi có chỗ đứt | [Quản trị](governance.md#audit) (#1622, #1648). Phát hiện, không phải ngăn chặn: bất kỳ ai nắm thông tin xác thực riêng của cơ sở dữ liệu đều có thể giả mạo lại một chuỗi hoặc gỡ trigger của điểm kiểm tra |
| Trace | `observability.content` theo từng agent: `full` ghi lại mọi thứ, `none` chỉ ghi thời gian, token, chi phí và tên công cụ, và một agent chuyên trách của agent đó thừa hưởng thiết lập này | [Môi trường](environments.md) (#1413); phương án trung gian `redacted` đã bị quyết định loại bỏ, [#1616](https://github.com/vstorm-co/agenticos/issues/1616) |
| Lưu giữ theo lịch | Theo từng tổ chức và từng nhóm - cuộc trò chuyện và tệp của chúng, run và manifest, workspace, bộ nhớ agent, tài liệu tải lên và kiểm toán - trong phạm vi mặc định, mức trần và mức sàn kiểm toán của toàn bản triển khai. Một đợt dọn hằng ngày xóa cứng và ghi lại số lượng, không bao giờ ghi nội dung. Receipt, các hàng outbox đã gửi và history của Virtual Tables được dọn trong cùng lượt chạy, theo các khoảng thời gian chung của bản triển khai thay vì theo từng tổ chức. Bản sao lưu và bất cứ thứ gì đã được gửi tới một bộ thu thập bên ngoài nằm ngoài phạm vi này. `notifications` không thuộc các nhóm đó: nó được dọn theo lịch cố định riêng, một hàng _đã đọc_ sau 90 ngày và mọi hàng sau một năm bất kể trạng thái - bản thân `announcements` được loại trừ, để những gì đã gửi vẫn có thể trả lời được từ nhật ký kiểm toán sau khi các lượt chuyển phát của nó hết hạn. Media được tạo cũng tách riêng, theo `GENERATED_MEDIA_RETENTION_DAYS`. | [Lưu giữ](governance.md#retention); `test_retention.py`, `tests/integration/test_retention_sweep.py`; đợt dọn thông báo là `tests/integration/test_notification_retention.py` (#1598, Quyết định 8); `test_generated_media.py`, `tests/integration/test_generated_media.py` |
| Xóa dữ liệu của một người | Xóa tài khoản sẽ xử lý những gì có thể chặn việc xóa, gỡ liên kết dữ liệu byte của tệp đính kèm sau khi commit, và dọn sạch những gì không cơ chế xóa dây chuyền nào chạm tới - các ghi chú agent đã viết về họ, danh tính trên các nền tảng của họ, các workspace theo phạm vi người dùng của họ. Xóa bộ nhớ cũng là một lệnh gọi riêng | [Việc xóa chạm tới đâu](#what-deletion-reaches) cho những gì được cố ý giữ lại; `test_personal_data.py` |
| Truy cập dữ liệu của chính mình | Một người đọc những gì mọi agent ở đây đã ghi lại về họ tại Cài đặt → Bộ nhớ, và có thể ẩn, khôi phục hoặc xóa một ghi chú. Đọc kho của _người khác_ là việc riêng của quản trị viên bản triển khai - không phải một vai trò trong tổ chức - và được kiểm toán với người thực hiện, tenant, chủ thể và một lý do, không bao giờ kèm nội dung | [Đọc và xóa](reference/capabilities.md#reading-it-and-erasing-it); `test_memory_self_service.py`. Mọi thứ khác được lưu giữ về họ được trả về từ `GET /me/data/export`, có giới hạn và được kiểm toán (#1421) |
| Danh tính doanh nghiệp | Đăng nhập Google, mật khẩu, OIDC chung với provider bạn đang vận hành - được cấu hình bằng cơ chế discovery chỉ từ `OIDC_ISSUER` - và thư mục của chính bạn qua LDAP hoặc Kerberos. Địa chỉ, tên hiển thị và định danh ổn định từ thư mục được giữ trên tài khoản; các nhóm của nó được đọc ở mỗi lần đăng nhập và không được lưu, chỉ lưu các tư cách thành viên mà ánh xạ của các tổ chức tạo ra từ chúng. Không có SAML hay SCIM | [Đăng nhập bằng thư mục và nhóm](directory.md); `OIDC_ISSUER`, `LDAP_URL` |
| Ma trận kiểm soát mà một đợt rà soát bảo mật đọc | [Bảo mật](security.md#controls-matrix) ánh xạ từng biện pháp kiểm soát tới cơ chế của nó và test giữ nó, đặt trong khung HIPAA §164.312 và SOC 2 CC6–CC8; trang này và [Triển khai rộng](rollout.md#what-your-security-review-will-ask) là phần còn lại | [Bảo mật](security.md) (#1412) |
| Bề mặt công khai | Khóa khách truy cập của một trang được host là ngẫu nhiên, không bao giờ suy ra từ người đó; việc tiếp nhận và tải lên bị giới hạn tốc độ theo địa chỉ, địa chỉ được giữ trong một khóa Redis trong suốt cửa sổ và không ở đâu khác | [Kênh](channels.md#a-hosted-page) |
| Thông báo pháp lý | URL Điều khoản và Quyền riêng tư của chính bản triển khai thay thế các trang có sẵn | [Bản triển khai](deployment.md#identity) |

### Trace { #traces }

`instrument_pydantic_ai()` chạy với thiết lập mặc định của thư viện, nên một span chứa
tin nhắn của người dùng, câu trả lời của model và mọi tham số cùng kết quả công cụ. Khi
`LOGFIRE_TOKEN` không được đặt, không có token `observability` trên spec nào và không có
`logfire_token_secret_id` trên môi trường nào, thì không có gì được gửi đi và trace id
vẫn được ghi lại ở cục bộ. Bản triển khai nào cần trace mà không có nội dung thì đặt
`observability.content` của agent thành `none`, thiết lập này ghi lại thời gian, token, chi phí và tên
công cụ và không có văn bản tin nhắn, và một agent chuyên trách của agent đó thừa hưởng nó, dù
tác giả viết agent chuyên trách đó trực tiếp hay model của run tự tạo ra nó.

Không có chế độ thứ ba nằm giữa hai chế độ này. Một bản xuất được bộ lọc PII làm sạch là một
bảo đảm không ai có thể kiểm toán - chỉ cần một định danh bị bộ lọc bỏ sót là nó đã rời đi, và
người vận hành tin rằng nó chưa rời đi - nên lựa chọn được cố ý đặt là toàn bộ nội dung hoặc
không gì cả ([#1616](https://github.com/vstorm-co/agenticos/issues/1616)).

### Việc xóa chạm tới đâu { #what-deletion-reaches }

Xóa là việc sản phẩm làm hôm nay khi có người yêu cầu; lưu giữ theo lịch
là [#1420](https://github.com/vstorm-co/agenticos/issues/1420).

| Hành động | Gỡ bỏ | Để lại |
| --- | --- | --- |
| `DELETE /conversations/{id}` (chủ sở hữu) | Cuộc trò chuyện, các tin nhắn, lệnh gọi công cụ, xếp hạng, lượt chia sẻ, các hàng `chat_files` và các lượt tìm kiếm tri thức được thực hiện trong đó, theo cơ chế xóa dây chuyền - trong đó có bản ghi lời của một cuộc gọi thoại, vì các lượt của nó là tin nhắn; dữ liệu byte của tệp đính kèm dưới `MEDIA_DIR`, được thu thập trước khi xóa và gỡ liên kết sau khi commit; các đối tượng media đã được chuyển ra ngoài của luồng, theo tiền tố; một workspace container qua `purge_for_conversation`; các bản nháp dataset được tạo lấy từ nó mà vẫn đang chờ quyết định. Hình ảnh, giọng nói và video được tạo trong các cuộc trò chuyện này bị xóa cùng các hàng của chúng; một job được xếp hàng trong cùng giao dịch sẽ gỡ các tệp của chúng. | Các hàng run và manifest có nêu cuộc trò chuyện vẫn giữ bản sao prompt; một hàng `voice_calls` giữ thời gian và chi phí của nó, còn liên kết tới cuộc trò chuyện bị xóa trống. Các case dataset được sao chép từ nó giữ văn bản của chúng, với mọi liên kết ngược tới cuộc trò chuyện, run và tin nhắn của nó bị xóa trống - văn bản đó vẫn có thể chứa dữ liệu cá nhân do ai đó viết, và mất đi khi người đó bị xóa. Các kết quả đánh giá đã tạo từ các case đó giữ những câu trả lời và lệnh gọi chúng đã ghi. Các bản fork tạo từ nó giữ các tin nhắn và lệnh gọi công cụ đã sao chép, với liên kết tới nó bị xóa trống, và hình ảnh được tạo trong đó ngừng tải được; thời hạn lưu giữ của một bản fork tính từ lúc nó được tạo |
| `DELETE /projects/{id}` (`projects:edit`) | Container của dự án và mọi tệp trong đó; các cuộc trò chuyện có tài khoản người khởi tạo đã không còn, vốn chỉ dự án còn tiếp cận được, cùng những gì việc xóa một cuộc trò chuyện gỡ bỏ; các bản nháp dataset được tạo lấy từ các cuộc trò chuyện đó mà vẫn đang chờ quyết định | Các cuộc trò chuyện khác của nó, được giữ lại như cuộc trò chuyện thông thường bên ngoài mọi dự án. Các case dataset được sao chép từ một cuộc trò chuyện mà nó đã gỡ giữ văn bản của chúng, với mọi liên kết ngược tới cuộc trò chuyện, run và tin nhắn của nó bị xóa trống |
| `DELETE /memory/person/{user_id}` (chính người đó, hoặc `members:manage`) | Mọi hàng `agent_memory_files` gắn với người đó trên các agent của tổ chức, mọi phát biểu đã ghi trong phạm vi của người đó, và các bản sao được chia sẻ ra từ các phát biểu đó; văn bản cuộc trò chuyện, dữ kiện, ghi chú và yêu cầu trong manifest của các run bảo trì bộ nhớ và bản tin hằng ngày được thực hiện cho người đó. Một run bắt đầu trước khi xóa, kể cả run đang chờ phê duyệt, hoặc trong lúc việc xóa vẫn đang commit, sẽ không ghi thêm gì vào bộ nhớ của người đó, và một bản tin hằng ngày về sau chỉ đọc các yêu cầu được đưa ra sau thời điểm đó. Cơ chế bảo vệ theo thứ tự commit cũng hoạt động mà không cần truy cập dữ liệu điều khiển của PostgreSQL. Sau khi cơ sở dữ liệu khởi động lại hoặc được khôi phục, hãy bắt đầu một run mới trước khi ghi bộ nhớ; các snapshot cũ hơn không thể cho phép ghi. Các run có trước khi việc ghi snapshot được áp dụng sẽ bị chặn sau bất kỳ lần xóa liên quan nào. Nó cũng gỡ các tin nhắn đầu tiên và các đề xuất mà bản tin hằng ngày đã viết cho người đó trong tổ chức; các phát hiện của một mục theo dõi vẫn còn | Các ghi chú gắn với một nhóm trò chuyện mà người đó đã nói trong đó |
| `DELETE /users/{id}` | Tài khoản, các phiên của nó, tổ chức cá nhân và các bộ tài liệu cá nhân cùng bảng vector và tệp của chúng, bằng quy trình dỡ bỏ tường minh; các cuộc trò chuyện bên ngoài mọi dự án và tệp trò chuyện theo cơ chế xóa dây chuyền; dữ liệu byte của chúng, được gỡ liên kết sau khi commit; và những gì không cơ chế xóa dây chuyền nào chạm tới - các ghi chú và phát biểu mà agent đã ghi về họ (`owner_key` là một chuỗi, không phải khóa ngoại) và văn bản cuộc trò chuyện, dữ kiện, ghi chú và yêu cầu trong manifest của các run bảo trì bộ nhớ và bản tin hằng ngày được thực hiện cho họ, danh tính trên các nền tảng của họ, các workspace theo phạm vi người dùng của họ, các lượt tìm kiếm tri thức của mọi run họ đã khởi động, kể cả trong cuộc trò chuyện dự án, bản sao câu trả lời mà một điểm đánh giá giữ lại từ một run của họ, các bản nháp dataset được tạo lấy từ những câu hỏi họ đã gõ, từ cuộc trò chuyện hoặc run của họ mà vẫn đang chờ quyết định; văn bản của các case dataset có câu hỏi do họ hỏi, trong mọi phiên bản, được tìm thấy cả sau khi cuộc trò chuyện không còn, cùng các câu trả lời và lệnh gọi mà các run đánh giá đã ghi cho các case đó, các tin nhắn trong manifest của run agent và run giám khảo đã trả lời chúng và tham số của các lệnh gọi mà các run đó đã giữ lại; các lượt của họ trong lịch sử trước đó của case của người khác, cùng câu trả lời của agent cho các lượt đó; các bình luận của họ được giữ làm ghi chú của một case; các trích dẫn của trợ lý soạn thảo về họ; và bản nháp của các chủ đề lỗ hổng tri thức chứa các lượt tìm kiếm của họ Hình ảnh, giọng nói và video được tạo trong các cuộc trò chuyện này bị xóa cùng các hàng của chúng; một job được xếp hàng trong cùng giao dịch sẽ gỡ các tệp của chúng. | Các mục kiểm toán nêu id người thực hiện và, với một số hành động, email - được cố ý giữ lại, vì một mục bị gỡ người thực hiện còn tệ hơn một mục nêu tên một tài khoản đã bị xóa. Tin nhắn trong các cuộc trò chuyện do người khác sở hữu, và các cuộc trò chuyện dự án họ đã khởi tạo, được giữ lại cho nhóm mà không có người khởi tạo; các lượt của họ ở đó được hiển thị như của một cựu thành viên. Các case dataset được sao chép từ cuộc trò chuyện hoặc run của họ, được giữ lại với dấu "đã ẩn danh hóa sau khi xóa" và mọi liên kết ngược tới họ bị xóa trống, để người quản lý dataset có thể viết lại hoặc gỡ chúng; một run đánh giá bỏ qua chúng cho tới lúc đó. Một case được viết trước khi case bắt đầu ghi lại ai đã hỏi, mà cuộc trò chuyện của nó đã bị xóa trước thời điểm đó, vẫn giữ văn bản của nó. Một case từ run của người khác mà họ chỉ xếp hạng thì giữ câu hỏi và câu trả lời của nó Media được tạo không có cuộc trò chuyện thì không được liên kết với người đó và hết hạn sau bảy ngày. |
| Xóa một tài liệu hoặc một bộ tài liệu | Các hàng, bảng vector (hoặc chỉ các đoạn của bộ tài liệu, trong khi một bộ tài liệu khác hoặc các đoạn không thuộc bộ tài liệu nào vẫn giữ bảng) và tệp đã lưu, qua một luồng bền vững sau khi commit; bản sao phân tích dưới `_rag_tmp`, khi tài liệu bị xóa hoặc khi job nạp của nó chạy lần tiếp theo, và nếu không thì bởi đợt dọn hằng giờ khi bản sao đã được một giờ - trong vòng khoảng hai giờ sau khi tải lên. Một bản sao được giữ trong khi tài liệu của nó vẫn đang xử lý | Không có gì, khi luồng đã chạy xong, ngoại trừ các đoạn cũ không ghi bộ tài liệu nào, có thể ở lại cho tới khi bảng bị xóa trong khi một bộ tài liệu khác hoặc nội dung của người vận hành vẫn giữ nó; số liệu đếm trong `sync_logs` vẫn còn |
| Xóa một tổ chức | Mọi thứ thuộc phạm vi của nó, với cùng quy trình dỡ bỏ trì hoãn - media được tạo của nó theo tiền tố, kể cả các tệp được ghi trước khi chúng được ghi nhận | Các bộ tài liệu cá nhân chỉ đơn thuần mang id đó |

Tin nhắn trên kênh chỉ lưu văn bản của người gửi. Nhãn tác giả được phân giải từ danh tính kênh ngay trước khi gửi tới model, bên ngoài chỉ dẫn hệ thống. Giao diện và các thao tác sao chép, ghim và lối tắt nhận nội dung thuần. Lịch sử đã lưu và các run đang tạm dừng giữ các tham chiếu danh tính mờ, và manifest bỏ qua các phần tham chiếu kênh được chèn vào. Xóa một tài khoản sẽ gỡ các danh tính kênh của nó, nên các yêu cầu về sau không thể phân giải nhãn nền tảng của người đó; nội dung tin nhắn dùng chung vẫn còn.

Không thứ nào trong số này chạm tới bản sao lưu. Một lần khôi phục sẽ mang trở lại những gì đã bị xóa, nên
thời hạn hết hạn của bản sao lưu là một phần của chính sách lưu giữ và được ghi lại cùng với nó.

## Những gì một bản triển khai phải quyết định và có được { #what-a-deployment-has-to-decide-and-obtain }

Phần mềm không thể cung cấp bất kỳ thứ nào trong số này. Mỗi thứ là bằng chứng mà đợt rà soát sẽ
yêu cầu, khác với năng lực kỹ thuật giúp nó khả thi.

- **Một thỏa thuận xử lý dữ liệu với từng bên xử lý phụ được cấu hình** - mọi
  provider mà một hàng `model_profiles` hoặc `organization_secrets` nêu tên, provider
  embedding, LlamaCloud nếu một bộ tài liệu dùng nó, nhà cung cấp tìm kiếm mà `method` của một
  agent nêu tên, Logfire, SMTP relay và Google nếu
  đăng nhập bằng Google được bật.
- **Một tuyên bố về vị trí dữ liệu cho từng provider**, khớp với `base_url` mà mỗi
  hồ sơ thực sự dùng. Một provider có endpoint ở EU chỉ nằm ở EU nếu
  hồ sơ nói như vậy.
- **Một cam kết loại trừ khỏi huấn luyện cho từng provider**: cài đặt tài khoản hoặc điều khoản hợp đồng
  theo đó dữ liệu API không được dùng để huấn luyện. Lập trường của chính nền tảng
  chỉ là một câu - nó không huấn luyện gì cả - và phần còn lại là của họ.
- **Một thỏa thuận xử lý dữ liệu với Vstorm**, chỉ khi Vstorm vận hành
  bản triển khai.
- **Một lịch lưu giữ** cho cuộc trò chuyện, tệp, bộ nhớ, tài liệu, run
  và kiểm toán, cùng thời hạn hết hạn bản sao lưu bên cạnh. Cho tới khi
  [#1420](https://github.com/vstorm-co/agenticos/issues/1420) thực thi một lịch như vậy,
  lưu giữ là việc xóa thủ công.
- **Mã hóa ổ đĩa hoặc volume** trên máy chủ cơ sở dữ liệu, volume media và
  máy chủ sandbox, vì ứng dụng không tự mã hóa nội dung - và một
  quy tắc kiểm soát chiều ra trên máy chủ sandbox nếu agent được phép chạy lệnh.
- **Các trang pháp lý** mà bản triển khai liên kết tới, và ai trả lời một yêu cầu truy cập hoặc
  xóa dữ liệu. Cơ chế có ở đây - `GET /me/data/export` và xóa
  tài khoản - nhưng ai nhận yêu cầu và trong thời hạn bao lâu là điều
  bên kiểm soát dữ liệu phải tuyên bố.

## Kiểm chứng một bản triển khai { #verifying-one-deployment }

Các bước kiểm tra có thể lặp lại, chạy từ máy chủ, trên bản triển khai đang chạy. Mỗi bước in ra
các dữ kiện mà đợt rà soát có thể đính kèm; không bước nào in ra thông tin xác thực hay dữ liệu của một người. Từ
một bản checkout mã nguồn, chạy các lệnh này từ `backend/` với cấu hình
của bản triển khai:

```bash
# 1. Can it run, and are the store connections encrypted? `postgres` reports
#    the TLS state of the connection the doctor itself made.
uv run agenticos cmd doctor

# 2. Every sealed credential still opens under the configured master keys.
uv run agenticos cmd vault-rotate --dry-run

# 3. The audit trail's hash chains and their checkpoints, recomputed. Exits
#    non-zero if any chain has been altered.
uv run agenticos cmd audit-verify

# 4. Everything this deployment actually configured: the settings that decide
#    what leaves, every provider and endpoint an agent can reach, the
#    credentials held by purpose, the collections and who embeds them, the
#    servers on your own network, the MCP servers, trigger portals, sync sources
#    and channel bots, the capabilities that reach an address of their own,
#    where runs are traced and how much content a span carries, how much of each
#    store a retention period would reach, and the files under `MEDIA_DIR` no row
#    points at any more.
uv run agenticos cmd data-protection-report --older-than 365
```

Với bản triển khai Compose, hãy dùng trực tiếp CLI đã cài đặt; image runtime
không có `uv`. Chạy từ thư mục triển khai với cùng các tệp Compose,
tệp môi trường và tùy chọn project như stack đang chạy:

```bash
docker compose exec app agenticos cmd doctor
docker compose exec app agenticos cmd vault-rotate --dry-run
docker compose exec app agenticos cmd audit-verify
docker compose exec app agenticos cmd data-protection-report --older-than 365
```

Mục 4 là mục cần đính kèm. Nó in ra cấu hình và số liệu đếm và không bao giờ in
nội dung: không có văn bản tin nhắn, không có tài liệu, không có giá trị bí mật và không có gợi ý nào về nó, và
một cài đặt chứa thông tin xác thực được báo là đã đặt hoặc chưa đặt thay vì được in ra.
`--older-than` là thời hạn lưu giữ đang được cân nhắc, tính bằng ngày, và
cột cuối cùng của bảng lưu giữ cho biết thời hạn đó lẽ ra đã
gỡ bỏ những gì.

Phần cuối của nó đếm số byte mà không hàng nào còn nêu tên. Xóa một cuộc trò chuyện
hoặc một tài khoản giờ đây gỡ liên kết tệp đính kèm của chúng sau khi commit, nên đường đó không
còn làm tăng con số này; những gì nó vẫn tìm thấy là những thứ có trước các lần xóa đó, cộng với một
lần gỡ liên kết mà một đợt dọn theo kiểu cố gắng tối đa đã không hoàn tất.

Thư mục tạm dùng để phân tích tài liệu được
loại trừ, vì theo thiết kế nó không có hàng; job hằng giờ `sweep-rag-scratch` gỡ một
bản sao mà tài liệu của nó không còn hoặc không còn đang xử lý.

Media được tạo được đếm kể từ khi
`generated_media` ghi lại từng tệp, nên những gì xuất hiện dưới một thư mục `generated_<org>`
phần lớn là tệp được tạo trước khi bảng đó tồn tại, chỉ mất đi
cùng tổ chức của nó. Đó cũng có thể là một tệp mà việc gỡ liên kết thất bại sau khi hàng của nó
đã bị xóa, hoặc một tệp vẫn đang được lưu, trước khi hàng của nó được ghi. Mọi thứ khác được đếm ở đó là dữ liệu byte mà sản phẩm
không còn tìm thấy và không thể xóa. Nó báo một thư mục và một con số thay vì một
tên tệp, vì đường dẫn đã lưu giữ tên mà tệp được tải lên.

Hai phần được đọc từ những gì chạy chứ không phải từ một bảng. **Capability
destinations** liệt kê các capability được gắn vào một agent mà tự tiếp cận một địa chỉ
riêng - `web_research` tìm kiếm qua DuckDuckGo mà không cần thông tin xác thực và
vì thế không có hàng nào ở chỗ khác trong báo cáo - và **Tracing** được đọc từ từng
phiên bản có thể chạy: phiên bản mặc định, và phiên bản mà mỗi
[môi trường](environments.md) có tên cố định, vì một run qua môi trường đó dùng
observability của phiên bản đó thay vì của phiên bản mặc định.

Điều không lệnh nào có thể tạo ra là nửa còn lại của trang này: các thỏa thuận,
vị trí và cam kết loại trừ khỏi huấn luyện của phần trước. Hãy đính kèm chúng bên cạnh
đầu ra.

## Các điều kiện còn mở cho lần triển khai đầu tiên { #open-conditions-for-a-first-rollout }

Được nêu cho bản triển khai mà trang này được viết dựa trên, và đúng với mọi
bản triển khai cho tới khi từng điều kiện được đóng.

**Trong mã nguồn, và vẫn còn đó:**

- Trace mang toàn bộ nội dung trừ khi một agent đặt `observability.content` thành
  `none`. Không có phương án trung gian có lọc và sẽ không có: một bản
  xuất được làm sạch một phần là một bảo đảm không ai có thể kiểm toán
  ([#1616](https://github.com/vstorm-co/agenticos/issues/1616)).
- **Nội dung khi lưu trữ là trách nhiệm của người vận hành.** Nội dung tin nhắn, tài liệu và
  vector của chúng, và workspace sandbox là các cột và tệp ở dạng rõ; vault
  niêm phong thông tin xác thực, không niêm phong nội dung. Tệp tải lên có thể được đưa tới một kho lưu
  tương thích S3 mã hóa chúng phía máy chủ, nhưng cơ sở dữ liệu và volume media
  được bảo vệ bằng mã hóa ổ đĩa hoặc volume, hoặc hoàn toàn không được bảo vệ.

**Đã đóng, và được trả lời ở trên thay vì ở đây:** bằng chứng giả mạo của nhật ký
kiểm toán (#1622, #1648), chế độ nội dung trace theo từng agent và việc agent chuyên trách
thừa hưởng nó (#1413, #1699), trace trong tiến trình chạy một agent được kích hoạt
(#1700), ma trận kiểm soát HIPAA và SOC 2 trong [Bảo mật](security.md#controls-matrix)
(#1412), xóa và xuất dữ liệu của một người (#1421), backend S3 với
mã hóa phía máy chủ (#1423), và đăng nhập OIDC chung (#1419).
Trace không có phương án trung gian có lọc và sẽ không có
([#1616](https://github.com/vstorm-co/agenticos/issues/1616)); `none` là
câu trả lời cho bản triển khai không được phép xuất nội dung.

**Trong bản triển khai, do người vận hành quyết định:** các thỏa thuận, vị trí,
cam kết loại trừ khỏi huấn luyện, lịch lưu giữ, thời hạn hết hạn bản sao lưu, mã hóa ổ đĩa, kiểm soát chiều ra
của sandbox và các trang pháp lý của phần trước. Mỗi thứ là loại bằng chứng mà
`data-protection-report` được cố ý thiết kế để không thể tạo ra.

Một đợt rà soát thấy mọi hàng ở trên hoặc đã đóng hoặc đã được chấp nhận bằng văn bản thì đã có
những gì trang này có thể cung cấp. Phần còn lại là của bản triển khai.

## Chẩn đoán bản triển khai { #deployment-diagnostics }

Bộ thu thập nhận tình trạng cài đặt, các nhóm mức sử dụng ở mức thô, số lỗi được gom nhóm
(một thành phần, một mã lỗi cố định và một con số, không bao giờ là văn bản ngoại lệ) và
sự hiện diện ở tiền cảnh dưới bí danh, mà mỗi trình duyệt hoặc ứng dụng đã đăng nhập gửi trực tiếp tới nó.
Việc báo cáo được bật mặc định, kể cả với các bản nâng cấp dùng
tệp `.env` cũ, và bộ thu thập mặc định là một địa chỉ từ xa,
`https://analytics-agenticos.testapp.ovh`. Xem [cấu hình chẩn đoán](configuration.md#diagnostics)
để biết chính xác các trường, thời hạn lưu giữ, cách trỏ nó tới bộ thu thập của riêng bạn, và cách
tắt nó bằng `DIAGNOSTICS_ENABLED=false`.

## Dữ liệu cầu nối iMessage { #imessage-bridge-data }

Kênh iMessage tùy chọn gửi văn bản tin nhắn và các tệp được đính kèm tường minh qua máy Mac BlueBubbles mà tổ chức đã cấu hình và Apple Messages. Máy Mac và tài khoản Apple của nó là những nơi bổ sung mà bản sao có thể còn lại. AgenticOS lưu các địa chỉ đã liên kết, cuộc trò chuyện trên kênh, run và tệp tải lên theo các quy tắc lưu giữ và xóa hiện có của kênh; xóa chúng ở đây không xóa các bản sao trên máy Mac hay trong Messages. Thông báo riêng tư đòi hỏi một tuyến tường minh; các cuộc trò chuyện nhóm không bao giờ thừa hưởng bộ nhớ hồ sơ riêng tư.

Mật khẩu máy chủ và một thông tin xác thực callback riêng được niêm phong trong vault. HTTP client giữ mật khẩu của nó ngoài các URL yêu cầu mà phía client nhìn thấy được; bản thân cầu nối vẫn nhận thông tin xác thực bắt buộc qua tham số truy vấn, nên người vận hành nó phải tự bảo vệ log và mạng của mình.

## Copilot OAuth { #copilot-oauth-storage }

Token truy cập Copilot OAuth cá nhân dùng kho thông tin xác thực model hiện có được niêm phong theo người dùng; không có cơ chế dự phòng sang khóa của tổ chức. Trạng thái ủy quyền thiết bị gắn với chủ sở hữu/tenant/agent và hết hạn trong Redis; token không bao giờ đi tới phản hồi API hay chi tiết kiểm toán. Đăng nhập mới, thay khóa và ngắt kết nối đều tăng một thế hệ trong cơ sở dữ liệu ngay trong cùng giao dịch. Siêu dữ liệu này tồn tại sau khi khóa bị xóa để từ chối các quyền cấp cũ còn đang chờ, được đưa vào bản xuất dữ liệu cá nhân của chủ sở hữu nhưng không kèm giá trị thế hệ, và bị gỡ khi tư cách thành viên hoặc người dùng bị xóa. Ngắt kết nối sẽ gỡ thông tin xác thực cục bộ; hãy thu hồi ứng dụng OAuth riêng trong GitHub.
