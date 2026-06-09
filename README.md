# Lab 5 v4 - Dockerized Multi-Model AI Inference Service for AIoT

## 1. Giới thiệu

Dự án này là bài thực hành **Lab 5 v4** thuộc học phần **Triển khai, phát triển ứng dụng AI và IoT**.

Mục tiêu của bài lab là xây dựng và triển khai một **AI Inference Service** có khả năng xử lý dữ liệu cảm biến IoT và ảnh. Hệ thống được xây dựng bằng **FastAPI**, hỗ trợ kiểm thử qua API, giao diện upload ảnh và được đóng gói bằng **Docker** để chạy ổn định hơn trên nhiều môi trường khác nhau.

Lab 5 không tập trung vào việc train lại model, mà tập trung vào quá trình **triển khai model đã có thành một service hoàn chỉnh**.

---

## 2. Mục tiêu bài lab

Sau khi hoàn thành bài lab, sinh viên có thể:

* Phân biệt được **train model** và **inference model**.
* Chạy được AI service bằng **FastAPI**.
* Kiểm tra trạng thái hệ thống thông qua endpoint `/health`.
* Test API bằng giao diện Swagger tại `/docs`.
* Upload ảnh và phân loại ảnh bằng model AI.
* Quan sát kết quả dự đoán gồm **top-k class**, **confidence** và **inference time**.
* Ghi log kết quả inference vào thư mục `outputs`.
* Đóng gói ứng dụng bằng **Docker**.
* Build Docker image và chạy Docker container.
* Hiểu các khái niệm: **Dockerfile**, **image**, **container**, **port mapping**, **volume** và **Docker Compose**.
* So sánh được sự khác nhau giữa chạy local bằng Python và chạy bằng Docker.

---

## 3. Công nghệ sử dụng

Dự án sử dụng các công nghệ chính:

* Python
* FastAPI
* Uvicorn
* ONNX Runtime
* Pillow
* NumPy
* Docker
* Docker Compose

---

## 4. Cấu trúc thư mục

```text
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
├── RUN_GUIDE.md
└── README.md
```

---

## 5. Các endpoint chính

| Endpoint                    | Chức năng                                 |
| --------------------------- | ----------------------------------------- |
| `/health`                   | Kiểm tra trạng thái hoạt động của service |
| `/docs`                     | Giao diện Swagger UI để test API          |
| `/model-info`               | Xem thông tin model đang sử dụng          |
| `/detect-anomaly`           | Phát hiện bất thường dữ liệu IoT          |
| `/forecast`                 | Dự báo dữ liệu cảm biến                   |
| `/predict-risk`             | Dự đoán mức rủi ro và đưa ra khuyến nghị  |
| `/vision/model-info`        | Xem thông tin model ảnh                   |
| `/classify-image`           | Phân loại ảnh và trả kết quả JSON         |
| `/classify-image-annotated` | Trả ảnh kết quả có gắn nhãn dự đoán       |
| `/classify-image-demo`      | Giao diện upload ảnh để kiểm thử          |

---

## 6. Cách chạy local bằng Python

### Bước 1: Mở terminal trong thư mục project

```cmd
D:
cd "D:\CNTT 1701\HOCKI3\IOT\LAB5\lab5_dockerized_multimodel_aiot_inference_service_v4"
```

### Bước 2: Tạo môi trường ảo

```cmd
python -m venv .venv
```

### Bước 3: Kích hoạt môi trường ảo

```cmd
.venv\Scripts\activate
```

### Bước 4: Cài đặt thư viện

```cmd
pip install -r requirements.txt
```

### Bước 5: Tải model ảnh

```cmd
python scripts\download_vision_model.py
```

Sau khi tải thành công, kiểm tra thư mục:

```cmd
dir models\vision
```

Cần thấy các file:

```text
squeezenet1.1-7.onnx
imagenet_classes.txt
```

### Bước 6: Chạy FastAPI service

```cmd
uvicorn app.main:app --reload
```

Khi chạy thành công, terminal sẽ hiển thị:

```text
Uvicorn running on http://127.0.0.1:8000
```

---

## 7. Kiểm tra service khi chạy local

Mở trình duyệt và truy cập các đường dẫn sau:

### Kiểm tra trạng thái service

```text
http://127.0.0.1:8000/health
```

Kết quả mong đợi:

```json
{
  "service_status": "ok",
  "vision_model_loaded": true
}
```

### Kiểm tra Swagger UI

