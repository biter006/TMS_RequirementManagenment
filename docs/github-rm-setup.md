# TMS GitHub RM: dữ liệu khởi tạo

Các form nằm trong `.github/ISSUE_TEMPLATE`. Dùng bốn loại `NEED`, `FEAT`, `UC`, `BUG`; ba loại đầu tạo traceability từ nhu cầu đến epic và use case. Issue Forms gắn nhãn ban đầu, workflow gắn `needs-analysis` cho issue mới trừ bug.

## Bộ nhãn

Tạo các nhãn dưới đây trước khi dùng template; màu chỉ để dễ quét board.

| Nhóm | Nhãn |
|---|---|
| Loại yêu cầu | `type:need`, `type:feat`, `type:uc`, `type:bug` |
| NEED | `NEED` |
| Ưu tiên | `priority:P0`, `priority:P1`, `priority:P2`, `priority:P3` |
| Trạng thái | `status:blocked`, `status:ready`, `status:in-progress`, `status:review`, `status:done` |
| FURPS+ | `FURPS:Functionality`, `FURPS:Usability`, `FURPS:Reliability`, `FURPS:Performance`, `FURPS:Supportability`, `FURPS+:Design`, `FURPS+:Implementation`, `FURPS+:Interface`, `FURPS+:Physical` |
| Hỗ trợ quy trình | `use-case`, `needs-analysis`, `bug`, `traceability:missing-feat` |

## Milestones

Tạo ba milestone theo phase; ngày hạn do nhóm dự án quyết định.

1. `Phase 1 — Nền tảng & cấu hình TMS`
2. `Phase 2 — Lập kế hoạch & thực thi vận tải`
3. `Phase 3 — Theo dõi, đối soát & báo cáo`

## Tám issue khởi tạo

Tạo NEED và FEAT trước, sau đó UC. Gắn nhãn loại tương ứng, một nhãn ưu tiên, phase milestone, và nhãn FURPS+ phù hợp. Nội dung trong ngoặc vuông cần được thay bằng số issue GitHub vừa cấp.

### NEED

1. **[NEED] Điều phối viên cần lập kế hoạch vận tải tập trung** — Bên liên quan: Điều phối viên. Nhu cầu: Khi nhận đơn giao hàng, điều phối viên cần gom và phân công chuyến trên một màn hình để giảm thao tác thủ công. Kết quả: 100% chuyến được lưu vết trong hệ thống.
2. **[NEED] Quản lý cần theo dõi trạng thái giao hàng** — Bên liên quan: Quản lý vận tải. Nhu cầu: Khi chuyến đang chạy, quản lý cần biết trạng thái và ngoại lệ để chủ động xử lý. Kết quả: trạng thái chuyến được cập nhật và tra cứu theo thời gian thực.

### FEAT

3. **[FEAT] Lập kế hoạch và phân công chuyến** — NEED: #1. Tạo chuyến từ đơn giao hàng, gán xe/tài xế, kiểm tra khả năng đáp ứng. UC con: UC-01 và UC-02.
4. **[FEAT] Theo dõi chuyến vận tải** — NEED: #2. Xem danh sách chuyến và cập nhật tiến độ/ngoại lệ. UC con: UC-03.
5. **[FEAT] Quản lý hồ sơ vận tải** — NEED: #1. Tra cứu thông tin xe và tài xế đủ điều kiện trước khi phân công. (Epic nền tảng; có thể mở rộng UC sau.)

### UC

6. **[UC-01] Tạo chuyến từ các đơn giao hàng** — FEAT cha: #3. Tác nhân: Điều phối viên. Tiền điều kiện: đơn hàng đã được duyệt. Luồng: chọn đơn → tạo chuyến → xác nhận. Ngoại lệ: đơn đã thuộc chuyến khác thì báo lỗi. Tiêu chí: không thể gán trùng đơn.
7. **[UC-02] Gán xe và tài xế cho chuyến** — FEAT cha: #3. Tác nhân: Điều phối viên. Tiền điều kiện: chuyến ở trạng thái nháp. Luồng: chọn xe/tài xế → hệ thống kiểm tra khả năng đáp ứng → lưu. Ngoại lệ: xe bảo trì hoặc tài xế hết ca thì từ chối. Tiêu chí: chỉ lưu phân công hợp lệ.
8. **[UC-03] Cập nhật trạng thái chuyến** — FEAT cha: #4. Tác nhân: Tài xế. Tiền điều kiện: chuyến đã khởi hành. Luồng: chọn trạng thái → nhập ghi chú/vị trí → gửi cập nhật. Ngoại lệ: mất kết nối thì cho phép gửi lại. Tiêu chí: quản lý nhìn thấy trạng thái mới và thời điểm cập nhật.

