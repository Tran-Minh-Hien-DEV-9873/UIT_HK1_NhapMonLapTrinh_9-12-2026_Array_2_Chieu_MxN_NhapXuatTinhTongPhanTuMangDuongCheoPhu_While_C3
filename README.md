# Mảng hai chiều MxN – Nhập, xuất và tính tổng các phần tử trên đường chéo phụ (While – Cách 3 – 1 Loop)

## Thông tin bài tập

- **Trường:** UIT – Đại học Công nghệ Thông tin.
- **Học kỳ:** HK1.
- **Môn học:** Nhập môn lập trình.
- **Ngày thực hành:** 09/12/2026.
- **Ngôn ngữ:** C.

## Yêu cầu bài toán

- Nhập số dòng m và số cột n.
- Nhập giá trị các phần tử trong mảng hai chiều.
- Xuất mảng hai chiều ra màn hình dưới dạng ma trận.
- Xác định các phần tử nằm trên đường chéo phụ.
- Truy cập trực tiếp các phần tử trên đường chéo phụ bằng công thức a[i][n - i - 1].
- Tính và xuất tổng các phần tử trên đường chéo phụ bằng một vòng lặp while.
- Loại bỏ câu lệnh điều kiện if trong quá trình tính tổng.
- Tối ưu thuật toán so với Cách 1 và Cách 2 sử dụng hai vòng lặp lồng nhau.

## Kiến thức áp dụng

- Mảng hai chiều (Two-Dimensional Array).
- Vòng lặp while (While Loop).
- Vòng lặp while lồng nhau (Nested While Loop).
- Chỉ số dòng (Row Index).
- Chỉ số cột (Column Index).
- Đường chéo phụ (Secondary Diagonal).
- Phép cộng dồn (Accumulation).
- Truy cập trực tiếp phần tử (Direct Access).
- Tối ưu hóa thuật toán (Algorithm Optimization).
- Độ phức tạp thuật toán (Algorithm Complexity).

## Thuật toán tính tổng các phần tử trên đường chéo phụ

```c
int tong = 0;

i = 0;
while (i < n)
{
    tong = tong + a[i][n - i - 1];
    i++;
}

printf("%d", tong);
```

Thuật toán trên yêu cầu số dòng m lớn hơn hoặc bằng số cột n và kích thước mảng hợp lệ.

## Công thức xác định đường chéo phụ

**Điều kiện toán học:**

```c
i + j == n - 1
```

Từ điều kiện trên, suy ra:

```c
j = n - i - 1
```

**Công thức truy cập trực tiếp phần tử:**

```c
a[i][n - i - 1]
```

Trong đó:

- i là chỉ số dòng.
- j là chỉ số cột.
- n là tổng số cột của mảng.
- n - 1 là chỉ số cột cuối cùng.
- n - i - 1 là chỉ số cột tương ứng của phần tử trên đường chéo phụ.
- Khi chỉ số dòng tăng lên 1, chỉ số cột giảm xuống 1.
- Đường chéo phụ được duyệt theo hướng từ góc trên bên phải xuống phía dưới bên trái.
- Không cần sử dụng biến j và câu lệnh if trong quá trình tính tổng.

## Ví dụ minh họa

**Dữ liệu đầu vào:**

```text
Nhap so dong m: 3
Nhap so cot n: 3

a[0][0]: 1
a[0][1]: 2
a[0][2]: 3

a[1][0]: 4
a[1][1]: 5
a[1][2]: 6

a[2][0]: 7
a[2][1]: 8
a[2][2]: 9
```

**Kết quả chương trình:**

```text
Mang 2 chieu sau khi nhap:
    1    2    3
    4    5    6
    7    8    9
15
```

Tổng các phần tử trên đường chéo phụ:

```text
tong = a[0][2] + a[1][1] + a[2][0]
     = 3 + 5 + 7
     = 15
```

## Độ phức tạp thuật toán

- Thời gian nhập mảng: O(m × n).
- Thời gian xuất mảng: O(m × n).
- Thời gian tính tổng đường chéo phụ theo mã gốc: O(n).
- Độ phức tạp thời gian toàn chương trình: O(m × n), với kích thước đầu vào hợp lệ.
- Bộ nhớ phụ trợ: O(1), không tính bộ nhớ lưu trữ mảng.
- Số lần duyệt khi tính tổng theo mã gốc: n.
- Số lần cộng dồn theo mã gốc: n.
- Độ phức tạp tính tổng sau khi bổ sung điều kiện giới hạn dòng và cột: O(min(m, n)).

## Lưu ý

- Biến i đại diện cho chỉ số dòng.
- Biến j chỉ được sử dụng trong quá trình nhập và xuất mảng.
- Chỉ số mảng bắt đầu từ 0.
- Đặt lại i = 0 trước mỗi quá trình duyệt mảng.
- Đặt lại j = 0 khi chuyển sang dòng mới trong quá trình nhập và xuất mảng.
- Tăng i++ sau mỗi lần cộng dồn để chuyển sang phần tử tiếp theo trên đường chéo phụ.
- Vòng lặp while kiểm tra điều kiện trước khi thực hiện thân vòng lặp.
- Biến tong phải được khởi tạo bằng 0 trước khi tính tổng.
- Sử dụng công thức a[i][n - i - 1] để truy cập trực tiếp phần tử trên đường chéo phụ.
- Không cần sử dụng hai vòng lặp lồng nhau trong quá trình tính tổng.
- Không cần sử dụng câu lệnh if để xác định phần tử trên đường chéo phụ.
- Cách 3 giúp giảm số lần duyệt so với Cách 1 và Cách 2.
- Điều kiện i < n trong mã gốc chỉ đảm bảo duyệt đúng các phần tử đã nhập khi m >= n.
- Để xử lý mọi kích thước ma trận chữ nhật hợp lệ, nên sử dụng điều kiện i < m && i < n.
- Đối với ma trận chữ nhật, thuật toán tính tổng các phần tử theo hướng chéo từ góc trên bên phải với min(m, n) phần tử.
- Định dạng %5d giúp căn chỉnh các phần tử khi xuất ma trận.
- Cần kiểm tra kích thước mảng và dữ liệu nhập hợp lệ.
- Giới hạn mảng: 10 dòng và 20 cột.
