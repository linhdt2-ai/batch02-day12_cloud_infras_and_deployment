# Day 12 Lab - Mission Answers

## Part 1: Localhost vs Production

### Exercise 1.1: Anti-patterns found

1. API key hardcode trong code.
2. Không có config management (debug mode bật cứng, port cố định).
3. Sử dụng `print()` thay vì proper structured logging (log ra cả secret key).
4. Không có health check endpoint.
5. Lắng nghe trên host `localhost` thay vì `0.0.0.0` (không giao tiếp được khi đưa vào container).

### Exercise 1.3: Comparison table

| Feature      | Develop                      | Production                        | Why Important?                                                            |
| ------------ | ---------------------------- | --------------------------------- | ------------------------------------------------------------------------- |
| Config       | Hardcode trong code          | Đọc từ biến môi trường (Env vars) | Tách biệt cấu hình khỏi code, an toàn, dễ dàng đổi config trên Cloud.     |
| Health check | Không có                     | `/health` và `/ready` endpoints   | Nền tảng cloud dùng để tự động restart container nếu bị treo.             |
| Logging      | `print()` thông thường       | JSON structured logging           | Dễ query và parse trên các hệ thống giám sát tập trung (Loki, Datadog).   |
| Shutdown     | Dừng đột ngột khi bấm Ctrl+C | Graceful shutdown (SIGTERM)       | Đảm bảo requests đang xử lý dở được hoàn tất thay vì bị cắt đứt đột ngột. |

## Part 2: Docker

### Exercise 2.1: Dockerfile questions

1. Base image: `python:3.11`
2. Working directory: `/app`
3. Tại sao COPY requirements.txt trước?
   - Để tận dụng Docker layer cache. Nếu file này không thay đổi, Docker sẽ bỏ qua bước cài đặt (pip install) và dùng cache, giúp build cực kỳ nhanh.
4. CMD vs ENTRYPOINT khác nhau thế nào?
   - `CMD` cung cấp lệnh mặc định để chạy container, nhưng dễ bị ghi đè hoàn toàn khi dùng tham số truyền vào lệnh `docker run`. `ENTRYPOINT` quy định container thành một executable cố định, tham số ở lệnh `docker run` sẽ được truyền thêm (append) vào ENTRYPOINT.

### Exercise 2.3: Image size comparison

- Develop: 1670 MB
- Production: 262 MB
- Difference: ~ 84% nhỏ hơn

## Part 3: Cloud Deployment

### Exercise 3.1: Railway deployment

- URL: https://production-ai-agent.up.railway.app
- Screenshot: [Vui lòng xem file ảnh trong thư mục screenshots/]

## Part 4: API Security

### Exercise 4.1-4.3: Test results

- **Thiếu API Key:** `{"detail":"Missing API key. Include header: X-API-Key: <your-key>"}`
- **Lấy JWT Token:** `{"access_token": "eyJhbGci...", "token_type": "bearer", "expires_in_minutes": 60}`
- **Rate Limit Exceeded:** `{"detail":{"error":"Rate limit exceeded","limit":10,"window_seconds":60,"retry_after_seconds":59}}`

### Exercise 4.4: Cost guard implementation

- **Cách tiếp cận:** Sử dụng Redis để quản lý budget. Mỗi user có budget giới hạn (ví dụ $10/tháng). Tạo key trong Redis dạng `budget:{user_id}:{YYYY-MM}`. Trước khi xử lý request, hệ thống sẽ đọc key này. Nếu số tiền đã dùng cộng với ước tính chi phí request mới (`estimated_cost`) lớn hơn $10, sẽ từ chối xử lý và báo hết tiền. Nếu chưa vượt mức, hệ thống dùng hàm `r.incrbyfloat` để cộng dồn chi phí mới, và set expire thời hạn sang tháng tiếp theo (32 ngày) để tự động reset.

## Part 5: Scaling & Reliability

### Exercise 5.1-5.5: Implementation notes

- **Health Checks:** Cài đặt hai endpoint `/health` (liveness probe) trả về 200 OK và `/ready` (readiness probe) kiểm tra DB/Redis, nếu lỗi trả 503 để Load balancer ngừng gửi request vào node đó.
- **Graceful Shutdown:** Bắt tín hiệu SIGTERM của OS. Ngưng nhận traffic mới, đợi một khoảng thời gian ngắn để in-flight request hoàn thành, đóng liên kết và tắt app.
- **Stateless Design:** Đẩy toàn bộ State ra ngoài. Không lưu trữ memory (list/dict python), đẩy bộ đệm lịch sử chat (conversation memory) ra Redis List. Từ đó scale bao nhiêu node Python cũng chạy được đồng bộ.
- **Load Balancing:** Sử dụng Nginx docker đứng trước điều phối traffic (Round Robin) chia request đều cho các nodes agent ở đằng sau thông qua docker compose scale.

