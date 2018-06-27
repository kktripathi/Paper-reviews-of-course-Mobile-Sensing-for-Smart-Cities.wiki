# Topic: Video analytics platform
## Paper title: Panoptes: Servicing Multiple Applications Simultaneously using Steerable Cameras

***
### Summary:
In this paper, we are reading about “Panoptes”, a technique that virtualizes a camera view and presents a different fixed view to different applications. Since use of various types of surveillance cameras in different ways have been significantly increased recently, therefore an additional vision analytics application can be developed to gather data instead of just using cameras traditionally. Basically, enabling multiple applications to be supported simultaneously on a single camera can be referred as a mobility aware scheduling algorithm for steering control. In this paper, researchers envisioned a cloud-based platform to add all different kind of analytics application on a camera. They claim that existing camera system, either if it is a fixed view or steerable camera, have some drawbacks. For instance, network latencies in steerable camera system. By considering above mentioned camera challenges, researchers proposed a view virtualization system called as “Panoptes” for steerable cameras. In Panoptes, camera views are used as the virtual view by which it is possible to make steering changes transparent to applications. In addition to it, the scheduler maximizes the number of applications used, and at the same time minimizes the missed events. For the experimental observation, researchers used 2870 hours of video which is collected over five months. Writers of this paper also mentioned some related work like “MultiSense” which also uses the steerable camera in same way as Panoptes but it addresses a different application domain.

For the testing, researchers evaluated this system across three environments with the diversified traffic conditions viz. sparse, medium, and dense traffic by using IP camera, GoPro Hero 4 camera, and New Jersey Department of Transportation’s surveillance cameras, respectively. Though this system can be used in any application, four following applications is considered for the experiment of this system-
* continuous car counting
* periodic no-turn-on-red
* license plate scanning
* pedestrian counting

From these above-mentioned applications, researchers tried to get answers like, how does the mobility-aware scheduling system perform in comparison to traditional scheduling schemes, “Panoptes “performance with steering and network latency, and system’s accuracy along with the finding of factors which affect the performance of the system.

In result, with the consideration of all possible factors like sensitivity to latency, prediction performance, and scaling to multiple virtual views etc., researchers found that this system is successfully capable to capture up to 80% more motion events than with a fixed camera, with motion prediction and mobility-aware scheduling.	
### Critique:
Firstly, mobility-aware scheduling may not apply if more cameras are equipped with a high resolution 360 lens where compute capability, network and steering delays become in-significant. Secondly, re-identification of an object is not possible after steering and any captured motion is classified as the anticipated motion. Additionally, with the current implementation, Panoptes is not capable enough to distinguish between various objects in the view lies with the application. General limitation includes the use of this application is rainy scenario.

Overall, Panoptes gives us an opportunity to use cameras for various analytics applications rather than using them traditionally - just for a single application. Moreover, Panoptes proves that existing cameras can be used in broad manner.
