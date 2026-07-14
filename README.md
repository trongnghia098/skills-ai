# Artifact Onboarding Intern (Windows) - Quy trình tích hợp Skill và triển khai

Ngày: 2026-xx-xx


## 1) Tóm tắt quét Workspace

Repository này là workspace về skill/tooling, không phải ứng dụng sản phẩm chạy trực tiếp.

Các khu vực chính ở cấp cao nhất:

- AGENTS.md
- plans/templates/
- .claude/ (cấu hình runtime chính, hooks, scripts, mirror skills)
- .agents/ (mirror skills/rules/agents, danh mục lớn)
- .codex/ (cấu hình agent và các hook wrapper được sinh ra)

Nhận định cốt lõi:

- Workspace có rất nhiều định nghĩa skill và script hỗ trợ, phần lớn bị trùng giữa .agents/skills và .claude/skills.
- Khi onboarding vào dự án app mới, hãy xem repo này như "gói skill + gói quy trình" để copy vào, không phải service để deploy nguyên khối.

## 2) Kiểm kê Scripts và Config (quan trọng)

### 2.1 Các script giá trị cao

Trong .claude/scripts:

- scan_skills.py, scan_commands.py: dò tìm skill/command.
- validate-skill-frontmatter.py, validate-skill-crossrefs.py: kiểm tra chất lượng skill.
- validate-docs.cjs: kiểm tra tài liệu.
- resolve_env.py: chuẩn hóa cơ chế resolve biến môi trường.
- set-active-plan.cjs: quản lý plan đang active.
- win_compat.py: hỗ trợ tương thích Windows.

Trong .claude/hooks và .codex/hooks:

- privacy-block, scout-block, simplify-gate, session-state, plan-format-kanban, notifications providers.
- Đây là lớp áp policy/an toàn và chuẩn workflow trước/sau khi dùng tool.

Trong .claude/skills/install.ps1:

- Bootstrap dependency cho Windows (Chocolatey/system tools, Node global packages, Python venv, test deps).

Trong .agents/skills/*/scripts và .claude/skills/*/scripts:

- Script Python/Node theo domain (devops, databases, ui-styling, media-processing, web-frameworks, ...).

### 2.2 File cấu hình chủ chốt

- .claude/settings.json: cấu hình pipeline hook và statusline.
- .claude/.ck.json: policy local project (paths, planning, privacy block, naming format).
- .claude/.mcp.json.example: mẫu cấu hình MCP server (context7, human-mcp, chrome-devtools, sequential-thinking, stitch).
- .claude/.env.example và .claude/skills/.env.example: mẫu API key và phân tầng env.
- .codex/config.toml: đăng ký agent phía codex.
- .gitignore: loại trừ env, venv, node_modules, build artifacts.

### 2.3 Trạng thái Docker, Kubernetes, MongoDB trong workspace hiện tại

Trạng thái Dockerfile:

- Không tìm thấy Dockerfile chạy thực tế trong cây thư mục workspace.
- Docker chỉ xuất hiện ở dạng tài liệu/ví dụ tham khảo trong skill docs.

Trạng thái Kubernetes:

- Không có bộ manifest k8s production (deployment/service/configmap yaml) ở root project.
- Có snippet Kubernetes trong các file Markdown tham khảo của skill.

Trạng thái MongoDB connection/replica set:

- Có ví dụ URI MongoDB và prompt liên quan trong scripts/docs (MONGODB_URI, mongodb://, mongodb+srv://).
- Không phát hiện replicaSet được dùng trong code/config thực tế của workspace.
- Kết luận: MongoDB ở repo này chủ yếu là tham chiếu, chưa phải cấu hình runtime DB thực thi cho chính repo.

## 3) Cách mang bộ Skill này vào dự án trắng trên Windows

### 3.0 Có bắt buộc làm mục này không? (Đọc trước)

Mục 3 chỉ cần khi bạn MỞ MỘT DỰ ÁN TRẮNG MỚI (repo rỗng, chưa có sẵn bộ skill) và muốn mang bộ skill/quy trình này sang đó.

Khi nào KHÔNG cần chạy mục 3:

- Bạn đang làm việc ngay trong chính workspace `00.skill` này (nó đã có sẵn toàn bộ skill).
- Dự án bạn nhận bàn giao đã được cài sẵn `.claude/` và đã chạy `install.ps1` trước đó.
- Bạn chỉ muốn thử nghiệm/đọc hiểu, chưa bắt tay code dự án riêng.

Khi nào CẦN chạy mục 3:

- Sếp giao một repo mới tinh và yêu cầu "đưa bộ skill của team vào".
- Bạn tự tạo project riêng và muốn có sẵn `/vit:plan`, `/vit:cook`, `/vit:test`...

Cách kiểm tra nhanh xem đã cài chưa: mở thư mục gốc dự án, nếu THẤY thư mục `.claude/skills/` và file `.claude/settings.json` thì coi như đã có, bỏ qua mục 3 (chỉ cần tạo file `.env` nếu thiếu). Nếu KHÔNG thấy thì mới làm theo 3.1 → 3.2.

Mục tiêu: chỉ import phần cần thiết, giữ repo app gọn và dễ bảo trì.

### 3.1 Bộ import tối thiểu (khuyến nghị)

Copy vào dự án trắng:

- AGENTS.md
- plans/templates/
- .claude/rules/
- .claude/scripts/
- .claude/settings.json
- .claude/.ck.json
- .claude/.mcp.json.example
- .claude/.env.example
- .claude/skills/ (chỉ lấy các skill cần trước, không lấy toàn bộ ngay)

Tùy chọn:

- .agents/ (chỉ dùng nếu team bạn chạy trực tiếp mirror này)
- .codex/ (chỉ dùng nếu flow của team phụ thuộc codex wrappers)

### 3.2 Các bước bootstrap Windows (PowerShell)

1. Mở PowerShell bằng quyền Administrator tại root dự án.
2. Khởi tạo file env local:
   - Copy .claude/.env.example -> .claude/.env
   - Copy .claude/skills/.env.example -> .claude/skills/.env
3. Điền các API key bắt buộc trong env (không commit secrets).
4. Cài dependency cho skills:
   - cd .claude/skills
   - Set-ExecutionPolicy Bypass -Scope Process -Force
   - .\install.ps1
5. Xác thực setup:
   - python .claude/scripts/resolve_env.py --show-hierarchy --skill ai-multimodal
6. Chỉ commit các file không chứa bí mật.

### 3.3 Quy tắc tích hợp vào repo ứng dụng

- Tách biệt artifact liên quan skill trong .claude/ và plans/.
- Không hardcode API key trong scripts.
- Không đưa .env vào git.
- Chỉ thêm skill thực sự cần trước (YAGNI).
- Trên CI, chạy validation scripts trong .claude/scripts trước khi merge.

## 4) Hướng dẫn khai thác IDE cho Intern

### 4.1 Google Antigravity - mẫu giao việc cho Agent

Khi giao task cấp cao, dùng khung sau:

- Mục tiêu nghiệp vụ (kết quả cần đạt)
- Phạm vi (files/modules nào được chạm)
- Tiêu chí nghiệm thu (test, lint, hành vi)
- Định dạng đầu ra (chỉ đoạn thay đổi, không in toàn bộ file)

Workflow Artifact trước khi code:

1. Yêu cầu agent tạo plan artifact.
2. Yêu cầu agent tạo architecture/data-flow diagram artifact.
3. Review và duyệt.
4. Cho triển khai từng lát nhỏ.

Mẫu cấp quyền terminal tự động:

- Cho phép rõ ràng agent chạy lệnh install/build/test.
- Bắt buộc agent báo mục đích lệnh + kết quả ngắn gọn.
- Bắt buộc agent tự phân tích lỗi path/permission trên Windows.

### 4.1.1 Skill được "chạy" như thế nào? (Câu hỏi hay gặp)

Điểm cần hiểu đúng ngay từ đầu:

- Skill KHÔNG phải chương trình bạn gõ lệnh chạy trong CMD. Skill là "gói hướng dẫn + script" mà Agent AI đọc rồi tự làm theo.
- Bạn KHÔNG mở CMD/PowerShell để "chạy skill". Bạn nói chuyện với Agent trong khung chat của Google Antigravity (hoặc VS Code có Copilot/agent).
- Chỉ có Agent mới mở terminal và chạy script (Python/PowerShell) bên trong skill. Bạn chỉ cần bấm "Cho phép" (Approve) khi Agent xin quyền chạy lệnh.

Ba cách kích hoạt một skill trong khung chat:

1. Nói tự nhiên bằng tiếng Việt, ví dụ: "Giúp tôi lên kế hoạch làm chức năng đăng nhập". Agent tự nhận diện và kích hoạt skill phù hợp (ví dụ `vit:plan`).
2. Gõ lệnh skill trực tiếp (slash command), ví dụ: `/vit:plan chức năng đăng nhập` hoặc `/vit:cook chức năng đăng nhập`.
3. Chỉ định skill theo tên khi muốn ép dùng đúng skill đó, ví dụ: "Dùng skill `vit:cook --fast` để làm form đăng ký".

Khi nào bạn thực sự động vào CMD/PowerShell (hiếm):

- Chỉ 1 lần lúc cài đặt ban đầu: chạy `\.claude\skills\install.ps1` (xem mục 3.2).
- Ngoài ra, mọi việc build/test/chạy script hằng ngày nên để Agent làm và bạn duyệt.

### 4.1.2 Ví dụ đầy đủ: làm 1 chức năng mới trong Antigravity

Tình huống mẫu: làm chức năng "Danh sách sản phẩm" (gọi API rồi hiển thị).

Bước 1 - Mở khung chat Agent trong Antigravity và giao việc lập kế hoạch:

```
/vit:plan Làm chức năng "Danh sách sản phẩm": gọi API GET /products rồi render ra bảng.
Trả về plan artifact chia phase nhỏ. Chưa code vội.
```

- Agent tạo file plan trong thư mục `plans/` (ví dụ `plans/xxxx-danh-sach-san-pham/plan.md`).

Bước 2 - Đọc và duyệt plan artifact:

- Mở file plan Agent vừa tạo, đọc các phase.
- Nếu ổn, quay lại chat gõ: "Plan ổn, tiến hành phase 1."

Bước 3 - Cho Agent code từng lát nhỏ (một phiên một chức năng):

```
/vit:cook Thực hiện phase 1 trong plan danh-sach-san-pham.
Chỉ in ra các đoạn mã cần thêm/sửa, KHÔNG in lại toàn bộ file để tiết kiệm token.
```

- Khi Agent xin chạy lệnh (ví dụ `npm install`, `npm run build`), bấm Approve.
- Nếu Agent báo lỗi, để nó tự phân tích và đề xuất sửa, rồi bạn duyệt tiếp.

Bước 4 - Kiểm thử:

```
/vit:test Chạy test cho chức năng danh sách sản phẩm và tóm tắt kết quả.
```

Bước 5 - Review và commit bằng giao diện (xem mục 4.3):

```
/vit:code-review Rà soát các thay đổi vừa tạo cho chức năng danh sách sản phẩm.
```

- Sau khi review đạt, dùng panel Source Control của VS Code/Antigravity để commit (không gõ lệnh git thủ công).

Nguyên tắc vàng khi lặp lại cho mọi chức năng mới:

- Một phiên chat chỉ làm đúng một chức năng/phase.
- Luôn yêu cầu "chỉ in đoạn thay đổi".
- Luôn duyệt plan artifact trước khi cho code.

### 4.2 Bộ extension VS Code nền tảng (Windows)

Nên cài nhóm lõi:

- GitLens
- Git Graph
- Docker
- Kubernetes
- YAML (Red Hat)
- MongoDB for VS Code
- REST Client
- Error Lens
- EditorConfig for VS Code
- PowerShell (Microsoft)
- Prettier
- ESLint

Tùy stack có thể thêm:

- Python
- Pylance
- Thunder Client
- Remote - Containers

### 4.3 Luồng SCM GUI-first (không ép intern dùng Linux CLI)

Trong Source Control của VS Code:

1. Mở panel Source Control.
2. Review file thay đổi bằng inline diff.
3. Stage theo từng hunk (không stage all một lần) để commit sạch.
4. Viết commit message chuẩn conventional trong ô SCM.
5. Commit bằng nút dấu tích.
6. Sync/push từ status bar hoặc menu Source Control.
7. Dùng Git Graph hoặc GitLens để kiểm tra branch/history trực quan.

## 5) Quy trình xử lý đầu vào HTML/CSS từ BA

Khi BA gửi HTML/CSS tĩnh, bắt buộc theo luồng:

1. Mở file HTML và yêu cầu agent phân tích cấu trúc DOM.
2. Yêu cầu agent bóc tách giao diện thành component dễ bảo trì:
   - layout shell
   - section components
   - reusable atoms/molecules
3. Yêu cầu agent xuất danh sách API contract:
   - tên endpoint và method
   - schema request/response
   - mapping sang component
   - trạng thái loading/error

Định nghĩa hoàn thành:

- Mọi vùng dynamic trên HTML đều có API/data model tương ứng.
- Biên component rõ ràng, có thể test độc lập.
- Không còn markup lặp cho các block tái sử dụng.

## 6) Prompt mẫu cho Intern dùng hằng ngày

### 6.0 Vì sao prompt trong chat lại ngắn? Vậy có đủ không?

Prompt ngắn VẪN đủ vì Agent không chỉ đọc mỗi câu bạn gõ. Trước mỗi phiên, Agent đã tự nạp thêm ngữ cảnh nền:

- Các quy tắc trong `.claude/rules/` và `AGENTS.md` (chuẩn code, quy trình, cấm gì).
- Nội dung skill được kích hoạt (ví dụ `/vit:cook` kéo theo cả pipeline plan → code → test).
- Cây thư mục dự án và các file bạn đang mở.

Nghĩa là câu chat của bạn chỉ là "phần ngọn"; "phần gốc" đã có sẵn trong skill + rules. Vì vậy prompt ngắn gọn là ĐÚNG chủ đích, giúp tiết kiệm token.

Khi nào cần viết prompt DÀI hơn (đầy đủ):

- Khi mô tả yêu cầu mới lần đầu (framework, phạm vi, ràng buộc) — Agent chưa biết bối cảnh.
- Khi có nhiều ràng buộc dễ hiểu nhầm (chuẩn dữ liệu, quy tắc nghiệp vụ, giới hạn kỹ thuật).

Khi nào prompt NGẮN là đủ:

- Khi đang tiếp tục một plan/artifact đã tạo ("làm tiếp phase 2").
- Khi lặp lại một thao tác quen thuộc đã có ngữ cảnh ("chạy test và tóm tắt").

Công thức prompt đầy đủ khi cần (4 phần): MỤC TIÊU + PHẠM VI + RÀNG BUỘC + ĐỊNH DẠNG ĐẦU RA.

### 6.1 Prompt nhanh dùng hằng ngày (ngắn — cho việc quen thuộc)

1) "Hãy đọc cấu trúc HTML này và xuất ra một Artifact là danh sách các Component cần chia nhỏ."

