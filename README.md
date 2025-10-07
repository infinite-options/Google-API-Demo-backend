# Google API Demo Backend

A secure Python/Flask backend server for Google API integration with Photo Picker support, Drive file browsing, and Calendar event viewing. Designed for mobile applications and web clients.

## 🚀 Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Start the server
python app.py

# Server runs on http://localhost:3001
```

## 📋 Complete Setup

### Prerequisites
- Python (v3.8 or higher)
- pip
- Google Cloud Console account

### 1. Install Dependencies

```bash
# Install all required dependencies
pip install -r requirements.txt
```

### 2. Environment Setup

Create a `.env` file in the root directory:

```bash
# Copy the example environment file
cp env.example .env

# Edit the .env file with your Google OAuth credentials
# REACT_APP_GOOGLE_CLIENT_ID_WEB=your_web_client_id_here
# REACT_APP_GOOGLE_CLIENT_SECRET_WEB=your_web_client_secret_here
# REDIRECT_URI=http://localhost:3000
# PORT=3001
# FRONTEND_URL=http://localhost:3000
# NODE_ENV=development
```

### 3. Google Cloud Console Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing one
3. Enable APIs:
   - Google Drive API
   - Google Calendar API
   - Google Photos Library API
   - Google Photo Picker API
   - People API
4. Create OAuth 2.0 credentials:
   - **Application type**: Web application
   - **Authorized JavaScript origins**: `http://localhost:3000`
   - **Authorized redirect URIs**: `http://localhost:3000`
   - Copy Client ID and Secret to your `.env` file

### 4. Start the Server

```bash
# Development mode with auto-restart
python app.py

# Or production mode (with gunicorn)
gunicorn -w 4 -b 0.0.0.0:3001 app:app
```

## 🎯 Features

- ✅ **Google OAuth Authentication** - Secure OAuth 2.0 with PKCE
- ✅ **Google Drive Integration** - Browse and view Drive files
- ✅ **Google Calendar** - View calendar events and schedule
- ✅ **Google Photos Picker** - Select photos from Google Photos
- ✅ **Mobile App Support** - CORS configured for mobile apps
- ✅ **Security Features** - Rate limiting, helmet, secure token storage
- ✅ **RESTful API** - Clean API endpoints for all Google services

## 🏗️ Architecture

- **Backend**: Python/Flask API (port 3001) - OAuth handling and API proxy
- **Security**: Client secret stored safely on server
- **APIs**: Google Drive, Calendar, Photos, and People APIs
- **Mobile Ready**: CORS configured for React Native and Expo apps

## 🔧 Development

### Available Commands

```bash
python app.py      # Start development server
pip install -r requirements.txt  # Install dependencies
```

### API Endpoints

- `GET /api/health` - Health check
- `GET /api/oauth/url` - Get OAuth URL for mobile apps
- `POST /api/oauth/token` - Exchange code for token
- `GET /api/oauth/callback` - OAuth callback handler
- `GET /api/oauth/token/:sessionId` - Get tokens by session ID
- `POST /api/oauth/refresh` - Refresh access token
- `GET /api/user/profile` - Get user profile
- `GET /api/drive/files` - Get Drive files
- `GET /api/drive/photos` - Get Drive photos
- `GET /api/calendar/events` - Get Calendar events
- `POST /api/photos/picker/session` - Create Photo Picker session
- `GET /api/photos/picker/media` - Get selected photos
- `GET /api/photos/picker/url` - Get Photo Picker URL for WebView

## 🐛 Troubleshooting

### Common Issues

**Server not starting:**
```bash
# Check if port 3001 is in use
lsof -ti:3001 | xargs kill -9
npm start
```

**OAuth not working:**
- Verify Google Cloud Console settings
- Check redirect URIs match exactly: `http://localhost:3000`
- Ensure all required APIs are enabled
- Verify client ID and secret in `.env` file

**CORS errors:**
- Ensure server is running on port 3001
- Check CORS configuration in server.js
- Verify client is making requests to correct origin

**Photo Picker issues:**
- Ensure Photo Picker API is enabled in Google Console
- Check OAuth scopes include Photo Picker access
- Verify access tokens are valid

## 🚀 Production Deployment

1. Deploy to secure server (Heroku, AWS, etc.)
2. Update CORS origins for production domains
3. Use production database for session storage (Redis recommended)
4. Enable HTTPS
5. Set production environment variables
6. Configure production OAuth redirect URIs

## 📄 License

MIT License - see LICENSE file for details
