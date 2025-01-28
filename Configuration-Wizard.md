This document will guide you through how to setup and configure a Link using the new configuration wizard. Don't hesitate to [reach out](#need-more-help) if you run into any problems or need additional help getting setup. We are trying to make the process as easy and seamless as possible, but it can still be technically quite demanding at time to get setup correctly.

# Configuring a Link using the Wizard

The configuration wizard will guide you through all required configuration steps. This documentation will provide some additional details and tips should you get stuck anywhere.

## Create Link
To create a new Link using the wizard, go to your [link dashboard](https://vpn.esplink.app/dashboard/links) and click "Add Link". You will get prompted to enter a label for you Link. This label is for you to be able to identify your Link later. 

The wizard will open and guide you through the next steps.

## Configure existing Link

You can a start the wizard to configure or reconfigure an existing Link. Find the Link you would like to configure on your [link dashboard](https://vpn.esplink.app/dashboard/links) and click the little wand icon to start the wizard.

## Generate keypair

To encrypt network communication between your ESPHome microcontroller and your Home Assistance instance you will need to setup an encryption keypair. ESPLink allows you to do this easily and securely in your browser. Simply click the "Generate keypair" button to generate a public and private keypair.

Once you click "Continue" ESPLink will automatically configure your Link to use the generated public key.

You will need the private key to correctly configure your ESPHome node. The wizard will guide you through this process in the next step.

### Common Questions

#### How does ESPLink ensure the key generation process is secure?
ESPLink uses the browsers crypto primitives and the Wireguard JavaScript reference implementation to generate the public private keypair in your browser. From there the private key never gets transmitted or stored in non-ephemeral memory.

#### Can I use my own public private keypair?
Yes, you can generate your own public and private keypair and use those instead. Configure your ESPHome node to use your own private key and provide the public key to ESPLink through the web interface. To do that, find the Link on you [Link dashboard](https://vpn.esplink.app) and click the little pencil icon to edit the Link. Copy your public key into the "Public Key" field and hit save.

If you have previously completed the "Copy Private Key" step and copied your private key to your ESPHome dashboard, then you can simply skip ahead to the "Configure ESPHome" step by clicking on that step. The "Copy Private Key" step will remain incomplete, but that is ok.

#### My private key was compromised! Can I replace my keypair?
Yes, simply go to the "Generate Keypair" step and click the "Regenerate Keypair" button. Be sure to fully complete the wizard again. Most of the steps will have to be re-completed to fully adopt a new keypair.

#### Where can I inspect the generated keypair?
The wizard will guide you through and provide to you the public and private keys in the steps you will need them. You can however reveal both the public and private keys by clicking on "Show keys" on the "Generate Keypair" step.

## Copy private key

Copy the private key secret YAML into your ESPHome dashboards secrets file. You can easily copy the secret YAML by hovering over the text box and clicking the little copy icon that shows in the top right corner. The wizard provides a little visual video aid to help you find your secrets file on your ESPHome dashboard.

### Common Questions

#### I am getting an error that no private key was found. What should I do?
ESPLink never stores your private key. If you close the wizard after generating a keypair, the private key will not be retained by ESPLink. If you haven't previously completed the "Copy Private Key" step yet, you will have to generate a new keypair. Click the "Regenerate Keypair" button on the "Generate Keypair" step to do so.

#### Where can I find my ESPHome dashboard?
You can learn more about how to install ESPHome and how to open your ESPHome dashboard on the [ESPHome website](https://esphome.io/guides/getting_started_hassio).

#### How can I add multiple private key secrets to my secrets YAML without collisions?
The private key secret uses a stable human readable identifier based on ESPLink's internal link ID. Each of your Links will have it's own unique private key identifier that will remain stable for that Link even when it's label, configuration or keypair changes.

## Update ESPHome configuration
In this step you will update your ESPHome node's configuration to connect to the ESPLink backend. Simply copy the configuration snippet from the text box into your node's configuration. You can easily copy the configuration by hovering over the text box and clicking the little copy icon in the top right corner. It is best to copy it to the very top of the configuration. 

If you do not yet have an ESPHome device setup, you will need to do this first. You can learn how to configure your first ESPHome device on the [ESPHome website](https://esphome.io/guides/getting_started_hassio).

### Common Questions

#### Where can I learn more about these configuration changes?
The provided configuration does primarily two things:

1. Set the device specific Wireguard and Home Assistant API parameters (i.e. the device address and private keys)
2. Pull in the ESPLink namespace specific configuration package

You can inspect the code of the package on [Github](https://github.com/esplink-app/esphome-config/). The specific configuration used depends on your ESPLink namespace. During the prerelease alpha, this is the 'test' namespace and the test.yaml configuration file. In essence it configures the ESPHome Wireguard client to connect to the ESPLink Wireguard backend and sets the Home Assistant API encryption key.

#### What is Wireguard? How does it relate to ESPLink?
Wireguard is a state of the art encrypted VPN technology. It forms the backbone of the service ESPLink provides and enables ESPHome devices to securely and safely connect to the ESPLink backend.

## Install ESPHome firmware
In this step we will build and install the updated firmware configuration to the ESPHome device. ESPHome will do most of the heavy lifting here for us. Simply select "Install" from your devices three-dot menu and choose to install the firmware wirelessly.

### Common Questions
#### The install console dialog opens, but nothing happens. What should I do?
Be patient. The wizard shows a video of the process but significantly speeds up some of steps. If your ESPHome dashboard runs on a single board computer, like a Raspberry Pi it may take several minutes to build and upload the new firmware image.

#### How can I update my configuration after I remotely deployed my linked ESPHome device?
Currently ESPLink does not officially support remotely updating your ESPHome device. You will need to connect your ESPHome device locally to your ESPHome dashboard again to make any changes to the configuration. If this is something you are interested in for the future, please let us know.

#### I am getting a "duplicate key" error building and installing the new firmware. What should I do?
You may get a duplicate key error while building the firmware if any of the keys defined in the ESPLink configuration package are also defined in your personal device configuration. Please make sure to remove the `api:`, `time:` and `wireguard:` keys (and subkeys) from your device configuration. They are defined and provided by the ESPLink configuration package.

## Verify ESPHome connection

During this step ESPLink will verify the connection between your ESPHome device and the ESPLink backend. In technical terms the ESPLink backend will wait to receive a Wireguard handshake from the Wireguard client on your ESPHome device. This handshake is sent at least once every three minutes. This means that it can take up to three minutes (and in some rare cases even longer) to verify your connection. Please be patient during this step.

### Common Questions

#### Verifying the ESPHome connection is taking much longer than expected. What should I do?

Verifying the ESPHome connection can take up to three minutes and in some rare cases even longer. Please be patient. If the connection could not be verified after at least 6 minutes, the ESPHome device may not have been configured and flashed correctly, isn't connected to the internet or not turned on. 

Make sure that... 
- You have correctly copied your ESPLink secret into the ESPHome secrets file (see [Copy Private Key](#copy-private-key)). If you have regenerated or otherwise changed the encryption keys, please make sure to replace the old secret value with the new secret value on your ESPHome dashboard.
- You have correctly configured your ESPHome device with the ESPLink configuration (see [Update ESPHome Configuration](#update-esphome-configuration)). 
- You have correctly flashed your ESPHome device with the updated firmware (see [Install ESPHome firmware](#install-esphome-firmware)). If you have regenerated or otherwise changed the encryption keys, please make sure to rebuild and reinstall the ESPHome firmware.
- The ESPHome device is powered on
- The ESPHome device is connected to Wifi and the internet

## Configure Home Assistant

During this step we will connect your Home Assistant to your ESPHome device via the ESPLink backend. Open your Home Assistant dashboard, click on Settings -> Devices and Services -> Add Integration. Search for and select ESPHome. In the following prompt copy and paste the Host and Port information from the configuration wizard. You can simply click the values on the wizard to copy them.

Do *NOT* use the auto-discovery flow to add your device to Home Assistant. The auto-discovery flow will add your device via the local network instead of via ESPLink and connecting to it will be impossible once you deploy it remotely.

If you have My Home Assistant setup, you can also click the "Add Integration to My Home Assistant" button on the setup wizard instead of manually opening the Add Integration flow on your Home Assistant dashboard.

### Common Questions

#### My device is already added to Home Assistant. Can I just update the configuration?
Sadly this is currently not supported by the ESPHome integration. You will need to delete and readd the ESPHome device for it to connect via ESPLink.

## Copy encryption key
If Home Assistant was able to establish a connection to your ESPHome device it will now prompt you for the encryption key. You can retrieve the encryption key by going back to your ESPHome dashboard, clicking the three-dot menu on your ESPHome device and selecting "Show API Key". Copy the key and paste it into the Home Assistant dialog. Once you confirm the dialog Home Assistant should have successfully added your ESPHome device.

## Verify Home Assistant connection
During this step ESPLink will verify your Home Assistant connection. This should not take very long. Once your connection was verified your Link is fully setup and operational. Time to deploy your ESPHome device remotely!

### Common Questions

#### The ESPHome device appears to be connected in Home Assistant, but the Home Assistant connection verification in ESPLink fails. What should I do?
This can happen if you add the ESPHome device via the auto-discovery flow or if Home Assistant auto-discovers and reconfigures your ESPHome device later. Home Assistant will automatically reconfigure devices it "sees" on the local network with the local connectivity information. There is currently no way to disable this behavior selectively from within Home Assistant.

The easiest way to resolve this issue is to remove the ESPHome device from Home Assistant and readd the ESPHome device to your Home Assistant using the ESPLink Host and Port (see [Configure Home Assistant](#configure-home-assistant)).

Avoid connecting your ESPHome device to the same network as Home Assistant to prevent Home Assistant from auto-discovering and reconfiguring the device.

If for some reason you require your ESPHome device to be permanently or occasionally connected to the same network as your Home Assistant, you can also disable the MDNS service on your ESPHome device. Add the following YAML to your device configuration to achieve that:

```
mdns: 
  disabled: True
```

Don't forget to rebuild and flash your ESPHome device after making this change.

Disabling MDNS will prevent Home Assistant from auto-discovering and reconfiguring your device in most circumstances. It will however also prevent the ESPHome dashboard from discovering your device. As a result your ESPHome device will always show as "Offline" on your ESPHome dashboard. To continue to be able to configure and flash your ESPHome device using the ESPHome dashboard, you will need to set use_address to the devices local IP address. See the [official ESPHome documentation for details](https://esphome.io/components/esphome.html#changing-esphome-node-name).

There are other ways for Home Assistant to auto-discover your ESPHome device, in particular if you have your network router integrated into Home Assistant, but this will take care of the most common way for Home Assistant to auto-discover your device.

#### My ESPHome device is deployed remotely and shows connected to the ESPLink backend, but the Home Assistant connection fails. What should I do?
You may have not correctly configured your ESPHome device in Home Assistant or Home Assistant has auto-discovered your device and reconfigured it using a local address before you have deployed it remotely (also see [The ESPHome device appears to be connected in Home Assistant, but the Home Assistant connection verification in ESPLink fails. What should I do?](#the-esphome-device-appears-to-be-connected-in-home-assistant-but-the-home-assistant-connection-verification-in-esplink-fails-what-should-i-do)).

To resolve this issue remove the ESPHome device from your Home Assistant and follow the wizard steps from [Configure Home Assistant](#configure-home-assistant) again.

# Need more help?

Please feel free to reach out to us for additional help at any time. You can find our contact information on your [ESPLink dashboard homepage](https://vpn.esplink.app/dashboard/).