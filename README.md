Haklısın, yukarıda kalınca aramakla uğraşma hiç. Hemen aşağıda tertemiz bir şekilde yeniden paylaşıyorum.Tek yapman gereken aşağıdaki kutunun içindeki tüm metni kopyalayıp, GitHub'daki o kalem ikonuna bastıktan sonra açılan sayfaya yapıştırmak ve yeşil butonla kaydetmek:Markdown# 💬 FinalProject-Chat: Multi-Threaded TCP/UDP Chat System

[![Python Version](https://img.shields.io/badge/python-3.10-blue.svg)](https://www.python.org)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-lightgrey.svg)]()
[![Socket](https://img.shields.io/badge/sockets-TCP%20%2F%20UDP-orange.svg)]()

A robust, multi-threaded client-server chat application implemented in Python. It features a Tkinter-based Graphical User Interface (GUI), private messaging (whispering), and a highly reliable, custom file-transfer engine operating over UDP using the **Selective Repeat Algorithm**.

<p align="center">
  <img src="https://media.giphy.com/media/0SVFGSQcWrFPL0cxcQ/giphy.gif" width="600" alt="Chat Application Demo" />
</p>

---

## 💻 About the Project

This system architecture consists of a centralized server and multiple interconnected clients. The server acts as a central hub, orchestrating client requests and distributing chat messages to all active participants in real-time.

Beyond standard text messaging, the core highlight of this project is its **reliable file delivery mechanism over a UDP socket**. To maximize throughput while ensuring zero packet loss, a custom **Selective Repeat Algorithm** and a **Three-Way Handshake** protocol were built directly over UDP, balancing raw speed with network reliability.

### ⚙️ Architecture & Core Mechanics
- **Control & Chat Channel (TCP):** The server listens on a predefined port. Clients authenticate and establish a continuous TCP stream connection. Upon acceptance, the server allocates a dedicated listener thread for each individual client.
- **Data Transfer Channel (UDP):** File downloads bypass the TCP stream to prevent choking the chat. Instead, they spin up a separate UDP socket utilizing dynamic windowing for fast and reliable data transmission.

---

## 🛠️ The Core Algorithm: Reliable UDP via Selective Repeat

Since standard UDP packets are capped at 64KB and inherently unreliable, files are split into sequenced data packets. The destination client reassembles these fragments in the correct chronological order. 

To mitigate packet loss without sacrificing the speed benefits of UDP, the **Selective Repeat** mechanism functions as follows:
1. **Handshake:** A custom 3-way handshake initializes the UDP connection.
2. **Sliding Window:** Transmission starts with a baseline window size of 4 packets.
3. **Targeted ACKs:** The client explicitly transmits an acknowledgement (ACK) containing the specific sequence number received.
4. **Dynamic Congestion Control:** Valid ACKs shift the window forward and dynamically expand the window size. Missing ACKs or timeouts trigger immediate packet shrinking and prompt retransmission **only** for the specific dropped packets.

---

## 📁 Repository Structure

```text
FinalProject-Chat/
│
├── src/
│   ├── Client/                 # Client-side source code
│   │   ├── ChatGUI.py          # Tkinter Graphic User Interface
│   │   ├── SocketHandler.py    # Client socket I/O manager
│   │   ├── RunClient.py        # Client entry point
│   │   └── ...
│   │
│   └── Server/                 # Server-side source code
│       ├── HandleClients.py    # Client request orchestrator
│       ├── SocketHandler.py    # Server socket I/O manager
│       ├── RunServer.py        # Server bootstrap entry point
│       └── ...
│
├── .gitignore
└── README.md
🚀 Getting Started & ExecutionPrerequisitesPython: Version 3.10GUI Dependency:Windows 10: pip install tkLinux: sudo apt-get install python-tkRunning the ApplicationStart the Server:Navigate into the server directory and initialize the background controller:Shellpython3 RunServer.py
Launch a Client:Open a new terminal session, navigate to the client folder, and run:Shellpython3 RunClient.py
Simulate a Network Performance Test:To test concurrency with multiple users across a local network, execute:Shellpython3 RunMultipleClients.py
🎨 Interface & Command GuideLogin AuthenticationUsername: Single-word alphanumeric string.Server IP: Input the host's IPv4 address (found via ipconfig or ifconfig). Leave empty or type localhost if running locally.Chat FunctionalitiesDisconnect: Safely terminates the socket connection.Download File: Prompts a pop-up input to request explicit file downloads from the server's storage repository.Show Commands: Toggles the in-app terminal help menu.Terminal CommandsCommandAction/usersLists all active peers currently authenticated in the chatroom./filesFetches a list of downloadable assets hosted on the server./whisper <name> <msg>Dispatches an isolated private message to a specific user./disconnectTerminals the application and severs the server link.Original implementation codebase structured by Ori Howard.