2) "Dựa vào file skill [Tên file], hãy viết logic API cho tính năng [Tên tính năng]. Chỉ in ra các hàm cần thêm mới."

3) "Tôi đang dùng Windows, hãy hướng dẫn tôi cấu hình SCM để commit đoạn code vừa tạo bằng giao diện GUI."

4) "Agent hãy chạy thử lệnh build Docker này trên terminal, nếu gặp lỗi liên quan đến đường dẫn Windows thì tự động phân tích và đề xuất cách sửa."

5) "Hãy kiểm tra xem Dockerfile này có đang bị hardcode file .env không, và hướng dẫn tôi chuyển nó sang dạng ConfigMap cho K8s."

### 6.2 Prompt đầy đủ theo tình huống (dài — cho yêu cầu mới)

Tình huống A — Nhận yêu cầu chọn/khởi tạo framework:

```
/vit:plan
MỤC TIÊU: Khởi tạo dự án web quản lý sản phẩm cho công ty.
PHẠM VI: Chỉ dựng skeleton + cấu hình chuẩn, chưa code nghiệp vụ.
RÀNG BUỘC:
- Frontend dùng React + TypeScript, backend dùng NestJS (nếu team chưa chốt, hãy so sánh 2 phương án và khuyến nghị 1).
- Chạy được trên Windows, quản lý env theo chuẩn ConfigMap (không bake .env).
ĐẦU RA: Tạo plan artifact chia phase nhỏ trong thư mục plans/. Chưa code vội, chờ tôi duyệt.
```

Tình huống B — Nhận file thiết kế HTML/CSS từ BA:

```
/vit:frontend-design
MỤC TIÊU: Bóc tách file thiết kế index.html (tôi đang mở) thành component tái sử dụng.
PHẠM VI: Chỉ phân tích + đề xuất cây component + danh sách API, CHƯA code.
RÀNG BUỘC:
- Chia theo layout shell / section / atom-molecule.
- Mỗi vùng dữ liệu động phải map tới 1 API (tên endpoint + method + schema).
ĐẦU RA: Xuất 1 artifact gồm: (1) cây component, (2) bảng API contract, (3) trạng thái loading/error cho từng vùng.
```

Tình huống C — Code 1 chức năng dựa trên artifact đã duyệt:

```
/vit:cook
MỤC TIÊU: Hiện thực component ProductList theo artifact đã duyệt.
PHẠM VI: Chỉ file component ProductList và service gọi API GET /products.
RÀNG BUỘC: Tuân thủ chuẩn code trong .claude/rules; xử lý loading + error.
ĐẦU RA: CHỈ in các đoạn mã cần thêm/sửa kèm đường dẫn file. KHÔNG in lại toàn bộ file.
```

Tình huống D — Nhận báo lỗi/bug cần sửa:

```
/vit:fix
MỤC TIÊU: Sửa lỗi trang danh sách sản phẩm bị trắng khi API trả mảng rỗng.
PHẠM VI: Tự dò nguyên nhân trước (scout), chỉ sửa đúng chỗ gây lỗi.
RÀNG BUỘC: Không đổi contract API; thêm test tái hiện lỗi.
ĐẦU RA: Nêu nguyên nhân gốc (file:dòng), rồi in đoạn sửa. KHÔNG in lại full file.
```

Tình huống E — Yêu cầu build API backend theo skill của team:

```
/vit:cook
MỤC TIÊU: Viết API GET /products (phân trang) cho backend NestJS.
PHẠM VI: 1 controller + 1 service + 1 DTO. Chưa làm endpoint khác.
RÀNG BUỘC: Tham chiếu skill backend-development; validate query param; trả lỗi chuẩn.
ĐẦU RA: CHỈ in mã mới cần thêm theo từng file. Kèm 1 ví dụ request/response.
```

## 7) Danh mục Skill & Thư viện Prompt

Cách gọi: gõ `/tên-lệnh` trong chat (ví dụ `/vit:cook`), hoặc chỉ mô tả nhu cầu bằng tiếng Việt để Agent tự chọn. Tên lệnh lấy trực tiếp từ trường `name:` trong từng file `.claude/skills/*/SKILL.md` (đã xác minh). Lưu ý: `excalidraw` và `ckm:design` KHÔNG có tiền tố `vit:`.

