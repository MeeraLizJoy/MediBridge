# Medimozhi AI

> Bridging the comprehension gap between complex medical reports and rural populations in Bharat through visual-first, vernacular explanations.

## Vision

Medimozhi AI empowers rural communities to understand their medical reports by mapping spoken vernacular explanations directly onto scanned documents using interactive visual bounding boxes, making healthcare information accessible to everyone regardless of literacy or language barriers.

## Key Features

### 🎯 Visual-Text Grounding
- **Spatial Mapping**: AI-generated explanations are anchored to specific regions on medical reports using interactive bounding boxes
- **Interactive Navigation**: Click on any highlighted region to hear its explanation in your local language
- **Intelligent Prioritization**: Critical findings are highlighted and explained first

### 🗣️ Vernacular Audio Explanations
- **Multi-Language Support**: Hindi, Tamil, Telugu, Bengali, and Marathi
- **Simplified Medical Terms**: Complex medical jargon translated into everyday language
- **Natural Speech**: Context-aware explanations that respect cultural nuances

### 🔬 Advanced AI Pipeline
- **EasyOCR Integration**: Extracts text with precise spatial coordinates from medical reports
- **Amazon Bedrock (Claude 3 Haiku)**: Generates accurate, simplified medical explanations
- **Automated Grounding**: Proprietary algorithm maps explanations to document regions

### 🏥 Medical Safety
- **Mandatory Disclaimer**: Clear communication that this is an informational tool, not medical advice
- **Audio + Visual Disclaimer**: Displayed on first launch and played before processing
- **Acknowledgment Required**: Users must explicitly accept disclaimer before using the system

## Tech Stack

### Backend
- **Python 3.10+**: Modern Python with type hints and async support
- **FastAPI**: High-performance async web framework
- **EasyOCR**: Text extraction with spatial coordinates
- **Amazon Bedrock**: Claude 3 Haiku for AI explanations and TTS

### Frontend
- **Streamlit**: Rapid prototyping framework for interactive data applications
- **Session State Management**: Maintains user context and playback position
- **Canvas Rendering**: Interactive bounding box visualization

### Storage
- **Local File System**: Temporary storage for uploads and outputs
- **In-Memory Cache**: Python dictionary for job status and results
- **Automatic Cleanup**: 24-hour data retention with background cleanup

## Project Structure

```
medimozhi-ai/
├── .kiro/
│   └── specs/
│       └── medimozhi-ai/
│           ├── requirements.md    # EARS-compliant requirements
│           └── design.md          # Comprehensive system design
├── src/
│   ├── api/                       # FastAPI backend
│   ├── ocr/                       # OCR service
│   ├── grounding/                 # Visual-text grounding engine
│   ├── tts/                       # Text-to-speech service
│   └── app.py                     # Streamlit frontend
├── uploads/                       # Temporary uploaded reports
├── outputs/                       # Processed results and audio
├── tests/                         # Unit and property-based tests
├── requirements.txt               # Python dependencies
└── README.md                      # This file
```

### Mandatory Hackathon Files

As per hackathon requirements, this project includes:

- **`.kiro/specs/medimozhi-ai/requirements.md`**: Complete requirements specification using EARS patterns and INCOSE quality rules
- **`.kiro/specs/medimozhi-ai/design.md`**: Detailed system design with architecture, components, data models, API specifications, and correctness properties

## Medical Safety

⚠️ **Important Medical Disclaimer**

Medimozhi AI is an **informational tool only** and is not a substitute for professional medical advice, diagnosis, or treatment. 

**Key Safety Features:**
- Mandatory disclaimer displayed on first app launch
- Audio disclaimer played in user's selected language
- Explicit user acknowledgment required before processing
- No medical diagnoses, treatment recommendations, or prescriptive advice provided
- Focus exclusively on simplifying and explaining existing report findings

**Always consult a qualified healthcare professional for medical decisions.**

## Getting Started

### Prerequisites
- Python 3.10 or higher
- AWS account with Bedrock access
- GPU (optional, for faster OCR processing)

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/medimozhi-ai.git
cd medimozhi-ai

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure AWS credentials
export AWS_ACCESS_KEY_ID=your_access_key
export AWS_SECRET_ACCESS_KEY=your_secret_key
export AWS_DEFAULT_REGION=us-east-1
```

### Running the Application

```bash
# Start FastAPI backend
uvicorn src.api.main:app --reload --port 8000

# In a separate terminal, start Streamlit frontend
streamlit run src/app.py
```

The application will be available at `http://localhost:8501`

## Usage

1. **Select Language**: Choose your preferred language (Hindi, Tamil, Telugu, Bengali, or Marathi)
2. **Accept Disclaimer**: Read and acknowledge the medical disclaimer
3. **Upload Report**: Upload your medical report (JPEG, PNG, or PDF, max 10MB)
4. **Wait for Processing**: The system will extract text, generate explanations, and create audio (typically < 30 seconds)
5. **Explore Interactively**: Click on highlighted regions to hear explanations, use navigation controls to move through segments

## Architecture Highlights

### Visual-Text Grounding Algorithm

The core innovation of Medimozhi AI is the visual-text grounding algorithm:

1. **Text Region Clustering**: Groups nearby text into semantic blocks
2. **AI Explanation**: Sends clusters to Bedrock for simplified explanations
3. **Term-to-Region Mapping**: Maps explained terms to spatial coordinates
4. **Priority Assignment**: Classifies findings as critical, important, or routine
5. **Overlap Resolution**: Merges overlapping bounding boxes intelligently

### Data Flow

```
Upload → Validate → OCR (EasyOCR) → Grounding (Bedrock) → TTS (Bedrock) → Display
```

All data is automatically deleted after 24 hours to ensure privacy.

## Testing

```bash
# Run unit tests
pytest tests/unit/

# Run property-based tests
pytest tests/property/

# Run all tests with coverage
pytest --cov=src tests/
```

## Limitations (MVP)

This is a hackathon MVP with the following constraints:
- Single-user local deployment
- No authentication/authorization
- No offline mode (requires internet for Bedrock)
- Limited to 10MB file uploads
- Basic rate limiting (10 requests/hour)

## Future Enhancements

- Multi-user support with authentication
- Cloud deployment (AWS/Azure/GCP)
- Mobile app (React Native)
- Offline mode with cached models
- Integration with hospital systems
- Advanced analytics and reporting

## Contributing

This is a hackathon project. For questions or collaboration opportunities, please reach out to the team.

## License

[Specify your license here]

## Acknowledgments

- **EasyOCR**: For robust multilingual OCR
- **Amazon Bedrock**: For powerful AI capabilities
- **Streamlit**: For rapid prototyping
- **Rural healthcare workers**: For inspiring this solution

---

**Built with ❤️ for rural Bharat**
