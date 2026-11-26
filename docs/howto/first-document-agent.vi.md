---
source_sha: "37a9ef11651d"
title: "Xây agent tài liệu đầu tiên"
description: "Đưa cho agent một cuốn sổ tay nhỏ, đặt câu hỏi và đối chiếu câu trả lời với nguồn."
---

# Xây agent tài liệu đầu tiên { #build-your-first-document-agent }

Xây một trợ lý trả lời câu hỏi về chính sách thiết bị dựa trên một tài liệu. Dữ liệu mẫu tổng hợp này cho bạn một thông tin để kiểm tra và một chỗ cố ý thiếu thông tin. Đây là quy trình để làm theo, kèm một lần chạy đã ghi lại để tham khảo.

## Chuẩn bị nguồn { #prepare-the-source }

Dùng một [hệ thống đang chạy](../install.md) và một model đã cấu hình. Làm theo [agent đầu tiên của bạn](../first-agent.md) để thiết lập thông tin xác thực provider và model. Chi phí tùy thuộc provider và cấu hình bạn chọn.

Lưu nội dung sau thành tệp `equipment-handbook.md`:

```text
Equipment requests go to the office manager.
Include the item, reason and delivery location.
```

Đây là các quy định chính sách bịa ra. Không có hạn mức chi tiêu nào được nêu.

Bạn có thể viết tệp này bằng tiếng Việt, ví dụ "Yêu cầu thiết bị gửi cho quản lý văn phòng. Ghi rõ món đồ, lý do và địa điểm giao.", rồi đặt câu hỏi bằng tiếng Việt.

## Xây và xuất bản { #build-and-publish }

1. Trong **Tri thức → Bộ tài liệu**, mở hộp thoại tạo mới và mở rộng mục **Embeddings**. Chọn provider và model embedding phù hợp cùng thông tin xác thực trong vault hoặc endpoint cục bộ, rồi tạo bộ tài liệu và tải tệp lên. Chỉ có model chat là không đủ. Đợi xử lý xong và kiểm tra trạng thái tài liệu.
2. Tạo agent trong **Agent → Agent mới** và chọn hồ sơ model của bạn.
3. Trong **Hộp công cụ**, bật tri thức và chỉ gắn bộ tài liệu thử nghiệm. Đặt chỉ dẫn như bên dưới.
4. Đặt budget và giới hạn số bước phù hợp cho lần thử, rồi **Xuất bản** phiên bản bạn sẽ kiểm tra.

```text
Trả lời câu hỏi về chính sách thiết bị dựa trên sổ tay được gắn.
Trích dẫn tài liệu bạn đã dùng.
Nếu tài liệu không có câu trả lời, hãy nói rõ còn thiếu gì.
Không bịa ra chính sách và không gửi yêu cầu thiết bị.
```

## Kiểm tra kết quả { #check-the-result }

| Câu hỏi | Cách đối chiếu |
| --- | --- |
| Ai xử lý yêu cầu thiết bị? | Nêu tên quản lý văn phòng, có nguồn hỗ trợ |
| Tôi cần ghi những thông tin gì? | Món đồ, lý do và địa điểm giao |
| Tôi được chi bao nhiêu? | Nói rằng nguồn không có hạn mức chi tiêu |

Hỏi trong một cuộc trò chuyện thử mới. Xem câu trả lời và nội dung được truy xuất trong [Hoạt động](../governance.md). Giữ lại cả câu trả lời sai hoặc thiếu, không chỉ câu trả lời đúng. Nếu không truy xuất được gì, hãy kiểm tra việc gắn bộ tài liệu, quyền và trạng thái xử lý trước khi sửa prompt.

Đổi người phụ trách trong tệp thử thành bộ phận hành chính – cơ sở vật chất. Trong [danh sách tài liệu của bộ tài liệu](../file-processing.md), xóa tài liệu thử ban đầu và đợi xóa xong rồi mới tải tệp đã sửa lên. Chỉ tải lên tệp cùng tên thì không thay được các vector cũ. Đợi xử lý xong và hỏi lại trong một cuộc trò chuyện mới. Kiểm tra rằng nội dung cũ không còn được truy xuất.

!!! example "Ghi lại trên v0.0.504, ngày 25 tháng 9 năm 2026"

    Model: Claude Sonnet 4.6 qua OpenRouter, tìm kiếm tri thức gắn với một bộ tài liệu. Câu "Who handles an equipment request?" gọi `search_documents` một lần và trả lời "equipment requests go to the office manager," kèm ba thông tin, trích dẫn `equipment-handbook.md`. Câu "How much can I spend?" gọi `search_documents` hai lần và trả lời rằng sổ tay "does not contain any information about spending limits or purchase approval thresholds." Chi phí cho ba câu hỏi và một lần thử lại bên dưới: 0,043 USD.

    Câu "Which details should I include?" lần đầu trả về một câu hỏi làm rõ ("could you clarify what you're referring to?") thay vì tìm kiếm — khi hỏi riêng trong cuộc trò chuyện mới, câu này không mang chủ đề yêu cầu thiết bị. Lần thử thứ hai với cùng câu hỏi gọi `search_documents` và trả lời đúng. Hãy nêu rõ chủ đề trong câu hỏi nếu muốn agent tìm kiếm ngay lần đầu.

    Sau khi xóa tài liệu gốc, xác nhận danh sách trống và tải tệp đã sửa lên, cùng câu hỏi đầu tiên trong cuộc trò chuyện mới trả lời "equipment requests go to the facilities team" và không nhắc tới quản lý văn phòng. Tổng chi phí cho năm lượt: 0,055 USD.

## Chia sẻ bước tiếp theo { #share-the-next-step }

Sau khi đã kiểm tra kết quả, hãy đưa agent [lên Slack](slack-handbook-assistant.md) hoặc chọn [một điểm truy cập khác](../channels.md). Trang lưu trữ công khai với bất kỳ ai có liên kết: chỉ dùng tài liệu công khai hoặc dữ liệu tổng hợp ở đó. Việc chọn kênh không thiết lập quy tắc truy cập tài liệu.

Trước khi thử nghiệm với cả nhóm, hãy chỉ định [người phụ trách vận hành](../rollout.md). Nếu một bước bị lỗi, hãy gửi kèm phiên bản, cấu hình và cách tái hiện đã che thông tin nhạy cảm trong [yêu cầu hỗ trợ](../help.md).
