# MD05_SS17_Ex02 — Cấu hình Logstash nhận log JSON qua TCP 5000

## 1. Phân tích lỗi & Giải pháp
- **Nguyên nhân lỗi:** Input `tcp { port => 5000 }` mặc định dùng codec `plain`, khiến toàn bộ chuỗi JSON gửi từ Logback bị coi là một string thô nằm gọn trong trường `message`, không tách được các field (`level`, `app_name`, `orderId`, ...).
- **Khắc phục trong [`logstash/pipeline/logstash.conf`](./logstash/pipeline/logstash.conf):**
  ```conf
  input {
    tcp {
      port => 5000
      codec => json_lines
    }
  }
  ```
  *(Dùng `json_lines` vì mỗi log event kết thúc bằng ký tự xuống dòng `\n` khi truyền qua TCP).*

## 2. Hướng dẫn chạy & Kiểm thử
```bash
# 1. Khởi chạy Elasticsearch, Logstash và Kibana
docker compose up -d

# 2. Gửi 1 dòng log JSON mẫu qua cổng TCP 5000 (PowerShell)
$c = New-Object System.Net.Sockets.TcpClient("127.0.0.1", 5000)
$s = $c.GetStream()
$b = [System.Text.Encoding]::UTF8.GetBytes('{"app_name":"storex-backend","level":"INFO","message":"Order checkout succeeded","orderId":"ORD-1001"}' + "`n")
$s.Write($b, 0, $b.Length); $s.Flush(); $c.Close()

# 3. Kiểm tra dữ liệu đã được parse trên Elasticsearch
curl "http://localhost:9200/_search?q=ORD-1001&pretty"

# 4. Dọn dẹp sau kiểm thử
docker compose down -v
```

## 3. Kết quả kiểm chứng thực tế trên Elasticsearch
```json
{
  "_index" : "logstash-2026.12.14-000001",
  "_type" : "_doc",
  "_id" : "nzGucqIBlp3ILiNHdFVt",
  "_source" : {
    "@version" : "1",
    "message" : "Order checkout succeeded",
    "orderId" : "ORD-1001",
    "host" : "172.26.0.1",
    "port" : 57132,
    "level" : "INFO",
    "app_name" : "storex-backend",
    "@timestamp" : "2026-12-14T03:52:45.247Z"
  }
}
```
