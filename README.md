<p align="center">
  <a href="https://play.google.com/store/apps/dev?id=7086930298279250852" target="_blank">
    <img alt="KBY-AI: face recognition, liveness detection, and ID verification SDKs" src="https://github-production-user-asset-6210df.s3.amazonaws.com/125717930/246971879-8ce757c3-90dc-438d-807f-3f3d29ddc064.png" width=500/>
  </a>  
</p>

# Free Open-Source Face Recognition SDK for Windows and Linux

This free, open-source face recognition SDK from [KBY-AI](https://github.com/kby-ai) provides face detection, facial landmark extraction, face feature extraction, and face template matching for Python on Windows and Linux.

Built on deep learning models, it processes all data on-premises, so images never leave your environment. KBY-AI can also customize and extend the SDK to meet your specific requirements.

## Resources

- 🆔 **ID Document Liveness Detection (Linux):** [Try Here](https://web.kby-ai.com)   <span><img src="https://github.com/kby-ai/.github/assets/125717930/bcf351c5-8b7a-496e-a8f9-c236eb8ad59e" alt="badge" width="36" height="20"></span>
- 🤗 **Hugging Face:** [Visit Here](https://huggingface.co/kby-ai)  
- 📚 **Products & Resources:** [Browse Here](https://github.com/kby-ai/Product)  
- 🛟 **Help Center:** [Read Here](https://docs.kby-ai.com)  
- 💼 **KYC Verification Demo (Android):** [Check It Out](https://github.com/kby-ai/KYC-Verification-Demo-Android)  
- 🙋‍♀️ **Docker Hub:** [Explore Here](https://hub.docker.com/r/kbyai/face-recognition)  

## NIST FRTE Evaluation

KBY-AI's face recognition algorithm is ranked among the top performers in the NIST Face Recognition Technology Evaluation (FRTE) 1:1, formerly known as FRVT. See the [NIST FRTE 1:1 report](https://pages.nist.gov/frvt/html/frvt11.html).

![KBY-AI results in the NIST FRTE 1:1 evaluation, 2024-12-20](https://github.com/user-attachments/assets/16b4cee2-3a91-453f-94e0-9e81262393d7)

### Face SDK (Server) Repositories

  | No.      | Repository | SDK Details |
  |------------------|------------------|------------------|
  | 1        | [Face Liveness Detection - Linux](https://github.com/kby-ai/FaceLivenessDetection-Docker)    | Face Liveness Detection |
  | 2        | [Face Liveness Detection - Windows](https://github.com/kby-ai/FaceLivenessDetection-Windows)    | Face Liveness Detection |
  | 3        | [Face Liveness Detection - C#](https://github.com/kby-ai/FaceLivenessDetection-CSharp-.Net)    | Face Liveness Detection |
  | 4        | [Face Recognition - Linux](https://github.com/kby-ai/FaceRecognition-Docker)    | Face Recognition |
  | 5        | [Face Recognition - Windows](https://github.com/kby-ai/FaceRecognition-Windows)    | Face Recognition |
  | 6        | [Face Recognition - C#](https://github.com/kby-ai/FaceRecognition-CSharp-.NET)    | Face Recognition |

### Key Features

- **100% On-Premises Processing:** All face detection and recognition are performed locally, ensuring that no data ever leaves your device.
- **Easy Integration:** Developer-friendly APIs enable seamless integration into existing applications.
- **High Accuracy:** Powered by state-of-the-art deep learning models for reliable face detection and recognition.
- **Cross-Platform Support:** Fully compatible with both Windows and Linux environments.
- **Real-Time Performance:** Delivers fast, low-latency face detection and recognition for real-time applications.
- **GPU Optional:** Optimized to run efficiently on CPU-only systems, with optional GPU acceleration for enhanced performance.
- **Free and Open Source:** Available at no cost under an open-source license, with no licensing fees or usage restrictions.

### Capabilities

- Face detection and bounding box extraction
- Facial landmark detection
- Face feature embedding generation
- Face similarity comparison
- Support for multiple image formats (JPG, PNG, BMP, and more)

## How to Install SDK

1. Install [Anaconda](https://www.anaconda.com/products/distribution) if it is not already installed.
2. Create and activate a conda environment:
```bash
conda create -n kbyai python=3.9
conda activate kbyai
```
3. Install the dependencies:
```bash
pip install -r requirements.txt
```
4. Verify the installation:
```bash
python run.py
```

## Quick Start

### Basic Usage

```python
from face_recognition_sdk import FaceRecognition

# Initialize the SDK
face_sdk = FaceRecognition()

# Process an image
image_path = "path/to/your/image.jpg"
face_info = face_sdk.GetImageInfo(image_path, faceMaxCount=10)

# Compare two faces
similarity = face_sdk.get_similarity(feature1, feature2)
```

### Face Comparison Example

```python
# Compare two images
image1 = "test/1.jpg"
image2 = "test/2.png"

# Get face information from both images
faces1 = face_sdk.GetImageInfo(image1, faceMaxCount=1)
faces2 = face_sdk.GetImageInfo(image2, faceMaxCount=1)

if faces1 and faces2:
    # Compare the first face from each image
    similarity = face_sdk.get_similarity(faces1[0]['embedding'], faces2[0]['embedding'])
    print(f"Similarity: {similarity}%")
    
    # Check if it's the same person (threshold = 75)
    is_same_person = similarity >= 75
    print(f"Same person: {is_same_person}")
```

## API Reference

### Main Functions

1. `GetImageInfo(image_path, faceMaxCount)`: Extracts face information from a static image.

    **Arguments:**

    - `image_path` (str): Path to the input image
    - `faceMaxCount` (int): Maximum number of faces to detect

    **Return Values:**

    - `bbox`: Face bounding box coordinates
    - `landmarks`: Facial landmark points
    - `embedding`: Feature embedding vector 
2. `get_similarity(feature1, feature2)`: Compares two face feature vectors.

    **Arguments:**

    - `feature1` (array): First face feature vector
    - `feature2` (array): Second face feature vector

    **Return Values:**

    - `similarity score` (`0`-`100`): Higher values indicate greater similarity

### Configuration

- **Default Threshold:** `75` (for determining if two faces belong to the same person)
- **Supported Formats:** JPG, PNG, BMP, TIFF
- **Face Detection:** Automatic detection of multiple faces per image.

## 📞 Contact Us

For licensing, integration support, or custom development, contact the KBY-AI team:

🧙 **Email:** [contact@kby-ai.com](mailto:contact@kby-ai.com)</br>
🧙 **Telegram:** [@kbyaisupport](https://t.me/kbyaisupport)</br>
🧙 **WhatsApp:** [+1 (334) 840-2323](https://wa.me/+13348402323)</br>
🧙 **Discord:** [KBY-AI Community](https://discord.gg/dRQgmnEDR)</br>