Bấm vào tên skill ở cột "Skill" để nhảy xuống prompt mẫu đầy đủ (mục 7.1 trở đi).

### 7.0 Bảng tra cứu nhanh

<table>
<thead>
<tr><th>Nhóm</th><th>STT</th><th>Skill</th><th>Mô tả ngắn</th><th>Ví dụ</th></tr>
</thead>
<tbody>
<tr><td rowspan="15">1. Quy trình lõi</td><td>1</td><td><a href="#s-plan"><code>/vit:plan</code></a></td><td>Lập kế hoạch chia phase trước khi code</td><td><code>/vit:plan Lên kế hoạch làm chức năng đăng nhập, chưa code.</code></td></tr>
<tr><td>2</td><td><a href="#s-cook"><code>/vit:cook</code></a></td><td>Hiện thực chức năng theo plan</td><td><code>/vit:cook Làm phase 1, chỉ in đoạn thay đổi.</code></td></tr>
<tr><td>3</td><td><a href="#s-test"><code>/vit:test</code></a></td><td>Chạy test, báo coverage</td><td><code>/vit:test Chạy test trang danh sách sản phẩm.</code></td></tr>
<tr><td>4</td><td><a href="#s-code-review"><code>/vit:code-review</code></a></td><td>Review code trước khi merge</td><td><code>/vit:code-review Rà soát thay đổi vừa tạo.</code></td></tr>
<tr><td>5</td><td><a href="#s-ship"><code>/vit:ship</code></a></td><td>Pipeline test→review→commit→push→PR</td><td><code>/vit:ship Đưa nhánh này lên PR.</code></td></tr>
<tr><td>6</td><td><a href="#s-fix"><code>/vit:fix</code></a></td><td>Sửa bug/test fail</td><td><code>/vit:fix Trang trắng khi API trả mảng rỗng.</code></td></tr>
<tr><td>7</td><td><a href="#s-debug"><code>/vit:debug</code></a></td><td>Debug tìm nguyên nhân gốc</td><td><code>/vit:debug Vì sao API /login trả 500?</code></td></tr>
<tr><td>8</td><td><a href="#s-scout"><code>/vit:scout</code></a></td><td>Dò nhanh codebase</td><td><code>/vit:scout Tìm nơi xử lý upload file.</code></td></tr>
<tr><td>9</td><td><a href="#s-brainstorm"><code>/vit:brainstorm</code></a></td><td>Bàn phương án, đánh đổi</td><td><code>/vit:brainstorm Nên dùng REST hay GraphQL?</code></td></tr>
<tr><td>10</td><td><a href="#s-ask"><code>/vit:ask</code></a></td><td>Hỏi đáp kiến trúc/best practice</td><td><code>/vit:ask Cách cấu trúc thư mục NestJS chuẩn?</code></td></tr>
<tr><td>11</td><td><a href="#s-journal"><code>/vit:journal</code></a></td><td>Ghi nhật ký kỹ thuật</td><td><code>/vit:journal Tóm tắt phiên hôm nay.</code></td></tr>
<tr><td>12</td><td><a href="#s-research"><code>/vit:research</code></a></td><td>Nghiên cứu giải pháp kỹ thuật</td><td><code>/vit:research So sánh 3 thư viện auth cho Node.</code></td></tr>
<tr><td>13</td><td><a href="#s-project-management"><code>/vit:project-management</code></a></td><td>Theo dõi tiến độ, cập nhật plan</td><td><code>/vit:project-management Kiểm tra tiến độ dự án.</code></td></tr>
<tr><td>14</td><td><a href="#s-project-organization"><code>/vit:project-organization</code></a></td><td>Tổ chức file/thư mục dự án</td><td><code>/vit:project-organization Chuẩn hóa cấu trúc thư mục.</code></td></tr>
<tr><td>15</td><td><a href="#s-coding-level"><code>/vit:coding-level</code></a></td><td>Điều chỉnh độ sâu giải thích</td><td><code>/vit:coding-level Giải thích theo mức người mới.</code></td></tr>
<tr><td rowspan="11">2. Frontend</td><td>16</td><td><a href="#s-frontend-design"><code>/vit:frontend-design</code></a></td><td>Bóc tách mockup/HTML thành component</td><td><code>/vit:frontend-design Chia file index.html thành component.</code></td></tr>
<tr><td>17</td><td><a href="#s-frontend-development"><code>/vit:frontend-development</code></a></td><td>Xây React/TypeScript</td><td><code>/vit:frontend-development Tạo component bảng sản phẩm.</code></td></tr>
<tr><td>18</td><td><a href="#s-ui-styling"><code>/vit:ui-styling</code></a></td><td>Style Tailwind + shadcn/ui</td><td><code>/vit:ui-styling Style nút bấm theo dark mode.</code></td></tr>
<tr><td>19</td><td><a href="#s-ui-ux-pro-max"><code>/vit:ui-ux-pro-max</code></a></td><td>Chọn màu, font, layout</td><td><code>/vit:ui-ux-pro-max Gợi ý bảng màu cho trang bán hàng.</code></td></tr>
<tr><td>20</td><td><a href="#s-web-design-guidelines"><code>/vit:web-design-guidelines</code></a></td><td>Audit UI accessibility/UX</td><td><code>/vit:web-design-guidelines Kiểm tra a11y trang chủ.</code></td></tr>
<tr><td>21</td><td><a href="#s-react-best-practices"><code>/vit:react-best-practices</code></a></td><td>Tối ưu hiệu năng React</td><td><code>/vit:react-best-practices Tối ưu re-render danh sách.</code></td></tr>
<tr><td>22</td><td><a href="#s-stitch"><code>/vit:stitch</code></a></td><td>Sinh thiết kế UI bằng AI</td><td><code>/vit:stitch Tạo giao diện trang đăng nhập.</code></td></tr>
<tr><td>23</td><td><a href="#s-threejs"><code>/vit:threejs</code></a></td><td>Trải nghiệm 3D/WebGL</td><td><code>/vit:threejs Dựng scene xoay khối hộp 3D.</code></td></tr>
<tr><td>24</td><td><a href="#s-shader"><code>/vit:shader</code></a></td><td>Viết GLSL shader</td><td><code>/vit:shader Tạo hiệu ứng gradient động.</code></td></tr>
<tr><td>25</td><td><a href="#s-remotion"><code>/vit:remotion</code></a></td><td>Làm video bằng React</td><td><code>/vit:remotion Dựng video intro có animation chữ.</code></td></tr>
<tr><td>26</td><td><a href="#s-show-off"><code>/vit:show-off</code></a></td><td>Tạo trang HTML showcase</td><td><code>/vit:show-off Làm trang demo sản phẩm.</code></td></tr>
<tr><td rowspan="5">3. Backend/API/DB</td><td>27</td><td><a href="#s-backend-development"><code>/vit:backend-development</code></a></td><td>REST/GraphQL API</td><td><code>/vit:backend-development Viết API GET /products phân trang.</code></td></tr>
<tr><td>28</td><td><a href="#s-better-auth"><code>/vit:better-auth</code></a></td><td>Xác thực (OAuth, JWT, 2FA)</td><td><code>/vit:better-auth Thêm đăng nhập Google.</code></td></tr>
<tr><td>29</td><td><a href="#s-payment-integration"><code>/vit:payment-integration</code></a></td><td>Tích hợp thanh toán</td><td><code>/vit:payment-integration Tích hợp SePay VietQR.</code></td></tr>
<tr><td>30</td><td><a href="#s-databases"><code>/vit:databases</code></a></td><td>Schema, query SQL/NoSQL, index</td><td><code>/vit:databases Thiết kế schema đơn hàng MongoDB.</code></td></tr>
<tr><td>31</td><td><a href="#s-google-adk-python"><code>/vit:google-adk-python</code></a></td><td>Xây AI agent Google ADK</td><td><code>/vit:google-adk-python Tạo agent tra cứu thời tiết.</code></td></tr>
<tr><td rowspan="5">4. Hạ tầng/Bảo mật</td><td>32</td><td><a href="#s-deploy"><code>/vit:deploy</code></a></td><td>Deploy lên Vercel, Railway, Fly.io</td><td><code>/vit:deploy Deploy app lên Vercel.</code></td></tr>
<tr><td>33</td><td><a href="#s-devops"><code>/vit:devops</code></a></td><td>Docker, Kubernetes, CI/CD</td><td><code>/vit:devops Viết Dockerfile distroless cho app.</code></td></tr>
<tr><td>34</td><td><a href="#s-security"><code>/vit:security</code></a></td><td>Audit bảo mật STRIDE/OWASP + auto-fix</td><td><code>/vit:security Audit lỗ hổng module thanh toán.</code></td></tr>
<tr><td>35</td><td><a href="#s-security-scan"><code>/vit:security-scan</code></a></td><td>Quét secret, lỗ hổng, OWASP</td><td><code>/vit:security-scan Kiểm tra secret bị lộ trong repo.</code></td></tr>
<tr><td>36</td><td><a href="#s-cti-expert"><code>/vit:cti-expert</code></a></td><td>Điều tra OSINT/threat-intel</td><td><code>/vit:cti-expert Kiểm tra domain này có an toàn không.</code></td></tr>
<tr><td rowspan="16">5. AI/MCP/Tự động</td><td>37</td><td><a href="#s-context-engineering"><code>/vit:context-engineering</code></a></td><td>Tối ưu context/token</td><td><code>/vit:context-engineering Kiểm tra mức dùng token.</code></td></tr>
<tr><td>38</td><td><a href="#s-ai-multimodal"><code>/vit:ai-multimodal</code></a></td><td>Phân tích/sinh ảnh, audio, video</td><td><code>/vit:ai-multimodal Mô tả nội dung ảnh này.</code></td></tr>
<tr><td>39</td><td><a href="#s-ai-artist"><code>/vit:ai-artist</code></a></td><td>Sinh ảnh mockup/marketing</td><td><code>/vit:ai-artist Tạo ảnh banner sản phẩm.</code></td></tr>
<tr><td>40</td><td><a href="#s-mcp-builder"><code>/vit:mcp-builder</code></a></td><td>Xây MCP server</td><td><code>/vit:mcp-builder Tạo MCP server tra cứu API nội bộ.</code></td></tr>
<tr><td>41</td><td><a href="#s-agentize"><code>/vit:agentize</code></a></td><td>Biến code thành CLI/MCP server</td><td><code>/vit:agentize Đóng gói module này thành CLI.</code></td></tr>
<tr><td>42</td><td><a href="#s-use-mcp"><code>/vit:use-mcp</code></a></td><td>Khám phá và chạy tool MCP</td><td><code>/vit:use-mcp Liệt kê tool MCP đang có.</code></td></tr>
<tr><td>43</td><td><a href="#s-autoresearch"><code>/vit:autoresearch</code></a></td><td>Vòng lặp tự nghiên cứu có guardrail</td><td><code>/vit:autoresearch Tự tối ưu hàm này qua nhiều vòng.</code></td></tr>
<tr><td>44</td><td><a href="#s-loop"><code>/vit:loop</code></a></td><td>Vòng lặp tối ưu theo 1 metric</td><td><code>/vit:loop Tăng coverage test lên 90%.</code></td></tr>
<tr><td>45</td><td><a href="#s-predict"><code>/vit:predict</code></a></td><td>5 chuyên gia phản biện trước khi làm</td><td><code>/vit:predict Phản biện thiết kế API này.</code></td></tr>
<tr><td>46</td><td><a href="#s-scenario"><code>/vit:scenario</code></a></td><td>Sinh edge case, kịch bản test</td><td><code>/vit:scenario Liệt kê edge case cho form đăng ký.</code></td></tr>
<tr><td>47</td><td><a href="#s-sequential-thinking"><code>/vit:sequential-thinking</code></a></td><td>Suy luận từng bước</td><td><code>/vit:sequential-thinking Phân tích bài toán này từng bước.</code></td></tr>
<tr><td>48</td><td><a href="#s-problem-solving"><code>/vit:problem-solving</code></a></td><td>Gỡ bí khi bế tắc</td><td><code>/vit:problem-solving Tôi kẹt ở bug này, gợi ý hướng khác.</code></td></tr>
<tr><td>49</td><td><a href="#s-prompt-leverage"><code>/vit:prompt-leverage</code></a></td><td>Nâng cấp prompt cho chắc</td><td><code>/vit:prompt-leverage Cải thiện prompt yêu cầu này.</code></td></tr>
<tr><td>50</td><td><a href="#s-memory"><code>/vit:memory</code></a></td><td>Lưu/nhớ ngữ cảnh dài hạn</td><td><code>/vit:memory Ghi nhớ dự án dùng NestJS.</code></td></tr>
<tr><td>51</td><td><a href="#s-skill-creator"><code>/vit:skill-creator</code></a></td><td>Tạo/sửa skill mới</td><td><code>/vit:skill-creator Tạo skill kiểm tra lint nội bộ.</code></td></tr>
<tr><td>52</td><td><a href="#s-find-skills"><code>/vit:find-skills</code></a></td><td>Tìm skill theo nhu cầu</td><td><code>/vit:find-skills Có skill nào xử lý PDF không?</code></td></tr>
<tr><td rowspan="11">6. Tài liệu/Trực quan</td><td>53</td><td><a href="#s-docs"><code>/vit:docs</code></a></td><td>Cập nhật tài liệu dự án</td><td><code>/vit:docs Cập nhật codebase-summary.</code></td></tr>
<tr><td>54</td><td><a href="#s-docs-seeker"><code>/vit:docs-seeker</code></a></td><td>Tra tài liệu thư viện (context7)</td><td><code>/vit:docs-seeker Tìm doc mới nhất của Prisma.</code></td></tr>
<tr><td>55</td><td><a href="#s-mermaidjs-v11"><code>/vit:mermaidjs-v11</code></a></td><td>Diagram Mermaid v11 trong tài liệu</td><td><code>/vit:mermaidjs-v11 Vẽ sơ đồ luồng đăng nhập.</code></td></tr>
<tr><td>56</td><td><a href="#s-tech-graph"><code>/vit:tech-graph</code></a></td><td>Diagram SVG/PNG chất lượng cao</td><td><code>/vit:tech-graph Vẽ sơ đồ kiến trúc hệ thống.</code></td></tr>
<tr><td>57</td><td><a href="#s-excalidraw"><code>/excalidraw</code></a></td><td>Diagram kiến trúc/luồng dữ liệu</td><td><code>/excalidraw Vẽ sơ đồ luồng dữ liệu đơn hàng.</code></td></tr>
<tr><td>58</td><td><a href="#s-preview"><code>/vit:preview</code></a></td><td>Xem file / giải thích trực quan, slide</td><td><code>/vit:preview --explain Cơ chế hook hoạt động.</code></td></tr>
<tr><td>59</td><td><a href="#s-mintlify"><code>/vit:mintlify</code></a></td><td>Dựng trang tài liệu Mintlify</td><td><code>/vit:mintlify Tạo site docs cho API.</code></td></tr>
<tr><td>60</td><td><a href="#s-llms"><code>/vit:llms</code></a></td><td>Sinh file llms.txt</td><td><code>/vit:llms Tạo llms.txt từ thư mục docs.</code></td></tr>
<tr><td>61</td><td><a href="#s-markdown-novel-viewer"><code>/vit:markdown-novel-viewer</code></a></td><td>Đọc tài liệu dài dạng sách</td><td><code>/vit:markdown-novel-viewer Mở file spec để đọc.</code></td></tr>
<tr><td>62</td><td><a href="#s-watzup"><code>/vit:watzup</code></a></td><td>Báo cáo bàn giao cuối phiên</td><td><code>/vit:watzup Tôi đang làm dở gì, bước kế tiếp?</code></td></tr>
<tr><td>63</td><td><a href="#s-retro"><code>/vit:retro</code></a></td><td>Retrospective từ lịch sử git</td><td><code>/vit:retro Tổng kết sprint tuần này.</code></td></tr>
<tr><td rowspan="4">7. Framework</td><td>64</td><td><a href="#s-web-frameworks"><code>/vit:web-frameworks</code></a></td><td>Next.js App Router, RSC, Turborepo</td><td><code>/vit:web-frameworks Tạo route SSR trong Next.js.</code></td></tr>
<tr><td>65</td><td><a href="#s-tanstack"><code>/vit:tanstack</code></a></td><td>TanStack Start/Form/AI</td><td><code>/vit:tanstack Tạo form validate bằng TanStack Form.</code></td></tr>
<tr><td>66</td><td><a href="#s-mobile-development"><code>/vit:mobile-development</code></a></td><td>React Native, Flutter, SwiftUI</td><td><code>/vit:mobile-development Tạo màn hình login Flutter.</code></td></tr>
<tr><td>67</td><td><a href="#s-shopify"><code>/vit:shopify</code></a></td><td>App/extension/theme Shopify</td><td><code>/vit:shopify Tạo webhook đơn hàng Shopify.</code></td></tr>
<tr><td rowspan="10">8. Mã nguồn/Media</td><td>68</td><td><a href="#s-git"><code>/vit:git</code></a></td><td>Thao tác git, conventional commit</td><td><code>/vit:git Commit thay đổi hiện tại.</code></td></tr>
<tr><td>69</td><td><a href="#s-worktree"><code>/vit:worktree</code></a></td><td>Tạo git worktree cô lập</td><td><code>/vit:worktree Tạo worktree cho feature login.</code></td></tr>
<tr><td>70</td><td><a href="#s-bootstrap"><code>/vit:bootstrap</code></a></td><td>Khởi tạo dự án mới đầu-cuối</td><td><code>/vit:bootstrap Khởi tạo dự án web bán hàng.</code></td></tr>
<tr><td>71</td><td><a href="#s-repomix"><code>/vit:repomix</code></a></td><td>Đóng gói repo cho LLM đọc</td><td><code>/vit:repomix Đóng gói repo thành 1 file.</code></td></tr>
<tr><td>72</td><td><a href="#s-gkg"><code>/vit:gkg</code></a></td><td>Go-to-definition, find-usages</td><td><code>/vit:gkg Tìm mọi nơi gọi hàm login().</code></td></tr>
<tr><td>73</td><td><a href="#s-graphify"><code>/vit:graphify</code></a></td><td>Knowledge graph từ code/docs</td><td><code>/vit:graphify Dựng graph quan hệ module.</code></td></tr>
<tr><td>74</td><td><a href="#s-xia"><code>/vit:xia</code></a></td><td>Trích/port tính năng từ repo khác</td><td><code>/vit:xia Port cơ chế cache từ repo A.</code></td></tr>
<tr><td>75</td><td><a href="#s-media-processing"><code>/vit:media-processing</code></a></td><td>Video/audio (FFmpeg), ảnh</td><td><code>/vit:media-processing Nén video này còn 720p.</code></td></tr>
<tr><td>76</td><td><a href="#s-copywriting"><code>/vit:copywriting</code></a></td><td>Copy landing page, email</td><td><code>/vit:copywriting Viết headline cho trang chủ.</code></td></tr>
<tr><td>77</td><td><a href="#s-ckm-design"><code>/ckm:design</code></a></td><td>Brand identity, logo, banner</td><td><code>/ckm:design Thiết kế hệ thống nhận diện thương hiệu.</code></td></tr>
<tr><td rowspan="4">9. Kiểm thử/Trình duyệt</td><td>78</td><td><a href="#s-web-testing"><code>/vit:web-testing</code></a></td><td>Playwright, Vitest, k6</td><td><code>/vit:web-testing Viết test e2e cho luồng thanh toán.</code></td></tr>
<tr><td>79</td><td><a href="#s-agent-browser"><code>/vit:agent-browser</code></a></td><td>Tự động hóa trình duyệt (không cookie thật)</td><td><code>/vit:agent-browser Chụp màn hình trang chủ.</code></td></tr>
<tr><td>80</td><td><a href="#s-chrome-profile"><code>/vit:chrome-profile</code></a></td><td>Dùng profile Chrome thật</td><td><code>/vit:chrome-profile Chạy automation trên profile của tôi.</code></td></tr>
<tr><td>81</td><td><a href="#s-team"><code>/vit:team</code></a></td><td>Điều phối nhiều agent song song</td><td><code>/vit:team Chia việc research cho 3 agent.</code></td></tr>
</tbody>
</table>

