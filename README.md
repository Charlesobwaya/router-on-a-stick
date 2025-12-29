# 🌐 Multi-VLAN Network Topology with Router-on-a-Stick 🧠🖧

Welcome to this project where we explore the power of VLAN segmentation and inter-VLAN routing using a **Router-on-a-Stick** setup! 🚀

This topology simulates a real-world enterprise network architecture that includes:

✅ Multiple VLANs  
✅ Inter-VLAN routing via a router  
✅ Segregated subnets  
✅ Proper IP address planning  
✅ Cisco Packet Tracer simulation

---

## 🖼️ Topology Overview

The network includes the following:

- 🖥️ Multiple PCs connected to **VLAN 100, 200, 300, and 400**
- 🔁 Layer 2 switches connecting the PCs
- 🛜 A central **Router (Router0)** performing **Inter-VLAN Routing**
- ⚙️ Trunk links between switches and router
- 📦 IP ranges:
  - VLAN 100 → `192.168.1.0/27`
  - VLAN 200 → `192.168.1.0/27`
  - VLAN 300 → `10.11.0.0/24`
  - VLAN 400 → `10.11.0.0/24`
  - Special host → `169.175.0.0/30`

> Note: VLAN 100 and 200 share the same subnet but represent different groups. Same for VLANs 300 and 400.

---

## 🔧 Tools Used

- Cisco Packet Tracer 🛠️
- Static IP Addressing
- Basic switch and router configuration
- VLAN and trunk setup

---

## 📁 Files

- `.pkt` file (Cisco Packet Tracer project)
- `README.md`

---

## 💡 Learning Goals

- Understand VLANs and their purpose 🧱
- Configure trunk links and access ports 📶
- Enable inter-VLAN routing on a router 🌐
- Practice subnetting and network design 🧮

---

## 📸 Preview

![Network Topology Screenshot](./multi-vlan-network-topology.png)

---

## ✍️ Author

Created by **Fred** 👨‍💻  
Feel free to contribute or fork this project!

---

## 📬 Contact

For any questions or feedback, open an issue or reach out via GitHub.

---

## ⭐️ Give it a Star!

If you found this helpful, don’t forget to ⭐️ star the repo!

