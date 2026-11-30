#VulnHub Walkthrough: BlueMoon

* **Name:** Allysha Maisarah Binti Zakaria
* **ID:** 52215226181
* **Group / Class:** L01-B01
* **Target Machine:** BlueMoon (VulnHub)
* **Target IP:** `192.168.0.18`

---

##Overview & Summary

**BlueMoon** is a beginner-to-intermediate boot-to-root vulnerable machine hosted on VulnHub. The objective of this lab is to enumerate the target network, uncover hidden web directories and credentials, gain an initial foothold via SSH, and escalate privileges horizontally (to user `jerry`) and vertically (to `root`) using sudo misconfigurations and Docker group privileges.

### Captured Flags
* **User 1 Flag (`robin`):** `Fl4g{u5er1r34ch3d5ucc355fully}`
* **User 2 Flag (`jerry`):** `Fl4g{Y0ur34ch3du53r25uc355ful1y}`
* **Root Flag (`root`):** `Fl4g{r00t-H4ckTh3P14n3t0nc34g41n}`

---

## Phase 1: Information Gathering & Enumeration

### 1. Network Discovery
First, we check our local network configuration and perform a ping sweep using **Nmap** to identify active hosts on the subnet and locate the target machine's IP address.

```bash
ifconfig
nmap -sn 192.168.0.0/24
```
* **Result:** The BlueMoon machine is discovered at `192.168.0.18`.
e inputs in privileged scripts.
4. **Restrict Docker Group Access:** Membership in the `docker` group is equivalent to `root` privileges. Only grant Docker permissions to fully trusted administrators.
![image alt](https://github.com/sharah02/Vulnerable-Machine-Bluemoon/blob/e7cddb8782d12ee2537c60ee3cc0f948f29e6a2b/Picture1.png) 
