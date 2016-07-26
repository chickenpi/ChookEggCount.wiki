Welcome to the ChookEggCount wiki!

Please let me know if you find the images useful for testing your egg-detection algorithms. I'm still in the early stages but happy with my initial results (based on cv::matchTemplate in the OpenCV library). The detection performance is currently not good when there are hens in the image (high false alarm as well as obscured eggs, of course), or when the light level is low (the IR illumination washes the image out to greyscale during the evening). My current detection performance against the RAW_images_16July_2016 image sets is as follows:

ChookEggCount Detection Performance Results (at 26 July, 2016):
* No. images = 138
* No. images that have hens in them = 65 (47.1%)
* No. EXACT matches (ie. where no. detected eggs matches no. actual eggs) = 44 (31.9%)
* No. EXACT matches (ie. where no. detected eggs matches no. actual eggs, excluding images with hens) = 33 (45.2%)
* Percentage of eggs detected (approx.), excluding images with hens = 75.4%