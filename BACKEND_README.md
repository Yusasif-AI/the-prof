# TechPath AI Engine Backend

This directory contains the FastAPI backend for the TechPath AI career path generator.

## Setup

1. **Install Python dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Configure environment variables:**
   Copy `.env.example` to `.env` and fill in your LLM API credentials:
   ```bash
   cp .env.example .env
   ```
   
   Required variables:
   - `DESCRIBE_LLM_ENDPOINT`: Your OpenAI-compatible LLM endpoint (e.g., `https://api.openai.com/v1`)
   - `DESCRIBE_LLM_API_KEY`: Your API key
   - `DESCRIBE_LLM_MODEL`: Model name (e.g., `gpt-4`, `google/gemma-4-E4B-it`)

3. **Run the development server:**
   ```bash
   python app.py
   ```
   
   The server will start on `http://localhost:5000`

## API Endpoints

### Health Check
```
GET /health
```
Returns the health status of the service.

### Generate Tech Path
```
POST /api/generate-path
Content-Type: application/json

{
  "subject": "Microbiology"
}
```

Returns a personalized tech career path with:
- Career title
- Description
- Recommended roles
- Skills to learn
- Why this path fits the background

### Test Endpoint
```
GET /api/test
```
Simple test to verify the server is running.

## Deployment on Render

### Environment Variables
Make sure to set these in your Render dashboard:
- `DESCRIBE_LLM_ENDPOINT`
- `DESCRIBE_LLM_API_KEY`
- `DESCRIBE_LLM_MODEL`
- `PORT` (auto-set by Render, usually 10000)

### Build & Start Commands
- **Build Command:** `pip install -r requirements.txt`
- **Start Command:** `python app.py`

## Architecture

- `app.py` - FastAPI application with API endpoints
- `agent.py` - TechPathAgent class with LLM integration and career path logic
- `Dockerfile` - Container configuration for deployment
- `requirements.txt` - Python dependencies

## Error Handling

If you see "Connection error" in logs, check:
1. Environment variables are correctly set in Render
2. LLM API endpoint is accessible from Render's servers
3. API key is valid and has proper permissions
