# মরিচ (Morich) - Telegram Income Project

## Overview
মরিচ হলো একটি ওয়েব প্রজেক্ট যেখানে ইউজাররা **Telegram Login** ব্যবহার করে লগইন করতে পারে এবং টাস্ক/অ্যাড দেখে ইনকাম করতে পারে।

## Features
- Telegram Login widget authentication
- Dashboard: Task list, balance, referrals
- Earn by completing tasks or viewing ads
- Referral system with bonus
- Withdraw request handling
- Admin routes for managing users and withdraws
- Telegram Bot notifications

## Tech Stack
- Node.js + Express.js
- MongoDB
- JWT-based session auth
- Telegram Bot API
- Vanilla HTML/CSS/JS frontend

## Setup Instructions

1. Clone the repository:
```bash
git clone https://github.com/<your-username>/morich.git
cd morich
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file using `.env.example` as template

4. Seed initial tasks (optional):
```bash
node seed.js
```

5. Start server:
```bash
npm start
```

6. Start Telegram bot:
```bash
npm run bot
```

7. Visit: `http://localhost:3000` and login via Telegram widget

## Important Notes
- `.env` **should not** be pushed to GitHub
- Use HTTPS in production (Telegram widget requires TLS)
- Implement proper payment gateway for withdrawals
- Add admin panel UI if needed

## License
MIT
