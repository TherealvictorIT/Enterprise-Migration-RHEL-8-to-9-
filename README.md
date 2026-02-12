# Enterprise-Migration-RHEL-8-to-9

In the enterprise world, "In-Place Upgrades" are preferred over "Lift and Shift" migrations because they preserve configurations and data.

Using the **Leapp** utility is the official Red Hat-supported method. 

**Goal:** Successfully migrate a production-simulated environment from RHEL 8 to RHEL 9 while resolving system "inhibitors."

---

### Phase 1: Environment Baseline (RHEL 8)

1. **System Check:** Ensure your VM is running RHEL 8.8 or higher (Leapp requires the latest minor release of the major version).

```bash
cat /etc/redhat-release
```

2. If update is needed, update with [only update if RHEL is lower than 8.7]:

```bash
dnf sudo dnf update -y
```

3. **Install Persistent Data:** Install Apache and create a test page to prove data persists after the upgrade.

```bash
sudo dnf install httpd -y
echo "Pre-Upgrade RHEL 8 Data" > /var/www/html/index.html
sudo systemctl enable --now httpd
```

<img width="729" height="435" alt="RHEL8" src="https://github.com/user-attachments/assets/c3c29aa5-0a6d-4df8-9103-ed1f46676655" />

### Phase 2: Preparing for Leapp

1. **Install Leapp Utility:**

```bash
sudo dnf install leapp-upgrade -y
```

2. **The Pre-Upgrade Assessment (Critical Step):**
Run the analysis tool. This does **not** upgrade the system; it scans for "Inhibitors" (deal-breakers).

```bash
sudo leapp preupgrade
```

<img width="888" height="279" alt="RHEL8_2" src="https://github.com/user-attachments/assets/3cf5a5f7-3659-4ce3-af8d-b44af0df345b" />

### Phase 3: Solving Migration "Inhibitors"

Once we get the **Pre-upgrade Report,** you will need to mitigate the **High-Risk Inhibitors**. Leapp will refuse to perform the upgrade until these are resolved.

**Read the Report:**

```bash
sudo column -s, -t /var/log/leapp/leapp-report.txt | less
```

We had three different High-Risk Inhibitors we will need to resolve.

<img width="1246" height="568" alt="RHEL8-4" src="https://github.com/user-attachments/assets/559db387-d3bc-4d00-b50d-d09d17fe369e" />

### Inhibitor 1: The SSH Root Login (The "Answer" Step)

**Message:** `Possible problems with remote login using root account`**Why:** RHEL 9 changes the default OpenSSH policy to `PermitRootLogin prohibit-password`. Leapp scans your `sshd_config` for security risks. When it sees `PermitRootLogin yes`, it gets worried that the RHEL 9 upgrade (which defaults to "no") will lock you out.

However, Leapp’s internal logic is programmed to recognize the comment `# prevent-replacement`. When it sees that specific comment, it assumes you have a **documented administrative reason** to keep the setting, and it stops flagging it as a "High Risk Inhibitor."

```bash
sudo sed -i '/PermitRootLogin yes/s/$/ # prevent-replacement/' /etc/ssh/sshd_config
```
 OR

 ```bash
sudo vim /etc/ssh/sshd_config
```

<img width="455" height="141" alt="RHEL8-11" src="https://github.com/user-attachments/assets/a426dbc4-cbc9-4636-a0e2-9031c6e701c6" />

### Inhibitor 2: Firewalld "Zone Drifting"

**Message:** `Firewalld Configuration AllowZoneDrifting Is Unsupported`**Why:** RHEL 7 and 8 allowed packets to "drift" between firewall zones. RHEL 9 considers this a security risk and has removed the feature entirely.

- **The Fix:** Disable the feature in the configuration file as suggested in your report.

```bash
sudo sed -i 's/^AllowZoneDrifting=.*/AllowZoneDrifting=no/' /etc/firewalld/firewalld.conf
```

OR

```bash
vim /etc/firewalld/firewalld.conf
```

<img width="732" height="202" alt="RHEL8-5" src="https://github.com/user-attachments/assets/aa8cb806-7fe7-4e80-8a31-433750809bf5" />

### Inhibitor 3: The Kernel Issue

**Message:** `Newest installed kernel not in use`**Why:** Leapp requires the system to be running the absolute latest kernel available on your RHEL 8 system to ensure the drivers are ready for the transition.

- **The Fix:** Simply reboot the machine. If you recently ran `dnf update`, you are likely still sitting on the old kernel.

```bash
sudo reboot
```

*After reboot, verify with `uname -r` and ensure it matches the top entry in `rpm -q kernel`.*

*Note:* reboot might cause network connection to disconnect, you will need to connect it again.

<img width="404" height="110" alt="RHEL8-6" src="https://github.com/user-attachments/assets/e3f7e2b7-3f84-49db-ae49-986cd2f67433" />

### Final Check Before Upgrade

Once you have performed the three fixes above, you must **run the pre-upgrade again** to generate a clean report:

```bash
sudo leapp preupgrade
```

### Phase 4: Executing the Upgrade

Once the report shows 0 Inhibitors:

<img width="1123" height="464" alt="RHEL8-8" src="https://github.com/user-attachments/assets/4087ef81-60de-49f8-bed4-8b4771bc7c58" />

1. **Start the Upgrade:**

```bash
sudo leapp upgrade
```

2. **Reboot:** After the process finishes, reboot the system.

```bash
sudo reboot
```

- *Note: On the GRUB menu, select the "ELevate-Upgrade-Initramfs" entry if it doesn't select automatically.*

### Phase 5: Verification (The "Showcase")

1. **Verify Version:**

```bash
cat /etc/redhat-release
# Should now show Red Hat Enterprise Linux release 9.x
```

2. **Verify Data Persistence:**

```bash
curl localhost
# Should still say "Pre-Upgrade RHEL 8 Data"
```

<img width="423" height="90" alt="RHEL8-10" src="https://github.com/user-attachments/assets/34eb525a-c397-4af3-8188-860e4a145697" />

---
