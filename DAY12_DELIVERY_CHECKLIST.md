# Delivery Checklist — Day 12 Lab Submission

> **Student Name:** Duong The Linh  
> **Student ID:** 2A202600914
> **Date:** 2026-06-12

---

## Submission Requirements

Submit a **GitHub repository** containing:

### 1. Mission Answers (40 points)

Create a file `MISSION_ANSWERS.md` with your answers to all exercises:

```markdown
# Day 12 Lab - Mission Answers

## Part 1: Localhost vs Production

### Exercise 1.1: Anti-patterns found

1. API key hardcode
2. Port cố định
3. Debug mode
4. Không có health check
5. Không xử lý shutdown

### Exercise 1.3: Comparison table

| Feature      | Develop  | Production  | Why Important?                                                                        |
| ------------ | -------- | ----------- | ------------------------------------------------------------------------------------- |
| Config       | Hardcode | Env vars    | Bảo mật secrets, dễ dàng cấu hình cho các môi trường khác nhau mà không cần sửa code. |
| Health check | Không có | Có endpoint | Giúp load balancer/orchestrator biết app còn sống không để định tuyến hoặc restart.   |
| Logging      | print()  | JSON        | Dễ dàng cho các hệ thống quản lý log tập trung parse, index, và search.               |
| Shutdown     | Đột ngột | Graceful    | Đảm bảo hoàn thành các request đang chạy và đóng kết nối an toàn, tránh lỗi client.   |

## Part 2: Docker

### Exercise 2.1: Dockerfile questions

1. Base image: python:3.11-slim
2. Working directory: /app
3. COPY requirements.txt trước để tận dụng Docker layer caching
4. CMD: Lệnh run app khi container khởi động (gọi Python trực tiếp). ENTRYPOINT: Lệnh được wrap bởi container (thường là script), giúp định nghĩa hành vi "is-an-executable".

### Exercise 2.3: Image size comparison
```

IMAGE ID DISK USAGE CONTENT SIZE EXTRA
agent-develop:latest 8f7b847b3438 1.67GB 413MB U
agent-production:latest b1e276b578af 262MB 56.7MB U

````

- Develop: 1.67GB
- Production: 262MB
- Difference: 84.4%

## Part 3: Cloud Deployment

### Exercise 3.1: Railway deployment

- URL: https://day08ragpipelinecohort2-production.up.railway.app/
- Screenshot: [Link to screenshot in repo]

## Part 4: API Security

### Exercise 4.1-4.3: Test results

**1. API Key Authentication (Thiếu key):**
```bash
curl http://localhost:8000/ask -X POST \
  -H "Content-Type: application/json" \
  -d '{"question": "Hello"}'
````

_Result:_

```json
{ "detail": "Missing API key. Include header: X-API-Key: <your-key>" }
```

**2. JWT Authentication (Lấy Token):**

```bash
curl -X POST http://localhost:8000/auth/token \
     -H "Content-Type: application/json" \
     -d '{"username": "student", "password": "demo123"}'
```

_Result:_

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "expires_in_minutes": 60
}
```

**3. Rate Limiting:**

