# ==============================
# Step 1: Install dependencies
# ==============================
!pip install yt-dlp git+https://github.com/openai/whisper.git python-docx
!apt-get install ffmpeg -y



# ==============================
# Step 2: Download YouTube audio
# ==============================
YOUTUBE_URL = "https://www.youtube.com/watch?v=LyD4UYb9Axo"  # 👈 replace with your YouTube link
!yt-dlp -f bestaudio --extract-audio --audio-format mp3 --output "audio.%(ext)s" {YOUTUBE_URL}

 ==============================
# Step 3: Transcribe using Whisper (auto GPU/CPU)
# ==============================
import torch
import whisper
import warnings

# Suppress the FP16 CPU warning
warnings.filterwarnings("ignore", category=UserWarning)

# Auto-select device
device = "cuda" if torch.cuda.is_available() else "cpu"
print(f"Using device: {device}")

# Load Whisper model
model = whisper.load_model("base", device=device)  # "tiny" = faster, "large" = more accurate

# Transcribe
result = model.transcribe("audio.mp3")

print("\n--- Transcript Preview ---\n")
print(result["text"][:500] + "..." if len(result["text"]) > 500 else result["text"])

# ==============================
# Step 4: Save transcript to Word
# ==============================
from docx import Document

doc = Document()
doc.add_heading("YouTube Video Transcript", level=1)
doc.add_paragraph(result["text"])

output_file = "transcript.docx"
doc.save(output_file)

# ==============================
# Step 5: Download the Word file
# ==============================
from google.colab import files
files.download(output_file)
