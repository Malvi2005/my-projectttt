# AI Healthcare Assistant

An AI-powered healthcare application built with **Transformer Architecture**, **Large Language Models (LLMs)**, and **n8n Workflow Automation**.

## Features

- **AI Chatbot** - Get instant health advice powered by GPT
- **Report Analysis** - Upload medical reports for AI-powered summaries
- **Appointment Booking** - Schedule and manage doctor appointments
- **Medicine Reminders** - Never miss a dose with smart reminders
- **Health Tips** - Daily personalized health tips
- **Emergency Alerts** - Quick emergency notification system

## Tech Stack

### Frontend
- React 18 + Vite
- Tailwind CSS
- React Router v6
- Axios
- React Icons

### Backend
- Python FastAPI
- MongoDB (Database)
- ChromaDB (Vector Store)
- OpenAI GPT-3.5/4
- Sentence Transformers

### Automation
- n8n Workflows
- Webhooks
- Email/WhatsApp Notifications

### Infrastructure
- Docker & Docker Compose
- Redis (Queue)

## Project Structure

```
AI-Healthcare-Assistant/
├── frontend/          # React Frontend
├── backend/           # FastAPI Backend
├── n8n/              # Workflow Automation
├── docker/           # Docker Configurations
├── docs/             # Documentation
└── uploads/          # User Uploads
```

## Getting Started

### Prerequisites
- Node.js 18+
- Python 3.11+
- MongoDB
- Docker (optional)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/AI-Healthcare-Assistant.git
   cd AI-Healthcare-Assistant
   ```

2. **Backend Setup**
   ```bash
   cd backend
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   cp .env.example .env  # Configure your environment
   uvicorn app.main:app --reload
   ```

3. **Frontend Setup**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

4. **Docker Setup (Optional)**
   ```bash
   cd docker
   docker-compose up -d
   ```

### Environment Variables

Create `.env` file in backend folder:

```env
MONGODB_URL=mongodb://localhost:27017
DATABASE_NAME=healthcare_ai
JWT_SECRET=your-secret-key
OPENAI_API_KEY=your-openai-key
N8N_WEBHOOK_URL=http://localhost:5678/webhook
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/register | Register new user |
| POST | /api/auth/login | User login |
| POST | /api/chat | Send chat message |
| POST | /api/report/upload | Upload medical report |
| GET | /api/report | Get all reports |
| POST | /api/appointment/create | Book appointment |
| GET | /api/appointment | Get appointments |
| POST | /api/reminder/create | Create reminder |
| GET | /api/reminder | Get reminders |
| GET | /api/dashboard | Get dashboard stats |
| GET | /api/profile | Get user profile |

## n8n Workflows

Import the workflow JSON files from `/n8n/workflows/`:

- **appointment.json** - Appointment booking notifications
- **medicine-reminder.json** - Automated medicine reminders
- **report-summary.json** - Report analysis notifications
- **health-tip.json** - Daily health tips
- **emergency-alert.json** - Emergency notification system

## LLM Integration

The AI capabilities include:

1. **Chatbot** - GPT-powered health assistant
2. **Report Summarizer** - Analyzes medical reports
3. **Medicine Explainer** - Explains medications
4. **Diet Recommender** - Personalized diet suggestions
5. **RAG (Retrieval-Augmented Generation)** - Context-aware responses

## License

MIT License

## Disclaimer

This application is for educational and informational purposes only. Always consult qualified healthcare professionals for medical advice.
