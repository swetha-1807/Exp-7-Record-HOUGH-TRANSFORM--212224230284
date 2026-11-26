# Exp-7-Record-HOUGH-TRANSFORM--212224230284

## NAME : SWETHA K
## REGISTER NUMBER : 212224230284

## Aim
To implement a basic lane detection pipeline using OpenCV by completing missing code segments at specified locations.

## Learning Objective
Understand each stage of image processing

Learn how to build a complete computer vision pipeline

Practice writing code in guided sections

## Software Used

Anaconda – Python 3.7

Jupyter Notebook / VS Code

OpenCV (cv2)

NumPy

Matplotlib

## Program
```
import cv2
import numpy as np
import matplotlib.pyplot as plt

image = cv2.imread(r"C:\Users\admin\Downloads\my photo dipt.jpeg")

gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  
plt.title("Input Image")
plt.axis('off')

plt.imshow(gray_image, cmap='gray')
plt.title("Grayscale Image")
plt.axis('off')

edges = cv2.Canny(gray_image, 50, 150)

plt.imshow(edges, cmap='gray')
plt.title("Canny Edge Detector")
plt.axis('off')

lines = cv2.HoughLinesP(edges, 1, np.pi / 180, 100, minLineLength=50, maxLineGap=10)

for line in lines:
    x1, y1, x2, y2 = line[0]  
    cv2.line(image, (x1, y1), (x2, y2), (0, 255, 0), 2)

plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  
plt.title("Result of Hough Transform")
plt.axis('off')
```
## Output

## Original image

<img width="827" height="628" alt="image" src="https://github.com/user-attachments/assets/39ee108f-352f-4b2b-814d-8fc608e09004" />

## Grayscale image

<img width="835" height="636" alt="image" src="https://github.com/user-attachments/assets/cf08ea6d-0d28-4987-888c-93875300aeea" />

## Canny Edge Detector image

<img width="850" height="637" alt="image" src="https://github.com/user-attachments/assets/68c70e61-1572-4635-8398-10513bed73d8" />


## Hough Transform image

<img width="832" height="637" alt="image" src="https://github.com/user-attachments/assets/417c9fec-c845-407a-b8af-e6f7fead6b1b" />


## Result
Thus, the lane detection pipeline is successfully implemented by completing the missing code sections. The system detects and highlights lane lines effectively.

