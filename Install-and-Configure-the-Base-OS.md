# **About Debian 12**

Debian 12, codenamed "Bookworm," is a free, stable, and versatile GNU/Linux-based operating system released on June 10, 2023. It serves as a reliable foundation for many other Linux distributions and offers a wide variety of desktop environments for users to choose from, such as the default GNOME. Key features include the Linux kernel 6.1, updated applications, and the inclusion of non-free firmware in installation media for better hardware compatibility.

### **Key Features &amp; Characteristics**

- **Release:**  
    Debian 12 "Bookworm" was released on June 10, 2023, and includes non-free firmware to improve hardware support out of the box.
- **Kernel:**  
    It features the Linux kernel 6.1, which enhances hardware support and performance.
- **Desktop Environments:**  
    While the default desktop is GNOME 43, other options like KDE Plasma, XFCE, and MATE are available during installation.
- **Software Stability:**  
    Debian is known for its focus on stability, and its software packages are often not the absolute newest versions upon release, ensuring reliability.
- **Infrastructure:**  
    It is a foundational operating system for other distributions like Ubuntu and contributes significantly to the Linux ecosystem.

### **Who is it for?**

- **Experienced Users:**  
    Its emphasis on stability and customization makes it a great platform for experienced Linux users and developers.
- **Server Administrators:**  
    Debian is frequently used on servers and embedded devices due to its reliability and resource efficiency.
- **Workstations:**  
    It is suitable for desktop use for various tasks, including video/audio/photo editing, web development, and general productivity.

### **How to use it**

- **Live Images:**  
    You can test Debian 12 before installation by booting from its live images.
- **Installation:**  
    The installation process allows for extensive customization, including selecting a desktop environment, partitioning your hard drive, and setting up user accounts.
- **Software Access:**  
    Users can access a vast software repository and can also use tools like Flatpak to install newer versions of applications.

### **Why Choose Debian 12?**

- **Foundation for Other Distros:**  
    Debian serves as the base for many other popular distributions, such as Ubuntu, making it a significant part of the Linux ecosystem.
- **User-Friendly for All:**  
    While it offers extensive customization for experienced users, its focus on stability and the inclusion of non-free firmware make it more accessible to newcomers.
- **Customizable:**  
    Users can select different desktop environments and utilize resources like Flatpak to access newer application versions, catering to individual preferences.

## System Requirements for Debian 12.12

### **General System Requirements**

#### **No desktop environment (text-based):**

- **Minimum RAM:** 256 MB
- **Minimum Disk Space:** 4 GB
- **Processor:** A Pentium 4, 1 GHz system is the minimum recommended.

#### **With desktop environment:**

- **Minimum RAM:** 1 GB
- **Minimum Disk Space:** 10 GB
- **Processor:** 1 GHz is recommended.

#### **Modern Recommended Requirements:**

For a more realistic experience on modern hardware, especially with a graphical desktop environment, consider the following:

- **RAM:** 2 GB or more
- **Disk Space:** 20-25 GB or more
- **Processor:** A dual-core processor or higher is recommended.

#### **Server vs. Desktop**

- **Server installations:** have requirements that are much more dependent on the intended workload.
- **Desktop installations:** generally require more resources to run applications and the graphical interface.

#### **Other Considerations**

- **Swap:** The installer can use swap space, which enables the system to run with less RAM.
- **Low-memory mode:** The installer has features to automatically enable low-memory tricks on systems with less memory.

> ### **Project System Requirements**

- **RAM:** 4 GB
- **Disk Space:** 80 GB
- **Processor:** A dual-core processor

# Downloading and Installing Debian 12.12

#### **Downloading Debian 12.12 (Bookworm) ISO image**

