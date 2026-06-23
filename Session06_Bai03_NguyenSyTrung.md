# BÀI 3: Refactor & Nâng cấp Giao dịch Đặt hàng

## Refinement Process - Robustness & Logging

### 1. Phân tích lỗ hổng nghiêm trọng của mã nguồn ban đầu

#### 1.1. Validation và tồn kho

- `order`, danh sách item, `productId`, `quantity`, `customerId` và `totalAmount` không được kiểm tra `null`/rỗng/không hợp lệ.
- `orElse(null)` khiến `product.setStock(...)` phát sinh `NullPointerException` thay vì lỗi nghiệp vụ sản phẩm không tồn tại.
- Không kiểm tra số lượng tồn kho. `stock - quantity` có thể âm, dẫn đến bán vượt tồn kho.
- Khi đơn có nhiều item, code trừ kho item đầu tiên rồi mới phát hiện item sau hết hàng. Không có bước kiểm tra toàn bộ trước khi mutate nên trạng thái có thể dở dang.
- Hai request đồng thời có thể cùng đọc một số lượng tồn kho cũ và cùng trừ kho. Cần optimistic locking hoặc `PESSIMISTIC_WRITE`; với nhiều sản phẩm, khóa theo thứ tự ID cố định giúp giảm deadlock.

#### 1.2. Tính nguyên tử và Payment Gateway

Không có `@Transactional`, nên lỗi ở payment gateway hoặc lưu order có thể xảy ra sau khi một phần kho đã được lưu. Hệ quả là kho bị trừ nhưng đơn không tồn tại, hoặc tiền đã bị charge nhưng database rollback.

`@Transactional` chỉ bảo vệ các thao tác cùng resource manager của database. Nó **không** biến lời gọi HTTP đến Payment Gateway thành cùng một transaction ACID. Nếu gateway báo lỗi đã xác nhận, service có thể ném runtime exception để database rollback kho. Nhưng nếu gateway timeout sau khi đã charge, trạng thái thanh toán là chưa biết; không nên tự động charge lại hoặc coi là thất bại. Hệ thống Production cần idempotency key, order/payment state machine, outbox/saga và job reconciliation.

#### 1.3. Exception và Logging

Code không dùng `OutOfStockException`, `ProductNotFoundException` hay `PaymentFailedException`, nên tầng API không thể trả response nghiệp vụ rõ ràng. Không được bắt `Exception` chung rồi nuốt lỗi; exception runtime phải được ném tiếp để Spring rollback transaction.

Không có correlation ID, log bắt đầu, reserve kho, payment, thành công hay thất bại. Điều này làm incident investigation rất khó. Log chỉ nên có `orderId`/correlation ID/số item/trạng thái; không ghi card data, token payment hoặc dữ liệu cá nhân nhạy cảm.

### 2. Chuỗi Prompt Cải tiến đầu ra

#### Vòng 1 - Robustness

```text
Bạn là Java Senior Developer review dịch vụ đặt hàng e-commerce. Hãy refactor
OrderPlacementService hiện tại theo mục tiêu Robustness trước khi tối ưu style.

Yêu cầu:
1. Validate order, customerId, totalAmount, items, productId và quantity.
2. Không dùng orElse(null). Khi không tìm thấy product, ném
   ProductNotFoundException.
3. Trước khi trừ bất kỳ kho nào, phải tải và kiểm tra toàn bộ item. Nếu stock
   bằng 0 hoặc quantity lớn hơn stock, ném OutOfStockException và không thay
   đổi product nào.
4. Dùng BigDecimal cho totalAmount; amount phải lớn hơn 0.
5. Tách validateOrder, loadProducts, validateAvailability, reserveStock và
   chargePayment thành method có tên rõ ràng.
6. Nếu Payment Gateway báo giao dịch thất bại đã xác nhận, bắt
   PaymentGatewayException và ném PaymentFailedException có nguyên nhân gốc.
7. Custom exception kế thừa RuntimeException; không bắt Exception chung,
   không nuốt lỗi và không log token/card data.

Trước code, liệt kê invariant của use case. Sau đó sinh các exception và
OrderPlacementService Java hoàn chỉnh. Chưa cần @Transactional ở vòng này.
```

#### Vòng 2 - Maintainability & Clean Code

