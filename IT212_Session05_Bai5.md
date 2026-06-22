# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt cho Bộ Giới hạn Tần suất - Rate Limiter)

## 1. Ý đồ thiết kế quy trình 3 bước
Quy trình được thiết kế nhằm đi từ tư duy kiến trúc đến triển khai thực tế trên hệ thống phân tán:
* **Bước 1 (Chọn giải pháp):** Đánh giá các thuật toán để tìm ra sự cân bằng giữa tính đơn giản và hiệu năng.
* **Bước 2 (Nâng cấp kiến trúc):** Đối mặt với vấn đề đồng bộ dữ liệu trong hệ thống phân tán, từ đó đưa ra giải pháp tập trung hóa qua Redis.
* **Bước 3 (Hiện thực hóa bằng CoT):** Thiết kế mã nguồn có tính chống chịu lỗi (Fault-tolerant) thông qua cơ chế Fallback, đảm bảo hệ thống không bị "chết" khi Redis gặp sự cố.

---

## 2. Chuỗi 3 lượt Prompt tương tác

### Lượt 1: Tư vấn thuật toán (Multiple Options & Trade-offs)
"Bạn là chuyên gia System Design. Tôi cần thiết kế Rate Limiter cho API (100 req/phút). Hãy so sánh ưu/nhược điểm của thuật toán Fixed Window và Token Bucket trong môi trường Java. Thuật toán nào tối ưu hơn cho hệ thống yêu cầu tính chính xác cao?"

### Lượt 2: Phân tích kiến trúc phân tán (What-if Distributed Scenario)
"Giả định hệ thống mở rộng lên 3 máy chủ chạy song song. Nếu dùng biến đếm cục bộ trong RAM của từng máy, logic Rate Limit sẽ bị sai lệch. Hãy giải thích tại sao cách tiếp cận này thất bại? Đề xuất giải pháp sử dụng Redis làm kho lưu trữ tập trung và giải thích tại sao Redis lại là lựa chọn tối ưu."

### Lượt 3: Hiện thực hóa với cấu trúc CoT (Code Generation)
"Hãy đóng vai Senior Java Developer. Sử dụng Spring Data Redis để triển khai Rate Limiter cho cụm server. Yêu cầu:
1. Sử dụng kỹ thuật Chain-of-thought: Phân tích luồng xử lý dữ liệu trước khi viết code.
2. Viết mã nguồn Spring Boot hoàn chỉnh.
3. Cơ chế Fallback: Thiết kế để nếu Redis sập, hệ thống vẫn vận hành bình thường (cho phép truy cập) và ghi log cảnh báo bằng @Slf4j."

---

## 3. Minh chứng thực tế (Log chat tổng hợp)



### Kết quả Bước 1: So sánh thuật toán
* **Fixed Window:** Dễ cài đặt, nhưng gây ra "lỗ hổng" tại điểm chuyển giao cửa sổ thời gian (traffic có thể dồn vào cuối cửa sổ này và đầu cửa sổ kia).
* **Token Bucket:** Cho phép "burst traffic" (bùng nổ lưu lượng) một cách kiểm soát, giúp API phản hồi mượt mà hơn. *Kết luận:* Token Bucket phù hợp hơn cho các hệ thống API hiện đại.

### Kết quả Bước 2: Giải pháp phân tán
* **Thất bại của Local Memory:** Mỗi máy chủ giữ một bộ đếm riêng, dẫn đến tổng số request thực tế vượt xa giới hạn 100/phút khi cộng dồn từ 3 server.
* **Redis làm giải pháp:** Redis hoạt động theo cơ chế Single-threaded và Atomic, giúp việc cập nhật bộ đếm từ 3 server khác nhau trở nên nhất quán tuyệt đối.

### Kết quả Bước 3: Mã nguồn tối ưu (Redis + Fallback)
```java
@Service
@Slf4j
@RequiredArgsConstructor
public class RateLimiterService {
    private final RedisTemplate<String, String> redisTemplate;

    public boolean isAllowed(String apiKey) {
        String key = "rate:" + apiKey;
        try {
            // Bước phân tích CoT: Tăng giá trị key -> Kiểm tra nếu là 1 (key mới) thì set Expire -> So sánh với giới hạn
            Long count = redisTemplate.opsForValue().increment(key);
            if (count == 1) redisTemplate.expire(key, 60, TimeUnit.SECONDS);
            
            return count <= 100;
        } catch (Exception e) {
            // Cơ chế Fallback: Nếu Redis lỗi, ưu tiên sự sẵn sàng của hệ thống (Availability over Consistency)
            log.error("Redis không khả dụng, kích hoạt Fallback: Cho phép truy cập", e);
            return true; 
        }
    }
}