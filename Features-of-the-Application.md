## Front-end



### Main Interface

The main interface is composed by : 

* TextAreas to display dynamic texts using JTextArea
* Labels for static texts and icons using JLabels
* A connection button to start a conversation with a new user
* A menu bar for options on the top of the window application using JMenuBar
* A combo box which indicates the remote addresses of other users using JComboBox (static)

For the icons : 

*  The paper plane icon to send a message
* The paper clip icon to select a file to sent
* The console icon to send AT commands to the transceiver
* The scaling icon to select an image width and height. It also displays the corresponding aspect ratio

### AT Commands Interface

The aim of this interface is to communicate with the transceiver by sending AT commands. Each entered command is interpreted by the transceiver and each answer is displayed. If the input is not an AT command it won't be interpreted. It used two text areas (JTextArea). AT commands can be found in EvoLogics manuals provided with the sofware.


### Scaling Option Interface

This interface provide to the user the choice of rescaling files to send. The user can choose default values of height and width or enter wanted values using two combo boxes (JComboBox). When the apply button is hit the aspect ratio (width/height) is displayed using a text field (JtextField).




## Back-end

### Addressing Configuration
The addressing configuration uses a CSV file to define IP addresses of transceivers in the network and their corresponding local/remote addresses. Each line of the CSV file must follow the format : IP_addr_of_the_transceiver ::local/remote_adr.

By convention, the first line must be the IP address of the transceiver which the computer will be connected to, followed by the local address of this transceiver in the network.
The other lines represent transceivers IP addresses of the other users and their corresponding local addresses (seen as remote addresses).

The file can be modified acording to the wanted network architecture up to four users.


### Sender side

When the user hit the connect button the application is establishing a TCP connection with the transceiver by creating a socket on the transceiver IP address port 9200 waiting to bind.

Sending data uses EvoLogics transceivers data mode where all incoming host data is treated as burst data.

When the sender is sending files, he/she can not chat in the same time. It has been a choice to not alterate the communication. 


### Receiver Side

Once the socket is created port 9200, a random source port is allocated to the computer to enable the communication between the computer and the transceiver. A thread is then launched, constantly listening for input streams. It handles bytes processing and make the connection with interfaces.
A timer of 15 seconds has been implemented in the thread to face packets losses when a file is being received. If timeout is detected the receiver will be notify and can ask for retransmission. 

A listen mode has been implemented by setting a remote address of zero. It allows the user to listen to input streams from any sender. The remote address of the sender is then automatically set and data can be exchanged.

When the receiver is receiving files, he/she cannot send any data in the same time.


### Processing on Data

Every message and file from output stream is converted into bytes and divided into arrays of size 1024 bytes. Even if an array is not full, data is still sent.  

In order for the receiver to differenciate messages from files, the first byte of the header represents the type of the stream.

*  Messages : Header of 1 byte for data type + the string message encoded by a sequence of bytes
 * Files : Header of 1 byte for data type + x byte(s) encoding the name of the file + 1 byte for the length of the file name + y byte(s) encoding the file name + file data encoded by a sequence of bytes 
* AT commands : No header. A sequence of characters begenning by the GTES control sequence +++. The transceiver automatically interpret the command and return the answer. No processing added.


It have been seen that if the emission of bytes is too fast, buffers of the reception transceiver are full after little time of transmission and data are lost. So, it has been decided to slow down emission with a 2 second delay between the emission of 1024 Kbytes data block.

File are saved in folder ./Files/Received. Once the file is received an automatic message will be send to warn the sender that the operation has been done successfully. Otherwise, a message will be send notifying the failure. If the file is an image, when received a window will pop displaying it.

Image files can be rescaled acording to the needs of the user. It uses bilinear interpolation. If the sender wants to rescale a file, it is saved in the folder ./Files/Rescaled under .jpeg extension and sent with the name nameHeightxWidth.jpeg. It permits reducing file size and hence speed transmission (very effective for a file size > 50 Kbytes). The aspect ratio is also displayed when the user hit the apply button. File rescaling is not enabled by default.




### EvoLogics Web Interface

The interface had been modified to take into account compression of data to send. 

In Advanced Device Settings --> Interface List : Addition of a zlib filter : zlib –z   6   –b   1024

 * -z 6 : compression level of six

 * -b 1024 : to send data block of 1024 kbytes


### SPIHT Compression

The idea of making a progressive file transfert is reinforced by the fact that losses are likely to occur during a underwater communication. An approach of file transfert using SPIHT algortihm has been tempted but not finished. 

The code of classes Endcoding.java, List.java, Node.java and SPIHT.java in package SPIHT use the paper that can be find [here](https://www.creative-mathematics.cunbm.utcluj.ro/wp-content/uploads/2005_vol_14/creative_2005_14_087_094.pdf). We can question the readability of the code in the paper which can alterate the running of the algorithm.

The SPIHT algorithm needs one dimensional DWT coefficient float array in input that can be calculate using [JWave](https://github.com/cscheiblich/JWave) project (imported in the library folder of the application).
Another class Pixels.class has been implemented to do the input image pixels processing. A main class has been added to make tests. 

