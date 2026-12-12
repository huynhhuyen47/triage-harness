# Tiến độ học tập & xây dựng — Enterprise Support / Incident Triage Harness (v1)

- **Ngày khởi tạo:** `2026-12-08`
- **Trạng thái hiện tại:** `Mốc 0 — Đã xong Bài 2, đang vào Bài 3 (Git & GitHub chuẩn)`
- **Nguyên tắc tiến độ:** Học theo **độ hiểu thật (Mastery-based)**, trung bình `1–2 giờ/buổi`. **Không ép cứng deadline theo tuần** — số buổi bên dưới chỉ là ước lượng tham khảo; ngày hoàn thành có thể dài ra tùy lịch học/thi, chỉ đánh dấu `[x]` khi tự làm được và vượt qua phần hỏi ngược.
- **Quy tắc kèm cặp:** Xem `AGENTS.md` (Mentor nghiêm khắc · Đào sâu bản chất từ gốc · Hỏi ngược phỏng vấn + 1 bug cuối mỗi bài).

## Bước tiếp theo ngay bây giờ (Next Step)
1. Thực hành **Mốc 0 — Bài 3:** Git workflow chuẩn (`git init`, `.gitignore`, `.env.example`, dọn file nháp, push lên GitHub `triage-harness`, tách branch `feat/...`, mở & merge Pull Request đầu tiên).

---

## Kiểm tra môi trường máy
- [x] `Python 3.12+` (`Python 3.12.8`)
- [x] `Git` (`2.56.1`, đã cấu hình `user.name` & `user.email`)
- [ ] `Docker Desktop` (chưa cài — cần từ Mốc 4; kiểm tra sớm xem máy bật được WSL2 không)
- [x] Editor / IDE (`VS Code` + Python extension, đã trỏ `.venv`)
- [ ] GitHub repo remote (`triage-harness`)

---

## Lộ trình theo Mốc năng lực (v1 — Backend Core)

> **Phạm vi đẩy sang v2 (kỳ sau — môn Lập trình Web & Nhập môn TTNT):** Giao diện Web Dashboard cho Support Agent/Admin, tích hợp kênh thật (Slack/Email/Zalo), nâng cấp retrieval/ranking & evaluation nâng cao.

### Mốc 0: Môi trường, Python nền cho Backend & Git chuẩn
- *Ước lượng tham khảo:* `4–6 buổi` · *Ngày bắt đầu:* `2026-12-08` · *Ngày xong:* `—`
- [x] Hiểu bản chất `venv` / `pip` (liên hệ process & `PATH` trong HĐH) và tạo môi trường ảo chạy được script đầu tiên *(xong `2026-12-08`)*
- [x] Nắm Python nền cho backend: `type hints`, `Enum`, `dataclass` / `Pydantic v2`, `Protocol` (liên hệ OOD), `Exception` *(xong `2026-12-12`)*
- [ ] Git workflow chuẩn: `git init`, `.gitignore`, `.env.example`, tách branch `feat/...`, mở & merge Pull Request đầu tiên trên GitHub

### Mốc 1: Spec-Driven Development (viết tay — hiểu gốc rễ)
- *Ước lượng tham khảo:* `4–6 buổi` · *Ngày bắt đầu:* `—` · *Ngày xong:* `—`
- [ ] Chốt `docs/specs/01-ticket-core/spec.md` bằng lời của mình: 4 role (`requester`, `support_agent`, `team_lead`, `admin`), vòng đời ticket, SLA, ít nhất `4–5 edge cases`
- [ ] Vẽ **State Diagram** vòng đời ticket & quyền chuyển trạng thái (Mermaid)
- [ ] Vẽ **ERD** các bảng lõi: `users`, `teams`, `tickets`, `ticket_comments`, `kb_articles`, `audit_logs`, `triage_runs` (Mermaid)
- [ ] Chốt `plan.md` (API contract + Architecture Diagram + 1–2 Sequence Diagram cho luồng webhook & duyệt AI) và `tasks.md`

### Mốc 2: Logic lõi (Domain/Service) & Unit Test (`pytest`)
- *Ước lượng tham khảo:* `5–7 buổi` · *Ngày bắt đầu:* `—` · *Ngày xong:* `—`
- [ ] Hiểu bản chất Dependency Injection, `Interface/Protocol` và Mock/Fake (vì sao tách DB khỏi logic nghiệp vụ)
- [ ] Tự code `TicketService` thuần Python (tạo ticket, chống trùng theo idempotency key, kiểm tra RBAC khi chuyển trạng thái, tính hạn SLA, ghi audit event)
- [ ] Viết `15–20` unit test bằng `pytest` (`Arrange–Act–Assert`, `parametrize`), mỗi rule trong `spec.md` ↔ ít nhất 1 test
- [ ] Thực hành *Break-it test*: cố tình sửa sai 1 rule chuyển trạng thái và xác nhận `pytest` bắt được lỗi

