# Section 1 — Từ Localhost Đến Production

## Mục tiêu học

- Hiểu tại sao "it works on my machine" là vấn đề
- Nhận ra sự khác biệt giữa dev và production environment
- Áp dụng 4 nguyên tắc 12-factor cơ bản

---

## Ví dụ Basic — Agent "Kiểu Localhost"

```
develop/
├── app.py          # ❌ Anti-patterns: hardcode secrets, no config, no health check
├── .env.example
└── requirements.txt
```

### Chạy thử

```bash
cd basic
pip install -r requirements.txt
python app.py
# Truy cập: http://localhost:8000
```

### Những vấn đề trong code này:

1. API key hardcode trong code
2. Không có health check endpoint
3. Debug mode bật cứng
4. Không xử lý SIGTERM gracefully
5. Config không đến từ environment

---

## Ví dụ Advanced — 12-Factor Compliant Agent

```
production/
├── app.py          # ✅ Clean: config from env, health check, graceful shutdown
├── config.py       # ✅ Centralized config management
├── .env.example    # ✅ Template — không commit .env thật
└── requirements.txt
```

### Chạy thử

```bash
cd advanced
pip install -r requirements.txt
cp .env.example .env
# Sửa .env nếu cần
python app.py
```

### So sánh với Basic:

|              | Basic (❌)              | Advanced (✅)                          |
| ------------ | ----------------------- | -------------------------------------- |
| Config       | Hardcode trong code     | Đọc từ env vars                        |
| Secrets      | `api_key = "sk-abc123"` | `os.getenv("OPENAI_API_KEY")`          |
| Port         | Cố định `8000`          | Từ `PORT` env var                      |
| Health check | Không có                | `GET /health`                          |
| Shutdown     | Tắt đột ngột            | Graceful — hoàn thành request hiện tại |
| Logging      | `print()`               | Structured JSON logging                |

---

## Câu hỏi thảo luận

1. Điều gì xảy ra nếu bạn push code với API key hardcode lên GitHub public?

- Github sẽ phát hiện và chặn push lên. Khi trong history có chứa api key thì ko thể xóa github vẫn phát hiện được và không cho push. Phải sử dụng git reset --hard hoặc git rebase -i để xóa lịch sử trước khi push lên.
- Bị khóa tài khoản: Các nhà cung cấp dịch vụ cloud hoặc chính GitHub có hệ thống quét tự động. Khi họ phát hiện key bị lộ, họ thường sẽ tự động vô hiệu hóa key (revoke) hoặc tạm khóa tài khoản của bạn để ngăn chặn thiệt hại, dẫn đến việc ứng dụng của bạn bị gián đoạn hoàn toàn.

2. Tại sao stateless quan trọng khi scale?

- Dễ dàng mở rộng ngang (Scale out): Bất kỳ server nào cũng xử lý được request vì không lưu thông tin phiên (session), dễ dàng thêm/bớt server.
- Tăng tính tin cậy: Một server sập, request tự động chuyển sang server khác mà người dùng không bị gián đoạn.

3. 12-factor nói "dev/prod parity" — nghĩa là gì trong thực tế?

- Giữ môi trường Dev và Prod giống nhau nhất có thể bằng cách thu hẹp 3 khoảng cách:
  - Thời gian: Rút ngắn thời gian từ lúc viết code đến lúc deploy.
  - Nhân sự: Xóa bỏ rào cản giữa Dev (người viết code) và Ops (người deploy).
  - Công cụ (Quan trọng nhất): Sử dụng chung công nghệ (Database, Web Server, Cache...) trên cả Dev và Prod (thường giải quyết bằng cách dùng Docker ở local).
