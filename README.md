# 🎮 AI Gaming Clip Generator

**Turn long gaming recordings into vertical short-form content using AI-assisted video processing.**

AI Gaming Clip Generator is a local Python-based project designed to analyze gaming recordings, transcribe speech, identify potential highlights, and generate short-form videos for platforms like YouTube Shorts and Instagram Reels.

The goal is to reduce manual editing time by automating parts of the gaming video editing workflow.

> **Project Status: Experimental / Under Development**
>
> This project is still evolving. Some pipeline components and setup requirements need additional work before the complete workflow can be used reliably on a fresh installation.

---

## ✨ Features

- **AI Speech Transcription:** Uses OpenAI Whisper to transcribe spoken audio.
- **GPU Acceleration:** Uses PyTorch and CUDA for supported NVIDIA GPUs.
- **Highlight Detection:** Experiments with identifying interesting moments in gaming recordings.
- **Vertical Video Rendering:** Designed for 9:16 short-form content.
- **Animated Captions:** Experiments with subtitle styling and ASS-based captions.
- **Facecam Composition:** Includes facecam detection and positioning experiments.
- **Local Processing:** Designed to process videos on your own computer.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python 3.11 | Main programming language |
| OpenAI Whisper | Speech transcription |
| PyTorch | Deep learning |
| CUDA | NVIDIA GPU acceleration |
| OpenCV | Computer vision and video processing |
| MoviePy | Video editing and rendering |
| FFmpeg | Video encoding and processing |
| ASS Subtitles | Caption styling |

---

## 📋 Requirements

Recommended development environment:

- Windows 10 or Windows 11
- Python 3.11
- Git
- 8 GB RAM minimum (16 GB recommended)
- NVIDIA GPU with compatible CUDA support (recommended)
- Sufficient storage for video files and generated clips

**Note:** GPU acceleration is optional in principle, but processing performance depends on your hardware and installed PyTorch build.

---

## 🚀 Installation Guide (Windows)

### 1. Clone the repository

Open PowerShell or the VS Code terminal:

```powershell
git clone https://github.com/SujalSPD/ai-gaming-clip-generator.git
```

Navigate into the project:

```powershell
cd ai-gaming-clip-generator
```

### 2. Create a virtual environment

```powershell
py -3.11 -m venv env
```

### 3. Activate the environment

```powershell
.\env\Scripts\Activate.ps1
```

If PowerShell blocks activation, use:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then activate again:

```powershell
.\env\Scripts\Activate.ps1
```

### 4. Upgrade pip

```powershell
python -m pip install --upgrade pip
```

### 5. Install dependencies

```powershell
pip install -r requirements.txt
```

The requirements file includes the project's pinned dependency versions and CUDA-enabled PyTorch build.

If pip cannot find the specified PyTorch CUDA package, install the matching wheel using the official [PyTorch installation guide](https://pytorch.org/get-started/locally/) before continuing.

### 6. Verify PyTorch and GPU availability

Run:

```powershell
python -c "import torch; print('PyTorch:', torch.__version__); print('CUDA Available:', torch.cuda.is_available()); print('GPU:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'CPU Mode')"
```

If CUDA is working, your NVIDIA GPU should appear in the output.

---

## 📁 Project Structure

Important files in the repository:

```text
ai-gaming-clip-generator/
│
├── process_videos.py
├── find_highlights.py
├── find_highlights_general.py
├── find_highlights_left.py
│
├── generate_captions.py
├── generate_captions_backup.py
│
├── render_auto.py
├── render_batch.py
├── render_short.py
│
├── detect_facecam.py
├── analyze_webcam.py
├── diagnose_webcam_crop.py
│
├── test_clip.py
├── requirements.txt
├── README.md
└── .gitignore
```

The repository also contains experimental and backup scripts. Not every script is intended to be used as the main application entry point.

---

## 🎬 Video Workflow

The intended processing pipeline:

1. Import a long gaming recording.
2. Extract speech using Whisper.
3. Analyze the recording for potential highlights.
4. Prepare selected segments for rendering.
5. Generate vertical short-form videos.
6. Apply captions and facecam composition.
7. Export the finished clips.

## 📂 Input and Output

The main processing script is configured around these directories:

```text
ai-gaming-clip-generator/
│
├── Input_Videos/
├── pipeline_work/
└── Finished_Shorts/
```

- `Input_Videos/` — Place source recordings here.
- `pipeline_work/` — Temporary processing files.
- `Finished_Shorts/` — Generated short videos.

These directories are created by the processing script when needed.

Supported source extensions in the main processing script include MP4, MKV, MOV, AVI, and WEBM.

---

## ⚙️ Running the Project

The intended main processing command is:

```powershell
python process_videos.py
```

To process a particular recording:

```powershell
python process_videos.py --video "gameplay.mp4" --count 5
```

The `--count` argument controls the maximum number of Shorts requested per video.

**Important:** The current public repository is missing `render_batch_caption_test.py` and `captions_test.ass`, which the current `process_videos.py` implementation expects. The complete processing command will therefore require those components to be restored or the pipeline updated before it can run successfully on a fresh clone.

Do not assume that every experimental script is independently runnable.

---

## 🖥️ GPU Acceleration

This project was developed and tested on:

- Intel Core i7-13700HX
- NVIDIA RTX 5060 Laptop GPU
- 8 GB VRAM
- 16 GB RAM
- Python 3.11

To check your GPU and driver:

```powershell
nvidia-smi
```

To check CUDA availability:

```powershell
python -c "import torch; print(torch.cuda.is_available())"
```

GPU compatibility depends on the NVIDIA driver, PyTorch build, and CUDA runtime requirements.

---

## ⚠️ Known Limitations

This project is experimental, and the following areas need further improvement:

- Highlight detection accuracy.
- Caption animations and customization.
- Facecam positioning and detection.
- Rendering pipeline reliability.
- Installation and configuration on different computers.
- Overall user experience.

The generated clips may require manual review and editing before publishing.

---

## 🔮 Future Improvements

- More intelligent gaming highlight detection.
- Better reaction and emotion recognition.
- Improved animated captions.
- Automatic facecam positioning.
- Multiple editing styles.
- Faster GPU-accelerated rendering.
- A user-friendly graphical interface.
- More reliable one-command installation.

---

## 🤝 Contributions

Contributions, suggestions, and bug reports are welcome.

If you want to contribute:

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Test your changes.
5. Submit a Pull Request.

---

## 👨‍💻 Author

**Sujal Umate**

GitHub: [@SujalSPD](https://github.com/SujalSPD)

Project: [AI Gaming Clip Generator](https://github.com/SujalSPD/ai-gaming-clip-generator)

---

## 📜 License

A license has not yet been specified. Please check the repository for licensing updates before redistributing or using this project commercially.

---

**Built with Python, AI, and a passion for gaming. 🎮**