Lưu ý cho intern: đừng cố nhớ hết 80+ skill. Nắm nhóm "Quy trình lõi" dùng hằng ngày là đủ để bắt đầu. Khi gặp việc lạ, gõ `/vit:find-skills mô tả nhu cầu` để hệ thống gợi ý đúng skill.

Bên dưới là prompt mẫu đầy đủ theo cấu trúc 4 phần (MỤC TIÊU + PHẠM VI + RÀNG BUỘC + ĐẦU RA). Sao chép, thay phần trong [ngoặc vuông] rồi dán vào chat Agent.

### 7.1 Quy trình lõi

<a id="s-plan"></a>
`/vit:plan` — Lập kế hoạch chia phase.
```
/vit:plan
MỤC TIÊU: Lập kế hoạch làm chức năng [đăng nhập].
PHẠM VI: Chỉ ra plan chia phase nhỏ, chưa code.
RÀNG BUỘC: Tuân thủ chuẩn trong .claude/rules; mỗi phase làm được trong 1 phiên.
ĐẦU RA: Tạo plan artifact trong plans/, chờ tôi duyệt.
```
Tình huống phụ (việc gấp, bỏ nghiên cứu): thêm dòng "Bỏ bước research, đi thẳng scout → plan".

<a id="s-cook"></a>
`/vit:cook` — Hiện thực chức năng theo plan.
```
/vit:cook
MỤC TIÊU: Hiện thực [phase 1 của plan đăng nhập].
PHẠM VI: Chỉ các file thuộc phase 1.
RÀNG BUỘC: Tuân thủ .claude/rules; xử lý lỗi và edge case.
ĐẦU RA: CHỈ in đoạn mã cần thêm/sửa kèm đường dẫn file. KHÔNG in lại full file.
```
Tình huống phụ (nhanh): "/vit:cook --fast [task]". Chạy tự động duyệt low-risk: thêm cờ "--auto".

