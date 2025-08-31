
# BH LearnSphere (Simple Full-Stack MVP)

A clean, minimal LMS inspired by the spec. It includes:
- Auth (JWT), role-based dashboards
- Courses with lessons, enrollment, simple chat (Socket.IO)
- Quizzes with auto-grading & analytics
- Simple recommendations by tags

## Run everything
Open two terminals:

**Backend**
cd backend

cp .env.example .env

npm install

npm run seed

npm run dev


**Frontend**
cd frontend

npm install

npm run dev

Then open http://localhost:5173

Demo accounts:
- admin@learnsphere.dev / admin123
- instructor@learnsphere.dev / teach123
- student@learnsphere.dev / learn123
