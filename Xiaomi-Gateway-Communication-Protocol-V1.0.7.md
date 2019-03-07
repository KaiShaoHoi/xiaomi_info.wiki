Xiaomi Gateway Communication Protocol V1.0.7
1. Gateway device discovery (device discovery is not encrypted)
    The device discovery is used to discover the gateway on the LAN and use multicast (ip: 224.0.0.50, peer_port: 4321).
    All gateways respond to the Whois command and reply to their IP information.
    PC Multicast Mode -> Gateway: {"cmd":"whois"}
    Gateway Unicast mode -> PC:
    {"cmd":"iam","ip" : "192.168.0.42","port" : "9898","model" : "gateway",.....}

2. Encryption mechanism
    The LAN communication adopts the key encryption method. It is necessary to set the KEY to the gateway on the Mi Home APP (using AES-CBC 128 encryption, and the app sends a random string of 16 bytes of length KEY). You must have the KEY of the gateway to communicate with the gateway for LAN.
Note: The AES-CBC 128 initial vector is defined as:
      Unsigned char const AES_KEY_IV[16] = {0x17, 0x99, 0x6d, 0x09, 0x3d, 0x28, 0xdd, 0xb3, 0xba, 0x69, 0x5a, 0x2e, 0x6f, 0x58, 0x56, 0x2e};

The steps to set the KEY in the Mi Home app are as follows:
The developer mode will expose the frames on the LAN to UDP. To enable developer mode, select the gateway and click the **three points** in the upper right corner of the screen.
![](https://projetsdiy.fr/wp-content/uploads/2017/05/1-xiaomi-mi-home-gateway-acces-developper.jpg)

Click **about**
![](https://projetsdiy.fr/wp-content/uploads/2017/05/2-xiaomi-mi-home-gateway-acces-developper-about.jpg)

Select the 4th line (do not ask me for the exact translation, it’s also Chinese for me).
![](https://projetsdiy.fr/wp-content/uploads/2017/05/4-xiaomi-mi-home-gateway-activate-developper-tools.jpg)

Activate developer mode (1) and note the key (2)
![](https://projetsdiy.fr/wp-content/uploads/2017/05/5-xiaomi-mi-home-gateway-developper-mode-sid.jpg)


3. Query the list of child device ids
   The command is sent to the udp 9898 port of the gateway in unicast mode. The gateway replies in unicast mode to obtain which devices in the gateway (the gateway returns the device id of the child device).

   PC->Gateway: {"cmd" : "get_id_list"}
   Gateway->PC: {"cmd" : "get_id_list_ack","sid":"1022780","data":"[\"sid1\",\"sid2\",\"sid3\"]"}, where The "sid" is the gateway **did**(device id).


4. Sub-device status report
  Multicast to (ip: 224.0.0.50, port: 9898). When the status of the child device changes, the child device reports the status. For example, the window magnetically reports open/close information. Users can take this status to do linkage. For example: open the window alarm, open the window and turn off the air conditioner
 Gateway -> PC:
{"cmd":"report","model":"magnet","sid":"89234324","short_id":4343,"data":"{\"status\":\"open\"}" }

5. Reading equipment
  The command is sent unicast to the udp 9898 port of the gateway. The user can actively read the wall switch, the attribute status of the socket, and the gateway returns all attribute information of the device.

Read the status of the wall switch:
{"cmd":"read","sid":"158d0000123456"}
The gateway replies in unicast format:
{"cmd":"read_ack","model":"ctrl_neutral2","sid":"158d0000123456","short_id":4343,"data":"{\"channel_0\":\"on\",\ "channel_1\":\"off\"}"}


Read the status of the gateway:
{"cmd":"read","sid":"1022780"}
The gateway replies in unicast format:
{"cmd":"read_ack","model":"gateway","sid":"1022780","short_id":0,"data":"{\"rgb\":0,\"illumination\" :350,\"proto_version\":\"1.0.6\"}"}, where rgb is the color value of the gateway nightlight, illumination is the illuminance, and proto_version is the version number of the communication protocol used by the gateway.


6. Write device
The command is sent unicast to the udp 9898 port of the gateway. Use the write command when the user needs to control devices such as wall switches, sockets, etc.
{"cmd":"write","model":"ctrl_neutral1","sid":"158d0000123456","short_id":4343,"data":"{\"channel_0\":\"on\",\ "key\":\"3EB43E37C20AFF4C5872CC0D04D81314\"}" }

The gateway replies in unicast format:
{"cmd":"write_ack","model":"ctrl_neutral2","sid":"158d0000123456","short_id":4343,"data":"{\"channel_0\":\"on\",\ "channel_1\":\"off\"}"} , the write_ack only receives the write command on behalf of the gateway. The attribute status in data is the current state of the current device, not the final device state after the write. The final device status is reported by the report packet.

Note:
The "key" is a string of 32 bytes in length. When the encryption mode is enabled on the gateway, the key is decrypted and verified to verify the legitimacy of the write command. The "key" generation rule is: after the user receives the 16-byte "token" string in "heartbeat", the KEY of the gateway (the KEY set in the Mijia smart home app) is used to perform the string. AES-CBC 128 is encrypted, and after generating 16 bytes of ciphertext, it is converted into a 32-byte ASCII string.
For example, the user configures a 16-character length KEY for "0987654321qwerty" and "token" for "1234567890abcdef" in the Mijia smart home app. The encrypted ciphertext is: 0x3E, 0xB4, 0x3E, 0x37, 0xC2, 0x0A, 0xFF, 0x4C, 0x58, 0x72, 0xCC, 0x0D, 0x04, 0xD8, 0x13, 0x14. Then, "key" is: "3EB43E37C20AFF4C5872CC0D04D81314".

7. Gateway heartbeat
The network care hop is sent in multicast mode (ip: 224.0.0.50, port: 9898). The gateway sends a heartbeat message every 10 seconds to tell the PC that the gateway is working properly.
{"cmd":"heartbeat","model":"gateway","sid":"1022780","short_id":0,"token":"1234567890abcdef","data":"{\"ip\" :\"172.22.4.130\"}" }, where "token" is a random string generated by the gateway for the user to generate "key" when writing the device.

8. Sub-device heartbeat

The heartbeat of the child device is sent to multicast (ip: 224.0.0.50, port: 9898) in the format:
{"cmd":"heartbeat","model":"magnet","sid":"158d000065a271","short_id":25719,"data":"{\"status\":\"open\"}" }.
The child device tells the PC through the heartbeat: the child device works normally (the heartbeat reporting frequency, the general sleep device is once an hour, and the plug-in device is once every 10 minutes). The status of the child device may be included in the heartbeat of the child device. Note that this state is worth dealing with depending on the specific usage scenario.
For example: when opening a window to turn off the air conditioning scene
This heartbeat can be used (it is possible that the normal report state message is lost and the heartbeat message can be remedied).
For example: close the window to open the air conditioning scene
This can't use heartbeat. It is possible that people have gone, and the air conditioner has been turned off when they left.
Heartbeat messages let the air conditioner turn on and waste electricity.
In short, the use of heartbeat messages depends on the scene to determine whether to use the heartbeat to trigger.

Adding child devices, deleting child devices, modifying the name of child devices, etc. are not currently available, if the developer needs to provide them.