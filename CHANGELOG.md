# Lịch sử Thay đổi (Changelog) — Vietnam Hosting Universal Eggs

## [1.2.0] — 2026-12-01

### Kiểm định Live toàn bộ 90 Base Images, Sửa lỗi Build Dockerfile & Vệ sinh Repo

- **Xác minh live 100% 90 base image trên Docker Hub / GHCR / MCR:**
  - Sửa 5 base image trả HTTP 404: `.NET 11` (`mcr.microsoft.com/dotnet/sdk:11.0-resolute`), `Haskell 9.14` (`haskell:9.14`), `Arch Linux` (`archlinux:base-20261129.0.632636`), `Kali Linux Minimal` (pin bất biến theo OCI digest `@sha256:84f3e2...`), và `SearXNG` (build sạch trên `python:3.13-slim-trixie` kèm commit `2026.11.30-ac80ddb03` + `granian==2.8.9`).
  - Sửa 5 lỗi build tiềm ẩn trên CI: thêm `USER root` trước lệnh cài gói trong `generator/dockerfile_gen.py` (sửa `grafana` chạy `USER 472`), hỗ trợ `microdnf` cho `mysql:8.4-oraclelinux9`, đổi `timescaledb` sang family `alpine` khớp upstream, tự cài `corepack` cho `node:26-trixie-slim`, và chuyển `PowerShell 7.7` sang build đa kiến trúc thực (`amd64` + `arm64`) trên `debian:13-slim`.
  - Nâng cấp toàn bộ runtime/service cũ từ 2025 lên bản ổn định cuối 2026 (`Rust 1.99`, `Go 1.26`, `Bun 1.4`, `Deno 2.9.8`, `Ruby 4.0`, `Perl 5.44`, `Kotlin 2.4.21`, `Scala 3.10`, `Dart 3.14`, `Elixir 1.19 / OTP 28`, `Erlang 28`, `Swift 6.4`, `Zig 0.17.1`, `Julia 1.12`, `R 4.6.2`, `openSUSE Leap 16.1`, `Nginx 1.30`, `Caddy 2.11`, `MariaDB 11.8 LTS`, `PostgreSQL 18`, `TimescaleDB 2.31`, `Redis 8.6`, `Valkey 9.2`, `CouchDB 3.5`, `ClickHouse 26.3 LTS`, `InfluxDB 2.10`, `Qdrant 1.20.2`, `Meilisearch 1.59`, `Typesense 30.2`, `Vaultwarden 1.37.5`, `RabbitMQ 4.3`, `Mosquitto 2.0.23`, `Grafana 13.0.2`, `Ollama 0.40.19`, `Open WebUI 0.13.5`, `PocketMine PHP 8.4`, `Gitea 28.4.0`, `Forgejo 15.0.12`).
- **Mở rộng Official Yolks chạy ngay:** Bổ sung `ghcr.io/pterodactyl/yolks` đã xác minh (`go_1.26`, `go_1.25`, `dotnet_10`, `bun_latest`, `rust_latest`, `dart_stable`, `elixir_latest`, `mariadb_11.8`, `postgres_17`, `mongodb_8`, `redis_7`) vào các Egg tương ứng.
- **CI/CD & Repo Hygiene:**
  - Tách `THIRD_PARTY_NOTICES.md` khỏi `LICENSE` để GitHub nhận chuẩn giấy phép `MIT` và ghi nhận đầy đủ nguồn upstream Pterodactyl/ParkerVCP.
  - Sửa `check-updates.yml` (xuất Step Summary + upload artifact + không fail đỏ khi repo tắt quyền Actions tạo PR), bổ sung `image_group` + cache scope tách biệt trong `build-images.yml`, sửa dòng cũ trong `Makefile` và thêm `chat-auto-sender/` vào `.gitignore`.

## [1.1.0] — 2026-11-24

### Hỗ trợ đồng thời cả `PTDL_v1` và `PTDL_v2`

