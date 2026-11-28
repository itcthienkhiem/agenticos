---
source_sha: "d9973864c59a"
---

# Bảng điều khiển { #the-console }

Bộ chọn model giữ nguyên phần đầu, các tab provider và ô tìm kiếm, trong khi danh sách model và danh sách provider cuộn độc lập. Khi đổi tab Tổng quan vẫn có hiệu ứng chuyển ngắn; khi vào trang Tổng quan hoặc quay lại lịch sử trình duyệt thì toàn bộ bảng không chạy hiệu ứng. Băng chuyền ảnh đại diện trong phần hướng dẫn ban đầu vẫn có sẵn bên cạnh ảnh đã tải lên, kèm gợi ý rằng việc đổi màu ảnh hưởng đến ảnh đại diện hiển thị khi không có ảnh.

**Làm mới model** trong danh mục của một provider sẽ tải lại danh sách mà vẫn giữ nội dung tìm kiếm và lựa chọn của bạn. Cạnh các model đã lưu của tổ chức, nút này tải lại các hồ sơ đã lưu. Làm mới không lưu model và không khởi chạy agent. Các điều khiển endpoint, khóa Vault, kiểu API và vùng xuất hiện khi provider hỗ trợ chúng; gói đăng ký cá nhân dùng cài đặt của tài khoản đã kết nối.

Thư viện model trong Trò chuyện giữ ô tìm kiếm thu gọn sau biểu tượng kính lúp, cạnh các tab Model và Tài khoản hoặc Khóa. Phím Escape xóa và đóng ô tìm kiếm trước khi đóng bộ chọn. Nút làm mới và số lượng model rút gọn nằm chung hàng tab; nguồn danh mục hiển thị cùng số lượng, còn chi tiết tài khoản nằm trong Tài khoản. Các model từ gói đăng ký hiện có được khôi phục đúng dịch vụ, tài khoản và model cụ thể, thay vì một lựa chọn gói đăng ký gộp chung.


Bảng gói đăng ký giữ hai giới hạn được báo cáo đầu tiên trong một bản xem trước gọn. **Chi tiết** mở rộng mọi khung thời gian, ngày đặt lại và thời điểm ghi nhận. Các thao tác với tài khoản nằm trên một hàng, còn Ngắt kết nối nằm trong menu thao tác.

Tiêu đề trang, điều khiển danh sách và tiêu đề bảng dùng chung một thứ bậc gọn. Bảng nhúng trong danh sách dùng một khung ngoài duy nhất và giữ chiều cao hàng khi đang tải. Thẻ agent mở Xây dựng ngay cả khi Đánh giá cần chú ý; chỉ báo của nó vẫn hiển thị. Lịch sử run nằm trong Hoạt động thay vì ở phía trên Builder. Phần kiểm tra run hiển thị lý do thất bại đã ghi nhận và giữ toàn bộ sự kiện thô sau các mục mở rộng. Trò chuyện giữ tên model phía trên provider hoặc tài khoản cá nhân của nó. Dự án đứng trước Xây dựng trong thanh điều hướng; Tri thức bắt đầu ở trạng thái thu gọn và mở ra khi trang của nó đang hoạt động hoặc khi bạn chủ động chọn.

Các giao diện mặc định phân biệt khung nền, thanh bên, thẻ và bảng nổi. Màu xanh dương đánh dấu liên kết và tiêu điểm bàn phím; công tắc đang bật dùng màu xanh lá. Thanh điều hướng dùng chữ thường, mục đang hoạt động dùng chữ đậm vừa. Phần tóm tắt các mục trong Builder hiển thị model hiện tại, biến, trạng thái giọng nói và tin nhắn mở đầu trước khi mở trình chỉnh sửa. Đăng nhập và khôi phục tài khoản dùng cùng kiểu tiêu đề ngắn gọn và một bảng nhận diện tĩnh.

Đề xuất mới được tạo trong Hộp thư đến kèm sẵn một yêu cầu hành động có thể gửi ngay, thay vì một câu hỏi chứa ID của mục. Với công việc lặp lại, hệ thống giữ các yêu cầu gốc cùng ngày giờ địa phương, thứ trong tuần và múi giờ, để lịch đề xuất có thể bám theo bằng chứng. Chọn một đề xuất sẽ chuẩn bị một bản nháp có thể sửa và không bao giờ tự động gửi. Trò chuyện trên điện thoại hiển thị hai prompt gợi ý; màn hình rộng hơn vẫn hiển thị bốn.

Vận hành viên có thể lập kế hoạch làm mới bằng `agenticos cmd refresh-inbox --organization-id UUID`, rồi thêm `--queue` để đưa vào hàng đợi. Model đã cấu hình và các budget hiện có vẫn được áp dụng. Chỉ những đề xuất được tạo đang mở mới bị thay thế, và chỉ sau một lần đọc hợp lệ; lần đọc thất bại hoặc bị từ chối sẽ giữ nguyên chúng. Các quyết định đã chấp nhận hoặc bỏ qua, phát hiện, hồ sơ liên kết và phê duyệt vẫn không đổi. Một quyết định được đưa ra trong lúc đang tạo sẽ hủy việc thay thế của người đó.

Các số liệu tổng hợp về mức sử dụng và chi tiêu trên trang Tổng quan dùng lại cùng một kết quả trong bộ nhớ cho cùng một khung thời gian trong tối đa 30 phút. Chúng không phải bộ đếm trực tiếp: sự kiện run không làm mới các số liệu này sau mỗi run. Tải lại toàn bộ trình duyệt sẽ bắt đầu với bộ nhớ đệm trống và hỏi lại API. Các mẫu bố cục đã lưu chỉ được yêu cầu trong chế độ xem tổ chức, nơi có các điều khiển sắp xếp chúng.

Nếu phần hướng dẫn ban đầu của tổ chức hiện tại chưa xong, **Hoàn tất thiết lập** sẽ đưa bạn về phần thiết lập có hướng dẫn. Bỏ qua lời nhắc sẽ tạm hoãn nó trong khoảng thời gian hiệu lực là 1, 3 hoặc 7 ngày (mặc định một ngày). Trạng thái hoàn tất và tạm hoãn gắn với tư cách thành viên của bạn trên máy chủ; khi đang tải hoặc kiểm tra tiến độ thất bại, hệ thống không bao giờ gắn nhãn thiết lập là chưa xong.

**Cài đặt → Hồ sơ** luôn giữ một liên kết thiết lập thủ công, kể cả khi lời nhắc đã tắt. Lời nhắc có một thao tác rõ ràng và một hình minh họa động ngắn, có giới hạn; chế độ giảm chuyển động giữ hình đứng yên. Quay lại hay không là lựa chọn của bạn: không có hướng dẫn nào tự khởi động. Trong cùng một trình duyệt, liên kết ghi nhớ bước được phép gần nhất cho tài khoản và tổ chức này mà không lưu giá trị biểu mẫu.

Phần thiết lập có hướng dẫn ghi bước hiện tại và thời điểm cập nhật vào tư cách thành viên của bạn trong tổ chức. Bảng thành viên cho biết thiết lập chưa bắt đầu, đang thực hiện hay đã hoàn tất, kèm nhãn bước dễ đọc. Tiến độ thuộc về tư cách thành viên đó; hoàn tất thiết lập ở một tổ chức không đánh dấu các tổ chức khác là hoàn tất. Trạng thái hoàn tất đã ghi trước đó vẫn hợp lệ, nhưng nội dung hồ sơ không bao giờ ngụ ý tiến độ hay hoàn tất.

Một bước hiển thị trước khi bạn chọn hoặc tham gia tổ chức sẽ không được ghi nhận là tiến độ thành viên. Ngôn ngữ và giao diện của tài khoản được lưu riêng. Trong tab Trợ lý của tổ chức, Architect và các dịch vụ trợ lý khác xuất hiện trước Trang chủ trò chuyện; biểu tượng và tiêu đề thẻ tương ứng giúp các dịch vụ dễ lướt qua hơn.

Hộp thư đến giữ cùng khung danh sách, khoảng cách hàng, dấu nguồn, kiểu chữ tiêu đề/chi tiết và cách căn thao tác theo màn hình ở các mục Tất cả, Khẩn cấp, Kết quả tác vụ định kỳ, Gợi ý và Đã xong. Đã xong giữ huy hiệu quyết định và thao tác Đưa trở lại cho các mục đã bỏ qua, với nguồn và thời gian hiển thị cả trên điện thoại. Biểu mẫu phê duyệt giữ cùng lề ngoài mà vẫn giữ các trường bắt buộc và kiểm tra quyền.

Tệp và Nguồn dùng cùng một bảng bên gọn: ban đầu rộng 400px, điều chỉnh được từ 360 đến 420px và không vượt quá 38% chiều rộng khung trò chuyện đã gắn. Nếu khung gắn quá hẹp để đổi kích thước, hãy chọn **Phóng to** ở đầu bảng. Trên máy tính có màn hình hẹp, chúng có thể tạm thu gọn danh sách cuộc trò chuyện; khi đóng sẽ khôi phục lựa chọn trước đó, trừ khi bạn đã tự thay đổi. Trình duyệt giữ vùng làm việc rộng hơn, ban đầu 55% và điều chỉnh được từ 35% đến 65%. Khi theo một trích dẫn, chỉ danh sách Nguồn cuộn, còn bản ghi cuộc trò chuyện giữ nguyên vị trí.

Khi Tệp báo một workspace chưa được tạo hoặc không còn được giữ lại, điều này khác với lỗi kết nối và không chứng minh rằng chưa từng có tệp nào. Tệp đính kèm của cuộc trò chuyện vẫn dùng được. Để dùng workspace, hãy đính kèm và gửi một tệp qua ô soạn tin, hoặc nhờ agent tạo một tệp; lỗi kết nối và lỗi lưu trữ thật sự vẫn được báo rõ. Trong Trò chuyện, liên kết tệp có biên nhận công cụ thành công tương ứng sẽ mở trình xem workspace. Đường dẫn chưa được xác minh vẫn là liên kết thông thường; nguồn tệp riêng tư không khả dụng sẽ không trở thành liên kết.

Khi bắt đầu trò chuyện, Hộp thư đến hiển thị tối đa hai mục ưu tiên, không kèm ngày và không có biểu tượng trò chuyện riêng. Chọn một hàng sẽ đưa yêu cầu hành động của nó vào ô soạn tin để bạn sửa; hệ thống không gửi nó. **Mở Hộp thư đến** mở danh sách đầy đủ. **Workspace — dự án** là bố cục mặc định của danh sách cuộc trò chuyện; `?sidebar=compact` và `?sidebar=comfortable` vẫn có sẵn để so sánh.

Trò chuyện công khai được lưu trữ và widget nhúng chấp nhận tin nhắn nhiều dòng: Enter để gửi, Shift+Enter để xuống dòng, và khi đang gõ bằng bộ gõ IME thì không bao giờ gửi sớm. Trong Trò chuyện chính, trò chuyện được lưu trữ và widget, khi bạn đọc các tin nhắn cũ, việc tự động cuộn theo sẽ tạm dừng. Phản hồi đang truyền và nội dung đổi kích thước vẫn giữ vị trí đó; quay xuống cuối hoặc chủ động gửi tin nhắn mới sẽ tiếp tục cuộn theo. Kết nối lại hoặc tải lịch sử không kéo người đọc xuống.

Run và nhật ký của quy trình dùng cùng khung bộ sưu tập, với bộ lọc phía trên các hàng cuộn và điều hướng phía dưới. Mẫu quy trình dùng cùng kiểu chọn từ danh mục đến thư viện như mẫu agent. Khi bắt đầu thử nghiệm bằng bảng Run nội tuyến, chính bảng đó dùng để xác nhận thay vì lặp lại thông báo thành công trong một toast; lỗi vẫn được báo rõ. Các trường văn bản của quy trình giữ màu nền khi rê chuột, còn tiêu điểm và lỗi kiểm tra vẫn hiển thị.

Các bộ sưu tập dạng bảng chính lấp đầy phần còn lại của vùng làm việc, giữ bộ lọc, tiêu đề cột và chân trang luôn hiển thị trong khi các hàng cuộn. Danh sách cục bộ đầy đủ chia trang 50 mục, được sắp xếp trước khi chia trang. Chân trang vẫn hiển thị ở **1 / 1**, các hướng không dùng được bị vô hiệu. Danh sách phân trang phía máy chủ giữ cách phân trang của máy chủ; bảng ảo, cuộc trò chuyện trong dự án và tài liệu tri thức giữ cách tải dần hiện có và số lượng đã tải/tổng thực tế, thay vì một tổng số trang bịa ra. Báo cáo nhúng và ma trận cấu hình giữ bố cục riêng.

Danh mục, biểu tượng và thẻ của dataset dùng kiểu trung tính; lỗi vẫn giữ màu cảnh báo. Cài đặt tách phần chấm điểm khỏi phần tạo và cải thiện. Khi đổi model trợ giúp, Lưu và Hủy giữ nguyên vị trí, bị vô hiệu cho đến khi có thay đổi, kèm một lời giải thích cố định về phương án dự phòng.

Chia sẻ dùng cùng các trường, menu và hàng gọn như phần còn lại của bảng điều khiển. Lần đọc đầu tiên thất bại sẽ hiển thị lỗi và Thử lại. Lỗi dịch vụ hoặc mạng xảy ra sau đó có thể giữ lại những người đã tải trước; lỗi bị từ chối cấp quyền hoặc tài nguyên đã bị gỡ sẽ ẩn các hàng quyền truy cập trong bộ nhớ đệm và chức năng chỉnh sửa. Tra cứu thành viên thất bại có nút thử lại riêng thay vì ngụ ý rằng không có ai.

Ứng dụng xác định những mục tiêu hướng dẫn nào tồn tại trước khi hiển thị bước đầu tiên, nên số bước không tính các điều khiển không khả dụng. Bước hiển thị cuối cùng có nút Hoàn tất. Trợ giúp vẫn nằm trong phần đầu cố định của trình xem, kể cả khi các tùy chọn khác đã được thu gọn.

Thư viện agent hiển thị trạng thái xuất bản bằng một dấu chấm và chữ. Cần chú ý dùng một chỉ báo nhỏ màu hổ phách, lý do hiển thị khi rê chuột, khi có tiêu điểm bàn phím hoặc khi chạm. Thẻ quy trình tập trung vào tên, mô tả, quyền truy cập, xuất bản và các thao tác hiện có; trình kích hoạt, nút, thẻ và thống kê run vẫn nằm trong trình chỉnh sửa, bộ lọc hoặc lịch sử của chúng. Nhập thẻ dùng một trường duy nhất và giữ cách xử lý bàn phím và trùng lặp.

Thư viện tài nguyên dùng khoảng cách tiết chế, siêu dữ liệu trung tính và thao tác nhất quán. Dự án, kho tri thức, bảng và dataset giữ quyền truy cập, kích thước và liên kết tài nguyên liên quan, không có dấu thời gian trên thư viện. Trong Xây dựng, Chỉ dẫn có vùng soạn thảo riêng; Model và các cài đặt tùy chọn Biến, Giọng nói và Tin nhắn mở đầu dùng chung một bảng có đường phân cách. Model chính luôn hiển thị. Suy nghĩ và Định dạng câu trả lời vẫn nằm trong cài đặt Model; cấu hình bắt buộc còn thiếu và lỗi kiểm tra vẫn truy cập được.

Trong Xây dựng, Tin nhắn mở đầu xem trước các thẻ với biểu tượng, tiêu đề và tin nhắn. Mở một thẻ để sửa. Lưu một ví dụ có sẵn thành tin nhắn tùy chỉnh vẫn giữ các ví dụ khác trong bản nháp. Bộ chọn tìm kiếm Skill, Ngữ cảnh và Tri thức trong Hộp công cụ dùng các hàng có thể chọn. Các model đã dùng trước đó vẫn nằm trong một danh sách Model duy nhất.

Biến, Giọng nói, Tin nhắn mở đầu, Người duyệt run, Cảnh báo và Theo vết bắt đầu ở trạng thái thu gọn, với cấu hình hiện tại hiển thị trong phần tóm tắt của từng mục. Mở mục bạn muốn thay đổi; thiết lập bắt buộc và lỗi kiểm tra vẫn truy cập được. Model luôn mở, và các liên kết thiết lập Giọng nói mở đúng tab tương ứng.

Trình chỉnh sửa chỉ dẫn nội tuyến co giãn theo chiều cao cửa sổ; hãy mở rộng nó để soạn nội dung dài hơn. Với một model đã có, Provider và Model luôn hiển thị, còn **Cài đặt kết nối** chứa endpoint, xác thực, API và vùng; thiết lập bắt buộc còn thiếu hoặc một trường bị từ chối sẽ mở mục này.

Khi tạo dự án, hệ thống hỏi tên, workspace và đối tượng trước. **Chỉ dẫn và mặc định** chứa mô tả, chỉ dẫn và agent khởi đầu (đều tùy chọn); lỗi bị từ chối liên quan đến một trong các trường đó sẽ mở mục này. Trong bảng có nhiều cột, **Thêm bản ghi** giữ hiển thị các trường đầu, giá trị bắt buộc, nội dung tài liệu và giá trị điền sẵn từ lưới. Mở rộng **Thêm trường** để điền các thuộc tính tùy chọn còn lại.

Tổ chức có ô tìm kiếm theo tên và slug của tư cách thành viên, với số kết quả khớp nằm trên cùng thanh công cụ. Xóa nội dung tìm kiếm sẽ khôi phục toàn bộ danh sách thành viên.

Thẻ AI Architect liên kết thẳng đến Builder của nó, cạnh công tắc bật, không có mục mở rộng thừa. Các dịch vụ AI khác vẫn giữ biểu mẫu thu gọn được ở những nơi có cài đặt cần chỉnh.

Chế độ xem Của tôi bắt đầu bằng phần tóm tắt kỳ trong một thẻ, tiếp theo là Bản tin rút gọn gồm tiêu đề, nguồn và thao tác. Chi tiết đầy đủ của đề xuất vẫn nằm trong Hộp thư đến.

Trang Tổng quan cá nhân đọc phần hướng dẫn ban đầu và Bản tin cùng lúc trước khi vẽ hàng đầu tiên. Một vùng tải dành sẵn duy nhất tránh việc bố cục chờ thay đổi qua lại; các widget khác tải độc lập. Lần đọc thất bại giữ trạng thái thử lại. Mở rộng workspace được đề xuất trên điện thoại; đổi kích thước về máy tính sẽ khôi phục thanh điều hướng và giữ các trường chưa lưu.

Cài đặt Ngữ cảnh liệt kê tệp thành các hàng gọn với điều khiển sử dụng theo từng agent. Mô tả dài không còn kéo giãn các tệp bên cạnh, và ngữ cảnh chỉ được chèn sẽ dùng ghi chú thông tin. Mục Khả dụng hiển thị logo nền tảng của từng ứng dụng trò chuyện cạnh tên bot. Chia sẻ ứng dụng đặt liên kết trang và những người có quyền truy cập lên đầu; thời hạn, ghim phiên bản, nhúng và mật khẩu bắt đầu ở trạng thái thu gọn trong Cài đặt liên kết. Các hạn chế đang áp dụng vẫn hiển thị dưới dạng huy hiệu, và thu gọn các tùy chọn vẫn giữ những gì bạn đã sửa.

Trên điện thoại, việc đăng ký kênh dùng bộ chọn nền tảng gọn. Hủy một kênh mới, một khóa vault mới hoặc việc xoay vòng khóa sẽ xóa thông tin xác thực đã nhập. Biểu mẫu kênh và vault chặn chỉnh sửa và đóng trong lúc ghi; lần ghi bị từ chối sẽ giữ các giá trị để bạn sửa và thử lại. Chỉnh sửa kênh và xoay vòng khóa giữ chân thao tác hiển thị trong cửa sổ thấp.

Bảng điều khiển là ứng dụng web mà mọi thứ khác trên trang này được cấu hình qua
đó. Trang này là bản đồ: mỗi khu vực dùng để làm gì, và trang nào giải thích nó
đầy đủ.

Trên điện thoại, tệp ngữ cảnh mới đặt trình chỉnh sửa nguồn trước các chi tiết tùy chọn. Chi tiết hiển thị đối tượng hiệu lực ngay cả khi thu gọn; mở rộng để đổi mô tả hoặc quyền truy cập. Mô tả bị từ chối sẽ tự động mở rộng mục đó để bạn sửa lỗi.

Biểu mẫu dự án, tệp ngữ cảnh và dataset mới sẽ hỏi trước khi bỏ bản nháp. Ở lại sẽ giữ bản nháp; Bỏ sẽ đặt lại. Trong lúc tạo, các trường, Hủy, Đóng và Escape bị chặn cho đến khi việc ghi hoàn tất. Lần ghi bị từ chối sẽ khôi phục chỉnh sửa và giữ các giá trị. Chỉnh sửa nguồn ngữ cảnh ở chế độ chỉ đọc trong lúc ghi đó.

Khi đã thả nhiều tệp ngữ cảnh, việc đóng chỉ hỏi Ở lại hoặc Bỏ; dùng Tạo để xử lý chúng theo thứ tự. Chi tiết dataset và biểu mẫu test case cũng khóa trường và việc đóng trong lúc lưu, kể cả nút chuyển biểu mẫu/JSON của test case. Nút Lưu của chúng vẫn truy cập được trong cửa sổ điện thoại thấp.

Bắt đầu đăng nhập MCP giữ biểu mẫu mở cho đến khi trang đồng ý sẵn sàng. Lần bắt đầu bị từ chối giữ các giá trị để bạn sửa và thử lại.

Chỉnh sửa lệnh gạch chéo tùy chỉnh sẽ hỏi trước khi bỏ bản nháp. Lưu sẽ khóa các trường và việc đóng cho đến khi yêu cầu hoàn tất; lần lưu bị từ chối giữ bản nháp. Trên điện thoại, thao tác với lệnh có hàng riêng và điều khiển vừa cỡ ngón tay. Công tắc đang chờ sẽ chặn các thao tác xung đột, và việc gỡ sẽ hỏi xác nhận. Biểu mẫu kết nối MCP cũng khóa trường và việc đóng trong lúc lưu.

Khi bạn sửa cài đặt dự án, tên tổ chức, mức trần chi tiêu, mặc định giọng nói hoặc thời hạn lưu giữ dữ liệu, một skill hoặc một tệp ngữ cảnh, việc rời đi sẽ hỏi bạn muốn lưu, bỏ hay ở lại. Chuyển khỏi một tài nguyên skill đang sửa cũng sẽ hỏi. Lần lưu bị từ chối giữ bản nháp mở; **Lưu tệp** chỉ xóa bản nháp sau khi máy chủ xác nhận đã ghi. Nội dung bạn gõ thêm trong lúc tài nguyên đó đang được lưu vẫn ở trạng thái chưa lưu.

Trên điện thoại, tài liệu trong kho tri thức và thành viên tổ chức dùng các hàng có nhãn với thao tác hiển thị sẵn. Gỡ thành viên sẽ hỏi xác nhận, và nếu bị từ chối thì hộp thoại vẫn mở. Hộp thoại tạo kho tri thức, phân tích cú pháp và provider embedding giữ các trường bị vô hiệu và vẫn mở trong lúc lưu, rồi khôi phục chỉnh sửa và việc đóng nếu lần ghi bị từ chối. Tải xuống tài liệu thất bại sẽ hiển thị lỗi và có thể thử lại.

