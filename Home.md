# Create a network with:
###  -4 Routers
###  -4 switches
###  -Minimum of 4 PCs. (1 per network)
###  -Configure static router
 -The Connection between the router, switch, and PC's should be able to communicate with each other 
 - The connection attained should always be from lower to top. 
 - The PC's are connected to the switch with Copper cable and the router to router is connected via serial DTE cable.
![image](https://github.com/ddeepika42/IP-LAB-6/assets/59677495/a992f059-a81d-4f67-9cec-070a2b4eb268)
 - The following subnet in the given connection do not interact with each other by default unless they are configured to the right configuration.
 - When the wires are not connected we have to check the router to other corresponding wires. Since we have connect three wire we have to connect extra port.
 - In router 0 (RO), we need 1 extra port we use WIC-1T. Switch off green light and paste WIC-1T in slots required. Following the same for all the routers.
 
![image](https://github.com/ddeepika42/IP-LAB-6/assets/59677495/2fea34bd-e3f3-471a-bff1-595836248639)
- We provide IP Address for the following network.

- Now we assign IP address and its default gateway for all the PC's and Laptops.
![image](https://github.com/ddeepika42/IP-LAB-6/assets/59677495/de56f50c-d22a-4d7c-8867-1d11b65ac8a7)
![image](https://github.com/ddeepika42/IP-LAB-6/assets/59677495/0f96c964-e8d1-4592-b622-ca5f27b81300)
![image](https://github.com/ddeepika42/IP-LAB-6/assets/59677495/e4c75bdd-9c3f-4a3f-b0e5-f335228cb8b7)
![image](https://github.com/ddeepika42/IP-LAB-6/assets/59677495/a0c90dc3-c0bb-45fe-8449-33e9c417119f)
![image](https://github.com/ddeepika42/IP-LAB-6/assets/59677495/6177bf92-a015-4494-821c-0e57c210d6e0)
![image](https://github.com/ddeepika42/IP-LAB-6/assets/59677495/637059bf-e0b8-4647-a0ef-9734164b5b84)
![image](https://github.com/ddeepika42/IP-LAB-6/assets/59677495/891d7976-618f-4d72-9c39-debfc1923fa2)
![image](https://github.com/ddeepika42/IP-LAB-6/assets/59677495/df950566-a8a3-400c-b3fe-1b89a6d28ffc)

- We have to configure the routers by hovering it by fastethernet values and **ON** faastethernet. And then the connection is established within 30-40 seconds.
- We have to set route for each network.
![image](https://github.com/ddeepika42/IP-LAB-6/assets/59677495/3eb2425a-69be-40d7-8c88-adf36db87bcf)
![image](https://github.com/ddeepika42/IP-LAB-6/assets/59677495/77aa7fb2-b95d-4ea0-9c49-fe0576810e92)
![image](https://github.com/ddeepika42/IP-LAB-6/assets/59677495/74d10735-a061-457a-a40c-48e6b88e1e64)
![image](https://github.com/ddeepika42/IP-LAB-6/assets/59677495/a698fe3d-46cf-4c25-9a7e-aee44cc79918)

- From the above images, we can describe the 3 main components as:
- **Network**-It denotes the destination network, where the packet reaches.
- **Mask**- It based on the number of IP addrress in one subnet.
- **NextHop** - It is the next closest router a packet can go through in a network.

- Thus the following configuration of network enables the communication in the network between all the PC's and laptops.
- The Successful communication can be viwed in realtime as well as in simulation.
![image](https://github.com/ddeepika42/IP-LAB-6/assets/59677495/d8f7eede-94e0-4740-8c1e-abb0b7b547c0)
![image](https://github.com/ddeepika42/IP-LAB-6/assets/59677495/c35686f2-832a-4e05-8127-5346f4b3d0a8)












