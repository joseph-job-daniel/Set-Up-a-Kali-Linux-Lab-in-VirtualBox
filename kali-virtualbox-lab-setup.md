# Set Up a Kali Linux Lab in VirtualBox

A simple guide for beginners who want to install Kali Linux on a Windows laptop and start learning cybersecurity.

By the end, you will have Kali Linux running in a virtual machine (VM) without replacing Windows.

## What you need

- A Windows laptop with virtualization support.
- At least 8 GB RAM is recommended.
- Around 40–60 GB of free storage.
- An internet connection.

**What are we setting up?**

- **VirtualBox:** A free program that lets you run another operating system inside your computer.
- **Kali Linux:** A Linux distribution commonly used for cybersecurity learning and security testing.
- **Virtual machine (VM):** The virtual computer that runs Kali Linux.

Your Windows laptop is the *host*. Kali Linux inside VirtualBox is the *guest*.

## 1. Download VirtualBox

1. Open the official website: [https://www.virtualbox.org/](https://www.virtualbox.org/)
2. Go to **Downloads**.
3. Under platform packages, choose **Windows hosts**.
4. Open the downloaded installer and follow the installation steps.
5. Once installation is complete, open Oracle VirtualBox.

Use the official website rather than third-party download sites.

## 2. Download Kali Linux

For beginners, the easiest option is the ready-made VirtualBox image. You do not need to install Kali manually.

1. Open the official Kali download page: [https://www.kali.org/get-kali/#kali-platforms](https://www.kali.org/get-kali/#kali-platforms)
2. Find **Virtual Machines**.
3. Choose the **VirtualBox** image.
4. Download the `amd64` version for most Intel- and AMD-based Windows laptops.
5. Wait for the download to finish. The file is usually a `.7z` archive.

> **Tip:** Choose the VirtualBox image, not the Installer ISO, for the steps below.

## 3. Import Kali into VirtualBox

### Step 1 — Extract the download

The Kali download is compressed.

1. If needed, install [7-Zip](https://www.7-zip.org/).
2. Right-click the downloaded `.7z` file.
3. Choose **7-Zip → Extract Here** (or **Extract to...**).
4. Open the extracted folder.

You should see a `.vbox` file and a virtual disk file, usually ending in `.vdi`.

### Step 2 — Add the Kali machine

1. Open VirtualBox.
2. Click **Add**. In some versions, this is under **Machine → Add**.
3. Find the extracted Kali folder.
4. Select the `.vbox` file and click **Open**.

Kali should now appear in the VirtualBox list.

### Step 3 — Check the settings

Select the Kali VM and open **Settings**. These are sensible starting settings:

| Setting | Suggested value |
|---|---:|
| RAM | 4 GB (4096 MB) |
| CPU | 2 cores |
| Video memory | 128 MB |
| Network | NAT |

If your laptop has only 8 GB RAM, keep Kali at around 3–4 GB so Windows still has enough memory. Do not assign all your laptop's RAM to the VM.

For the network setting, go to **Network → Adapter 1** and make sure **Enable Network Adapter** is checked and **Attached to** is set to **NAT**.

### Step 4 — Start Kali

1. Select the Kali VM.
2. Click **Start**.
3. Wait for Kali to load.
4. Sign in.

For the official pre-built Kali VirtualBox image, the default login is usually:

- **Username:** `kali`
- **Password:** `kali`

If these details do not work, check the instructions on the Kali download page for the image you downloaded.

After logging in, change the default password:

```bash
passwd
```

Follow the prompts to set a new password.

## 4. Update Kali

Open the Terminal in Kali and run:

```bash
sudo apt update
sudo apt full-upgrade -y
```

In simple terms:

- `sudo` runs a command with administrator permission.
- `apt update` refreshes the list of available software updates.
- `apt full-upgrade` installs available updates.

Kali may ask for your password. When typing it, the terminal will not show letters or dots. That is normal.

If a restart is needed, run:

```bash
sudo reboot
```

## 5. Check your internet connection

In the Kali Terminal, run:

```bash
ping -c 4 kali.org
```

If you receive replies, Kali can reach the internet and resolve the website name.

If it does not work, check that the VM is powered off, then open **Settings → Network → Adapter 1** and confirm that the adapter is enabled and set to **NAT**. Start Kali and try again.

## 6. Take a snapshot

A snapshot saves the current state of your VM. It is useful if you make a change later and want to return to a working setup.

1. Open the Kali VM's **Snapshots** view in VirtualBox.
2. Choose **Take**.
3. Name it `Fresh Kali Setup`.
4. Create the snapshot.

Take another snapshot before making major changes. Snapshots use storage, so they are not a replacement for backups.

## Common problems

| Problem | What to try |
|---|---|
| Kali is very slow | Close unused Windows apps and avoid giving Kali too much RAM. |
| No internet | Check **Settings → Network → Adapter 1 → NAT**. |
| Screen does not resize | Update Kali and check that VirtualBox guest tools are installed. |
| No 64-bit option in VirtualBox | Check whether virtualization is enabled in your laptop's BIOS/UEFI. It may be called Intel VT-x or AMD SVM. |
| Kali starts the installer again | If you installed from an ISO, remove the ISO from **Settings → Storage** after installation. |

## Basic lab safety

Kali includes tools that can test the security of computers and websites. Practise only on systems you own or have clear permission to test.

For practice, use guided labs such as [TryHackMe](https://tryhackme.com/), [Hack The Box](https://www.hackthebox.com/), or intentionally vulnerable applications such as [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/).

Do not scan random websites or public IP addresses. When you later add vulnerable target machines to your lab, learn how to isolate their network before testing them.

## Setup checklist

- [ ] VirtualBox installed.
- [ ] Kali VirtualBox image downloaded from the official site.
- [ ] Archive extracted.
- [ ] `.vbox` file added to VirtualBox.
- [ ] Kali VM starts and you can log in.
- [ ] Kali updated.
- [ ] Internet connection tested.
- [ ] Snapshot created.

That's it — your basic Kali Linux lab is ready. You can now start learning Linux commands and practising in authorised cybersecurity labs.

## Official links

- [Oracle VirtualBox](https://www.virtualbox.org/)
- [Kali Linux downloads](https://www.kali.org/get-kali/#kali-platforms)
- [Kali: Import a pre-made VirtualBox VM](https://www.kali.org/docs/virtualization/import-premade-virtualbox/)
- [Kali: VirtualBox guest additions](https://www.kali.org/docs/virtualization/install-virtualbox-guest-additions/)
- [7-Zip](https://www.7-zip.org/)

---

*Beginner notes. VirtualBox menus and Kali screens may look slightly different depending on the versions you install.*
