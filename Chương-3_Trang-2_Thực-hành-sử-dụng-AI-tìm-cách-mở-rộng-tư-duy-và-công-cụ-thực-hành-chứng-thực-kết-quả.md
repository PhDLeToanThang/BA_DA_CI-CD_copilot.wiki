# Thực hành sử dụng AI tìm cách mở rộng tư duy và công cụ thực hành chứng thực kết quả

**Quay lại việc mở https://poe.com chọn ChatGPT:**

Chúng ta đặt lại câu hỏi:
```chatgpt
vẽ giúp tôi Quy trình nâng cấp vcenter và esxi host phiên bản 7.0u3 có cấu hình Linked mode với 2 vcenter appliance slave khác để nâng lên vcenter 8.0u2 theo diagram UML language Markdown mà tôi có thể copy hiển thị trên Github wiki markdown được?
```

Sau khi đặt câu hỏi, poe.com>chatgpt trả lời:

```plantuml
@startuml

title Quy trình nâng cấp vCenter và ESXi

start

:Kiểm tra yêu cầu hệ thống;
if (Hệ thống đủ yêu cầu?) then (yes)
  :Dừng và sao lưu vCenter và ESXi host;
  :Kiểm tra tính tương thích của ứng dụng và plugin;
  :Tạo bản sao lưu của cơ sở dữ liệu;
  :Tắt và vô hiệu hóa các ứng dụng và plugin không tương thích;
  :Ngắt kết nối vCenter từ Linked mode;
  :Dừng hoạt động của vCenter và ESXi host;
  split
    :Nâng cấp vCenter Appliance lên phiên bản 8.0u2;
    split again
      :Nâng cấp vCenter Appliance 1;
      :Khởi động và kiểm tra vCenter Appliance 1;
    split again
      :Nâng cấp vCenter Appliance 2;
      :Khởi động và kiểm tra vCenter Appliance 2;
    end split
  :Nâng cấp ESXi host lên phiên bản 8.0u2;
  :Khởi động và kiểm tra ESXi host;
  :Kết nối vCenter vào Linked mode;
  :Kiểm tra tính tương thích của ứng dụng và plugin;
  :Kích hoạt và kiểm tra các ứng dụng và plugin;
  :Hoàn tất nâng cấp vCenter và ESXi host;
else (no)
  :Yêu cầu hệ thống không đủ;
  :Dừng quy trình nâng cấp;
endif

stop

@enduml
```

Như vậy, việc còn lại là chúng ta tìm tool chuẩn để copy/paste vào và hiển thị kiểm tra và sửa chữa:
- Chúng ta tiếp tục mở trang web chuyển xử lý online định dạng lược đồ plantuml  (định dạng chuẩn UML diagram):

![image](https://github.com/PhDLeToanThang/BA_DA_CI-CD_copilot/assets/106635733/addd13d6-8de0-4c9e-9c86-63114d27a583)

Sau khi copy/paste nội dung plantuml vào thì kết quả vẫn hiện bình thường, chúng ta có thể export ra ảnh để làm tài liệu.

Việc sau này, chúng ta chỉ cần lưu văn bản đoạn mã plantuml thay vì lưu ảnh tài liệu.

![image](https://github.com/PhDLeToanThang/BA_DA_CI-CD_copilot/assets/106635733/6590d3cf-253e-4270-a35f-d600bd948076)
