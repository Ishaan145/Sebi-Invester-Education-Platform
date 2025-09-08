# InvestSikho: AI-Powered Investment Education Platform  

InvestSikho is an innovative mobile application designed to democratize financial education for retail investors across India. The platform addresses the critical knowledge gap in securities market understanding by providing personalized, multilingual investment education through cutting-edge AI technology.

---

## Key Features  

- **Adaptive Learning System**: Personalized learning paths that adjust based on user knowledge and goals.  
- **Multilingual Support**: Content and UI available in English, Hindi, Bengali, Tamil, and other regional languages.  
- **Gamified Virtual Trading**: A risk-free simulator using delayed market data to practice investment strategies.  
- **Interactive Quizzes & Achievements**: Gamified elements to keep users engaged and motivated.  
- **Community & Mentorship**: Forums for peer-to-peer discussion and a system to connect with human or AI mentors.  

### Gemini AI-Powered Features  
- **AI Lesson Summarizer**: Instantly generates concise summaries of complex financial lessons.  
- **AI Portfolio Analysis**: Provides actionable feedback on the user's virtual portfolio, highlighting risks and strengths.  
- **AI Mentor Chat**: A 24/7 conversational AI to answer user questions about investing, SIPs, risk management, and more.  

---

## Technology Stack & Architecture  

This project uses a modern technology stack with a decoupled frontend and backend architecture.  

### Frontend  
- **Framework**: React.js (v17+)  
- **Styling**: Tailwind CSS for a utility-first, responsive design  
- **State Management**: React Hooks (`useState`, `useEffect`)  
- **Icons**: Font Awesome  

### Backend  
- **Framework**: Django (v4+) with Django REST Framework for APIs  
- **Language**: Python (v3.9+)  
- **AI Integration**: Google Gemini API via `google-generativeai` Python library  

**Key Python Libraries**:  
- `djangorestframework` → RESTful APIs  
- `google-generativeai` → Gemini API integration  
- `psycopg2-binary` → PostgreSQL adapter  
- `pymongo` → MongoDB driver  
- `django-cors-headers` → Handle CORS  

### Databases  
This project uses a **dual-database strategy**:  

- **PostgreSQL** → Structured, critical data  
  - User accounts and profiles  
  - Virtual portfolio holdings & history  
  - Quiz scores & achievements  

- **MongoDB** → Unstructured, flexible data  
  - AI Mentor chat logs & conversation history  
  - User activity streams  
  - Lesson content & translations  

---

## Local Development Setup  

Follow these steps to run the project locally:  

### Prerequisites  
- Node.js (v16+) & npm  
- Python (v3.9+) & pip  
- PostgreSQL server  
- MongoDB server  

---

### Technical Setups 

```bash
### Backend Setup (Django)

# Clone the repository
git clone https://github.com/Ishaan145/Sebi-Invester-Education-Platform.git
cd InvestSikho/backend

# Create and activate virtual environment
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
---

### Frontend Setup (React)

```bash
# Navigate to frontend
cd ../frontend

# Install dependencies
npm install

# Create .env file for API URL
echo "REACT_APP_API_URL=http://127.0.0.1:8000" > .env

# Start React development server
npm start
# Frontend will be running at http://localhost:3000


# Run database migrations
python manage.py migrate

# Start the backend server
python manage.py runserver
# Backend: http://127.0.0.1:8000
---
### Env Setup

# Django Settings
SECRET_KEY='your-strong-secret-key'
DEBUG=True

# Database URLs
DATABASE_URL='postgres://user:password@localhost:5432/investsikho_db'
MONGO_URI='mongodb://localhost:27017/investsikho_logs'

# Google Gemini API Key
GEMINI_API_KEY='your-google-gemini-api-key'
---
### Api Endpoints

| Method | Endpoint                  | Description                                 |
| ------ | ------------------------- | ------------------------------------------- |
| GET    | `/api/lessons/`           | Fetch all available learning modules        |
| GET    | `/api/lessons/<id>/`      | Retrieve a specific lesson                  |
| POST   | `/api/lessons/summarize/` | Send lesson content to Gemini for a summary |
| GET    | `/api/portfolio/`         | Fetch the user's virtual portfolio          |
| POST   | `/api/portfolio/analyze/` | Send portfolio data to Gemini for analysis  |
| POST   | `/api/mentor/chat/`       | Send a message to the AI Mentor             |
| GET    | `/api/users/me/`          | Retrieve the current authenticated user     |
