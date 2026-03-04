# YOLOv8-MLD
This repository is the official open-source code for the paper "YOLOv8-MLD: A Lightweight Method for Weed Detection in Cornfields", implementing a lightweight improved model based on YOLOv8 (YOLOv8-MLD), which significantly enhances detection accuracy while maintaining the model's lightweight nature.

🚀 Main Contributions
YOLOv8-MLD is a lightweight weed detection model based on the improvement of YOLOv8, specifically designed for real-time weed identification in cornfield scenarios by unmanned aerial vehicles (UAVs). This work addresses the issue of the difficulty in balancing accuracy and efficiency when existing methods are deployed on edge devices. It proposes a systematic lightweight enhancement strategy from multiple perspectives, including attention mechanisms, multi-scale feature fusion, dynamic detection heads, loss functions, and model compression.

C2f-ML module: The C2f module with the introduction of the hybrid local channel attention (MLCA) reduces network parameters and computational redundancy while maintaining accuracy. 

ML-BiFPN Neck Network: Embed C2f-ML into the bidirectional feature pyramid network and add cross-layer connections between P2 and P3 to enhance the multi-scale feature fusion capability, especially for the detection of small targets. 

Task Dynamic Alignment Detection Head (TDADH): It achieves dynamic alignment and interaction between classification and localization tasks by using shared convolution and feature extractor (FE), and introduces deformable convolution DCNv2 to enhance localization accuracy. 

MPDIoU loss function: By replacing CIoU with the minimum point distance IoU loss, the convergence is accelerated and the performance of bounding box regression is improved. 

Model compression and distillation: By combining LAMP channel pruning and knowledge distillation, the model parameters are further compressed, and the inference speed is improved with almost no loss of accuracy.
