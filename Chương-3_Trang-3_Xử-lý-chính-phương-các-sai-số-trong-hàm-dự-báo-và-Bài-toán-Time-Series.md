# Sai số trong dự báo Predict và Forcast là gì?

_Ví dụ: Predicted Numbers do Tensoflow sau train ML: 3/4/2024: 2, 26, 28, 40, 41, 45 | ket qua that: 07, 11, 14, 22, 29, 34

                                        MAE = (|2 - 7| + |26 - 11| + |28 - 14| + |40 - 22| + |41 - 29| + |45 - 34|) / 6
                                                        MAE = (5 + 5 + 4 + 18 + 12 + 11) / 6 = 55 / 6 ≈ 9.166

-> Sai số của Predicted Numbers do Tensoflow tính giá trị trung bình sau khi train Machine Learning ? và cẩn điều chỉnh như thế nào cho kết quả chính xác hơn?

- Để tính toán sai số của dự đoán của TensorFlow sau khi huấn luyện mô hình, chúng ta có thể sử dụng một số phép đo sai số phổ biến, chẳng hạn như sai số trung bình tuyệt đối (Mean Absolute Error - MAE) hoặc sai số bình phương trung bình (Mean Squared Error - MSE). 

Dưới đây, tôi sẽ tính toán sai số bằng cách sử dụng MAE:
- Dự đoán của TensorFlow: 4, 12, 19,23, 36, 41 (viết tắt - pre1)
- Kết quả thực tế: 14, 18, 22, 29, 36, 37 (viết tắt - res1)

- Để tính toán MAE, chúng ta sẽ lấy trung bình tổng giá trị tuyệt đối của hiệu giữa dự đoán và kết quả thực tế:

MAE = (|2 - 7| + |26 - 11| + |28 - 14| + |40 - 22| + |41 - 29| + |45 - 34|) / 6

- Sau khi tính toán, ta có:  MAE = (5 + 5 + 4 + 18 + 12 + 11) / 6 = 55 / 6 ≈ 9.166

Vậy, sai số trung bình tuyệt đối (MAE) của dự đoán của TensorFlow sau khi huấn luyện là khoảng 9.166.

Để cải thiện độ chính xác và giảm sai số, bạn có thể thử một số phương pháp sau:
- Kiểm tra lại quá trình huấn luyện: Đảm bảo rằng mô hình đã được huấn luyện với đủ lượng dữ liệu và số lượng epoch phù hợp.
- Tăng kích thước mạng: Thử tăng số lượng layer hoặc số lượng hidden units trong mạng nơ-ron để mô hình có khả năng học tốt hơn.
- Tăng số lượng epoch: Huấn luyện mô hình trong thời gian lâu hơn để có thể học được các mẫu phức tạp hơn trong dữ liệu.
- Kiểm tra lại dữ liệu: Xem xét xem dữ liệu có vấn đề gì không, ví dụ như có giá trị ngoại lai (outliers) hay không.
- Sử dụng kỹ thuật tăng cường dữ liệu (data augmentation): Áp dụng các phép biến đổi dữ liệu như xoay, phóng to, thu nhỏ, lật hình ảnh, để tăng cường dữ liệu huấn luyện và giảm overfitting. 
- Có thể cần thử nghiệm và điều chỉnh nhiều phương pháp khác nhau để đạt được độ chính xác mong muốn cho mô hình của bạn.