# Tổng hợp Câu Trả Lời Thực Hành (Mission Answers)

Dưới đây là tổng hợp các câu hỏi thảo luận và câu trả lời từ phần thực hành của các file `README.md` trong từng thư mục của dự án:

## Section 1 — Từ Localhost Đến Production (`01-localhost-vs-production/README.md`)

**1. Điều gì xảy ra nếu bạn push code với API key hardcode lên GitHub public?**

- **Bị chặn push:** Github sẽ phát hiện và chặn push lên. Khi trong history có chứa api key thì không thể xóa, github vẫn phát hiện được và không cho push. Phải sử dụng `git reset --hard` hoặc `git rebase -i` để xóa lịch sử trước khi push lên.
- **Bị khóa tài khoản:** Các nhà cung cấp dịch vụ cloud hoặc chính GitHub có hệ thống quét tự động. Khi họ phát hiện key bị lộ, họ thường sẽ tự động vô hiệu hóa key (revoke) hoặc tạm khóa tài khoản của bạn để ngăn chặn thiệt hại, dẫn đến việc ứng dụng của bạn bị gián đoạn hoàn toàn.

**2. Tại sao stateless quan trọng khi scale?**

- **Dễ dàng mở rộng ngang (Scale out):** Bất kỳ server nào cũng xử lý được request vì không lưu thông tin phiên (session), dễ dàng thêm/bớt server.
- **Tăng tính tin cậy:** Một server sập, request tự động chuyển sang server khác mà người dùng không bị gián đoạn.

**3. 12-factor nói "dev/prod parity" — nghĩa là gì trong thực tế?**

- Giữ môi trường Dev và Prod giống nhau nhất có thể bằng cách thu hẹp 3 khoảng cách:
  - **Thời gian:** Rút ngắn thời gian từ lúc viết code đến lúc deploy.
  - **Nhân sự:** Xóa bỏ rào cản giữa Dev (người viết code) và Ops (người deploy).
  - **Công cụ (Quan trọng nhất):** Sử dụng chung công nghệ (Database, Web Server, Cache...) trên cả Dev và Prod (thường giải quyết bằng cách dùng Docker ở local).

---

## Section 2 — Docker: Đóng Gói Agent Thành Container (`02-docker/README.md`)

**1. Tại sao `COPY requirements.txt .` rồi `RUN pip install` TRƯỚC khi `COPY . .`?**

- **Nguyên lý hoạt động:** Docker build image theo từng dòng lệnh (layer). Nếu nội dung file được COPY hoặc lệnh RUN không thay đổi so với lần build trước, Docker sẽ dùng lại cache của layer đó thay vì chạy lại từ đầu.
- **Build cực kỳ chậm (nếu làm ngược lại):** Bất kỳ lúc nào bạn sửa đổi dù chỉ 1 dòng code, layer `COPY . .` sẽ bị invalid cache, dẫn đến việc Docker phải chạy lại `RUN pip install` và tải lại toàn bộ thư viện từ đầu.
- **Build nhanh (làm theo chuẩn):** Khi sửa code, layer cài thư viện vẫn được cache. Docker chỉ cần copy lại code mới vào. Việc build lại image sẽ gần như ngay lập tức.

**2. `.dockerignore` nên chứa những gì? Tại sao `venv/` và `.env` quan trọng?**

- **Nên chứa:** Thư mục Git (`.git`, `.github`), môi trường ảo (`venv/`, `.venv/`), file cache/biên dịch (`__pycache__/`, `*.pyc`), file môi trường (`.env`), logs và IDE configs (`.vscode/`).
- **Tại sao `venv/` quan trọng:**
  - **Hiệu suất:** Thư mục này thường lớn, gửi vào Docker daemon làm quá trình build cực kỳ chậm.
  - **Xung đột hệ điều hành:** Thư viện trong venv build trên OS gốc, nếu copy vào Linux container sẽ không chạy được. Container phải tự cài qua `pip install`.
- **Tại sao `.env` quan trọng:**
  - **Bảo mật:** File `.env` chứa secrets. Nếu bị nhúng vào layer của Docker image, bất cứ ai có được image đều có thể trích xuất secrets. Secrets phải được truyền vào container lúc runtime.

**3. Nếu agent cần đọc file từ disk, làm sao mount volume vào container?**

- Bản thân container là một môi trường bị cô lập (isolated). Để cho phép container đọc/ghi file từ ổ cứng thật trên máy chủ (Host OS), bạn sử dụng kỹ thuật **Bind Mount** hoặc **Volumes**.

