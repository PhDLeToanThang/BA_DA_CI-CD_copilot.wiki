# Mô hình Lý thuyết Trò chơi và Ngôn ngữ Python với Thuật toán Tensorflow áp dụng AI/LLLM:

**7 số Lottery Numbers Trong thử thách này, chúng ta sẽ viết một chương trình Python bằng AI:**

- Số nhiên (từ 1 đến 55) và hiển thị chúng trên màn hình, sắp xếp theo thứ tự tăng dần.

- Chương trình sẽ cần đảm bảo rằng mỗi số là duy nhất; cùng một số không thể có hai lần trong việc chọn bảy số đã chọn.

**Mục tiêu học tập:**

Tôi đang có hơn 50 dòng giá trị lottery đã quay sau đây:
```sql
Kỳ quay thưởng #00966 ngày 05/12/2023 02 04 19 32 35 39|49
Kỳ quay thưởng #00967 ngày 07/12/2023 09 13 28 33 50 53|47
Kỳ quay thưởng #00968 ngày 09/12/2023 06 09 26 27 34 47|41
Kỳ quay thưởng #00969 ngày 12/12/2023 06 07 16 21 34 50|31
Kỳ quay thưởng #00970 ngày 14/12/2023 01 12 23 43 48 52|30
Kỳ quay thưởng #00971 ngày 16/12/2023 13 15 21 26 34 35|45
Kỳ quay thưởng #00972 ngày 19/12/2023 11 14 15 24 34 53|18
Kỳ quay thưởng #00973 ngày 21/12/2023 09 31 39 41 47 48|03
Kỳ quay thưởng #00974 ngày 23/12/2023 22 32 39 46 48 49|43
Kỳ quay thưởng #00975 ngày 26/12/2023 10 14 17 27 29 40|25
Kỳ quay thưởng #00976 ngày 28/12/2023 20 28 30 40 45 52|32
Kỳ quay thưởng #00977 ngày 30/12/2023 09 17 29 32 38 52|02
Kỳ quay thưởng #00978 ngày 02/01/2024 02 05 18 31 37 45|20
Kỳ quay thưởng #00979 ngày 04/01/2024 07 34 37 43 52 54|28
Kỳ quay thưởng #00980 ngày 06/01/2024 15 17 21 24 34 46|11
Kỳ quay thưởng #00981 ngày 09/01/2024 16 32 45 50 52 53|54
Kỳ quay thưởng #00982 ngày 11/01/2024 02 23 32 44 51 52|28
Kỳ quay thưởng #00983 ngày 13/01/2024 01 05 07 23 35 42|21
Kỳ quay thưởng #00984 ngày 16/01/2024 09 14 18 20 27 43|42
Kỳ quay thưởng #00985 ngày 18/01/2024 12 20 33 38 40 52|35
Kỳ quay thưởng #00986 ngày 20/01/2024 06 25 29 34 49 54|38
Kỳ quay thưởng #00987 ngày 23/01/2024 13 27 32 48 49 51|23
Kỳ quay thưởng #00988 ngày 25/01/2024 13 17 35 38 42 48|07
Kỳ quay thưởng #00989 ngày 27/01/2024 06 12 38 41 46 55|13
Kỳ quay thưởng #00990 ngày 30/01/2024 03 10 13 40 49 52|09
Kỳ quay thưởng #00991 ngày 01/02/2024 02 07 10 22 32 40|39
Kỳ quay thưởng #00992 ngày 03/02/2024 04 06 07 13 18 26|49
Kỳ quay thưởng #00993 ngày 06/02/2024 08 19 27 34 46 51|24
Kỳ quay thưởng #00994 ngày 08/02/2024 22 31 35 36 38 42|11
Kỳ quay thưởng #00995 ngày 13/02/2024 08 17 22 31 34 49|18
Kỳ quay thưởng #00996 ngày 15/02/2024 03 07 08 18 21 26|19
Kỳ quay thưởng #00997 ngày 17/02/2024 08 12 17 27 38 55|47
Kỳ quay thưởng #00998 ngày 20/02/2024 34 46 50 51 52 55|05
Kỳ quay thưởng #00999 ngày 22/02/2024 08 19 24 31 35 55|01
Kỳ quay thưởng #01000 ngày 24/02/2024 01 03 22 27 38 40|26
Kỳ quay thưởng #01001 ngày 27/02/2024 01 04 06 08 24 35|53
Kỳ quay thưởng #01002 ngày 29/02/2024 04 11 20 38 52 53|33
Kỳ quay thưởng #01003 ngày 02/03/2024 01 19 21 31 50 55|37
Kỳ quay thưởng #01004 ngày 05/03/2024 12 19 21 23 28 54|31
Kỳ quay thưởng #01005 ngày 07/03/2024 13 20 33 47 53 54|19
Kỳ quay thưởng #01006 ngày 09/03/2024 11 13 22 36 46 49|37
Kỳ quay thưởng #01007 ngày 12/03/2024 11 14 18 20 22 43|16
Kỳ quay thưởng #01008 ngày 14/03/2024 21 25 26 29 41 51|39
Kỳ quay thưởng #01009 ngày 16/03/2024 08 36 42 43 44 55|54
Kỳ quay thưởng #01010 ngày 19/03/2024 06 25 39 45 46 55|26
Kỳ quay thưởng #01011 ngày 21/03/2024 12 13 41 48 49 53|43
Kỳ quay thưởng #01012 ngày 23/03/2024 03 10 13 30 40 52|04
Kỳ quay thưởng #01013 ngày 26/03/2024 01 08 13 16 38 44|47
Kỳ quay thưởng #01014 ngày 28/03/2024 01 07 18 26 38 49|21
Kỳ quay thưởng #01015 ngày 30/03/2024 14 17 27 38 54 55|21
```
Bạn giúp tôi viết đoạn code dùng thuật toán python tensorflow để predict những giá trị đã quay và tự động tính ra Kỳ giải thưởng tiếp theo  #01015 với 7 số có thể từ 1 đến 55 và không trùng nhau

