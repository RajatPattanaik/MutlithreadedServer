# Multithreaded Server

A simple multithreaded server that handles multiple client connections
simultaneously using socket programming and threads. This project is
ideal for understanding concurrent server architectures, basic
networking, and thread management.

## 🚀 Features

-   Handles multiple clients concurrently
-   Uses individual threads or a thread pool for connection handling
-   Simple request--response communication
-   Graceful error handling
-   Easy to extend for chat servers, messaging systems, or distributed
    apps

## 🏃 How to Run

### 1. Clone the repository

git clone https://github.com/RajatPattanaik/MutlithreadedServer.git cd
MutlithreadedServer

### 2. Compile the project

If using pure Java: javac -d out src/com/MuiltithreadedServer/\*.java

### 3. Run the server

java -cp out com.MuiltithreadedServer.Server

### 4. Run the client

java -cp out com.MuiltithreadedServer.Client

## 🧵 How It Works (Architecture)

-   The Server listens on a port for incoming socket connections.
-   Each time a client connects, the server creates a new thread
    (ClientHandler) to handle communication.
-   Communication continues independently for each client.
-   The server stays alive to accept new connections unless manually
    stopped.
-   Easily extendable to add broadcasting or shared state between
    clients.

## 🧩 Example Use Cases

-   Learning socket programming
-   Building chat or messaging servers
-   Running simple multi-client experiments
-   Demonstrating multithreaded architecture concepts