<a id="s-test"></a>
`/vit:test` — Chạy test, báo coverage.
```
/vit:test
MỤC TIÊU: Kiểm thử chức năng [danh sách sản phẩm].
PHẠM VI: Unit + integration cho module vừa làm.
RÀNG BUỘC: Không sửa code nghiệp vụ; không dùng mock giả để qua bài.
ĐẦU RA: Tóm tắt pass/fail + coverage; liệt kê test còn thiếu.
```

<a id="s-code-review"></a>
`/vit:code-review` — Review code trước khi merge.
```
/vit:code-review
MỤC TIÊU: Rà soát thay đổi cho chức năng [đăng nhập].
PHẠM VI: Chỉ các file vừa thay đổi (pending changes).
RÀNG BUỘC: Tập trung bug, bảo mật, maintainability; nêu bằng chứng file:dòng.
ĐẦU RA: Danh sách vấn đề theo mức độ + đề xuất sửa ngắn gọn.
```

<a id="s-ship"></a>
`/vit:ship` — Pipeline test→review→commit→push→PR.
```
/vit:ship
MỤC TIÊU: Đưa nhánh [feature/login] lên PR.
PHẠM VI: Chạy test, review, commit, push, tạo PR.
RÀNG BUỘC: Commit conventional, không AI reference; dừng lại nếu test fail.
ĐẦU RA: Link PR + tóm tắt các bước đã chạy.
```

<a id="s-fix"></a>
`/vit:fix` — Sửa bug/test fail.
```
/vit:fix
MỤC TIÊU: Sửa lỗi [trang trắng khi API trả mảng rỗng].
PHẠM VI: Tự dò nguyên nhân (scout) rồi chỉ sửa đúng chỗ lỗi.
RÀNG BUỘC: Không đổi contract API; thêm test tái hiện lỗi.
ĐẦU RA: Nêu nguyên nhân gốc (file:dòng) rồi in đoạn sửa. KHÔNG in full file.
```

<a id="s-debug"></a>
`/vit:debug` — Debug tìm nguyên nhân gốc.
```
/vit:debug
MỤC TIÊU: Tìm vì sao [API /login trả 500].
PHẠM VI: Phân tích log, call stack, không sửa code vội.
RÀNG BUỘC: Đưa giả thuyết có bằng chứng; không đoán mò.
ĐẦU RA: Báo cáo nguyên nhân gốc + vị trí + đề xuất hướng sửa.
```

<a id="s-scout"></a>
`/vit:scout` — Dò nhanh codebase.
```
/vit:scout
MỤC TIÊU: Tìm nơi xử lý [upload file] trong dự án.
PHẠM VI: Chỉ đọc, không sửa.
RÀNG BUỘC: Trả kết quả kèm đường dẫn file:dòng.
ĐẦU RA: Danh sách file liên quan + vai trò từng file.
```

<a id="s-brainstorm"></a>
`/vit:brainstorm` — Bàn phương án, đánh đổi.
```
/vit:brainstorm
MỤC TIÊU: Chọn cách làm [thông báo realtime].
PHẠM VI: So sánh WebSocket / SSE / polling.
RÀNG BUỘC: Nêu ưu nhược từng phương án theo bối cảnh dự án.
ĐẦU RA: Bảng đánh đổi + khuyến nghị 1 phương án kèm lý do.
```

<a id="s-ask"></a>
`/vit:ask` — Hỏi đáp kiến trúc/best practice.
```
/vit:ask
MỤC TIÊU: Hỏi [cách cấu trúc thư mục NestJS chuẩn].
PHẠM VI: Chỉ tư vấn, không sửa code.
RÀNG BUỘC: Dựa trên best practice hiện hành.
ĐẦU RA: Giải thích ngắn + ví dụ cấu trúc thư mục.
```

<a id="s-journal"></a>
`/vit:journal` — Ghi nhật ký kỹ thuật.
```
/vit:journal
MỤC TIÊU: Ghi lại quyết định/bài học phiên [hôm nay].
PHẠM VI: Tóm tắt thay đổi gần đây.
RÀNG BUỘC: Trung thực, nêu cả cái chưa xong.
ĐẦU RA: Entry nhật ký ngắn gọn.
```

<a id="s-research"></a>
`/vit:research` — Nghiên cứu giải pháp kỹ thuật.
```
/vit:research
MỤC TIÊU: Nghiên cứu [thư viện auth cho Node].
PHẠM VI: So sánh 3 lựa chọn phổ biến.
RÀNG BUỘC: Ưu tiên nguồn chính thống, cập nhật.
ĐẦU RA: Báo cáo so sánh + khuyến nghị.
```

<a id="s-project-management"></a>
`/vit:project-management` — Theo dõi tiến độ.
```
/vit:project-management
MỤC TIÊU: Kiểm tra tiến độ dự án so với plan.
PHẠM VI: Đọc plans/ và trạng thái hiện tại.
RÀNG BUỘC: Không sửa code.
ĐẦU RA: Báo cáo tiến độ + việc còn lại.
```

<a id="s-project-organization"></a>
`/vit:project-organization` — Tổ chức file/thư mục.
```
/vit:project-organization
MỤC TIÊU: Chuẩn hóa cấu trúc thư mục [dự án].
PHẠM VI: Đề xuất bố cục, chưa di chuyển file.
RÀNG BUỘC: Theo convention kebab-case của team.
ĐẦU RA: Sơ đồ thư mục đề xuất + lý do.
```

<a id="s-coding-level"></a>
`/vit:coding-level` — Điều chỉnh độ sâu giải thích.
```
/vit:coding-level
MỤC TIÊU: Đặt mức giải thích phù hợp [người mới].
PHẠM VI: Áp dụng cho các phản hồi sau.
RÀNG BUỘC: Giải thích dễ hiểu, tránh thuật ngữ nặng.
ĐẦU RA: Xác nhận mức đã đặt.
```

### 7.2 Frontend / Giao diện

<a id="s-frontend-design"></a>
`/vit:frontend-design` — Bóc tách mockup/HTML thành component.
```
/vit:frontend-design
MỤC TIÊU: Bóc tách file [index.html] thành component.
PHẠM VI: Chỉ phân tích + đề xuất, CHƯA code.
RÀNG BUỘC: Chia layout shell / section / atom-molecule; mỗi vùng động map 1 API.
ĐẦU RA: Artifact gồm cây component + bảng API + trạng thái loading/error.
```

