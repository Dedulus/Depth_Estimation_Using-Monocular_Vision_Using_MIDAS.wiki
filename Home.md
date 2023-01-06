Depth estimation using monocular vision refers to the process of estimating the distance of objects in an image or video captured by a single camera. This is a challenging problem in computer vision as the single camera only provides a 2D image, while the 3D information of the scene is lost in the projection process.

One approach to depth estimation using monocular vision is through the use of machine learning algorithms. In recent years, there have been several deep learning approaches proposed for this task. One such approach is MIDAS (Monocular Indoor Depth and Surface Normal Estimation), developed by Intel Labs.

MIDAS is a convolutional neural network (CNN) that takes a single RGB image as input and estimates both the depth and surface normal of each pixel in the image. The network is trained on the NYUDepth v2 dataset, which consists of images of indoor scenes with their corresponding depth maps.

MIDAS uses a multi-scale architecture to handle the scale variance in the input images. It also incorporates a task-specific loss function that combines both depth and surface normal estimation, allowing the network to learn a more robust representation of the scene.

In addition to estimating the depth and surface normal of each pixel, MIDAS also has the ability to predict the semantic labels of the objects in the scene. This is achieved through the use of a parallel branch in the network that is trained on the NYUv2 dataset, which contains images with their corresponding semantic labels.

Experiments on the NYUDepth v2 and NYUv2 datasets have shown that MIDAS outperforms other state-of-the-art methods in depth and surface normal estimation, and achieves competitive results in semantic labeling.

Overall, MIDAS is a promising approach for depth and surface normal estimation using monocular vision, and has the potential to be applied in a variety of applications such as robotics, augmented reality, and self-driving cars.


Here I have used it for real-time detection using an off-the-shelf (laptop webcam) monocular camera as stated in the below image.

![image](https://user-images.githubusercontent.com/101677626/211079446-c3d9fbf9-b994-4819-bdfc-178efbf6bc18.png)




