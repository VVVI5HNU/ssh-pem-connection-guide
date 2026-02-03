# SSH Connection Using `.pem` Key File

This repository provides a **step-by-step guide to connect to a remote server using SSH with a `.pem` private key file**.  
This method is commonly used for **cloud servers (AWS, Azure, GCP)** and during **infrastructure security testing**.

---

## ⚠️ Disclaimer

This guide is intended for **educational and authorized use only**.  
Connect **only to servers you own or have explicit permission to access**.

---

## 🧪 Prerequisites

- Linux / macOS terminal or Windows (PowerShell / WSL)
- `.pem` private key file
- Public IP address or hostname of the server
- SSH access enabled on the server
- Correct username (depends on OS / cloud provider)

---

## 📌 Common Default SSH Usernames

| OS / Provider | Username |
|--------------|----------|
| Ubuntu       | `ubuntu` |
| Amazon Linux| `ec2-user` |
| Debian       | `admin` |
| CentOS       | `centos` |
| RHEL         | `ec2-user` |
| Azure VM     | `azureuser` |

---

## 🔐 Step 1 — Set Proper Permissions on `.pem` File

SSH requires the private key file to have **restricted permissions**.

Run:

```bash
chmod 400 keyfile.pem
```

This ensures the key is readable only by the owner.

---

## 🔌 Step 2 — Connect to Server Using SSH

Use the following command:

```bash
ssh -i keyfile.pem username@SERVER_IP
```

### Example:

```bash
ssh -i mykey.pem ubuntu@192.168.1.10
```

---

## 🔄 Step 3 — Accept Host Authenticity Prompt

On first connection, you may see:

```
The authenticity of host 'x.x.x.x' can't be established.
Are you sure you want to continue connecting (yes/no)?
```

Type:

```text
yes
```

Press **Enter** to continue.

---

## ✅ Successful Connection

If the key and username are correct, you will be logged into the server shell.

---

## 🛠 Troubleshooting

### ❌ Permission denied (publickey)

- Check correct username
- Verify `.pem` file permissions (`chmod 400`)
- Ensure correct key is used

---

### ❌ Bad permissions on key file

Fix using:

```bash
chmod 400 keyfile.pem
```

---

### ❌ Connection timeout

- Check server IP
- Verify security group / firewall allows port **22**
- Ensure server is running

---

## 📚 Use Cases

- Cloud server access
- Infrastructure setup
- VAPT jump box access
- Remote administration
- Secure authentication without passwords

---

## 🔒 Security Best Practices

- Never share `.pem` files
- Rotate keys periodically
- Disable password-based SSH login
- Restrict SSH access by IP where possible

---

## 📜 License

This repository is intended for **educational and authorized usage only**.

---

## ✅ End of Guide
