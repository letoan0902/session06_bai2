# SESSION 06 - BÀI 2

## Thực hành Xây dựng Thuật toán Khuyến mãi Phức tạp

## 1. Tầm quan trọng của thứ tự tính toán

Trong nghiệp vụ tài chính, mỗi khoản giảm giá, thuế và phí đều có một cơ sở tính riêng. Nếu đổi thứ tự, cơ sở tính thuế hoặc mức giảm thành viên sẽ thay đổi, khiến số tiền cuối cùng sai lệch. Sai lệch này có thể gây thất thu, khiếu nại và khó đối soát kế toán. Vì vậy, thuật toán phải mô tả rõ thứ tự, công thức, quy tắc làm tròn và lưu các giá trị trung gian để có thể kiểm toán.

Kỹ thuật suy luận theo từng bước giúp AI kiểm tra lần lượt điều kiện áp dụng và phép tính. Trong triển khai thực tế, nên yêu cầu AI trình bày lời giải có thể kiểm chứng thay vì yêu cầu tiết lộ suy nghĩ nội bộ không quan sát được.

## 2. Prompt CoT đã thiết kế

````text
[VAI TRÒ]
Bạn là chuyên gia nghiệp vụ thương mại điện tử và Senior Java Developer, am hiểu kế toán, thuế và BigDecimal.

[BỐI CẢNH]
SpeedyCart cần tính tổng thanh toán theo đúng thứ tự: tổng giá gốc; giảm trực tiếp từng sản phẩm; coupon; chiết khấu thành viên; VAT; phí vận chuyển. Coupon chuẩn giảm 10% nhưng tối đa 100.000 VND và chỉ áp dụng nếu tổng sau giảm sản phẩm từ 500.000 VND. Ca dry-run dùng coupon cố định 50.000 VND, cũng có ngưỡng tối thiểu 500.000 VND. Gold giảm 5%, Platinum giảm 10% trên số tiền sau coupon. VAT 10% trên tiền sau mọi chiết khấu. Phí giao hàng là 30.000 VND cho tối đa 10 km, mỗi km tiếp theo thêm 5.000 VND; miễn phí nếu tiền sau chiết khấu và trước thuế lớn hơn 1.000.000 VND.

[NHIỆM VỤ]
1. Phân tích theo từng bước có thể kiểm chứng và xác định thứ tự đúng.
2. Viết công thức cho từng giá trị trung gian, nêu điều kiện coupon và miễn phí vận chuyển.
3. Dry-run: 2 sản phẩm A, giá 400.000 VND/sản phẩm, giảm trực tiếp 10%; 1 sản phẩm B giá 300.000 VND, không giảm; coupon cố định 50.000 VND, đơn tối thiểu 500.000 VND; thành viên Gold; khoảng cách 12 km.
4. Đối chiếu phép tính bằng một bảng giá trị trung gian.
5. Sinh class Java OrderCalculator hoàn chỉnh với calculateTotal(Order order), dùng BigDecimal, không dùng double, có validate input, quy tắc làm tròn và các model tối thiểu để hiểu được mã.

[RÀNG BUỘC]
- Trình bày lập luận nghiệp vụ ngắn gọn, có thể kiểm tra; không bỏ qua bước tính.
- Giảm sản phẩm tính trên từng dòng hàng.
- Loyalty tính sau coupon.
- VAT không tính trên phí vận chuyển trong giả định bài này.
- Ngưỡng miễn phí vận chuyển dùng toán tử lớn hơn, không phải lớn hơn hoặc bằng.
- Tiền VND làm tròn đến số nguyên bằng HALF_UP tại ranh giới xuất kết quả.
- Trả lời bằng tiếng Việt có dấu.

[ĐẦU RA]
A. Thứ tự và lý do
B. Công thức
C. Dry-run chi tiết
D. Mã Java hoàn chỉnh
E. Các ca biên cần kiểm thử
````

## 3. Minh chứng chạy thực tế với AI

````text
NGƯỜI DÙNG:
[VAI TRÒ]
Bạn là chuyên gia nghiệp vụ thương mại điện tử và Senior Java Developer, am hiểu kế toán, thuế và BigDecimal.

