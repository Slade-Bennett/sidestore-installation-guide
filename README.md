<p align="center">
  <img src="assets/banner.png" alt="SideStore Guide: sideload iPhone and iPad apps using a Proxmox VM" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/iOS%20%7C%20iPadOS-15%2B-0d5f66?labelColor=2b3034" alt="For iOS and iPadOS 15 or later">
  <img src="https://img.shields.io/badge/Proxmox%20VE-VM-0d5f66?labelColor=2b3034&logo=proxmox&logoColor=white" alt="Uses a Proxmox VE virtual machine">
  <img src="https://img.shields.io/badge/Ubuntu-24.04%20LTS-0d5f66?labelColor=2b3034&logo=ubuntu&logoColor=white" alt="Uses Ubuntu 24.04 LTS">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Slade-Bennett/sidestore-installation-guide?labelColor=2b3034&color=0d5f66" alt="License"></a>
</p>

[SideStore](https://sidestore.io) installs apps on an iPhone or iPad without a jailbreak. It has to be put on the device from a computer the first time. This guide does that from an Ubuntu VM on Proxmox, using a tool called [iloader](https://github.com/nab138/iloader).

> [!IMPORTANT]
> Apple removed **LocalDevVPN** from the App Store in December 2026. New setups use **WireGuard** instead, as shown in [Step 4](#step-4-set-up-the-vpn). If you still have LocalDevVPN, keep it, because it still works.

**Already have a Linux PC?** Plug your device into it and go straight to [Step 3](#step-3-install-sidestore-with-iloader). iloader also runs on [Windows and macOS](https://docs.sidestore.io/docs/installation/prerequisites).

## Before you start

- An iPhone or iPad with iOS or iPadOS 15 or later, and a passcode set
- A USB cable that carries data, connected to the Proxmox host
- An Apple Account. It doesn't have to be the one used on the device
- Wi-Fi on the device, since mobile data doesn't work for this
- The [Ubuntu 24.04 LTS Desktop](https://releases.ubuntu.com/24.04/) ISO

> [!NOTE]
> A free Apple Account can have three sideloaded apps at a time, and SideStore is one of them. Apps stop opening after 7 days unless you [refresh them](#keeping-your-apps-working).

## Step 1: Create the VM

1. Create a VM with the Ubuntu ISO and these settings:

   | Setting | Value |
   |---|---|
   | **CPU** | 4 cores |
   | **Memory** | 4096 MB |
   | **Disk** | 32 GB |

2. Start the VM and install Ubuntu with the default options. Create your user when asked.

   <img src="images/create_user.png" alt="Creating a user in the Ubuntu installer" width="600">

3. When the installer finishes, click **Restart now**.

   <img src="images/post_install_reboot.png" alt="Restart now in the Ubuntu installer" width="600">

4. In Proxmox, select the VM and open **Hardware**. Select **CD/DVD Drive**, click **Edit** and choose **Do not use any media**. If the VM is waiting for you to remove the installation medium, press Enter in its console.

   <img src="images/remove_install_media.png" alt="Do not use any media in the CD/DVD Drive settings" width="600">

5. Sign in to Ubuntu, open a terminal and install the updates, along with the tools for talking to Apple devices:

   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install -y usbmuxd usbutils
   ```

## Step 2: Pass the device through to the VM

1. Plug your iPhone or iPad into the Proxmox host and unlock it.

2. In Proxmox, select the VM and go to **Hardware > Add > USB Device**.

3. Choose **Use USB Vendor/Device ID**, pick the **Apple Inc.** device and click **Add**.

   <img src="images/add_usb_device.png" alt="Choosing the Apple device in the Add USB Device window" width="600">

4. In the VM, check that the device is there:

   ```bash
   lsusb | grep -i apple
   ```

   If nothing is shown, shut the VM down completely and start it again.

5. If your device asks whether to trust this computer, tap **Trust** and enter your passcode.

## Step 3: Install SideStore with iloader

1. In the VM, download and install iloader:

   ```bash
   wget -O /tmp/iloader.deb https://github.com/nab138/iloader/releases/latest/download/iloader-linux-amd64.deb
   sudo apt install -y /tmp/iloader.deb
   ```

2. Open **iloader** from the Ubuntu app menu. It needs the desktop, so use the Proxmox console instead of SSH.

3. Sign in with your Apple Account.

4. Select your device. If it isn't listed, unlock it and refresh the list.

5. Click **Install SideStore (Stable)** and wait for it to finish.

## Step 4: Set up the VPN

SideStore installs and refreshes apps through a VPN that never leaves your device. It has to be on whenever you install, update or refresh an app.

**If you already have LocalDevVPN,** open it, tap **Connect** and go to [Step 5](#step-5-finish-on-your-device).

**Otherwise, use WireGuard.** On your iPhone or iPad:

1. Install [WireGuard](https://apps.apple.com/app/wireguard/id1441195209) from the App Store.
2. Download SideStore's [WireGuard configuration](https://github.com/SideStore/SideStore/releases/download/0.3.1/SideStore.conf).
3. In WireGuard, tap **+**, choose **Create from file or archive** and select `SideStore.conf`.
4. Allow the VPN configuration and enter your passcode.
5. Turn on the **SideStore** tunnel.

## Step 5: Finish on your device

1. Go to **Settings > General > VPN & Device Management**. Under **Developer App**, tap your Apple Account, then tap **Trust** and **Allow & Restart**. On iOS 17 and earlier, the last button is just **Trust**.

2. Go to **Settings > Privacy & Security**, scroll to the bottom and turn on **Developer Mode**. The device restarts. iOS 15 doesn't have this setting, so skip it there.

3. Make sure Wi-Fi and the VPN from Step 4 are on, then open SideStore. If it asks for access to your local network, allow it.

4. **WireGuard only:** in SideStore, go to **Settings > User Customizations**, turn on **EMProxy (WireGuard) Server** and tap **Restart Now**. Then open SideStore again.

5. Sign in with the same Apple Account you used in iloader.

6. Open **My Apps** and tap the **7 DAYS** counter next to SideStore. This first refresh finishes the setup. If it asks about a signing certificate, tap **Yes** or **Refresh Now**.

SideStore closes when it refreshes itself and is back after a few seconds. You can now shut down the VM, but keep it in case you need to repair the setup later.

## Keeping your apps working

Every app has to be refreshed at least once every 7 days. If SideStore itself expires, you have to install it again from the VM.

### By hand

Turn on the VPN, open SideStore, go to **My Apps** and refresh all apps. A weekly reminder a day or two early leaves some room.

### Automatically, with LocalDevVPN

This shortcut only works with LocalDevVPN, not with WireGuard.

1. On your device, get the [SideStore Refresher](https://browse.shortcuty.app/shortcut/fab3e25d-3588-4ee6-b099-c1a99b74eef1) shortcut.
2. Edit it and replace **Unknown Action** with SideStore's **Refresh All Apps**.
3. In the Shortcuts app, open **Automation**, add a new one and choose **Time of Day**. Pick a time when you don't use the device.
4. Select **Run Immediately** and choose the SideStore Refresher shortcut.

Check the counters in **My Apps** after a day or two to make sure it runs.

## Troubleshooting

<details>
<summary><b>The device doesn't show up in the VM or in iloader</b></summary>

<br>

- Make sure the cable carries data and isn't only for charging.
- Unlock the device and tap **Trust** if it asks.
- Run `lsusb` in the VM. If no Apple device is listed, repeat [Step 2](#step-2-pass-the-device-through-to-the-vm).
- If `lsusb` shows it but iloader doesn't, run these in a second terminal and leave it open:

  ```bash
  sudo systemctl stop usbmuxd
  sudo usbmuxd -v -f
  ```

</details>

<details>
<summary><b>SideStore says there is no Wi-Fi or VPN</b></summary>

<br>

- Connect to Wi-Fi and turn the VPN on.
- With WireGuard, make sure **EMProxy (WireGuard) Server** is on in SideStore's settings.
- Turn off DNS-based ad blockers.
- If none of that helps, replace the pairing file as described below.

</details>

<details>
<summary><b>The pairing file is invalid, or SideStore can't determine the UDID</b></summary>

<br>

The pairing file is what lets SideStore talk to your device. It can stop working after an iOS update or a reset, and sometimes for no clear reason.

1. In SideStore's settings, tap **Reset Pairing File**.
2. Connect the device to the VM, open iloader and click **Delete Stored Pairing**.
3. Refresh the device list and pair the device again.
4. Click **Manage Pairing File**, then **Place** next to SideStore.
5. Open SideStore.

</details>

<details>
<summary><b>Apps no longer open</b></summary>

<br>

Their 7 days have run out. If SideStore still opens, turn on the VPN and refresh them. If it doesn't, install SideStore again over the old one with [iloader](#step-3-install-sidestore-with-iloader), using the same Apple Account. Don't delete the apps first, or you lose their data.

</details>

<details>
<summary><b>Installing SideStore is prohibited</b></summary>

<br>

App installs are probably turned off in Screen Time. Go to **Settings > Screen Time > Content & Privacy Restrictions > iTunes & App Store Purchases > Installing Apps** and choose **Allow**.

</details>

For anything else, see SideStore's [common issues](https://docs.sidestore.io/docs/troubleshooting/common-issues) and [error codes](https://docs.sidestore.io/docs/troubleshooting/error-codes).

## License

[MIT](LICENSE). This is an independent guide and is not affiliated with SideStore, iloader or Apple.
