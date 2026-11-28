---
source_sha: "55bdedc91bc7"
---

# Virtual Tables { #virtual-tables }

Chọn biểu tượng của bảng ngay cạnh tên bảng trong chế độ xem chi tiết. Thẻ của bảng trong danh mục và hàng của bảng trên Tổng quan dùng cùng biểu tượng đó. **Dùng biểu tượng mặc định** sẽ đặt lại biểu tượng; lựa chọn này không thay đổi cột, bản ghi hay phiên bản schema. Nút điều khiển này tuân theo quyền quản lý bảng, kể cả các hạn chế của bảng công việc.

**Bảng ảo** (virtual table) là một bảng bản ghi có kiểu dữ liệu mà một tổ chức duy trì
cho agent, [quy trình](workflows.md) và tích hợp của mình: đơn hàng cần đối soát, tệp
cần xử lý, khách hàng tiềm năng cần liên hệ lại.

Bảng là metadata cộng với JSONB. Không có gì tạo ra một bảng SQL vật lý, nên tạo một
bảng chỉ tốn một hàng, đổi tên một cột không thay đổi bản ghi nào, và không tenant nào
có thể làm phình catalog của cơ sở dữ liệu. Mọi thao tác đọc và ghi đều đi qua một
service duy nhất, `VirtualTableService`, nên console, công cụ của agent, nút quy trình
và API công khai dùng chung một bộ quy tắc. Trang này mô tả service đó và các route HTTP
của nó dưới `/api/v1/tables`; tài liệu OpenAPI là hợp đồng cho các route này.


Theo mặc định, không gian làm việc của bảng lấp đầy vùng hiển thị có sẵn, không cần nút mở rộng. Bảng điều khiển bản ghi có nút **Toàn màn hình** riêng để mở rộng mọi trường mà vẫn giữ các chỉnh sửa; **Thoát toàn màn hình** đưa nó về lại bên cạnh. Các hàng của bảng nằm ngay dưới thanh công cụ, không có khung thứ hai hay bảng trống có lề. Danh mục lấp đầy vùng trang có sẵn, có nút Toàn màn hình riêng và chỉ hiện bộ phân trang khi có nhiều hơn một trang.

Mọi bảng đều hiển thị các trường bị khóa `created_at`, `updated_at`, `created_by` và `updated_by` lấy từ bản ghi. Đó chính là các thuộc tính hiển thị phía trên Markdown, không phải bản sao có thể sửa trong giá trị ô. Trước lần cập nhật đầu tiên, `updated_at` hiển thị thời điểm tạo. Các trường này vẫn hiển thị khi các cột tùy chỉnh bị ẩn. Tên của chúng được dành riêng, không dùng cho cột mới thêm hoặc cột được đổi tên; các tên cũ đã tồn tại vẫn đọc được.

Đặt **Giá trị mặc định** có kiểu trong cài đặt cột hoặc khi thêm cột. Bản ghi mới chỉ dùng giá trị này khi trường bị bỏ trống; giá trị được gửi tường minh hoặc null sẽ được ưu tiên. Giá trị mặc định của cột lựa chọn có thể nêu ID hoặc nhãn của tùy chọn khi gửi schema; server lưu ID. Chọn màu cho từng tùy chọn trong danh sách tùy chọn; **Tự động** giữ bảng màu ban đầu. Đổi màu vẫn giữ ID của tùy chọn và revision ý nghĩa của cột.

Thêm nhanh nằm ngay sau các hàng đã tải trong vùng cuộn của chúng. Bản xuất CSV của console bao gồm bốn thuộc tính của bản ghi. Bản xuất qua API giữ nguyên định dạng hiện có trừ khi yêu cầu `include_metadata: true`. Các thuộc tính hệ thống bị bỏ qua khi tạo bảng từ một tệp CSV đã xuất; bản ghi được nhập sẽ nhận metadata hệ thống mới.

Trong tài liệu Markdown, gõ `/` ở đầu dòng để tìm một khối: việc cần làm, tiêu đề, danh sách, trích dẫn, mã, đường phân cách, bảng, hình ảnh, video hoặc liên kết. Phím mũi tên và Enter để chọn khối; Escape để đóng menu. Dán ảnh đã sao chép trực tiếp vào trình soạn thảo. Ảnh PNG, JPEG, GIF và WebP tối đa 5 MiB được lưu cùng bảng, tính vào hạn mức lưu trữ của bảng và tuân theo quyền truy cập hiện tại của bảng. Ảnh vẫn dùng được khi bảng được lưu trữ, kể cả các tham chiếu còn giữ trong lịch sử bản ghi.

Các kiểu cột `user` và `agent` tham chiếu tới một thành viên của tổ chức hoặc một AI agent mà bạn truy cập được; `multi_user` và `multi_agent` tham chiếu tới tối đa 100 danh tính khác nhau. Chọn theo tên từ danh sách gợi ý có ảnh đại diện. Giá trị lưu trữ là các UUID ổn định, và tư cách thành viên hoặc khả năng hiển thị của agent được kiểm tra khi ghi và khi áp dụng giá trị mặc định. Tham chiếu đơn hỗ trợ `eq`, `ne`, `in` và `is_null`; tham chiếu nhiều hỗ trợ `contains` và `is_null`. Cột danh tính không sắp xếp được.

**Mẫu tài liệu** trong một trường Markdown mở thư viện có thể dùng lại của cột đó. Lưu tài liệu hiện tại, tùy chỉnh một mẫu khởi đầu, sửa hoặc xóa các mẫu có tên và chọn một mẫu mặc định. Mẫu mặc định được chọn sẽ tự động điền cho bản ghi mới; sửa mẫu không bao giờ viết lại các tài liệu hiện có. Mỗi cột chứa tối đa 10 mẫu với tổng cộng tối đa 100.000 ký tự. Các thuộc tính thông thường của bản ghi vẫn nằm phía trên nội dung tài liệu trong bảng điều khiển bản ghi.

Chọn bản ghi sẽ hiện một thanh thao tác nổi mà không làm xê dịch lưới. Nút mở bản ghi luôn được ghim cạnh ô chọn, kể cả trong bảng đã cuộn ngang. Mọi bảng điều khiển bản ghi đều hiển thị thời điểm tạo, thời điểm cập nhật và tác giả, kèm ảnh đại diện. Bảng điều khiển bên bắt đầu ở chế độ Xem trước; tài liệu toàn trang bắt đầu ở chế độ Soạn.

## Client bên ngoài { #external-clients }

Nguồn gốc của thao tác ghi được ghi nhận tách biệt với thành viên cấp quyền cho thao tác đó. Các thao tác ghi mới lưu `created_source` và `updated_source` gồm loại nguồn, ID và tên hiển thị: người, agent, khóa API, quy trình hoặc hệ thống. Console hiển thị ảnh đại diện của người, chân dung của agent, hoặc biểu tượng API/quy trình bên cạnh tên trong các cột hệ thống và thuộc tính tài liệu. Thao tác tạo đặt cả hai nguồn; các thao tác ghi sau giữ nguyên người tạo. Bản ghi hiện có giữ thành viên đã được ghi nhận mà không bịa ra nguồn gốc lịch sử. Không thể cung cấp các trường này qua dữ liệu đầu vào của bản ghi hay qua Markdown.

Khóa API của tổ chức được chấp nhận trên `/api/v1/tables`. Gửi
`Authorization: Bearer aos_…`; tổ chức được xác định từ khóa. Đọc cần
`tables:view`, ghi bản ghi và schema cần `tables:edit`, và tạo bảng cần
`tables:create`. Quyền truy cập hiện tại của người cấp khóa và phạm vi (scope) của khóa
đều được áp dụng. Biên nhận và lịch sử ghi tên người cấp khóa; một khóa không thể mở rộng
quyền truy cập của họ. Bảng không truy cập được trả về `404`, thiếu quyền trên tập hợp trả
về `403`, revision đã cũ trả về `409`, và truy vấn hoặc bản ghi không hợp lệ trả về `422`.
Thử lại một thao tác ghi bản ghi với cùng `Idempotency-Key` và cùng nội dung sẽ trả về kết
quả ban đầu mà không tạo thêm sự kiện created nào.

`POST /api/v1/tables/{id}/records/query` nhận `columns` (tối đa 100 ID cột đang hoạt
động) cùng với bộ lọc, sắp xếp, skip và limit. Chỉ những ô và nhãn liên kết đó được đưa
vào phản hồi. `null` giữ toàn bộ bản ghi; `[]` chỉ trả về metadata. Các cột tính toán
được tính trước khi chiếu, nên không cần chọn các cột mà chúng phụ thuộc.
Các bản ghi đó xuất hiện ngay trong console; việc phát trình kích hoạt của bảng diễn ra
bất đồng bộ và không bao giờ làm chậm phản hồi CRUD.

## Cấu tạo của một bảng { #how-a-table-is-built }

| Thành phần | Là gì | Định danh |
|---|---|---|
| **Bảng** | Một tên, một chủ sở hữu, phạm vi hiển thị và quyền được cấp, giống một [tệp ngữ cảnh](context.md) | `id`, ổn định |
| **Phiên bản schema** | Một ảnh chụp bất biến của các cột. Mỗi thay đổi thêm phiên bản N+1 | `version` |
| **Cột** | Một nhãn, một kiểu, có được để trống hay không, một giá trị mặc định tùy chọn | `id`, ổn định |
| **Tùy chọn** | Một lựa chọn của cột lựa chọn | `id`, ổn định |
| **Bản ghi** | Giá trị ô theo khóa là id cột, một revision và một `external_id` tùy chọn | `id`, ổn định |

Giá trị được lưu theo **id** của cột, không bao giờ theo nhãn. Vì vậy đổi tên chỉ viết
lại một phiên bản schema và không bản ghi nào. Một bản ghi nhớ phiên bản schema mà nó
được ghi lần cuối.

Một bản ghi chỉ lưu những ô có giá trị. Một ô được gửi là `null` sẽ bị xóa giá trị,
và khi đọc sẽ không hiện gì cho ô đó. Khi tạo, giá trị mặc định của cột chỉ điền vào
những ô bạn bỏ trống; ô bạn gửi là `null` vẫn để trống.

## Các kiểu cột { #column-types }

| Kiểu | Lưu dưới dạng | Bộ lọc |
|---|---|---|
| `text` | Văn bản tối đa 1.000 ký tự | `eq` `ne` `contains` `starts_with` `in` `is_null` |
| `long_text` | Văn bản tối đa 100.000 ký tự | giống `text` |
| `rich_text` | Mã nguồn Markdown tối đa 100.000 ký tự | giống `text` |
| `email` | Một địa chỉ có đúng một `@` và một dấu chấm trong tên miền, tối đa 254 ký tự | giống `text` |
| `url` | Một địa chỉ `http` hoặc `https` có host, tối đa 2.048 ký tự | giống `text` |
| `phone` | Chữ số, khoảng trắng và `+ ( ) - . /`, ít nhất năm chữ số | giống `text` |
| `number` | Một số hữu hạn | `eq` `ne` `lt` `lte` `gt` `gte` `in` `is_null` |
| `integer` | Một số nguyên, tối đa 2^53 - 1 | giống `number` |
| `rating` | Một số nguyên từ 1 đến 5 | giống `number` |
| `boolean` | `true` hoặc `false` | `eq` `ne` `is_null` |
| `date` | `YYYY-MM-DD` | giống `number` |
| `datetime` | ISO 8601 có múi giờ, lưu theo UTC | giống `number` |
| `single_select` | Id của một tùy chọn | `eq` `ne` `in` `is_null` |
| `multi_select` | Danh sách id tùy chọn | `contains` `is_null` |
| `link` | Danh sách tối đa 100 id bản ghi của bảng mà nó liên kết tới | `contains` (một id bản ghi) `is_null` |
| `lookup`, `rollup` | Không lưu gì: được tính khi đọc bản ghi | không có |
| `formula` | Không lưu gì: được tính từ các cột khác của bản ghi khi đọc | không có |

