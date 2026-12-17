# Coin-Detection-using-OpenCV-in-Python

## AIM

To detect, count, and highlight circular coins in an input image using image preprocessing, Canny edge detection, and contour analysis with OpenCV in Python.

## EQUIPMENT / SOFTWARE REQUIRED

• Hardware: Computer / Laptop.
• Software: Python 3.x (v3.11.17), Jupyter Notebook / IDE.
• Libraries: opencv-python (cv2), numpy, matplotlib, and os.
• Input Dataset: Sample image file (coin.jpg).

## PROCEDURE

1. Import the required Python libraries (cv2, numpy, matplotlib.pyplot, and os).
2. Specify the path of the input image (coin.jpg) and load it using cv2.imread(), verifying that the file exists.
3. Convert the loaded BGR color image into a grayscale image using cv2.cvtColor().
4. Apply Gaussian blurring (cv2.GaussianBlur() with an 11x11 kernel) to the grayscale image to reduce high-frequency noise.
5. Perform Canny edge detection (cv2.Canny() with thresholds 30 and 150) to extract object boundaries.
6. Find external contours in the edge-detected image using cv2.findContours().
7. Iterate through all detected contours and filter out small noise artifacts with a contour area less than 300.
8. Compute the minimum enclosing circle (cv2.minEnclosingCircle()) for each valid contour.
9. If the circle's radius is greater than 15, increment the coin counter, draw a green bounding circle (cv2.circle()), and label the coin number in red (cv2.putText()) on a copy of the original image.
10. Print the total number of detected coins and display the intermediate processing stages (Original, Grayscale, Blurred, Canny Edges, and Final Output) side by side using Matplotlib.

## PROGRAM
```
//python
import cv2
import numpy as np
import matplotlib.pyplot as plt
import os

# Load image
image_path = "coin.jpg"
image = cv2.imread(image_path)
if image is None:
    raise FileNotFoundError(f"Image not found at {image_path}")

# Convert to grayscale
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Apply Gaussian Blur and Canny Edge Detection
blurred = cv2.GaussianBlur(gray, (11, 11), 0)
edges = cv2.Canny(blurred, 30, 150)

# Find external contours
contours, _ = cv2.findContours(edges.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

output = image.copy()
coin_count = 0

for contour in contours:
    # Filter out small contours (noise)
    area = cv2.contourArea(contour)
    if area < 300:
        continue

    # Draw minimum enclosing circle and label
    ((x, y), radius) = cv2.minEnclosingCircle(contour)
    if radius > 15:
        coin_count += 1
        cv2.circle(output, (int(x), int(y)), int(radius), (0, 255, 0), 2)
        cv2.putText(output, f"{coin_count}", (int(x - 10), int(y + 10)),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 0, 255), 2)

print(f"Total coins detected: {coin_count}")

# Display original and detected output
plt.figure(figsize=(12, 6))
plt.subplot(1, 2, 1)
plt.title("Original Image")
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.axis("off")

plt.subplot(1, 2, 2)
plt.title(f"Detected Coins: {coin_count}")
plt.imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
plt.axis("off")
plt.show()

# Display all processing stages
fig, axs = plt.subplots(1, 5, figsize=(20, 6))

axs[0].imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
axs[0].set_title("Original Image")
axs[0].axis("off")

axs[1].imshow(gray, cmap='gray')
axs[1].set_title("Grayscale Image")
axs[1].axis("off")

axs[2].imshow(blurred, cmap='gray')
axs[2].set_title("Blurred Image")
axs[2].axis("off")

axs[3].imshow(edges, cmap='gray')
axs[3].set_title("Edge Detection (Canny)")
axs[3].axis("off")

axs[4].imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
axs[4].set_title(f"Detected Coins: {coin_count}")
axs[4].axis("off")

plt.tight_layout()
plt.show()
```

## OUTPUT

<img width="1185" height="420" alt="image" src="https://github.com/user-attachments/assets/ab8574b0-6be2-45d7-bcbe-298391e297ac" />

<img width="1358" height="217" alt="image" src="https://github.com/user-attachments/assets/865bd4a5-4045-446e-b5db-b1664563d34b" />

## RESULT

Thus, coin detection using OpenCV in Python was successfully implemented by applying grayscale conversion, Gaussian blurring, Canny edge detection, and contour filtering to accurately detect and count the coin in the given image.