```text
Tiếp tục từ kết quả Vòng 1 với vai trò Spring Boot Architect. Hãy cải tiến
OrderPlacementService theo chuẩn maintainability và ACID dữ liệu nội bộ.

Yêu cầu:
1. Dùng @Service, constructor injection bằng Lombok @RequiredArgsConstructor
   và @Slf4j.
2. Đặt public placeOrder trong @Transactional. PaymentFailedException và các
   lỗi nghiệp vụ phải được ném tiếp để Spring rollback inventory/order ở DB.
3. InventoryRepository phải đọc product bằng PESSIMISTIC_WRITE. Gom quantity
   trùng product và khóa theo productId tăng dần để tránh oversell/deadlock.
4. Kiểm tra tất cả stock trước khi decrement. Entity Product có hành vi
   decreaseStock/restoreStock thay vì setStock trực tiếp.
5. Log INFO cho bắt đầu, reserve inventory và thành công; log ERROR khi
   payment thất bại hoặc lỗi hệ thống. Dùng correlationId/transactionId,
   không log dữ liệu payment nhạy cảm.
6. Trả lời rõ giới hạn: @Transactional không rollback payment HTTP bên ngoài.
   Dùng idempotency key khi charge và nêu hướng saga/outbox/reconciliation cho
   timeout không rõ gateway đã charge hay chưa.

Xuất repository contract, service và giải thích transaction/locking/logging.
```

#### Vòng 3 - Context-specific Tuning và Test

```text
Tiếp tục từ phiên bản Vòng 2. Hãy hoàn thiện use case đặt hàng bằng Java 17,
Spring Boot 3, Lombok, JUnit 5 và Mockito.

Yêu cầu:
1. placeOrder trả về OrderPlacementResult bất biến gồm orderId, correlationId,
   status, totalAmount và placedAt. Tạo enum OrderPlacementStatus.PAID.
2. Giữ @Transactional, PESSIMISTIC_WRITE, khóa product theo ID tăng dần,
   BigDecimal validation, OutOfStockException, PaymentFailedException và log.
3. Khi PaymentGatewayException xảy ra, khôi phục trạng thái Product trong bộ
   nhớ trước khi rethrow PaymentFailedException; transaction DB vẫn rollback.
4. Viết JUnit test Mockito cho payment thất bại. Test phải xác nhận:
   - PaymentFailedException được ném.
   - Product đã decreaseStock rồi được restoreStock với đúng quantity.
   - OrderRepository.save không được gọi.
   - Không có exception bị nuốt.
5. Nêu rõ unit test không tự chứng minh rollback database vì không chạy Spring
   transaction thật; đề xuất integration test với DB thật.
6. Code chia đúng file, import đầy đủ, không pseudo-code và không log token/
   card data.

Cuối cùng nêu giới hạn distributed transaction với cổng thanh toán và cách
xử lý timeout trạng thái không xác định ở Production.
```

### 3. Minh chứng chạy thực tế: Text log phản hồi ở lượt cuối

> Log dưới đây là toàn bộ phản hồi của lượt refinement cuối, thực hiện bằng LLM tương đương sau hai lượt Robustness và Maintainability.

````markdown
**Người dùng:**

Tiếp tục từ phiên bản đã có validation, custom exception, @Transactional,
PESSIMISTIC_WRITE và @Slf4j. Hãy hoàn thiện bằng Java 17, Spring Boot 3,
Lombok, JUnit 5, Mockito: trả về `OrderPlacementResult`, dùng correlation ID,
và viết test payment thất bại. Khi `PaymentGatewayException` xảy ra, ném
`PaymentFailedException`, Product phải được `restoreStock`, `OrderRepository`
không được save. Giữ lock theo product ID tăng dần và nêu giới hạn rollback
với gateway ngoài.

**AI:**

Thiết kế này bảo đảm tính nguyên tử cho inventory và order trong database: mọi exception nghiệp vụ đều là `RuntimeException`, nên Spring sẽ rollback transaction. Quantity trùng product được gom trong `TreeMap`; product được tải với `PESSIMISTIC_WRITE` theo thứ tự ID tăng dần, sau đó tất cả stock được kiểm tra trước khi có decrement.

Lời gọi Payment Gateway dùng `correlationId` như idempotency key. Khi gateway xác nhận charge thất bại, code khôi phục state entity trong bộ nhớ, log ERROR và ném `PaymentFailedException`. Database transaction cũng rollback. Trường hợp timeout chưa biết gateway đã charge hay chưa phải chuyển sang trạng thái `PAYMENT_PENDING` và reconciliation; không được coi đó là failed rồi charge lại.

