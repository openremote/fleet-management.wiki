This page will outline the UDP server available for current and legacy devices that may not allow for the use of MQTT and/or Codec JSON, as referenced in the ***Tutorial*** and ***Developer guides***.

# Description

To allow support of all devices within OpenRemote, a new server has been developed. When the server receives properly-formatted and sequenced data, according to **Teltonika's Codec 8** documentation, the server will then connect with a unique MQTT client ID to the specified MQTT broker, sending the contents of the UDP Codec 8 payload formatted in the same way as a JSON Codec, MQTT payload message.

In this way, this server serves as an adapter between the device and OpenRemote, assuring maximum compatibility with the entirety of the product-line of Teltonika Telematics.
