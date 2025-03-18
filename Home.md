# Ngrok-H - Termux Port Forwarding Tool

Ngrok-H is a powerful tool for **port forwarding** using **Ngrok** in Termux. It enables remote access, penetration testing, and secure tunneling.

## 🔥 Features
- 🌐 Easy port forwarding using **Ngrok**
- 📲 Works on **Termux (Android)**
- 🛠️ Supports **SSH, HTTP, TCP tunnels**
- 🔐 Useful for **penetration testing** and **ethical hacking**
- 🚀 Simple and automated setup
- 🎯 Bypasses network restrictions and firewalls

## 📌 Installation
```bash
apt update && apt upgrade -y
pkg install git -y
git clone https://github.com/HYDRA-TERMUX/Ngrok-H.git
cd Ngrok-H
bash setup.sh
```

## 🛠 Usage Guide

### 📌 Start Ngrok
Run the following command:
```bash
bash ngrok-h.sh
```

### 🌐 Select Tunneling Mode
1. **HTTP** (Web Applications)
2. **TCP** (SSH, VNC, etc.)
3. **Custom Port Forwarding**
4. **UDP Support for Gaming & VoIP**

### 🚀 Example
To forward a local web server (`localhost:8080`):
```bash
bash ngrok-h.sh 8080
```
This will generate a public **Ngrok URL** that you can share.

### 🖥️ Running Ngrok on a Custom Port
If you want to forward a custom port, use:
```bash
bash ngrok-h.sh <your_port>
```
Example for **SSH forwarding (port 22):**
```bash
bash ngrok-h.sh 22
```

## 🔐 Security Considerations
- **Avoid exposing sensitive ports** unless necessary.
- **Use authentication tokens** when sharing Ngrok links.
- **Monitor logs** for unauthorized access attempts.

## ❌ Troubleshooting & FAQ

### Ngrok Command Not Found
✅ Run:
```bash
pkg install wget && bash setup.sh
```

### Port Forwarding Not Working
- Make sure the **port is open** in Termux.
- Restart Termux and try again.
- Ensure **Ngrok authentication token** is configured.

### Script Not Running
✅ Run:
```bash
chmod +x ngrok-h.sh && bash ngrok-h.sh
```

### How to Get Ngrok Authentication Token?
1. **Sign up on Ngrok**: [https://ngrok.com/](https://ngrok.com/)
2. Copy your authentication token.
3. Add it to Termux:
   ```bash
   ./ngrok authtoken YOUR_TOKEN
   ```

## 🤝 Contributing & Support

### How to Contribute?
1. **Fork the repository**
2. **Make changes & commit**
3. **Submit a pull request**

### 📧 Contact
For support, open an **Issue** on GitHub or email us at `cryptominer1410@gmail.com`.

## 📜 License
This project is open-source and licensed under **MIT License**. Feel free to use, modify, and distribute!

