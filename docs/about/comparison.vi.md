---
source_sha: "9a4f545a35b8"
title: "So sánh AgenticOS"
seo_title: "AgenticOS comparisons: sovereign agentic AI layer"
description: "So sánh AgenticOS với Claude, ChatGPT, Copilot Studio, Dify, n8n, Kortix, LobeHub, Onyx, Open WebUI, Langdock, Dust, deepset và các agent trong Slack."
---

# So sánh AgenticOS { #compare-agenticos }

Phần lớn sản phẩm trong lĩnh vực này thuộc một trong năm loại: ứng dụng trợ lý, công cụ xây dựng agent, dịch vụ đồng nghiệp AI, nền tảng doanh nghiệp được bàn giao kèm đội triển khai, hoặc coding agent. AgenticOS là một lớp chủ quyền cho các agent của công ty mà bạn tự vận hành. Điểm xuất phát thường giống nhau ở mọi nơi: mọi người dùng tài khoản AI riêng, nên bí quyết, bộ nhớ và chi tiêu nằm ngoài công ty, và bộ phận CNTT muốn thay vào đó một nơi duy nhất có quản trị. Các hướng dẫn này cho thấy mỗi lựa chọn phù hợp ở đâu và AgenticOS bổ sung điều gì.

Do đội ngũ AgenticOS duy trì. Nguồn của nhà cung cấp được kiểm tra ngày 21 tháng 10 năm 2026 cho các hướng dẫn ban đầu (riêng OpenAI Frontier ngày 14 tháng 10), ngày 2 tháng 11 cho Muse, Claude Duet, Grok Bot và OpenBot, và ngày 26 tháng 11 năm 2026 cho các hướng dẫn được thêm vào lúc đó: nền tảng mã nguồn mở, nhà cung cấp châu Âu, agent trong Slack, bộ công cụ tự lắp ráp và điều khoản giấy phép. Rà soát lại trước ngày 27 tháng 2 năm 2027, hoặc sớm hơn khi nhà cung cấp thay đổi sản phẩm mà một hướng dẫn mô tả. Mỗi hướng dẫn đều nêu nguồn của nó. Không có tài khoản nào của đối thủ được dùng thử cho các hướng dẫn này.

Các nhận định về tính năng AgenticOS được cập nhật ngày 27 tháng 11 năm 2026 theo v1.95.0 trong mọi hướng dẫn. Các ngày kiểm tra nguồn cũ của nhà cung cấp không đổi; đợt cập nhật đó không phải một đợt rà soát giá mới của nhà cung cấp.

## Chọn hướng dẫn cho quyết định của bạn { #pick-the-guide-for-your-decision }

| Bạn đang cân nhắc | Sản phẩm | Hướng dẫn |
| --- | --- | --- |
| Một trợ lý trò chuyện cho công ty, hay các agent do tổ chức của bạn sở hữu | Claude Team và Enterprise, ChatGPT Business và Enterprise | [Claude](claude-apps.md) · [ChatGPT](chatgpt.md) |
| Một công cụ xây dựng nằm trong bộ dịch vụ đám mây của nhà cung cấp | Microsoft Copilot Studio, Google Gemini Enterprise | [Copilot Studio](copilot-studio.md) · [Gemini Enterprise](gemini-enterprise.md) |
| Một công cụ xây dựng hoặc tự động hóa tự host | Dify, n8n | [Dify](dify.md) · [n8n](n8n.md) |
| Một nền tảng mã nguồn mở cho agent của công ty | Kortix CompanyOS, LobeHub, Agno AgentOS, OpenAgents, OpenHuman | [Kortix](kortix.md) · [LobeHub](lobehub.md) · [Agno](agno.md) · [OpenAgents](openagents.md) · [OpenHuman](openhuman.md) |
| Trò chuyện hoặc tìm kiếm tự host cho công ty | Open WebUI, LibreChat, Onyx | [Open WebUI và LibreChat](open-webui-librechat.md) · [Onyx](onyx.md) |
| Tự lắp ráp từ các thành phần mã nguồn mở | Open WebUI, LiteLLM, Langfuse, n8n, Keycloak | [Bộ công cụ tự lắp ráp](diy-stack.md) · [Điều khoản giấy phép](licence-terms.md) |
| Một nền tảng AI của châu Âu | Langdock, Dust, Mistral, deepset | [Langdock](langdock.md) · [Dust](dust.md) · [Mistral](mistral.md) · [deepset](deepset.md) |
| Một agent bên trong Slack | Claude Tag, Slackbot | [Agent trong Slack](slack-agents.md) |
| Một đồng nghiệp AI luôn hoạt động, có máy tính riêng | OpenAI dots, Grok Bot, Viktor, Sauna | [dots](openai-dots.md) · [Grok Bot](grok-bot.md) · [Viktor](viktor.md) · [Sauna](sauna.md) |
| Nền tảng hoặc mặt phẳng điều khiển của nhà cung cấp cho agent của công ty | OpenAI Frontier, Microsoft Agent 365 | [Frontier](openai-frontier.md) · [Agent 365](microsoft-agent-365.md) |
| Môi trường chạy agent được host sẵn cho lập trình viên | Claude Managed Agents | [Managed Agents](claude-managed-agents.md) |
| Một agent cá nhân mã nguồn mở | OpenClaw, NVIDIA NemoClaw | [OpenClaw](openclaw.md) |
| Một nền tảng doanh nghiệp được bàn giao kèm đội triển khai | Wonderful | [Wonderful](wonderful.md) |
| Một coding agent, hay một lớp cho tất cả những người còn lại | Claude Code, OpenAI Codex, OpenCode | [Claude Code](claude-code.md) · [Codex](codex.md) · [OpenCode](opencode.md) |

