---
source_sha: "9d709767d4eb"
---

# Ứng dụng { #artifacts }

Một **ứng dụng** là một trang do agent xuất bản: một báo cáo, một dashboard nhỏ,
một bản tóm tắt một trang mà ai đó mở trong trình duyệt. Trang có một đường liên
kết giữ nguyên khi agent xuất bản lại, nên "thứ Hai hằng tuần, xuất bản số liệu của
tuần lên trang này" là một liên kết mọi người lưu dấu trang, chứ không phải một liên
kết mới mỗi tuần.

Ứng dụng không phải là tệp. Biểu đồ, tệp PDF được tạo ra và tệp trong workspace đã
có chỗ của chúng trong cuộc trò chuyện và trong [workspace](sandbox.md). Ứng dụng là
thứ được *phục vụ*: nó có chủ sở hữu, phạm vi hiển thị và quyền được cấp giống như
một agent hay một skill, và có thể được cấp một liên kết công khai cho người không
có tài khoản.

## Ghi nguồn trên trang chia sẻ { #shared-page-attribution }

Theo mặc định, trình xem ứng dụng công khai hiển thị một huy hiệu nổi có logo AgenticOS và liên kết GitHub. Trang cuộc trò chuyện được chia sẻ hiển thị cùng huy hiệu đó bên dưới cuộc trò chuyện. Chủ sở hữu hoặc Quản trị viên có thể ẩn phần chân trang này cho toàn bộ tổ chức trong **Cài đặt tổ chức → Budget và quyền truy cập → AgenticOS trên trang chia sẻ**. Lần tải trang tiếp theo sẽ dùng cài đặt hiện hành. Ứng dụng có mật khẩu chỉ hiển thị chân trang sau khi mở khóa. Chân trang thuộc về trình xem; tệp tải xuống và nội dung ứng dụng được nhúng không bị sửa đổi.

## Giao diện ứng dụng { #app-appearance }

Trình xem ứng dụng khi đã đăng nhập và liên kết công khai của nó có các nút **sáng**
và **tối** độc lập với nhau. Ứng dụng mở với tùy chọn sáng, bất kể chủ đề của console
hay của hệ điều hành. Chuyển đổi chỉ thay đổi tùy chọn `prefers-color-scheme` của
trang được nhúng: nó không tải lại ứng dụng và không viết lại HTML, CSS hay các phiên
bản đã lưu. Ứng dụng dùng màu cố định giữ nguyên màu đó; ứng dụng hỗ trợ cả hai chế
độ có thể phản hồi theo tùy chọn đã chọn.

Độ tương phản vẫn do trang tự đảm nhận. Trong bộ style trang đi kèm, `--ao-muted` là
màu nền; chữ phụ dùng `--ao-muted-fg` hoặc class `.ao-muted`. Dùng token màu nền cho
chữ có thể khiến chữ không đọc được ở cả hai chế độ.

## Xuất bản một ứng dụng { #publishing-one }

Bật capability **Ứng dụng** cho agent. Nó thêm năm công cụ:
`publish_artifact`, được model gọi khi kết quả là thứ một người nên mở ra thay vì
đọc một lần trong cuộc trò chuyện; `read_artifact`, đọc lại một trang đã xuất bản;
`list_artifacts`, liệt kê tên các trang mà một run được phép mở; và
`preview_artifact`, vẽ một trang và cho biết trang đó có lỗi gì.

Trang đến từ một trong ba nguồn:

