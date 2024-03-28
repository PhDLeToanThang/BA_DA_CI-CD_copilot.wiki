# **Các số Lottery Numbers**
Trong thử thách này, chúng ta sẽ viết một chương trình Python tự động tạo 7 số ngẫu nhiên (từ 1 đến 55) và hiển thị chúng trên màn hình, sắp xếp theo thứ tự tăng dần.

Chương trình sẽ cần đảm bảo rằng mỗi số là duy nhất; cùng một số không thể có hai lần trong việc chọn bảy số đã chọn.

**Mục tiêu học tập:**

Bằng cách hoàn thành đoạn mã này, bạn sẽ hiểu được sự khác biệt giữa hai loại vòng lặp được sử dụng trong Python:

**Đối với vòng lặp (Vòng lặp được kiểm soát số lượng)**:
 Vòng lặp được kiểm soát số lượng là vòng lặp được thực hiện một số lần nhất định. Trong ví dụ của chúng tôi, vì chúng tôi biết rằng chúng tôi cần chính xác sáu số nên chúng tôi sẽ sử dụng vòng lặp for để lặp lại (lặp qua) một số mã của chúng tôi chính xác sáu lần.

**Vòng lặp while (Vòng lặp điều khiển theo điều kiện)**: 
Vòng lặp được điều khiển theo điều kiện, chẳng hạn như vòng lặp While tiếp tục diễn ra trong khi một điều kiện nhất định là đúng. Ngay khi điều kiện trở thành sai, vòng lặp sẽ ngừng lặp. Trong trường hợp của chúng tôi, khi tạo một số ngẫu nhiên, chúng tôi sẽ kiểm tra xem số mới chưa được chọn hay không. Nếu có thì chúng tôi sẽ tạo một số mới và tiếp tục làm như vậy cho đến khi chúng tôi nhận được một số chưa được chọn.

```python
#Lottery Numbers - www.101computing.net/lottery-numbers

import random

#Initialise an empty list that will be used to store the 6 lucky numbers!
lotteryNumbers = []

for i in range (0,7):
  number = random.randint(1,55)
  #Check if this number has already been picked and ...
  while number in lotteryNumbers:
    # ... if it has, pick a new number instead 
    number = random.randint(1,55)
  
  #Now that we have a unique number, let's append it to our list.
  lotteryNumbers.append(number)

#Sort the list in ascending order
lotteryNumbers.sort()

#Display the list on screen:
print(">>> Today's lottery numbers are: ") 
print(lotteryNumbers)
```

**Thử thách của bạn**

Hoàn thành mã này để lưu trữ lựa chọn bảy số của riêng bạn. 
Với mục đích thử nghiệm, bạn có thể lưu trữ những số này trực tiếp vào mã và hiển thị chúng cho người dùng cuối. 
Ngoài ra, bạn có thể yêu cầu người dùng cuối nhập bảy số.

Sau đó, mã của bạn sẽ sử dụng chương trình nêu trên để tạo ra bảy số xổ số.
Cuối cùng, mã của bạn sẽ kiểm tra và thông báo cho người dùng cuối biết người dùng đã đoán đúng bao nhiêu số bằng cách so sánh sáu số của người dùng với sáu số xổ số được tạo ngẫu nhiên!

**Ghi chú:**

Xác suất đoán được nhiều số xổ số là rất thấp. Bạn có thể muốn điều chỉnh chương trình của mình để chỉ nhận các số từ 1 đến 45 (thay vì 55). 
Điều này sẽ giúp bạn có cơ hội tốt hơn để đoán một số con số này và từ đó kiểm tra xem mã của bạn có hoạt động hay không.