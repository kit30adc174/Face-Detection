# Face Detection using OpenCV

Detect human faces in a group photograph using pre-trained models, and compare the classic **Haar Cascade** method with the modern **YuNet** deep-learning model.

## Aim

To detect human faces in an image using pre-trained face detection models and draw bounding boxes around them.

## Features

- Detects multiple faces in a group photo
- Compares two methods side by side: Haar Cascade (red boxes) and YuNet (green boxes)
- Shows face number, confidence score and 5 facial landmarks (both eyes, nose, both mouth corners) for each face
- Resizes very large photos automatically for faster processing
- Saves and downloads the final result as `faces_detected.jpg`

## Tech Stack

| Tool / Library | Use |
|---|---|
| Python | Programming language |
| OpenCV (`cv2`) | Image reading, face detection, drawing |
| NumPy | Handling detection results |
| Matplotlib | Showing images side by side |
| Google Colab | Running the project online, no installation needed |

## Pre-trained Models

| Model | Description |
|---|---|
| Haar Cascade | Classic method that comes with OpenCV (`haarcascade_frontalface_default.xml`) |
| YuNet | Deep-learning face detector from [OpenCV Zoo](https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet), downloaded automatically on first run |

## How It Works

1. Import libraries and download the YuNet model (only once)
2. Upload a group photo
3. Resize the photo if it is wider than 1280 pixels
4. Haar Cascade: convert to grayscale, improve contrast, detect faces
5. YuNet: detect faces on the colour image
6. Draw boxes, face numbers, confidence % and landmark dots
7. Print the face count of both methods and display them side by side
8. Save the YuNet result as `faces_detected.jpg`

## How to Run

1. Open [Google Colab](https://colab.research.google.com) and create a new notebook.
2. Paste the code from `face_detection_improved.py` into a cell.
3. Click **Run** and upload a group photo when asked.
4. View the output and download `faces_detected.jpg`.

> OpenCV, NumPy and Matplotlib are already installed in Colab. An internet connection is needed to download the YuNet model on the first run.

## Settings You Can Change

| Setting | Meaning |
|---|---|
| `score_threshold=0.7` | Minimum confidence to keep a face. Use `0.5` to find more faces, `0.9` for fewer false detections |
| `nms_threshold=0.3` | Removes duplicate boxes on the same face |
| `scaleFactor`, `minNeighbors` (Haar) | Control how sensitive the Haar Cascade is |

## Example

**Input:** a group photograph
**Output:** the same photo with a box around every visible face, and the number of faces printed.

Add your output screenshot to the repository as `output.png` and show it here:

```markdown
![Output](output.png)
```

## Limitations

- Very small, heavily blocked or masked faces may still be missed
- Very dark or blurry photos reduce accuracy
- This project only **detects** faces. It does not recognise whose face it is

## Project Files

```
├── face_detection_improved.py   # Main code (Google Colab)
├── README.md                    # Project description
└── output.png                   # Your output screenshot (add this)
```

## Author

**Tejaswinee**
I B.Tech, Artificial Intelligence and Data Science
KIT (Kalaignar Karunanidhi Institute of Technology), Coimbatore
