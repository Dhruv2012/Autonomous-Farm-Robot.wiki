Result of Task performed by AGRIBOT

## Crop Weed Classification
**NOTE:** Here, Red => Weed, Green => Crop and Blue => Soil.

![gazebo prediction](Documents/readme-images/model-prediction-on-gazebo.gif)


#### Prediction on CWFID Dataset: 
<p>
<img src="Documents/readme-images/bonnet-on-cwfid.png" width="1080" height="240"/>
</p>

#### Prediction on Bonn Dataset:
<p>
<img src="Documents/readme-images/bonnet-on-bonn.png" width="1080" height="240"/>
</p>

#### Metrics on Bonn Dataset:

![](Documents/readme-images/bonnet-metrics.png)

Here,label 0,1,2 are in order of Weed,Crop and Soil(i.e. R,G,B).


#### Real-time latency:  
Avg. 2.5 fps on i7 8th Gen + 4GB NVIDIA 940 MX.

#### Prediction on images from Surrounding Farm:
![img1](Documents/readme-images/prediction-on-realimage1.png)

![img2](Documents/readme-images/prediction-onr-realimage2.png)

