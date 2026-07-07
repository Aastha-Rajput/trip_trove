# Triptrove Deployment Guide

Triptrove has two runtime services:

- Web app: Node.js/Express (`server.js`)
- ML API: Flask (`ml_service.py`)

The web app needs MongoDB Atlas and Groq. The ML API is called by the web app through `ML_SERVICE_URL`.

## 1. Create MongoDB Atlas

1. Create a free cluster in MongoDB Atlas.
2. Create a database user.
3. Allow network access from your hosting provider. For quick testing, Atlas can allow `0.0.0.0/0`.
4. Copy the connection string and set it as `MONGO_URI`.

## 2. Deploy the ML API

Deploy the same repository as a Python service.

Start command:

```bash
python ml_service.py
```

Required files:

- `requirements.txt`
- `runtime.txt`
- `ml_service.py`
- `triptrove_model_v2.pkl`

After it starts, open:

```text
https://your-ml-service-url/health
```

You should see JSON with `status: "ok"`.

## 3. Deploy the Web App

Deploy the same repository as a Node.js service.

Start command:

```bash
npm start
```

Environment variables:

```text
MONGO_URI=your MongoDB Atlas URI
JWT_SECRET=a long random secret
GROQ_API_KEY=your Groq API key
ML_SERVICE_URL=https://your-ml-service-url
APP_URL=https://your-web-app-url
```

`PORT` is usually set automatically by the hosting platform.

## Railway Notes

This repo has `nixpacks.toml` configured for the web app. For Railway:

1. Create a web service from this repo.
2. Set the web service variables from the list above.
3. Create a second service for the ML API from the same repo.
4. Override the ML service start command to:

```bash
python ml_service.py
```

5. Set `ML_SERVICE_URL` on the web service to the ML service URL.

## Render Notes

Create two services from the same repo:

- Web Service: Node, build `npm install`, start `npm start`
- Web Service: Python, build `pip install -r requirements.txt`, start `python ml_service.py`

Set the same environment variables on the Node service, and set `ML_SERVICE_URL` to the Python service URL.
