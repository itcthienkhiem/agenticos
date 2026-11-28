---
source_sha: "abac9cb95a88"
---

# Thêm một tính năng { #adding-a-feature }

Có bốn dạng thay đổi, và mỗi dạng đều có một ví dụ hoàn chỉnh ở nơi khác. Trang này
là tấm bản đồ: một thay đổi thuộc dạng đó phải chạm vào những gì, và bản hướng dẫn
đầy đủ nằm ở đâu.

## Thêm một API endpoint mới { #adding-a-new-api-endpoint }

!!! abstract "Một bản hướng dẫn duy nhất, trong phần Hướng dẫn"

    [Thêm một API endpoint](howto/add-api-endpoint.md) là ví dụ hoàn chỉnh —
    schema, model, repository, service, dependency, route, router, migration,
    test. Ở đây cố ý không có bản sao thứ hai: hai bản viết cho cùng một người đọc
    là hai bản sẽ mâu thuẫn với nhau.

Dạng mà nó hướng dẫn, gói trong một đoạn: mỗi thao tác một **schema**
(`*Create`/`*Update`/`*Read`/`*List`), một **model** dựa trên `Base, TimestampMixin`
có `__repr__`, một **repository** gồm các hàm không giữ trạng thái, dùng
`flush()`/`refresh()` và không bao giờ dùng `commit()`, một **service** chỉ giữ
session và ném ra domain exception, một **dependency** dạng `Annotated` trong
`api/deps.py`, và một **route** trả về `-> Any` với `response_model` lo việc
tuần tự hóa.

## Thêm một lệnh CLI tùy chỉnh { #adding-a-custom-cli-command }

Các lệnh được tự động phát hiện từ `app/commands/`.

```python
# app/commands/my_command.py
import click

from app.commands import command, success


@command("my-command", help="What this does")
@click.option("--name", "-n", required=True, help="Whose name")
def my_command(name: str) -> None:
    """One line, because `--help` prints it."""
    success(f"Done: {name}")
```

`success`, `error`, `warning` và `info` là các hàm hỗ trợ xuất kết quả — một lệnh
báo điều đã xảy ra qua các hàm đó chứ không qua `print`, để mọi lệnh trong CLI đều
hiển thị theo cùng một cách. Chạy lệnh bằng:

```bash
uv run agenticos cmd my-command --name test
```

!!! note "Một lệnh mới phải có một hàng trong `docs/commands.md`"

    Trang đó là tài liệu tham chiếu mà người vận hành đọc; một lệnh không có mặt
    ở đó là một lệnh không ai tìm thấy.

## Thêm một công cụ mà agent có thể gọi { #adding-a-tool-the-agent-can-call }

Không có module agent duy nhất nào để gắn `@agent.tool` vào. Ở đây agent là dữ liệu,
được lắp ráp cho từng lần run từ các capability mà spec của nó nêu tên, nên một công
cụ mới đến dưới dạng một phần của một **capability**:

- Một capability mới → [Thêm một capability](howto/add-capability.md).
- Thêm một công cụ vào capability đã có →
  [Thêm công cụ vào một capability đã có](howto/add-capability.md#adding-a-tool-to-an-existing-capability).
- Một API bên thứ ba đã công bố sẵn MCP server → không cần viết mã, xem
  [MCP](mcp.md).

!!! danger "Một công cụ mà registry không khai báo thì không thể bị chặn chờ duyệt hay đổi tên"

    Danh sách trong `@register(tools=...)` là thứ mà phê duyệt theo từng công cụ và
    đổi tên theo từng agent dựa vào. Một công cụ không được khai báo vẫn chạy — chỉ
    là nó chạy mà không có cổng chặn nào, và đó chính là lỗi cần tránh.

Những gì đang có sẵn hiện nay nằm trong [danh mục capability](reference/capabilities.md).

## Thêm một migration cơ sở dữ liệu { #adding-a-database-migration }

!!! warning "`make db-check` tự bỏ qua khi không có cơ sở dữ liệu nào đang lắng nghe"

    `alembic check` cần một cơ sở dữ liệu, nên khi không có cơ sở dữ liệu trên
    `CHECK_DB_PORT`, target này in ra cảnh báo và **thoát với mã 0** — khi đó một
    thay đổi model không kèm migration vẫn vượt qua `make check` trên máy cục bộ.
    Job **`test`** của CI có Postgres chạy kèm nên không bỏ qua, và đó là nơi lỗi
    này thực sự bị phát hiện. Hãy chạy `make docker-db` trước nếu bạn muốn có kết
    quả ngay trên máy cục bộ.

!!! tip "Autogenerate chỉ là bản nháp, không phải đáp án"

    Hãy đọc revision trước khi commit, và cho nó một downgrade thực sự đảo ngược
    được nó — `make test-migrations` chạy toàn bộ chuỗi theo cả hai chiều.

```bash
# Create migration
uv run alembic revision --autogenerate -m "Add notifications table"

# Apply migration
uv run alembic upgrade head

# Or use CLI
uv run agenticos db migrate -m "Add notifications table"
uv run agenticos db upgrade
```
