This document will guide you through how to setup and configure a Link using the new configuration wizard. Don't hesitate to reach out if you run into any problems or need additional help getting setup. We are trying to make the process as easy and seamless as possible, but it can still be technically quite demanding at time to get setup correctly.

# Setting up a new Link using the Wizard

The new link configuration wizard will guide you through all of these steps. This documentation will provide some additional details and tips should you get stuck anywhere.

## Create Link
To create a new Link using the wizard, go to your [link dashboard](https://vpn.esplink.app/dashboard/links) and click "Add Link". You will get prompted to enter a label for you Link. This label is for you to be able to identify your Link later. 

The wizard will open and guide you through the next steps.

## Generate keypair

To encrypt network communication between your ESPHome microcontroller and your Home Assistance instance you will need to setup an encryption keypair. ESPLink allows you to do this easily and securely in your browser. Simply click the "Generate keypair" button to generate a public and private keypair.

Once you click "Continue" ESPLink will automatically configure your Link to use the generated public key.

You will need the private key to correctly configure your ESPHome node. The wizard will guide you through this process in the next step.

### Common Questions

#### How does ESPLink ensure the key generation process is secure?
ESPLink uses the browsers crypto primitives and the Wireguard JavaScript reference implementation to generate the public private keypair in your browser. From there the private key never gets transmitted or stored in non-ephemeral memory.

#### Can I use my own public private keypair?
Yes, you can generate your own public and private keypair and use those instead. Configure your ESPHome node to use your own private key and provide the public key to ESPLink through the web interface. To do that, find the Link on you [Link dashboard](https://vpn.esplink.app) and click the little pencil icon to edit the Link. Copy your public key into the "Public Key" field and hit save.

#### I am getting an error that no private key was found. What should I do?
ESPLink never stores your private key. If you close the wizard after generating a keypair, the private key will not be retained by ESPLink. If you haven't previously completed the "Copy Private Key" step yet, you will have to generate a new keypair. Click the "Regenerate Keypair" button on the "Generate Keypair" step to do so.

If you have previously completed the "Copy Private Key" step and copied your private key to your ESPHome dashboard, then you can simply skip ahead to the "Configure ESPHome" step by clicking on that step. The "Copy Private Key" step will remain incomplete, but that is ok.

#### My private key was compromised! Can I replace my keypair?
Yes, simply go to the "Generate Keypair" step and click the "Regenerate Keypair" button. Be sure to fully complete the wizard again. Most of the steps will have to be re-completed to fully adopt a new keypair.

#### Where can I inspect the generated keypair?
The wizard will guide you through and provide to you the public and private keys in the steps you will need them. You can however reveal both the public and private keys by clicking on "Show keys" on the "Generate Keypair" step.

## Copy private key

Copy the private key secret YAML into your ESPHome dashboards secrets file. You can easily copy the secret YAML by hovering over the text box and clicking the little copy icon that shows in the top right corner. The wizard provides a little visual video aid to help you find your secrets file on your ESPHome dashboard.


### Common Questions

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

1. Set the device specific Wireguard parameters (i.e. the device address and private key)
2. Pull in the ESPLink namespace specific configuration package

You can inspect the code of the package on [Github](https://github.com/esplink-app/esphome-config/). The specific configuration used depends on your ESPLink namespace. During the prerelease alpha, this is the 'test' namespace and the test.yaml configuration file. In essence it configures the ESPHome Wireguard client to connect to the ESPLink Wireguard backend.

#### What is Wireguard? How does it relate to ESPLink?
Wireguard is a state of the art and fully encrypted VPN technology. It forms the backbone of the service ESPLink provides and enables ESPHome devices to securely and safely connect to the ESPLink backend.

## Install ESPHome firmware
In this step we will build and install the updated firmware configuration to the ESPHome device. ESPHome will do most of the heavy lifting here for us. Simply select "Install" from your devices three-dot menu and choose to install the firmware wirelessly.

### Common Questions
#### The install console dialog opens, but nothing happens. What should I do?
Be patient. The wizard shows a video of the process but significantly speeds up some of steps. If your ESPHome dashboard runs on a single board computer, like a Raspberry Pi it may take several minutes to build and upload the new firmware image.

#### How can I update my configuration after I remotely deployed my linked ESPHome device?
Currently ESPLink does not officially support remotely updating your ESPHome device. You will need to connect your ESPHome device locally to your ESPHome dashboard again to make any changes to the configuration. If this is something you are interested in for the future, please let us know.

## Verify ESPHome connection

## Configure Home Assistant

## Copy encryption key

## Verify Home Assistant connection

