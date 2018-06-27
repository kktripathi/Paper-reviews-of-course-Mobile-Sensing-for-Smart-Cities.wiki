# Topic:Smart Sensing
## Paper title: Smart Homes that Monitor Breathing and Heart Rate

***
### Summary:
This paper describes a technology called “Vital -Radio”, a mobile sensing application by which human breathing and heartrate can be monitored with some extra modification than existing applications. In this paper, researchers have objective that is it possible for smart environments or homes to monitor humans’ vital signs without any physical touch and without any instrumenting our bodies. The Vital-Radio, which is a wireless sensing application, monitors breathing and heart rate pattern remotely i.e. this application is capable without any body contact. Vital-Radio utilizes the wireless signals which are affected by motion in the environment even the minor movements, which includes the chest movements when people inhale and exhale the air also skin vibrations due to heartbeats. Researchers describe the process and methodology of Vital-Radio and demonstrate through a user study. In this experiment, it is fully capable to track users’ breathing and heart rates pattern with a 99 percent median accuracy. The median accuracy is still 99 percent while the sensing range of 8 meters from the device and user or if user is in another room. Additionally, the device is capable to monitor the vital signs of multiple people (maximum three) at the same time.

By conducting more than two hundred – 2 minutes experiments, researchers found the following results – 

* Without a body contact, Vital-Radio can accurately track a user’s breathing and heart rate, even when the user is up to 8 meters away from the device, or behind a wall or furniture.
* Vital-Radio’s median accuracy for breathing is 99.3% (error of 0.09 breath/minute) and for heart rate is 98.5% (0.95 beat/minute) when the person is 1 meter away from the device.
* The accuracy decreases to 98.7% (error of 0.15 breath/minute) and 98.3% (1.1 beat/minute) when the person is 8 m away from the device.
* In an area that spans 8 m_5 m, Vital-Radio can monitor the vital signs of up to three individuals with the same accuracy as for one person. 

To implement this technology, researchers used the following hardware and software–

* Hardware: FMCW radio which generates a signal that sweeps from 5.46 GHz to 7.25 GHz every 2.5 milliseconds, transmitting sub-mW power.
* Software: Signal processing algorithm using C++. The C++ code runs in real time which plots the breathing and heartrate as time function. 

In sum, Vital-Radio is well capable and accurate on multiple users along with no body-contact by using wireless signals. By which we can take care of elderly parents and little children.

### Critique & Future Scope:
As we have been explaining the benefits of this technology so far, there are some limitations of it too, as mentioned following-

* Minimum separation between objects – A separation of 1-2m is needed for high accuracy if we consider the multiple users simultaneously for the experiment.
* Monitor range- Since the maximum distance is 8 meters, present technology is not accurate in case of far distance. For instance, a wide hall or a building.
* Same distance- it is also not capable to distinguish users located in exact same distance.
* Quasi-static- as we noticed that this application is best only for quasi-static users.
* Non-human motion- If there is a pet or any other likewise living body in the room, it cannot distinguish them.

In the future scope, it can enable environments to adapt the music or lighting by sensing the user’s vital signs and inferring his mood i.e. emotion sensing. In addition to this, a user walking up to a Vital-Radio enabled kiosk in an unfamiliar location (such as an airport) might receive customized assistance based on his stress level. Beyond these additions of emotion sensing with this present technology, researchers believe that Vital-Radio can be useful in various fields of research related to elderly care, health and medical field. 
