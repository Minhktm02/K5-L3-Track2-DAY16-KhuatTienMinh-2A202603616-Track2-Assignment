# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Khuất Tiến Minh · 2A202603616 |
| Cloud và cách triển khai | Google Cloud (GCP) · CLI (`./gcp/lab.sh deploy v1`) |
| Tên lab và Region | `day16-2a202603616a` · `us-central1` (Project: `project-434feb9d-e027-41e5-823`) |
| Release, provider và model | `v1` · `gemini` · `gemini-3.1-flash-lite` |
| Image digest | `sha256:d5c42e45f962ec448478aa97f0f43dc377a99cc3daeb8991461d4b0d537a54c1` |

## Deploy và kiểm chứng API

### 1. Kết quả triển khai (`./gcp/lab.sh deploy v1`)

```text
Service [day16-2a202603616a] revision [day16-2a202603616a-00003-mzq] has been deployed and is serving 100 percent of traffic.
Service URL: https://day16-2a202603616a-775349726115.us-central1.run.app
Proxy locally with: gcloud run services proxy day16-2a202603616a --region us-central1 --project project-434feb9d-e027-41e5-823
Deployed v1 (sha256:d5c42e45f962ec448478aa97f0f43dc377a99cc3daeb8991461d4b0d537a54c1).
```

### 2. Kết quả kiểm chứng API (`./gcp/lab.sh verify`)

```json
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "d9979b76596946a68c8d186baed1042a", "reply": "Theo ghi chú Day 16, các bước triển khai chatbot trên AWS bao gồm:\n\n1.  **ECR (Elastic Container Registry):** Lưu trữ Docker image của chatbot.\n2.  **ECS (Elastic Container Service):** Quản lý và lập lịch chạy dịch vụ chatbot.\n3.  **Fargate:** Cung cấp hạ tầng tính toán (serverless) để chạy container.\n4.  **CloudWatch:** Thu thập và giám sát logs từ chatbot."}
```

- **Health check (`/ready`):** `status: ok` (HTTP 200 OK).
- **Version (`/version`):** `version: v1`, `provider: gemini`, `model: gemini-3.1-flash-lite`.
- **Chat (`/chat`):** `request_id: d9979b76596946a68c8d186baed1042a`, trả về câu trả lời đúng nội dung ghi chú Day 16.

### Bằng chứng ảnh chụp màn hình

- Xác thực GCP project: `screenshots/01-identity.png`
- Kết quả terminal (`deploy`, `verify`, `logs`): `screenshots/02-deploy-verify-logs.png`
- Cloud Run service đang chạy trên GCP Console: `screenshots/03-console-cloudrun.png`
- Artifact Registry image & digest trên GCP Console: `screenshots/04-console-artifact-registry.png`

## Đối chiếu log

Kết quả từ Cloud Logging (`./gcp/lab.sh logs`, ảnh chụp tại `screenshots/05-console-logging.png`):

```text
2026-12-01 15:17:15 GET 200 https://day16-2a202603616a-7zp5tbwxma-uc.a.run.app/ready
2026-12-01 15:17:15 INFO:     169.254.169.126:39522 - "GET /ready HTTP/1.1" 200 OK
2026-12-01 15:17:15 GET 200 https://day16-2a202603616a-7zp5tbwxma-uc.a.run.app/version
2026-12-01 15:17:15 INFO:     169.254.169.126:39526 - "GET /version HTTP/1.1" 200 OK
2026-12-01 15:17:16 POST 200 https://day16-2a202603616a-7zp5tbwxma-uc.a.run.app/chat
2026-12-01 15:17:17 INFO:     chat_ok request_id=d9979b76596946a68c8d186baed1042a version=v1 latency_ms=1238 tool_calls=1
2026-12-01 15:17:17 INFO:     169.254.169.126:39536 - "POST /chat HTTP/1.1" 200 OK
```

- **Khớp `request_id`:** `d9979b76596946a68c8d186baed1042a` (trùng khớp giữa `DAY16_SMOKE` và dòng `chat_ok` trên Cloud Logging).
- **Release:** `v1` (`version=v1`).
- **Số tool calls:** `1` (`tool_calls=1`, `latency_ms=1238`).

## Danh tính, đường request và secret

