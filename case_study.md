# Monocular Depth Estimation Using YOLO26n-Depth: Fine-Tuning and Comparative Evaluation

## 1. Background of the Study

Understanding an indoor environment requires more than knowing what it contains. It also requires knowing how its objects and surfaces are arranged in space. An ordinary RGB image only provides the appearance of objects without directly showing their distance from the camera. To address this limitation, depth estimation is used to determine the distance of objects and surfaces within an environment. One approach is monocular depth estimation, which uses a single RGB image to generate a depth map through deep learning.

This study focuses on developing and evaluating a YOLO26n-based monocular depth estimation model using the NYU Depth V2 dataset, which contains indoor images paired with their corresponding depth maps. By fine-tuning YOLO26n-Depth and comparing it with its pretrained version and Depth Anything V2-S, the study aims to assess their ability to accurately estimate depth and represent the spatial structure of indoor environments.

### 1.1 Computer Vision

Computer vision is a subfield of Artificial Intelligence (AI) that enables computers to interpret, process, and analyze visual information obtained from images and videos. Through machine learning and deep learning techniques, computer vision systems can identify patterns, recognize objects, and extract meaningful information from visual data (Caballar & Stryker, 2025).

The computer vision process generally involves several stages, beginning with image acquisition, where visual data is collected using cameras or imaging devices. The acquired images undergo preprocessing to improve their quality and prepare them for analysis. During feature learning, the system identifies relevant visual patterns, which are then used during model training. Finally, the trained model performs inference by analyzing new images and generating predictions (Brooks, 2026).

Computer vision has become an important technology in various fields, including healthcare, transportation, security, and robotics. Examples include facial recognition, medical image analysis, and autonomous driving. These applications demonstrate the ability of computer vision to perform tasks that require the interpretation of visual information.

Despite these capabilities, identifying objects and interpreting their appearance may not provide sufficient information about the physical environment. For instance, recognizing a chair in an image does not automatically determine how far the chair is from the camera. This limitation highlights the importance of depth estimation, which allows computer vision systems to obtain additional spatial information from visual inputs.

### 1.2 Depth Estimation

While computer vision enables systems to interpret visual information, different tasks allow them to understand specific aspects of an image. One example is object detection, which focuses on identifying objects present in an image and determining their locations. However, identifying an object's presence and location does not necessarily provide information about its distance from the camera. This is where depth estimation becomes important. Unlike object detection, which identifies and locates objects, depth estimation focuses on determining the distance of objects and surfaces from the camera (Roboflow, 2026). Thus, it provides additional spatial information that allows computer vision systems to understand not only what is present in an image but also how far objects are from the camera.

When combined with object detection, depth estimation can support various real-world applications. According to Emergent (n.d.), these include advanced driver-assistance systems, where distance estimation helps assess collision risks and maintain safe spacing between vehicles; 3D scanning and reconstruction, which allow digital representations of rooms, products, and buildings to be created; and assistive technologies, such as smart canes that help visually impaired individuals identify obstacles in their surroundings. These applications demonstrate how depth estimation adds spatial awareness to two-dimensional visual data, supporting safer navigation, distance measurement, and environmental understanding. One approach to achieving this is monocular depth estimation, which predicts depth information using only a single RGB image.

### 1.3 Monocular Depth Estimation

Monocular depth estimation is a computer vision approach that predicts the distance of objects and surfaces using only a single RGB image. Unlike stereo depth estimation, which uses two camera views to calculate depth based on their visual differences, monocular depth estimation analyzes visual characteristics within one image to infer spatial relationships (Roboflow, 2026).

Through deep learning, a model can learn depth-related visual patterns, including object size, perspective, texture, and spatial relationships. These characteristics allow the model to distinguish regions that are relatively closer to or farther from the camera. The predicted depth information is then represented through a depth map.

One of the advantages of monocular depth estimation is that it does not require a stereo camera configuration. This makes it suitable for applications involving standard cameras and existing RGB image collections. NVIDIA (2026) discusses monocular and stereo depth estimation as different approaches with distinct input and implementation requirements.

In this study, monocular depth estimation is applied to indoor RGB images from the NYU Depth V2 dataset. A deep learning model will be trained to predict depth maps from individual RGB images. Its predictions will then be compared with the corresponding ground-truth depth maps to assess how accurately the model estimates the spatial structure of indoor environments.

### 1.4 Depth Maps

A depth map is a visual representation of the estimated distance between objects or surfaces and the camera. Unlike an ordinary RGB image, which contains color information, a depth map assigns a depth value to each pixel, representing its estimated distance within a scene (Roboflow, 2026).

