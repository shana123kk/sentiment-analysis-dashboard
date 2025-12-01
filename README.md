# Sentiment Analysis Dashboard

A modern, full-stack web application for real-time sentiment analysis of text data with interactive visualizations, database persistence, and REST API endpoints.

## Features

✨ **Core Capabilities:**
- **Real-time Sentiment Analysis** - Process text and instantly receive sentiment classification (positive, negative, neutral)
- **Interactive Dashboard** - Beautiful, responsive UI for visualizing sentiment trends and patterns
- **REST API** - Comprehensive API endpoints for programmatic access
- **Database Persistence** - Store and retrieve historical sentiment analysis results
- **Advanced Visualizations** - Charts, graphs, and heatmaps for data exploration
- **Batch Processing** - Analyze multiple texts simultaneously
- **Export Functionality** - Download analysis results in multiple formats (CSV, JSON)

## Technology Stack

### Backend
- **Python 3.9+** - Core language
- **Flask/FastAPI** - Web framework for REST API
- **NLTK/TextBlob** - Natural Language Processing for sentiment analysis
- **PostgreSQL/SQLite** - Database for persistence
- **Pandas** - Data manipulation and analysis
- **Scikit-learn** - Machine learning utilities

### Frontend
- **React.js** - UI framework
- **Axios** - HTTP client for API requests
- **Chart.js/D3.js** - Data visualization
- **Tailwind CSS** - Styling
- **Redux** - State management

## Project Structure

```
sentiment-analysis-dashboard/
├── backend/
│   ├── app.py                 # Main Flask/FastAPI application
│   ├── models.py              # Database models
│   ├── sentiment_analyzer.py  # Sentiment analysis logic
│   ├── routes.py              # API route definitions
│   ├── config.py              # Configuration settings
│   └── requirements.txt        # Python dependencies
├── frontend/
│   ├── src/
│   │   ├── components/        # Reusable React components
│   │   ├── pages/             # Page components
│   │   ├── services/          # API service layer
│   │   ├── redux/             # Redux store configuration
│   │   └── App.js             # Main App component
│   ├── public/                # Static assets
│   └── package.json           # NPM dependencies
├── docker-compose.yml         # Docker orchestration
├── .env.example              # Environment variables template
└── README.md                 # This file
```

## Installation

### Prerequisites
- Python 3.9+
- Node.js 16+
- Docker & Docker Compose (optional)
- PostgreSQL (if not using Docker)

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Create virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Configure environment variables:
```bash
cp .env.example .env
# Edit .env with your database credentials and API keys
```

5. Initialize database:
```bash
python -c "from app import db; db.create_all()"
```

6. Start backend server:
```bash
python app.py
# Server runs on http://localhost:5000
```

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Configure API endpoint in `.env`:
```
REACT_APP_API_URL=http://localhost:5000
```

4. Start development server:
```bash
npm start
# Application opens on http://localhost:3000
```

### Docker Deployment

```bash
docker-compose up -d
# Entire stack starts automatically
```

## API Endpoints

### Analyze Sentiment
```
POST /api/analyze
Content-Type: application/json

{
  "text": "I love this product!",
  "language": "en"
}

Response:
{
  "text": "I love this product!",
  "sentiment": "positive",
  "confidence": 0.95,
  "scores": {
    "positive": 0.95,
    "negative": 0.02,
    "neutral": 0.03
  },
  "timestamp": "2024-01-15T10:30:00Z"
}
```

### Batch Analysis
```
POST /api/analyze-batch
Content-Type: application/json

{
  "texts": ["Great!", "Terrible", "It's okay"]
}
```

### Get Analysis History
```
GET /api/history?limit=10&offset=0
```

### Get Statistics
```
GET /api/statistics?date_from=2024-01-01&date_to=2024-01-31
```

### Export Results
```
GET /api/export?format=csv|json
```

## Usage Examples

### Using the Dashboard

1. Navigate to http://localhost:3000
2. Enter text in the input area
3. Click "Analyze" or press Enter
4. View results with confidence scores
5. Explore historical data with interactive charts
6. Export results as needed

### Using the API

```python
import requests

api_url = "http://localhost:5000/api/analyze"
data = {"text": "This is amazing!"}

response = requests.post(api_url, json=data)
result = response.json()
print(f"Sentiment: {result['sentiment']}")
print(f"Confidence: {result['confidence']}")
```

## Configuration

Edit `.env` file for:
- `DATABASE_URL` - Database connection string
- `FLASK_ENV` - Development or production
- `SECRET_KEY` - Session secret
- `CORS_ORIGINS` - Allowed origins for CORS
- `MAX_TEXT_LENGTH` - Maximum text length for analysis
- `SENTIMENT_MODEL` - Model choice (textblob, vader, transformer)

## Performance Optimization

- Caching frequently analyzed texts
- Batch processing for multiple texts
- Database indexing on timestamp and sentiment columns
- Frontend lazy loading and code splitting
- API rate limiting per client

## Testing

```bash
# Backend tests
cd backend
pytest tests/

# Frontend tests
cd frontend
npm test
```

## Deployment

### Production Checklist
- [ ] Enable HTTPS/SSL
- [ ] Set up proper logging and monitoring
- [ ] Configure database backups
- [ ] Set up environment variables securely
- [ ] Enable rate limiting on API
- [ ] Configure CORS properly
- [ ] Set up CI/CD pipeline
- [ ] Use production database (PostgreSQL recommended)

### AWS Deployment Example
```bash
# Using AWS Elastic Beanstalk
eb init
eb create sentiment-analysis-prod
eb deploy
```

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

MIT License - see LICENSE file for details

## Troubleshooting

### Database Connection Error
- Verify PostgreSQL is running
- Check DATABASE_URL in .env
- Ensure database user has correct permissions

### API Connection Issues
- Verify backend server is running on correct port
- Check CORS configuration
- Inspect browser console for detailed errors

### Sentiment Analysis Inaccuracy
- Consider switching to transformer-based models
- Provide domain-specific training data
- Adjust confidence thresholds

## Future Enhancements

- [ ] Multi-language support with language detection
- [ ] Custom sentiment models training
- [ ] Real-time data streaming with WebSockets
- [ ] Advanced NLP features (entity extraction, topic modeling)
- [ ] Mobile app development
- [ ] Integration with social media APIs
- [ ] Sentiment trend prediction with time-series models

## Support

For issues and questions:
- 📧 Email: support@example.com
- 💬 Discord: [Join Server](https://discord.gg/example)
- 🐛 Issues: [GitHub Issues](https://github.com/shana123kk/sentiment-analysis-dashboard/issues)

## Author

Developed by Shana - AI/ML Developer

---

**Made with ❤️ for sentiment analysis enthusiasts and developers**
