# Lead Finder + Qualifier Web App

This project is a comprehensive web application for finding and qualifying leads. It consists of a backend built with FastAPI and a frontend powered by React.

## Project Structure

- **backend/**: Directory containing backend code.
- **frontend/**: Directory containing frontend code.

### Backend
- **main.py**: FastAPI application entry point.
- **settings.py**: Pydantic configuration.
- **db.py**: Database initialization and session management.
- **models.py**: SQLModel database models.
- **places_client.py**: Google Places API integration.
- **qualifier.py**: Lead qualification rules and scoring.
- **routes.py**: API route handlers.
- **requirements.txt**: Python dependencies.
- **tests/**: Directory containing unit tests.
- **.env.example**: Environment variables template.

### Frontend
- **package.json**: Node dependencies.
- **vite.config.js**: Vite configuration.
- **index.html**: Main HTML entry.
- **src/**: Directory containing React components.

### Root Files
- **README.md**: Documentation.
- **docker-compose.yml**: Optional Docker setup.
- **.gitignore**: Git ignore rules.