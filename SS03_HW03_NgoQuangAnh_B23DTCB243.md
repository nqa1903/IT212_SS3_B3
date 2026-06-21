1. Phân tích lý do thất bại của prompt thô

Prompt "Code này có chạy được không?" quá chung chung nên AI thường chỉ kiểm tra cú pháp và khả năng biên dịch của chương trình. Prompt không yêu cầu AI phân tích các trường hợp biên (edge cases), không xác định vai trò kiểm thử và không nêu rõ cần tìm lỗi logic.

Do thiếu bối cảnh và ràng buộc, AI dễ kết luận rằng chương trình "chạy được" mà bỏ qua các lỗi như:

NullPointerException khi numbers == null.
ArithmeticException hoặc kết quả không hợp lệ khi danh sách rỗng (numbers.isEmpty()), vì phép chia cho số phần tử bằng 0 là trường hợp cần được xử lý.
2. Prompt tối ưu mới

Hãy đóng vai một Chuyên gia Kiểm thử (QA/Tester) Java nhiều kinh nghiệm. Nhiệm vụ của bạn là phân tích đoạn mã dưới đây để tìm các lỗi logic, đặc biệt là các trường hợp biên có thể làm chương trình bị lỗi hoặc trả về kết quả sai. Hãy kiểm tra các trường hợp như numbers == null, numbers.isEmpty() và các dữ liệu bất thường khác. Sau đó, sửa lại mã nguồn Java theo hướng an toàn, bổ sung xử lý ngoại lệ phù hợp và viết đầy đủ các JUnit test case để kiểm thử các trường hợp biên. Trình bày kết quả dưới dạng mã nguồn Java có chú thích ngắn gọn.

3. Mã nguồn Java đã sửa và JUnit Test
// AverageCalculator.java

import java.util.List;

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        if (numbers == null) {
            throw new IllegalArgumentException("Danh sách không được null.");
        }

        if (numbers.isEmpty()) {
            throw new IllegalArgumentException("Danh sách không được rỗng.");
        }

        int sum = 0;

        for (int num : numbers) {
            sum += num;
        }

        return (double) sum / numbers.size();
    }
}
// AverageCalculatorTest.java

import static org.junit.jupiter.api.Assertions.*;
import java.util.Arrays;
import java.util.Collections;
import org.junit.jupiter.api.Test;

public class AverageCalculatorTest {

    @Test
    void testCalculateAverage_NormalCase() {
        assertEquals(2.0,
                AverageCalculator.calculateAverage(Arrays.asList(1, 2, 3)),
                0.0001);
    }

    @Test
    void testCalculateAverage_NullList() {
        assertThrows(IllegalArgumentException.class,
                () -> AverageCalculator.calculateAverage(null));
    }

    @Test
    void testCalculateAverage_EmptyList() {
        assertThrows(IllegalArgumentException.class,
                () -> AverageCalculator.calculateAverage(Collections.emptyList()));
    }

    @Test
    void testCalculateAverage_OneElement() {
        assertEquals(10.0,
                AverageCalculator.calculateAverage(Arrays.asList(10)),
                0.0001);
    }

    @Test
    void testCalculateAverage_NegativeNumbers() {
        assertEquals(-2.0,
                AverageCalculator.calculateAverage(Arrays.asList(-1, -2, -3)),
                0.0001);
    }
}

Đoạn mã trên xử lý an toàn hai trường hợp biên (null và danh sách rỗng) bằng cách ném IllegalArgumentException. Bộ kiểm thử JUnit xác minh cả trường hợp bình thường và các trường hợp biên để đảm bảo hàm hoạt động đúng.
