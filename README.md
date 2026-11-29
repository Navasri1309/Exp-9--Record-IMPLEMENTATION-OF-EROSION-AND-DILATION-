# Exp-9--Record-IMPLEMENTATION-OF-EROSION-AND-DILATION

### NAME : NAVASRI B
### REG NO : 212225230196

## Aim
To write a Python program using OpenCV to perform morphological operations such as Erosion and Dilation on an image.

## Software Required
* Anaconda – Python 3.7
* Jupyter Notebook / VS Code
* OpenCV (cv2)
* NumPy
* Matplotlib
## Algorithm

### Step 1: Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2: Create a blank image using NumPy.

### Step 3: Insert text onto the image using OpenCV's text drawing function.

### Step 4: Display the original input image.

### Step 5: Create a structuring element (kernel) of suitable size.

### Step 6: Image Erosion

* Apply erosion using the created kernel.
* Remove pixels from the boundaries of foreground objects.
* Display the eroded image.
### Step 7: Image Dilation

* Apply dilation using the same kernel.
* Add pixels to the boundaries of foreground objects.
* Display the dilated image.
### Step 8: Compare the original, eroded, and dilated images.

## Program :

```
import cv2
import numpy as np
import matplotlib.pyplot as plt
```
```
# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)
```
```
# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'Navasri', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)
```
```
# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input image with text")
plt.axis('off')
```
```
# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)
```
```
# Apply erosion (shrinking effect)
eroded_image = cv2.erode(image, kernel, iterations=1)
```
```
# Display the eroded image
plt.imshow(cv2.cvtColor(eroded_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Eroded Image")
plt.axis('off')
```
```
# Apply dilation (expanding effect)
dilated_image = cv2.dilate(image, kernel, iterations=1)
```
```
# Display the dilated image
plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Dilated Image")
plt.axis('off')
```


## Output :

### 1. Original Image:

<img width="610" height="443" alt="image" src="https://github.com/user-attachments/assets/794291fa-e123-48d8-904e-232fab325121" />


### 2. Erosion

<img width="595" height="460" alt="image" src="https://github.com/user-attachments/assets/6700bb87-6b4c-4f4b-90e2-a699cd5cd249" />


### 3. Dilation

<img width="588" height="467" alt="image" src="https://github.com/user-attachments/assets/b3bc1cf3-4c8c-4981-8dd6-07d038cf828a" />


## Result
Thus, the morphological operations Erosion and Dilation are successfully implemented using Python and OpenCV.
