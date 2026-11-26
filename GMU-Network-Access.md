# 🔐 GMU Network Access (VPN and eduroam)

## VPN for Lab Servers

You will need VPN and Computing access to log into lab [servers](Servers) remotely. Send an email to [cechelp@gmu.edu](mailto:cechelp@gmu.edu) and also CC the PI.

> **Subject**: VPN and Computing Access (Mesa AD Groups)
>
> Dear CECHelp,
>
> I am writing to request that my NetID (**your_user_name**) be added to the Active Directory groups listed below.
>
> Groups requested for addition:
> - `CN=VS-GRA,OU=HelpDeskManagement,OU=VolgenauSchool...`
> - `CN=VS-SR-VPN,OU=HelpDeskManagement,OU=VolgenauSchool...`
>
> I have copied my advisor/supervisor, Professor Thanhvu Nguyen, on this email should you require confirmation that this access is necessary.
>
> Thank you for your time and assistance with this.

## Connecting to GMU VPN (VPN1)

This sets up a VPN connection to GMU on Linux using NetworkManager and OpenConnect (GMU's VPN uses the Cisco AnyConnect protocol). This is my `VPN1` setup.

**Linux Setup:**

1. Install the OpenConnect plugin for NetworkManager. Log out and back in (or restart NetworkManager) afterward.
   - Debian/Ubuntu: `sudo apt install network-manager-openconnect network-manager-openconnect-gnome`
   - Fedora: `sudo dnf install NetworkManager-openconnect NetworkManager-openconnect-gnome`
1. Go to Settings → Network → VPN, click `+`, and choose **Multi-protocol VPN client (openconnect)**.
1. Configure the following settings:
   - Name: `VPN1` (any name works)
   - VPN Protocol: `Cisco AnyConnect or openconnect`
   - Gateway: `vpn.gmu.edu`
   - Leave the rest (CA certificate, proxy, certificates, etc.) as default
   - IPv4 and IPv6: leave as `Automatic` (defaults)
1. Click **Add** to save.

**Connecting:**

1. Turn on the `VPN1` connection in the network menu.
1. Enter your George Mason NetID and Patriot Password when prompted, and click **Login**.
1. After hitting Login/Connect, open the **Duo** app on your phone. It will ask you to authenticate; accept the request and the VPN should connect.

## Connecting to Wifi `eduroam`

See the [ITS eduroam documentation](https://its.gmu.edu/knowledge-base/eduroam/).

**Linux Setup:**

1. Select `eduroam` from the list of available wireless networks.
1. Configure the following settings:
   - Wi-Fi security: `WPA & WPA2 Enterprise`
   - Authentication: `Protected EAP (PEAP)`
   - Anonymous identity: leave blank
   - Domain: `gmu.edu`
   - Check `No CA certificate is required`
   - PEAP version: `Automatic`
   - Inner Authentication: `MSCHAPv2`
   - Username: Your full George Mason email (e.g., `netid@gmu.edu`)
   - Password: Your Patriot Password
1. Click `Connect` to establish the connection.
