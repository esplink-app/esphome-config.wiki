# Setting up your first Link

This document will guide you through setting up your first Link using ESPLink. Don't hesitate to reach out should you run into any problems. You can find our contact information on your dashboard homepage. 

We are currently in closed alpha and will grant access to the service on an incremental basis. Your best chance to at getting an account is to sign up for the waitlist at https://vpn.esplink.app or get an invite link from an existing user.

Setting up your first Link is a three step process:

1. Add a Link in the ESPLink web interface
2. Configure your ESPHome node to connect to ESPLink
3. Configure your Home Assistant to connect to your ESPHome node via ESPLink

ESPLink is under heavy development and changing quickly. We are trying to keep this guide up to date, but minor details might be slightly different.

You can also find this step by step guide [as a video on YouTube](https://youtu.be/WrCF9Gdstuc).

## Adding a Link

- Add a new Link at https://vpn.esplink.app/dashboard/links by clicking the "Add Link" button in the top right corner.
- Choose a label. It can be anything. This is just for you to identify your Link later again. E.g. "My first Link".
- Click your new Link's "Edit" button in the top right corner of the Links card<br><br>
  <img width="618" alt="link-edit" src="https://github.com/esplink-app/esphome-config/assets/158797/2237eab0-6538-49ec-93b0-bc7782ffbe59">
- If you have your own Private and Public keys, then paste your public key here. Otherwise click the "Generate Keypair" button to generate a Public/Private keypair in your browser. <br><br>
  <img width="390" alt="link-generate-keypair" src="https://github.com/esplink-app/esphome-config/assets/158797/d36959f4-19ed-4f88-b228-bf4a2b6924ac">
- The "Generate Keypair" dialog will open with a newly generated private and public keypair. 
- Copy the private key YAML for later use.

  *NOTE: The private key is generated in your browser and are never transmitted, shared or stored.*

  **IMPORTANT: If you close this dialog without copying it, it will be lost forever and you will have to generate a new keypair.**
- Now click "Adopt Public Key". <br><br>
![Screenshot 2024-05-29 144233](https://github.com/esplink-app/esphome-config/assets/158797/7c8f033a-7a14-4fa7-92f5-edaf6c15f515)

- Save your Link with the new public key.

## ESPHome Configuration

- Paste the private key YAML into your ESPHome secrets file. You can find it in the top right corner of your ESPHome dashboard.<br><br>
<img width="567" alt="esphome-secrets" src="https://github.com/esplink-app/esphome-config/assets/158797/caf8ee7d-d0c6-4b2a-95be-f372795f8082"><br><br>

- Go back to the ESPLink [Links overview](https:///vpn.esplink.app/dashboard/links/) and find the Link you just created
- Click the little "ESPHome Config" button in the top right corner, next to the Edit button
![Screenshot 2024-05-29 143954](https://github.com/esplink-app/esphome-config/assets/158797/341de4e7-86e0-4e51-99b7-0defbafcddbe)
- From the ESPHome Configuration dialog copy the YAML and paste it into the config file of your ESPHome node on the ESPHome dashboard.
![image](https://github.com/esplink-app/esphome-config/assets/158797/c3639ba2-6eca-4254-87b5-79eb97b60f05)
- Install your ESPHome configuration onto your node

## Connecting Home Assistant

- If you had previously added your ESPHome node to your Home Assistant, remove it first.
- Re-add the ESPHome node [via this link](https://my.home-assistant.io/redirect/config_flow_start/?domain=esphome). 

  **IMPORTANT: _Do not_ use the automatic device discovery**
- Enter your Link's Host and Port values. You can find them on the [Link card](https://vpn.esplink.app/dashboard/links/).

  <img width="619" alt="link-host-port" src="https://github.com/esplink-app/esphome-config/assets/158797/462ae5e2-54f7-4a5b-ad45-935345959a18">

- You will get prompted to input the API encryption key. 
- Paste your private key here again. If you have followed the ESPHome configuration steps above, you will be able to get it from your ESPHome secrets file.

Your Home Assistant will now connect to your ESPHome node tunneled via ESPLink. This will allow your Home Assistant to connect to your ESPHome node even when it is no longer connected to your local network. All your ESPHome node needs is an internet connection. Your Home Assistant will automatically re-connect via ESPLink.

**IMPORTANT: It is important that you _do not reboot_ your ESPHome node after you have added it to Home Assistant. Whenever your ESPHome node reconnects to your local network, Home Assistant will update your nodes network address, causing Home Assistant to connect locally instead of via ESPLink. If you run into problems connecting to your ESPHome node after you have deployed it remotely, try deleting and re-adding the node in Home Assistant, using the ESPLink host and port as described above.**