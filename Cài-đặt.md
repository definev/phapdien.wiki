# Server

## Bước 1: Tạo file `production.json` trong thư mục `env`

Tạo tệp `production.json` trong thư mục `env`. Tệp này sẽ chứa các cấu hình cần thiết cho server. Dưới đây là mô tả tổng quan về các trường chính trong `production.json`:

```json
{
  "OPENAI_API_KEYS": ["KEY-1", "KEY-2"],
  "PINECONE_API_KEY": "KEY_DEMO",
  "PINECONE_INDEX_NAME": "KEY_DEMO",
  "PINECONE_ENVIRONMENT": "KEY_DEMO",
  "PINECONE_PROJECT_ID": "KEY_DEMO"
}
```

## Bước 2: Chạy Server Local

Thực hiện lệnh sau để bắt đầu máy chủ local:

```bash
make start_local_server
```

## Bước 3: Crawl Dữ Liệu

Trong cửa sổ terminal mới, chạy lệnh sau để bắt đầu quá trình crawl dữ liệu. Lưu ý rằng quá trình này có thể mất một khoảng thời gian:

```bash
make crawling
```

## Bước 4: Chuyển Dữ Liệu Crawl Thành Map

Chuyển đổi dữ liệu crawl thô thành map bằng cách chạy lệnh sau:

```bash
make convert_crawl_data_to_map
```

## Bước 5: Tạo Tài Khoản Pinecone

Truy cập [Đăng Ký Pinecone](https://app.pinecone.io/?sessionType=signup) để tạo tài khoản.

## Bước 6: Thiết Lập Indexes trên Pinecone

1. Chọn mô hình "OpenAI".
2. Tạo các indexes như hình dưới đây:

![Thiết Lập Pinecone](assets/pinecone.png)

## Bước 7: Cấu Hình Thông Tin Pinecone

Điền `project_id`, `environment`, `api_key`, và `index_name` của Pinecone vào tệp `production.json`.

## Bước 8: Vector Hóa Dữ Liệu vào Pinecone

Chạy lệnh sau để đưa dữ liệu đã vector hóa vào Pinecone:

```bash
make pinecone_feeding
```

## Bước 9: Chạy Docker Local

Bật các container Docker local bằng lệnh sau:

```bash
make docker_up
```

## Bước 10: Truy Cập Tài Liệu API

Truy cập [http://localhost:7777/api_docs](http://localhost:7777/api_docs) để khám phá tài liệu API của server.

# UI Application

## Bước 1: Clone Dự Án

Clone dự án từ repository GitHub bằng cách chạy lệnh sau trong terminal hoặc command prompt:

```bash
git clone https://github.com/definev/phapdien.git
cd app
```

## Bước 2: Cài Đặt Các Dependencies

Chạy lệnh sau để cài đặt tất cả các dependencies và packages cần thiết cho dự án:

```bash
flutter pub get
```

## Bước 3: Cài Đặt Môi Trường

Đảm bảo rằng bạn đã kết nối server theo các bước tại [đây](../server/README.md)

Tạo tệp `local.json` trong thư mục `env`. Tệp này sẽ chứa các cấu hình cần thiết cho ứng dụng. Dưới đây là mô tả tổng quan về các trường chính trong `local.json`:

```json
{
  "BASE_URL": "http://localhost:7777"
}
```

## Bước 4: Chạy Ứng Dụng

### Chế Độ Debug

Chạy ứng dụng trong chế độ debug bằng lệnh:

```bash
flutter run
```

### Chế Độ Release

Chạy ứng dụng trong chế độ release bằng lệnh:

```bash
flutter run --release
```

#### Xuất File APK với Tất Cả Cấu Trúc Kiến Trúc

Để xuất file APK với tất cả các cấu trúc kiến trúc hỗ trợ, sử dụng lệnh:

```bash
flutter build apk
```