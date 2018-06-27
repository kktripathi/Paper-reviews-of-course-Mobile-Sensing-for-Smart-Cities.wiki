# Topic: Energy
## Paper title: Energy Characterization and Optimization of Image Sensing Toward Continuous Mobile Vision

***

### Summary:
In this paper, authors provide a complete solution of the energy aspects of image sensors in the context of computer vision applications. This study includes measurement of power consumption, modeling and model-driven simulation, and prototyping. Through this study, authors of this paper focus on three major following experimental factors - 
1. Relation between the image sensor’s energy consumption (i.e. frame rate) and requirements of image quality (i.e. resolution).
2. Possible ways to reduce energy consumption from the systems point of view.
3. Possible ways to improve sensor’s hardware to reduce energy consumption.

First, researchers construct a power model by considering hardware specification of image sensors. This power model is efficient to analysis energy consumption to image quality requirements such as resolution, exposure time, and frame rate. By the energy proportionality of sensors, they try to estimate the energy cost for pixels changes based on frame and resolution changes.

Second, they focus on the energy proportionality improvement. By “Aggressive standby” optimization, they made standby mode possible between frames while frame rate and resolution are low enough instead of putting the whole sensor in low-power mode or non-functional.

Third, researchers provided the comparative analysis of quality and energy tradeoffs of image sensors with and without the “aggressive standby” optimization by using collected data and computer vision standards. They claim that they can achieve 36% and 96% power reduction by using optimal clock frequency and aggressive standby respectively. Additionally, 30% power reduction is also possible by architectural modifications of image sensors.

In sum, due to the problem of power consumption by current image sensors, researchers conducted an experiment to find out the solution of energy efficiency improvement on CMOS image sensors. The two efficiency improvement procedures- optimal clock scaling and aggressive standby modes result 50% or 30% for 1 mega-pixel photos and videos, and 40% power reduction for 1 mega-pixel and 5 FPS capture, respectively.
### Critique:
Though two afore-mentioned mechanisms facilitate the low energy consumption, contemporary mobile systems have not any API support or system for applications to apply standby mode or set the clock frequency. Therefore, we can infer that universal implementation of this work requires such API support on current mobile system. However, this work gives us a good insight for energy optimization of image sensing towards continuous mobile vision.
