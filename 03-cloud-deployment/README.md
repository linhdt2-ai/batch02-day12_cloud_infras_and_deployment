# Section 3 — Cloud Deployment Options

## 3 Tier: Chọn Platform Theo Nhu Cầu

| Tier | Platform | Khi nào dùng | Thời gian deploy |
|------|----------|-------------|-----------------|
| 1 | Railway, Render | MVP, demo, học | < 10 phút |
| 2 | AWS ECS, Cloud Run | Production | 15–30 phút |
| 3 | Kubernetes | Enterprise, large-scale | Vài giờ setup |

---

## railway/ — Deploy < 5 Phút

Không cần server config. Kết nối GitHub → Auto deploy.

```
railway/
├── railway.toml        # Railway config
├── Procfile            # Define start command
├── app.py              # Agent (Railway-ready)
└── requirements.txt
```

### Các bước deploy Railway:
1. `railway login` (hoặc qua browser)
2. `railway init`
3. `railway up`
4. Nhận URL dạng `https://your-app.up.railway.app`

---

## render/ — render.yaml (Infrastructure as Code)

Định nghĩa toàn bộ infrastructure trong 1 YAML file.

```
render/
├── render.yaml         # Khai báo service, env vars, disk
└── app.py
```

---

## production-cloud-run/ — GCP Cloud Run + CI/CD

Production-grade. Tự động build và deploy khi push code.

```
production-cloud-run/
├── cloudbuild.yaml     # CI/CD pipeline
├── service.yaml        # Cloud Run service definition
└── README.md           # Hướng dẫn chi tiết
```

---

## Câu hỏi thảo luận

1. Tại sao serverless (Lambda) không phải lúc nào cũng tốt cho AI agent?
   - **Giới hạn thời gian (Timeout):** Hàm Lambda thường có giới hạn thời gian thực thi (ví dụ AWS Lambda tối đa 15 phút). AI agents thực hiện các tác vụ suy luận phức tạp, đọc tài liệu dài (RAG) hoặc chuỗi hành động dài (Agentic workflows) có thể vượt quá thời gian này và bị ngắt giữa chừng.
   - **Quản lý trạng thái (State):** AI agents thường cần duy trì ngữ cảnh hội thoại (memory). Lambda là kiến trúc stateless (không trạng thái), nghĩa là mỗi request sẽ độc lập. Việc phải liên tục đọc/ghi memory từ Database hoặc Redis ở mỗi request sẽ làm tăng độ trễ đáng kể so với việc giữ trên RAM của một instance chạy liên tục.
   - **Streaming:** Các AI Agent thường cần trả về kết quả dưới dạng luồng (streaming) từng chữ một (typing effect). Việc giữ kết nối dài hạn (WebSocket) hoặc streaming trực tiếp trên kiến trúc Serverless truyền thống khá phức tạp và đôi khi gặp nhiều giới hạn.

2. "Cold start" là gì? Ảnh hưởng thế nào đến UX?
   - **Khái niệm:** Cold start (Khởi động lạnh) là độ trễ (delay) xảy ra khi một hàm serverless/container được gọi sau một khoảng thời gian dài không hoạt động (bị scale về 0). Hệ thống Cloud sẽ cần phải cấp phát lại tài nguyên, tải container, khởi động môi trường (tải Python, nạp các thư viện AI có dung lượng lớn như LangChain, PyTorch...) trước khi thực sự xử lý request.
   - **Ảnh hưởng đến UX:** Trong các ứng dụng chat với AI, cold start có thể làm mất từ vài giây đến hơn 10 giây cho request đầu tiên. Người dùng sẽ phải chờ rất lâu mới thấy AI phản hồi, gây cảm giác ứng dụng bị treo hoặc đã bị lỗi, làm giảm đáng kể mức độ hài lòng của người dùng.

3. Khi nào nên upgrade từ Railway lên Cloud Run?
   - **Quy mô (Scale):** Railway rất tiện cho MVP và dự án nhỏ. Nhưng khi lượng truy cập lớn hoặc biến động mạnh (spiky traffic), Google Cloud Run với hạ tầng của Google có khả năng auto-scaling (từ 0 lên hàng nghìn containers) cực kỳ nhanh, mạnh mẽ và ổn định hơn.
   - **Tích hợp hệ sinh thái (Ecosystem):** Khi AI Agent của bạn bắt đầu phức tạp và cần kết hợp sâu với các dịch vụ khác của Google Cloud (như BigQuery phân tích dữ liệu, Cloud Storage lưu file, Vertex AI cho model, Cloud SQL, Pub/Sub...). Việc triển khai chung trên Cloud Run giúp giao tiếp nội bộ trong mạng VPC bảo mật hơn, độ trễ cực thấp và tối ưu chi phí băng thông.
   - **Bảo mật và Phân quyền (Security & Compliance):** Các dự án doanh nghiệp yêu cầu chứng chỉ bảo mật cao (HIPAA, SOC2) và hệ thống phân quyền cấp phép siêu chi tiết (IAM Roles). Cloud Run cung cấp mức độ kiểm soát bảo mật chặt chẽ mà các nền tảng PaaS dễ sử dụng như Railway chưa hỗ trợ đầy đủ.
