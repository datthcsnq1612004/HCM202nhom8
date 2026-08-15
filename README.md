# Website + AI Chatbox Backend

Backend Node.js/Express gọi API tương thích OpenAI. Khóa API chỉ nằm trong `.env` ở máy chủ.

## Bảo mật quan trọng

Khóa từng được dán vào cuộc trò chuyện phải được xem là đã lộ. Hãy thu hồi khóa đó trên trang quản trị nhà cung cấp và tạo khóa mới. Không commit `.env` lên Git.

## Chạy

```bash
cp .env.example .env
npm install
npm start
```

Mở `http://localhost:3000`.

## Cấu hình

```env
AI_API_KEY=your-new-rotated-key
AI_API_BASE_URL=https://api.openai.com/v1
AI_MODEL=gpt-4.1-mini
AI_API_MODE=chat-completions
PORT=3000
MAX_OUTPUT_TOKENS=800
```

- API dạng `/chat/completions`: đặt `AI_API_MODE=chat-completions`.
- OpenAI Responses API: đặt `AI_API_MODE=responses`.
- Nếu là nhà cung cấp tương thích OpenAI, thay `AI_API_BASE_URL` và `AI_MODEL` theo tài liệu nhà cung cấp.

## Endpoint

- `GET /api/health`
- `POST /api/chat` với body `{ "message": "...", "history": [] }`

Backend có Helmet/CSP, rate limit 20 yêu cầu/phút/IP, giới hạn body, xác thực dữ liệu đầu vào, giới hạn lịch sử và không đưa khóa API xuống trình duyệt.
