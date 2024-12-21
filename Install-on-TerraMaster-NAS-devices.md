
# Installation Instructions for Entware on TerraMaster NAS  

These instructions are copied from a thread created by MaitreKuc on the TerraMaster forum.  
[Original thread on TerraMaster forum](https://forum.terra-master.com/en/viewtopic.php?f=37&t=829)

Additional architecture details contributed by: [**@blacksoulgem95**](https://github.com/blacksoulgem95)

This guide has been tested and works as of November 21st, 2020, on the then-current TNAS Linux environment running on a TerraMaster F2-221 NAS (x86-64 architecture, Intel Core-i3).

Re-tested and works as of December 21st, 2024, on the then-current TNAS Linux environment running on a TerraMaster F2-212 (aarch64, Terramaster OS 5.1)

---

## Prerequisites  
- Ensure SSH is enabled in your TNAS settings.  

---

## Steps  

### 1. Connect to Your NAS via SSH  


Run the following command in a terminal:  
```bash
ssh root@YOUR_NAS_IP -p 9222
```  

**If using PuTTY (Windows):**  
1. Open an SSH session.  
2. Enter the internal network IP address of your NAS.  
3. Specify port `9222` (default TerraMaster port).  
4. Enter the username `root` and your TNAS administrator password when prompted.  

---

### 2. Create a `wget` Symlink  
Run:  
```bash
ln -s /usr/bin/ter_wget /usr/bin/wget
```  

---

### 3. Create Necessary Directories  
Run:  
```bash
mkdir -p /mnt/md0/@entware/opt
```  

---

### 4. Create a Symlink for `/opt`  
Run:  
```bash
ln -s /mnt/md0/@entware/opt /opt
```  

---

### 5. Determine CPU Architecture  
Run:  
```bash
uname -a
```  

Example output:  
```plaintext
Linux NAS_HOST_NAME 5.10.107 #313 SMP PREEMPT Wed Jul 26 09:35:47 UTC 2023 aarch64 GNU/Linux
```  
In this example, the architecture is `aarch64`.  

---

### 6. Install Entware for Your Architecture  

Run the appropriate command for your architecture:  

- **aarch64:**  
  ```bash
  wget -O - http://bin.entware.net/aarch64-k3.10/installer/generic.sh | /bin/sh
  ```  
- **x86_64:**  
  ```bash
  wget -O - http://bin.entware.net/x64-k3.2/installer/generic.sh | /bin/sh
  ```  

**Other versions:** Browse [http://bin.entware.net/](http://bin.entware.net/) for more options.  

---

### 7. Create a Symlink for `opkg`  
Run:  
```bash
ln -s /opt/bin/opkg /usr/bin/opkg
```  

---

### 8. Modify the `PATH` Variable  

1. Open the `/etc/profile` file with `vi`:  
   ```bash
   vi /etc/profile
   ```  
2. Locate the following line:  
   ```bash
   export PATH=/bin:/sbin:/usr/bin:/usr/sbin:/usr/local/bin:/usr/local/sbin
   ```  
3. Add `:/opt/bin:/opt/sbin` to the end, so it looks like this:  
   ```bash
   export PATH=/bin:/sbin:/usr/bin:/usr/sbin:/usr/local/bin:/usr/local/sbin:/opt/bin:/opt/sbin
   ```  

---

### 9. Save and Exit  

In `vi`:  
- Press `ESC`.  
- Type `:wq` and press `Enter`.  

---

### 10. Apply Changes  
Run:  
```bash
source /etc/profile
```  

---

### 11. Restart Your NAS  

---

### 12. Update `opkg`  
Reconnect via SSH and run:  
```bash
opkg update
```  

---

### 13. Test the Installation  

Install the `nano` text editor:  
```bash
opkg install nano
```  

---

### 14. Uninstall a Package  

To uninstall `nano`:  
```bash
opkg remove nano
```  


---

## ⚠️ Notes
- Wget installed on the system does *NOT* support https, hence it's suggested to install `curl` for your operations.

```bash
opkg install curl
```
