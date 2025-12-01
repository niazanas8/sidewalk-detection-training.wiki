# Training Results

## 1. Overview
We trained / fine-tuned an EfficientDet-Lite0 model using TensorFlow 2.x.  
Training was monitored using TensorBoard, tracking loss and accuracy curves over epochs.

The model converged smoothly with consistent validation performance.

---

## 2. Loss Curve
![Loss Curve](../loss.png)

**Interpretation:**
- Loss decreases steadily from early epochs.
- Validation loss follows similar trend.
- No major overfitting visible.

---

## 3. Accuracy Curve
![Accuracy Curve](../accuracy.png)

**Interpretation:**
- Accuracy improves rapidly during the first epochs.
- Validation accuracy stays aligned with training accuracy.
- Converges near 0.99, indicating strong learning stability.

---

## 4. Summary
The training behavior indicates:
- Stable convergence  
- No significant overfitting  
- Ready for deployment in mobile application  
