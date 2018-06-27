# Topic: Backscatter
## Paper title: Ambient Backscatter: Wireless Communication Out of Thin Air

***

### Summary:
This wireless communication based paper introduces a specific communication system in which two devices communicate by backscattering using ambient RF signals. This inexpensive communication system does not require external source of power and generating radio waves. In terms of magnitude, backscatter communication is better in power efficiency than conventional radio communication like using RFIDs which require much more power. If we compare ambient backscatter with RFID based backscatter, it is different in three following key aspects-
1. Ambient backscatter does not require the deployment of special purpose power support to transmit the high-power signals to nearby devices because it uses the existing RF signals. As a result, this phenomenon makes ambient backscatter cost efficient than traditional radio communication.
2. Ambient backscatter has very small environmental footprint because of the same reason mentioned in point 1.
3. It facilitates device-to-device communication. On the other hand, in conventional RFID systems, tags must communicate exclusively to an RFID reader and are impotent to catch the transmissions of other nearby tags.

In experimental approach, researchers co-design the hardware components for ambient backscatter and the layers in the network stack that make use of it. To represent the idea, they built a hardware prototype which is almost of credit card size. This prototype consists a power harvester for TV signals, also the ambient backscatter hardware that is tuned to communicate by using UHF TV signals in a 50 MHz wide frequency band centered at 539 MHz. The harvested energy is used to facilitate the low quantities of power needed for ambient backscatter and to execute the microcontroller and the on-board sensors. Additionally, this prototype consists a low-power flashing LED and capacitive touch sensor for use by applications. To evaluate this system in both indoor and outdoor scenarios along with the altering distances between the transmitter and receiver, they experiment with two proof-of-concept applications that show the capacity of ambient backscatter in attaining communication: first, a bus pass which can also transfer money to other cards anywhere and anytime. Second, a grocery store application where an item tag can indicate when an item is placed in a wrong place.

The results of the experiments show that this prototype can achieve 1 kbps information rate between two ambient backscattering devices, at distances of up to 2.5 feet in outdoor locations and 1.5 feet in indoor locations. This end-to-end system can operate battery-free very well at distances of up to 6.5 miles from the TV tower. 

Finally, we can say that authors of this paper have three following contributions in ambient backscatter wireless communication field:

1. Ambient backscatter- wireless primitive let devices communicate without either requiring them to generate RF signals like traditional expensive methods. 
2. They demonstrate the energy detection function without the ability to directly measure the energy on the medium and hence enable carrier sense. 
3. They present designs and a prototype which show how everything, from ambient backscatter through to the multi-access protocols of their network, can be applied on ultra-low-power devices using simple analog components.
### Critique/limitation:
Though experimental works have been conducted by considering both scenarios indoor and outdoor, this system is somehow limited in farther and farthest distance case as known as the location 5 and 6. Where location 5 and 6 are street corner (5.16 mi away) and top level of parking structure (6.50 mi away) respectively. Only smart card application demonstrates well performance in location 5 and 6 scenarios.
