# NeXTGEN LeDger

## 🏦 Financial Ledger & Payment System

**NeXTGEN LeDger** is an enterprise-grade financial ledger and payment system designed for Zambian and international markets. It features double-entry accounting, multi-currency FX clearing, mobile money integrations (MTN/Airtel/Zamtel), and AI-powered agent mandates.

---

## ✨ Features

- **Double-Entry Accounting**: Compliant with international accounting standards
- **Multi-Currency Support**: Real-time FX clearing and conversion
- **Mobile Money Integration**: Seamless integration with MTN Mobile Money, Airtel Money, and Zamtel Kwacha
- **AI Agent Mandates**: Automated transaction processing and fraud detection
- **RESTful API**: FastAPI-based backend with comprehensive endpoints
- **Real-time Dashboard**: Modern frontend with live transaction monitoring
- **Secure Authentication**: JWT-based authentication with role-based access control
- **Audit Trail**: Complete transaction history and compliance reporting

---

## 🛠️ Tech Stack

### Backend
- **Framework**: FastAPI (Python 3.10+)
- **Database**: PostgreSQL with SQLAlchemy ORM
- **Authentication**: JWT (JSON Web Tokens)
- **Task Queue**: Celery with Redis
- **FX Rates**: Real-time currency conversion APIs

### Frontend
- **Framework**: React.js with Vite
- **Styling**: Tailwind CSS
- **State Management**: Redux Toolkit / Context API
- **HTTP Client**: Axios
- **Charts**: Chart.js / Recharts

### Infrastructure
- **Hosting**: Vercel (Frontend) + Render (Backend)
- **CI/CD**: GitHub Actions
- **Monitoring**: Sentry for error tracking

---

## 🚀 Quick Start

### Prerequisites
- Python 3.10+
- Node.js 18+
- PostgreSQL 14+
- Redis (for task queue)

### Backend Setup

```bash
# Clone the repository
git clone https://github.com/benjaminsimenda/nextgen-ledger.git
cd nextgen-ledger/backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# Edit .env with your configuration

# Run database migrations
alembic upgrade head

# Start the development server
uvicorn main:app --reload --host 0.0.0.0 --port 8000
