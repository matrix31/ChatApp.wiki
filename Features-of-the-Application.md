## Back-end

### Addressing Configuration
The addressing configuration uses a CSV file to define IP addresses of transceivers in the network and their corresponding local/remote addresses. Each line of the CSV file must follow the format : IP_addr_of_the_transceiver ::local/remote_adr.

By convention, the first line must be the IP address of the transceiver which the computer will be connected to, followed by the local address of this transceiver in the network.
The other lines represent transceivers IP addresses of the other users and their corresponding local addresses (seen as remote addresses).

The file can be modified acording to the wanted network architecture up to four users.


### Sender side

### Receiver Side

On the receiver side, when the user hit the connect button a thread is launched constantly listening for input streams. It handles bytes processing to make the connection with interfaces.
A timer has been implemented


### Processing on Data

### EvoLogics Web Interface

The interface had been modified to take into account compression of data to send. 

In Advanced Device Settings --> Interface List : Addition of a zlib filter : zlib –z   6   –b   1024

 * -z 6 : compression level of six

 * -b 1024 : to send data block of 1024 kbytes


### SPIHT Compression



## Front-end

### Main Interface

The main interface is composed by : 

* TextAreas to display dynamic texts using JTextArea
* Labels for static texts and icons using JLabels
* A connection button to start a conversation with a new user
* A menu bar for options on the top of the window application using JMenuBar
* A combo box which indicates the remote address of other user using JComboBox (startic)

For the icons : 

* To send a message
* <icon épingle> To select a file to sent by using a file chooser 
* <terminal icon> To send AT commands to the transceiver
* <Scaling icon> To select an image width and height. Also displays the corresponding aspect ratio

### AT Commands Interface

### Scaling Option Interface