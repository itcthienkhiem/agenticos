---
source_sha: "d30c628ff803"
---

# Agent đầu tiên của bạn { #your-first-agent }

Trang này đi trọn một lượt: khóa của provider, một model, một agent biết trả lời,
một phiên bản đã xuất bản, và một lần chạy có ghi nhận chi phí.

Mất khoảng mười lăm phút và khoảng một xu tiền token.

Trước hết bạn cần một hệ thống đang chạy — xem [Cài đặt](install.md).

!!! tip "Sản phẩm cũng sẽ hướng dẫn bạn làm việc này"

    Lần đầu tiên ai đó đăng nhập, một phần hướng dẫn mở ra trên trang Tổng quan,
    và khi hoàn tất, nó đề nghị cùng bạn xây agent đầu tiên, thao tác trên chính
    các hộp thoại thật.

    Cách làm thủ công vẫn đáng đọc một lần, và đó là nội dung trang này. Cách có
    hướng dẫn được mô tả [ở cuối trang](#the-guided-walkthrough).

## 1. Lưu khóa của provider { #1-store-a-provider-key }

**Cài đặt → Vault → Thêm thông tin xác thực.**

Chọn provider, dán khóa và đặt nhãn. Giá trị được niêm phong ngay lập tức, và không
có endpoint nào trả nó về — thứ bạn nhận lại chỉ là nhãn và bốn ký tự cuối.

!!! info "Vì sao là vault mà không phải tệp cấu hình"

    Khóa nằm trong biến môi trường thuộc về bản triển khai. Khóa nằm trong vault
    thuộc về một **tổ chức**, nhờ vậy một bản triển khai phục vụ được nhiều tổ chức
    mà không bên nào tiêu được budget của bên kia.

    Bản mã hóa gắn với tổ chức đã lưu nó và không thể giải mã cho tổ chức khác.

## 2. Thêm model { #2-add-a-model }

**Agent → một agent bất kỳ → Xây dựng → Model.**

Chọn provider, rồi chọn model, rồi chọn khóa đã lưu sẽ trả tiền cho model đó.

Danh sách model lấy từ provider nếu provider công bố, và từ danh sách rút gọn đi kèm
nếu không. Đó chỉ là gợi ý, không phải ràng buộc — provider có thể ra model mới ngay
sáng hôm sau khi danh mục được cập nhật, nên bạn gõ tên nào cũng được chấp nhận.

Thứ bạn vừa tạo là một **hồ sơ model**: một model có tên, đi kèm một khóa có tên.

Đặt tên chính là mục đích. Nhờ đó bạn có thể thay khóa, hoặc chuyển mọi agent sang
model mới, mà không phải sửa agent nào.

## 3. Xây dựng agent { #3-build-the-agent }

**Agent → Agent mới.**

!!! tip "Hoặc bắt đầu từ một mẫu"

    **Agent → Mẫu agent** có sẵn hai mươi chín agent: hai mươi tám agent chia theo
    ngành, và **AgenticOS** trong nhóm *Đa dụng* - một agent cho mọi việc, làm việc
    trong workspace, lập kế hoạch, giao việc cho agent chuyên trách và tìm kiếm trên
    web. Mỗi mẫu có sẵn chỉ dẫn, đã bật capability và cài kèm các skill cần dùng.

    Mẫu được tạo dưới dạng **bản nháp** chứ không xuất bản ngay, và đó là chủ ý: mẫu
    không thể chọn model thay bạn, và nó chưa từng thấy bộ tài liệu của bạn. Phần còn
    lại của trang này là những việc bạn làm tiếp, dù đi theo cách nào.

Tên agent trở thành handle để gọi nó từ Slack và API, và được cố định khi tạo —
`Support Copilot` trở thành `@support-copilot`.

Tab **Xây dựng** gồm chỉ dẫn và model, và chỉ dẫn quyết định toàn bộ hành vi của
agent:

```markdown
You are Support Copilot.

Answer from the product wiki and cite the document you used.
If the wiki does not cover it, say so rather than guessing.
Never quote a price - route those to sales.
```

Ví dụ trên bằng tiếng Anh; bạn có thể viết chỉ dẫn bằng tiếng Việt. Hãy viết bằng
Markdown. Model đọc được cấu trúc, và tiêu đề cùng danh sách giúp một prompt dài dễ
theo dõi.

!!! note "Không có nút Lưu"

    Bản nháp tự lưu khi bạn gõ. Một Builder có nút Lưu là một Builder nơi bạn đóng
    tab và mất hai mươi phút chỉ dẫn.

## 4. Trao capability cho agent { #4-give-it-capabilities }

**Hộp công cụ.**

Mỗi capability cho thấy chính xác nó đóng góp gì — từng công cụ, mô tả, và các tham
số model phải điền — *trước khi* bạn bật nó. Đọc một capability không có nghĩa là
cấp nó.

Có hai điều nên biết ở đây:

- **Tên và mô tả công cụ cũng là prompt.** `search_refund_policy` được chọn cho
  những câu hỏi mà `search_documents` bị bỏ qua. Cả hai đều sửa được cho từng agent.
- Không có gì yêu cầu phê duyệt cho đến khi bạn đặt. Hãy đặt **Luôn hỏi** cho một
  capability, hoặc một công cụ, mà một người cần xem trước khi nó chạy.

## 5. Cho agent thứ gì đó để đọc { #5-give-it-something-to-read }

**Tri thức → Bộ tài liệu** cho tài liệu. **Skill** cho bí quyết đã viết sẵn.

Sự khác biệt rất quan trọng:

| | |
|---|---|
| **Bộ tài liệu** được *tìm kiếm* | Model chọn tìm gì, và không bao giờ mở rộng được phạm vi tìm |
| **Skill** được *đọc* | Agent chỉ nạp skill khi thấy nó liên quan, nên hai mươi skill gần như không tốn ngữ cảnh |

Mỗi bộ tài liệu cho biết nó có bao nhiêu tài liệu, vì gắn một bộ rỗng sẽ tạo ra agent
tìm kiếm, không thấy gì và nói như vậy — trông như agent bị lỗi chứ không phải bộ tài
liệu rỗng.

## 6. Đặt giới hạn và chọn người được báo { #6-set-a-limit-and-say-who-is-told }

**Giới hạn.** Mức trần hằng tháng bằng đô la, giới hạn số bước, và ai được thông báo.

Giới hạn số bước là thứ mọi người hay quên. Nó chặn kiểu chạy mất kiểm soát còn lại:
một vòng lặp công cụ rẻ mỗi lần gọi nhưng không bao giờ kết thúc. Budget chỉ tính tiền
cho vòng lặp đó; giới hạn số bước mới dừng được nó.

Trong **Cảnh báo**, chọn ai được báo khi agent này dừng vì chạm mức trần hoặc dừng chờ
phê duyệt. Mặc định, quản trị viên và chủ sở hữu agent được báo về budget, còn người
khởi động run cùng quản trị viên được báo về phê duyệt — để một run do lịch khởi động
không bị treo mà không ai hay.

[Quản trị](governance.md) giải thích budget, phê duyệt và cảnh báo phối hợp với nhau ra sao.

## 7. Xuất bản { #7-publish }

**Xuất bản** kiểm tra bản nháp trước, nên đây cũng là lúc bạn phát hiện spec đang trỏ
tới một bộ tài liệu đã bị ai đó xóa.

!!! success "Spec trỏ tới thứ không còn tồn tại bị từ chối ở đây, không bao giờ ở lúc chạy"

    Đó chính là lý do kiểm tra diễn ra khi xuất bản: có người đang nhìn vào biểu mẫu
    và sửa được, thay vì ba tuần sau mới phát hiện trong một run do lịch khởi động.

Xuất bản đóng băng một **phiên bản**. Run ghi lại phiên bản đã chạy, nên việc agent
làm hôm thứ Ba tuần trước vẫn truy vết được sau hàng chục lần sửa.

## 8. Chạy thử { #8-run-it }

**Chạy thử**, ở phần đầu trang, mở một cuộc trò chuyện với agent đã xuất bản. Hãy hỏi
nó điều gì đó.

Sau đó xem **Hoạt động**: run, phiên bản đã chạy, model được dùng, số token và chi phí.
Nếu một công cụ cần phê duyệt, nó nằm trong hàng chờ ở đó.

## 9. Đưa agent ra ngoài { #9-put-it-somewhere }

**Khả dụng** là nơi agent không còn chỉ nằm trong Builder:

| | |
|---|---|
| **Kênh truy cập** | Ai được chạy agent, và bằng cách nào — khóa API, liên kết công khai |
| **Bot kênh chat** | Slack và Telegram. `@support-copilot` trong một kênh chạy với tư cách *người gửi*, không bao giờ với tư cách bot |
| **Nhúng** | Widget cho trang web của bạn |
| **Môi trường** | Con trỏ có tên tới các phiên bản, để staging và production có thể khác nhau |

## Xuất agent { #export-it }

**Tải xuống** cho bạn spec dạng YAML.

Nó ghi tham chiếu — một hồ sơ model, một bộ tài liệu, một bí mật — và không bao giờ
ghi giá trị, nhờ vậy an toàn để commit vào repository của bạn và review như code.

```yaml
name: Support Copilot
instructions: |
  You are Support Copilot.
  Answer from the product wiki and cite the document you used.
model_profile_id: 8f1c...
capabilities:
  - id: knowledge
    config: { default_top_k: 8 }
collection_ids: [b2a9...]
budget:
  monthly_usd: 50
```

## Tóm tắt { #recap }

Chín bước, và hình dạng của chúng cũng là hình dạng của nền tảng:

1. Niêm phong một **khóa** trong vault, theo từng tổ chức.
2. Đặt tên một **hồ sơ model**, để khóa và model đổi được mà agent không đổi.
3. Viết **chỉ dẫn**.
4. Bật **capability**, và chọn cái nào cần phê duyệt.
5. Gắn **tri thức** để tìm kiếm và **skill** để đọc.
6. Đặt **budget** và **giới hạn số bước**, và chọn người được báo.
7. **Xuất bản**, đóng băng một phiên bản và kiểm tra spec.
8. **Chạy**, và xem chi phí.
9. Đưa agent tới **nơi khác** ngoài Builder.

Mọi thứ sau đây là làm thêm bước 4, 5 và 9.

## Hướng dẫn từng bước trong sản phẩm { #the-guided-walkthrough }

Sản phẩm tự hướng dẫn cách dùng, và nên biết nó làm thế nào — vì phần hướng dẫn cũng
là cách bất kỳ ai bạn giao hệ thống sẽ học nó.

**Nó hiện một lần, và nút ? phát lại.** Việc hoàn tất, bỏ qua hay đóng hướng dẫn được
ghi nhớ theo tài khoản chứ không theo trình duyệt, nên nó không hiện lại trên thiết bị
khác. Nút **?** ở đầu mỗi trang có hướng dẫn phát lại các mẹo của trang đó khi cần.

Nút này chỉ có ở nơi có gì để phát lại. Một mục không có điểm dừng nào — các trang
quản trị bản triển khai — **không có nút ?**, thay vì có một nút mở ra hướng dẫn rỗng.
Khi rời hướng dẫn, nó nói rõ điều này, để không ai phải tình cờ mới phát hiện ra nút **?**.

**Khi hoàn tất, nó đề nghị cùng bạn xây agent đầu tiên.** Đây là một luồng tương tác,
không phải chỉ làm nổi bật: nó chỉ vào các nút thật, bạn thao tác trên hộp thoại thật,
và nó chuyển bước ngay khi thứ cần tạo thực sự được tạo.

Trong lúc chạy, trang bị **đóng băng** — mọi thứ mờ đi trừ nút mà bước đó nói tới, để
bạn không đi lạc giữa chừng và bỏ một bước dở dang ở sai trang. Chế độ đóng băng tự
tránh sang một bên khi hộp thoại hoặc bộ chọn mở ra, nên nút mà bước đó chỉ tới luôn
dùng được.

Nó thích ứng. Nó đi theo các bước ở trên, kiểm tra tổ chức đã có gì, và chỉ dừng ở chỗ
còn thiếu — hướng dẫn một workspace chưa có model cách thêm model, hoặc báo cho một
builder không đủ quyền biết điều đó, thay vì im lặng dẫn họ tới bước xuất bản sẽ từ
chối một agent chưa có model.

**Tri thức, skill và MCP là nơi nó làm nhiều nhất.** Nếu đã có một mục, luồng chỉ cho
bạn chỗ gắn nó. Nếu chưa có, nó chuyển sang màn hình riêng của mục đó trước và *hỏi
tại đó* — "chưa có kho tri thức, tạo một cái nhé?" — để câu hỏi xuất hiện đúng nơi
có câu trả lời.

Nếu bạn đồng ý, nó hướng dẫn tạo ngay tại chỗ, không chỉ tới nút bấm: nó theo bạn vào
tận hộp thoại, đóng khung từng trường và nói cần điền gì — tên skill mà model dùng để
gọi, mô tả quyết định khi nào skill được đọc, công tắc chuyển sang Nguồn nơi viết bí
quyết — và đi tiếp khi thứ đó thực sự được tạo.

Sau đó nó dẫn bạn quay lại bằng cách *chỉ*: vào **Agent** trên thanh bên, vào biểu
tượng bút chì của chính agent bạn vừa xây, vào tab Tri thức nơi kho mới được gắn. Đường
quay lại chờ bạn bấm thay vì tự chuyển trang, để bạn học được đường đi trong ứng dụng.
Nếu bỏ qua, nó tự quay về Builder.

MCP rẽ nhánh tương tự nhưng ở lại trong Builder. Máy chủ được kết nối bằng hộp thoại
ngay trong Hộp công cụ, nên khi bạn đồng ý, nó chỉ vào nút đó và tiếp tục ngay khi kết
nối hoàn tất — không phải sang trang khác rồi quay lại.

**Nó không dừng ở bước Xuất bản.** Sau khi xuất bản, luồng đưa bạn vào chat, để bạn
chọn agent vừa xây, và chỉ kết thúc khi bạn đã gửi tin nhắn đầu tiên. Một agent đầu
tiên chưa ai chạy là một chuyến tham quan dừng trước điểm chính một bước.

**Mọi mục khác đều có hướng dẫn riêng.** Từ chối không hướng dẫn ai cả, và lời đề nghị
quay lại ở cuối phần **?** của trang Agent. Phần **?** của mọi mục khác cũng kết thúc
như vậy, đề nghị tạo tài nguyên của mục đó — một skill, một kho tri thức, một kết nối
MCP, một tổ chức, một tác vụ định kỳ.

Có hai mục được thiết kế khác đi có chủ đích:

- **Tác vụ định kỳ** kết thúc *sau* bước tạo. Một lịch chạy ngồi chờ đồng hồ không dạy
  được gì, nên điểm dừng cuối là nút **Chạy ngay** của hàng vừa tạo, và lần chạy đầu
  tiên xuất hiện trong nhật ký khi bạn đang xem.
- **Trò chuyện** đề nghị một lượt hướng dẫn trên chính giao diện chat: bắt đầu cuộc trò
  chuyện, đổi agent trả lời, đổi model hoặc mức suy nghĩ cho một cuộc trò chuyện. Chat
  chỉ nói chuyện được với agent *đã xuất bản*, nên nếu chưa có, nó bắt đầu bằng đề nghị
  xây một agent trước, chuyển thẳng sang luồng agent. Ngoài điều đó nó không tạo gì,
  nên chuyển bước khi bạn bấm Tiếp.

!!! tip "Hãy phát lại nút ? của trang Tổng quan một lần"

    Điểm dừng tùy chỉnh của nó giải thích toàn bộ trình chỉnh sửa: thêm thẻ từ danh mục
    (có thể thêm cùng một thẻ nhiều lần, ví dụ cho từng agent), kéo thẻ giữa các phần,
    đổi kích thước, ẩn, đổi tên và tô màu các phần, bố cục có tên, và đặt lại.

    Mỗi cách sắp xếp là của riêng từng người, nên bạn thử nghiệm không ảnh hưởng trang
    của ai khác.

## Những gì bạn đã làm được { #what-you-can-already-do }

Bốn điều mọi người hay đi tìm mà không tự thấy:

- **Đưa agent lên website, trang lưu trữ, WebSocket hoặc API công khai** - tab
  **Khả dụng** của agent. Builder chỉ tới đó sau lần xuất bản đầu tiên.
- **Kết nối công cụ bằng tài khoản của chính bạn** - mỗi người dùng GitHub, Gmail hoặc
  Notion của riêng mình - từ thẻ của máy chủ trên trang **Máy chủ MCP**. Xem
  [MCP](mcp.md#personal-or-organization-wide).
- **Tìm tệp agent đã lưu** - tệp mọi người đính kèm và tệp agent viết ra nằm trong
  **Tài liệu**.
- **Chia sẻ agent như chia sẻ tài liệu** - **Chia sẻ** ở đầu Builder thêm một người
  hoặc một phòng ban và chọn ai khác tìm thấy được. Xem [Phân quyền](permissions.md).

**Architect**, ở góc mỗi trang, trả lời những câu hỏi tương tự và có liên kết tới đúng
nút cần dùng.

## Tiếp theo { #next }

<div class="grid cards" markdown>

- :material-lightbulb:{ .lg .middle } **[Khái niệm](concepts.md)**

    Spec, phiên bản, kênh truy cập, trình kích hoạt, run — năm danh từ bạn vừa dùng.

- :material-shield-check:{ .lg .middle } **[Quản trị](governance.md)**

    Budget, phê duyệt, cảnh báo, kiểm toán.

- :material-account-key:{ .lg .middle } **[Phân quyền](permissions.md)**

    Ai được làm gì, và với những bản ghi nào.

</div>
