# Section 4 — API Gateway & Security

## Mục tiêu học

- Hiểu tại sao cần lớp bảo vệ trước agent
- Implement API Key authentication
- Implement JWT authentication (nâng cao)
- Rate limiting và cost protection

---

## Ví dụ Basic — API Key Authentication

```
develop/
├── app.py              # Agent với API Key auth
├── test_auth.py        # Test script
└── requirements.txt
```

### Chạy thử

```bash
cd basic
pip install -r requirements.txt
AGENT_API_KEY=my-secret-key python app.py

# Test với key hợp lệ
curl -H "X-API-Key: my-secret-key" http://localhost:8000/ask \
     -X POST -H "Content-Type: application/json" \
     -d '{"question": "hello"}'

# Test không có key → 401
curl http://localhost:8000/ask -X POST \
     -H "Content-Type: application/json" \
     -d '{"question": "hello"}'
```

---

## Ví dụ Advanced — JWT + Rate Limiting + Cost Guard

```
production/
├── app.py              # Full security stack
├── auth.py             # JWT token logic
├── rate_limiter.py     # In-memory rate limiter
├── cost_guard.py       # Token budget và spending alerts
├── test_advanced.py    # Test suite
└── requirements.txt
```

### Chạy thử

```bash
cd advanced
pip install -r requirements.txt
python app.py

# Lấy JWT token
curl -X POST http://localhost:8000/auth/token \
     -H "Content-Type: application/json" \
     -d '{"username": "student", "password": "demo123"}'

# Dùng token
curl -H "Authorization: Bearer <token>" \
     http://localhost:8000/ask \
     -X POST -H "Content-Type: application/json" \
     -d '{"question": "what is docker?"}'

# Test rate limit: spam 20 requests liên tiếp
python test_advanced.py --test rate-limit
```

---

## Luồng bảo vệ

```
Request
  → Auth Check (401 nếu fail)
  → Rate Limit (429 nếu vượt quota)
  → Input Validation (422 nếu invalid)
  → Cost Check (402 nếu hết budget)
  → Agent (200 nếu mọi thứ OK)
```

---

## Câu hỏi thảo luận

1. **Khi nào nên dùng API Key vs JWT vs OAuth2?**
   - **API Key:** Dùng cho giao tiếp Server-to-Server (M2M) hoặc các API công khai đơn giản, không mang tính cá nhân hoá của người dùng. Dễ cấu hình nhưng nếu lộ sẽ cấp quyền toàn cục.
   - **JWT (JSON Web Token):** Dùng cho Client-to-Server (Web SPA, Mobile App). Token có thời hạn và chứa sẵn thông tin phân quyền (stateless auth) giúp server xác thực mà không cần gọi DB liên tục.
   - **OAuth2:** Dùng khi ứng dụng của bạn cần truy cập tài nguyên của người dùng thông qua bên thứ 3 (ví dụ: "Login with Google/Facebook") hoặc để uỷ quyền ứng dụng an toàn mà không bị chia sẻ password.

2. **Rate limit nên đặt bao nhiêu request/phút cho một AI agent?**
   - Không có con số cố định, nó phụ thuộc vào chi phí LLM, tốc độ xử lý và bài toán thực tế.
   - **Mức tham khảo:**
     - Tiers Free / Guest: **5 - 10 requests/phút** (Phòng chống DDOS, Spam, tránh cạn kiệt budget).
     - Tiers Pro / Admin: **50 - 100 requests/phút** (Hoặc cao hơn tùy thuộc theo limit thực tế của các nhà cung cấp như OpenAI, Anthropic).

3. **Nếu API key bị lộ, bạn phát hiện và xử lý như thế nào?**
   - **Phát hiện:**
     - Quét tự động repo: Sử dụng GitHub Secret Scanning, GitGuardian để quét key bị hardcode public.
     - Giám sát API: Phát hiện qua log hệ thống khi lưu lượng traffic đột biến hoặc hệ thống cảnh báo cạn kiệt budget (Cost Guards, Billing Alarms).
   - **Cách xử lý:**
     1. **Xoá / Thu hồi (Revoke)** key bị lộ ngay lập tức trên dashboard (AWS, OpenAI, v.v.).
     2. **Phát hành (Rotate)** API Key mới và cập nhật lại biến môi trường (`.env`, Secret Manager) của application.
     3. Rà soát lại log để truy vết các request của kẻ gian từ lúc key bị lộ nhằm xử lý thiệt hại về mặt dữ liệu nếu có.
     4. Áp dụng giới hạn: Thêm whitelist IP / Domain restrictions để giới hạn nguồn gọi của API Key.
