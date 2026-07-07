hãy đóng vai trò AI làm Code Auditor. nhiệm vụ của bạn là hãy test hàm findDuplicate dùng để kiểm tra phần tử trùng lặp: 
public static Integer findDuplicate(int[] arr) {

        for (int i = 0; i < arr.length; i++) {

            for (int j = i; j < arr.length; j++) {

                if (arr[i] == arr[j]) {

                    return arr[i];

                }

            }

        }

        return null;

    }
ví dụ: mảng {1, 2, 3, 4} nếu gặp lỗi logic hãy sửa lại mã nguồn bằng cách sử dụng cấu trúc dữ liệu HashSet để nâng cao hiệu năng từ độ phức tạp O(N2) xuống O(N)

Với vai trò AI Code Auditor, mình sẽ kiểm tra cả tính đúng (correctness) và hiệu năng (performance) của hàm findDuplicate.

1. Mã nguồn cần kiểm thử
public static Integer findDuplicate(int[] arr) {

    for (int i = 0; i < arr.length; i++) {

        for (int j = i; j < arr.length; j++) {

            if (arr[i] == arr[j]) {

                return arr[i];

            }

        }

    }

    return null;

}
2. Kiểm thử với ví dụ {1, 2, 3, 4}
Kết quả mong muốn

Mảng không có phần tử trùng lặp.

→ Hàm nên trả về:

null
Quá trình thực thi

Lần lặp đầu tiên:

i = 0
j = 0

So sánh:

arr[0] == arr[0]

tức là

1 == 1

Điều kiện đúng.

Ngay lập tức:

return arr[0];

Hàm trả về:

1
Kết quả thực tế
Input:

{1,2,3,4}

Output:

1
Kết quả mong muốn
null

➡ Đây là lỗi logic.

3. Nguyên nhân gốc rễ

Vòng lặp trong:

for (int j = i; j < arr.length; j++)

bắt đầu từ:

j = i

Nghĩa là phần tử luôn được so sánh với chính nó.

Ví dụ

arr[2] == arr[2]

luôn đúng.

Do đó hàm luôn trả về ngay phần tử đầu tiên của mảng.

4. Nếu vẫn dùng thuật toán hiện tại

Chỉ cần sửa:

for (int j = i + 1; j < arr.length; j++)

thì thuật toán sẽ hoạt động đúng.

public static Integer findDuplicate(int[] arr) {

    for (int i = 0; i < arr.length; i++) {

        for (int j = i + 1; j < arr.length; j++) {

            if (arr[i] == arr[j]) {

                return arr[i];

            }

        }

    }

    return null;

}
Nhược điểm

Độ phức tạp:

O(N²)

Với

100000 phần tử

có thể phải thực hiện gần:

10.000.000.000 phép so sánh

Hiệu năng sẽ rất kém.

5. Đề xuất cải tiến bằng HashSet

HashSet lưu các phần tử đã gặp.

Ý tưởng:

Nếu phần tử chưa xuất hiện → thêm vào HashSet.
Nếu phần tử đã tồn tại trong HashSet → đó chính là phần tử trùng lặp đầu tiên.

Mỗi thao tác tra cứu/thêm vào HashSet trung bình có độ phức tạp O(1).

Mã nguồn cải tiến
import java.util.HashSet;
import java.util.Set;

public static Integer findDuplicate(int[] arr) {

    Set<Integer> seen = new HashSet<>();

    for (int value : arr) {

        if (seen.contains(value)) {
            return value;
        }

        seen.add(value);
    }

    return null;
}
6. Kiểm thử
Input	Kết quả mong muốn	Kết quả
{1,2,3,4}	null	✅ null
{1,2,3,2}	2	✅ 2
{5,5,1,2}	5	✅ 5
{7}	null	✅ null
{}	null	✅ null
{4,1,6,3,6,2}	6	✅ 6
7. So sánh hai cách triển khai
Tiêu chí	Vòng lặp lồng nhau	HashSet
Đúng logic	Chỉ khi sửa j = i + 1	Đúng
Độ phức tạp thời gian	O(N²)	O(N) (trung bình)
Bộ nhớ phụ	O(1)	O(N)
Khả năng mở rộng với dữ liệu lớn	Kém	Tốt
8. Kết luận của Code Auditor
Lỗi logic: Vòng lặp trong bắt đầu từ j = i, khiến mỗi phần tử được so sánh với chính nó và hàm luôn trả về phần tử đầu tiên, ngay cả khi không có phần tử trùng lặp.
Sửa tối thiểu: Đổi thành j = i + 1 để loại bỏ lỗi so sánh với chính nó.
Giải pháp tối ưu: Sử dụng HashSet để theo dõi các phần tử đã gặp. Cách này giảm độ phức tạp thời gian từ O(N²) xuống O(N) (trung bình), phù hợp hơn với các mảng có kích thước lớn. Đổi lại, thuật toán sử dụng thêm O(N) bộ nhớ phụ.