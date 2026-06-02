# Phân tích: Vì sao không dùng System.out.println() trên Production

- Không lưu trữ tập trung:
    - System.out.println() chỉ in ra console, khi server restart hoặc log bị xoá thì mất toàn bộ lịch sử lỗi.
    - Khó truy vết lỗi thực tế trên môi trường Production.

- Không phân loại mức độ log:
    - Không có level như INFO, WARN, ERROR.
    - Khó lọc log khi hệ thống lớn hoặc có nhiều request đồng thời.

- Không hỗ trợ monitoring và logging chuyên nghiệp:
    - Không thể dễ dàng tích hợp với ELK, Grafana, Splunk,...
    - e.printStackTrace() làm log rối, khó đọc và ảnh hưởng hiệu năng hệ thống.