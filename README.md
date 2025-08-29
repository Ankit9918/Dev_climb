# 🚀 DevClimb  

DevClimb is a **developer-centric social networking platform** that allows users to connect, collaborate, and showcase their **competitive programming journey**. With features like real-time chatting, a personalized feed, and API integration with **Codeforces** and **CodeChef**, it creates an ecosystem where developers can grow together.  

---

## 📌 Table of Contents  
- [About the Project](#about-the-project)  
- [Features](#features)  
- [Tech Stack](#tech-stack)  
- [Authentication](#authentication)  
- [Project Architecture](#project-architecture)    
- [Challenges Faced & Solutions](#challenges-faced--solutions)  
  

---

## 🔎 About the Project  
The idea behind DevClimb is to give developers a platform where they can:  
- Build their **network** by sending and accepting requests  
- Interact via a **personalized feed**  
- **Chat in real-time** with peers  
- Track and showcase their **competitive programming performance**  

This project demonstrates strong **full-stack development skills**, API integration, and **real-time communication** with modern technologies.  

---

## ✨ Features  

- 🔑 **Authentication**  
  - User login and logout  
  - Secure password hashing and token-based session management  

- 📰 **Feed System**  
  - Personalized feed to stay connected with peers  

- 👥 **Connection Requests**  
  - Send/accept friend requests based on user profiles  

- 🏆 **Competitive Programming Integration**  
  - Codeforces API to fetch user profile and stats  
  - CodeChef API integration for user data  

- 💬 **Real-Time Chatting**  
  - 1-to-1 chat using Socket.io  
  - Fast and scalable WebSocket communication  

---

## 🛠 Tech Stack  

- **Frontend**: React.js, React-Redux (state management)  
- **Backend**: Node.js, Express.js  
- **Database**: MongoDB with Mongoose ODM  
- **Real-Time Communication**: Socket.io  
- **Authentication**: JWT (JSON Web Token), bcrypt (password hashing)  

---

## 🔐 Authentication  

- **JWT (JSON Web Token)** for session management  
- **bcrypt** for secure password hashing  
- Role-based access control (extendable for admin/moderator features)  

---

## 🏗 Project Architecture  

```mermaid
graph TD
  A[Client - React + Redux] -->|REST API & WebSocket| B[Backend - Node + Express];
  B --> C[MongoDB Database];
  B --> D[Codeforces API];
  B --> E[CodeChef API];
  B --> F[Socket.io Server];

```
## Challenges Faced & Solutions

- API Building & Structuring

    Problem: Designing modular REST APIs for feed, requests, and user profiles while maintaining scalability.

    Solution: Implemented Express Router for clean structure, added middleware for validation/error handling, and followed REST best practices.

- Socket Connection & Real-Time Chat

    Problem: Managing multiple active socket connections and ensuring messages were delivered reliably, even after page refresh or disconnection.

    Solution: Used Socket.io rooms for private chats, added event acknowledgments, and handled reconnection logic on client side.    

- State Management Across Components

    Problem: Keeping feed, requests, and chat in sync caused inconsistent UI states.

    Solution: Integrated React-Redux for centralized state management, ensuring predictable state flow and easier debugging.

- Database Schema Design

    Problem: Structuring collections for users, requests, feed posts, and chat messages without redundancy but with fast queries.

    Solution: Designed normalized MongoDB schemas with Mongoose, used references (populate) for relationships, and indexed frequently queried fields.    