Văn bản được lưu đúng như khi gửi. Khoảng trắng ở đầu và cuối, ngắt dòng và giá trị
chỉ gồm khoảng trắng là dữ liệu của người dùng, nên không bị cắt bỏ. Chỉ áp dụng giới hạn
độ dài, và ký tự NUL bị từ chối, trong ô cũng như trong tên, nhãn, mô tả và external id,
vì PostgreSQL không lưu được ký tự này.

Phép so sánh chỉ khớp với những ô có giá trị. Dùng `is_null` để tìm các ô trống.
`contains` và `starts_with` nhận một phần của giá trị, nên `@example.com` tìm được các
địa chỉ thuộc một tên miền trong cột `email`.

Công cụ bảng của agent và các bước bảng của quy trình thì gọi một lựa chọn bằng nhãn của
tùy chọn, so khớp không phân biệt hoa thường: chúng ghi và lọc theo nhãn, và đọc các lựa
chọn của bản ghi dưới dạng nhãn, kể cả nhãn của tùy chọn đã lưu trữ. Giá trị không trùng
với tùy chọn đang hoạt động nào sẽ bị từ chối, kèm danh sách các tùy chọn mà cột có.

### Văn bản định dạng và Markdown { #rich-text }

Chọn **Văn bản định dạng (Markdown)** cho ghi chú có tiêu đề, danh sách, việc cần làm, bảng, liên kết và mã. Nhấp vào ô sẽ mở bản ghi. **Soạn** cung cấp vùng văn bản cho tài liệu và thanh công cụ cho chữ đậm, chữ nghiêng, liên kết, hình ảnh và video; **Xem trước** dùng bộ hiển thị của Trò chuyện cho liên kết và hình ảnh, và các liên kết HTTP(S) trực tiếp tới MP4, WebM hoặc Ogg trở thành video có nút điều khiển phát, không tự phát. HTML thô không được thực thi. **Mở rộng trình soạn thảo** mở một không gian làm việc lớn hơn. Tài liệu đã lưu bắt đầu ở chế độ xem trước; **Soạn** chuyển sang chỉnh sửa.

Thẻ Kanban di chuyển kèm bản xem trước theo con trỏ và đánh dấu nơi thả, có hiệu ứng chuyển giữa các làn và xuất hiện ở làn đích trong khi lưu. Một thao tác ghi bị từ chối sẽ khôi phục làn trước đó và giữ các thao tác xử lý xung đột. Menu Chuyển tới vẫn dùng được cho người dùng bàn phím.

Thuộc tính tài liệu nằm phía trên trình soạn thảo Markdown. **Đã tạo**, **Cập nhật lần cuối** và **Người tạo** lấy từ bản ghi và không thể thay đổi qua Markdown. Ngày cập nhật lần cuối theo các thao tác ghi bản ghi, kể cả thay đổi ở các ô khác; trước lần cập nhật đầu tiên, nó lấy ngày tạo.

Lưu thuộc tính tài liệu trong các cột có kiểu của bảng; trình soạn thảo Markdown không còn thêm hay sửa thuộc tính YAML. Mẫu sổ ghi chép mới chỉ chứa Markdown. Phần đầu đã nhập trước đây được giữ nguyên từng byte khi sửa nội dung, nên việc bỏ trình sửa thuộc tính không làm mất dữ liệu lịch sử. Ngày tự động và danh tính nguồn vẫn lấy từ bản ghi.

Chọn một mẫu tài liệu mặc định khi tạo cột văn bản định dạng hoặc trong **Cột**. Bắt đầu từ tài liệu trống, ghi chú, biên bản họp hoặc bản tóm tắt dự án và tùy chỉnh văn bản. Việc này dùng `default` sẵn có của cột: console, API và quy trình áp dụng nó khi tạo bản ghi mà bỏ trống ô. Giá trị được cung cấp tường minh, kể cả chuỗi rỗng, sẽ được ưu tiên. Thay đổi mẫu chỉ ảnh hưởng tới bản ghi mới. **Dùng mẫu của cột** thay thế nội dung tài liệu hiện có sau khi xác nhận và giữ nguyên thuộc tính. Truy vấn văn bản và chuyển đổi vẫn giữ hợp đồng hiện có.

## Liên kết, lookup và rollup { #links-lookups-and-rollups }

Cột `link` chứa các bản ghi của một bảng khác, hoặc của chính bảng đó, được xác định bởi
`link_table_id`. Khi ghi, hệ thống kiểm tra rằng mỗi bản ghi tồn tại trong bảng đó và
người ghi nhìn thấy được nó, nên không thể dùng liên kết để dò xem một bảng riêng tư
chứa những id nào. Khi đọc, bản ghi trả về các liên kết kèm tên, trong `links`, theo giá
trị văn bản đầu tiên của từng bản ghi được liên kết, rồi đến external id của nó. Bản ghi
được liên kết nếu đã bị xóa thì đơn giản là biến mất khỏi danh sách.

Một `lookup` đọc một cột của các bản ghi được liên kết thông qua một cột liên kết của
cùng bảng (`link_column_id`, `target_column_id`): các giá trị, còn lựa chọn thì theo nhãn.
Một `rollup` tính ra một giá trị: `count` số liên kết, hoặc `sum`, `avg`, `min` hay `max`
của một cột số - `min` và `max` còn áp dụng được cho ngày. Cả hai đều được tính khi đọc
bản ghi và không bao giờ được lưu, ghi, dùng để lọc hay sắp xếp.

Những gì lookup hiển thị không vượt quá quyền của người đọc: một bảng được liên kết mà
người đọc không nhìn thấy sẽ khiến các liên kết không có tên và mọi lookup, rollup qua
chúng đều trống. Một liên kết gắn với bảng của nó suốt đời. Lookup đọc một cột chứa giá
trị, không phải một liên kết hay lookup khác, và việc lưu trữ một cột liên kết bị từ chối
khi vẫn còn lookup hoặc rollup đọc qua nó. Khi xuất, liên kết được ghi theo tên các bản
ghi của nó, còn lookup theo giá trị nó đã đọc.

## Công thức { #formulas }

Cột `formula` tính một giá trị từ các cột khác của bản ghi:
`{Price} * {Quantity}`, `IF({Total} > 100, "large", "small")`,
`ROUND({Total} / {Count}, 2)`, `DAYS({Due}, TODAY())`. Một cột được gọi bằng nhãn của
nó trong dấu ngoặc nhọn, và đổi tên cột sẽ viết lại mọi công thức có nhắc tới nó. Công
thức tính toán với `+ - * / %`, so sánh với `= <> < <= > >=`, nối điều kiện bằng
`and`, `or` và `not`, và gọi `IF`, `ROUND`, `ABS`, `MIN`, `MAX`, `CONCAT`,
`LEN`, `UPPER`, `LOWER`, `DAYS` và `TODAY`. Một lựa chọn được đọc theo nhãn của nó.

Công thức có thể đọc bất kỳ cột đang hoạt động nào chứa giá trị, kể cả kết quả của lookup
hay rollup, nhưng không đọc được liên kết hay công thức khác, và một cột đang được công
thức đọc thì không thể lưu trữ. Khi lưu schema, hệ thống kiểm tra công thức và cho biết
nó sai ở đâu. Giá trị mà công thức không tính được - chia cho 0, văn bản trong phép cộng,
ô trống - sẽ để trống ô đó của bản ghi. Công thức được tính khi đọc bản ghi, giống lookup,
và không bao giờ được lưu, ghi, dùng để lọc hay sắp xếp.

Số thập phân được viết bằng dấu chấm, `{Price} * 1.23`, trong mọi ngôn ngữ: dấu phẩy
dùng để phân tách các đối số của hàm, nên `{Price} * 1,23` bị từ chối kèm gợi ý đó thay
vì được đọc là một số, và một lời gọi bị truyền thừa một giá trị cũng vậy, như trong
`IF({Price} > 0,5, "yes", "no")`.

Số lượng giá trị của một lời gọi được kiểm tra khi lưu công thức:
công thức đã lưu trước khi có bước kiểm tra này vẫn hoạt động, và các cột khác của bảng
vẫn sửa được, cho tới khi có người sửa công thức đó. Lời từ chối nêu một
`details.formula.reason` ổn định, chẳng hạn `decimal_comma` hoặc `not_a_column`, mà
console dùng để diễn đạt bằng ngôn ngữ của người đọc. Console hiển thị số, kể cả số của
công thức, với dấu thập phân của người đọc - `12,177` trong tiếng Ba Lan - và không nhóm
chữ số với số có bốn chữ số.

## Thay đổi schema { #changing-a-schema }

`PUT /tables/{id}/schema` nhận danh sách đầy đủ các cột mà bảng cần có, cùng
`expected_version` mà bên gọi đọc được lần cuối. Service đối chiếu danh sách đó với
các cột hiện tại:

