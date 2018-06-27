# Topic: Wearables
## Paper topic: “TapPrints: Your Finger Taps Have Fingerprints”

***

### Summary:
Nowadays, accelerometers are very common in use for mobile devices, it is essential for us to explore their usage that how we can utilize them. This paper provides an application TapPrints which is a combinational grouping structure to interpret the locations of finger tap on the touch screen of a mobile device. The interpretation of finger tab works based on the readings of gyroscope and accelerometer. In the experiment, researchers collected more than 40,000 taps by 10 different users. The users are asked to press icons, letters sequentially, and pangrams. The experimental outcomes refer the acceptable accuracy of tapping jobs.

Related work shows that there have been some previous endeavors to get the tap locations on a touchscreen with the help of motion sensor data like the TapPrints. Additionally, these works have showed the ability of inferring a user’s password from accelerometer readings as the user enters it using a touchscreen keypad of a mobile device. However, in addition to applying a distinct machine learning configuration, TapPrints improves our comprehension of this matter by investigating a range of tapping tasks, numerous mobile devices along with multiple sensors, and various holding postures.

In sum, TapPrints framework infers the taps location on touchscreens using motion sensor data combined with machine learning analysis. This application is capable to achieve 80 to 90 percent accuracy, to infer tap locations. TapPrints shows that motion sensors could possibly be used to breach the users’ privacy. 

### Critique and future scope:
The feasibility of TapPrints in a real-world scenario is the main concern to notice. Particularly, how is labeled training data acquired for each user, and does ambient motion such as walking interfere with the inference? To address the former, the authors clarified in their revision that a model can be pre-trained with other people’s data and adapted to each user, which alleviates the need to collect labeled data from every individual. Researchers showed the feasibility of this technique with additional experiments. Interference with ambient motion is beyond the scope of this work and left for future exploration. The work is comprehensive and timely, and lays a solid foundation for future exploration of the topic.

Although the paper is inspired by security problems, the technique has broader implications for how these built-in sensors could improve mobile interaction in general. For example, an on-screen keyboard application could combine accelerometer and touch screen data to improve key identification accuracy. It will be exciting to see future work leverage sensor input to overcome these and other fundamental issues of mobile interaction.
