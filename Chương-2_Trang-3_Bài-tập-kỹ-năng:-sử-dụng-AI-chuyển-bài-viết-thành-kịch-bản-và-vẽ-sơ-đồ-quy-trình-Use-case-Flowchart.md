# Bài tập kỹ năng: sử dụng AI chuyển bài viết thành kịch bản và vẽ sơ đồ quy trình Use case Flowchart

**Phần 1. Lý thuyết:**

_Tham khảo:_ [Use PlantUML in draw.io](https://www.drawio.com/blog/plantuml#:~:text=Insert%20a%20PlantUML%20diagram&text=In%20the%20draw.io%20editor,or%20Text)%20and%20click%20Insert)

Với PlantUML trong draw.io bằng ứng dụng web của chúng tôi (app.diagrams.net), bạn có thể nhanh chóng vẽ sơ đồ UML từ mô tả văn bản. 
Khi bạn nhập văn bản PlantUML, trình chỉnh sửa sơ đồ sẽ tự động bố trí và sắp xếp sơ đồ cho bạn, dựa trên mô tả và kiểu đầu ra bạn chọn. 
Nó hỗ trợ nhiều loại sơ đồ UML khác nhau, cũng như sơ đồ tư duy, sơ đồ cây, sơ đồ, sơ đồ mạng, biểu đồ Gantt, sơ đồ ER, v.v.
Mẹo: Bạn có thể tạo PlantUML từ mã bằng một số công cụ phát triển phần mềm.
 
![image](https://github.com/PhDLeToanThang/itil-helpdesk/assets/106635733/5d309fbe-23e8-4566-8147-0ab494ee0211)

_Tìm hiểu thêm về cách tạo sơ đồ từ mã._

**Chèn sơ đồ PlantUML**
1.	Nhấp vào dấu cộng trên thanh công cụ, sau đó chọn Nâng cao > PlantUML ở chế độ trình chỉnh sửa đơn giản và chủ đề trình chỉnh sửa bảng trắng Sketch. 
Trong trình chỉnh sửa draw.io, chọn Sắp xếp > Chèn > Nâng cao > PlantUML từ menu.
 
![image](https://github.com/PhDLeToanThang/itil-helpdesk/assets/106635733/07aa96b8-ff71-4e6b-a28a-4bae1a8c7050)

Vẽ sơ đồ nhanh chóng từ mô tả văn bản PlantUML trong draw.io
2.	Nhập PlantUML vào trường văn bản
 
![image](https://github.com/PhDLeToanThang/itil-helpdesk/assets/106635733/a4decaf7-9fce-4adb-9e35-0d0b20ee8e05)

Khi bạn nhập PlantUML vào draw.io, hãy chọn loại kiểu sơ đồ bạn muốn - SVG, PNG hoặc TXT
3.	Chọn định dạng đầu ra bạn muốn (SVG, PNG hoặc Văn bản) và nhấp vào Chèn.
Sơ đồ của bạn sẽ được tạo và đặt trên khung vẽ dưới dạng hình ảnh. Bạn có thể thay đổi kích thước và xoay hình ảnh này cũng như gắn các đường nối vào đường viền bên ngoài của nó nhưng bạn không thể chỉnh sửa các hình dạng riêng lẻ.

**Phần 2. Thực hành:**

**Bước 1.** Truy cập web: https://app.diagrams.net/

Tạo 1 file draw.io template blank Vào menu Arrange > Insert > Advaned > PlantUML
 
![image](https://github.com/PhDLeToanThang/itil-helpdesk/assets/106635733/ae515d62-c575-4975-9e1c-37cfc07fcd39)

- Xóa đoạn văn mẫu:
 
![image](https://github.com/PhDLeToanThang/itil-helpdesk/assets/106635733/726083e5-9480-45e6-9333-d6e797f39370)

-	Dừng ở màn này để xử lý đoạn code sơ đồ từ AI viết để chép sang đây.

**Bước 2. Tạo thêm 1 Tab mới truy cập trang https://poe.com/ chọn ChatGPT:**

-	**Nhập đoạn văn sau: ** bạn có thể viết sơ đồ Ca sử dụng ở định dạng plantuml cho các tình huống dưới đây:

_Ví dụ:_ bạn có thể viết sơ đồ Ca sử dụng ở định dạng plantuml cho các tình huống dưới đây không:

Bảo mật VMware vCenter Server
VMware vCenter Server là trung tâm điều khiển chính của môi trường vSphere của bạn. Cho dù bạn cài đặt trên hệ điều hành Windows hay Linux, các quy tắc bảo mật tốt nhất sau đây có thể giúp bạn duy trì nó ở trạng thái an toàn:
Để giữ cho VMware an toàn, hãy đảm bảo rằng các hệ thống vCenter Server của bạn sử dụng địa chỉ IP tĩnh và tên máy chủ. Mỗi địa chỉ IP phải có đăng ký DNS nội bộ hợp lệ, bao gồm cả việc đảo ngược địa chỉ.
Mặc định, mật khẩu cho tài khoản vpxuser hết hạn sau 30 ngày. Thay đổi cài đặt này nếu cần phù hợp với chính sách bảo mật của bạn.
Nếu bạn đang chạy vCenter Server trên Windows, hãy đảm bảo rằng các cài đặt cấu hình máy chủ máy tính từ xa đảm bảo mức độ mã hóa cao nhất.
Đảm bảo rằng hệ điều hành được cập nhật các bản vá bảo mật mới nhất.
Cài đặt một giải pháp diệt virus và duy trì nó cập nhật.
Đảm bảo rằng nguồn thời gian được cấu hình để đồng bộ với một máy chủ thời gian hoặc một nhóm máy chủ thời gian, để đảm bảo xác minh chứng chỉ đúng đắn.
Không cho phép người dùng đăng nhập trực tiếp vào máy chủ máy chủ vCenter.

ChatGPT sẽ gợi ý đoạn mã sau:

@startuml

start

:Kiểm tra hệ thống vCenter Server;

if (Hệ thống sử dụng địa chỉ IP tĩnh và tên máy chủ?) then (Đúng)

  :Xác minh đăng ký DNS nội bộ;

else (Sai)

  :Cấu hình địa chỉ IP tĩnh và tên máy chủ;

  :Đăng ký DNS nội bộ;

endif

:Kiểm tra mật khẩu tài khoản vpxuser;

if (Mật khẩu hết hạn sau 30 ngày?) then (Đúng)

  :Thay đổi cài đặt mật khẩu;

else (Sai)

  :Kiểm tra cài đặt mật khẩu khác;

endif

:Kiểm tra cấu hình máy tính từ xa;

if (Đang chạy trên Windows?) then (Đúng)

  :Đảm bảo cấu hình máy tính từ xa đảm bảo mức độ mã hóa cao nhất;

else (Sai)

  :Kiểm tra cấu hình máy tính từ xa khác;

endif

:Kiểm tra cập nhật hệ điều hành;

:Kiểm tra cài đặt bản vá bảo mật;

:Kiểm tra giải pháp diệt virus;

:Kiểm tra cập nhật giải pháp diệt virus;

:Kiểm tra cấu hình nguồn thời gian;

if (Đã cấu hình để đồng bộ với máy chủ thời gian?) then (Đúng)

  :Kiểm tra xác minh chứng chỉ;

else (Sai)

  :Cấu hình nguồn thời gian để đồng bộ;

  :Kiểm tra xác minh chứng chỉ;

endif

:Kiểm tra quyền đăng nhập vào máy chủ vCenter;

if (Không cho phép đăng nhập trực tiếp?) then (Đúng)

  :Kết thúc;

else (Sai)

  :Vô hiệu hóa đăng nhập trực tiếp;

endif

stop

@enduml

Lưu ý: Sơ đồ trên chỉ mô tả các bước kiểm tra và hướng dẫn đối với từng tình huống bảo mật cụ thể. Các bước chi tiết hơn, chẳng hạn như cấu hình cụ thể hoặc cài đặt bản vá, có thể được thêm vào từng bước tương ứng.

Chúng ta sẽ bấm nút copy đã mã plantuml trên và dán vào Draw.io ở màn chờ
 
![image](https://github.com/PhDLeToanThang/itil-helpdesk/assets/106635733/63bad208-dab1-41e7-aac9-469c438517f7)

-	Chọn xuất ra PNG

![image](https://github.com/PhDLeToanThang/itil-helpdesk/assets/106635733/7914dfb8-b6d5-4e1d-8e59-bfdc1c5adbe2)

**Bước 3. Đợi một lát, chúng ta có kết quả**
 
![image](https://github.com/PhDLeToanThang/itil-helpdesk/assets/106635733/90fff9cf-08e2-43fc-a8ba-88c71dcf0d16)


**Lưu ý:** bản Draw.io App cài trên máy tính là không có tính năng Advanced > Insert PlantUML:

![image](https://github.com/PhDLeToanThang/itil-helpdesk/assets/106635733/3c39cb44-cf7b-40c3-9ece-6f35a0269dd1)
