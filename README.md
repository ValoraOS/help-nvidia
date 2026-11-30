## Post-Install & Hardware Notes

### NVIDIA Graphics Drivers (Recommended for Gaming & Laptops)
ValoraOS boots out of the box using open-source graphics drivers (`nouveau`). While this works great for general desktop use and web browsing, NVIDIA users, especially on laptops or gaming PCs should install the official NVIDIA drivers after installing ValoraOS to disk for full 3D performance, external monitor support, and optimal battery life.

1. Connect to the internet and open **Konsole** (terminal).
2. Run the following command to automatically detect and install the recommended driver for your GPU:
   ```bash
   sudo apt update && sudo ubuntu-drivers install
   ```
3. Restart your computer to load the new driver:
   ```bash
   sudo reboot
   ```

> **Note for Secure Boot Users:** If Secure Boot is enabled in your BIOS/UEFI, the installer will ask you to create a temporary one-time password. When your PC reboots, a blue **MOK Management** screen will appear—select **Enroll MOK** -> **Continue** -> **Yes**, enter that password, and reboot. *(If you skip this step, the driver will not load and you may boot to a black screen.)*

---

### Troubleshooting Installation

* **Installer doesn't see your internal hard drive (Intel Laptops):**
  Many modern Intel laptops ship with the storage controller set to **RAID** or **Intel VMD (RST)** instead of **AHCI**. Reboot into your BIOS/UEFI settings, switch the SATA/Storage mode to **AHCI**, save, and boot the ValoraOS installer again.
* **Dual-Booting with Windows:**
  If you are installing ValoraOS alongside Windows, shrink your Windows partition using **Windows Disk Management** first rather than resizing it inside the installer, especially if BitLocker device encryption is enabled.
* **Black Screen on Boot (New GPUs):**
  If your screen goes black when booting the live USB, restart and select **`ValoraOS (safe graphics)`** from the boot menu. Once installed to disk, follow the NVIDIA driver steps above.
