# 🐳 Docker Networking Practical – Bridge, Host, None

This repository demonstrates hands-on practice with Docker networking modes, including Bridge, Host, Custom Network, and None.

---

## 📌 Objective

To understand how Docker containers communicate using different network modes and how networking works in real-world deployments.

---

## 🛠️ Topics Covered

- Default Bridge Network
- Custom Bridge Network
- Host Network
- None Network (Isolated container)
- Container-to-container communication

---

## 🏗️ Architecture Diagram
### 🔹 Docker Networking Architecture Overview
**![](/img/Docker_networking_architecture.png)**
---

## 🔹 1️⃣ Default Bridge Network

Run container using default bridge:

```bash
docker run -d -p 8080:80 --name bridge-nginx nginx
```
### Access:
```
http://<server-ip>:8080
```
- **✔ Port mapping required**

- **✔ Most commonly used network**

## 🔹 2️⃣ Custom Bridge Network
### Create network:
```
docker network create my-network
```
### Run containers inside same network:
```
docker run -d --name web --network my-network nginx
docker run -it --name test --network my-network alpine
```
### Inside alpine container:
```
ping web
```

- **✔ Containers communicate using container name**

- **✔ Docker provides internal DNS resolution**

## 🔹 3️⃣ Host Network (Linux Only)
```
docker run -d --network host --name host-nginx nginx
```

### Access:
```
http://<server-ip>

```
- **✔ No port mapping required**

- **✔ Shares host machine network**

## 🔹 4️⃣ None Network
```
docker run -it --network none alpine
```

### Test:
```
ping google.com

```
- **❌ No internet access**

- **✔ Fully isolated container**

## 📸 Screenshots

### Docker network ls
**![](/img/Screenshot%20(1103).png)**

### Nginx running (bridge)
**![](/img/Screenshot%20(1104).png)**
**![](/img/Screenshot%20(1105).png)**

### Ping web (custom network)
**![](/img/Screenshot%20(1106).png)**
**![](/img/Screenshot%20(1107).png)**

### Nginx running (Host)
**![](/img/Screenshot%20(1108).png)**
**![](/img/Screenshot%20(1109).png)**

### Ping google.com failed (none)
**![](/img/Screenshot%20(1110).png)**

## 🎯 Key Learning

- Containers in the same Docker network communicate using container names.

- Bridge is the default and most commonly used network.

- Host removes network isolation.

- None provides complete isolation.
---

## 🚀 Author

###    **Vivek Chopade**
- 🔹 DevOps Enthusiast
- 🔹 Docker | AWS | Terraform | Ansible
- 🔹 Building Strong DevOps Fundamentals
---

