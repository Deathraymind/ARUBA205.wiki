# Aruba IAP-205 Conversion to Standalone Mode Documentation

If you have an Aruba IAP-205 and want to convert it to standalone mode using the web GUI, this documentation outlines the steps and resources to help you achieve that. Please note that GUI conversion to standalone mode was introduced in version 6.5.x.x of Aruba InstantOS.

## Conversion Steps:

### Step 1: Upgrade Firmware

Before converting your Aruba IAP-205 to standalone mode, ensure you have the appropriate firmware version. As of the last release for IAP-205s, you can use "ArubaInstant_Taurus_6.5.4.18_77207." 

Download the firmware from the following link: [Aruba Instant Firmware Download](http://www.arubalab.work/Instant/6.5.4.18/)
Or directly from this repository

### Step 2: Access the Web GUI

1. Connect your computer to the Aruba IAP-205 using an Ethernet cable.
2. Open a web browser and enter the IP address of your IAP-205 to access the web GUI. The default IP might be something like `https://192.168.1.1`.
3. Log in with your credentials. The default username and password are often "admin" for both.

### Step 3: Conversion to Standalone Mode

1. Once logged in, navigate to the "Maintenance" menu in the web GUI.
2. Look for an option related to converting to standalone mode. It may be labeled "Convert" or similar.
3. Choose the "Standalone" option to initiate the conversion process.

### Step 4: Verify Functionality

After selecting "Standalone," wait for the conversion process to complete. It may take some time. Ensure that your IAP-205 successfully transitions to standalone mode.

### Step 5: Post-Conversion Check

To verify that the conversion has been successful, ensure that your standalone IAP-205 functions properly on your network. It should work without any conflicts with newer OS/hardware IAP devices.

## Additional Resources:

Here are some helpful links and resources for more information and troubleshooting:

1. [Aruba IAP-205 Reddit Discussion](https://www.reddit.com/r/ArubaNetworks/comments/c541pi/aruba_iap_205/)

2. [Aruba Networks Official Documentation on AP Console Settings](https://www.arubanetworks.com/techdocs/ArubaOS_64_Web_Help/Content/ArubaFrameStyles/AP_Config/AP_Console_Settings.htm)

## CLI Conversion (Optional):

If you prefer using the command-line interface (CLI) for the conversion, you can use the following commands:

```shell
upgrade os 0 172.16.1.13:/ArubaInstant_Taurus_6.5.4.25_86114
```

This command initiates the upgrade process. Wait for it to complete.

After a successful upgrade, reboot your IAP-205:

```shell
pboot> upgrade os 0 172.16.1.13:/ArubaInstant_Taurus_6.5.4.25_86114
```

Wait for the device to boot, which may take some time.

## Conclusion:

By following these steps and using the provided resources, you should be able to convert your Aruba IAP-205 to standalone mode successfully. If you encounter any issues, consult the Aruba Networks documentation or seek help from the Aruba Networks community.