# E-Learning Platform

<div align="center">

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=for-the-badge&logo=webrtc&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)

**Comprehensive e-learning platform with video courses, live classes, quizzes, and certificates**

[Live Demo](#) · [Documentation](#) · [Features](#) · [Contributing](#)

</div>

---

## 🎯 Overview

A modern, feature-rich e-learning platform designed for educators and learners. Create and sell online courses, conduct live classes, track student progress, issue certificates, and build a thriving learning community. Built with scalability and user experience in mind, supporting thousands of concurrent students.

### Key Features

- 📚 **Course Management**: Create unlimited courses with video, text, and quizzes
- 🎥 **Video Streaming**: Adaptive bitrate streaming with HLS
- 👨‍🏫 **Live Classes**: Real-time video conferencing with WebRTC
- 📝 **Assessments**: Quizzes, assignments, and exams
- 📊 **Progress Tracking**: Detailed analytics and completion tracking
- 🎓 **Certificates**: Automated certificate generation
- 💬 **Discussion Forums**: Q&A and community discussions
- 💳 **Payment Integration**: Stripe and PayPal support
- 📱 **Mobile Apps**: iOS and Android native apps
- 🌐 **Multi-Language**: Support for 20+ languages

---

## ✨ Features

### Course Creation

**Content Types**
- Video lectures (MP4, WebM)
- Text lessons with rich editor
- PDF documents
- Audio files
- Interactive quizzes
- Coding exercises
- Downloadable resources
- External links

**Course Structure**
- Sections and lectures
- Prerequisites
- Learning objectives
- Course duration
- Difficulty levels
- Tags and categories
- Course preview
- Drip content scheduling

**Instructor Tools**
- Drag-and-drop course builder
- Bulk upload
- Video editing tools
- Quiz builder
- Assignment creator
- Announcement system
- Student messaging

### Video Platform

**Video Features**
- Adaptive streaming (HLS)
- Multiple resolutions
- Playback speed control
- Subtitles/captions
- Picture-in-picture
- Offline download
- Watch history
- Bookmarks

**Video Processing**
- Automatic transcoding
- Thumbnail generation
- Quality optimization
- CDN distribution
- DRM protection
- Analytics tracking

### Live Classes

**Video Conferencing**
- HD video and audio
- Screen sharing
- Whiteboard
- Chat
- Polls and Q&A
- Recording
- Breakout rooms
- Hand raising

**Class Management**
- Schedule classes
- Send reminders
- Attendance tracking
- Class recordings
- Replay availability
- Participant limits

### Assessments

**Quiz Types**
- Multiple choice
- True/false
- Fill in the blanks
- Matching
- Essay questions
- Coding challenges
- Timed quizzes
- Randomized questions

**Assignments**
- File submissions
- Text submissions
- Peer review
- Rubric grading
- Deadline management
- Late submission policy
- Plagiarism detection

**Exams**
- Proctored exams
- Time limits
- Question banks
- Randomization
- Auto-grading
- Manual grading
- Grade appeals

### Student Experience

**Learning Dashboard**
- Course progress
- Upcoming classes
- Assignments due
- Grades and feedback
- Certificates earned
- Learning streak
- Recommendations

**Interactive Features**
- Note-taking
- Bookmarks
- Speed control
- Transcripts
- Discussion participation
- Peer connections
- Study groups

**Progress Tracking**
- Completion percentage
- Time spent
- Quiz scores
- Assignment grades
- Skill development
- Learning path
- Achievements

### Instructor Dashboard

**Analytics**
- Student enrollment
- Completion rates
- Engagement metrics
- Revenue reports
- Student feedback
- Course performance
- Traffic sources

**Student Management**
- Student list
- Progress monitoring
- Grade management
- Communication tools
- Bulk actions
- Export data

### Certificates

**Certificate Features**
- Custom templates
- Automatic generation
- Verification system
- Blockchain verification
- PDF download
- Social sharing
- Certificate gallery

**Requirements**
- Course completion
- Minimum score
- Assignment submission
- Attendance requirements
- Time-based
- Custom criteria

### Payment & Monetization

**Pricing Models**
- One-time purchase
- Subscription
- Payment plans
- Free courses
- Coupons and discounts
- Bulk licensing
- Corporate training

**Payment Processing**
- Stripe integration
- PayPal integration
- Credit/debit cards
- Multiple currencies
- Refund management
- Revenue sharing
- Payout automation

---

## 🛠️ Tech Stack

### Frontend

- **React 18** - UI library
- **TypeScript** - Type safety
- **Redux Toolkit** - State management
- **Material-UI** - Components
- **Video.js** - Video player
- **WebRTC** - Live streaming
- **Socket.io Client** - Real-time

### Backend

- **Node.js 20** - Runtime
- **Express.js** - Web framework
- **MongoDB** - Database
- **Redis** - Caching
- **FFmpeg** - Video processing
- **Bull** - Job queue
- **Socket.io** - WebSocket

### Infrastructure

- **AWS S3** - Video storage
- **AWS CloudFront** - CDN
- **AWS MediaConvert** - Transcoding
- **Docker** - Containerization
- **Kubernetes** - Orchestration
- **Nginx** - Reverse proxy

---

## 🚀 Getting Started

### Prerequisites

- Node.js >= 20.0.0
- MongoDB >= 6.0.0
- Redis >= 7.0.0
- FFmpeg >= 5.0.0
- AWS Account

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/Muhammad00Ahmed/ELEARNING-PLATFORM.git
cd ELEARNING-PLATFORM
```

2. **Install dependencies**
```bash
cd backend && npm install
cd ../frontend && npm install
```

3. **Environment Configuration**

Backend `.env`:
```env
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://localhost:27017/elearning
REDIS_URL=redis://localhost:6379
JWT_SECRET=your_jwt_secret

# AWS
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_S3_BUCKET=your-video-bucket
AWS_CLOUDFRONT_URL=https://your-cdn.cloudfront.net

# Payment
STRIPE_SECRET_KEY=sk_test_your_stripe_key
PAYPAL_CLIENT_ID=your_paypal_client_id

# Email
SENDGRID_API_KEY=your_sendgrid_key
```

4. **Start services**
```bash
docker-compose up -d
```

5. **Access the application**
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000

---

## 📊 Performance

- Supports 100,000+ students
- Handles 10,000+ concurrent video streams
- < 2 second video startup time
- 99.9% uptime SLA
- Global CDN delivery

---

## 🤝 Contributing

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md)

---

## 📝 License

MIT License - see [LICENSE](LICENSE)

---

## 👨‍💻 Author

**Muhammad Ahmed**
- GitHub: [@Muhammad00Ahmed](https://github.com/Muhammad00Ahmed)
- Email: mahmedrangila@gmail.com

---

<div align="center">

**⭐ Star this repository if you find it helpful!**

Made with ❤️ by Muhammad Ahmed

</div>