Depth maps are commonly displayed using grayscale or color-based visualizations. In a conventional grayscale representation, brighter and darker pixel values may indicate different depth ranges. However, the specific brightness-to-distance relationship depends on the visualization method being used (Maxon, n.d.).

Depth information can also be represented according to its intended application. Relative depth describes the distance relationships between different objects or regions without necessarily providing exact physical measurements. Metric depth, on the other hand, represents estimated distances using physical units, such as meters. Depth representations can also emphasize sharp transitions between objects and surfaces, helping distinguish boundaries and occlusions (Emergent, n.d.).

For this study, depth maps serve as the primary output of the monocular depth estimation model. The predicted depth maps will be compared with the corresponding ground-truth maps from the NYU Depth V2 dataset. This comparison will provide a basis for evaluating the model's ability to reproduce the spatial information contained in the reference data.

### 1.5 NYU Depth V2 Dataset

The NYU Depth V2 dataset is a collection of indoor images used for computer vision research. It contains RGB images and their corresponding depth maps, showing different indoor environments such as rooms and other living spaces.

The RGB images provide the visual information used as input, while the corresponding depth maps serve as the reference for the expected depth values. These references are important because they allow the model to learn the relationship between an image's appearance and the distance of objects within it.

This dataset is suitable for the study because it provides paired RGB images and depth maps. Using these images, the researchers can train a model to predict depth from a single RGB image and compare its predictions with the actual depth information provided by the dataset.

### 1.6 YOLO26n-Depth

YOLO26 is part of the YOLO family of models, which has been extended to support different computer vision tasks, including depth estimation. In particular, YOLO26n-Depth is designed to estimate the distance of objects and surfaces from a single RGB image. According to Kokalj (2026), a YOLO26 Depth model produces a dense depth map with the same height and width as the input image, where each pixel represents an estimated distance from the camera to the corresponding point in the scene. This allows the model to perform monocular depth estimation using an ordinary camera without requiring multiple camera views.

The YOLO26n-Depth model is relevant to this study because it provides a lightweight approach to estimating depth from single images. Its pretrained weights can also be fine-tuned using the NYU Depth V2 dataset to adapt the model’s depth estimation performance and compare its results with the original pretrained model and Depth Anything V2-S.

## 2. Statement of the Problem

The study addresses the limitation of ordinary RGB images in providing explicit depth information about objects and surfaces in an environment. The problem is broken down into three parts:

1. **Lack of depth information:** Ordinary RGB images provide visual appearance but do not explicitly indicate the distance of objects and surfaces from the camera.
2. **Limited spatial understanding:** Without depth information, computer vision systems may have difficulty interpreting the spatial relationships and structure of an environment.
3. **Need for monocular depth estimation:** There is a need to develop a deep learning model that can estimate depth maps using only a single RGB image, without requiring multiple camera views or specialized depth sensors.

## 3. Objectives of the Study

The general goal of this study is to develop and evaluate a YOLO26n-based monocular depth estimation model using the NYU Depth V2 dataset. Specifically, the study aims to:

1. **Model Fine-Tuning:** To fine-tune YOLO26n-depth using the NYU Depth V2 training dataset.
2. **Depth Map Generation:** To generate depth map predictions using pretrained YOLO26n, fine-tuned YOLO26n-depth, and Depth Anything V2-S.
3. **Model Performance Comparison:** To compare the depth estimation performance of the three models using established metrics on the NYU Depth V2 Eigen test set.

## 4. Methodology

### 4.1 Overall Workflow

The study fine-tuned YOLO26n-depth on NYU Depth V2 and compared it with two pretrained models. Figure 1 shows the process from data preparation to evaluation.

![Figure_1](figure_1.png)

**Figure 1.** Overall Workflow for YOLO26n-depth Fine-Tuning and Model Evaluation

### 4.2 Dataset and Preprocessing

The study used the NYU Depth V2 dataset of indoor scenes (Silberman et al., 2012), in the packaged version provided by Ultralytics. It contains 795 training and 654 test pairs of RGB images and depth maps.

**Table 1.** Distribution of the NYU Depth V2 Dataset Used in the Study

| Subset | Images | Purpose |
|---|---:|---|
| Training | 695 | Updating model weights |
| Validation | 100 | Monitoring training and calibrating output scale |
| Test (Eigen Split) | 654 | Final comparison of all models |

The 795 training images were shuffled with a fixed seed (0) before being divided into training and validation tests. The test set was not used for training or calibration.

Preprocessing and augmentation includes the following:

