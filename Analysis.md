# Phần 1 - Phân tích

**1. Tại sao Hibernate bắt buộc phải có `@Id`?**
Hibernate là một ORM framework (implement chuẩn JPA). Theo chuẩn JPA, mỗi Entity bắt buộc phải có một khóa chính (primary key) để xác định tính duy nhất của một đối tượng trong cơ sở dữ liệu cũng như trong bộ nhớ (persistence context). Nếu không khai báo `@Id`, Hibernate không thể quản lý trạng thái của đối tượng, không thể phân biệt nó với các đối tượng khác và sẽ ném ra lỗi "No identifier specified for entity".

**2. Cách cấu hình để tên bảng trong DB khác với tên Class trong Java?**
Mặc định, Hibernate lấy tên của class (Entity) làm tên của bảng tương ứng dưới cơ sở dữ liệu. Nếu quy định tên bảng khác biệt, ta sử dụng Annotation `@Table(name = "tên_bảng")` đặt ở ngay trên tầng class, dưới `@Entity`.
Ví dụ, trong trường hợp bảng là `medicines` nhưng class tên `Medicine`, ta cần cấu hình như sau:
```java
@Entity
@Table(name = "medicines")
public class Medicine {
    // ...
}
```