- **Một tệp trong workspace của agent**, có đuôi `.html` hoặc `.md`. Đây là trường
  hợp thường gặp với agent có capability [Sandbox](reference/capabilities.md#files-shell):
  agent ghi `report.html`, chạy bất cứ thứ gì dựng nên nó, rồi xuất bản tệp. Nội
  dung được đọc qua backend workspace của chính run đó, nên cách này hoạt động trên
  mọi backend sandbox.
- **Trang được truyền trực tiếp**, cho agent không có workspace hoặc cho trang ngắn.
- **Các chỉnh sửa trên trang đã xuất bản** dưới tên đó - xem bên dưới.

Cuộc trò chuyện hiển thị một thẻ cho trang đã xuất bản. Thẻ liên kết tới phiên bản
mà *chính* run này đã xuất bản, nên đọc lại cuộc trò chuyện về sau vẫn thấy đúng
thứ đã được xuất bản trong đó, không phải thứ trang đang hiển thị hôm nay.

### Thay đổi một phần của trang { #changing-part-of-a-page }

Sửa một từ không nên tốn chi phí cả trang. Agent gọi `read_artifact` với tên trang,
công cụ này trả về phiên bản hiện tại đúng như khi được viết, rồi gọi
`publish_artifact` với cùng tên và `edits`: các phép thay thế chính xác, áp dụng
theo thứ tự. Mỗi phép phải khớp đúng một vị trí trong trang; không khớp hoặc khớp
mơ hồ sẽ được gửi lại cho model để sửa. Kết quả là một phiên bản mới như mọi phiên
bản khác.

Các chỉnh sửa mang theo phiên bản mà chúng được thực hiện trên đó. Nếu một run khác
đã xuất bản xen giữa, không có gì được ghi và model được yêu cầu đọc lại trang, nhờ
vậy bản sao đã sửa của một trang cũ không bao giờ thay thế trang mới hơn. Việc đọc
tuân theo cùng quy tắc như mở trang trong console: người mà run hành động thay mặt
phải được phép mở trang. Trang dài hơn 100.000 ký tự được trả về bị cắt, và có ghi
rõ điều đó; một chỉnh sửa vẫn có thể nhắm tới văn bản nằm sau chỗ cắt.

### Tìm lại một trang { #finding-a-page-again }

Mỗi tin nhắn là một run mới, và một run chỉ thấy các lượt trước dưới dạng văn bản,
nên model không giữ được các tên mà nó đã dùng để xuất bản. `list_artifacts` liệt kê
các trang của agent trong môi trường của run, mới nhất trước và tối đa 50: mỗi trang
có tên, tiêu đề, phiên bản hiện tại, định dạng, các liên kết dữ liệu trực tiếp, phạm
vi hiển thị, liên kết công khai có bật hay không, thời điểm xuất bản, liên kết
console, và `may_edit` - việc xuất bản dưới tên đó từ run này sẽ cập nhật trang hay
bị từ chối. Model kiểm tra danh sách này trước khi chọn tên mới.

Danh sách được đọc với tư cách người mà run phục vụ, theo quy tắc của console: các
trang của chính họ, của tổ chức và các trang được chia sẻ với họ, hoặc mọi trang đối
với vai trò được thấy mọi trang. Trong trò chuyện nhóm, kênh chỉ thấy các trang dùng
chung toàn tổ chức: không bao giờ thấy trang riêng tư hay trang nhóm của người nói,
cũng không thấy trang chỉ chia sẻ riêng với người nói. Một bề mặt không có ai đăng
nhập, chẳng hạn widget công khai, không liệt kê gì cả.

## Dữ liệu trực tiếp { #live-data }

Một trang có thể hiển thị các bản ghi từ [Bảng ảo](virtual-tables.md) luôn được cập
nhật, thay vì bản sao có lúc xuất bản. Agent truyền `bindings` cho
`publish_artifact`: mỗi binding là một tên và một **truy vấn trang** - một bảng, các
trường mà trang đọc từ bảng đó, và tùy chọn bộ lọc, cách sắp xếp và giới hạn. Trang
gọi `agenticos.onData(render)`, và `render(data)` chạy với dữ liệu đầu tiên rồi chạy
lại sau mỗi lần làm mới. `agenticos.data` là một Promise của dữ liệu đầu tiên.

```js
agenticos.onData((data) => {
  // data.tickets = { status, records, fields, count, truncated, limit }
});
```

Mỗi binding đến dưới dạng `status` (`ok` hoặc `unavailable`), `records`
(`{id, <field>: value}`), `fields` (nhãn, kiểu, tùy chọn và trạng thái của từng
trường), `count`, `truncated` và `limit`. Trang không nhận được phản hồi trong vòng
10 giây sẽ thấy mọi binding là `unavailable`; một listener được thêm sau thời điểm
đó sẽ hỏi thêm một lần nữa.

**Mọi người mở một trang trực tiếp đều đọc cùng những bản ghi như nhau**, bất kể
quyền truy cập riêng của họ vào các bảng. Truy vấn được đọc bằng quyền của
[chủ sở hữu](#who-owns-a-page) trang, và chỉ sau khi chủ sở hữu đồng ý chia sẻ
([chấp thuận](#consent-the-owner-decides-who-reads-the-data)). Vì vậy một trang chỉ
dành cho dữ liệu mà mọi người mở được trang đều được phép xem. Các bản ghi được đọc
khi có người xem trang, và không bao giờ được lưu trong trang.

### Binding cố định những gì { #what-a-binding-freezes }

Truy vấn trang không phải là liên kết tới một chế độ xem đã lưu. Agent nêu một
`table`, hoặc một [chế độ xem đã lưu](virtual-tables.md#saved-views) theo id hoặc
tên chính xác, và nền tảng **sao chép** bộ lọc và cách sắp xếp của chế độ xem vào
trang khi xuất bản. Sửa hoặc xóa chế độ xem sau đó không thay đổi gì trên trang.

| Trong binding | Ý nghĩa |
|---|---|
| `table` hoặc `view` | Bảng cần đọc, hoặc một chế độ xem có bộ lọc và cách sắp xếp được sao chép. Không dùng cả hai |
| `fields` | Mỗi tên mà trang đọc, ánh xạ tới một cột theo id hoặc nhãn |
| `filters` | `{column, op, value}`, tất cả đều phải thỏa; được cộng thêm vào bộ lọc của chế độ xem |
| `sort` | `{by, direction}`; thay thế cách sắp xếp của chế độ xem |
| `limit` | Tối đa 1.000, cũng là giá trị mặc định; thay thế giới hạn của chế độ xem |

`visible_columns` và `group_by` của chế độ xem bị bỏ qua: `fields` của binding quyết
định các cột. Bộ lọc có thể nêu một cột mà trang không đọc, và chủ sở hữu được báo
đó là cột nào. Truy vấn trang không có tìm kiếm văn bản tự do, nên chế độ xem có tìm
kiếm **không thể được gắn binding**; việc xuất bản bị từ chối và nêu tên chế độ xem
đó. Chế độ xem có bộ lọc nêu một cột không còn tồn tại cũng bị từ chối theo cách
tương tự.

Công thức, tra cứu, tổng hợp (rollup) và nhãn liên kết đều được phép. Chúng đọc
nhiều hơn cột mà trang nêu, nên truy vấn ghi lại mọi thứ nó chạm tới: các cột đầu
vào của công thức, liên kết và đích của tra cứu hoặc tổng hợp, từng bảng được liên
kết, và cột mà mỗi bảng được liên kết dùng làm nhãn cho bản ghi. Spec của agent phải
cấp quyền đọc trên bảng, và người đứng sau run phải đọc được mọi bảng mà truy vấn
chạm tới, vì không ai có thể gắn binding thứ mình không đọc được.

Kết quả xuất bản mô tả từng truy vấn bằng lời - bảng, bộ lọc, thứ tự, giới hạn, và
từng trường cùng thứ nó đọc (`Status (single_select)`, `Pay band:
formula over Salary, Level`). Đó là văn bản mà chủ sở hữu đồng ý, nên agent kiểm tra
xem nó có đúng ý mình không. Binding được giữ nguyên không đổi sẽ ghi `kept`.

Tên binding gồm chữ cái thường, chữ số và `_`. Tên trường có thể viết đúng như nhãn
của cột: các từ gồm chữ cái viết hoa hay thường đều được, chữ số và `_`, cách nhau
bởi một dấu cách, chẳng hạn `Status` hoặc `Created At`. Cả hai đều tối đa 64 ký tự,
và `__proto__`, `constructor` và `prototype` được dành riêng cho cả hai (thêm `id`,
đối với tên trường). Một trang có tối đa 5 binding, và một binding tối đa 50 trường.

Phiên bản 3 của [bộ công cụ trang](#the-library-set) vẽ binding thay cho agent:
`AO.records("#tickets", data.tickets)` bên trong `agenticos.onData` hiển thị các bản
ghi thành một bảng với tiêu đề lấy từ nhãn của các trường, số và ngày căn phải, lựa
chọn hiển thị dạng huy hiệu và mọi giá trị được ghi dưới dạng văn bản. Trước khi có
dữ liệu, nó hiển thị một dòng đang tải, và binding `unavailable` hoặc rỗng và danh
sách bị cắt đều có thông báo riêng. `AO.onData` trong phiên bản 3 là cùng một lời gọi
với `agenticos.onData`. Trang có binding mà script không bao giờ yêu cầu dữ liệu vẫn
được xuất bản, kèm một [cảnh báo](#the-page-contract-and-the-publish-warnings).

### Nhật ký của quy trình làm dữ liệu trực tiếp { #a-workflows-log }

Binding cũng có thể đọc nhật ký của một [quy trình](workflows.md) - các dòng mà Quick
Log của các bước đã ghi - để dựng dashboard trên một trang luôn được cập nhật. Đặt
cho binding `"kind": "workflow_log"` (binding không có `kind` sẽ đọc một bảng, như
mọi binding đã xuất bản trước đây). Đây là loại truy vấn trang thứ hai và tuân theo
cùng quy tắc: được phân giải khi trang được xuất bản, được cố định, được đọc bằng
quyền của [chủ sở hữu](#who-owns-a-page) trang và chỉ sau khi có
[chấp thuận](#consent-the-owner-decides-who-reads-the-data).

| Trong binding | Ý nghĩa |
|---|---|
| `workflow` | Id hoặc tên chính xác của quy trình. Quy trình phải là một quy trình mà capability Workflows của agent gắn, như với một [hành động](#actions), và người đứng sau run phải xem được nó - chủ sở hữu trang cũng vậy khi lần xuất bản thay đổi binding |
| `step` | Tùy chọn: chỉ các dòng của bước này, theo id của bước, nhãn của bước, hoặc - với bước không có nhãn - tên loại của bước, chẳng hạn `Send email`, khi không gây nhầm lẫn. Bước phải có trong phiên bản đang chạy hoặc bản nháp. Bước không có Quick Log vẫn được phép, và kết quả xuất bản ghi chú rằng nó sẽ không đọc được dòng nào |
| `outcomes` | Tùy chọn: chỉ các dòng đi ra qua một trong số này - một cổng, hoặc `error`. Khớp bất kỳ cái nào cũng được, và một dòng đi ra qua nhiều cổng, lưu dạng `a, b`, được tính cho từng cổng |
| `run` | Tùy chọn: một id run, hoặc 4 ký tự đầu trở lên của nó |
| `include_test` | Gồm cả các dòng do run thử nghiệm ghi. Mặc định tắt |
| `lines` | Phục vụ N dòng mới nhất, mới nhất trước. Tối đa 500 trong một binding; route của chính nhật ký phân trang 100 dòng mỗi lần |
| `per_day` với `days` và `tz` | Thay vào đó, phục vụ số dòng theo ngày và theo kết quả: `days` là 7, 30 hoặc 90, tính cả hôm nay, và `tz` là một tên IANA (mặc định UTC) dùng để tính ngày |

Dùng `lines` hoặc `per_day`, không dùng cả hai. Đây là các bộ lọc và giới hạn của
`GET /workflows/{id}/logs` và `GET /workflows/{id}/logs/summary`, được phục vụ bởi
cùng một đoạn mã. Quy trình và bước được phân giải thành id khi trang được xuất bản và
được lưu cùng bộ lọc: đổi tên quy trình hay bước sau đó không thay đổi gì trên trang.
Một quy trình không xác định, một quy trình agent không gắn hoặc người đó không xem
được (tất cả đều được báo theo cùng một cách, để lời từ chối không bao giờ xác nhận
nó tồn tại), một bước không xác định, một bộ lọc không hợp lệ hoặc một giới hạn vượt
quá 500 đều khiến việc xuất bản bị từ chối, và thông báo nói rõ là cái nào.

Trang nhận dữ liệu qua cùng lời gọi `agenticos.onData`. Với `lines`, binding đến
dưới dạng `status`, `records` (mỗi bản ghi `{id, created_at, step, outcome, status, message, run_id}`), `count`, `truncated` và `limit`, bị cắt theo giới hạn bản ghi và byte của trang giống như
bảng. Với `per_day`, binding đến dưới dạng `status`, `days` (mọi ngày trong khoảng
thời gian, cũ nhất trước, mỗi ngày `{day, counts: {outcome: n}}`), `total`,
`window_days` và `tz`, không có giới hạn bản ghi.

```js
agenticos.onData((data) => {
  const week = data.errors_per_day;
  if (week.status !== "ok") return;
  AO.chart("#errors", {
    type: "bar",
    data: {
      labels: week.days.map((d) => d.day),
      datasets: [{ label: "Errors", data: week.days.map((d) => d.counts.error ?? 0) }],
    },
  });
});
```

được xuất bản với `bindings: {"errors_per_day": {"kind": "workflow_log", "workflow": "Order intake", "outcomes": ["error"], "per_day": true, "days": 30, "tz": "Europe/Warsaw"}}`.

Kết quả xuất bản và sự chấp thuận của chủ sở hữu nói điều đó bằng lời: quy trình nào,
bộ lọc nào, và phục vụ N dòng mới nhất hay số đếm theo ngày trong D ngày.

Mọi
thay đổi đối với binding nhật ký - quy trình, bước, kết quả, run, dòng thử nghiệm,
lines hay per-day, giới hạn, số ngày hay múi giờ - đều thay đổi truy vấn của trang,
nên cần chủ sở hữu chấp thuận lại, và một [lần duyệt thay đổi dữ liệu](#consent-the-owner-decides-who-reads-the-data)
đánh dấu nó là hiển thị nhiều hơn.

Nhật ký không có cột, nên không thể bị lệch; thay vào đó binding sẽ là
`unavailable` khi chủ sở hữu không còn xem được quy trình (`creator_lost_access`) hoặc
bước không còn trong quy trình (`source_changed`, nêu `step`). Có hai giới hạn khác
với bảng: trang đọc nhật ký **không thể có liên kết công khai**: xuất bản binding
nhật ký bị từ chối khi liên kết đang bật, liên kết không thể được bật hoặc ghim vào
phiên bản đọc nhật ký, và phiên bản như vậy không thể được khôi phục khi liên kết
đang bật. Binding nhật ký không bao giờ được phục vụ trên trang công khai.

Các vai trò đọc được mọi bảng chỉ đọc nhật ký của trang mà không cần chấp thuận khi
họ xem được mọi quy trình, điều mà mọi vai trò tích hợp sẵn đọc được mọi bảng đều có;
vai trò nào không có thì phải chờ chủ sở hữu chấp thuận giống như người chỉnh sửa.

### Ai thấy gì { #who-sees-what }

Người xem được phục vụ phiên bản nào, và dữ liệu của phiên bản đó có được đọc cho họ
hay không, tùy thuộc vào họ là ai.

| Người xem | Được phục vụ | Dữ liệu |
|---|---|---|
| Chủ sở hữu trang | Phiên bản mới nhất | Luôn luôn |
| Chủ sở hữu, Quản trị viên, Builder và Vận hành viên, kể cả khi chỉ có quyền xem | Phiên bản mới nhất | Luôn luôn, đối với các vai trò đọc được mọi bảng (`tables:view` ở mức ALL) |
| Bất kỳ ai khác sửa được trang | Phiên bản mới nhất, để agent của người chỉnh sửa tiếp tục sửa đúng bản hiện hành | Trong khi sự chấp thuận của chủ sở hữu cho phiên bản đó còn hiệu lực |
| Mọi người khác mở được trang (**người xem chung**) | Phiên bản mới nhất từng được chấp thuận, hoặc không đọc dữ liệu | Trong khi sự chấp thuận của chủ sở hữu cho phiên bản đó còn hiệu lực |

Người xem chung không bao giờ được phục vụ một phiên bản mà không ai đồng ý chia sẻ.
Khi sự chấp thuận đối với dữ liệu không còn hiệu lực - một người chỉnh sửa đã rút
lại, hoặc chủ sở hữu đã thay đổi - người xem chung vẫn nhận được **toàn bộ trang** đó,
và mọi binding đến dưới dạng `unavailable` với lý do `awaiting_consent`; trang ghi
"Dữ liệu sẽ hiện sau khi chủ trang xác nhận." Khi không có phiên bản nào được chấp
thuận hoặc không đọc dữ liệu, người xem chung chỉ thấy "Trang này chưa khả dụng" và
không gì khác.

Binding cũng là `unavailable` khi thứ nó đọc đã thay đổi kể từ khi trang được xuất
bản. Lý do chỉ được báo cho người sửa được trang; người đọc chỉ thấy có bao nhiêu
nguồn không khả dụng.

| Lý do | Chuyện gì đã xảy ra |
|---|---|
| `creator_gone` | Chủ sở hữu trang không còn là thành viên đang hoạt động |
| `creator_lost_access` | Chủ sở hữu không còn đọc được một bảng mà truy vấn chạm tới, hoặc không còn xem được quy trình mà nó đọc nhật ký |
| `source_changed` | Bước của binding nhật ký quy trình không còn trong quy trình (có nêu `step`), hoặc ý nghĩa của một cột đã thay đổi (kiểu, công thức, đích liên kết hoặc tra cứu, phép tổng hợp, một tùy chọn bị lưu trữ hoặc được khôi phục), hoặc một cột hay bảng đã bị lưu trữ, hoặc một bảng được liên kết giờ dùng cột khác làm nhãn cho bản ghi. Nhãn hiện tại của cột được nêu |
| `awaiting_consent` | Chủ sở hữu chưa xác nhận chia sẻ dữ liệu của phiên bản này, hoặc đã bị rút lại |
| `public_link` | Một binding nhật ký quy trình được yêu cầu trên trang công khai, nơi không bao giờ phục vụ loại này |

Một binding chuyển sang `unavailable` không ảnh hưởng tới các binding khác. Trang
không bao giờ chặn việc thay đổi bảng: không gì ngăn một cột bị thay đổi, và binding
ngừng phục vụ cho đến khi agent xuất bản lại trang, lúc đó truy vấn được phân giải
theo bảng như hiện tại. Đổi tên một cột không thay đổi binding; trang tiếp tục đọc
cột theo tên mà agent đã đặt. Thêm một tùy chọn cho trường chọn, hay đổi nhãn một
tùy chọn, cũng vậy.

### Chấp thuận: chủ sở hữu quyết định ai đọc dữ liệu { #consent-the-owner-decides-who-reads-the-data }

Dữ liệu của trang được đọc bằng quyền của chủ sở hữu, nên chủ sở hữu quyết định còn
ai khác được đọc, theo từng phiên bản. Quyết định đó là **chấp thuận**: chủ sở hữu
xem lại các truy vấn trang bằng lời - bảng, bộ lọc, thứ tự, giới hạn và các trường
của từng truy vấn, mọi bảng được liên kết mà nó chạm tới, và ai sẽ đọc nó - rồi xác
nhận.

Phần xem lại nêu rõ ai sẽ thấy trang: các vai trò thấy mọi trang (Chủ sở hữu, Quản
trị viên, Builder và Vận hành viên), phạm vi hiển thị của trang, những người được
chia sẻ và các phòng ban, gồm cả thành viên sau này. Chủ sở hữu chỉ có thể xác nhận
những gì chính họ đọc được.

Dữ liệu của một phiên bản ở một trong các trạng thái sau:

| Trạng thái | Ý nghĩa |
|---|---|
| `not_needed` | Phiên bản không có binding |
| `pending` | Chưa ai xác nhận. Người xem chung giữ phiên bản họ đang có |
| `consented` | Chủ sở hữu đã xác nhận, hoặc được chấp thuận tự động |
| `declined` | Yêu cầu xác nhận đã bị từ chối |
| `withdrawn` | Sự chấp thuận không còn hiệu lực: một người chỉnh sửa đã rút lại, hoặc người chấp thuận không còn là chủ sở hữu trang |

Một phiên bản mới được chấp thuận **tự động** khi các truy vấn trang của nó - và mọi
thứ chúng chạm tới - đúng là những truy vấn chủ sở hữu đã chấp thuận. Nếu không, nó
ở trạng thái `pending`: kể cả phiên bản đầu tiên có binding, trừ khi chủ sở hữu bật
[tự động chấp thuận](#auto-consent).

Chủ sở hữu, và chỉ chủ sở hữu với tư cách chính mình, xác nhận trong trình xem. Khi
phiên bản mới nhất đang chờ, dải thông tin dưới tiêu đề trang ghi rõ điều đó, kèm nút
**Xác nhận dữ liệu**: nút này mở ra nội dung phiên bản chia sẻ và chia sẻ với ai, và
lời xác nhận mang theo dấu vân tay của đúng những gì đã được hiển thị. Nếu trang được
xuất bản lại xen giữa, hoặc truy vấn đã thay đổi, lời xác nhận bị từ chối và chủ sở
hữu phải xem lại. Việc xác nhận cũng kiểm tra rằng chủ sở hữu vẫn đọc được mọi bảng
mà truy vấn chạm tới.

Chủ sở hữu hoặc Quản trị viên của tổ chức có thể xác nhận thay chủ trang. Việc này
được ghi nhật ký kiểm toán là do họ chấp thuận thay cho chủ trang, và dữ liệu vẫn
được đọc bằng quyền của chủ trang. Người có quyền `edit` thì không thể: quyền sửa
trang không phải là thẩm quyền đối với việc trang đọc dữ liệu của ai.

**Rút lại** sẽ thu hồi sự chấp thuận. Bất kỳ ai sửa được trang, với tư cách chính
mình, dùng **Ngừng chia sẻ dữ liệu** trong menu của trình xem. Mọi sự chấp thuận đã
cho đến lúc đó đều mất hiệu lực, không chỉ bản mới nhất, và tự động chấp thuận bị
tắt. Mọi quyền `edit_data` trên trang cũng hạ xuống `edit`, để lần xuất bản lại tiếp
theo của người chỉnh sửa dữ liệu phải chờ chủ sở hữu thay vì hoàn tác việc rút lại.
Người xem chung giữ trang nhưng mất dữ liệu cho đến khi chủ sở hữu xác nhận lại. Rút
lại chỉ thu hẹp phạm vi người đọc, vì thế mọi người chỉnh sửa đều được làm.

Khi chủ sở hữu rời tổ chức, các sự chấp thuận của họ hết hiệu lực cùng với tư cách
thành viên. Chủ sở hữu bị gỡ rồi được mời lại sẽ bắt đầu lại từ đầu. Chủ sở hữu bị vô
hiệu hóa rồi được kích hoạt lại sẽ khôi phục các sự chấp thuận của mình: kích hoạt
lại là hành động trên toàn tài khoản, trong mọi tổ chức mà tài khoản thuộc về.

#### Xuất bản lại { #republishing }

Khi một người chỉnh sửa khác chủ sở hữu xuất bản một phiên bản đọc dữ liệu khác, phiên
bản đó ở trạng thái `pending` và nền tảng tạo một **yêu cầu phiên bản** gửi chủ sở
hữu - xem [Yêu cầu chia sẻ](#share-requests). Cho đến khi chủ sở hữu quyết định,
người xem chung vẫn thấy phiên bản trước đó. Kết quả xuất bản ghi "The audience
still sees v2 until Alex confirms this version's data in the console." (kèm tên chủ
sở hữu, hoặc "the page's owner").

Một run không có người đứng sau chỉ có thể xuất bản lại trang có binding khi không
thay đổi gì - cùng nội dung byte và cùng truy vấn, việc này không cần người nào và
không cần chấp thuận. Nó không thể tráo đoạn mã nhận các bản ghi của chủ sở hữu. Lần
xuất bản của người chỉnh sửa bị từ chối khi chủ sở hữu trang không đọc được một bảng
mà truy vấn chạm tới.

#### Tự động chấp thuận { #auto-consent }

Chủ sở hữu có thể bật **Tự động chia sẻ phiên bản mới** cho một trang. Mặc định tắt
và chỉ chủ sở hữu, với tư cách chính mình, mới bật được, không bao giờ là agent. Nó
hỏi trước: "Mọi thay đổi dữ liệu do run của bạn thực hiện trên trang này, kể cả bảng
và cột mới, sẽ đến với tất cả những ai mở được trang mà không hỏi bạn. Bao gồm cả run
qua API." Mục nhật ký kiểm toán ghi lại đúng văn bản đã xác nhận.

Nó chỉ áp dụng cho các lần xuất bản lại của chính chủ sở hữu. Lần xuất bản lại của
người chỉnh sửa vẫn phải chờ. Các lần tự động chấp thuận được ghi là tự động, và khi
một lần hiển thị nhiều hơn phiên bản được phục vụ trước đó, dải thông tin của chủ sở
hữu sẽ liệt kê: "v4 đã được chia sẻ tự động và hiển thị thêm dữ liệu: +Deals,
+Salary". Chủ sở hữu, hoặc Chủ sở hữu hay Quản trị viên của tổ chức, tắt được tính
năng này, và việc rút lại hoặc giao trang cho người khác cũng tắt nó.

Nó không bao giờ áp dụng cho run bắt đầu trong lúc một quản trị viên đang mạo danh chủ
sở hữu, dù run đó xuất bản muộn đến đâu: một run nền, một bước quy trình hay một run
được tiếp tục sau phê duyệt đều mang theo dấu hiệu đó, và điều tương tự áp dụng cho
quyền người chỉnh sửa dữ liệu (bên dưới). Xuất bản lại các truy vấn mà chủ sở hữu đã
xác nhận thì vẫn được chấp thuận.

#### Người chỉnh sửa dữ liệu { #data-editors }

Hộp thoại chia sẻ có một mức quyền cao hơn `edit`: **Được sửa, gồm cả dữ liệu**
(`edit_data`), chỉ dành cho trang. Đây là sự chấp thuận thường trực cho các lần xuất
bản lại của người đó, kể cả thay đổi truy vấn. Chỉ chủ sở hữu, hoặc Chủ sở hữu hay
Quản trị viên của tổ chức, với tư cách chính mình, mới cấp được quyền này, sau một hộp
thoại: "Alex có thể thay đổi dữ liệu mà mọi người thấy trên trang này, kể cả bảng và
cột mới, mà không hỏi bạn. Điều này cũng áp dụng cho các run qua API của họ." Với một
phòng ban, hộp thoại ghi "Bất kỳ ai trong Sales, hiện tại hay sau này, có thể thay
đổi ...". Việc cấp quyền được ghi nhật ký kiểm toán cùng văn bản đã xác nhận.

Lần xuất bản lại của người có `edit_data` được chấp thuận tự động, được ghi là thực
hiện thông qua quyền của họ. Họ vẫn phải đọc được mọi bảng mà truy vấn chạm tới, và
chủ sở hữu cũng vậy. Phạm vi vai trò Chủ sở hữu hay Quản trị viên không bao giờ ngầm
bao hàm quyền này. Bất kỳ ai sửa được trang đều có thể hạ hoặc gỡ quyền này, và việc
đổi chủ sở hữu hạ mọi quyền `edit_data` xuống `edit`.

### Ai sở hữu một trang { #who-owns-a-page }

Chủ sở hữu của trang là người mà run xuất bản đầu tiên hành động thay mặt. Chủ sở hữu
không bao giờ tự thay đổi và là chủ sở hữu dữ liệu duy nhất của trang: người mà quyền
truy cập của họ được dùng để đọc dữ liệu và sự chấp thuận của họ chia sẻ dữ liệu đó.
Nếu chủ sở hữu bị xóa, trang không còn chủ sở hữu. Không ai có thể tự nhận một trang.

Chủ sở hữu giao trang cho một thành viên đang hoạt động khác của tổ chức bằng **Đổi
chủ sở hữu** trong menu của trình xem, và Chủ sở hữu hoặc Quản trị viên của tổ chức có
thể giao lại bất kỳ trang nào, kể cả trang mà chủ sở hữu đã không còn. Mỗi người làm
việc này với tư cách chính mình, không mạo danh ai. Quyền sửa trang không cho phép
làm điều này. Không có công cụ agent nào cho việc này.

Việc chuyển giao có hiệu lực ngay, không có bước chấp nhận. Dữ liệu của trang ngừng
đến với người xem chung cho đến khi chủ sở hữu mới xác nhận, mọi sự chấp thuận đến
lúc đó mất hiệu lực vĩnh viễn (nên giao trang trở lại cũng không khôi phục sự chấp
thuận cũ), tự động chấp thuận bị tắt, mọi yêu cầu đang chờ bị vô hiệu, mọi quyền
`edit_data` hạ xuống `edit`, và chủ sở hữu cũ lẫn mới đều được thông báo, trừ người
thực hiện việc chuyển giao. Việc này được ghi nhật ký kiểm toán là
`artifact.owner_changed`.

Đặt phạm vi hiển thị `private` cho một trang không có chủ sở hữu được tính là tiếp
quản trang, và chỉ Chủ sở hữu hoặc Quản trị viên của tổ chức được làm. Việc này tuân
theo cùng các quy tắc trên.

### Yêu cầu chia sẻ { #share-requests }

Mở rộng phạm vi người mở được một trang có đọc dữ liệu - phạm vi hiển thị rộng hơn,
hoặc một quyền mới hay một mức quyền cao hơn - là quyết định của chủ sở hữu, hoặc của
Chủ sở hữu hay Quản trị viên của tổ chức thay cho chủ sở hữu. Thu hẹp thì mọi người
chỉnh sửa đều làm được. Trang không đọc dữ liệu giữ các quy tắc chia sẻ thông thường.

Bất kỳ ai khác sửa được trang mà cố mở rộng phạm vi sẽ không bị từ chối. Nền tảng tạo
một yêu cầu. Có ba loại:

| Loại | Do ai tạo | Yêu cầu gì |
|---|---|---|
| `audience` | Một người chỉnh sửa, trong hộp thoại Chia sẻ hoặc qua `share_artifact` của agent của họ | Mở rộng phạm vi người mở được trang |
| `access` | Một thành viên của tổ chức sở hữu trang mở liên kết trang khi không có quyền truy cập | Được mở trang, kèm lời nhắn tùy chọn |
| `version` | Lần xuất bản của một người chỉnh sửa khác mà phiên bản đọc dữ liệu khác | Xác nhận phiên bản đó |

Một thành viên có thể có một yêu cầu `audience` và một yêu cầu `access` đang chờ cho
mỗi trang, và một trang có một yêu cầu `version` đang chờ; yêu cầu mới hơn thay thế
yêu cầu cũ. Theo mặc định, mỗi người được tạo tối đa mười yêu cầu mỗi giờ trong mỗi tổ
chức ([`RATE_LIMIT_ARTIFACT_SHARE_REQUESTS_PER_HOUR`](configuration.md)). Một yêu cầu
`version` cũng tính vào hạn mức của người xuất bản: khi vượt quá, lần xuất bản lại vẫn
thay thế yêu cầu đang chờ, nhưng chủ sở hữu không được thông báo lại.

Chủ sở hữu trang quyết định. Khi trang không còn chủ sở hữu, Chủ sở hữu và Quản trị
viên của tổ chức có thể từ chối; để duyệt, trước tiên họ phải giao trang cho một thành
viên (**Đổi chủ sở hữu**), người đó sẽ xác nhận dữ liệu. Một yêu cầu bị vô hiệu mà không cần quyết định khi truy vấn của trang thay đổi, chủ sở hữu thay đổi hoặc trang bị
lưu trữ.

Chủ sở hữu được thông báo trong console và qua email, theo thiết lập trong **Cài đặt →
Thông báo** ("Yêu cầu về trang"). Thông báo nêu tên trang và người yêu cầu, không bao
giờ nêu dữ liệu của trang.

Các yêu cầu được trả lời trong mục **Yêu cầu** của hộp thoại Chia sẻ, và nút **Yêu cầu**
trên dải thông tin của trình xem cho biết có bao nhiêu yêu cầu đang chờ. Duyệt một yêu
cầu `audience` hoặc `access` sẽ áp dụng phạm vi hiển thị và các quyền mà nó yêu cầu,
mỗi thứ chỉ khi vẫn còn mở rộng phạm vi. **Việc duyệt không bao giờ chấp thuận dữ
liệu**: khi phiên bản mà người xem chung được phục vụ không có sự chấp thuận còn hiệu
lực, việc duyệt bị từ chối với thông báo "Xác nhận dữ liệu của trang trước khi chia
sẻ", và chủ sở hữu phải xác nhận dữ liệu trước, rồi mới duyệt. Từ chối thì không chia
sẻ gì.

Một yêu cầu `audience`
hoặc `access` được tạo dưới một tư cách thành viên đã kết thúc - thành viên đã bị gỡ và
được mời lại - không thể được duyệt; hãy từ chối nó.

Danh sách yêu cầu (`GET /api/v1/artifacts/{id}/share-requests`) luôn chứa mọi yêu cầu
đang chờ. Với `include_decided=true`, danh sách thêm cả các yêu cầu đã quyết định và
đã vô hiệu, vốn được giữ lại, mới nhất trước và từng trang một với `skip` và `limit`
(mặc định 50, tối đa 100); `total` đếm tất cả, và hộp thoại Chia sẻ cho biết khi nó
chỉ hiển thị những yêu cầu đã quyết định mới nhất.

Người yêu cầu không được báo khi yêu cầu được quyết định: trang mở được hay không
chính là câu trả lời. Trang không đọc dữ liệu nhận một yêu cầu `access` thông thường,
mà bất kỳ người chỉnh sửa nào của trang cũng có thể duyệt.

#### Yêu cầu quyền truy cập { #requesting-access }

Thành viên của tổ chức mở liên kết của một trang mà họ không được mở sẽ thấy "Bạn
không có quyền truy cập trang này", một ô ghi chú và **Yêu cầu quyền truy cập**. Không
có gì khác bị tiết lộ: không tiêu đề, không chủ sở hữu, không agent. Khách chưa đăng
nhập hoặc người thuộc tổ chức khác nhận trang không tìm thấy thông thường.

#### Xem xét một phiên bản đã thay đổi { #reviewing-a-changed-version }

Một yêu cầu `version` mở trang cho chủ sở hữu ở phiên bản đang chờ, với dữ liệu thật.
Dải thông tin cho biết ai đã thay đổi dữ liệu mà phiên bản hiển thị, kèm nút **Xem xét
thay đổi dữ liệu**. Bảng điều khiển so sánh các truy vấn trang của phiên bản với phiên
bản mà người xem chung đang thấy, từng binding một và bằng lời: các trường, bộ lọc,
thứ tự, giới hạn và bảng được liên kết đã được thêm, gỡ hoặc thay đổi, mỗi mục được
đánh dấu **Hiển thị nhiều hơn**, **Hiển thị ít hơn** hoặc không thay đổi; binding mới
được trình bày đầy đủ, và binding không đổi được thu gọn.

Một nút bật/tắt, **Người khác thấy gì**, hiển thị trang như người xem chung đang thấy.
Bảng điều khiển nêu ai đã xuất bản phiên bản và khi nào, và liên kết tới cuộc trò
chuyện khi chủ sở hữu được phép mở nó. **Duyệt** xác nhận phiên bản. **Từ chối** giữ
người xem chung ở phiên bản trước và đánh dấu phiên bản là `declined` trong lịch sử;
lần xuất bản lại sau đó sẽ hỏi lại. Trong danh sách Yêu cầu, một yêu cầu phiên bản
hiển thị **Xem xét thay đổi dữ liệu**, không phải Duyệt: nó được xác nhận từ phần xem
xét.

### Chia sẻ trang từ một agent { #sharing-a-page-from-an-agent }

`share_artifact(name, visibility?, people?)` cho phép agent yêu cầu chia sẻ một trang:
`visibility` là `team` hoặc `org`, `people` là các thành viên theo họ tên đầy đủ hoặc
email và các phòng ban theo tên, mỗi đối tượng được yêu cầu ở mức xem. Nó **không bao
giờ chia sẻ gì cả**. Nó tạo một yêu cầu `audience` cho người mà run phục vụ - kể cả
run của chính chủ sở hữu - và trả lời "Waiting for Alex to approve in the page's
Share dialog". Việc duyệt là do một người thực hiện trong console, đăng nhập với tư
cách chính mình, không bao giờ là một lời gọi công cụ.

Một tên không khớp với ai, hoặc khớp với nhiều người, sẽ được báo lại, không bao giờ
bị đoán. Nó không yêu cầu gì công khai: liên kết công khai chỉ được thiết lập trong
console. Một run không có người đứng sau, chẳng hạn khách truy cập widget, không thể
yêu cầu.

### Người xem thấy gì { #what-the-viewer-sees }

Trang có binding hiển thị huy hiệu **Trực tiếp** trên thẻ của nó, trong widget ứng
dụng của dashboard và trong trình xem. Trong trình xem, chấm của huy hiệu nhấp nháy
khi dữ liệu đang đến và chuyển sang màu hổ phách khi một số nguồn không khả dụng với
người xem này. Người xem không đọc được nguồn nào sẽ không thấy huy hiệu, và phiên bản
cũ hơn cũng không có huy hiệu.

Trình xem có nút **Làm mới**, đọc lại dữ liệu và cập nhật tại chỗ trang dùng
`agenticos.onData`, với thời điểm đọc gần nhất trong chú thích của nút. Bên cạnh là
một menu để tự động làm mới: Tắt, mỗi phút, mỗi 5 hoặc 15 phút, hoặc mỗi giờ. Mỗi người
xem tự chọn, và lựa chọn được ghi nhớ theo từng trang trong trình duyệt đó.

Tự động làm mới không làm gì khi tab bị ẩn, và đọc một lần khi tab hiện lại nếu đã lỡ
một nhịp. Nó dừng khi dữ liệu bị từ chối (trang không còn với người xem này) và khi
không đọc được nguồn nào trên trang, cho đến khi người xem nhấn Làm mới và một lần đọc
có phản hồi. Lỗi không nói gì về trang, chẳng hạn lỗi máy chủ, vẫn để nó tiếp tục hỏi
định kỳ. Phản hồi bận (429) được thử lại hai lần, cách nhau một giây, trước khi người
xem được báo "Đang bận, hãy thử lại sau giây lát."

Một dòng dưới dải thông tin chỉ xuất hiện khi có điều cần chú ý: một phiên bản đang chờ
xác nhận, một yêu cầu cần xem xét, hoặc các nguồn không đọc được. Trang bị từ chối ghi
"Bạn không xem được dữ liệu trực tiếp của trang này." Người đọc có nguồn không đọc được
sẽ thấy số lượng ("Bạn không xem được 2/3 nguồn."). Người chỉnh sửa còn thấy lý do của
từng nguồn, kèm liên kết **Mở bảng** tới bảng được gắn binding.

Khi agent xuất bản phiên bản mới trong lúc có người đang mở phiên bản hiện tại, lần
đọc tiếp theo (một lần làm mới, thủ công hay tự động) sẽ chuyển người xem sang phiên
bản mà giờ đây họ được phục vụ: trang được tải lại, với dữ liệu của chính nó. Người
xem đã chọn một phiên bản từ menu phiên bản sẽ ở lại phiên bản đó.

Ở phiên bản cũ hơn, dữ liệu trực tiếp không được đọc. Trình xem ghi "Dữ liệu trực
tiếp chỉ có ở phiên bản hiện tại." kèm **Mở bản hiện tại**, và với người chỉnh sửa,
thêm **Khôi phục** cho phiên bản đó. Việc khôi phục phân giải các truy vấn trang của
phiên bản theo các bảng như hiện tại, nên đó là một truy vấn mới khi bảng đã thay đổi,
và nó chờ chấp thuận như mọi lần xuất bản lại khác.

### Dữ liệu đến trang như thế nào { #how-the-data-reaches-the-page }

Khi console mở một trang, nó yêu cầu một địa chỉ có chữ ký mang thông tin người xem
là ai. Route nội dung đọc từng binding **một lần, khi tải**, và ghi kết quả vào script
nền tảng của trang, nên lời gọi `onData` đầu tiên đã có sẵn dữ liệu và không cần thêm
một lượt gửi-nhận nào. Một [liên kết công khai hoặc bản nhúng](#live-data-on-a-public-link)
được ghi theo cùng cách, với các điều kiện chặt hơn. Không có gì được chèn vào cho ảnh
thu nhỏ, thẻ, hay một phiên bản lấy từ lịch sử.

Làm mới và tự động làm mới tiếp tục dùng route dữ liệu và một `postMessage` từ
console, route này giờ trả về cùng các hàng truy vấn trang cho mọi người được phục vụ
phiên bản đó. Route không bao giờ được lưu cache, địa chỉ chỉ có hiệu lực ngắn, và nội
dung bản ghi không được ghi vào log. Binding không đọc kịp thời gian hoặc bị lỗi trong
cơ sở dữ liệu được chèn vào dưới dạng `unavailable` và trang vẫn hiển thị.

### Giới hạn { #limits }

Mọi phản hồi đều có giới hạn, để một trang không thể làm sập cả bản triển khai:

| Giới hạn | Giá trị |
|---|---|
| Binding mỗi trang | 5 |
| Bản ghi mỗi binding | 1.000 |
| Dữ liệu đã định dạng mỗi trang | 4 MiB, chia đều giữa các binding |
| Một truy vấn | tối đa 2 giây |
| Một trang | hạn chót 5 giây |
| Lần tải dữ liệu | 30 lần mỗi phút cho mỗi người xem, mỗi người xem một lần đang xử lý, và một mức trần cho mỗi tiến trình |
| Lần đọc chỉ lấy lý do (`rows=false`, dải thông tin của người chỉnh sửa) | Cùng các giới hạn trên, được đếm riêng với các lần tải dữ liệu |
| Yêu cầu chia sẻ | 10 lần mỗi giờ cho mỗi người trong mỗi tổ chức (audience, access và version) |

Binding bị cắt ghi `truncated: true`, với `limit` đặt là `records` hoặc `bytes` và
`count` là số bản ghi được phục vụ. `bytes` cũng áp dụng cho lần đọc mà chi phí đo
được đã cạn trước khi dữ liệu đã định dạng lấp đầy phần của trang.

Hạn chót được kiểm tra trước mỗi truy vấn, không hủy truy vấn nào: mỗi truy vấn chạy
tối đa bằng giá trị nhỏ hơn giữa 2 giây và thời gian còn lại của 5 giây, và không truy
vấn nào bắt đầu khi 5 giây đã hết, nên một trang phản hồi trong khoảng 5 giây và thời
gian thực có thể lên tới khoảng 7 giây. Các lần tải được chèn sẵn cũng tính vào hạn
mức 30 lần mỗi phút, như các lần làm mới. Vượt quá giới hạn tần suất, route dữ liệu
trả về 429, console thử lại phản hồi bận hai lần, và trang được phục vụ kèm dữ liệu
sẽ nhận các binding `busy`. Khi Redis ngừng hoạt động, mức sàn của giới hạn tần suất
và giới hạn số lần đang xử lý được đếm theo từng API worker, và mức trần mỗi tiến
trình vẫn giới hạn từng worker.

### Ai được xuất bản trang có binding { #who-may-publish-a-bound-page }

Một trang chỉ gắn binding với một bảng nếu spec của agent xuất bản cấp quyền đọc trên
bảng đó, và người đứng sau run đọc được mọi bảng mà truy vấn chạm tới; điều này được
kiểm tra khi trang được xuất bản hoặc một phiên bản được khôi phục. Thu hồi một trong
hai quyền đó về sau không dừng các trang đã xuất bản; quyền của chủ sở hữu được kiểm
tra lại ở mỗi lần tải.

Một trang có binding chỉ có thể được **thay đổi** bởi một run
hành động thay mặt một thành viên (lần xuất bản lại không đổi, với cùng nội dung byte
và truy vấn, không cần người nào): thành viên đã đăng nhập (trò chuyện trên web, HTTP
API), người gửi trên kênh đã liên kết tài khoản hoặc người tạo lịch. Khách truy cập
widget, bản nhúng hoặc trang được lưu trữ, người gửi trên kênh chưa liên kết và lượt
chuyển phát của trình kích hoạt sự kiện agent (GitHub, email, chuyển tiếp webhook)
không được tính, và cũng không tính run quy trình được tiếp nhận qua một cửa công
khai hoặc bất kỳ đâu trong chuỗi của run như vậy.

## Hành động { #actions }

Một trang có thể khởi động một [quy trình](workflows.md), nhưng chỉ khi một người đồng
ý. Trang không tự hành động: nó yêu cầu, console cho người đó thấy điều gì sẽ xảy ra,
và run thuộc về họ. Đây là cách một trang trở thành một ứng dụng nhỏ - một biểu mẫu gửi
yêu cầu, một nút duyệt hóa đơn - mà trang không nắm bất kỳ quyền hạn nào của riêng nó.

### Khai báo hành động { #declaring-actions }

Agent khai báo các quy trình mà một trang được khởi động khi xuất bản, bằng tham số
`actions` của `publish_artifact`: tối đa năm mục, mỗi mục là một quy trình (id hoặc tên
chính xác) và một **nhãn**, từ mà trang dùng để gọi nó.

```json
{"actions": [{"workflow": "Approve invoice", "label": "Approve"}]}
```

Một quy trình chỉ có thể là hành động khi thỏa tất cả các điều kiện sau:

- agent xuất bản có quy trình đó trong [capability Workflows](reference/capabilities.md#workflows),
  nên thứ một trang được khởi động là một phần của những gì tác giả agent đã xem xét;
- quy trình đang hoạt động (đã xuất bản, không bị lưu trữ) và bắt đầu từ trình kích
  hoạt **Thủ công** hoặc **API**;
- người đứng sau run được xem và chạy quy trình đó. Quy trình mà họ không được phép
  thì được trả lời như thể nó không được gắn, nên lời từ chối không bao giờ nêu tên
  một quy trình mà người đó không thấy được.

Nhãn là văn bản thuần tối đa 60 ký tự, đã loại bỏ ký tự điều khiển và ký tự vô hình;
nếu để trống, nhãn trở thành tên quy trình. Bỏ qua `actions` sẽ giữ các hành động của
phiên bản hiện tại, còn `[]` sẽ gỡ chúng. Kết quả xuất bản liệt kê từng hành động đã
khai báo bằng lời, hoặc ghi `kept`. Trang Markdown không thể có hành động. Run không
có người đứng sau không thể thêm hay thay đổi hành động, và chỉ có thể xuất bản lại
không đổi một trang đã có hành động. Khôi phục một phiên bản cũ hơn sẽ kiểm tra lại
các hành động của nó theo agent như hiện tại, và bị từ chối nếu có một hành động không
còn hợp lệ.

Hành động được lưu cùng phiên bản, nên phiên bản mới thay thế toàn bộ danh sách và
phiên bản cũ giữ danh sách của riêng nó. Gỡ một quy trình khỏi agent về sau không sửa
phiên bản đã xuất bản; trạng thái riêng của quy trình và quyền truy cập của từng người
xem được kiểm tra mỗi khi trang được mở và một lần nữa khi run bắt đầu.

### Ai thấy hành động nào { #who-sees-which-actions }

Khi console mở một trang, nó liệt kê các hành động mà **phiên bản được phục vụ** khai
báo và người xem này được chạy ngay lúc đó: mỗi hành động kèm tên thật của quy trình,
nhãn của trang và các trường mà trình kích hoạt của nó yêu cầu. Hành động mà người xem
không được chạy sẽ bị bỏ qua. Dải thông tin của trình xem hiển thị **Trang này có thể
chạy: ...**, nêu tên các quy trình, mỗi tên là một liên kết tới các run của quy trình
đó. Nếu không có hành động nào, không có gì được hiển thị.

Một trang không có hành động nào, và lời gọi `run` của nó bị từ chối ngay, khi nó được
hiển thị:

- trên liên kết công khai, trong bản nhúng, trong bản xem trước hoặc trong ảnh thu nhỏ
  của thẻ;
- dưới dạng một phiên bản cũ hơn lấy từ lịch sử, hoặc một phiên bản không phải phiên
  bản mà người xem này được phục vụ (người xem chung vẫn đang chờ chấp thuận cho phiên
  bản mới hơn);
- cho một thành viên không chạy được quy trình nào của nó, hoặc cho một phiên đang bị
  mạo danh.

Route khởi động từ chối tất cả những trường hợp đó, nên một trang bỏ qua console cũng
không được lợi gì.

### Chạy một hành động từ trang { #running-one-from-the-page }

Trong trang, `agenticos.run(action, input)` - `AO.run` trong
[bộ công cụ trang](#the-library-set) - yêu cầu console khởi động một hành động.
`action` là id quy trình, nhãn của trang hoặc tên quy trình. Console khớp id chính xác
trước, rồi đến nhãn, rồi đến tên, không phân biệt hoa thường. Một bậc khớp với hai hành
động thì không khớp gì cả và không chuyển xuống bậc tiếp theo.
`input` là một object chứa đúng các giá trị mà trình kích hoạt của quy trình khai báo.
Lời gọi trả về một Promise của run đã hoàn tất, và `onRun` (`AO.onRun`) nhận từng thay
đổi trong quá trình chạy:

```js
AO.run("Approve", { invoice: "INV-204" }).then(
  (run) => show(run.status, run.output_text),
  (error) => show("not run", error.message),
);
```

Console không khởi động gì cho đến khi người đó đồng ý. Mỗi run, dù trước đó đã có bao
nhiêu run, đều mở một hộp thoại xác nhận:

- tiêu đề là **tên riêng của quy trình**, và nhãn của trang chỉ xuất hiện dưới dạng
  trích dẫn;
- hộp thoại hiển thị mọi giá trị mà trang gửi, đầy đủ và dưới dạng văn bản, với các ký
  tự không vẽ ra gì hoặc đảo thứ tự văn bản được viết ra dạng mã (`\u{202E}`);
- **Chạy** bị vô hiệu hóa trong nửa giây và không bao giờ nhận focus, nên một cú nhấp
  đang trên đường tới không được tính là đồng ý; Hủy giữ focus;
- mỗi lúc chỉ có một câu hỏi được mở, trên cả hộp thoại chạy và hộp thoại liên kết, và
  yêu cầu đến trong lúc đó bị từ chối là `busy`;
- sau **ba lần từ chối** trong một lần mở trang (tải lại khung vẫn giữ số đếm), console
  ngừng hỏi và từ chối các yêu cầu tiếp theo cho đến khi trang được mở lại.

Một yêu cầu bị từ chối mà không có hộp thoại khi nó đến quá sớm (khung chưa tải xong),
nêu một hành động mà trang không khai báo, không khớp với các trường của quy trình,
hoặc đến từ bất cứ đâu ngoài khung của chính trang với nonce mà console đã tạo cho lần
tải đó. Tin nhắn từ khung khác, hoặc từ một trang đã cũ, bị bỏ qua mà không trả lời.

Promise bị từ chối với một `Error` có `message` là một mã ngắn, để trang tự viết thông
báo của mình:

| Mã | Khi nào |
|---|---|
| `cancelled` | Người đó đã từ chối |
| `busy` | Đang có một câu hỏi khác được mở |
| `too_many_cancels` | Ba lần từ chối; trang không được hỏi lại cho đến khi được mở lại |
| `not_ready` | Trang hỏi trước khi khung của nó tải xong |
| `unknown_action` | Không có hành động đã khai báo nào mà người xem được chạy phù hợp |
| `invalid_input` | Một giá trị bị thiếu, không xác định hoặc sai kiểu; `error.problems` liệt kê `{field, kind}` chỉ khi console phát hiện vấn đề, và không có khi máy chủ trả về 422 |
| `rate_limited` | Quá nhiều run từ người này, hoặc vượt hạn mức tiếp nhận của bên gọi hay của tổ chức |
| `not_found`, `unavailable` | Hành động không còn, không còn khởi động thủ công được hoặc đã bị lưu trữ, hoặc trang hoàn toàn không thể chạy hành động ở đây (liên kết công khai, bản nhúng, bản xem trước, lịch sử, người xem không có hành động nào chạy được) |
| `failed` | Không thể khởi động hoặc theo dõi run |
| `page_changed` | Trang đã bị thay thế trong lúc câu hỏi đang mở |

### Run đó là gì { #what-the-run-is }

Run là **của người xem**: nó bắt đầu với quyền của họ và tính vào budget của họ, như
thể họ đã chạy quy trình từ console. Trình kích hoạt của nó là **Ứng dụng** (`app`), và
nó ghi lại trang cùng phiên bản mà người đó đang xem. Trang không trao thêm quyền gì;
run bị từ chối khi chính người đó không thể tự khởi động nó. Run đang chờ phê duyệt
hoặc chờ ai đó xem xét vẫn nằm trong [lịch sử run](workflows.md#running-a-workflow) của
quy trình, và trình xem hiển thị một dòng kèm **Mở run**.

Trang không bao giờ được trao toàn bộ run. Nó đọc một bản chiếu: trạng thái, văn bản
câu trả lời, câu trả lời có cấu trúc đã loại bỏ tham chiếu tệp, dòng đầu tiên của lỗi
(tối đa 200 ký tự), và, khi run đang chờ ai đó, đường dẫn tới run trong console. Chỉ
người đã khởi động run mới đọc được nó, và chỉ thông qua trang đã khởi động nó.

Console đọc run với độ trễ tăng dần và gửi từng thay đổi tới trang. Run đang chờ ai đó
được đọc trong mười phút tab ở trạng thái hiển thị. Sau đó, promise của trang kết thúc
với trạng thái cuối cùng, `paused: true` và không có `finished`, và trang không nghe
thấy gì thêm; dòng trong trình xem là đường dẫn tới run. Trang bị tải lại hoặc bị đóng
thì không được báo gì.

### Giới hạn và kiểm toán { #limits-and-audit }

| Giới hạn | Giá trị |
|---|---|
| Hành động mỗi trang | 5 |
| Nhãn | 60 ký tự |
| Run khởi động từ một trang | 10 lần mỗi phút cho mỗi người và mỗi trang (`RATE_LIMIT_ARTIFACT_ACTIONS_PER_MINUTE`) |
| Số lần từ chối trước khi console ngừng hỏi | 3 lần cho mỗi lần mở trang (tải lại khung vẫn giữ số đếm) |
| Công việc đang tồn đọng | hạn mức tiếp nhận riêng của các run quy trình, cũng trả về `rate_limited` |

Vượt quá giới hạn, người đó thấy một thông báo và trang nhận `rate_limited`. Mỗi lần
khởi động được ghi nhật ký kiểm toán là `artifact.action_started` kèm trang, phiên bản,
quy trình và run - không bao giờ ghi đầu vào, vốn thuộc về người đó và nằm trong chính
run. Xem [quản trị](governance.md#audit) và [trang bảo mật](security.md#a-page-that-starts-workflows).

## Một tên, một liên kết { #one-name-one-link }

Danh tính của một ứng dụng là **tên của nó trong agent** - `weekly-report`,
`churn-dashboard`. Xuất bản dưới cùng tên sẽ cập nhật cùng ứng dụng đó, từ bất kỳ bề
mặt nào: cuộc trò chuyện, API, một [trình kích hoạt](triggers.md) hoặc một quy trình.
Tên mới tạo ra trang mới. Tên gồm chữ cái thường, chữ số và dấu gạch ngang, tối đa
64 ký tự.

Tên cũng nằm **trong môi trường** mà run đã trả lời từ đó. Một run trong một
[môi trường](environments.md) có tên - `staging`, `dev` - xuất bản một trang riêng
bên cạnh trang của môi trường mặc định, nên việc thử một phiên bản mới của agent không
thể xuất bản lại trang mà người đọc trên production đã lưu dấu trang. Môi trường được
đọc từ chính run, không bao giờ từ model, và danh sách cùng trang đều nêu tên môi
trường.

Tên được dùng chung bởi mọi người chạy agent, nhưng trang thì không. Một run chỉ xuất
bản lại một ứng dụng đã có khi người mà nó hành động thay mặt sở hữu ứng dụng đó hoặc
có `artifacts:edit` trên nó - từ vai trò hoặc từ một quyền `edit` được cấp, cùng quy
tắc như khi quản lý trong console. Run của bất kỳ ai khác sẽ được báo rằng tên đã được
dùng và xuất bản dưới tên khác, nên một đồng nghiệp yêu cầu cùng agent dùng chung đó
tạo một `weekly-report` không thể thay thế trang nằm sau liên kết của bạn.

Mỗi lần xuất bản là một **phiên bản** mới. Không có gì bị ghi đè, nên danh sách phiên
bản trên trang của ứng dụng chính là lịch sử của trang. Có hai điều giữ cho lịch sử đó
có giới hạn:

- Xuất bản đúng nội dung byte mà phiên bản hiện tại đang có sẽ không thêm phiên bản.
  Kết quả ghi `unchanged`, và một lịch chạy không tìm thấy gì mới sẽ để nguyên lịch
  sử. Nó vẫn được tính là một lần xuất bản, nên đồng hồ lưu giữ được tính lại từ đầu.
- Chỉ các phiên bản mới nhất được giữ lại, gồm `ARTIFACT_MAX_VERSIONS` phiên bản
  (mặc định 20). Một phiên bản cũ hơn bị gỡ khi có phiên bản mới - trừ phiên bản mà
  liên kết công khai đang ghim vào. Cuộc trò chuyện liên kết tới một phiên bản đã bị gỡ
  sẽ ghi rằng phiên bản đó không còn được giữ và đề xuất phiên bản mới nhất.

**Khôi phục phiên bản này** đưa một phiên bản đang được giữ trở lại. Thành viên được
phép sửa trang mở phiên bản đó và khôi phục; việc này thêm một phiên bản mới với nội
dung byte của phiên bản cũ, nên lịch sử giữ lại những gì đã xảy ra và việc khôi phục có
thể được hoàn tác theo cùng cách. Không có gì mới được lưu. Việc này được ghi vào nhật
ký kiểm toán. Phiên bản mới cho biết nó đến từ đâu: danh sách phiên bản hiển thị nó là
`v4 · restored from v2`, và API trả về số `restored_from` của nó, trường này để trống
với một lần xuất bản thông thường.

## Các định dạng được hỗ trợ { #supported-formats }

| Định dạng | Thứ được lưu | Thứ được phục vụ |
|---|---|---|
| HTML (`.html`, `.htm`, hoặc `format: html`) | Tài liệu đúng như agent đã viết | Cùng tài liệu đó, đứng sau một script nền tảng ngắn (xem [Trang được cô lập như thế nào](#how-the-page-is-isolated)) |
| Markdown (`.md`, `.markdown`, hoặc `format: markdown`) | Mã nguồn Markdown | Mã nguồn được hiển thị thành một trang đơn giản, kể cả bảng. HTML thô bên trong bị escape |

Một phiên bản là một tài liệu tự chứa, tối đa `ARTIFACT_MAX_BYTES` (mặc định 5 MiB).
Không có gói nhiều tệp: hãy nhúng script, style và hình ảnh của bạn (dưới dạng URI
`data:`) vào trong một tệp duy nhất.

!!! warning "Trang không có mạng"

    Script được chạy, nên biểu đồ do một thư viện vẽ vẫn hoạt động. Nhưng trang không
    thể tải bất cứ thứ gì từ bất cứ đâu và không thể gửi bất cứ thứ gì đi đâu - một
    script từ CDN, một web font từ URL và một lời gọi API đều thất bại. Ngoại lệ là bộ
    thư viện bên dưới, do chính bản triển khai phục vụ, và
    [dữ liệu trực tiếp](#live-data) mà console trao cho trang đã khai báo binding.
    Công cụ cho model biết điều này. Đây là chủ ý, và
    [Trang được cô lập như thế nào](#how-the-page-is-isolated) giải thích lý do.

### Bộ thư viện { #the-library-set }

Bản triển khai phục vụ một vài tệp bên cạnh mỗi trang, để model không phải dán cả một
thư viện biểu đồ vào từng trang. Trang tải chúng bằng địa chỉ tương đối, và vẫn hoạt
động nếu sau này bản triển khai chuyển nội dung sang một origin khác:

| Địa chỉ trong trang | Đó là gì |
|---|---|
| `lib/chart-4.5.1.umd.min.js` | Chart.js 4.5.1, dưới dạng `window.Chart` |
| `lib/d3-7.9.0.min.js` | d3 7.9.0, dưới dạng `window.d3` |
| `lib/lucide-1.46.0.min.js` | Biểu tượng Lucide 1.46.0, dưới dạng `window.lucide` - bộ biểu tượng của chính console |
| `lib/agenticos-3.css` | Bộ công cụ trang: giao diện của console dành cho trang, sáng và tối, và các thành phần `ao-` dùng để dựng trang |
| `lib/agenticos-3.js` | `window.AO`: Chart.js theo phong cách của console, định dạng số theo ngôn ngữ của trang, biểu tượng, tab, `AO.onData`, `AO.records`, và `AO.run` cùng `AO.onRun` cho [hành động](#actions) |
| `lib/agenticos-2.css`, `lib/agenticos-2.js` | Phiên bản trước của bộ công cụ, được giữ cho các trang đã xuất bản dựa trên nó |
| `lib/agenticos-1.css` | Phiên bản đầu tiên của giao diện, được giữ cho các trang đã xuất bản dựa trên nó |
| `lib/three-0.186.0/three.module.js` | three.js 0.186.0 dưới dạng ES module, với `addons/controls/OrbitControls.js` bên cạnh - ánh xạ `three` và `three/addons/` tới chúng bằng một import map |
| `lib/mermaid-12.1.0.min.js` | Mermaid 12.1.0, dưới dạng `window.mermaid` |
| `lib/leaflet-1.9.4/leaflet.js`, `leaflet.css` | Leaflet 1.9.4, dưới dạng `window.L` - vẽ trên [ô bản đồ](#visuals) của bản triển khai, khi có |
| `lib/agenticos-map-2.js` | `window.AOMap.itinerary`: các ghim đánh số hiển thị theo thứ tự và thả xuống từng cái một khi được yêu cầu, bản đồ tỉ lệ 16:9 theo chiều rộng trang, một đường nối chúng, và các thẻ cho từng điểm dừng - trên ô bản đồ, hoặc dưới dạng phác thảo các điểm dừng khi không có ô bản đồ. `lib/agenticos-map-1.js`, vốn thả các ghim khi tải ở cùng một độ cao, vẫn được phục vụ cho các trang có nêu tên nó |
| `lib/agenticos-map-1.js` | `window.AOMap.itinerary`: các ghim đánh số được thả theo thứ tự, một đường nối chúng, tạm dừng và phát lại, và các thẻ cho từng điểm dừng - trên ô bản đồ, hoặc dưới dạng phác thảo các điểm dừng khi không có ô bản đồ |
| `lib/topojson-client-3.1.0.min.js`, `lib/world-atlas-2.0.2-110m.js`, `lib/agenticos-worldmap-1.js` | `window.AOWorldMap.draw`: bản đồ thế giới dạng SVG - các quốc gia được tô màu theo giá trị, ghim và tuyến đường vòng lớn - không cần máy chủ ô bản đồ; tải chúng sau d3, theo đúng thứ tự này |

Mỗi tên đều mang phiên bản của nó và được lưu cache một năm. Các tệp trả về
`Access-Control-Allow-Origin: *`, vì module script được tải ở chế độ CORS và trang ở
một opaque origin gửi `Origin: null` - thiếu header này thì three.js sẽ không import
được. Một lần nâng cấp thêm tệp mới
bên cạnh tệp cũ, nên trang đã xuất bản dựa trên một phiên bản vẫn tiếp tục nhận đúng
phiên bản đó. Không có gì được tải từ bên ngoài bản triển khai, nên một bản triển khai
cách ly mạng (air-gapped) cũng hoạt động như vậy. Các tệp được liệt kê trong
`backend/app/core/catalog/artifact_lib/`.

Phiên bản 3 giữ mọi class và lời gọi của phiên bản 2. Nó cũng dễ dãi hơn với markup mà
model viết chưa chặt: tiêu đề, phụ đề và dòng meta đặt thẳng trong header được xếp
chồng thay vì dàn ngang, bảng dựng không có `<thead>` vẫn có hàng tiêu đề, và thông
báo viết trong phần bọc của bảng được thêm khoảng đệm. Nó bổ sung dòng đang tải và
dòng ghi chú, dòng chú thích, chấm trực tiếp, danh sách, thanh công cụ có ô nhập, và
biểu tượng cùng các hành động của header. Biểu tượng mà script thêm vào sau khi trang
đã tải, như các bản ghi của trang trực tiếp, cũng được vẽ.

[Skill](skills.md) đi kèm **`artifact-pages`** dạy agent cách dùng chúng: khung bắt
buộc, mọi class của bộ công cụ, ba mẫu (một dashboard, một báo cáo và một bảng trực
tiếp vẽ bằng `AO.records`), phong cách chung, biểu tượng thay cho emoji, và cách thay
đổi trang bằng `read_artifact`. Tổ chức mới nhận skill này cùng các skill đi kèm khác,
tổ chức hiện có nhận qua `seed-skills`, và tab **Kiểu trang** của capability Ứng dụng
trong Builder đề xuất nó. Sửa skill để mô tả thương hiệu của riêng bạn, và agent sẽ làm
theo.

### Hợp đồng trang và cảnh báo khi xuất bản { #the-page-contract-and-the-publish-warnings }

Agent không nhìn thấy trang mà nó xuất bản, nên nền tảng cho nó biết một trang phải
trông như thế nào và có gì sai trong trang nó đã gửi.

Capability Ứng dụng cung cấp cho mọi agent có capability này một **hợp đồng trang** ngắn
trong chỉ dẫn, dù skill có được gắn hay không: khung trang (doctype, viewport, `lang`,
stylesheet và script của bộ công cụ theo thứ tự, `main.ao-page` và header), một danh
sách đóng các class thường dùng nhất của bộ công cụ, biểu tượng Lucide thay cho emoji,
và `AO.records` cho dữ liệu có binding.

Khi run của agent có đề xuất skill `artifact-pages` mà chưa tải nó, trang HTML hoàn
chỉnh đầu tiên của run sẽ được gửi trả một lần kèm yêu cầu tải skill và dựng lại. Việc
này xảy ra một lần mỗi run; mỗi tin nhắn mới là một run mới, nên nó có thể xảy ra lại ở
lượt sau. Một chỉnh sửa không bao giờ bị gửi trả.

Sau đó, trang HTML đã xuất bản được kiểm tra, và kết quả mang theo một `warning` với
mỗi dòng cho một vấn đề tìm thấy. Trang vẫn được xuất bản dù thế nào. Các bước kiểm
tra:

- không có `<!doctype html>` ở dòng đầu tiên, hoặc không có thẻ meta viewport;
- một class `ao-`, trong markup hoặc được nêu trong script, mà phiên bản bộ công cụ
  trang tải không định nghĩa và `<style>` của chính trang cũng không;
- một bảng không có `<thead>`, hoặc không có class `ao-table`;
- biểu tượng `data-lucide` mà không có `lib/lucide-1.46.0.min.js`;
- `AO.onData`, `AO.records`, `AO.run` hoặc `AO.onRun` trên trang không tải `lib/agenticos-3.js`;
- một trang có binding mà script không bao giờ gọi `agenticos.onData` hoặc đọc
  `agenticos.data`, nên nó không hiển thị bản ghi nào.

### Xem trang: bản xem trước { #seeing-the-page-preview }

`preview_artifact` vẽ phiên bản hiện tại của trang đúng như người mở trang sẽ thấy,
rộng 1280 pixel, và trao cho model một hình ảnh và một báo cáo bằng văn bản. Báo cáo
nêu dữ liệu của từng binding (các bản ghi, bị cắt, hoặc không khả dụng và lý do), trang
có yêu cầu dữ liệu hay không, các lỗi không được bắt kèm dòng của chúng, lỗi và cảnh báo
trên console, những gì chính sách bảo mật của trang đã từ chối, các yêu cầu bị từ chối,
các hộp thoại, và các cảnh báo khi xuất bản nêu ở trên. Hình ảnh cao tối đa 2400 pixel;
trang dài hơn sẽ ghi rõ chiều cao của nó. Trang vẫn đang chạy sau 15 giây được báo cáo
như vậy, không kèm hình ảnh.

Dữ liệu được đọc với tư cách người mà run phục vụ, đúng như console sẽ đọc cho họ, và
được tính vào hạn mức dữ liệu của người đó. Trong trò chuyện nhóm, chỉ trang dùng chung
toàn tổ chức mới xem trước được, cũng chính là các trang mà danh sách hiển thị ở đó, và
trang được vẽ không có dữ liệu. Trang được xem trước bởi một run mà không ai chịu trách
nhiệm cũng vậy - run do người ngoài khởi động qua webhook, biểu mẫu, tin nhắn trên kênh,
email hoặc sự kiện kho mã - bất kể nó thực thi dưới danh nghĩa ai. Một bề mặt không có
ai đăng nhập không xem trước được gì.

Không có yêu cầu nào của trang đến được
mạng: API trả lời mọi yêu cầu bằng trang, [bộ thư viện](#the-library-set) hoặc một lời
từ chối.

Hình ảnh cần một trình duyệt do nhà vận hành chạy, được chỉ định bởi
[`ARTIFACT_RENDER_CDP_URL`](configuration.md#published-artifacts), và gói bổ sung
`browser` của backend. Cài đặt đó chỉ thuộc về nhà vận hành: nó tách biệt với các máy
chủ mà agent duyệt web được điều khiển, và không agent nào có thể trỏ trình duyệt tới
nó. Thiếu một trong hai, công cụ vẫn trả về báo cáo, không kèm
hình ảnh, và cho biết bản triển khai không có trình hiển thị. Tắt **Preview screenshot**
trong cài đặt của capability đối với model không đọc được hình ảnh; báo cáo vẫn được
trả về. `agenticos cmd doctor` cho biết trình hiển thị có phản hồi hay không.

Ba skill đi kèm khác dựng một **bộ slide** dưới dạng ứng dụng: `presentation-decks` (bộ slide HTML 16:9 đa dạng từ `artifact-pages`, có điều hướng bằng bàn phím, chế độ tổng quan, chọn bảng màu và mỗi slide một trang khi in), `deck-storyline` (người xem, quyết định cần đưa ra và mạch lập luận trước khi có bất kỳ slide nào) và `deck-review` (tiêu đề đọc lên thành lập luận, mỗi slide một thông điệp, mọi con số đều truy được nguồn, đọc được từ xa). Chúng không thêm thư viện nào và không xuất ra PowerPoint.

## Hình minh họa { #visuals }

Một [hình minh họa](reference/capabilities.md#visuals) là một ứng dụng chưa được lưu:
một bản vẽ mà agent viết vào cuộc trò chuyện bằng `draw`, hiển thị bên dưới tin nhắn
của nó trong lúc được viết. Nó là cùng một loại tài liệu - hình minh họa `html` là một
trang, còn hình `svg` hoặc `mermaid` trở thành một trang chứa nó - và được vẽ với cùng
mức cô lập.

**Khung.** `/api/v1/artifact-content/visual-frame` là một trang cố định trên origin
nội dung, được phục vụ với đúng chính sách mà trang của mọi ứng dụng nhận được. Nó
không chứa bản vẽ nào: console gửi bản vẽ vào khung trong lúc truyền, nên không có gì
phải được lưu trước khi hiển thị, và sự cô lập đến từ header của phản hồi chứ không
phải thẻ meta trong `srcdoc`. Trong lúc lời gọi đang truyền, khung biến đổi markup tại
chỗ với script và các handler `on*` đã bị loại bỏ; khi hoàn tất, nó ghi toàn bộ tài
liệu để script chạy, đúng như trang đã lưu sẽ chạy. Khung báo cáo kích thước, lỗi và
nhịp tim của nó; bản vẽ ngừng gửi nhịp tim sẽ bị gỡ xuống thay vì để chiếm giữ tab.

**Trong cuộc trò chuyện.** Bản vẽ nằm ngay trong cuộc trò chuyện, không có thẻ bao
quanh, bắt đầu từ mép trái phần văn bản của tin nhắn: SVG được căn theo `viewBox` và
thu nhỏ khi rộng quá 560 pixel, trang được dàn theo chiều rộng cột và thu nhỏ khi rộng
quá 900. Một dòng nhạt bên dưới nêu tên bản vẽ và cho biết nó có đang được vẽ hay
không; *Hiện mã*, *Tải xuống* (`.svg`, `.html`, hoặc mã nguồn Mermaid), *Sao chép dạng
ảnh* cho SVG, *Lưu vào Ứng dụng* và *Toàn màn hình* xuất hiện trên dòng đó khi con trỏ
nằm trên bản vẽ, và luôn hiển thị trên màn hình cảm ứng. Trong lúc truyền, bản vẽ giữ
chiều cao mà lời gọi của nó đã khai báo, trên một nền mờ, để cuộc trò chuyện không bị
xê dịch dưới mắt người đọc. Toàn màn hình hiển thị bản vẽ ở kích thước thật; trên điện
thoại, bản xem trước mở toàn màn hình chỉ với một lần chạm. Nút thu phóng nằm ở góc dưới
bên phải bản vẽ khi con trỏ ở trên đó: SVG được vẽ lớn hơn, trang được phóng theo tỉ lệ,
và khung sẽ cuộn khi bản vẽ vượt quá nó. Lỗi mà bản vẽ báo cáo đi kèm *Sửa lỗi*, nút
này nhờ agent sửa.

**Câu hỏi tiếp theo.** Một nút điều khiển trong bản vẽ có thể trao lựa chọn của người
dùng lại cho cuộc trò chuyện - *Lên kế hoạch cho điểm dừng này*, *Dùng các số liệu
này* - bằng cách gọi `agenticos.followUp(text)`. Bản vẽ chỉ yêu cầu. Console hiển thị
đúng văn bản đó bên dưới bản vẽ kèm *Gửi*, *Sửa* và *Bỏ qua*, và nó chỉ trở thành tin
nhắn của người dùng khi họ nhấn *Gửi*, một cú nhấp mà bản vẽ không thể làm thay họ. Một
yêu cầu đến mà không có tương tác người dùng nào đứng sau - khi tải, theo bộ hẹn giờ -
bị bỏ qua, cũng như yêu cầu dài hơn 2.000 ký tự, và trong khi một yêu cầu đang chờ thì
yêu cầu thứ hai không thể thay thế nó. Câu hỏi tiếp theo chỉ được đề xuất trong cuộc
trò chuyện: `agenticos.canFollowUp()` là false trong luồng chia sẻ, widget và ứng dụng,
nơi `followUp` không làm gì và trả về `false`, nhờ vậy bản vẽ đã lưu vẫn hoạt động.

**Bản đồ.** Khi đặt [`VISUAL_MAP_TILES`](configuration.md#published-artifacts), bản vẽ
hoặc ứng dụng có thể vẽ trên ô bản đồ thật: bản triển khai tải từng ô từ máy chủ đó và
phục vụ nó từ đường dẫn ô bản đồ của chính mình, `agenticos.map` cho biết ở đâu, và bộ
công cụ bản đồ vẽ hành trình lên đó với ghi nguồn của máy chủ bên dưới. Không có cài
đặt này, cùng lời gọi đó vẽ phác thảo các điểm dừng - các ghim và đường nối giữa chúng,
không có đường phố - và bản đồ có ô không tải được cũng vậy. Agent nói rõ điều này
trong câu trả lời: chưa kết nối máy chủ bản đồ nào, và quản trị viên bật bản đồ thật
bằng cài đặt này.
Hình ảnh bản đồ của một ứng dụng trong cuộc trò chuyện được vẽ ở trạng thái hoàn tất,
với mọi ghim đã ở đúng chỗ.

**Bản đồ thế giới không cần gì cả.** Với mọi thứ liên quan đến quốc gia - khách hàng theo quốc gia, văn phòng, tuyến đường giữa hai thành phố - `AOWorldMap` vẽ bản đồ SVG từ đường viền quốc gia do chính bản triển khai phục vụ: không cần máy chủ ô bản đồ, không cần mạng và không cần container bổ sung. Đây là mặc định cho bản đồ mới, kể cả hành trình giữa các thành phố. Agent tải đường viền quốc gia đi kèm và vẽ ghim cùng tuyến đường mà không cần cấu hình. Bản đồ cấp đường phố vẫn là tùy chọn do quản trị viên bật qua `VISUAL_MAP_TILES`; khi dịch vụ ô bản đồ không khả dụng, nên quay về bản đồ SVG này.

**Chọn hình thức.** Skill `visual-design` cho agent biết khi nào một bản vẽ thực sự là
câu trả lời đúng: văn bản cho một sự kiện hay lời khuyên, bảng Markdown cho giá trị
chính xác, `create_chart` cho các con số cần nhìn thấy - nên "giờ vẽ biểu đồ đi" sẽ
biến một bảng thành biểu đồ gốc - và một bản vẽ để giải thích cách một thứ vận động,
để tạo một công cụ dùng ngay lúc đó, hoặc để theo dõi các địa điểm trên bản đồ. Các mẫu
của skill là một sơ đồ, một trang giải thích có thanh trượt, một máy bay 3D với góc
chúc, nghiêng và lệch hướng, một máy tính và một hành trình. Cuộc trò chuyện trống với
agent biết vẽ sẽ mở ra với một gợi ý khởi đầu cho mỗi mẫu. Bật Hình minh họa trong
Builder cũng gắn luôn Biểu đồ.

**Tải xuống.** Tệp mở từ ổ đĩa không có khung bao quanh, nên bản tải xuống mang theo
những gì khung đã áp đặt. SVG giữ bản vẽ và mất những gì có thể chạy hoặc kết nối ra
ngoài: script, handler, tài liệu nhúng và mọi tham chiếu ra ngoài tệp. Trang mở với
chính sách của khung đứng trước mọi thứ nó đã viết, và tải các thư viện từ origin
artifact của bản triển khai này.

**Lưu thành ứng dụng.** *Lưu vào Ứng dụng* nhận một tiêu đề và một tên, cả hai đã được
điền sẵn, và xuất bản hình minh họa thành một phiên bản của ứng dụng thuộc agent có lượt
đã vẽ nó, trong môi trường mà lượt đó chạy, do người lưu sở hữu và ở chế độ riêng tư với
họ cho đến khi họ chia sẻ.
Máy chủ dựng lại hình minh họa từ bản ghi cuộc trò chuyện - đã áp dụng các lần chỉnh
sửa - thay vì lấy nội dung byte từ trình duyệt, nên ứng dụng đúng là thứ agent đã vẽ.
Lưu dưới một tên mà người đó đã có sẽ thêm một phiên bản vào ứng dụng đó, đây là cách
một bản chỉnh sửa của bản vẽ đã lưu cập nhật trang mà nó đã được chia sẻ. Việc lưu cần
`artifacts:edit`.

**Từ agent được ủy quyền.** Bản vẽ ở lại trong run đã tạo ra nó, nên agent làm việc với
vai trò được ủy quyền của một agent khác thì không vẽ: `draw` báo cho nó biết điều đó,
và nó mô tả hình ảnh trong kết quả để agent mà nó phục vụ vẽ vào cuộc trò chuyện.

## Ai có thể mở { #who-can-open-it }

Một ứng dụng mới ở chế độ **riêng tư** với người mà run xuất bản đã hành động thay mặt:
người trong cuộc trò chuyện, hoặc người tạo trình kích hoạt. Trang riêng tư cũng hiển
thị với các vai trò Chủ sở hữu, Quản trị viên, Builder và Vận hành viên: `artifacts:view`
của họ ở phạm vi `ALL`, nên họ mở được mọi trang trong tổ chức bất kể phạm vi hiển thị
và quyền được cấp (xem [phạm vi](permissions.md#scope)). Thành viên hoặc Người xem chỉ
mở được những gì được chia sẻ với họ. Bốn vai trò kia luôn thuộc nhóm người xem của
trang, và mọi phần công bố đều nêu tên họ.

Liên kết của trang - liên kết mà thẻ trong cuộc trò chuyện và câu trả lời của agent trỏ
tới - mở chính trang đó (từ thẻ trong cuộc trò chuyện, trong tab mới), lấp đầy cửa sổ bên dưới một dải thông tin có tiêu đề, phiên bản và
**Chia sẻ**. Không ai vào được chỉ nhờ liên kết đó: nó chỉ mở cho thành viên đã đăng
nhập mà các quy tắc bên dưới đã cho phép. Liên kết nêu tổ chức chứa ứng dụng
(`?org=`), nên thành viên của nhiều tổ chức sẽ vào đúng tổ chức.

Trong **Chia sẻ**, bất kỳ ai được phép quản lý ứng dụng đều có thể chia sẻ theo ba cách:

| Phạm vi | Cách thức | Ai |
|---|---|---|
| Những người cụ thể | Một quyền được cấp, ở mức `read`, `edit`, hoặc với trang là `edit_data` ("Được sửa, gồm cả dữ liệu") | Những thành viên đó, trong tổ chức này |
| Tổ chức | Phạm vi hiển thị đặt là toàn tổ chức | Mọi thành viên có vai trò tiếp cận được ứng dụng dùng chung |
| Bất kỳ ai có liên kết | **Tạo liên kết công khai** | Bất kỳ ai nắm địa chỉ, không cần tài khoản |

Chia sẻ và phạm vi hiển thị dùng cùng bảng điều khiển và cùng quy tắc như agent và
skill; xem [Quyền](permissions.md). Quản lý một ứng dụng - chia sẻ nó, liên kết công
khai và cài đặt của nó, khôi phục một phiên bản, xóa nó - cần `artifacts:edit` trên ứng
dụng đó, từ vai trò hoặc từ một quyền `edit` được cấp. Mở ứng dụng cần `artifacts:view`.

Agent không thể mở rộng phạm vi người đọc một trang. Nó xuất bản, và `share_artifact`
chỉ tạo một yêu cầu; một người sẽ quyết định ai được xem. Đó là lý do capability này
mặc định không yêu cầu phê duyệt: lần xuất bản đầu tiên là riêng tư, và những gì một
trang có binding hiển thị được kiểm soát bởi
[sự chấp thuận](#consent-the-owner-decides-who-reads-the-data) của chủ sở hữu.
Tác giả nào muốn một người phê duyệt mỗi lần xuất bản lại
một trang đã được chia sẻ, hoặc một trang có binding, thì đặt `tool_approval` trên
`publish_artifact` trong spec. Trang có binding chỉ có thể được xuất bản lại bởi run
hành động thay mặt một thành viên (xem [Dữ liệu trực tiếp](#live-data)).

### Chia sẻ một trang trực tiếp { #sharing-a-live-page }

Mở một [trang trực tiếp](#live-data) sẽ hiển thị dữ liệu của trang cho bất kỳ ai được
phục vụ trang đó, được đọc bằng quyền của chủ sở hữu chứ không phải quyền của chính
họ, nên mở rộng phạm vi người mở được trang là quyết định của chủ sở hữu. Chủ sở hữu,
hoặc Chủ sở hữu hay Quản trị viên của tổ chức thay mặt họ, mở rộng trực tiếp trong hộp
thoại Chia sẻ sau khi dữ liệu đã được xác nhận; mọi nỗ lực của người chỉnh sửa khác sẽ
trở thành một [yêu cầu](#share-requests). Thu hẹp thì mọi người chỉnh sửa đều làm được.

### Liên kết công khai { #the-public-link }

Liên kết công khai là `/a/<key>` trên chính địa chỉ của console, với một khóa ngẫu nhiên
192 bit - cùng quy tắc mà khóa của trang trò chuyện được lưu trữ tuân theo. Liên kết
không cho biết gì về người đã xuất bản hay tổ chức sở hữu nó.

**Thay liên kết** cấp một khóa mới, và khóa cũ ngừng mở được bất cứ thứ gì ngay lập
tức. **Tắt** gỡ liên kết. Cả hai đều được ghi vào nhật ký kiểm toán. Trang mà ai đó đang
mở sẵn vẫn hiển thị những gì nó đang có, nhưng tải lại trang, hoặc mở lại địa chỉ nội
dung của nó, sẽ trả về 404 ngay: địa chỉ nêu khóa của liên kết, và route kiểm tra khóa
đó ở mỗi lần tải. Thời hạn riêng của địa chỉ, `ARTIFACT_VIEW_TTL_SECONDS` (mặc định năm
phút), chỉ là giới hạn bên ngoài.

Thành viên bị thu hồi quyền cũng ở vị trí như trước: họ mất ứng dụng ở yêu cầu tiếp
theo, và trang họ đang mở sẵn chỉ còn lại tối đa trong cùng khoảng thời gian đó.

Bên dưới liên kết, **Chia sẻ** chứa các cài đặt của nó. Các cài đặt được giữ khi liên
kết được thay, và một liên kết bị tắt rồi bật lại vẫn giữ chúng:

| Cài đặt | Tác dụng |
|---|---|
| **Ngừng mở được sau** | Một ngày mà sau đó liên kết không mở được gì, như thể đã tắt |
| **Hiển thị** | Phiên bản mới nhất, hoặc một phiên bản đang được giữ được ghim lại để lần xuất bản mới không thay đổi những gì người có liên kết đã xem. Phiên bản được ghim không bao giờ bị dọn bỏ |
| **Mật khẩu** | Được hỏi trước khi trang mở. Liên kết không tiết lộ gì - không tiêu đề, không thời điểm xuất bản - cho đến khi nhập đúng. Được lưu dưới dạng băm, không bao giờ hiển thị lại; mọi lần thử đều tính vào giới hạn tần suất của liên kết. Đổi hoặc gỡ mật khẩu sẽ chấm dứt các địa chỉ đã mở bằng mật khẩu cũ: chúng không mang theo dữ liệu nào |
| **Trang web được phép embed** | Xem bên dưới |

Thẻ cũng cho biết liên kết đã được mở bao nhiêu lần và lần cuối là khi nào. Nó đếm số
lần mở, không đếm số người: không có gì về khách truy cập được lưu lại. Mọi thay đổi cài
đặt đều được ghi nhật ký kiểm toán, nêu những cài đặt nào đã thay đổi và không bao giờ
ghi mật khẩu.

### Nhúng vào trang web khác { #embedding-it-on-another-site }

Một trang công khai có thể được đặt vào một trang intranet, một wiki hoặc trang web của
khách hàng bằng `<iframe>`. Liệt kê các trang web trong **Trang web được phép embed** -
chỉ gồm scheme và host, `https://intranet.example.com`, hoặc `https://*.example.com`
cho các tên miền con của một trang - và sao chép **Mã embed** mà Chia sẻ khi đó hiển
thị.

Mã này đặt `/api/v1/artifact-embed/<key>` trên origin nội dung vào khung: một tài liệu
nhỏ của chính bản triển khai này, tài liệu này đặt trang vào khung trong cùng sandbox
như ở mọi nơi khác. Chính sách của nó chỉ cho phép các trang web được liệt kê đặt nó
vào khung, và chính sách riêng của trang chỉ cho phép tài liệu đó và console đặt trang
vào khung. Không liệt kê trang web nào thì không ai làm được. Trang có mật khẩu không
thể được nhúng - bản nhúng sẽ bảo mở trang trên trang riêng của nó - và không ai đăng
nhập bên trong một khung trên trang web của người khác.

Bản nhúng mang dữ liệu của trang theo cùng điều kiện như liên kết của trang; xem
[Dữ liệu trực tiếp trên liên kết công khai](#live-data-on-a-public-link). Thêm một
trang web sẽ mở rộng phạm vi người đọc dữ liệu đó, nên nó xóa sự chấp thuận dữ liệu.

### Dữ liệu trực tiếp trên liên kết công khai { #live-data-on-a-public-link }

Thời hạn của liên kết công khai cũng từ chối các token nội dung công khai đã cấp trước đó trước khi nội dung byte của tài liệu được tải. Token được cấp ngay trước thời điểm hết hạn không thể kéo dài liên kết đó thêm bằng thời hạn riêng của token. Token nội dung của thành viên vẫn được điều chỉnh bởi quyền truy cập của thành viên và thời hạn của token.

Một [trang có binding](#live-data) chỉ hiển thị bản ghi trên liên kết công khai và trong
các bản nhúng khi hai quyết định riêng biệt đã được đưa ra, và một bước kiểm tra thứ ba
được thỏa ở mỗi lần tải. Thiếu chúng, trang công khai hiển thị như khi xuất bản, với mọi
binding là `unavailable`.

1. **Tổ chức cho phép.** Chủ sở hữu hoặc Quản trị viên bật **Trang công khai có dữ liệu
   trực tiếp** trong cài đặt của tổ chức. Mặc định tắt, có cảnh báo trước khi bật, và
   phải được thay đổi khi đăng nhập với tư cách chính mình, không bao giờ thay mặt ai
   khác. Đây là công tắc ngắt khẩn cấp, không phải nút đặt lại: tắt nó sẽ ẩn dữ liệu
   trên mọi trang công khai và bản nhúng ở lần tải tiếp theo và để nguyên sự chấp thuận
   riêng của từng trang, nên bật lại sẽ khôi phục các trang mà sự chấp thuận vẫn còn hiệu lực.
2. **Chủ sở hữu trang xác nhận cho liên kết.** Trong cài đặt liên kết ở **Chia sẻ**,
   **Xác nhận dữ liệu** mở một màn hình cho thấy những gì sự chấp thuận của thành viên
   hiển thị - các truy vấn trang của phiên bản được phục vụ bằng lời, mọi bảng được liên
   kết mà chúng chạm tới - và ai đọc được: bất kỳ ai có liên kết, không cần tài khoản và
   không cần đăng nhập, có mật khẩu bảo vệ hay không, khi nào hết hạn và từng trang web
   nhúng. Chủ sở hữu, hoặc Chủ sở hữu hay Quản trị viên của tổ chức thay mặt họ, xác nhận
   khi đăng nhập với tư cách chính mình; một quyền `edit` là không đủ. Việc này cần liên
   kết đang bật, công tắc của tổ chức đang bật và
   [sự chấp thuận](#consent-the-owner-decides-who-reads-the-data) riêng cho thành viên
   đối với phiên bản đó. Bất kỳ người chỉnh sửa nào cũng có thể rút lại, khi đăng nhập
   với tư cách chính mình; Chủ sở hữu hoặc Quản trị viên không thể làm việc đó bằng cách
   mạo danh một người chỉnh sửa.
3. **Mọi điều kiện đều được thỏa ở mỗi lần tải.** Xem [khách truy cập ẩn danh nhận được gì](#what-an-anonymous-visitor-gets).

Lời xác nhận áp dụng cho phiên bản mà liên kết phục vụ - phiên bản được ghim, nếu không
thì phiên bản mà người xem chung của trang được phục vụ - và gắn với hai mã băm: dấu vân
tay của các truy vấn trang và mã băm của phạm vi liên kết tiếp cận (các trang web nhúng,
có đặt mật khẩu hay không, liên kết có bật hay không). Nó bị từ chối với lỗi xung đột nếu
một trong hai đã thay đổi sau khi màn hình được vẽ. Nó được ghi dưới tư cách thành viên
của chủ sở hữu, và được ghi nhật ký kiểm toán theo tên bảng và tên cột, không bao giờ
theo hàng.

#### Điều gì làm mất hiệu lực, và điều gì không { #what-voids-it-and-what-does-not }

Bất cứ điều gì mở rộng nhóm người xem hoặc thay đổi dữ liệu là của ai đều xóa sự chấp
thuận, được ghi nhật ký kiểm toán là `artifact.public_data_voided` kèm lý do. Bật lại
cần một lần xác nhận mới.

| Làm mất hiệu lực sự chấp thuận | Không ảnh hưởng |
|---|---|
| Tắt liên kết, hoặc lưu trữ trang | Thay khóa của liên kết: việc này thay đổi địa chỉ, không thay đổi dữ liệu |
| Gỡ mật khẩu | Đổi mật khẩu, thời hạn của liên kết, hoặc phiên bản được ghim |
| Thêm một trang web nhúng | Gỡ một trang web nhúng |
| Giao trang cho chủ sở hữu khác | Công tắc của tổ chức bị tắt |
| Rút lại sự chấp thuận của thành viên đối với dữ liệu | |

Một phiên bản được ghim khác, hoặc một lần xuất bản lại làm thay đổi truy vấn trang,
không làm mất hiệu lực sự chấp thuận nhưng khiến nó không còn áp dụng: dấu vân tay của
phiên bản được phục vụ không còn khớp, nên trang công khai không hiển thị dữ liệu cho
đến khi có người xác nhận lại. Liên kết đã hết hạn cũng không giữ được gì.

Chủ sở hữu và những người chỉnh sửa khác thấy lý do trên dải thông tin phía trên trang:
công tắc đang tắt, liên kết không phục vụ phiên bản nào, truy vấn đã thay đổi, chủ sở
hữu đã rời đi hoặc đã thay đổi, thiếu sự chấp thuận của thành viên hoặc liên kết đã hết
hạn.

#### Khách truy cập ẩn danh nhận được gì { #what-an-anonymous-visitor-gets }

Khách truy cập không được cho biết gì về lý do. Trước khi đọc bất cứ thứ gì, mỗi lần tải
kiểm tra rằng liên kết vẫn có đúng khóa mà địa chỉ đã được cấp cho, rằng nó chưa hết
hạn, rằng trạng thái mật khẩu đúng là trạng thái khi địa chỉ được mở, rằng phiên bản
vẫn là phiên bản mà liên kết phục vụ, rằng công tắc của tổ chức đang bật, và rằng sự
chấp thuận dữ liệu của trang cùng sự chấp thuận của thành viên vẫn còn hiệu lực. Nếu
bất kỳ điều kiện nào không thỏa, trang hiển thị với mọi binding là
`unavailable` và không có lý do.

Sau đó từng binding được kiểm tra riêng: chủ sở hữu vẫn phải là thành viên đang hoạt
động đọc được bảng, và bảng không được lệch khỏi truy vấn. Binding không qua bước này
là `unavailable`; các binding khác vẫn được tải.

Các bản ghi được ghi vào trang khi tải và phản ánh thời điểm tải đó. Trang công khai và
bản nhúng không có nút Làm mới và không có route dữ liệu, và trang không thể yêu cầu
thêm; khách truy cập tải lại để thấy thay đổi. Khóa đã bị thay hoặc bị gỡ trả về 404,
không phải một trang không có dữ liệu, còn mật khẩu đã đổi hoặc bị gỡ khiến địa chỉ cũ
nhận một trang không có dữ liệu.

#### Bộ nhớ đệm và mức trần { #the-cache-and-the-cap }

Một lần tải ẩn danh tốn các lượt đọc bảng, nên các lượt đọc được dùng chung. Bản ghi của
một binding được giữ trong 30 giây trong bộ nhớ của tiến trình API, với khóa là phiên
bản, binding, dấu vân tay của truy vấn và tư cách thành viên của chủ sở hữu - **không bao
giờ trong Redis**, vì chúng là bản ghi. Mọi điều kiện ở trên đều được kiểm tra trước khi
hỏi bộ nhớ đệm, nên một tổ chức đã tắt công tắc, một khóa đã bị thay hoặc một sự chấp
thuận đã bị rút lại có hiệu lực ngay, bất kể bộ nhớ đệm đang giữ gì. Lượt đọc thất bại
hoặc không khả dụng không bao giờ được giữ.

Bộ nhớ có giới hạn: `ARTIFACT_PUBLIC_DATA_CACHE_BYTES` (mặc định 32 MiB) và 64 lượt đọc
mỗi tiến trình, lượt ít được dùng gần đây nhất bị bỏ trước, và lượt đọc lớn hơn hạn mức
sẽ không được giữ. Ngoài ra, mỗi trang được đọc từ các bảng của mình
`RATE_LIMIT_ARTIFACT_PUBLIC_DATA_PER_MINUTE` lần mỗi phút (60) trên tất cả khách truy
cập. Một lần tải phải đọc từ bảng được tính một lần, nên một trang đông người truy cập
bị giới hạn bởi mức trần chứ không bởi số người xem. Vượt quá mức đó, hoặc khi tiến trình
đã phục vụ số lần tải dữ liệu tối đa cho phép, binding cần đọc sẽ trả về `unavailable`
cho khách truy cập đó.

## Trang được cô lập như thế nào { #how-the-page-is-isolated }

Một ứng dụng là HTML có chứa script, do một model viết ra, và model đó có thể đã đọc
phải nội dung độc hại. Nó được phục vụ sao cho không điều gì nó làm có thể chạm tới
console hay người đang xem nó:

- Nội dung byte đến từ một route riêng, `/api/v1/artifact-content/<token>`, route này
  không đọc cookie và không đọc phiên. Token được ký, chỉ định một phiên bản, và hết
  hạn sau vài phút. Token chỉ được cấp sau khi một quyền được cấp hoặc một liên kết
  công khai đã cho phép bên gọi.
- Mọi phản hồi nội dung đều mang `Content-Security-Policy: sandbox
  allow-scripts allow-modals`, không có `allow-same-origin`. Trang chạy trong một
  opaque origin, nên nó không thể đọc cookie, bộ nhớ lưu trữ hay trang của console, và
  một yêu cầu nó tạo ra sẽ không mang theo gì của người xem. Điều này vẫn đúng ngay cả
  khi ai đó mở riêng địa chỉ nội dung.
- Cùng chính sách đó đặt `default-src 'none'` và `connect-src 'none'`. Nguồn từ xa duy
  nhất mà nó nêu là đường dẫn riêng của bộ thư viện trên origin nội dung, cho script,
  style và font - và, trên bản triển khai có đặt `VISUAL_MAP_TILES`, hình ảnh từ đường
  dẫn ô bản đồ của chính nó,
  `/api/v1/artifact-content/tiles/{z}/{x}/{y}`. Route đó nhận ba con số, mỗi số được
  kiểm tra theo mức thu phóng mà nó có thể tồn tại, và tự tải ô bản đồ, nên trang không
  bao giờ biết được địa chỉ hay khóa của máy chủ ô bản đồ và không thể gửi cho máy chủ
  đó bất cứ thứ gì do nó chọn. `frame-ancestors` chỉ nêu console - và,
  với trang có liên kết công khai và các trang web nhúng, tài liệu embed và
  các trang web đó. Khung trong console mang cùng danh sách `sandbox` như một lớp khóa
  thứ hai.
- Không có `allow-popups`. `connect-src` không kiểm soát việc điều hướng, nên một liên
  kết mở cửa sổ mới sẽ là một cách gửi những gì trang hiển thị tới một địa chỉ do trang
  chọn. Thay vào đó, mọi trang được phục vụ đều nhận trước một script nền tảng ngắn: cú
  nhấp vào liên kết tới trang web khác trở thành một tin nhắn gửi tới khung cha. Console
  và trang công khai hiển thị địa chỉ đầy đủ và chỉ mở nó trong tab mới khi người dùng
  đồng ý; tài liệu embed làm tương tự trong một thanh bên dưới trang. Trang có thể tự
  gửi tin nhắn đó, nên đó là một yêu cầu và không bao giờ là một quyền - chính người
  đọc địa chỉ là người đứng giữa một trang bị prompt injection và địa chỉ mà nó định gửi
  số liệu tới. Một [câu hỏi tiếp theo](#visuals) cũng là loại yêu cầu như vậy: console
  hiển thị văn bản và một người gửi nó.
- Dữ liệu trực tiếp đến trang của thành viên theo hai cách, cả hai đều được quyết định
  cho từng người xem trên máy chủ. Khi tải, route nội dung ghi bản ghi của từng binding
  vào script nền tảng của trang cho thành viên mà địa chỉ có chữ ký nêu tên; một lần
  làm mới đến qua `postMessage` từ console, console lấy dữ liệu từ route dữ liệu bằng
  phiên của chính người xem. Yêu cầu của trang mang một nonce giúp console ghép mỗi phản
  hồi với đúng lần tải trang; đó là **cơ chế đối chiếu, không phải kiểm soát truy cập**.
  Liên kết công khai hoặc bản nhúng chỉ nhận dữ liệu khi tải, do máy chủ ghi vào, và
  không bao giờ yêu cầu dữ liệu: nó không có route dữ liệu và không có làm mới. Xem
  [dữ liệu trực tiếp trên liên kết công khai](#live-data-on-a-public-link) và
  [trang bảo mật](security.md#a-pages-data-and-its-address).
- Trang có thể yêu cầu khởi động một [quy trình](#actions) qua cùng cầu nối đó, bằng
  `agenticos.run`, và chỉ trình xem trang của console mới cung cấp việc này: địa chỉ
  mang quyền được yêu cầu, còn liên kết công khai, bản nhúng, bản xem trước và ảnh thu
  nhỏ từ chối lời gọi ngay lập tức. Yêu cầu một lần nữa **chỉ là yêu cầu**. Console chấp
  nhận nó từ khung của chính mình với nonce của lần tải đó, ghép nó với một hành động mà
  máy chủ đã liệt kê cho người xem này và phiên bản được phục vụ, và hỏi người dùng trong
  một hộp thoại trước khi bất cứ thứ gì bắt đầu. Khi đó run thuộc về họ, nên một trang bị
  prompt injection có thể khiến người dùng đọc một câu hỏi, nhưng không bao giờ trả lời
  thay họ.
- Một địa chỉ có chữ ký chỉ tải trang của nó tối đa vài lần mỗi phút, được đếm theo
  từng địa chỉ trước khi đọc bất cứ thứ gì. Console và trang công khai cấp một địa chỉ
  mới mỗi lần vẽ khung, và việc cấp địa chỉ qua liên kết công khai tự nó cũng bị giới
  hạn theo từng liên kết.

Danh sách **Ứng dụng** vẽ trang hiện tại của mỗi thẻ thành ảnh thu nhỏ trực tiếp
thông qua cùng loại khung, chỉ có script và không gì khác: không hộp thoại, không cửa sổ
bật lên, không biểu mẫu. Có script để một dashboard có biểu đồ do thư viện vẽ không hiện
thành khung vẽ trống trên thẻ của nó. Ảnh thu nhỏ là trơ - không nhận sự kiện con trỏ,
nằm ngoài thứ tự tab, ẩn với công nghệ hỗ trợ - và chỉ tồn tại khi thẻ của nó ở gần vùng
nhìn thấy, nên một danh sách dài chỉ chạy vài trang mà người đọc thấy được và dừng trang
đã cuộn đi.

Ngoài ra, bản triển khai có thể phục vụ nội dung từ một **tên miền đăng ký riêng biệt**
bằng cách đặt `ARTIFACT_ORIGIN` - ví dụ
`https://agenticos-content.example.net`, được định tuyến tới cùng API. Khi đó trang nằm
trên một trang web hoàn toàn khác. Opaque origin vốn đã cô lập trang, nên đây là biện
pháp tăng cường mà một cuộc đánh giá bảo mật có thể yêu cầu, không phải điều bắt buộc.
Đặt biến này cho backend và cho frontend, frontend sẽ thêm route nội dung của origin đó
vào `frame-src` của nó. Xem
[Cấu hình](configuration.md#published-artifacts).

## Lưu trữ một trang { #archiving-a-page }

Lưu trữ đưa một trang ra khỏi tầm của mọi người mà không làm mất nó. Người được phép
sửa trang chọn **Lưu trữ** từ menu **Thao tác khác** phía trên trang, và một hộp thoại
nói rõ việc đó sẽ làm gì trước khi có bất cứ thay đổi nào. Trang, các phiên bản, các
quyền được cấp và tên của nó đều được giữ. Không gì phục vụ trang cho đến khi nó được
khôi phục, từ chính trang đó. Việc lưu trữ được ghi nhật ký kiểm toán là
`artifact.archived`, và việc khôi phục là `artifact.unarchived`.

Trong khi trang bị lưu trữ, mọi đường dẫn lẽ ra hiển thị nó đều trả lời như thể nó
không tồn tại:

- **Console.** Chế độ xem và dữ liệu trực tiếp của trang bị từ chối, địa chỉ có chữ ký
  được cấp trước khi lưu trữ cũng vậy. Người đọc mở liên kết của trang được báo rằng nó
  không khả dụng. Người được phép sửa trang thấy thời điểm nó bị lưu trữ, kèm
  **Khôi phục** và **Xóa**.
- **Danh sách.** Danh sách Ứng dụng và widget trên dashboard bỏ qua trang. Chọn
  **Gồm cả đã lưu trữ** trên danh sách để thấy nó, được đánh dấu **Đã lưu trữ**. Chỉ
  những người được phép sửa trang mới thấy nó ở đó.
- **Liên kết công khai và bản nhúng.** Cả hai đều không mở được gì.
- **Agent.** `publish_artifact` từ chối tên đó với thông báo nêu rõ việc lưu trữ, nên
  run không thể bắt đầu một trang thứ hai dưới tên đó. `read_artifact`,
  `preview_artifact` và `list_artifacts` coi như trang không tồn tại. Run không được
  phép sửa trang chỉ được báo rằng tên đó không thuộc quyền nó thay đổi.

Lưu trữ sẽ tắt liên kết công khai, được ghi nhật ký kiểm toán là
`artifact.public_link_disabled`, và xóa [sự chấp thuận dữ liệu](#what-voids-it-and-what-does-not)
của liên kết. Khôi phục không bật lại cái nào trong hai thứ đó. Địa chỉ đã gửi đi trước
khi lưu trữ vẫn vô hiệu cho đến khi có người tạo địa chỉ mới từ **Chia sẻ**. Thời hạn,
phiên bản được ghim, mật khẩu và các trang web nhúng của liên kết được giữ lại cho việc
đó.

Qua API, `POST /api/v1/artifacts/{id}/archive` lưu trữ một trang, và lưu trữ lại lần
nữa không thay đổi gì. `POST /api/v1/artifacts/{id}/unarchive` khôi phục trang, và trả
về `400` cho trang không bị lưu trữ. Cả hai đều yêu cầu quyền sửa trang đó, kể cả quyền
được cấp. `GET /api/v1/artifacts` chỉ liệt kê các trang đã lưu trữ, cho những người được
phép sửa chúng, khi có `include_archived=true`, và `archived_at` trên mỗi trang cho biết
thời điểm nó bị lưu trữ.

## Theo dõi một trang { #following-a-page }

**Theo dõi** trên thanh của trang sẽ đặt một thông báo vào hộp thư đến của bạn mỗi khi
trang có phiên bản mới - agent đã xuất bản lại với nội dung khác, hoặc ai đó đã khôi
phục một phiên bản cũ hơn. Lần xuất bản lại không thay đổi gì thì không báo cho ai, nên
một lịch chạy không tìm thấy gì mới sẽ im lặng. Người có run hoặc lần khôi phục tạo ra
phiên bản không được báo về thay đổi của chính mình.

Theo dõi không cấp quyền truy cập. Bất kỳ ai mở được trang đều có thể theo dõi nó, và
người theo dõi mất quyền truy cập sẽ ngừng nhận thông báo mà không cần bỏ theo dõi. Hộp
thư đến kiểm tra lại quyền truy cập khi được đọc, nên thông báo về một trang bạn không
còn được mở sẽ biến mất cùng quyền truy cập đó. Thông báo cũng có thể được gửi qua email;
tắt một trong hai kênh trong **Cài đặt → Thông báo → Ứng dụng được cập nhật**.

## Lưu giữ và xóa { #retention-and-deletion }

Ứng dụng là một [loại lưu giữ](governance.md#the-classes) riêng, được tính từ **lần xuất
bản gần nhất** - một báo cáo được xuất bản lại hằng tuần vẫn còn hiệu lực bất kể phiên
bản đầu tiên cũ đến đâu. Như mọi loại lưu giữ khác, ứng dụng được giữ vô thời hạn cho
đến khi tổ chức hoặc bản triển khai đặt một thời hạn.

Xóa một ứng dụng - thủ công hoặc do chính sách lưu giữ - sẽ gỡ mọi phiên bản, nội dung
byte đã lưu, các quyền được cấp và liên kết công khai của nó. Trang đã lưu trữ cũng bị
tính tuổi và bị xóa như mọi trang khác. Xóa agent không xóa
các ứng dụng của nó: chúng vẫn đọc được và chỉ đơn giản là không có người xuất bản. Xóa
một môi trường có tên cũng làm tương tự với các trang đã xuất bản từ môi trường đó, nên
chúng không bao giờ rơi vào trang cùng tên của môi trường mặc định. Xóa tổ chức sẽ gỡ
chúng. Ứng dụng của một người đã bị xóa vẫn còn và mất chủ sở hữu, giống như agent và
skill của người đó.

Nội dung byte nằm trong [kho lưu trữ tệp](configuration.md#uploaded-files-at-rest) của
bản triển khai, dưới `artifacts/<organization>/<artifact>/`.

## Hạn chế { #limitations }

- **Mỗi phiên bản là một tài liệu tự chứa.** Không có gói nhiều tệp, và không có mạng từ
  bên trong trang ngoài bộ thư viện được phục vụ và [dữ liệu trực tiếp](#live-data) mà
  console trao cho trang.
- **Dữ liệu trực tiếp có giới hạn.** Năm binding, mỗi binding 1.000 bản ghi và khoảng 5
  giây mỗi lần tải; xem [giới hạn](#limits). Dữ liệu không được gắn binding là trang như
  khi xuất bản, và chỉ thay đổi khi agent xuất bản lại.
- **Mọi người đều đọc dữ liệu theo góc nhìn của chủ sở hữu.** Truy vấn trang được đọc
  bằng quyền của chủ sở hữu, nên trang chỉ dành cho dữ liệu mà mọi người mở được trang
  đều được phép xem. Truy vấn trang không có tìm kiếm văn bản tự do, không có bộ lọc
  theo từng người xem như "tôi" hay "hôm nay", và không có giới hạn theo hàng hay cột
  nào ngoài chính truy vấn.
- **Liên kết công khai hoặc bản nhúng chỉ nhận dữ liệu sau hai lần xác nhận.** Tổ chức
  phải cho phép và chủ sở hữu trang phải xác nhận cho liên kết; cho đến lúc đó, trang có
  binding hiển thị "unavailable" ở đó. Những gì nó hiển thị phản ánh thời điểm tải, không
  có làm mới, cũ tối đa 30 giây, và được đọc bằng quyền của chủ sở hữu cho những người mà
  chủ sở hữu không biết. Bản triển khai nào không chấp nhận được điều đó thì để công tắc
  tắt. Xem [dữ liệu trực tiếp trên liên kết công khai](#live-data-on-a-public-link).
- **Trang chỉ hành động thông qua các hành động đã khai báo.** Biểu mẫu hay nút bấm không
  có nơi nào để gửi những gì chúng thu thập, ngoại trừ việc khởi động một trong tối đa
  năm quy trình mà người xuất bản đã khai báo, được người dùng xác nhận mỗi lần và chạy
  dưới danh nghĩa họ. Trang không thể tự gọi API, ghi bản ghi hay gửi tin nhắn, và chỉ
  nhận lại trạng thái và câu trả lời của run. Xem [hành động](#actions).
- **Trang đang mở vẫn tồn tại sau khi quyền bị thu hồi thêm một khoảng bằng thời hạn của
  địa chỉ có chữ ký**, mặc định năm phút. Tắt liên kết công khai hoặc thay khóa của nó sẽ
  chấm dứt trang ở lần tải tiếp theo.
- **Liên kết bên trong trang phải hỏi trước.** Nó mở trong tab mới sau khi người dùng
  đồng ý; bản thân trang không thể mở cửa sổ hay điều hướng console.
- **Bản nhúng cần liên kết công khai và không có mật khẩu.** Thành viên không thể đăng
  nhập bên trong khung của trang web khác.
- **Phiên bản đã gỡ là mất hẳn.** Cuộc trò chuyện liên kết tới một phiên bản cũ hơn
  khoảng được giữ chỉ có thể đề xuất phiên bản mới nhất.
- **Không có trình hiển thị thì agent không thấy trang của mình.** Cảnh báo khi xuất bản
  đọc markup và không thể biết trang trông thế nào. Khi có trình hiển thị, hình ảnh là
  của một Chromium chạy không giao diện: font và kích thước có thể hơi khác so với trình
  duyệt của người đọc.
- **Hình minh họa chỉ được vẽ trong trò chuyện trên web và luồng chia sẻ.** Ứng dụng
  trò chuyện nhận hình ảnh của nó khi `VISUAL_RENDER_CDP_URL` chỉ định một trình duyệt,
  và nhận tiêu đề của nó trong trường hợp ngược lại; widget và bản nhúng trên trang web
  khác hiển thị tiêu đề.
- **Luồng chia sẻ hiển thị mười hai hình minh họa mới nhất**, và tổng dung lượng của
  chúng không quá 16 MB. Bất kỳ ai có liên kết đều mở được bao nhiêu lần tùy thích, nên
  mỗi lần xem phải có giới hạn; lượt nào vượt quá một trong hai giới hạn vẫn giữ văn
  bản và không hiển thị bản vẽ.

## Tóm tắt { #recap }

- Một capability, năm công cụ: `publish_artifact`, từ tệp trong workspace, truyền trực
  tiếp hoặc dưới dạng chỉnh sửa; `read_artifact` để đọc lại trang; `list_artifacts` để
  tìm trang; `preview_artifact` để xem trang được vẽ ra, kèm các lỗi; và `share_artifact`
  để yêu cầu chia sẻ trang.
- Agent, môi trường và tên tạo nên danh tính; xuất bản lại giữ nguyên liên kết và thêm
  một phiên bản, và mọi phiên bản đang được giữ đều có thể khôi phục.
- Mặc định là riêng tư; được chia sẻ qua quyền cấp, cho toàn tổ chức hoặc bằng liên kết
  công khai, do một người thực hiện. Liên kết công khai có thể hết hạn, ghim một phiên
  bản, yêu cầu mật khẩu và được nhúng trên các trang web được liệt kê.
- Trang có thể gắn binding với một truy vấn trang - một bảng, bộ lọc, cách sắp xếp, giới
  hạn và các trường - và hiển thị dữ liệu trực tiếp, đọc tại thời điểm xem bằng quyền
  của chủ sở hữu, chỉ sau khi chủ sở hữu đã xác nhận chia sẻ, và không bao giờ được lưu
  trong trang. Bất kỳ ai có quyền sửa đều có thể rút lại sự chấp thuận đó; mở rộng phạm
  vi người mở được trang có binding là quyền của chủ sở hữu, hoặc phải qua yêu cầu.
  Liên kết công khai hoặc bản nhúng chỉ hiển thị dữ liệu khi Chủ sở hữu hoặc Quản trị
  viên đã cho phép đối với tổ chức và chủ sở hữu trang đã xác nhận cho liên kết, và việc
  xóa nhóm người xem của liên kết sẽ xóa lời xác nhận đó.
- Trang có thể khai báo tối đa năm quy trình mà agent đã gắn; các nút của trang yêu cầu
  console khởi động một quy trình bằng `AO.run`, và người xem xác nhận mỗi run trong một
  hộp thoại nêu tên quy trình thật và hiển thị mọi giá trị. Run là của người xem, với
  trình kích hoạt `app`, và trang chỉ đọc lại trạng thái và câu trả lời của nó.
- Chủ sở hữu có thể giao trang cho thành viên khác, người này phải xác nhận lại dữ liệu
  của trang.
- Một hợp đồng trang ngắn trong chỉ dẫn của mọi agent có capability Ứng dụng, và cảnh báo
  trong kết quả xuất bản cho những gì trông có vẻ sai trong markup.
- Được phục vụ từ một route không dùng cookie trong một opaque origin, không có mạng
  ngoài bộ thư viện riêng của bản triển khai, các liên kết hỏi trước khi mở, và tùy chọn
  một tên miền riêng.
- Lưu trữ giữ lại trang nhưng không phục vụ gì của nó, liên kết công khai bị tắt, cho đến
  khi người được phép sửa khôi phục nó.
- Một loại lưu giữ riêng, được tính từ lần xuất bản gần nhất.

## Tải bản xem trước và chia sẻ { #preview-loading-and-sharing }

Bản xem trước trong cuộc trò chuyện giữ sẵn chỗ trong lúc trình hiển thị hình minh họa hoặc ảnh thu nhỏ của Ứng dụng đang tải. Chúng chỉ hiện dần lên khi việc hiển thị hoặc giải mã hình ảnh hoàn tất; tùy chọn giảm chuyển động sẽ tắt hiệu ứng này. Danh sách Ứng dụng dùng ảnh thu nhỏ tĩnh đã lưu cache, riêng cho từng phiên bản, thay vì chạy lại mọi Ứng dụng khi quay lại danh sách.

Lỗi tạm thời và hết thời gian chờ của trình hiển thị được tự động thử lại tối đa hai lần với độ trễ tăng dần. Trình hiển thị chưa được cấu hình và truy cập bị từ chối thì không được thử lại. Quay lại một thẻ hoặc thay đổi trạng thái hiển thị của nó không khởi động lại số lần thử lại đã dùng hết. Hình ảnh thành công vẫn được lưu cache cho phiên bản được cấp quyền của nó.

Skill Ứng dụng bao gồm bộ slide HTML tương tác, style in ra PDF và các ví dụ thành phần có thể tái sử dụng. Xuất PDF cần trình hiển thị đã được cấu hình; bản xem trước chỉ kiểm tra hợp lệ không chứng minh được rằng script đã chạy thành công. Hãy dùng bản xem trước được hiển thị thật để kiểm tra biểu đồ, bảng và nội dung tương tác. Không bao gồm xuất ra PowerPoint.

Công cụ MCP của nền tảng `create_app_public_link` yêu cầu quyền sửa và xác nhận rõ ràng rằng Ứng dụng được phép chia sẻ công khai. Nó dùng lại liên kết đã có và giữ nguyên mật khẩu, thời hạn và phiên bản được ghim của liên kết. Dữ liệu trực tiếp cần sự chấp thuận riêng của chủ sở hữu. Một lời gọi chỉ thành công khi API xác nhận URL công khai.

Ví dụ bản trình bày đi kèm dùng năm bố cục khác nhau: trang bìa có minh họa, chỉ số lớn, so sánh, trình tự và quyết định. Ví dụ báo cáo tính lại một số tổng được chọn và biểu đồ của nó từ cùng các số đếm. Thiết kế hình minh họa cũng bao gồm một studio sản phẩm dựng theo thủ tục với các khối vát cạnh, chất liệu hoàn thiện, ánh sáng studio cục bộ, tách rời lắp ráp, các góc nhìn có tên và phương án dự phòng khi không có WebGL. Đây là các ví dụ HTML có thể điều chỉnh, không phải chức năng xuất PowerPoint hay mô hình sản xuất. Các tổ chức hiện có nhận bản sửa đổi của skill qua quy trình cập nhật và xem xét thư viện thông thường; các bản sao đã chỉnh sửa cục bộ vẫn được bảo vệ.