Thay đổi câu hỏi hoặc phạm vi tìm kiếm tri thức sẽ xóa kết quả trước đó và hủy yêu cầu đang chờ. Phản hồi đến muộn không thể thay thế kết quả của lần tìm kiếm mới hơn.

Trò chuyện được lưu trữ cho phép bạn soạn tin trong lúc kết nối, nhưng chỉ bật Gửi sau khi WebSocket hiện tại đã mở. Bắt đầu cuộc trò chuyện mới sẽ chờ kết nối riêng của nó; một cú nhấp sớm không thể âm thầm làm mất câu hỏi đầu tiên.

Nếu bạn đang tìm một màn hình cụ thể, cách nhanh nhất là nút **"?"** ở đầu trang
— nó phát lại phần hướng dẫn của trang đó, và trang nào không có "?" ở đầu thì không
có hướng dẫn để phát lại. Trò chuyện không có phần đầu trang: mẹo của nó nằm trong
cài đặt trò chuyện, biểu tượng thanh trượt cạnh micro.

Danh sách tài nguyên, kể cả Hộp thư đến và Tác vụ định kỳ, lấp đầy phần chiều cao còn lại của trang ngay cả khi trống. Tác vụ định kỳ giữ các mẫu ngay trong biểu mẫu tạo thay vì một bảng ý tưởng riêng.

Trò chuyện dùng ảnh chân dung agent lớn hơn, không có viền. Nút Tệp của nó vẫn nằm trong ô soạn tin khi bảng mở hoặc đóng, có tôn trọng chế độ giảm chuyển động. Cài đặt trò chuyện hiển thị model hiện tại trước tiên. Mở rộng **Đổi model** để sửa provider và model đã điền sẵn; lựa chọn chỉ có hiệu lực sau **Chạy trên model này**. Thẻ tệp đính kèm nằm phía trên ô soạn tin, không có bảng đổ bóng thừa.

Trên điện thoại, trình chỉnh sửa skill và ngữ cảnh giữ mô tả, danh mục và quản lý tệp thu gọn trong lúc soạn. Một nút duy nhất chuyển giữa nguồn và bản xem trước. Ứng dụng dùng nút quay lại và nút tùy chọn nổi; mở tùy chọn sẽ hiện tiêu đề, phiên bản, giao diện và điều khiển chia sẻ.

Phần giới thiệu trang và giải thích cài đặt mở từ biểu tượng thông tin cạnh tiêu đề của chúng. Các bản tóm tắt trực tiếp và cảnh báo thao tác phá hủy vẫn hiển thị.

Trong Agent, Skill, Ngữ cảnh và lịch sử run, **Bộ lọc** hiện các điều khiển phụ trên mọi kích thước màn hình và cho biết có bao nhiêu bộ lọc đang áp dụng.

Thẻ agent hiển thị trực tiếp trạng thái xuất bản và quyền truy cập. Thẻ Skill và Ngữ cảnh giữ hiển thị bản xem trước tài liệu, tóm tắt, **Được dùng bởi** kèm ảnh chân dung agent và **Thêm vào agent**. Siêu dữ liệu danh mục và đối tượng nằm cạnh thao tác. Để xóa một skill hoặc tệp ngữ cảnh, hãy mở trình chỉnh sửa của nó và dùng menu ba chấm cạnh **Chia sẻ**; việc xóa sẽ hỏi xác nhận và yêu cầu quyền sửa.

Tên, điều hướng và giá trị biểu mẫu dùng chữ tiền cảnh đậm; siêu dữ liệu vẫn ở
mức phụ. Thao tác chính dùng nền trung tính tương phản. Kiểu Kính giữ chất liệu
gốc của hệ điều hành nhưng cho nội dung, thẻ và menu bề mặt đục hơn để dễ đọc.

Các tab của tổ chức, trình xây dựng agent và dự án có biểu tượng tương ứng. Các hàng hạn mức budget còn lại có ảnh chân dung agent.

Ảnh chân dung được tạo tự động dùng một tập giới hạn các hình dáng Blobatar 2.7 và tông màu sáng hơn; khuôn mặt nhàn rỗi chuyển động khi rê chuột, còn agent đang làm việc giữ hiệu ứng suy nghĩ. Ảnh đã tải lên được giữ nguyên. Ảnh của agent khởi đầu mới dùng cùng họ chân dung; các ảnh đã lưu trước đó không tự động bị thay thế.

Cài đặt trò chuyện hiển thị Trình duyệt và Làm việc trên trước Quyền. Thông báo
cuộc trò chuyện và kết nối tài khoản vẫn nằm dưới các điều khiển quyền.

Cài đặt trò chuyện dùng tiêu đề và nút đóng cố định phía trên phần nội dung cuộn. Các biểu tượng thông tin giải thích model, Trình duyệt, Làm việc trên và các chế độ quyền khi cần; chế độ quyền đang chọn luôn hiển thị lời giải thích của nó. Trong **Kho tri thức → Tích hợp**, các tích hợp và dịch vụ cục bộ dùng bảng gọn vừa với nội dung, phần văn bản giải thích nằm sau biểu tượng thông tin.

Các agent trong cuộc trò chuyện được sắp xếp theo tin nhắn hoặc run cấp cao nhất gần nhất, mới nhất trước. Thanh trò chuyện thu gọn giữ ảnh đại diện kích thước đầy đủ, chồng tối đa ba ảnh và ẩn những người tham gia cũ hơn; danh sách người tham gia đầy đủ vẫn có trong chú giải.

Khi **Duyệt mọi thứ** không khả dụng, cài đặt trò chuyện phân biệt giữa việc thiếu quyền quyết định phê duyệt và chính sách tổ chức tắt sự đồng ý thường trực. Người được phép quyết định phê duyệt sẽ nhận liên kết đến **Budget và phê duyệt**, nơi chính sách đó có thể được thay đổi một cách tường minh. Trò chuyện không bao giờ tự động thay đổi chính sách tổ chức.

Ô soạn tin hiển thị chế độ quyền đang áp dụng cạnh bộ chọn agent. Mở nhãn để đổi chế độ đã lưu trước khi gửi. Các bước kiểm tra quyền và miễn trừ của tổ chức giống như trong Điều khiển trò chuyện vẫn được áp dụng. Các lệnh gọi được tự động cấp vẫn giữ mục kiểm toán đã duyệt; chỉ những lệnh gọi thật sự đang chờ mới hiển thị lời nhắc phê duyệt có thể thao tác.

Hộp thoại căn giữa trên điện thoại giữ lề 12px ở mọi cạnh. Phần đầu trang rút gọn đặt tiêu đề và thao tác trên một hàng khi vừa. Mô tả ngữ cảnh mở từ thanh công cụ của trình chỉnh sửa.

Chia sẻ theo ngữ cảnh mở gần cuối màn hình điện thoại, trong phạm vi chiều cao khả dụng phía trên bàn phím. Phần đầu luôn cố định trong khi nội dung cuộn. Danh sách cuộc trò chuyện trên điện thoại sửa tiêu đề ngay tại chỗ và thay nội dung bằng phần chia sẻ; **Quay lại** khôi phục danh sách. Tìm kiếm tạm thời thay thế danh sách. Escape hủy việc sửa tiêu đề nội tuyến trước khi đóng danh sách. Ô nhập và ô chọn tiêu chuẩn trên điện thoại cao ít nhất 44px; ô nhập văn bản dùng cỡ chữ 16px. Tìm kiếm lệnh giữ ô tìm kiếm và nút đóng hiển thị trong khi kết quả cuộn.

Ô tìm kiếm danh mục vẫn hiển thị và sửa được trong khi các hàng đang tải; việc tải không xóa bộ lọc đã gõ. Bản xem trước Hộp thư đến trống trên trang trò chuyện mới không hiển thị tin nhắn hay liên kết nào và giữ khoảng trống dành sẵn phía trên ô soạn tin.

Trên điện thoại, thao tác chính của trang luôn hiển thị, còn các lệnh phụ được thu vào **Thêm thao tác trang**. Bộ lọc Hộp thư đến và định dạng bảng dùng ô chọn. Các mục Cài đặt dùng dải tab ngang có thể cuộn, còn ứng dụng khách MCP được chọn từ danh sách thả xuống. Mở tệp dự án hoặc tệp workspace sẽ mở trình đọc toàn màn hình; mũi tên quay lại đưa bạn về các thư mục. Hộp thoại bước quy trình hiển thị mỗi lần một bảng được chọn: cài đặt, đầu vào hoặc đầu ra. Chuyển bảng vẫn giữ những gì đã sửa; trên máy tính các bảng nằm cạnh nhau.

Trường Markdown và trình chỉnh sửa tệp cũng có nút mở rộng mà không bỏ bản nháp hiện tại. Mô tả và danh mục skill có thể mở rộng phía trên trình chỉnh sửa. Ô soạn tin trò chuyện chiếm ít chỗ hơn và giới hạn bản nháp dài theo chiều cao màn hình khả dụng. Mở thanh điều hướng sẽ đặt tiêu điểm vào bảng, trong khi Tab vẫn đến được các điều khiển của nó. Trên điện thoại, khung vẽ quy trình có nút toàn màn hình nổi, mở ra với toàn bộ luồng trong tầm nhìn và ẩn bản đồ thu nhỏ lúc đầu.

Phần đầu trang chỉ dùng khoảng cách của bố cục bao quanh một lần. Thẻ, hàng thanh bên, tab và trạng thái trống dùng khoảng cách gọn trên máy tính, còn các điều khiển tương tác giữ vùng chạm lớn hơn.

Nút phụ và bộ lọc trên thanh công cụ dùng chung một bề mặt tô nền dễ thấy hơn, nhãn tương phản đầy đủ, và trạng thái rê chuột, nhấn và mở khác biệt. Bộ chọn model trong trò chuyện theo cùng kiểu thao tác phụ.

Cài đặt cá nhân dùng tab ngang có thể cuộn trên cả máy tính và điện thoại. Văn bản giải thích mở từ nút thông tin; yêu cầu, lỗi kiểm tra và cảnh báo thao tác phá hủy luôn hiển thị. Tài khoản chứa phần đổi mật khẩu và các phiên đăng nhập đang hoạt động.

Tiêu đề cuộc trò chuyện đứng đầu danh sách trò chuyện, tên agent và hoạt động nằm bên dưới. Tìm kiếm, bộ lọc và Trò chuyện mới dùng chung phần đầu của nó. Bộ lọc ở phần đầu mở bên dưới nút của nó; bộ lọc ở thanh thu gọn mở bên cạnh. Lời chào trong Trò chuyện chính hiển thị agent đang hoạt động và lời chào.

Khi danh sách cuộc trò chuyện còn dư chiều cao, nó mở thêm các nhóm ngày cũ hơn cho đến khi lấp đầy. Nhóm dự án theo cùng các lựa chọn thủ công đã lưu: nhóm bạn thu gọn sẽ giữ thu gọn cho đến khi bạn mở lại, kể cả khi cuộc trò chuyện đang hoạt động của nó thay đổi.

Các trường hồ sơ nằm chung một hàng khi đủ chỗ; **Lưu thay đổi** chỉ khả dụng sau khi có chỉnh sửa. Thẻ capability có một điểm vào cài đặt duy nhất và một công tắc bật riêng; bảng cài đặt giữ ví dụ sau biểu tượng thông tin thay vì lặp lại hình minh họa của thư viện.

Hộp thoại danh mục mẫu vừa với nội dung; chọn một ngành cho agent hoặc skill sẽ mở thư viện lớn hơn. Trên điện thoại, các lựa chọn giao diện dùng hàng gọn có hình thu nhỏ.

Chỉ dẫn của agent và dự án dùng chung một thanh công cụ gọn cho tiêu đề, trợ giúp, nguồn/xem trước và mở rộng. Markdown mở rộng giữ chế độ nguồn hoặc xem trước đã chọn. Biến prompt bắt đầu ở trạng thái thu gọn, kèm tóm tắt các biến đã cấu hình; mở và đóng mục này vẫn giữ bản nháp của bạn. Trình chỉnh sửa văn bản và tệp khi mở rộng giữ lề nhất quán trên điện thoại; ô nhập văn bản trên điện thoại dùng chữ lớn hơn mà không phóng to trường trên máy tính.

Trên điện thoại, khi đặt tiêu điểm vào ô tin nhắn trò chuyện, giao diện chuyển sang một hàng soạn thảo gọn với nút đính kèm và gửi. Chọn agent và nhập bằng giọng nói vẫn có trong **+**. Gợi ý chào mừng và gợi ý kết nối tạm lùi sang bên khi soạn, và menu hoàn thành luôn nằm trong chiều cao khả dụng. Chuyển tiêu điểm từ bản nháp sang Gửi giữ bố cục ổn định.

Khi vào Trò chuyện chính, ô soạn tin được đặt tiêu điểm ngay khi có thể gõ, kể cả khi nút điều hướng vẫn giữ tiêu điểm trong lúc kết nối. Điều khiển bạn chủ động dùng trong lúc kết nối vẫn giữ tiêu điểm.

Mọi thao tác **Trò chuyện mới** tường minh đều đặt lại tiêu điểm vào ô soạn tin, kể cả khi bắt đầu lại từ bản nháp trống; nhận được ID cuộc trò chuyện trong lúc gõ không yêu cầu tiêu điểm.

Trên điện thoại, các thao tác bên dưới tin nhắn của người dùng và của agent bắt đầu ở trạng thái ẩn. Chạm nút **Thêm** cạnh người gửi để hiện hoặc ẩn sao chép, trả lời, xếp hạng và các thao tác khả dụng khác. Trên máy tính vẫn giữ điều khiển hiện khi rê chuột.

Các lệnh import CSS, hình ảnh và phông chữ trong bản xem trước được phân giải tương đối theo stylesheet của chúng qua cùng một nguồn tệp đã được cấp quyền. Bản xem trước giới hạn đệ quy ở bốn cấp lồng nhau, 64 tài nguyên, 8 MiB tài nguyên đầu vào và 16 MiB đầu ra sau khi mở rộng. Liên kết tệp trong một lượt giữ nguồn gốc là cuộc trò chuyện hoặc thư mục cục bộ ban đầu, được ghi cùng dòng thời gian đã lưu; thay đổi Làm việc trên không thể đổi đích của chúng. Các lượt cũ không có nguồn gốc được ghi nhận thì không có liên kết suy đoán. Mở một tệp cục bộ vẫn cần quyền thư mục gốc hiện tại.

Siêu dữ liệu liên kết tệp chỉ lưu một mã định danh nguồn gốc không minh bạch cho các lượt cục bộ. Ánh xạ thư mục nằm trên máy tính khởi tạo, giới hạn trong tài khoản và tổ chức của nó; những người tham gia khác và máy tính khác không thể phân giải các liên kết đó. Nguồn gốc kiểu cũ chứa đường dẫn cục bộ bị lược bỏ khi đọc các lượt đã lưu.

**Bản đồ trực quan** của Builder agent vừa khít toàn bộ cấu hình khi mở và khi khung vẽ đổi kích thước. **Đặt lại khung nhìn** vừa khít lại sau khi kéo hoặc thu phóng. Nhóm lớn hiển thị sáu mục và số còn lại; chọn một nhóm để đọc danh sách đầy đủ có thể cuộn. Bản đồ thu nhỏ của quy trình hiển thị toàn bộ đồ thị và cho phép bạn chuyển sang phần khác mà không đổi mức thu phóng.

Bảng thử nghiệm của Builder có thể mở rộng thành một vùng làm việc đầy đủ mà không đặt lại cuộc trò chuyện hay văn bản chưa gửi. So sánh hai phiên bản sẽ tự động mở vùng làm việc đó; nút toàn màn hình hoặc Escape đưa bạn về Builder. Bộ chọn phiên bản có hàng riêng, nên điều khiển thử nghiệm vẫn dùng được trong bảng hẹp. Trên điện thoại, chuyển giữa các cuộc trò chuyện được so sánh bằng nút phiên bản của chúng; cả hai cuộc trò chuyện vẫn tiếp tục chạy và giữ bản nháp. Prompt dùng chung vẫn hỏi cả hai cùng lúc.

Điều hướng giữ các bố cục trang dùng chung luôn được gắn mà không làm mờ hay tạo hiệu ứng cho các mục cài đặt tĩnh khi vào. Thanh tiến trình trên cùng cũng bao gồm điều hướng do nút thao tác khởi động. Lựa chọn tab di chuyển gạch chân giữa các nhãn thực tế; chế độ giảm chuyển động giữ nó đứng yên. Widget trên trang Tổng quan chờ bố cục đã lưu, các trang phụ thuộc quyền chờ kết quả kiểm tra quyền, và danh sách quản trị bắt đầu tải thay vì báo là trống. Bộ lọc phòng ban và nhà xuất bản ứng dụng giữ chỗ trong lúc tải.

Trên điện thoại, tin nhắn đã gửi dừng phía dưới các nút trò chuyện nổi, giữ ảnh chân dung người dùng luôn hiển thị. Bản ghi ban đầu và khoảng trống dành cho câu trả lời dùng cùng khoảng hở cho thanh công cụ; trò chuyện trên máy tính và trò chuyện nhúng giữ khoảng lề nhỏ hơn.

Agent mặc định hoàn thành yêu cầu một lần mà không giữ câu trả lời chờ một câu hỏi tự động hóa tùy chọn. Câu hỏi chỉ dùng để chốt các quyết định cần cho tác vụ hiện tại, hoặc cho một tự động hóa mà người dùng yêu cầu hay chấp nhận. Thẻ thiết lập tùy chọn vẫn là đề xuất không chặn.

Nút nguồn gọn bên dưới câu trả lời bật/tắt Nguồn cạnh cuộc trò chuyện, với bảng rộng toàn màn hình trên điện thoại. Nhấp lại sẽ đóng bảng; chọn câu trả lời khác sẽ chuyển sang nguồn của câu trả lời đó. Trích dẫn nội tuyến mở bảng và đặt tiêu điểm vào đoạn được trích. Thẻ trình duyệt cũng bật/tắt bảng bên riêng của chúng; chọn một tab trình duyệt giữ bảng mở. Tệp và Nguồn dùng chung không gian bên: mở cái này sẽ thay cái kia. Nguồn web dùng favicon của trang, được yêu cầu mà không gửi referrer, hoặc logo dịch vụ đã biết; khi không lấy được biểu tượng thì hiển thị hình quả địa cầu. Nguồn từ kho tri thức giữ dấu tệp và trình xem tài liệu gốc.

Liên kết web nội tuyến dùng cùng chính sách favicon, độc lập với kết nối MCP. Biểu tượng của trang không xác định đi qua proxy cùng nguồn gốc của bảng điều khiển và dịch vụ biểu tượng cố định của DuckDuckGo. Chỉ tên máy chủ được gửi đến dịch vụ đó, không bao giờ gửi cookie, địa chỉ IP, đường dẫn URL hay chuỗi truy vấn của người đọc. Proxy từ chối chuyển hướng, nội dung không phải ảnh raster và biểu tượng lớn hơn 64 KiB, và hết thời gian chờ sau ba giây. Biểu tượng bị thiếu hoặc không khả dụng sẽ chuyển về hình quả địa cầu. Chế độ xem bản ghi tĩnh không tải ảnh từ xa và biểu tượng của trang không xác định.

Một run trò chuyện thất bại hiển thị lỗi tách khỏi câu trả lời của trợ lý, bên ngoài phần công việc công cụ đã thu gọn, kể cả sau khi tải lại cuộc trò chuyện. Bộ lọc nội dung của provider được nêu rõ; phản hồi thô của provider và chuỗi lỗi lịch sử không xác định không được chép vào bản ghi được chia sẻ. Công việc đã làm một phần vẫn có sẵn, và công việc thất bại không bị gắn nhãn là hoàn tất.

Tìm kiếm cuộc trò chuyện kiểm tra cả tiêu đề và văn bản tin nhắn đã được lập chỉ mục, kể cả các cuộc trò chuyện đã lưu trữ mà bạn được phép đọc. Kết quả hiển thị đoạn trích văn bản thuần với phần khớp được tô sáng và số tin nhắn. Dùng phím mũi tên và Enter để mở một kết quả. Tìm kiếm thất bại có nút thử lại thay vì hiển thị như kết quả trống.

## Trải nghiệm bảng điều khiển { #console-experience }

Quản trị viên bản triển khai chọn mức khả dụng trong **menu tài khoản → Quản trị → Bản triển khai → Danh tính**. Quản trị viên tổ chức đặt mặc định ban đầu trong cài đặt **AI và dịch vụ** của tổ chức. Mỗi thành viên có thể ghi đè các mặc định đó trong **Cài đặt → Hồ sơ**, chỉ cho workspace hiện tại. **Xem trước Hộp thư đến**, **Gợi ý prompt**, **Lời chào** và **Gợi ý tính năng** là các lựa chọn độc lập. Thành phần bị tắt ở cấp bản triển khai vẫn không khả dụng; thành viên có thể ghi đè mặc định của tổ chức. Giao diện, kiểu và ngôn ngữ áp dụng cho toàn tài khoản.

Ẩn phần xem trước Hộp thư đến vẫn giữ nguyên Hộp thư đến đầy đủ và hàng đợi phê duyệt. Vị trí lời chào và gợi ý vẫn giữ chỗ, nên thay đổi hiển thị không làm dịch chuyển ô soạn tin. Gợi ý tính năng điều khiển văn bản giới thiệu chung và gợi ý `/` và `@` trong ô soạn tin; nhãn trường thiết yếu và chú giải vẫn có sẵn. Các lựa chọn này chỉ thay đổi cách hiển thị, không thay đổi quyền với tài nguyên hay hành vi của agent.

**Lời nhắc thiết lập** theo cùng thứ bậc: mức khả dụng của bản triển khai, mặc định của tổ chức, rồi lựa chọn cá nhân. Chọn có hiển thị hay không và việc bỏ qua kéo dài 1, 3 hay 7 ngày. Mặc định là một ngày. Máy chủ tính thời điểm nhắc lại cho tư cách thành viên này; không tạo lịch thông báo hay tác vụ thành công nào. Tắt lời nhắc vẫn giữ liên kết thiết lập thủ công trong Hồ sơ.

Cài đặt bản triển khai cũng có thời điểm **Thông báo hết hạn** tùy chọn. Máy chủ ngừng trả về thông báo đó sau hạn chót; các trang đang mở nhận được thay đổi này qua lần thăm dò thông báo định kỳ. **Thời điểm kết thúc bảo trì dự kiến** chỉ mang tính thông tin: nó không bao giờ mở lại ứng dụng. Quản trị viên phải chủ động kết thúc bảo trì. Trường ngày hiển thị theo múi giờ của thiết bị và lưu thời điểm UTC có múi giờ.