```text
http://127.0.0.1:8000/docs
```

Trang này dùng để xem và test các API endpoint.

### Kiểm tra giao diện upload ảnh

```text
http://127.0.0.1:8000/classify-image-demo
```

Tại đây có thể chọn ảnh, upload ảnh và xem kết quả phân loại ảnh.

---

## 8. Đóng gói bằng Docker

### Bước 1: Build Docker image

```cmd
docker build -t lab5-aiot-inference:v4 .
```

Ý nghĩa lệnh:

* `docker build`: tạo Docker image.
* `-t lab5-aiot-inference:v4`: đặt tên image là `lab5-aiot-inference` với tag `v4`.
* `.`: sử dụng Dockerfile trong thư mục hiện tại.

### Bước 2: Kiểm tra Docker image

```cmd
docker images
```

Cần thấy image:

```text
lab5-aiot-inference:v4
```

### Bước 3: Chạy Docker container

```cmd
docker run --rm --name lab5-aiot-api -p 8000:8000 -v "%cd%\outputs:/app/outputs" -v "%cd%\models\vision:/app/models/vision" lab5-aiot-inference:v4
```

Ý nghĩa lệnh:

* `docker run`: chạy container từ image.
* `--rm`: tự xóa container sau khi dừng.
* `--name lab5-aiot-api`: đặt tên container là `lab5-aiot-api`.
* `-p 8000:8000`: ánh xạ port 8000 của máy host vào port 8000 trong container.
* `-v "%cd%\outputs:/app/outputs"`: mount thư mục `outputs` để lưu log ra máy thật.
* `-v "%cd%\models\vision:/app/models/vision"`: mount thư mục chứa model ảnh vào container.
* `lab5-aiot-inference:v4`: image được dùng để chạy container.

Sau khi chạy container thành công, mở trình duyệt:

```text
http://127.0.0.1:8000/health
http://127.0.0.1:8000/docs
http://127.0.0.1:8000/classify-image-demo
```

---

## 9. Chạy bằng Docker Compose

Ngoài cách dùng `docker run`, có thể chạy service bằng Docker Compose.

### Chạy hệ thống

```cmd
docker compose up --build
```

### Xem trạng thái container

```cmd
docker compose ps
```

### Xem logs

```cmd
docker compose logs -f
```

### Dừng hệ thống

```cmd
docker compose down
```

Docker Compose giúp mô tả cấu hình chạy service trong file `docker-compose.yml`, giúp giảm việc phải gõ lệnh `docker run` quá dài.

---

## 10. Ý nghĩa của Docker trong bài lab

Docker giúp đóng gói toàn bộ hệ thống gồm:

* Source code.
* Thư viện Python.
* Model AI.
* Cấu hình chạy FastAPI.
* Thư mục ghi log.
* Các file mẫu để test API.

Khi không dùng Docker, hệ thống phụ thuộc nhiều vào môi trường máy cá nhân như phiên bản Python, thư viện, đường dẫn model và cấu hình hệ điều hành. Khi chuyển sang máy khác, project có thể bị lỗi do thiếu thư viện hoặc sai version.

Khi dùng Docker, môi trường chạy được đóng gói trong Docker image. Từ image này có thể tạo container để chạy hệ thống ổn định hơn, dễ chia sẻ hơn và gần với môi trường triển khai thực tế hơn.

Docker không làm model AI chính xác hơn, nhưng giúp hệ thống dễ triển khai, dễ kiểm thử và giảm lỗi môi trường.

---



## 11. Kết quả đạt được

Sau khi hoàn thành bài lab, hệ thống có thể:

* Chạy API local bằng FastAPI.
* Kiểm tra trạng thái hệ thống qua `/health`.
* Test API qua Swagger UI tại `/docs`.
* Upload ảnh và nhận kết quả phân loại.
* Trả về kết quả top-k class, confidence và inference time.
* Ghi log kết quả inference vào thư mục `outputs`.
* Build Docker image `lab5-aiot-inference:v4`.
* Chạy Docker container `lab5-aiot-api`.
* Chạy hệ thống bằng Docker Compose.
* So sánh được chạy local và chạy Docker.

---

## 12. Minh chứng cần nộp

<img width="1920" height="907" alt="image" src="https://github.com/user-attachments/assets/dec7b468-6bc4-4fda-8cc4-843456580688" />
<img width="1888" height="886" alt="image" src="https://github.com/user-attachments/assets/00392db0-979a-48ee-83c7-dbc43a885215" />


