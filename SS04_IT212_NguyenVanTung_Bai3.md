## **Phân tích**

Prompt “Mã này bị lỗi gì?” quá chung chung nên AI dễ chỉ kiểm tra lỗi cú pháp hoặc compile mà bỏ sót lỗi logic. Vì code chạy được nên cần cung cấp ca kiểm thử cụ thể để AI kiểm tra hành vi thực tế

## **Prompt tối ưu**

Đóng vai **Code Auditor**. Phân tích đoạn code tìm phần tử trùng lặp dưới đây bằng ca kiểm thử `arr = {1, 2, 3, 4}` (không có phần tử trùng nhưng hiện tại vẫn trả về `1`). Giải thích nguyên nhân lỗi logic và sửa lại bằng `HashSet` để giảm độ phức tạp từ `O(N²)` xuống `O(N)`

## **Mã nguồn Java đã sửa**

import java.util.HashSet;  
import java.util.Set;

public class DuplicateFinder {

    public static Integer findDuplicate(int\[\] arr) {  
        Set\<Integer\> seen \= new HashSet\<\>();

        for (int num : arr) {  
            if (\!seen.add(num)) {  
                return num;  
            }  
        }

        return null;  
    }  
}  
