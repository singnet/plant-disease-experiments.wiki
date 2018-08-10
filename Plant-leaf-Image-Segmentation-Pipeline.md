Before we feed the plant image to be classified on the Plant Deasise Recognition Network [Here](https://github.com/singnet/plant-disease-experiments/tree/master/Plant_Disease_Detection_Benchmark_models). we need to segment them to avoid different background scenarios that the model is not trained for 
 


 ![](https://github.com/spMohanty/PlantVillage-Dataset/blob/master/raw/color/Apple___Cedar_apple_rust/0340baaa-e9cc-4c04-8f9b-c204180d9ae3___FREC_C.Rust%203805.JPG) <img src="https://image.ibb.co/iti46o/IMG_1421.jpg" width=256 height=256/>


_The image in the left shows the training image and the image in the right shows sample real life image_


To avoid this Problem we need to segment the desired image before the recognition process and to do that we have reviewed the following Approaches and the core idea is to do pixel wise classification on the plant leaf image .

The candidate models are 
* FCN8
* FCN32
* Simple Segnet
* VGG Segnet
* U-Net
* VGG U-Net

To test these Approaches we collected sample data set consisting of plant image and their respective markers as shown below.

<img src="https://github.com/spMohanty/PlantVillage-Dataset/blob/master/raw/color/Blueberry___healthy/008c85d0-a954-4127-bd26-861dc8a1e6ff___RS_HL%202431.JPG"/> <img src="https://image.ibb.co/n85vCT/008c85d0_a954_4127_bd26_861dc8a1e6ff_RS_HL_2431.jpg" width=256 height=256 />

but this approach completely  underperforms when the images we use have the real-time background . for example 

<img src="https://image.ibb.co/nGaLU8/IMG_1417.jpg" width=250 height=250 /> <img src="https://image.ibb.co/cmNdGo/IMG_20180709_154235.jpg" width=250 height=250 />

For this problem, we are thinking of labeling dataset manually

**Leaf segmentation based on vegetation color index**

We have implemented a segmentation technique based on vegetation color index to segment leaves from an image. This approach pretty much performs well with a single leaf in an image, even with infected leaves that have spots.

The main limitations of this approach are
* when an image contains more than one leaves, especially when the surrounding is full of leaves
* some images with very bad lighting on the leaves(too bright or too dark)

![Apple leaf infected with black rot](https://github.com/YaredTaddese/leaf-image-segmentation/blob/22830b97506e49e82b2ceb06a2d7704c3a645ec7/testing_files/apple_black_rot.JPG) ![Segmented apple leaf with black rot](https://github.com/YaredTaddese/leaf-image-segmentation/blob/22830b97506e49e82b2ceb06a2d7704c3a645ec7/testing_files/apple_black_rot_marked.JPG)  

     #in leaf-image-segmentation folder
     python3 segment.py 'some file or folder'


**Leaf Image Segmentation Based on SegNet**

This is A Deep Convolutional Encoder-Decoder Architecture for Image Segmentation.
it takes image and Mask as input and it generates mask from imput image.the preformance is dependant on given data

      #in leaf-image-segmentation-segnet folder
      python predict.py --save_weights_path=weights/ex1 --epoch_number=0 --test_images="data/dataset1/images_prepped_test/"  --output_path="data/predictions/" --n_classes=2
 


**Next Objectives**

- this algorithems only performs well on pictures with no plant pic on the backgroung . when that happens the algoithrm fails like the following . so our next objective is to solve that.


<img src=" https://preview.ibb.co/nebe5p/abc.jpg " width=250 height=250 /> <img src="https://preview.ibb.co/mwXVBU/abc_marked.jpg" width=250 height=250 />