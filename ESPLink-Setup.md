# Setting up your first Link

This document will guide you through setting up your first Link using ESPLink. Don't hesitate to reach out should you run into any problems. You can find contact information on your dashboard homepage. If you do not yet have an ESPLink account, feel free to sign up for one at https://vpn.esplink.app
We are currently in closed alpha and will grant access to the service on an incremental basis. Your best chance to get an account is to sign up for the waitlist or get an invite link from an existing user.

## Adding a Link

- Add a new Link at https://vpn.esplink.app/dashboard/links by clicking the "Add Link" button.
- Choose a label. It can be anything. This is just for you to identify your Link later again. E.g. "My first Link".

## Configuring your Link
- Click your new Link's "Edit" button on the Links overview <br><br>
  <img width="618" alt="link-edit" src="https://github.com/esplink-app/esphome-config/assets/158797/2237eab0-6538-49ec-93b0-bc7782ffbe59">
- If you want to bring your own Private and Public keys then feel free to paste your public key here. Otherwise click the "Generate Keypair" button to generate a Public/Private keypair in your browser. <br><br>
  <img width="390" alt="link-generate-keypair" src="https://github.com/esplink-app/esphome-config/assets/158797/d36959f4-19ed-4f88-b228-bf4a2b6924ac">
- The "Generate Keypair" dialog will open with a newly generated private and public keypair. You can click "Adopt Public Key" to adopt the public key into the previous dialog. Before you do though, make sure to copy the private key. There's no way for you to retrieve the private key later again. <br><br>
  <img width="550" alt="generate-keypair-dialog" src="https://github.com/esplink-app/esphome-config/assets/158797/cf2c5a12-19ad-4b3f-86cf-9d209b1361e4">
- Save the newly generated public key to your Link profile.

## ESPHome Configuration

Paste your private key to your ESPHome secrets yaml. You can find it in the top right corner of you ESPHome dashboard.<br><br>
<img width="567" alt="esphome-secrets" src="https://github.com/esplink-app/esphome-config/assets/158797/caf8ee7d-d0c6-4b2a-95be-f372795f8082"><br><br>
  The format is `secret_name: <secret-content>`. For example `esplink_microvpn_privatekey: CKfXslJTfJzszrTq1Nme31o21qOfXbyhTJ8cqYB2Yns=`.

Now copy the following snippet to your microcontroller's configuratoion yaml file:

```config.yaml
# Set private key and allowed IP address
substitutions:
  esplink_microvpn_privatekey: !secret esplink_microvpn_privatekey
  esplink_microvpn_address: <allowed-ip-address>

# Pull in ESPLink configuration
packages:
  esplink: github://esplink-app/esphome-config/dev.yaml@main
```

Replace `esplink_microvpn_privatekey` with the name you used when pasting your private key in the secrets.yaml and to replace `<allow-ip-address>` with the "Allowed Address" from your [ESPLink dashboard](https://vpn.esplink.app/dashboard/links). <br><br>
<img width="608" alt="link-allowed-address" src="https://github.com/esplink-app/esphome-config/assets/158797/949c0079-ddb8-4105-9005-c85d297f862b" style="margin:5rem">

Build and deploy your ESPHome configuration

## Connecting Home Assistant
The last step is to add your ESPHome device to Home Assistant using it's ESPLink connection. If you had added the ESPHome device to Home Assistant before, please make sure to remove the previous instance first. Add a new ESPHome instance [via this link](https://my.home-assistant.io/redirect/config_flow_start/?domain=esphome). 

Use the Host and Port settings from your ESPLink dashboard.

<img width="619" alt="link-host-port" src="https://github.com/esplink-app/esphome-config/assets/158797/462ae5e2-54f7-4a5b-ad45-935345959a18">

You will get prompted to input the API encryption key. By default, the ESPLink configuration reuses your private key for the API. So simply copy and paste it here, too.

Your Home Assistant will now connect to your ESPHome device via ESPLink and will continue to be able to do so for as long as both your Home Assistant and your ESPHome device have an internet connection. Even if they are not on the same network or even on opposite sides of the world.