Phần quản trị được mở từ menu tài khoản. Cài đặt của nó dùng các tab chung và giữ bản nháp khi chuyển mục. Bộ nhớ và Ghi chú lấp đầy vùng làm việc còn lại, tự cuộn các hàng và giữ chân trang **1 / 1**. Architect thông thường giờ dùng cùng họ ảnh chân dung tự tạo như các agent khác; ảnh tải lên tùy chỉnh vẫn giữ nguyên. Các chế độ xem Hộp thư đến dùng chung cách trình bày hàng, và kéo thả trong Kanban xem trước đúng thẻ thực tế. Thiết lập có hướng dẫn giữ bố cục tiêu đề, biểu mẫu và hình minh họa nhất quán qua các bước sau; tiếp tục với hồ sơ không thay đổi sẽ không báo đã lưu.

### Điều hướng và lời nhắc sản phẩm { #console-presentation }

Trong **Quản trị → Bản triển khai → Danh tính → Mức khả dụng của bảng điều khiển**, người vận hành chọn những mục điều hướng và lời nhắc sản phẩm tùy chọn nào mà các tổ chức được phép cung cấp. Tổ chức cấu hình **Bảng điều khiển theo từng vai trò** trong **AI và dịch vụ**: chọn một vai trò có sẵn, soạn nháp điều hướng của vai trò đó, xem lại bản xem trước và lưu. **Trợ lý đơn giản** chọn Trò chuyện, Hộp thư đến, Dự án và Tài liệu; đây là một mẫu đặt sẵn tùy chọn, không phải mặc định mới cho các tài khoản hiện có.

Thành viên có thể thu hẹp lựa chọn đó trong **Cài đặt → Hồ sơ → Điều hướng của tôi**. Một lựa chọn trống sẽ cố ý ẩn mọi mục chính; một lựa chọn kế thừa theo tổ chức và bản triển khai. Bản nháp điều hướng cần nhấn **Lưu** và sẽ cảnh báo trước khi rời đi khi còn thay đổi chưa lưu. Cài đặt tài khoản, chuyển tổ chức và khôi phục quyền quản trị viên vẫn luôn truy cập được. Ẩn một trang không thu hồi quyền của trang đó: người được cấp quyền vẫn mở được URL của nó. Các bước kiểm tra quyền thông thường chạy sau bước lọc hiển thị.

Bản xem trước theo vai trò hiển thị điều hướng được lọc theo vai trò đã chọn và theo chính quyền của quản trị viên. Nó không mạo danh ai và không tải nội dung riêng tư của họ. **Lời nhắc sản phẩm** điều khiển độc lập lời mời dùng ứng dụng máy tính và các gợi ý tự động về bản phát hành/cài đặt ứng dụng điện thoại, ở cấp bản triển khai, tổ chức và tư cách thành viên. Tùy chọn cá nhân không thể ghi đè hạn chế của tổ chức hoặc bản triển khai. Thông báo bảo trì, tình trạng dịch vụ và bảo mật giữ nguyên hành vi hiện có; ẩn lời mời không vô hiệu hóa một ứng dụng đã cài.


### Danh mục và trang Tổng quan theo vai trò { #console-catalogs }

**Bảng điều khiển theo từng vai trò** cũng điều khiển thư viện MCP và Skill. Chọn mọi mục khả dụng, một danh sách cho phép tường minh, hoặc chỉ các máy chủ do tổ chức kết nối / các skill đã cài mà người đó thấy được. Giới hạn thư viện của tổ chức áp dụng cho các vai trò không có quyền quản lý danh mục; người quản lý vẫn phải tuân theo mức trần của bản triển khai và của cá nhân. Thành viên có thể thu hẹp thư viện của riêng mình trong **Cài đặt → Hồ sơ → Danh mục**. Danh sách cho phép trống sẽ cố ý không đưa ra mục nào.

Giới hạn danh mục thay đổi việc khám phá, không thay đổi thẩm quyền của công cụ. Các tài khoản hiện có truy cập được vẫn quản lý được trong **Đã kết nối**, và liên kết của agent đã xuất bản vẫn giữ các bước kiểm tra quyền truy cập hiện có. Tổng số kết quả tìm kiếm và phân trang được lọc ở phía máy chủ. Một skill riêng tư của người khác không bao giờ được quảng bá như một bản đã cài cho người đọc không thấy được nó. Chính sách bảng điều khiển được làm mới sẽ làm mất hiệu lực kết quả thư viện trong bộ nhớ đệm.

Để đặt **Trang Tổng quan mặc định** cho một vai trò, trước tiên hãy sắp xếp và lưu trang Tổng quan của chính bạn, rồi sao chép cách sắp xếp đã lưu đó trong cài đặt vai trò. Xem lại bản xem trước bố cục không chứa dữ liệu và lưu riêng. Các bộ lọc ghim vào một người hoặc một agent phải được gỡ trước khi chia sẻ làm mặc định của vai trò. Điều này ngăn một cách sắp xếp cá nhân phát tán các mã định danh riêng tư qua cài đặt tổ chức. Bố cục giữ chiều rộng, chiều cao, phân mục và tùy chọn trình bày được hỗ trợ; vector hay dữ liệu widget không được sao chép.

Mặc định của vai trò đã cấu hình sẽ trở thành trang Tổng quan chính của vai trò đó. Cách sắp xếp đã lưu của một người được ưu tiên, kể cả một bố cục cố ý để trống. Đặt lại cách sắp xếp của họ sẽ kế thừa lại mặc định của vai trò. Khi không có mặc định của vai trò, trang chính tiêu chuẩn được giữ nguyên. Bước kiểm tra quyền của widget vẫn chạy sau cùng cho từng người đọc. Lần đọc bố cục hoặc chính sách thất bại sẽ hiển thị lỗi và nút thử lại thay vì thoáng hiển thị một bố cục khác.

### Chi phí trong trò chuyện { #chat-cost-visibility }

**Chi phí trò chuyện** theo một thứ bậc chặt hơn: mức khả dụng của bản triển khai → đối tượng của tổ chức → lựa chọn cá nhân. Bản triển khai có thể ẩn chi phí ở mọi nơi trong trò chuyện. Trong cài đặt **AI và dịch vụ** của tổ chức, chọn **Mọi người** (mặc định), **Người có quyền về chi tiêu** (`budgets:manage` hoặc `runs:view`), hoặc **Không ai trong trò chuyện**. Trong **Cài đặt → Hồ sơ**, thành viên có thể ẩn chi phí cho riêng mình, nhưng không thể ghi đè hạn chế ở cấp trên.

Quy tắc này áp dụng cho giá của câu trả lời, chi phí ủy quyền, tổng của cuộc trò chuyện và tỷ lệ phần trăm budget, kể cả bản ghi đã lưu, luồng trực tiếp và luồng kết nối lại, trò chuyện được chia sẻ và phần tiếp tục Hỏi đáp. Siêu dữ liệu tài chính bị giữ lại sẽ bị lược khỏi phản hồi trò chuyện; số liệu token và ngữ cảnh vẫn có sẵn. Điều này không viết lại câu trả lời của agent hay nội dung tùy ý của công cụ. Việc hạch toán và thực thi budget vẫn tiếp tục như cũ. Chi phí trong Hoạt động và trang Tổng quan giữ các quyền hiện có.


## Trang Tổng quan { #the-dashboard }

Trang đích là một **lưới widget có thể sắp xếp**, và nó trả lời câu hỏi "đang có
chuyện gì" mà không cần mở năm trang.

Có năm mươi bảy thẻ. Bạn sẽ không thấy hết: **mỗi thẻ bị giới hạn bởi quyền mà dữ
liệu của nó cần**, nên một widget bạn không được đọc sẽ không bao giờ được gắn và
các truy vấn của nó không bao giờ được gửi — ngoại trừ thông báo của chính bạn, ở
phần dưới, vốn chỉ cần bạn đã đăng nhập. Một dải trống sẽ biến mất cùng tiêu đề của
nó thay vì nằm đó trống trơn.

Công tắc ở đầu trang cho biết đây là trang Tổng quan của ai, và chỉ đưa ra những
chế độ xem bạn được phép mở. Mọi người đều bắt đầu ở **Của tôi**:

| Chế độ xem       | Trả lời                                                                                                                                                                                                                                                                      |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Của tôi**      | Kỳ của bạn, Bản tin và mẹo Khám phá; các cuộc trò chuyện gần đây, dự án, agent của bạn, agent bạn dùng nhiều nhất và hình ảnh gần đây. Thẻ quyết định, chủ đề nền và tài nguyên được chia sẻ bị lược khỏi chế độ xem cá nhân mặc định này.                                              |
| **Tổ chức**      | Trang có thể sắp xếp được mô tả bên dưới                                                                                                                                                                                                                                     |
| **Phòng ban**    | Thành viên của một [phòng ban](departments.md) - run, chi tiêu, model của họ, khi nào họ làm việc và ai dùng nhiều nhất. Chọn phòng ban cạnh công tắc. Phòng ban mà thành viên không chạy gì trong kỳ sẽ được báo một lần, kèm đường dẫn đến phòng ban, thay vì hiển thị cả trang thẻ trống |
| **Bản triển khai** | Chỉ dành cho [quản trị viên bản triển khai](permissions.md) — tổng số của nền tảng, tình trạng, các tenant bận rộn nhất, xếp hạng                                                                                                                                         |

Bản tin cá nhân căn chỉnh mỗi tiêu đề và nguồn với các thao tác của nó. Khám phá nằm ngay sau. Hình ảnh gần đây được đặt vừa trong khung xem trước căn giữa. Câu hỏi đã được trả lời sẽ thôi chờ khi máy chủ bắt đầu phần tiếp tục đã được chấp nhận của chúng. Nhấp vào một toast có thể đóng sẽ đóng nó với hiệu ứng thoát ngắn; thông báo đang tải vẫn hiển thị.

Các thẻ quản lý chất lượng, gồm **Agent cần chú ý** và **Cải tiến đang chờ bạn**, vẫn có trong chế độ xem tổ chức qua **Tùy chỉnh**. Quyết định, quyền và liên kết đến các luồng cải tiến agent của chúng không thay đổi. Số mục đang chờ cá nhân bao gồm phê duyệt công cụ của người đọc, câu hỏi trò chuyện đang treo và đề xuất Hộp thư đến đang mở.

Chế độ xem của tổ chức hiển thị các thẻ trả lời bằng dữ liệu, được nhóm thành các
dải. Phần còn lại - tích hợp, kênh, tác vụ định kỳ, đồng bộ tri thức, phòng ban,
thành viên, sandbox - nằm chờ trong danh mục, cách một cú nhấp trong **Tùy chỉnh**:

