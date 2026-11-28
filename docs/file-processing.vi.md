---
source_sha: "b0a1ea4798cd"
---

# Xử lý tệp { #file-processing }

Tài liệu này mô tả cách tệp được xử lý trong hai bối cảnh: tệp tải lên trong
trò chuyện, thuộc về người đã tải lên, và việc nạp tài liệu vào RAG, thuộc về một
bộ tài liệu và chỉ mở cho
[người có quyền truy cập bộ tài liệu đó](#who-may-reach-a-collection).

## Tệp tải lên trong trò chuyện { #chat-file-uploads }

Khi người dùng tải một tệp lên trong giao diện trò chuyện, quy trình sau sẽ chạy:

### Luồng xử lý { #flow }

```mermaid
flowchart TD
    U["Upload<br/><code>POST /api/v1/files/upload</code>"] --> V["Validate<br/>MIME against the allowed list, size limit"]
    V --> C["Classify<br/>image · pdf · docx · spreadsheet · document · presentation · email · text"]
    C --> P["Parse<br/>extract text — images skip this"]
    P --> S["Store<br/><code>media/{user_id}/</code>"]
    S --> R["Record<br/>a <code>ChatFile</code> row"]
    R --> L["Link<br/>attached to the message by <code>message_id</code>"]
    L --> D["Display<br/>a card per attachment: name, excerpt, type, size"]
```

Phản hồi của yêu cầu tải lên có trường `preview` — ba dòng đầu của văn bản đã
trích xuất, tối đa 240 ký tự — để thẻ tệp hiển thị được *nội dung* bên trong tệp
chứ không chỉ tên tệp. Trình duyệt không tự tạo được phần này: một tệp PDF chỉ là
chuỗi byte cho tới khi dịch vụ này phân tích nó, và sau khi yêu cầu tải lên trả về,
phía client chỉ giữ một id và một tên tệp. Giá trị là `null` với ảnh và với tệp
không trình phân tích nào đọc được; khi đó thẻ không có đoạn trích chỉ hiển thị ảnh
thu nhỏ hoặc tên tệp.

### Công việc chặn chạy ngoài vòng lặp xử lý yêu cầu, trên pool riêng { #the-blocking-work-runs-off-the-request-loop-on-its-own-pool }

Phân tích một tệp tải lên — PyMuPDF đọc từng trang, openpyxl đọc từng ô, giải mã
toàn bộ tệp — và đọc hay ghi các byte của tệp đều là thao tác chặn, không có điểm
tạm dừng nào. Vì vậy chúng chạy trên một luồng riêng thay vì trên vòng lặp xử lý
yêu cầu; nếu không, một tệp tải lên lớn sẽ làm đứng mọi yêu cầu khác và mọi luồng
phát của agent trên worker đó.

Chúng chạy trên một pool **riêng, có giới hạn** (`app/core/blocking.py`, kích thước
do `FILE_IO_MAX_WORKERS` quy định), không phải executor mặc định dùng chung của
`asyncio`. Executor đó còn đảm nhận việc băm mật khẩu bằng `bcrypt` và phân giải
DNS cho host được ghim, nên một đợt tải lên dồn dập không được phép chiếm hết worker
ở đó, khiến việc đăng nhập và các yêu cầu ra ngoài phải xếp hàng sau một hàng đợi
bộ đệm tải lên không giới hạn
([#1108](https://github.com/vstorm-co/agenticos/issues/1108)).

Thao tác ghi cũng **an toàn khi bị hủy**. Executor không thể ngắt một lệnh
`write_bytes` đang chạy, nên một lần tải lên bị hủy sẽ chờ thao tác ghi xong rồi xóa
tệp nó đã tạo — bên gọi không bao giờ nhận được đường dẫn lưu trữ, nên nếu không làm
vậy, nó không thể ghi nhận cũng không thể dọn tệp mồ côi đó.

### Cả trang là vùng thả tệp { #the-whole-page-is-the-drop-target }

Tệp được kéo vào khung trò chuyện được nhận ở **bất kỳ đâu trên trang**, không chỉ
trên ô soạn tin. Trước đây ô soạn tin là vùng thả duy nhất, khiến việc đính kèm
thành trò chơi nhắm trúng một dải cao vài centimet — và trượt thì không phải là
không có chuyện gì: mặc định của trình duyệt với tệp được thả là *mở* nó, nên tab
rời khỏi cuộc trò chuyện cùng mọi thứ đang gõ dở. Chính lệnh `preventDefault` cho
phép trang nhận tệp cũng là thứ ngăn trình duyệt chiếm lấy nó, nên lắng nghe trên
cửa sổ giải quyết cả hai vấn đề cùng lúc.

Khi có tệp đang được kéo trên trang, một lớp phủ che trang: nền được làm mờ, một
thẻ viền nét đứt ở giữa, trên đó ghi giới hạn kích thước cho mỗi tệp — một video
60MB bị từ chối *sau khi* kéo thả là một vòng đi về chẳng ai cần. Lớp phủ được
portal vào body thay vì định vị theo ô soạn tin, vì `fixed` được tính theo phần tử
tổ tiên gần nhất có transform, và chỉ một `backdrop-blur` trên một phần tử bao bên
trên cũng sẽ lặng lẽ thu lớp phủ lại thành một góc nhỏ.

Có hai việc nó cố ý không làm. Thao tác kéo mang theo thứ **khác** ngoài tệp —
đoạn văn bản được chọn, một liên kết, một hàng kéo được của chính ứng dụng — được để
yên hoàn toàn, thậm chí không bị chặn. Và không gì được nhận khi ô soạn tin đang bị
vô hiệu hóa: một cuộc trò chuyện đã lưu trữ, một run đang chờ phê duyệt. Việc lớp
phủ không xuất hiện chính là tín hiệu cho biết điều đó.

### Dán đoạn văn bản dài sẽ thành tệp { #a-long-paste-is-a-file }

Dán hơn **2000 ký tự** vào ô soạn tin sẽ tải đoạn văn bản lên dưới dạng
`pasted-<date>.txt` thay vì chèn vào ô. Ô nhập không bị thay đổi, nên câu hỏi được
gõ ngay cạnh thứ mà nó hỏi về, và bản ghi cuộc trò chuyện chứa một tệp đính kèm
thay vì một bong bóng tin nhắn khổng lồ.

Ngưỡng này là toàn bộ thiết kế. Ai dán một đoạn văn rồi nhấn enter là muốn đoạn đó
*chính là* tin nhắn, nên ngưỡng nằm trên mọi thứ người ta dán vào như một câu hỏi
— khoảng 350 từ — và dưới mọi tài liệu. Dưới ngưỡng, không có gì thay đổi: văn bản
vẫn vào ô nhập như trước nay.

Sau đó nó là một tệp đính kèm `text/plain` bình thường và mọi điều bên dưới áp dụng
nguyên vẹn cho nó, và đó chính là mục đích: agent có workspace nhận đoạn dán như
một tệp có thể mở, còn agent không có workspace nhận văn bản trong prompt.

### Các loại tệp được hỗ trợ { #supported-file-types }

| Nhóm | Kiểu MIME | Phần mở rộng | Cách xử lý |
|----------|-----------|------------|------------|
| **Ảnh** | image/jpeg, image/png, image/webp, image/gif | .jpg, .png, .webp, .gif | Lưu nguyên trạng. Gửi tới LLM dưới dạng `BinaryContent` để phân tích hình ảnh. |
| **TIFF** | image/tiff | .tiff, .tif | Lưu nguyên trạng; chuyển thành (các) trang PNG tại thời điểm hiển thị cho model, tối đa `CHAT_TIFF_MAX_INLINE_PAGES` trang. Không hiển thị trực tiếp trong trình duyệt — được phục vụ dưới dạng tải xuống. |
| **PDF** | application/pdf | .pdf | Trích xuất văn bản bằng trình phân tích PDF đã cấu hình. Nối vào prompt làm ngữ cảnh. |
| **DOCX** | …wordprocessingml.document | .docx | Trích xuất đoạn văn bằng `python-docx`. Nối vào prompt làm ngữ cảnh. |
| **DOC** | application/msword | .doc | Chuyển thành văn bản qua một tiến trình con LibreOffice (`soffice`) được quản lý. Cần có LibreOffice trong image; nếu không có, văn bản được báo là không khả dụng. |
| **Bảng tính** | …spreadsheetml.sheet, …ms-excel.sheet.macroEnabled.12, application/vnd.ms-excel, …opendocument.spreadsheet | .xlsx, .xlsm, .xls, .ods | Đọc mọi trang tính, kèm tên, các hàng phân tách bằng tab — `openpyxl` cho OOXML, `xlrd` cho `.xls` cũ, `odfpy` cho `.ods`. Nối vào prompt làm ngữ cảnh. |
| **Bản trình chiếu** | …presentationml.presentation, …opendocument.presentation | .pptx, .odp | Văn bản trong shape, ô bảng và ghi chú slide qua `python-pptx` (`.pptx`) hoặc `odfpy` (`.odp`). Nối vào prompt làm ngữ cảnh. |
| **Tài liệu (OpenDocument)** | …opendocument.text | .odt | Đoạn văn qua `odfpy`. Nối vào prompt làm ngữ cảnh. |
| **Email** | application/vnd.ms-outlook | .msg | Đọc tiêu đề và nội dung từ các luồng OLE/MAPI qua `olefile` (BSD); tệp đính kèm nhúng bên trong được liệt kê theo tên, không đọc đệ quy. Nối vào prompt làm ngữ cảnh. |
| **Văn bản** | text/plain, text/markdown, text/csv, text/html, text/xml, application/xml, application/json | .txt, .md, .csv, .html, .xml, .json | Giải mã UTF-8 trực tiếp (XML theo BOM/bảng mã nó khai báo). Nối vào prompt làm ngữ cảnh. |
| **Tệp nén** | application/zip, application/x-zip-compressed, application/gzip, application/x-gzip | .zip, .tar.gz, .tgz | Đọc toàn bộ khi tải lên và bị từ chối nếu không an toàn (xem [Tệp nén](#archives)). Văn bản của nó là danh sách những gì nó chứa. Được giải nén vào workspace; agent không có workspace sẽ từ chối. |

### Tệp đính kèm đi đâu tùy vào agent { #where-an-attachment-goes-depends-on-the-agent }

Cột "nối vào prompt" ở trên là điều xảy ra với agent **không có workspace**, và đó
là toàn bộ tệp, ở mọi lượt. Một báo cáo hai trăm trang tốn toàn bộ lượng token của
nó khi người dùng hỏi câu đầu tiên và tốn lại lần nữa khi họ hỏi "thế còn tháng Ba
thì sao"; một tệp CSV năm mươi megabyte thì không thể đính kèm được.

Agent có [capability `sandbox`](reference/capabilities.md#files-shell) nhận tệp
thay vì văn bản:

| Tệp đính kèm | Không có workspace | Có workspace |
|---|---|---|
| text, csv, md, json, xml | văn bản đã phân tích được dán trực tiếp | ghi vào `uploads/`, tin nhắn mang một tham chiếu và 20 dòng đầu |
| pdf, docx, spreadsheet, document, presentation, email | văn bản đã phân tích được dán trực tiếp | ghi vào `uploads/`, kèm văn bản đã trích xuất bên cạnh trừ khi runtime đọc được tệp gốc (`email` luôn có — `lit` không đọc được `.msg`); tham chiếu và 20 dòng đầu |
| image | `BinaryContent` | `BinaryContent` **và** được ghi ra; tham chiếu nêu đường dẫn |
| tiff | (các) trang PNG dưới dạng `BinaryContent`, có ghi chú về giới hạn số trang | ghi tệp `.tiff` gốc; hiển thị (các) trang PNG, có ghi chú về giới hạn số trang |
| archive (`.zip`, `.tar.gz`) | bị từ chối: model được báo rằng agent không có workspace để giải nén, và không phần nào của tệp được dán vào | giải nén vào `uploads/<id>-<name>/`; tham chiếu nêu thư mục và liệt kê phần đầu của cây thư mục |

Nếu workspace không khả dụng khi một ảnh được đính kèm, model vẫn nhận ảnh trực
tiếp trong giới hạn byte cho mỗi ảnh và cho mỗi lượt. Prompt giải thích rằng
workspace không khả dụng.

### Tệp nén { #archives }

Một tệp `.zip` hoặc `.tar.gz` là cách đưa một repository, hay bất kỳ thư mục tệp
nào, cho agent. Nền tảng giải nén nó trên máy chủ, trước khi agent chạy, thay vì
đưa tệp nén cho agent tự giải nén. Một workspace lưu trữ không có shell để chạy
`unzip`, một image sandbox không chắc có lệnh đó, và tệp nén là một cách đã biết để
ghi ra ngoài thư mục. Một bước kiểm tra trên máy chủ thì kiểm thử được; còn một
agent chạy `tar -xf` trên thứ nó được đưa thì không.

Tệp nén được đọc toàn bộ khi tải lên. Yêu cầu tải lên bị từ chối với mã 400, và
không gì được lưu, khi:

- đường dẫn của một thành phần dẫn ra ngoài tệp nén (`../`), bắt đầu từ gốc
  (`/etc/x`) hoặc từ một ổ đĩa (`C:/`), chứa dấu gạch chéo ngược hoặc ký tự điều
  khiển;
- một thành phần là symlink, hard link, tệp thiết bị hoặc FIFO;
- cùng một đường dẫn xuất hiện hai lần, hoặc vừa là tệp vừa là thư mục;
- một thành phần bị mã hóa, hoặc tệp không đúng là loại tệp nén mà tên của nó cho
  biết;
- nó chứa hơn `WORKSPACE_ARCHIVE_MAX_ENTRIES` tệp và thư mục (5000), giải nén ra
  hơn `WORKSPACE_ARCHIVE_MAX_BYTES` (200 MiB), hoặc giải nén ra lớn hơn
  `WORKSPACE_ARCHIVE_MAX_RATIO` lần kích thước của chính nó (100) — một quả bom
  giải nén. Kích thước được đo trong lúc đọc các thành phần, không lấy từ phần đầu
  của tệp nén, vốn có thể sai;
- một tệp trong đó giải nén ra hơn `WORKSPACE_ARCHIVE_MAX_MEMBER_BYTES`
  (50 MiB), vì mỗi lần giải nén chỉ giữ một tệp trong bộ nhớ.

Giới hạn tải lên, `CHAT_MAX_UPLOAD_SIZE_MB`, áp dụng cho chính tệp nén.

Với agent có workspace, các thành phần được ghi vào
`uploads/<8 ký tự hex đầu của id tệp>-<tên tệp nén không có .zip>/`, giữ nguyên
cấu trúc thư mục — `repo.zip` chứa `repo/src/app.py` sẽ thành
`uploads/3f2a1b9c-repo/repo/src/app.py`. Tham chiếu nêu thư mục đó và bắt đầu bằng
những dòng đầu của danh sách thành phần. Các thành phần được ghi lần lượt từng cái,
nên mỗi lúc chỉ có một thành phần trong bộ nhớ. Nếu workspace từ chối một thao tác
ghi giữa chừng, hoặc lượt bị dừng trong lúc giải nén, thư mục sẽ bị xóa: model được
báo rằng không ghi được tệp nén, và một cây thư mục giải nén dở không bao giờ bị
coi là đầy đủ.

Agent không có workspace thì không có chỗ để giải nén. Model được báo rằng nó không
mở được tệp nén và không được đưa danh sách thành phần, vì một danh sách đường dẫn
sẽ cho phép nó trả lời câu hỏi về mã nguồn mà nó không đọc được.

Để lấy tệp ra lại, bảng **Tệp** của cuộc trò chuyện cho tải từng thư mục, và cả
workspace, dưới dạng `.zip` — xem
[Sandbox: tải một thư mục xuống](sandbox.md#downloading-a-folder-as-a-zip).

**Lượt sau vẫn còn tệp.** Những gì tệp đính kèm thêm vào prompt - đoạn dán, hoặc
tham chiếu và phần đầu của nó - được giữ cạnh tin nhắn và phát lại cùng lịch sử,
nên câu "thế còn tháng Ba thì sao" tới một model vẫn biết là tệp ở đó. Một bức ảnh
được nêu tên trong lịch sử đó thay vì gửi lại; agent cần xem lại ảnh sẽ yêu cầu nó,
hoặc mở nó từ `uploads/` khi có workspace.

**Tệp của một lượt bị dừng được lượt sau đặt lại.** Tệp gắn với tin nhắn đi kèm nó
trước khi run bắt đầu, nên không thể đính kèm lại. Nếu run trả lời tin nhắn đó kết
thúc mà không hoàn tất — thất bại, bị hủy, hoặc bị dừng bởi budget hay bộ chặn vòng
lặp — thì lượt kế tiếp của cùng agent đó cho cùng người đó trong cùng cuộc trò
chuyện sẽ ghi lại tệp vào `uploads/` (kèm văn bản đã trích xuất, khi workspace
không đọc được tệp gốc, và chỉ văn bản đó nếu chỉ văn bản bị thiếu) trước lần đầu
dùng workspace: ngay lập tức với workspace lưu trữ, ở lần dùng đầu tiên với sandbox.
Run được dặn phải liệt kê `uploads/` trước khi nói một tệp bị thiếu, và phải nói
rằng không đặt lại được tệp nếu tệp vẫn không có ở đó.

Chỉ tệp của chính người đó được đặt lại, chỉ từ các lượt bị gián đoạn của agent đó,
tối đa 50 tệp mới nhất, và chỉ cho tới khi agent đó hoàn tất một lượt cho cùng
người đó, lượt này bắt đầu sau khi lượt bị gián đoạn kết thúc và thực sự đi tới bước
chuẩn bị tệp đính kèm trong workspace của nó.
Một lượt hoàn tất mà không có workspace, hoặc không dùng sandbox của nó, sẽ để khoảng thời gian này còn mở. Một lượt chạy bằng khóa API, cho
khách truy cập widget, hoặc được người khác giải phóng khỏi phê duyệt không kết thúc
khoảng thời gian đó. Tệp bị gỡ sau đó vẫn bị gỡ.

Một số tệp không được đặt lại: tệp của lượt bị guardrail chặn, vì guardrail đầu vào
đã từ chối những gì lượt đó mang theo; tệp của prompt mà run chưa từng được mở, vốn
không thuộc agent nào; tệp trong lượt chạy bằng khóa API hoặc cho khách truy cập
widget.

Khi agent có guardrail đầu vào, mỗi tệp cũng được sàng lọc trước khi được đặt
lại, trên phần mà guardrail sẽ đọc của nó: tên, đường dẫn và những dòng đầu. Một
lượt có thể dừng trước khi guardrail đọc đầu vào của nó, ví dụ do budget, nên tệp
bị guardrail từ chối sẽ không được ghi, và log chỉ nêu id của nó. Khi mọi tệp đều
bị từ chối, run không được báo rằng có tệp nào đã được đặt lại.
Không có guardrail đầu vào thì không có gì thay đổi.

**Văn bản đã trích xuất chỉ đi kèm khi không gì đọc được tệp gốc.** Trước đây một
tệp `.txt` chứa kết quả phân tích được ghi cạnh mọi tệp PDF, `.docx` và bảng tính,
với lý do shell không có thư viện cho các định dạng đó — `read_file` trên một tệp
`.xlsx` trả về ký tự rác, và `run_python` hoàn toàn không có hệ thống tệp. Trên
runtime có `lit`, lý do đó không còn đúng: `lit parse q3.xlsx -o q3.md` chỉ là một
lệnh, có OCR cho bản quét và LibreOffice cho các định dạng cũ
(`sandbox.md`), nên tệp đi kèm chỉ là bản sao thứ hai của nội dung tệp trên đĩa để
tiết kiệm một lần gọi công cụ.

Ở mọi nơi khác, tệp đó vẫn được ghi, và điều kiện không phải là loại backend: một
workspace `state` là các tệp hoàn toàn không có shell, một sandbox Daytona và runtime
riêng của một bản triển khai có những gì image của chúng có, và không cái nào có
`lit`. Điều kiện là bản triển khai này có *mô tả* runtime cho model hay không —
cũng chính là phần giới thiệu mà run nối vào chỉ dẫn. Nếu được báo là có `lit` thì
không có tệp đi kèm; mọi trường hợp khác, văn bản được đặt cạnh tệp.

Dù thế nào, việc phân tích vẫn diễn ra phía máy chủ, vì *văn bản* là thứ agent không
có workspace nhận được và là nguồn của 20 dòng đầu trong tin nhắn. Nhận tệp tải lên
mà không phân tích thì với agent có workspace, tệp tới như những byte không đọc
được, còn với agent không có workspace thì chẳng có gì cả.

**Hạn chế.** Một tệp PDF hoặc TIFF dạng quét cho ra ảnh, không phải văn bản OCR —
đường xử lý trò chuyện không có OCR (kho tri thức thì có, qua LiteParse). Bảng trong
tệp Office và DOCX bị làm phẳng thành văn bản phân tách bằng tab hoặc xuống dòng.
DOC cần LibreOffice trong image; nếu không có, văn bản được báo là không khả dụng.
Tệp đính kèm nhúng trong `.msg` được liệt kê theo tên, không được trích xuất. Một
tệp TIFF nhiều trang hiển thị tối đa `CHAT_TIFF_MAX_INLINE_PAGES` trang cho model;
agent có workspace mở các trang còn lại từ tệp gốc trên đĩa. Văn bản đã trích xuất
bị giới hạn ở `CHAT_PARSED_TEXT_MAX_CHARS`, và budget prompt cho mỗi tệp và mỗi lượt
giới hạn những gì được dán cho agent không có workspace.

**Giới hạn là một budget mà các trình đọc tiêu dần, không phải một lần cắt sau khi
phân tích.** Tệp PDF được nạp từng trang và dừng ở trang vượt giới hạn, hoặc sau
2.000 trang. Tệp `.xlsx` đọc luồng từng hàng, dừng ở hàng đó và đọc tối đa một triệu
ô, nên một trang tính khai báo một vùng trống khổng lồ không tốn thêm gì, và trang
tính bị dừng do số ô đó sẽ kết thúc bằng một ghi chú nói rõ điều này. DOCX, PPTX,
ODT và ODP ngừng trích xuất văn bản tại đoạn văn hoặc slide, nhưng thư viện của
chúng giải nén và phân tích toàn bộ tệp trước, trong giới hạn kích thước tệp nén.
Văn bản thuần, `.msg` và `.doc` được đọc toàn bộ. Văn bản vượt giới hạn kết thúc
bằng một dấu báo rằng phần còn lại của tài liệu bị bỏ qua.

**Một lần ghi bị từ chối chỉ được báo một lần, về workspace.** Một run mà workspace
không nhận tệp cũng là run mà shell và các công cụ tệp sẽ thất bại, và một dòng báo
cho từng tệp không nói được điều đó: một lượt đã hiểu mỗi lần thất bại là lỗi của
lệnh nó vừa viết và cứ thử tiếp — `ls`, rồi `curl` một URI `data:`, rồi ba cách
xoay xở đề xuất cho người dùng, qua hai lượt. Giờ đây một câu duy nhất nói rằng
workspace không khả dụng và thử lại cũng sẽ thất bại y như vậy.

**Lượt bị guardrail đầu vào chặn không ghi gì cả.** Tham chiếu và phần đầu của nó
được cạnh đầu vào của agent sàng lọc trước khi tệp được ghi, nên tệp trong một lượt
bị chặn không bao giờ tới `uploads/` và lượt sau không mở được nó. Xem
[Guardrail](reference/capabilities.md#guardrails).

Tham chiếu là thứ model thực sự đọc:

```
Attached file: raport.csv (/uploads/3f2a1b9c-raport.csv, 2.4 MB, text)
First 20 lines:
month,total
jan,10
...
```

Đủ để phân biệt một bản xuất doanh số với một tệp log và thấy tên các cột — đó là
thứ model cần để quyết định việc đọc phần còn lại có đáng một lần gọi công cụ hay
không. Tệp không còn là ngữ cảnh mà đã trở thành dữ liệu.

Có bốn điều được cố ý thiết kế:

- **Ảnh đi theo cả hai đường.** Model vẫn phải *nhìn thấy* bức ảnh — đó là mục đích
  của một model đa phương thức, và một chuỗi đường dẫn không thay thế được — đồng
  thời nó cũng phải có khả năng đổi kích thước hoặc cắt ảnh, việc này cần byte trên
  một hệ thống tệp. Trên `SANDBOX_INLINE_IMAGE_MAX_BYTES` thì chỉ giữ tệp, vì quá
  ngưỡng đó, trả tiền cho các byte hai lần không còn đáng.
- **Tệp PDF có cả hai nửa.** Các byte là thứ người dùng yêu cầu được đưa; văn bản
  mà nền tảng đã trích xuất là nửa mà shell thực sự đọc được.
- **Cùng một tệp chỉ được ghi một lần.** Đường dẫn được suy ra từ id của
  `ChatFile`, nên đính kèm lại ở lượt thứ năm sẽ trỏ tới đường dẫn nó đã có — một
  lần tải lên tốn một lần ghi, không phải mỗi lượt một lần suốt phần còn lại của
  cuộc trò chuyện.
- **Tên tệp không được tin cậy.** `../../etc/passwd` trở thành `etc_passwd`; hai tệp
  cùng tên `report.csv` không thể ghi đè lên nhau.

Tệp không lưu được — workspace đã đầy — sẽ chuyển sang đường dán trực tiếp thay vì
biến mất, còn tệp mà kho tệp không nạp được thì bị bỏ qua thay vì làm lượt thất bại:
người dùng đã đặt câu hỏi, và trả lời mà không có tệp đính kèm vẫn tốt hơn là không
trả lời.

Việc định tuyến diễn ra trong `app/services/attachments.py`, được gọi từ trình chạy
trò chuyện chứ không phải từ từng bề mặt. Nó phải nằm ở đó: tệp đi đâu phụ thuộc
vào việc agent có workspace hay không, và điều đó do `prepare` quyết định, mà
`prepare` chưa chạy khi một bề mặt đang dựng prompt của nó.

### Phân tích PDF (trò chuyện) { #pdf-parsing-chat }

Tệp đính kèm trong trò chuyện được đọc bằng **PyMuPDF**, và điều này không cấu hình
được. Tệp đính kèm không thuộc bộ tài liệu nào, nên không có cấu hình lưu trữ nào để
đọc lựa chọn trình phân tích. Ký tự NUL được loại khỏi văn bản đã trích xuất trước
khi lưu để PostgreSQL chấp nhận tệp tải lên. Các byte PDF gốc được giữ lại.

Biến `CHAT_PDF_PARSER` từng dùng để chọn giữa ba trình phân tích đã bị bỏ. Cả hai
lựa chọn thay thế đều được bọc trong `except Exception: return
self._parse_pdf_pymupdf(data)`, nên một bản triển khai đặt biến này thành
`llamaparse` hay `liteparse` thực ra vẫn lặng lẽ dùng PyMuPDF — và nhánh LiteParse
hoàn toàn không thể chạy được, vì nó gọi một phương thức `parse_async` mà binding
không định nghĩa.

### Giới hạn kích thước { #size-limits }

!!! warning "Hai mức trần, và trình duyệt giữ bản sao riêng của một mức"

    Tệp đính kèm trong trò chuyện bị từ chối theo `CHAT_MAX_UPLOAD_SIZE_MB` (10 MB);
    tài liệu kho tri thức theo `MAX_UPLOAD_SIZE_MB` (50 MB). Container frontend đọc
    cùng biến `CHAT_MAX_UPLOAD_SIZE_MB` lúc chạy, nên hãy đặt một giá trị chung cho
    cả hai container: quá cao ở phía trình duyệt thì ô soạn tin nhận một tệp mà API
    từ chối, quá thấp thì nó từ chối một tệp mà API lẽ ra nhận.

- Kích thước tệp đính kèm tối đa: `CHAT_MAX_UPLOAD_SIZE_MB` (mặc định: **10 MB**).
  Đây là giới hạn riêng của phần này — tệp đính kèm trò chuyện bị từ chối theo con
  số này, không phải theo `MAX_UPLOAD_SIZE_MB` lớn hơn của kho tri thức, và hai cài
  đặt này tách riêng vì tệp đính kèm cho agent không có workspace được dán nguyên
  vào prompt, còn tài liệu kho tri thức được chia đoạn và embed.
- Tài liệu kho tri thức thay vào đó bị giới hạn bởi `MAX_UPLOAD_SIZE_MB` (mặc định:
  **50 MB**).
- Toàn bộ thân yêu cầu bị giới hạn ở mức cao hơn cả hai, bằng mức lớn hơn trong hai
  mức cộng thêm phần dư cho multipart, nên nâng mức trần nào cũng nâng mức này theo.
- Giới hạn được thực thi phía máy chủ sau khi đọc nội dung tệp. Bước kiểm tra riêng
  của trình duyệt đọc cùng `CHAT_MAX_UPLOAD_SIZE_MB` từ môi trường của container
  frontend, nên hai container cần được đặt cùng một giá trị: quá cao thì ô soạn tin
  nhận một tệp mà API từ chối, quá thấp thì nó từ chối một tệp mà API lẽ ra nhận.

### Lưu trữ { #storage }

Mọi tệp được tải lên — tệp đính kèm trò chuyện, ảnh đại diện, biểu trưng của bản
triển khai, bản gốc của tài liệu kho tri thức — đều đi qua một backend lưu trữ duy
nhất, được chọn bằng `FILE_STORAGE_BACKEND` lúc triển khai và không bao giờ theo
từng tổ chức. Dù backend nào, mỗi hàng đều ghi cùng một **đường dẫn lưu trữ**:
`{owner}/{uuid}_{filename}`.

`local`, mặc định, ghi tệp dưới `MEDIA_DIR`:

```
media/
  {user_id}/
    a1b2c3d4e5f6_document.pdf
    f6e5d4c3b2a1_screenshot.png
    ...
```

`s3` ghi cùng các đường dẫn đó làm khóa đối tượng trong một bucket tương thích S3,
dưới `FILE_STORAGE_S3_PREFIX`, và yêu cầu kho lưu trữ mã hóa từng đối tượng —
mặc định SSE-S3, hoặc SSE-KMS với một khóa do bản triển khai chỉ định. Xem
[cấu hình](configuration.md#uploaded-files-at-rest) để biết các cài đặt.

Nạp tài liệu vào kho tri thức với lưu trữ local vẫn cần API và worker dùng chung
`MEDIA_DIR/_rag_tmp`. Với S3, mỗi lần worker thực thi sẽ tải đối tượng đã lưu của
riêng nó xuống và xóa bản sao tạm khi hoàn tất, khi trình phân tích thất bại hoặc
khi bị hủy. Không có volume tạm nào của API được dùng chung giữa các pod; xem
[Triển khai Kubernetes](kubernetes.md). Một tiến trình con bị kill có thể để lại bản
sao tạm cho tới khi pod được thay thế.

!!! info "Nên chạy backend nào, và mỗi backend đòi hỏi gì ở bạn"

    Local là lựa chọn đúng đắn cho một host duy nhất: mã hóa volume, và các tệp được
    bảo vệ ngang với ổ đĩa. Nó không còn phù hợp từ bản sao API thứ hai — hai
    container, hai ổ đĩa, và tệp tải lên một bên sẽ là lỗi 404 ở bên kia — và khi
    khách hàng muốn tệp của họ nằm dưới một khóa do họ kiểm soát.

    Chuyển backend không di chuyển những gì backend kia đang giữ, và không có gì ở
    đây di chuyển dữ liệu đó. Đây là quyết định đưa ra khi thiết lập bản triển khai;
    chuyển đổi về sau cần sao chép tệp sang thủ công, và đường dẫn ở hai bên là như
    nhau nên chỉ cần sao chép là đủ.

    Workspace của agent không nằm trong backend nào. Workspace `state` nằm trong cơ
    sở dữ liệu này còn workspace `docker` nằm trong bộ nhớ riêng của host sandbox,
    nên kho đối tượng không thay đổi vị trí của chúng — xem [sandbox](sandbox.md).

`agenticos cmd doctor` in ra backend mà một bản triển khai đang chạy sử dụng và việc
mã hóa có bật hay không.

### Tệp đính kèm thư trong quy trình { #mail-attachments-in-a-workflow }

Một [quy trình](workflows.md#from-an-email) được khởi động bởi thư Gmail hoặc Outlook
lưu các tệp đính kèm của thư thành tệp của run đó, bên trong run và không bao giờ
trong lần thăm dò đã đọc hộp thư. Chúng tuân theo danh sách loại tệp được phép và
giới hạn kích thước của tệp tải lên trong trò chuyện: trong các tệp đính kèm mà hộp
thư liệt kê, chỉ 10 tệp đầu tiên của mỗi thư được xem xét, và 25 MiB mỗi thư. Tệp bị
bỏ qua được liệt kê kèm lý do, và một run thử không tải gì về.

Tệp `.zip` hoặc `.tar.gz` bị bỏ qua với lý do `type_not_allowed`:
trò chuyện kiểm tra từng thành phần của tệp nén trước khi giải nén (xem
[Tệp nén](#archives)), còn không gì kiểm tra tệp nén mà một quy trình nhận được.

Tệp HTML trong quy trình, chẳng hạn một trang đã lưu hoặc một tệp đính kèm, được
đọc bởi [`html.parse`](reference/workflow-nodes.md#html-parse), không phải bởi
`text.extract`, vốn đọc tài liệu và sẽ trả về mã đánh dấu dưới dạng văn bản.

### Model ChatFile { #chatfile-model }

Model cơ sở dữ liệu `ChatFile` theo dõi các tệp đã tải lên:

| Trường | Kiểu | Mô tả |
|-------|------|-------------|
| `id` | UUID | Khóa chính |
| `user_id` | UUID/FK | Chủ sở hữu (dùng để kiểm soát truy cập) |
| `filename` | String | Tên tệp gốc |
| `mime_type` | String | Kiểu MIME đã xác định (chuẩn hóa) — một tệp `.tiff` khai báo `application/octet-stream` được lưu là `image/tiff`, để đường tải xuống và đường chuyển đổi hiển thị trực tiếp đọc một trường đáng tin cậy. Các hàng tải lên trước FA-013 giữ kiểu đã khai báo; trình đọc chấp nhận cả hai. |
| `size` | Integer | Kích thước tệp tính bằng byte |
| `storage_path` | String | Đường dẫn tương đối trong kho lưu trữ |
| `file_type` | String | Loại đã phân loại: `image`, `pdf`, `docx`, `spreadsheet`, `document`, `presentation`, `email`, `text` |
| `parsed_content` | Text | Nội dung văn bản đã trích xuất (NULL với ảnh) |
| `message_id` | UUID/FK | Tin nhắn được liên kết (đặt khi tin nhắn được gửi) |
| `created_at` | DateTime | Thời điểm tải lên |

### Quyền sở hữu và truy cập { #ownership-access }

- Chỉ chủ sở hữu tệp mới tải xuống được tệp của mình (`GET /files/{id}`).
- Phương thức `FileUploadService.get_user_file()` so sánh `chat_file.user_id` với ID
  của người dùng gửi yêu cầu. Trả về `NotFoundError` nếu không khớp.
- **Quyền sở hữu là toàn bộ quy tắc, và không gì mở rộng nó.** Không quyền nào, không
  vai trò tổ chức nào và không grant nào chạm tới tệp trò chuyện của người khác qua
  API này — khác với bộ tài liệu, thứ mà một grant có thể mở ra. Phép so sánh dựa
  trên `user_id` và không có nhánh thứ hai nào cho trường hợp rộng hơn.
- **Bước liên kết áp dụng cùng quy tắc.** Một tin nhắn chỉ đính kèm các tệp *chưa
  liên kết* của chính người gửi: một id trỏ tới tệp của người dùng khác, hoặc tới
  tệp đã nằm trên một tin nhắn, sẽ bị từ chối thay vì lặng lẽ được áp dụng — nên một
  lượt không thể hiển thị tên tệp của người lạ, cũng không thể kéo tệp đính kèm ra
  khỏi tin nhắn mà nó đang gắn vào.

## Nạp tài liệu vào RAG { #rag-document-ingestion }

Khi tài liệu được nạp vào kho tri thức RAG (qua CLI hoặc API), một quy trình khác
đảm nhận việc phân tích, chia đoạn và embed.

### Luồng nạp tài liệu { #ingestion-flow }

```mermaid
flowchart TD
    I["Input<br/>a path (CLI) or an upload (API)"] --> P["Parse<br/><code>DocumentProcessor</code> picks a parser by type"]
    P --> C["Chunk<br/>size, overlap and strategy are configurable"]
    C --> E["Embed<br/>through the collection's provider"]
    E --> S["Store<br/>vectors in <code>rag_&lt;collection&gt;</code>"]
    S --> T["Track<br/>a <code>RAGDocument</code> row carries the status"]
```

!!! note "Qua API, thứ tự ngược lại"

    Hàng `RAGDocument` được ghi **trước**, và bốn bước ở giữa chạy trong một tác vụ
    nền với session riêng - đó là lý do yêu cầu tải lên trả về
    `202 {"status": "processing"}` thay vì chờ.

Các lần ghi đầu tiên đồng thời vào cùng một bộ tài liệu sẽ chờ bảng và chỉ mục của
nó được tạo trong một transaction. Nếu việc tạo thất bại, transaction đó được hoàn
tác và một lần ghi đang chờ có thể tạo bảng.

Có hai địa chỉ mà một yêu cầu tải lên có thể tới —
`POST /rag/collections/{name}/ingest` và `POST /kb/{kb_id}/documents` — và cả hai
đều trả về **202** với cùng một `RAGIngestResponse`, đầy đủ mọi trường, kể cả
`"document_id": null`. Id của tài liệu trong kho vector chưa tồn tại cho tới khi
worker lập chỉ mục xong.

Một trong hai địa chỉ từng bỏ hẳn khóa đó thay vì gửi giá trị null, nên một client
chuẩn hóa câu trả lời nhận được hai dạng khác nhau từ mỗi địa chỉ
([#560](https://github.com/vstorm-co/agenticos/issues/560)).

**Hãy chờ `complete`, đừng chờ vector.** `GET /rag/collections/{name}/info` báo
`indexing_status` dựa trên các tài liệu được theo dõi của bộ tài liệu: `indexing`
khi còn bất kỳ tài liệu nào đang `processing` - đang xếp hàng hoặc đang được nạp -
và `complete` khi không còn tài liệu nào như vậy. `processing_count`, `indexed_count`
và `failed_count` cho biết có bao nhiêu tài liệu ở mỗi trạng thái. Tài liệu thất bại
ở trạng thái cuối, nên nó không giữ bộ tài liệu ở `indexing`; nó được tính trong
`failed_count`. Trường này từng là hằng số `complete`, và `total_vectors` tăng dần
trong lúc worker xử lý một lô, nên một script chờ vào một trong hai giá trị đó đã
truy vấn một bộ tài liệu mới dựng được một nửa
([#2486](https://github.com/vstorm-co/agenticos/issues/2486)).
`GET /kb/{kb_id}/ingestion` trả lời điều tương tự cho một kho tri thức, chỉ đếm các
tài liệu mà trang của nó liệt kê chứ không phải mọi thứ dưới tên bộ tài liệu, vốn
có thể dùng chung với một kho khác; trang kho tri thức hiển thị trạng thái đó cạnh
số lượng tài liệu. Một tài liệu bị bỏ lại ở `processing` giữ cả hai câu trả lời ở
`indexing` cho tới khi nó bị xóa, hoặc, với tài liệu được đồng bộ, cho tới khi nguồn
của nó đồng bộ lại.

!!! danger "Tác vụ được khởi động sau khi transaction của yêu cầu commit"

    Nó được chuyển giao bằng `spawn_after_commit`, **không phải** `spawn`, và được
    chính session khởi động khi hàng đã được lưu bền vững.

    Nếu được phát đi sớm hơn, nó sẽ tìm tài liệu theo id, không thấy gì, và dừng lại
    — để yêu cầu tải lên mà nó đã xác nhận nằm mãi ở `processing`
    ([#417](https://github.com/vstorm-co/agenticos/issues/417)).

Điều tương tự áp dụng cho đồng bộ: hàng `SyncLog` tồn tại trước luồng của nó. Xem
[Phát đi công việc nền từ một yêu cầu](architecture.md#dispatching-background-work-from-a-request).

**Mỗi luồng tự dựng engine riêng cho kho vector, và hủy nó cùng với công việc của
luồng.**

**Một vòng lặp sở hữu các pool của tiến trình, mọi nơi khác tự dựng engine riêng.**
Lifespan của API nhận các pool này khi khởi động: nó phục vụ mọi yêu cầu và hủy
chúng khi tắt, nên đó là vòng lặp duy nhất mà các pool được phép lưu đệm kết nối.
Worker nhận chúng theo cách tương tự cho vòng lặp duy nhất của nó, và mỗi tiến trình
con nạp tài liệu cũng vậy cho vòng lặp riêng của mình. Ngoài vòng lặp sở hữu,
`get_db_context` hoạt động như `get_worker_db_context` — một engine `NullPool` cho
lần gọi đó, được hủy khi kết thúc — vì nó được gọi tới từ các vòng lặp kênh và từ
trình phân giải embedding của agent, mỗi cái trên một vòng lặp riêng
([#1079](https://github.com/vstorm-co/agenticos/issues/1079)).

Tìm kiếm tri thức của agent tuân theo cùng quy tắc cho kho vector: kho của tiến
trình trên vòng lặp sở hữu, và `agent_vector_engine` — không có pool — ở mọi nơi
khác. Đây là bên gọi vector duy nhất không thể biết mình đang ở vòng lặp nào, và kho
truy xuất của nó được lưu đệm suốt vòng đời tiến trình, nên một kho có pool được
dùng chung giữa hai vòng lặp trong một worker sẽ đưa cho vòng lặp thứ hai một kết
nối mà vòng lặp thứ nhất đã mở. Giữ pool cho API là điều giới hạn được chuyện này:
`NullPool` mở một kết nối cho mỗi lần lấy ra và không giới hạn gì, còn pool thì xếp
hàng ở mức `DB_POOL_SIZE + DB_MAX_OVERFLOW`.

### Các định dạng được hỗ trợ { #supported-formats }

`.txt`, `.md` và `.docx` được đọc bằng các trình phân tích Python có sẵn, bất kể
trình phân tích của bộ tài liệu là gì. Ngoài những định dạng đó, tập định dạng phụ
thuộc vào trình phân tích:

| Trình phân tích | Đọc thêm | Cần |
|--------|-----------|-------|
| PyMuPDF | `.pdf` | không cần gì |
| LiteParse | `.pdf`; ảnh (`.png`, `.jpg`, `.tiff`, `.svg`, …); định dạng văn phòng (`.xlsx`, `.pptx`, `.odt`, `.csv`, `.rtf`, …) | LibreOffice **chỉ cho định dạng văn phòng** — ảnh được chuyển đổi trực tiếp |
| LlamaParse | `.pdf`, `.pptx`, `.xlsx`, `.csv`, `.rtf`, `.epub`, `.html`, ảnh | Một khóa LlamaParse trong vault của tổ chức, được bộ tài liệu chỉ định (`llamaparse_secret_id`). Không có khóa cấp bản triển khai |

Dockerfile của backend cài LibreOffice và Tesseract, nên định dạng văn phòng và OCR
hoạt động ngay trong container. Khi chạy backend ngoài Docker, tệp văn phòng tải lên
một bộ tài liệu dùng LiteParse sẽ bị từ chối với thông báo nêu tên LibreOffice thay
vì thất bại trong lúc chuyển đổi.

`GET /api/v1/rag/supported-formats?parser=liteparse` trả lời cho một trình phân
tích. Các tập này là những gì `DocumentProcessor` thực sự định tuyến được — được cố
định bởi `backend/tests/test_supported_formats.py`, vì trước đây chúng chỉ là mong
muốn: một tệp `.xlsx` được chấp nhận, được lưu, được tạo hàng tài liệu và được phát
đi xử lý, rồi chết trong worker với lỗi "Unsupported file type".

### Chọn trình phân tích (RAG) { #parser-selection-rag }

Theo từng bộ tài liệu, trên `/rag`, và có thể ghi đè cho từng lần tải lên — không
phải biến môi trường. Được lưu trong `knowledge_bases.ingestion_config`.

| Trình phân tích | Phù hợp nhất cho |
|--------|----------|
| PyMuPDF (mặc định) | Xử lý cục bộ nhanh, tài liệu nhiều chữ; là trình duy nhất trích xuất ảnh nhúng để mô tả |
| LiteParse | Cục bộ, không cần khóa, nhận biết bố cục; đọc định dạng văn phòng và ảnh; đầu ra markdown |
| LlamaParse | Bố cục phức tạp và PDF dạng quét; chạy trên đám mây, tính phí theo trang |

### Tùy chọn LiteParse { #liteparse-options }

| Cài đặt | Mặc định | Ghi chú |
|---------|---------|-------|
| `liteparse_output_format` | `markdown` | Dựng lại tiêu đề, bảng và danh sách — chính là thứ mà chiến lược chia đoạn `markdown` dựa vào để tách. `text` giữ nguyên lưới không gian. |
| `auto_ocr` | `true` | Chạy bước kiểm tra lớp văn bản rẻ của LiteParse cho từng tài liệu và chỉ OCR những gì cần. OCR chiếm phần lớn chi phí của một lần phân tích. |
| `ocr_language` | `eng` | Mã Tesseract — ba chữ cái, nối bằng `+` khi có nhiều ngôn ngữ (`eng+pol`). Ngôn ngữ chưa cài gói sẽ không đọc được gì; hãy thêm `tesseract-ocr-<lang>` vào Dockerfile. |
| `liteparse_dpi` | `150` | Cao hơn thì đọc được bản quét mờ, nhưng chậm hơn. |
| `max_pages` | `1000` | Cài đặt giới hạn chi phí của một tài liệu; `parse_timeout_seconds` chỉ giới hạn thời gian chờ. |

### Cấu hình chia đoạn { #chunking-configuration }

Theo từng bộ tài liệu, cùng với trình phân tích:

| Cài đặt | Mặc định | Mô tả |
|---------|---------|-------------|
| `chunk_size` | `2500` | Số ký tự tối đa mỗi đoạn |
| `chunk_overlap` | `200` | Số ký tự chồng lấn; phải nhỏ hơn `chunk_size` |
| `chunking_strategy` | `recursive` | Chiến lược: `recursive`, `markdown`, `fixed` |

**So sánh các chiến lược:**

| Chiến lược | Phù hợp nhất cho |
|----------|----------|
| `recursive` | Văn bản chung; tách theo đoạn văn, rồi dòng, rồi từ, rồi ký tự |
| `markdown` | Tài liệu Markdown/có cấu trúc; tách tại ranh giới tiêu đề, rồi theo kích thước trong từng mục |
| `fixed` | Kích thước đoạn đồng đều; chỉ tách ở cuối dòng, nên một dòng dài được xuất nguyên |

Cả ba đều đến từ `app/services/rag/_splitters.py`, thay thế
`langchain-text-splitters` trong [#158](https://github.com/vstorm-co/agenticos/issues/158)
— tám gói đi kèm nó có cả `langsmith`, một SDK telemetry lưu trữ trên đám mây thứ
hai trong một nền tảng đã chuẩn hóa trên Logfire.

Có ba điều nên biết trước khi tinh chỉnh các con số:

- **`chunk_overlap` là mức trần, không phải bảo đảm.** Một đoạn lặp lại phần của đoạn
  trước nhiều nhất có thể mà vẫn nằm dưới `chunk_size`, thường ít hơn giá trị cài
  đặt và đôi khi không lặp gì cả.
- **Một mẩu không còn dấu phân tách nào được xuất nguyên, không bị cắt.** `fixed`
  chỉ tách ở cuối dòng, nên một dòng 4 KB thành một đoạn 4 KB; bộ tách ghi một cảnh
  báo vào log thay vì đưa cho model embedding thứ mà nó sẽ từ chối. Cảnh báo có
  nghĩa là *vượt* `chunk_size` — một dòng dài đúng `chunk_size` ký tự vẫn nằm trong
  giới hạn và đi qua lặng lẽ.
- **`markdown` giữ tiêu đề trong đoạn**, và cho tới #158 nó không áp dụng cả
  `chunk_size` lẫn `chunk_overlap` — một mục 50 KB giữa hai `##` là một đoạn duy
  nhất. Giờ nó chạy bộ tách recursive trên từng mục, nên cả hai cài đặt có cùng ý
  nghĩa với chiến lược này như với các chiến lược khác.

Ranh giới đoạn là thứ mà tìm kiếm so khớp, nên bộ tài liệu đã nạp trước thay đổi đó
giữ các đoạn đã được chia lúc nạp. Hãy tải lại tài liệu lên, hoặc chạy lại
`uv run agenticos cmd rag-ingest`, để chia đoạn lại.

**Số đoạn của một tài liệu quyết định thời gian lưu nó, nhưng không còn quyết định
số vòng đi về.**

`insert_document` ghi các đoạn theo 200 hàng mỗi câu lệnh (`executemany`, được
asyncpg chạy theo pipeline). Trước đây nó phát một lệnh `INSERT` cho mỗi đoạn trong
một vòng lặp Python bên trong một transaction mở — nên một PDF 200 trang với
`chunk_size` mặc định là một đến ba nghìn vòng đi về tuần tự: năm đến mười lăm giây
với một Postgres được quản lý có độ trễ 3-5ms, trước khi trả tiền cho một embedding
nào ([#950](https://github.com/vstorm-co/agenticos/issues/950)).

Nó được ghi theo lô thay vì một câu lệnh cho cả tài liệu vì danh sách tham số được
giữ trong bộ nhớ và mỗi hàng mang embedding của nó dưới dạng văn bản — với 3072
chiều, mỗi hàng hàng chục kilobyte.

**Giá trị ghi đè được kiểm tra trên cặp giá trị đã hợp nhất, không chỉ trên chính
nó.**

Trường `ingestion` cho từng lần tải lên chỉ mang những gì nó thay đổi, nên
`chunk_overlap: 4096` gửi tới một bộ tài liệu chia đoạn ở 2500 là hai con số hợp lệ
khi xét riêng và một cấu hình lặp lại gần như mọi thứ mà nó vừa đi qua.

Bước hợp nhất kiểm tra lại, và yêu cầu tải lên bị từ chối với mã **400** nêu cả hai
cài đặt trong `details.fields` — trước khi tệp được lưu và trước khi có hàng tài
liệu, nên không có gì phải thử lại hay dọn dẹp.

Trước [#874](https://github.com/vstorm-co/agenticos/issues/874), nó trả về 500 với
`details` rỗng: bước hợp nhất ném ra một lỗi Pydantic thô, không tới được trình xử
lý nào. Cùng cặp đó khi gửi làm cấu hình riêng của bộ tài liệu thì luôn bị từ chối
với mã 422, vì ở đó nó là một trường của thân JSON và FastAPI kiểm tra nó trước khi
vào route.

Cả hai lần từ chối đều nêu cùng các trường, `ingestion_config` cho quy tắc về cặp
giá trị và `ingestion_config.chunk_size` cho một cài đặt riêng lẻ — nên biểu mẫu
đánh dấu cùng một chỗ dù điểm vào nào từ chối. (Quy tắc về cặp nêu tên đối tượng vì
Pydantic không gán một `model_validator(mode="after")` cho trường nào trong hai
trường mà nó liên quan.) Lỗi 400 nêu các trường dưới `details.errors` cho tới
[#882](https://github.com/vstorm-co/agenticos/issues/882), theo định dạng lỗi riêng
của Pydantic, thứ mà không gì ở frontend đọc: câu thông báo tới được một toast nhưng
không ô nhập nào được đánh dấu.

### Embedding — model, endpoint nào trả lời, và khóa của ai trả tiền { #embeddings-the-model-whose-endpoint-answers-and-whose-key-pays }

Cả ba đều được quyết định **theo từng bộ tài liệu**, không theo bản triển khai, bởi
`app/services/embedding_resolution.py` dựa trên danh mục trong
`app/core/catalog/embedding_providers.json`:

| | |
|---|---|
| **Model và độ rộng** | Được ghi trên kho tri thức lúc tạo (`embedding_model`, `embedding_dim`) và không bao giờ thay đổi sau đó — `PgVectorStore` ghi `embedding vector(N)` một lần, nên một model thứ hai hoặc không ghi được, hoặc bị lặng lẽ so sánh với vector từ một không gian khác. Bộ tài liệu mới chọn một trong các model mà provider của nó phục vụ; không có mặc định cấp bản triển khai. |
| **Provider** | Endpoint tương thích OpenAI nào phục vụ model đó (`embedding_provider`). **Có thể thay đổi**, khác với model: cùng một model ở cùng độ rộng tạo ra vector trong cùng không gian dù được phục vụ từ đâu, nên `PATCH /kb/{id}` chuyển một bộ tài liệu giữa các provider mà mọi thứ đã lập chỉ mục vẫn hợp lệ. |
| **Thông tin xác thực** | Khóa vault được chọn trên bộ tài liệu (`embedding_secret_id`), là khóa mà tổ chức bị tính phí, và phải là khóa **của đúng provider đó**. Không có khóa embedding cấp toàn bản triển khai: bộ tài liệu cá nhân hoặc của tổ chức mới phải chỉ định một khóa, và bộ tài liệu không có khóa dùng được sẽ từ chối lập chỉ mục hoặc tìm kiếm cho tới khi có. Provider `ollama` **không cần khóa** - một Ollama trên mạng riêng của bản triển khai - nên bộ tài liệu dùng nó không chỉ định khóa nào và sẽ bị từ chối nếu cố chỉ định; thay vào đó nó chỉ định một **dịch vụ cục bộ** (`embedding_endpoint_id`), một hàng trong Tri thức → Tích hợp mang địa chỉ, là của chính tổ chức hoặc một dịch vụ cấp toàn bản triển khai do quản trị viên ứng dụng đăng ký. Bộ tài liệu **phạm vi ứng dụng** không thuộc tổ chức nào nên không có vault để chỉ định khóa; nó chỉ được embed qua provider không cần khóa tại một dịch vụ cấp toàn bản triển khai, và chọn provider cần khóa cho nó sẽ bị từ chối ngay tại nơi chọn provider. |

Tên bộ tài liệu phân giải tới kho tri thức nào tự nó đã là một vấn đề về tenant.
`collection_name` được lập chỉ mục nhưng **không duy nhất** — hai tổ chức có thể đặt
cùng tên cho bộ tài liệu và dùng chung một bảng vector — nên việc phân giải được
giới hạn trong tổ chức mà embedding *phục vụ*: tổ chức của luồng đang nạp, của agent
đang tìm kiếm. Chọn hàng nào mà cơ sở dữ liệu xếp đầu tiên sẽ phân giải ra model của
tenant khác và mở niêm phong khóa vault *của họ* cho yêu cầu này, tính phí họ và đưa
văn bản của tổ chức này đi qua thông tin xác thực của họ
([#913](https://github.com/vstorm-co/agenticos/issues/913)). Vì vậy một tên dùng
chung sẽ phân giải ra cấu hình riêng của từng tổ chức, có thể lùi về một bộ tài liệu
phạm vi ứng dụng nhưng không bao giờ lùi về của một tenant thứ ba.

Chỉ được lùi về một kho phạm vi ứng dụng: một kho cá nhân nằm ngoài mọi tổ chức cũng
không có tổ chức, nhưng nó thuộc về một người
([#2537](https://github.com/vstorm-co/agenticos/issues/2537)).

Một nguồn đồng bộ ghi lại kho tri thức mà nó đồng bộ vào (`knowledge_base_id`), không
chỉ tên bộ tài liệu, và chỉ kho đó liệt kê, chạy và hiển thị lịch sử của nguồn.
Nguồn được thêm từ tab **Đồng bộ** của một kho sẽ ghi lại kho đó, nên hai kho dùng
chung tên vẫn giữ nguồn riêng của mình. Một route trỏ nguồn tới bộ tài liệu theo tên
sẽ ghi lại kho mà tên đó phân giải ra trong tổ chức của bên gọi, theo cách phân giải
ở trên, và kiểm tra quyền ghi vào kho đó.

`rag-source-add` ghi lại kho của tổ chức mà nó đã kiểm tra, và `--knowledge-base`
chỉ định một kho khi nhiều kho của tổ chức có cùng tên
([#2551](https://github.com/vstorm-co/agenticos/issues/2551)).

Nguồn không có kho tri thức sẽ không đồng bộ. Bản nâng cấp thêm cột này đã gán cho
mỗi nguồn hiện có kho mà trước đó nó đồng bộ vào, và vô hiệu hóa nguồn có bộ tài
liệu không thuộc kho nào của tổ chức hay của bản triển khai, kèm ghi id của nó vào
log: hãy trỏ nó tới một kho tri thức và đặt lại `is_active` thành true để đồng bộ
lại. Nó cũng ghi vào log từng
nguồn mà nó để lại trên kho cá nhân của một thành viên trong khi tổ chức có một kho
tổ chức cùng tên, vốn là nơi nguồn đó đồng bộ vào trước đây: hãy chuyển nó nếu nó
thuộc về kho của tổ chức.

!!! warning "Một tên bộ tài liệu là một không gian embedding"

    Phân giải theo tổ chức chỉ an toàn vì mọi hàng trên cùng một tên bộ tài liệu
    đều thống nhất về cách embed. Kho tri thức được tạo với một tên đã tồn tại sẽ
    **tiếp nhận** model, độ rộng, provider và khóa vault của bộ tài liệu đó, và một
    lựa chọn tường minh không khớp sẽ bị từ chối chứ không bị lặng lẽ ghi đè. Nếu
    không, một bảng vật lý có thể chứa hai không gian embedding: pgvector từ chối
    thẳng phép so sánh khi độ rộng khác nhau, còn khi chúng tình cờ khớp nhau, nó
    xếp hạng vector của model này với vector của model kia và trả lời bằng những thứ
    nghe hợp lý nhưng vô nghĩa.

Provider từng bị mã hóa cứng: mọi yêu cầu đều tới `openrouter.ai`, nên một tổ chức
có khóa OpenAI không dùng được khóa đó, chuyển khóa sang tài khoản khác nghĩa là phải
tạo lại bộ tài liệu và nạp lại mọi tài liệu vào đó, và không gì ngăn một bộ tài liệu
gửi thông tin xác thực của nhà cung cấp này tới địa chỉ của nhà cung cấp khác. Danh
mục cũng là thứ mà `GET /rag/embedding-models` trả về, nên biểu mẫu tạo đưa ra những
model mà provider thực sự phục vụ được — trước đây nó đưa ra mọi model mà bản build
này biết *độ rộng*, trong đó có ba bộ trọng số sentence-transformer mà không gì ở đây
gọi được.

Bộ tài liệu OpenRouter có thể chỉ định **endpoint** riêng (`embedding_base_url`),
chẳng hạn endpoint theo vùng `https://eu.openrouter.ai/api/v1`. Endpoint theo vùng
phục vụ một tập con của danh mục, và chỉ nó biết là tập nào, nên
`GET /rag/embedding-models/openrouter?base_url=…` hỏi nó và trả về các model trong
danh mục mà nó liệt kê. Danh mục vẫn cung cấp độ rộng, vì danh sách đó không nêu. Biểu
mẫu tạo đưa ra danh sách hẹp hơn đó, và dịch vụ từ chối bộ tài liệu có model mà
endpoint không có, trên `embedding_model` khi tạo và trên `embedding_base_url` khi
chuyển một bộ tài liệu hiện có.

Endpoint không hỏi được thì không bị coi là từ chối: biểu mẫu liệt kê toàn bộ danh mục
và nói rằng chưa được xác nhận. Một model mà endpoint không phục vụ trước đây được
chấp nhận rồi làm mọi lần tải lên thất bại với lỗi "No endpoints found supporting your
data region" của OpenRouter, được lưu thành một gợi ý chung chung là kiểm tra khóa;
giờ đây lỗi 404 từ endpoint embedding được lưu đúng là model mà nó không phục vụ.

Khóa được kiểm tra lúc tạo. Khóa do tổ chức khác giữ, khóa sai mục đích, hoặc khóa mà
chính người chọn không xem được sẽ bị từ chối ngay tại đó, nơi người chọn có thể sửa.

Trường hợp cuối là lý do việc gắn khóa cần `secrets:view` trên khóa chứ không chỉ
`collections:edit` trên bộ tài liệu: **gắn một khóa là cho mượn nó**, vì embedding
của bộ tài liệu tính phí vào khóa đó cho mọi người có quyền ghi vào bộ tài liệu.

Bộ chọn chỉ đưa ra những khóa mà người chọn xem được — nhưng API nhận một id, và id
thì đoán được. Cho tới [#912](https://github.com/vstorm-co/agenticos/issues/912),
một Thành viên có thể gắn khóa **riêng tư** của thành viên khác bằng cách cung cấp
UUID của nó.

Khóa mà họ không xem được sẽ bị từ chối như thể vault không giữ khóa đó, nên lời từ
chối không thể dùng để dò ra bí mật riêng tư của người khác.

Lúc embed, trình phân giải không từ chối gì: một khóa đã chọn mà sau đó bị xóa, không
mở niêm phong được, hoặc không chứa khóa API sẽ phân giải ra *không có* khóa, vì
*khóa của ai trả tiền* không bao giờ được quyết định *hàng của bộ tài liệu có đọc
được hay không*. Sau đó client embedding từ chối lập chỉ mục hoặc tìm kiếm với thông
báo nêu tên bộ tài liệu, provider của nó và điều nào trong số trên đã xảy ra — không
có khóa cấp toàn bản triển khai để lùi về, nên lời từ chối không bao giờ khuyên đặt
một biến.

Sự xuống cấp đó được thông báo chứ không bị ngầm định. Kết quả phân giải mang theo
thông tin nó đã rơi vào nguồn nào trong năm nguồn, và quá trình nạp ghi mọi trường
hợp xuống cấp vào log của worker, kể cả bộ tài liệu đơn giản là không chỉ định khóa
nào. Trước issue #306, worker nạp tài liệu là bên gọi duy nhất không hề hỏi trình phân
giải, nên mọi tài liệu tải lên đều được embed bằng model của bản triển khai và một
khóa cấp toàn bản triển khai bất kể bộ tài liệu đã chọn gì; khóa đó giờ đã bị bỏ.

### Lưu trữ vector { #vector-storage }
Vector được lưu trong **pgvector** trên cơ sở dữ liệu PostgreSQL hiện có.
Không cần thêm dịch vụ nào.

**Mỗi bộ tài liệu một bảng, được tạo lúc chạy.**

Kho phát lệnh `CREATE TABLE IF NOT EXISTS rag_<collection>` lần đầu tiên một bộ tài
liệu được ghi vào, nên các bảng đó tồn tại trong cơ sở dữ liệu và không ở đâu khác.
Không model nào khai báo chúng và không migration nào tạo chúng, vì một bản triển
khai có bao nhiêu bảng như vậy là tùy số kho tri thức người ta đã tạo.

Alembic không sở hữu chúng, và `alembic/env.py` nói rõ điều đó qua `include_name`.
Nếu không, `make db-check` sẽ coi mỗi bảng là một bảng mà các model đã bỏ, và thất bại
trên mọi cơ sở dữ liệu từng nạp tài liệu.

Điều kiện lọc nằm trong `app/db/vector_tables.py`, và nó cố ý hẹp hơn tiền tố:
`rag_documents` *là* một bảng model, và loại trừ nó sẽ tắt bước kiểm tra cho chính
bảng mà việc nạp tài liệu ghi qua.

Kho trả lời cùng câu hỏi bằng cùng điều kiện đó: `list_collections`, thứ mà
`rag-collections` in ra, chỉ báo một bảng `rag_` khi không model nào khai báo nó.
Chỉ so khớp tiền tố từng khiến nó báo `rag_documents` là một bộ tài liệu tên
`documents` — thứ không ai tạo, có "số vector" là số tài liệu đã nạp, và bất kỳ bên
gọi nào cũng có thể yêu cầu tìm kiếm trong đó.

#### Bộ tài liệu được phép đặt tên gì { #what-a-collection-may-be-called }

Tên bộ tài liệu là một chuỗi do bên gọi chọn và kho dùng để dựng định danh, nên
**một hàm duy nhất quyết định tên đó có dùng được hay không** —
`validate_collection_name` trong `app/db/vector_tables.py`. Bốn trường hợp từ chối,
mỗi trường hợp là một lỗi 400:

| Bị từ chối | Vì |
|---|---|
| Không phải định danh trần — `foo-bar`, `2024_reports`, bất cứ tên nào có dấu cách hoặc dấu nháy | Kho chèn tên vào DDL mà không đặt trong dấu nháy. Chữ số ở đầu chỉ *trông* an toàn: tiền tố `rag_` bù vào chữ cái mà tên còn thiếu. |
| Có bất kỳ chữ hoa nào — `Handbook` | Postgres chuyển định danh không có dấu nháy về chữ thường, nên `Handbook` và `handbook` là một bảng. Không gì phía trên cơ sở dữ liệu nhìn thấy điều đó: ở mọi nơi khác tên được so sánh như chuỗi nguyên vẹn, nên hai tên là hai hàng mà nền tảng tin là hai bộ tài liệu. Bị từ chối chứ không chuyển về chữ thường — lưu một tên mà bên gọi không gõ chính là kiểu diễn giải lại mà quy tắc này tồn tại để tránh. |
| Dài hơn 45 ký tự | Postgres giữ 63 byte của một định danh và lặng lẽ cắt bỏ phần còn lại. `rag_<name>` vừa ở 59, nhưng `rag_<name>_embedding_idx` thì không, và giới hạn phải tính theo định danh dài nhất — không phải ngắn nhất. |
| `all` | Được dành riêng. |
| Một bảng do model sở hữu — `documents` | Xem bên dưới. |

Hai trong số này là cùng một lỗi đến từ hai hướng khác nhau, và cả hai đều đáng một
câu giải thích. **Giới hạn độ dài** nghe như câu nệ nhưng không phải vậy.

Hai bộ tài liệu giống nhau tới điểm bị cắt là **một đối tượng**:

- **Một bảng**, nếu tên quá dài — nên lệnh `DROP` của tổ chức nào cũng phá hủy vector
  của tổ chức kia, và mọi lần tìm kiếm đều lấn sang nhau.
- **Một chỉ mục**, nếu chỉ tên chỉ mục quá dài, và trường hợp này âm thầm hơn:
  `CREATE INDEX IF NOT EXISTS` thấy chỉ mục của bộ tài liệu đầu tiên đã có sẵn và
  không dựng gì, để bộ tài liệu thứ hai không có chỉ mục ở độ rộng mà bộ đầu tiên đã
  dựng.

Không gì phía trên cơ sở dữ liệu thấy được cả hai trường hợp, vì ở mọi nơi khác tên
bộ tài liệu được so sánh như một chuỗi nguyên vẹn.

Đó cũng là lý do **chữ hoa chữ thường** quan trọng: một cách viết khác là con đường
ngắn hơn tới cùng bảng dùng chung, và từ chối chữ hoa đóng luôn con đường thứ hai.
`_collection_exists` từng so sánh `rag_Handbook` với `information_schema.tables`,
nơi lưu tên đã chuyển về chữ thường, nên không bao giờ khớp, và `search`,
`get_documents` và `get_document_chunks` trả về **rỗng** cho mọi bộ tài liệu có chữ
hoa trong tên.

Đường đó đã bị bỏ chứ không được sửa: một tên như vậy giờ bị từ chối ngay tại nơi
dựng tên bảng, trước khi bất cứ thứ gì kịp hỏi.

**Bộ tài liệu không được đặt tên trùng với bảng do model sở hữu**, đây là điều kiện
về bảng tạo lúc chạy được dùng theo cách thứ ba — hỏi về một tên trước khi bảng của
nó tồn tại. Bị từ chối cả ở API lẫn trong chính kho, vì `rag-drop <name>` tới kho mà
không qua route nào. Tên khiến quy tắc này trở nên cần thiết là `documents`: khi
thêm tiền tố, nó *chính là* bảng theo dõi, nên xóa một bộ tài liệu như vậy sẽ nhắm
`DROP TABLE IF EXISTS` vào lịch sử nạp tài liệu của mọi tổ chức. Lời từ chối được
suy ra chứ không liệt kê, nên một bảng model có tiền tố `rag_` thêm sau này cũng
được bảo vệ, và một bộ tài liệu tên `documents_archive` — thứ mà một danh sách loại
trừ cố định sẽ kéo theo — không bị ảnh hưởng.

**Và tên phải còn trống.**

Không gian tên vector là toàn cục trong bản triển khai: hai kho tri thức có cùng tên
bộ tài liệu dùng chung một bảng. Vì vậy một tên đã bị giữ ngoài phạm vi của bên gọi
sẽ bị từ chối với mã 409 — `CollectionAccessService.claim`, được cả `POST /kb` lẫn
`POST /rag/collections/{name}` gọi.

Trước đây chỉ một trong hai gọi nó. `POST /kb` ghi bất kỳ `collection_name` nào được
gửi tới, nên một thành viên có `collections:edit` có thể trỏ một kho tri thức vào
bảng vector của tổ chức khác rồi đọc và ghi nó qua mọi cổng kiểm tra sau đó — vì một
bộ tài liệu được phân giải qua bất kỳ kho tri thức nào mà bên gọi *có thể* đọc, và
giờ một trong số đó là của họ.

Tên mà bên gọi không cung cấp sẽ được suy ra từ tên hiển thị cộng sáu ký tự hex ngẫu
nhiên, và được giành quyền trên cùng đường đó chứ không được tin cậy chỉ vì nó ngẫu
nhiên.

**Tên đang chứa nội dung mà không kho nào sở hữu cũng không trống.** `rag-ingest` ghi
các hàng theo dõi và một bảng `rag_<name>` không có kho tri thức và không có tổ chức.
Vì vậy `claim` từ chối một tên không kho nào giữ trong khi tên đó có các hàng chưa
được gán mô tả đoạn của bất kỳ tenant nào khác ngoài tổ chức của bên gọi, hoặc có
bảng vector chứa các đoạn như vậy. Trước đây một thành viên có `collections:edit` có
thể tạo một kho trên bộ tài liệu của người vận hành rồi xóa nó, kéo theo các đoạn của
người vận hành
([#2747](https://github.com/vstorm-co/agenticos/issues/2747)). Tên do một kho giữ thì
không bị kiểm tra: bên gọi có quyền ghi mọi kho đang giữ tên, và dù sao cũng có thể
xóa hoặc dọn sạch tất cả. Quản trị viên ứng dụng có thể tiếp nhận một tên như vậy;
một hàng thất bại không có id vector thì không mô tả đoạn nào và không giữ tên. Một
`rag-ingest` bị kill giữa chừng một tệp để lại một hàng `processing` giữ tên cho tới
khi quản trị viên ứng dụng tiếp nhận nó hoặc chạy `rag-drop <name>`.

Nội dung tới *sau khi* một kho đã giành tên thì không thể bị từ chối ở đây, nên thay
vào đó bước dọn dẹp bỏ qua nó: bảng của kho giữ tên cuối cùng được giữ lại khi nó
còn chứa một đoạn chưa được gán mà kho không nhận, như mô tả ở phần xóa kho bên
dưới.

**Và tên đang trong quá trình dọn dẹp cũng không trống.** Xóa một bộ tài liệu sẽ gỡ
các hàng kho tri thức của nó ngay trong yêu cầu, nhưng chỉ xóa bảng vector vật lý
`rag_<name>` *sau khi* yêu cầu commit, giao cho một worker bền vững — nên một lần
hoàn tác sẽ giữ bảng cạnh các hàng mà nó khôi phục, và một tiến trình chết giữa lúc
dọn dẹp không bỏ bảng thành mồ côi. Giữa lần commit đó và lần xóa, tên không có hàng
nào nhưng bảng của nó vẫn chứa các đoạn của tenant cũ, nên `claim` cũng từ chối tên
được giữ chỗ trong `collection_teardowns` — một hàng được commit *cùng* lệnh xóa và
được gỡ khi bảng đã mất. Nếu không có nó, một lần giành tên trong khoảng thời gian
đó sẽ khiến `CREATE TABLE IF NOT EXISTS` tiếp nhận bảng còn sót lại và đọc dữ liệu
của tenant khác (#1362). Một lần **tải lên** vào tên đang được giữ chỗ bị từ chối
với cùng lý do: `RAGDocumentService.dispatch_upload` kiểm tra việc giữ chỗ trước khi
tạo bộ tài liệu, nên một lần nạp lọt vào khoảng thời gian đó không thể tạo lại bảng
sắp bị phá hủy và mất các đoạn của chính nó vào đó (#1364). Các đường nạp tài liệu
của **worker** — đồng bộ, thử lại — cũng kiểm tra điều này, tại cổng `still_wanted`
ngay trước khi ghi vector, nên một lần đồng bộ vào kho mặc định đã bị dọn sạch (hàng
của nó được giữ khi dọn) sẽ dừng lại thay vì nạp lại một bảng đang bị xóa (#1382).
Cả hai đều là kiểm tra giữ chỗ theo kiểu cố gắng tối đa chứ không phải tuần tự hóa
bằng khóa. Một lần ghi được gán vào một kho dựa vào chúng và vào khóa của kho và của
hàng, và việc đóng khoảng hở hẹp cuối cùng được để lại cho #1382. Một lần ghi đoạn
không có kho giữ khóa dọn dẹp cho tới khi commit, như mô tả ở phần dọn dẹp kho giữ
tên cuối cùng bên dưới.

Một lần giữ chỗ mà lệnh xóa chưa bao giờ chạy — bị mất do sự cố giữa lần commit và
lần phát đi, hoặc do lệnh xóa thất bại vĩnh viễn — sẽ chặn tên của nó mãi mãi, vì
không có gì khác thử lại. Một **lượt quét hằng giờ** (`teardown-reservation-sweep`)
dọn những trường hợp đó: với mọi lần giữ chỗ cũ hơn một giờ, nó thử xóa lại và giải
phóng tên, để một tên không bị mất vĩnh viễn chỉ vì một lần chạy worker bị mất
(#1364).

**Kho mặc định được dọn sạch, không bị xóa.** Xóa bộ tài liệu mặc định giữ lại hàng
kho tri thức của nó — tổ chức vẫn có một kho mặc định dùng được — nhưng bảng vector
của nó vẫn bị xóa, để các tài liệu bị xóa cùng nó không còn tìm kiếm được thay vì
nằm lại trong một bảng mà không gì liệt kê (#1361). Tìm kiếm coi bảng không tồn tại
là rỗng và lần tải lên kế tiếp sẽ tạo lại nó. Bảng chỉ được giữ lại khi một kho khác
vẫn giữ cùng tên, vì không gian tên vector không duy nhất theo tenant và xóa nó sẽ
lấy mất các đoạn của họ (#913). Khi đó chỉ các hàng tài liệu và tệp của chính kho bị
xóa mới bị gỡ, và các đoạn của nó bị gỡ khỏi bảng được giữ lại, như với kho bị xóa
bên dưới. Các hàng tài liệu chưa được gán của tổ chức sở hữu kho (tải lên từ trước
khi tài liệu ghi lại kho của mình) cũng bị gỡ, cùng tệp và đoạn của chúng, trừ khi
một kho khác của tổ chức đó giữ tên và vẫn liệt kê chúng. Trước đây một lệnh xóa gỡ
mọi hàng tài liệu dưới tên đó, kể cả của tổ chức khác (#2560).

`rag-drop <name>` đi qua cùng bước dọn dẹp. Trước đây nó xóa thẳng bảng vector, không
kiểm tra tham chiếu, không khóa, không giữ chỗ, và để lại các hàng tài liệu, nên nó
có thể phá hủy một bảng mà kho khác vẫn dùng. Giờ nó dọn sạch kho duy nhất giữ tên,
hoặc xóa một tên không kho nào giữ (do `rag-ingest` nạp) cùng các hàng tài liệu của
nó. Khi nhiều kho giữ tên, nó từ chối và liệt kê id của chúng; `--knowledge-base <id>`
chỉ định kho cần dọn, và bảng được giữ lại cho các kho khác. Một worker xóa bảng và
gỡ các tệp sau khi lệnh commit (#2560).

Bảng của kho giữ tên cuối cùng bị xóa bất kể nó chứa gì: người vận hành đã yêu cầu
xóa, và sở hữu nội dung mà một lần xóa trên console sẽ chừa lại (#2747).

`documents` cũng từng là bộ tài liệu **mặc định**, nên phần khởi động nhanh của CLI
từng nhắm vào bảng theo dõi; giờ mặc định là `default`. Kho tri thức được tạo với tên
cũ trước thay đổi này vẫn tồn tại và vẫn xóa được, nhưng không nạp được gì vào nó —
hãy xóa nó và tạo kho mới với tên khác. Làm vậy không mất gì: chưa có lần nạp nào vào
bộ tài liệu đó thành công, vì dựng chỉ mục vector trên một bảng không có cột
`embedding` sẽ thất bại.

Xóa một kho sẽ tách và vô hiệu hóa đúng những nguồn đồng bộ ghi lại kho đó, bất kể ai
khác giữ tên. Chúng giữ cấu hình connector, nhưng cần được gán lại và kích hoạt lại
một cách tường minh trước khi đồng bộ lần nữa; một kho khác có cùng tên không thừa
hưởng chúng. Dọn sạch một kho mặc định cũng tách và vô hiệu hóa các nguồn của nó:
hàng của kho vẫn còn, nhưng một nguồn để lại trên đó sẽ đồng bộ nội dung đã xóa trở
lại. Việc nạp qua CLI từ chối tên đang được giữ chỗ cho một lệnh xóa trong hàng đợi
cho tới khi bước dọn dẹp giải phóng nó.

### Ai được truy cập một bộ tài liệu { #who-may-reach-a-collection }

Bộ tài liệu không phải toàn cục, và không ai trong tổ chức là "admin" cho mục đích
này — ở đây không có vai trò nào trên route, chỉ có quyền
([quyền](permissions.md)).

Một bộ tài liệu có hai tên. Một là bảng vector chứa các đoạn, là một chuỗi mà bất kỳ
bên gọi nào cũng gõ được vào URL; tên kia là hàng `knowledge_bases` sở hữu nó, và chỉ
hàng đó biết tổ chức. **Hàng đó là nguồn thẩm quyền**: mọi route `/rag` và `/kb` phân
giải tên qua nó, trong `app/services/collection_access.py`, trước khi chạm vào vector,
tài liệu hay nguồn đồng bộ. Route liệt kê và các route theo từng tài nguyên đọc quy
tắc từ cùng một chỗ đó, vì chính việc có hai bản sao quy tắc — `/rag/collections` lọc
theo tổ chức trong khi `/rag/collections/{name}/info` thì không — từng cho phép một
tenant đọc dữ liệu của tenant khác.

Ba phạm vi trên hàng, và không có phạm vi thứ tư:

| Phạm vi | Được đọc | Được ghi |
|---|---|---|
| `personal` | chủ sở hữu | chủ sở hữu |
| `org` | `collections:view` chạm tới hàng | `collections:edit` chạm tới hàng |
| `app` | bất kỳ ai trong bản triển khai | superadmin của bản triển khai (`is_app_admin`) |

Kho phạm vi ứng dụng không thuộc tổ chức nào, và schema giữ đúng như vậy:
`organization_id` của nó luôn trống. Vì thế agent không thể gắn nó - bước xuất bản từ
chối nó như từ chối mọi bộ tài liệu ngoài tổ chức của người xuất bản - trong khi nút
Tìm kiếm tri thức của quy trình, vốn chỉ hỏi ai được đọc nó, thì tìm kiếm được.

"Chạm tới hàng" là `resolve_access`, cùng quyết định mà mọi tài nguyên có thể chia sẻ
đều dùng: phạm vi của bên gọi cho quyền đó, được mở rộng bởi bất kỳ grant tường minh
nào trên đúng bộ tài liệu đó. Grant mở rộng những gì vai trò cho phép và không bao giờ
thu hẹp nó, nên **một Người xem có grant `edit` tường minh có thể quản lý bộ tài liệu
đó** — trường hợp mà một cổng kiểm tra vai trò sẽ từ chối trước khi kịp xem xét. Đó là
lý do các route theo từng tài nguyên không có `require(...)` và giao quyết định cho
service.

Điều đó mang lại gì, theo từng thao tác:

| | |
|---|---|
| Tìm kiếm — `POST /rag/search`, và công cụ truy xuất của agent | `collections:view`. Mọi bộ tài liệu được nêu tên đều được phân giải trước khi đọc vector đầu tiên, và một bộ tài liệu bên gọi không chạm tới được sẽ khiến **toàn bộ** lần tìm kiếm bị từ chối chứ không bị lặng lẽ loại ra |
| Đọc — liệt kê bộ tài liệu và tài liệu, thống kê bộ tài liệu, văn bản đã phân tích hoặc tệp gốc của tài liệu, log đồng bộ và nạp tài liệu | `collections:view`, và mỗi câu trả lời chỉ chứa các bộ tài liệu mà bên gọi đó chạm tới được |
| Ghi — tạo và xóa bộ tài liệu, tải lên, nạp, thử lại, xóa tài liệu, cấu hình hoặc hủy nguồn đồng bộ | `collections:edit` |
| `POST /rag/sync/local` | Ngoại lệ duy nhất, và nó giữ `is_app_admin`: `path` của nó chỉ một thư mục trên **máy chủ** chứ không phải thứ gì tenant sở hữu, nên mở nó cho `collections:edit` sẽ trao cho mọi thành viên quyền đọc tệp tùy ý trên máy chủ, được nạp vào một bộ tài liệu mà họ sau đó tìm kiếm được |

Một lời từ chối được báo là **"Collection not found"**, với cùng thông báo và chi tiết
như khi bộ tài liệu không tồn tại. Bất cứ cách nào khác cũng biến API thành một công
cụ dò thông tin: các tên này được suy ra từ cách người ta đặt tên kho tri thức, nên
xác nhận rằng `acme_handbook_d1fac1` tồn tại ở đâu đó đã là để lộ thông tin.

**Trong một bộ tài liệu không có cô lập theo từng tài liệu.** Quyền truy cập được quyết
định ở cấp bộ tài liệu, nên chạm tới một bộ tài liệu là chạm tới mọi tài liệu trong
đó — đây là điều cần cân nhắc khi quyết định nạp gì vào đâu.

### Thu hẹp phạm vi tìm kiếm { #narrowing-a-search }

`POST /rag/search` và công cụ truy xuất của agent nhận một đối tượng `filters` bên
cạnh câu truy vấn. Bốn chiều, tất cả được gắn vào mọi đoạn lúc nạp:

| Trường | Là |
|---|---|
| `source` | Tài liệu đến từ đâu — tải lên, một connector đồng bộ — từ một bộ từ vựng cố định |
| `document_type` | Loại tệp đã phân tích, được suy ra lúc nạp chứ không do người dùng cung cấp |
| `organizational_unit` | Chiều duy nhất do tác giả cung cấp và phụ thuộc vào kho dữ liệu |
| `date_from` / `date_to` | Một khoảng bao gồm cả hai đầu trên ngày của chính tài liệu |

**OR trong một trường, AND giữa các trường.** `source: ["upload", "google_drive"]` khớp
với một trong hai; thêm `document_type: ["pdf"]` sẽ thu hẹp xuống các tệp PDF trong hai
nguồn đó. Một đoạn không có giá trị cho chiều đang được lọc sẽ **bị loại theo hướng an
toàn** — nó bị loại trừ chứ không được nhận vào, nên bộ lọc không bao giờ mở rộng những
gì câu truy vấn đã chạm tới. Danh sách rỗng bị từ chối với mã 422 thay vì được hiểu là
"khớp mọi thứ", đúng quy tắc từ chối thay vì im lặng mà phần còn lại của trang này tuân
theo.

**Bộ lọc không thể chạm tới tenant khác.** Giới hạn tenant được dựng từ bộ tài liệu đã
phân giải của chính bên gọi, không bao giờ từ thân yêu cầu — không có trường nào để chỉ
định tenant — và được AND vào câu truy vấn trước khi tính top-k, nên một bộ lọc có tính
chọn lọc cao không thể làm lộ ra một hàng ngoài phạm vi. Bộ tài liệu phạm vi ứng dụng,
dùng chung trong toàn bản triển khai, được khớp theo điều kiện *không gắn tenant nào*
chứ không theo một phép so sánh bằng mà mọi tổ chức đều không thỏa, nhờ vậy mọi người
đọc được kho dùng chung mà không ai đọc được dữ liệu của nhau.

**Bộ lọc cũng không thể chạm tới một kho tri thức khác có cùng tên.** Chỉ riêng tenant
không phân biệt được mọi cặp: một kho phạm vi ứng dụng và một kho cá nhân nằm ngoài mọi
tổ chức đều không có tenant, còn kho của tổ chức và kho cá nhân của một thành viên
trong tổ chức đó đều mang tổ chức. Vì vậy mỗi đoạn còn ghi lại kho tri thức mà nó được
nạp cho, và tìm kiếm, đếm số vector, tra cứu thay thế và xóa chỉ đọc các đoạn của chính
kho đó; xóa một tài liệu cũng gỡ các đoạn của chính nó không ghi kho nào. Một đoạn được
ghi trước khi các đoạn ghi lại kho của mình, và không được bản nâng cấp gán, sẽ khớp
theo tenant như trước - trừ kho cá nhân nằm ngoài mọi tổ chức, mà việc tìm kiếm và đếm
không lấy đoạn nào trong số đó
([#2537](https://github.com/vstorm-co/agenticos/issues/2537)).

Xóa một kho tri thức có tên bộ tài liệu mà kho khác vẫn giữ sẽ giữ lại bảng dùng chung,
và tác vụ dọn dẹp được xếp hàng cùng lệnh xóa sẽ gỡ các đoạn được gán cho kho bị xóa.
Xóa sạch một tổ chức và xóa một tài khoản cũng làm như vậy cho các kho mà chúng gỡ, và
xóa một bộ tài liệu (`DELETE /rag/collections/{name}`) cũng vậy, đồng thời chỉ xóa các
hàng tài liệu của kho đó; với một kho mặc định được giữ lại, nó chỉ gỡ các đoạn của
những tài liệu mà nó đã xóa, nên một lần tải lên sau lệnh xóa giữ được các đoạn của
mình, và một đoạn không có hàng tài liệu vẫn được giữ
([#2560](https://github.com/vstorm-co/agenticos/issues/2560)).

Xóa một kho tri thức (`DELETE /kb/{id}`) trong khi kho khác giữ tên của nó cũng xóa các
hàng tài liệu chưa được gán của tổ chức sở hữu kho, cùng tệp và đoạn của chúng, trừ khi
một kho khác của tổ chức đó giữ tên và vẫn liệt kê chúng - cùng quy tắc như khi xóa bộ
tài liệu ([#2560](https://github.com/vstorm-co/agenticos/issues/2560)). Ngoài trường hợp đó, các đoạn chưa được gán được giữ lại,
khớp theo tenant của chúng, và các hàng tài liệu chưa được gán vẫn được liệt kê dưới
các kho của tenant tương ứng
([#2537](https://github.com/vstorm-co/agenticos/issues/2537)).

Khi không có kho nào khác giữ tên, cả hai route và `rag-drop` xóa cùng các hàng, kèm tệp
của chúng: các hàng của chính kho và các hàng chưa được gán của tenant của nó. Đó là của
tổ chức đối với kho của tổ chức hoặc kho cá nhân, là các hàng không có tổ chức (thứ mà
`rag-ingest` ghi) đối với kho phạm vi ứng dụng, và không có hàng nào đối với kho cá nhân
nằm ngoài tổ chức.

Sau đó cả hai route giữ lại bảng nếu nó chứa một đoạn chưa được gán mà kho không nhận:
một lần `rag-ingest` hoặc đồng bộ qua CLI của người vận hành vào tên đang được giữ,
hoặc của tenant khác. Một lần giành tên không thể từ chối nội dung đến sau nó, và bên
gọi không có thẩm quyền với nội dung đó. Chỉ các đoạn mà kho nhận mới bị xóa sạch, và
các hàng khác dưới tên đó vẫn giữ nguyên.

Trừ khi kho là kho mặc định, vốn vẫn ở trên tên, tên được để lại như cách `rag-ingest`
để lại nó: không kho nào giữ, `rag-drop <name>` gỡ nó, và `claim` từ chối nó với mọi
người trừ quản trị viên ứng dụng và một tổ chức mà chỉ còn lại các đoạn của chính tổ
chức đó
([#2747](https://github.com/vstorm-co/agenticos/issues/2747)).

Một lần ghi đoạn không có kho sẽ giữ tên cho tới khi commit, nên bảng chỉ được hỏi tới
sau khi mọi lần ghi như vậy đang chạy đã xong. Một lần ghi tới tên trong lúc tên đang
được giữ chỗ sẽ bị từ chối, và tệp phải được nạp lại. Tác vụ dọn dẹp chỉ xóa tên đang
được giữ chỗ, nên chạy lại tác vụ sẽ để nguyên lần ghi được thực hiện sau lần xóa đầu
tiên của nó.

Một tài liệu lớn có thể giữ tên trong vài giây. Một lệnh tạo trên tên đó
(`POST /kb`, `POST /rag/collections/{name}`) chờ một giây rồi trả về 409 kèm yêu cầu
thử lại, vì mỗi yêu cầu đang chờ chiếm một kết nối cơ sở dữ liệu và đủ nhiều yêu cầu
như vậy sẽ khiến mọi yêu cầu khác bị từ chối. Một lệnh xóa chờ lần ghi hoàn tất.

Kho cá nhân nằm ngoài tổ chức không nhận đoạn chưa được gán nào, nhưng một đoạn mà các
hàng của chính nó nêu tên sẽ đi cùng nó. Một đoạn cũ không có kho, không có tổ chức và
không có hàng theo dõi thì không rõ quyền sở hữu. Nó giữ lại bảng nhưng **không đọc được
qua kho phạm vi ứng dụng**, kể cả sau khi quản trị viên ứng dụng giành tên ([#2773](https://github.com/vstorm-co/agenticos/issues/2773)).

Kho phạm vi ứng dụng chỉ nhận các đoạn và hàng theo dõi toàn cục chưa được gán khi
`writer_kind` của chúng là `operator`. Các lần ghi mới bằng `rag-ingest` và đồng bộ qua
CLI ghi lại nguồn gốc đó; các lần nạp của nền tảng ghi `document`, giá trị vẫn tồn tại
khi người dùng hoặc kho bị xóa. Migration `0300_unfiled_writer_provenance.py` coi các
thẻ nguồn gốc cũ là không đáng tin, giữ lại quyền sở hữu tài liệu đã chắc chắn và cách
ly mọi thứ mơ hồ dưới dạng `legacy_unknown`. Các lần đọc dữ liệu chưa được gán trong
phạm vi tổ chức giữ nguyên giới hạn tenant của chúng.

**Việc cần làm khi nâng cấp:** kiểm tra một bộ tài liệu được giữ lại từ shell của máy
chủ. Lệnh chỉ dùng cơ sở dữ liệu và in ra số liệu tổng hợp, không bao giờ in nội dung
tài liệu:

```bash
uv run agenticos cmd rag-unfiled-provenance <name>
```

Chỉ sau khi kiểm tra nguồn và xác nhận rằng dữ liệu toàn cục chưa được gán và không rõ
nguồn gốc của nó là một lần nhập của người vận hành dành cho mọi tổ chức, hãy chạy:

```bash
uv run agenticos cmd rag-unfiled-provenance <name> --confirm-operator
```

Lệnh này cần xác nhận tương tác (`--yes` cung cấp xác nhận cho tự động hóa). Việc cập
nhật là nguyên tử và chạy lại được, đồng thời bỏ qua các đoạn hoặc hàng đã biết rõ
quyền sở hữu tài liệu. Hãy giữ dữ liệu không chắc chắn trong vùng cách ly; nạp lại nó
vào kho được phép của nó, hoặc dùng quy trình `rag-drop <name>` hiện có của người vận
hành khi cần gỡ nó. Giành tên trên console không bao giờ xác nhận nguồn gốc dữ liệu
của tên đó.

Ngoài các trường hợp trên, và luôn luôn với `rag-drop`, tác vụ dọn dẹp xóa bảng. Các
hàng chưa được gán của tenant khác dưới tên đó được giữ lại, cùng tệp của chúng, vì
bên gọi không có thẩm quyền với chúng. Khi bảng đã mất thì không còn gì phía sau chúng,
nên chúng được đánh dấu thất bại: kho tiếp theo của tenant đó trên tên này liệt kê
chúng là thất bại, tài liệu tải lên phải được tải lên lại, và một lần đồng bộ sẽ lập
chỉ mục lại tài liệu đã đồng bộ.

Trước đây, `DELETE /kb/{id}` để lại các hàng chưa được gán của tenant phía sau bảng đã
bị xóa, vẫn được liệt kê là đã lập chỉ mục, còn lệnh xóa bộ tài liệu thì xóa mọi hàng
dưới tên đó, bất kể thuộc tenant nào ([#2568](https://github.com/vstorm-co/agenticos/issues/2568)).

Một lần tải lên hoặc đồng bộ đang lập chỉ mục một tệp cho kho khi kho bị xóa sẽ không
để lại đoạn nào. Lần ghi lấy một khóa trên hàng của kho xung đột với khóa của lệnh xóa,
trong transaction chèn các đoạn: lần ghi đến sau thấy kho đã mất, không ghi gì và thất
bại ở bước lập chỉ mục, còn lần ghi đến trước commit trước lệnh xóa, và bước dọn dẹp
của lệnh xóa sau đó gỡ các đoạn của nó
([#2561](https://github.com/vstorm-co/agenticos/issues/2561)).

Một tài liệu đơn lẻ bị xóa trong lúc vẫn đang lập chỉ mục cũng không để lại đoạn nào.
Hàng của nó chưa có id tài liệu vector cho tới khi lần nạp ghi lại một id, nên lệnh xóa
có thể không có gì để gỡ; worker phát hiện hàng đã mất khi ghi kết quả sẽ xếp hàng một
tác vụ, trong cùng transaction, gỡ các đoạn nó vừa ghi và được thử lại nếu việc gỡ thất
bại. Một lệnh xóa phát hiện ra id vừa được ghi sẽ xếp hàng cùng tác vụ gỡ bền vững đó
dựa trên id mà hàng bị xóa của nó giữ
([#2565](https://github.com/vstorm-co/agenticos/issues/2565)).

Một lần đồng bộ cục bộ được xếp hàng cho một kho bị xóa trước khi nó chạy sẽ kết thúc
với lỗi và không ghi gì
([#2561](https://github.com/vstorm-co/agenticos/issues/2561)).

Agent tìm kiếm trong các kho tri thức mà nó được gắn theo phạm vi riêng của các kho đó,
chứ không phân giải lại tên của chúng. Agent được gắn với hai kho cùng tên sẽ tìm kiếm
trong phạm vi gộp của chúng, loại trừ các kho cùng tên khác.

Agent chỉ gắn được các kho thuộc tổ chức của chính nó: các kho của tổ chức và các kho
cá nhân được tạo trong tổ chức đó. Bước xuất bản từ chối kho phạm vi ứng dụng, và kho
cá nhân mà chủ sở hữu tạo ở tổ chức khác. Danh sách kho tri thức vẫn hiển thị các kho
đó cho chủ sở hữu, vì chủ sở hữu được đọc chúng. Bộ chọn bộ tài liệu của agent và của
agent chuyên trách không đưa ra các kho đó. Một kho mà agent đã liệt kê vẫn được đánh
dấu chọn và được gắn nhãn để có thể gỡ. Bước Tìm kiếm tri thức của quy trình đọc mọi kho
mà bên gọi được đọc và vẫn đưa ra tất cả.

**`GET /rag/collections/{name}/filter-values`** trả về các giá trị `organizational_unit`
thực sự có trong bộ tài liệu, trong cùng phạm vi đó. Nó tồn tại vì chiều này là bất cứ
thứ gì tác giả đã viết: đoán một giá trị sẽ lặng lẽ trả về rỗng, và điều đó bị hiểu là
"không có gì về chủ đề này" thay vì "không có đơn vị như vậy".

### Đơn vị tổ chức đến từ đâu { #where-the-organizational-unit-comes-from }

Có hai bên ghi, và không gì khác đặt giá trị này. Một **nguồn đồng bộ** mang một giá
trị mặc định mà mọi tài liệu nó đưa vào đều thừa hưởng — một thư mục dùng chung là của
một phòng ban, và không ai gắn nhãn cho một nghìn tệp đồng bộ từng tệp một. Một lần
**tải lên** chỉ định giá trị cho tệp đó, trong thân multipart cạnh `ingestion`, và giá
trị được ghi trên hàng của chính tài liệu chứ không chuyển cho worker, nên một run đã
xếp hàng trước khi có trường này vẫn được gắn. Console cung cấp cả hai: một trường ở
bước cuối của trình hướng dẫn đồng bộ, và một trường trong *Cách đọc và lưu các lần
tải lên tiếp theo*, áp dụng cho mọi tệp được thêm cho tới khi bị xóa trắng.

Đây cố ý là văn bản tự do. Bộ từ vựng là bất cứ thứ gì kho dữ liệu của một bản triển
khai thực tế dùng, và `filter-values` báo những gì một bộ tài liệu thực sự chứa — một
danh sách đóng sẽ phải được duy trì trước khi tài liệu đầu tiên có thể được xếp vào
đâu đó. Giá trị trống không phải là một giá trị: nó được ghi là *không có đơn vị*, nên
bộ lọc không bao giờ đưa ra một đơn vị tên `""`.

**Không có gì được điền bù.** Tài liệu được nạp trước khi nguồn hoặc người tải lên chỉ
định đơn vị thì không mang đơn vị nào, và không quy tắc nào quyết định được lẽ ra nó
thuộc đơn vị nào. Tài liệu như vậy bị loại khỏi mọi bộ lọc trên chiều này — các đoạn bị
loại theo hướng an toàn — cho tới khi được nạp lại. Cho tới
[#1777](https://github.com/vstorm-co/agenticos/issues/1777), không gì ghi trường này cả,
nên bộ lọc không khớp gì và `filter-values` trả về danh sách rỗng cho mọi bộ tài liệu
trong mọi bản triển khai.

!!! warning "Chuỗi `filter` cũ đã bị ngừng khuyến nghị"

    `POST /rag/search` từng nhận một chuỗi `filter`, trong đó chỉ
    `parent_doc_id == "<id>"` từng được tôn trọng — mọi mệnh đề khác bị bỏ qua mà
    không một lời báo. Giờ nó chấp nhận đúng biểu thức đó và **từ chối mọi thứ khác
    với mã 400** thay vì bỏ qua. Hãy dùng `filters`; cung cấp cả chuỗi lẫn
    `filters.parent_doc_id` là xung đột, cũng trả về 400.

### Theo dõi tài liệu { #document-tracking }


Tài liệu đã nạp được theo dõi trong cơ sở dữ liệu SQL qua model `RAGDocument`:

| Trường | Mô tả |
|-------|-------------|
| `collection_name` | Bộ tài liệu đích |
| `filename` | Tên tệp gốc |
| `filesize` | Kích thước tệp tính bằng byte |
| `filetype` | Phần mở rộng tệp (không có dấu chấm) |
| `status` | `processing`, `done` hoặc `error` — các thành viên của `DocumentStatus`, và là ba giá trị duy nhất cột này chứa. Số lượng *đã lập chỉ mục* của bộ tài liệu lọc theo `done`; cho tới [#148](https://github.com/vstorm-co/agenticos/issues/148) nó lọc theo một giá trị thứ tư mà chưa từng có gì ghi, nên mọi kho tri thức đều báo `indexed_count: 0` dù bao nhiêu tài liệu đã xong |
| `error_message` | Điều gì đã thất bại, nếu `status` là `error` — xem bên dưới |
| `vector_document_id` | ID trong kho vector |
| `chunk_count` | Số đoạn đã tạo. Được ghi từ [#147](https://github.com/vstorm-co/agenticos/issues/147); tài liệu nạp trước đó có giá trị `0` và thẻ của bộ tài liệu chứa nó báo thiếu cho tới khi được nạp lại |
| `storage_path` | Đường dẫn tới tệp gốc (để nạp lại/tải xuống) |
| `organizational_unit` | Tài liệu này thuộc phần nào của tổ chức — từ lần tải lên, hoặc thừa hưởng từ nguồn đồng bộ. `null` với tài liệu không ai xếp loại |
| `created_at` | Thời điểm bắt đầu nạp |
| `completed_at` | Thời điểm hoàn tất nạp |

**Một lần thay thế sẽ loại bỏ hàng mà nó thay thế.** Mọi đường nạp — tải lên, CLI, một
run đồng bộ — đều ghi một hàng theo dõi *mới*, trong khi một lần nạp với `replace=true`
xóa tài liệu vector mà nó thay thế và chèn một tài liệu mới. Vì vậy hàng cũ hơn bị bỏ
lại mô tả những vector không ai giữ: `chunk_count` của nó vẫn bị cộng vào tổng của bộ
tài liệu, và chế độ xem nội dung đã phân tích của nó không có gì để đọc. Do đó việc
hoàn tất một lần nạp sẽ xóa các hàng theo dõi trỏ tới tài liệu vector mà nó đã thay
thế, cùng các bản sao đã lưu của tệp. Nếu không, một thư mục được đồng bộ mỗi đêm sẽ
báo bộ tài liệu tăng thêm đúng bằng kích thước của chính nó mỗi đêm.

**Tài liệu được đồng bộ không giữ bản gốc, và nói rõ điều đó.** Đường tải lên lưu một
bản sao dưới `rag/{collection}` còn đồng bộ thì không: byte của tệp đồng bộ nằm trong
hệ thống mà nó đến từ đó, và sao chép toàn bộ chúng vào đĩa của bản triển khai này chỉ
để một nút bấm hoạt động là chi phí tính theo cả kho dữ liệu chứ không theo từng lần
thất bại. Vì vậy với các tài liệu này `storage_path` trống và `has_file` là false, và đó
là thứ một bề mặt có nút tải xuống phải đọc. **Chạy lại đồng bộ chính là thử lại** — từ
[#990](https://github.com/vstorm-co/agenticos/issues/990), nó bỏ qua mọi thứ không đổi và
tải lại đúng những gì chưa có tài liệu, nên thử lại bốn lỗi trong bốn mươi tệp tốn bốn
lần truyền chứ không phải bốn mươi.

**Mọi đường đều mở hàng trước khi tệp được lập chỉ mục.**

Khi được ghi sau, một hàng ghi thất bại — một trục trặc cơ sở dữ liệu, một tên dài hơn
cột — để lại tài liệu vector đã lưu mà không được theo dõi. Lần chạy `new_only` kế tiếp
khi đó khớp hash của nó và *bỏ qua* tệp trước khi tới bước ghi, nên nó vĩnh viễn tìm
kiếm được, vô hình và không xóa được.

Trường hợp xấu nhất của thứ tự này là một hàng ghi `processing` bên cạnh một tài liệu đã
xong, điều này nhìn thấy được và xóa được.

Đồng bộ qua connector thôi ghi sau trong
[#992](https://github.com/vstorm-co/agenticos/issues/992), và đồng bộ thư mục cục bộ trong
[#997](https://github.com/vstorm-co/agenticos/issues/997) — thay đổi này cũng cho tệp
đồng bộ cục bộ phân tích thất bại một hàng và một lý do. Trước đó nó không có cả hai,
nên log đồng bộ báo bốn trong bốn mươi tệp thất bại mà không nêu tên tệp nào.

**Hàng được đồng bộ cho biết nó theo dõi tệp nào**, trong `source_path`: `gdrive://<id>`,
`s3://bucket/key`, hoặc đường dẫn tuyệt đối với đồng bộ cục bộ hay qua CLI. Đó là thứ
loại bỏ một lần thử trước trên *cùng tệp* — một lần phân tích thất bại không ghi vector
nào, nên bước loại bỏ của `complete_ingestion` không có gì để khớp và cả hai hàng từng
cùng tồn tại, thêm một hàng sau mỗi lần thất bại, mỗi hàng đều được tính vào
`document_count` của bộ tài liệu ([#996](https://github.com/vstorm-co/agenticos/issues/996)).

**Lần tải lên không lưu địa chỉ**, nên không loại bỏ gì. Tên duy nhất của nó là tên tệp
gốc, và đó không phải địa chỉ: hai người có thể tải lên hai tệp `report.pdf` khác nhau
và, với `replace=false`, muốn cả hai cùng tồn tại. Loại bỏ theo tên đó sẽ xóa hàng thất
bại của tệp đầu tiên — chẩn đoán, khả năng thử lại và tệp đã lưu của nó — cho một bên
gọi không hề yêu cầu như vậy. Địa chỉ `NULL` không khớp phép so sánh nào, và đó chính là
câu trả lời mong muốn chứ không phải điều cần lách, đồng thời là giá trị của mọi hàng
được ghi trước khi có cột này.

Bốn điều quyết định một lần loại bỏ được lấy đi những gì, và điều nào cũng từng bị làm
sai lúc đầu:

- **Theo địa chỉ, không bao giờ theo tên tệp.** Đó là va chạm mà
  [#990](https://github.com/vstorm-co/agenticos/issues/990) đã loại bỏ ở phía vector, lần
  này đến từ hướng ngược lại: `a/readme.md` và `b/readme.md` trong cùng bucket có cùng
  tên tệp gốc, nên khớp theo tên sẽ xóa hàng của tệp kia.
- **Trong phạm vi của hàng mới, không bao giờ theo tên bộ tài liệu.** Tên không duy
  nhất, nên hai tổ chức, hoặc hai kho của một tổ chức, có thể đồng bộ cùng một đường dẫn
  vào đó. Hàng được gán vào một kho chỉ loại bỏ các hàng mà kho đó liệt kê — của chính
  nó và các hàng chưa được gán của tenant của nó — còn hàng chưa được gán chỉ loại bỏ
  các hàng chưa được gán của chính tổ chức nó
  ([#2747](https://github.com/vstorm-co/agenticos/issues/2747)).
- **`ERROR`, không phải "không có id vector".** Đó là hai tập khác nhau, và coi chúng là
  một sẽ gây tranh chấp: hàng `PROCESSING` thuộc về một lần thử vẫn đang chạy, và hai lần
  nạp chồng lên nhau của cùng một nguồn sẽ khiến lần thứ hai xóa hàng đang dùng của lần
  thứ nhất — sau đó lần thứ nhất xong, thay thế vector và không tìm thấy hàng nào để
  hoàn tất.
- **Một lần *thay thế* thất bại không phải là một lần nạp thất bại.** `ingest_file` chèn
  tài liệu mới trước khi xóa tài liệu mà nó thay thế, nên một lệnh xóa ném lỗi từng trả
  về lỗi trong khi vector vẫn nằm đó — một hàng `ERROR` không có id vector, mà lần thử kế
  tiếp sẽ loại bỏ và làm các vector đó thành mồ côi. Việc chèn đã thành công là toàn bộ
  câu trả lời: tài liệu cũ còn sót lại được ghi log, và một bản trùng lặp mà ai đó nhìn
  thấy và xóa được thì không phải lỗi cần báo.

Đồng bộ qua connector hoàn toàn không ghi hàng nào cho tới
[#992](https://github.com/vstorm-co/agenticos/issues/992) — câu ở trên chỉ đúng với tải
lên, CLI và đồng bộ *cục bộ*. Một tài liệu từ thư mục Drive tìm kiếm được nhưng vô hình:
không có trong tab Tài liệu của kho tri thức (`GET /kb/{kb_id}/documents` đọc
`get_for_kb`), không có trong `document_count` của chính bộ tài liệu, không xóa được, và
một lần thất bại chỉ là một con số trong log đồng bộ mà không có lý do cho từng tệp ở
đâu cả.

Các lần nạp thất bại có thể được thử lại qua `POST /rag/documents/{id}/retry`. Nó đọc
lại `storage_path` — bản sao mà lần tải lên giữ chính cho mục đích này — và phát đi
bước phân tích lần nữa, thay thế bất cứ thứ gì lần thử thất bại đã lập chỉ mục. Tài liệu
không thất bại, hoặc không có tệp đã lưu — tài liệu có từ trước khi các lần tải lên giữ
tệp, hoặc tài liệu do đồng bộ nạp — sẽ bị từ chối với mã 400 thay vì được chuyển sang
`processing`
([#441](https://github.com/vstorm-co/agenticos/issues/441)).

Thử lại cũng từ chối tài liệu của một tổ chức không được gán vào kho tri thức nào: các
đoạn của nó sẽ được ghi ở phạm vi toàn bản triển khai, nơi kho của tổ chức liệt kê nó
không đọc tới, nên nó phải được tải lên lại. Tài liệu không có tổ chức thuộc về một kho
phạm vi ứng dụng, vốn đọc ở đó, và được thử lại
([#2568](https://github.com/vstorm-co/agenticos/issues/2568)).

### Lần nạp thất bại báo gì { #what-a-failed-ingest-says }

`error_message` là một cột được lưu, hiển thị trên trang tài liệu và trong lịch sử đồng
bộ của một nguồn cho mọi người xem được bộ tài liệu. Vì vậy nó mang một bản tóm tắt chứ
không phải bất cứ điều gì client thất bại tình cờ nói ra:

```
The document could not be indexed (AuthenticationError) - check the
collection's embedding credential, then retry the upload. The worker log has
the full error.
```

Ba phần, và mỗi phần có lý do. **Giai đoạn** — phân tích, lập chỉ mục, ghi kết quả,
hoặc cả một lần đồng bộ — là điều duy nhất người đọc không thể suy ra về sau, và nó phân
biệt một tệp mà trình phân tích của bộ tài liệu này không đọc được với một thông tin xác
thực mà provider đã từ chối. **Kiểu ngoại lệ** được giữ vì tên lớp là một ký hiệu: nó
cho biết thông tin xác thực bị từ chối hay phía thượng nguồn hết thời gian chờ mà không
nêu tên host đã báo điều đó. **Lời khuyên** là điều người đọc thực sự làm được.

Một lần thất bại được báo bởi tối đa ba trình xử lý — giai đoạn đã ném lỗi, bước kiểm
tra rằng một kết quả thất bại trả về không phải `done`, và lớp chặn cuối của luồng — và
trình xử lý **đầu tiên** ghi nhận nó sẽ giữ hàng, vì đó là trình trong cùng và cụ thể
nhất. Một lần thử lại xóa thông báo, để lần thử kế tiếp ghi thông báo của riêng nó.

Thay vào đó, một lời từ chối do chính nền tảng này đưa ra được chuyển nguyên vẹn, vì
thông báo của nó được viết ở đây và là thứ hữu ích nhất để hiển thị: *"No embedding
credential is configured for this collection"*, *"Organization monthly budget
exhausted: $40.15 spent of $40.00 limit"*.

Điều **không** được lưu là văn bản riêng của client thất bại. SDK của provider, `httpx`,
`boto3` và client Google Drive đều đưa yêu cầu chúng đang thực hiện vào thông báo ngoại
lệ, điều thường có nghĩa là một endpoint, một host nội bộ, một bucket, hoặc một URL có
khóa trong chuỗi truy vấn — và khác với thân lỗi HTTP, một cột được đọc lại nhiều tuần
sau bởi bất kỳ ai mở tài liệu thất bại.

Văn bản đó không bị mất: mọi điểm gọi này đều ghi nó bằng `logger.exception`, nên log
worker có thông báo và traceback, và một tác vụ ném lại lỗi có kiểu, thông báo và các
frame cuối trên hàng của nó trong `background_jobs`, nơi chỉ chủ sở hữu bản triển khai
đọc được. `app/services/rag/failures.py` là nơi tách cột và log.

Log có ít người đọc hơn cột, nhưng không phải là nơi an toàn — hãy coi log worker là thứ
chỉ người vận hành đọc, và xem [#440] để biết vì sao bộ lọc che thông tin mà bản triển
khai này đi kèm hiện không làm sạch nó.

[#440]: https://github.com/vstorm-co/agenticos/issues/440


### Thao tác đồng bộ { #sync-operations }

Các thao tác đồng bộ được theo dõi qua model `SyncLog`, ghi lại nguồn, chế độ, tổng số
tệp, số lượng đã nạp/đã cập nhật/đã bỏ qua/thất bại, và thời gian. Xem lịch sử đồng bộ
qua `GET /rag/sync/logs`.

**Một tệp tương ứng với tài liệu đã lưu nào là một câu hỏi duy nhất, và có chỉ mục.**

`IngestionService.existing_document` giao câu hỏi cho `find_existing_document` của kho,
hàm này tra cứu tài liệu theo từng khóa metadata một — `source_path`, rồi một `filename`
mà tài liệu chưa được gán dưới một đường dẫn khác, rồi `content_hash` — theo thứ tự ưu
tiên đó, dừng ở kết quả khớp đầu tiên.

Nó trả về cả id của tài liệu **lẫn** `content_hash` đã lưu của nó, và hai giá trị đi cùng
nhau là có chủ ý: chúng là thông tin về *một* tài liệu. Nếu được tính bằng các lần tra
cứu riêng với quy tắc khác nhau, chúng có thể không khớp, nên một lần đồng bộ từng so
hash của tệp thực với hash của một tài liệu khác và hoặc embed lại tệp không đổi mỗi
đêm, hoặc bỏ qua tệp đã thay đổi vì tưởng là mới nhất
([#548](https://github.com/vstorm-co/agenticos/issues/548)).

`PgVectorStore` phục vụ mỗi lần tra cứu từ một chỉ mục **hash** trên khóa metadata đó.
Dùng hash thay vì btree, vì các lần tra cứu chỉ so sánh bằng và một `source_path` không
giới hạn độ dài — btree sẽ vượt giới hạn kích thước hàng và kéo sập việc nạp tài liệu
theo.

Các chỉ mục được dựng cùng bảng tạo lúc chạy và được điền bù cho các bộ tài liệu cũ hơn
bằng migration `0058_backfill_rag_lookup_indexes`. Nhờ đó bước kiểm tra chỉ là vài câu
lệnh có chỉ mục, thay vì đọc toàn bộ bảng `rag_<collection>` vào bộ nhớ worker như trước
— mỗi tài liệu được nạp một lần, trên một bộ tài liệu có thể chứa hàng trăm nghìn đoạn
([#1102](https://github.com/vstorm-co/agenticos/issues/1102), nửa phần nạp tài liệu của
[#27](https://github.com/vstorm-co/agenticos/issues/27); nửa còn lại phân trang danh sách
tài liệu được theo dõi).

Một phương án dự phòng ở lớp cơ sở vẫn trả lời bằng cách đọc danh sách, dành cho kho
không có chỉ mục để dựa vào.

`new_only` bỏ qua tệp có hash đã lưu khớp, `update_only` bỏ qua tệp không đổi và phớt lờ
tệp mới, còn `full` thay thế bất cứ thứ gì nó khớp. Một kho không trả lời được danh sách
sẽ được coi là "không khớp" chứ không phải là khớp: một truy vấn thất bại không chứng
minh tài liệu không tồn tại, nhưng hành động như thể tài liệu *có* tồn tại sẽ xóa mất
một tài liệu.

**Cả hai luồng, và chúng phải thống nhất.** Một cột `sync_mode` duy nhất phục vụ cả thư
mục cục bộ lẫn connector, nên một chế độ có ý nghĩa khác nhau ở mỗi bên đã là lỗi, bất kể
từng bên làm gì khi đứng riêng.

Đồng bộ qua connector không triển khai điều nào trong số đó cho tới
[#990](https://github.com/vstorm-co/agenticos/issues/990). `sync_mode` chỉ tới được đối
số `replace` của `ingest_file`, và `ingest_file` không bao giờ bỏ qua — nên ở chế độ mặc
định `new_only`, tài liệu trước đó không được tìm thấy cũng không bị xóa, và một **bản
sao thứ hai** được chèn mỗi lần chạy.

Một tuần đồng bộ hằng đêm là bảy bản sao của mọi đoạn, được xếp hạng với nhau trong mọi
lần tìm kiếm và bản nào cũng tốn tiền embedding. Bộ đếm `skipped` bên cạnh được khởi tạo
nhưng không bao giờ tăng, tức là một log đồng bộ báo trung thực `skipped=0` mỗi đêm.

Nơi đưa ra quyết định khác nhau giữa hai luồng, vì tải byte của tệp từ xa có tốn kém.
`update_only` không cần byte để bỏ qua một tệp nó chưa từng thấy, nên câu trả lời đó
được đưa ra trước khi tải xuống; hash thì cần byte, nên tệp không đổi được nhận ra sau
khi tải và trước khi embed, vốn là nửa tốn kém. Tài liệu đã lưu không mang
`content_hash` sẽ được nạp lại thay vì bị coi là mới nhất: bỏ qua một tệp có thể đã thay
đổi là câu trả lời mà không gì về sau sửa lại. Tệp đã được thay thế được tính là một lần
**cập nhật** chứ không phải một lần nạp, dựa trên `replaced_document_id` chứ không dựa
trên câu thông báo trong kết quả.

**Hai điều về việc so khớp, cả hai đều quyết định một tài liệu có tồn tại tiếp hay
không.**

Phương án gần cuối của `existing_document` là khớp theo *tên tệp*, và nó tồn tại để một
tệp tải lên qua trình duyệt rồi sau đó được đồng bộ từ thư mục gốc của nó sẽ được thay
thế thay vì bị nhân đôi — lần tải lên lưu tên tệp làm `source_path`, nên hai bên khớp
nhau và tài liệu vẫn truy cập được theo tên.

Tài liệu mang một địa chỉ **khác** không phải là ứng viên cho nó. Một bucket chứa
`a/readme.md` cạnh `b/readme.md` từng khiến khóa thứ hai tìm thấy tài liệu của khóa thứ
nhất theo tên, nên nội dung giống nhau thì bỏ qua nó còn nội dung khác nhau thì thay thế
tài liệu thứ nhất — đằng nào lần đồng bộ đầu tiên cũng không giữ được cả hai, và không
báo gì.

Va chạm tương tự xảy ra với hai tệp cục bộ cùng tên trong các thư mục khác nhau.

Và một lần thay thế **chèn trước khi xóa**. `insert_document` là nơi tính embedding, nên
một provider từ chối giữa hai câu lệnh từng khiến bộ tài liệu không còn tài liệu nào
trong hai — vĩnh viễn, vì một lần nạp thất bại được trả về chứ không ném lỗi và không gì
thử lại nó. Có cả hai trong lúc chèn là trạng thái mà tìm kiếm vẫn chịu được; không có
cái nào thì không.

Lịch sử của một nguồn là `GET /kb/{kb_id}/sync-sources/{source_id}/logs`.
Nguồn phải thuộc kho đó, nếu không route trả về **404**.
Mỗi run đã ghi giữ kho và tổ chức ban đầu của nó làm ranh giới truy cập:
gán lại một nguồn không cấp cho kho mới quyền truy cập các run riêng tư trước đó.
Việc lọc diễn ra trước giới hạn trang. Các run cũ không ghi kho
vẫn được quy về nguồn của chúng.
Xóa một kho đã ghi sẽ lưu trữ liên kết nguồn lịch sử trước khi ID của kho bị xóa, để lịch sử đó không thể hiện ra qua một nguồn được gán lại.

Đối chiếu, khẳng định tài liệu không đổi và theo dõi vector dùng phạm vi tài liệu của kho
đích. Gán lại một nguồn sẽ xóa trạng thái đồng bộ đã lưu đệm và trạng thái gần nhất của
nó; việc hoàn tất một run đã được nhận cho đích cũ không thể khôi phục chúng.

### Những điều nguồn đồng bộ không được phép quyết định { #what-a-sync-source-is-not-allowed-to-decide }

!!! danger "Ai thả được tệp vào thư mục dùng chung là người chọn chuỗi mà lần đồng bộ kế tiếp xử lý"

    Hai trong số các chuỗi đó từng được tin theo bề ngoài: một tên tệp thực chất là
    đường dẫn (`../../../../home/app/.ssh/authorized_keys` là một tên hợp lệ trên
    Drive), và một id thư mục đi thẳng vào ngôn ngữ truy vấn của Drive.
    `remote_names.py` từ chối cả hai, và `BaseSyncConnector` - không phải từng
    connector - quyết định byte được ghi vào đâu, nên connector thêm sau này thừa
    hưởng lời từ chối thay vì phải nhớ tự làm.

Nội dung của một nguồn không phải thứ bản triển khai có thể tin, và với một thư mục
Drive được chia sẻ ra ngoài tổ chức thì nó thậm chí không phải của tenant: chia sẻ chính
là *mục đích* của việc chia sẻ thư mục.

!!! danger "Tên tệp là một nhãn, không phải một thành phần đường dẫn"

    `../../../../home/app/.ssh/authorized_keys` là một tên tệp hợp lệ trên Drive, và
    connector từng ghi nguyên văn `dest_dir / file.name` — ra ngoài thư mục tạm mà
    worker đã tạo, tới bất cứ đâu uid của nó ghi được, rồi nạp tài liệu từ đó.

Giờ đây tên được rút gọn về thành phần cuối cùng, và kết quả được *phân giải và xác nhận*
là con của thư mục đồng bộ. Nhờ vậy `..`, các dạng mã hóa của nó, các ký tự trông giống
nó, và một symlink đã nằm sẵn trong thư mục là **một câu hỏi duy nhất** chứ không phải
một danh sách cách viết phải liên tục cập nhật.

Tên hoàn toàn không phải là thành phần nào — `..`, `.`, `/` — bị từ chối. Mọi tên khác
được ghi vào bên trong như một tệp.

**Đích ghi là câu trả lời của `BaseSyncConnector`, không phải của connector.** Phần triển
khai được đưa một đường dẫn và ghi vào đó (`_fetch`), và đó là điều khiến connector thêm
sau này thừa hưởng lời từ chối thay vì phải nhớ tự làm.

**Id thư mục đi vào một ngôn ngữ truy vấn.** Truy vấn Drive bọc id thư mục cha trong dấu
nháy đơn, nên `x' in parents or name contains 'salary` là một truy vấn hợp lệ và rộng
hơn. Giờ id thư mục được kiểm tra theo những gì Google có thể cấp — chữ cái, chữ số, `-`
và `_` — tại nơi dựng truy vấn, là phễu duy nhất mà cả thư mục đã cấu hình lẫn mọi id
thư mục con đều đi qua. `validate_config` hỏi cùng câu hỏi đó, nên một giá trị độc hại
được trả lời ngay bởi route đã nhận nó thay vì bởi một log đồng bộ một giờ sau.

**Nguồn Google Drive chạy bằng thông tin xác thực riêng của nó, hoặc không chạy.**
Connector từng lùi về `GOOGLE_DRIVE_CREDENTIALS_FILE` mỗi khi không có
`service_account_json`, nghĩa là id thư mục của một tenant quyết định những gì được liệt
kê dưới service account của *người vận hành* và bất cứ thứ gì đã được chia sẻ cho tài
khoản đó. Phương án lùi đó đã bị bỏ; cài đặt này giờ chỉ phục vụ lệnh CLI
`rag-sync-gdrive`, do người vận hành chạy từ shell của chính họ.

### Thông tin xác thực là bí mật trong vault, không phải trường cấu hình { #the-credential-is-a-vault-secret-not-a-config-field }

!!! danger "Thông tin xác thực không bao giờ được đặt trong `CONFIG_MODEL` của connector"

    `sync_sources.config` cho biết cách *tìm* tài liệu. Thứ dùng để xác thực là một
    bí mật trong vault mà nguồn chỉ định trong `secret_id` - và không có phương án lùi
    cấp toàn bản triển khai, vì phương án lùi nghĩa là id thư mục của một tenant quyết
    định những gì được đọc dưới danh tính của người vận hành.

Thứ mà nguồn chỉ định trong `secret_id` là `gcp_service_account` cho Drive, một cặp
`aws_credentials` cho S3 hoặc `git_token` cho repository Git, được connector khai báo là
`SECRET_KIND` và được đưa cho trình hướng dẫn dưới dạng `secret_kind` trong danh sách
connector.

Trước đây nó nằm trong `config`, được mã hóa bởi `app/core/crypto.py` — một khóa Fernet
cấp toàn bản triển khai cho thông tin xác thực của mọi tenant, chính là điểm yếu mà vault
tồn tại để loại bỏ, và là nơi duy nhất mà câu "there is no second mechanism" của
`CLAUDE.md` không đúng. Module đó đã bị bỏ
([#937](https://github.com/vstorm-co/agenticos/issues/937)). Kéo theo ba điều:

- **Thông tin xác thực được thêm một lần và được tham chiếu.** Năm kho tri thức lấy dữ
  liệu từ một thư mục Drive từng có nghĩa là cùng một JSON được dán năm lần, xoay vòng
  năm lần và thu hồi ở năm nơi. Giờ nhân bản một tích hợp sẽ sao chép tham chiếu.
- **Trình hướng dẫn đưa ra những gì tổ chức đang giữ**, được lọc theo loại connector
  cần, và liên kết tới Vault khi chưa có — `InlineSecret` không được dùng ở đây vì nó
  chỉ xử lý `api_key`, còn service account là một biểu mẫu nhiều trường mà chỗ đúng của
  nó là Vault.
- **Service từ chối cấu hình mang thông tin xác thực.** Gửi các tên trường cũ sẽ nhận
  câu trả lời "a credential does not go in a source's configuration", thay vì bị bỏ đi
  khiến nguồn được lưu rồi không xác thực được.

Việc đọc diễn ra ở nơi có session và tenant: worker mở niêm phong bí mật cho chính tổ
chức của nguồn và đưa nó cho connector cùng với cấu hình. Connector không thể tự truy
cập vault, và nguồn có bí mật đã bị xóa sẽ không đồng bộ nữa — các connector không có
phương án lùi cấp toàn bản triển khai và không được phép có.

### Cuối cùng ai đọc được những gì một nguồn đã nạp { #who-ends-up-able-to-read-what-a-source-ingested }

**Bộ tài liệu là ranh giới quyền, và tầm với của một nguồn là quyền của thông tin xác
thực được thu hẹp bởi cấu hình của chính nó.** Một nguồn đồng bộ nạp vào đúng một bộ tài
liệu, quyền truy cập được quyết định ở cấp bộ tài liệu (xem
[Ai được truy cập một bộ tài liệu](#who-may-reach-a-collection)), và bên trong không có
cô lập theo từng tài liệu — nên **mọi thứ nguồn đó đọc được đều trở nên đọc được với
mọi người có quyền đọc bộ tài liệu đó.**

Hai nửa của tầm với đó không đáng tin như nhau, và đây là phần đáng biết.

Nguồn Drive bị giới hạn bởi `folder_id` và nguồn S3 bởi `bucket` và `prefix`, nên một
thông tin xác thực rộng được trỏ vào một thư mục chỉ nạp một thư mục.

Nhưng `config` là một trường trên hàng, ai có `collections:edit` trên bộ tài liệu đó
đều sửa được.

!!! warning "Cấu hình thu hẹp tầm với nhưng không thể dựa vào nó để giữ tầm với hẹp"

    Quyền của chính thông tin xác thực là mức trần mà không gì trong sản phẩm này nâng
    lên được.

    Một token Confluence dùng được cho cả instance, trên một nguồn mà sau này ai đó trỏ
    lại vào một space rộng hơn, sẽ công bố cả instance cho mọi thành viên có
    `collections:view`. Cùng token đó nếu chỉ có phạm vi một space thì không thể, bất
    kể cấu hình nói gì.

Đó là quyết định mà ai đó phải đưa ra, và câu trả lời của nền tảng là làm cho nó **tường
minh thay vì khéo léo**. Phương án thay thế — sao chép ACL riêng của từng nguồn vào kho
và lọc lúc truy xuất — không nằm trong lộ trình, và lý do đáng được nêu ra để nó không
bị đề xuất lại như một lợi ích hiển nhiên:

- **Không có bản đồ danh tính.** ACL của SharePoint nêu các principal Entra, ACL của
  Confluence nêu tài khoản Atlassian, và không cái nào là một hàng
  `organization_members`. Đoán sự tương ứng qua địa chỉ email là cách một nền tảng cấp
  cho sai người quyền truy cập đúng tài liệu.
- **ACL là mục tiêu di động.** Một quyền thay đổi ở nguồn sẽ không hiện ra ở đây cho
  tới lần đồng bộ kế tiếp, nên ACL được sao chép là *phân quyền đã cũ* — còn tệ hơn
  không có, vì nó trông như một câu trả lời.
- **Trình thu thập web hoàn toàn không có ACL**, còn ACL của repository git là của nền
  tảng lưu trữ chứ không phải của tài liệu. Một mô hình chỉ hoạt động cho hai trong số
  các connector ứng viên thì không phải là mô hình.

Vì vậy quy tắc cho người tạo nguồn, và điều mà một bước của trình hướng dẫn phải nói:
**giới hạn phạm vi của thông tin xác thực, không chỉ của cấu hình.** Một service account
được chia sẻ vào một thư mục, một ứng dụng Entra được chấp thuận cho một site thay vì cả
tenant, một token Confluence giới hạn trong một space — đó là nửa tầm với mà việc sửa
nguồn không thể mở rộng. Trỏ một thông tin xác thực rộng vào bộ tài liệu `personal` thu
hẹp người đọc nhưng không thu hẹp những gì đã nạp; một thông tin xác thực hẹp trên bộ
tài liệu `org` là hình mẫu nên hướng tới.

**Ai đã quyết định đều được ghi lại.** Tạo, nhân bản, trỏ lại và xóa một nguồn đều ghi
một mục audit - `sync_source.created`, `.updated`, `.deleted` - nêu người thực hiện,
connector, bộ tài liệu và *id* của bí mật, không bao giờ là tài liệu cấu hình. Một lần
cập nhật chuyển nguồn sang bộ tài liệu khác cũng ghi lại bộ tài liệu nó rời đi, vì nếu
không, đổi tên và thay đổi đối tượng người đọc sẽ là cùng một mục. Một lần nhân bản được
ghi là một lần tạo, nêu hàng mà nó bắt nguồn: nó trỏ một thông tin xác thực mà ai đó đã
giới hạn phạm vi vào một bộ tài liệu khác, nên đối tượng người đọc thay đổi trong khi
không gì về thông tin xác thực thay đổi (#983).

**Và điều đó được nói ra trước, không chỉ sau.**

Bước cuối của trình hướng dẫn — bước quyết định bộ tài liệu — nêu thông tin xác thực và
đối tượng người đọc *cùng nhau*, vì cặp đó chính là quyết định:

> *"&lt;credential&gt; can read whatever it has been granted, and everything it
> ingests becomes searchable in &lt;collection&gt; by …"*

Connector không xác thực bằng gì thì không có thông tin xác thực để nêu, và câu này
không bịa ra một cái. Câu này cũng không nêu thông tin xác thực khi người đọc nó không
có `secrets:view`.

Mỗi phạm vi kết thúc câu đó theo cách khác — `personal` là chủ sở hữu, `org` là mọi
người xem được bộ tài liệu, `app` là bất kỳ ai trong bản triển khai — và một tích hợp
không được gán vào kho tri thức nào sẽ nói rằng chưa gì tìm kiếm được nó.

Câu này không chờ *bộ chọn* bộ tài liệu, vốn chỉ xuất hiện khi có nhiều hơn một bộ tài
liệu để chọn. Trường hợp dẫn tới báo cáo này là một kho tri thức chỉ có đúng một bộ tài
liệu, khi đó không có gì để chọn mà hệ quả vẫn y như vậy (#982).

Nhân bản cũng nói điều đó, với lý do ở trên: đó là cách duy nhất để thay đổi đối tượng
người đọc của một nguồn từ chính giao diện của sản phẩm này. Trỏ lại một nguồn hiện có
là một lệnh `PATCH` trên `collection_name` tới `/rag/sync/sources/{id}`. Trình sửa nguồn
trên tab **Đồng bộ** của kho tri thức không gửi lệnh đó, và
`PATCH /kb/{kb_id}/sync-sources/{source_id}` của chính kho đó từ chối `collection_name`
trỏ tới kho khác - nên việc trỏ lại chỉ thực hiện được qua API và CLI, nơi mục audit ở
trên là thứ ghi nhận nó.

### Một connector mới cần đáp ứng gì { #what-a-new-connector-owes }

Một connector là `list_files` + `_fetch` + một `CONFIG_MODEL`, và các lệnh gọi API là
phần dễ. `CONFIG_MODEL` là một model Pydantic của các trường cấu hình; danh sách
connector công bố `model_json_schema()` của nó dưới dạng `config_schema`, nên trình
hướng dẫn vẽ biểu mẫu bằng `SchemaForm` - cùng dạng mà một capability công bố
([#1093](https://github.com/vstorm-co/agenticos/issues/1093)).

**Một kho đối tượng
còn ít hơn thế**: S3, Azure Blob và GCS là một connector với ba client, nên
`ObjectStoreConnector` giữ vòng lặp liệt kê, địa chỉ `<scheme>://<container>/<key>` và
việc bỏ qua các mục đánh dấu thư mục, còn lớp con cung cấp một client, một `SCHEME`, và
trường nào của `CONFIG_MODEL` chỉ định container - `bucket` cho S3 và GCS, `container`
cho Azure. `S3Connector`
là lớp con đó ([#988](https://github.com/vstorm-co/agenticos/issues/988)); hai hook của
nó cố ý là thao tác chặn, vì cả ba SDK đều vậy, và lớp dùng chung chạy chúng trên một
luồng worker.

Có ba điều không hề dễ, và một connector thiếu chúng là một hóa đơn hoặc một bất ngờ
chứ không phải một tính năng:

- **Tín hiệu thay đổi.** Đường đồng bộ so sánh một tín hiệu từ
  [#990](https://github.com/vstorm-co/agenticos/issues/990), và thứ nó so sánh là
  `content_hash` của các byte — nghĩa là nó tải tệp xuống để biết tệp không đổi. Điều đó
  tiết kiệm embedding chứ không tiết kiệm việc truyền tải. Một connector có thể trả lời
  "đã thay đổi chưa?" *mà không cần* byte thì nên nói rõ trong docstring — token `delta`
  của Graph, `version.number` của một trang, một commit sha, một `ETag` HTTP — vì một
  tín hiệu mà luồng đọc được trước khi tải xuống là khác biệt giữa một lần đồng bộ hằng
  đêm chỉ tốn một lần liệt kê và một lần tốn cả thư mục. `content_hash` là phương án dự
  phòng khi hệ thống từ xa thực sự không cung cấp tín hiệu nào.
- **Thông tin xác thực được giới hạn phạm vi tại nguồn.** Xem phần ở trên. `SECRET_KIND`
  của connector cho biết thông tin xác thực có dạng gì; không gì trong nền tảng nói được
  nó được cấp rộng tới đâu, đó là lý do hướng dẫn thuộc về nơi tạo nguồn.
- **Số lượng tệp đã được ai đó cân nhắc.** Đọc danh sách tài liệu của một bộ tài liệu vẫn
  là quét toàn bộ
  ([#27](https://github.com/vstorm-co/agenticos/issues/27)), nên một connector mang về
  hàng nghìn tệp khiến việc phân trang đó trở nên cấp bách chứ không chỉ là cho gọn gàng.
- **Danh sách biết nó có đầy đủ hay không.** Một lần đồng bộ gỡ các tài liệu mà nguồn của
  nó đã đưa vào trước đây và không còn liệt kê, nên `list_files` trả về một
  `RemoteListing` có `complete` cho biết những gì nó nêu có phải là tất cả hay không.
  Danh sách chạy xong hoặc ném lỗi thì theo cấu trúc là đầy đủ. Danh sách có thể dừng
  giữa chừng - trình thu thập web khi chạm mức trần số trang, hoặc sau một trang hết
  thời gian chờ - báo `complete=False`, và run đó không gỡ gì
  ([#984](https://github.com/vstorm-co/agenticos/issues/984)). Việc gỡ được giới hạn
  theo `rag_document_claims`, không theo `source_path`: hai nguồn có thể cùng cấp dữ liệu
  cho một bộ tài liệu và liệt kê cùng một tài liệu, nên mỗi nguồn liệt kê một tài liệu
  sẽ khẳng định quyền với nó. Nguồn thôi liệt kê tài liệu sẽ bỏ khẳng định của mình, và
  tài liệu chỉ bị gỡ khi không còn nguồn nào cấp dữ liệu cho bộ tài liệu khẳng định nó
  ([#1879](https://github.com/vstorm-co/agenticos/issues/1879)).

**Connector đồng bộ không phải là MCP server.** MCP là cách agent truy cập một sản phẩm
*trực tiếp*, giữa lúc chạy; nguồn đồng bộ là một lần kéo dữ liệu hàng loạt theo lịch có
phát hiện thay đổi, cho ra các đoạn trong pgvector. Notion-làm-công-cụ là một MCP
server; Notion-làm-kho-dữ-liệu là một connector. Nhiều ứng viên thực sự là cả hai, và câu
hỏi cần trả lời trước khi viết là đang xây nửa nào — xem [mcp](mcp.md).

Connector nào đang được xây, và theo thứ tự nào, được quyết định trong
[#938](https://github.com/vstorm-co/agenticos/issues/938): trình thu thập web
([#984](https://github.com/vstorm-co/agenticos/issues/984), đã phát hành thành connector
`web` - xem [thiết lập website](howto/configure-sync-sources.md#website-setup)), SharePoint và
OneDrive ([#985](https://github.com/vstorm-co/agenticos/issues/985), đã phát hành thành
connector `sharepoint` - xem [thiết lập SharePoint và
OneDrive](howto/configure-sync-sources.md#sharepoint-and-onedrive-setup)), Confluence
([#986](https://github.com/vstorm-co/agenticos/issues/986)), tài liệu của repository git
([#987](https://github.com/vstorm-co/agenticos/issues/987)), và sau đó là Azure Blob và
GCS, có điều kiện đã được đáp ứng: `S3Connector` là một lớp con của
`ObjectStoreConnector`, nên mỗi cái chỉ là một client và một `CONNECTOR_TYPE` chứ không
phải bản sao thứ hai của vòng lặp liệt kê
([#988](https://github.com/vstorm-co/agenticos/issues/988)).

Notion, Slack và kho lưu trữ email hiện được quyết định là **không làm**, mỗi cái với một
lý do được ghi ở đó — hai cái cuối vì một cuộc trò chuyện truy xuất kém và các tích hợp
kênh đã đưa agent vào *trong* Slack.

### Lời từ chối của connector nêu trường mà nó nói tới { #a-connectors-refusal-names-the-field-it-is-about }

`validate_config` trả về một `ConfigRefusal` — một câu, và trường mà câu đó nói tới —
hoặc `None` khi cấu hình chấp nhận được. Connector nêu trường trong `CONFIG_MODEL` của
chính nó; `SyncSourceService` gắn trường đó vào gốc của tài liệu mà trình hướng dẫn gửi
lên (`folder_id` → `config.folder_id`) và ném nó cùng `refused_field`, nên nó tới trình
duyệt dưới dạng `details["fields"]` theo đúng dạng mà biểu mẫu đọc
(`app/core/field_errors.py`) và bước cấu hình đánh dấu ô nhập mà connector đã từ chối.

Trước đây nó trả về `(bool, str | None)`, và một cờ kèm một câu không thể nói *ô nào
trong bốn ô nhập* bị sai. Bước kiểm tra id thư mục ở trên biết, nhưng bên đọc thì không:
trình hướng dẫn hiển thị một dòng văn xuôi dưới bốn ô.

Việc nêu trường là tùy chọn, và cố ý như vậy. Connector có thể từ chối một cấu hình mà
không quy lỗi cho một phần cụ thể — kết nối thất bại, hai thông tin xác thực không thuộc
cùng một tài khoản — và `ConfigRefusal(message=...)` không có trường là câu trả lời trung
thực trong trường hợp đó. Bịa ra một tên trường sẽ khiến ai đó đi sửa một giá trị đã được
chấp nhận. `checked_drive_folder_id` không nêu trường nào vì cùng lý do: nó phục vụ ba
nơi nhận và chỉ một trong số đó được gửi một biểu mẫu để đánh dấu.

### Mô tả ảnh { #image-description }

Khi xử lý tài liệu có chứa ảnh, hệ thống có thể tùy chọn mô tả ảnh bằng khả năng thị giác
của LLM. Mô tả ảnh là một cài đặt theo từng bộ tài liệu: bật nó trong cấu hình nạp tài
liệu của kho tri thức và chọn ở đó một hồ sơ model có khả năng thị giác. Bộ chọn này cũng
là bộ chọn mà trình xây dựng agent dùng, nên có thể định nghĩa provider, model và khóa
của nó mà không rời hộp thoại — một bản triển khai chưa có hồ sơ model nào không phải là
ngõ cụt. Điều nó không cung cấp là xóa hồ sơ: việc đó thuộc về nơi quản lý model của tổ
chức, và hồ sơ đang được agent dùng thì hoàn toàn không xóa được.

PyMuPDF bỏ qua việc trích xuất ảnh nhúng khi mô tả ảnh tắt. Khi bật, mỗi xref ảnh được
trích xuất một lần cho mỗi tài liệu, các tham chiếu lặp lại trên một trang được gộp lại,
và các ảnh có byte giống hệt nhau chỉ được mô tả một lần. Mỗi trang tham chiếu tới một ảnh
vẫn nhận phần mô tả của ảnh trong văn bản để phục vụ tìm kiếm ngữ nghĩa. Các đoạn mang
văn bản đó mà không sao chép các ảnh nhúng của trang.

## Từ một kênh { #from-a-channel }

Tệp gửi tới bot Slack, Teams, Telegram hoặc Mattermost đi vào đây, không đi đường bên
cạnh. Adapter tải tệp bằng thông tin xác thực riêng của bot, tệp đi qua cùng bước kiểm
tra như tệp tải lên từ trình duyệt, và trở thành cùng một hàng `ChatFile` — nên việc
định tuyến ở trên áp dụng nguyên vẹn và kênh không thể trở thành đường dễ dãi hơn.

Điều khác biệt duy nhất là lời từ chối trông thế nào: không có biểu mẫu để hiển thị lỗi,
nên tệp quá lớn hoặc thuộc loại không được hỗ trợ được nêu tên trong câu trả lời của bot.
Xem [Kênh](channels.md#files).

## Tóm tắt { #recap }

- Yêu cầu tải lên trả về **202** và được lập chỉ mục trong worker, được chuyển giao bằng
  `spawn_after_commit` để hàng đã được lưu bền vững trước khi có gì tìm tới nó.
- Phân tích và I/O byte chạy trên một **pool riêng có giới hạn**, không bao giờ trên
  executor dùng chung vốn còn đảm nhận việc băm mật khẩu.
- **Mỗi bộ tài liệu một bảng**, được tạo lúc chạy, không thuộc sở hữu của gì trong
  Alembic — và tên phải còn trống, vì không gian tên vector là toàn cục trong bản triển
  khai.
- Mỗi luồng worker tự dựng và **hủy engine riêng của nó**. Lỗi kết nối giữa chừng một lô
  lớn có dạng này.
- **Thông tin xác thực là mức trần; cấu hình thì không.** Gắn một token có phạm vi rộng
  vào một bộ tài liệu sẽ công bố mọi thứ nó chạm tới được cho mọi người xem được bộ tài
  liệu đó.
