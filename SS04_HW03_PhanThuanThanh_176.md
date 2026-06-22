## BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện lỗi logic lặp)

### 1. Phân tích lý do prompt thô ("Mã này bị lỗi gì?") dễ bỏ sót lỗi
Một prompt chung chung như "Mã này bị lỗi gì?" thường khiến AI ưu tiên rà soát các lỗi về mặt cú pháp (Syntax errors) hoặc các lỗi có nguy cơ gây sập chương trình (Runtime Exceptions như NullPointerException, IndexOutOfBounds).
Đoạn mã gốc hoàn toàn hợp lệ về cú pháp, biên dịch thành công và chạy mượt mà không văng lỗi. Nếu không cung cấp bối cảnh về mục tiêu nghiệp vụ hoặc ca kiểm thử (test case) cụ thể, AI có thể tự diễn giải lầm tưởng rằng việc so sánh phần tử với chính nó là "chủ đích" của lập trình viên, từ đó bỏ qua hoàn toàn lỗi logic lặp sai chỉ số bên trong.

### 2. Nội dung Prompt tối ưu mới thiết kế
"**[Role]** Hãy đóng vai trò là một Chuyên gia Đánh giá Mã nguồn (Code Auditor) chuyên nghiệp.
**[Context]** Tôi có một hàm `findDuplicate` bằng Java với mục tiêu tìm phần tử trùng lặp đầu tiên trong mảng. Tuy nhiên, logic đang bị sai. Ví dụ: với ca kiểm thử là mảng `{1, 2, 3, 4}` (hoàn toàn không có phần tử trùng lặp), hàm vẫn trả về kết quả là `1`.
**[Goal]** Nhiệm vụ của bạn là chỉ ra điểm sai trong logic vòng lặp hiện tại, sau đó viết lại mã nguồn để sửa lỗi này.
**[Constraint]** Thay vì sửa lại vòng lặp lồng nhau cũ, bạn bắt buộc phải tái cấu trúc hàm này bằng cách sử dụng cấu trúc dữ liệu `HashSet`. Yêu cầu này nhằm tối ưu hóa hiệu năng, giảm độ phức tạp thuật toán từ `O(N^2)` xuống `O(N)`.
**[Format]** Trình bày ngắn gọn điểm sai logic, sau đó cung cấp mã nguồn Java hoàn chỉnh đã tối ưu trong khối markdown."

---

### 3. Minh chứng đoạn hội thoại chạy thử nghiệm với AI (Phản hồi của AI)
```text
**1. Phân tích lỗi logic vòng lặp:**
Lỗi trong đoạn code gốc nằm ở điều kiện khởi tạo của vòng lặp bên trong: `for (int j = i; j < arr.length; j++)`. Vì `j` bắt đầu bằng `i`, ngay ở lần lặp đầu tiên, lệnh `if (arr[i] == arr[j])` thực chất là đang so sánh `arr[0] == arr[0]`. Điều này luôn luôn trả về `true`, khiến hàm lập tức kết thúc và trả về phần tử đầu tiên của mảng bất kể mảng có giá trị trùng lặp hay không. Đúng ra `j` phải bắt đầu từ `i + 1`.

**2. Mã nguồn Java tối ưu sử dụng HashSet (Độ phức tạp O(N)):**
Để giải quyết bài toán hiệu quả hơn, chúng ta sẽ dùng `HashSet` để lưu trữ các phần tử đã duyệt qua. Việc tra cứu phần tử trong `HashSet` chỉ mất thời gian trung bình là `O(1)`, giúp tổng thời gian thuật toán giảm xuống còn `O(N)`.

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {
    
    /**
     * Tìm phần tử trùng lặp đầu tiên trong mảng.
     * Sử dụng HashSet để tối ưu hiệu năng đạt O(N).
     */
    public static Integer findDuplicate(int[] arr) {
        // Kiểm tra mảng rỗng hoặc null
        if (arr == null || arr.length == 0) {
            return null;
        }

        Set<Integer> seen = new HashSet<>();
        
        for (int num : arr) {
            // Nếu phần tử đã tồn tại trong Set, đây chính là phần tử trùng lặp đầu tiên
            if (seen.contains(num)) {
                return num;
            }
            // Nếu chưa tồn tại, thêm vào Set để kiểm tra cho các vòng lặp sau
            seen.add(num);
        }
        
        // Trả về null nếu duyệt hết mảng mà không tìm thấy phần tử trùng
        return null;
    }
}