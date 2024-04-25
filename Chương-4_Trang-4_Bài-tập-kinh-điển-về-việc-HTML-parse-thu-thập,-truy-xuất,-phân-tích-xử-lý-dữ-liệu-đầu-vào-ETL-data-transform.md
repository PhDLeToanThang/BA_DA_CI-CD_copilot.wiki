# Bài tập về việc HTML parse thu thập, truy xuất, phân tích xử lý dữ liệu đầu vào ETL data transform:

```OLLAMA3
Tôi đang có 1 file myspecs.html có nội dung ví dụ sau:
<?xml version="1.0" encoding="utf-8"?> <!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd"> <html xmlns="http://www.w3.org/1999/xhtml"> <head> <meta name="generator" content="lshw-B.02.18" /> <style type="text/css"> .first {font-weight: bold; margin-left: none; padding-right: 1em;vertical-align: top; } .second {padding-left: 1em; width: 100%; vertical-align: center; } .id {font-family: monospace;} .indented {margin-left: 2em; border-left: dotted thin #dde; padding-bottom: 1em; } .node {border: solid thin #ffcc66; padding: 1em; background: #ffffcc; } .node-unclaimed {border: dotted thin #c3c3c3; padding: 1em; background: #fafafa; color: red; } .node-disabled {border: solid thin #f55; padding: 1em; background: #fee; color: gray; } </style> <title>geoai-server</title> </head> <body> <div class="indented"> <table width="100%" class="node" summary="attributes of geoai-server"> <thead><tr><td class="first">id:</td><td class="second"><div class="id">geoai-server</div></td></tr></thead> <tbody> <tr><td class="first">description: </td><td class="second">Mini Tower Computer</td></tr> <tr><td class="first">product: </td><td class="second">HP Z620 Workstation (G6C36US#ABA)</td></tr> <tr><td class="first">vendor: </td><td class="second">Hewlett-Packard</td></tr> <tr><td class="first">serial: </td><td class="second">2UA4251XTQ</td></tr> <tr><td class="first">width: </td><td class="second">64 bits</td></tr> <tr><td class="first">capabilities: </td><td class="second"><dfn title="SMBIOS version 2.7">smbios-2.7</dfn> <dfn title="DMI version 2.7">dmi-2.7</dfn> <dfn title="Symmetric Multi-Processing">smp</dfn> <dfn title="32-bit processes">vsyscall32</dfn> </td></tr> <tr><td class="first">configuration:</td><td class="second"><table summary="configuration of geoai-server"><tr><td class="sub-first"> boot</td><td>=</td><td>normal</td></tr><tr><td class="sub-first"> chassis</td><td>=</td><td>mini-tower</td></tr><tr><td class="sub-first"> family</td><td>=</td><td>103C_53335X G=D</td></tr><tr><td class="sub-first"> sku</td><td>=</td><td>G6C36US#ABA</td></tr><tr><td class="sub-first"> uuid</td><td>=</td><td>00B085CD-99F0-E311-833C-A0D3C11AFCF0</td></tr></table></td></tr> </tbody></table></div> <div class="indented"> <div class="indented"> <table width="100%" class="node" summary="attributes of core"> <thead><tr><td class="first">id:</td><td class="second"><div class="id">core</div></td></tr></thead> <tbody> <tr><td class="first">description: </td><td class="second">Motherboard</td></tr> <tr><td class="first">product: </td><td class="second">158A</td></tr> <tr><td class="first">vendor: </td><td class="second">Hewlett-Packard</td></tr> <tr><td class="first">physical id: </td><td class="second"><div class="id">0</div></td></tr> <tr><td class="first">version: </td><td class="second">0.00</td></tr> <tr><td class="first">serial: </td><td class="second">2UA4251XTQ</td></tr> </tbody> </table></div>
tôi muốn dùng python và các thư viện như beautiful soup... để html parse file htl trên để lấy ra dữ liệu CSV thành các cột giá trị ?
```

;) ;) ;)  --> Khó quá bỏ qua ?  AI/ML trả lời:

```OLLAMA3
Chào bạn! Để phân tích cú pháp HTML và trích xuất dữ liệu từ file HTML của bạn, chúng ta có thể sử dụng thư viện BeautifulSoup trong Python. Dưới đây là một ví dụ về cách bạn có thể sử dụng BeautifulSoup để lấy ra dữ liệu CSV từ file HTML của bạn:
Khi bạn chạy mã này, nó sẽ lấy dữ liệu từ file HTML và in ra dạng CSV với các cột giá trị. Bạn có thể thay đổi hoặc tùy chỉnh mã theo nhu cầu của mình để lấy các giá trị cụ thể hoặc xử lý dữ liệu theo mong muốn.

Hãy thử và cho tôi biết nếu bạn gặp bất kỳ vấn đề nào hoặc có yêu cầu khác. Tôi sẽ cố gắng giúp bạn!
```

```python
from bs4 import BeautifulSoup

# Đọc nội dung của file HTML
with open('myspecs.html', 'r') as file:
    html_content = file.read()

# Phân tích cú pháp HTML bằng BeautifulSoup
soup = BeautifulSoup(html_content, 'html.parser')

# Tìm tất cả các phần tử <tr> trong bảng
rows = soup.find_all('tr')

# Tạo danh sách các dòng CSV
csv_rows = []

# Lặp qua từng dòng và lấy giá trị từ các cột
for row in rows:
    csv_row = []
    cols = row.find_all('td')
    for col in cols:
        csv_row.append(col.text.strip())
    csv_rows.append(csv_row)

# In ra dữ liệu CSV
for row in csv_rows:
    print(','.join(row))
```

Mình giải bài tập này như sau:

- Bước 1. Tạo thư mục và copy file myspecs.html vào thư mục data:

![image](https://github.com/PhDLeToanThang/BA_DA_CI-CD_copilot/assets/106635733/486d6e2b-c336-4799-ae23-ee40e153b84f)

- Bước 2. Tạo một project vào notebook 

![image](https://github.com/PhDLeToanThang/BA_DA_CI-CD_copilot/assets/106635733/082b7d50-ec15-48e1-85de-1d40f00bfa50)

- Bước 3. Copy source code do AI trả lời vào và sửa debug rồi chạy test kiểm tra code, kết quả sẽ căn chỉnh tiếp cho tới khi dùng được hoàn chỉnh.

![image](https://github.com/PhDLeToanThang/BA_DA_CI-CD_copilot/assets/106635733/9465b7a5-9840-4dc0-a6e4-9ea1e3e413e6)

Việc tiếp theo là phân tích, tích hợp với các tools khác như excel, SQL ... không bàn tới trong bài tập này.

