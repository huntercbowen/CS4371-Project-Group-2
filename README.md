# CS 4371 - Team Project
**Group 2:** Axel Suarez, Hunter Bowen, John Mattes, Kai Jones, Kyle Haake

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

## Additional References

TODO: Find 2 papers and add them here.

**CICIoMT2024: A benchmark dataset for multi-protocol security assessment in IoMT by Sajjad Dadkhah, Euclides Carlos Pinto Neto, Raphael Ferreira, Reginald Chukwuka Molokwu, Somayeh Sadeghi, and Ali A. Ghorbani**: Our paper uses the CICIoMT 2024 dataset introduced in this paper to train and evaluate the CNN Model 

**Paper 2**: one representing contemporary work that acknowledges and builds upon the findings of the current paper

## Acknowledgements

We built our project on top of the work by **Alireza Mohammadi**, **Hosna Ghahramani**, **Seyyed Amir Asghari**, and **Medhi Aminian**. All credit for the original program goes to them. Here is a link to their original work: https://github.com/alirezamohamadiam/Securing-Healthcare-with-Deep-Learning-A-CNN-Based-Model-for-medical-IoT-Threat-Detection.
