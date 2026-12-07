# Bài 4: Tích hợp UFW và Docker

## 1. Cấu trúc thư mục
- `docker-compose.yml`: Cấu hình dịch vụ `backend` chỉ bind cổng `8080` trên `127.0.0.1`.
- `README.md`: Giải thích nguyên nhân Docker vượt UFW và cơ chế bảo vệ bằng `127.0.0.1`.

## 2. Cơ chế ngăn chặn truy cập trái phép
- Khi dùng `"8080:8080"`, Docker bind vào `0.0.0.0:8080` và thao tác trực tiếp trên `iptables`, dễ khiến cổng bị mở ra ngoài dù đã cấu hình UFW.
- Khi đổi thành `"127.0.0.1:8080:8080"`, cổng `8080` chỉ lắng nghe trên loopback nội bộ (`127.0.0.1`), chặn truy cập trực tiếp từ mạng ngoài.
- Nginx trên cùng máy chủ vẫn có thể reverse proxy tới `127.0.0.1:8080` bình thường.

## 3. Áp dụng và kiểm tra
```bash
docker compose up -d
docker compose ps