### Mốc 3: FastAPI + PostgreSQL + RBAC + Webhook Idempotency
- *Ước lượng tham khảo:* `7–10 buổi` · *Ngày bắt đầu:* `—` · *Ngày xong:* `—`
- [ ] Hiểu bản chất HTTP request lifecycle, ASGI, serialization (`Pydantic`), HTTP status codes (liên hệ Mạng máy tính)
- [ ] Kết nối PostgreSQL qua `SQLAlchemy 2.0` + migration (`Alembic`) + ràng buộc unique/transaction (liên hệ CSDL)
- [ ] Dựng REST API: Auth JWT + phân quyền RBAC, CRUD Knowledge Base, **Mock Webhook Intake có `Idempotency-Key`**, luồng xử lý ticket & Audit Log bất biến
- [ ] Viết API integration tests (`TestClient`) cho happy path, sai quyền (`403`), gửi trùng webhook (idempotent), dữ liệu lỗi (`422`)

### Mốc 4: Docker cơ bản
- *Ước lượng tham khảo:* `3–4 buổi` · *Ngày bắt đầu:* `—` · *Ngày xong:* `—`
- [ ] Hiểu bản chất Container vs VM (`namespace`, `cgroup` — liên hệ HĐH), `Image`, `Volume`, `Network`, `.env`
- [ ] Tự viết `Dockerfile` cho FastAPI backend
- [ ] Tự viết `docker-compose.yml` chạy đồng thời `api` + `postgres` bằng `1` lệnh `docker compose up --build`
- [ ] Thực hành *Break-it test*: dừng container DB, đọc log container và kiểm tra API trả lỗi có kiểm soát

### Mốc 5: GitHub Workflows (CI) + SDD với công cụ
- *Ước lượng tham khảo:* `3–5 buổi` · *Ngày bắt đầu:* `—` · *Ngày xong:* `—`
- [ ] Hiểu bản chất CI pipeline & runner (vì sao CI là lớp "harness" cơ bản nhất ở mức repo)
- [ ] Tự viết `.github/workflows/ci.yml`: tự chạy `ruff` (lint/format) + `pytest` mỗi khi mở PR / push lên `main`
- [ ] Thực hành *Break-it test*: mở 1 PR chứa lỗi test/lint để thấy CI báo đỏ chặn merge, sau đó sửa xanh rồi merge
- [ ] Áp dụng `OpenSpec` (hoặc `github/spec-kit`) để thêm 1 feature mới (vd: *SLA breach escalation* hoặc *lọc/tìm kiếm ticket nâng cao*)

### Mốc 6: Async Job + AI Triage Harness + Eval Suite + Đánh bóng CV
- *Ước lượng tham khảo:* `6–10 buổi` · *Ngày bắt đầu:* `—` · *Ngày xong:* `—`
- [ ] Hiểu bản chất xử lý bất đồng bộ (vì sao gọi LLM 2–10s không nên block HTTP request tạo ticket — liên hệ HĐH & Mạng)
- [ ] Hiểu bản chất Agent Harness: vòng lặp tool-calling, structured output, tool permission (read-only vs approval), timeout/retry/fallback
- [ ] Dựng luồng **AI Triage**: nhận ticket → chạy job gọi tool tra Knowledge Base (PostgreSQL full-text / `pgvector` cơ bản) + lịch sử user → trả JSON (`P0–P3`, team, câu trả lời nháp **có citation**, action đề xuất chờ `support_agent`/`team_lead` duyệt)
- [ ] Xây bộ **Eval tự động (`15–20` test case)**: đo tỷ lệ phân loại đúng, phát hiện citation bịa, kiểm tra guardrail prompt injection (liên hệ XSTK)
- [ ] Hoàn thiện `README.md` (bài toán, kiến trúc, cách chạy 1 lệnh, kết quả eval, badge CI xanh) + tập thuyết trình bảo vệ repo `5` phút

---

## Ôn song song: CTDL & Giải thuật (vá điểm 7.4 — không ép cứng lịch)
> Duy trì đều `3–5 bài/tuần` mức Easy → Medium bằng Python, tập trung hiểu cấu trúc & phân tích Big-O.

