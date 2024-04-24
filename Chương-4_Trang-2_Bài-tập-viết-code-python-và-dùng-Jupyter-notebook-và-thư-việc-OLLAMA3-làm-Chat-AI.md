# Bài tập viết code python và dùng Jupyter notebook và thư việc OLLAMA3 làm Chat AI

## Bước 1. Mở CMD gọi lệnh chạy Jupter notebook từ cmd

cd c:\python311\workspaces
c:\python311\workspaces>jupyter notebook 

![image](https://github.com/PhDLeToanThang/BA_DA_CI-CD_copilot/assets/106635733/aa414cf6-eea9-40fa-ac15-a032f0699a56)


## Bước 2. Tạo project có tên ollama3.ipynb

```ipynb
import ollama
response = ollama.chat(model='llama3', messages=[
  {
    'role': 'user',
    'content': 'Why is the sky blue?',
  },
])
print(response['message']['content'])
```

Khi chạy run: kết quả chat đợi:

![image](https://github.com/PhDLeToanThang/BA_DA_CI-CD_copilot/assets/106635733/fcd4ec7f-f35d-415e-b13a-71d4c333a7f3)

# Xây dựng Chatbot trên Jupyter Python Local để tương tác với ChatGPT

## Bước 3. Cải tiến lại câu hỏi sang tiếng Việt nam:

```ipynb
import ollama
response = ollama.chat(model='llama3', messages=[
  {
    'role': 'user',
    'content': 'Tại sao bầu trời là màu xanh dương, xin bạn hãy trả lời bằng tiếng Việt nam?',
  },
])
print(response['message']['content'])
```

- Kết quả sau khi bấm run đợi:

![image](https://github.com/PhDLeToanThang/BA_DA_CI-CD_copilot/assets/106635733/003f503f-ebc9-4684-881c-b0dc523d1bde)

## Bước 4. Bắt đầu khúc quay gấp của học viên người dùng Việt:

- Mình thay câu hỏi, ví dụ để nói về độ mở tư duy của câu hỏi khó:

```ipynb
import ollama
response = ollama.chat(model='llama3', messages=[
  {
    'role': 'user',
    'content': 'Bầu trời Hà nội hôm nay u ám, nhiều mây và có thể có giông, tại sao độ ẩm cao, nhiệt độ không cao 27 độ nhưng lại bị ôi ả, ban giải thích bằng tiếng việt nam?',
  },
])
print(response['message']['content'])
```

![image](https://github.com/PhDLeToanThang/BA_DA_CI-CD_copilot/assets/106635733/de43db67-4e15-41f3-bc60-83dc8fd5ee12)
