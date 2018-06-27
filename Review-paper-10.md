# Topic: Drone Technology
## Paper topic: Drone Relays for Battery-Free Networks

***

### Summary:
To overcome with the range limitation of localizing battery-free sensors, present paper proposes a system called “RFly”. RFly integrates the coordination of drones with the sensing potentials of RF signals by allowing drones to find and recognize objects in non-line-of-settings or in a broad space. To provide this functionality, RFly introduces a lightweight relay technology which is developed for battery-free networks. Relay can be mounted on drone to detect and localize battery-free UHF RFIDs (Radio Frequency Identifiers). The relay can easily connect with an RFID infrastructure which is already deployed. Its functionality is such that after getting a query from a reader, it forwards the query to an RFID and then forwards the RFID’s reply, back to that reader. In this whole system, flying drones are capable to scan entire area along with the ability to eliminate blind spots. In the experimental evaluation, RFly can successfully communicate with commercial RFIDs at over 50 meters. Researchers run hundred experimental trials locations throughout two floors in their research facility building which is 30*40 meters wide. The experiments considered the line-of-sight along with non-line-of-sight settings and with three floors of that building. For the ground truth accuracy for locations, OptiTrack system has been used. This system uses the infrared-reflective markers on the drones and the RFIDs for exact location measurement. Moreover, the median accuracy of localization algorithm is 19 centimeters. This result shows that RFly is successful into providing facility of communication and localizing in battery-free networks.

In sum, RFly functionality makes it a valuable system for the long-range communication and localizing in battery-free networks. RFly provides various opportunities in the research field of networking using drones and RF signals with utilizing their agility and sensing capability, respectively. Additionally, it also prompts new relay designs which play significant role to enable sensing, communication, and localization.
### Limitations & Critique:
Though, RFly is a new solution - drones as relays for battery-free networks. It has some limitations. There are three following major limitations of it, as mentioned in the paper:
* Reliance on vision-based systems.
* Operation Range.
* Swarm Extension.

**Reliance on vision-based systems:** Drone uses infrared camera for the proper and obstacle free fly. So, drone always requires flying high enough to be within the FoV (Field of View) of camera. It seems that researchers have not a proper scheme to overcome with this problem.

**Operation Range:** It is just 55 meters. Either use of MIMO techniques or further improvement in cancellation circuit design can be a path to improve system’s range. This work is mainly based on providing solution of battery-free network with some improved range.  In contrast, researchers realized the limitation of operation range in the system.

**Swarm Extension:** We cannot rely on just one single drone in case of the real-world implications of this application. For instance, Amazon and Walmart alike storage places would obviously require more than one drone. Researchers proposes to extend the system’s operation to swarms of drones.

In future, if more than one drone would be used then how it would be possible to localize other drones. As mentioned in a paper, phase-preserving characteristic may be used but who knows if it is successful or not until experimental evaluations. Making this RFly system such that there is more than one drone exist or used is seems possible only in theory.

