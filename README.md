Customer Segmentation with K-means

1. Giới thiệu

Dự án này thực hiện phân đoạn khách hàng (Customer Segmentation) bằng thuật toán K-means.

Mục tiêu là phân nhóm khách hàng dựa trên các thuộc tính: Gender, Age, Annual Income ($), Spending Score, Profession, Work Experience, Family Size, từ đó dễ dàng xác định các nhóm khách hàng VIP, trung bình, hay ít chi tiêu.

Giao diện web đơn giản cho phép người dùng nhập thông tin khách hàng và nhận cluster dự đoán.

2. Công nghệ & Thư viện sử dụng

Ngôn ngữ lập trình: Python 3.10+

Backend: Flask, Flask-CORS

Machine Learning: scikit-learn (KMeans, LabelEncoder)

Frontend: HTML + JavaScript

Visualization: Matplotlib, Seaborn

Lưu model: joblib

3. Cấu trúc dự án

```bash
project/
│
├─ app.py                # Flask backend và API /predict
├─ kmeans_model.pkl       # Mô hình KMeans đã train
├─ gender_encoder.pkl     # Encoder cho Gender
├─ profession_encoder.pkl # Encoder cho Profession
├─ Customers.csv          # Dữ liệu mẫu (tuỳ chọn)
└─ templates/
    └─ index.html         # Giao diện web nhập dữ liệu
```

4. Mô tả dữ liệu

Gender: Male / Female

Age: Tuổi khách hàng

Annual Income ($): Thu nhập hàng năm

Spending Score (1-100): Điểm chi tiêu

Profession: Nghề nghiệp (Student, Engineer, Doctor, Artist, Other)

Work Experience: Số năm kinh nghiệm làm việc

Family Size: Số thành viên trong gia đình

5. Phân tích kết quả

Mô hình K-means phân khách hàng thành 5 nhóm:

Cluster	Nhãn Segment

- 0	High Income - High Spending (VIP)

- 1	Low Income - Low Spending

- 2	Low Income - High Spending

- 3	High Income - Low Spending

- 4	Middle Income - Moderate Spending

Nhóm này giúp team marketing tập trung chiến lược bán hàng theo từng phân khúc.

6. Hình ảnh giao diện

Giao diện nhập dữ liệu

<img width="517" height="797" alt="image" src="https://github.com/user-attachments/assets/30f2d889-f283-4e93-8885-c5cc83cba9cb" />

Giao diện hiển thị kết quả

<img width="510" height="907" alt="image" src="https://github.com/user-attachments/assets/3826e2b1-2b1b-4ff2-9371-4f0702b7080a" />



7. Ghi chú

Cần giữ 7 thuộc tính đầy đủ khi dự đoán.

Gender và Profession được encode bằng LabelEncoder trước khi predict.

CORS đã bật sẵn nên frontend có thể chạy trên port khác với backend.