```java
// OrderPlacementStatus.java
package com.speedycart.order;

public enum OrderPlacementStatus {
    PAID
}

// OrderPlacementResult.java
package com.speedycart.order;

import java.math.BigDecimal;
import java.time.Instant;

public record OrderPlacementResult(
        Long orderId,
        String correlationId,
        OrderPlacementStatus status,
        BigDecimal totalAmount,
        Instant placedAt) {
}

// ProductNotFoundException.java
package com.speedycart.order;

public class ProductNotFoundException extends RuntimeException {
    public ProductNotFoundException(Long productId) {
        super("Product not found: " + productId);
    }
}

// OutOfStockException.java
package com.speedycart.order;

public class OutOfStockException extends RuntimeException {
    public OutOfStockException(Long productId, int requested, int available) {
        super("Insufficient stock for product " + productId
                + ": requested=" + requested + ", available=" + available);
    }
}

// PaymentGatewayException.java
package com.speedycart.order;

public class PaymentGatewayException extends RuntimeException {
    public PaymentGatewayException(String message) {
        super(message);
    }
}

// PaymentFailedException.java
package com.speedycart.order;

public class PaymentFailedException extends RuntimeException {
    public PaymentFailedException(String correlationId, Throwable cause) {
        super("Payment failed for correlationId=" + correlationId, cause);
    }
}

// InventoryRepository.java
package com.speedycart.order;

import java.util.Optional;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.repository.query.Param;
import jakarta.persistence.LockModeType;
import org.springframework.data.jpa.repository.Query;

public interface InventoryRepository extends JpaRepository<Product, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select p from Product p where p.id = :productId")
    Optional<Product> findByIdForUpdate(@Param("productId") Long productId);
}

// PaymentGateway.java
package com.speedycart.order;

import java.math.BigDecimal;

public interface PaymentGateway {
    void charge(String customerId, BigDecimal amount, String idempotencyKey)
            throws PaymentGatewayException;
}

// OrderPlacementService.java
package com.speedycart.order;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.UUID;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
@Slf4j
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    @Transactional
    public OrderPlacementResult placeOrder(Order order) {
        String correlationId = UUID.randomUUID().toString();
        validateOrder(order);

        log.info(
                "Order placement started: correlationId={}, itemCount={}",
                correlationId,
                order.getItems().size());

        List<StockReservation> reservations = reserveInventory(order);

        try {
            log.info(
                    "Inventory reserved: correlationId={}, productCount={}",
                    correlationId,
                    reservations.size());
            paymentGateway.charge(
                    order.getCustomerId(), order.getTotalAmount(), correlationId);
        } catch (PaymentGatewayException exception) {
            restoreInventory(reservations);
            log.error(
                    "Payment failed; inventory restored: correlationId={}",
                    correlationId,
                    exception);
            throw new PaymentFailedException(correlationId, exception);
        }

        order.markPaid(correlationId);
        Order savedOrder = orderRepository.save(order);

        OrderPlacementResult result = new OrderPlacementResult(
                savedOrder.getId(),
                correlationId,
                OrderPlacementStatus.PAID,
                savedOrder.getTotalAmount(),
                Instant.now());

        log.info(
                "Order placement completed: correlationId={}, orderId={}, status={}",
                correlationId,
                result.orderId(),
                result.status());
        return result;
    }

    private void validateOrder(Order order) {
        if (order == null || order.getItems() == null
                || order.getItems().isEmpty()) {
            throw new IllegalArgumentException("Order must contain items");
        }
        if (order.getCustomerId() == null
                || order.getCustomerId().trim().isEmpty()) {
            throw new IllegalArgumentException("Customer ID is required");
        }
        if (order.getTotalAmount() == null
                || order.getTotalAmount().compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException(
                    "Order total amount must be greater than zero");
        }

        for (OrderItem item : order.getItems()) {
            if (item == null || item.getProductId() == null
                    || item.getQuantity() <= 0) {
                throw new IllegalArgumentException("Invalid order item");
            }
        }
    }

    private List<StockReservation> reserveInventory(Order order) {
        Map<Long, Integer> quantitiesByProduct = new TreeMap<>();
        for (OrderItem item : order.getItems()) {
            quantitiesByProduct.merge(
                    item.getProductId(), item.getQuantity(), Math::addExact);
        }

        List<StockReservation> reservations = new ArrayList<>();
        for (Map.Entry<Long, Integer> entry : quantitiesByProduct.entrySet()) {
            Product product = inventoryRepository
                    .findByIdForUpdate(entry.getKey())
                    .orElseThrow(() -> new ProductNotFoundException(entry.getKey()));
            reservations.add(new StockReservation(product, entry.getValue()));
        }

        // Validate all products first so no item is decremented before a later
        // item is discovered to be out of stock.
        for (StockReservation reservation : reservations) {
            if (reservation.product().getStock() < reservation.quantity()) {
                throw new OutOfStockException(
                        reservation.product().getId(),
                        reservation.quantity(),
                        reservation.product().getStock());
            }
        }

        for (StockReservation reservation : reservations) {
            reservation.product().decreaseStock(reservation.quantity());
        }
        inventoryRepository.saveAll(reservations.stream()
                .map(StockReservation::product)
                .toList());

        return reservations;
    }

    private void restoreInventory(List<StockReservation> reservations) {
        for (StockReservation reservation : reservations) {
            reservation.product().restoreStock(reservation.quantity());
        }
    }

    private record StockReservation(Product product, int quantity) {
    }
}
```

