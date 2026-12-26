# Vòng đời ticket

Mỗi mũi tên giữa hai trạng thái ghi các vai trò được phép thực hiện thao tác đó. Nếu có tên `requester`, người gửi chỉ được thao tác trên ticket do chính mình tạo.

```mermaid
stateDiagram-v2
    [*] --> OPEN
    OPEN --> TRIAGED : support_agent, team_lead, admin
    TRIAGED --> IN_PROGRESS : support_agent, team_lead
    IN_PROGRESS --> RESOLVED : support_agent, team_lead
    RESOLVED --> IN_PROGRESS : requester (chủ ticket), team_lead
    RESOLVED --> CLOSED : requester (chủ ticket), team_lead, admin
    CLOSED --> [*]
```

Từ `RESOLVED`, ticket có thể quay lại `IN_PROGRESS` nếu sự cố vẫn còn. Khi ticket đã ở `CLOSED`, người gửi phải tạo ticket mới nếu sự cố tái diễn.

Quyền chuyển trạng thái được quy định tại [mục 4 của đặc tả Ticket Core](docs/specs/01-ticket-core/spec.md#4-vòng-đời-ticket--quyền-chuyển-trạng-thái--5-trạng-thái).
