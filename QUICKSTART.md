# Quick Start Guide

## 🚀 Get Started in 5 Minutes

### 1. Prerequisites
- Python 3.8+ installed
- OpenAI API key ([Get one here](https://platform.openai.com/api-keys))

### 2. Setup
```bash
# Clone and enter directory
git clone <your-repo-url>
cd agenttt

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Setup environment
cp .env.example .env
# Edit .env and add your OpenAI API key
```

### 3. Run
```bash
python app.py
```

Open http://localhost:5000 in your browser!

### 4. Demo Modes

**Candidate Experience (Demo Mode):**
- Realistic interview simulation
- No answer hints
- Standard difficulty

**Admin/Testing Mode:**
- Bypass controls
- Answer hints visible
- Debug tools available

### 5. Test the System
1. Try both demo and admin modes
2. Complete a full interview round
3. Check the scoring and feedback

---

**Need help?** Check the full README.md for detailed documentation.
