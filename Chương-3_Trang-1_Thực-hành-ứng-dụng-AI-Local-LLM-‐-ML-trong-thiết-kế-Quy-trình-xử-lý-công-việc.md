# Kỹ năng tư tuy ứng dụng AI/Local LLM - ML trong thiết kế Quy trình xử lý công việc:

- Truy cập https://poe.com  chọn ChatGPT và đặt câu hỏi:

```poe.com
vẽ giúp tôi Quy trình nâng cấp vcenter và esxi host phiên bản 7.0u3 có cấu hình Linked mode với 2 vcenter appliance slave khác để
nâng lên vcenter 8.0u2 theo flowchart mermaid graph?
```

**Ghi chú: **Khi trả lời của AI đưa ra, có thể kết quả vẫn mắc sai lỗi thoe chuẩn cơ bản "Không được dùng các biến giá trị trùng với các hàm thủ tục có tên như: Start, Beggin, End, ...

ví dụ: 

![image](https://github.com/PhDLeToanThang/BA_DA_CI-CD_copilot/assets/106635733/c0d984cb-038f-46ea-94aa-39f77bf5dd27)

Khi copy đoạn markdown code text này vào https://draw.io thì bị báo lỗi:

![image](https://github.com/PhDLeToanThang/BA_DA_CI-CD_copilot/assets/106635733/880bc98a-299f-4303-a0bf-757f1f08b20b)

![image](https://github.com/PhDLeToanThang/BA_DA_CI-CD_copilot/assets/106635733/ba8bb5bd-2311-4495-ac8b-3e6d7e442d04)

Debug lỗi:

![image](https://github.com/PhDLeToanThang/BA_DA_CI-CD_copilot/assets/106635733/7de58481-9b3e-4f03-b50a-5048d09cf70d)


- Cách debug gỡ lỗi của mình sẽ là copy phần lỗi trên để hỏi lại AI poe.com
```debug
Tôi bị báo lỗi khi insert : Parse error on line 21:
...omplete_upgrade --> end((Kết thúc))che
-----------------------^
Expecting 'AMP', 'ALPHA', 'COLON', 'PIPE', 'TESTSTR', 'DOWN', 'DEFAULT', 'NUM', 'COMMA', 'MINUS', 'BRKT', 'DOT', 'PUNCTUATION', 'UNICODE_TEXT', 'PLUS', 'EQUALS', 'MULT', 'UNDERSCORE', got 'end'
```
AI poe tra lời lại:

Lỗi xảy ra vì Mermaid không nhận ra từ khóa "end" là một node hợp lệ trong cú pháp của nó. Để khắc phục lỗi này, bạn có thể thay thế từ khóa "end" bằng một từ khóa khác như "Finish" hoặc "EndProcess". Dưới đây là phiên bản sửa đổi của biểu đồ Mermaid:


Do vậy, cách sửa đơn giản là quay vào màn code text sửa tên "End" thành Finish hoặc "end_process" ... 

![image](https://github.com/PhDLeToanThang/BA_DA_CI-CD_copilot/assets/106635733/88e5cd04-c5b0-4485-9057-59dced577363)

Như vậy, sau khi đã debug và copy phần sửa của AI vào màn hình soạn Markdown:

```mermaid
graph TD;

start["Bắt đầu"] --> check_requirements{Hệ thống đủ yêu cầu?}
check_requirements -- Yes --> backup["Dừng và sao lưu vCenter và ESXi host"]
backup --> check_compatibility{"Kiểm tra tính tương thích của ứng dụng và plugin"}
check_compatibility --> create_backup["Tạo bản sao lưu cơ sở dữ liệu"]
create_backup --> disable_apps["Tắt và vô hiệu hóa các ứng dụng và plugin không tương thích"]
disable_apps --> disconnect_linked_mode["Ngắt kết nối vCenter từ Linked mode"]
disconnect_linked_mode --> stop_vcenter["Dừng hoạt động của vCenter và ESXi host"]
stop_vcenter --> upgrade_vcenter{"Nâng cấp vCenter Appliance lên phiên bản 8.0u2"}
upgrade_vcenter --> upgrade_vc1["Nâng cấp vCenter Appliance 1"]
upgrade_vcenter --> upgrade_vc2["Nâng cấp vCenter Appliance 2"]
upgrade_vc1 --> start_vc1["Khởi động và kiểm tra vCenter Appliance 1"]
upgrade_vc2 --> start_vc2["Khởi động và kiểm tra vCenter Appliance 2"]
upgrade_vc1 --> upgrade_esxi["Nâng cấp ESXi host lên phiên bản 8.0u2"]
upgrade_esxi --> start_esxi["Khởi động và kiểm tra ESXi host"]
start_vc1 --> connect_linked_mode["Kết nối vCenter vào Linked mode"]
connect_linked_mode --> check_compatibility2{"Kiểm tra tính tương thích của ứng dụng và plugin"}
check_compatibility2 --> activate_apps["Kích hoạt và kiểm tra các ứng dụng và plugin"]
activate_apps --> complete_upgrade["Hoàn tất nâng cấp vCenter và ESXi host"]
complete_upgrade --> finish["Kết thúc"]

check_requirements -- No --> insufficient_requirements["Yêu cầu hệ thống không đủ"]
insufficient_requirements --> finish
```