In order to get your iCamera2's prepped and ready to go as quickly as possible, with the lease amount of frustration, I've put together this dependency primer that will walk you through the steps necessary to accomplish this.

> **Caution: Please note that when setting your iCam2's up through Homebridge you will lose the ability for CVR through Xfinity Home and you will not be able to access your cameras through the Xfinity Home touchscreen or mobile app. All access will be through Apple HomeKit.**

## Factory reset your camera

The iCam2's reset button is on the back of the camera body - the little rubber button. Note that it's most helpful to perform the following steps with the original Y-splitter (one side goes to power, the other side goes to an RJ-45 jack for Ethernet). To reset the camera:

1. Unplug the power from the camera
2. Connect the camera to your network with an Ethernet cable and leave the power disconnected for now.
3. While holding the reset button, reconnect power to the camera.
4. Continue holding the reset button for an additional 10 seconds after the power light comes on.
   
   Note: if the camera doesn't connect to the network (the second/middle light on the front of the camera will illuminate), another power cycle may be needed.
5. Connect to your camera in your browser, using the camera's IP address.
6. Click on "Administration". The default username is administrator. There is no password.

   Note: you will need to log in quickly, or ensure that the camera cannot connect to the Internet. Some cameras will "phone home" and reconfigure themselves with the vendor's username & password.

During step 5 above, I found that the UI didn't load for me. If this happens to you, no worries -- just visit your camera in your browser using this format: `http://[CAMERA_IP]/adm/get_group.cgi`. This will show you the raw format data rather than in a GUI.

## Setting Additional Parameters

### Setting up wireless connectivity

To ensure that your cameras can operate on your wireless network, you'll need to configure it to use your SSID (`wlan_essid`) and password (`wpa_ascii`).

1. In your browser's address bar, paste `http://[CAMERA_IP]/adm/set_group.cgi?group=WIRELESS&wlan_essid=[YOUR_NETWORK_NAME]`. Substitute your camera's actual IP address for `[CAMERA_IP]` and your wireless network name for `[YOUR_NETWORK_NAME]`. If your network name contains spaces, you can try using `%20` between each word to represent spaces.

2. Visit `http://[CAMERA_IP]/adm/get_group.cgi?group=WIRELESS` and verify that the `wlan_essid` parameter has a value equal to your wireless network name.

3. In your browser's address bar, paste `http://[CAMERA_IP]/adm/set_group.cgi?group=WIRELESS&wpa_ascii=[YOUR_NETWORK_PASSWD]`, again  substituting your camera's actual IP address for `[CAMERA_IP]` and your wireless network's password for `[YOUR_NETWORK_PASSWD]`.

4. If you visit `http://[CAMERA_IP]/adm/get_group.cgi?group=WIRELESS` again, you'll notice that the `wpa_ascii` parameter doesn't contain a value. This is normal.

5. At this time, it should be safe to disconnect the Ethernet cable and power cycle your camera. Allow the device to boot back up, and wait for the center light to illuminate, representing that it has network connectivity. To test the video feed, you can use any application that supports RTSP streams (like [VLC](https://www.videolan.org/vlc/)). In most cases, a standard browser will not resolve `rtsp://` URLs.

Once you've verified that the feed is working, [you're ready to start integrating the camera into Homebridge](https://github.com/jaxonashton/Homebridge-Sercomm-iCamera2#getting-started).