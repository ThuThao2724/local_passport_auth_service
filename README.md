# Câu 3 – Local Passport Auth Service

## 📌 Mô tả
Ứng dụng Node.js/Express sử dụng **passport-local** để xác thực người dùng.  
- Khi đăng ký, user được lưu vào MongoDB.  
- Khi đăng nhập, Passport tạo session và lưu cookie `connect.sid`.  
- Người dùng đã đăng nhập có thể truy cập vào route `/auth/profile`.  

---

## 🚀 Cách chạy

1. Cài dependencies:
   npm install express mongoose express-session passport passport-local connect-mongo

Chạy MongoDB (nếu chưa):

mongod --dbpath C:\data\db


Chạy server:

node app.js


Server mặc định chạy ở:

http://localhost:3000

🔑 Các API
1. Đăng ký (Register)

POST /auth/register

Body (JSON):

{
  "username": "thao",
  "password": "123456"
}


Response: "User registered successfully"

2. Đăng nhập (Login)

POST /auth/login

Body (JSON):

{
  "username": "thao",
  "password": "123456"
}


Response: "Login successful"

Postman → tab Cookies → có cookie connect.sid

3. Lấy thông tin Profile

GET /auth/profile

Response khi đăng nhập thành công:

Hello thao, you are authenticated!


Nếu chưa login → 401 Unauthorized

4. Đăng xuất (Logout)

GET /auth/logout

Response: "Logged out"

Cookie connect.sid bị xóa khỏi Postman và session bị xóa trong MongoDB.

🧪 Kiểm tra bằng MongoDB
use passport_local_demo
db.users.find().pretty()
db.sessions.find().pretty()

📷 Quy trình test trên Postman

POST /auth/register → tạo user

POST /auth/login → login và sinh session

GET /auth/profile → đọc thông tin user từ session

GET /auth/logout → xóa session
      ```bash

