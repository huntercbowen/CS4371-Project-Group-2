# CS 4371 - Team Project
**Group 2:** Axel Suarez, Hunter Bowen, John Mattes, Kai Jones, Kyle Haake

## Original Research Overview
This project is based on the research paper Securing Healthcare with Deep Learning: A CNN-Based Model for Medical IoT Threat Detection by Mohammadi et al. (2024). In the original paper they developed  and trained a Convolutional Neural Network (CNN) on the CICIoMT2024 dataset to attempt to correctly classify malicious network traffic within IoMT environments, which achieved a classification accuracy of approximately 99%.

Our project builds upon this study by deliberately withholding selected attack categories from the dataset the model is trained on to evaluate the model's ability to generalize to unfamiliar attacks. We investigate through multiple experiments, whether the model can recognize unseen network traffic as malicious despite having zero prior training on those specific attack types.

## Getting Started

### Prerequisites

* conda
* Python 3.12.*
* pip (install via conda)

### Installation

#### Make a new virt env:

`conda create --name myenv`

#### Clone the repository:

`git clone https://github.com/huntercbowen/CS4371-Project-Group-2.git`

#### Install dependencies:

`cd CS4371-Project-Group-2`

`conda activate myenv`

`pip install -r requirements.txt`

## Usage

#### First change directory to "src":

`cd CS4371-Project-Group-2/src`

#### To run the project as intended:

`git switch main`

`python3 cli.py`

* Depending on your operating system, user either "python" (Windows) or "python3" (MacOS/Linux) for the above command

#### To run the demo version:

`git fetch origin`

`git switch demo`

`python3 cli.py`

* Depending on your operating system, user either "python" (Windows) or "python3" (MacOS/Linux) for the above command

#### Commands:

* Enter `1` to list all attack types that you can choose to hide

* Enter `2` to actually select an attack type to hide

* Enter `0` to exit the program

#### Output:

* For each run, Accuracy, Precision, Recall, F1 score, and Detection Rate are appended to the `metrics.csv` file found in `CS4371-Project-Group-2/results/csv`

* For each run, a new bar chart and confusion matrix for the *class prediction breakdown* can be found in `CS4371-Project-Group-2/results/graphs`

## Our Contributions

We created a CLI tool to make the process of hiding specific training data from the CNN model easier for users. Instead of having to manually pull `.csv` files from the `CS4371-Project-Group-2/data/train` directory, the CLI tool creates and uses a `.../data/.temp` directory for temporary storage of the withheld training data.

We created a `.../results/csv/metrics.csv` file to store the Accuracy, Precision, Recall, F1 score, and Detection Rate for each run of the program for later comparison.


We added functionality to produce matplotlib *bar charts* and *confusion matrices* that visually show the class breakdown of predictions that the model made for the instances of test data rows that are of the class type that was hidden. These graphs are stored in `.../results/graphs/`.

## Detection Rates

![Detection Rate Comparison](results/graphs/detection-comparison.png)

## Individual Attack Results

| Attack Type | Prediction Breakdown | Confusion Matrix |
|:---|:---:|:---:|
| **DDoS-ICMP** | <img src="results/graphs/DDoS-ICMP_2026-11-29_16-20.png" width="450"> | <img src="results/graphs/confusion_matrix_2026-11-29_16-11.png" width="450"> |
| **DDoS-SYN** | <img src="results/graphs/DDoS-SYN_2026-11-29_18-22.png" width="450"> | <img src="results/graphs/confusion_matrix_2026-11-29_18-10.png" width="450"> |
| **DDoS-TCP** | <img src="results/graphs/DDoS-TCP_2026-11-29_17-35.png" width="450"> | <img src="results/graphs/confusion_matrix_2026-11-29_17-16.png" width="450"> |
| **DDoS-UDP** | <img src="results/graphs/DDoS-UDP_2026-11-29_18-51.png" width="450"> | <img src="results/graphs/confusion_matrix_2026-11-29_18-34.png" width="450"> |
| **DoS-ICMP** | <img src="results/graphs/DoS-ICMP_2026-11-30_16-16.png" width="450"> | <img src="results/graphs/confusion_matrix_2026-11-30_16-12.png" width="450"> |
| **DoS-SYN** | <img src="results/graphs/DoS-SYN_2026-11-30_20-03.png" width="450"> | <img src="results/graphs/confusion_matrix_2026-11-30_20-03.png" width="450"> |
| **DoS-TCP** | <img src="results/graphs/DoS-TCP_2026-11-28_23-29.png" width="450"> | <img src="results/graphs/confusion_matrix_2026-11-28_23-29.png" width="450"> |
| **DoS-UDP** | <img src="results/graphs/DoS-UDP_2026-11-28_22-29.png" width="450"> | <img src="results/graphs/confusion_matrix_2026-11-28_22-29.png" width="450"> |
| **MQTT-DDoS-Connect_Flood** | <img src="results/graphs/MQTT-DDoS-Connect_Flood_2026-11-29_11-35.png" width="450"> | <img src="results/graphs/confusion_matrix_2026-11-29_11-12.png" width="450"> |
| **Recon-Port_Scan** | <img src="results/graphs/Recon-Port_Scan_2026-11-29_12-30.png" width="450"> | <img src="results/graphs/confusion_matrix_2026-11-29_12-28.png" width="450"> |



## Additional References

**CICIoMT2024: A benchmark dataset for multi-protocol security assessment in IoMT by Sajjad Dadkhah, Euclides Carlos Pinto Neto, Raphael Ferreira, Reginald Chukwuka Molokwu, Somayeh Sadeghi, and Ali A. Ghorbani**: The paper by Mohammadi et al. (2024) uses the CICIoMT 2024 dataset introduced in this paper to train and evaluate the CNN Model.

* [Link to paper](https://www.sciencedirect.com/science/article/pii/S2542660524002920)

**An Improved CNN-LSTM Based Intrusion Detection System for IoT Networks by Mohammad T. Ikhlas, Pohanyar K. Khil, Malik M. Aslam, and Muhammad K. Shahzad**: Extended the CNN model built by Mohammadi et al. (2024) by adding an LTSM layer, so the model can learn patterns in network traffic over time. They reported achieving higher accuracy than the results from the original CNN.

* [Link to paper](https://arxiv.org/abs/2606.05776)

## Acknowledgements

We built our project on top of the work by **Alireza Mohammadi**, **Hosna Ghahramani**, **Seyyed Amir Asghari**, and **Medhi Aminian**. All credit for the original program goes to them. Here is a link to their original work: [Link to original GitHub repository](https://github.com/alirezamohamadiam/Securing-Healthcare-with-Deep-Learning-A-CNN-Based-Model-for-medical-IoT-Threat-Detection).

The README for the original project can be found in `CS4371-Project-Group-2/docs/UPSTREAM_READMD.md`.