- Cột có `id` chính là cột đó. Cột không có `id` là cột mới.
- **Kiểu của cột chỉ đổi được sang một kiểu mà các giá trị của nó đọc được**, và việc đổi
  sẽ viết lại giá trị của mọi bản ghi. Mọi giá trị đều chuyển được thành văn bản; văn bản
  chuyển thành số, có/không, ngày hoặc lựa chọn đơn khi nó biểu thị đúng một giá trị như vậy
  - cột lựa chọn có thêm một tùy chọn cho mỗi giá trị khác nhau; số nguyên chuyển thành số
  và ngược lại khi giá trị là số nguyên; ngày chuyển thành ngày giờ; một lựa chọn chuyển
  thành nhiều lựa chọn và ngược lại khi chỉ có một.
  Mọi thay đổi khác đều bị từ chối, và thay đổi làm mất một giá trị nào đó cũng bị từ chối,
  kèm số lượng và một ví dụ - không có gì được ghi. Nếu có thứ gì đang dùng cột, việc đổi
  kiểu bị từ chối giống như khi lưu trữ. Bản ghi có giá trị được đọc khác đi theo kiểu mới
  sẽ chuyển sang revision mới, nên một chỉnh sửa dựa trên giá trị cũ sẽ là xung đột, và lịch
  sử của nó ghi nhận thay đổi dưới tên người đã thực hiện; giá trị không bị thay đổi thì giữ
  nguyên revision của bản ghi. Đổi kiểu không kích hoạt
  [trình kích hoạt](#triggers) nào: một lần sửa schema không khởi chạy một quy trình cho mỗi bản ghi.
- Văn bản trở thành cột `email`, `url`, `phone` hoặc `rating` khi mọi giá trị đọc được
  theo kiểu đó, và số trở thành xếp hạng khi là số nguyên từ 1 đến 5. Mỗi kiểu này đều
  chuyển lại được thành văn bản, và xếp hạng chuyển lại được thành số.
- Không có gì bị xóa. Cột hoặc tùy chọn bị bỏ khỏi danh sách sẽ được **lưu trữ**: giá trị
  của nó vẫn đọc và lọc được, còn ghi vào nó bị từ chối với `ARCHIVED_COLUMN`.
- Các mục đã lưu trữ vẫn tính vào giới hạn. Một bảng chứa tối đa 100 cột và một cột lựa
  chọn tối đa 100 tùy chọn, tính cả các mục đã lưu trữ. Thay đổi vượt một trong hai giới hạn
  bị từ chối với `INVALID_SCHEMA` và không thêm phiên bản nào, nên không thể thay thế một
  danh sách tùy chọn đã đầy; hãy thêm một cột mới.
- Cột bắt buộc mới cần có giá trị mặc định, vì các bản ghi hiện có chưa có giá trị cho nó.
  Cột hiện có không thể trở thành bắt buộc khi còn bản ghi nào chưa có giá trị cho nó, và
  cột bắt buộc không thể được khôi phục từ kho lưu trữ nếu không có giá trị mặc định, vì các
  bản ghi được ghi trong lúc cột bị lưu trữ không thể có giá trị cho nó.
- `expected_version` đã cũ sẽ gây `SCHEMA_VERSION_CONFLICT`.
- Bản gửi giống hệt các cột hiện tại, cùng id, thứ tự, nhãn và tùy chọn, không thay đổi
  gì: không thêm phiên bản nào và bảng hiện tại được trả về. Đổi thứ tự hoặc đổi nhãn là
  một thay đổi.

Ngoài việc đổi kiểu, bản ghi không bị viết lại. Bản ghi được ghi theo phiên bản 1 vẫn đọc
và sửa được ở phiên bản 4; cột bắt buộc mà bản ghi chưa từng có sẽ nhận giá trị mặc định
vào lần tiếp theo bản ghi được sửa.

Mỗi cột mang một **`revision`** chỉ đọc, bằng `0` với cột mới và với mọi cột đã tồn tại
trước khi trường này được thêm vào. Nó đếm số lần thay đổi về *ý nghĩa* của giá trị trong
cột, để một [trang](artifacts.md#live-data) đã xuất bản biết được cột mà nó được xuất bản
dựa trên đã không còn là cột đó. Nó tăng thêm một khi:

- chuyển đổi kiểu;
- thay đổi công thức, được so sánh sau khi việc đổi tên đã được viết vào công thức, nên đổi
  tên một cột mà công thức đọc thì không tính, nhưng một cột khác chiếm lấy nhãn đó thì có tính;
- đổi đích của liên kết, lookup hoặc rollup, hoặc đổi phép tổng hợp;
- lưu trữ hoặc khôi phục cột, hoặc lưu trữ hoặc khôi phục một tùy chọn lựa chọn của nó.

Nhãn mới, giá trị mặc định mới hoặc thay đổi tính bắt buộc, đổi nhãn một tùy chọn lựa chọn
và thêm tùy chọn mới đều không làm thay đổi nó. Bộ lọc lưu id của tùy chọn, nên không thay
đổi nào trong số đó làm thay đổi kết quả khớp của bộ lọc. Một cột `TableRead` có thể được
gửi lại nguyên trạng trong một lần thay đổi schema: trường này được chấp nhận và bỏ qua,
và chỉ chính thay đổi mới đặt giá trị cho nó.

Thao tác ghi bản ghi và thao tác thay đổi schema hoặc lưu trữ cùng một bảng thực hiện lần
lượt: thao tác ghi chờ thao tác đang diễn ra rồi được đánh giá dựa trên những gì thao tác
đó đã commit, nên một bản ghi không bao giờ rơi vào một bảng vừa bị lưu trữ trước đó một lát.

Lưu trữ một cột, hoặc cả bảng, trước tiên sẽ hỏi mọi trình kiểm tra phụ thuộc đã đăng ký
xem còn thứ gì mà bên gọi vừa nhìn thấy vừa sửa được đang dùng nó không. Chế độ xem đã lưu
(xem [chế độ xem đã lưu](#saved-views)) và các quy trình đọc hoặc ghi bảng đăng ký trình
kiểm tra của chúng trong `app/services/virtual_tables/dependencies.py`, trình kích hoạt của
bảng cũng vậy, và trình kích hoạt chặn bất kỳ ai lưu trữ: một trình kích hoạt lọc theo một
cột đã biến mất sẽ trở lại trong trạng thái hỏng.

Lời từ chối liệt kê từng phụ thuộc trong `SCHEMA_DEPENDENCY` với `kind`, `id` và `name`
của nó, và `name` là null với trình kích hoạt nằm trong quy trình mà bên gọi không mở được.
Console liệt kê chúng trong hộp thoại đã hỏi, quy trình được hiển thị dưới dạng liên kết.
Mọi phụ thuộc khác không bao giờ được nêu tên và không bao giờ chặn bên gọi: tính năng của
nó tự xử lý thay đổi đó.

## Lưu trữ và khôi phục bảng { #archiving-a-table }

Bảng không bao giờ bị xóa; nó được lưu trữ. Bảng đã lưu trữ giữ nguyên bản ghi, cột, chế độ
xem và lịch sử, và mọi thao tác đọc vẫn được trả lời. Mọi thao tác ghi bị từ chối với
`TABLE_ARCHIVED`, bất kể ai yêu cầu: không bản ghi nào được tạo, thay đổi hay xóa, và cả tên
lẫn cột của bảng đều không đổi. Tên của nó được giải phóng cho bảng mới, và nó vẫn tính vào
[giới hạn số bảng](#limits-and-retention) của tổ chức.

Trong console, thành viên có quyền sửa bảng sẽ thấy **Lưu trữ bảng** trong menu **Thao tác
khác** trên trang của bảng. Hộp thoại cho biết việc lưu trữ sẽ làm gì trước khi có bất kỳ thay
đổi nào. Một quy trình đã xuất bản vẫn đọc hoặc ghi bảng, và bên gọi có quyền sửa, sẽ khiến
việc lưu trữ bị từ chối với `SCHEMA_DEPENDENCY`, và hộp thoại liệt kê nó dưới dạng liên kết.
Chế độ xem đã lưu và trình kích hoạt chỉ chặn việc lưu trữ cột.

Trang của bảng đã lưu trữ cho biết thời điểm bảng được lưu trữ. Với thành viên có quyền sửa
bảng, thông báo có nút **Khôi phục**, đưa bảng trở lại với tên cũ; những người khác đọc được
bản ghi và được cho biết ai có thể khôi phục bảng. Danh mục liệt kê các bảng đang hoạt động
cho tới khi chọn **Bao gồm đã lưu trữ** phía trên, và thẻ của bảng đã lưu trữ ghi rõ nó đã
được lưu trữ.

| Thao tác | Route | Bị từ chối với |
|---|---|---|
| Lưu trữ | `POST /tables/{id}/archive` | `SCHEMA_DEPENDENCY` (409) khi có thứ đang dùng bảng. Lưu trữ hai lần không phải là lỗi |
| Khôi phục | `POST /tables/{id}/unarchive` | `BAD_REQUEST` (400) khi bảng chưa được lưu trữ; `ALREADY_EXISTS` (409) khi một bảng đang hoạt động đã lấy tên của nó trong lúc đó |

Cả hai đều cần quyền sửa bảng đó, theo vai trò hoặc theo quyền được cấp trên bảng, và mọi
người khác nhận 404. `can_edit` là false trên bảng đã lưu trữ, nên `TableRead.can_restore`
cho biết bên gọi này có được khôi phục bảng hay không. Mỗi thao tác đều được ghi nhật ký kiểm
toán, dưới dạng `table.archived` và `table.unarchived`, và tính vào giới hạn tốc độ ghi bảng.
Nếu tên đã bị lấy trong lúc đó, hãy đổi tên bảng đang hoạt động trước, vì bảng đã lưu trữ
không thể đổi tên.

## Bản ghi và revision { #records-and-revisions }

Mỗi bản ghi có một `revision`, bắt đầu từ 1 và tăng sau mỗi thay đổi.

| Thao tác | Route | Cần `expected_revision` |
|---|---|---|
| Tạo | `POST /tables/{id}/records` | Không |
| Cập nhật các ô được nêu | `PATCH /tables/{id}/records/{record_id}` | Có |
| Xóa | `DELETE /tables/{id}/records/{record_id}?expected_revision=` | Có |
| Upsert | `PUT /tables/{id}/records/by-external-id/{external_id}` | Chỉ khi bản ghi đã tồn tại |
| Đọc, kiểm tra tồn tại | `GET .../records/{record_id}`, `.../by-external-id/{external_id}`, `.../exists` | Không |

Thao tác cập nhật hoặc xóa nêu một revision cũ sẽ bị từ chối với `REVISION_CONFLICT`
(409) và `details.current_revision`; không có gì bị ghi đè. Hãy đọc lại bản ghi rồi thử
lại. Upsert tìm thấy bản ghi đã tồn tại mà không có `expected_revision` sẽ nhận
`REVISION_REQUIRED` (428), cũng kèm revision cần gửi.

External id dài từ 1 đến 255 ký tự và có thể chứa `/`, như trong `2026/ORD-1`. Nó không
được chứa NUL hay ký tự xuống dòng. Service kiểm tra điều này, các route cũng vậy. Qua HTTP,
route từ chối trước với `VALIDATION_ERROR`; bên gọi dùng service trực tiếp sẽ nhận `INVALID_RECORD`.

Các upsert đồng thời cho cùng một external id chỉ tạo một bản ghi. Bên thua sẽ tìm thấy bản
ghi đó và được trả lời như một thao tác cập nhật: nó cần revision, hoặc được cho biết revision
nào cần gửi.

Thao tác cập nhật giữ nguyên mọi ô sẽ không thay đổi gì. Revision giữ nguyên, không ghi hàng
lịch sử hay biên nhận nào, và bản ghi hiện tại được trả về. `expected_revision` đã cũ vẫn là
xung đột, vì nó được kiểm tra trước. Upsert tìm thấy bản ghi cũng tuân theo cùng quy tắc.

Xóa là xóa cứng. Lịch sử của bản ghi vẫn còn cho tới khi chính sách lưu giữ của nó xóa đi.

## Sửa bản ghi trong console { #editing-in-the-console }

Danh mục và các chế độ xem Bảng, Kanban và Danh sách dùng chung một bảng điều khiển có tìm kiếm và các nút điều khiển chế độ xem đã lưu. **Thêm bản ghi** dùng hai cột trên màn hình lớn và một cột trên điện thoại; văn bản dài và bản ghi được liên kết chiếm toàn bộ chiều rộng. Bảng điều khiển bên của bản ghi dùng cách xử lý bàn phím và tiêu điểm chung của console. **Cột** gom các tùy chọn lựa chọn hiện có lại sau con số đếm của chúng. Yêu cầu bản ghi thất bại sẽ hiện nút **Thử lại**.

Thẻ trong danh mục cho biết mỗi bảng có bao nhiêu bản ghi và cột đang hoạt động, ai truy cập
được và lần thay đổi gần nhất. Trên trang của bảng, mỗi tiêu đề cột hiển thị kiểu của cột bằng
một biểu tượng, số được căn phải và ngày được hiển thị theo định dạng ngôn ngữ của bạn. Bảng
điều khiển bản ghi có tiêu đề là cột đầu tiên của bản ghi và cho biết thời điểm bản ghi được
thêm và thay đổi lần cuối.

Thành viên có quyền sửa bảng có thể thêm, sửa và xóa bản ghi từ trang của bảng.
**Thêm bản ghi** yêu cầu một giá trị cho mỗi cột đang hoạt động, theo đúng kiểu của cột. Cột
bắt buộc và không có giá trị mặc định được đánh dấu `*` và phải được điền trước khi bản ghi
được ghi; mọi cột khác bị để trống sẽ nhận giá trị mặc định. Nhấp vào một ô để sửa tại chỗ:
Enter hoặc nhấp ra ngoài để lưu, Escape để giữ nguyên, và ô có/không không được để trống sẽ
đảo giá trị chỉ với một cú nhấp. Phím mũi tên di chuyển giữa các ô, và nút mở rộng ở cuối hàng
mở toàn bộ bản ghi.

Dòng bên dưới lưới thêm bản ghi ngay khi bạn gõ: nội dung bạn gõ đi vào cột văn bản đầu tiên,
và Enter tạo bản ghi rồi để dòng sẵn sàng cho bản ghi tiếp theo. Với bảng có thêm cột bắt buộc
khác, thao tác này mở **Thêm bản ghi** với giá trị đã gõ được điền sẵn, nên không có gì được
ghi cho tới khi đủ mọi giá trị bắt buộc.

Mỗi chỉnh sửa là một `PATCH` dựa trên revision đang hiển thị trên màn hình, nên một chỉnh sửa
thua một thay đổi mới hơn sẽ bị từ chối thay vì ghi đè lên thay đổi đó. Khi đó bản ghi mở ra,
giá trị bị từ chối được giữ bên cạnh nút **Tải lại và áp dụng lại**, và bản ghi được đọc lại:
trường cho biết giá trị hiện tại, ai thay đổi bản ghi lần cuối và khi nào, và tiêu đề của bảng
điều khiển cập nhật theo. Đánh dấu các hàng sẽ hiện nút **Xóa** cho
tất cả các hàng đó, mỗi hàng dựa trên revision riêng: bản ghi bị người khác thay đổi trong lúc
đó sẽ được giữ lại, và console cho biết có bao nhiêu bản ghi như vậy. Bảng điều khiển bản ghi
xóa một bản ghi theo cùng cách.

Thao tác xóa chờ vài giây, kèm nút **Hoàn tác** trong thông báo, trước khi được gửi đi; các
bản ghi biến mất khỏi mọi chế độ xem ngay lập tức, và Hoàn tác đưa chúng trở lại nguyên vẹn. Thành viên chỉ có quyền xem bảng sẽ thấy cùng lưới đó ở chế độ chỉ đọc, và nhấp vào một
hàng sẽ mở bản ghi.

Với thành viên có quyền sửa bảng, tiêu đề cột mở ra một menu. **Sắp xếp tăng dần**
và **Sắp xếp giảm dần** sắp xếp lưới theo cột đó, và **Ẩn trong chế độ xem này** ẩn cột khỏi
màn hình cho tới khi nút cột ẩn hiện lại nó; **Lưu chế độ xem** giữ cả hai thiết lập.
**Đổi tên** và **Lưu trữ cột** thay đổi bảng cho mọi người, mỗi thao tác tạo cùng một phiên
bản schema mới như hộp thoại Cột sẽ ghi, và việc lưu trữ một cột còn đang được dùng sẽ bị
từ chối, với các quy trình, chế độ xem và trình kích hoạt được liệt kê trong hộp thoại. Nút **+** sau cột cuối cùng thêm một cột, ban đầu là
không bắt buộc. Kiểu của cột được đổi trong **Cột**, sang các kiểu mà giá trị của nó chuyển đổi được.

Trong **Cột**, **Bắt buộc** khiến một cột cần có
giá trị, và cột đã lưu trữ được chuyển xuống **Cột đã lưu trữ**, nơi **Khôi phục** đưa
nó trở lại cùng các giá trị.

Xem phần so sánh vẫn giữ các chỉnh sửa chưa lưu ở các trường khác và revision ban đầu của chúng. Xung đột về sau sẽ đọc một bản so sánh mới; phản hồi cho một bản ghi bạn đã đóng không thể đóng bản ghi khác. Giá trị dài hiển thị bản xem trước rút gọn.

### Nhập và xuất { #import-and-export }

Ánh xạ mỗi cột của bảng, kể cả **External id**, chỉ một lần khi nhập CSV. Các đích bị trùng được đánh dấu và chặn việc nhập cho tới khi bạn chọn đích khác hoặc bỏ qua một trong các cột của tệp.

Bản xuất đọc tối đa 4 MiB JSON bản ghi đã giải mã mỗi trang (hoặc một bản ghi),
với tối đa 500 bản ghi mỗi trang. Một tổ chức có thể truyền một bản xuất tại một
thời điểm và bắt đầu mười bản xuất mỗi phút. Các yêu cầu tiếp theo trả về `429` kèm
`Retry-After`; hãy thử lại sau khoảng thời gian đó. Không có Redis, giới hạn tốc độ bắt đầu
giữ một mức sàn theo từng tiến trình; cơ sở dữ liệu vẫn bắt buộc mỗi tổ chức chỉ có một bản
xuất đồng thời. Một server cursor giữ ổn định ảnh chụp bản ghi của bản xuất, đọc trước tối đa
bốn bản ghi. Nó đóng khi hoàn tất hoặc bị hủy; các trang sau không quét lại các bản ghi trước.

**Xuất**, trong **…** cạnh **Chia sẻ**, lưu những gì trang đang hiển thị thành tệp CSV: các bản ghi khớp với bộ lọc và tìm kiếm,
theo thứ tự của lưới, với các cột đang hiển thị. `POST
/tables/{id}/records/export` làm điều tương tự cho bên gọi, với cùng bộ lọc,
tìm kiếm, sắp xếp và một danh sách `columns`. Một tùy chọn được ghi theo nhãn, nhiều tùy chọn
theo dạng `a; b`, và ô văn bản mà bảng tính sẽ hiểu là công thức được bắt đầu bằng `'`. Hơn
100.000 bản ghi khớp sẽ bị từ chối với `EXPORT_TOO_LARGE` (413).

**Nhập**, trong cùng menu, đọc một tệp CSV, phân tách bằng dấu phẩy hoặc dấu chấm phẩy, có hàng
đầu tiên là tên các cột. Mỗi cột của tệp được ghép với cột cùng tên của bảng, hoặc với
**External id**, và có thể trỏ sang cột khác hoặc bỏ qua. Giá trị không đọc được theo kiểu
của cột sẽ làm hàng đó thất bại trước khi có gì được gửi đi. Phần còn lại được gửi 200 bản ghi
mỗi lần tới `POST /tables/{id}/records/batch`, nơi ghi từng bản ghi riêng rẽ và liệt kê
các bản ghi bị từ chối kèm mã lỗi, và console liệt kê mọi hàng thất bại kèm số dòng. Mỗi bản
ghi được thêm sẽ khởi chạy các trình kích hoạt của bảng, như mọi bản ghi khác.

Khi đã ánh xạ **External id**, **Cập nhật các bản ghi đã có** cho phép nhập lại một tệp để
cập nhật bảng: một hàng có external id mà bảng đã có sẽ thay đổi các ô được nêu của bản ghi
đó, thay vì bị từ chối vì id đã tồn tại (`update_existing` trên batch), và lần nhập đếm số
bản ghi đã thêm và đã cập nhật.

Bản ghi bị ai đó thay đổi sau khi lần nhập bắt đầu sẽ được giữ nguyên và được liệt kê là
`REVISION_CONFLICT`: batch đầu tiên trả về `as_of`, thời điểm bắt đầu theo đồng hồ của server,
và các batch còn lại gửi lại giá trị này. Hàng lặp lại một external id mà tệp đã nêu sẽ được
liệt kê thay vì gửi đi, và batch từ chối hàng lặp lại một id mà chính batch đó đã chứa với
`INVALID_RECORD`.

**Bảng mới** bắt đầu với một cột **Tên**. Đặt tên bảng, chọn ai được xem và thêm các cột; phần mô tả nằm trong **Tùy chọn khác**. Bảng bắt đầu ở chế độ **Chỉ mình tôi**; **Mọi người** mở bảng cho cả tổ chức, và **Một số người** chia sẻ bảng với các phòng ban và thành viên bạn chọn, mỗi đối tượng ở mức `read`, trong cùng một yêu cầu (`group_ids` và `user_ids` trên `POST /tables`). Bảng cũng có thể bắt đầu từ một tệp: **Bắt đầu
từ tệp CSV** chuyển
hàng tiêu đề thành các cột và gán cho mỗi cột kiểu hẹp nhất mà mọi giá trị của nó đọc được -
số nguyên, số, có/không, ngày, ngày giờ ISO, địa chỉ email hoặc liên kết - còn lại là văn bản,
hoặc văn bản dài khi có giá trị chứa ký tự xuống dòng hoặc dài quá 1.000 ký tự. Tên lấy từ
tệp, và cả tên lẫn kiểu đều đổi được trước khi tạo, việc này ít tốn kém hơn đổi kiểu về sau.
Khi bảng đã tồn tại, việc nhập mở ra với mọi cột đã được ánh xạ sẵn, và bảng mở ra sau đó.

## Thử lại an toàn { #safe-retries }

Mọi thao tác ghi bản ghi đều nhận header `Idempotency-Key` (tối đa 128 ký tự). Lần thử lại
với cùng khóa và cùng nội dung sẽ trả về câu trả lời đầu tiên, kèm
`Idempotent-Replayed: true`, và không ghi gì, kể cả khi bản ghi đã thay đổi kể từ đó.
Cùng khóa với nội dung khác sẽ bị từ chối với `IDEMPOTENCY_KEY_REUSED`.

Header này đánh dấu thao tác tạo, cập nhật, upsert hoặc batch được phát lại. Thao tác xóa được
phát lại trả lời 204 như lần đầu và không được đánh dấu.

Một khóa thuộc về bên gọi và loại thao tác ghi, nên hai bên gọi có thể dùng cùng một chuỗi và
một bên gọi có thể dùng nó cho cả thao tác tạo lẫn upsert. Chỉ các lần thành công được lưu: thao
tác ghi bị từ chối không để lại biên nhận, nên bạn sửa lại rồi thử lại với cùng khóa.

Phát lại chỉ được trả lời cho bên gọi vẫn còn quyền sửa bảng. Khi quyền truy cập đã bị thu hồi,
cùng lần thử lại đó sẽ nhận 404.

Biên nhận tồn tại 24 giờ. Sau đó khóa bị quên, và cùng khóa với cùng nội dung là một thao tác
ghi mới: nó được thực thi lại thay vì trả về câu trả lời đầu tiên. Hãy thử lại trong khoảng thời
gian đó, và coi một khoảng cách dài hơn là một yêu cầu mới. Thời hạn được áp dụng khi khóa được
dùng, nên chính xác tới từng giờ; lượt dọn dẹp hằng ngày chỉ thu hồi dung lượng của các biên nhận
không ai thử lại.

Gỡ một phòng ban, dự án hoặc tài khoản sẽ xóa sạch các biên nhận liên quan tới bảng công việc của nó,
kể cả kết quả batch. Trong quá trình nâng cấp, các kết quả batch cũ không có id bảng sẽ bị xóa
vì không thể khôi phục bảng của chúng. Khóa của chúng vẫn còn cho tới khi hết hạn:
lần thử lại khớp sẽ trả về `IDEMPOTENCY_RESULT_PURGED` (409) và không ghi gì.
Hãy kiểm tra bảng trước khi bắt đầu một thao tác ghi mới. Các loại biên nhận khác không thay đổi.

## Liệt kê và lọc { #listing-and-filtering }

`GET /tables/{id}/records` phân trang qua một bảng; `POST /tables/{id}/records/query`
thêm các bộ lọc có kiểu, và mọi bộ lọc đều phải thỏa. Cả hai đều có giới hạn: `limit` từ 1
đến 100, `skip` tối đa 10.000, và một truy vấn có tối đa 20 bộ lọc.

`search` là đoạn văn bản mà bản ghi phải chứa, không phân biệt hoa thường, trong bất kỳ cột
văn bản hoặc văn bản dài đang hoạt động nào, hoặc trong nhãn của một tùy chọn lựa chọn mà bản
ghi có. Nó kết hợp với các bộ lọc, và chuỗi rỗng không tìm gì. Chế độ xem đã lưu giữ nó cùng
các bộ lọc. Trong console, ô tìm kiếm gửi giá trị này, và **Lọc** tạo các điều kiện: một cột,
một toán tử mà kiểu của cột hỗ trợ và một giá trị. Mỗi điều kiện hoàn chỉnh thu hẹp các bản ghi
ngay lập tức, và **Lưu chế độ xem** giữ các điều kiện, tìm kiếm và sắp xếp trong chế độ xem đang
hiển thị.

Thứ tự là toàn phần. Sau tiêu chí sắp xếp được yêu cầu (`created_at`, `updated_at` hoặc một cột
sắp xếp được) là id của bản ghi, nên một trang không bao giờ lặp lại hay bỏ sót bản ghi trong
một bảng không thay đổi. Bản ghi không có giá trị ở cột được sắp xếp luôn nằm cuối, theo cả hai
chiều. Cột `multi_select` không sắp xếp được. `updated_at` được đặt khi tạo bản ghi và thay đổi
sau mỗi lần sửa, nên các bản ghi chưa ai sửa được sắp xếp theo thời điểm tạo.

Kết quả liệt kê không có `total`, vì đếm một bảng đã lọc không hề rẻ: `has_more`
cho biết còn trang tiếp theo hay không. `POST /tables/{id}/records/count` trả lời riêng
câu hỏi đó, cho bộ lọc và tìm kiếm của một truy vấn, và chỉ đếm tối đa tới 100.000; `capped`
cho biết còn nhiều bản ghi khớp hơn. Console hiển thị con số đó cạnh các tab chế độ xem, và
lưới của nó tải một trăm bản ghi mỗi lần khi cuộn, chỉ vẽ các hàng đang hiển thị. Vượt quá
10.000 bản ghi mà truy vấn được phép bỏ qua, nó yêu cầu một bộ lọc hoặc tìm kiếm.

## Chế độ xem đã lưu { #saved-views }

**Sắp xếp** cạnh **Lọc** chọn một cột sắp xếp được và thứ tự tăng dần hoặc giảm dần cho bảng, danh sách hoặc các thẻ trong từng làn Kanban. Các cột sắp xếp được đang bị ẩn và ngày hệ thống vẫn có sẵn. Cột và chiều đang áp dụng hiện trên nút. Việc sắp xếp được áp dụng trên server trước khi phân trang, kể cả với các bản ghi chưa tải. **Lưu chế độ xem** giữ thứ tự cùng bộ lọc và cách trình bày của chế độ xem; **+** lưu thành một chế độ xem mới. **Thứ tự mặc định: cũ nhất trước** khôi phục thứ tự theo ngày tạo.

**Cài đặt chế độ xem** điều khiển thứ tự và việc hiển thị cột, kể cả các trường hệ thống. Kéo một cột hoặc dùng các mũi tên của nó; ẩn một trường hệ thống vẫn giữ nguyên giá trị tự động của nó. Bật **Ngắt dòng văn bản** để hiển thị toàn bộ văn bản và các dấu xuống dòng, hoặc tắt để có các hàng gọn. Chọn định dạng ngày tự động, ISO, ngày trước, tháng trước hoặc dạng dài, và định dạng giờ tự động, 24 giờ, 12 giờ hoặc ẩn. Giá trị chỉ có ngày giữ nguyên ngày theo lịch; dấu thời gian dùng múi giờ của người xem. **Lưu chế độ xem** giữ các lựa chọn này cho chế độ xem đang chọn; **+** tạo chế độ xem mới. Định dạng không thay đổi giá trị được lưu hay bộ lọc.

Bảng Kanban chưa lưu cách nhóm sẽ tự động dùng cột lựa chọn đơn đang hoạt động duy nhất. Khi có nhiều cột như vậy, hãy chọn cột tạo ra các làn. Lưu chế độ xem sẽ giữ cách nhóm đó. Các hàng trong danh sách ghi tên các trường phụ và hiển thị **Bản ghi chưa đặt tên** khi tiêu đề trống. **Trình kích hoạt** hiện nút **Mở quy trình** khi chưa có quy trình nào khởi chạy từ bảng.

**Chế độ xem** là bộ lọc, sắp xếp và cách nhóm được lưu lại trên các bản ghi của một bảng -
thứ mà các màn hình bảng/kanban/danh sách của console lưu lại để người dùng không phải dựng lại
cùng một bảng mỗi lần vào. Nó là tài nguyên con của bảng, không phải một tài nguyên có thể chia
sẻ riêng: chế độ xem không có cơ chế chủ sở hữu và quyền được cấp riêng, và `shared` chỉ có nghĩa
là "hiển thị với bất kỳ ai đã có `tables:view` trên bảng cha" - nó không bao giờ mở rộng quyền truy
cập vượt quá những gì chính bảng cho phép.

Trong console, màn hình chưa chọn chế độ xem nào hiển thị **Tất cả bản ghi**, và **+** bên cạnh
lưu những gì màn hình đang hiển thị thành một chế độ xem mới. Bảng Kanban tự động dùng cột lựa chọn đơn đang hoạt động duy nhất, hoặc hỏi
cột nào tạo ra các làn khi có nhiều cột; lưu chế độ xem sẽ giữ cách nhóm. Một thẻ liệt kê tối đa bốn cột của màn hình dưới tiêu đề,
bỏ qua các cột trống. Bảng không có cột lựa chọn đơn nào sẽ hiện **Thêm cột** thay thế.

Chủ sở hữu của chế độ xem chuyển nó giữa **Riêng tư** và **Đã chia sẻ** bằng nút bên cạnh
**Đổi tên**. Người quản lý chế độ xem của thành viên khác, chẳng hạn quản trị viên, không có
nút chuyển này: chia sẻ bộ lọc riêng của một người là do chính người đó quyết định.

Trên điện thoại, menu **Chế độ xem** của một chế độ xem đã lưu chứa các thao tác tạo chế độ xem khác, đổi tên, chia sẻ và xóa, theo cùng quyền như các nút điều khiển trên máy tính.

`GET/POST /tables/{id}/views` và `GET/PATCH/DELETE /tables/{id}/views/{view_id}`
liệt kê, tạo, đọc, cập nhật và xóa chế độ xem. Danh sách được phân trang bằng `skip` và
`limit` (tối đa 100), chế độ xem của chính bên gọi trước, rồi đến các chế độ xem được chia sẻ,
mỗi nhóm sắp theo tên; `total` đếm tất cả. `config` là `{filters, search, sort,
visible_columns, group_by, display}` - một `RecordQuery` cộng với các trường trình bày mà
việc hiển thị của console cần: `visible_columns` (`null` nghĩa là mọi cột đang hoạt động)
và `group_by` (một cột `single_select` đang hoạt động, dùng cho các làn của bảng Kanban).
Đối tượng `display` giữ `column_order`, `hidden_system_columns`, `wrap_text`,
`date_format` và `time_format`. Các chế độ xem cũ dùng cách trình bày gọn hiện có, theo
ngôn ngữ. `visible_columns: []` rỗng một cách tường minh sẽ ẩn mọi cột tùy chỉnh.

| Trường | Ý nghĩa |
|---|---|
| `kind` | `table`, `kanban` hoặc `list` - chế độ xem được lưu *cho* một loại |
| `visibility` | `private` (chỉ chủ sở hữu) hoặc `shared` (bất kỳ ai nhìn thấy bảng) |
| `can_manage` | Bên gọi này có được đổi tên hoặc cấu hình lại hay không; chỉ chủ sở hữu được chia sẻ lại |
| `can_delete` | Bên gọi này có được xóa hay không |

Liệt kê, đọc và xóa được xét theo bảng (`tables:view`); tạo hoặc thay đổi chế độ xem cần
`tables:edit` trên bảng, nên chủ sở hữu đã bị thu hồi quyền sửa vẫn xóa được chế độ xem của
mình nhưng không còn thay đổi hay chia sẻ chúng được.

Thay đổi hoặc xóa một chế độ xem còn hẹp hơn nữa: chỉ chủ sở hữu, hoặc bên gọi có
[phạm vi](permissions.md) `tables:edit` là `ALL` - không phải "bất kỳ ai sửa được
bảng" - nên một người cùng sửa không thể âm thầm thay đổi bộ lọc đã lưu của thành viên khác. Bị
từ chối theo cùng cách như mọi thao tác ghi theo tài nguyên khác ở đây: `NOT_FOUND` (404), không
bao giờ là 403 vốn sẽ để lộ sự tồn tại của chế độ xem cho bên gọi bị từ chối. `can_manage` và
`can_delete` cho biết bên gọi này được làm điều nào trong hai điều đó.

Chế độ xem riêng tư của thành viên khác còn hẹp hơn nữa: ngay cả bên gọi có phạm vi `ALL` cũng
chỉ được xóa nó, không bao giờ được thay đổi hay đọc lại, nên `PATCH` trả về `NOT_FOUND`
như với chế độ xem không tồn tại. Và chỉ chủ sở hữu của chế độ xem được thay đổi
`visibility` của nó: bất kỳ ai khác gửi giá trị khác sẽ bị từ chối với
`AUTHORIZATION_ERROR` (403), vì chế độ xem vốn đã hiển thị với họ.

Lưu trữ một cột bị từ chối với `SCHEMA_DEPENDENCY`, có nêu tên chế độ xem, khi một
chế độ xem mà bên gọi vừa nhìn thấy vừa thay đổi được đang lọc, sắp xếp hoặc nhóm theo cột đó:
một chế độ xem của chính họ, hoặc - với bên gọi có phạm vi `tables:edit` là `ALL` - một chế độ
xem được chia sẻ. Mọi chế độ xem khác không chặn việc lưu trữ và không được nêu tên, vì bên gọi
không thể gỡ chúng; điều này bao gồm mọi chế độ xem riêng tư của thành viên khác, vốn không được
tiết lộ kể cả với bên gọi có phạm vi `ALL`. Việc hiển thị một cột trong `visible_columns` cũng
không chặn.

Những gì chế độ xem còn nhắc tới về một cột không còn hoạt động sẽ bị bỏ đi khi đọc chế độ xem:
bộ lọc trên cột đó bị bỏ, sắp xếp theo cột đó chuyển về `created_at`, nhóm theo cột đó bị xóa,
và cột đó rời khỏi `visible_columns` - chế độ xem không còn hiển thị cột nào trong số các cột đã
chọn sẽ hiển thị mọi cột đang hoạt động. Cấu hình được lưu không bị viết lại.

### Trang và chế độ xem { #views-for-pages }

Một [ứng dụng](artifacts.md#live-data) đã xuất bản không đọc thông qua chế độ xem. Các
ràng buộc của nó là **truy vấn trang**: một bảng, bộ lọc, sắp xếp, giới hạn và các trường mà
trang đọc, được nền tảng lưu trên phiên bản của trang khi xuất bản.
Một ràng buộc có thể bắt đầu từ một chế độ xem đã lưu - agent tìm chế độ xem bằng `list_views`,
công cụ trả về id, các cột của từng chế độ xem và việc nó có được chia sẻ hay không, cho các bảng
mà agent được đọc - nhưng bộ lọc và sắp xếp của chế độ xem khi đó được **sao chép** vào trang. Sửa,
chia sẻ, đổi tên hoặc xóa chế độ xem về sau không thay đổi gì trên trang, và `visible_columns` và
`group_by` của chế độ xem bị bỏ qua: `fields` của ràng buộc quyết định các cột.

Chế độ xem có tìm kiếm văn bản tự do không thể được ràng buộc, vì tìm kiếm khớp với mọi cột văn
bản đang hoạt động và do đó sẽ mở rộng khi thêm cột; việc xuất bản bị từ chối và nêu tên chế độ
xem đó. Chế độ xem có bộ lọc nhắc tới một cột đã biến mất cũng vậy.

Ai được đọc bản ghi của trang không do chế độ xem quyết định. Bản ghi được đọc với quyền truy cập
của chủ sở hữu trang, sau khi chủ sở hữu đã đồng ý, và quyền truy cập bảng là tất cả hoặc không có
gì: `read` cho phép mọi hàng và mọi cột đang hoạt động. Truy vấn trang là cách các hàng của một
bảng đến được với những người không mở được bảng đó, và chủ sở hữu được hỏi trước. Xem
[Ứng dụng](artifacts.md#consent-the-owner-decides-who-reads-the-data).

Truy vấn trang ghi lại `revision` của mọi cột mà nó chạm tới: các trường, các cột lọc và sắp xếp,
đầu vào của công thức, liên kết và đích của lookup hoặc rollup, và cột mà mỗi bảng được liên kết
dùng để gắn nhãn bản ghi. Một ràng buộc chuyển sang `unavailable` (`source_changed`) khi một trong
các cột đó thay đổi hoặc bị lưu trữ, hoặc khi một bảng mà nó chạm tới bị lưu trữ, và các ràng buộc
khác vẫn tiếp tục hoạt động. Không có gì ngăn việc thay đổi bảng vì nó: trang không phải là một
phụ thuộc chặn việc lưu trữ. `share_view` không còn tồn tại; không có chế độ xem riêng tư nào cần
chia sẻ cho trang.

## Trình kích hoạt { #triggers }

Các làn Kanban tải 25 thẻ mỗi lần. **Tải thêm** giữ các thẻ hiện có; trang tải thất bại sẽ hiện **Thử lại**. Thay đổi cách nhóm có thể được lưu vào chế độ xem đang dùng. Đọc một chế độ xem riêng tư sau khi thành viên khác đổi kiểu các cột của nó sẽ gỡ bộ lọc, sắp xếp và cách nhóm không tương thích khỏi cấu hình được trả về mà không viết lại chế độ xem đã lưu của chủ sở hữu. Truy vấn trang có thể mất một bộ lọc sẽ cần được đồng ý lại.

Sự kiện của bảng dùng thời gian thực tại thời điểm chèn, sau khóa thay đổi dữ liệu, khớp với thời điểm kích hoạt trình kích hoạt. Một transaction bắt đầu trước khi kích hoạt vẫn có thể tạo ra một sự kiện đủ điều kiện về sau. Migration `0229_table_event_wall_clock.py` thay đổi dấu thời gian trong tương lai; nó không phát lại các sự kiện đã bị bỏ qua trước đó, vì việc đó có thể nhân đôi tác động.


Một [quy trình](workflows.md#when-a-table-record-is-added) có nút trình kích hoạt là **Bản ghi
bảng** sẽ chạy, sau khi được xuất bản, cho những gì xảy ra với các bản ghi của bảng đó - được thêm,
thay đổi hoặc xóa, tùy theo `events` mà nó nêu; mặc định chỉ khi thêm - bất kể điều đó xảy ra
thế nào: trong console, qua API, bởi công cụ bảng của agent hoặc bởi bước bảng của một quy trình
khác. Upsert tạo bản ghi là một lần thêm, còn upsert cập nhật bản ghi là một thay đổi. Xuất bản nó
cần quyền đọc bảng và quyền chạy quy trình, vì nó chạy dưới danh nghĩa thành viên đã xuất bản, không
bao giờ dưới danh nghĩa tác giả của bản ghi. Quyền truy cập của thành viên đó được kiểm tra lại ở
mỗi sự kiện.

Trình kích hoạt chạy phiên bản đã bật nó, và lần xuất bản tiếp theo chuyển nó sang phiên bản mới.
Bộ lọc của nó dùng các toán tử của [Liệt kê và
lọc](#listing-and-filtering) và được đánh giá trên bản ghi ở trạng thái khi được thêm hoặc sau khi
thay đổi, hoặc ở trạng thái trước khi bị xóa. Khi có chọn cột, một thay đổi chỉ khởi chạy nó khi
một trong các cột được chọn cho bảng thay đổi.

Nó truyền cho lần chạy bản ghi đó: `record_id`, `event`, `values` theo id cột, cùng các giá trị
đó dưới dạng `fields` theo nhãn và `author_id`, và với thay đổi hoặc xóa thì có thêm `before`
và các cột `changed` theo nhãn. **Trình kích hoạt** trên trang của bảng liệt kê các quy trình
khởi chạy từ bảng, tạm dừng và tiếp tục từng quy trình, và mở lịch sử của nó.

Tạm dừng ở đó cần `tables:edit` trên bảng. Tiếp tục sẽ lại khởi chạy quy trình dưới danh nghĩa
người xuất bản, nên cũng cần `workflows:edit` và `workflows:run` trên quy trình đó, giống như
công tắc **Đang hoạt động** của chính quy trình; thành viên sửa được bảng nhưng không sửa được
quy trình sẽ được báo là không tìm thấy quy trình.

Trình kích hoạt chỉ khởi chạy cho các bản ghi được thêm trong lúc nó đang bật. Bật nó - bằng
một lần xuất bản hoặc tiếp tục - sẽ lấy khóa schema của bảng, khóa mà mọi thao tác ghi bản ghi đều
phải chờ, nên không bản ghi nào được commit trước thời điểm đó có thể khởi chạy nó, và không có gì
được thêm trong lúc nó tắt được phát lại. Job `workflow-table-triggers`, chạy mỗi mười giây, đọc
sự kiện outbox của từng bản ghi mới, nên trình kích hoạt khởi chạy trong khoảng mười giây. Nó quyết định một lần cho mỗi trình kích hoạt và ghi lại quyết định; lượt thứ hai,
hoặc worker thứ hai, sẽ thấy quyết định đó và không khởi chạy gì.

**Lịch sử** liệt kê từng quyết định, mới nhất trước, không kèm giá trị của bản ghi:

| Hiển thị là | Lý do |
|---|---|
| Đã khởi chạy | Mọi bộ lọc đều thỏa; lần chạy được liên kết |
| Đã bỏ qua | Bản ghi không khớp, hoặc được thêm trước khi trình kích hoạt được bật |
| Bị chặn | Nó sẽ tự khởi chạy lại chính mình, chuỗi đi sâu quá năm trình kích hoạt hoặc vượt 50 lần chạy, hoặc lần chạy bị hạn ngạch tiếp nhận từ chối |
| Không thể khởi chạy | Thành viên mà nó chạy dưới danh nghĩa không còn đọc được bảng hoặc chạy được quy trình, hoặc không đọc được việc tạo bản ghi |

Một quy trình ghi vào bảng có thể khởi chạy các trình kích hoạt của bảng đó, và cứ thế lan sang
các bảng khác. Mỗi lần chạy mang theo chuỗi mà nó thuộc về, và trình kích hoạt mà chuỗi đã đi qua
sẽ bị chặn thay vì được khởi chạy lại, đó là điều ngăn hai quy trình thêm bản ghi vào bảng của
nhau tạo thành vòng lặp. Cột mà trình kích hoạt dùng để lọc không thể bị lưu trữ cho tới khi
trình kích hoạt của quy trình thôi lọc theo nó và được xuất bản, kể cả khi trình kích hoạt đang
tạm dừng, và bảng mà một quy trình đã xuất bản khởi chạy từ đó không thể bị lưu trữ cho tới khi
quy trình đó khởi chạy theo cách khác.

## Những gì được commit cùng nhau { #what-commits-together }

Một thao tác ghi bản ghi, hàng lịch sử của nó, biên nhận idempotency của nó và, với thao tác tạo,
một hàng outbox `table.record.created` được ghi trong cùng một transaction và cùng commit hoặc
cùng rollback. Lỗi ở bất kỳ bước nào cũng không để lại thứ nào trong số đó. Thay đổi bảng và
schema được ghi trong [nhật ký kiểm toán](governance.md); thay đổi bản ghi được ghi trong lịch
sử của từng bản ghi, nơi giữ các ô mà mỗi thay đổi đã chạm tới.

Hai trong số các kho này giữ bản sao của dữ liệu đã ghi. Biên nhận giữ toàn bộ bản ghi như thao
tác ghi đã trả về, và lịch sử giữ những gì đã thay đổi, nên xóa bản ghi sẽ gỡ hàng hiện tại và để
lại cả hai cho tới khi chính sách lưu giữ của chúng xóa đi. Hàng outbox chứa id. Hãy coi cả ba là
dữ liệu cá nhân nếu các ô là dữ liệu cá nhân; xem
[bảo vệ dữ liệu](data-protection.md#the-database) và
[giới hạn và lưu giữ](#limits-and-retention).

Hàng outbox là điểm chuyển giao cho bất cứ thứ gì phản ứng với bản ghi mới: hiện nay là các
[trình kích hoạt](#triggers). Nhịp heartbeat của chúng nhận các hàng chưa được chuyển trong session
riêng, đánh giá từng hàng theo các trình kích hoạt của bảng và đánh dấu đã phát trong cùng
transaction. Hàng chưa phát chỉ bị gỡ bởi khoảng thời gian lưu giữ riêng dài hơn nhiều của nó (bên
dưới), một mốc dead-letter dành cho worker đã ngừng hoạt động lâu như vậy chứ không phải sự xác nhận
rằng sự kiện đã từng được thu nhận.

## Giới hạn và lưu giữ { #limits-and-retention }

Một tenant chỉ có thể làm cơ sở dữ liệu dùng chung lớn lên trong phạm vi bản triển khai cho phép.
Mọi giới hạn đều là cài đặt của bản triển khai, áp dụng **theo từng tổ chức** để mức sử dụng của
tenant này không bao giờ tính vào tenant khác, và thao tác ghi vượt giới hạn sẽ bị từ chối với
`QUOTA_EXCEEDED` (402).

| Cài đặt | Mặc định | Giới hạn |
|---|---|---|
| `TABLES_MAX_PER_ORGANIZATION` | 200 | Số bảng của một tổ chức. Bảng đã lưu trữ cũng được tính, vì bảng không bao giờ bị xóa |
| `TABLES_MAX_RECORDS_PER_TABLE` | 100.000 | Số bản ghi trong một bảng. Vẫn được cập nhật bản ghi trong bảng đã đầy |
| `TABLES_MAX_RECORD_BYTES` | 1.000.000 | Giá trị đã tuần tự hóa của một bản ghi, tính bằng byte |
| `TABLES_MAX_STORAGE_BYTES_PER_ORGANIZATION` | 1.073.741.824 | Số byte payload JSONB PostgreSQL được lưu cho mỗi tổ chức, gồm bản ghi, lịch sử, biên nhận và outbox; chi phí vật lý của bảng/chỉ mục được tính riêng |

Mức trần tổng được kiểm tra bên trong savepoint của thao tác thay đổi, dưới khóa của tổ chức, trước khi commit. Thao tác ghi vượt giới hạn sẽ rollback bản ghi của nó và mọi bản sao được giữ lại, kể cả một hàng batch; các hàng batch còn lại được báo là bị từ chối. Phát lại biên nhận, thao tác ghi không thay đổi gì, đọc và xóa vẫn dùng được sau khi giới hạn bị hạ xuống. Việc lưu giữ giải phóng số byte mà nó gỡ bỏ.

Lời từ chối nêu hạn ngạch và mức trần của nó trong `details` (`{"quota": "records", "limit":
100000}`), không bao giờ nêu nội dung, và ghi một mục `table.quota_refused` vào
[nhật ký kiểm toán](governance.md) với cùng hai trường đó. Yêu cầu bị từ chối không ghi gì cả.
Thao tác ghi cũng bị giới hạn ở `RATE_LIMIT_TABLE_WRITES_PER_MINUTE` (300) cho mỗi thành viên
và tổ chức, trong console cũng như qua API; thành viên vượt giới hạn nhận 429 kèm
`Retry-After`. Xem [cấu hình](configuration.md#rate-limiting).

**Lịch sử giữ những gì.** Thao tác tạo giữ toàn bộ bản ghi trong `after`, và thao tác xóa giữ
toàn bộ bản ghi trong `before`; giới hạn bản ghi chặn kích thước của cả hai. Bản ghi có từ trước
khi có giới hạn, hoặc được ghi trước khi `TABLES_MAX_RECORD_BYTES` bị hạ xuống, vẫn có thể vượt
giới hạn - khi đó thao tác xóa giữ `before` dưới dạng `{"omitted": {"bytes": <its size>, "limit": <the limit>}}`
thay vì các giá trị, và vẫn thành công. Thao tác cập nhật chỉ giữ các ô đã thay đổi:
`before` chứa giá trị trước đó và `after` chứa giá trị mới, và cột vắng mặt ở một phía nghĩa là
ô đó trống ở phía đó. Vì vậy sửa một ô của một bản ghi lớn chỉ tốn đúng một ô, dù lặp lại bao
nhiêu lần.

**Lưu giữ.** [Lượt dọn dẹp lưu giữ](governance.md#retention) hằng ngày cũng gỡ dữ liệu bảng,
xóa cứng theo từng đợt, cho mọi tổ chức:

| Dữ liệu | Bị gỡ khi | Cài đặt |
|---|---|---|
| Biên nhận | Cũ hơn 24 giờ | `TABLES_RECEIPT_TTL_HOURS` |
| Hàng outbox | Đã phát hơn 3 ngày trước | `TABLES_OUTBOX_RETENTION_DAYS` |
| Hàng outbox chưa phát | Chưa từng được phát và đã 30 ngày: heartbeat của trình kích hoạt đã không chạy trong ngần ấy thời gian, và sẽ không có trình kích hoạt nào khởi chạy cho các bản ghi đó | `TABLES_OUTBOX_UNDISPATCHED_RETENTION_DAYS` |
| Lịch sử | Cũ hơn 365 ngày, với bản ghi đã xóa cũng như bản ghi còn tồn tại | `TABLES_HISTORY_RETENTION_DAYS` |

Lượt dọn dẹp ghi một mục kiểm toán cho mỗi tổ chức, nêu loại dữ liệu (`table_receipts`,
`table_outbox`, `table_history`) và số lượng. Đây là các cài đặt của bản triển khai, không phải
của từng tổ chức. Bản thân các bản ghi và bảng không bao giờ bị lượt dọn dẹp này gỡ bỏ.

`RATE_LIMIT_TABLE_WRITES_PER_MINUTE` là hạn mức *theo từng thành viên*, nên ngân sách của một lượt
cho mỗi loại trong ba loại dữ liệu tăng theo cả giá trị này lẫn số thành viên đang hoạt động của
tổ chức, có dư địa để phần tồn đọng từ trước được giảm dần chứ không chỉ giữ nguyên mức
- dù mọi thành viên cùng ghi hết tốc độ một lúc cũng không bao giờ vượt nhịp lượt dọn dẹp, tới một
mức trần rộng rãi về số thành viên mà lượt dọn dẹp của một tổ chức tự định cỡ theo. Xem
[cấu hình](configuration.md#virtual-tables-limits-and-retention) để biết các con số. Phần tồn đọng
vượt quá mức đó được xử lý dần qua nhiều lượt, giống như mọi loại dữ liệu khác.

## Ai được làm gì { #who-can-do-what }

| Quyền | Ai có |
|---|---|
| `tables:view` | Chủ sở hữu, quản trị viên, Builder và vận hành viên thấy mọi bảng; thành viên hoặc người xem thấy bảng của mình, bảng hiển thị cho cả tổ chức và bảng được chia sẻ |
| `tables:edit` | Chủ sở hữu và quản trị viên sửa mọi bảng; Builder sửa bảng của mình và bảng được chia sẻ; thành viên sửa bảng của mình |
| `tables:create` | Chủ sở hữu, quản trị viên, Builder, thành viên |

`tables:view` và `tables:edit` là quyền trên tài nguyên, nên [quyền được cấp](permissions.md)
trên một bảng chỉ mở rộng vai trò đối với bảng đó: người xem được cấp `edit` trên một bảng
sẽ sửa được bảng đó và không gì khác. Chia sẻ dùng cùng các route `/tables/{id}/sharing`
như các tài nguyên được chia sẻ khác. Bản ghi kế thừa quyền truy cập của bảng, và schema bắt buộc điều đó: một hàng bản ghi, lịch sử hoặc
outbox tham chiếu tới bảng của nó thông qua cả tổ chức, nên một hàng không thể trỏ tới bảng
của tenant khác.

Việc một bên gọi cụ thể có được sửa một bảng cụ thể hay không cũng được trả về trực tiếp:
`TableSummary.can_edit` và `TableRead.can_edit` được xác định phía server (phạm vi của vai
trò hoặc quyền được cấp tường minh) và gửi kèm mỗi lần đọc, giống như `Agent.can_run`
- nên một hàng trong danh mục hay một trang chi tiết không bao giờ phải đoán xem các nút sửa của
nó có bị từ chối hay không. `can_manage` và `can_delete` của chế độ xem đã lưu cũng theo cùng ý
tưởng đó, ở cấp thấp hơn một bậc (xem [Chế độ xem đã lưu](#saved-views)).

Bảng của tổ chức khác, và bảng mà bên gọi không truy cập được, đều trả về 404. Ngữ cảnh không
có chủ thể đã đăng nhập không truy cập được gì.

## Lỗi { #errors }

Mọi lời từ chối đều trả về `{"error": {"code", "message", "details"}}`, và `code` là thứ
client dùng để rẽ nhánh.

| Mã | Trạng thái | Ý nghĩa |
|---|---|---|
| `REVISION_CONFLICT` | 409 | Bản ghi đã thay đổi kể từ khi được đọc |
| `REVISION_REQUIRED` | 428 | Upsert một bản ghi đã tồn tại cần `expected_revision` |
| `SCHEMA_VERSION_CONFLICT` | 409 | Schema đã thay đổi kể từ khi được đọc |
| `SCHEMA_DEPENDENCY` | 409 | Có thứ phụ thuộc vào những gì thay đổi này gỡ bỏ |
| `TABLE_ARCHIVED` | 409 | Bảng từ chối thao tác ghi |
| `BAD_REQUEST` | 400 | Yêu cầu khôi phục nêu một bảng chưa được lưu trữ |
| `ALREADY_EXISTS` | 409 | Tên bảng, tên chế độ xem hoặc external id đã được dùng |
| `INVALID_RECORD` | 422 | Một giá trị không phù hợp với cột của nó; `details.fields` nêu từng giá trị |
| `ARCHIVED_COLUMN` | 422 | Một giá trị nhắc tới cột đã lưu trữ |
| `INVALID_QUERY` | 422 | Bộ lọc hoặc sắp xếp mà bảng không đáp ứng được |
| `INVALID_SCHEMA` | 422 | Thay đổi schema không nhất quán |
| `IDEMPOTENCY_KEY_REUSED` | 422 | Khóa đã được dùng cho một yêu cầu khác |
| `IDEMPOTENCY_RESULT_PURGED` | 409 | Một kết quả batch cũ đã bị xóa trong quá trình nâng cấp; khóa của nó vẫn ngăn thao tác ghi khác cho tới khi hết hạn |
| `QUOTA_EXCEEDED` | 402 | Thao tác ghi sẽ vượt một giới hạn lưu trữ; `details` nêu hạn ngạch (`tables`, `records`, `record_bytes`, `storage_bytes`) và mức trần của nó |
| `RATE_LIMIT_EXCEEDED` | 429 | Quá nhiều thao tác ghi bảng trong phút vừa qua; xem `Retry-After` |
| `VALIDATION_ERROR` | 422 | Bản thân yêu cầu bị sai định dạng: sai kiểu, trường không xác định, vượt giới hạn, hoặc có NUL, ký tự xuống dòng hay surrogate đơn lẻ trong id, khóa hoặc tên. Bị route từ chối trước khi service chạy |
| `AUTHORIZATION_ERROR` | 403 | Bên gọi thiếu quyền mà route tập hợp yêu cầu (`tables:view`, `tables:create`) |
| `CONCURRENT_CHANGE` | 409 | Upsert thua trong cuộc đua với việc xóa cùng bản ghi. Hãy thử lại |
| `NOT_FOUND` | 404 | Không có bảng hoặc bản ghi đó, hoặc bên gọi không được truy cập |

## Gọi service từ Python { #calling-the-service-from-python }

```python
service = VirtualTableService(db)
table = await service.create_table(
    ctx,
    TableCreate(
        name="Orders",
        columns=[
            ColumnInput(label="Customer", type="text"),
        ],
    ),
)
customer = str(table.columns[0].id)

written = await service.upsert_record(
    ctx,
    table.id,
    "ORD-1042",
    RecordUpsert(values={customer: "Acme"}),
    operation_key="import-2026-09-21-row-17",
)

# Send the revision back to change it; a stale one raises RevisionConflictError.
await service.upsert_record(
    ctx,
    table.id,
    "ORD-1042",
    RecordUpsert(values={customer: "Acme Ltd"}, expected_revision=written.record.revision),
)
```

Tổ chức luôn lấy từ `ctx`, không bao giờ từ một đối số. Service không bao giờ
commit: session của request làm việc đó, và worker sở hữu phạm vi session riêng của mình.

## Thêm một kiểu cột { #adding-a-column-type }

Một kiểu cột là một mục trong `COLUMN_TYPES` ở
`backend/app/services/virtual_tables/types.py`, với tên của nó trong `ColumnTypeName` ở
`backend/app/schemas/virtual_table.py`. Mục này nêu cách đọc ô ra khỏi bản ghi để so sánh và
sắp xếp (một `SqlKind`), các toán tử lọc mà nó nhận, nó có sắp xếp được hay không, và trình
kiểm tra hợp lệ mà mọi thao tác ghi và mọi toán hạng lọc đều phải đi qua. Trình kiểm tra trả về
giá trị dưới dạng được lưu hoặc ném `CellProblem` kèm thông điệp cho người đã ghi. Mọi bề mặt
đều gọi cùng một service, nên console, API, agent và quy trình đều chấp nhận kiểu mới cùng lúc,
và [trình kích hoạt](#triggers) lọc theo nó với cùng quy tắc.

Console cần kiểu đó trong `ColumnTypeName` ở `frontend/src/types/tables.ts`,
một trình sửa trong `record-cell-editor.tsx`, một lựa chọn trong hộp thoại schema và hộp thoại tạo
bảng, và nhãn của nó trong ba danh mục thông điệp. Kiểm thử thuộc về
`backend/tests/test_virtual_table_types.py` cho trình kiểm tra hợp lệ, và một integration
test ghi, lọc và sắp xếp một bản ghi thuộc kiểu mới.

Khi tạo bảng trống, cột bắt buộc không cần giá trị mặc định: mọi bản ghi mới phải cung cấp giá trị cho chúng. Thêm cột bắt buộc vào schema hiện có vẫn cần giá trị mặc định để bảo vệ các bản ghi hiện có.

## Tác vụ bền vững { #durable-tasks }

Một **agent** cũng có thể có bảng công việc dùng chung. Đối tượng truy cập của bảng theo quyền truy cập agent hiện tại; sửa công việc còn cần quyền sửa bảng và quyền chạy agent đó. Chủ sở hữu agent hoặc người sửa agent có thể quản lý bảng. Agent được giao một công việc riêng tư không làm công việc đó trở thành dùng chung. Qua AgenticOS MCP, dùng `create_task` hoặc `ensure_task_board`: bảng hiện có của phạm vi được dùng lại và bảng còn thiếu sẽ được tạo ở lần dùng đầu tiên. Chọn riêng tư cho các việc theo dõi cá nhân, dự án cho các sản phẩm bàn giao của dự án, và agent cho danh sách việc tồn đọng của agent khi được yêu cầu tường minh. Hãy hỏi khi phạm vi chưa rõ; không chia sẻ nội dung cá nhân một cách ngầm định.

Bạn có thể tạo công việc dự án từ một cuộc trò chuyện riêng tư bên ngoài dự án đó. Để trống cuộc trò chuyện làm việc: công việc sẽ mở cuộc trò chuyện riêng trong dự án, không liên kết bản ghi trò chuyện riêng tư của bạn. Liên kết tường minh một cuộc trò chuyện từ dự án khác sẽ bị từ chối.

**Bảng** (`/tables`) là nơi quản lý công việc. **Công việc nền**
(`/work`) hiển thị các cuộc trò chuyện nền đang chạy và lịch sử của chúng. Một công việc là một bản ghi Virtual Table, có liên kết tới cuộc trò chuyện làm việc và một mục
Hộp thư đến khi cần chú ý. Chỉnh sửa trong Bảng và Kanban dùng cùng revision với
API công việc; không có danh sách TODO nào được đồng bộ riêng.

Bảng công việc được tạo ở lần dùng đầu tiên cho một **người**, **dự án**, **phòng ban** hoặc
**tổ chức**, rồi được dùng lại. Dự án và Phòng ban có thao tác **Công việc**; Bảng
mở bảng công việc riêng tư của bạn. Bảng trống không được tạo trong lúc cài đặt hay cho
mỗi tư cách thành viên mới. Lần tạo đầu tiên cần `tables:create`. Bảng công việc của dự án
kế thừa quyền truy cập dự án hiện tại, bảng của phòng ban theo tư cách thành viên phòng ban hiện tại,
và bảng cá nhân vẫn riêng tư kể cả với một chủ sở hữu khác của tổ chức. Các kiểm tra này cũng
áp dụng qua các API bảng chung, liên kết và chế độ xem đã lưu. Các bảng công việc tùy chỉnh hiện có
và các preset theo dõi dự án không được tự động chuyển đổi.

Công việc có tiêu đề, **Ghi chú** dạng văn bản định dạng, trạng thái, **Người** và **Agent** được liên kết,
**Bước tiếp theo** (người hoặc agent), **Bắt đầu lúc** và **Hạn lúc**. Hãy giữ người phụ trách
trong lúc agent chuẩn bị công việc; bước tiếp theo trở về người đó để xem xét. Hạn lúc chỉ là thời hạn.

Khi bước tiếp theo thuộc về một người, Bắt đầu lúc lên lịch một lời nhắc trong
Hộp thư đến mà không gọi model. Khi bước tiếp theo thuộc về agent, Bắt đầu lúc lên lịch một lần
thực thi được ghim thông qua trình chạy tác vụ định kỳ thông thường; không có thời điểm bắt đầu nghĩa là ngay bây giờ.
Các nguồn đã được duyệt, quyền hiện hành, budget và phê duyệt của nó vẫn được áp dụng. Việc giao
việc không cấp quyền truy cập vào tài khoản của người khác. Công việc của agent trở về cuộc trò
chuyện làm việc được liên kết, hoặc một cuộc trò chuyện riêng tư mới, và chờ xem xét. Thất bại sẽ
khiến công việc bị chặn.

Các phát hiện trong Hộp thư đến của tác vụ định kỳ cũng giữ một công việc riêng tư cho mỗi mục nguồn.
Các revision nguồn mới dùng lại cùng công việc và cuộc trò chuyện. **Đánh dấu hoàn tất** đóng mục
Hộp thư đến của nó; giải quyết mục đó sẽ hoàn tất công việc. Xác nhận chỉ có nghĩa là đã xem. Hủy
hoặc xóa công việc sẽ rút lại các lời nhắc đang xếp hàng và dừng các công cụ agent tiếp theo;
hành động đã gửi tới provider bên ngoài thì không thể hoàn tác bằng việc hủy.
Soạn thư nháp không gửi thư đó: hãy cho phép gửi trong cuộc trò chuyện, và chỉ hoàn tất công việc
sau khi gửi thành công.

AgenticOS MCP cung cấp `list_task_boards`, `ensure_task_board`, `list_tasks`,
`get_task`, `create_task` và `update_task`. Thao tác tạo nhận một `external_id` ổn định
để loại trùng theo nguồn. Thao tác cập nhật cần `expected_revision`; chỉnh sửa dựa trên revision
cũ trả về 409. HTTP dùng `/tasks/boards`, `/tasks` và `/tasks/{id}` dưới `/api/v1`.
Các trường công việc cốt lõi và các lựa chọn trạng thái giữ nguyên định danh; hãy thêm cột tùy chỉnh
mà không đổi kiểu hay lưu trữ các trường đó. Các chế độ xem đã lưu Board, Planned, Agent tasks
và Waiting for review được cài đặt cùng bảng công việc. Danh sách kiểm tra `write_plan` của agent
chỉ nằm trong một lần chạy và không tạo ra cam kết được lên lịch.


Tư cách thành viên phòng ban cho phép đọc bảng công việc của phòng ban; thao tác ghi còn cần quyền sửa bảng hoặc quyền sửa được cấp tường minh. Nếu người xem xét được giao của một lời nhắc mất quyền truy cập, công việc sẽ bị chặn và người tạo nhận một mục trong Hộp thư đến để sắp xếp bàn giao. Các cuộc trò chuyện làm việc mới cho công việc dự án nằm trong dự án đó. Hạn ngạch bảng có thể ngăn việc tạo bản ghi công việc tùy chọn cho một phát hiện của tác vụ định kỳ, nhưng cuộc trò chuyện làm việc, mục Hộp thư đến và thông báo của nó vẫn được gửi.

Thao tác ghi vào bảng công việc của dự án cần quyền truy cập dự án và quyền sửa bảng hoặc quyền Sửa bảng được cấp tường minh. Gỡ một dự án, phòng ban hoặc chủ sở hữu riêng tư sẽ hủy công việc đang xếp hàng, giải quyết các mục công việc và xóa sạch bảng được quản lý, bản ghi, lịch sử và media của phạm vi đó trong cùng một transaction. Các phạm vi khác vẫn nguyên vẹn.

Thay đổi chính bảng công việc hẹp hơn so với làm việc trên nó. Đổi tên bảng, thay đổi
cột hoặc chế độ xem mặc định, và lưu trữ hoặc khôi phục bảng cần `tables:edit` ở phạm vi `ALL`
(chủ sở hữu hoặc quản trị viên) hoặc người đứng đầu phạm vi của bảng: trưởng phòng ban, chủ sở hữu
dự án, người sở hữu bảng riêng tư. Những người khác trong đối tượng của bảng vẫn thêm và sửa
công việc; `can_manage` của bảng cho biết bên gọi được làm điều nào trong hai điều đó, và console
chỉ hiển thị các nút điều khiển riêng của bảng khi giá trị này là true. Một
lần thử khi không có quyền này sẽ bị từ chối với `AUTHORIZATION_ERROR` (403).

## Chế độ xem mặc định { #default-view }

Người sửa có thể chọn **Đặt làm mặc định** trong **Cài đặt chế độ xem**. Bố cục,
bộ lọc và cách nhóm hiện tại được lưu thành một chế độ xem dùng chung, rồi được mở mỗi khi có người
truy cập bảng mà không có ghi đè `view` hoặc `viewId` tường minh trên URL. Bảng công việc
mới bắt đầu ở chế độ Kanban. Chế độ xem mặc định của bảng phải thuộc về bảng đó và được chia sẻ;
nó không thể chuyển thành riêng tư cho tới khi chọn một chế độ xem mặc định khác. Xóa nó sẽ đặt lại
bảng về bố cục cơ bản. API dùng `PATCH /tables/{id}` với
`default_view_id`, hoặc null để xóa. Ghi chú là tài liệu Markdown với
cùng trình soạn thảo văn bản định dạng và chế độ xem trước như các ô tài liệu khác.


**Nhóm theo** tự động lưu khi người sửa chọn một cột. Nó cập nhật một chế độ xem Kanban đã lưu mà người đó quản lý được; nếu không có, nó tạo một chế độ xem riêng tư và chọn chế độ xem đó. Lưu bị từ chối sẽ giữ cách nhóm trước đó. Người đọc có thể tạm thời thay đổi cách nhóm. **Đặt làm mặc định** trong **Cài đặt chế độ xem** lưu định dạng hiện tại cho mọi người; bảng thông thường bắt đầu ở chế độ Bảng cho tới khi người sửa chọn chế độ xem mặc định khác.

Không thể xóa một agent khi vẫn còn công việc được quản lý phụ thuộc vào lần thực thi đã lên lịch của nó. Hãy giao lại, hoàn tất hoặc hủy các công việc đó trước; xóa agent không được âm thầm bỏ đi công việc của nó.

Khôi phục một bảng công việc được quản lý đã lưu trữ sẽ xếp lại hàng các lời nhắc đã lên kế hoạch cho người, kể cả lời nhắc có thời điểm đã trôi qua trong lúc bảng bị lưu trữ. Việc gửi vẫn kiểm tra lại quyền truy cập hiện tại của người tạo ban đầu và người nhận; khôi phục bảng không cho phép công việc mới của agent. Bảng đã lưu trữ cũng không nhận thao tác ghi nào từ các công việc của nó: một mục được giải quyết trong Hộp thư đến trong lúc đó để nguyên công việc, và khôi phục bảng khi ấy sẽ chuyển công việc sang hoàn tất hoặc đã hủy. Mở lại một mục mà bảng chứa công việc của nó đã bị lưu trữ sẽ bị từ chối với `TABLE_ARCHIVED`.


Thành viên có quyền tạo bảng sẽ nhận bảng công việc riêng tư còn thiếu của mình ở lần đầu truy cập **Bảng**. Bảng hiện có được dùng lại; mở trang không tạo danh sách việc tồn đọng của tổ chức hay của agent. Dự án có **Bảng công việc** để tạo hoặc mở bảng của dự án. Không có quyền tạo, các bảng hiện có mà bạn truy cập được vẫn dùng được và ứng dụng không thử tạo một bảng sẽ bị từ chối.

Hộp thư đến hiển thị một công việc khi có người cần hành động hoặc xem xét kết quả của nó; đây không phải là kho công việc thứ hai. Mục theo dõi, trình kích hoạt thư và tác vụ định kỳ có thể tạo các mục Hộp thư đến mà không tạo bản ghi công việc. Hãy tạo công việc cho một cam kết cụ thể cần được theo đến cùng, không phải cho mọi sự kiện đến. Một quy ước bảng đã thống nhất có thể được ghi nhớ cùng id bảng đã xác minh; trạng thái công việc thực tế vẫn nằm trong bảng.
