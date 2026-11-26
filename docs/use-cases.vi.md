---
source_sha: "607874ad6395"
title: "Chọn việc đầu tiên"
description: "30 bài hướng dẫn: tài liệu, hỗ trợ, nghiên cứu, tự động hóa, năng suất và nội dung, bài nào cũng có bước kiểm tra bạn tự chạy được."
---

# Chọn việc đầu tiên { #choose-a-first-task }

Hãy bắt đầu với công việc mà một người trong nhóm đánh giá được kết quả. Mỗi bài trong 30 bài hướng dẫn dưới đây cho bạn dữ liệu đầu vào tổng hợp, cấu hình, prompt cụ thể, cách đối chiếu, các lỗi thường gặp và những gì cần ghi lại. Đây là điểm khởi đầu có lần chạy tham khảo, không phải câu chuyện khách hàng hay cam kết về tỷ lệ thành công.

Cột cuối cho biết lần gần nhất nhóm phát triển chạy bài đó trên sản phẩm. Một lần chạy đã ghi lại chỉ áp dụng đúng cho những gì khối ví dụ của trang mô tả: một cấu hình, một ngày và một model. Nó không chứng minh cấu hình của bạn sẽ đạt cùng kết quả. Bài cần tài khoản bên thứ ba mà nhóm phát triển chưa kết nối được ghi *Chưa ghi lại*.

Các bài hướng dẫn chi tiết hiện vẫn bằng tiếng Anh; chỉ trang này và [agent tài liệu đầu tiên](howto/first-document-agent.md) đã được dịch.

## Tài liệu và tri thức { #documents-and-knowledge }

| Bài hướng dẫn | Nội dung | Lần chạy gần nhất của nhóm phát triển |
| --- | --- | --- |
| [Xây agent tài liệu đầu tiên](howto/first-document-agent.md) | Một tài liệu, một agent, câu trả lời đối chiếu được với tài liệu | v0.0.504, 25/09/2026 |
| [Trả lời câu hỏi trên kho tài liệu, có trích dẫn](howto/knowledge-base-assistant.md) | Tìm kiếm trong kho tài liệu và trích dẫn nguồn | v0.0.504, 25/09/2026 |
| [Xây wiki do LLM duy trì](howto/llm-wiki.md) | Agent tổng hợp nguồn thành wiki markdown có liên kết | v0.0.504, 25/09/2026 |
| [Rà hợp đồng theo checklist](howto/contract-review.md) | Áp skill checklist lên một hợp đồng đính kèm | v0.0.504, 25/09/2026 |
| [Trích dữ liệu hóa đơn ra bảng tính](howto/document-extraction.md) | Đọc hóa đơn PDF trong sandbox và ghi ra CSV | v0.0.504, 25/09/2026 |
| [Tóm tắt biên bản họp thành quyết định và việc cần làm](howto/meeting-summary.md) | Biến bản ghi cuộc họp thành quyết định, người phụ trách và câu hỏi mở | v0.0.504, 25/09/2026 |

## Chăm sóc và hỗ trợ khách hàng { #customer-support-and-service }

| Bài hướng dẫn | Nội dung | Lần chạy gần nhất của nhóm phát triển |
| --- | --- | --- |
| [Đặt trợ lý hỗ trợ lên website](howto/support-widget.md) | Trợ lý dựa trên tri thức nhúng vào trang công khai | v0.0.504, 25/09/2026 |
| [Trả lời câu hỏi về sổ tay trên Slack](howto/slack-handbook-assistant.md) | Agent tài liệu trả lời trong một luồng Slack | Chưa ghi lại |
| [Phân loại yêu cầu hỗ trợ từ ứng dụng của bạn](howto/support-ticket-triage.md) | Phân loại ticket từ ứng dụng của bạn qua webhook có chữ ký | v0.0.504, 25/09/2026 |
| [Phân loại hộp thư và soạn thư trả lời](howto/email-triage.md) | Trình kích hoạt Gmail đọc thư mới và soạn thư trả lời | Chưa ghi lại |
| [Trả lời thư bằng bản nháp đã duyệt](howto/answer-mail-with-approved-draft.md) | Quy trình soạn thư trả lời, nhờ một người duyệt rồi ghi vào luồng thư | Chưa ghi lại |
| [Trả lời câu hỏi của nhân viên mới bằng tệp ngữ cảnh và skill](howto/onboarding-helpdesk.md) | Ngữ cảnh thường trực và skill quy trình cho nhân viên mới | v0.0.504, 25/09/2026 |

## Nghiên cứu và phân tích { #research-and-analysis }

