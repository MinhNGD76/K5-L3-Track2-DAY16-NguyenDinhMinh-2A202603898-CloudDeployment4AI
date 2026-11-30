# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Nguyễn Đình Minh – 2A202603898 |
| Cloud và cách triển khai | AWS · Terraform (`./aws/lab.sh deploy-tf v1` / `./aws/lab.sh destroy-tf`), chạy trên ECS Fargate |
| Tên lab và Region | `day16-minhnd-tf` · `ap-southeast-2` (Sydney) |
| Release, provider và model | `v1` · `openrouter` · `openai/gpt-6-luna` |
| Image digest | `sha256:9a5cb395244d974322cb6c891ea1608a869d4f6313a58fc80a2d73e4cb24b801` |

Ghi chú: AWS account (`1261****4467`) thuộc một AWS Organization. Service control policy của organization chặn EC2, ECS, ECR và Secrets Manager ở `us-east-1` nên lượt chạy dùng `ap-southeast-2`, là region được phép.

## Deploy và kiểm chứng API

Dòng xác nhận deploy (`evidence/deploy.txt`):

```text
ecs_cluster = "day16-minhnd-tf"
log_group = "/ecs/day16-minhnd-tf"
repository_url = "1261****4467.dkr.ecr.ap-southeast-2.amazonaws.com/day16-minhnd-tf"
task_definition = "arn:aws:ecs:ap-southeast-2:1261****4467:task-definition/day16-minhnd-tf:1"
Deployed v1 (sha256:9a5cb395244d974322cb6c891ea1608a869d4f6313a58fc80a2d73e4cb24b801). Run aws/lab.sh endpoint to get the task URL.
```

Dịch vụ chạy trên cloud: ECS service `chatbot` trong cluster `day16-minhnd-tf` ở trạng thái `ACTIVE`, launch type `FARGATE`, chạy 1/1 task. Task ở trạng thái `RUNNING`/`HEALTHY` và chạy image `day16-minhnd-tf@sha256:9a5cb395…b801`.

Kết quả `verify` (`./aws/lab.sh verify`, `evidence/verify.txt`). Script gọi `/healthz` (200), `/version`, rồi `/chat`:

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "openai/gpt-6-luna", "provider": "openrouter", "request_id": "fb6df27c881c4fc2987d8e1dfb63c1cb", "reply": "Theo ghi chú Day 16, có hai phương án triển khai:\n\n- **AWS:** Đưa image lên **ECR**, dùng **ECS** điều phối service trên **Fargate**, và theo dõi log bằng **CloudWatch**.\n- **Google Cloud:** Đưa image lên **Artifact Registry**, chạy container bằng **Cloud Run**, và xem log trong **Cloud Logging**."}
```

- Health: `GET /healthz` trả `200 OK`.
- Release, provider và model trong response khớp với lượt deploy: `v1`, `openrouter`, `openai/gpt-6-luna`.
- `/chat` trả câu trả lời thật từ model, kèm `request_id = fb6df27c881c4fc2987d8e1dfb63c1cb`.

## Đối chiếu log

Log lấy từ CloudWatch Logs, log group `/ecs/day16-minhnd-tf`, stream `ecs/chatbot/ce79b9fab8704cbebddf83cfe9d7d0f9` (`./aws/lab.sh logs`, `evidence/logs.txt`):

```text
2026-11-30T18:15:07.330Z ecs/chatbot/ce79b9fab8704cbebddf83cfe9d7d0f9 INFO:     222.252.17.205:55234 - "GET /healthz HTTP/1.1" 200 OK
2026-11-30T18:15:07.819Z ecs/chatbot/ce79b9fab8704cbebddf83cfe9d7d0f9 INFO:     222.252.17.205:55194 - "GET /version HTTP/1.1" 200 OK
2026-11-30T18:16:43.928Z ecs/chatbot/ce79b9fab8704cbebddf83cfe9d7d0f9 INFO:     chat_ok request_id=fb6df27c881c4fc2987d8e1dfb63c1cb version=v1 latency_ms=15568 tool_calls=3
2026-11-30T18:16:43.928Z ecs/chatbot/ce79b9fab8704cbebddf83cfe9d7d0f9 INFO:     222.252.17.205:55158 - "POST /chat HTTP/1.1" 200 OK
```

| Trường | Trong `DAY16_SMOKE` | Trong `chat_ok` (CloudWatch) | Khớp |
| --- | --- | --- | --- |
| `request_id` | `fb6df27c881c4fc2987d8e1dfb63c1cb` | `fb6df27c881c4fc2987d8e1dfb63c1cb` | ✅ |
| Release | `v1` | `version=v1` | ✅ |
| `tool_calls` | — | `3` | |
| `latency_ms` | — | `15568` | |

Lúc khởi động, container cũng ghi `agent_ready version=v1 provider=openrouter model=openai/gpt-6-luna`.

## Danh tính, đường request và secret

**Danh tính deploy.** IAM user `day16-cli`, dùng qua AWS CLI profile `day16-sandbox`. `lab.sh` và Terraform dùng danh tính này để tạo VPC, subnet, security group, ECR repository, ECS cluster và service, CloudWatch log group, IAM execution role, và để push image lên ECR. Đây là quyền của người triển khai và không được đưa vào container.

**Danh tính runtime.** ECS task execution role do Terraform tạo (`aws_iam_role.execution`). Quyền của role này bị giới hạn ở mức tối thiểu:
- `ecr:GetAuthorizationToken` (với `Resource: *`, vì action này không hỗ trợ giới hạn theo resource), cùng `ecr:BatchCheckLayerAvailability`, `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer` trên đúng ECR repo của lab.
- `logs:CreateLogStream` và `logs:PutLogEvents` trên đúng log group `/ecs/day16-minhnd-tf`.
- `secretsmanager:GetSecretValue` trên đúng ARN secret của học viên.

Task không có task role (`task_role_arn`). Code chatbot không gọi AWS API nào, chỉ gọi provider LLM bằng HTTPS, nên tiến trình trong container không có quyền AWS.

**Nơi chứa key và cách runtime nhận key.** Học viên tự tạo secret bằng `./aws/lab.sh create-secret` trong AWS Secrets Manager: `day16/day16-minhnd-tf/llm-api-key/openrouter` (cùng account, region `ap-southeast-2`). Terraform chỉ nhận ARN của secret. Task definition khai báo `secrets = [{ name = "LLM_API_KEY", valueFrom = <ARN> }]`. Khi khởi động task, ECS agent dùng execution role để đọc secret và đưa giá trị vào container dưới dạng biến môi trường `LLM_API_KEY`. Key không nằm trong image, trong tham số `environment` của task definition hay trong Terraform state, vì state chỉ giữ ARN. File `.env` chỉ dùng trên máy cá nhân.

**Đường request.** Máy học viên (`222.252.17.205`) gọi qua Internet tới public IPv4 của task Fargate (`http://3.106.217.250:8080`). Request đi qua Internet Gateway của VPC lab, route table của subnet public (`0.0.0.0/0` → IGW), rồi qua ENI của task, nơi security group chỉ cho phép TCP 8080 từ `222.252.17.205/32`. Sau đó request tới container uvicorn ở cổng 8080. Log CloudWatch ở trên xác nhận các request `/healthz`, `/version` và `/chat` đến từ đúng IP này. Chiều ra, security group chỉ cho phép HTTPS (443), container dùng đường này để gọi API OpenRouter. Health check nội bộ của container gọi `127.0.0.1:8080/healthz` mỗi 10 giây.

