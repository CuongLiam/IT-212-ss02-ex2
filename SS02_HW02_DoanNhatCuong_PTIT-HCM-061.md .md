# BÀI 2: Tối ưu Prompt (Bảo mật thông tin nhạy cảm)

## Prompt sau khi tối ưu

Hãy viết một lớp Java `VNPayPaymentService` để thực hiện thanh toán qua VNPay. Tuyệt đối **không hardcode API Key hoặc bất kỳ thông tin nhạy cảm nào trong mã nguồn**. Hãy sử dụng `System.getenv()` để đọc khóa bí mật từ biến môi trường có tên `VNPAY_HASH_SECRET`. Đồng thời, hãy bổ sung logic kiểm tra nếu biến môi trường bị thiếu (`null` hoặc rỗng) thì ném ra `IllegalStateException` với thông báo phù hợp để đảm bảo hệ thống vận hành an toàn. Chỉ sử dụng giá trị lấy từ biến môi trường khi thực hiện xử lý thanh toán.

---

## Mã nguồn Java do AI sinh ra

```java
public class VNPayPaymentService {

    private static final String HASH_SECRET = System.getenv("VNPAY_HASH_SECRET");

    static {
        if (HASH_SECRET == null || HASH_SECRET.trim().isEmpty()) {
            throw new IllegalStateException(
                "Environment variable VNPAY_HASH_SECRET is missing or empty."
            );
        }
    }

    public void processPayment(double amount) {
        System.out.println("Processing VNPay payment...");
        System.out.println("Amount: " + amount);

        // Sử dụng HASH_SECRET để tạo chữ ký (signature)
        // và gửi yêu cầu thanh toán đến VNPay.
        // Không hardcode khóa bí mật trong mã nguồn.
    }
}
```