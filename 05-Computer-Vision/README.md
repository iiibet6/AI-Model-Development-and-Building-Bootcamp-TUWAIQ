# Saudi Currency Detection Using YOLO26

<img width="1024" alt="Saudi Currency Detection Results" src="https://github.com/user-attachments/assets/b135e1aa-a4c7-4dfd-bf08-24adf21f426e" />

## Project Overview

An AI-powered computer vision project designed to recognize Saudi currency denominations, with the potential to support people with visual impairments in identifying banknotes more independently.

## The Problem

Identifying different banknote denominations can be challenging for people with visual impairments, potentially limiting their independence when handling cash and completing everyday financial transactions.

## Our Proposed Solution

We explore the use of Artificial Intelligence and Object Detection to recognize Saudi banknote denominations through images.

By leveraging YOLO26, the system detects and classifies banknotes, providing a foundation for future assistive applications that could integrate audio feedback to help visually impaired users identify currency denominations.

## Project Objectives

- Develop an AI-based system for detecting Saudi banknote denominations.
- Explore the effectiveness of YOLO26 in currency recognition.
- Compare different fine-tuning strategies to identify the best-performing model.
- Explore the potential of computer vision in developing accessible assistive technologies.

## Dataset

Saudi Currencies Dataset — Roboflow.

The dataset was prepared and cleaned for object detection, then divided into training, validation, and testing sets.

## Experimental Approaches

Three training strategies were implemented and compared:

1. **Transfer Learning (Feature Extraction)**
2. **Partial Fine-Tuning**
3. **Full Fine-Tuning**

## Model Evaluation

Performance was evaluated using:

- Precision
- Recall
- F1-Score
- mAP@50
- mAP@50-95

## Results

**Best Performing Approach: Partial Fine-Tuning**

- Best Validation mAP@50-95: 94.496%
- Test Precision: 99.18%
- Test Recall: 96.89%
- Test mAP@50: 96.81%
- Test mAP@50-95: 93.14%

Partial Fine-Tuning achieved the best validation mAP@50-95 among the three experimental approaches.

## Tools & Technologies

- Python
- PyTorch
- Ultralytics YOLO26
- Roboflow
- RunPod
- Computer Vision

## Project Team

- [Albatul Al-Rashdan](https://github.com/iiibet6)
- [Leen](https://github.com/Leensawq)
- [Lamees](https://github.com/userLamees)
