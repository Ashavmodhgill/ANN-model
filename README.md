# Artificial Neural Network (ANN) Regression Model

This repository contains a PyTorch implementation of an Artificial Neural Network (ANN) built to perform regression analysis on combined cycle power plant performance data.

## 📌 Overview
The goal of this project is to predict the net hourly electrical energy output ($PE$) of a power plant using environmental features such as temperature, ambient pressure, relative humidity, and exhaust vacuum. 

## 📁 Repository Structure
* **`ANN_Regression.ipynb`**: Jupyter notebook containing data preprocessing, model architecture definition, training loop, evaluation metrics, and visualization.
* **`powerplant_data.csv`**: Dataset containing ambient variables and power plant electrical output.
* **`best_model.pt`**: Saved PyTorch model checkpoint containing the trained weights of the best-performing iteration.
* **`.gitignore`**: Configuration file specifying untracked files to ignore in Git.

## 🛠️ Dataset Features
* **AT**: Ambient Temperature
* **V**: Exhaust Vacuum
* **AP**: Ambient Pressure
* **RH**: Relative Humidity
* **PE**: Net hourly electrical energy output (Target Variable)

## 🚀 Getting Started

### Prerequisites
Ensure you have Python 3.8+ installed along with the required dependencies:

```bash
pip install torch numpy pandas scikit-learn matplotlib
