Lab 5 v4 - Dockerized Multi-Model AI Inference Service for AIoT
1. Giới thiệu
Dự án này là bài thực hành Lab 5 thuộc học phần Triển khai, phát triển ứng dụng AI và IoT.
Mục tiêu của bài lab là xây dựng và triển khai một AI Inference Service có khả năng xử lý dữ liệu cảm biến và ảnh, sau đó đóng gói hệ thống bằng Docker để chạy ổn định hơn trên nhiều môi trường khác nhau.
Lab 5 không tập trung vào việc train lại model, mà tập trung vào quá trình triển khai model đã có thành một service hoàn chỉnh.
________________________________________
2. Mục tiêu bài lab
Sau khi hoàn thành bài lab, sinh viên có thể:
•	Phân biệt được train model và inference model.
•	Chạy được AI service bằng FastAPI.
•	Kiểm tra API thông qua /health và /docs.
•	Upload ảnh để phân loại bằng model AI.
•	Quan sát kết quả top-k class, confidence và inference time.
•	Ghi log kết quả inference vào thư mục outputs.
•	Đóng gói ứng dụng bằng Docker.
•	Build Docker image và chạy Docker container.
•	Hiểu port mapping, volume, image, container và Docker Compose.
•	So sánh sự khác nhau giữa chạy local bằng Python và chạy bằng Docker.
________________________________________
3. Công nghệ sử dụng
Dự án sử dụng các công nghệ chính:
•	Python
•	FastAPI
•	Uvicorn
•	ONNX Runtime
•	Pillow
•	NumPy
•	Docker
•	Docker Compose
________________________________________
4. Cấu trúc thư mục
lab5_dockerized_multimodel_aiot_inference_service_v4/
│
├── app/
│   └── main.py
│
├── models/
│   └── vision/
│
├── outputs/
│
├── scripts/
│   └── download_vision_model.py
│
├── sample_images/
│
├── sample_requests/
│
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md
________________________________________
5. Các endpoint chính
Endpoint	Chức năng
/health	Kiểm tra trạng thái service
/docs	Giao diện Swagger UI để test API
/model-info	Xem thông tin model
/detect-anomaly	Phát hiện bất thường dữ liệu IoT
/forecast	Dự báo dữ liệu cảm biến
/predict-risk	Dự đoán mức rủi ro và khuyến nghị
/vision/model-info	Xem thông tin model ảnh
/classify-image	Phân loại ảnh và trả JSON
/classify-image-annotated	Trả ảnh đã gắn nhãn dự đoán
/classify-image-demo	Giao diện upload ảnh để kiểm thử
________________________________________
6. Cách chạy local bằng Python
Bước 1: Mở terminal trong thư mục project
D:
cd "D:\CNTT 1701\HOCKI3\IOT\LAB5\lab5_dockerized_multimodel_aiot_inference_service_v4"
Bước 2: Tạo môi trường ảo
python -m venv .venv
Bước 3: Kích hoạt môi trường ảo
.venv\Scripts\activate
Bước 4: Cài thư viện
pip install -r requirements.txt
Bước 5: Tải model ảnh
python scripts\download_vision_model.py
Bước 6: Chạy FastAPI
uvicorn app.main:app --reload
Sau khi chạy thành công, mở trình duyệt:
http://127.0.0.1:8000
________________________________________
7. Kiểm tra service
Mở các đường dẫn sau:
http://127.0.0.1:8000/health
Dùng để kiểm tra service có hoạt động hay không.
http://127.0.0.1:8000/docs
Dùng để test API bằng Swagger UI.
http://127.0.0.1:8000/classify-image-demo
Dùng để upload ảnh và xem kết quả phân loại.
________________________________________
8. Đóng gói bằng Docker
Bước 1: Build Docker image
docker build -t lab5-aiot-inference:v4 .
Bước 2: Kiểm tra image
docker images
Cần thấy image:
lab5-aiot-inference    v4
Bước 3: Chạy container
docker run --rm --name lab5-aiot-api -p 8000:8000 -v "%cd%\outputs:/app/outputs" -v "%cd%\models\vision:/app/models/vision" lab5-aiot-inference:v4
Sau đó mở trình duyệt:
http://127.0.0.1:8000/health
http://127.0.0.1:8000/docs
http://127.0.0.1:8000/classify-image-demo
________________________________________
9. Chạy bằng Docker Compose
Ngoài cách dùng docker run, có thể chạy bằng Docker Compose:
docker compose up --build
Xem trạng thái container:
docker compose ps
Xem logs:
docker compose logs -f
Dừng hệ thống:
docker compose down
________________________________________
10. Ý nghĩa của Docker trong bài lab
Docker giúp đóng gói toàn bộ hệ thống gồm:
•	Source code
•	Thư viện Python
•	Model AI
•	Cấu hình chạy FastAPI
•	Thư mục ghi log
Khi không dùng Docker, hệ thống phụ thuộc vào môi trường máy cá nhân như Python, thư viện, đường dẫn model và phiên bản package. Khi dùng Docker, môi trường chạy được đóng gói trong image, giúp hệ thống dễ chạy lại, dễ chia sẻ và gần với môi trường triển khai thực tế hơn.
Docker không làm model AI chính xác hơn, nhưng giúp hệ thống chạy ổn định hơn và giảm lỗi môi trường khi chuyển sang máy khác.
________________________________________
11. So sánh chạy local và chạy bằng Docker
Tiêu chí	Chạy local bằng Python	Chạy bằng Docker
Môi trường	Phụ thuộc máy cá nhân	Đóng gói trong image
Cài thư viện	Cài bằng pip	Cài trong Docker image
Chạy API	Uvicorn chạy trực tiếp	Uvicorn chạy trong container
Đường dẫn	Theo máy thật	Theo đường dẫn trong container
Port	Dùng trực tiếp port 8000	Cần map port 8000:8000
Log	Ghi vào thư mục local	Cần volume để lưu log
Chia sẻ	Dễ lỗi khi chuyển máy	Dễ chạy lại hơn
Triển khai thực tế	Thấp hơn	Gần thực tế hơn
________________________________________
12. Liên hệ với Lab 3 và Lab 4
Lab 5 có liên hệ trực tiếp với Lab 3 và Lab 4.
•	Lab 3 tập trung vào phát hiện bất thường dữ liệu IoT.
•	Lab 4 tập trung vào dự báo dữ liệu cảm biến.
•	Lab 5 đưa các chức năng đó thành service có API, log, Docker image và container.
Cụ thể:
Lab	Nội dung	Ánh xạ trong Lab 5
Lab 3	Phát hiện bất thường	Endpoint /detect-anomaly
Lab 4	Dự báo tương lai	Endpoint /forecast
Lab 5	Triển khai service	FastAPI, Docker, logs, container
________________________________________
13. Kết quả đạt được
Sau khi hoàn thành bài lab, hệ thống có thể:
•	Chạy API local bằng FastAPI.
•	Kiểm tra trạng thái qua /health.
•	Test API qua Swagger UI /docs.
•	Upload ảnh và nhận kết quả phân loại.
•	Ghi log kết quả inference.
•	Build Docker image.
•	Chạy Docker container.
•	Chạy hệ thống bằng Docker Compose.
•	So sánh được chạy local và chạy Docker.
________________________________________
14. Minh chứng cần nộp
<img width="1920" height="907" alt="image" src="https://github.com/user-attachments/assets/0c50aadc-0329-4f89-9c9e-cb718c648d7b" />

<img width="1888" height="886" alt="image" src="https://github.com/user-attachments/assets/58892ea2-5d37-4bca-9849-648d5e90555d" />



