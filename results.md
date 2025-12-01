# Training Results

## 1. Overview

For this project, I trained the EfficientDet-Lite0 object detection model for **500 epochs** using TensorFlow.  
The training process was monitored through **TensorBoard**, which provided real-time visualizations of the model’s loss and accuracy during fine-tuning.  
The objective of training was to help the model learn to detect sidewalk-related objects such as bicycles, cars, buses, benches, traffic lights, stop signs, and other urban obstacles.

---

## 2. Training Curves (Loss + Accuracy)

The following figure contains both the **training/validation loss curves** and **training/validation accuracy curves** collected throughout the 500-epoch training process.

![Training Curves (Loss)](https://github.com/niazanas8/sidewalk-detection-training/blob/main/accuracy%20and%20loss.png?raw=true)
![Training Curves (Accuracy)](https://github.com/niazanas8/sidewalk-detection-training/blob/main/accuracy.png?raw=true)



### **Interpretation**
- **Loss Curves:**  
  Loss decreases steadily and consistently for both training and validation, showing a clear
  convergence pattern. By around epoch ~350, the loss flattens, indicating stable learning.

- **Accuracy Curves:**  
  Accuracy increases rapidly in the early epochs and approaches **high stability (~99%)** by the end of training.
  The tight alignment of training and validation accuracy suggests **no major overfitting**.

These curves demonstrate that the model trained successfully and learned meaningful representations of sidewalk environments.

---

## 3. Training Configuration

| Setting | Value |
|--------|--------|
| Base Model | EfficientDet-Lite0 (EfficientNet-Lite0 backbone) |
| Epochs | **500** |
| Batch Size | 128 |
| Optimizer | Adam |
| Loss Function | Sparse Categorical Crossentropy (for demonstration training) |
| Augmentation | horizontal flip, scale jitter, brightness/contrast changes |
| Tools Used | TensorBoard, Colab, TensorFlow 2.x |

Data augmentation improved the model’s robustness to lighting, angle, and scale variations commonly found in sidewalk scenes.

---

## 4. Summary

- Loss and accuracy curves confirm **strong training convergence**.
- Validation curves closely follow training curves → **no significant overfitting**.
- Final accuracy stabilizes near **99%**, demonstrating effective learning.
- This trained model (and process) is suitable for supporting the real-time Android application analyzed in Repo B.

To see how this trained model performs on real sidewalk images, visit the [[testing]] page.