<a id="s-frontend-development"></a>
`/vit:frontend-development` — Xây React/TypeScript.
```
/vit:frontend-development
MỤC TIÊU: Tạo component [bảng sản phẩm].
PHẠM VI: 1 component + hook gọi API.
RÀNG BUỘC: TypeScript, xử lý loading/error, tuân thủ .claude/rules.
ĐẦU RA: CHỈ in mã mới theo từng file.
```

<a id="s-ui-styling"></a>
`/vit:ui-styling` — Style Tailwind + shadcn/ui.
```
/vit:ui-styling
MỤC TIÊU: Style [nút bấm và card] theo dark mode.
PHẠM VI: Chỉ phần style, không đổi logic.
RÀNG BUỘC: Dùng Tailwind + shadcn/ui, đảm bảo tương phản.
ĐẦU RA: Đoạn class/component cần sửa.
```

<a id="s-ui-ux-pro-max"></a>
`/vit:ui-ux-pro-max` — Chọn màu, font, layout.
```
/vit:ui-ux-pro-max
MỤC TIÊU: Gợi ý hệ màu + typography cho [trang bán hàng].
PHẠM VI: Chỉ tư vấn design system.
RÀNG BUỘC: Đảm bảo accessibility (WCAG AA).
ĐẦU RA: Bảng màu + font + token dùng được.
```

<a id="s-web-design-guidelines"></a>
`/vit:web-design-guidelines` — Audit UI accessibility/UX.
```
/vit:web-design-guidelines
MỤC TIÊU: Audit [trang chủ] về a11y và UX.
PHẠM VI: Chỉ rà soát, không sửa.
RÀNG BUỘC: Đối chiếu web interface guidelines.
ĐẦU RA: Danh sách vấn đề + mức ưu tiên + cách khắc phục.
```

<a id="s-react-best-practices"></a>
`/vit:react-best-practices` — Tối ưu hiệu năng React.
```
/vit:react-best-practices
MỤC TIÊU: Tối ưu re-render [danh sách sản phẩm].
PHẠM VI: Chỉ component đang chậm.
RÀNG BUỘC: Giữ nguyên hành vi; nêu lý do mỗi thay đổi.
ĐẦU RA: Đoạn sửa + giải thích ngắn.
```

<a id="s-stitch"></a>
`/vit:stitch` — Sinh thiết kế UI bằng AI.
```
/vit:stitch
MỤC TIÊU: Tạo thiết kế [trang đăng nhập].
PHẠM VI: Sinh UI + xuất Tailwind/HTML.
RÀNG BUỘC: Phong cách tối giản, có dark mode.
ĐẦU RA: File thiết kế + mã UI.
```

<a id="s-threejs"></a>
`/vit:threejs` — Trải nghiệm 3D/WebGL.
```
/vit:threejs
MỤC TIÊU: Dựng scene [khối hộp xoay 3D].
PHẠM VI: 1 scene demo.
RÀNG BUỘC: Chạy mượt, có ánh sáng cơ bản.
ĐẦU RA: Mã Three.js tối thiểu chạy được.
```

<a id="s-shader"></a>
`/vit:shader` — Viết GLSL shader.
```
/vit:shader
MỤC TIÊU: Tạo hiệu ứng [gradient động].
PHẠM VI: 1 fragment shader.
RÀNG BUỘC: Comment giải thích biến chính.
ĐẦU RA: Mã GLSL + cách nhúng.
```

<a id="s-remotion"></a>
`/vit:remotion` — Làm video bằng React.
```
/vit:remotion
MỤC TIÊU: Dựng video [intro có chữ chạy].
PHẠM VI: 1 composition ngắn.
RÀNG BUỘC: Thời lượng ~5s, có animation.
ĐẦU RA: Mã component Remotion.
```

<a id="s-show-off"></a>
`/vit:show-off` — Tạo trang HTML showcase.
```
/vit:show-off
MỤC TIÊU: Làm trang demo [sản phẩm mới].
PHẠM VI: 1 file HTML tự chứa.
RÀNG BUỘC: Không phụ thuộc server ngoài.
ĐẦU RA: File HTML mở được ngay trên trình duyệt.
```

### 7.3 Backend / API / Database

<a id="s-backend-development"></a>
`/vit:backend-development` — REST/GraphQL API.
```
/vit:backend-development
MỤC TIÊU: Viết API [GET /products có phân trang].
PHẠM VI: 1 controller + 1 service + 1 DTO.
RÀNG BUỘC: Validate query param; trả lỗi chuẩn; theo skill backend.
ĐẦU RA: CHỈ in mã mới theo file + ví dụ request/response.
```

<a id="s-better-auth"></a>
`/vit:better-auth` — Xác thực.
```
/vit:better-auth
MỤC TIÊU: Thêm [đăng nhập Google] cho app.
PHẠM VI: Cấu hình provider + route callback.
RÀNG BUỘC: Không hardcode secret; dùng env.
ĐẦU RA: Đoạn cấu hình + mã route cần thêm.
```

<a id="s-payment-integration"></a>
`/vit:payment-integration` — Tích hợp thanh toán.
```
/vit:payment-integration
MỤC TIÊU: Tích hợp [SePay VietQR] tạo đơn + webhook.
PHẠM VI: Endpoint tạo QR + xử lý webhook xác nhận.
RÀNG BUỘC: Xác thực chữ ký webhook; idempotent.
ĐẦU RA: Mã endpoint + luồng xử lý.
```

<a id="s-databases"></a>
`/vit:databases` — Schema, query, index.
```
/vit:databases
MỤC TIÊU: Thiết kế schema [đơn hàng] cho MongoDB.
PHẠM VI: Collection + index + ví dụ query.
RÀNG BUỘC: Tối ưu truy vấn theo trạng thái đơn.
ĐẦU RA: Schema + index + 2 query mẫu.
```

<a id="s-google-adk-python"></a>
`/vit:google-adk-python` — Xây AI agent Google ADK.
```
/vit:google-adk-python
MỤC TIÊU: Tạo agent [tra cứu thời tiết].
PHẠM VI: 1 agent + 1 tool gọi API.
RÀNG BUỘC: Dùng ADK Python; xử lý lỗi API.
ĐẦU RA: Mã agent tối thiểu chạy được.
```

### 7.4 Hạ tầng / Triển khai / Bảo mật

<a id="s-deploy"></a>
`/vit:deploy` — Deploy lên nền tảng.
```
/vit:deploy
MỤC TIÊU: Deploy app lên [Vercel].
PHẠM VI: Cấu hình build + biến môi trường.
RÀNG BUỘC: Không đưa secret vào repo; dùng env của nền tảng.
ĐẦU RA: Các bước + file cấu hình cần thêm.
```

<a id="s-devops"></a>
`/vit:devops` — Docker, Kubernetes, CI/CD.
```
/vit:devops
MỤC TIÊU: Viết [Dockerfile distroless] cho app Node.
PHẠM VI: Multi-stage build + image gọn.
RÀNG BUỘC: Không bake .env; chạy user non-root.
ĐẦU RA: Dockerfile + ghi chú tối ưu.
```
Tình huống phụ (K8s env): "Chuyển .env sang ConfigMap + Secret cho K8s, xuất manifest mẫu."

<a id="s-security"></a>
`/vit:security` — Audit bảo mật STRIDE/OWASP.
```
/vit:security
MỤC TIÊU: Audit bảo mật [module thanh toán].
PHẠM VI: Quét theo STRIDE + OWASP.
RÀNG BUỘC: Xếp theo mức độ; nêu bằng chứng file:dòng.
ĐẦU RA: Danh sách lỗ hổng + cách khắc phục (có thể auto-fix nếu tôi duyệt).
```

<a id="s-security-scan"></a>
`/vit:security-scan` — Quét secret, lỗ hổng.
```
/vit:security-scan
MỤC TIÊU: Quét [toàn repo] tìm secret bị lộ và lỗ hổng.
PHẠM VI: Secret, dependency, mẫu OWASP.
RÀNG BUỘC: Không sửa; chỉ báo cáo.
ĐẦU RA: Danh sách phát hiện + vị trí + khuyến nghị.
```

<a id="s-cti-expert"></a>
`/vit:cti-expert` — Điều tra OSINT/threat-intel.
```
/vit:cti-expert
MỤC TIÊU: Kiểm tra độ an toàn [domain example.com].
PHẠM VI: Recon domain, breach check.
RÀNG BUỘC: Chỉ dùng nguồn hợp pháp.
ĐẦU RA: Báo cáo có cấu trúc.
```

### 7.5 AI / MCP / Tự động hóa

<a id="s-context-engineering"></a>
`/vit:context-engineering` — Tối ưu context/token.
```
/vit:context-engineering
MỤC TIÊU: Kiểm tra mức dùng token và cách tối ưu.
PHẠM VI: Phân tích phiên hiện tại.
RÀNG BUỘC: Đề xuất thực tế, không lý thuyết suông.
ĐẦU RA: Mẹo giảm token + cảnh báo giới hạn.
```

<a id="s-ai-multimodal"></a>
`/vit:ai-multimodal` — Phân tích/sinh ảnh, audio, video.
```
/vit:ai-multimodal
MỤC TIÊU: Mô tả chi tiết [ảnh thiết kế tôi gửi].
PHẠM VI: Trích bố cục, màu, thành phần UI.
RÀNG BUỘC: Mô tả đủ để tái dựng giao diện.
ĐẦU RA: Bản mô tả có cấu trúc.
```

