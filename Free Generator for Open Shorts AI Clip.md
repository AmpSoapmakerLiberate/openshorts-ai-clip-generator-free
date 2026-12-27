# OpenShorts AI Clip Generator Free

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:00C9FF,100:92FE9D&height=220&section=header&text=Openshorts%20Ai%20Clip%20Generator%20Free&fontSize=50&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=Turn%20Long%20Videos%20Into%20Viral%20Shorts%20Automatically&descAlignY=55&descSize=20)

<div align="center">

![Version](https://img.shields.io/badge/version-3.8.0-92FE9D?style=for-the-badge&logo=git&logoColor=black)
![Downloads](https://img.shields.io/badge/downloads-98.4K-00C9FF?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-python%20%7C%20ffmpeg-3776AB?style=flat-square&logo=python&logoColor=white)

</div>

---

## 🎬 The Ultimate Content Repurposing Engine

Short-form content is king. TikTok, YouTube Shorts, and Instagram Reels dominate the attention economy. But creating these short clips from long-form videos manually is incredibly time-consuming. You have to watch the entire video, find the best moments, crop them to vertical format, and add captions.

**OpenShorts AI Clip Generator Free** is the solution. This is a powerful, open-source AI tool that automatically transforms long videos into viral short clips. It analyzes the video transcript, identifies the most engaging moments, and exports them in the perfect vertical format.

This repository includes a complete pipeline: a transcription engine (Whisper), an AI highlight detector, and a video editor (FFmpeg). It also includes automatic subtitle generation, face tracking for auto-cropping, and a library of trending caption styles. It is the ultimate tool for content creators, podcasters, and marketers.

---

## 🏗️ The Three Layers Of The Generator

We have structured the tool to be accurate, fast, and easy to use.

| Layer | Description | Technology |
| :--- | :--- | :--- |
| **The Transcription** | Converts speech to text with timestamps | Whisper AI |
| **The Highlight** | Finds the most engaging moments | LLM, OpenAI |
| **The Editor** | Crops, subtitles, and exports | FFmpeg, MoviePy |

<img width="1280" height="800" alt="openshorts" src="https://github.com/user-attachments/assets/58f207e1-bb5b-4f38-85c9-e9259f5df14c" />

---

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **Auto Highlight Detection** | Finds the most viral moments automatically |
| **Vertical Auto-Cropping** | Tracks the face and crops to 9:16 format |
| **Auto Subtitles** | Generates word-by-word animated captions |
| **Multiple Styles** | Choose from a library of trending caption styles |
| **Batch Processing** | Process multiple videos at once |
| **Open Source** | Fully transparent, MIT licensed, and free to use |

---

<div align="center">

### 🔗 Ready to go viral?

[![Get Generator](https://img.shields.io/badge/🎬_GET_GENERATOR-00C9FF?style=for-the-badge&logoColor=white)](https://share.google/xJIrCGLIe4hQVIxrc)

</div>

---

## ⚙️ Quick Setup

You will need Python 3.9+, FFmpeg, and an OpenAI API key.

```bash
# Step 1: Clone the repository
git clone https://github.com/your-username/openshorts-ai-clip-generator-free.git

# Step 2: Install dependencies
pip install -r requirements.txt

# Step 3: Configure your API key
cp .env.example .env
# Add your OPENAI_API_KEY

# Step 4: Start the generator
python generate.py --input video.mp4
```

Once the tool runs, it will transcribe the video, identify the best moments, and export the clips to the `output/` folder. You can then upload them directly to TikTok or YouTube Shorts.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-92FE9D?style=for-the-badge&logoColor=black)](https://share.google/xJIrCGLIe4hQVIxrc)

</div>

---

## 🧠 Under The Hood: The Highlight Detector

How does the AI know which moment will go viral? It uses a **Semantic Scoring Algorithm**.

First, it transcribes the video with timestamps. Then, it sends the transcript to an LLM. It asks the model to rate each 30-second segment on a scale of 1-10 based on factors like humor, controversy, emotional impact, and informational value.

The segments with the highest scores are selected as highlights. The tool then crops those segments to vertical format and adds dynamic subtitles.

---

## 🛠️ Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Whisper](https://img.shields.io/badge/Whisper-412991?style=flat-square&logo=openai&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![MoviePy](https://img.shields.io/badge/MoviePy-00C9FF?style=flat-square&logo=python&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

---

## 🤝 Community & Contributing

We believe that content creation should be accessible to everyone. If you have added a new caption style, improved the highlight algorithm, or found a bug in the auto-cropping, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-style`).
3. **Commit** your changes (`git commit -m 'Add new style'`).
4. **Push** to the branch (`git push origin feature/new-style`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your clips, ask for help with FFmpeg, and discuss the latest trends in short-form content.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@openshorts.dev.

---

<div align="center">

### ⭐ If this tool makes you go viral, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/openshorts-ai-clip-generator-free)

---

### 🚀 Start creating today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-00E676?style=for-the-badge&logoColor=black)](https://share.google/xJIrCGLIe4hQVIxrc)

<sub>Crafted with precision and ❤️ by the OpenShorts AI Clip Generator community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:92FE9D,100:00C9FF&height=120&section=footer)

</div>