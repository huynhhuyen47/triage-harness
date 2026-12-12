# Enterprise Support / Incident Triage Harness

Hệ thống tiếp nhận, phân loại và điều phối ticket/sự cố nội bộ. AI Triage Harness hỗ trợ đọc nội dung ticket, tra Knowledge Base để phân loại mức độ (P0–P3), gợi ý team phụ trách và soạn câu trả lời nháp có trích dẫn nguồn; nhân viên hỗ trợ (support_agent / team_lead) kiểm tra và duyệt trước khi thực thi (Human-in-the-loop).

## Tech Stack (v1)
- Python 3.12 · FastAPI · Pydantic v2
- PostgreSQL · SQLAlchemy 2.0
- pytest · ruff · Docker · GitHub Actions