## Toàn cảnh thị trường { #the-field-at-a-glance }

| Sản phẩm | Là gì | Chạy ở đâu | Mã nguồn | Model |
| --- | --- | --- | --- | --- |
| **AgenticOS** | Lớp chủ quyền cho agent của công ty, xây dựng trên trình duyệt | Hạ tầng của bạn | Apache-2.0 | 28 provider, kể cả provider chạy cục bộ |
| Claude Team / Enterprise | Không gian làm việc trợ lý của Anthropic | Đám mây của Anthropic | Độc quyền | Chỉ Claude |
| ChatGPT Business / Enterprise | Không gian làm việc trợ lý của OpenAI, có workspace agent | Đám mây của OpenAI | Độc quyền | Chỉ OpenAI |
| Copilot Studio | Công cụ xây dựng agent low-code trên Power Platform | Đám mây của Microsoft | Độc quyền | Model của OpenAI và Anthropic, cùng Azure Foundry |
| Gemini Enterprise | Nền tảng agent và tìm kiếm cho nhân viên của Google | Google Cloud | Độc quyền | Gemini trong ứng dụng |
| Dify | Công cụ trực quan xây dựng ứng dụng LLM và quy trình | Tự host hoặc Dify Cloud | Apache 2.0 sửa đổi, kèm điều kiện | Nhiều, kể cả Ollama |
| n8n | Tự động hóa quy trình với các nút AI agent | Tự host hoặc n8n Cloud | Sustainable Use License | Nhiều, kể cả Ollama |
| Kortix CompanyOS | Công ty dưới dạng một kho git gồm agent, skill và connector | Đám mây Kortix, hoặc tự host với các phiên chạy trên đám mây của Kortix | Elastic License 2.0 | Bất kỳ |
| LobeHub | Không gian làm việc AI có agent tham gia trò chuyện nhóm | Đám mây LobeHub hoặc tự host | LobeHub Community License | Hơn 90 provider |
| Agno AgentOS | Framework và môi trường chạy Python, kèm mặt phẳng điều khiển được host | Môi trường chạy tự host; mặt phẳng điều khiển dạng SaaS | Môi trường chạy Apache-2.0; mặt phẳng điều khiển đóng | Bất kỳ |
| OpenAgents | Không gian làm việc chung cho con người và agent từ nhiều môi trường chạy | Được host hoặc tự host | Apache-2.0 | Model riêng của các agent được kết nối |
| OpenHuman | Bộ khung agent cá nhân và ứng dụng desktop | Desktop, terminal hoặc máy chủ | GPL-3.0 | 26 provider và model cục bộ |
| Open WebUI | Giao diện trò chuyện AI tự host | Tự host | BSD-3 kèm điều khoản thương hiệu | Tương thích OpenAI và Ollama |
| LibreChat | Trò chuyện tự host có agent và MCP | Tự host | MIT; bảng quản trị AGPL-3.0 | Mọi provider lớn |
| Onyx | Tìm kiếm và trò chuyện cho công ty, có agent | Tự host hoặc đám mây Onyx | MIT, kèm các thư mục `ee` | Bất kỳ |
| Langdock | Không gian làm việc AI tính phí theo người dùng, có agent và quy trình | SaaS trên Azure tại EU | Độc quyền | Đa model, host tại EU |
| Dust | Không gian làm việc được host cho agent của công ty | Đám mây của Dust, khu vực Mỹ hoặc EU | Độc quyền | Một số provider |
| Mistral AI Studio | Model, trợ lý và nền tảng agent từ một nhà cung cấp | Đám mây, serverless hoặc tự host | Nền tảng độc quyền | Chủ yếu Mistral |
| deepset Haystack Enterprise Platform | Nền tảng chủ quyền cho agent và pipeline Haystack | Đám mây, tự host, tách biệt hoàn toàn khỏi mạng (air-gapped), STACKIT | Độc quyền; Haystack Apache-2.0 | Bất kỳ |
| Claude Tag / Slackbot | Agent của nhà cung cấp bên trong Slack | Đám mây của Anthropic hoặc Salesforce | Độc quyền | Chỉ Claude / do Salesforce chọn |
| Viktor | Một đồng nghiệp AI cho mỗi workspace Slack hoặc Teams | Đám mây của Viktor | Độc quyền | OpenAI, Anthropic, Google, xAI |
| Sauna | Trợ lý AI chủ động cho từng người, có bộ nhớ | Đám mây của Sauna | Độc quyền | Model Lite riêng, hoặc mọi model từ gói Basic |
| OpenAI dots | Agent luôn hoạt động trong ChatGPT, mỗi agent có một máy tính trên đám mây | Đám mây của OpenAI | Độc quyền | Chỉ OpenAI |
| Grok Bot | Các đồng nghiệp có tên trên một máy tính đám mây dùng chung | Đám mây của xAI | Độc quyền | Chỉ Grok |
| OpenAI Frontier | Nền tảng quản lý đồng nghiệp AI cho doanh nghiệp | Cục bộ, đám mây của bạn hoặc của OpenAI | Độc quyền | OpenAI |
| Microsoft Agent 365 | Mặt phẳng điều khiển cho các agent trên toàn Microsoft 365 | Đám mây của Microsoft | Độc quyền | Qua các agent mà nó quản lý |
| Claude Managed Agents | Môi trường chạy agent được host sẵn cho lập trình viên | Đám mây của Anthropic | Độc quyền | Chỉ Claude |
| OpenClaw / NemoClaw | Agent cá nhân mã nguồn mở; bản phân phối doanh nghiệp của NVIDIA | Máy hoặc máy chủ của bạn | Mã nguồn mở | Nhiều |
| Wonderful | Nền tảng AI doanh nghiệp kèm đội triển khai | SaaS, single-tenant, đám mây của bạn hoặc tại chỗ | Độc quyền | Không phụ thuộc model, định tuyến theo tác vụ |
| Claude Code | Coding agent cho lập trình viên | Máy của lập trình viên, đám mây Anthropic | Độc quyền | Chỉ Claude |
| OpenAI Codex | Coding agent cho lập trình viên | Máy của lập trình viên, đám mây OpenAI | CLI Apache-2.0, phần đám mây độc quyền | OpenAI; CLI cũng nhận provider khác |
| OpenCode | Coding agent mã nguồn mở | Máy của lập trình viên | MIT | Hơn 75 provider |

