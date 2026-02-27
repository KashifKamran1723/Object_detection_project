# 📚 GitHub Setup Guide

## 🚀 Quick Setup for Pushing to GitHub

### Step 1: Create a New Repository on GitHub
1. Go to [GitHub](https://github.com)
2. Click the **"+"** icon in the top right
3. Select **"New repository"**
4. Fill in the details:
   - **Repository name**: `object-detection-yolov8` (or your preferred name)
   - **Description**: "Real-time object detection using YOLOv8 with GUI"
   - **Visibility**: Choose Public or Private
   - ⚠️ **DO NOT** initialize with README (you already have one)
5. Click **"Create repository"**

### Step 2: Push Your Code to GitHub

Open your terminal/command prompt in the project folder and run:

```bash
# Add all files to git
git add .

# Commit your changes
git commit -m "Initial commit: Object Detection with YOLOv8"

# Add your GitHub repository as remote (replace YOUR-USERNAME and REPO-NAME)
git remote add origin https://github.com/YOUR-USERNAME/REPO-NAME.git

# Push to GitHub
git push -u origin main
```

**Note:** Replace `YOUR-USERNAME` with your GitHub username and `REPO-NAME` with your repository name.

---

## 👥 For Your Friends: How to Download and Run

### Prerequisites
- Python 3.8 or higher installed
- Git installed (optional, can download ZIP instead)

### Option 1: Clone with Git

```bash
# Clone the repository
git clone https://github.com/YOUR-USERNAME/REPO-NAME.git

# Navigate to the project folder
cd REPO-NAME

# Install dependencies
pip install -r requirements.txt

# Run the application
python Object_Detection.py
```

### Option 2: Download ZIP

1. Go to your GitHub repository
2. Click the green **"Code"** button
3. Select **"Download ZIP"**
4. Extract the ZIP file
5. Open terminal/command prompt in the extracted folder
6. Run:
   ```bash
   pip install -r requirements.txt
   python Object_Detection.py
   ```

---

## 📝 Important Notes

### Large Files Excluded from GitHub
The following files are **NOT** included in the repository (they're too large):
- YOLO model files (`.pt`, `.weights`)
- Video files (`.mp4`, `.avi`, etc.)
- Test images (`.jpg`, `.png`, etc.)
- Snapshots folder

### First Run Behavior
**On first run**, the application will automatically download the required YOLO model (`yolov8n.pt`). This is handled by the `ultralytics` library and requires internet connection.

### System Requirements
- **OS**: Windows, Linux, or macOS
- **Python**: 3.8 or higher
- **RAM**: Minimum 4GB (8GB recommended)
- **Webcam**: Required for live detection (optional for image/video processing)

---

## 🔧 Troubleshooting

### If tkinter is not found:
- **Ubuntu/Debian**: `sudo apt-get install python3-tk`
- **Fedora**: `sudo dnf install python3-tkinter`
- **macOS/Windows**: Usually pre-installed with Python

### If camera doesn't work:
1. Check if camera is connected
2. Grant camera permissions to Python
3. Close other apps using the camera
4. Try different camera index (change `cv2.VideoCapture(0)` to `cv2.VideoCapture(1)`)

### If dependencies fail to install:
```bash
# Upgrade pip first
pip install --upgrade pip

# Then try installing requirements again
pip install -r requirements.txt
```

---

## 🎓 Project Credits

**Developers:**
- Mohammed Taher (1IC23AI401)
- Abdul Khader (1IC23AI400)
- Kashif Kamran (1IC23AI403)

**Institution:** Impact College of Engineering and Applied Sciences  
**Guided by:** Prof. Krishna Mehar

---

Made with ❤️ by ICEAS Students | Project Year 2026