| Dải                      | Trả lời                                                                                                                                                       |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| _(không tiêu đề, ở đầu)_ | Phần tóm tắt, run theo thời gian và cách chúng kết thúc                                                                                                       |
| **Cần chú ý**            | Những gì đang chờ: [phê duyệt](governance.md#approvals), lỗi gần đây, hạn mức budget còn lại, các [thông báo](#the-bell) gần nhất của bạn                     |
| **Mức sử dụng và chi phí** | Agent nào được dùng, chi tiêu, [số phút thoại](#voice-calls), công việc diễn ra khi nào, run đến từ đâu, cơ cấu model, độ trễ, chất lượng câu trả lời, ai đang dùng |

**Kết quả phê duyệt** nằm chờ trong danh mục, dành cho người được xem quy trình. Nó cho
thấy mọi người đã quyết định thế nào với các [bước phê duyệt](workflows.md#running-a-workflow)
mà quy trình trong kỳ yêu cầu họ. Nó cho thấy tỷ lệ được duyệt nguyên như đề xuất, các lần
sửa và mức thay đổi trung vị, thời gian ra quyết định và năm quy trình có nhiều yêu cầu nhất.
Thẻ trống khi không có yêu cầu nào rơi vào kỳ của trang Tổng quan.

**Nhật ký quy trình** cũng nằm chờ trong danh mục, dành cho người được xem quy trình. Nó
hiển thị các dòng mới nhất mà [Nhật ký nhanh](workflows.md#the-logs-page) của các quy trình
bạn được xem đã ghi, chỉ từ run thật, và 24 giờ qua đã thêm bao nhiêu dòng, trong đó có bao
nhiêu lỗi. Mỗi dòng liên kết đến run của nó, và tên quy trình liên kết đến trang Nhật ký của
quy trình đó. Thẻ trống cho đến khi một bước có Nhật ký nhanh đã chạy, và nó bỏ qua kỳ của
trang Tổng quan.

Trang Tổng quan mở ra với **Bắt đầu** cho đến khi mọi bước của nó được hoàn thành:
cho agent biết về bạn, bắt đầu một cuộc trò chuyện, kết nối một dịch vụ bằng tài khoản
của chính bạn, thiết lập một tác vụ định kỳ và xây một agent - bước này là một câu hỏi
gửi Architect, nó sẽ cùng bạn xây agent. Người xây agent sẽ có thêm các bước của tổ chức
sau đó: xuất bản một agent, cho nó một kho tri thức, thêm phòng ban, mời một đồng nghiệp
và - với người được phép - đưa một agent vào ứng dụng trò chuyện. Mỗi bước được đánh dấu
dựa trên những gì đã tồn tại, dù được làm ở đâu, chứ không phải từ một cú nhấp vào thẻ;
đóng thẻ sẽ ẩn nó trong trình duyệt đó.

Chế độ xem của riêng bạn cũng hiển thị **Khám phá AgenticOS**. Nó bắt đầu với các gói
đăng ký cá nhân Claude Code, ChatGPT (Codex) và Antigravity, một tác vụ trò chuyện đầu tiên
và việc dùng AgenticOS từ một ứng dụng lập trình bạn đang dùng. Các ô tiếp theo nói về kết
nối công cụ cá nhân, dự án và bộ nhớ, rồi đến sandbox, agent phụ, ứng dụng, tác vụ định kỳ,
kênh, sử dụng trình duyệt, tri thức và skill. Mỗi ô liên kết đến phần thiết lập hoặc chế độ
xem làm việc của nó; các thao tác phụ thuộc quyền chỉ hiện với người dùng được chúng. Đóng
một ô, hoặc tất cả; điều đó cũng được lưu trong trình duyệt.

Biểu đồ theo thời gian tự chọn bước thời gian. Khoảng từ run đầu tiên của kỳ đến hiện tại
được vẽ bằng tối đa 48 điểm, ở bước mịn nhất còn vừa - một phút, năm, mười lăm, một giờ,
ba hoặc sáu giờ, một ngày, một tuần - nên run của một buổi chiều được đọc theo phút và run
của một quý theo tuần, thay vì một đỉnh nhọn duy nhất ở mép phải.

### Sắp xếp lại { #rearranging-it }

Kéo một thẻ, đổi kích thước, ẩn một thẻ. Cách sắp xếp là **của bạn** — gắn với bạn
và tổ chức bạn đang ở, chứ không gắn với tổ chức — nên thay đổi nó không thay đổi
trang của ai khác.

Lưu một cách sắp xếp thành **mẫu bố cục** có tên để giữ nhiều cách và chuyển đổi
giữa chúng. Tên trùng sẽ bị từ chối thay vì âm thầm ghi đè bản chụp mà bạn định giữ.

!!! info "Bước kiểm tra quyền chạy sau cùng, trên bất cứ thứ gì nó nhận được"

    Một cách sắp xếp đã lưu có thể đổi thứ tự và ẩn, nhưng không thể làm lộ ra.
    Việc lọc theo quyền chạy sau khi bố cục đã được xác định, dù bố cục đến từ
    mặc định hay từ cách sắp xếp bạn đã lưu.

## Tác vụ định kỳ và mục theo dõi { #routines-and-watches }

Tác vụ định kỳ mới tự động dùng cấu hình khả dụng của agent tại thời điểm tạo, trong phạm vi mức trần quyền truy cập và hành vi đã được duyệt. Không cần xem xét quyền truy cập ban đầu; tài khoản MCP tùy chọn bị thiếu không chặn các công việc không liên quan. Những lần mở rộng nguồn hoặc công cụ về sau, và thay đổi về chỉ dẫn, skill, ngữ cảnh hoặc agent được ủy quyền, cần người tạo xem xét trước khi chạy. Cập nhật chỉ liên quan đến model và các thao tác gỡ an toàn vẫn nằm trong mức trần. Phê duyệt của agent, phê duyệt bắt buộc của nền tảng và sự đồng ý với thư mục gốc vẫn được áp dụng. Hộp thoại quyền truy cập có thể thay vào đó giữ một bản chụp đã được xem xét; các tác vụ định kỳ bị hạn chế hiện có giữ chính sách đó cho đến khi chủ sở hữu thay đổi.

Tác vụ định kỳ mới mặc định để các công cụ đủ điều kiện chạy tự động theo quy tắc phê duyệt của agent, với các run được gom vào một cuộc trò chuyện chỉ đọc. Chọn một cuộc trò chuyện riêng cho mỗi run để tiếp tục trò chuyện trực tiếp, hoặc rẽ nhánh lịch sử dùng chung. Trong **Công cụ của tác vụ định kỳ**, **Theo agent**, **Hỏi mỗi lần** và **Tắt** giữ nguyên hoặc siết chặt quy tắc của agent; các phê duyệt bắt buộc vẫn áp dụng. Lưu các hạn chế cho một tác vụ định kỳ cũ hơn sẽ gỡ một cách tường minh các phê duyệt thường trực trước đó của nó, như hộp thoại cảnh báo. Xem [Công cụ của tác vụ định kỳ](governance.md#routine-action-consent).

Nếu **Bỏ qua lần chạy này** ngăn một lần chạy chồng lấn, lịch sử ghi lại lý do mà không khởi động hay tính phí thêm run nào. Bạn có thể dừng trực tiếp một run đang chờ trong lịch sử này khi máy chủ cho phép. Dừng vẫn giữ khoản chi đã phát sinh và cho phép lần chạy theo lịch kế tiếp tiến hành. Các lần bỏ qua lặp lại phía sau cùng một run chưa xong dùng chung một mục lịch sử.

Tên tác vụ định kỳ được xuống dòng trên điện thoại. Tìm kiếm không có kết quả sẽ đề xuất **Xóa tìm kiếm**; **Thử lại** tải lại cả tác vụ và mục theo dõi sau khi đọc thất bại. Chỉnh sửa lịch và sự kiện cuộn giữa phần đầu và chân thao tác cố định. Thao tác ghi tác vụ định kỳ khóa trường và việc đóng cho đến khi hoàn tất; lần ghi bị từ chối giữ bản nháp.

Tác vụ định kỳ có hai tab. **Tác vụ định kỳ của agent** chạy một agent được chọn theo
lịch hoặc sự kiện, với các công cụ đã cấu hình; run xuất hiện trong Hoạt động. **Mục theo
dõi của tôi** chỉ đọc các tài khoản cá nhân đã kết nối của bạn và gửi phát hiện vào Hộp thư
đến riêng của bạn. Mỗi lần kiểm tra thực hiện tối đa 30 yêu cầu model, kết quả dài sẽ bị cắt
bớt, nên một mục theo dõi trên workspace lớn vẫn rẻ. Mỗi tab có điều khiển tạo riêng. `/routines?tab=watches` mở mục theo dõi.

Tổ chức → AI và dịch vụ hiển thị từng thẻ riêng với công tắc và cài đặt có thể mở rộng. Bản tin hằng ngày và gợi ý dùng một model, budget và lịch gửi; giám sát và tin nhắn chào mừng có thẻ riêng. Có thể bỏ các thay đổi chưa lưu.

Tác vụ định kỳ theo lịch, theo sự kiện và giám sát dùng cùng khung hộp thoại, với phần đầu và điều hướng cố định cùng biểu mẫu cuộn. Tạo một mục theo dõi đi qua các bước Cấu hình, Tin nhắn và Lịch; Quay lại giữ bản nháp của bạn. Bộ chọn agent hiển thị cùng ảnh đại diện như trong trò chuyện. Cài đặt thực thi và gửi của mục theo dõi nằm chung trong một bảng Tùy chọn nâng cao.

Trên trang Tổng quan, Khám phá bắt đầu với tài khoản cá nhân và công việc hằng ngày. Rê chuột
lên biểu đồ nhỏ _Kỳ của bạn_ để đọc khoảng và giá trị của nó; chi tiêu được định dạng như tiền.
Dự án hiển thị mô tả, và hàng agent dùng cùng ảnh đại diện như trong trò chuyện.

Thẻ trên trang Tổng quan dùng cùng hàng gọn, dấu dịch vụ và nhãn trạng thái. Số đếm và biểu đồ thích ứng theo chiều rộng thẻ, kể cả bố cục tùy chỉnh. Phần giữ chỗ khi tải theo đúng loại nội dung đang tải; bản tin không khả dụng hiển thị nút thử lại thay vì báo rằng không có đề xuất nào.

Trò chuyện mới chào bạn theo giờ địa phương và hiển thị ô soạn tin gọn. Tệp nằm cạnh agent; cài đặt trò chuyện và biểu tượng khiên quyền nằm cạnh model. Mức sử dụng ngữ cảnh chỉ là một biểu tượng cho đến khi được mở.

Phía trên ô soạn tin, dòng thời gian Hộp thư đến hiển thị mục ưu tiên trước và sắp xếp từng nhóm mới nhất trước, với dấu nguồn và không có ngày. Chọn một hàng sẽ chuẩn bị một yêu cầu hành động có thể sửa trong ô soạn tin; Mở Hộp thư đến dẫn đến danh sách đầy đủ. Số phê duyệt liên kết đến hàng đợi phê duyệt. Trạng thái đang tải, thất bại và trống vẫn được phân biệt. Đọc chính tả và cuộc gọi dùng cùng bề mặt sáng như ô soạn tin. Widget Architect dùng chung thao tác chính và điều khiển đọc chính tả.

Trước tin nhắn đầu tiên, Tệp và mức sử dụng ngữ cảnh vẫn hiển thị nhưng bị vô hiệu. Menu đính kèm hiển thị trực tiếp các thao tác khả dụng. Điều khiển trò chuyện dùng các mục gọn cho kết nối và phê duyệt đã ghi nhớ; bản xem trước Hộp thư đến hiển thị nguồn và mức ưu tiên.

Tệp đính kèm nằm trong ô soạn tin trên một hàng cuộn. Ảnh an toàn hiển thị hình thu nhỏ cục bộ khi đang tải lên; tệp đang chờ tải lên hiển thị biểu tượng quay vô định thay vì một tỷ lệ phần trăm bịa ra. Gạch chân tab và lựa chọn phân đoạn trượt giữa các lựa chọn, và chọn ngay lập tức khi giảm chuyển động.

Trò chuyện mới hiển thị tối đa bốn prompt mở đầu từ agent đang hoạt động bên dưới ô soạn tin, chia hai cột khi đủ chỗ. Chọn một prompt sẽ thêm nó vào bản nháp có thể sửa. Gõ chữ sẽ ẩn các prompt này mà không di chuyển ô soạn tin; xóa bản nháp sẽ khôi phục chúng. Đặt tiêu điểm vào ô trống vẫn giữ hiển thị gợi ý tĩnh về lệnh `/` và tài nguyên `@`. Xác nhận trong bộ gõ IME không gửi tin nhắn.

Dòng thời gian xem trước tối đa hai mục Hộp thư đến, kể cả liên kết phê duyệt đang chờ nếu có, và liên kết đến Hộp thư đến đầy đủ. Khi tải, chỗ cho bản xem trước được giữ sẵn. Lần đọc Hộp thư đến và phê duyệt dùng lại ngay dữ liệu trong bộ nhớ đệm khi điều hướng, coi dữ liệu là mới trong 30 giây và giữ các mục không dùng trong 30 phút. Làm mới thất bại vẫn giữ các mục trong bộ nhớ đệm hiển thị kèm cảnh báo. Chuyển tài khoản và tổ chức vẫn giữ cách xóa bộ nhớ đệm hiện có.

Các trường, hàng menu, bộ chọn, tab và mục cài đặt dùng chung trong bảng điều khiển có cùng cách trình bày gọn. Thu gọn một biểu mẫu tùy chọn vẫn giữ bản nháp; trường bắt buộc không hợp lệ có thể mở lại mục của nó. Các mục mở rộng gốc dùng chung khoảng cách nút kích hoạt và có hiệu ứng ở nơi hỗ trợ kích thước nội tại, những nơi khác mở theo cách gốc thông thường. Chế độ giảm chuyển động và vùng chạm lớn hơn vẫn có sẵn.

Mở một cuộc trò chuyện đã lưu sẽ hiển thị ngay phần giữ chỗ của bản ghi, không chớp gợi ý chào mừng; thanh bên và bản ghi tải độc lập. Khi chủ động gửi, tin nhắn trượt lên gần đầu; tin nhắn trong hàng đợi không làm dịch chuyển vị trí đọc. Thao tác cuộn, chạm và bàn phím hủy việc trượt. Menu và hộp thoại dùng chung có hiệu ứng chuyển nhỏ, êm; tùy chọn Chuyển động tắt mọi hiệu ứng di chuyển.

Trò chuyện chính dùng ô soạn tin rộng. Thư viện model của nó nhóm các provider đã kết nối lên trước, kèm logo provider và tên viết hoa, với một danh sách Model duy nhất và một tab tài khoản hoặc khóa riêng. Chọn một model sẽ áp dụng nó ngay. Thông tin xác thực còn thiếu có thể được thêm qua các biểu mẫu Vault hiện có ngay trong bộ chọn, kể cả thông tin xác thực provider có cấu trúc; quyền và kiểm tra model hiện có vẫn được áp dụng. Nút micro và Gửi chuyển đổi theo thay đổi của bản nháp.

## Hộp thư đến { #the-inbox }

**Hộp thư đến**, nằm dưới Trò chuyện trên thanh bên, là những gì nền tảng tự mang đến
cho bạn: những gì [mục theo dõi](governance.md#proactive-work) của bạn tìm thấy trong các
kết nối và những gì lượt rà soát hằng đêm đề xuất. Con số bên cạnh là số mục đang chờ. Nó
đọc như một hộp thư: mỗi mục một hàng, mục khẩn cấp trước, kèm nguồn và thời điểm, và các
câu trả lời ngay trong hàng. Lọc theo nguồn, hoặc mở **Đã xong** để xem những gì bạn đã
nhận hoặc từ chối, và đưa một mục đã từ chối trở lại. **Những gì đã tìm thấy** trên thẻ
Mục theo dõi trong Tác vụ định kỳ mở nó, chỉ lọc các mục theo dõi. Các hàng ngắn hơn đứng
đầu trang Tổng quan của bạn dưới tên **Bản tin**, và cuộc trò chuyện trống với agent khởi
đầu đưa ra mục đầu tiên dưới dạng thẻ, kèm liên kết đến phần còn lại.

**Câu hỏi đang chờ bạn** xuất hiện trong **Tất cả** và **Khẩn cấp** khi một agent trò chuyện web đang chờ câu trả lời của bạn. Hàng hiển thị cuộc trò chuyện, agent và thời điểm hết hạn. Mở nó để trả lời trong cuộc trò chuyện gốc; chỉ mở thôi thì không xóa được mục. Mục được tính là đang chờ cho đến khi run tiếp tục, bị hủy hoặc câu hỏi hết hạn. Chỉ người được agent hỏi mới thấy mục này trong Hộp thư đến, độc lập với quyền phê duyệt.

Những gì một mục theo dõi tìm thấy mà không cần báo ngay sẽ chờ đến sáng của bạn: vào
giờ mà cài đặt chủ động của tổ chức quy định, một thông báo và một tin nhắn trực tiếp từ
mỗi bot Slack, Teams và Mattermost của tổ chức biết bạn sẽ liệt kê những gì mới. Mỗi phát
hiện chỉ nằm trong một bản tin.

Bộ chuyển tổ chức nằm dưới thương hiệu ở đầu thanh bên và hiển thị tên cùng ảnh đại diện
của tổ chức đang hoạt động. Mở nó để chuyển tổ chức hoặc truy cập các thao tác quản lý và
tạo tổ chức. Thanh bên thu gọn giữ ảnh đại diện làm bộ chuyển; menu trên điện thoại có
cùng điều khiển. Cài đặt tài khoản vẫn nằm trong menu tài khoản ở cuối.

Tìm kiếm nằm phía trên các đích đến của thanh bên, phím tắt của nó hiển thị trên máy
tính. Thông báo và menu tài khoản nằm dưới danh sách cuộn. Trên thiết bị cảm ứng, nút,
trường, tab và lựa chọn menu dùng chung có vùng chạm lớn hơn. Hộp thoại dùng phần chiều
cao hiển thị phía trên bàn phím ảo; bảng bên giữ tiêu điểm bàn phím bên trong và trả nó về
nút đã mở khi đóng. Trong ô tìm kiếm của danh sách, Escape xóa truy vấn trước và đóng hộp
thoại ở lần nhấn tiếp theo.

## Chuông thông báo { #the-bell }

Ở chân thanh bên: số đếm liên tục những gì bạn chưa đọc, và một cú nhấp mở ra chính
danh sách đó. Khác với widget ở trên, mở nó sẽ tải trang bạn đang xem chứ không phải
bản xem trước năm thẻ - **Tải thêm** tiếp tục lùi qua các trang của tổ chức bạn đang ở,
cộng với mọi thứ gửi đến toàn bộ bản triển khai, cho đến khi gặp những gì đã hết hạn.

Mỗi hàng bắt đầu bằng đối tượng của nó: khuôn mặt agent, với huy hiệu cho biết run
của nó ra sao, hoặc biểu tượng cho loại sự kiện - xanh lá cho run đã xong hoặc máy chủ
MCP hoạt động lại, đỏ cho lỗi hoặc budget đã cạn, hổ phách cho phê duyệt hoặc cảnh báo
budget.

Chuyển tổ chức thì chuông thuộc về tổ chức đó: thông báo từ tổ chức bạn vừa rời không
mất, nó nằm sau bộ chuyển. Quản trị viên bản triển khai là ngoại lệ duy nhất - chuông
của họ không bị thu hẹp theo tổ chức họ đang thao tác, vì đối tượng "admins" đến được
với họ mà không cần tư cách thành viên để giới hạn phạm vi.

Hàng có đích đến là một liên kết; hàng không có - thường là thông báo phát chung của
chính quản trị viên - chỉ có thể đánh dấu đã đọc. Đánh dấu một mục đã đọc, hoặc tất cả
cùng lúc, cập nhật số đếm ngay lập tức; không có gì ở đây phải chờ tải lại trang. "Đánh
dấu tất cả đã đọc" quét tối đa năm nghìn hàng chưa đọc, theo từng lô, rồi hỏi lại số đếm,
nên khi tồn đọng lớn hơn mức đó, huy hiệu vẫn hiển thị số còn chưa đọc và một cú nhấp nữa
sẽ hoàn tất, thay vì huy hiệu báo một hộp thư đến mà nó mới xử lý được một phần.

Mỗi cú nhấp luôn tiến xa hơn, kể cả khi toàn bộ lô là những hàng người đọc không còn
được xem. Nó không bao giờ đánh dấu những hàng đó: việc kiểm tra dựa trên quyền _hiện tại_,
nên một người bị hạ quyền trong một tuần rồi được khôi phục sẽ thấy các thông báo bảo mật
của tuần đó đã bị đánh dấu đọc. Thay vào đó, một lượt quét bị cắt ngắn cho biết nó dừng ở
đâu, và cú nhấp tiếp theo tiếp tục từ đó.

Cả số đếm và lượt quét đều cho biết khi chúng dừng ở giới hạn thay vì ở cuối hộp thư đến -
`approximate` trên `GET /notifications/unread-count`, `remaining` trên
`POST /notifications/mark-all-read` - vì nếu không, một số đếm bị chặn đúng ở giới hạn và
một số đếm thật đúng bằng giới hạn sẽ là cùng một con số.

Đã đọc không giống với đã gỡ, và cả hai đều có sẵn. Rê chuột lên một hàng sẽ hiện dấu
chéo để đưa nó ra khỏi danh sách; **Xóa** ở phần đầu đưa ra mọi thứ đang được liệt kê, cả
đã đọc lẫn chưa đọc. Xóa một mục chưa đọc cũng đánh dấu nó đã đọc, vì một hàng không còn gì
trên màn hình truy cập được thì không được tiếp tục tính vào huy hiệu. Giống "Đánh dấu tất cả
đã đọc", một lần xóa có giới hạn - một nghìn hàng - và tồn đọng dài hơn cần cú nhấp thứ hai.

Điều mà một hàng đã xóa _không_ làm là quay lại. Thông báo được giữ và chỉ thôi được liệt
kê chứ không bị xóa khỏi cơ sở dữ liệu, và đó chính là điều giúp việc không quay lại là
đúng: hộp thư đến nhận ra mục lặp lại dựa trên sự kiện mà nó mô tả, nên một hàng đã bị xóa
hẳn sẽ được lần kiểm tra budget tiếp theo hoặc lần thử lại tiếp theo ghi lại. Vì vậy, bỏ
qua một cảnh báo bạn đã xử lý là dứt điểm, cho lần xảy ra đó - một cảnh báo _mới_, về một
sự kiện mới, vẫn sẽ đến. Các hàng cũng tự hết hạn: chín mươi ngày sau khi được ghi nếu đã
đọc, một năm trong mọi trường hợp.

Những gì đến đây và những gì có thể tắt thuộc phần giải thích của
[Quản trị](governance.md#alerts) — trang này chỉ nói về hai nơi bạn đọc chúng: chuông cho
những gì vừa xảy ra, thẻ trên trang Tổng quan cho một số ít mục gần nhất, vào lần tới bạn
mở trang.

## Trợ lý { #the-assistant }

**Architect** nằm ở phần đầu màn hình điện thoại cạnh thông báo và ở góc dưới bên
phải trên máy tính: một agent mà mọi tổ chức đều có mà không cần cài gì, được chia
sẻ với mọi người được phép chạy agent (`agents:run`). Nó được gắn với
[máy chủ MCP của chính nền tảng](mcp.md#agenticos-as-an-mcp-server). Hãy hỏi nó agent
nào trả lời được câu hỏi về hoàn tiền, vì sao run tối qua thất bại, hoặc trong một kho
tri thức có gì.

Hãy nói với nó một agent cần làm gì và nó sẽ cùng bạn xây agent đó, mỗi lần một câu
hỏi, mỗi câu kèm các câu trả lời đề xuất: nó chọn capability, kho tri thức và model,
giải thích lý do trong một dòng, soạn bản nháp agent, thử bản nháp chưa xuất bản bằng
chính câu hỏi của bạn, sửa những gì sai, và xuất bản khi bạn duyệt. Nó thiết lập tác vụ
định kỳ theo cùng cách.

Trước khi bất cứ thứ gì thay đổi, nó cho bạn xem những gì cần duyệt: bản nháp agent
được hiển thị chính là bản nháp - nơi nó được tạo, tên, những gì nó được làm và chỉ dẫn
của nó - còn mọi thứ khác hiển thị đúng lệnh gọi sẽ thực hiện. Nó hành động bằng quyền
của bạn, nên nó tìm và làm được những gì bạn làm được, không hơn. Chi phí của nó được
tính như của mọi agent khác.

Một bong bóng lời thoại phía trên nó nói về những gì đang chờ bạn — phê duyệt, một tổ
chức chưa có agent nào — hoặc về trang bạn đang xem, và thỉnh thoảng đưa ra một mẹo.
Nhấp vào bong bóng để hỏi nó; × tắt tiếng trang đó, và chuông trong cửa sổ của nó tắt
hẳn các bong bóng. Nếu không được trả lời, bong bóng mờ dần sau vài giây. Nếu để yên
dưới một phút, nút sẽ thu vào mép phải màn hình, chừa lại một mẩu nhỏ để kéo ra - có dấu
chấm khi có gì đang chờ - và nằm yên ở đó qua các trang cho đến khi được mở.

Trên điện thoại không có bong bóng - nó sẽ che mất trang mà nó đang nói đến - và nút
mang dấu chấm thay thế. Các phê duyệt mà nó đã nêu vẫn được nêu trong suốt phần còn
lại của tab trình duyệt, kể cả khi một liên kết tải lại bảng điều khiển.

Cửa sổ của nó chính là trò chuyện của bảng điều khiển, không phải một trang nằm trong
trang, và mở ra với bốn ô, nên tin nhắn đầu tiên chỉ cần một cú nhấp; nó giữ lịch sử
trò chuyện riêng. Trên điện thoại nó chiếm toàn màn hình.

Khi nó nhắc đến một trang, liên kết sẽ mở trong bảng điều khiển phía sau cửa sổ và chỉ
vào đúng điều khiển nó muốn nói — nút tạo agent, tab chứa phê duyệt. Biểu tượng máy ảnh
ở phần đầu cửa sổ cho nó xem trang bạn đang ở: trình duyệt hỏi bạn chia sẻ tab nào, và
một ảnh được đính kèm vào tin nhắn tiếp theo của bạn.

Nó lập kế hoạch cho các việc dài hơn dưới dạng danh sách kiểm tra mà bạn có thể theo
dõi, ghi chú về bạn giữa các cuộc trò chuyện, có thể cho bạn biết agent của bạn tốn bao
nhiêu, và không xóa gì ngoài một bản nháp agent nó lỡ tạo nhầm và một tác vụ định kỳ bạn
yêu cầu gỡ. Ngoài phê duyệt và tổ chức trống, bong bóng của nó lên tiếng khi một run của
bạn vừa thất bại và khi một biểu mẫu đã mở dở dang được một phút.

Trước khi kết nối model, Architect mở cùng cuộc trò chuyện đó với một thẻ thiết lập trực quan, một danh sách kiểm tra ngắn và thao tác cài đặt model. Bạn có thể viết tin nhắn trong widget hoặc chọn bản nháp Architect trong trò chuyện: nó lưu một câu trả lời thiết lập và thẻ vào cuộc trò chuyện mà không gọi model hay ghi nhận run AI nào. Câu trả lời dùng tên của agent đã chọn. Các thao tác cấu hình tuân theo quyền; các thành viên khác thấy hướng dẫn dành cho quản trị viên. Sau khi xuất bản, cuộc trò chuyện bình thường tiếp tục mà không đóng widget.

Architect là một agent như mọi agent khác, nên tên, model, tri thức và phần còn lại
trong spec của nó được sửa trong Agent Builder - bởi người được phép thay đổi cài đặt
của tổ chức, vì mọi người trong tổ chức đều chạy nó. Trang của tổ chức có một thẻ để tắt
nó cho mọi người và liên kết đến Agent Builder. **Cài đặt → Trợ lý** chỉ chứa các mẹo
của riêng bạn.

## Mặc định của agent đi kèm { #shipped-agent-defaults }

Mặc định của AgenticOS, Architect và agent mới không bao gồm công cụ lập kế hoạch nháp. Agent báo tiến độ trong trò chuyện và dùng Tác vụ được quản lý qua AgenticOS MCP cho công việc cần được lưu giữ.

Cả agent khởi đầu và agent mới tạo trong bảng điều khiển đều có Theo dõi lệnh, Chủ đề nền, Làm việc khi công cụ chạy, tìm kiếm cuộc trò chuyện cũ có giới hạn và tìm kiếm công cụ dùng BM25 cục bộ với năm kết quả. Chúng có các agent chuyên trách về nghiên cứu, khám phá và xem xét, agent chuyên trách động và ủy quyền đồng bộ/bất đồng bộ tự động. Lệnh theo dõi kết thúc cùng lượt và cần một shell lâu dài; chủ đề nền tồn tại sau lượt. Cuộc trò chuyện cũ chỉ được tìm khi cần, với các đoạn trích trước các cửa sổ bản ghi có giới hạn; trò chuyện nhóm và run không có người giám sát không thể tìm trong lịch sử riêng tư.

Chỉ AgenticOS đi kèm mới có Sử dụng máy tính, trình duyệt web và Agent lập trình. Sử dụng máy tính và lập trình mặc định dùng máy tính đã được duyệt; lập trình trong sandbox cần thông tin xác thực được cấu hình riêng. Trình duyệt đi kèm cũng dùng máy tính đã ghép nối; quản trị viên có thể thay vào đó cấu hình endpoint trình duyệt cho bản triển khai. Agent mới trong bảng điều khiển kế thừa thiết lập chung mà không có ba công cụ này. AgenticOS trả lời trực tiếp các câu hỏi về nền tảng bằng tài liệu hướng dẫn của nó và AgenticOS MCP. Mặc định đi kèm không còn ghim Architect; một lần ghim đi kèm chưa bị đụng đến sẽ bị gỡ khi làm mới, còn các agent được ủy quyền tùy chỉnh vẫn được bảo vệ.

Mọi tổ chức đều có **AgenticOS**, một đồng nghiệp đa dụng, và **Architect**, trợ lý
thiết lập nền tảng. Cả hai đều có bộ nhớ. Agent mới tạo trong bảng điều khiển bắt đầu từ
mẫu AgenticOS hiện tại; tác giả của chúng sau đó có thể thay đổi prompt và công cụ.
AgenticOS có thể nhờ Architect đã xuất bản trợ giúp về nền tảng qua các công cụ
AgenticOS MCP hiện có, tuân theo cùng quyền, budget và phê duyệt.

Mở bảng điều khiển cũng kiểm tra các mặc định đã cài. Chỉ dẫn, capability, liên kết MCP,
skill và agent khởi đầu chưa bị sửa sẽ nhận các bản cập nhật đi kèm. Chỉ đổi model hoặc
budget không đóng băng các mặc định đó, và những lựa chọn ấy được giữ nguyên. Prompt và
cài đặt công cụ tùy chỉnh vẫn là của bạn. Một chỉnh sửa chưa xuất bản vẫn là bản nháp;
làm mới agent đang chạy không xuất bản nó. Agent đã lưu trữ vẫn ở trạng thái lưu trữ.
Agent kiểu cũ chỉ được tiếp nhận khi nhận ra được nguồn gốc đi kèm hoặc các mặc định lịch
sử của chúng, không chỉ dựa vào tên hiển thị.

Trò chuyện hiển thị các lần ghi và sửa bộ nhớ đã được xác nhận, kèm liên kết đến **Bộ nhớ
của bạn**; các lần bị từ chối và các nhận định bị tranh chấp không được báo là đã lưu thành
công. Tác vụ định kỳ hoặc mục theo dõi được đề xuất xuất hiện dưới dạng thẻ thiết lập và
chỉ hoạt động sau khi được xem xét. Biểu mẫu tác vụ định kỳ và mục theo dõi giữ các tùy
chọn thực thi và gửi trong **Tùy chọn nâng cao**, giữ nguyên các mặc định hiện có.

## Thay đổi từ nơi khác { #changes-made-elsewhere }

Một trang đang mở luôn bắt kịp các thay đổi được thực hiện ở nơi khác: bảng điều khiển
của đồng nghiệp, một script dùng [khóa API](api.md), Claude Code qua
[máy chủ MCP của nền tảng](mcp.md#agenticos-as-an-mcp-server), hoặc Architect. Mỗi lần
ghi thành công được thông báo đến các bảng điều khiển đang mở của tổ chức ngay khi đã
commit, kể cả những thay đổi chỉ bảng điều khiển mới thực hiện — chia sẻ, tác vụ định kỳ,
bot kênh, chia sẻ cho phòng ban, cài đặt thông báo — và trang danh sách hoặc trang chi tiết
không có gì chưa lưu sẽ tải lại dữ liệu ngay tại chỗ. Agent được tạo bằng một khóa sẽ xuất
hiện trên trang Agent mà không cần tải lại, và agent được chia sẻ ở một tab sẽ hiển thị đối
tượng mới ở tab khác.

Run cũng được thông báo, khi bắt đầu, khi dừng chờ một phê duyệt hoặc câu hỏi, và khi kết
thúc: một run do lịch kích hoạt sẽ xuất hiện trên trang Hoạt động đang mở và đổi trạng thái
ở đó, mà bạn không cần gửi yêu cầu nào.

Dataset cũng vậy: một test case được thêm hoặc gỡ, một thay đổi về chấm điểm, một điểm số
hoặc quyết định xem xét, và các bản nháp mà [trình tạo test case](datasets.md#generating-cases)
hoàn thành ở chế độ nền, xuất hiện trong tab Đã tạo của một dataset đang mở mà không cần
tải lại.

Khoảng trống tri thức được thông báo theo cùng cách: một chủ đề bị bỏ qua hoặc được soạn
nháp ở một tab, và các câu hỏi mà lượt nhóm chạy mỗi 15 phút xếp vào, sẽ xuất hiện trên tab
Khoảng trống tri thức đang mở mà không cần tải lại.

Builder là ngoại lệ, vì nó lưu bản nháp của bạn trong lúc bạn gõ. Khi agent bạn đang sửa
thay đổi ở nơi khác, nó ngừng lưu và tải phiên bản mới. Nếu không có gì chưa lưu, nó chỉ
việc nhận phiên bản đó; nếu có chỉnh sửa chưa lưu, nó cho bạn biết ai đã thay đổi và qua
đâu, rồi chờ bạn chọn **Tải lại** (phiên bản của họ) hoặc **Giữ thay đổi của tôi** (của bạn,
được lưu đè lên của họ).

Bạn chỉ nghe về những gì bạn được đọc: thay đổi với một agent, skill, kho tri thức, tệp
ngữ cảnh, trang, khóa, máy chủ MCP hoặc dataset mà bạn không thấy sẽ không bao giờ đến bảng
điều khiển của bạn, và một lần xóa chỉ đến những vai trò thấy được mọi hàng thuộc loại đó.
Run đến những vai trò đọc lịch sử run hoặc quyết định phê duyệt, khoảng trống tri thức đến
những vai trò đọc mọi run, bot kênh đến những vai trò quản lý chúng, và thông báo của bạn
chỉ đến bạn. Khi kết nối bị ngắt, bảng điều khiển vẫn hoạt động như trước và tự kết nối lại.

## Trò chuyện { #chat }

Phòng chung, trò chuyện dự án và cuộc trò chuyện được chia sẻ để chỉnh sửa phát lại các lượt trò chuyện hiển thị thay vì các điểm lưu model ẩn. Người tham gia khác không kế thừa kết quả công cụ hay suy luận riêng tư từ tác giả trước; agent truy vấn lại bằng kết nối của người hiện tại khi cần. Rẽ nhánh từ một nguồn được chia sẻ cũng bỏ lại các điểm lưu ẩn. Trò chuyện web riêng tư và tin nhắn trực tiếp giữ lịch sử model có cấu trúc.

Điểm lưu riêng tư gắn với agent, các đích model đã phân giải kể cả kết nối dự phòng, và tài khoản MCP, endpoint và thế hệ xác thực đang hoạt động được dùng cho lượt đó. Thay đổi agent, endpoint hoặc kết nối sẽ dựng lại lịch sử từ các lượt trò chuyện hiển thị thay vì gửi kết quả công cụ ẩn trước đó cho một bên nhận khác.

Các điểm lưu cũ hơn không có thông tin nguồn gốc này cũng dùng bản ghi hiển thị. Một run đang chờ không thể tiếp tục sau khi đích của nó thay đổi; hãy khôi phục cấu hình ban đầu hoặc bắt đầu một lượt mới. Các run đang chờ được tạo trước khi thông tin nguồn gốc bên nhận được ghi lại phải được khởi động lại.

Đây là nơi bạn trò chuyện với một agent đã xuất bản. Bộ chọn quyết định agent nào trả
lời, và run hoạt động y hệt như trong Slack hay phía sau API — cùng budget, cùng cổng phê
duyệt, cùng dấu vết kiểm toán, vì
[mọi bề mặt đều đi qua cùng một bộ chạy](channels.md).

**Danh sách cuộc trò chuyện** cho biết mỗi chuỗi trò chuyện là với ai và lần cuối có hoạt
động khi nào. Chuỗi có run vẫn đang làm việc hiển thị biểu tượng quay và thời gian đã chạy;
chuỗi có câu trả lời bạn chưa xem kể từ lần mở gần nhất mang một dấu chấm, và mở nó sẽ xóa
dấu chấm - chỉ với bạn, vì một chuỗi được chia sẻ được mỗi người đọc đọc riêng.

Cuộc trò chuyện người khác chia sẻ với bạn nằm trong **Được chia sẻ với bạn**, dưới mục
yêu thích của bạn. Việc đổi tên, chia sẻ, lưu trữ hay xóa chúng thuộc về người sở hữu.
Menu của chúng cho phép bạn thêm hoặc bỏ yêu thích, hoặc **Gỡ khỏi trò chuyện của tôi**,
thao tác này chấm dứt quyền truy cập của bạn và giữ nguyên cuộc trò chuyện với mọi người
khác. Cuộc trò chuyện được chia sẻ chỉ để đọc thì không có ô nhập tin nhắn. Khi ai đó chia
sẻ một cuộc trò chuyện với bạn, bạn nhận được thông báo để mở nó. Cuộc trò chuyện được chia
sẻ chưa đọc và yêu thích dùng các dải thông thường của chúng.

Trong **Chia sẻ**, mỗi người được chia sẻ cuộc trò chuyện có bộ chọn **Xem** hoặc **Sửa**
cạnh tên, để thay đổi những gì họ được làm mà không cần thu hồi rồi chia sẻ lại. Liên kết
chia sẻ luôn chỉ cho phép xem.

Chia sẻ trực tiếp bị giới hạn mỗi phút ở 100 lần thử cho mỗi tổ chức, 20 cho mỗi người gửi, 20 cho mỗi người nhận và năm cho mỗi cặp người gửi–người nhận trong tổ chức đó. Cuộc trò chuyện mới không đặt lại các giới hạn này. Lần chia sẻ bị từ chối trả về `429` kèm khoảng thời gian chờ thử lại và không tạo chia sẻ cũng như thông báo. Danh sách được chia sẻ và quyền truy cập hiệu lực được làm mới mỗi 15 giây khi trang đang hoạt động.

Có ba điều về ô soạn tin đáng biết.

**Tài khoản của chính bạn.** Agent được gắn với
[tài khoản riêng của mỗi người](mcp.md#whose-account-a-binding-speaks-through) trên một
dịch vụ sẽ làm việc với dịch vụ đó dưới danh nghĩa bạn. Điều khiển của trò chuyện liệt kê
những dịch vụ nào của agent cần tài khoản của bạn và từng dịch vụ đã sẵn sàng chưa, kèm nút
kết nối mở trang đồng ý của provider trong tab mới. Chọn hỏi trước khi kết nối thì không có
gì xuất hiện cho đến khi agent thực sự cần dịch vụ: khi đó câu trả lời tạm dừng ở một thẻ
có nút đó, và khi tài khoản đã được kết nối, chính câu trả lời ấy tiếp tục với tài khoản.
**Bỏ qua** cho phép nó tiếp tục mà không có tài khoản.

**Tệp đính kèm** được phân tích và chỉ được giao cho cuộc trò chuyện đó; chúng không được
thêm vào [bộ tài liệu tri thức](file-processing.md). Xem
[Xử lý tệp](file-processing.md#chat-file-uploads).

**Lệnh gạch chéo** được mở rộng thành một prompt trước khi tin nhắn được gửi. Các lệnh có
sẵn đi kèm sản phẩm; bạn có thể viết lệnh riêng trong **Cài đặt → Lệnh gạch chéo**, và ẩn
bất kỳ lệnh có sẵn nào bạn không dùng. Chúng là của bạn, không phải của tổ chức.

**`@` chỉ cho agent một thứ cụ thể.** Gõ `@` và một menu đưa ra những gì agent dùng được,
theo thứ tự: các máy chủ MCP của nó, các agent mà nó giao việc (khi bật capability ủy
quyền), các capability của nó - **Sandbox**, **Nghiên cứu web** - các skill, rồi kho tri
thức và tệp ngữ cảnh. Lựa chọn nằm lại trong văn bản của bạn dưới dạng `@Name`, được đánh
dấu bằng logo, và agent được yêu cầu dùng nó - công cụ của một máy chủ, công cụ của một
capability, tìm kiếm của một kho tri thức, một skill - mà không dán nội dung của thứ đó vào.
Nêu tên một agent là giao việc cho agent đó; điều này không bao giờ thay đổi ai là người trả
lời. Xóa `@Name` thì lựa chọn mất. Liên kết bạn dán vào hiển thị biểu tượng của trang phía
trên ô và trong tin nhắn đã gửi. Một lần nhắc đến không bao giờ mở rộng phạm vi agent được
truy cập: máy chủ kiểm tra lại từng lần nhắc dưới danh nghĩa bạn, đối chiếu với những gì
agent đã có. Trong bảng thử nghiệm của Builder, menu đọc bản nháp bạn đang thử. Khi cuộc trò
chuyện còn trống, ô nhập luân phiên hiển thị các ví dụ dựng từ những gì agent dùng được -
máy chủ của nó, một capability, một agent được ủy quyền, một skill - và `/`; chúng biến mất
ngay khi bạn nhấp vào ô. Phía trên ô, các thẻ là **tin nhắn mở đầu** của chính agent, được
đặt dưới phần chỉ dẫn trong Builder; agent không có tin nhắn mở đầu nào sẽ đưa ra bốn thẻ
của chính trò chuyện, hai trong số đó để hỏi nó làm được gì và để thiết lập một tác vụ định
kỳ.

Danh sách cuộc trò chuyện giữ agent chính và cũng nêu tên Claude Code hoặc Codex khi báo cáo tác vụ đã lưu cho thấy chúng đã làm việc trong chuỗi. Thanh bên, trò chuyện dự án, trang Tổng quan và lịch sử Hỏi nhanh dùng chung ảnh chân dung và nhãn. Mỗi bộ khung lập trình xuất hiện một lần, vẫn còn sau khi làm mới và độc lập với cài đặt trò chuyện hiện tại; chọn một bộ khung mà không chạy nó sẽ không thêm nó vào lịch sử.

Bảng Tệp nhóm tệp theo thư mục, giữ các tệp trùng tên ở thư mục khác nhau tách biệt. Bản xem trước HTML tải stylesheet cục bộ và các tài nguyên lồng nhau của chúng qua cùng quyền truy cập tệp như trang. Xem trước và Nguồn vẫn tách riêng; script luôn bị tắt. Nếu một stylesheet được liên kết không đọc được, bản xem trước cho biết cái nào bị lỗi.

Tệp bị một lượt thay đổi được liên kết bên dưới câu trả lời của lượt đó. Tác vụ lập trình dùng tập thay đổi đã lưu, kể cả các chỉnh sửa qua shell; tác vụ không có tập thay đổi dùng báo cáo của bộ khung. Bảng tác vụ có **Hoàn tác tác vụ này** khi bạn được sửa workspace gốc của nó và bản chụp của nó đầy đủ. Các liên kết này mở tệp hiện tại trong workspace, không phải một bản chụp có phiên bản.

Hoàn tác chạy như một job bền vững trong workspace cuộc trò chuyện được cô lập. Bản chụp ở phạm vi chia sẻ luôn chỉ đọc. Bảng hiển thị tiến độ; kết quả không xác định sẽ giữ chỗ workspace cho đến khi Thử hoàn tác lại kiểm tra các tệp của nó.

Bản chụp hoàn tác bị giới hạn ở 2 MiB mỗi tệp và 16 MiB trên toàn bộ các blob trước/sau; thay đổi lớn hơn vẫn xem được nhưng không hoàn tác được. Việc xác minh cũng giới hạn lượng đọc các bản chụp cũ hơn. Mức chấp nhận cho phép sáu yêu cầu mỗi người và hai mươi yêu cầu mỗi tổ chức mỗi phút, với mức trần cục bộ khi Redis gặp sự cố. Mỗi tổ chức chạy tối đa một job hoàn tác tại một thời điểm.

Trò chuyện dùng cùng dòng thời gian theo trình tự cả khi trực tiếp và khi xem lịch sử. Lệnh gọi công cụ thường lệ và suy luận nằm sau các điều khiển công việc thu gọn. Tin nhắn tiến độ, câu trả lời, biên nhận câu hỏi và đầu ra trực quan giữ vị trí khi run kết thúc. Mở rộng công việc sẽ hiện từng lệnh gọi mà không tự động mở đối số của chúng. Câu hỏi và phê duyệt giữ trạng thái đang chờ cho đến khi được giải quyết.

Các bước công cụ mở rộng hiển thị đối số và kết quả thô. Biểu đồ, nội dung đa phương tiện được tạo, tệp được tạo ra và báo cáo thay đổi lập trình xuất hiện một lần trong cuộc trò chuyện, bên ngoài chi tiết công việc. Bản xem trước dùng cùng ranh giới truy cập đã xác thực hoặc được lưu trữ như cuộc trò chuyện.

Câu hỏi xuất hiện bên trong cuộc trò chuyện, bên ngoài khu vực ô soạn tin. Các lựa chọn vẫn hiển thị và bị vô hiệu trong lúc câu trả lời được gửi, cho đến khi máy chủ xác nhận. Câu hỏi đã được xác nhận trở thành một biên nhận trả lời gọn; mở rộng nó một lần để đọc mọi câu hỏi và câu trả lời. Một nút phía trên ô soạn tin đưa bạn về câu hỏi đang chờ. Đọc các tin nhắn cũ vẫn giữ vị trí của bạn và câu hỏi mới đến không giành tiêu điểm.

Phê duyệt trong trò chuyện nằm trong một thẻ gọn cạnh ô soạn tin: thao tác, biểu tượng của nó và tiêu đề tác vụ hoặc đối tượng, với các đối số bổ sung nằm sau Chi tiết. Duyệt và Từ chối nằm cạnh yêu cầu, hoặc bên dưới trên màn hình hẹp. Hoạt động đã hoàn tất dùng dấu hoàn tất kín đáo, các bước đang chờ giữ trạng thái riêng, và các bước đang chạy giữ biểu tượng thao tác thay vì tạo hiệu ứng một quả cầu riêng cho mỗi lệnh gọi.

Mở lại một cuộc trò chuyện cũng khôi phục phê duyệt và câu hỏi của các công cụ được ủy quyền không có trong dòng thời gian của agent cha. Một agent được ủy quyền đang tạm dừng được hiển thị là đang làm việc trong quá trình tiếp tục qua HTTP đã được duyệt. Một agent được ủy quyền đã xuất bản và đã xong vẫn giữ kết quả riêng khi agent cha dừng ở một quyết định khác.

Văn bản đang đến vẫn đọc được trong lúc mô-đun định dạng Markdown của nó tải. Ô soạn tin dùng bề mặt đục với trạng thái tiêu điểm kín đáo, không có viền chuyển động hay làm mờ nền.

Phần công việc mở rộng có giới hạn chiều cao và vùng cuộn riêng cả khi đang thực thi trực tiếp lẫn khi phát lại. Các đoạn liền kề của cùng một run agent dùng chung một bản tóm tắt và thời điểm bắt đầu của run, kể cả tin nhắn tiến độ giữa các công cụ và phần tiếp tục sau phê duyệt. Một agent khác hoặc một tin nhắn người dùng xen giữa sẽ bắt đầu một lượt riêng. Các trao đổi agent đã xong và lồng nhau vẫn có sẵn, kể cả báo cáo của agent lập trình; mở một trao đổi để kiểm tra chỉ dẫn, phản hồi và suy luận đã thu gọn của nó.

Các lần ghi MCP thành công hiển thị thẻ có liên kết cho dự án, bảng, tác vụ, bản ghi, agent, quy trình, skill và Ngữ cảnh. Lỗi không trở thành thẻ thành công. Sau khi gửi tin nhắn, trò chuyện đặt nó gần đầu, chừa chỗ cho câu trả lời; cuộn thủ công sẽ giữ vị trí của bạn. Bộ chọn Người và Agent cuộn bên trong hộp thoại bản ghi. Câu hỏi vẫn có sẵn sau khi một phê duyệt tiếp tục cuộc trò chuyện qua HTTP.

Thông báo phát hiện nằm cạnh ô soạn tin. Khi bạn mở lại hoặc làm mới một cuộc trò chuyện, các phê duyệt công cụ đang chờ xuất hiện lại dưới dạng thẻ quyết định với chi tiết, Duyệt và Từ chối cho những người được quyết định. Hộp thư đến và chuông cũng hiển thị thông báo phê duyệt. Một yêu cầu đơn lẻ dùng thanh gọn với chi tiết có thể mở rộng. Trong Hộp thư đến, Thảo luận với agent luôn hiển thị và các thao tác khác chuyển vào menu của hàng. Trò chuyện làm nổi bật liên kết đến tài nguyên của bảng điều khiển và cho mã nội tuyến một nền trung tính riêng.

**Bên dưới một câu trả lời.** Agent có [Gợi ý tiếp theo](reference/capabilities.md#follow-ups)
đưa ra tối đa ba bước tiếp theo dưới dạng nút bên dưới câu trả lời mới nhất, và một cú
nhấp sẽ gửi bước đó. Một dòng cho biết nó đã ghi nhớ hoặc quên điều gì về bạn, kèm
**Quản lý** dẫn đến [chính các ghi chú đó](reference/capabilities.md#memory-files) - yêu
cầu nó quên điều gì thì nó sẽ quên. Khi một yêu cầu cần capability mà agent không có, một
thẻ sẽ đề nghị bật capability đó, hoặc hỏi chủ sở hữu agent
([cách làm](reference/capabilities.md)).

**Giữ lại một yêu cầu đã hiệu quả.** Rê chuột lên tin nhắn của chính bạn: biểu tượng lịch
biến nó thành một tác vụ định kỳ - cùng prompt đó, mặc định hằng tuần, trên agent đã trả lời
- còn biểu tượng robot nhờ Architect xây một agent làm việc đó. Rê chuột lên câu trả lời và
biểu tượng dấu trang nhờ Architect tạo một [skill](skills.md) từ cách việc đó đã được làm,
để lần sau mọi agent đều làm được theo cùng cách; nó nhận yêu cầu của bạn và câu trả lời,
và được đề xuất cho người được phép viết skill.

**Liên kết chỉ đúng chỗ.** Một liên kết bảng điều khiển mà agent viết trong câu trả lời -
"đây là nút kết nối Gmail của bạn" - mở trang đó mà không tải lại bảng điều khiển, và tham
số `?highlight=` trong liên kết chỉ vào đúng điều khiển được nêu tên, giống như các liên kết
của Architect.

**Agent AgenticOS tìm hiểu về bạn.** Khi tài khoản của bạn chưa có thông tin gì về vai trò
hay công việc của bạn, một lời chào sẽ bắt đầu một cuộc phỏng vấn ngắn: bạn làm gì, tuần
của bạn bận với những việc gì, bạn làm việc trong những công cụ nào - mỗi lần một câu hỏi,
mỗi câu có các câu trả lời để chọn. Những gì bạn nói được lưu vào hồ sơ, nên từ đó mọi agent
đều biết, và cuộc phỏng vấn kết thúc với tối đa ba thẻ để thiết lập - một tác vụ định kỳ,
một dịch vụ cần kết nối, một agent của riêng bạn - mỗi thẻ một cú nhấp. Bỏ qua một câu hỏi,
hoặc yêu cầu một việc thực tế, và nó sẽ làm việc đó thay vì tiếp tục hỏi.

**Hỗ trợ cá nhân.** Ở nơi tổ chức của bạn bật tính năng này, nền tảng kết hợp lịch sử
trò chuyện bạn được đọc với bộ nhớ trong phạm vi của bạn, hồ sơ, các dự án bạn thấy được,
tác vụ riêng tư hoặc được giao, tác vụ định kỳ hiện tại, siêu dữ liệu bảng bạn thấy được và các quyết định trước đó trong Hộp thư đến. Bản ghi trong bảng không được đọc trừ khi chúng là tác vụ có kiểu. Các thay
đổi đáng kể sẽ đưa một lần làm mới nền vào hàng đợi; lượt rà soát buổi sáng vẫn là lưới an
toàn. Lịch sử được lập chỉ mục theo các đoạn có giới hạn với trích dẫn liên kết đến nguồn.
Các đoạn không thay đổi dùng lại điểm lưu của chúng; một lần đọc không có gì thay đổi sẽ không
gọi model. Lịch sử lớn được xử lý tiếp qua nhiều job thay vì bị cắt còn bảy ngày hay 400 ký
tự đầu tiên. Các quyền, lựa chọn từ chối tham gia và giới hạn chi tiêu hiện có vẫn được áp dụng.

Một đề xuất phải trích dẫn bằng chứng đã được cung cấp và vượt qua lần kiểm tra thứ hai bằng
model. Nó có thể đề xuất một agent theo yêu cầu, một công việc lặp lại, một tác vụ hiện có
hoặc một tính năng khả dụng liên quan. Câu trả lời đã xác thực cho một câu hỏi gốc được tính
là bằng chứng từ con người; kết quả tùy ý từ công cụ bên ngoài thì không. Các lựa chọn lịch còn
thiếu vẫn là câu hỏi. Đề xuất xuất hiện trong **Gợi ý**, còn phát hiện của tác vụ định kỳ vẫn
nằm trong **Kết quả tác vụ định kỳ**. Mở một đề xuất sẽ bắt đầu một cuộc thảo luận cụ thể,
không phải một run hay một lần kích hoạt. Công việc tốn phí, lịch và xuất bản vẫn giữ các yêu
cầu phê duyệt hiện có. Một tác vụ định kỳ đã xóa không được coi là đang tạm dừng, và ý định đã
bị bỏ qua sẽ không được nhắc lại.

Danh sách tác vụ và tài nguyên có giới hạn và được đánh dấu là chưa đầy đủ khi cần; một mục
không có trong danh sách chưa đầy đủ không chứng minh rằng mục đó không tồn tại.

Việc bảo trì bộ nhớ ưu tiên các lượt của con người khi cắt gọn bản ghi cho vừa budget và đưa
các câu trả lời đã xác thực cho câu hỏi gốc vào theo thứ tự thời gian. Nó giữ nguyên các quy
tắc về độ bền và phạm vi hiện có: một tác vụ tạm thời không phải là chức danh lâu dài. Liên
kết trò chuyện có `?agent=<slug>` sẽ mở agent đó.

**Giờ làm việc** trong **Cài đặt → Hồ sơ** cho agent biết khi nào bạn làm việc, để tác vụ
định kỳ chúng đề xuất rơi vào trong ngày làm việc của bạn. Không có gì phải chờ theo giờ này:
đó là kiến thức cho agent, không phải lịch.

Mở lại một cuộc trò chuyện sẽ hiển thị các tin nhắn mới nhất trước. Dùng **Tải tin nhắn cũ hơn** phía trên bản ghi để đọc các lượt cũ hơn. Câu trả lời đang diễn ra và kết quả chưa lưu vẫn hiển thị trong lúc lịch sử đã lưu được làm mới.

Nếu một câu trả lời của trợ lý không lưu được, trò chuyện sẽ nhắc bạn sao chép văn bản cần thiết trước khi rời đi. Điều này cũng áp dụng cho câu trả lời dở dang từ các run bị gián đoạn. Văn bản đã truyền vẫn hiển thị, nhưng có thể bị mất khi bạn mở lại cuộc trò chuyện.

**Trong lúc agent làm việc**, những gì bạn gửi sẽ chờ câu trả lời của nó, như trong mọi
ứng dụng trò chuyện: chúng nằm trong hàng đợi phía trên ô soạn tin và được gửi đi khi run kết
thúc. Kéo một tin nhắn trong hàng đợi, hoặc dùng các mũi tên của nó, để đổi thứ tự. **Gửi
ngay** đưa tin nhắn vào tác vụ đang chạy - agent đọc nó ở bước tiếp theo và điều chỉnh hướng
đi mà không bắt đầu lại, và tin nhắn xuất hiện trong cuộc trò chuyện tại đúng chỗ nó được đưa
vào. Tin nhắn có kèm tệp luôn chờ câu trả lời. Slack, Telegram và Mattermost giữ hành vi riêng,
được mô tả trong [Kênh](channels.md).

**Rời đi khi agent đang trả lời.** Bạn không phải chờ. Đóng tab, thoát ứng dụng hoặc mở một
cuộc trò chuyện khác, và agent tự hoàn thành câu trả lời: nó được đưa vào cuộc trò chuyện, và
chuông - cùng một email, nếu bạn bật email cho run hoàn tất hoặc thất bại - báo cho bạn biết,
kèm liên kết quay lại. Một lượt vẫn chạy sau một giờ mà không có ai theo dõi sẽ bị dừng, và bạn
được báo điều đó thay thế ([`CHAT_DETACHED_TURN_MINUTES`](configuration.md#a-chat-turn-left-running)).
Lượt đang chờ một phê duyệt hoặc câu trả lời của bạn cho một câu hỏi sẽ báo cho bạn qua chính
những kênh đó. Quay lại khi nó vẫn đang trả lời - vào cuộc trò chuyện, từ một tab khác, sau khi
tải lại - và trò chuyện sẽ tiếp nhận câu trả lời ở đúng chỗ đang dở, với mọi thứ nó đã làm đến
lúc đó, và tiếp tục hiển thị khi nội dung đến.

**Trên điện thoại** trò chuyện hoạt động như một ứng dụng nhắn tin: ô soạn tin nằm phía trên
bàn phím và cuộc trò chuyện giữ ở tin nhắn cuối cùng khi bàn phím mở, Enter xuống dòng mới, và
đính kèm tệp hay đọc chính tả nằm sau một nút **+**. Các trường không bao giờ nhỏ đến mức iOS
phải phóng to vào chúng.

**Hình vẽ.** Agent có [Hình ảnh trực quan](reference/capabilities.md#visuals) vẽ bên dưới tin
nhắn của nó - một sơ đồ, một phần giải thích có thanh trượt, một cảnh 3D - và bạn xem nó hiện
ra trong lúc được viết; script của nó chạy khi đã hoàn chỉnh. Bảng hiển thị toàn bộ hình vẽ,
vừa với cuộc trò chuyện, với các nút để mở toàn màn hình, xem mã, tải xuống, sao chép SVG dưới
dạng ảnh, phóng to, và lưu thành một [ứng dụng](artifacts.md#visuals) với liên kết bạn có thể
chia sẻ. Khi một hình vẽ báo lỗi, agent đã được thông báo; **Sửa lỗi** sẽ yêu cầu lại. Trên điện
thoại, chạm vào sẽ mở toàn màn hình. Thẻ **Hình ảnh gần đây** trên trang Tổng quan hiển thị những
hình mới nhất được vẽ cho bạn, mỗi hình mở cuộc trò chuyện nơi nó được vẽ.

**Bản nháp.** Agent có [Bản nháp](reference/capabilities.md#drafts) hiển thị văn bản bạn sẽ gửi
hoặc dán ở nơi khác - một email, một câu trả lời, một bài đăng - dưới dạng thẻ trong câu trả lời.
Mỗi phần có biểu tượng sao chép riêng, sao chép dưới dạng văn bản thuần; nhiều biến thể của một
bản nháp là các tab trong cùng một thẻ. Nút **Sao chép** của chính tin nhắn bao gồm cả các bản
nháp của nó.

**Theo dõi một lượt duyệt web.** [Trình duyệt web](reference/capabilities.md#browser-automation)
tự động mở trong một bảng bên cao toàn màn hình trong khi bản ghi cuộn. Trên màn hình hẹp, nó mở
toàn màn hình. Đóng bảng sẽ để lại một liên kết gọn trong cuộc trò chuyện để mở lại. Thẻ trang đã
truy cập hiển thị biểu tượng trang, tên miền và tiêu đề trang, kể cả khi cuộc trò chuyện được mở
lại. Mỗi câu trả lời giữ một thẻ cho mỗi tab trình duyệt; các cú nhấp, lần đọc lại và quay lại sẽ
cập nhật thẻ đó. Dải tab của bảng chuyển giữa các trang. Sau run, ảnh cuối cùng được giữ lại.
**Tiếp tục phiên** yêu cầu agent khôi phục điểm lưu cuộc trò chuyện riêng tư, có sẵn trong tối đa
một giờ. Trang từ xa đóng sau mỗi run; tiếp tục sẽ tải lại URL, cookie và local storage, không
khôi phục biểu mẫu chưa lưu hay bộ nhớ JavaScript. Agent đọc lại số thứ tự phần tử mới.

**Tiếp quản lượt duyệt web.** Trong khi một lượt duyệt web đang chạy, **Tiếp quản** trên thanh
công cụ của trình duyệt tạm dừng agent sau bước hiện tại và trao trang cho bạn, trong cùng cửa sổ:
nhấp, gõ, cuộn, dán. **Trả lại** và agent tiếp tục từ chỗ bạn để lại. Khi agent không thể tự vượt
qua một trang - đăng nhập, captcha - trình duyệt hiển thị _Agent cần bạn_ và lý do. Người được xem
run nhưng không được sửa agent chỉ có thể theo dõi, không thể điều khiển. Cùng cửa sổ này mở trên
một trang riêng từ liên kết của một kênh. Xem [Trình duyệt web](reference/capabilities.md#browser-automation).

**Chỉ vào trang.** Nút bong bóng lời thoại trên thanh công cụ của trình duyệt cho phép bạn nhấp vào
một điểm trên trang và viết ghi chú về nó - _nút này, không phải nút kia_. **Thêm vào tin nhắn** đưa
trang vào tin nhắn của bạn dưới dạng ảnh với điểm được khoanh tròn, kèm ghi chú và địa chỉ trang, để
bạn gửi hoặc viết tiếp. Tính năng này cũng hoạt động trên một lượt duyệt đã xong, từ ảnh cuối cùng của nó.

**Giữ đăng nhập.** Khi lượt duyệt web hành động thay bạn - trò chuyện của chính bạn, tin nhắn trực
tiếp của bạn, lịch của chính bạn - **Trả lại** đề xuất _Giữ tôi đăng nhập vào_ trang bạn đang ở. Đánh
dấu ô này sau khi đăng nhập, và các lượt duyệt về sau hành động thay bạn sẽ bắt đầu ở trạng thái đã
đăng nhập vào trang đó: cookie và storage của trang được niêm phong trong vault chỉ cho riêng bạn,
không bao giờ hiển thị, và không bao giờ được dùng cho khách truy cập widget, phòng chung, khóa API
hay trình kích hoạt sự kiện. **Cài đặt → Đăng nhập** liệt kê các trang bạn đã giữ, và **Quên** khiến
lượt duyệt tiếp theo bắt đầu ở trạng thái chưa đăng nhập. **Đăng nhập vào một trang** ở đó mở trình
duyệt trên bất kỳ trang nào chỉ cho riêng bạn, trước khi agent cần đến: đăng nhập, trả lại với ô đã
được đánh dấu, và trạng thái được giữ theo cùng cách. Tính năng này cần trình duyệt đăng nhập của bản
triển khai ([`BROWSER_SIGN_IN_CDP_URL`](configuration.md)).

**Dừng một run đang chờ.** Ô soạn tin giữ **Dừng** khả dụng trong lúc agent chờ câu trả lời của bạn,
một phê duyệt hoặc một kết nối tài khoản. Nó cũng hoạt động sau khi bạn tải lại một câu hỏi hoặc phê
duyệt đang treo. Dừng một run đang treo sẽ đóng các lệnh gọi đang chờ mà không yêu cầu model tiếp tục
và giữ nguyên chi phí đã ghi nhận. Bạn có thể dừng run của chính mình; người quyết định phê duyệt cũng
có thể dừng run đang chờ phê duyệt. Nếu một lỗi tạm thời ngăn việc dừng, thẻ vẫn có sẵn để thử lại.

### Đọc chính tả { #dictation }

Micro nằm cạnh Gửi cho mọi agent, và trong menu `+`. Nó chuyển lời nói thành văn bản trong
ô và không bao giờ gửi: những gì bạn nói được chèn vào vị trí con trỏ lúc bạn nhấn micro, sẵn
sàng để sửa, và không đi đâu cho đến khi bạn nhấn Gửi. Cách phiên âm do agent chọn, trên tab
Đọc chính tả của [thẻ Giọng nói của agent](#an-agents-voice-card):

- **Phiên âm bằng provider** bật — trình duyệt ghi âm, và bản triển khai này gửi bản ghi âm
  đến provider của agent hoặc provider mặc định của tổ chức. Cách này hoạt động trên mọi trình
  duyệt có thể ghi âm. Xem [Đọc chính tả trong trò chuyện](ml-services.md#dictation-in-chat)
  để biết endpoint, giới hạn và những gì được ghi nhận.
- Tắt, hoặc không có khóa để gửi — dùng nhận dạng giọng nói của chính trình duyệt, nên âm thanh
  được gửi đến nhà cung cấp trình duyệt (Google, Apple) và không tốn phí.
  Firefox không có nhận dạng giọng nói tích hợp. Ô soạn tin sẽ báo nếu micro hoặc nhận dạng không khả dụng.

Với provider, Trò chuyện chính hiển thị Hủy, mức âm thanh, bộ đếm giờ và Dừng bên trong ô soạn tin.
**Enter**
dừng và phiên âm, **Escape** hủy, và không có gì được gõ hay nhấn trong lúc đang ghi âm hoặc đang
phiên âm bị gửi đi. Bản ghi âm tự dừng khi đạt thời lượng đọc chính tả tối đa của tổ chức và được
phiên âm, và micro bị rút ra giữa chừng cũng kết thúc bản ghi theo cùng cách thay vì bỏ nó. Trong lúc
bản ghi âm tải lên, nhãn hiển thị lượng đã tải lên, khi việc đó mất hơn một giây; sau đó nó hiển thị
**Đang phiên âm** cho đến khi văn bản đến.

Nhận dạng của trình duyệt hiển thị **Đang nghe** kèm **Xong**. Gõ chữ hoặc gửi từ ô soạn tin chính sẽ kết thúc đọc chính tả của trình duyệt. Nút chính hiển thị Gửi khi bản nháp đã sẵn sàng.

Thông báo đọc chính tả xuất hiện phía trên ô soạn tin: lời nhắc cấp quyền, micro bị chặn hoặc không
có, 30 giây cuối, năm giây không có âm thanh, bản ghi dưới một giây (không được gửi), bản ghi đã dừng
ở giới hạn, và mọi lỗi. Số từ được chèn được thông báo cho trình đọc màn hình thay vì hiển thị, vì các
từ đã nằm trong ô. Bản ghi âm phiên âm thất bại được giữ lại cho đến khi bạn nhấn **Thử lại** hoặc
**Bỏ**.

Hiệu ứng phát sáng quanh ô nhập của trang được lưu trữ trong lúc bạn nói theo cài đặt **Phát sáng
giọng nói** trong **Cài đặt → Hồ sơ → Giao diện**, cạnh giao diện và **Chuyển động**: **Rực rỡ**,
**Nhẹ** (mặc định) hoặc **Tắt**. Lựa chọn được ghi nhớ theo từng trình duyệt. **Chuyển động** quyết
định toàn bộ bảng điều khiển chuyển động nhiều đến đâu: **Hệ thống** theo cài đặt giảm chuyển động của
hệ điều hành, **Giảm** giảm chuyển động mà không cần cài đặt đó, và **Đầy đủ** (mặc định trong trình
duyệt mới) giữ chuyển động bất kể hệ điều hành nói gì. Khi chuyển động được giảm thì hoàn toàn không
có hiệu ứng phát sáng, dải hiển thị mà không trượt, và mức âm thanh là chỉ báo năm bậc.

**Bước quy trình** trong cùng thẻ chọn cách khung vẽ quy trình vẽ một bước: **Có màu** (mặc định) vẽ
mỗi bước theo nhóm của nó, **Đơn giản** giữ các ô trung tính và bản đồ thu nhỏ màu xám. Lựa chọn được
ghi nhớ theo từng trình duyệt; thanh công cụ khung vẽ có cùng công tắc. Xem
[Cách một bước được vẽ](workflows.md#how-a-step-is-drawn).

### Thẻ Giọng nói { #the-voice-card }

Nằm trên trang **Thành viên** của tổ chức, dành cho người có `org:settings`. Thẻ này chứa
thiết lập chuyển giọng nói thành văn bản **mặc định** mà agent và bot kênh kế thừa, và thời
lượng tối đa của một lần đọc chính tả; việc một agent đọc chính tả bằng provider hay nhận
cuộc gọi được bật trong thẻ Giọng nói riêng của agent đó. **Thời lượng ghi âm tối đa** từ 10
giây đến 10 phút. **Provider mặc định** là provider và model từ danh mục chuyển giọng nói
thành văn bản cùng một ngôn ngữ (tự phát hiện, hoặc một ngôn ngữ cố định, cho kết quả chính
xác hơn). Đây cũng là nơi [bot kênh](channels.md#what-every-channel-shares) được đặt chế độ
kế thừa gửi tin nhắn thoại của chúng đến; **Không có** sẽ xóa thiết lập này.

**Khóa**, cạnh provider, là khóa vault được dùng để gửi theo mặc định. Danh sách gồm các khóa
API có mục đích là provider đó và toàn bộ tổ chức thấy được - nền tảng dùng khóa này cho việc
đọc chính tả của mọi thành viên và mọi bot kế thừa, nên khóa riêng của một thành viên không được
đưa ra và sẽ bị từ chối nếu được gửi. Khi có đúng một khóa như vậy, khóa đó được chọn sẵn cho bạn,
và dù thế nào cũng được lưu theo tên; không có gì tự chọn khóa lúc chạy. Provider không có khóa
được đánh dấu **không có khóa cho provider này** và bộ chọn liên kết đến vault để thêm khóa. Khi
thiết lập mặc định không chạy được - model đã bị rút khỏi danh mục, hoặc khóa đã bị xóa hay chuyển
thành riêng tư - thẻ sẽ báo như vậy, và yêu cầu **chọn khóa** khi đó là thứ đang thiếu.

Với người cũng có `runs:view`, thẻ mở đầu bằng một dòng về những gì tổ chức đã phiên âm trong 30
ngày qua — "42 min · 118 recordings (30 without a length)" — gồm đọc chính tả, tin nhắn thoại qua
kênh và API. **Hiện chi tiết** liệt kê theo agent và theo bot kênh. Số phút chỉ tính các bản ghi
âm có báo cáo thời lượng, nên dòng này cho biết có bao nhiêu bản không có; dòng bị ẩn khi chưa có
gì được phiên âm. Số liệu lấy từ [`GET /ml/calls/summary`](ml-services.md#what-is-recorded).

### Thẻ Giọng nói của agent { #an-agents-voice-card }

Tab **Xây dựng** của agent có thẻ **Giọng nói** sau phần cài đặt model, với hai tab: **Cuộc gọi
thoại** và **Đọc chính tả**.

**Đọc chính tả** chứa **Phiên âm bằng provider**. Khi bật, micro trong trò chuyện gửi bản ghi âm
đến một provider: **Của riêng agent này** (mặc định) chọn một cặp từ danh mục và khóa để gửi - một
khóa API cho provider đó mà bạn xem được, vì xuất bản sẽ cho mọi người chạy được agent mượn khóa này

- và, cho đến khi bạn chọn, thiết lập mặc định của tổ chức được dùng và được nêu tên.
  **Của tổ chức** giữ provider, model và khóa của tổ chức. Khi tắt, hoặc không có khóa để gửi,
  trình duyệt sẽ phiên âm thay, và không tốn phí.

Ngôn ngữ được chọn riêng: kế thừa ngôn ngữ của tổ chức, hoặc cố định một ngôn ngữ - nhờ vậy một
agent tiếng Ba Lan vẫn giữ được provider và khóa của tổ chức. Thẻ này là một phần của spec, được
lưu cùng bản nháp và có hiệu lực khi agent được xuất bản, và áp dụng cho [đọc chính tả](#dictation)
vào agent này và cho tin nhắn thoại mà bot kênh của nó kế thừa.
[Thứ tự ưu tiên](ml-services.md#which-engine-a-recording-reaches) có phần còn lại.

### Cuộc gọi thoại { #voice-calls }

[Cuộc gọi thoại](voice.md) là một cuộc trò chuyện bằng lời với một agent đã xuất bản: bạn nói, nó
trả lời thành tiếng, và bạn có thể ngắt lời nó. Cuộc gọi được bật trong agent; tổ chức không có
cài đặt cuộc gọi.

- **Thẻ Giọng nói của agent**, trên tab **Cuộc gọi thoại**: provider và model cuộc gọi (với Azure,
  là tên deployment và model gốc của nó), khóa, giọng đọc kèm nút **phát** để nghe thử, ngôn ngữ nói
  (hoặc **Theo người gọi**), **Cuộc gọi dài nhất** (10 phút khi chưa đặt, tối đa 50) và **Chỉ dẫn
  cho cuộc gọi**. Thẻ liệt kê những gì agent
  [chuyển cho model văn bản của nó](voice.md#handing-work-off) trong cuộc gọi, cho biết guardrail
  không thể lọc lời nói trước khi chúng được nghe, và cuộc gọi được ghi lại dưới dạng văn bản, không
  giữ âm thanh. Thiết lập có hiệu lực khi agent được xuất bản.
- **Công tắc Cuộc gọi thoại của bản nhúng**, trong biểu mẫu widget và trang được lưu trữ - xem
  [Kênh](channels.md#voice-calls-on-a-widget-or-a-hosted-page).

Trước khi đề xuất cuộc gọi, bảng điều khiển hỏi xem agent này có nhận cuộc gọi được không
(`GET /agents/{id}/voice`), để không ai cấp quyền micro rồi mới bị từ chối. Câu trả lời nêu rõ thứ
còn thiếu: agent chưa thiết lập giọng nói, model không còn được cung cấp, hoặc không có khóa.

**Nút gọi** nằm trong ô soạn tin trò chuyện ở vị trí của Gửi, với mọi agent, khi ô còn trống; gõ gì
đó thì Gửi xuất hiện trở lại. Khi agent này không thể nhận cuộc gọi, nút bị gạch chéo, và rê chuột,
đặt tiêu điểm hoặc nhấn vào sẽ cho biết lý do. Người được sửa agent sẽ thấy **Mở trong Agent
Builder**, mở thẻ Giọng nói ở tab Cuộc gọi; người khác được nhắc hỏi người có quyền.

Trong cuộc gọi, một **nhãn nổi** nằm phía trên ô soạn tin, còn ô soạn tin vẫn giữ nguyên, kể cả bản
nháp và tệp đính kèm: cuộc gọi đang làm gì, thời gian, dạng sóng của cả hai giọng, nhấn để nói, tắt
tiếng và **Kết thúc**. Chỉ Kết thúc mới kết thúc cuộc gọi; mở một cuộc trò chuyện khác hoặc trò chuyện
mới sẽ cúp máy. Mặc định bạn nói chuyện rảnh tay; **nhấn để nói** (giữ nút hoặc phím Space) là lựa chọn
được ghi nhớ trong trình duyệt của bạn. Khi giảm chuyển động, một thước đo mức âm thanh dạng bậc thay
cho dạng sóng.

Cuộc gọi đi qua các trạng thái mà nhãn nổi nêu tên: đang kết nối, đang nghe, bạn đang nói, đang suy
nghĩ, agent đang nói, bị ngắt lời, đang dùng công cụ, đang chờ bạn phê duyệt, một phê duyệt bạn không
thể đưa ra, sắp hết thời gian, và đã kết thúc - do bạn, do giới hạn, do mất kết nối hoặc do lỗi.

Cuộc gọi diễn ra ngay trong cuộc trò chuyện: mỗi lượt được vẽ thành tin nhắn tương ứng, lớn dần từng
từ khi được nói, trình đọc màn hình đọc mỗi dòng khi dòng đó đã chốt, và tin nhắn đã lưu thế chỗ mà
không có gì dịch chuyển, nên sau đó cuộc gọi nằm trong lịch sử của bạn và bạn có thể tiếp tục gõ.
Trong lúc agent suy nghĩ hoặc chạy công cụ, cuộc trò chuyện hiển thị điều đó tại chỗ câu trả lời sẽ
xuất hiện.

**Phê duyệt** được quyết định ngay trong cuộc gọi: một thẻ trong cuộc trò chuyện hiển thị công cụ,
đối số chính xác của nó và những gì hệ thống nghe được bạn nói, kèm đồng hồ đếm ngược 60 giây. Chỉ
các nút của thẻ mới quyết định; nói "có" thì không. Nếu không có `approvals:decide`, thẻ cho biết công
cụ cần một phê duyệt mà bạn không thể đưa ra bằng giọng nói, và đề nghị kết thúc cuộc gọi để tiếp tục
bằng văn bản. **Câu hỏi** agent đặt ra xuất hiện dưới dạng thẻ câu hỏi của trò chuyện, đồng thời được
đọc to: chạm vào một câu trả lời, hoặc chỉ cần nói ra. Công việc mà agent
[chuyển cho model văn bản](voice.md#handing-work-off) hiển thị từng bước trong lúc chạy, và các bước
vẫn ở lại trên lượt đó sau khi xong. **Giới hạn** được nói ra: một phút trước khi hết thời lượng cuộc
gọi dài nhất, bạn được cảnh báo, và khi hết thời gian hoặc hết budget, agent nói một câu rồi cuộc gọi
kết thúc.

Một **dải phía trên ô soạn tin** chỉ ra những gì cần bạn: lời nhắc cấp quyền micro, một phê duyệt đang
chờ (kèm **Hiện thẻ**), phút cuối, giới hạn kết thúc cuộc gọi, kết nối lại, hoặc cách dùng nhấn để nói.
Khi cuộc gọi kết thúc, một thẻ trong cuộc trò chuyện cho biết cuộc gọi kéo dài bao lâu và bao nhiêu lượt
đã được lưu, hoặc giới hạn nào đã kết thúc nó, kèm **Gọi lại**. Cuộc gọi không bắt đầu được sẽ nêu lý do
phía trên ô soạn tin, kèm **Thử lại**.

Trong **Hoạt động**, mỗi cuộc gọi là một hàng có huy hiệu micro, và bộ lọc loại (**Văn bản** hoặc
**Cuộc gọi thoại**) thu hẹp về cuộc gọi; cuộc gọi đã kết nối lại vẫn là một hàng, với thời gian và chi
phí của mọi lần kết nối được cộng dồn. Thẻ **Số phút thoại** trên trang Tổng quan, trong dải Mức sử dụng
dành cho người có `runs:view`, hiển thị số phút gọi và số cuộc gọi trong kỳ cùng ba agent hàng đầu.

### Rẽ nhánh cuộc trò chuyện { #forking }

Để thử một cách tiếp cận khác, hoặc đưa một câu hỏi phụ ra chỗ khác để không làm rối chuỗi chính, hãy chọn **Rẽ nhánh sang cuộc trò chuyện mới** bên dưới một câu trả lời của agent. Bạn nhận được một cuộc trò chuyện mới của riêng mình, trong cùng dự án, chứa mọi thứ cho đến và bao gồm câu trả lời đó. Tin nhắn tiếp theo tiếp tục từ đó với cùng lịch sử; bản gốc không bị thay đổi.

Chỉ chủ sở hữu cuộc trò chuyện mới rẽ nhánh được: người được chia sẻ, để xem hay để sửa, đều không có thao tác này. Bản rẽ nhánh sao chép tin nhắn và lệnh gọi công cụ, không sao chép tệp của tệp đính kèm, tệp agent đã ghi trong workspace, hình ảnh agent đã tạo, chi phí hay bản ghi run. Agent vẫn có văn bản của tệp đính kèm, nhưng bản rẽ nhánh không hiển thị thẻ cho nó; hình ảnh do agent tạo thuộc về bản gốc, và ngừng tải khi bản gốc bị xóa. Trong khi một run trong lịch sử vẫn đang ghi, hoặc đang chờ phê duyệt hay câu hỏi, cuộc trò chuyện không thể rẽ nhánh.

Đầu bản rẽ nhánh ghi **Rẽ nhánh từ** bản gốc, kèm liên kết đến nó, và trong danh sách cuộc trò chuyện của bạn, một dấu nhánh trước tiêu đề nêu tên bản gốc. Chỉ bạn thấy cả hai thứ này: nếu bạn chia sẻ bản rẽ nhánh, người nhận sẽ thấy một cuộc trò chuyện bình thường.

Bản rẽ nhánh bị giới hạn ở 2.000 tin nhắn, 10.000 lệnh gọi công cụ và 20 MiB văn bản và dữ liệu có cấu trúc được sao chép, với tối đa mười yêu cầu mỗi phút cho mỗi thành viên và tổ chức. Một cuộc trò chuyện đang được cập nhật có thể tạm thời từ chối rẽ nhánh; hãy thử lại khi cập nhật xong. Lịch sử vượt giới hạn phải được rút ngắn trước khi có thể sao chép.

Các bản sao rẽ nhánh được giữ lại có hạn mức riêng là 100 MiB mỗi thành viên trong một tổ chức và 1 GiB trên toàn tổ chức. Mỗi bản sao giữ chỗ bằng kích thước dữ liệu của nó cộng 4 KiB cho cuộc trò chuyện và 1 KiB cho mỗi tin nhắn hoặc lệnh gọi công cụ. Việc chấp nhận được tuần tự hóa trong PostgreSQL, nên các yêu cầu đồng thời không thể vượt hạn mức. Phần đã tính giữ nguyên cho đến khi chính bản rẽ nhánh bị xóa; xóa hoặc lưu trữ nguồn của nó không giải phóng phần này. Hiện chưa thể rẽ nhánh một hình vẽ có tệp ảnh đã lưu: hãy chọn một câu trả lời trước hình vẽ đó. Yêu cầu bị từ chối trước khi một bản sao hỏng có thể được tạo.

Văn bản và nội dung đa phương tiện được lưu bên ngoài của một bản tóm tắt đủ điều kiện được khôi phục vào bản sao, nên xóa nguồn không làm mất ngữ cảnh đó. Nội dung được khôi phục tính vào giới hạn 20 MiB. Việc khôi phục bị giới hạn ở 100 tham chiếu bên ngoài và mười giây; nội dung không khả dụng hoặc vượt giới hạn sẽ khiến việc rẽ nhánh bị từ chối mà không tạo bản sao dở dang.

Cuộc trò chuyện có danh sách kiểm tra đã lưu chỉ có thể rẽ nhánh tại tin nhắn mới nhất, và tin nhắn đó phải là câu trả lời của trợ lý. Bản rẽ nhánh giữ danh sách kiểm tra đó, kể cả ID tác vụ và các phụ thuộc. Ảnh chụp danh sách kiểm tra trước đó không được lưu, nên việc rẽ nhánh tại điểm sớm hơn sẽ bị từ chối thay vì sao chép các tác vụ sau này vào một lịch sử cũ hơn.

### Chủ đề nền { #background-topics }

Bật **Chủ đề nền** trên một agent đã xuất bản để yêu cầu, chẳng hạn: “Investigate the export bug in a new topic while we continue the release plan”, hoặc “Have the finance agent check these figures while we discuss the proposal”. Nó có thể dùng phiên bản được ghim của chính nó hoặc một agent được ủy quyền đã xuất bản được ghim trong spec của nó. Hãy bắt đầu từ một cuộc trò chuyện bạn sở hữu; chủ đề mới thuộc cùng dự án và mang theo bản giao việc của agent cùng liên kết quay lại, mà không sao chép bản ghi gốc.

Mở **Công việc nền** trên thanh bên để xem các tác vụ đang hoạt động và đã qua. Mở chủ đề độc lập để kiểm tra công việc của nó hoặc trả lời một phê duyệt/câu hỏi thông thường. **Dừng** hủy các công việc tiếp theo; nó không thể hoàn tác các chỉnh sửa tệp hay hành động bên ngoài đã hoàn tất. Trang Tổng quan cũng có widget công việc nền. Mỗi người có tối đa bốn tác vụ đang hoạt động; một tác vụ và lượt kết quả của nó không thể tạo thêm chủ đề nền khác.

Khi tác vụ xong, agent ban đầu thức dậy cho một lượt kết quả, dùng lịch sử hiện tại của cuộc trò chuyện. Nó chờ các lượt ở tiền cảnh xong và tóm tắt mà không dùng công cụ, nên kết quả tác vụ không thể trở thành sự cho phép cho một hành động khác. Model chính và cài đặt suy luận bạn đã chọn được giữ nguyên; suy luận cục bộ vẫn ở cục bộ. Công việc lập trình cục bộ vẫn ở đúng máy tính đã ghép nối và thư mục đã duyệt. Tác vụ con giữ budget và phê duyệt thông thường của nó. Đóng trò chuyện không hủy nó. Gián đoạn của worker được báo cáo và hành động bên ngoài không được tự động chạy lại. Tác vụ đang chờ phê duyệt sẽ tiếp tục sau khi được duyệt; mất tư cách thành viên hoặc quyền truy cập dự án sẽ dừng công việc mới và việc gửi kết quả.

Đây là ủy quyền tường minh, tách biệt với bộ nhớ, mục theo dõi và tác vụ định kỳ. Các chế độ agent phụ/công cụ bất đồng bộ hiện có vẫn thuộc về một run; hãy dùng **Chủ đề nền** cho công việc cần tồn tại lâu hơn câu trả lời nguồn của nó.

### Nhắc đến một cuộc trò chuyện khác { #conversation-references }

Agent có **Cuộc trò chuyện cũ** đưa ra ba mươi cuộc trò chuyện gần nhất bạn truy cập được trong menu `@`. Chọn một cuộc và đặt câu hỏi cụ thể về nó. Lần nhắc đến xác định chủ đề; nó không sao chép bản ghi hay thay đổi agent trả lời. Agent đọc phần liên quan qua công cụ trò chuyện hiện có của nó, với cùng các bước kiểm tra quyền truy cập và đối tượng. Các hạn chế của trò chuyện nhóm vẫn áp dụng. Với chủ đề cũ hơn, hãy dán liên kết hoặc id của nó và yêu cầu agent đọc.

## Hoạt động { #activity }

**Hoạt động** liệt kê mọi run trong tổ chức cho người có `runs:view`: các cuộc trò chuyện, agent
của tổ chức trả lời các test case đánh giá, và các agent của chính nền tảng đang làm việc. Ai được
đọc một run và bản ghi của nó không thay đổi theo loại run.

Run của agent nền tảng hiển thị tên ở cột Agent và một nhãn cạnh bề mặt của nó: **Cải thiện** cho
trợ lý, **Giám khảo** cho giám khảo, **Khoảng trống tri thức** cho bộ phân loại và bộ soạn nháp, và
**Câu hỏi thử nghiệm** cho trình tạo test case. Agent trả lời một test case đánh giá được gắn nhãn
**Đánh giá**. Cạnh nhãn là liên kết đến nơi đọc công việc đó: phiên Cải thiện, lần chạy đánh giá,
chủ đề khoảng trống tri thức hoặc dataset.

Bộ lọc **Nguồn** thu hẹp danh sách về **Cuộc trò chuyện**, **Cải thiện và đánh giá** hoặc **Agent
hệ thống**. Nó bắt đầu với mọi nguồn, nên liên kết từ bản nháp hoặc phiên đến run của nó sẽ dẫn tới
một hàng mà danh sách đang hiển thị.

## Mỗi khu vực dùng để làm gì { #what-each-area-is-for }

**Nguồn sự kiện** vẫn có tại `/event-sources`, nhưng không hiển thị trên thanh bên mặc định. Mở trang quản lý của nó từ bộ chọn nguồn trong một tác vụ định kỳ hoặc quy trình. Bạn có thể thêm nó qua phần tùy chỉnh điều hướng; các lựa chọn tường minh theo vai trò tổ chức và cá nhân được giữ nguyên.

**Tổng quan** (Dashboard), **Trò chuyện** và **Hộp thư đến** đứng đầu thanh bên. **Xây dựng và quản lý**
giữ hiển thị Agent, Quy trình, Tác vụ định kỳ và Ứng dụng; tiếp theo là Dự án.

**Tri thức** mở theo mặc định và chứa Kho tri thức, Bảng, Skill, Ngữ cảnh và Tài liệu. Trạng thái
mở hoặc đóng mà bạn tự chọn được ghi nhớ. **Giám sát** nhóm Hoạt động và Công việc nền, bắt đầu ở
trạng thái thu gọn.

**Kết nối** (Máy chủ MCP, Kênh, Agent từ xa, Vault, Sandbox) và **Tổ chức** (Tổ chức, Phòng ban)
vẫn thu gọn được và ghi nhớ lựa chọn của bạn. Nhóm chứa trang hiện tại luôn mở để trang đó luôn hiển thị.

| Khu vực           | Chứa                                                                                | Đọc                                                                          |
| ----------------- | ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| **Agent**         | Danh mục, Builder, phiên bản, chia sẻ, thử nghiệm, hoạt động                        | [Agent đầu tiên của bạn](first-agent.md)                                     |
| **Trò chuyện**    | Trò chuyện với một agent đã xuất bản                                                | [Bề mặt](channels.md)                                                        |
| **Tri thức**      | Bộ tài liệu, tài liệu, nguồn đồng bộ, cài đặt nạp dữ liệu                           | [Xử lý tệp](file-processing.md)                                              |
| **Skill**         | Quy trình thao tác bằng văn bản mà agent nạp khi cần                                | [Skill](skills.md)                                                           |
| **Ngữ cảnh**      | Kiến thức thường trực gắn với nhiều agent                                           | [Tệp ngữ cảnh](context.md)                                                   |
| **Dataset**       | Test case có phiên bản, được nhập, xuất hoặc thêm từ một câu trả lời đã xếp hạng    | [Dataset](datasets.md)                                                       |
| **Bảng**          | Bản ghi có kiểu và các cột của chúng, xem dưới dạng bảng, bảng kanban hoặc danh sách | [Bảng ảo](virtual-tables.md)                                                 |
| **Quy trình**     | Tự động hóa nhiều bước mà agent của bạn chạy, được xây trên khung vẽ                | [Quy trình](workflows.md)                                                    |
| **Tác vụ định kỳ** | Lịch và trình kích hoạt theo sự kiện                                               | [Trình kích hoạt](triggers.md)                                               |
| **Run**           | Cái gì đã chạy, tốn bao nhiêu, đụng đến gì, có thất bại không                       | [Quản trị](governance.md#audit)                                              |
| **Tài liệu**      | Mọi tệp agent đang giữ cho bạn, những gì bạn đính kèm và những gì chúng đã viết     | [Sandbox](sandbox.md#what-the-file-browser-shows-and-what-it-leaves-out)     |
| **Sandbox**       | Nơi agent chạy mã: máy chủ, phiên đang hoạt động, chính sách                        | [Sandbox](sandbox.md)                                                        |
| **Máy chủ MCP**   | Kết nối đến công cụ bên ngoài, cá nhân và toàn tổ chức                              | [MCP](mcp.md)                                                                |
| **Kênh**          | Bot Slack, Teams, Telegram và Mattermost, widget, trang được lưu trữ                | [Bề mặt](channels.md)                                                        |
| **Agent từ xa**   | Agent của nhà cung cấp khác, đăng ký bằng thẻ agent A2A, mà agent ủy quyền việc cho | [Capability](reference/capabilities.md#remote-agents)                        |
| **Vault**         | Thông tin xác thực, được niêm phong theo từng tổ chức                               | [Bí mật](secrets.md)                                                         |
| **Tổ chức**       | Thành viên, vai trò, lời mời                                                        | [Quyền](permissions.md)                                                      |
| **Cài đặt**       | Provider, mặc định nạp dữ liệu, thông báo, hồ sơ của riêng bạn                      | [Cấu hình](configuration.md)                                                 |
| **Quản trị**      | Chính bản triển khai: người dùng, tenant, hệ thống, job nền, cài đặt bản triển khai | [Bản triển khai](deployment.md)                                              |

Danh mục **Agent** có thể lọc theo **danh mục** và **thẻ** — các nhãn có thể sửa, chỉ có trong
tổ chức, hiển thị trên thẻ của mỗi agent. Mỗi bộ lọc là một menu các nhãn trên những agent bạn
thấy được; đánh dấu nhiều nhãn để mở rộng phạm vi. Bạn quản lý danh mục và thẻ của agent từ
trang chi tiết của nó, cạnh các điều khiển ảnh đại diện, và thay đổi có hiệu lực ngay, không
cần xuất bản phiên bản mới.

Tab **Lịch sử** của agent chứa các phiên bản đã xuất bản và các môi trường có tên, và, với người
được đọc run của agent, **Lịch sử cải thiện** của nó: mỗi phiên Cải thiện, những gì nó đo, những
gì đã được quyết định và chi phí. Một phiên đã xong mở trình hướng dẫn của nó để đọc, với những
gì đã quyết định ở bước cuối; xem [Lịch sử cải thiện](authoring.md#improvement-history).

Chi tiết tổ chức dùng ba tab: **Thành viên**, **Budget và phê duyệt**, và **AI và dịch vụ**. Thành viên có tìm kiếm theo tên/email, bộ lọc vai trò và hành động được ghi nhận gần nhất trong workspace này. Đây là một hành động có kiểm toán, không phải một lần truy cập hay đăng nhập; các hành động thực hiện dưới danh nghĩa người khác bị loại trừ và lịch sử còn thiếu hiển thị dấu gạch ngang. **Sửa workspace** mở hộp thoại tên, ảnh đại diện và màu có bảo vệ. AI và dịch vụ dùng các thẻ chức năng riêng, không có nhóm cha. Mở rộng cấu hình mà không mất bản nháp. Các điều khiển giữ cổng kiểm tra quyền riêng. Liên kết cũ `?tab=profile` mở hộp thoại workspace; `?tab=voice` và `?tab=proactivity` mở cài đặt tương ứng trong AI và dịch vụ.

Bản tin hằng ngày và gợi ý là một dịch vụ, được cấu hình một lần thay vì qua các điều khiển trùng lặp. Thẻ của nó cũng hiển thị chi tiêu và các lần thực thi gần đây. Bảo trì bộ nhớ có model và budget riêng và mặc định tắt. Hãy chọn model trước khi bật một trong hai dịch vụ. AI Architect giữ công tắc và liên kết trực tiếp đến Agent Builder luôn hiển thị, không có trình sửa lời chào hay mục mở rộng thừa. Các dịch vụ khác dùng cùng bố cục tiêu đề thẻ và biểu tượng, chỉ có mục mở rộng ở nơi chứa cài đặt có thể sửa.

Sau khi đăng nhập, các lời mời qua email gửi đích danh cũng xuất hiện trong bảng điều khiển và phần hướng dẫn ban đầu mà không cần mở liên kết trong email. Người nhận chọn một workspace và chấp nhận một cách tường minh; Để sau giữ một lối tắt Lời mời. Chỉ hiển thị các lời mời còn hiệu lực gửi đến email hiện tại của tài khoản, không gồm liên kết chia sẻ và các tổ chức đã tham gia. Chấp nhận sẽ chuyển sang tổ chức đã chọn và mở luồng chào mừng của nó. Máy chủ không bao giờ trả token lời mời qua hộp thư này.

Hộp thư lời mời yêu cầu bằng chứng sở hữu hộp thư trong phiên hiện tại: một lần đăng nhập OAuth đã xác minh còn mới, hoặc một liên kết đăng nhập qua email gắn với địa chỉ. Phiên chỉ dùng mật khẩu và phiên kiểu cũ không bị nhắc xác minh hộp thư hay cấu hình gửi email. Họ có thể chấp nhận qua liên kết lời mời gốc, kể cả trên bản triển khai không có provider email. Bằng chứng không được kế thừa bởi phiên khác hay địa chỉ đã thay đổi. Danh sách được phân trang với **Hiện thêm lời mời**, và việc kiểm tra quyền truy cập logo xét riêng từng lời mời, độc lập với trang của nó.

Dấu chấm thiết lập màu hổ phách đánh dấu các tab tổ chức và các thẻ Giọng nói, gợi ý hằng đêm, bảo trì bộ nhớ và Architect tương ứng khi cấu hình chưa đầy đủ hoặc gợi ý đang tắt. Rê chuột hoặc đặt tiêu điểm vào dấu chấm để xem lời giải thích cụ thể; nhấp hoặc chạm để giữ lời giải thích mở. Các chỉ báo dùng cấu hình đã lưu, biến mất khi hoàn tất và tuân theo quyền cần thiết để sửa cấu hình. Gợi ý bị tắt được mô tả là thiết lập tùy chọn, không phải lỗi. Thẻ cấu hình thông báo đẩy iPhone cũng đánh dấu khi thiếu khóa Apple. Tùy chọn giảm chuyển động tắt hiệu ứng nhấp nháy.

Các lần đăng nhập trình duyệt đã lưu dùng một bảng cài đặt gọn, rộng toàn khung thay vì kéo giãn một mục duy nhất cho đầy trang. Dịch vụ đã biết dùng dấu thương hiệu đi kèm; các trang khác dùng favicon riêng, được tải mà không gửi referrer, và hiển thị quả địa cầu nếu ảnh không khả dụng.

## Ngôn ngữ { #languages }

Bảng điều khiển có tiếng Anh, tiếng Ba Lan, tiếng Đức, tiếng Thổ Nhĩ Kỳ, tiếng Pháp, tiếng Hà Lan và tiếng Bồ Đào Nha (Brazil).
Thẻ đầu tiên của phần hướng dẫn đưa ra cả bảy ngôn ngữ, và
menu tài khoản đổi ngôn ngữ bất cứ lúc nào; lựa chọn được lưu trong tài khoản của
bạn, nên bảng điều khiển mở bằng ngôn ngữ đó trên mọi thiết bị bạn đăng nhập. Bạn cũng
có thể nhờ agent - "switch to English" - và trang sẽ đổi ngay khi agent trả lời, không cần
tải lại. Mọi agent đều trả lời bằng ngôn ngữ đó trừ khi bạn yêu cầu rõ một ngôn ngữ khác. Các
từ của sản phẩm - agent, skill, run, budget, MCP và phần còn lại của danh sách trong
[dịch thuật](howto/translate.md) - giữ nguyên tiếng Anh trong mọi ngôn ngữ.

Cùng thẻ đó hỏi bạn làm gì, và **Cài đặt → Hồ sơ** giữ phần còn lại của những gì agent
biết về bạn: vai trò, công việc bạn đang làm và múi giờ. Mọi agent đọc các thông tin này khi
bắt đầu một run, nên bạn không bao giờ phải nhắc lại trong trò chuyện; "mỗi thứ Hai lúc 9 giờ"
là 9 giờ của bạn. Múi giờ được lấy từ trình duyệt ở lần đăng nhập đầu tiên, cho đến khi bạn
tự chọn.

Cài đặt hồ sơ giữ ảnh chân dung, tên hiển thị và email trong một biểu mẫu, với màu dự phòng
nằm sau một điều khiển có thể mở rộng. Lưu nằm dưới các trường và Enter gửi biểu mẫu danh tính
hoặc vai trò. Trong khi bất kỳ thao tác ghi hồ sơ nào đang chờ, cả trường danh tính và trường
ngữ cảnh đều bị khóa; lần ghi bị từ chối giữ bản nháp. Ngày làm việc dùng vùng chạm lớn hơn, với
trường bắt đầu và kết thúc tách riêng trên điện thoại.

**Cài đặt → Thông báo** tìm kiếm theo tên và mô tả sự kiện và liệt kê sáu sự kiện mỗi trang.
Bộ chọn ứng dụng trò chuyện đổi kênh bổ sung mà không thay đổi các tùy chọn khác. Đích trò chuyện
riêng đã kết nối xuất hiện trước; các nền tảng khác được thu gọn bên dưới. Lần đọc tùy chọn, đích
và tài khoản liên kết thất bại sẽ có nút Thử lại thay vì hiển thị mặc định bịa ra hay danh sách tài
khoản trống.

## Bước tiếp theo { #the-next-step }

Trang nào trống vì chưa có gì sẽ đưa ra cách tạo thứ đầu tiên - một agent, một tác vụ định
kỳ, một thứ được chia sẻ với phòng ban. Tạo một skill, một tệp ngữ cảnh hoặc một kho tri thức
sẽ kết thúc bằng một toast đề xuất **Thêm vào agent**, dành cho người được sửa agent, để thứ vừa
tạo đến được với agent mà không cần ghé qua Builder.

## Khi một trang trông trống trơn { #when-a-page-looks-empty }

**Trạng thái trống và yêu cầu thất bại trông giống hệt nhau.** Mỗi trang ở đây gửi nhiều truy
vấn cùng lúc và hiển thị "chưa có gì" khi một trong số đó thất bại.

Vì vậy, trước khi kết luận một bộ sưu tập trống hoặc một agent chưa có run nào, hãy kiểm tra tab
mạng (network). Đây là cách phổ biến nhất khiến một sự cố thật bị đọc nhầm thành sự yên lặng.

## Tóm tắt { #recap }

- Trang Tổng quan gồm **năm mươi bảy widget** do bạn tự sắp xếp, được lưu theo từng người
  và từng tổ chức — tất cả, trừ thông báo của chính bạn, đều bị giới hạn bởi quyền mà dữ liệu
  của chúng cần.
- Một cách sắp xếp đã lưu **có thể ẩn và đổi thứ tự nhưng không bao giờ làm lộ ra** — bước kiểm
  tra quyền chạy sau cùng.
- **Chuông thông báo** là số đếm chưa đọc liên tục, với danh sách đầy đủ cách một cú nhấp, độc
  lập với trang bạn đang xem.
- **Trò chuyện, Slack và API dùng cùng một bộ chạy**, nên những gì bạn thấy trong bảng điều khiển
  chính là những gì khách hàng nhận được.
- **Thay đổi từ nơi khác tự đến** — qua API, MCP hoặc trợ lý — và Builder hỏi trước khi thay thế
  các chỉnh sửa chưa lưu.
- **Lệnh gạch chéo là của bạn**, kể cả các lệnh có sẵn, và bạn có thể ẩn những lệnh không dùng.
- Một trang hiển thị "chưa có gì" có thể là **một yêu cầu thất bại**, không phải một tài nguyên
  trống.

Chân thanh bên hiển thị phiên bản bản dựng của bảng điều khiển cạnh tìm kiếm và thông báo, kể cả trong thanh thu gọn và menu điện thoại. Phiên bản này lấy từ phiên bản gói frontend được nhúng trong bản dựng đó, nên kiểm tra nó không cần yêu cầu mạng nào. Chú giải cho biết đây là phiên bản bảng điều khiển; một tiến trình API được nâng cấp riêng có thể chạy phiên bản khác.

Khi có bản phát hành AgenticOS ổn định mới hơn, phiên bản đó được làm nổi bật bằng một dấu chấm xanh lá. Nhấp vào để xem phiên bản đang chạy và phiên bản có sẵn, và mở bản phát hành chính thức. Một lần kiểm tra nền chạy khi bảng điều khiển mở, mỗi 30 phút khi đang hoạt động, và khi dữ liệu cũ được xem lại sau khi tiêu điểm hoặc kết nối trở lại. Máy chủ dùng chung kết quả kiểm tra bản phát hành công khai trong năm phút và không gửi dữ liệu tài khoản, tổ chức hay bản triển khai nào đến GitHub. Lỗi mạng vẫn để phiên bản đang chạy hiển thị mà không khẳng định nó là mới nhất. Thông báo không bao giờ tải lại trang hay tự động cài bản cập nhật.

Sau khi đăng nhập, **Có gì mới** hiển thị ghi chú phát hành công khai trên GitHub của phiên bản đã cài, mỗi tài khoản một lần trên thiết bị này. Nó chờ các hộp thoại hướng dẫn ban đầu đóng lại. Bỏ qua sẽ đánh dấu phiên bản đó là đã đọc; thiếu ghi chú hoặc yêu cầu thất bại không làm gián đoạn phiên. Tính năng trong một bản phát hành mới hơn chưa được cài chỉ xuất hiện sau thông báo cập nhật. Các mục **Upgrading** và **Notes for operators** của ghi chú, chứa migration và các bước nâng cấp, chỉ hiển thị cho quản trị viên bản triển khai; bản phát hành không có gì khác sẽ không mở hộp thoại nào cho người khác.

Điều khiển trò chuyện ghi nhớ model, chế độ quyền và tùy chọn công cụ máy tính cho tài khoản và tổ chức này qua các cuộc trò chuyện. Cài đặt tệp của dự án được ưu tiên. Sự đồng ý cho toàn bộ máy tính thuộc về một cuộc trò chuyện, hoặc một agent khi agent đó làm việc trên máy tính của bạn. Miễn trừ phê duyệt vẫn cần quyền hiện tại và chính sách tổ chức. Cài đặt của agent (hoặc Đám mây đối với tệp) bị vô hiệu khi agent đã xuất bản không có capability đó; không có phương án cục bộ nào được tự động bật. Có thể tắt công cụ cục bộ bằng cách nhấp vào lựa chọn đang được chọn của chúng.

Tắt tiếng thông báo có biểu tượng chuông; ô soạn tin không còn lặp lại huy hiệu thư mục/quyền truy cập cục bộ. Ảnh chân dung nhiều agent chồng lên nhau ở kích thước đầy đủ và tách nhẹ khi rê chuột trong danh sách trò chuyện mở rộng.

Chân danh sách luôn nằm ở cuối bảng của nó, với nền đặc và khoảng cách nhất quán. Bảng quản trị phân trang cuộn các hàng độc lập trong khi giữ tiêu đề cột và phân trang hiển thị. Lần đọc trống và thất bại vẫn nằm trong cùng vùng cuộn.

Thư mục tổ chức trong phần quản trị hiển thị ảnh tổ chức đã tải lên, hoặc chữ viết tắt trên màu đã chọn khi chưa đặt ảnh. Quyền truy cập ảnh chỉ dành cho quản trị viên bản triển khai; route ảnh đại diện tổ chức thông thường vẫn yêu cầu tư cách thành viên.

**Điều khiển trò chuyện → Công cụ và tệp** hiển thị cả kết nối Claude Code và Codex khi agent dùng **Tác vụ đám mây riêng bằng tài khoản của tôi**, với logo và trạng thái đồng ý riêng. Kết nối hoặc quản lý từng cái mà không rời trò chuyện; mọi tài khoản xuất hiện trong **Cài đặt → Hồ sơ**. Mỗi tác vụ chỉ dùng tài khoản đã bật của người khởi tạo cho bộ khung đã chọn. Bộ khung mặc định là lựa chọn khởi đầu, không phải provider độc quyền. Kết nối không thay đổi chế độ thực thi của agent; lập trình trên máy tính vẫn dùng các lần đăng nhập cục bộ riêng.

## Tác vụ đầu tiên của bạn { #your-first-task }

Trong tổ chức mới, **AgenticOS** đi kèm được chọn trước khi xuất bản, trừ khi bạn đã chọn mặc định khác. Tin nhắn đầu tiên của nó có thể giải thích việc thiết lập model và hiển thị thẻ cấu hình mà không thực thi bản nháp hay gọi provider AI. Câu trả lời và thẻ vẫn nằm trong lịch sử trò chuyện. Builder có thể mở cài đặt model của agent; các thành viên khác thấy hướng dẫn dành cho quản trị viên và thông tin liên hệ hỗ trợ của bản triển khai nếu đã cấu hình. Chọn model, thêm khóa nếu cần và xuất bản agent trước khi các câu trả lời AI bình thường có thể chạy. Bản nháp thông thường và agent đã lưu trữ vẫn không thể thực thi.

Phần hướng dẫn Studio giới thiệu AgenticOS và Architect đã được cài. Nếu AgenticOS đi kèm vẫn là bản nháp thiết lập truy cập được, thao tác của nó mở cuộc trò chuyện cấu hình; việc xuất bản và thực thi agent bình thường vẫn giữ các bước kiểm tra thông thường. Builder được cấp quyền có thể cấu hình Architect khi nó cần model. Bản nháp thông thường và agent không truy cập được không trở thành chạy được qua phần hướng dẫn ban đầu.

Đóng lời mời bắt đầu sẽ tạm hoãn nó trong khoảng thời gian hiệu lực 1, 3 hoặc 7 ngày của tư cách thành viên này, theo giờ máy chủ. Nó có thể quay lại nếu thiết lập chưa xong và lời nhắc đang bật. Sau các câu hỏi, **Hoàn tất thiết lập và mở ứng dụng** ghi nhận hoàn tất cho tư cách thành viên này. Không bắt buộc các trường tùy chọn, lời mời, model, agent hay run AI. Hoàn tất và một tác vụ thành công là hai trạng thái riêng biệt.

Mở **Bắt đầu** từ trang Tổng quan, lời mời dùng lần đầu hoặc phần trợ giúp của một trang.
Trên máy tính, thông báo bắt đầu trò chuyện là một lớp phủ trong mờ phía trên bảng điều khiển.
Cả hai cột điều hướng giữ nguyên chiều cao đầy đủ. Nó đưa ra hướng dẫn thiết lập cho quản trị viên
và một ví dụ cho thành viên, và có thể đóng.
Lời mời tổ chức đã chấp nhận mở cùng phần bắt đầu này trong tổ chức bạn vừa tham gia. Đăng ký
sẽ cố gắng đăng nhập bạn ngay; nếu phiên đó thất bại, biểu mẫu đăng nhập giữ đích đến và tài
khoản đã được tạo.

Phần bắt đầu tùy theo thẩm quyền và công việc hiện có của mỗi người:

| Người                                         | Phần bắt đầu có hướng dẫn                                                                                        |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Quản trị viên ứng dụng                        | Tạo hoặc chọn một tổ chức công ty, chuẩn bị danh tính và lời mời, rồi quyết định cách các tài khoản sau này tham gia. |
| Quản trị viên tổ chức                         | Chuẩn bị tổ chức của họ và giới hạn chi tiêu; không có điều khiển bản triển khai.                                |
| Tài khoản thành viên mới                      | Chào mừng, hồ sơ cá nhân và ngữ cảnh công việc tùy chọn, rồi một tác vụ đầu tiên.                                |
| Tài khoản hiện có tham gia tổ chức khác       | Chào mừng đến tổ chức đó; dùng hồ sơ cá nhân đã lưu hoặc chủ động xem lại nó.                                    |

Một người đồng hành AgenticOS theo kịch bản giải thích từng quyết định. Đây là các tin nhắn giao
diện, không phải phản hồi của model, và không thực hiện lệnh gọi AI nào. Danh tính cá nhân và ngữ
cảnh công việc theo tài khoản qua các tổ chức. Có thể bỏ qua các chi tiết tùy chọn. **Lưu và tiếp
tục** chuyển sang bước sau khi lưu thành công; lần lưu thất bại giữ nguyên câu hỏi hiện tại.

Thiết lập bản triển khai hỏi về đăng ký, đích đến của các tài khoản sau này và một thông báo tùy
chọn kèm bản xem trước. Nó chỉ gửi các trường đã sửa. **Giữ cài đặt hiện tại** bỏ bản nháp của câu
hỏi này mà không ghi. Chọn một công ty vẫn giữ vai trò mặc định đã cấu hình và không di chuyển các
tài khoản hiện có. Thương hiệu ứng dụng, giọng nói, thông tin xác thực thông báo đẩy trên điện thoại
và bảo trì là các thẻ tùy chọn liên kết đến mục quản trị phù hợp trong tab mới. Phần hướng dẫn không
bao giờ tự động bật bảo trì hay tải lên thông tin xác thực.

Thiết lập tổ chức đưa ra các mức budget đặt sẵn và một thanh trượt. Mức trần thập phân hiện có được
giữ nguyên. Không giới hạn là một lựa chọn tường minh; mức không sẽ cảnh báo rằng run có thể bị chặn.
Đây là mức trần cho mức sử dụng được theo dõi, không phải gói đăng ký hay tín dụng trả trước. Phê
duyệt nâng cao, trợ lý và cài đặt giọng nói vẫn thu gọn và giữ quyền cùng thao tác lưu thông thường.

URL giữ bước hiện tại, câu hỏi thiết lập và tổ chức để tải lại. Nó không giữ các chỉnh sửa trường
chưa lưu, không cấp quyền truy cập và không đánh dấu hoàn tất. Tổ chức đã thay đổi hoặc thẩm quyền đã
bị thu hồi không thể khôi phục một bước đặc quyền. Hoàn thành bước cuối cùng sẽ ghi nhận hoàn tất cho
tư cách thành viên, kể cả khi các trường tùy chọn và thiết lập AI đã bị bỏ qua.

Trạng thái hoàn tất của tài khoản kiểu cũ áp dụng cho các tư cách thành viên đã tham gia trước mốc
thời gian đó. Tư cách thành viên về sau bắt đầu riêng. Các cuộc trò chuyện cá nhân hiện có và phần
hướng dẫn đã hoàn tất tiếp tục ngăn việc tự khởi động lại; agent đã xuất bản khả dụng cũng ẩn các lời
mời bắt đầu thông thường. Liên kết vào từ đăng ký và từ lời mời đã chấp nhận mang đến lời chào cho
thành viên chưa có hoạt động cá nhân hay hoàn tất nào, kể cả trong workspace đã có agent. Các cuộc
trò chuyện cũ hơn và thất bại được tính là hoạt động mà không khẳng định đã có run thành công. Bắt
đầu tường minh và phần hướng dẫn được tiếp tục vẫn có sẵn. Đăng nhập thông thường mở trò chuyện hoặc
liên kết sâu được yêu cầu.

Tên workspace cập nhật một bản xem trước có nhãn trước khi tạo. Tổ chức hiện có dùng logo đã tải lên
hoặc ảnh đại diện dự phòng đã cấu hình. Các thẻ cạnh nhau trên máy tính có cùng chiều cao. Hiệu ứng
chuyển bước và làm nổi bật trường tạm thời tuân theo tùy chọn Chuyển động. Thành viên chọn một ví dụ
đã ghi sẵn trong chế độ xem chia đôi với các tab câu trả lời và nguồn riêng. Chuyển ví dụ vẫn giữ bản
xem trước trên trang. Thiết lập AI mở một hộp thoại có thể đóng, hỗ trợ Escape và khôi phục tiêu điểm;
không lựa chọn ví dụ nào gọi model.

Chọn một ghi chú cuộc họp hư cấu, một câu hỏi về chính sách hoặc một bảng so sánh báo giá. Xem lại
hoặc sửa văn bản trước khi nhấn **Chạy tác vụ này**. Việc thực thi dùng model của agent đã chọn và các
giới hạn chi tiêu thông thường, và có thể phát sinh phí từ provider. Các ví dụ văn bản này không cần
màn hình, micro, sandbox hay tài khoản bên ngoài nào.

Bản xem trước ví dụ vẫn có sẵn khi không có agent. Nó không gọi model, không xử lý các chỉnh sửa
của bạn và không được tính là một run thành công. Builder được phép có thể chuẩn bị một trợ lý văn
bản dùng chung trên một model trò chuyện dùng chung được chủ động chọn. Giới hạn hằng tháng của agent
này là $5, nằm trong budget của workspace. Việc chuẩn bị không bao giờ thay đổi bản nháp của agent hiện
có; hãy dùng Builder để thay đổi trợ lý hiện có. Thành viên không có các quyền đó sẽ thấy thông tin
liên hệ của chủ sở hữu.

Lựa chọn ví dụ và việc bỏ qua của bạn được lưu theo tư cách thành viên và đi theo bạn sang thiết bị
khác. Phần bắt đầu cũng liên kết đến cuộc trò chuyện web cá nhân đã hoàn tất gần nhất của bạn. Một run
đã hoàn tất là bằng chứng đã thực thi, không phải đánh giá về mức hữu ích. Các phần hướng dẫn là trợ
giúp tùy chọn; đóng một phần hướng dẫn không tạo ra run thành công. Tích hợp, tệp, xây agent, mời đồng
đội và tác vụ định kỳ là các bước tiếp theo tùy chọn.

Người quản lý thành viên có thể kiểm tra xem một đồng đội hiện có và chính họ có cùng chạy được một agent đã xuất bản chung hay không. Bản xem trước chỉ trả về câu trả lời đó, không bao giờ trả về tên agent riêng tư, và không gọi model. Nó không xác nhận provider có khả dụng hay không. Lời mời đồng đội từ địa chỉ loopback bị chặn trong phần bắt đầu này; hãy dùng địa chỉ máy chủ mà người nhận truy cập được.

Các lượt trò chuyện đã hoàn tất giữ văn bản được gửi trước khi agent đặt câu hỏi hiển thị cạnh câu trả lời cuối cùng, kể cả sau khi câu hỏi bị từ chối hoặc run tiếp tục. Kết quả công cụ và suy luận vẫn nằm trong lịch sử công việc có thể mở rộng. Điều này áp dụng cho cuộc trò chuyện đã lưu và chế độ xem trò chuyện được chia sẻ; nó không suy ra câu trả lời từ độ dài văn bản.

Lịch sử run phân biệt người hỏi với nhà xuất bản có thẩm quyền chấp nhận một yêu cầu bên ngoài. Người gửi qua kênh chưa liên kết hiển thị bằng tài khoản trò chuyện của họ, được ghi rõ là chưa xác minh, trên máy tính và điện thoại; yêu cầu ẩn danh không có danh tính thành viên bịa ra. **Người hỏi** hiển thị theo mặc định. API run giữ `user_id` cho ngữ cảnh thẩm quyền và cung cấp `initiated_by_publisher_fallback` và `asked_in_chat` để ghi nhận đúng người thực hiện. Cách trình bày này không liên kết tài khoản và không cấp quyền truy cập vào các kết nối cá nhân của nhà xuất bản.

Bộ chọn kỳ nằm cạnh các tab chế độ xem của trang Tổng quan. Hình ảnh gần đây ưu tiên hình thu nhỏ đã lưu; khi không có hình thu nhỏ, hình vẽ được dựng lại cho chủ sở hữu và hiển thị trong khung hình ảnh cô lập khi ô của nó tiến gần vùng hiển thị. Phương án dự phòng này không cần trình duyệt phía máy chủ.

Tìm kiếm là nút kính lúp cạnh điều khiển thu gọn thanh bên; phím tắt vẫn dùng được. Trên máy tính, vùng làm việc chính có khung bo góc cạnh thanh bên. Thư viện đặt thẻ tài nguyên trực tiếp trên trang.

Trang Tổng quan đặt mẹo Khám phá sau phần dữ liệu. Bản tin dùng các hàng có thao tác cạnh văn bản khi đủ chỗ. Lời giải thích của widget trống mở rộng từ phần tóm tắt; lỗi và nút thử lại luôn hiển thị.

Trình xây dựng agent giữ nổi bật Thử nghiệm, Mở trong trò chuyện và Xuất bản. Thêm thao tác chứa chia sẻ, bản đồ trực quan, tiếp tục cuộc trò chuyện của bạn và xuất. Hoạt động gộp kỳ, bộ lọc, chọn cột và xuất trong một thanh công cụ. Các cột có thể hiển thị tác giả, bề mặt, model và số token; chi phí, thời lượng và thời điểm bắt đầu nằm trong bảng chính.

Cài đặt dùng tab ngang có thể cuộn trên máy tính và điện thoại. Các mục cài đặt tiêu chuẩn dùng đường phân cách, còn thao tác phá hủy giữ khung cảnh báo. Trong trò chuyện, ngữ cảnh dự án xuất hiện phía trên ô soạn tin và mức sử dụng có trong Điều khiển trò chuyện. Điều hướng trang giữ bố cục chung mà không làm mờ nội dung.

Các nhóm trên thanh bên mở rộng và thu gọn mượt mà. Đích đến bị ẩn không thể nhận tiêu điểm, và thu gọn thanh bên vẫn giữ đích đến hiện tại hiển thị. Chuyển động theo cài đặt Giao diện của bạn; chế độ giảm chuyển động giữ các điều khiển này đứng yên.

Cài đặt giữ tab ngang. Khóa API và ứng dụng khách MCP dùng chung **API và MCP**, với điều khiển truy cập riêng và các URL hiện có; MCP là chế độ xem mặc định và URL có thể chọn một trong hai tab. Thiết lập trên điện thoại được liên kết từ **Tài khoản**. Hồ sơ nhóm danh tính và ngữ cảnh agent cạnh nhau trên màn hình rộng, với thẻ giao diện và thẻ tài khoản liên kết riêng. Vùng làm việc dạng danh sách kéo giãn theo chiều cao khả dụng. Tổ chức và Phòng ban được truy cập qua **Quản lý tổ chức** trong bộ chuyển workspace thay vì lặp lại trên thanh bên. Trạng thái trống của trang, danh sách và bảng dùng chung một hình minh họa trang trí. Thư mục chờ quyền và dữ liệu danh sách trước khi hiển thị thao tác tạo duy nhất ở trạng thái trống.

Cài đặt cá nhân không có tab Trợ lý riêng. Mẹo trang nằm trong **Tài khoản**; URL cũ `/settings/assistant` chuyển hướng về đó. **Tùy chọn Hộp thư đến** chứa công tắc nhận gợi ý hằng đêm cá nhân, còn lịch sử gợi ý và khôi phục vẫn nằm trong Hộp thư đến. Model, budget, bảo trì bộ nhớ và Giọng nói của tổ chức vẫn nằm trong **AI và dịch vụ**. Nhãn biểu mẫu dùng chung chiều cao hàng tối thiểu, kể cả trợ giúp nội tuyến; ô nhập và ô chọn tiêu chuẩn dùng cùng chiều cao, với vùng chạm lớn hơn khi dùng con trỏ thô. Bộ lọc bảng gọn giữ kích thước riêng. Thiết lập MCP tự có khung riêng thay vì được bọc trong một khung viền thứ hai.

Bộ chọn model áp dụng lựa chọn ngay mà không có thông báo thành công. Dùng **Quay lại model riêng của agent** để xóa thiết lập ghi đè của cuộc trò chuyện. Gói đăng ký cá nhân có một bước riêng sau ngữ cảnh cá nhân trong phần hướng dẫn ban đầu: mỗi dịch vụ có một ô với thao tác **Kết nối** trực tiếp. **Cài đặt → Gói đăng ký** liệt kê mỗi tài khoản một hàng, có tìm kiếm, phân trang và các khung mức sử dụng do provider báo cáo; giới hạn không xác định vẫn được ghi rõ là không khả dụng.

Có thể so sánh ba bố cục hướng dẫn ban đầu tại `/onboarding?variant=conversation`, `?variant=studio` và `?variant=launchpad`. Chúng dùng chung biểu mẫu, quyền và thao tác lưu: một cột hội thoại, một studio có hành trình bên cạnh, và một bệ phóng rộng. Công tắc thiết kế giữ bước hiện tại và bản nháp của các biểu mẫu đã gắn. Tin nhắn hướng dẫn theo kịch bản hiện dần, với một tin nhắn đầy đủ cho trợ năng và chế độ xem tĩnh khi giảm chuyển động.

Các luồng xem trước này thêm một bước chọn model dùng danh mục provider thông thường, khóa Vault hiện có và biểu mẫu kết nối nội tuyến, tiếp theo là danh mục MCP hiện có với phạm vi tài khoản cá nhân và dùng chung. Lựa chọn model được ghi nhớ cho các cuộc trò chuyện mới của người đó; chúng không thay đổi model đã xuất bản của agent dùng chung. Kết nối MCP không gắn công cụ của nó vào mọi agent.

Quản trị viên có thể tiếp tục sang thiết lập nhóm và bản triển khai, hoặc đi thẳng đến AgenticOS và Architect đã cài. Mở một trong hai agent không gửi yêu cầu AI nào; agent không khả dụng vẫn giữ hướng dẫn thiết lập.

Studio là mặc định tại `/onboarding`. Các bố cục khác vẫn có qua tham số xem trước của chúng. Studio dùng một cột biểu mẫu và một thanh hành trình gọn, không lặp lại các bảng nhân vật trang trí. Giao diện cá nhân dùng băng chuyền có thể vuốt gồm các màu ảnh đại diện thật của tài khoản: duyệt qua không lưu lựa chọn; chọn một màu sẽ dùng thao tác lưu tài khoản hiện có. Chuyển động tuân theo tùy chọn của ứng dụng và hệ điều hành.

Studio giữ tiêu đề và thao tác phía dưới cố định trong khi bước hiện tại di chuyển giữa chúng. Thư viện ảnh đại diện bắt vào bản xem trước ở giữa khi kéo hoặc duyệt bằng phím mũi tên; chọn một bản xem trước sẽ lưu nó. Chế độ giảm chuyển động bỏ hiệu ứng nảy và di chuyển bước. Thiết lập chưa xong chỉ được đề xuất trên thanh bên, không có thêm biểu ngữ thứ hai trên vùng làm việc.

Tài khoản mới mở `/onboarding` sau khi đăng ký bằng mật khẩu hoặc lần đăng nhập OAuth hay thư mục đầu tiên, kể cả đăng ký từ lời mời. Ngôn ngữ và giao diện đứng trước thiết lập workspace; lời mời gửi đích danh có thể được xem và chấp nhận tại đây. Tham gia vẫn là một lựa chọn tường minh. Ngôn ngữ được lưu trong tài khoản và được cung cấp cho agent qua `{{language}}` và bản giới thiệu về người dùng. Yêu cầu rõ ràng dùng ngôn ngữ khác được ưu tiên.

Sau gói đăng ký, phần thiết lập model hiển thị provider trước, rồi đến kết nối và model của nó. Gói đăng ký cá nhân vẫn nằm ở bước trước đó. Công cụ bắt đầu với các dịch vụ được gợi ý; **Duyệt tất cả dịch vụ** mở toàn bộ danh mục MCP.

Khi agent đặt câu hỏi, thẻ câu hỏi và ô soạn tin thông thường cùng hiển thị. Ô soạn tin giữ bản nháp và tệp đính kèm của bạn; tin nhắn mới chờ trong hàng đợi trong khi bạn trả lời qua thẻ. Dừng một câu trả lời sẽ tạm dừng các tin nhắn trong hàng đợi cho đến khi bạn chủ động tiếp tục hàng đợi. Khi câu trả lời hoàn tất tự nhiên, hàng đợi tiếp tục như bình thường.


## Danh sách trò chuyện gần đây dạng phẳng { #flat-recent-chat-list }

Phần đầu Trò chuyện có tùy chọn **Gần đây nhất trước (danh sách phẳng)**. Nó gộp trò chuyện dự án và trò chuyện thông thường vào một danh sách sắp xếp theo hoạt động gần nhất, không có tiêu đề dự án, chưa đọc hay yêu thích. Mục yêu thích giữ dấu sao nhưng không được ghim lên trên các hoạt động mới hơn. Phân trang dùng thứ tự này ở phía máy chủ, nên các mục yêu thích cũ không thể đẩy các cuộc trò chuyện gần đây ra khỏi trang đầu. Các bộ lọc agent, lưu trữ và API hiện có vẫn áp dụng. Lựa chọn được lưu trong trình duyệt này riêng cho từng người dùng đã đăng nhập; **Nhóm trò chuyện theo dự án** khôi phục chế độ xem nhóm mặc định.
