# Image Capture and Video Processing Using OpenCV

---

## Aim

To write a Python program using OpenCV to capture an image from the webcam and perform the following operations:

1. Write the frame as a JPG file  
2. Display the video  
3. Display the video by resizing the window  
4. Rotate and display the video  

---

## 🛠️ Software Used

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (`cv2`)  

---

## ⚙️ Algorithm

### Step 1:
Import the required libraries and initialize the webcam using `cv2.VideoCapture()`.

### Step 2:
Capture frames continuously from the webcam.

### Step 3:
Save a frame as a JPG image using `cv2.imwrite()`.

### Step 4:
Display the live video stream using `cv2.imshow()`.

### Step 5:
Resize the frame and rotate it using OpenCV functions, then display the processed frames.

---

## 💻 Program

### Developed By:
***Name: KARTHIKEYAN A***

***Register No: 212225230131***
```python,c
# Import required libraries
import cv2
import matplotlib.pyplot as plt
from IPython.display import clear_output
import time
cap = cv2.VideoCapture(0)
ret, frame = cap.read()
if ret:
    cv2.imwrite("rosh pic.jpg", frame)
cap.release()
# Display the captured frame using Matplotlib
captured_image = cv2.imread('rosh pic.jpg')
# To Display the video 
plt.imshow(captured_image[:,:,::-1])
plt.title('Captured Frame')
plt.axis('off')
plt.show()

# Display the video by resizing the window
cap = cv2.VideoCapture(0)

for i in range(50):
    ret, frame = cap.read()
    if not ret:
        break
    frame_rgb = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
    clear_output(wait=True)
    plt.imshow(frame_rgb)
    plt.axis('off')
    plt.show()
    time.sleep(0.05)

cap.release()
# Rotate and display the video
cap = cv2.VideoCapture(0)

for i in range(50):
    ret, frame = cap.read()
    if not ret:
        break
    resized_frame = cv2.resize(frame, (100, 150))  # Resize to 320x240
    frame_rgb = cv2.cvtColor(resized_frame, cv2.COLOR_BGR2RGB)
    clear_output(wait=True)
    plt.imshow(frame_rgb)
    plt.axis('off')
    plt.show()
    time.sleep(0.05)

cap.release()
cap = cv2.VideoCapture(0)

for i in range(50):
    ret, frame = cap.read()
    if not ret:
        break
    rotated_frame = cv2.rotate(frame, cv2.ROTATE_90_CLOCKWISE)
    frame_rgb = cv2.cvtColor(rotated_frame, cv2.COLOR_BGR2RGB)
    clear_output(wait=True)
    plt.imshow(frame_rgb)
    plt.axis('off')
    plt.show()
    time.sleep(0.05)

cap.release()



```
---

## Output

### i) Write the frame as JPG image
Captured image is saved as `captured_image.jpg`


<img width="540" height="411" alt="image" src="https://github.com/user-attachments/assets/f3c88b45-0cf4-487e-bd01-2eaf8f36b805" />

### ii) Display the video
Live webcam video is displayed

<img width="540" height="411" alt="image" src="https://github.com/user-attachments/assets/af5e085e-78ba-4e9e-8638-445d811150a3" />

### iii) Display the video by resizing the window
Video is shown in resized resolution (640 × 480)
<img width="291" height="421" alt="image" src="https://github.com/user-attachments/assets/5ffbd476-999d-4364-8c2a-0c61e81703fb" />

### iv) Rotate and display the video
Video is displayed after rotation (90° clockwise)
<img width="320" height="415" alt="image" src="https://github.com/user-attachments/assets/d1424239-5340-484d-a136-70a7d040d339" />

---

## Result
Thus, the image is successfully captured from the webcam and various video processing operations such as saving, displaying, resizing, and
rotating are performed using OpenCV.

Thus, the image is successfully captured from the webcam and various video processing operations such as saving, displaying, resizing, and rotating are performed using OpenCV.