```bash
# Gọi liên tục 20 lần
for i in {1..20}; do
  curl http://localhost:8000/ask -X POST \
    -H "Authorization: Bearer $TOKEN" \
    -H "Content-Type: application/json" \
    -d '{"question": "Test '$i'"}'
  echo ""
done

Result:
{"question":"Test 1","answer":"Tôi là AI agent được deploy lên cloud. Câu hỏi của bạn đã được nhận.","usage":{"requests_remaining":9,"budget_remaining_usd":3.5e-05}}
{"question":"Test 2","answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé.","usage":{"requests_remaining":8,"budget_remaining_usd":5.1e-05}}
{"question":"Test 3","answer":"Tôi là AI agent được deploy lên cloud. Câu hỏi của bạn đã được nhận.","usage":{"requests_remaining":7,"budget_remaining_usd":7e-05}}
{"question":"Test 4","answer":"Đây là câu trả lời từ AI agent (mock). Trong production, đây sẽ là response từ OpenAI/Anthropic.","usage":{"requests_remaining":6,"budget_remaining_usd":9.1e-05}}
{"question":"Test 5","answer":"Tôi là AI agent được deploy lên cloud. Câu hỏi của bạn đã được nhận.","usage":{"requests_remaining":5,"budget_remaining_usd":0.000109}}
{"question":"Test 6","answer":"Tôi là AI agent được deploy lên cloud. Câu hỏi của bạn đã được nhận.","usage":{"requests_remaining":4,"budget_remaining_usd":0.000128}}
{"question":"Test 7","answer":"Tôi là AI agent được deploy lên cloud. Câu hỏi của bạn đã được nhận.","usage":{"requests_remaining":3,"budget_remaining_usd":0.000146}}
{"question":"Test 8","answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé.","usage":{"requests_remaining":2,"budget_remaining_usd":0.000163}}
{"question":"Test 9","answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé.","usage":{"requests_remaining":1,"budget_remaining_usd":0.000179}}
{"question":"Test 10","answer":"Đây là câu trả lời từ AI agent (mock). Trong production, đây sẽ là response từ OpenAI/Anthropic.","usage":{"requests_remaining":0,"budget_remaining_usd":0.0002}}
{"detail":{"error":"Rate limit exceeded","limit":10,"window_seconds":60,"retry_after_seconds":59}}
{"detail":{"error":"Rate limit exceeded","limit":10,"window_seconds":60,"retry_after_seconds":59}}
{"detail":{"error":"Rate limit exceeded","limit":10,"window_seconds":60,"retry_after_seconds":59}}
{"detail":{"error":"Rate limit exceeded","limit":10,"window_seconds":60,"retry_after_seconds":59}}
{"detail":{"error":"Rate limit exceeded","limit":10,"window_seconds":60,"retry_after_seconds":59}}
{"detail":{"error":"Rate limit exceeded","limit":10,"window_seconds":60,"retry_after_seconds":59}}
{"detail":{"error":"Rate limit exceeded","limit":10,"window_seconds":60,"retry_after_seconds":59}}
{"detail":{"error":"Rate limit exceeded","limit":10,"window_seconds":60,"retry_after_seconds":59}}
{"detail":{"error":"Rate limit exceeded","limit":10,"window_seconds":60,"retry_after_seconds":59}}
{"detail":{"error":"Rate limit exceeded","limit":10,"window_seconds":60,"retry_after_seconds":59}}

```

### Exercise 4.4: Cost guard implementation

- **Cách tiếp cận:** Sử dụng Redis để quản lý budget $10/tháng cho mỗi user.
- **Implement Logic:**

```python
def check_budget(user_id: str, estimated_cost: float) -> bool:
    month_key = datetime.now().strftime("%Y-%m")
    key = f"budget:{user_id}:{month_key}"

    current = float(r.get(key) or 0)
    if current + estimated_cost > 10:
        return False

    r.incrbyfloat(key, estimated_cost)
    r.expire(key, 32 * 24 * 3600)  # 32 days
    return True
```

## Part 5: Scaling & Reliability

### Exercise 5.1-5.5: Implementation notes

- **Health Checks:** Cài đặt hai endpoint `/health` (liveness probe) trả về `{"status": "ok"}` (200 OK) và `/ready` (readiness probe) kiểm tra DB/Redis (ví dụ ping Redis), nếu lỗi trả 503 để Load Balancer/Orchestrator biết và ngừng gửi traffic hoặc khởi động lại.
- **Graceful Shutdown:** Bắt tín hiệu `SIGTERM` của OS. Khi nhận tín hiệu, ứng dụng ngưng nhận traffic mới, đợi in-flight requests hoàn thành, đóng an toàn các kết nối (như DB, Redis) rồi mới tắt app (exit).
- **Stateless Design:** Không lưu trữ state trong memory (như dict hay list trong Python). Các dữ liệu như lịch sử hội thoại (conversation memory), budget, rate limit đều được chuyển ra ngoài và lưu trữ trên Redis. Nhờ vậy, có thể scale ngang (N nodes) mà không bị lỗi mất phiên.
- **Load Balancing:** Sử dụng Nginx chạy dưới dạng reverse proxy/load balancer đứng trước. Nginx sẽ phân phối traffic (ví dụ qua thuật toán Round Robin) cho các container `agent` ở phía sau (được scale lên thông qua `docker compose up --scale agent=3`).

