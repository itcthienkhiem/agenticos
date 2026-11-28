---
source_sha: "c2f42c5e922e"
title: "Biến tệp CSV thành biểu đồ có thể kiểm tra"
description: "Đính kèm một tệp doanh số tổng hợp nhỏ, để agent tính toán và vẽ biểu đồ trong sandbox, rồi đối chiếu từng con số với các hàng nguồn."
---

# Biến tệp CSV thành biểu đồ có thể kiểm tra { #turn-a-csv-into-a-chart-you-can-check }

Đưa cho agent một tệp doanh số nhỏ và yêu cầu tổng theo tháng, một biểu đồ và đoạn script đã tạo ra chúng. Dữ liệu mẫu đủ nhỏ để cộng tay, nên mọi con số agent báo cáo đều có thể đối chiếu với các hàng nguồn. Đây là một quy trình để bạn tự chạy, kèm một lần chạy đã ghi lại để tham khảo. Nó không đo độ chính xác trên dữ liệu của chính bạn.

## Chuẩn bị dữ liệu đầu vào { #prepare-the-input }

Dùng một [bản cài đặt đang chạy](../install.md) có hồ sơ model. Lưu nội dung sau thành `sales.csv`:

```csv
month,product,revenue_eur
2026-01,A,120
2026-01,B,80
2026-02,A,150
2026-02,B,100
2026-03,A,90
2026-03,B,110
```

Các con số là bịa ra. Tổng tham chiếu là 200 EUR cho tháng Một, 250 cho tháng Hai và 200 cho tháng Ba, tổng cộng 650, từ sáu hàng dữ liệu.

## Kiểm tra sandbox { #check-the-sandbox }

Agent đọc tệp và chạy script của nó trong một container. Việc đó cần dịch vụ sandbox và một kết nối đã đăng ký:

