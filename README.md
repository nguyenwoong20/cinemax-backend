# Movie App Backend

Backend API cho ứng dụng xem phim, sử dụng Express + MongoDB + Socket.IO.

## 1) Yêu cầu hệ thống

- Node.js 18+ (khuyến nghị)
- npm 9+
- MongoDB (local hoặc cloud)

## 2) Cài đặt

```bash
cd server
npm install
```

## 3) Cấu hình môi trường

Tạo file `.env` trong thư mục `server` với nội dung mẫu:

```env
PORT=4000
NODE_ENV=development
MONGODB_URI=mongodb://127.0.0.1:27017/appxemphim

JWT_SECRET=your_jwt_secret
JWT_EXPIRE=7d

CLIENT_URL=http://localhost:3000

EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_email_app_password

GOOGLE_CLIENT_ID=your_google_web_client_id
GOOGLE_ANDROID_CLIENT_ID=your_google_android_client_id
```

### Biến môi trường quan trọng

- `PORT`: cổng chạy API
- `MONGODB_URI`: chuỗi kết nối MongoDB
- `JWT_SECRET`: khóa ký JWT
- `JWT_EXPIRE`: thời gian hết hạn token (ví dụ `7d`, `24h`)
- `CLIENT_URL`: domain frontend cho CORS và Socket.IO
- `EMAIL_USER`, `EMAIL_PASS`: dùng gửi OTP email
- `GOOGLE_CLIENT_ID`, `GOOGLE_ANDROID_CLIENT_ID`: dùng cho Google Login

## 4) Chạy dự án

```bash
# Development
npm run dev

# Production
npm start
```

Server chạy tại: `http://localhost:<PORT>`

## 5) Cấu trúc chính

```text
server/
├─ src/
│  ├─ controllers/
│  ├─ middleware/
│  ├─ models/
│  │  └─ example data/
│  ├─ routes/
│  ├─ services/
│  ├─ utils/
│  └─ server.js
├─ docs/
├─ package.json
└─ README.md
```

## 6) API endpoints

Base URL: `/api`

### Auth (`/api/auth`)

- `POST /register`
- `POST /login`
- `POST /verify-email`
- `POST /google-login`
- `POST /resend-verify-otp`
- `POST /forgot-password`
- `POST /reset-password`

### User (`/api/user`) - cần token

- `GET /`
- `GET /:id`
- `PUT /:id`
- `DELETE /:id`

### Movies (`/api/movies`)

- `GET /`
- `GET /banner`
- `GET /category/:slug`
- `GET /country/:slug`
- `GET /year/:year`
- `GET /limit/:limit`
- `GET /:slug`
- `POST /`
- `PUT /:id`
- `DELETE /:id`

### Categories (`/api/categories`)

- `GET /`
- `POST /`
- `DELETE /:id`

### Countries (`/api/countries`)

- `GET /`
- `POST /`
- `DELETE /:id`

### Comments (`/api/comments`)

- `GET /:movieId`
- `POST /add` (cần token)
- `PUT /:movieId/:commentId` (cần token)
- `DELETE /:movieId/:commentId` (cần token)

### Bookmarks (`/api/bookmarks`) - cần token

- `GET /`
- `POST /`
- `DELETE /:movieId`
- `GET /check/:movieId`

### Saved Movies (`/api/saved-movies`) - cần token

- `GET /`
- `POST /`
- `DELETE /:movieID`

### Watch Rooms (`/api/watch-rooms`) - cần token

- `POST /`
- `GET /`
- `GET /:code`
- `POST /:code/join`
- `POST /:code/leave`
- `DELETE /:code`

### Proxy image

- `GET /api/proxy/image?url=<image_url>`

## 7) Xác thực

Các route cần đăng nhập yêu cầu header:

```http
Authorization: Bearer <token>
```

## 8) Socket.IO (Realtime watch room)

Server bật Socket.IO cùng cổng API. Các event chính:

- Client gửi: `join-room`, `leave-room`, `video-play`, `video-pause`, `video-seek`, `episode-change`, `sync-request`, `close-room`
- Server trả: `sync-state`, `user-joined`, `user-left`, `video-play`, `video-pause`, `video-seek`, `episode-change`, `room-closed`

## 9) Gợi ý test nhanh

- Dùng Postman/Insomnia/Thunder Client để test REST API
- Dùng frontend client để test luồng realtime của watch room

## 10) Lưu ý

- Không commit file `.env`
- `PORT` hiện đang lấy trực tiếp từ env, cần đảm bảo biến này luôn được khai báo
- Nên đặt `CLIENT_URL` cụ thể khi deploy để giới hạn CORS