```

---

### 2. Full Source Code - Lab 06 Complete (60 points)

Your final production-ready agent with all files:

```

your-repo/
├── app/
│ ├── main.py # Main application
│ ├── config.py # Configuration
│ ├── auth.py # Authentication
│ ├── rate_limiter.py # Rate limiting
│ └── cost_guard.py # Cost protection
├── utils/
│ └── mock_llm.py # Mock LLM (provided)
├── Dockerfile # Multi-stage build
├── docker-compose.yml # Full stack
├── requirements.txt # Dependencies
├── .env.example # Environment template
├── .dockerignore # Docker ignore
├── railway.toml # Railway config (or render.yaml)
└── README.md # Setup instructions

`````

**Requirements:**

- All code runs without errors
- Multi-stage Dockerfile (image < 500 MB)
- API key authentication
- Rate limiting (10 req/min)
- Cost guard ($10/month)
- Health + readiness checks
- Graceful shutdown
- Stateless design (Redis)
- No hardcoded secrets

---

### 3. Service Domain Link

Create a file `DEPLOYMENT.md` with your deployed service information:

````markdown
# Deployment Information

## Public URL

https://day08ragpipelinecohort2-production.up.railway.app/

## Platform

Railway / Render / Cloud Run

## Test Commands

### Health Check

```bash
curl https://day08ragpipelinecohort2-production.up.railway.app/
# Expected: {"status": "ok"}
`````

````

### API Test (with authentication)

```bash
curl -X POST https://your-agent.railway.app/ask \
  -H "X-API-Key: YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "test", "question": "Hello"}'
```

## Environment Variables Set

- PORT
- REDIS_URL
- AGENT_API_KEY
- LOG_LEVEL

## Screenshots

- [Deployment dashboard](screenshots/dashboard.png)
- [Service running](screenshots/running.png)
- [Test results](screenshots/test.png)

````

## Pre-Submission Checklist

- [x] Repository is public (or instructor has access)
- [x] `MISSION_ANSWERS.md` completed with all exercises
- [x] `DEPLOYMENT.md` has working public URL
- [x] All source code in `app/` directory
- [x] `README.md` has clear setup instructions
- [x] No `.env` file committed (only `.env.example`)
- [x] No hardcoded secrets in code
- [x] Public URL is accessible and working
- [x] Screenshots included in `screenshots/` folder
- [x] Repository has clear commit history

---

## Self-Test

Before submitting, verify your deployment:

```bash
# 1. Health check
curl https://your-app.railway.app/health

# 2. Authentication required
curl https://your-app.railway.app/ask
# Should return 401

# 3. With API key works
curl -H "X-API-Key: YOUR_KEY" https://your-app.railway.app/ask \
  -X POST -d '{"user_id":"test","question":"Hello"}'
# Should return 200

# 4. Rate limiting
for i in {1..15}; do
  curl -H "X-API-Key: YOUR_KEY" https://your-app.railway.app/ask \
    -X POST -d '{"user_id":"test","question":"test"}';
done
# Should eventually return 429
```

---

## Submission

**Submit your GitHub repository URL:**

```
https://github.com/linhdt2-ai/batch02-day12_cloud_infras_and_deployment
```

**Deadline:** 17/4/2026

---

## Quick Tips

1.  Test your public URL from a different device
2.  Make sure repository is public or instructor has access
3.  Include screenshots of working deployment
4.  Write clear commit messages
5.  Test all commands in DEPLOYMENT.md work
6.  No secrets in code or commit history

---

## Need Help?

- Check [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
- Review [CODE_LAB.md](CODE_LAB.md)
- Ask in office hours
- Post in discussion forum

---

**Good luck! **