Sau khi GitHub cấp số issue thật, sửa các `#n` trong FEAT/UC thành số đó. Trong từng FEAT, dùng task list có liên kết, ví dụ `- [ ] #27 — Tạo chuyến`. Trong từng UC ghi `FEAT cha: #24` hoặc `Part of #24`.

## Project Kanban và automation

Tạo một GitHub Project kiểu Board, thêm Status với sáu lựa chọn theo thứ tự: `Backlog`, `Analysis`, `Ready`, `In Progress`, `Review`, `Done`. Thêm cả tám issue đã tạo vào project. Trong **Workflows**:

1. **Auto-add to project**: chọn repo `tms-requirements`, filter `is:issue label:use-case`. Automation chỉ thêm item mới hoặc được cập nhật thỏa bộ lọc; vì thế thêm thủ công cả tám issue hiện có.
2. Bật **Item closed** để chuyển Status sang `Done`.
3. Chụp ảnh board sau khi gán trạng thái, rồi ghi số issue từng cột và lý do mọi issue ở `Blocked`.

`Ready` có nghĩa là tiêu chí chấp nhận rõ, liên kết NEED/FEAT đầy đủ, phụ thuộc đã xử lý, và team đã xác nhận có thể bắt đầu phát triển. `Blocked` nên là Status riêng hoặc thể hiện bằng `status:blocked` cùng lý do/phụ thuộc cụ thể.

## Câu trả lời tự kiểm tra

1. Không có board GitHub thật trong workspace này nên không thể báo số issue theo cột hoặc issue bị blocked hay cung cấp ảnh. Sau khi tạo board, đếm theo Status; issue bị blocked là các item có `status:blocked` hoặc phụ thuộc chưa đáp ứng và phải ghi rõ blocker. Dùng tiêu chí `Ready` ở trên để biết issue sẵn sàng cho developer.
2. Issue Template chuẩn hóa thông tin đầu vào và nhắc người tạo điền trường bắt buộc tại thời điểm mở issue. GitHub Actions kiểm tra/nhắc lại bằng quy tắc tự động sau khi issue được tạo hoặc theo lịch. Template không xác minh được liên kết thật và dễ bị bỏ qua trong một số luồng; Action không thể thay thế việc xác định ý nghĩa nghiệp vụ hay hội thoại làm rõ. Nên dùng cả hai.
3. Template UC yêu cầu trường FEAT cha và gắn `type:uc`, `use-case`; Auto-add đưa UC vào project nếu có nhãn `use-case`, nhưng không tự phát hiện thiếu FEAT hoặc tự cấp nhãn bị quên. Workflow `Check Traceability` rà issue UC mở hàng tuần (và khi mở/sửa/đổi nhãn), thêm `traceability:missing-feat` và comment nhắc. Người review triage kiểm tra nhãn loại, FEAT cha và board; issue mới thiếu nhãn `type:uc` vẫn có thể lọt qua phân loại tự động, nên quy trình thủ công cần rà issue mới.
4. Workflow hoàn chỉnh nằm tại `.github/workflows/label-new-issues.yml`: sự kiện `issues: opened`, bỏ qua `bug`/`type:bug`, còn lại thêm `needs-analysis`. Label `needs-analysis` phải được tạo trước trong repo.
5. Với 12 người/80 UC, GitHub Issues & Projects có thể dùng được nếu quy trình còn đơn giản. Hạn chế dễ thấy: truy vấn và báo cáo phân tích yêu cầu hạn chế; quan hệ phân cấp/traceability dựa trên nội dung và quy ước; trường tùy chỉnh, view và automation không thay thế workflow RM chuyên biệt; thay đổi hàng loạt và quản lý baseline/versioning khó; chất lượng dữ liệu phụ thuộc kỷ luật nhóm. Khắc phục bằng naming/label schema, issue forms, validation Actions, project fields/views, quy trình review và báo cáo định kỳ; nếu cần baseline, dependency, impact analysis, workflow phê duyệt hoặc báo cáo truy vết sâu, chuyển Jira/ADO hoặc liên kết GitHub với công cụ RM chuyên dụng.

## Chú ý về kiểm tra truy vết

Workflow `Check Traceability` gắn cờ UC mở thiếu tham chiếu tới một FEAT. Sau khi xác nhận hợp lệ, gỡ nhãn `traceability:missing-feat`. Workflow dùng `GITHUB_TOKEN` với quyền issue write; giữ quyền tối thiểu này nếu chỉnh sửa.