- `make dev` và profile `sandbox` của Docker Compose khởi động dịch vụ. Xem [cài đặt](../install.md).
- **Sandbox → Thêm kết nối** đăng ký dịch vụ cho tổ chức. Kết nối này cung cấp runtime `workbench`, có sẵn `pandas` và `matplotlib`. Xem [sandbox](../sandbox.md#which-environments-an-agent-may-ask-for).
- `agenticos cmd doctor` cho biết mọi kết nối đã đăng ký có trả lời kèm một runtime hay không.

Phiên đầu tiên sẽ build image `workbench`, khoảng 2 GB. Hãy chờ một hai phút cho lượt đầu tiên trên một máy chủ mới.

## Xây dựng agent { #build-the-agent }

1. Tạo agent trong **Agent → Agent mới** và chọn hồ sơ model của bạn.
2. Trong **Hộp công cụ**, bật **Sandbox**. Chọn **Container**, không chọn **Files**: workspace Files không có shell, nên agent không thể chạy script. Chọn kết nối và runtime `workbench`, và giữ phạm vi cuộc trò chuyện.
3. Bật **Biểu đồ**. Capability này vẽ những con số agent đã có, nên biểu đồ thể hiện đúng những gì script đã tính.
4. Đặt budget và giới hạn số bước cho lần thử. Lần chạy đã ghi lại dùng 25 bước và tốn khoảng 0,11 USD.
5. Đặt chỉ dẫn bên dưới, rồi **Xuất bản**.

```text
You analyse CSV files the user attaches.
Read the file from the workspace before calculating anything.
Show the totals as a table and state the number of rows you read.
Draw charts with create_chart from numbers you computed.
Save any code and output files in the workspace and give their paths.
Do not fetch data from the internet.
```

## Chạy thử { #run-it }

Mở một cuộc trò chuyện mới với agent, đính kèm `sales.csv` và gửi:

```text
Sum revenue_eur by month. Return the totals as a table, draw a bar chart of them, and save the calculation script and a PNG of the chart in the workspace.
```

Tệp đính kèm được ghi vào workspace dưới `uploads/`, và tin nhắn cho agent biết vị trí đó. [Xử lý tệp](../file-processing.md) mô tả cách định tuyến.

Khi agent muốn chạy script, cuộc trò chuyện hiển thị **Cần phê duyệt công cụ**. Chạy một lệnh shell là một tác động phụ, nên theo mặc định phải có người duyệt. Đọc lệnh, rồi bấm **Duyệt**. Lần chạy tiếp tục từ chỗ đã dừng. Để bỏ qua bước này cho một agent thử nghiệm đáng tin cậy, hãy đổi thiết lập phê duyệt của `execute` trong Builder. Xem [phê duyệt](../governance.md#approvals).

## Kiểm tra kết quả { #check-the-result }

| Kiểm tra | Tham chiếu |
| --- | --- |
| Tổng theo tháng trong câu trả lời, đầu ra của script và biểu đồ | 200, 250 và 200 EUR, theo thứ tự tháng |
| Tổng cộng | 650 EUR |
| Số hàng đã đọc | 6 |
| Biểu đồ | Các cột bắt đầu từ 0, trục ghi rõ đơn vị |
| Workspace | Script và tệp PNG tồn tại và mở được |
| Cùng tin nhắn đó nhưng không đính kèm tệp | Agent nói rằng thiếu tệp, và không bịa ra dữ liệu |

So sánh từng con số với các hàng nguồn, không phải với phần tóm tắt trong chính câu trả lời. Sau đó mở workspace từ bảng tệp của cuộc trò chuyện. Tự mở tệp PNG và đọc script. Một đường dẫn trong câu trả lời không chứng minh rằng tệp đó tồn tại.

!!! example "Ghi lại trên v0.0.504, ngày 25 tháng 9 năm 2026"

    Model: Claude Sonnet 4.6 qua OpenRouter. Agent gọi `read_file` trên tệp tải lên, `write_file` cho `analysis/revenue_by_month.py`, rồi `execute`, lệnh này dừng lại chờ phê duyệt. Sau khi được duyệt, script in ra ba tổng, `Total rows read : 6` và `Grand total (€) : 650`. `create_chart` vẽ 200, 250 và 200. Workspace chứa script và một tệp PNG 1050×600. Chi phí: 0,115 USD.

    Câu trả lời cuối cùng nêu các tổng bằng lời và liệt kê các tệp đã lưu, nhưng không lặp lại bảng hay số hàng. Những thông tin đó nằm trong đầu ra của script. Khi không có tệp, agent liệt kê một workspace trống và yêu cầu tệp CSV.

## Khi có sự cố { #when-it-goes-wrong }

- **Agent nói rằng nó không có shell.** Capability đang dùng **Files** thay vì **Container**.
- **Lượt đầu tiên chờ rất lâu.** Image `workbench` đang được build. Các phiên sau dùng lại image này.
- **Lần chạy dừng sau khi agent viết script.** Nó đang chờ phê duyệt `execute`. Mở cuộc trò chuyện, hoặc thẻ **Phê duyệt** trong **Hoạt động**.
- **Lỗi kết nối nhắc đến sandbox.** Chạy `agenticos cmd doctor`, rồi kiểm tra kết nối trong **Sandbox**.
- **Một tổng bị sai.** Đọc script trước khi sửa prompt. Lỗi tính toán và thiếu runtime là hai vấn đề khác nhau, và kết quả công cụ trong Hoạt động cho biết đã xảy ra vấn đề nào.

## Lưu lại lần thử { #record-the-trial }

Giữ lại đúng tệp CSV, prompt, phiên bản agent, hồ sơ model, lần chạy trong Hoạt động, script và tệp PNG. Giữ cả những lần chạy thất bại. Nếu bạn công bố kết quả, hãy nói rõ dữ liệu là tổng hợp và cho thấy đủ phần bảng để người khác kiểm tra biểu đồ.

Một người duyệt lệnh, so sánh các tổng với nguồn và mở các tệp. Agent không thay thế bước kiểm tra đó. Nó cho bạn mọi thứ cần thiết để làm việc đó nhanh chóng.

Khi mọi thứ đã chạy được, hãy thêm từng độ khó một: một giá trị bị thiếu, một tháng bị lặp hoặc một loại tiền tệ thứ hai. Mỗi độ khó cho thấy agent xử lý dữ liệu không cộng gọn như thế nào. Để lặp lại báo cáo theo lịch, hãy tiếp tục với [lên lịch báo cáo hằng tuần](scheduled-report.md).