- Bổ sung JSON Schema chuẩn `schemas/ptdl_v1.schema.json` và template `templates/egg_ptdl_v1.json.tmpl`.
- Sinh đồng thời `egg.json` (`PTDL_v2`) và `egg-ptdl-v1.json` (`PTDL_v1` sử dụng mảng `images[]`, không chứa `file_denylist`/`field_type` để tương thích tuyệt đối Panel 1.0–1.6+) cho toàn bộ **147 Egg** (tổng **294 file Egg JSON**).
- Nâng cấp `vnh-egg validate` để kiểm tra chéo đồng bộ giữa `PTDL_v1` và `PTDL_v2`, nâng cấp `vnh-egg export --format both|ptdl_v1|ptdl_v2`, bổ sung `egg_download_v1` vào `catalog.json` và `panel_1x_ptdl_v1` vào `compatibility.json`.

## [1.0.0] — 2026-11-24

### Khởi tạo hệ sinh thái hoàn chỉnh (Phases 1–7)

- **Core Runtime (`core/`):** Xây dựng hệ thống khởi động chung gồm `entrypoint.sh`, `startup.sh`, `installer.sh`, `healthcheck.sh`, `environment.sh` và `nat-ssh.sh` — không sử dụng `eval`, che bí mật tự động, tính toán JVM Heap động và giới hạn luồng biên dịch chia sẻ.
- **Universal CLI (`vnh-egg`):** Hỗ trợ đầy đủ 10 lệnh (`list`, `create`, `generate`, `validate`, `build`, `test`, `export`, `update`, `doctor`, `package`), chế độ `--dry-run` và cổng xác nhận quản trị viên (`--confirm-publish`).
- **147 Pterodactyl Eggs chuẩn `PTDL_v2`:**
  - `languages`: 26 ngôn ngữ lập trình (Python 3.10–3.14, Node.js 20–26, Bun, Deno, Java 8–25, Rust, Go, C/C++, .NET 8–11, PHP 8.2–8.5 + 16 ngôn ngữ bổ sung).
  - `operating-systems`: 15 bản phân phối Linux NAT Container (Ubuntu 20.04–26.04, Debian 12–13, Alpine 3.23, Fedora 44, Rocky 9, AlmaLinux 9, Arch Linux AMD64, Kali Minimal, openSUSE 15.6, Amazon Linux 2023, Oracle Linux 9).
  - `discord-bots`: 17 Egg cho Discord/Telegram Bot và Automation/Background/Scheduled Workers.
  - `web-hosting`: 22 Egg cho Static Web, Nginx, Apache, Caddy, PHP-FPM, WordPress, Laravel, Django, Flask, FastAPI, Express, Next.js, Nuxt.js, SvelteKit, Astro, React, Vue, Spring Boot, ASP.NET Core, Go Web, Rust Axum, Rust Actix Web.
  - `databases`: 14 Egg cho MySQL 8.4, MariaDB 11.4, PostgreSQL 17, MongoDB 8.0, Redis 7.4, Valkey 8.1, SQLite Workspace (file/CLI), CouchDB 3.4, ClickHouse 25, InfluxDB 2.7, TimescaleDB, Qdrant, Meilisearch, Typesense.
  - `game-servers`: 29 Egg (13 Minecraft + 16 game khác với Steam AppID và ma trận kiến trúc AMD64/ARM64 chính xác).
  - `applications` & `utilities`: 24 Egg (Lavalink, Uptime Kuma, n8n, Gitea, Forgejo, Vaultwarden, File Browser, Syncthing, MinIO, RabbitMQ, Mosquitto, Prometheus, Grafana, ntfy, SearXNG, JupyterLab, Code Server, Open WebUI, Ollama CPU, SFTP Storage, Backup Worker, Webhook Receiver, API Worker, Queue Worker).
- **90 Pinned Dockerfiles (`docker/`):** Multi-arch AMD64/ARM64 (trừ Arch Linux chỉ AMD64), không dùng `latest`, chạy unprivileged với `USER container`.
- **CI/CD & Security:** 6 GitHub Actions workflow (`validate.yml`, `build-images.yml`, `security-scan.yml`, `test-eggs.yml`, `release.yml`, `check-updates.yml`), Trivy config, Wings hardening profile và Catalog API tĩnh + CLI/HTTP server.