**Ghi chú:**

Xác suất dự đoán được nhiều số xổ số là rất thấp. Bạn có thể muốn điều chỉnh chương trình của mình để chỉ nhận các số từ 1 đến 55. Điều này sẽ giúp bạn có cơ hội tốt hơn để dự đoán một số con số này và từ đó kiểm tra xem mã của bạn có hoạt động hay không.

Tôi sẽ giúp bạn viết đoạn mã Python sử dụng thư viện TensorFlow để dự đoán kỳ giải thưởng tiếp theo trong trò chơi xổ số. 
Để làm điều này, chúng ta cần tiến hành một số bước như sau:

**1. Chuẩn bị dữ liệu:** 
Đầu tiên, chúng ta cần chuyển đổi dữ liệu lịch sử quay số thành một dạng dữ liệu phù hợp để huấn luyện mô hình. 
Trong trường hợp này, chúng ta sẽ sử dụng các số đã quay trước đó làm đầu vào (features) và số tiếp theo sẽ làm đầu ra (label).

**2. Xây dựng mô hình:** 

Chúng ta sẽ sử dụng mạng neural có kiến trúc đơn giản để dự đoán số tiếp theo trong dãy. 
Một mạng neural có một lớp ẩn sẽ được sử dụng trong ví dụ này.

**3. Huấn luyện mô hình:** 

Chúng ta sẽ sử dụng dữ liệu quay số đã chuẩn bị để huấn luyện mô hình. 
Trong quá trình huấn luyện, mô hình sẽ học cách dự đoán số tiếp theo dựa trên các số đã quay trước đó.

**4. Dự đoán kỳ giải thưởng tiếp theo:**

Sau khi huấn luyện mô hình, chúng ta có thể sử dụng nó để dự đoán số trong kỳ giải thưởng tiếp theo.

Dưới đây là một ví dụ về cách viết đoạn mã Python sử dụng TensorFlow để thực hiện các bước trên:

