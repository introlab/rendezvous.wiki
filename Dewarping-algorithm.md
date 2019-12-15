# Introduction

The dewarping algorithm is what allows us to go from a fisheye image to an image with little distortion. The algorithm we developed is based on the code of Katherine A. Scott which can be found [here](http://www.kscottz.com/dewarped-panoramic-images-from-a-raspberrypi-camera-module/) with some explanations. We were not satisfied with the level of distortions obtained with this algorithm, so we modified it so match our needs.

# How it works
In the following image, we can see the dewarping process used by Katherine A. Scott with only a 90 degrees region dewarped.

![Katherine A. Scott algo](https://github.com/introlab/rendezvous/blob/master/screenshots/dewarping_algo1.png)

In the code, the class DonutSlice contains all the parameters of the donut slice. This includes the center (x, y) of the donut in the image (in pixels), the radius of the inner and outer circles defining the donut, the angle at the center of the slice as well as the angle span of the slice (the middle angle is 0 degrees and the angle span 90 degrees in the image example above).

As you can see, there is still quite some distortion in the high end of the dewarped image. This is normal, as there are less pixels sampled in the top of the donut slice than in the bottom (compare the arc lengths). To improve this, we modify the donut slice as showed in the next image.

![Our algo](https://github.com/introlab/rendezvous/blob/master/screenshots/dewarping_algo2.png)

While it hardly looks like a donut anymore, we will still call it this way for simplicity. As you can see, the middle circle is now a lot bigger and no longer centered on the outer circle. This has the effect of increasing the inner arc length of the slice and therefor improving the sampling in the top of the dewarped image. A side effect is we actually get a bigger field of view in the dewarped image.

The width increase of the inner circle is proportional to the distance from it's center to the original inner circle center. In the steno configuration, the TOP_DISTORSION_FACTOR will increase the size of the the new inner circle. The BOTTOM_DISTORSION_FACTOR value will change the center of the outer circle (in our exemple above the TOP_DISTORSION_FACTOR = 2 and BOTTOM_DISTORSION_FACTOR = 1). Currently, the TOP_DISTORSION_FACTOR value is multiplied by the radius of the unmodified inner circle (this should be investigated for better dewarping).