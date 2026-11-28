---
source_sha: "322ecdc03ee2"
---

# Tài nguyên { #resources }

Mọi thứ xoay quanh sản phẩm chứ không nằm trong sản phẩm: cách nhận trợ giúp, cách
đóng góp và cách mở rộng nền tảng.

## Giúp AgenticOS { #help-agenticos }

Dự án còn non trẻ, và cách nhanh nhất để giúp nó là dùng nó rồi cho biết chỗ nào
bị hỏng.

<div class="grid cards" markdown>

- :material-bug:{ .lg .middle } **[Báo lỗi](https://github.com/vstorm-co/agenticos/issues/new)**

    Cái gì hỏng, chuỗi thao tác gây ra lỗi, và làm sao bạn biết lỗi đã được
    sửa. Điều thứ ba là phần mà hầu hết các issue còn thiếu.

- :material-lightbulb-on:{ .lg .middle } **[Đề xuất ý tưởng](https://github.com/vstorm-co/agenticos/issues)**

    Hãy xem [bản đồ issue](https://github.com/vstorm-co/agenticos/issues/168)
    trước — nó cho biết những gì đã được lên kế hoạch và những gì chưa có phạm vi.

- :material-star:{ .lg .middle } **[Gắn sao cho repository](https://github.com/vstorm-co/agenticos)**

    Đó là tín hiệu rẻ nhất cho thấy dự án này đáng được tiếp tục.

</div>

## Phát triển — đóng góp { #development-contributing }

Hãy đọc trang ứng với phần bạn đang động vào. Đó là các ghi chú kỹ thuật của chính
repository, được xuất bản nguyên vẹn chứ không viết lại, nên những gì bạn đọc cũng
là những gì người đóng góp đọc.

| Bạn đang làm | Hãy đọc |
|---|---|
| Bất cứ việc gì, trước tiên | [Kiến trúc](../architecture.md) · [Mã nguồn của console](../frontend.md) — routes → services → repositories, và transaction của request |
| Một dạng bạn từng gặp | [Các mẫu thiết kế](../patterns.md) |
| Một tính năng, từ đầu đến cuối | [Thêm tính năng](../adding_features.md) |
| Một bài test, hoặc cổng coverage báo đỏ | [Kiểm thử](../testing.md) |
| Một pull request | [Review mã nguồn](../code-review.md) và [Phân nhánh](../branching.md) |

!!! warning "Ba điều sẽ khiến bạn vấp"

    Repository ghi dữ liệu bằng `db.flush()`, không bao giờ dùng `db.commit()`. Công
    việc nền đọc một hàng mà request vừa ghi phải được chuyển giao bằng
    `spawn_after_commit`, không bao giờ dùng `spawn`. Và lớp nền tảng được giữ ở mức
    coverage 100%, bắt buộc trong CI. Cả ba điều đều có trong
    [Kiến trúc](../architecture.md) và [Kiểm thử](../testing.md), và cả ba đều đã
    từng bị làm sai ở đây ít nhất một lần.

## Mở rộng nền tảng { #extending-the-platform }

Bổ sung những gì bản thân AgenticOS làm được, bằng Python. Đây là các hướng dẫn cho
người đóng góp — bạn cần có bản checkout của repository.

- [Thêm một capability](../howto/add-capability.md) — một công cụ mới mà model có thể gọi
- [Thêm một server vào danh mục MCP](../howto/add-mcp-server.md)
- [Thêm một API endpoint](../howto/add-api-endpoint.md)
- [Thêm một tác vụ nền](../howto/add-background-task.md)
- [Thêm một connector đồng bộ](../howto/add-sync-connector.md)

!!! tip "Trước khi bạn viết một capability"

    Hãy tự hỏi liệu nó có thực sự là một [kết nối MCP](../mcp.md) hay không. Một
    capability chỉ đóng vai trò API client cho một sản phẩm SaaS chính là một server
    mà ai đó đã viết sẵn, và đưa nó vào repository này đồng nghĩa với việc phải bảo
    trì nó theo API của sản phẩm đó mãi mãi.

## Nền tảng xây dựng { #built-on }

AgenticOS được sinh ra từ
[Full-Stack AI Agent Template](https://github.com/vstorm-co/full-stack-ai-agent-template),
và dựa trên:

- [Pydantic AI](https://ai.pydantic.dev) — môi trường chạy agent
- [FastAPI](https://fastapi.tiangolo.com) và [Pydantic](https://docs.pydantic.dev) — backend
- [pgvector](https://github.com/pgvector/pgvector) — truy xuất
- [Next.js](https://nextjs.org) — console
- [Model Context Protocol](https://modelcontextprotocol.io) — mọi tích hợp

## Giấy phép { #licence }

Apache 2.0. Xem
[`LICENSE`](https://github.com/vstorm-co/agenticos/blob/main/LICENSE).
