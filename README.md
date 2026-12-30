Privacy-Preserving Federated Learning for ECG Arrhythmia Classification
An ECG Arrhythmia Classification Project Using 1D-CNN and Federated Averaging (FedAvg)
1. Project Overview
This project explores Federated Learning (FL) for Electrocardiogram (ECG) arrhythmia classification using a One-Dimensional Convolutional Neural Network (1D-CNN).
Federated Learning allows multiple clients to train a shared machine learning model without directly sharing their local training data. In this project, Federated Averaging (FedAvg) is used to aggregate model updates from participating clients.
The main focus is to study model performance under IID and Non-IID data distributions.
2. Objectives
•	Develop an ECG arrhythmia classification model using 1D-CNN.
•	Implement Federated Learning using the FedAvg algorithm.
•	Simulate multiple clients with distributed ECG data.
•	Compare IID and Non-IID data distribution scenarios.
•	Evaluate model performance using standard classification metrics.
•	Analyze training and testing performance through graphs and confusion matrices.
3. Methodology
The experimental workflow consists of the following steps:
1.	ECG dataset preparation and preprocessing.
2.	Distribution of training data among multiple clients.
3.	Creation of IID and Non-IID client data settings.
4.	Local model training using 1D-CNN.
5.	Aggregation of client model updates using FedAvg.
6.	Global model evaluation.
7.	Performance comparison and visualization.
Federated Averaging (FedAvg)
FedAvg combines locally trained model parameters from participating clients to update a global model.
The clients train locally, and their model updates are aggregated to improve the shared model.
4. Experimental Scenarios
IID Scenario: Data is distributed among clients with approximately similar class distributions.
Non-IID Scenario: Clients receive data with different class distributions to simulate heterogeneous real-world data.
Both scenarios are evaluated to understand how data distribution affects federated model performance.
5. Performance Evaluation
The project uses the following evaluation metrics:
•	Accuracy
•	Precision
•	Recall
•	Macro F1-score
•	Confusion Matrix
•	Training Loss
•	Testing Accuracy
These metrics help evaluate classification performance and compare the IID and Non-IID experiments.
6. Results and Visualizations
![Client Distribution](client_distribution.png)
![Confusion Matrices](confusion_matrices.png)
![Testing Accuracy](curve_test_acc.png)
![Testing Macro F1](curve_test_macro_f1.png)
![Training Loss](curve_train_loss.png)
![Data Overview](data_overview.png)
![Final Comparison](final_comparison.png)

7. Repository Structure
ECG-Arrhythmia-Federated-Learning/
│
├── README.md
├── .gitignore
├── ECG_Federated_Learning (1).ipynb
│
├── client_distribution.png
├── confusion_matrices.png
├── curve_test_acc.png
├── curve_test_macro_f1.png
├── curve_train_loss.png
├── data_overview.png
└── final_comparison.png
8. Technologies Used
•	Python
•	Jupyter Notebook
•	PyTorch
•	NumPy
•	Pandas
•	Matplotlib
•	Scikit-learn
9. Privacy Considerations
Federated Learning is used to simulate decentralized model training, where clients train using their local data partitions and share model updates instead of directly sharing raw training samples.
Note: This implementation does not claim formal Differential Privacy or Secure Aggregation unless those mechanisms are separately implemented and evaluated.
10. Conclusion
•	This project investigates the use of Federated Learning for ECG arrhythmia classification using a 1D-CNN model and the FedAvg algorithm.
•	By comparing IID and Non-IID data distributions, the project examines how data heterogeneity influences federated learning performance.
•	The experimental results and visualizations provide insights into the potential of Federated Learning for privacy-aware healthcare machine learning.

Prepared by: Ashikur Rahman 
Program: MSc in ICT