- [ ] Độ phức tạp thời gian / không gian (Big-O)
- [ ] Array / String / HashMap (`dict`, `set`)
- [ ] Two Pointers / Sliding Window
- [ ] Stack / Queue / Heap (`collections.deque`, `heapq`)
- [ ] Linked List / Recursion
- [ ] Tree / BST (DFS: preorder, inorder, postorder; BFS)
- [ ] Graph (BFS, DFS, Topological Sort, Shortest Path cơ bản)

---

## Nhật ký học tập (3 dòng / buổi)

| Ngày | Mốc / Bài | Hôm nay làm gì? | Tại sao chọn cách này? | Lỗi gặp & cách sửa |
|---|---|---|---|---|
| `2026-12-08` | Khởi tạo | Chốt đổi đề tài sang **Enterprise Support / Incident Triage Harness**, cập nhật `AGENTS.md` & `docs/PROGRESS.md` theo mốc năng lực linh hoạt | Đề tài sát doanh nghiệp hơn, AI giải quyết đúng dữ liệu phi cấu trúc (ticket/KB), không ép deadline giả để đảm bảo hiểu bản chất 100% | — |
| `2026-12-08` | Mốc 0 — Bài 1 | Kiểm tra môi trường (`Python 3.12.8` đạt; `git`/`docker` chưa có trong `PATH`), tạo `.venv`, so sánh `$env:PATH` giữa 2 process PowerShell, cài `pydantic 2.14.4` bằng `python -m pip`, tự viết & chạy `check_env.py` với 3 phép thử cô lập và qua Mastery Gate | Cô lập `site-packages` tránh xung đột phiên bản giữa các dự án; nắm gốc `PATH`/`pyvenv.cfg` để tự debug lỗi `ModuleNotFoundError` và làm nền cho Docker/CI | Nhầm gói nằm ở `.venv\Scripts` thay vì `.venv\Lib\site-packages` (tự kiểm chứng qua `pydantic.__file__`); nhầm `pip install` luôn cài vào `.venv` (chuyển sang `python -m pip install`); ghi nhận cần cài Git trước Bài 3 |
| `2026-12-09` | Mốc 0 — Bài 2 (1/3) | Học bản chất Dynamic Typing vs Static Typing, `type hints` & `StrEnum`; tự viết & chạy `practice_types.py` trên VS Code, chứng minh Python không chặn sai kiểu lúc runtime | Hiểu rõ giới hạn của `type hints` ở runtime để thấy lý do Backend bắt buộc cần lớp validation (`Pydantic v2`) ở cửa API trước khi lưu DB | Quên import `StrEnum`, thiếu `class Priority`, và thụt lề `def`/`print` nhầm vào trong `class TicketStatus` (khác `{}` ở Java/C#) → đã nắm quy tắc thụt lề của Python và sửa chạy thành công |
| `2026-12-10` | Mốc 0 — Bài 2 (2/3) | Ôn `type hints` & rủi ro lưu rác xuống DB; tự viết `practice_models.py` so sánh `@dataclass` vs `Pydantic BaseModel` (`Field`, `StrEnum`), phân biệt khi nào dùng Pydantic vs dataclass | Nắm cơ chế validation lúc runtime của Pydantic v2 — nền trực tiếp cho FastAPI (Mốc 3) và kiểm soát JSON từ AI (Mốc 6) | Thụt lề 4 spaces đã sạch hơn buổi trước; gõ nhầm `TicketInput` thay vì `TicketDataclass` ở dòng 20 khiến `ValidationError` văng sớm và bắt rộng `except Exception` thay vì `ValidationError` → đã chỉ ra và sửa |
| `2026-12-11` | Mốc 0 — Bài 2 (3/3) | Học `Protocol` (liên hệ interface OOD) + Custom `Exception`; tự viết & chạy `practice_design.py` (`TicketRepo`, `FakeTicketRepo`, `TicketNotFoundError`); trả lời đúng tình huống debug `except Exception` nuốt lỗi sập DB (3a, 3b); chưa thuộc Câu 1, 2a, 2b nên giữ chưa tick `[x]` | Tách logic nghiệp vụ khỏi DB bằng `Protocol` để Unit Test không cần DB thật (Mốc 2); bắt đúng ngoại lệ nghiệp vụ để không che giấu lỗi sập DB (`500`) thành `404` | Auto-import nhầm `asyncio.Protocol` thay vì `typing.Protocol`, lệch tên hàm `get_ticket`/`get_title`, thiếu `def` và sai thụt lề `except` → đã tự sửa sạch và chạy ra kết quả; buổi sau chốt lại Mastery Gate 3 ý còn thiếu |