[BỐI CẢNH]
SpeedyCart cần tính tổng thanh toán theo đúng thứ tự: tổng giá gốc; giảm trực tiếp từng sản phẩm; coupon; chiết khấu thành viên; VAT; phí vận chuyển. Coupon chuẩn giảm 10% nhưng tối đa 100.000 VND và chỉ áp dụng nếu tổng sau giảm sản phẩm từ 500.000 VND. Ca dry-run dùng coupon cố định 50.000 VND, cũng có ngưỡng tối thiểu 500.000 VND. Gold giảm 5%, Platinum giảm 10% trên số tiền sau coupon. VAT 10% trên tiền sau mọi chiết khấu. Phí giao hàng là 30.000 VND cho tối đa 10 km, mỗi km tiếp theo thêm 5.000 VND; miễn phí nếu tiền sau chiết khấu và trước thuế lớn hơn 1.000.000 VND.

[NHIỆM VỤ]
1. Phân tích theo từng bước có thể kiểm chứng và xác định thứ tự đúng.
2. Viết công thức cho từng giá trị trung gian, nêu điều kiện coupon và miễn phí vận chuyển.
3. Dry-run: 2 sản phẩm A, giá 400.000 VND/sản phẩm, giảm trực tiếp 10%; 1 sản phẩm B giá 300.000 VND, không giảm; coupon cố định 50.000 VND, đơn tối thiểu 500.000 VND; thành viên Gold; khoảng cách 12 km.
4. Đối chiếu phép tính bằng một bảng giá trị trung gian.
5. Sinh class Java OrderCalculator hoàn chỉnh với calculateTotal(Order order), dùng BigDecimal, không dùng double, có validate input, quy tắc làm tròn và các model tối thiểu để hiểu được mã.

[RÀNG BUỘC]
- Trình bày lập luận nghiệp vụ ngắn gọn, có thể kiểm tra; không bỏ qua bước tính.
- Giảm sản phẩm tính trên từng dòng hàng.
- Loyalty tính sau coupon.
- VAT không tính trên phí vận chuyển trong giả định bài này.
- Ngưỡng miễn phí vận chuyển dùng toán tử lớn hơn, không phải lớn hơn hoặc bằng.
- Tiền VND làm tròn đến số nguyên bằng HALF_UP tại ranh giới xuất kết quả.
- Trả lời bằng tiếng Việt có dấu.

[ĐẦU RA]
A. Thứ tự và lý do
B. Công thức
C. Dry-run chi tiết
D. Mã Java hoàn chỉnh
E. Các ca biên cần kiểm thử

TRỢ LÝ AI:
A. Thứ tự và lý do

Thứ tự đúng là:
1. Tính tổng giá gốc để làm số liệu đối soát.
2. Trừ giảm giá trực tiếp của từng sản phẩm, vì đây là giá bán thực tế của mặt hàng.
3. Kiểm tra ngưỡng và áp dụng coupon trên tổng sau giảm sản phẩm.
4. Áp dụng chiết khấu thành viên trên tổng sau coupon.
5. Xác định miễn phí vận chuyển bằng tổng sau chiết khấu, trước thuế.
6. Tính VAT 10% trên tổng sau mọi chiết khấu.
7. Cộng VAT và phí vận chuyển để ra số tiền cuối cùng.

Thứ tự này ngăn coupon và loyalty cùng tính trên giá gốc, đồng thời giữ đúng cơ sở tính VAT theo đề bài. Việc xác định phí trước hay sau khi tính số VAT không làm đổi kết quả nếu phí không chịu VAT, nhưng điều kiện miễn phí bắt buộc dùng subtotal sau chiết khấu và trước thuế.

B. Công thức

Với mỗi dòng i:
- lineGross_i = unitPrice_i × quantity_i
- productDiscount_i = lineGross_i × productDiscountRate_i
- lineNet_i = lineGross_i - productDiscount_i

