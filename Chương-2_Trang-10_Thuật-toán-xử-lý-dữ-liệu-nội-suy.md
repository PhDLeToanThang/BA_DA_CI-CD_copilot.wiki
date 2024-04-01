# Dữ liệu Nội suy và Thuật toán:

Câu đố đưa ra 9 ô vuông, mỗi ô tương ứng với một chữ số. Với 8 chữ số cho trước gồm: 8, 2, 60, 6, 4, 20, 7, 3. Nhiệm vụ của bạn hãy tìm và điền con số thích hợp vào ô trống trong hình vuông có dấu hỏi chấm sao cho đúng quy tắc.

Câu đố khó này khiến bạn phải đau đầu và suy nghĩ không ngừng về lời giải. Bạn hãy suy nghĩ thật kỹ lưỡng để tìm ra chữ số còn thiếu và giải thích quy luật của chúng. 

![image](https://github.com/PhDLeToanThang/BA_DA_CI-CD_copilot/assets/106635733/faa846f5-494f-4131-bcb1-94084d604931)

_Điền số thích hợp vào ô trống trong hình vuông trên sao cho đúng với quy tắc của chúng._

**Cách 1.** 
Có một số quy tắc có thể áp dụng, nhưng hãy thử một quy tắc có thể: 
Ta thấy rằng chữ số thứ hai (2) là bình phương của chữ số đầu tiên (8). Chữ số thứ tư (6) bằng tích của chữ số thứ hai (2) và chữ số thứ ba (3). Chữ số thứ sáu (20) bằng tích của chữ số thứ tư (6) và chữ số thứ năm (4). Chữ số thứ tám (3) bằng tích của chữ số thứ sáu (20) và chữ số thứ bảy (7).

Dựa vào quy luật trên, ta có thể suy ra rằng chữ số tiếp theo sẽ là tích của chữ số thứ tám (3) và chữ số thứ chín (tạm thời chưa biết). Vậy con số còn thiếu có thể là: 3 x ? = 9. Do đó, con số còn thiếu là 3.

Vậy lời giải cuối cùng là: 8, 2, 60, 6, 4, 20, 7, 3, 9.

**Cách 2:**
8×8-2×2=60
6×6-4×4=20
7×7-3×3=40

**Cách 3:**
Dựa vào quy tắc của các chữ số đã cho, ta có thể giải câu đố như sau:

Hàng 1: 8 | 2 | 60

Hàng 2: 6 | 4 | 20

Hàng 3: 7 | 3 | ?

Quy tắc: Số trong ô cột giữa bằng tổng hai số ở hai ô cột bên cạnh.
Áp dụng quy tắc này vào hàng 3, ta có: 7 + 3 = 10