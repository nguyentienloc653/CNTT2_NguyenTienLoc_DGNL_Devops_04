# Bài làm DevOps – ShopLite

Họ tên: Nguyễn Tiến Lộc
Mã sinh viên: (điền mã sinh viên của bạn)
Lớp: CNTT2
Repository: https://github.com/nguyentienloc653/CNTT2_NguyenTienLoc_DGNL_Devops_04

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [ ] 4.1.2 Nginx  - [ ] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose -f junior/docker-compose.yml up -d --build` báo lỗi `service "web" depends on undefined service "api"` ngay khi chạy lệnh compose | Trong `junior/docker-compose.yml`, service `web` khai báo `depends_on: - api` trong khi tên service backend là `shop` | Đổi `depends_on` của `web` sang `shop` (với `condition: service_healthy`) | `docker compose -f junior/docker-compose.yml config` và `docker compose -f junior/docker-compose.yml up -d --build` |
| 2 | Container `web` (Nginx) không khởi động được, báo lỗi mount thư mục `./nginx` vào file `/etc/nginx/conf.d/default.conf` (xem qua `docker compose up` / `docker compose logs web`) | Trong `junior/docker-compose.yml`, volume mount `./nginx:/etc/nginx/conf.d/default.conf:ro` gắn một thư mục lên đường dẫn tệp cấu hình | Sửa thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` | `docker compose -f junior/docker-compose.yml ps` (trạng thái `web` là `Up`) |
| 3 | Qua proxy `http://localhost:8085` trả lỗi `502 Bad Gateway`; log Nginx báo `Connection refused` tới `shop:8080` (`docker compose logs web`) | Trong `junior/nginx/default.conf`, `proxy_pass http://shop:8080;` trỏ sai cổng, trong khi `shop` chạy ở cổng `9090` (`SERVER_PORT: "9090"`) | Sửa `junior/nginx/default.conf` thành `proxy_pass http://shop:9090;` | `curl -i http://localhost:8085/api/products` trả HTTP 200 |
| 4 | Container `shop` lỗi kết nối PostgreSQL với thông báo `FATAL: database "shoplite" does not exist` (`docker compose logs shop`) | Trong `junior/docker-compose.yml`, `db` tạo CSDL `POSTGRES_DB: shop` còn `shop` kết nối `DB_NAME: shoplite` | Sửa `POSTGRES_DB: shoplite` ở service `db` để khớp với `DB_NAME: shoplite` | `curl -s http://localhost:8085/actuator/health` trả `"status":"UP"` và `"db":{"status":"UP"}` |
| 5 | Khi khởi động lần đầu trên volume trống, `shop` chạy trước khi PostgreSQL sẵn sàng nên gặp `Connection refused`; cả `db` và `shop` chưa có `healthcheck`, `restart`, `mem_limit` | `depends_on: - db` chỉ chờ container tạo xong chứ chưa chờ PostgreSQL sẵn sàng; thiếu `healthcheck`, `restart`, `mem_limit` | Thêm `healthcheck` cho `db` (`pg_isready`) và `shop` (`wget` tới `localhost:9090/actuator/health`); `shop` dùng `depends_on: db: condition: service_healthy`; thêm `restart: unless-stopped` cho cả 3 dịch vụ và `mem_limit: 512m` cho `shop` | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d --build`, `docker compose -f junior/docker-compose.yml ps` thấy `db` và `shop` đều `healthy`, `docker inspect --format "{{.RestartCount}}" shoplite-tk-shop-1` bằng `0` |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Trigger sai sự kiện**: Workflow cũ dùng `on: release: types: [published]` nên không tự chạy khi push tag `phat-hanh-*`. Đã sửa thành `on: push: tags: ['phat-hanh-*']`.
2. **Thiếu quyền đẩy package lên GHCR**: `permissions` cũ chỉ có `contents: read`, gây lỗi quyền khi push image lên `ghcr.io`. Đã bổ sung `packages: write`.
3. **Thiếu cấu hình `setup-java` và sai lệnh Gradle trên Linux**: `actions/setup-java@v4` thiếu tham số bắt buộc `distribution: temurin`; bước Test chạy `gradlew test` thiếu `./` nên lỗi `command not found` trên `ubuntu-latest`. Đã bổ sung `distribution: temurin`, `gradle/actions/setup-gradle@v4`, sửa thành `./gradlew test` và tách thành job `test` để job `image` phụ thuộc `needs: test` (chỉ đẩy image khi test xanh).
4. **Không đẩy image và chưa xử lý chữ thường / tag `latest` / `APP_VERSION`**: Bước `docker/build-push-action@v6` đặt `push: false` và chưa gắn tag `latest`, chưa ép chữ thường cho `github.repository_owner`. Đã thêm `docker/setup-buildx-action@v3`, bước chuyển `github.repository_owner` sang chữ thường, bật `push: true`, đẩy cả tag `${{ github.ref_name }}` và `latest`, đồng thời truyền `build-args: APP_VERSION=${{ github.ref_name }}` để `GET /api/version` trả đúng tên tag phát hành.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Nhờ viết `app/Dockerfile` multi-stage với Gradle + JDK 17 và JRE 17 Alpine dưới 300 MB, chạy user thường, có `HEALTHCHECK` | AI gợi ý dùng `gradle:8.10.2-jdk17-alpine` ở stage build và `eclipse-temurin:17-jre-alpine` ở stage chạy, tạo user `app`, thêm `HEALTHCHECK` bằng `wget` và `ARG APP_VERSION` | **Giữ** cấu trúc multi-stage, user `app`, `ARG/ENV APP_VERSION`; **sửa** stage build sang `gradle:8.10.2-jdk17` (glibc) vì khi build thử nghiệm bản Alpine bị chậm/treo khi tải dependency; **sửa** `HEALTHCHECK` dùng `${SERVER_PORT:-8080}` để dùng chung được cho cả `8080` và `9090` ở `junior/` |
| 2 | Nhờ tạo `docker-compose.yml` gốc (4.2.2) và `.github/workflows/ci.yml` (4.2.3) theo yêu cầu đề bài | AI gợi ý compose 2 dịch vụ `database` và `shop` dùng 5 biến từ `.env`, khai báo `volumes` + `networks` ở cấp gốc, và workflow CI chạy `./gradlew test`, `./gradlew bootJar`, upload artifact `app-jar` | **Giữ** toàn bộ cấu hình sau khi kiểm chứng trực tiếp bằng `docker compose up -d --build`, tạo sản phẩm và kiểm tra dữ liệu còn sau `down`/`up -d` |
| 3 | Nhờ phân tích các lỗi trong `junior/docker-compose.yml`, `junior/nginx/default.conf` và `.github/workflows/release.yml` | AI chỉ ra 5 lỗi ở `junior/` (tên service `api`, mount thư mục vào file conf, lệch `POSTGRES_DB`/`DB_NAME`, cổng `proxy_pass` 8080 vs 9090, thiếu `healthcheck`/`depends_on` healthy) và các lỗi ở `release.yml` (trigger, `packages: write`, `distribution`, `./gradlew`, `push: false`) | **Giữ** các bản sửa và bổ sung thêm cấu hình nâng cao (chỉ `web` mở cổng, `restart: unless-stopped`, `mem_limit: 512m`, job `needs: test`, tag `latest`, `build-args: APP_VERSION`); đã kiểm chứng `junior/` chạy 0 lần restart và test `build-arg` trả đúng version |
