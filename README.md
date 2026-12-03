# Simple-static-routing

This project simply shows a topology of static routing with 3 routers

<h1>Step 1: CREATE A SIMPLE TOPOLOGY WITH 3 ROUTERS, 3 SWITCHES, AND 3 PC</h1>

<img width="805" height="557" alt="image" src="https://github.com/user-attachments/assets/5e99d76c-f60c-480e-9867-5eec5ec1b4d5" />

<h1>Step 2: INPUT HWIC-2T MODEL INTO THE ROUTER</h1>

<img width="876" height="785" alt="image" src="https://github.com/user-attachments/assets/0cf8d19a-723f-452f-9b52-71c2bf9e70a3" />

Make sure to turn off the router first before inputting the module then turn it back on right after. Do this to all of the router. It provides the serial interface needed for the router

<h1>Step 3: CONNECT THE PC TO THE DEVICES</h1>

<img width="996" height="767" alt="image" src="https://github.com/user-attachments/assets/aa2f0775-92d9-4e17-accf-a616cde3991f" />

<img width="830" height="757" alt="image" src="https://github.com/user-attachments/assets/1aeed78f-5a8d-4f91-81bc-07e8e7636a86" />

<h1>Step 3: CONNECT THE ROUTERS USING DTE SERIAL CONNECTOR</h1>

<img width="843" height="631" alt="image" src="https://github.com/user-attachments/assets/06ffe8d7-9dbe-4345-8942-4dcc4726b845" />

Using the Serial DTE connector, connect router0 to router1 using Serial0/0/0 to 0/0/1 then router1 to router2 from Serial 0/0/0 to Serial 0/0/0

<h1>Step 4: ADD LABELS FOR EASIER UNDERSTANDING</h1>

<img width="978" height="695" alt="image" src="https://github.com/user-attachments/assets/f10ccbaa-3239-4d33-bbdb-71359f02c962" />

<h1>Step 5: CONFIGURE THE IP FOR EACH PCs</h1>

<img width="1086" height="763" alt="image" src="https://github.com/user-attachments/assets/48b25a91-7b8b-476a-8cc1-2951ec3855a3" />

and continue with the rest of the PCs

<h1>Step 6: CONFIGURE ROUTER INTERFACES STARTING WITH ROUTER0</h1>

<img width="1048" height="680" alt="image" src="https://github.com/user-attachments/assets/85bd3778-8129-499b-bd95-f35202102e99" />

Go to the config tab and identify then identify the fast ethernet connected to switch 0, after you input the IP, make sure to turn on the interface. after that select the serial interface connected to router1

<img width="1075" height="573" alt="image" src="https://github.com/user-attachments/assets/759da3c2-a7fe-4d6a-b359-3a929f29f39e" />

Then move on to another router which is router1 then configure fast ethernet 0/0

<img width="1135" height="576" alt="image" src="https://github.com/user-attachments/assets/2cf5342a-d96b-460d-abf7-a6d6db481b5a" />

Then configure the interface connected to router0 and turn it on right after

<img width="1352" height="543" alt="image" src="https://github.com/user-attachments/assets/ee98bf51-8d98-4197-a022-121c9ea1b4f5" />

Then configure the other serial interface on router1 which is serial0/0/0 

<img width="1303" height="357" alt="image" src="https://github.com/user-attachments/assets/267b65e8-ce08-40ec-aff4-5e03e86f595e" />

Next, configure router2, select the interface connected to router1 which is serial0/0/0, and so on

<img width="1311" height="465" alt="image" src="https://github.com/user-attachments/assets/4e2ef204-4761-4c66-845a-167003fd6c93" />

Right after that, configure fast ethernet0/0 that is connected to switch2, and make sure to turn it on right after

<img width="1191" height="421" alt="image" src="https://github.com/user-attachments/assets/3d3b0fb2-2538-4439-a546-3fab02d67402" />

Now you completed the whole basic IP addressing

<img width="1065" height="688" alt="image" src="https://github.com/user-attachments/assets/5ba3841d-991d-4584-9f3c-d029a4380be5" />

<h1>Step 7: CONFIGURE STATIC ROUTES STARTING WITH ROUTER0</h1>

<img width="1275" height="756" alt="image" src="https://github.com/user-attachments/assets/810013fa-eb86-4e7d-9990-9e90c7ec0463" />

Click router0 > config > static then add in the network, mask, and the next hop as shown above

<img width="827" height="531" alt="image" src="https://github.com/user-attachments/assets/53433e97-d892-4ed7-8e34-acef8e2665b0" />

next is add a route to 192.168.5.0 network using the same nexthop then click add

<img width="823" height="495" alt="image" src="https://github.com/user-attachments/assets/e59224be-c59a-43c3-80d8-8db79263cd5b" />

same step, adding a route to 192.168.3.0 and still using the same nexthop then add

<img width="832" height="522" alt="image" src="https://github.com/user-attachments/assets/f6d66f0b-4454-4f97-907f-438b48e5fda4" />

here's the configuration for router 1

<img width="842" height="597" alt="image" src="https://github.com/user-attachments/assets/0b058c4a-c4c5-46b2-8cca-1c386197d3d4" />

and here's for router2, now static configuration is complete, now you can test the entire topology

<h1>Step 8: PING THE OTHER IP ADDRESSES</h1>

<img width="825" height="660" alt="image" src="https://github.com/user-attachments/assets/20484dfc-3bba-460c-8cbb-8a7150b00b88" />

from pc0, and you can try it on other pcs and ping the other networks, if successfully pinged, then you have a working static routing topology
