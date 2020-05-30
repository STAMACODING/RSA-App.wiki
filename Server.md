# Meta Utils ([code](https://github.com/STAMACODING/RSA-App/blob/master/sourceCode/src/com/stamacoding/rsaApp/server/MetaUtils.java))
This class contains static functions providing the ability to exclude specific meta information from a transferred byte array and add meta information to the encrypted message.

***

#### `public static String getSending(byte[] dataPackage)`
Gets the IPv4 address of the sending device. The IPv4 address of the sending device is stored in the first fithteen bytes. This methods filters these bytes out and translates them to a string representing the IPv4 address.
#### `public static String getReceiving(byte[] dataPackage) `
Gets the IPv4 address of the receiving device. The IPv4 address of the receiving device is stored in the second fithteen bytes. This methods filters these bytes out and translates them to a string representing the IPv4 address.
#### `public static byte[] addMetaToMessage(String sendingIpAdress, String receivingIpAdress, byte[] encryptedMessage)`
Adds the meta information to the encrypted message. First the ip address addresses are converted to byte arrays, second these byte arrays are merged with the encrypted message. The result is one big byte array.

***
