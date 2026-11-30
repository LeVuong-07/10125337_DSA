# Bài 912. Sort an Array (LeetCode)

## 1. Input / Output

- **Input:** một mảng số nguyên `nums` (1 ≤ số phần tử ≤ 50 000, mỗi số từ -50 000 đến 50 000). Các số có thể trùng nhau.
- **Output:** chính mảng đó nhưng đã sắp xếp tăng dần.
- **Yêu cầu:** không dùng hàm sort có sẵn, thời gian O(n log n), tốn ít bộ nhớ thêm nhất có thể.

Ví dụ: `[5,2,3,1]` → `[1,2,3,5]`

## 2. Xác định giải thuật

Đề yêu cầu O(n log n) nên các cách đơn giản như chọn, nổi bọt, chèn (đều O(n²)) không dùng được. Trong các cách O(n log n) mình chọn **Quick Sort** (sắp xếp nhanh) vì:

- Code ngắn nhất, dễ viết nhất, không cần mảng phụ.
- Ý tưởng dễ hình dung: chọn một số làm mốc, bên trái toàn số nhỏ, bên phải toàn số lớn, rồi làm tiếp cho từng bên.
- Bộ nhớ phụ chỉ tốn một ít cho các lần gọi đệ quy (O(log n)).

Còn Merge Sort thì phải tạo mảng phụ (tốn O(n) bộ nhớ), Heap Sort thì khó hình dung hơn.

## 3. Trình bày bằng lời

1. Lấy phần tử ở giữa đoạn làm **mốc** `x`.
2. Cho hai con trỏ chạy: `i` chạy từ đầu đoạn, `j` chạy từ cuối đoạn.
3. `i` đi sang phải cho đến khi gặp số **lớn hơn hoặc bằng** mốc. `j` đi sang trái cho đến khi gặp số **nhỏ hơn hoặc bằng** mốc.
4. Nếu `i` vẫn còn đứng trước hoặc trùng `j` thì đổi chỗ hai số đó, rồi `i` tiến thêm 1, `j` lùi thêm 1.
5. Lặp lại bước 3–4 cho đến khi `i` vượt qua `j`. Lúc này đoạn bị chia làm hai phần: phần bên trái toàn số nhỏ hơn hoặc bằng mốc, phần bên phải toàn số lớn hơn hoặc bằng mốc.
6. Làm lại y hệt cho phần bên trái và phần bên phải. Đoạn nào chỉ còn 1 phần tử thì dừng.

## 4. Mã giả

```
hàm QuickSort(a, left, right):
    i = left
    j = right
    x = a[(left + right) / 2]
    lặp:
        trong khi a[i] < x thì i = i + 1
        trong khi a[j] > x thì j = j - 1
        nếu i <= j thì
            đổi chỗ a[i] và a[j]
            i = i + 1
            j = j - 1
    cho đến khi i > j
    nếu left < j thì QuickSort(a, left, j)
    nếu i < right thì QuickSort(a, i, right)

hàm sortArray(nums):
    nếu nums có hơn 1 phần tử thì QuickSort(nums, 0, số phần tử - 1)
    trả về nums
```

## 5. Demo với mảng `[4, 10, 3, 5, 1]` (5 phần tử)

**Lần 1: đoạn từ vị trí 0 đến 4**, mốc `x = a[2] = 3`

| Việc làm | Mảng |
|---|---|
| `i = 0` (số 4 ≥ 3 nên dừng), `j = 4` (số 1 ≤ 3 nên dừng) → đổi chỗ 4 và 1 | `[1, 10, 3, 5, 4]` |
| `i = 1` (số 10 ≥ 3 nên dừng), `j` đi từ 3 xuống 2 (số 3 ≤ 3 nên dừng) → đổi chỗ 10 và 3 | `[1, 3, 10, 5, 4]` |
| `i = 2`, `j = 1`, `i` vượt `j` nên dừng, chia làm hai đoạn: vị trí 0–1 và vị trí 2–4 | `[1, 3 | 10, 5, 4]` |

**Lần 2: đoạn bên trái `[1, 3]`**, mốc `x = a[0] = 1`: số 1 đã nằm đúng chỗ, số 3 lớn hơn mốc nên `j` lùi về 0. Không cần đổi chỗ gì, đoạn này đã xong: `[1, 3]`.

**Lần 3: đoạn bên phải `[10, 5, 4]`**, mốc `x = a[3] = 5`

| Việc làm | Mảng |
|---|---|
| `i = 2` (số 10 ≥ 5 nên dừng), `j = 4` (số 4 ≤ 5 nên dừng) → đổi chỗ 10 và 4 | `[4, 5, 10]` |
| `i = 3`, `j = 3` (đều là số 5 = mốc) → đổi chỗ chính nó, `i = 4`, `j = 2`, dừng. Hai đoạn con chỉ còn 1 phần tử nên xong | `[4, 5, 10]` |

Ghép lại ta được: `[1, 3, 4, 5, 10]`

## 6. Code chạy được (C#)

```csharp
using System;
using System.Text;

public class Solution
{
    public void QuickSort(int[] a, int left, int right)
    {
        int i = left;
        int j = right;
        int x = a[(left + right) / 2];

        do
        {
            while (a[i] < x) i++;
            while (a[j] > x) j--;

            if (i <= j)
            {
                int tam = a[i];
                a[i] = a[j];
                a[j] = tam;
                i++;
                j--;
            }
        } while (i <= j);

        if (left < j) QuickSort(a, left, j);
        if (i < right) QuickSort(a, i, right);
    }

    public int[] SortArray(int[] nums)
    {
        if (nums.Length > 1)
        {
            QuickSort(nums, 0, nums.Length - 1);
        }
        return nums;
    }
}

public class Program
{
    public static void Main()
    {
        Console.OutputEncoding = Encoding.UTF8;

        int[] a = { 4, 10, 3, 5, 1 };

        Console.WriteLine("Mảng trước khi sắp xếp: " + string.Join(" ", a));

        Solution s = new Solution();
        s.SortArray(a);

        Console.WriteLine("Mảng sau khi sắp xếp: " + string.Join(" ", a));
    }
}
```

Chạy thử: tạo project console (`dotnet new console`), dán code vào `Program.cs`, rồi `dotnet run`.

Kết quả:
```
Mảng trước khi sắp xếp: 4 10 3 5 1
Mảng sau khi sắp xếp: 1 3 4 5 10
```
Khi nộp lên LeetCode chỉ cần dán class `Solution`, bỏ class `Program`.

## 7. Độ phức tạp

- Thời gian: trung bình O(n log n). Trường hợp rất xấu (chọn mốc toàn trúng số nhỏ nhất hoặc lớn nhất) là O(n²), nhưng chọn mốc ở giữa thì hiếm khi gặp.
- Bộ nhớ phụ: O(log n) cho các lần gọi đệ quy, không cần tạo mảng mới.
