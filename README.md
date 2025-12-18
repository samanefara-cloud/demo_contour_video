# demo_contour_video
# OpenCV Contour Pipeline (Video + Images)  Small practice project for building a clean contour-detection pipeline in Python with OpenCV.   The main goal is to detect objects in videos using thresholding + contours and to build a portfolio-ready demo for internships in Computer Vision.
## Video Contour Pipeline

Notebook: `video2.ipynb`

Pipeline steps (per frame):

1. Read frame from video (`cv2.VideoCapture`).
2. Select a region of interest (ROI) in the center of the frame.
3. Apply Gaussian blur and convert to grayscale.
4. Apply inverse Otsu threshold (`THRESH_BINARY_INV + OTSU`).
5. Detect external contours (`RETR_EXTERNAL`).
6. Filter contours by area and draw green outlines.
7. Write the processed frame to a new video file (`cv2.VideoWriter`).

Demo output: `contour_demo (4).mp4` (about 9 seconds).