| Bài hướng dẫn | Nội dung | Lần chạy gần nhất của nhóm phát triển |
| --- | --- | --- |
| [Nghiên cứu bằng agent phụ và xuất bản báo cáo](howto/deep-research-subagents.md) | Chia câu hỏi phụ cho nhiều agent song song, xuất bản báo cáo có nguồn | v0.0.504, 25/09/2026 |
| [Tìm hiểu một công ty trước cuộc gọi](howto/account-research.md) | Bản tóm tắt một trang có ngày và nguồn về một tổ chức | v0.0.504, 25/09/2026 |
| [Theo dõi thay đổi trên trang web theo lịch](howto/competitor-monitoring.md) | Tải trang theo lịch và so với lần chạy trước | v0.0.504, 25/09/2026 |
| [Trả lời câu hỏi từ cơ sở dữ liệu](howto/database-questions.md) | Trả lời qua kết nối PostgreSQL chỉ đọc | Chưa ghi lại |
| [Biến CSV thành biểu đồ kiểm chứng được](howto/csv-chart.md) | Tổng số, biểu đồ và script, khớp với từng dòng dữ liệu | v0.0.504, 25/09/2026 |
| [Lập báo cáo Excel và bộ slide từ dữ liệu](howto/excel-report.md) | Bảng tính Excel và bộ slide dựng từ dữ liệu | v0.0.504, 25/09/2026 |

## Tự động hóa và nhóm agent { #automation-and-teams-of-agents }

| Bài hướng dẫn | Nội dung | Lần chạy gần nhất của nhóm phát triển |
| --- | --- | --- |
| [Lên lịch báo cáo hằng tuần](howto/scheduled-report.md) | Báo cáo độc lập được xuất bản lại thành ứng dụng mỗi tuần | v0.0.504, 25/09/2026 |
| [Tự động phân loại issue mới trên GitHub](howto/github-issue-triage.md) | Phân loại issue ngay khi GitHub gửi tới | v0.0.504, 25/09/2026 |
| [Biến việc cần làm sau họp thành task có phê duyệt](howto/meeting-to-tasks.md) | Đề xuất task cho công cụ theo dõi, mỗi task được duyệt trước | Chưa ghi lại |
| [Chuyển yêu cầu tới nhóm agent chuyên trách](howto/specialist-team.md) | Một agent tiếp nhận giao việc cho các agent chuyên trách | v0.0.504, 25/09/2026 |
| [Gọi agent từ ứng dụng của bạn](howto/agent-api.md) | Gọi bất kỳ agent đã xuất bản nào qua HTTP từ code của bạn | v0.0.504, 25/09/2026 |

## Năng suất cá nhân { #personal-productivity }

| Bài hướng dẫn | Nội dung | Lần chạy gần nhất của nhóm phát triển |
| --- | --- | --- |
| [Xây trợ lý cá nhân biết nhớ về bạn](howto/personal-assistant.md) | Ghi nhớ sở thích qua các cuộc trò chuyện, và quên khi được yêu cầu | v0.0.504, 25/09/2026 |
| [Tìm kiếm và cập nhật Notion từ agent](howto/notion-agent.md) | Tìm và cập nhật workspace Notion qua MCP | Chưa ghi lại |

## Nội dung và truyền thông { #content-and-communication }

| Bài hướng dẫn | Nội dung | Lần chạy gần nhất của nhóm phát triển |
| --- | --- | --- |
| [Biến một bài viết thành bài đăng mạng xã hội theo giọng thương hiệu](howto/content-repurposing.md) | Một bài viết thành nhiều bài đăng theo giọng thương hiệu | v0.0.504, 25/09/2026 |
| [Viết mô tả sản phẩm từ tệp danh mục](howto/product-descriptions.md) | Biến tệp danh mục thành mô tả sản phẩm không bịa thông tin | v0.0.504, 25/09/2026 |
| [Dịch tài liệu theo thuật ngữ của bạn](howto/translation-glossary.md) | Dịch theo một skill thuật ngữ | v0.0.504, 25/09/2026 |

## Kỹ thuật và an toàn { #engineering-and-safety }

| Bài hướng dẫn | Nội dung | Lần chạy gần nhất của nhóm phát triển |
| --- | --- | --- |
| [Review một thay đổi trong repository](howto/code-review.md) | Review diff trong sandbox bằng skill code-review đi kèm | v0.0.504, 25/09/2026 |
| [Giữ dữ liệu cá nhân ngoài prompt và câu trả lời của agent](howto/pii-guardrails.md) | Che dữ liệu cá nhân trước khi model đọc | v0.0.504, 25/09/2026 |

## Trước khi bắt đầu { #before-you-start }

Bạn mới dùng sản phẩm? Hãy làm bài [Xây agent tài liệu đầu tiên](howto/first-document-agent.md) trước: mọi bài khác đều giả định đã có hệ thống đang chạy và một hồ sơ model.

Các [màn hình và bản ghi](screens.md) hiện có cho thấy giao diện sản phẩm. Chúng cũng không phải bằng chứng cho các bước kiểm tra này. Hãy giữ dữ liệu đầu vào, kết quả thực tế, run và lỗi của bạn cùng một chỗ.

Chọn một điểm truy cập qua [kênh](channels.md), rồi giao trách nhiệm [vận hành](rollout.md). Nếu bạn vẫn đang chọn nền tảng, hãy xem [các so sánh](about/comparison.md).
