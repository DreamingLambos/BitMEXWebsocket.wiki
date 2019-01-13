Please refer to the Home Page for the common logic to interpret messages


# CONNECTED STREAM

The CONNECTED stream is a stream that updates you about the number of USERS and BOTS currently connected to BitMEX. You can see these values on the website when you open the Trollbox and click the Globe.

This information can give you an idea of how busy is the server and what is BitMEX user base.


## PROPERTIES

The only values included in the class is Users and Bots, which is the only information provided by the stream


## METHODS

The only method of the class is `UpdateFromWebsocket` which is called once a message containing "connected" is received and deserialised. The method updates the object's values with the new ones.

