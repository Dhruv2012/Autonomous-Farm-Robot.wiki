We have implemented 2 models: **UNet** and **Bonnet** on 2 different datasets namely [CWFID](https://github.com/cwfid/dataset) & [Bonn](https://www.ipb.uni-bonn.de/data/sugarbeets2016/). These models were trained and tested using different loss functions on both datasets. All the versions can be viewed [here](https://drive.google.com/drive/folders/16wHizQLTrXTKt59O6-DNr-EGAphEu4b1?usp=sharing).

****NOTE:**** [Bonn Dataset](https://www.ipb.uni-bonn.de/data/sugarbeets2016/) contains samples with missing images. So, there is a need to remove such samples. We have listed these samples which contains missing images. The list can be accessed from [Bonn Dataset Analysis ](https://github.com/Dhruv2012/Autonomous-Farm-Robot/blob/master/Datasets(Git)/BoniRob%20dataset/Dataset%20Analysis).


For getting deeper insight of the module, access the entire project report [here](https://github.com/Dhruv2012/Autonomous-Farm-Robot/blob/master/Documents/Research%20Papers/Crop_Weed_Classification/1709.06764.pdf).

## Scripts
**real-time.py:** Provide the `path/to/model-weights` and `input: video_path/camera_src` as command line arguments. Use `-h` option in terminal for help regarding the command-line arguments.

- For prediction on video. Execute the below command. 
   
  `python real-time.py -m /path/to/model-weights -v /path/to/video` 

- For prediction on live camera feed. 
  
  `python real-time.py -m /path/to/model-weights -v src`
  
   Here,`src` is the port no. on which camera is connected. By default it is 0 for webcam.

**model.py:** Contains the model architectures for UNet and Bonnet.

**utils.py:** Contains various loss functions, utility functions such as loading models, printing and        
  plotting metrics, custom data generators, etc.

**predict.py:** Script for predicting images from a particular directory. Takes `path/to/model-weights`,`input_dir` and `output_dir`(for saving predicted images) as command-line arguments. Use `-h` option for help in the terminal.
 
- `python predict.py -i /path/to/input_dir -m /path/to/model-weights -r /path/to/output_dir` 

**pre-process.py:** Script for preprocessing the dataset.

**main.py** Script for training the model. You can select the model and dataset on which you want to train in the script itself.

## Conda Environment
- For setting up the environment download the yaml file of the environment from [here](https://github.com/Dhruv2012/my-conda-pip-envs/blob/master/yaml/tf-gpu.yaml).
- Now create conda environment from the yaml file using the following command.
  
  `conda env create -f tf-gpu.yaml`
 
##  Model Weights 
Final Weights of both the models can be accessed [here](https://drive.google.com/drive/folders/1F_i4jxr463Yl3o_adPDdFAqsYsR0dUDy?usp=sharing).
