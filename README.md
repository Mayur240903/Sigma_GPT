# NexusAI – Conversational AI Platform

A modern, full-stack ChatGPT replica built from scratch using the MERN stack and OpenAI's API. This application provides a seamless chat interface with conversation history management, similar to ChatGPT.

## Features

- **Real-time Chat Interface**: Clean and responsive chat UI with message history
- **Conversation Management**: Create, view, and delete chat threads
- **Markdown Support**: Assistant responses render with markdown formatting
- **Syntax Highlighting**: Code blocks with syntax highlighting
- **Persistent Storage**: MongoDB database for conversation history
- **Modern UI**: Built with React and Tailwind CSS for a polished user experience
- **Thread Organization**: Automatically sorted by most recent activity

## Tech Stack

### Frontend
- **React 19** - Modern React with hooks
- **Vite** - Fast build tool and dev server
- **React Markdown** - Markdown rendering with syntax highlighting
- **React Spinners** - Loading animations
- **UUID** - Unique identifier generation

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **MongoDB** - NoSQL database with Mongoose ODM
- **OpenAI API** - GPT model integration
- **CORS** - Cross-origin resource sharing
- **dotenv** - Environment variable management

## Prerequisites

- Node.js (v16 or higher)
- MongoDB (local or cloud instance)
- OpenAI API key

## Quick Start

### 1. Clone the Repository

```bash
git clone <repository-url>
cd "Sigma GPT"
```

### 2. Backend Setup

```bash
cd Backend
npm install
```

Create a `.env` file in the Backend directory:

```env
MONGODB_URI=your_mongodb_connection_string
OPENAI_API_KEY=your_openai_api_key
```

Start the backend server:

```bash
npm run dev
```

The backend will run on `http://localhost:8080`

### 3. Frontend Setup

```bash
cd ../Frontend
npm install
```

Start the frontend development server:

```bash
npm run dev
```

The frontend will run on `http://localhost:5173`

## Project Structure

```
Sigma GPT/
├── Backend/
│   ├── models/
│   │   └── Thread.js          # Mongoose model for chat threads
│   ├── routes/
│   │   └── chat.js            # API routes for chat functionality
│   ├── utils/
│   │   └── openai.js          # OpenAI API integration
│   ├── package.json
│   └── server.js              # Express server setup
├── Frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Chat.jsx       # Chat input component
│   │   │   ├── ChatWindow.jsx # Main chat display
│   │   │   └── Sidebar.jsx    # Thread management sidebar
│   │   ├── App.jsx            # Main app component
│   │   └── main.jsx           # App entry point
│   └── package.json
└── README.md
```

## API Endpoints

### Chat Routes (`/api`)

- `GET /thread` - Get all chat threads
- `GET /thread/:threadId` - Get messages for a specific thread
- `POST /chat` - Send a message and get AI response
- `DELETE /thread/:threadId` - Delete a specific thread

## Usage

1. **Start a New Conversation**: Type your message in the chat input and press Enter
2. **View History**: All conversations are automatically saved and displayed in the sidebar
3. **Switch Threads**: Click on any thread in the sidebar to view and continue that conversation
4. **Delete Threads**: Use the delete button next to any thread to remove it permanently
5. **Markdown Support**: The assistant responds with formatted markdown, including code blocks with syntax highlighting

## Environment Variables

Create a `.env` file in the Backend directory with the following variables:

```env
MONGODB_URI=mongodb://localhost:27017/sigmagpt
OPENAI_API_KEY=sk-your-openai-api-key-here
```