Mỗi ô được lấy từ chính trang của nhà cung cấp; các hướng dẫn có liên kết tới đó. "Độc quyền" mô tả giấy phép, không nói về chất lượng.

## Phần nào vẫn thuộc về bạn { #how-much-stays-yours }

Chủ quyền ở đây là bốn điều bạn tự quyết: sản phẩm chạy ở đâu, được dùng model nào, giấy phép cho phép bạn làm gì với nó, và các biện pháp kiểm soát mà một đợt rà soát CNTT và bảo mật yêu cầu có sẵn mà không cần gói trả phí hay không. Mỗi ô được lấy từ các hướng dẫn ở trên hoặc từ trang của nhà cung cấp mà chúng liên kết tới.

| Sản phẩm | Chạy ở đâu | Model bạn được dùng | Giấy phép cho phép bạn làm gì | Kiểm soát đăng nhập, audit và chi tiêu |
| --- | --- | --- | --- | --- |
| **AgenticOS** | Hạ tầng của bạn; bản cài mới không gửi prompt hay tài liệu đi đâu cả, còn dữ liệu chẩn đoán được bật mặc định và có thể tắt | Bất kỳ provider nào trong 28 provider, hoặc chỉ model cục bộ | Apache-2.0: đọc, sửa, gắn thương hiệu của riêng bạn và vận hành cho người khác; trình phân tích PDF mặc định dùng AGPL-3.0, nên nếu bạn cung cấp một image đã sửa đổi cho người khác thì bạn phải cung cấp cho họ mã nguồn của nó ([chi tiết](../licenses.md#the-agpl-component)) | Đăng nhập: OIDC SSO, LDAP và Kerberos · Audit: nhật ký chống giả mạo · Chi tiêu: budget theo từng agent và từng tổ chức · tất cả có trong mọi bản triển khai |
| Claude Team / Enterprise | Đám mây của Anthropic | Chỉ Claude | Độc quyền | Đăng nhập: SSO trên Team và Enterprise · Audit: Enterprise, sự kiện trong 180 ngày · Chi tiêu: hạn mức theo tổ chức và theo người dùng |
| ChatGPT Business / Enterprise | Đám mây của OpenAI; lưu trữ dữ liệu tại mười khu vực trên Enterprise | Chỉ OpenAI | Độc quyền | Đăng nhập: SAML SSO trên Business; SCIM và kiểm soát truy cập theo vai trò trên Enterprise · Audit: Compliance API trên Enterprise và Edu · Chi tiêu: quỹ credit và giới hạn vượt mức |
| Copilot Studio | Đám mây của Microsoft, trong các môi trường Power Platform | Mặc định là model GPT, model Claude, model Azure Foundry tính phí riêng | Độc quyền | Đăng nhập: Entra ID · Audit: Purview · Chi tiêu: giới hạn hằng tháng theo từng agent |
| Gemini Enterprise | Google Cloud, ở khu vực toàn cầu, Mỹ, EU và một số khu vực quốc gia | Gemini; model khác chỉ có trong agent tùy chỉnh trên Agent Platform | Độc quyền | Đăng nhập: Google Cloud IAM · Audit: nhật ký audit của Google Cloud · Chi tiêu: giới hạn hằng tháng trên tài khoản thanh toán |
| Dify | Tự host hoặc Dify Cloud | Nhiều, kể cả Ollama | Apache 2.0 kèm điều kiện: dịch vụ multi-tenant cần sự cho phép bằng văn bản, và không được thay đổi logo | Đăng nhập: email; SSO trên Enterprise · Audit: Enterprise · Chi tiêu: thanh toán qua provider hoặc message credit của Cloud |
| Kortix CompanyOS | Đám mây Kortix, hoặc tự host với các phiên agent chạy trong sandbox đám mây của Kortix | Bất kỳ, với khóa của riêng bạn | Elastic License 2.0: không được cung cấp dịch vụ được host cho người khác, không được lách khóa giấy phép | Đăng nhập: SAML và SCIM với khóa Enterprise · Audit: muốn đọc cần Enterprise · Chi tiêu: budget theo workspace |
| LobeHub | Đám mây LobeHub hoặc tự host | Hơn 90 provider | LobeHub Community License: dùng thương mại khi không sửa code; sản phẩm phái sinh cần giấy phép thương mại | Đăng nhập: SAML trên Enterprise · Audit: gói Business · Chi tiêu: quỹ credit |
| Onyx | Tự host, kể cả tách biệt hoàn toàn khỏi mạng, hoặc đám mây Onyx | Bất kỳ | Lõi MIT; các thư mục `ee` cần giấy phép theo người dùng khi dùng trong môi trường production | Đăng nhập: SCIM trên Enterprise · Audit: luồng OCSF · Chi tiêu: theo workspace trên Business, theo người dùng và nhóm trên Enterprise |
| Open WebUI | Tự host, kể cả tách biệt hoàn toàn khỏi mạng | Tương thích OpenAI và Ollama | BSD-3 kèm điều khoản thương hiệu khi vượt 50 người dùng trong 30 ngày | Đăng nhập: OIDC, LDAP và SCIM · Audit: không nêu · Chi tiêu: không nêu |
| LibreChat | Tự host | Mọi provider lớn | MIT; bảng quản trị có vai trò tùy chỉnh dùng AGPL-3.0 | Đăng nhập: OIDC, SAML, LDAP · Audit: thay đổi quyền · Chi tiêu: số dư token theo người dùng |
| Langdock | SaaS trên Azure tại EU; single-tenant và tại chỗ cho hợp đồng lớn | Đa model, host tại EU, khóa của riêng bạn | Độc quyền | Đăng nhập: SAML và SCIM trên mọi gói · Audit: API, 90 ngày · Chi tiêu: giới hạn theo workspace, người, nhóm, agent và quy trình |
| Dust | Đám mây của Dust, khu vực Mỹ hoặc EU; không tự host được | Một số provider | Độc quyền | Đăng nhập: chưa kiểm tra cho hướng dẫn này · Audit: chống giả mạo trên Enterprise · Chi tiêu: credit theo người, nhóm và khóa API |
| deepset Haystack Enterprise Platform | Đám mây, tự host, tách biệt hoàn toàn khỏi mạng hoặc STACKIT | Bất kỳ | Nền tảng độc quyền; framework Haystack Apache-2.0 | Kiểm soát truy cập và khả năng quan sát; chi tiết qua bộ phận bán hàng |
| n8n | Tự host hoặc n8n Cloud tại Frankfurt | Nhiều, kể cả Ollama | Sustainable Use License: dùng nội bộ doanh nghiệp, phi thương mại hoặc cá nhân; tính năng trả phí cần khóa giấy phép, khóa này liên hệ máy chủ cấp phép của n8n mỗi ngày | Đăng nhập: SSO trên gói trả phí · Audit: truyền nhật ký trên Enterprise · Chi tiêu: hạn mức lượt thực thi theo gói |
| Viktor | Đám mây của Viktor, mặc định host tại Mỹ | Model của OpenAI, Anthropic, Google và xAI, hoặc khóa OpenRouter của riêng bạn | Độc quyền | Đăng nhập: SAML SSO · Audit: nhật ký audit trên Enterprise · Chi tiêu: quỹ credit có mức nạp tối đa hằng tháng, hạn mức theo người dùng trên Enterprise |
| Sauna | Đám mây của Sauna; hạ tầng tại Mỹ cho khách hàng Mỹ | Model Lite riêng, hoặc mọi model từ gói Basic | Độc quyền | Đăng nhập: email hoặc Google · Audit: không nêu · Chi tiêu: credit theo gói |
| OpenAI dots | Đám mây của OpenAI; gói Pro không được cung cấp ở EEA, Thụy Sĩ hay Anh khi ra mắt | Chỉ OpenAI | Độc quyền | Đăng nhập: tài khoản ChatGPT · Audit: không nêu cho dots · Chi tiêu: đã gồm trong gói |
| Grok Bot | Đám mây xAI | Dịch vụ Grok Bot | Độc quyền | Enterprise: nhật ký audit, xuất OpenTelemetry, danh sách MCP được phép, SCIM; xem [phạm vi hiện tại](grok-bot.md) |
| OpenAI Frontier | Cục bộ, đám mây của bạn hoặc của OpenAI | OpenAI | Độc quyền | Đăng nhập, audit và chi tiêu: không công bố; đã công bố quyền theo từng agent và bảng điều khiển |
| Microsoft Agent 365 | Đám mây của Microsoft | Qua các agent mà nó quản lý | Độc quyền | Đăng nhập: Entra ID · Audit: Purview · Chi tiêu: giấy phép Microsoft 365 |
| Claude Managed Agents | Đám mây của Anthropic | Chỉ Claude | Độc quyền | Đăng nhập: khóa API của Anthropic · Audit: không nêu · Chi tiêu: token cộng phí theo giờ phiên, giới hạn theo tổ chức |
| OpenClaw / NemoClaw | Máy hoặc máy chủ của bạn | Nhiều | Mã nguồn mở; NemoClaw là bản phân phối của NVIDIA | Đăng nhập, audit và kiểm soát truy cập: tối thiểu trong OpenClaw; được NemoClaw bổ sung |
| Wonderful | SaaS multi-tenant, single-tenant, đám mây của bạn, hoặc tại chỗ tách biệt hoàn toàn khỏi mạng | Nền tảng định tuyến theo tác vụ | Độc quyền; agent và cấu hình xuất ra được qua giao diện hoặc API của nó | Đăng nhập: không nêu trên trang của họ · Audit: nhật ký audit trong AI Gateway · Chi tiêu: hạn mức budget theo nhóm |

Dify, n8n, Onyx, Open WebUI, LibreChat và deepset cũng chạy được trên máy chủ của bạn, và Wonderful có triển khai tại chỗ tách biệt hoàn toàn khỏi mạng. LibreChat cũng giữ cả bốn câu trả lời trong tay bạn; AgenticOS bổ sung budget theo từng agent được kiểm tra trước mỗi yêu cầu tới model, phê duyệt do người khác quyết định, và nhiều tổ chức trong một bản triển khai.

Tự vận hành AgenticOS không có nghĩa mọi model, trình phân tích hay công cụ đều chạy cục bộ. Mỗi dịch vụ bên ngoài là do bạn thêm vào; xem [những gì rời khỏi hệ thống theo mặc định](../data-protection.md#nothing-leaves-by-default).

## Giới hạn chi tiêu thì phổ biến; nơi áp dụng thì không { #spend-limits-are-common-where-they-apply-is-not }

Riêng giới hạn chi tiêu không còn làm nên khác biệt cho một sản phẩm. Claude Tag giới hạn chi tiêu theo tổ chức và kênh Slack, Notion theo thành viên, Hermes Business theo thành viên nhóm, Amazon Quick theo người dùng, LiteLLM theo khóa, nhóm và tag, Kortix theo workspace, Onyx theo workspace hoặc người dùng, Dust theo người và nhóm, còn Langdock thậm chí theo từng agent, trong bản SaaS trả phí của họ.

Điều AgenticOS kết hợp là một [budget theo từng agent](../governance.md#budgets), được kiểm tra [trước mỗi yêu cầu tới model](../governance.md#enforcement-is-before-the-request) bất kể yêu cầu đến từ provider và kênh nào, với [công việc được ủy thác](../governance.md#delegation-spends-the-parents-budget) tính vào agent ủy thác, trong sản phẩm mã nguồn mở miễn phí trên máy chủ của chính bạn, và được ghi vào cùng nhật ký audit với [phê duyệt](../governance.md#approvals).

## Mã nguồn mở, kèm điều kiện { #open-source-with-conditions }

Phần lớn đối thủ mã nguồn mở đều kèm điều kiện: Apache sửa đổi (Dify, FastGPT), Sustainable Use License (n8n), Elastic License 2.0 (Kortix từ tháng 2 năm 2026), giấy phép riêng (LobeHub, Open WebUI) hoặc các thư mục dành cho bản doanh nghiệp (Onyx, LiteLLM, Langfuse). AgenticOS dùng Apache-2.0 và không giữ lại phần nào. [So sánh điều khoản giấy phép](licence-terms.md) trích dẫn nguyên văn các điều khoản.

## AgenticOS mang đến điều gì trong mọi so sánh { #what-agenticos-brings-to-every-comparison }

Những điểm này xuất hiện trong mọi hướng dẫn, nên được nêu một lần tại đây.

- **Bản triển khai là của bạn.** Nó chạy trên phần cứng của bạn với Postgres và kho lưu trữ của riêng bạn, và bản cài mới không gửi prompt hay tài liệu đi đâu cả; dữ liệu chẩn đoán của bản triển khai được bật mặc định và có thể tắt. Có thể thiết lập hoàn toàn cục bộ, với model trò chuyện cục bộ, embedding cục bộ và phân tích tài liệu cục bộ. Xem [những gì rời khỏi hệ thống theo mặc định](../data-protection.md#nothing-leaves-by-default).
- **Model nào cũng được, đổi tại một chỗ.** [28 provider](../models.md#providers) nằm sau một [hồ sơ model](../models.md#a-model-profile) có [phương án dự phòng](../models.md#fallbacks). Đổi hồ sơ là mọi agent dùng nó chuyển theo, không cần xuất bản lại.
- **Agent là một tài liệu có phiên bản.** Xuất bản sẽ đóng băng một [phiên bản](../concepts.md#version), [môi trường](../environments.md#what-an-environment-is) trỏ tới các phiên bản, và spec [xuất ra YAML](../features.md#exportable-into-your-own-repository) vào kho git của riêng bạn.
- **Quản trị nằm trong sản phẩm mã nguồn mở.** [Budget](../governance.md#enforcement-is-before-the-request) được kiểm tra trước mỗi yêu cầu tới model. [Phê duyệt](../governance.md#approvals) tạm dừng một run cho tới khi có người quyết định. [Nhật ký audit](../governance.md#audit) chống giả mạo. Không tính năng nào phải chờ gói doanh nghiệp.
- **Nhiều nhóm, một bản triển khai.** Mỗi tổ chức là một tenant, được cô lập trong schema. [Mô hình phân quyền](../permissions.md#the-built-in-roles) có sáu vai trò và quyền cấp theo từng tài nguyên. [Đăng nhập một lần OIDC, LDAP và Kerberos](../directory.md#signing-in-with-a-directory-account) ánh xạ nhóm trong thư mục người dùng sang vai trò.
- **Một agent, mọi kênh tiếp cận.** Cùng một agent đã xuất bản trả lời trên trò chuyện web, widget, trang được host, HTTP API, WebSocket, Slack, Microsoft Teams, Telegram, Mattermost, Discord, Matrix, SMS, email và iMessage, nhận [cuộc gọi điện thoại](../voice.md#telephone-calls), và các agent khác tiếp cận nó qua [A2A](../channels.md#a2a). Xem [các kênh tiếp cận](../channels.md).
- **Ứng dụng desktop và điện thoại.** [Ứng dụng desktop](../desktop.md) bổ sung hỏi nhanh, làm việc trong một thư mục đã được phép trên máy tính của bạn, và các coding agent cục bộ như Claude Code và Codex. [Ứng dụng điện thoại](../mobile.md) hiển thị các phê duyệt đang chờ trên widget và nhận nội dung chia sẻ từ ứng dụng khác.
- **Được kiểm thử trước khi phát hành.** [Lượt đánh giá](../evals.md) chấm điểm một phiên bản dựa trên một dataset có phiên bản và một mốc so sánh, [bộ đánh giá](../evals.md#suites) có thể chặn việc nâng cấp môi trường, và [trợ lý soạn thảo](../authoring.md) đề xuất thay đổi dựa trên bằng chứng.
- **Con người và agent ở cùng một chỗ.** Một [dự án](../projects.md) cho một nhóm cùng các agent của họ dùng chung tệp, chỉ dẫn và cuộc trò chuyện, và [coding agent](../reference/capabilities.md#coding-agent) giao việc phần mềm cho Claude Code hoặc Codex trong một sandbox. [AgenticOS cũng là một MCP server](../mcp.md#agenticos-as-an-mcp-server), nên các công cụ đó có thể liệt kê và chạy các agent của công ty.
- **Mở rộng bằng code.** Một [capability](../howto/add-capability.md) là Python có kiểu, và [MCP server bất kỳ](../mcp.md) kết nối bằng URL. Cấu hình chỉ chạm tới được những gì code đã đăng ký.
- **Không thu phí theo người dùng.** Bạn trả tiền trực tiếp cho các provider model và tự vận hành hạ tầng. Vstorm hỗ trợ triển khai theo một thỏa thuận riêng; xem [vận hành và triển khai](../rollout.md).

## Những gì AgenticOS chưa làm được { #what-agenticos-does-not-do-yet }

Một bản so sánh giấu đi thiếu sót của chính mình chỉ là quảng cáo. Hãy đối chiếu các điểm này với yêu cầu của bạn trước khi chạy thử nghiệm.

- Vai trò chỉ gồm sáu vai trò có sẵn; chưa có vai trò tùy chỉnh.
- Đăng nhập chưa hỗ trợ SAML hay SCIM; SAML hoạt động qua một identity broker như Keycloak. Xem [những gì đăng nhập bằng thư mục người dùng chưa làm được](../directory.md#what-this-does-not-do-yet).
- Chưa có bảng điều khiển trace và chưa có reranker. Đã có lịch sử run, chi phí và kết quả đánh giá, và trace xuất được sang Logfire. Xem [những chỗ chưa hoàn thiện](index.md#where-this-one-is-not-finished).
- Chưa có kênh WhatsApp. Cuộc gọi điện thoại cần số Twilio của riêng bạn.
- Chưa có chợ plugin hay nút do cộng đồng đóng góp, và connector dựng sẵn ít hơn các bộ sản phẩm lớn nhất.
- Không có chứng nhận bảo mật cho dịch vụ được quản lý: bạn tự chứng nhận bản triển khai của mình, và [trang bảo mật](../security.md) liệt kê các biện pháp kiểm soát của nó.
- AgenticOS nay đã có khung vẽ quy trình trực quan với các bước có kiểu, rẽ nhánh và vòng lặp. Hãy so sánh các loại nút và tích hợp bạn cần, thay vì mặc định rằng hai khung vẽ làm được cùng những việc như nhau.
- Một liên kết MCP đặt ở `writes` tin vào nhãn chỉ đọc do chính server gắn, nên một công cụ bị server gắn nhãn sai là chỉ đọc sẽ chạy mà không hỏi; `all` giữ lại mọi lệnh gọi. Xem [những gì MCP không mang lại](../mcp.md#what-mcp-does-not-get-you).
- OpenShift chưa được kiểm chứng. Một [Helm chart Kubernetes](../kubernetes.md) được duy trì sẽ triển khai API, worker và console với các dịch vụ dữ liệu bên ngoài; Docker Compose vẫn là cách triển khai trên một máy chủ.
- Bạn tự vận hành, hoặc thỏa thuận việc vận hành với Vstorm hay một đối tác khác.

## Một đợt dùng thử chung { #a-shared-trial }

Dùng bộ dữ liệu mẫu của [agent tài liệu đầu tiên](../howto/first-document-agent.md) trên cả hai sản phẩm. Hỏi câu hỏi có tài liệu hỗ trợ và câu hỏi về chính sách không tồn tại. Đổi người phụ trách yêu cầu, xử lý lại nguồn và lặp lại. Giữ lại câu trả lời và cấu hình thực tế, kể cả các lần thất bại.

Ghi lại phiên bản sản phẩm hoặc gói dịch vụ, model, cách xử lý nguồn, danh tính, quyền truy cập công cụ, cấu hình phê duyệt, kênh, chi phí và người chịu trách nhiệm vận hành. Bắt đầu chỉ với truy xuất. Nếu một thao tác công cụ là quan trọng, hãy thống nhất một thao tác kiểm thử vô hại và phê duyệt dự kiến cho nó trước khi thêm vào.

## Bằng chứng có ý nghĩa gì { #what-the-evidence-means }

Mô tả của nhà cung cấp xác lập rằng một tùy chọn có trong tài liệu, không xác lập chất lượng của nó với khối lượng công việc của bạn. Không có tài khoản nào của đối thủ được dùng thử cho các hướng dẫn này. Hành vi chưa được kiểm thử vẫn được coi là chưa biết, chứ không bị đánh dấu là thiếu tính năng. Giá và nội dung các gói thay đổi thường xuyên, nên hãy xác nhận trên trang được liên kết trước khi trích dẫn.

Với một đợt dùng thử được công bố, hãy báo cáo chính xác đầu vào, đầu ra thực tế, các lần thử thất bại và cấu hình. Tách chi phí sử dụng model khỏi hạ tầng, triển khai và vận hành liên tục. Kiểm tra [giấy phép](../licenses.md), điều khoản của provider và phiên bản bạn sẽ triển khai.

## Câu hỏi thường gặp { #frequently-asked-questions }

### AgenticOS có phải mã nguồn mở không? { #is-agenticos-open-source }

Có. AgenticOS được cấp phép theo Apache-2.0 và chạy trên hạ tầng của bạn bằng Docker Compose. Một số thành phần đi kèm có giấy phép riêng, được liệt kê ở trang [giấy phép](../licenses.md).

### AgenticOS có phải là giải pháp tự host thay thế ChatGPT Enterprise hay Claude Enterprise không? { #is-agenticos-a-self-hosted-alternative-to-chatgpt-enterprise-or-claude-enterprise }

Với các agent do tổ chức của bạn sở hữu thì có. Nó chạy agent trên bất kỳ provider nào trong 28 provider model, kể cả OpenAI và Anthropic, với budget, phê duyệt và nhật ký audit trong mọi bản triển khai. Nó không phải trợ lý cá nhân cho từng nhân viên; xem hướng dẫn về [ChatGPT](chatgpt.md) và [Claude](claude-apps.md).

### AgenticOS tốn bao nhiêu chi phí? { #how-much-does-agenticos-cost }

Không có phí giấy phép hay phí theo người dùng. Bạn trả tiền cho các provider model theo giá của họ và tự vận hành hạ tầng: [4 vCPU và 8 GB RAM](../deploy.md) là đủ để chạy. Hỗ trợ triển khai từ Vstorm được thỏa thuận riêng.

### Nên đọc bản so sánh nào trước? { #which-comparison-should-i-read-first }

Bắt đầu từ loại sản phẩm bạn đang cân nhắc: ứng dụng trợ lý, công cụ xây dựng trong bộ dịch vụ đám mây, công cụ xây dựng tự host, dịch vụ đồng nghiệp AI, nền tảng được bàn giao kèm đội triển khai, hoặc coding agent. [Bảng ở đầu trang](#pick-the-guide-for-your-decision) dẫn tới từng hướng dẫn.

### AgenticOS có giống Agno AgentOS hay các sản phẩm "agent OS" khác không? { #is-agenticos-the-same-as-agno-agentos-or-other-agent-os-products }

Không. Năm 2026, cụm từ "agent OS" và "agentic OS" được nhiều nhà cung cấp sử dụng, trong đó có Agno, Kortix, aiXplain và các bên khác. AgenticOS là nền tảng Apache-2.0 do Vstorm duy trì tại github.com/vstorm-co/agenticos. Xem [AgenticOS so với Agno AgentOS](agno.md).

### Nền tảng mã nguồn mở nào gần với AgenticOS nhất? { #which-open-source-platforms-are-closest-to-agenticos }

Kortix CompanyOS và LobeHub mô tả cùng một ý tưởng về các agent làm việc trong các kênh của công ty; Onyx, Open WebUI và LibreChat là những công cụ trò chuyện tự host mà bộ phận CNTT thường triển khai đầu tiên; còn OpenAgents điều phối agent từ nhiều môi trường chạy. [Bảng ở đầu trang](#pick-the-guide-for-your-decision) có liên kết tới hướng dẫn cho từng sản phẩm.

## Những điểm khởi đầu khác { #other-starting-points }

Một thư viện như [Pydantic AI](https://ai.pydantic.dev/) phù hợp với agent nhúng trong ứng dụng của riêng bạn; AgenticOS chạy trên thư viện đó và bổ sung ứng dụng để cấu hình và vận hành agent. [OpenClaw](https://github.com/openclaw/openclaw) có tài liệu cho triển khai cá nhân và triển khai dùng chung cho nhóm. [Lindy](https://www.lindy.ai/) cung cấp dịch vụ đồng nghiệp AI. Đây là những ứng viên khác để cân nhắc, không phải những sản phẩm đã bị loại ở đây.

Bắt đầu với [tác vụ tài liệu](../howto/first-document-agent.md), rồi xem [vận hành và triển khai](../rollout.md). Các maintainer của AgenticOS chịu trách nhiệm về các hướng dẫn này.

[Muse](muse.md) · [Claude Duet](claude-duet.md) — Nguồn được kiểm tra ngày 2 tháng 11 năm 2026; mốc AgenticOS v1.35.0.

[AgenticOS so với OpenBot](openbot.md)