Toàn đơn:
- gross = tổng lineGross_i
- afterProductDiscount = tổng lineNet_i
- couponDiscount = 0 nếu afterProductDiscount < 500.000
- Coupon phần trăm: min(afterProductDiscount × 10%, 100.000)
- Coupon cố định trong dry-run: min(50.000, afterProductDiscount), nếu đạt ngưỡng
- afterCoupon = afterProductDiscount - couponDiscount
- loyaltyDiscount = afterCoupon × loyaltyRate
- discountedSubtotal = afterCoupon - loyaltyDiscount
- vat = discountedSubtotal × 10%
- shipping = 0 nếu discountedSubtotal > 1.000.000
- Nếu không miễn phí: shipping = 30.000 + max(distanceKm - 10, 0) × 5.000
- finalTotal = discountedSubtotal + vat + shipping

C. Dry-run chi tiết

1. Sản phẩm A: 400.000 × 2 = 800.000 VND.
2. Giảm trực tiếp A: 800.000 × 10% = 80.000 VND.
3. A sau giảm: 800.000 - 80.000 = 720.000 VND.
4. Sản phẩm B: 300.000 × 1 = 300.000 VND, không giảm.
5. Tổng giá gốc: 800.000 + 300.000 = 1.100.000 VND.
6. Tổng sau giảm sản phẩm: 720.000 + 300.000 = 1.020.000 VND.
7. 1.020.000 >= 500.000 nên coupon 50.000 hợp lệ.
8. Sau coupon: 1.020.000 - 50.000 = 970.000 VND.
9. Gold giảm 5%: 970.000 × 5% = 48.500 VND.
10. Sau mọi chiết khấu: 970.000 - 48.500 = 921.500 VND.
11. 921.500 không lớn hơn 1.000.000 nên không miễn phí vận chuyển.
12. Khoảng cách 12 km: 30.000 + (12 - 10) × 5.000 = 40.000 VND.
13. VAT: 921.500 × 10% = 92.150 VND.
14. Tổng cuối: 921.500 + 92.150 + 40.000 = 1.053.650 VND.

| Giá trị | Số tiền (VND) |
|---|---:|
| Tổng giá gốc | 1.100.000 |
| Giảm trực tiếp sản phẩm | 80.000 |
| Sau giảm sản phẩm | 1.020.000 |
| Coupon | 50.000 |
| Sau coupon | 970.000 |
| Loyalty Gold | 48.500 |
| Sau mọi chiết khấu | 921.500 |
| VAT | 92.150 |
| Phí vận chuyển | 40.000 |
| Tổng thanh toán | 1.053.650 |

D. Mã Java hoàn chỉnh