- **Danh tính triển khai (deploy identity):** Tài khoản Google Cloud cá nhân đăng nhập qua `gcloud auth login` (có vai trò `roles/owner` trên project `project-434feb9d-e027-41e5-823`). Tài khoản này chạy `./gcp/lab.sh` để bật API, tạo Artifact Registry repo, tạo Service Account, tạo secret trong Secret Manager, build/push image và triển khai Cloud Run service.
- **Danh tính thực thi (runtime identity):** Service Account riêng do script tạo là `day16-2a202603616a@project-434feb9d-e027-41e5-823.iam.gserviceaccount.com`, được gắn vào Cloud Run service với quyền tối thiểu: chỉ được cấp `roles/secretmanager.secretAccessor` trên đúng secret của lab (`day16-2a202603616a-llm-api-key`), tách biệt hoàn toàn với tài khoản deploy.
- **Đường đi của request:** Máy học viên chạy `./gcp/lab.sh verify` (`app/smoke.py`) lấy Google ID token từ phiên `gcloud` và gửi request HTTPS kèm header `Authorization: Bearer <ID_TOKEN>` tới endpoint Cloud Run (`https://day16-2a202603616a-775349726115.us-central1.run.app`). Cloud Run kiểm tra quyền IAM của caller (`--no-allow-unauthenticated --invoker-iam-check`) trước khi định tuyến vào container Uvicorn lắng nghe ở cổng `8080` (`/ready`, `/version`, `/chat`). Khi xử lý `/chat`, container gọi HTTPS outbound tới Gemini API (`generativelanguage.googleapis.com`) để sinh câu trả lời và thực hiện tool call; toàn bộ stdout/stderr của container được thu thập về Cloud Logging.
- **Cách quản lý và truyền secret:** API key LLM không nằm trong image hay mã nguồn. Khi deploy, script đọc key từ `.env` trên máy cá nhân và tạo secret `day16-2a202603616a-llm-api-key` (version `1`) trong Google Cloud Secret Manager. Cloud Run dùng cờ `--set-secrets LLM_API_KEY=day16-2a202603616a-llm-api-key:1` để đọc secret bằng runtime service account và inject vào biến môi trường `LLM_API_KEY` của container lúc khởi động.

## Dọn tài nguyên

- **Lệnh đã dùng:** `./gcp/lab.sh destroy`
- **Tên lab:** `day16-2a202603616a` (Project `project-434feb9d-e027-41e5-823`, Region `us-central1`)
- **Bằng chứng hoàn tất (`submission/destroy.log`):**

```text
Deleting [day16-2a202603616a]...
.........................done.
Deleted service [day16-2a202603616a].
Deleted secret [day16-2a202603616a-llm-api-key].
deleted service account [day16-2a202603616a@project-434feb9d-e027-41e5-823.iam.gserviceaccount.com]
Delete request issued for: [day16-2a202603616a]
Waiting for operation [projects/project-434feb9d-e027-41e5-823/locations/us-central1/operations/aaf924f6-2e43-4257-b5f0-7d0f00aef7cd] to complete...
...............done.
Deleted repository [day16-2a202603616a].
cleanup_ok lab=day16-2a202603616a
```

Toàn bộ tài nguyên của lượt chạy (Cloud Run service, Secret Manager secret, Service Account và Artifact Registry repository) đã được thu hồi hoàn toàn.

## Phần tự chọn hoặc lỗi còn gặp

- **Xử lý lỗi trong quá trình làm trên Windows (Git Bash):**
  1. Git Bash tự động chuyển đổi tham số `httpGet.path=/ready` thành đường dẫn Windows (`C:/Program Files/Git/ready`) khiến startup probe ban đầu thất bại; khắc phục bằng `MSYS2_ARG_CONV_EXCL="httpGet.path="` và `MSYS2_ENV_CONV_EXCL="DAY16_HEALTH_PATH"`, đồng thời đổi tên lab sang `day16-2a202603616a` sau khi dọn lượt lỗi đầu tiên (vì IAM tombstone của service account cũ `day16-2a202603616` chưa đồng bộ lại ngay).
  2. Model ban đầu (`gemini-3.8-flash`) trả HTTP 503 (high demand) từ phía Gemini API khi gọi `/chat`; đã chuyển sang model mặc định `gemini-3.1-flash-lite` và triển khai revision mới `day16-2a202603616a-00003-mzq`, kiểm chứng `verify` và đối chiếu `logs` thành công.
- **L4 tự chọn (`v1 → v2 → v1`):** Chưa thực hiện.
