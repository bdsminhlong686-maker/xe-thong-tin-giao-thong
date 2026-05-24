# Hướng dẫn mã nguồn cho người mới

## 1) Cấu trúc hiện tại của repository

Ở trạng thái hiện tại, repository gần như **trống**:

- `.git/`: thư mục metadata của Git (lịch sử commit, branch, config cục bộ).
- `.gitkeep`: file placeholder để giữ repo không rỗng.

Điều này có nghĩa là chưa có phần mã ứng dụng (frontend/backend), chưa có cấu hình build/test, cũng chưa có tài liệu vận hành.

## 2) Những điều quan trọng cần biết trước khi bắt đầu

### a) Mức độ hoàn thiện

Dự án hiện đang ở pha khởi tạo. Với người mới, đây là lợi thế vì bạn có thể:

1. Định nghĩa kiến trúc ngay từ đầu.
2. Chuẩn hóa conventions sớm (naming, folder, lint, test).
3. Thiết kế quy trình làm việc nhóm (branching, review, CI/CD).

### b) Ưu tiên nền tảng

Nên thiết lập các nền tảng sau trước khi viết nhiều tính năng:

- README mô tả mục tiêu hệ thống.
- Quy ước đóng góp (`CONTRIBUTING.md`).
- Chuẩn commit message.
- Bộ công cụ kiểm tra chất lượng (lint + format + test cơ bản).
- Môi trường chạy local rõ ràng (Docker Compose hoặc script bootstrap).

### c) Tư duy kiến trúc cho hệ thống “xe/thông tin giao thông”

Một bản tối thiểu nên có:

- **Thu thập dữ liệu**: nguồn dữ liệu giao thông (API/public feed/manual).
- **Lớp xử lý**: chuẩn hóa, làm sạch, hợp nhất dữ liệu.
- **Lưu trữ**: database hoặc cache cho dữ liệu thời gian thực/lịch sử.
- **API phục vụ**: cung cấp dữ liệu cho web/mobile.
- **Giao diện người dùng**: bản đồ, trạng thái tuyến đường, cảnh báo.

## 3) Gợi ý cấu trúc thư mục khởi điểm

```text
xe-thong-tin-giao-thong/
  backend/
    src/
    tests/
    pyproject.toml (hoặc package.json/go.mod)
  frontend/
    src/
    public/
    package.json
  infra/
    docker/
    compose/
  docs/
    architecture.md
    api.md
  .github/
    workflows/
  README.md
  CONTRIBUTING.md
```

Bạn có thể điều chỉnh theo stack công nghệ đã chọn.

## 4) Lộ trình học tiếp theo cho người mới

### Mức 1: Nền tảng kỹ thuật

- Git căn bản: branch, merge/rebase, pull request.
- HTTP/API căn bản: REST, JSON, status code.
- Cơ sở dữ liệu: bảng, index, query tối ưu cơ bản.

### Mức 2: Xây dựng dịch vụ

- Thiết kế API versioning.
- Logging + monitoring.
- Viết test unit và integration cơ bản.

### Mức 3: Bài toán giao thông thực tế

- Dữ liệu thời gian thực (polling, stream).
- Thiết kế cache và chiến lược cập nhật.
- Hiển thị bản đồ, clustering marker, routing cơ bản.

## 5) Checklist đề xuất cho 1–2 tuần đầu

- [ ] Tạo README nêu rõ mục tiêu và phạm vi MVP.
- [ ] Chọn stack công nghệ (backend/frontend/database).
- [ ] Dựng skeleton backend + frontend.
- [ ] Thiết lập lint/format/test chạy được ở local.
- [ ] Thiết lập CI cơ bản (build + test).
- [ ] Tạo tài liệu kiến trúc bản đầu (`docs/architecture.md`).

---

Nếu bạn muốn, bước tiếp theo mình có thể giúp bạn dựng luôn một skeleton tối thiểu theo stack bạn chọn (ví dụ: FastAPI + PostgreSQL + React).
