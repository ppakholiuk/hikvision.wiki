## Welcome to the hikvision wiki!

Hik is a class with which we can extract the information we are interested in from Hikvision cameras in json format.

We can do this using Hik class methods:

cam = Hik('192.168.1.2', 'admin', '123456')

We assign an instance of the Hik class to the cam variable.
The first argument is the IP address, followed by the login and password.
With the help of methods, we extract the necessary information, for example, cam.get_basic_information()

`{`
     `"DeviceInfo": {`
         `"@version": "2.0",`
         `"@xmlns": "http://www.hikvision.com/ver20/XMLSchema",`
         `"deviceName": "IP CAMERA",`
         `"deviceID": "24234 34635 345345",`
         `"deviceDescription": "IPCamera",`
         `"deviceLocation": "hangzhou",`
         `"systemContact": "Hikvision.China",`
         `"model": "DS-2CD2143G0-IS",`
         `"serialNumber": "DS-2CD2143G0-I",`
         `"macAddress": "AA:BB:CC:DD:EE:FF",`
         `"firmwareVersion": "V5.6.6",`
         `"firmwareReleasedDate": "build 210625",`
         `"`
     `}`
`}`