```python
!pip install tensorflow

import numpy as np
import pandas as pd
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, Input

# Dữ liệu kỳ quay thưởng đã có
lottery_data = [
    [2, 4, 19, 32, 35, 39, 49], 
    [9, 13, 28, 33, 50, 53, 47],  
    [6, 9, 26, 27, 34, 47, 41], 
    [6, 7, 16, 21, 34, 50, 31], 
    [1, 12, 23, 43, 48, 52, 30], 
    [13, 15, 21, 26, 34, 35, 45], 
    [11, 14, 15, 24, 34, 53, 18], 
    [9, 31, 39, 41, 47, 48, 3], 
    [22, 32, 39, 46, 48, 49, 43], 
    [10, 14, 17, 27, 29, 40, 25], 
    [20, 28, 30, 40, 45, 52, 32], 
    [9, 17, 29, 32, 38, 52, 2], 
    [2, 5, 18, 31, 37, 45, 20], 
    [7, 34, 37, 43, 52, 54, 28], 
    [15, 17, 21, 24, 34, 46, 11], 
    [16, 32, 45, 50, 52, 53, 54], 
    [2, 23, 32, 44, 51, 52, 28], 
    [1, 5, 7, 23, 35, 42, 21], 
    [9, 14, 18, 20, 27, 43, 42], 
    [12, 20, 33, 38, 40, 52, 35], 
    [6, 25, 29, 34, 49, 54, 38], 
    [13, 27, 32, 48, 49, 51, 23], 
    [13, 17, 35, 38, 42, 48, 7], 
    [6, 12, 38, 41, 46, 55, 13], 
    [3, 10, 13, 40, 49, 52, 9], 
    [2, 7, 10, 22, 32, 40, 39], 
    [4, 6, 7, 13, 18, 26, 49], 
    [8, 19, 27, 34, 46, 51, 24], 
    [22, 31, 35, 36, 38, 42, 11], 
    [8, 17, 22, 31, 34, 49, 18], 
    [3, 7, 8, 18, 21, 26, 19], 
    [8, 12, 17, 27, 38, 55, 47], 
    [34, 46, 50, 51, 52, 55, 5], 
    [8, 19, 24, 31, 35, 55, 1], 
    [1, 3, 22, 27, 38, 40, 26], 
    [1, 4, 6, 8, 24, 35, 53], 
    [4, 11, 20, 38, 52, 53, 33], 
    [1, 19, 21, 31, 50, 55, 37], 
    [12, 19, 21, 23, 28, 54, 31], 
    [13, 20, 33, 47, 53, 54, 19], 
    [11, 13, 22, 36, 46, 49, 37], 
    [11, 14, 18, 20, 22, 43, 16], 
    [21, 25, 26, 29, 41, 51, 39], 
    [8, 36, 42, 43, 44, 55, 54], 
    [6, 25, 39, 45, 46, 55, 26], 
    [12, 13, 41, 48, 49, 53, 43], 
    [3, 10, 13, 30, 40, 52, 4], 
    [1, 8, 13, 16, 38, 44, 47], 
    [1, 7, 18, 26, 38, 49, 21], 
    [14, 17, 27, 38, 54, 55, 21]
]

# Chuyển đổi dữ liệu thành dạng numpy array
lottery_data = np.array(lottery_data)

# Chuẩn hóa dữ liệu về khoảng [0, 1]
normalized_data = lottery_data / 55.0

# Tạo dữ liệu huấn luyện và mục tiêu huấn luyện
previous_draws = normalized_data[:-1]
next_draws = normalized_data[1:]

# Xây dựng mô hình mạng neural
model = Sequential()

#Lần này, tôi đã import Input từ tensorflow.keras.layers và sử dụng nó như là một lớp đầu tiên trong mô hình của chúng ta.
model.add(Dense(16, activation='relu', input_shape=(7,)))
model.add(Dense(16, activation='relu'))
model.add(Dense(7, activation='sigmoid'))

# Biên dịch mô hình
model.compile(optimizer='adam', loss='mse')

# Huấn luyện mô hình
model.fit(previous_draws, next_draws, epochs=100)

# Dự đoán kỳ quay thưởng tiếp theo
last_draw = normalized_data[-1:]
predicted_next_draw = model.predict(last_draw)

# Chuyển đổi dự đoán về dạng ban đầu
predicted_next_draw = predicted_next_draw * 55.0

rounded_predictions = np.round(predicted_next_draw)
print("Dự đoán kỳ quay thưởng tiếp theo (làm tròn):")
print(rounded_predictions)

```

![image](https://github.com/PhDLeToanThang/BA_DA_CI-CD_copilot/assets/106635733/1d947233-09aa-425d-bb61-be1aaad87b39)