## Dọn tài nguyên

Lệnh đã chạy, với `AWS_PROFILE=day16-sandbox`, `AWS_REGION=ap-southeast-2`, `LAB_NAME=day16-minhnd-tf`, cùng checkout và cùng state với lúc deploy:

```bash
./aws/lab.sh destroy-tf
aws secretsmanager delete-secret --region ap-southeast-2 --secret-id "day16/day16-minhnd-tf/llm-api-key/openrouter"
```

Bằng chứng hoàn tất `destroy-tf` (`evidence/cleanup.txt`):

```text
aws_internet_gateway.lab: Destruction complete after 1s
aws_vpc.lab: Destroying... [id=vpc-021677839f41fdddc]
aws_vpc.lab: Destruction complete after 1s

Destroy complete! Resources: 18 destroyed.
cleanup_ok lab=day16-minhnd-tf
```

Kết quả xóa secret tự tạo (`evidence/delete-secret.txt`):

```json
{
    "ARN": "arn:aws:secretsmanager:ap-southeast-2:1261****4467:secret:day16/day16-minhnd-tf/llm-api-key/openrouter-0x4gmp",
    "Name": "day16/day16-minhnd-tf/llm-api-key/openrouter",
    "DeletionDate": "2026-12-31T01:27:52.016000+07:00"
}
```

Kiểm tra lại sau khi dọn, ở `ap-southeast-2`:

| Tài nguyên | Trạng thái |
| --- | --- |
| ECS cluster `day16-minhnd-tf` | `INACTIVE` |
| ECR repository `day16-minhnd-tf` | `RepositoryNotFoundException` |
| VPC có tag `lab=day16-minhnd-tf` | Không còn |
| Log group `/ecs/day16-minhnd-tf` | Không còn |
| IAM role `day16-minhnd-tf-execution` | `NoSuchEntity` |
| Network interface của lab | 0 |
| Secret `day16/day16-minhnd-tf/llm-api-key/openrouter` | Đã lên lịch xóa (`DeletedDate` 2026-12-01 01:27:52 +07), xóa hẳn ngày 2026-12-31 |

## Phần tự chọn hoặc lỗi còn gặp

- **Region bị chặn.** Lần deploy đầu ở `us-east-1` lỗi ở bước Terraform plan: `UnauthorizedOperation ... ec2:DescribeAvailabilityZones with an explicit deny in a service control policy`. Kiểm tra lại cho thấy SCP chặn EC2, ECS, ECR và Secrets Manager ở `us-east-1` (EC2 cũng bị chặn ở `us-west-2`, `ap-southeast-1` và `eu-west-1`), nhưng cho phép tất cả các dịch vụ này ở `ap-southeast-2`. Lần deploy lỗi chưa tạo tài nguyên nào (chưa có state), và toàn bộ lượt chạy chính thức dùng `ap-southeast-2`.
- L4 (`v1 → v2 → v1`): chưa thực hiện.
