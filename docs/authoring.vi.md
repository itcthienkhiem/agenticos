---
source_sha: "67639049734c"
title: "Trợ lý soạn thảo"
description: "Trợ lý soạn thảo đọc những gì mọi người đánh giá thấp và cách các run kết thúc, rồi gợi ý thay đổi cho chỉ dẫn, công cụ, cấu hình, skill và tệp ngữ cảnh của agent. Mỗi thay đổi do một người quyết định."
---

# Trợ lý soạn thảo { #authoring-assistant }

**Trợ lý soạn thảo** cải thiện agent dựa trên bằng chứng. Nó đọc những gì mọi người
đánh giá thấp và cách các run kết thúc, rồi gợi ý thay đổi cho chỉ dẫn của agent,
cho tên và mô tả các công cụ của agent, cho
[cấu hình](#configuration) của agent, và cho các skill và tệp ngữ cảnh mà agent dùng. Nó
không bao giờ tự thay đổi bất cứ thứ gì: mỗi gợi ý chờ một người quyết định, gợi ý được
chấp nhận sẽ vào [bản nháp](concepts.md), và không thứ gì đến được với ai cho đến khi
bản nháp được xuất bản.

Nó làm ba việc:

- **Cải thiện** một agent: gợi ý thay đổi từ các run bị đánh giá thấp và thất bại. Trong
  console, mọi nút **Cải thiện** đều mở [trình hướng dẫn Cải thiện](#the-improve-wizard);
  một yêu cầu đơn lẻ vẫn dùng được qua API.
- **Xác minh** chỉnh sửa của chính bạn: so sánh bản nháp với phiên bản nó dựa trên -
  phiên bản đã xuất bản mới nhất - trên cùng bằng chứng, và cho biết các chỉnh sửa cải thiện gì, có rủi ro gì và đã
  gỡ bỏ gì.
- **Cải thiện một tệp ngữ cảnh**: gợi ý nội dung mới từ các run đã đọc tệp đó. Một
  skill được cải thiện từng bước trên trang riêng của nó - xem
  [Cải thiện một skill](skills.md#improving-a-skill).

Trong Agent Builder, **Xây dựng** chứa cấu hình và **Kiểm thử** mở bảng thử bản nháp tương tác. Mở **Đánh giá** để so sánh bản nháp với một phiên bản đã xuất bản trên một dataset hoặc bắt đầu **Cải thiện**. Ước tính hiện ra trước khi thực thi. Endpoint xác minh dựa trên bằng chứng kiểu cũ vẫn còn để tương thích API.

**Cải thiện** mở phiên cải thiện. Mục **Cài đặt** của dataset được chọn quyết định model và chỉ dẫn dùng để cải thiện; các helper có giá trị mặc định trong mã và không có trang danh mục agent nào để sửa. Hộp thoại cải thiện tệp ngữ cảnh cho chọn model trực tiếp. Các run vẫn giữ nguyên kiểm tra budget và bản ghi Hoạt động hiện có.

## Nó đọc những gì { #what-it-reads }

Trợ lý không có công cụ nào. Những gì nó đọc được thu thập sẵn cho nó, từ các run
trong 30 ngày gần nhất của agent:

- các câu trả lời bị mọi người đánh giá thấp, kèm bình luận của họ trước tiên;
- các run thất bại, chạm budget hoặc bị guardrail chặn;
- các câu trả lời được đánh giá cao, để đối chiếu.

Một run chưa được đánh giá và đã thành công không nói lên điều gì nên không được đọc. Một
lần thử trong bảng kiểm thử của Builder, hay run của một agent được ủy quyền, cũng vậy.

**Nó chỉ học từ các test case huấn luyện.** Bên cạnh các run trò chuyện đã được đánh giá, trợ lý đọc các câu trả lời huấn luyện thất bại, các hồi quy đã xác nhận, lập luận của giám khảo và ghi chú Review từ các [dataset](datasets.md) mà nó được phép truy cập. Nó nhận tỉ lệ đạt huấn luyện theo tag và theo tiêu chí của giám khảo, cùng số lượng đã sửa được và bị làm hỏng. Câu hỏi, câu trả lời và điểm của phần holdout không bao giờ vào prompt của nó. Các run của giám khảo và các run của chính trợ lý vẫn bị loại trừ.

Khi có nhiều thứ cần đọc hơn mức một yêu cầu chứa được, các run được đọc theo nhóm
trước, và các gợi ý được viết từ những gì mỗi nhóm cho thấy.

Nếu một tài khoản nguồn bằng chứng bị xóa trong lúc model đang làm việc, toàn bộ kết quả đã tạo bị hủy, gồm các bản tóm tắt, nội dung đề xuất và đầu vào/đầu ra model mà helper đã ghi lại. Yêu cầu thất bại kèm lời giải thích để có thể bắt đầu lại bằng bằng chứng hiện tại. Chi phí đã phát sinh vẫn được ghi nhận.

### Mọi trích dẫn đều được kiểm tra { #every-quote-is-checked }

Mỗi gợi ý mang theo lý do và bằng chứng đằng sau nó: các run làm căn cứ và các
trích dẫn từ chúng. Trước khi bất kỳ ai thấy gợi ý, từng trích dẫn được kiểm tra,
từng chữ một, với run mà nó nêu tên. Trích dẫn không có trong run, run không thuộc
những run trợ lý đã đọc, và mọi thứ vượt quá mười hai mục hoặc sáu trăm
ký tự đều bị loại bỏ, và gợi ý cho biết đã loại bao nhiêu. Việc đọc các yêu cầu,
phát hiện và văn bản đề xuất của trợ lý cần quyền `runs:view`: các bản tóm tắt và
thay đổi được tạo ra có thể chứa nội dung cuộc trò chuyện ngay cả khi không có trích dẫn rõ ràng.

Bước kiểm tra chứng minh rằng trích dẫn có trong run của nó, chứ không chứng minh nó liên quan đến điều nó làm căn cứ:
một trích dẫn có thật nhưng nói về chuyện khác vẫn qua được. Vì vậy một phát hiện của Xác minh nêu dòng
của chỉnh sửa mà nó nói đến, và dòng đó phải thuộc chỉnh sửa. Dải gợi ý hiển thị
dòng đó phía trên các trích dẫn của phát hiện, để người đọc tự đánh giá chúng có làm căn cứ cho nó hay không. Một
phát hiện cho rằng chỉnh sửa có căn cứ nhưng không còn trích dẫn nào kiểm tra
được thì không được hiển thị.

Khi một yêu cầu của trợ lý - một lần Xác minh, hoặc một lần Cải thiện qua API - hoàn tất trong lúc thẻ Đánh giá đang mở, một hộp thoại kết quả hiển thị số câu trả lời đã xem xét, các thay đổi được đề xuất và đã ghi nhận, và các đề xuất bị từ chối kèm lý do. Bạn có thể mở lại nó bằng **Xem kết quả**. Một kết quả rỗng cho biết không có gì áp dụng được và không hiển thị hiệu quả dự kiến. Phần mô tả hiệu quả dự kiến có chứa mã định danh run thô được thay bằng một mô tả đếm số câu trả lời nguồn được liên kết.

Mọi văn bản thay đổi - chỉ dẫn, mô tả công cụ, tệp ngữ cảnh - đều hiển thị dạng diff: các dòng bị xóa và được thêm với những từ thay đổi được đánh dấu, vài dòng không đổi quanh mỗi thay đổi và phần còn lại được thu gọn, dạng gộp hoặc hai cột song song trên màn hình rộng. Mỗi thay đổi giữ lý do và bằng chứng được liên kết; mỗi bằng chứng được gọi tên theo đúng bản chất của nó - một câu hỏi kiểm thử từ dataset (**Câu hỏi kiểm thử 2**) hoặc một cuộc trò chuyện thật (**Cuộc trò chuyện 1**) - kèm câu hỏi đã được đặt ra, và helper cải thiện được yêu cầu trích dẫn nó bằng đúng nhãn đó. Mã định danh run trong phần lý do hiển thị dưới cùng nhãn đó.

Sau khi một lần kiểm tra hoàn tất, người đọc có `runs:view` có thể so sánh câu trả lời của cả hai nhánh trong hộp thoại và mở toàn bộ lần kiểm tra. Trước khi có lần kiểm tra, hộp thoại yêu cầu bạn chạy một lần. Agent không có gợi ý nào thì không hiển thị thẻ Gợi ý.

## Gợi ý { #suggestions }

Các gợi ý từ một phiên cải thiện, một lần Xác minh hoặc từ API chờ trong mục
**Gợi ý** trên thẻ **Đánh giá** của agent. Mỗi
gợi ý hiển thị đoạn văn mà nó thay đổi trong ngữ cảnh xung quanh, lý do, và
bằng chứng, và mỗi gợi ý được quyết định riêng:

| Thao tác | Điều xảy ra |
|---|---|
| **Chấp nhận** | Thay đổi được ghi vào bản nháp. Không có gì được xuất bản. |
| **Sửa** | Cách diễn đạt của chính bạn được chấp nhận thay cho gợi ý. Với chỉ dẫn, toàn bộ văn bản được mở ra: phiên bản hiện tại bên cạnh phiên bản đề xuất mà bạn sửa, diff được vẽ lại khi bạn gõ. Chỉ đoạn được gợi ý được lưu; văn bản ngoài đoạn đó được sửa trong trình soạn chỉ dẫn. |
| **Bỏ qua** | Được ghi nhận; một yêu cầu sau sẽ không gợi ý lại điều đó. |
| **Hoàn tác** | Đảo ngược quyết định khi nó vẫn còn khớp với bản nháp. |

Một gợi ý neo vào vị trí đoạn văn của nó và những gì bao quanh, chứ không chỉ vào
văn bản, nên một dòng xuất hiện hai lần sẽ được sửa đúng chỗ dự định. Nếu
bản nháp đã thay đổi - đoạn văn đã bị sửa mất, hoặc mô tả của một công cụ đã được đổi
bằng tay - gợi ý sẽ báo **không còn khớp với bản nháp** và chỉ có thể
bị bỏ qua. Hoàn tác cũng từ chối theo cách đó khi văn bản đã chấp nhận bị sửa bằng tay: làm vậy
sẽ vứt bỏ chỉnh sửa đó.

Dải gợi ý có hai thẻ, mỗi thẻ kèm một con số. **Cần xem xét** hiển thị trọn vẹn mọi gợi ý
còn đang chờ. **Đã quyết định** thu gọn mỗi gợi ý đã chấp nhận, đã sửa hoặc đã bỏ qua thành một
dòng nêu loại thay đổi - Chỉ dẫn, mô tả công cụ, một thiết lập, một skill
mới - cách nó được quyết định và mục đích của nó; mở dòng đó sẽ thấy thay đổi
và nút Hoàn tác. Cả hai thẻ nhóm thay đổi theo loại. Dải mở ở thẻ Cần xem xét, hoặc ở
Đã quyết định khi không còn gì cần xem xét.

Một lần Cải thiện mới hơn thay thế các gợi ý đang chờ; còn Xác minh thì thêm gợi ý của nó vào
chúng. Xuất bản bản nháp sẽ đóng chúng lại: các quyết định trở thành cuối cùng, và
dải gợi ý thôi hiển thị chúng cùng mọi thứ khác mà trợ lý đã báo cáo trước
lần xuất bản, vì tất cả đều nói về một bản nháp nay đã thành một phiên bản. Chúng
vẫn được lưu cùng các quyết định. Một yêu cầu vẫn đang chạy khi phiên bản được
xuất bản sẽ hiển thị những gì nó tìm được khi chạy xong.

Một thay đổi mà trợ lý đề xuất nhưng không ghi nhận được thì không bị âm thầm
loại bỏ. Dải gợi ý liệt kê nó dưới **các ý tưởng khác mà trợ lý chưa thêm**, kèm
lý do: đoạn văn nó thay đổi không có trong chỉ dẫn hoặc xuất hiện nhiều hơn một lần,
agent không có công cụ đó, thiết lập đó không thuộc loại nó được phép thay đổi. Worker ghi log
cùng các lý do đó. Một đoạn văn được sao chép mà dấu nháy bị nắn thẳng, mất dấu backtick
hoặc các dòng bị nối lại vẫn tìm được đúng văn bản của bản nháp.

### Kiểm tra bằng đánh giá { #check-with-evals }

**Kiểm tra bằng đánh giá** chạy một [dataset](datasets.md) trên phiên bản gốc của bản nháp - phiên bản
đã xuất bản mới nhất - với mọi gợi ý đang chờ đã được áp dụng, bên cạnh chính phiên bản
đó trong cùng một [lần chạy đánh giá](evals.md#a-baseline-in-the-same-run). Một guard có thể
giữ môi trường production ở một phiên bản cũ hơn; lần kiểm tra không bao giờ đo so với phiên bản đó, nên
những gì phiên bản mới nhất thay đổi đều có ở cả hai bên và không bao giờ bị đổ lỗi cho một
gợi ý. Khi bản nháp đã khác phiên bản gốc - do chỉnh sửa của bạn, hoặc
các gợi ý đã chấp nhận trước đó - chính bản nháp là mốc so sánh, được chạy mới thay vì
lấy từ một lần chạy trước, để các gợi ý là điểm khác biệt duy nhất; ước tính
cũng tính giá cho bên đó. Các bên được đặt tên theo đúng bản chất của chúng, trong
hộp thoại và trên lần chạy: "v2 + 1 gợi ý" so với "v2", hoặc "Bản nháp + 2
gợi ý" so với "Bản nháp". Việc kiểm tra không chấp nhận gì cả, và bản nháp không
thay đổi. Khi một gợi ý đang chờ không còn
khớp với bản nháp, hoặc xung đột với gợi ý khác, lần kiểm tra bị từ chối cho đến khi gợi ý đó được
chấp nhận hoặc bỏ qua: lần chạy đo chính xác những gì đang chờ.

Thay vì một dataset, lần kiểm tra có thể chạy một trong các
[bộ đánh giá](evals.md#suites) của agent: dataset của bộ đó, trong môi trường của bộ đó. Lần chạy so sánh
hai bên như mọi lần kiểm tra khác, và khi hoàn tất nó
còn cho biết bộ đánh giá đó lẽ ra sẽ kết luận gì: đạt, không đạt hoặc chưa kết luận được, và
vì sao, theo ngưỡng mà bộ đó có khi lần kiểm tra bắt đầu. Điều đó hiển thị trên
lần chạy và bên cạnh lần kiểm tra trên dải gợi ý, diễn đạt giống như kết quả của chính bộ đó.

Dải gợi ý nêu mỗi lần kiểm tra đã xong bằng một câu có liên kết đến lần chạy - "audit-smoke
sẽ không đạt: làm hỏng “Do you ship to Canada?”", hoặc những gì nó làm hỏng và sửa được trên
dataset.

Lần kiểm tra không phải là một lần chạy của bộ đánh giá: nó không nằm trong lịch sử của bộ nào và
không thông báo cho ai, và kết luận của chính lần chạy là căn cứ cho nút Chấp nhận. Một thay đổi skill hoặc
tệp ngữ cảnh được kiểm tra trên một bộ đánh giá của agent dùng nó cũng được xử lý như vậy.

Mỗi test case có một phân loại huấn luyện hoặc holdout cố định, được giữ nguyên qua các phiên bản dataset. Cài đặt dataset chọn tỉ lệ holdout chỉ cho các test case sau này (mặc định 50%). Kiểm tra gợi ý chỉ đo các test case holdout; một phiên cải thiện chia lại các câu hỏi cho mỗi lần thử của nó, theo cùng tỉ lệ, và đo mỗi lần thử trên phần được giữ lại riêng của lần thử đó. Cả hai đều cần ít nhất năm câu hỏi được giữ lại có thể chấm điểm.

Các bản sao của câu hỏi huấn luyện hoặc bằng chứng nguồn bị loại trừ dựa trên đầu vào đã chuẩn hóa và danh tính run nguồn, kể cả test case nhập tay và test case được tạo tự động. Dưới mức tối thiểu, phiên dừng với `no_data`, hoặc từ chối bước sẽ kiểm tra quá ít câu hỏi, và cho biết cần thêm bao nhiêu câu hỏi. Lần chạy gắn nhãn cả hai phần và các bản sao bị loại trừ. Các bộ đánh giá thông thường và cổng thăng cấp vẫn tính mọi test case.

Một phiên cải thiện ghim phiên bản dataset và danh tính bằng chứng trò chuyện của nó. Một lần thử sau học từ kết quả huấn luyện của phần chia riêng nó, nên một câu hỏi bị một lần thử giữ lại có thể giúp viết lần thử tiếp theo; các cuộc trò chuyện mới và test case mới trong dataset không thể thay đổi những gì phiên đó đo. Các lần thử được đo trên những câu hỏi khác nhau được so sánh theo mức thay đổi của mỗi lần so với mốc so sánh riêng của nó, không theo tỉ lệ đạt.

Một lần thử sau học từ các câu trả lời mà chính agent đã đưa ra - của bản nháp, từ mốc so sánh của lần kiểm tra gần nhất - không bao giờ từ phiên bản đề xuất của một lần thử trước, thứ mà bản nháp không chứa. Nó cũng đọc những gì mỗi lần thử trước đã thay đổi, kèm kết luận, các tiêu chí đã dịch chuyển trên những câu hỏi nó học, và chỉ số lượng câu hỏi được giữ lại mà nó đã sửa được và làm hỏng. Ngữ cảnh từ các lần thử trước dùng các đoạn trích có giới hạn từ tối đa sáu lần thử đã đo gần nhất, để những lần thay thế chỉ dẫn hoặc skill dài không lấp đầy prompt của đề xuất tiếp theo.

Một lần kiểm tra được tính là bài kiểm thử của bản nháp khi bản nháp đúng y như những gì nó đã kiểm tra -
mọi gợi ý được kiểm tra đều đã chấp nhận và không có gì khác thay đổi - nên hộp thoại xuất bản
báo kết luận của nó; sau một chỉnh sửa tiếp theo, hộp thoại cho biết bài kiểm thử đó đã
lỗi thời. Một lần kiểm tra đo so với chính bản nháp thì không bao giờ được tính: nó không nói gì
về bản nháp so với phiên bản đã xuất bản mà bản nháp sẽ thay thế. Một lần kiểm tra không tự gửi gì vào [hàng đợi review](datasets.md#review) của dataset,
vì không có gì được chấp nhận; trang lần chạy của nó nói rõ điều đó bên cạnh **Gửi các câu thất bại
đi review**.

Mỗi gợi ý nêu hiệu quả mà nó kỳ vọng. Dải gợi ý hiển thị điều đó bên cạnh các lần chạy
đánh giá đã kiểm tra các gợi ý, để bạn so sánh dự đoán với những gì
các lần chạy tìm thấy.

## Cấu hình { #configuration }

Các phiên Cải thiện đã xong hiển thị kết quả, các thay đổi đã lưu và các câu trả lời bị thay đổi cùng nhau. Câu trả lời thay đổi đầu tiên được mở sẵn để so sánh; các hồi quy hiện lên trước. Một mốc so sánh được dùng lại đọc câu trả lời từ lần chạy gốc của nó. Kết quả của skill hiển thị kết quả của từng agent bên cạnh các thay đổi, và việc áp dụng không có nghĩa là mọi agent đều được cải thiện. Các thẻ phía trên kết quả gồm **Kết quả**, **Thay đổi**, **Câu hỏi kiểm thử** và **Lần thử**. **Phân tích** và **Quyết định** vẫn nằm trong **Chi tiết phiên**; các liên kết bước hiện có vẫn hoạt động. Các thao tác quyết định chỉ xuất hiện khi còn có quyết định để đưa ra.

**Lần thử** mặc định mở thẻ đầu tiên của nó, và **Câu hỏi kiểm thử** mở **Xem lại các câu hỏi**. Phần **Thay đổi** trong lịch sử dùng toàn bộ chiều rộng và bỏ qua mục tri thức khi mục đó trống.

Ngoài văn bản, trợ lý có thể gợi ý thay đổi một vài phần trong cấu hình của
agent. Mỗi thay đổi là một gợi ý như mọi gợi ý khác, được quyết định riêng
trong dải gợi ý, và hiển thị bằng tên: model, kho tri thức, tệp ngữ cảnh,
capability hoặc máy chủ MCP mà nó nhắc đến, không bao giờ là mã định danh.

| Phần | Một gợi ý có thể làm gì |
|---|---|
| Mô tả | Đặt mô tả |
| Model | Đổi hồ sơ model |
| Thiết lập model | Đặt temperature, top-p, max tokens, timeout hoặc gọi công cụ song song |
| Giới hạn số bước | Đặt `max_steps` |
| Capability | Thêm hoặc gỡ một capability, hoặc đổi thiết lập của nó - chỉ khi các thiết lập đó chỉ liên quan đến chất lượng, chẳng hạn truy xuất bao nhiêu tri thức hoặc khi nào nén ngữ cảnh; các thiết lập chạm tới URL, tên miền, kết nối, provider hoặc dữ liệu cá nhân thì không bao giờ thay đổi, và Subagents không bao giờ được thêm hoặc cấu hình lại. Một biện pháp bảo vệ - Guardrails - chỉ có thể được thêm: không bao giờ bị gỡ hay cấu hình lại, bất kể gợi ý gọi tên nó thế nào |
| Phê duyệt | Buộc một capability hoặc một công cụ của nó phải hỏi trước |
| Agent chuyên trách | Viết lại mô tả của một [agent chuyên trách](reference/capabilities.md#delegation) nội tuyến |
| Kho tri thức | Gắn hoặc gỡ gắn một kho |
| Tệp ngữ cảnh | Gắn hoặc gỡ gắn một tệp |
| Công cụ MCP | Đổi những công cụ nào của một máy chủ đã gắn mà agent được phép gọi |

Mọi thứ khác đều không thể là gợi ý: bộ đánh giá và ngưỡng của chúng, dataset,
budget, khả năng quan sát và một agent ủy quyền được ghim không bao giờ bị trợ lý thay đổi.
**Sửa** áp dụng cho một giá trị đơn lẻ hoặc một đoạn văn bản - một thiết lập, giới hạn số bước, một
mô tả; mọi thứ khác chỉ được chấp nhận hoặc bỏ qua đúng như gợi ý.

### Mở rộng quyền truy cập { #widening-access }

Trợ lý có thể gợi ý cho agent tiếp cận thêm: một capability, một
kho tri thức, một tệp ngữ cảnh, thêm công cụ MCP. Gợi ý như vậy được đánh dấu
**Thêm quyền truy cập** và nêu tên từng thứ nó thêm vào. Nó không bao giờ mở rộng những gì chạy mà không có
người duyệt:

- Một capability được nó thêm vào sẽ đi kèm mọi công cụ có khả năng thay đổi dữ liệu của capability đó ở chế độ
  phải xin phê duyệt, bất kể bản thân gợi ý đặt chúng thế nào.
- Cho phép thêm công cụ của một máy chủ MCP khiến một liên kết vốn không hỏi gì phải hỏi
  phê duyệt cho các công cụ ghi. **Hoàn tác** trả lại các công cụ và để chúng
  vẫn phải hỏi: hạ mức phê duyệt xuống lại là quyết định của con người. Với một máy chủ
  mà mỗi người truy cập bằng tài khoản riêng của họ, một công cụ mà trợ lý không thấy
  mô tả được tính là công cụ ghi.
- Phê duyệt chỉ siết chặt hơn: một gợi ý có thể buộc một capability hoặc một công cụ phải hỏi trước,
  không bao giờ bỏ việc hỏi.

Một gợi ý gắn một kho tri thức, một tệp ngữ cảnh, một hồ sơ model hoặc một
máy chủ MCP, hoặc cho agent gọi thêm công cụ MCP, chỉ được chấp nhận bởi người
có thể tự tay làm thay đổi đó: bất kỳ ai khác chấp nhận đều bị từ chối, giống như
Builder sẽ từ chối.

### Đổi model { #a-change-of-model }

Một gợi ý đổi model cho biết một run sẽ tốn bao nhiêu trên mỗi model,
được tính giá từ các run gần đây của agent. Nếu tính từ ít hơn năm run, nó nói rõ đây là
ước tính sơ bộ và từ bao nhiêu run.

Việc đổi model chỉ được chấp nhận sau khi đã chứng minh được lợi ích. **Chấp nhận** vẫn
bị vô hiệu, kèm lý do, cho đến khi một lần [kiểm tra bằng đánh giá](#check-with-evals) đúng
trạng thái mà việc chấp nhận để lại - bản nháp với mọi gợi ý còn chờ được áp dụng - đã
chạy trên model đó và không tìm thấy hồi quy nào đã xác nhận. Bỏ qua một gợi ý khác
hoặc sửa bản nháp khiến lần kiểm tra gần nhất lỗi thời, và cần một lần
kiểm tra mới.

Một lần kiểm tra để một test case chưa được quyết định - không có gì chấm điểm nó, hoặc provider hay một
bộ chấm điểm bị lỗi trên nó - hoặc không đi đến kết luận cũng chặn việc chấp nhận: hãy chấm điểm các câu trả lời
hoặc chạy lại lần kiểm tra. Một lần kiểm tra mà agent bị lỗi cũng vậy: sửa chỗ bị lỗi,
rồi chạy lại.

## Skill { #skills }

Một skill được cải thiện trên trang riêng của nó trong mục Skill. **Cải thiện** ở đó mở một
phiên cho nhánh đang hiển thị, theo cùng năm bước như của agent, và kiểm tra
thay đổi trên mọi agent của nhánh đó trước khi áp dụng bất cứ điều gì - xem
[Cải thiện một skill](skills.md#improving-a-skill).

Áp dụng một thay đổi skill có hiệu lực ngay: mọi agent theo nhánh của skill đó đọc
nội dung mới ở run kế tiếp. Vì vậy một thay đổi skill chỉ có hiệu lực thông qua một
[lần kiểm tra trên mọi agent của nhánh đó](skills.md#checking-a-change-on-every-agent):
phiên bản đã xuất bản của từng agent trả lời với skill như hiện tại và với
thay đổi, và thay đổi được áp dụng từ kết quả của lần kiểm tra đó. Một thay đổi được viết
dựa trên một phiên bản cũ hơn của skill sẽ bị từ chối khi đã có người thay đổi
skill kể từ đó.

## Tệp ngữ cảnh { #context-files }

Một [tệp ngữ cảnh](context.md) được cải thiện từ trình soạn của nó trên trang Ngữ cảnh,
dựa trên các run của những agent đọc tệp đó. Thứ trợ lý gợi ý là một nội dung
mới, và nó chờ phía trên danh sách trên trang đó kèm lý do và bằng chứng,
cùng các agent được gắn với tệp - trong phạm vi bạn được phép thấy. Mỗi tệp chỉ có một thay đổi
chờ tại một thời điểm.

Áp dụng nó có hiệu lực ngay, như với skill: mọi agent được gắn với tệp đọc nội dung
mới ở run kế tiếp. Vì vậy **Kiểm tra bằng đánh giá** là thao tác đầu tiên, trên một agent
dùng tệp đó, chỉ khác nhau ở nội dung tệp, và trước khi bạn bấm, **Áp dụng** cho biết
thay đổi có hiệu lực cho những agent và môi trường nào,
nó xếp hàng những bộ đánh giá nào và những guard nào chỉ kiểm tra nó ở lần
thăng cấp kế tiếp. Việc áp dụng sẽ thông báo cho chủ sở hữu của các agent đó. Một tệp đã bị sửa
kể từ khi thay đổi được đề xuất thì không thể áp dụng thay đổi đó: hãy so sánh hai bản
và tự sửa tệp, hoặc yêu cầu trợ lý một lần nữa.

Trợ lý không bao giờ đề xuất nội dung y như hiện tại, và một yêu cầu mới sẽ viết lại
thay đổi đang chờ. Áp dụng và Hủy bỏ ghi nhận phiên bản của thay đổi mà bạn đã đọc,
và bị từ chối nếu nó đã thay đổi kể từ đó, với thay đổi skill cũng như với tệp.

## Mô tả một agent mới { #describing-a-new-agent }

Thao tác **Tạo cùng Architect** trong hộp thoại tạo mới mở widget [Architect](console.md#the-assistant) mà không gửi prompt hay tạo agent nào. Hãy mô tả điều bạn cần trong cuộc trò chuyện đó; Architect sẽ hỏi trước khi tạo một bản nháp thông thường.

## Chi phí và budget { #cost-and-budget }

Cải thiện và Xác minh cho biết chúng sẽ đọc gì và tốn bao nhiêu trước khi chi bất cứ khoản nào,
và chỉ bắt đầu ở lần bấm thứ hai. Trợ lý có budget hằng tháng riêng, năm
đô la khi được tạo, và người có quyền sửa agent có thể thay đổi. Một yêu cầu
sẽ tốn nhiều hơn số còn lại của trợ lý hoặc của tổ chức bị từ chối
trước khi bất cứ thứ gì được viết ra.

Trên trang Tổng quan, dòng chi tiêu nêu riêng chi phí của trợ lý **cho
các lần cải thiện**, tách biệt với chi phí đánh giá.

Chính sách lưu giữ Hoạt động giữ lại tổng chi phí của các run có trả phí đã bị xóa của một phiên, nhưng không giữ câu hỏi hay câu trả lời của chúng. Xóa hoạt động cũ không bao giờ khôi phục lại hạn mức chi tiêu. Các lần kiểm tra và thử lại mới cộng thêm vào khoản đã giữ lại đó; việc hủy vẫn để các chi phí đã phát sinh hiển thị.

## Quyền truy cập { #access }

| Để | Bạn cần |
|---|---|
| Bắt đầu Cải thiện hoặc Xác minh trên một agent | `runs:view`, quyền sửa agent, và quyền dùng trợ lý |
| Cải thiện một skill | `runs:view`, quyền sửa skill, và quyền dùng trợ lý |
| Cải thiện một tệp ngữ cảnh | `runs:view`, `context:edit` trên tệp, và quyền dùng trợ lý |
| Chấp nhận, bỏ qua hoặc hoàn tác một gợi ý | `runs:view` và quyền sửa agent |
| Chấp nhận một gợi ý gắn hoặc tiếp cận một thứ gì đó | Thêm quyền để tự tay gắn thứ đó |
| Áp dụng hoặc hủy bỏ một thay đổi skill | `skills:edit` trên skill và `runs:view` |
| Áp dụng hoặc hủy bỏ một thay đổi tệp ngữ cảnh | `context:edit` trên tệp và `runs:view` |
| Kiểm tra bằng đánh giá | Những gì một [lần chạy đánh giá](evals.md#access) cần, và quyền sửa agent |

Quyền cấp riêng cũng được tính: một thành viên có quyền sửa được cấp trên một agent có thể cải thiện agent đó.

Nếu một yêu cầu API chọn một agent helper, bạn cần cả quyền xem và quyền chạy
helper đó. Một helper không tồn tại hoặc không truy cập được trả về `404` trước khi thiết lập của nó
được đọc hoặc một model được gọi, giống như trong Cải thiện skill.

## Tính khả dụng và chi phí { #when-ai-assistance-is-off }

Tính khả dụng phụ thuộc vào quyền truy cập tài nguyên, mức sẵn sàng của model và budget. Không có công tắc trợ giúp AI cấp tổ chức. Công việc có trả phí cần được bắt đầu một cách rõ ràng; chấp nhận hoặc bỏ qua một đề xuất có sẵn không gọi model nào.

## Phiên cải thiện chạy nền { #background-improvement-sessions }

Một phiên cải thiện đi từng bước một và chờ một người giữa các
bước; nó không bao giờ chấp nhận, xuất bản hay thăng cấp. Gửi POST một dataset hoặc bộ đánh giá tới
`/agents/{agent_id}/improvements/estimate`, rồi gửi POST cùng mục tiêu đó kèm
`budget_usd` tới `/agents/{agent_id}/improvements`. Budget giới hạn toàn bộ
phiên. Việc bắt đầu chỉ trả tiền cho việc đọc những gì đã sai: phiên phân loại các
câu trả lời kém, nhóm những chỗ thiếu sót của chúng thành các [chủ đề](knowledge-gaps.md#topics) tri thức
và dừng sau bước **Hiểu vấn đề** với trạng thái `waiting`.

Từ một điểm dừng, gửi POST `budget_usd` tới `/{run_id}/continue/estimate` để biết giá của
bước sẽ bắt đầu, rồi gửi POST báo giá đó kèm `confirmed: true` tới
`/{run_id}/continue`. Sau **Hiểu vấn đề**, bước tiếp theo viết các thay đổi và
dừng lại sau **Thay đổi**. Tại đó, `PUT /{run_id}/selection` với `hunk_ids`
chọn các thay đổi để kiểm thử và `PUT /{run_id}/changes/{hunk_id}` với
`edited_text` kiểm thử cách diễn đạt của riêng bạn thay cho của helper; cả hai đều miễn phí.
Bước tiếp theo sau đó kiểm thử các thay đổi đã chọn.

Một mức giá đã thay đổi kể từ lúc báo giá
bị từ chối kèm mức giá mới, để xác nhận lại. Một bước không vừa với phần
budget còn lại bị từ chối và phiên tiếp tục chờ: hãy tăng `budget_usd`
và ước tính lại. Một bước đã bắt đầu được phép chạy xong, và chi phí thực tế vẫn
hiển thị ngay cả sau khi hủy.

Bài kiểm thử tự chạy: agent như hiện tại và agent đã thay đổi trả lời cùng các
câu hỏi, và một phép so sánh chưa kết luận được sẽ được hỏi lại một lần trong phạm vi
giá của bài kiểm thử. Một câu trả lời bị provider model hết thời gian chờ hoặc lỗi sẽ được hỏi lại riêng
trước, một lần, trong cùng bài kiểm thử, khi phần budget còn lại đủ trả, để
vài câu trả lời bị mất không làm cả bài kiểm thử phải lặp lại. Nó kết thúc ở bước kết quả: `ready` khi lần thử làm agent tốt hơn,
lúc đó các thay đổi của nó trở thành lô gợi ý đang chờ, và `stopped`, với kết luận làm
lý do, trong trường hợp còn lại.

Các câu trả lời thay thế được tính giá theo từng model từ các ước tính theo từng test case đã cố định của lần kiểm tra, gồm cả giám khảo, đồng thời giữ chỗ cho các lần chạy lại để xác nhận. Chi phí, token và độ trễ bao gồm cả lần thử bị lỗi. Các lần kiểm tra cũ hơn không có giá cố định theo nhánh để các câu trả lời bị mất ở trạng thái chưa đầy đủ thay vì đoán một budget thử lại.

Không lần thử nào tự bắt đầu. **Thử lần nữa** chính là
`/continue` từ bước kết quả, kèm một `note` tùy chọn mà helper đọc bên cạnh
bằng chứng; lần thử viết các thay đổi mới và dừng sau **Thay đổi**, vì
**Hiểu vấn đề** chỉ được đọc một lần mỗi phiên. Một phiên thực hiện tối đa ba lần thử
trong phạm vi budget. Hai kết quả không đổi liên tiếp, hoặc một kết quả chưa kết luận được và lần
lặp lại của nó, hiển thị trên bước kết quả như một gợi ý rằng thêm một lần thử khó có ích, chứ không
phải một điểm dừng.

Bất kỳ ai có thể bắt đầu một phiên trên agent - quyền sửa, `runs:view`  - đều có thể thực hiện bước tiếp theo hoặc thử lần nữa. Phiên ghi lại ai đã làm,
và các bước sau đó chạy với quyền hiện tại và thông tin xác thực của người đó,
nên một phiên do Architect bắt đầu có thể được tiếp tục trong console.

Worker
kiểm tra bản nháp, lần xuất bản mới nhất, cách chấm điểm và bộ đánh giá được ghim trước mỗi
lần chuyển bước: đầu vào thay đổi khiến phiên trở nên lỗi thời ngay lập tức, và mất thẩm quyền
sẽ dừng phiên.

Một phiên đang chờ ở điểm dừng, đã dừng hoặc thất bại cũng trở nên lỗi thời ngay khi agent hoặc bộ câu hỏi kiểm thử của nó thay đổi; một phiên ở trạng thái ready, có bản nháp thay đổi trong lúc ứng viên của nó đang được quyết định trong Builder, chỉ đóng sau tuần của nó. Một phiên bị bỏ ở một điểm dừng hoặc ở bước kết quả trong bảy ngày sẽ đóng ở trạng thái lỗi thời,
với lý do `expired`. Một agent chỉ có một phiên mở tại một thời điểm - queued,
running, waiting, ready, stopped hoặc failed - nên bắt đầu phiên khác sẽ nhận `409`
cho đến khi phiên đang mở kết thúc. Người tạo hoặc quản trị viên của tổ chức có thể gửi POST tới
`/{run_id}/cancel`.

Người thực hiện bước gần nhất được thông báo ở mỗi điểm dừng và mỗi lần kết thúc:
đã đọc phân tích, thay đổi sẵn sàng để xem xét, một kết quả đã kiểm tra, đã dừng, thất bại hoặc lỗi thời,
đã được quyết định bên ngoài trình hướng dẫn, và một lần kiểm tra tri thức hoặc phân bổ đã xong. Đọc
danh sách hoặc một phiên riêng lẻ để theo dõi dòng thời gian đã lưu, ID con,
kết luận và chi phí; trang của một phiên đang mở theo dõi từng giai đoạn qua các sự kiện
thay đổi trực tiếp.

Mỗi lần thử giữ lại những câu hỏi riêng của nó. Các câu hỏi kiểm thử được chia lại
cho mỗi lần thử - theo tỉ lệ của dataset, rút ra dựa trên phiên và
lần thử, nên một lần thử luôn rút cùng những câu đó - và phần chia được cố định khi
bài kiểm thử của nó bắt đầu: lần lặp lại của một phép so sánh chưa kết luận được, bài kiểm thử các
thay đổi đã chọn, các lần kiểm tra từng thay đổi riêng và lần kiểm tra bản nháp tri thức đều đo trên phần chia đó.

Những câu hỏi mà bài kiểm thử của một lần thử có thể đo - chấm điểm được, chỉ xuất hiện một lần trong bộ, và không phải bản sao
của bằng chứng của phiên - được giữ lại trước, nên một bản sao của bằng chứng chỉ chiếm
một chỗ khi còn lại quá ít câu.

Mỗi lần thử cần ít nhất năm câu hỏi chấm điểm được được giữ lại. **Thử lần nữa**
kiểm tra điều đó trước khi chi bất cứ khoản nào: khi các câu hỏi của phiên không thể cho một
lần thử mới đủ năm câu, nó bị từ chối - các câu hỏi được cố định khi phiên bắt đầu, nên
cách tiếp tục là kết thúc phiên và bắt đầu một phiên khác với nhiều câu hỏi hơn. Một bước vẫn sẽ kiểm thử ít hơn
bị từ chối kèm số câu cần thêm, và điểm dừng của nó nói rõ điều đó trong `next_step_blocked` - trong
phiên, danh sách các phiên đang chờ và thông báo.

`held_out` của mỗi lần thử trong phiên cho biết
nó được đo trên bao nhiêu câu hỏi: do lần kiểm tra của nó đếm, trước đó do
phân tích hoặc lần rút đếm. Ước tính lúc bắt đầu cho biết `held_out` của lần thử đầu tiên
trước khi phiên tồn tại, được đếm theo cách phân tích của nó sẽ đếm.

Một phiên mà **Thử lần nữa** sẽ bị từ chối sẽ cho biết lý do trước khi ai đó bấm,
trong `try_again_blocked`: `nothing_to_learn` khi không còn câu trả lời nào mà lần thử tiếp theo sẽ
đọc vẫn thất bại, hoặc `missing_holdout` kèm số câu hỏi mà một lần
thử nữa còn cần. Việc cho biết điều này không tốn phí.

Helper đọc câu trả lời cho
các câu hỏi khác của một lần thử, không bao giờ đọc những câu được giữ lại. Vì các lần thử
được đo trên những câu hỏi khác nhau, bước kết quả so sánh chúng theo mức thay đổi của mỗi lần
so với mốc so sánh riêng của nó - số mới sửa được trừ số mới làm hỏng, trên số câu hỏi
nó đã giữ lại - và tỉ lệ đạt của một lần thử nằm trong phần chi tiết. Lần thử tốt nhất
là lần có kết luận tốt nhất, sau đó là mức thay đổi như vậy lớn nhất.

Sau bước kết quả, `/{run_id}/rounds/{number}/select` biến một lần thử đã đo thành
ứng viên đang chờ, sau khi kiểm tra phiên bản gốc hiện tại và quyền truy cập. Phân bổ
tùy chọn có các thao tác riêng `.../attribution/estimate` và `.../attribution`.
Việc bắt đầu cần `confirmed: true` và `estimate_usd` đã xem lại; một ước tính mới
cao hơn sẽ bị từ chối. Nó kiểm thử riêng từng thay đổi đang chờ so với cùng phiên bản gốc và
các câu hỏi của lần thử. Chi phí được tính vào budget của phiên. Phân bổ không
chấp nhận, xuất bản hay thay thế kết luận tổng hợp của lần thử.

### Trình hướng dẫn Cải thiện { #the-improve-wizard }

Mở **Cải thiện** từ thanh công cụ **Đánh giá** của agent, từ huy hiệu **Cần chú ý** trên danh sách agent, từ thẻ trên trang Tổng quan hoặc từ thẻ **Lỗ hổng tri thức** của agent. Khi phiên bản đã xuất bản hiện tại có câu trả lời bị đánh giá thấp hoặc run thất bại trong 30 ngày gần nhất, nút Cải thiện mang một chấm chú ý. Thẻ **Cải thiện đang chờ bạn** trên trang Tổng quan liệt kê các phiên đang chờ quyết định.

Cùng chấm đó đánh dấu các thẻ của agent đang có việc chờ bạn. **Đánh giá** mang chấm vì những lý do trên, vì một bộ đánh giá không đạt hoặc một phiên Cải thiện đang chờ bạn, còn **Lỗ hổng tri thức** mang chấm khi có lỗ hổng đang mở; di chuột lên thẻ, hoặc trình đọc màn hình, sẽ cho biết lý do. Một agent được đánh dấu **Cần chú ý** trên danh sách agent hoặc trên thẻ Tổng quan sẽ mở ở thẻ **Đánh giá**.

Mọi nút **Cải thiện** đều mở phiên đang mở của agent - đang làm việc, đang chờ bạn, ở bước kết quả, hoặc đã dừng hay thất bại - và bắt đầu một phiên mới khi phiên đó đã được giữ làm bản nháp, xuất bản, hủy bỏ, hủy hoặc đóng, sau đó phiên cũ nằm trong [lịch sử cải thiện](#improvement-history) của agent. **Kết thúc và bắt đầu phiên mới** bên cạnh một phiên đang mở sẽ kết thúc phiên đó trước.

Một phiên nằm ở `/agents/<agent>/improve/<session>`; có thể đóng trang và mở lại trong lúc công việc vẫn tiếp tục. Mỗi màn hình chỉ yêu cầu tối đa một quyết định, nêu tên ai đã quyết định điều gì trên đó, và để các tùy chọn nâng cao trong **Hiện chi tiết**. Mỗi màn hình mở đầu bằng các con số và biểu đồ nhỏ, mỗi trạng thái được đánh dấu bằng biểu tượng cũng như bằng màu; câu trả lời đầy đủ, trích dẫn và lý do nằm trong các thẻ có thể mở ra. Một dòng phía trên các bước cho biết trạng thái của phiên - **Đang làm việc** khi một bước đang chạy, và ở điểm dừng là điều nó đang chờ: **Đang chờ bạn: xem những gì đã sai** hoặc **Đang chờ bạn: xem xét các thay đổi** - và số tiền nó đã chi trong hạn mức.

Một bước mở ra khi nó có việc để hiển thị hoặc có quyết định cần hỏi; trang đi theo bước mà phiên đang ở, và sau khi bạn mở một bước khác, **Về bước hiện tại** sẽ đưa trang trở lại. Ở một điểm dừng, phần chân trang chứa bước tiếp theo kèm giá, ví dụ **Bước tiếp theo: viết các thay đổi · khoảng $0.04**; không có gì được chi trước khi bạn bấm. Khi giá đã thay đổi kể từ lúc hiển thị, chân trang sẽ báo - **Giá đã đổi thành khoảng $0.05. Bấm lần nữa để tiếp tục.** - và khi bước đó tốn nhiều hơn số tiền phiên còn lại, nó đề nghị tăng hạn mức của phiên ngay tại đó.

**Bắt đầu.** Cải thiện mở một hộp thoại trên Agent Builder. Chọn dataset trong biểu mẫu chính; bộ câu hỏi kiểm thử riêng của agent được chọn sẵn khi có. Số lượng phản hồi tóm tắt bằng chứng. Khi không có bộ phù hợp, **Viết câu hỏi kiểm thử giúp tôi** ước tính chi phí tạo câu hỏi từ các câu trả lời đã được đánh giá và các chủ đề chưa có ví dụ trước khi viết bất cứ thứ gì.

Chi phí phân tích và hạn mức chi tiêu cho cả phiên hiện ra trước nút **Bắt đầu cải thiện**. Mỗi bước sau có ước tính riêng và chờ quyết định của bạn. **Hiện chi tiết** chứa ô nhập hạn mức chi tiêu, phân bố câu hỏi, bài kiểm thử của phiên bản hiện tại và một liên kết đến cài đặt helper của dataset. Phiên đang chạy mở trang riêng của nó sau khi bạn bắt đầu. Đóng hộp thoại thiết lập sẽ quay về agent; các liên kết `/improve/new` hiện có mở cùng hộp thoại đó.

1. **Hiểu vấn đề.** Một câu và một thanh đếm số vấn đề cần sửa trong agent hoặc các skill của nó và thông tin còn thiếu trong kho tri thức; khi một lần thử đã được kiểm tra, một dòng nêu tên các tiêu chí vẫn thất bại mà helper quy cho một skill, những tiêu chí này được sửa trong skill chứ không phải trong chỉ dẫn của agent. Các ví dụ có thiếu sót thuộc cùng một chủ đề lỗ hổng tri thức tạo thành một thẻ, và một câu hỏi được hỏi cả dưới dạng câu hỏi kiểm thử lẫn trong một cuộc trò chuyện cũng vậy. Một thẻ hiển thị câu hỏi và mở ra câu trả lời, các bình luận, cách một câu trả lời kiểm thử được chấm - điểm giám khảo cho từng tiêu chí, và từng quy tắc có được đáp ứng không - và vì sao nó được tính: các điểm nó không đạt, một người đã đánh giá nó thế nào, và vì sao bộ phân loại xếp nó vào đó. Các câu trả lời được đánh giá cao, hoặc những câu mà bộ phân loại không thấy lỗi gì, được tự động xếp vào **Không phải vấn đề cần sửa**; không có gì ở bước này được đặt bằng tay. Một câu trả lời có chủ đề đã được một tài liệu bao quát kể từ đó được tính vào **Đã có trong kho tri thức**, kèm tài liệu đó và ngày nó được thêm: không còn gì để soạn nháp cho nó. Phiên luôn dừng ở đây; **Bước tiếp theo: viết các thay đổi** yêu cầu helper đưa ra thay đổi.
2. **Thay đổi.** Có bao nhiêu thay đổi được đề xuất và bao nhiêu được đưa vào, rồi từng thay đổi dạng diff với Cần sửa, Lý do và Dựa trên được thu gọn bên dưới. Ở điểm dừng, mỗi thay đổi có **Đưa thay đổi N vào bài kiểm thử**, trong đó ít nhất một ô phải được đánh dấu, và **Đổi cách diễn đạt**, để kiểm thử cách diễn đạt của bạn thay cho của helper: thay đổi khi đó được đánh dấu **Do bạn diễn đạt lại**, và **Quay lại cách diễn đạt đề xuất** hoàn tác việc đó. **Bước tiếp theo: kiểm thử các thay đổi đã chọn** bắt đầu bài kiểm thử, được báo giá ở mức tối đa có thể tốn, kèm mức nhiều khả năng tốn nhất ở bên dưới - một bài kiểm thử hỏi lại khoảng một nửa số câu trả lời được giữ lại mà nó có thể hỏi lại, không tính lần lặp lại dành cho kết quả chưa kết luận được; trong lúc nó chạy, danh sách có thể đọc nhưng không thể thay đổi. Các bản nháp tri thức tạo thành cột riêng, chứa những bản nháp mà ai đó đã yêu cầu. Khi không tìm thấy thay đổi nào, màn hình liệt kê những gì mỗi lần thử đã thử.
3. **Kiểm tra.** Agent như hiện nay và agent đã thay đổi trả lời cùng các câu hỏi trong một bài kiểm thử, mỗi bên có một thanh cho biết đã đi được bao xa; câu trả lời từ một bài kiểm thử chạy trước khi phiên bắt đầu sẽ lấp đầy ngay thanh của phiên bản hiện tại. Sau đó là các giai đoạn, mỗi giai đoạn được đánh dấu đã xong, đang chạy hoặc chưa bắt đầu: hỏi, chấm điểm, và hỏi lại những câu trả lời có kết quả thay đổi. Bài kiểm thử tự chạy và kết quả mở ra khi xong. **Mở toàn bộ lần kiểm tra** dẫn đến lần chạy đánh giá.
4. **Kết quả.** Điều phiên đi đến được nêu đầu tiên, bằng những câu dựng từ các kết luận - lần thử nào làm agent tốt hơn, hoặc không lần nào làm được và lần nào làm agent tệ hơn - cùng các chủ đề còn thiếu trong kho tri thức và vì sao phiên dừng. Một câu hỏi chỉ đạt khi mọi tiêu chí dùng để chấm nó đều đạt, nên một lần thử sửa được một tiêu chí trong khi các tiêu chí khác vẫn thất bại sẽ không làm câu hỏi nào đổi trạng thái: kết luận của nó là **Tốt hơn theo tiêu chí**, câu kết luận nêu tên từng tiêu chí kèm số câu hỏi được giữ lại đạt tiêu chí đó trước và sau - *Lần thử 1 đã làm Quote Builder tốt hơn ở 1 tiêu chí: price break 9/40 → 40/40* - rồi đến các tiêu chí vẫn thất bại, kèm skill mà helper quy từng tiêu chí cho - *Chưa có thêm câu hỏi nào đạt, vì các tiêu chí khác vẫn thất bại: validity (skill “Quote rules”)*. Một lần thử như vậy là ứng viên đã kiểm tra giống như một lần thử tốt hơn. Một lần thử làm một tiêu chí tệ đi trong khi không câu hỏi nào bị hỏng là **Tệ hơn theo tiêu chí** và được nêu theo cùng cách, và một lần thử tốt hơn nhưng cũng làm một tiêu chí tệ đi sẽ nói rõ điều đó bên cạnh những gì nó sửa được. Các tiêu chí được đếm theo [họ](evals.md#a-flip-is-confirmed-before-it-counts), nên mọi lần kiểm tra cùng một điều trên các test case sẽ dịch chuyển cùng nhau. Một họ tiêu chí mà helper quy cho một skill và bị tệ đi không làm lần thử bị coi là tệ hơn: câu kết luận nói rằng agent nay tuân theo skill sát hơn và skill mới là thứ cần sửa. Một lần thử đã làm hỏng câu hỏi vẫn nêu tên các họ tiêu chí mà nó làm tốt hơn, để phần có ích có thể được giữ lại bằng cách thử lần nữa kèm một ghi chú. Các con số có thêm **Tiêu chí đạt**, mức độ thường xuyên các tiêu chí đạt trước và sau trên các câu hỏi được giữ lại, và **Vẫn bị một skill cản trở**, bao nhiêu tiêu chí vẫn thất bại vì một skill và đó là skill nào. Cả hai chỉ tính sự dịch chuyển của một tiêu chí khi việc hỏi lại đã xác nhận nó, như với toàn bộ câu hỏi; khi đã quyết định, nó cho biết lần thử nào được xuất bản thành phiên bản nào, hoặc được giữ làm bản nháp. Dưới **Bạn có thể làm gì** có một thao tác chính: **Xem xét và chấp nhận các thay đổi** khi có một ứng viên đã kiểm tra đang chờ, **Thử lần nữa** khi còn lần thử hoặc budget, **Soạn nháp những mục bạn cần** khi chỉ còn thiếu tri thức, và trường hợp còn lại là **Kết thúc mà không thay đổi**, bên cạnh **Bắt đầu phiên mới** và một gợi ý thêm câu hỏi kiểm thử ở những chỗ agent trả lời kém. Một bước thất bại đưa ra **Thử lại bước này trong hạn mức chi tiêu** trước tiên. Khi đã đo hai lần thử trở lên, **Giữ lần thử nào** liệt kê chúng với lần được giữ đã được đánh dấu; chọn lần khác sẽ yêu cầu **Giữ lần thử N**, và một lần thử không tốt hơn trước tiên cho biết việc chấp nhận nó phải trả giá gì - những câu hỏi nó làm hỏng, những tiêu chí nó làm tệ đi, hoặc rằng nó không mang lại lợi ích đo được nào. Một phiên đã quyết định liệt kê chúng mà không cho chọn. **Thử lần nữa** nhận một **Ghi chú cho helper** tùy chọn - cần thay đổi hoặc giữ lại gì - và báo giá trước khi bắt đầu; lần thử mới dừng ở **Thay đổi**. Một bước bị dừng vì người thực hiện nó mất quyền truy cập cần thiết sẽ đưa ra **Tiếp tục bước này bằng quyền của tôi**, cho bất kỳ ai có thể bắt đầu một phiên. Sau đó là các con số: mới sửa được và mới bị hỏng chỉ tính những thay đổi được xác nhận bằng cách hỏi lại, với những thay đổi chưa được xác nhận ghi chữ nhỏ bên dưới - đã thay đổi một lần, nhưng không thay đổi giống vậy khi được hỏi lại, và con số chủ đề thiếu tri thức dẫn đến danh sách của chúng. Mỗi lần thử là một hàng thu gọn - kết luận, những gì nó sửa được và làm hỏng so với mốc so sánh riêng trên số câu hỏi nó giữ lại, bao nhiêu tiêu chí tốt hơn hoặc tệ hơn, chi phí viết và kiểm thử - tổng của phiên, kể cả phân tích, nằm phía trên danh sách - và lần thử tốt nhất được đánh dấu - hoặc, khi một người đã chọn một lần thử không tốt hơn, được đánh dấu là đã chọn. Mỗi lần thử giữ lại câu hỏi riêng, nên các lần thử được so sánh theo mức thay đổi chứ không theo tỉ lệ đạt, thứ chỉ xuất hiện trong phần chi tiết của hàng. Một hàng mở ra các thanh số câu hỏi được xử lý tốt trước và sau, một bảng mọi tiêu chí với số lần đạt trước và sau cùng thay đổi đã xác nhận, chi phí mỗi câu trả lời khi nó dịch chuyển, và từng câu hỏi bị thay đổi với câu trả lời trước và sau; một thay đổi mà các câu trả lời lặp lại chưa xác nhận nằm dưới **Chưa xác nhận**, chỉ được đánh dấu là có thể đã sửa hoặc có thể đã hỏng. Một thanh chỉ có màu xanh hoặc đỏ khi thay đổi đã được xác nhận bằng cách hỏi lại; nếu không nó giữ màu xám, và chênh lệch một câu hỏi, hoặc các thanh chỉ theo hướng ngược nhau, được coi là nằm trong mức nhiễu. Trong **Hiện chi tiết** của hàng: **Chúng tôi đã đo như thế nào**, một câu cho biết helper đã thấy bao nhiêu câu hỏi và bao nhiêu câu được giữ lại để quyết định kết quả; **Thay đổi nào có ích?** khi lần thử thực hiện từ hai thay đổi trở lên, kèm chi phí kiểm thử riêng từng thay đổi; và, chỉ khi phiên có một bản nháp để kiểm thử, **Kiểm tra xem bản nháp có giúp ích không**, như thể tìm kiếm đã tìm thấy nó hoặc qua tìm kiếm thật. Khi các lần kiểm tra chỉ là nhiễu - câu trả lời được chấm theo cả hai hướng khi hỏi lại trong một lần thử, hoặc phiên bản hiện tại cho điểm khác nhau giữa các lần thử trên những câu hỏi được giữ lại mà chúng dùng chung - và không lần thử nào tốt hơn, thẻ trước tiên cho biết bài kiểm thử không thể phân biệt phiên bản tốt hơn với phiên bản tệ hơn, đưa ra những cách làm nó đáng tin cậy - tiêu chí chấm có-hoặc-không thay vì thang điểm, một quy tắc cho độ dài và định dạng thay vì giám khảo, thêm câu hỏi cho đến khoảng 30 câu được giữ lại, một model giám khảo mạnh hơn - và liệt kê các câu hỏi được chấm theo cả hai hướng cùng điểm của mỗi lần thử. Bên cạnh một lần thử tốt hơn, thẻ chỉ ghi chú về nhiễu. Các lần thử dùng chung ít hơn năm câu hỏi được giữ lại không được so sánh về nhiễu, và thẻ nói rõ điều đó. Hai lần thử liên tiếp không thay đổi gì, hoặc không chấm điểm được một cách đáng tin cậy, sẽ nhận một gợi ý rằng thêm một lần nữa có lẽ không giúp ích; phiên không bao giờ tự dừng trước giới hạn số lần thử, và thẻ chỉ nêu giới hạn đó khi đã chạm tới. Xem [khi bản thân việc chấm điểm dịch chuyển](evals.md#a-flip-is-confirmed-before-it-counts) và [câu trả lời ổn định đến mức nào](evals.md#how-steady-the-answers-are).
5. **Chấp nhận.** Các con số cho biết phiên bản mới sửa được gì, làm hỏng gì và tốn bao nhiêu mỗi câu trả lời, và nó được kiểm thử trên bao nhiêu câu hỏi, với chi phí mỗi câu trả lời so với phiên bản hiện tại trên các câu hỏi được giữ lại. Bên dưới là thay đổi đang được chấp nhận, đúng như khi được đo - cách diễn đạt của một người được đánh dấu **Do bạn diễn đạt lại**. Một lần thử không tốt hơn lặp lại cảnh báo từ bước kết quả, để ô kiểm tra tự động ở trạng thái không đánh dấu và đặt **Giữ làm bản nháp** làm lựa chọn đầu tiên; một lần thử tốt hơn theo tiêu chí không được gọi là tốt hơn, mà thay vào đó lặp lại những gì nó đã sửa được và những gì vẫn thất bại. Các chủ đề mà phiên này thấy vẫn còn thiếu trong kho tri thức được đếm - kèm số chủ đề có bản nháp sẵn sàng để thêm và số chủ đề có bản nháp đã lỗi thời - và được liệt kê cùng các câu hỏi của chúng. Phiên không tự soạn nháp chủ đề nào: mỗi chủ đề đưa ra **Soạn nháp** kèm chi phí tối đa của một bản nháp, hiển thị **Đang soạn…** trong khi viết, và khi đã soạn xong thì đưa ra **Xem lại và thêm** hoặc **Để sau**, thao tác này gác chủ đề lại trong phiên (`PUT /{run_id}/topics/{topic_id}/later`). Mỗi nơi mọi người dùng agent cho biết nơi đó chuyển ngay, chuyển sau khi lần kiểm tra tự động đạt hay ở lại phiên bản hiện tại. Sau đó là **Xuất bản phiên bản N** hoặc **Giữ làm bản nháp**. Lựa chọn nào cũng kết thúc phiên, và bước này khi đó cho biết điều đã được quyết định, bởi ai và khi nào, kèm liên kết đến phiên bản và thay đổi trong cách diễn đạt đã được chấp nhận; **Thay đổi** khi đó liệt kê mọi lần thử. Khi không có gì để chấp nhận, bước này bị bỏ qua.

Một liên kết đến một bước không còn tồn tại - `?step=testSet` hoặc `?step=today` - sẽ mở bước đã thay thế nó, **Hiểu vấn đề** hoặc **Kiểm tra**, mà không thêm mục lịch sử.

Một đề xuất hoặc lần đánh giá thất bại có thể được thử lại một cách rõ ràng bằng `/{run_id}/retry`; bấm nhiều lần không tạo thêm tiến trình con. Các lần thử lại tự động của job không bao giờ lặp lại một lệnh gọi có trả phí. Quyết định của con người cập nhật phiên thành accepted, published hoặc rejected. Thao tác `/{run_id}/finish` đã xác nhận sẽ chấp nhận các thay đổi đã kiểm tra được chọn, theo cách diễn đạt của riêng bạn nếu bạn đã đưa ra, và tùy chọn xuất bản trong cùng giao dịch.

Một phiên được giữ làm bản nháp là đã kết thúc: hãy xuất bản bản nháp bằng nút **Xuất bản** của chính agent, và khi phiên bản đó chính là phiên bản mà phiên đã đo, nó được ghi lại trên phiên. Việc kết thúc có thể thiết lập một bộ đánh giá chạy khi xuất bản với số hồi quy cho phép bằng không. Quyền thông thường và kiểm tra hợp lệ khi xuất bản vẫn áp dụng, và các môi trường có guard chờ các lần kiểm tra của chúng. Các thay đổi bị sửa sau bài kiểm thử phải được kiểm thử lại.

Ước tính của phiên bao gồm việc phân loại các câu trả lời trò chuyện kém và các câu trả lời huấn luyện thất bại đối chiếu với các kho tri thức có thể ghi được gắn với agent, và nhóm những chỗ thiếu sót của chúng thành các [chủ đề](knowledge-gaps.md#topics). Nó không bao gồm bản nháp nào: một bản nháp chỉ được viết khi có người yêu cầu, và được tính phí như run đó. Mỗi bước kiểm tra lại toàn bộ ước tính của nó trước khi bắt đầu. Chỉ các cuộc trò chuyện nguồn đã cố định, chưa bị xóa và các câu trả lời huấn luyện mà phiên học từ đó mới đến được bước phân loại hoặc nhóm; một câu trả lời huấn luyện thiếu tri thức vẫn là bằng chứng về agent, và văn bản được giữ lại không bao giờ đến được các helper này.

Một câu trả lời huấn luyện thất bại chỉ vì thiếu những khóa mà không nguồn nào của agent chứa, theo báo cáo [độ bao phủ khóa](datasets.md#key-coverage) của agent cho dataset đó, được tính vào phần thiếu tri thức chứ không phải lỗi của agent. Helper đọc đó là những khóa nào, theo nhãn, và rằng người dùng phải cung cấp chúng: không thay đổi chỉ dẫn nào làm được việc đó.

Một bộ phân loại thất bại được hiển thị rõ ràng, để các cuộc trò chuyện nguồn vẫn dùng được, và phiên vẫn dừng ở **Hiểu vấn đề**. Một phiên chỉ cần tri thức sẽ dừng và liệt kê các chủ đề còn thiếu trong kho tri thức, để bạn soạn nháp những chủ đề bạn muốn, mà không tạo một phiên bản agent rỗng. Một bản nháp trở nên lỗi thời khi một tài liệu được thêm vào kho tri thức sau khi bản nháp được viết, và **Soạn lại** sẽ viết lại nó (xem [Soạn nháp nội dung còn thiếu](knowledge-gaps.md#drafting-the-missing-content)). Kiểm tra một bản nháp vẫn cần ước tính và xác nhận riêng; việc thêm nội dung vẫn là một quyết định riêng của con người.

Một quyết định review của con người và việc rút lại quyết định đó sẽ tính lại lần thử đang được đo hiện tại trong cùng giao dịch với kết quả bài kiểm thử và bộ đánh giá. Lần thử đã chọn và khoản chi của nó giữ nguyên. Các phép đo trước đó và các lần kiểm tra từng thay đổi riêng không thể thay thế kết luận tổng hợp hiện tại. Không có lệnh gọi model mới, lần xuất bản hay việc chuyển môi trường nào theo sau một review. Nếu người yêu cầu ban đầu không còn đọc được phép so sánh, lần thử đã lưu sẽ trở thành chưa kết luận được thay vì giữ kết luận xanh. Các sự kiện dataset trực tiếp làm mới các chế độ xem bài kiểm thử, bộ đánh giá, phiên và môi trường.

Thanh bước phân biệt công việc đã hoàn tất, công việc đang chạy, các bước cần bạn quyết định, công việc bị bỏ qua và các bước chưa bắt đầu. Chọn bất kỳ bước nào để xem nó; việc này không bắt đầu một thao tác có trả phí. Mở lại một phiên sẽ hiển thị công việc hiện tại của nó, trong khi thanh vẫn giữ trạng thái đã ghi của từng bước. Trên điện thoại, bước hiện tại và trạng thái của nó hiện bên dưới các điểm đánh dấu.

**Tăng hạn mức và tiếp tục** xuất hiện ở nơi một bước có báo giá không vừa. Một ước tính đầy đủ mới và việc xác nhận diễn ra trước khi chi thêm; các nguồn, câu hỏi đã ghim và giới hạn số lần thử giữ nguyên. Thử lại một bước thất bại vẫn nằm trong cùng lần thử. Một bài kiểm thử được tiếp tục chỉ giữ chỗ cho các phép đo còn lại, kể cả lần lặp lại chưa kết luận được còn lại nếu có.

**Kết thúc mà không thay đổi** ở bước kết quả, **Hủy bỏ** ở các bước khác, xác nhận việc bỏ qua chỉ các đề xuất đang chờ của phiên này. Nó để yên các lô khác và từ chối hoàn tác một thay đổi đã áp dụng. Báo giá không thông báo việc ghi nào; các quyết định đã xác nhận làm mới các trang agent đang mở.

#### Lịch sử cải thiện { #improvement-history }

Thẻ **Lịch sử** của agent liệt kê các phiên cải thiện của nó, mới nhất trước: mỗi phiên bắt đầu khi nào và do ai bắt đầu, lần thử được chọn đo được thế nào, điều gì đã được quyết định và tốn bao nhiêu.

Một phiên đã kết thúc - được giữ làm bản nháp, xuất bản, hủy bỏ, hủy, hoặc đóng vì điểm xuất phát đã thay đổi hoặc không ai tiếp tục trong bảy ngày - mở trình hướng dẫn ở chế độ chỉ đọc: mọi bước và chi tiết đều có thể mở, nhưng không thể thay đổi hay trả phí gì. Bước cuối cùng cho biết điều gì đã được quyết định, bởi ai và khi nào, liệt kê các thay đổi nó đã đo đúng như khi được quyết định, cho biết kết cục của từng tài liệu tri thức mà nó đã soạn nháp và liệu một lần kiểm tra tự động có bảo vệ agent hay không.

Một phiên đang chờ bạn, ở bước kết quả, đã dừng hoặc thất bại vẫn còn mở: **Cải thiện** và mục của nó trong lịch sử đưa bạn trở lại phiên đó, để thực hiện bước tiếp theo, tăng hạn mức và tiếp tục, chọn một lần thử, thử lại bước thất bại hoặc hủy bỏ nó.

API trả về `409` cho mọi thay đổi trên một phiên đã kết thúc, ngoại trừ việc lặp lại thao tác hủy hoặc hủy bỏ đã kết thúc nó. `GET /{run_id}/changes` đọc các thay đổi mà lần thử được chọn đã đo. Đọc một phiên cần quyền đọc agent và `runs:view`; thay đổi hoặc bắt đầu một phiên cần thêm quyền sửa agent.

#### Hỏi Architect { #asking-the-architect }

[Architect](console.md#the-assistant) đọc các phiên, các lần chạy kiểm thử và
câu hỏi kiểm thử của một agent, và giải thích một kết quả bằng lời đơn giản: một lần thử đã sửa được gì và
làm hỏng gì, một thay đổi có được xác nhận bằng cách hỏi lại hay không, và các câu hỏi được giữ lại
đã dịch chuyển thế nào. Nó dẫn liên kết đến trình hướng dẫn thay vì kể lại.

Ở mỗi điểm dừng, nó cho biết phiên đã tìm thấy gì, bước tiếp theo làm gì và tốn
bao nhiêu. Nó chỉ bắt đầu một phiên, chạy bước tiếp theo, thử lần nữa, chọn một lần thử,
chấp nhận, xuất bản hoặc kết thúc một phiên khi bạn yêu cầu; một phiên do nó bắt đầu có thể
được tiếp tục trong trình hướng dẫn, và ngược lại.

Khi được hỏi nên làm gì, nó đề xuất một bước và hỏi trước. Mọi thay đổi nó thực hiện
đều chờ bạn phê duyệt trên một thẻ, sau một câu nói rõ là gì và vì sao;
việc bắt đầu hiển thị chi phí phân tích và hạn mức chi tiêu cho cả
phiên, và mọi bước sau hiển thị giá riêng. Nó gọi chính các thao tác của trình hướng dẫn
với danh nghĩa của bạn, nên các kiểm tra như nhau vẫn áp dụng: một agent đã thay đổi sẽ từ chối việc
chấp nhận, một môi trường có guard chờ lần kiểm tra của nó, và nhật ký kiểm toán ghi lại
bạn, với thông tin xác thực của Architect được nêu bên cạnh bạn.

### Tìm kiếm nhiều biến thể { #searching-many-variants }

Một phiên có thể tìm kiếm nhiều phiên bản chỉ dẫn của agent thay vì yêu cầu
một đề xuất cho mỗi lần thử. Chọn **Tìm kiếm biến thể** khi bạn bắt đầu Cải thiện,
hoặc gửi POST `mode: "search"` kèm thiết lập `search` tới ước tính và tới thao tác bắt đầu.
Tìm kiếm cần ít nhất mười câu hỏi huấn luyện trong dataset. Nếu ít hơn, tùy chọn
bị tắt và API trả về `422`.

Sau **Hiểu vấn đề**, bước tiếp theo chạy tìm kiếm. Helper viết vài phiên bản
chỉ dẫn hoàn chỉnh mỗi lượt. Mỗi phiên bản trả lời cùng một
lần rút câu hỏi huấn luyện của lần thử, và câu trả lời của nó được chấm điểm. Helper
sau đó viết các phiên bản tiếp theo từ những phiên bản tốt nhất và các câu hỏi chúng vẫn
thất bại. Tìm kiếm không bao giờ đọc các câu hỏi được giữ lại cho lần kiểm tra.

Tìm kiếm kết thúc khi hết budget riêng của nó, khi chạm giới hạn biến thể (`max_variants`, mặc định 40),
hoặc sau những vòng không tìm được gì tốt hơn (`patience`, mặc định 3).
Biến thể tốt nhất vượt được chỉ dẫn hiện tại sẽ đến bước **Thay đổi** dưới dạng
các thay đổi thông thường, và việc kiểm tra, kết quả và chấp nhận nó diễn ra như với mọi lần thử.
Điểm từ tìm kiếm là tỉ lệ các kiểm tra bắt buộc đạt trên các câu hỏi
huấn luyện. Nó không phải là một kết luận. Tại **Thay đổi**, trước lần kiểm tra,
`PUT /{run_id}/search/choice` với `variant_id` đưa một trong ba biến thể tốt nhất
khác vào thay thế. Khi không biến thể nào vượt được chỉ dẫn hiện tại, phiên
dừng với `no_variant`.

Tìm kiếm có budget riêng, `search.budget_usd`, nằm trong hạn mức của phiên,
và ước tính lúc bắt đầu cộng khoản đó và lần kiểm tra biến thể nó tìm được vào
tổng. Một biến thể chỉ bắt đầu khi ước tính của nó vừa với phần còn lại. Mỗi câu trả lời
bị giới hạn ở mức gấp đôi phần của nó trong ước tính đó, nên tìm kiếm có thể vượt
budget tối đa bằng đúng một biến thể mà nó đang chấm điểm. Phiên hiển thị khoản
tìm kiếm đã chi tách biệt với phần còn lại.

Chỉ người có thể bắt đầu phiên - có quyền sửa agent,
`runs:view` và quyền chạy dataset - mới đọc được văn bản của các biến thể, vốn
được viết từ các câu hỏi của dataset; bất kỳ ai khác chỉ thấy các con số. Một câu hỏi
mà một biến thể không trả lời được hoặc không được chấm điểm được tính là thất bại. Một lần tìm kiếm không
có tiến triển trong một giờ sẽ thất bại vì bị treo và có thể được thử lại.

Theo mặc định, giám khảo của dataset chấm các biến thể trên model riêng của nó;
`grading_model_profile_id` cho phép chấm chúng trên một model rẻ hơn hoặc chạy cục bộ. Lần
kiểm tra sau **Thay đổi** luôn chấm bằng giám khảo của dataset. Câu trả lời của một biến thể
không phải là lần chạy đánh giá: chúng không xuất hiện trên thẻ Đánh giá cũng như trong
các phép so sánh, và phiên hiển thị chi phí của chúng. Các job của tìm kiếm chạy lần lượt từng job một
cho mỗi tổ chức, không chiếm suất của các lần chạy đánh giá. Tìm kiếm nội dung của một
skill hiện chưa khả dụng.

### Đề xuất một skill mới { #proposing-a-new-skill }

Trợ lý có thể đề xuất **Nên tạo một skill** khi một quy trình dùng lại được xuất hiện trong ít nhất ba câu trả lời bằng chứng khác nhau. Mỗi đoạn văn làm căn cứ phải xuất hiện trong chính câu trả lời; chỉ bình luận của người đọc thì không đủ để xác lập một quy trình lặp lại. Thẻ hiển thị tên, mô tả, toàn bộ nội dung, lý do và bằng chứng đã xác minh của skill. Một lần kiểm tra chỉ gắn một skill tạm thời vào ứng viên: không có hàng skill hay phiên bản đã xuất bản nào được tạo.

**Chấp nhận** tạo skill riêng tư và gắn nó vào bản nháp của agent trong cùng giao dịch. Việc này cần `skills:edit` cùng với quyền sửa agent. Khi không có quyền tạo, đề xuất vẫn đọc và kiểm thử được, nhưng nút Chấp nhận giải thích vì sao nó bị vô hiệu. **Bỏ qua** không tạo gì. **Hoàn tác** gỡ việc gắn và giữ lại skill độc lập; chấp nhận lần nữa chỉ dùng lại skill đó khi tên và nội dung của nó vẫn khớp. Skill chứa bí quyết dạng văn bản và không cấp công cụ nào. Quyền dùng thêm công cụ cần các đề xuất riêng được kiểm tra theo chính sách, trong đó công cụ ghi phải có phê duyệt.

Một quy trình rút ra từ ít hơn ba câu trả lời khác nhau không được đề xuất thành gợi ý. Nó chờ trong **Cần xem xét**, dưới mục Skill mới, kèm toàn bộ văn bản. **Bỏ qua** chuyển nó sang **Đã quyết định**, và Hoàn tác đưa nó trở lại. **Tạo skill** mở một bản xem trước: tên, mô tả và nội dung có thể sửa, và một cảnh báo cho biết nó dựa trên bao nhiêu câu trả lời. **Tạo skill** trong bản xem trước tạo skill trong thư viện và gắn nó vào bản nháp của agent, không bao giờ vào một phiên bản đã xuất bản. Việc này cần cùng các quyền như Chấp nhận và không gọi model nào. Bấm lần thứ hai sẽ trả về skill đã được tạo.

Ước tính giữ chỗ cho toàn bộ nội dung đề xuất đối với mỗi câu trả lời ứng viên và các lần chạy lại để xác nhận, cộng thêm vào giá trung bình mỗi câu trả lời trong lịch sử.

### Cải thiện một skill { #improving-a-skill }

Một skill mà nhiều agent đọc được cải thiện từ trang riêng của nó, từng nhánh
một, như [Cải thiện một skill](skills.md#improving-a-skill) mô tả.

### Khi lỗi nằm ở một skill { #when-the-fault-is-in-a-skill }

Các agent khác có thể đọc cùng một skill, nên Cải thiện agent không bao giờ thay đổi skill. Helper đọc các skill của agent: tên, mô tả và phiên bản của từng skill, và toàn bộ văn bản của những skill mà bằng chứng đã dùng. Khi các run cho thấy một skill sai, helper báo cáo vấn đề cho skill đó. Nó không chép văn bản của skill vào chỉ dẫn của agent. Ước tính có tính phần văn bản skill mà helper đọc.

Một thay đổi lặp lại một đoạn 200 ký tự của một skill đã gắn sẽ bị từ chối, và một skill mới trùng tên hoặc trùng văn bản với một skill đã gắn cũng vậy. Một vấn đề được báo cáo chỉ được giữ lại khi nó nêu tên một trong các skill của agent và trích dẫn một run đã dùng phiên bản mà agent đang đọc; các trích dẫn từ run khác bị loại khỏi nó. Một run được phục vụ bằng phiên bản cũ hơn, hoặc bằng một nhánh rẽ khác, không phải là bằng chứng chống lại văn bản mà helper đọc.

Một tiêu chí chỉ thuộc về skill khi một dòng của skill nêu sai giá trị hoặc quy tắc, khiến agent không thể sửa mà không mâu thuẫn với skill - *Quotes are valid for 30 days* so với một tiêu chí yêu cầu 14. Helper chép dòng đó kèm vấn đề, và vấn đề chỉ giữ tiêu chí khi văn bản của skill có chứa dòng đó, không tính khoảng trắng, ký hiệu danh sách và chữ hoa chữ thường.

Khi skill chỉ đơn giản là không nói gì, hoặc chỉ nói không thêm các phần khác, và những dữ kiện mà tiêu chí cần có trong chỉ dẫn, ngữ cảnh hoặc tri thức của agent, tiêu chí vẫn thuộc về agent: helper đề xuất thay đổi agent, và vẫn có thể báo cáo vấn đề của skill như một lời khuyên. Chỉ các tiêu chí của riêng skill mới được kết luận gạt sang một bên và đếm dưới **Vẫn bị một skill cản trở**.

Bước Thay đổi liệt kê các vấn đề này dưới **Thuộc về một skill**. Mỗi thẻ hiển thị các vấn đề kèm trích dẫn, và số agent đọc cùng dòng đó của skill. **Cải thiện X** mở Cải thiện riêng của skill, với các vấn đề của phiên này làm bằng chứng khởi đầu. Nếu agent theo một nhánh rẽ, Cải thiện đó làm việc trên nhánh rẽ; các vấn đề của một agent được ghim sẽ chuyển về nhánh chính. Khi không có quyền sửa skill, thẻ khuyên hỏi người có quyền đó.

Các câu trả lời huấn luyện thất bại mà phiên này đã đọc và có dùng skill cũng được tính là bằng chứng của skill: các câu hỏi kiểm thử từ phần huấn luyện đã lưu trong dataset của chính phiên, thứ mà một lần kiểm tra skill không bao giờ đo. Một Cải thiện skill được bắt đầu theo cách này không còn cần các câu trả lời trò chuyện bị đánh giá thấp để khởi động; người gọi không được phép chạy dataset đó sẽ không đọc được câu trả lời nào trong số đó.

Khi agent đi sau nhánh chính, một thẻ **Cập nhật lên vN** hoặc **Bắt kịp nhánh rẽ** mở trang của skill. Nếu không đọc được các skill, mục này nói rõ điều đó thay vì biến mất.

### Kiểm tra một bản nháp tri thức { #checking-a-knowledge-draft }

Trong một phiên đã kết thúc, chọn một bản nháp và các câu hỏi độc lập về chủ đề của nó. Ước tính và xác nhận tách biệt với việc chấp nhận các thay đổi của agent. Bài kiểm thử so sánh **A**, các thay đổi agent đã chọn, với **B**, cùng các thay đổi đó cộng thêm bản nháp. Kết quả của nó hiển thị riêng và ghi **giả định rằng tìm kiếm tìm thấy đoạn này**: giai đoạn này chèn đoạn văn làm ngữ cảnh và không kiểm thử truy xuất.

Các test case huấn luyện, cuộc trò chuyện nguồn, lượt trò chuyện nguồn và bản sao đã chuẩn hóa của câu hỏi nguồn bị loại trừ. Cần ít nhất năm câu hỏi holdout độc lập, chấm điểm được; nếu không, bản nháp **không thể đo được** và không có lần kiểm tra trả phí nào bắt đầu. Báo giá đầy đủ bao gồm cả hai biến thể và các lần lặp lại để xác nhận, được tính vào hạn mức của phiên và gắn với bản nháp hiện tại và các câu hỏi đã chọn.

**Không có căn cứ — hãy xác minh các dữ kiện** nghĩa là bản nháp không còn tài liệu nguồn nào trong kho tri thức của nó. Một bài kiểm thử câu trả lời đạt không chứng minh được các dữ kiện của nó. Hãy dùng hộp thoại xem xét chủ đề hiện có để kiểm tra đoạn văn và thêm nó một cách rõ ràng. Việc kiểm tra không tạo tệp ngữ cảnh hay tài liệu kho tri thức nào và không xuất bản gì. Các bộ đánh giá phụ thuộc vào kho tri thức vẫn chạy sau khi một người thêm tài liệu.

Nội dung tạm thời bị xóa khi một lần kiểm tra kết thúc hoặc bản nháp của nó thay đổi. Bản nháp đã thay đổi làm mất hiệu lực kết luận cũ. Xóa dữ liệu của một người nguồn cũng xóa các câu trả lời kiểm thử, giải thích chấm điểm và manifest model được suy ra. Một phiên bị hủy cũng hủy các lần kiểm tra tri thức của nó. Các lần kiểm tra này giữ chi phí đã trả sau khi bị hủy hoặc xóa.

Bản nháp ghi lại mọi câu hỏi đầu vào dưới dạng dấu vân tay, kể cả các đầu vào không được trích dẫn. Các bản nháp cũ không có nguồn gốc đầy đủ thì không thể đo được; hãy viết một bản nháp mới trước. Các dấu vân tay này và danh tính run nguồn bị xóa cùng bản nháp khi xóa dữ liệu.

#### Kiểm tra truy xuất thật { #checking-real-retrieval }

Chọn **Kiểm thử xem tìm kiếm có tìm thấy không** để so sánh A với B bằng một lớp phủ chỉ dành cho truy xuất. Bản nháp được embed bằng model đã chọn của kho tri thức và chỉ được thêm vào các ứng viên truy vấn của kho trong lần chạy đó. Các hạn chế theo tenant, danh sách tài liệu được phép, bộ lọc nghiệp vụ, xếp hạng và giới hạn kết quả cuối cùng vẫn áp dụng. Không bảng vector, tài liệu hay tệp ngữ cảnh nào được tạo. Nội dung tạm thời bị gỡ bỏ ngay cả sau khi thất bại hoặc bị hủy.

Một lần sửa mới chỉ được tính là đã chứng minh nếu bản nháp đến được mọi câu trả lời ứng viên xác nhận thông qua phản hồi tìm kiếm cuối cùng. Nếu không, kết luận là chưa kết luận được, ngay cả khi bộ chấm điểm thích câu trả lời; các câu trả lời và điểm thực tế vẫn hiển thị. Một lỗi tìm kiếm không thể biến thành thành công chỉ vì model đã bỏ qua lỗi công cụ. Ước tính bao gồm các lần tìm kiếm embedding bổ sung và các lần lặp lại để xác nhận. Một model embedding không khả dụng hoặc chưa có giá sẽ khiến lần kiểm tra bị từ chối trước khi công việc trả phí bắt đầu. Một người vẫn phải xác minh các dữ kiện và thêm tài liệu một cách rõ ràng.

Các bài kiểm thử thủ công và việc tạo câu hỏi kiểm thử thông báo cho người yêu cầu khi chúng xong, kể cả khi thất bại. Việc giao job lặp lại không làm thông báo bị trùng. Các bài kiểm thử con của bộ đánh giá và của phiên cải thiện dùng thông báo của tiến trình cha thay thế. Tùy chọn cho các sự kiện này nằm trong **Cài đặt → Thông báo**. Các trang kiểm thử và dataset đang mở được làm mới qua luồng thay đổi trực tiếp sau khi kết quả được commit.

Bước Hiểu vấn đề của trình hướng dẫn hiển thị mẫu nguồn có giới hạn, nguyên nhân đã ghi, câu trả lời, bình luận của người đọc và liên kết đến cuộc trò chuyện. Nguyên nhân chưa biết vẫn được ghi rõ là chưa phân loại. Bước Bộ câu hỏi kiểm thử đọc phiên bản câu hỏi đã ghim của phiên, với các câu hỏi huấn luyện và câu hỏi được giữ lại được nhận diện rõ. Bước Hôm nay chỉ hiển thị mốc so sánh sau một lần kiểm tra đã hoàn tất thành công; các lần kiểm tra dở dang hoặc thất bại không bao giờ xuất hiện như một mốc so sánh đã đo. Bản xem trước nguồn cần `runs:view`, kiểm tra lại quyền xem kho tri thức hiện tại và che thông tin xác thực trong mọi trường văn bản.


Màn hình Chấp nhận nêu tên phiên bản kế tiếp và lặp lại kết quả đã đo của vòng được chọn. Lời đề nghị kiểm tra tự động chỉ xuất hiện khi agent chưa có bộ đánh giá nào. Việc xuất bản ghi danh tính và số phiên bản lên phiên, nên mở lại bước Xong sẽ dẫn đến lần xuất bản đó ngay cả sau một lần xuất bản sau này. Các phiên cũ không có thông tin ghim này hiển thị trạng thái đã lưu mà không đoán phiên bản. Việc đọc gợi ý thất bại sẽ đưa ra nút thử lại; các gợi ý đã bị thay thế được báo là không khả dụng thay vì tải mãi không xong. Các môi trường đi theo có guard chờ các lần kiểm tra của chúng và các môi trường được ghim ở lại phiên bản hiện tại.
