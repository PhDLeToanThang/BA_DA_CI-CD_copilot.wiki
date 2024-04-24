# Xây dựng ChatGPT trên Local Python Jupyter để Chatbot FAQ:

**Mục đích:**
1. Xây dựng hệ thống AI/ML học máy bằng các công cụ và ngôn ngữ học máy tiến hóa nhanh, chủ động phát triển ở Nội bộ Local Computing.
1. Thu thập và phân tích CSDL nội bộ bằng ngôn ngữ ML nội bộ Local Large Language version 3 (LLama3).
1. Tỉ lệ Training "huấn luyện" và Xử lý thật tùy chỉnh tối ưu nhất (ví dụ: Training Data: 90% Epoch learn data, Process data real-time: 10% Epoch)
1. Học máy và xây dựng hệ thống huấn luyện chat bot trong hệ thống Web Socket local giao tiếp với WWeb ITSM, Helpdesk, Support, trao đổi tự động, hỗ trợ thông tin khách hàng, tra cứu tìm kiếm thông tin cho Khách hàng, tìm kiếm hàng hóa, số liệu trong kho CSDL...

**Lợi ích trong CNTT và toán ứng dụng vào đời sống Doanh nghiệp:**
1. Xây dựng và triển khai mô hình Chatbot vào hỗ trợ Web service: dịch vụ bán hàng online, Hỗ trợ chăm sóc tìm thông tin tự động.
1. Xây dựng, cải tiến thư viện kiến thức điện tự, trá cứu, tìm thông tin trong sách, thư viện điện tử online.
1. Xây dựng kho kiến thức/tri thức "Knowledge-base KB", tìm các tình huống hỗ trợ xử lý sự cố CNTT hoặc quy trình hoạt động DN.
1. Củng cố kiến thức Toán tin ứng dụng, Xử lý CSDL, Phân tích CSDL và tổ chức Khoa học Dữ liệu chuyên sâu, đạt chuẩn cao DWH...
1. Tổng hợp và phân tích chuyên sâu về phân loại, tổ chức CSDL các bản vẽ ACME, CDE, BIM, bản mạch điện tử, bản thiết kế 2D, #D trong xây dựng Giao thông, Công trình thủy lợi, Công trình BĐS, Hàng hải, Hàng không vũ trụ, Luật dân sự, Quốc hội, Hình sự, Quân sự, Khoa học kỹ thuật, sản xuất chip bán dẫn, Đào tạo Công nghệ/công nghiệp...
1. Hoàn thiện kỹ năng xử lý dữ liêu trong nghiệp vụ văn phòng, kế toán tài chính, thuế quan, ngoại quan XNK, Đóng gói vận chuyển, phân phối hàng hóa dịch vụ, thông tấn báo chí, Phân tích báo cáo kiểm kê - giá trị hàng hóa...

## Bước 1. Cài đặt ollama3 trên python 3.11:

_Tham khảo: https://python.langchain.com/docs/integrations/chat/ollama/#setup_

- Trên jupyter nhập lệnh: !pip list

![image](https://github.com/PhDLeToanThang/BA_DA_CI-CD_copilot/assets/106635733/bdecc40a-86f1-4529-9ac1-5dbaf5aa7a09)

- Trên juoyter nhập lệnh: !pip install ollama

![image](https://github.com/PhDLeToanThang/BA_DA_CI-CD_copilot/assets/106635733/c9aa37b5-620d-4ecb-b0d0-c28fca6d1746)

## Bước 2. Download tải xuống bản ollama3 cho HĐH OS:

Link: https://ollama.ai/download

- Bấm chọn cài OLLAMA3 trên windows

![image](https://github.com/PhDLeToanThang/BA_DA_CI-CD_copilot/assets/106635733/672a340a-8231-4630-a4e2-2c085a6236a5)

Khi cài xong, máy tính sẽ hosting OLLAMA3 icon tray

![image](https://github.com/PhDLeToanThang/BA_DA_CI-CD_copilot/assets/106635733/676c5338-a872-4788-aacf-42fad11178ce)

- Như vậy, web hosting port ollama3 đã được chạy hosting local: http://127.0.0.1:11434/

# Bước 3. Cài thêm thư viện cho OLLAMA3 trên OS:

- Mở Terminal hoặc PS hoặc cmd của windows, nhập lệnh:  ollama pull llama3

![image](https://github.com/PhDLeToanThang/BA_DA_CI-CD_copilot/assets/106635733/106763be-41e2-450c-a90a-9fed30dc7327)

Hoàn thành cài đặt thêm thư viện:

![image](https://github.com/PhDLeToanThang/BA_DA_CI-CD_copilot/assets/106635733/4a0c1633-7de6-478b-8299-343b8151afd6)

Sau khi hoàn thành cài OLLAMA3 trên OS và các bước trước hoàn thành cài OLLAMA cho python, chúng ta chuyển qua bài tập viết code
để chạy ChatGPT trên Python Jupyter OLLAMA3.