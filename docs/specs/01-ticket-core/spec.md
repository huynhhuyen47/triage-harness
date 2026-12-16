## 1.Mục tiêu và Phạm vi (v1)
-Hệ thống xây dựng backend xử lí ticket chưa làm Web UI và kênh chat thật

## 2 . Phân quyền RBAC
requester được đưa ra yêu cầu, xem trạng thái requester chỉ được xem & bình luận trên ticket do chính mình tạo, không được đổi trạng thái xử lý; chỉ được xác nhận CLOSED hoặc trả về IN_PROGRESS trên ticket của chính mình khi ở trạng thái RESOLVED.
support_agent:nhận & xử lý ticket, chuyển trạng thái tới RESOLVED,cấm tự CLOSED, cấm duyệt action nhạy cảm của AI, cấm sửa SLA/KB
team_lead (điều phối + duyệt các action nhạy cảm do AI đề xuất) 
admin (quản trị user/team + cấu hình SLA + quản trị tài liệu Knowledge Base cho AI tra cứu).

## 3.Input & Output khi tạo
dữ liệu bắt buộc gửi lên gồm những trường  (title, description, ticket_type, category, priority)
title: chuỗi dài tối thiểu 5 – tối đa 200 ký tự
description: chuỗi bắt buộc, không rỗng.
ticket_type: chỉ nhận giá trị incident | service_request

category: chuỗi phân loại (vd: network, account, software, hardware, other).

priority: chỉ nhận P0 | P1 | P2 | P3.

Idempotency-Key: tùy chọn ở REST thường, bắt buộc khi gửi qua Webhook.
 và hệ thống trả về những trường  (id, status mặc định là open khi mới tạo, sla_due_at, created_at).

## 4. Vòng đời Ticket & Quyền chuyển trạng thái — 5 trạng thái 
(OPEN, TRIAGED, IN_PROGRESS, RESOLVED, CLOSED): chặn support_agent tự đóng bừa, đồng thời cho requester (chủ ticket) trả ngược RESOLVED → IN_PROGRESS nếu lỗi chưa hết.
| Từ trạng thái | Sang trạng thái | Vai trò được phép |
|---|---|---|
| OPEN | TRIAGED | support_agent, team_lead, admin |
| TRIAGED | IN_PROGRESS | support_agent, team_lead |
| IN_PROGRESS | RESOLVED | support_agent, team_lead |
| RESOLVED | CLOSED | requester (chủ ticket), team_lead, admin |
| RESOLVED | IN_PROGRESS | requester (chủ ticket), team_lead |
Mọi chuyển trạng thái không nằm trong bảng đều bị từ chối.
Ticket đã CLOSED là bất biến; nếu sự cố tái diễn, requester tạo ticket mới (ticket cũ giữ lại để thống kê và tra cứu cách giải quyết cũ).
## 5. Quy tắc SLA 
Resolution SLA (hạn xử lý xong)
 P0  1h
P1 4h
P2 24h
P3 72h. 
sla_due_at = created_at + sla_duration, điều kiện bị tính quá hạn (breached): khi thời điểm hiện tại vượt quá sla_due_at mà trạng thái vẫn chưa phải RESOLVED hoặc CLOSED.

## 6. Edge Cases & Xử lý lỗi (tối thiểu 5 tình huống)  
EC-1 (Gửi trùng Idempotency-Key): trả về đúng ticket đã tạo trước đó, không tạo bản ghi thứ 2, không báo lỗi.
EC-2: Khi bất kỳ vai trò nào cố đổi trạng thái của ticket đã CLOSED → hệ thống từ chối, ném InvalidStateTransitionError (HTTP 409 Conflict).
EC-3 (requester cố xem hoặc sửa ticket của requester khác), → hệ thống từ chối, ném PermissionDeniedError (HTTP 403 Forbidden).
EC-4 (Chuyển nhảy cóc trạng thái không nằm trong bảng, vd OPEN → CLOSED), → hệ thống từ chối, ném InvalidStateTransitionError (HTTP 409 Conflict).
EC-5 (support_agent cố tự chuyển RESOLVED → CLOSED), → hệ thống từ chối, ném PermissionDeniedError (HTTP 403 Forbidden).
EC-6 (Tạo ticket thiếu trường bắt buộc, title < 5 ký tự hoặc priority không thuộc P0–P3), hệ thống chặn dữ liệu bằng ValidationError (HTTP 422 Unprocessable Entity).