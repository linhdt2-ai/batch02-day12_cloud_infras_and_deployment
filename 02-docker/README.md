# Section 2 — Docker: Đóng Gói Agent Thành Container

## Mục tiêu học

- Hiểu container là gì và tại sao cần nó
- Viết Dockerfile đúng cách (single vs multi-stage)
- Dùng Docker Compose để chạy multi-service stack
- Tối ưu image size xuống dưới 500 MB

---

## Ví dụ Basic — Dockerfile Đơn Giản

```
develop/
├── app.py
├── Dockerfile          # Single-stage, dễ hiểu
├── .dockerignore
└── requirements.txt
```

### Chạy thử

```bash
# IMPORTANT: Build from project root!
cd ../..  # Go to project root

# Build image
docker build -f 02-docker/develop/Dockerfile -t agent-develop .

# Xem size
docker images agent-develop

# Chạy container
docker run -p 8000:8000 agent-develop

# Test
curl http://localhost:8000/health
```

---

## Ví dụ Advanced — Multi-Stage + Docker Compose

```
production/
├── app.py
├── Dockerfile              # Multi-stage build → image nhỏ hơn nhiều
├── docker-compose.yml      # Full stack: agent + vector store + redis
├── nginx/
│   └── nginx.conf          # Reverse proxy
├── .dockerignore
└── requirements.txt
```

### Chạy thử

```bash
# From project root
cd ../..  # if not already there

# Khởi động toàn bộ stack (1 lệnh!)
docker compose -f 02-docker/production/docker-compose.yml up

# Xem các service đang chạy
docker compose -f 02-docker/production/docker-compose.yml ps

# Test agent qua Nginx
curl http://localhost/health

# Dừng toàn bộ
docker compose -f 02-docker/production/docker-compose.yml down
```

### So sánh image size:

```bash
# Basic vs Advanced
docker images | grep agent
# agent-basic    ~  800 MB  ← python:3.11 base
# agent-advanced ~  160 MB  ← python:3.11-slim + multi-stage
```

```bash
IMAGE             ID          DISK USAGE   CONTENT SIZE   EXTRA
agent-develop:latest 8f7b847b3438   1.67GB      413MB    U
agent-production:latest b1e276b578af 262MB      56.7MB
```

---

## Lý thuyết: Tại Sao Multi-Stage?

```dockerfile
# Stage 1: Builder — có đầy đủ tools để compile deps
FROM python:3.11 AS builder   # 1 GB
RUN pip install ...            # thêm deps vào layer này

# Stage 2: Runtime — chỉ copy những gì cần chạy
FROM python:3.11-slim          # 150 MB ← bắt đầu từ image sạch
COPY --from=builder ...        # copy chỉ /site-packages
```

**Kết quả:** Final image chỉ có runtime, không có pip, không có build tools → nhỏ và an toàn hơn.

---

## Câu hỏi thảo luận

1. Tại sao `COPY requirements.txt .` rồi `RUN pip install` TRƯỚC khi `COPY . .`?
   - Nguyên lý hoạt động: Docker build image theo từng dòng lệnh (layer). Nếu nội dung file được COPY hoặc lệnh RUN không thay đổi so với lần build trước, Docker sẽ dùng lại cache của layer đó thay vì chạy lại từ đầu. Tuy nhiên, nếu một layer bị thay đổi (cache bị vô hiệu hóa), toàn bộ các layer phía sau nó cũng sẽ phải chạy lại.
   - Nếu làm ngược lại (COPY . . rồi mới RUN pip install): Bất kỳ lúc nào bạn sửa đổi dù chỉ 1 dòng code, layer COPY . . sẽ bị invalid cache, dẫn đến việc Docker phải chạy lại RUN pip install và tải lại toàn bộ thư viện từ đầu -> Build cực kỳ chậm.
   - Làm theo chuẩn (COPY requirements.txt . -> RUN pip install -> COPY . .): Khi sửa code, layer cài thư viện vẫn được cache. Docker chỉ cần copy lại code mới vào. Việc build lại image sẽ gần như ngay lập tức.
2. `.dockerignore` nên chứa những gì? Tại sao `venv/` và `.env` quan trọng?
   .dockerignore hoạt động giống .gitignore, nó chỉ định những file/thư mục nào KHÔNG nên gửi cho Docker Daemon (build context) và KHÔNG nên copy vào image khi chạy lệnh COPY . ..

- Nên chứa những gì:
  - Thư mục Git: .git, .github
  - Môi trường ảo: venv/, .venv/, env/
  - File cache và biên dịch: **pycache**/, _.pyc, _.pyo, .pytest_cache/
  - File môi trường: .env, \_.env
  - Logs và IDE configs: logs/, .idea/, .vscode/, \_.log
  - Tại sao venv/ cực kỳ quan trọng?
    - Hiệu suất: Thư mục venv/ thường chứa hàng trăm MB đến hàng GB file thư viện. Gửi đống này vào Docker daemon làm quá trình build cực kỳ chậm.
    - Xung đột hệ điều hành: Thư viện trong venv được biên dịch dựa trên OS gốc của bạn (ví dụ: máy Mac của bạn). Container thường chạy Linux (Debian/Ubuntu/Alpine). Nếu bạn copy thư viện đã build từ Mac vào Linux, nó sẽ không chạy được. Container phải tự cài thư viện của chính nó thông qua pip install.
  - Tại sao .env cực kỳ quan trọng?
    - Bảo mật: File .env chứa secrets (API keys, Database passwords, v.v.). Nếu bạn không bỏ nó vào .dockerignore, lệnh COPY . . sẽ nhúng file .env thẳng vào lịch sử các layer của Docker image. Bất cứ ai có được image này (ví dụ bạn đẩy lên Docker Hub) đều có thể trích xuất được secrets của bạn. Secrets phải được truyền vào container lúc runtime thông qua cờ -e hoặc --env-file.

3. Nếu agent cần đọc file từ disk, làm sao mount volume vào container?
   - Bản thân container là một môi trường bị cô lập (isolated). Nếu không có cơ chế kết nối, nó không thể nhìn thấy bất kỳ file nào trên ổ cứng máy chủ của bạn (Host OS). Để cho phép container đọc/ghi file từ ổ cứng thật, bạn sử dụng kỹ thuật Bind Mount hoặc Volumes.