1. **Go to the official** [Debian website](https://www.debian.org/ "Debian Download Link"). Find and download an appropriate Debian 12.12 ISO image file for your system's architecture (e.g., amd64 for 64-bit Intel/AMD processors). Or click the link to download Debian 12.12 ISO from the official Debian archive [https://cdimage.debian.org/cdimage/archive/](https://cdimage.debian.org/cdimage/archive/ "Debian Archive")

---

2. **Download The checksum files:** SHA256SUMS and SHA512SUMS in the directories with the ISO images like the one for amd64 netinst can be verified by help of the PGP signature files SHA256SUMS.sign and SHA512SUMS.sign

---

3. **Checksum Verification:** Open a terminal and navigate to the directory where you saved the files. Use the appropriate sum command based on the checksum type provided (e.g., sha512sum for SHA512SUMS).
    
```bash
sha512sum debian-12.12.0-amd64-DVD-1.iso
```
    
**For more information** visit Verifying the authenticity of Debian ISOs page. https://wiki.debian.org/VerifyISOImage

---

4. **Create a Bootable USB Drive:** Download and install a bootable USB creation tool such as Rufus (for Windows) or Balena Etcher (for Windows, macOS, and Linux) .  
    Insert a USB drive and use the chosen tool to burn the downloaded ISO image onto the USB, making it bootable.

> **Skip step no. 4 if you prefer to install on virtual environment.**

---

#### **Installing Debian 12.12 (Bookworm)**

##### For this process will use [**Oracle VirtualBox** ](https://www.virtualbox.org/ "Oracle VirtualBox") the Powerful open source virtualization.

##### **Configure VirtualBox settings**

- **Memory:** 4096 MB
- **Processors:** 2 CPUs
- **Extended Features:** Enable PAE/NX
- **Network:** Bridge Adapter

> This method isolates the environment and simplifies updates/backups.

---

1\. **After booting , select the Graphical Install option.**

<img width="800" height="600" alt="1_deb_800x600" src="https://github.com/user-attachments/assets/cd695168-b790-4c75-b0e9-5d619835d514" />

---

2. **Select a language (English).**

<img width="800" height="600" alt="2" src="https://github.com/user-attachments/assets/005ac12d-379b-44bc-b5df-16b3ee0b9790" />

---

3. **Select your location (United States).**

<img width="800" height="600" alt="3" src="https://github.com/user-attachments/assets/1defe0fb-908d-4b04-ba2f-9463915ed53a" />

---

4. **Configure the keyboard layout (American English).**

<img width="800" height="600" alt="4" src="https://github.com/user-attachments/assets/a007a36a-131e-4f1a-818b-18b46893c89c" />

---

5. **Enter `projectx` as a Hostname.**

<img width="800" height="600" alt="5" src="https://github.com/user-attachments/assets/ddc396f7-ea1c-494c-aca7-b4a320cf0df6" />

---

6. **Keep domain name blank and continue.**

<img width="800" height="600" alt="6" src="https://github.com/user-attachments/assets/c9f57d41-ca95-451f-aec0-f1a937a4d2d9" />

---

7. **Enter `projectx` as a root password.**

<img width="800" height="600" alt="7" src="https://github.com/user-attachments/assets/5056edb4-b600-4913-82ac-517c9a54e0d5" />

---

8. **Create new user with `xuser` as a Full name for your new user.**

<img width="800" height="600" alt="8" src="https://github.com/user-attachments/assets/a127c78e-d759-4bb6-8846-1bce75e6c264" />

---

9. **Enter `xuser` as a username for your account and click ‘Continue’.**

<img width="800" height="600" alt="9" src="https://github.com/user-attachments/assets/e76e88d4-9115-43ef-88b0-b0d2f85b60ce" />

---

10. **Enter `projectx` as a password for your new user account.**  
    
<img width="800" height="600" alt="10" src="https://github.com/user-attachments/assets/920787b3-15a1-4abf-8b32-f1e32d933be5" />

---

11. **Select Eastern to configure the clock.**  
*Note that you can change your time zone later*

<img width="800" height="600" alt="11" src="https://github.com/user-attachments/assets/861c2b45-23c5-4af8-a6ed-8900ada503cc" />

---

12. **Choose Guided Partitioning.**

<img width="800" height="600" alt="12" src="https://github.com/user-attachments/assets/6f56307b-2442-475c-b103-cb0b3e319eb8" />

---

13. **Choose Guided-use entire disk as a Partition method.**

<img width="800" height="600" alt="13" src="https://github.com/user-attachments/assets/47aa7c5d-c29e-401a-8bed-3807bfa16963" />

---

14. **Select partition disk and continue.**

<img width="800" height="600" alt="14" src="https://github.com/user-attachments/assets/56709ef6-22c6-4e4d-b563-02ec960a58fb" />

---

15. **Slect All files in one partition (recommended for new users).**

<img width="800" height="600" alt="15" src="https://github.com/user-attachments/assets/cadb72b2-7bc7-4e3a-846a-177606a33173" />

---

16. **Click continue to Finish partitioning and write changes to disk.**

<img width="800" height="600" alt="16" src="https://github.com/user-attachments/assets/20c2aaf2-1571-442e-aba9-b64a2c699e96" />

---

17. **Choose `yes` and continue.**

<img width="800" height="600" alt="17" src="https://github.com/user-attachments/assets/ce4410e5-0cca-4373-b3e2-ce6a24203549" />

---

18. **Choose `No` and continue.**

<img width="800" height="600" alt="18" src="https://github.com/user-attachments/assets/fd1e2ab2-2802-479b-8b17-366764de00c6" />

---

19. **Select `No` to don't use a network mirror.**

<img width="800" height="600" alt="19" src="https://github.com/user-attachments/assets/dda3202b-c436-44b3-9738-94a58c0c7a0c" />

---

20. **No for Participate in the package usage survey.**

<img width="800" height="600" alt="20" src="https://github.com/user-attachments/assets/0ab95487-2631-433d-9656-9294f14d039d" />

---

21. **For Software selection choose `SSH server` and `standard system utilities`.**

<img width="800" height="600" alt="21" src="https://github.com/user-attachments/assets/5978a617-4258-47d0-945f-b02bf0d838f9" />

---

22. **`Yes` for install the GRUB boot loader.**

<img width="800" height="600" alt="22" src="https://github.com/user-attachments/assets/897307af-af40-4f6c-9e61-631f587e034b" />

---

23. **Install the GRUB boot loader to selected drive.**

<img width="800" height="600" alt="23" src="https://github.com/user-attachments/assets/4e8738d6-fd16-4685-8014-2c8ab41fd51c" />

---

24. **Click Continue to finish the installation.**

<img width="800" height="600" alt="24" src="https://github.com/user-attachments/assets/10d34fdb-df1b-4f00-8405-0d4b60a523fa" />

---

> By following these steps, you’ll have Debian 12.12 successfully installed on your system, ready for use whether in a physical machine or virtual environment. Remember to keep backups of important data before major OS installations.

---