- **Depth Conversion:** Depth maps stored as 16-bit PNG files were divided by the dataset’s depth scale to obtain meters.
- **Input Size:** Images were resized to the 768-pixel input setting for YOLO26n-depth. Depth Anything V2-S used its own image processor.
- **Training Augmentation:** HSV color jitter (0.015, 0.7, 0.4), translation (0.1), scaling (0.5), horizontal flipping (probability 0.5), and mosaic, which was turned off for the last 10 epochs.
- **Additional Augmentation:** Blur, median blur, grayscale, and CLAHE, each with probability 0.01.

### 4.3 Models and Architecture

The main model, YOLO26n-depth, is a convolutional neural network (CNN) that predicts a depth value for each pixel from one RGB image. It has three main parts:

- **Backbone:** Extracts visual features using convolution and C3k2 blocks, followed by SPPF and C2PSA (attention) modules.
- **Neck:** Combines features from different scales through upsampling, concatenation, and C3k2 blocks.
- **Depth Head:** Uses the three resulting feature scales to produce a dense depth map.

**Table 2.** Summary of Models Used in the Study

| Model | Training Used in This Study | Output | Parameters (M) |
|---|---|---|---:|
| YOLO26n-depth, pretrained | None on NYU Depth V2 | Depth | 6.35 |
| YOLO26n-depth, fine-tuned | 695 NYU images | Depth | 5.17 |
| Depth Anything V2-S | None on NYU Depth V2 | Relative inverse depth | 24.79 |

Depth Anything V2-S is a transformer-based model, with a DINOv2 small encoder and a DPT decoder. It served as a larger reference model.

### 4.4 Fine-Tuning Procedure

Fine-tuning started from the pretrained `yolo26n-depth.pt` weights and ran for 20 epochs, with all layers trainable.

**Table 3.** YOLO26n-Depth Fine-Tuning Configuration

| Hyperparameter | Value |
|---|---:|
| Epochs | 20 |
| Batch size | 16 |
| Image size | 768 |
| Optimizer | AdamW |
| Initial learning rate | 0.0001 |
| Final learning rate factor | 0.01 |
| Momentum | 0.937 |
| Weight decay | 0.0005 |
| Warmup | 3 epochs |
| Loss weights | Log-depth loss 1.0; gradient loss 0.5 |
| Mixed precision | Enabled |
| Random seed | 0 |

The weights from the final epoch were kept instead of the best validation checkpoint. This avoids choosing a model based on noisy scores from only 100 images. A scale-only calibration of the depth output was then fitted on the validation set.

Training ran on Google Colab with an NVIDIA L4 GPU, using Ultralytics 8.4.235, PyTorch 2.14.1, and Transformers 5.24.1.

### 4.5 Evaluation

All three models were evaluated by the same code on the 654 test images at 480 × 640 resolution. The standard Eigen crop was applied, and only ground-truth depths between 0.001 m and 10 m were counted. No test-time augmentation was used. Metrics were computed per image and then averaged.

**Table 4.** Evaluation Metrics Used in the Study

| Metric | What It Measures | Better |
|---|---|---|
| δ1, δ2, δ3 | Share of pixels within a ratio of 1.25, 1.25², 1.25³ of the true depth | Higher |
| AbsRel | Average error relative to the true depth | Lower |
| RMSE | Root mean squared error in meters | Lower |
| SILog | Error that discounts overall scale differences | Lower |
| log10 | Average error in log depth | Lower |

Because Depth Anything V2-S predicts relative depth, predictions were aligned with the ground truth in three ways:

**Table 5.** Depth Alignment Procedures Used in the Study

| Alignment | Procedure | Applied To |
|---|---|---|
| Affine | Least-squares scale and shift in inverse depth, per image | All three models |
| Median | Scaling by the ratio of median depths, per image | Both YOLO models |
| Raw | No alignment, measuring accuracy in actual meters | Both YOLO models |

Affine alignment is the basis for comparing all three models. The median-alignment metric code was checked against Ultralytics' own implementation on 20 images.

Efficiency was compared using parameter count, GFLOPs, and median inference time. Timing used batch size 1 on the same GPU and excluded preprocessing and postprocessing.

## 5. Results and Discussion

The three models were evaluated using 654 test images from the NYU Depth V2 dataset to compare their performance in monocular depth estimation. The evaluation focused on depth accuracy, prediction error, and computational efficiency. A live demonstration was also conducted to showcase the model's depth estimation process using an RGB image and its corresponding depth map prediction. Figure 2 shows the model demonstration.

![Live Demonstration of the Monocular Depth Estimation Model](live-demo.png)

**Figure 2.** Live Demonstration of the Monocular Depth Estimation Model

**Table 6.** Comparison of Depth Estimation Performance

