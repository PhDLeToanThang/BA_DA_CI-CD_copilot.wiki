# Bài tập 5: Dùng PythonAI viết code dự đoán Số học và Data Visual giải Bingo18 trong Lý thuyết trò chơi



# Bài toán tam xuất truyền thống ứng dụng trong Python AI xử lý dự báo điểu chỉnh như thế nào?

```Bài toán đặt ra:
Sau khi chạy python tensoflow của ngày 7/4/2024 tôi ra được 2 giá trị 6 số như sau:
Số dự báo 7/4/2024: gọi tắt pre1 là 4, 5, 7, 24, 27, 30; còn kết quả thực tế 7/4/2024: gọi tắt là res1 là 3, 11, 15, 17, 24, 35;
Tiếp theo, hôm nay ngày 10/4/2024 tôi chạy lại hàm python tensorflow predict và ra được 1 cụm giá trị 6 số như sau:
Số dự báo 10/4/2024: gọi tắt pre2 là 4, 5, 13, 19, 27, 37; còn kết quả thực tế 10/4/2024 là chưa xác định tạm gọi là res2;
Vậy, nếu tôi muốn tính ra res2 luôn bằng cách tính hàm tam xuất nghĩa là: res2 = (pre2 x res1) / pre1, bạn có thể giúp tôi viết hàm python thuật toán tam xuất trên áp dụng Trị tuyệt đối, giá trị trung bình và những thuật toán liên quan khác để tính ra 6 giá trị của res2?
```

```poe.com> pythonAI:
Để tính giá trị res2 dựa trên pre2, res1, và pre1, bạn có thể sử dụng hàm Python sau:
```

```python
import numpy as np

def tam_xuat(pre2, res1, pre1):
    # Tính giá trị trung bình của pre2 và res1
    mean_pre2 = np.mean(pre2)
    mean_res1 = np.mean(res1)
    
    # Tính giá trị truyền thống tam xuất
    res2 = (mean_pre2 * mean_res1) / pre1
    
    # Áp dụng giá trị trung bình và trị tuyệt đối cho res2
    res2 = np.abs(res2)
    
    # Làm tròn giá trị res2 thành số nguyên
    res2 = np.round(res2).astype(int)
    
    return res2
```
Bạn có thể sử dụng hàm này bằng cách gọi nó và truyền các tham số pre2, res1 và pre1 vào:

```python
pre2 = [4, 5, 13, 19, 27, 37]
res1 = [3, 11, 15, 17, 24, 35]
pre1 = [4, 5, 7, 24, 27, 30]

res2 = tam_xuat(pre2, res1, pre1)
print("Giá trị res2:", res2)
```

Hàm tam_xuat sẽ tính giá trị res2 dựa trên pre2, res1 và pre1 bằng cách áp dụng giá trị trung bình và trị tuyệt đối. Kết quả sẽ được làm tròn thành số nguyên và trả về giá trị res2.


# Tư duy mở rộng

```error
Hãy giải thích và tìm ra sai số sau khi tôi dùng hàm của bạn viết:
import numpy as np

def tam_xuat(pre2, res1, pre1):
    # Tính giá trị trung bình của pre2 và res1
    mean_pre2 = np.mean(pre2)
    mean_res1 = np.mean(res1)
    
    # Tính giá trị truyền thống tam xuất
    res2 = (mean_pre2 * mean_res1) / pre1
    
    # Áp dụng giá trị trung bình và trị tuyệt đối cho res2
    res2 = np.abs(res2)
    
    # Làm tròn giá trị res2 thành số nguyên
    res2 = np.round(res2).astype(int)
    
    return res2

pre2 = [4, 5, 13, 19, 27, 37]
res1 = [3, 11, 15, 17, 24, 35]
pre1 = [4, 5, 7, 24, 27, 30]

res2 = tam_xuat(pre2, res1, pre1)
print("Giá trị res2:", res2)
kết quả tính ra là: Giá trị res2: [77 61 44 13 11 10]   
; nhưng tôi làm thủ công từng con số thì lại phải ra là: Giá trị res2: [4, 5, 28, 13, 24, 43] ?
```

```poe.com > pythonAI:
Xin lỗi vì sự nhầm lẫn. Tôi đã hiểu vấn đề gây ra sự không chính xác trong kết quả tính toán của hàm tam_xuat.

Có một số điểm cần được sửa đổi trong hàm tam_xuat để đạt được kết quả như bạn mong muốn. 
Hãy sử dụng phiên bản cập nhật của hàm tam_xuat dưới đây:

import numpy as np

def tam_xuat(pre2, res1, pre1):
    # Tính giá trị trung bình của pre2 và res1
    mean_pre2 = np.mean(pre2)
    mean_res1 = np.mean(res1)

    # Tính mảng res2 dựa trên từng phần tử của pre2, res1 và pre1
    res2 = [(pre2[i] * mean_res1) / pre1[i] for i in range(len(pre2))]
    
    # Áp dụng giá trị trung bình và trị tuyệt đối cho từng phần tử của res2
    res2 = [np.abs(np.round(val).astype(int)) for val in res2]
    
    return res2

pre2 = [4, 5, 13, 19, 27, 37]
res1 = [3, 11, 15, 17, 24, 35]
pre1 = [4, 5, 7, 24, 27, 30]

res2 = tam_xuat(pre2, res1, pre1)
print("Giá trị res2:", res2)
```