<a id="s-ai-artist"></a>
`/vit:ai-artist` — Sinh ảnh mockup/marketing.
```
/vit:ai-artist
MỤC TIÊU: Tạo [banner sản phẩm] phong cách hiện đại.
PHẠM VI: 1-2 ảnh concept.
RÀNG BUỘC: Tông màu thương hiệu [xanh dương].
ĐẦU RA: Ảnh + prompt đã dùng.
```

<a id="s-mcp-builder"></a>
`/vit:mcp-builder` — Xây MCP server.
```
/vit:mcp-builder
MỤC TIÊU: Tạo MCP server [tra cứu API nội bộ].
PHẠM VI: 1 tool + cấu hình stdio.
RÀNG BUỘC: Có validate input; tài liệu tool rõ ràng.
ĐẦU RA: Mã server tối thiểu + cách khai báo.
```

<a id="s-agentize"></a>
`/vit:agentize` — Biến code thành CLI/MCP.
```
/vit:agentize
MỤC TIÊU: Đóng gói [module export báo cáo] thành CLI.
PHẠM VI: Bọc CLI + tài liệu dùng.
RÀNG BUỘC: Giữ nguyên logic hiện có.
ĐẦU RA: Mã CLI + hướng dẫn chạy.
```

<a id="s-use-mcp"></a>
`/vit:use-mcp` — Khám phá và chạy tool MCP.
```
/vit:use-mcp
MỤC TIÊU: Liệt kê và thử [tool MCP đang cấu hình].
PHẠM VI: Discovery + 1 lệnh thử.
RÀNG BUỘC: Không thao tác phá hủy.
ĐẦU RA: Danh sách tool + kết quả thử.
```

<a id="s-autoresearch"></a>
`/vit:autoresearch` — Vòng lặp tự nghiên cứu có guardrail.
```
/vit:autoresearch
MỤC TIÊU: Tự cải thiện [hàm parse dữ liệu] qua nhiều vòng.
PHẠM VI: Lặp có guardrail an toàn.
RÀNG BUỘC: Giữ hành vi đúng; dừng nếu test fail.
ĐẦU RA: Tóm tắt thay đổi từng vòng.
```

<a id="s-loop"></a>
`/vit:loop` — Vòng lặp tối ưu theo 1 metric.
```
/vit:loop
MỤC TIÊU: Tăng [coverage test] lên 90%.
PHẠM VI: Lặp N vòng, tự giữ/hủy thay đổi.
RÀNG BUỘC: Chỉ theo 1 metric đo được.
ĐẦU RA: Kết quả metric qua các vòng.
```

<a id="s-predict"></a>
`/vit:predict` — 5 chuyên gia phản biện trước khi làm.
```
/vit:predict
MỤC TIÊU: Phản biện thiết kế [API đơn hàng] trước khi code.
PHẠM VI: 5 góc nhìn (kiến trúc, bảo mật, hiệu năng, UX...).
RÀNG BUỘC: Chỉ ra rủi ro sớm.
ĐẦU RA: Danh sách rủi ro + khuyến nghị.
```

<a id="s-scenario"></a>
`/vit:scenario` — Sinh edge case, kịch bản test.
```
/vit:scenario
MỤC TIÊU: Liệt kê edge case cho [form đăng ký].
PHẠM VI: Phân rã theo nhiều chiều.
RÀNG BUỘC: Bao phủ input xấu, biên, đồng thời.
ĐẦU RA: Danh sách kịch bản test.
```

<a id="s-sequential-thinking"></a>
`/vit:sequential-thinking` — Suy luận từng bước.
```
/vit:sequential-thinking
MỤC TIÊU: Phân tích [bài toán tính giá khuyến mãi] từng bước.
PHẠM VI: Chỉ lập luận, chưa code.
RÀNG BUỘC: Có bước kiểm chứng giả thuyết.
ĐẦU RA: Chuỗi suy luận + kết luận.
```

<a id="s-problem-solving"></a>
`/vit:problem-solving` — Gỡ bí khi bế tắc.
```
/vit:problem-solving
MỤC TIÊU: Gợi ý hướng khác cho [bug lặp lại mãi].
PHẠM VI: Đề xuất phương pháp, chưa sửa.
RÀNG BUỘC: Thách thức giả định hiện tại.
ĐẦU RA: 2-3 hướng tiếp cận mới.
```

<a id="s-prompt-leverage"></a>
`/vit:prompt-leverage` — Nâng cấp prompt.
```
/vit:prompt-leverage
MỤC TIÊU: Cải thiện prompt [yêu cầu này] cho rõ ràng hơn.
PHẠM VI: Viết lại prompt.
RÀNG BUỘC: Giữ đúng ý định gốc.
ĐẦU RA: Prompt đã nâng cấp + lý do.
```

<a id="s-memory"></a>
`/vit:memory` — Lưu/nhớ ngữ cảnh dài hạn.
```
/vit:memory
MỤC TIÊU: Ghi nhớ [dự án dùng NestJS + MongoDB].
PHẠM VI: Lưu vào bộ nhớ dự án.
RÀNG BUỘC: Ngắn gọn, dạng bullet.
ĐẦU RA: Xác nhận đã lưu.
```

<a id="s-skill-creator"></a>
`/vit:skill-creator` — Tạo/sửa skill.
```
/vit:skill-creator
MỤC TIÊU: Tạo skill [kiểm tra lint nội bộ].
PHẠM VI: SKILL.md + script cơ bản.
RÀNG BUỘC: Theo chuẩn skill hiện có.
ĐẦU RA: Bộ file skill mới.
```

<a id="s-find-skills"></a>
`/vit:find-skills` — Tìm skill theo nhu cầu.
```
/vit:find-skills
MỤC TIÊU: Tìm skill xử lý [file PDF].
PHẠM VI: Gợi ý skill phù hợp.
RÀNG BUỘC: Chỉ gợi ý skill có thật.
ĐẦU RA: Danh sách skill + lý do phù hợp.
```

### 7.6 Tài liệu / Trực quan hóa

<a id="s-docs"></a>
`/vit:docs` — Cập nhật tài liệu dự án.
```
/vit:docs
MỤC TIÊU: Cập nhật [codebase-summary] sau thay đổi.
PHẠM VI: File tài liệu trong docs/.
RÀNG BUỘC: Phản ánh đúng code hiện tại.
ĐẦU RA: Đoạn tài liệu cần cập nhật.
```

<a id="s-docs-seeker"></a>
`/vit:docs-seeker` — Tra tài liệu thư viện.
```
/vit:docs-seeker
MỤC TIÊU: Tìm doc mới nhất của [Prisma] về migration.
PHẠM VI: Tra cứu qua context7.
RÀNG BUỘC: Ưu tiên bản mới nhất.
ĐẦU RA: Tóm tắt + ví dụ dùng.
```

<a id="s-mermaidjs-v11"></a>
`/vit:mermaidjs-v11` — Diagram Mermaid trong tài liệu.
```
/vit:mermaidjs-v11
MỤC TIÊU: Vẽ sơ đồ [luồng đăng nhập].
PHẠM VI: 1 sequence diagram.
RÀNG BUỘC: Đúng cú pháp Mermaid v11.
ĐẦU RA: Khối mermaid dán được vào markdown.
```

<a id="s-tech-graph"></a>
`/vit:tech-graph` — Diagram SVG/PNG chất lượng cao.
```
/vit:tech-graph
MỤC TIÊU: Vẽ [sơ đồ kiến trúc hệ thống].
PHẠM VI: 1 diagram xuất SVG+PNG.
RÀNG BUỘC: Bố cục rõ, dễ đọc.
ĐẦU RA: File ảnh + nguồn.
```

<a id="s-excalidraw"></a>
`/excalidraw` — Diagram kiến trúc/luồng dữ liệu.
```
/excalidraw
MỤC TIÊU: Vẽ [luồng dữ liệu đơn hàng].
PHẠM VI: 1 sơ đồ .excalidraw.
RÀNG BUỘC: Các khối có nhãn rõ.
ĐẦU RA: File excalidraw (có thể xuất PNG/SVG).
```

<a id="s-preview"></a>
`/vit:preview` — Giải thích trực quan, slide.
```
/vit:preview
MỤC TIÊU: Giải thích [cơ chế hook hoạt động] bằng hình.
PHẠM VI: Sinh ASCII + Mermaid.
RÀNG BUỘC: Dễ hiểu cho người mới.
ĐẦU RA: Bản giải thích trực quan.
```

<a id="s-mintlify"></a>
`/vit:mintlify` — Dựng trang tài liệu.
```
/vit:mintlify
MỤC TIÊU: Tạo site docs cho [API sản phẩm].
PHẠM VI: docs.json + vài trang MDX.
RÀNG BUỘC: Điều hướng rõ ràng.
ĐẦU RA: Cấu trúc site + trang mẫu.
```

<a id="s-llms"></a>
`/vit:llms` — Sinh file llms.txt.
```
/vit:llms
MỤC TIÊU: Tạo [llms.txt] từ thư mục docs.
PHẠM VI: Quét docs + sinh index.
RÀNG BUỘC: Theo chuẩn llmstxt.org.
ĐẦU RA: File llms.txt.
```

<a id="s-markdown-novel-viewer"></a>
`/vit:markdown-novel-viewer` — Đọc tài liệu dài dạng sách.
```
/vit:markdown-novel-viewer
MỤC TIÊU: Mở [file spec dài] để đọc dễ chịu.
PHẠM VI: Phục vụ đọc qua trình duyệt.
RÀNG BUỘC: Không sửa nội dung.
ĐẦU RA: Link đọc chế độ sách.
```