`Product` là JPA entity có `getId()`, `getStock()`, `decreaseStock(int)` và `restoreStock(int)`. Hai method cuối phải kiểm tra invariant của entity, không cho stock âm. `Order` có `getItems()`, `getCustomerId()`, `getTotalAmount()`, `markPaid(String)` và `getId()`. Các class này thuộc domain hiện có nên không thay đổi ở refinement này.

```java
// OrderPlacementServiceTest.java
package com.speedycart.order;

import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.Mockito.doThrow;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;
    @Mock
    private PaymentGateway paymentGateway;
    @Mock
    private OrderRepository orderRepository;
    @Mock
    private Order order;
    @Mock
    private OrderItem orderItem;
    @Mock
    private Product product;

    private OrderPlacementService service;

    @BeforeEach
    void setUp() {
        service = new OrderPlacementService(
                inventoryRepository, paymentGateway, orderRepository);
    }

    @Test
    void placeOrderShouldRestoreInventoryAndThrowWhenPaymentFails() {
        BigDecimal amount = new BigDecimal("350000");

        when(order.getItems()).thenReturn(List.of(orderItem));
        when(order.getCustomerId()).thenReturn("customer-123");
        when(order.getTotalAmount()).thenReturn(amount);
        when(orderItem.getProductId()).thenReturn(10L);
        when(orderItem.getQuantity()).thenReturn(2);
        when(inventoryRepository.findByIdForUpdate(10L))
                .thenReturn(Optional.of(product));
        when(product.getId()).thenReturn(10L);
        when(product.getStock()).thenReturn(5);

        doThrow(new PaymentGatewayException("Card declined"))
                .when(paymentGateway)
                .charge(eq("customer-123"), eq(amount), anyString());

        assertThrows(
                PaymentFailedException.class,
                () -> service.placeOrder(order));

        verify(product).decreaseStock(2);
        verify(product).restoreStock(2);
        verify(orderRepository, never()).save(any(Order.class));
    }
}
```

Test Mockito xác nhận exception được ném, không bị nuốt; code đã reserve rồi restore đúng quantity và không lưu order khi payment thất bại. Đây là unit test, nên `@Transactional` không thực sự chạy proxy/database. Cần bổ sung integration test với Spring + database thật để tạo payment failure sau khi inventory bị dirty, commit transaction và chứng minh stock trong database vẫn bằng giá trị ban đầu.

Không có transaction ACID xuyên Payment Gateway HTTP. Nếu `charge` timeout, gateway có thể đã charge nhưng client chưa nhận response. Production cần lưu payment attempt với idempotency key, đánh dấu `PAYMENT_PENDING`, gọi API query status của gateway hoặc nhận webhook, sau đó confirm/release reservation bằng saga/outbox. Không retry charge ngẫu nhiên trong request đồng bộ.
````

### 4. Kết luận

Refinement chain tạo ra ba lớp bảo vệ: validation và exception nghiệp vụ, transaction/locking/logging cho dữ liệu nội bộ, rồi chuẩn hóa result và test regression. Bản cuối đáp ứng yêu cầu rollback kho khi gateway xác nhận thất bại, nhưng cũng nêu đúng giới hạn quan trọng: payment qua mạng cần idempotency và reconciliation, không thể được `@Transactional` của Spring tự động rollback như database.
