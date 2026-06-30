# Bài 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn

## 1. Giải thích vì sao Prompt cũ thất bại

Prompt cũ:

> "Tìm lỗi và sửa code giúp tôi."

### Nguyên nhân thất bại

Prompt trên không cung cấp **Business Rule (Luật nghiệp vụ)** nên AI chỉ có thể phân tích dựa trên cú pháp và cấu trúc của mã nguồn.

Trong đoạn code:

```java
if (order.getTotalAmount() > 500000)
```

về mặt cú pháp và ngôn ngữ Java thì **không có lỗi**. Toán tử `>` hoàn toàn hợp lệ, vì vậy AI không có cơ sở để kết luận đây là lỗi.

Thay vào đó, AI thường tập trung vào các vấn đề dễ nhận thấy hơn như:

- Rút gọn `if-else` thành toán tử ba ngôi (`?:`).
- Tối ưu cú pháp.
- Định dạng lại mã nguồn.
- Đổi tên biến hoặc phương thức.

AI **không thể tự suy luận luật nghiệp vụ** nếu người dùng không cung cấp. Do đó, lỗi logic giữa `>` và `>=` sẽ dễ bị bỏ qua.

=> Đây là một ví dụ điển hình của việc **thiếu Context (Ngữ cảnh)** trong Prompt, dẫn đến AI không phát hiện được lỗi nghiệp vụ (Business Logic Bug).

---

# 2. Prompt nâng cao

```text
Đóng vai một Senior Java Developer có hơn 10 năm kinh nghiệm phát triển và bảo trì các hệ thống E-commerce.

## Nhiệm vụ

Phân tích đoạn mã Java dưới đây để tìm lỗi nghiệp vụ (Business Logic Bug) và thực hiện Refactor theo chuẩn Clean Code.

## Ngữ cảnh

Đây là chức năng kiểm tra điều kiện miễn phí vận chuyển (Freeship) của hệ thống TechShop.

## Business Rule

- Đơn hàng có tổng giá trị từ 500.000 VNĐ trở lên (>= 500000) sẽ được miễn phí vận chuyển.
- Đơn hàng dưới 500.000 VNĐ sẽ bị tính phí vận chuyển.

## Yêu cầu

1. Đối chiếu mã nguồn với Business Rule.
2. Xác định xem có lỗi logic hay không.
3. Giải thích nguyên nhân gây ra lỗi.
4. Sửa đúng toán tử nếu phát hiện sai.
5. Refactor toàn bộ hàm theo chuẩn Clean Code.
6. Loại bỏ các khối if-else dư thừa.
7. Không làm thay đổi nghiệp vụ sau khi sửa.
8. Sinh comment ngắn nếu cần.

## Định dạng đầu ra

Phần 1:
Giải thích lỗi.

Phần 2:
Mã nguồn Java sau khi Refactor.

Đây là đoạn code:

```java
public boolean isFreeShip(Order order) {
    if (order.getTotalAmount() > 500000) {
        return true;
    } else {
        return false;
    }
}
```

---

# 3. Kết quả AI Refactor

## Phần 1. Giải thích lỗi

Đoạn mã hiện tại sử dụng điều kiện:

```java
order.getTotalAmount() > 500000
```

Trong khi Business Rule quy định:

> Đơn hàng từ **500.000 VNĐ trở lên (>= 500000)** mới được miễn phí vận chuyển.

Điều này dẫn đến lỗi nghiệp vụ:

- Đơn hàng **500.001 VNĐ** → Được miễn phí (đúng).
- Đơn hàng **500.000 VNĐ** → Không được miễn phí (sai theo yêu cầu).

Nguyên nhân là sử dụng toán tử `>` thay vì `>=`.

Ngoài ra, cấu trúc `if-else` chỉ để trả về giá trị `true/false` là dư thừa và có thể rút gọn để mã nguồn ngắn gọn, dễ đọc hơn.

---

## Phần 2. Code sau khi Refactor

```java
/**
 * Kiểm tra đơn hàng có đủ điều kiện miễn phí vận chuyển hay không.
 *
 * Business Rule:
 * Đơn hàng có tổng giá trị từ 500.000 VNĐ trở lên sẽ được miễn phí vận chuyển.
 *
 * @param order Đơn hàng cần kiểm tra.
 * @return true nếu đủ điều kiện miễn phí vận chuyển, ngược lại trả về false.
 */
public boolean isFreeShip(Order order) {
    return order.getTotalAmount() >= 500000;
}
```

---

# 4. Kết luận

- Prompt cũ thất bại vì **không cung cấp Business Rule**, khiến AI không thể nhận biết lỗi logic giữa `>` và `>=`.
- Prompt mới đã áp dụng đầy đủ **5 thành phần của Prompt chuẩn**:
    - **Role**: Senior Java Developer.
    - **Task**: Phân tích lỗi và Refactor.
    - **Context**: Chức năng kiểm tra Freeship của TechShop.
    - **Constraint**: Đối chiếu Business Rule, sửa toán tử, loại bỏ `if-else` dư thừa, giữ nguyên nghiệp vụ.
    - **Output Format**: Giải thích lỗi trước, sau đó cung cấp mã nguồn Java đã Refactor.

- Kết quả sau Refactor:
    - Sửa đúng toán tử từ `>` thành `>=`.
    - Loại bỏ cấu trúc `if-else` không cần thiết.
    - Mã nguồn ngắn gọn, đúng nghiệp vụ và tuân thủ nguyên tắc Clean Code.