```java
package com.speedycart.order;

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.List;
import java.util.Objects;

public class OrderCalculator {
    private static final BigDecimal ZERO = BigDecimal.ZERO;
    private static final BigDecimal ONE_HUNDRED = new BigDecimal("100");
    private static final BigDecimal COUPON_MINIMUM = new BigDecimal("500000");
    private static final BigDecimal COUPON_CAP = new BigDecimal("100000");
    private static final BigDecimal FREE_SHIPPING_THRESHOLD = new BigDecimal("1000000");
    private static final BigDecimal BASE_SHIPPING = new BigDecimal("30000");
    private static final BigDecimal EXTRA_KM_FEE = new BigDecimal("5000");
    private static final BigDecimal VAT_RATE = new BigDecimal("0.10");

    public BigDecimal calculateTotal(Order order) {
        validate(order);

        BigDecimal afterProductDiscount = order.items().stream()
                .map(this::calculateLineNet)
                .reduce(ZERO, BigDecimal::add);

        BigDecimal couponDiscount = calculateCoupon(order.coupon(), afterProductDiscount);
        BigDecimal afterCoupon = afterProductDiscount.subtract(couponDiscount);

        BigDecimal loyaltyDiscount = afterCoupon
                .multiply(order.membershipTier().discountRate());
        BigDecimal discountedSubtotal = afterCoupon.subtract(loyaltyDiscount);

        BigDecimal vat = discountedSubtotal.multiply(VAT_RATE);
        BigDecimal shipping = calculateShipping(discountedSubtotal, order.distanceKm());

        return discountedSubtotal.add(vat).add(shipping)
                .setScale(0, RoundingMode.HALF_UP);
    }

    private BigDecimal calculateLineNet(OrderItem item) {
        BigDecimal gross = item.unitPrice().multiply(BigDecimal.valueOf(item.quantity()));
        BigDecimal discount = gross.multiply(item.productDiscountRate());
        return gross.subtract(discount);
    }

    private BigDecimal calculateCoupon(Coupon coupon, BigDecimal subtotal) {
        if (coupon == null || subtotal.compareTo(COUPON_MINIMUM) < 0) {
            return ZERO;
        }

        BigDecimal discount = switch (coupon.type()) {
            case FIXED -> coupon.value();
            case PERCENT -> subtotal.multiply(
                    coupon.value().divide(ONE_HUNDRED, 10, RoundingMode.HALF_UP));
        };

        if (coupon.type() == CouponType.PERCENT) {
            discount = discount.min(COUPON_CAP);
        }
        return discount.min(subtotal).max(ZERO);
    }

    private BigDecimal calculateShipping(BigDecimal discountedSubtotal,
                                         BigDecimal distanceKm) {
        if (discountedSubtotal.compareTo(FREE_SHIPPING_THRESHOLD) > 0) {
            return ZERO;
        }
        BigDecimal extraKm = distanceKm.subtract(BigDecimal.TEN).max(ZERO);
        return BASE_SHIPPING.add(extraKm.multiply(EXTRA_KM_FEE));
    }

    private void validate(Order order) {
        Objects.requireNonNull(order, "order không được null");
        if (order.items() == null || order.items().isEmpty()) {
            throw new IllegalArgumentException("Giỏ hàng không được rỗng");
        }
        if (order.membershipTier() == null) {
            throw new IllegalArgumentException("Hạng thành viên không được null");
        }
        if (order.distanceKm() == null || order.distanceKm().signum() < 0) {
            throw new IllegalArgumentException("Khoảng cách không hợp lệ");
        }
        for (OrderItem item : order.items()) {
            if (item == null || item.unitPrice() == null || item.unitPrice().signum() < 0
                    || item.quantity() <= 0 || item.productDiscountRate() == null
                    || item.productDiscountRate().signum() < 0
                    || item.productDiscountRate().compareTo(BigDecimal.ONE) > 0) {
                throw new IllegalArgumentException("Dòng sản phẩm không hợp lệ");
            }
        }
    }

    public record Order(List<OrderItem> items, Coupon coupon,
                        MembershipTier membershipTier, BigDecimal distanceKm) {}

    public record OrderItem(String productId, BigDecimal unitPrice, int quantity,
                            BigDecimal productDiscountRate) {}

    public record Coupon(CouponType type, BigDecimal value) {}

    public enum CouponType { FIXED, PERCENT }

    public enum MembershipTier {
        REGULAR("0.00"), GOLD("0.05"), PLATINUM("0.10");

        private final BigDecimal discountRate;

        MembershipTier(String discountRate) {
            this.discountRate = new BigDecimal(discountRate);
        }

        public BigDecimal discountRate() {
            return discountRate;
        }
    }
}
```

Mã giữ độ chính xác trong toàn bộ quá trình và chỉ làm tròn khi trả kết quả VND. Trong hệ thống thực tế, chính sách làm tròn cần được thống nhất với kế toán; có thể làm tròn từng loại discount nếu quy định pháp lý yêu cầu.

E. Các ca biên cần kiểm thử

1. Tổng sau giảm sản phẩm đúng 500.000 VND: coupon được áp dụng.
2. Tổng sau chiết khấu đúng 1.000.000 VND: chưa được miễn phí vì điều kiện là lớn hơn.
3. Coupon phần trăm vượt 100.000 VND: chỉ giảm 100.000 VND.
4. Khoảng cách dưới, bằng và trên 10 km.
5. Coupon lớn hơn subtotal, số tiền không được âm.
6. Order null, giỏ rỗng, số lượng âm và tỷ lệ giảm ngoài khoảng 0 đến 1.
````