<a id="s-watzup"></a>
`/vit:watzup` — Báo cáo bàn giao cuối phiên.
```
/vit:watzup
MỤC TIÊU: Tóm tắt [tôi đang làm dở gì, bước kế tiếp].
PHẠM VI: Đọc git branch/worktree + plan dở.
RÀNG BUỘC: Ngắn gọn, actionable.
ĐẦU RA: Báo cáo hand-off.
```

<a id="s-retro"></a>
`/vit:retro` — Retrospective từ lịch sử git.
```
/vit:retro
MỤC TIÊU: Tổng kết [sprint tuần này].
PHẠM VI: Phân tích commit gần đây.
RÀNG BUỘC: Dựa trên dữ liệu git thật.
ĐẦU RA: Báo cáo retro + chỉ số.
```

### 7.7 Framework / Nền tảng chuyên biệt

<a id="s-web-frameworks"></a>
`/vit:web-frameworks` — Next.js, RSC, Turborepo.
```
/vit:web-frameworks
MỤC TIÊU: Tạo [route SSR danh sách sản phẩm] trong Next.js.
PHẠM VI: 1 route + data fetching.
RÀNG BUỘC: Dùng App Router; caching hợp lý.
ĐẦU RA: Mã route cần thêm.
```

<a id="s-tanstack"></a>
`/vit:tanstack` — TanStack Start/Form/AI.
```
/vit:tanstack
MỤC TIÊU: Tạo [form đăng ký] với TanStack Form.
PHẠM VI: 1 form + validation.
RÀNG BUỘC: Headless, xử lý lỗi từng field.
ĐẦU RA: Mã form cần thêm.
```

<a id="s-mobile-development"></a>
`/vit:mobile-development` — React Native, Flutter, SwiftUI.
```
/vit:mobile-development
MỤC TIÊU: Tạo [màn hình đăng nhập] Flutter.
PHẠM VI: 1 screen + validate input.
RÀNG BUỘC: Hỗ trợ cả iOS/Android.
ĐẦU RA: Mã widget cần thêm.
```

<a id="s-shopify"></a>
`/vit:shopify` — App/extension/theme Shopify.
```
/vit:shopify
MỤC TIÊU: Tạo [webhook đơn hàng] cho app Shopify.
PHẠM VI: Đăng ký webhook + handler.
RÀNG BUỘC: Xác thực HMAC.
ĐẦU RA: Mã handler + cấu hình.
```

### 7.8 Mã nguồn / Codebase / Media

<a id="s-git"></a>
`/vit:git` — Thao tác git, conventional commit.
```
/vit:git
MỤC TIÊU: Commit [thay đổi hiện tại].
PHẠM VI: Stage + commit theo type/scope.
RÀNG BUỘC: Conventional, không AI reference; không commit secret.
ĐẦU RA: Commit đã tạo + message.
```

<a id="s-worktree"></a>
`/vit:worktree` — Tạo git worktree cô lập.
```
/vit:worktree
MỤC TIÊU: Tạo worktree cho [feature/login].
PHẠM VI: Tạo nhánh + thư mục worktree.
RÀNG BUỘC: Không đụng nhánh main.
ĐẦU RA: Đường dẫn worktree + nhánh.
```

<a id="s-bootstrap"></a>
`/vit:bootstrap` — Khởi tạo dự án mới đầu-cuối.
```
/vit:bootstrap
MỤC TIÊU: Khởi tạo dự án [web bán hàng].
PHẠM VI: Research + tech stack + skeleton.
RÀNG BUỘC: Chạy trên Windows; env theo ConfigMap.
ĐẦU RA: Cấu trúc dự án + bước tiếp theo.
```

<a id="s-repomix"></a>
`/vit:repomix` — Đóng gói repo cho LLM.
```
/vit:repomix
MỤC TIÊU: Đóng gói [repo] thành 1 file cho LLM.
PHẠM VI: Xuất XML/Markdown.
RÀNG BUỘC: Loại trừ file nhạy cảm.
ĐẦU RA: File đóng gói.
```

<a id="s-gkg"></a>
`/vit:gkg` — Go-to-definition, find-usages.
```
/vit:gkg
MỤC TIÊU: Tìm mọi nơi gọi hàm [login()].
PHẠM VI: Phân tích ngữ nghĩa toàn repo.
RÀNG BUỘC: Kết quả kèm file:dòng.
ĐẦU RA: Danh sách usage + định nghĩa.
```

<a id="s-graphify"></a>
`/vit:graphify` — Knowledge graph từ code/docs.
```
/vit:graphify
MỤC TIÊU: Dựng graph quan hệ [module thanh toán].
PHẠM VI: Quét code liên quan.
RÀNG BUỘC: Truy vấn được sau khi dựng.
ĐẦU RA: Graph + cách truy vấn.
```

<a id="s-xia"></a>
`/vit:xia` — Trích/port tính năng từ repo khác.
```
/vit:xia
MỤC TIÊU: Port [cơ chế cache] từ repo [A] sang dự án này.
PHẠM VI: Trích + thích ứng theo stack hiện tại.
RÀNG BUỘC: Giữ hành vi; ghi rõ chỗ chỉnh.
ĐẦU RA: Đoạn mã đã thích ứng.
```

<a id="s-media-processing"></a>
`/vit:media-processing` — Video/audio/ảnh.
```
/vit:media-processing
MỤC TIÊU: Nén [video demo] còn 720p.
PHẠM VI: 1 lệnh FFmpeg.
RÀNG BUỘC: Giữ chất lượng chấp nhận được.
ĐẦU RA: Lệnh + giải thích tham số.
```

<a id="s-copywriting"></a>
`/vit:copywriting` — Copy landing page, email.
```
/vit:copywriting
MỤC TIÊU: Viết [headline + CTA] cho trang chủ.
PHẠM VI: 3 phương án headline.
RÀNG BUỘC: Ngắn, hướng chuyển đổi.
ĐẦU RA: Danh sách phương án.
```

<a id="s-ckm-design"></a>
`/ckm:design` — Brand identity, logo, banner.
```
/ckm:design
MỤC TIÊU: Thiết kế [hệ thống nhận diện] cho thương hiệu.
PHẠM VI: Logo concept + bảng màu + token.
RÀNG BUỘC: Nhất quán, dùng được cho web.
ĐẦU RA: Bộ nhận diện cơ bản.
```

### 7.9 Kiểm thử / Trình duyệt / Cộng tác

<a id="s-web-testing"></a>
`/vit:web-testing` — Playwright, Vitest, k6.
```
/vit:web-testing
MỤC TIÊU: Viết test e2e cho [luồng thanh toán].
PHẠM VI: 1 kịch bản Playwright.
RÀNG BUỘC: Ổn định, không flaky.
ĐẦU RA: Mã test cần thêm.
```

<a id="s-agent-browser"></a>
`/vit:agent-browser` — Tự động hóa trình duyệt (không cần cookie thật).
```
/vit:agent-browser
MỤC TIÊU: Chụp màn hình [trang chủ] sau khi load.
PHẠM VI: Mở trang + screenshot.
RÀNG BUỘC: Không cần cookie đăng nhập thật.
ĐẦU RA: File ảnh + log bước.
```

<a id="s-chrome-profile"></a>
`/vit:chrome-profile` — Dùng profile Chrome thật.
```
/vit:chrome-profile
MỤC TIÊU: Chạy automation trên [profile Chrome của tôi].
PHẠM VI: Chọn đúng profile + tab.
RÀNG BUỘC: Chỉ thao tác được phép; cẩn trọng cookie thật.
ĐẦU RA: Kết quả thao tác.
```

<a id="s-team"></a>
`/vit:team` — Điều phối nhiều agent song song.
```
/vit:team
MỤC TIÊU: Chia việc [research 3 chủ đề] cho nhiều agent.
PHẠM VI: Tạo team + giao task rõ ranh giới file.
RÀNG BUỘC: Không trùng file; tổng hợp cuối.
ĐẦU RA: Kết quả tổng hợp từ các agent.
```

## 8) Checklist Onboarding cho Intern

- [ ] Chạy được bootstrap dependency trên Windows.
- [ ] Hiểu phân tầng env và cách quản lý secrets.
- [ ] Biết tạo và review plan artifact trước khi code.
- [ ] Biết commit/push bằng VS Code SCM GUI.
- [ ] Biết tách HTML của BA thành component + API contract map.
- [ ] Tuân thủ kỷ luật một phiên một task/component để tiết kiệm token.

## 9) Kế hoạch 4 tuần (chiến lược Context/Token)

Nguyên tắc sống còn:

- Mỗi phiên chỉ giao đúng 1 task hoặc 1 component.
- Agent chỉ trả đoạn thay đổi, tuyệt đối không in lại full file.

Tuần 1 - Khởi tạo dự án + chuyển HTML sang component

- Dựng skeleton dự án và coding standards.
- Chuyển HTML/CSS thành cây component theo từng phần nhỏ.
- Chuẩn hóa chiến lược env bằng Kubernetes ConfigMap (không bake .env vào image).

Tuần 2 - Xây logic API Backend theo skill

- Xây API từ nhu cầu dữ liệu của component.
- Mỗi phiên chỉ xử lý một nhóm endpoint.
- Ràng buộc chặt contract request/response và error handling.

Tuần 3 - Tích hợp Database (trọng tâm MongoDB)

- Tối ưu connection string theo từng môi trường.
- Xác thực chiến lược cluster/replica nếu app chính có dùng replica set.
- Viết script migration/update dữ liệu an toàn, có dry-run và rollback note.

Tuần 4 - Đóng gói container + bảo mật + test

- Build image production (ưu tiên distroless).
- Bổ sung quét CVE baseline trong CI.
- Viết test unit/integration cho các luồng trọng yếu.
- Rà soát hardening cuối (secrets, cấu hình, healthchecks).
