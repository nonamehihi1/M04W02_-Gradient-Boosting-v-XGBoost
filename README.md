# M04W02_-Gradient-Boosting-v-XGBoost
Mô hình Gradient Boosting và XGBoost cho bài toán phân loại

I. Gradient Boosting

Ý tưởng chính là
+ Boosting: Xây dựng mô hình mạnh từ việc kết hợp nhiều mô hình yếu hơn
+ Gradient Descent: Sử dụng Gradient Descent

1. Bài toán hồi quy:
Ví dụ ban đầu có tập dữ liệu như này:
<img width="670" height="211" alt="image" src="https://github.com/user-attachments/assets/15207d80-d29f-42d8-b40b-0d0fe4234d34" />

B1: Ta sẽ lấy trung bình cộng của tập mà ta muốn dữ đoán = (88 + 76 + ... + 57) / 6 = 71.17 ~ 71.2. Làm note của cây đầu tiên
B2: Bắt đầu xây dựng cây: Ta sẽ lấy giá trị Weight(ban đầu) - Wieght(B1)
<img width="331" height="199" alt="image" src="https://github.com/user-attachments/assets/cff5f54d-2730-4c4e-a269-90fb51a0eb64" />

Giả sử sau khi xây dựng được cây như thế này :
<img width="932" height="458" alt="image" src="https://github.com/user-attachments/assets/a7eaafd8-e21e-422f-8104-7ab5939406e3" />

Và ta sẽ tính đầu ra của mỗi node lá bằng cách tính trung bình cộng:
<img width="696" height="290" alt="image" src="https://github.com/user-attachments/assets/da16aec2-74ec-473f-8945-ce4f730d0c4a" />

B3: Ta sẽ lấy giá trị cây đầu tiên (B1) + Giá trị đầu ra ở từng node lá tương ứng ở B2. Nhưng như vậy sẽ dẫn đến việc Overfitting, do đó thay vì + 
toàn bộ giá trị của node lá ở cây B2, người ta sẽ tính bằng cách nhân với một hệ số Learning Rate

<img width="934" height="404" alt="image" src="https://github.com/user-attachments/assets/1ae30210-8b00-4cbd-8a06-f98fc5148e5f" />
Ví dụ như hình ở trên, giá trị dự đoán của mô hình sẽ = 71.2 (B1) + 0.2(giá trị LR tự chọn)*16.8(giá trị ở node lá ) = 74.56, tương tự tính cho các trường hợp còn lại

B4: Cập nhật giá trị Wieght (B3) và tiếp tục tính trung bình wieght mới, đi qua cây tiếp và cập nhật trọng số 

2. Bài toán phân loại
Ta có tập dữ liệu như sau:
<img width="825" height="207" alt="image" src="https://github.com/user-attachments/assets/c5fb6d10-68c9-43e3-8a8c-dea90fae5504" />

Ta sẽ sử dụng Gradient Boost để dự đoán 'Use Social Media'. Do đây là bài toán phân loại nên sẽ có sự khác biệt so với bài toán hồi quy:
+ Mô hình không trực tiếp dự đoán, mà dự đoán log-odd(F(x))
+ Sau đó để có xác suất, ta phải đi qua hàm sigmoid

B1: tính log(odds) = loge(4/2) = 0.7 (4 là số giá trị đúng, 2 là số giá trị sai)
B2: Tính thông qua sigmoid để chuyển thành xác suất : e^log(odds) / (1 + e^log(odds)) = 0.67 ~ 0.7
B3: Sau khi đã có xác suất ban đầu, ta sẽ tính Residual = y - 0.7(B2)
<img width="520" height="227" alt="image" src="https://github.com/user-attachments/assets/1b113d59-6d99-4042-a727-41d1192fbb19" />
B4: Xây dựng cây như bình thường, ví dụ ta thu được cây như này:
<img width="416" height="266" alt="image" src="https://github.com/user-attachments/assets/3285d192-7592-4ec9-a568-798f02633577" />
B5: Tính log(odds) cho từng trường hợp và sử dụng sigmoid để tính xác suất output:
<img width="932" height="360" alt="image" src="https://github.com/user-attachments/assets/23ed2d8c-87de-4e96-b08f-ab5ad03c5a3e" />

<img width="930" height="453" alt="image" src="https://github.com/user-attachments/assets/e3160b11-9296-4113-8154-5ff1f0125aef" />

Tiếp tục làm như vậy cho đến khi nào thỏa mãn điều kiện của người dùng



II. XGBoost Boosting 
1. 
