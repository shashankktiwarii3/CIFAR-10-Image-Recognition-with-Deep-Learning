# Image Classification on CIFAR-10 using Convolutional Neural Networks

##  Project Overview
This project is a **Computer Vision task** that demonstrates image classification using a **Convolutional Neural Network (CNN)** trained on the **CIFAR-10 dataset**.  
The CIFAR-10 dataset contains **60,000 32×32 color images** across **10 classes**: airplane, car, bird, cat, deer, dog, frog, horse, ship, and truck.  

The goal is to build, train, and evaluate a CNN that can classify unseen images into one of these categories.

---

##  Workflow
1. **Dataset & Preprocessing**  
   - Downloaded CIFAR-10 dataset  
   - Normalized image values (mean=0.5, std=0.5)  

2. **Model Architecture (CNN)**  
   - Conv2D → ReLU → MaxPooling  
   - Conv2D → ReLU → MaxPooling  
   - Fully connected layers → Output logits  

3. **Training**  
   - Loss Function: CrossEntropyLoss  
   - Optimizer: SGD (lr=0.001, momentum=0.9)  
   - Epochs: 5  

4. **Evaluation**  
   - Tested on 10,000 images  
   - Achieved accuracy: **42.95%** (with only 5 epochs, can improve with longer training or deeper models). 

[![Figure-1.png](https://i.postimg.cc/hvbQfrXv/Figure-1.png)](https://postimg.cc/kRGgHWFP)

---

## Results
- **Training Loss decreased** from **2.29 → 1.63** over 5 epochs.  
- **Accuracy:** ~43% on test dataset.  

### Example Predictions
- GroundTruth: `cat ship ship plane`  
- Predicted:  `cat ship ship ship`  



---

##  How to Run
1. Clone this repo:
   ```bash
   git clone https://github.com/yourusername/cifar10-cnn.git
   cd cifar10-cnn
   pip install torch torchvision matplotlib
2. Run 
```bash
python main.py