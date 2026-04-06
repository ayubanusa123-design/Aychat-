Nice 🙂 you want a complete website code for Aychat.com.
I’ll give you a simple but full starter site (frontend + basic backend) for a chat/social style website that you can upload and run.


---

🌐 AYCHAT.COM – Full Starter Website

This will include:

Landing page

Login / Register UI

Chat interface UI

Node.js backend (basic API)

Clean modern design


You can run it locally or upload to a hosting server.


---

📁 Project Structure

Create a folder called aychat

aychat/
 ├── server.js
 ├── package.json
 ├── /public
 │     ├── index.html
 │     ├── login.html
 │     ├── chat.html
 │     ├── style.css
 │     └── app.js


---

⚙️ 1. package.json

Create package.json

{
  "name": "aychat",
  "version": "1.0.0",
  "description": "Aychat website",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "socket.io": "^4.7.2"
  }
}

Install packages:

npm install


---

🚀 2. Backend (server.js)

const express = require("express");
const app = express();
const http = require("http").createServer(app);
const io = require("socket.io")(http);

app.use(express.static("public"));

io.on("connection", (socket) => {
    console.log("User connected");

    socket.on("chat message", (msg) => {
        io.emit("chat message", msg);
    });

    socket.on("disconnect", () => {
        console.log("User disconnected");
    });
});

http.listen(3000, () => {
    console.log("Aychat running on http://localhost:3000");
});


---

🎨 3. Global Style (public/style.css)

body {
    font-family: Arial, sans-serif;
    margin:0;
    background:#0f172a;
    color:white;
}

.container {
    width:90%;
    max-width:900px;
    margin:auto;
    padding:20px;
}

.btn {
    background:#22c55e;
    padding:10px 20px;
    color:white;
    border:none;
    border-radius:8px;
    cursor:pointer;
}

input {
    padding:10px;
    border-radius:6px;
    border:none;
    margin:5px;
    width:100%;
}

.chat-box {
    height:400px;
    overflow-y:auto;
    background:#1e293b;
    padding:10px;
    border-radius:10px;
}


---

🏠 4. Landing Page (index.html)

<!DOCTYPE html>
<html>
<head>
<title>Aychat</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<div class="container">
    <h1>Welcome to Aychat 💬</h1>
    <p>Connect with friends in real-time.</p>
    <a href="login.html"><button class="btn">Get Started</button></a>
</div>

</body>
</html>


---

🔐 5. Login Page (login.html)

<!DOCTYPE html>
<html>
<head>
<title>Login - Aychat</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<div class="container">
    <h2>Login to Aychat</h2>
    <input id="username" placeholder="Enter username">
    <button class="btn" onclick="login()">Enter Chat</button>
</div>

<script>
function login(){
    const user = document.getElementById("username").value;
    localStorage.setItem("user", user);
    window.location="chat.html";
}
</script>

</body>
</html>


---

💬 6. Chat Page (chat.html)

<!DOCTYPE html>
<html>
<head>
<title>Chat - Aychat</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<div class="container">
    <h2>Aychat Room</h2>
    <div class="chat-box" id="messages"></div>

    <input id="msg" placeholder="Type message...">
    <button class="btn" onclick="sendMsg()">Send</button>
</div>

<script src="/socket.io/socket.io.js"></script>
<script src="app.js"></script>

</body>
</html>


---

⚡ 7. Frontend Chat Logic (public/app.js)

const socket = io();
const user = localStorage.getItem("user") || "Guest";

function sendMsg() {
    const input = document.getElementById("msg");
    socket.emit("chat message", user + ": " + input.value);
    input.value="";
}

socket.on("chat message", (msg) => {
    const div = document.createElement("div");
    div.textContent = msg;
    document.getElementById("messages").appendChild(div);
});


---

▶️ Run the Website

In terminal:

node server.js

Open browser:

http://localhost:3000


---

🎉 Congrats — Aychat is Live!

This is version 1 starter.


---

Want me to upgrade it to:

Real database (users & passwords)

Private chat / friend system

Mobile app version

Host it online


Tell me your next step 😎
