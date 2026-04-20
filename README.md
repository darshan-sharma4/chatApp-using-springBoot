# 💬 Real-Time Chat Application (Spring Boot + WebSockets)

## 📌 Overview

This project is a **full-stack real-time chat application** built using **Spring Boot**, **WebSockets**, and **Thymeleaf**. It enables multiple users to communicate instantly through a web interface without refreshing the page.

The application demonstrates how to implement real-time communication using WebSocket protocol and STOMP messaging.

---

## 🚀 Features

* Real-time messaging using WebSockets
* Multiple users can join and chat simultaneously
* Dynamic message updates without page reload
* Simple and clean UI using Thymeleaf
* Server-side handling with Spring Boot
* STOMP protocol for message brokering

---

## 🛠️ Tech Stack

### Backend

* Java
* Spring Boot
* Spring WebSocket
* STOMP Protocol

### Frontend

* HTML
* CSS
* JavaScript
* Thymeleaf

---

## 📂 Project Structure

```
src/main/java/
 └── controller/
 └── config/
 └── model/

src/main/resources/
 ├── templates/
 │    └── chat.html
 ├── static/
 │    └── js/
 │    └── css/
 └── application.properties
```

---

## ⚙️ How It Works

1. Client connects to the server using WebSocket.
2. Messages are sent using STOMP protocol.
3. Server receives and processes the message.
4. Message is broadcasted to all connected clients.
5. UI updates instantly without refresh.

---

## 🔌 WebSocket Flow

* Endpoint: `/ws`
* Publish: `/app/sendMessage`
* Subscribe: `/topic/messages`

---

## ▶️ How to Run

### Prerequisites

* Java 8 or above
* Maven
* IDE (IntelliJ / Eclipse / STS)

### Steps

1. Clone the repository

```bash
git clone https://github.com/darshan-sharma4/chatApp-using-springBoot.git
```

2. Navigate to project directory

```bash
cd chat-app
```

3. Run the application

```bash
mvn spring-boot:run
```

4. Open browser

```
http://localhost:8080
```
---

## 🧠 Learning Outcomes

* Understanding WebSocket protocol
* Implementing STOMP messaging
* Building real-time applications
* Integrating frontend with Spring Boot backend

---

## 🔮 Future Improvements

* Add authentication (login/signup)
* Private messaging
* Message persistence (database)
* Typing indicators
* File sharing

---

## 🤝 Contributing

Feel free to fork this project and submit pull requests.



## 👨‍💻 Author

* Darshan Kumar

---