| Model | δ1 | AbsRel ↓ | RMSE ↓ |
|---|---:|---:|---:|
| YOLO26n-Depth (Pretrained) | 0.8697 | 0.1125 | 0.4523 |
| YOLO26n-Depth (Fine-tuned) | 0.8921 | 0.1032 | 0.4252 |
| Depth Anything V2-S | 0.9554 | 0.0618 | 0.2979 |

The results show that fine-tuning improved the performance of YOLO26n-Depth compared with its original pretrained version. Its δ1 score increased from 0.8697 to 0.8921, while its AbsRel ↓ decreased from 0.4523 to 0.4252. These improvements indicate that the model became more effective at estimating depth after learning from the NYU Depth V2 training images.

Among the three models, Depth Anything V2-S achieved the highest overall performance, obtaining a δ1 score of 0.9554, an AbsRel ↓ of 0.0618, and an RMSE ↓ of 0.2979. These results indicate that it produced more accurate depth predictions than both versions of YOLO26n-Depth. However, its higher accuracy also comes with greater computational requirements.

**Table 7.** Comparison of Model Efficiency

| Model | Parameters | GFLOPs | Inference Time (ms) |
|---|---:|---:|---:|
| YOLO26n-Depth (Pretrained) | 0.8697 | 0.1125 | 0.4523 |
| YOLO26n-Depth (Fine-tuned) | 0.8921 | 0.1032 | 0.4252 |
| Depth Anything V2-S | 0.9554 | 0.0618 | 0.2979 |

In terms of efficiency, fine-tuned YOLO26n-Depth had the lowest reported parameter count and fastest inference time among the three models. It processed an image approximately 10 milliseconds, compared with 25.3 milliseconds for Depth Anything V2-S. This demonstrates the advantage of using a lightweight model when processing speed and computational resources are important.

Overall, the findings show that fine-tuning positively improved YOLO26n-Depth’s performance, although it did not achieve the highest accuracy. Depth Anything V2-S provided the most accurate depth predictions, while YOLO26n-Depth offered a more efficient alternative. This highlights the importance of considering both prediction accuracy and computational efficiency when selecting a model for monocular depth estimation.

## 6. Conclusion and Reflection

The study successfully fine-tuned and evaluated YOLO26n-Depth for monocular depth estimation using the NYU Depth V2 dataset. The results demonstrated that fine-tuning improved the model’s performance compared with its original pretrained version. However, Depth Anything V2-S achieved the highest depth estimation accuracy, while YOLO26n-Depth showed advantages in inference speed and computational efficiency.

Through this study, the researchers gained a better understanding of how deep learning can be applied to computer vision, particularly in predicting depth information from a single RGB image. It also highlighted the importance of proper dataset preparation, model fine-tuning, and evaluation in improving prediction performance.

Despite the improvements, the study was limited by the relatively small training and validation sets and its focus on indoor environments. Future improvements could include using more training images, experimenting with additional training configurations, and testing the models on more diverse environments. These improvements may help enhance depth estimation accuracy and expand the potential applications of monocular depth estimation in areas such as navigation, robotics, and assistive technologies.

## References

Brooks, R. (2026, December 6). What is computer vision? How it works, real-world examples and careers. Abertay University. https://online.abertay.ac.uk/what-is-computer-vision/

Caballar, R. D., & Stryker, C. (2025, September 17). What is computer vision? IBM. https://www.ibm.com/think/topics/computer-vision

Emergent. (n.d.). Depth estimation. https://emergent.sh/glossary/depth-estimation

Kokalj, E. (2026, May 28). What is YOLO26-Depth? Monocular depth estimation. Roboflow. https://roboflow.com/blog/what-is-yolo-depth

Maxon. (n.d.). Depth maps and their use. Red Giant User Guides. https://help.maxon.net/rg/en-us/Content/html/01-Depth-Generator_depth-maps-use.html

Morphic. (2026, October 29). Depth map. https://morphic.com/3d-glossary/depth-map

NVIDIA. (2026, October 19). Depth estimation: Monocular and stereo. TAO Toolkit. https://docs.nvidia.com/tao/tao-toolkit/latest/text/cv_finetuning/pytorch/depth_estimation/index.html

Roboflow. (2026, April 3). What is depth estimation in computer vision? https://roboflow.com/blog/depth-estimation-in-computer-vision

Silberman, N., Hoiem, D., Kohli, P., & Fergus, R. (2012). Indoor segmentation and support inference from RGBD images. In *Computer Vision – ECCV 2012* (pp. 746–760). https://cs.nyu.edu/~fergus/datasets/nyu_depth_v2.html
