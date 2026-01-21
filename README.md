# 🧠 BrainStack Chat – Backend

A **ChatGPT-like backend** built to understand **how AI systems remember past conversations** using **short-term memory, long-term memory, and vector databases**.
This project explores **GPT-style memory**, real-time chat, and secure authentication.

---

## 🚀 Project Overview

**BrainStack Chat** is an AI-powered chat backend that:

* Uses **Short-Term Memory (recent messages)**
* Uses **Long-Term Memory (vector-based memory storage)**
* Retrieves relevant past context using **Pinecone Vector DB**
* Supports **real-time communication** using **Socket.io**
* Implements **secure JWT-based authentication**
* Allows access **only after login**

The goal of this project is to practically understand:

> **How GPT-like systems store, retrieve, and reuse past information.**

---

## 🧩 Tech Stack

* **Node.js + Express** – Backend framework
* **MongoDB** – Store users, chats, and messages
* **Pinecone Vector DB** – Long-term AI memory storage
* **Socket.io** – Real-time chat communication
* **JWT Authentication** – Secure access control
* **Google Gemini API** – AI response generation

---

## 🧠 Memory Architecture (Core Concept)

### 🔹 Short-Term Memory

* Stored in **MongoDB**
* Recent chat messages
* Used for immediate conversation context

### 🔹 Long-Term Memory

* Stored in **Pinecone Vector Database**
* Messages are converted into **embeddings (vectors)**
* Enables **semantic search** for past relevant information

### 🔹 Retrieval Flow

1. User sends a message
2. Message converted into vector
3. Pinecone returns **top relevant past vectors** (user-specific)
4. Retrieved memory + recent messages → sent to AI
5. AI generates a contextual response

---

## 🔐 Authentication Flow

* User must **register / login**
* On login, **JWT token** is generated
* Token stored in **HTTP-only cookie**
* All chat & socket routes are **protected**

❗ Without login → no access to chat or AI features

---

## 🔌 API Routes

### 🔑 Auth Routes (`/api/auth`)

| Method | Endpoint    | Description            |
| ------ | ----------- | ---------------------- |
| POST   | `/register` | Register new user      |
| POST   | `/login`    | Login user & issue JWT |

---

### 💬 Chat Routes (`/api/chat`)

(Protected – requires authentication)

| Method | Endpoint        | Description                     |
| ------ | --------------- | ------------------------------- |
| POST   | `/`             | Create a new chat               |
| GET    | `/`             | Get all chats of logged-in user |
| GET    | `/messages/:id` | Get last 20 messages of a chat  |

---

## ⚡ Socket.io (Real-time Chat)

* Socket connection is **authenticated using JWT cookie**
* Enables:

  * Real-time message sending
  * Real-time AI responses
  * Context-aware conversations

Socket handshake automatically includes cookies if authentication is valid.

---

## 🔐 Environment Variables

Create a `.env` file in the root directory:

```env
GEMINI_API_KEY=your_gemini_api_key
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PINECONE_API_KEY=your_pinecone_api_key
```

⚠️ **Never commit `.env` to GitHub**

---

## ▶️ How to Run Locally

```bash
# Install dependencies
npm install

# Start server
npm run dev
```

Server will start on:

```
http://localhost:3000
```

---

## 🎯 What This Project Demonstrates

* How **vector databases** work in real AI systems
* How GPT-like memory can be implemented
* Secure backend authentication
* Real-time AI chat architecture
* Practical use of **RAG (Retrieval Augmented Generation)**

---

## 🧠 Learning Outcome

This project helped me understand:

* How AI systems "remember" past information
* Difference between short-term & long-term memory
* Why vector similarity search is critical for AI context
* How production-level chat backends are structured

---

## 📌 Future Improvements

* Message pagination / infinite scroll
* Role-based access control
* Multi-model AI support
* Frontend integration

---

## 👨‍💻 Author

**Rohit Bhardwaj**
Backend Developer | AI Systems Explorer

---

⭐ If you find this project useful, give it a star!