---

## Section 3 — Cloud Deployment Options (`03-cloud-deployment/README.md`)

**1. Tại sao serverless (Lambda) không phải lúc nào cũng tốt cho AI agent?**

- **Giới hạn thời gian (Timeout):** Hàm Lambda thường có giới hạn thời gian thực thi (ví dụ AWS Lambda tối đa 15 phút), AI agents với tác vụ phức tạp có thể vượt quá thời gian này và bị ngắt.
- **Quản lý trạng thái (State):** Lambda là kiến trúc stateless. Việc liên tục đọc/ghi memory làm tăng độ trễ đáng kể so với việc giữ trên RAM của instance chạy liên tục.
- **Streaming:** Việc giữ kết nối dài hạn hoặc streaming trả về từng chữ (typing effect) trên kiến trúc Serverless truyền thống khá phức tạp và gặp nhiều giới hạn.

**2. "Cold start" là gì? Ảnh hưởng thế nào đến UX?**

- **Khái niệm:** Cold start (Khởi động lạnh) là độ trễ (delay) xảy ra khi một hàm serverless/container được gọi sau một khoảng thời gian dài không hoạt động. Hệ thống Cloud cần cấp phát tài nguyên, tải môi trường và thư viện trước khi xử lý request.
- **Ảnh hưởng đến UX:** Trong ứng dụng chat AI, cold start có thể làm mất vài giây đến hơn 10 giây cho request đầu tiên, gây cảm giác ứng dụng bị treo, làm giảm mức độ hài lòng của người dùng.

**3. Khi nào nên upgrade từ Railway lên Cloud Run?**

- **Quy mô (Scale):** Khi lượng truy cập lớn hoặc biến động mạnh (spiky traffic), Google Cloud Run có khả năng auto-scaling cực nhanh, mạnh mẽ và ổn định hơn.
- **Tích hợp hệ sinh thái (Ecosystem):** Khi AI Agent cần kết hợp sâu với các dịch vụ Google Cloud (BigQuery, Cloud Storage, Vertex AI, v.v.). Việc triển khai chung giúp giao tiếp nội bộ bảo mật hơn và độ trễ thấp.
- **Bảo mật và Phân quyền:** Doanh nghiệp yêu cầu chứng chỉ bảo mật cao và phân quyền chi tiết (IAM Roles) mà Cloud Run cung cấp, trong khi Railway chưa hỗ trợ đầy đủ.

---

## Section 4 — API Gateway & Security (`04-api-gateway/README.md`)

**1. Khi nào nên dùng API Key vs JWT vs OAuth2?**

- **API Key:** Dùng cho giao tiếp Server-to-Server (M2M) hoặc các API công khai đơn giản, không mang tính cá nhân hoá. Dễ cấu hình nhưng nếu lộ sẽ cấp quyền toàn cục.
- **JWT (JSON Web Token):** Dùng cho Client-to-Server (Web SPA, Mobile App). Token có thời hạn và chứa sẵn thông tin phân quyền (stateless auth) giúp server xác thực mà không cần gọi DB liên tục.
- **OAuth2:** Dùng khi ứng dụng cần truy cập tài nguyên của người dùng thông qua bên thứ 3 (ví dụ: "Login with Google") hoặc để uỷ quyền ứng dụng an toàn mà không chia sẻ password.

**2. Rate limit nên đặt bao nhiêu request/phút cho một AI agent?**

- Không có con số cố định, phụ thuộc vào chi phí LLM, tốc độ xử lý và bài toán thực tế.
- **Mức tham khảo:**
  - Tiers Free / Guest: **5 - 10 requests/phút** (Phòng chống DDOS, Spam, tránh cạn kiệt budget).
  - Tiers Pro / Admin: **50 - 100 requests/phút** (Hoặc cao hơn tùy thuộc theo limit thực tế của nhà cung cấp).

**3. Nếu API key bị lộ, bạn phát hiện và xử lý như thế nào?**

- **Phát hiện:**
  - Quét tự động repo: Sử dụng GitHub Secret Scanning, GitGuardian.
  - Giám sát API: Phát hiện qua log khi lưu lượng traffic đột biến hoặc cảnh báo cạn kiệt budget.
- **Cách xử lý:**
  1. **Xoá / Thu hồi (Revoke)** key bị lộ ngay lập tức trên dashboard.
  2. **Phát hành (Rotate)** API Key mới và cập nhật lại biến môi trường của application.
  3. Rà soát lại log để truy vết và xử lý thiệt hại nếu có.
  4. Áp dụng giới hạn: Thêm whitelist IP / Domain restrictions.
