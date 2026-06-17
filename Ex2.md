# BÀI TẬP 2: TỐI ƯU PROMPT (GIẢI NGHĨA LOGIC CODE JAVA)
## Môn học: AI Application | Lesson 2

---

### 1. Nội dung Prompt sau khi tối ưu

> "Hãy giải thích ngắn gọn các điều kiện rẽ nhánh logic và ý nghĩa kết quả đầu ra (Return Value) của hàm `checkLevel` trong đoạn code Java dưới đây dưới dạng danh sách gạch đầu dòng."

---

### 2. Đoạn phản hồi nhận được từ AI sau khi chạy thử

Dưới đây là phần giải thích logic của hàm `checkLevel` dựa trên các điều kiện rẽ nhánh và kết quả đầu ra:

* **Điều kiện rẽ nhánh thứ nhất (`points >= 1000`):** Nếu tham số điểm số tích lũy (`points`) đầu vào của khách hàng đạt từ `1000` điểm trở lên, hàm sẽ lập tức kết thúc và trả về kết quả đầu ra là chuỗi `"VIP"`, biểu thị cho hạng thành viên cao cấp.
* **Điều kiện mặc định (Các trường hợp còn lại):** Nếu điểm tích lũy của khách hàng nhỏ hơn `1000` (không thỏa mãn điều kiện trên), luồng xử lý sẽ bỏ qua khối lệnh `if` và chạy xuống dòng lệnh cuối cùng để trả về kết quả đầu ra là chuỗi `"Standard"`, biểu thị cho hạng thành viên phổ thông.
