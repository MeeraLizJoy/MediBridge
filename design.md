# Design Document: Medimozhi AI

## Overview

Medimozhi AI is a visual-first medical assistant that bridges the comprehension gap between complex medical reports and rural populations in Bharat. The system's core innovation is visual-text grounding: mapping vernacular audio explanations directly onto spatial regions of medical documents using interactive bounding boxes.

The architecture follows a pipeline approach:
1. **Document Processing**: EasyOCR extracts text with spatial coordinates
2. **AI Analysis**: Amazon Bedrock (Claude 3 Haiku) generates simplified explanations
3. **Visual-Text Grounding**: Custom algorithm maps explanations to document regions
4. **Audio Generation**: Text-to-speech creates vernacular audio segments
5. **Interactive Presentation**: User navigates through synchronized audio-visual explanations

Key design principles:
- **Visual-first**: Every explanation is anchored to a visible region on the report
- **Vernacular-native**: All interactions support major Indian languages
- **Privacy-focused**: Minimal data retention, encrypted transmission
- **Rural-optimized**: Lightweight, offline-capable, low-bandwidth friendly

## Architecture

### System Components

```mermaid
graph TB
    subgraph Client["Streamlit UI"]
        UI[Streamlit Frontend]
        Session[Session State]
    end
    
    subgraph Backend["FastAPI Backend"]
        API[FastAPI Endpoints]
        Orchestrator[Processing Orchestrator]
        OCR[OCR Service]
        Grounding[Visual-Text Grounding Engine]
        TTS[Text-to-Speech Service]
    end
    
    subgraph Storage["Local Storage"]
        FileStore[File System<br/>uploads/ & outputs/]
        Cache[In-Memory Cache<br/>Python dict]
    end
    
    subgraph External["External Services"]
        EasyOCR[EasyOCR Engine]
        Bedrock[Amazon Bedrock<br/>Claude 3 Haiku]
    end
    
    UI --> API
    API --> Orchestrator
    Orchestrator --> OCR
    Orchestrator --> Grounding
    Orchestrator --> TTS
    OCR --> EasyOCR
    Grounding --> Bedrock
    TTS --> Bedrock
    Orchestrator --> FileStore
    Orchestrator --> Cache
    Session --> UI
```

### Component Responsibilities

**Streamlit UI**:
- Renders medical reports with interactive bounding boxes using Streamlit canvas
- Manages audio playback and synchronization
- Provides language selection and navigation controls
- Maintains session state for current report and playback position
- Displays mandatory medical disclaimer on first use

**FastAPI Backend**:
- **API Endpoints**: RESTful endpoints for report upload and status checking
- **Processing Orchestrator**: Coordinates the end-to-end pipeline
- **OCR Service**: Wraps EasyOCR for text extraction
- **Visual-Text Grounding Engine**: Maps AI explanations to spatial regions
- **Text-to-Speech Service**: Generates vernacular audio using Bedrock

**Local Storage**:
- **File System**: Stores uploaded reports and generated audio in local directories
- **In-Memory Cache**: Python dictionary for job status and processing results
- **Automatic Cleanup**: Background thread deletes files older than 24 hours

**External Services**:
- **EasyOCR**: Extracts text with bounding box coordinates
- **Amazon Bedrock**: Generates medical explanations and TTS audio

### Data Flow

1. User uploads medical report image via Streamlit UI
2. FastAPI endpoint receives upload and validates format
3. Processing Orchestrator saves file to local uploads/ directory
4. OCR Service extracts text with spatial coordinates using EasyOCR
5. Grounding Engine sends text to Bedrock for explanation
6. Grounding Engine maps explanation phrases to text regions
7. TTS Service generates audio for each mapped segment using Bedrock
8. System saves results to outputs/ directory and updates in-memory cache
9. Streamlit UI polls for completion and renders interactive visualization
10. Background cleanup thread deletes files older than 24 hours
11. Mandatory disclaimer is displayed in UI and played as audio before first interaction

## Components and Interfaces

### 1. OCR Service

**Purpose**: Extract text and spatial coordinates from medical report images.

**Interface**:
```python
from typing import List, Optional
from pydantic import BaseModel
import numpy as np

class BoundingBox(BaseModel):
    x: int        # Top-left x coordinate
    y: int        # Top-left y coordinate
    width: int
    height: int

class TextRegion(BaseModel):
    text: str
    bounding_box: BoundingBox
    confidence: float
    language: str

class PageMetadata(BaseModel):
    page_number: int
    image_width: int
    image_height: int
    dpi: int

class OCRResult(BaseModel):
    text_regions: List[TextRegion]
    page_metadata: PageMetadata
    processing_time: float

class OCRService:
    def extract_text(
        self, 
        image: np.ndarray, 
        languages: List[str]
    ) -> OCRResult:
        """Extract text and spatial coordinates from image."""
        pass
```

**Implementation Notes**:
- Uses EasyOCR with language models for English, Hindi (Devanagari), Tamil, Telugu, Bengali, Marathi
- Filters results with confidence < 0.7 and flags them
- Normalizes coordinates to percentage-based values for responsive rendering
- Processes pages sequentially for multi-page documents

### 2. Visual-Text Grounding Engine

**Purpose**: Map AI-generated explanations to specific spatial regions on the medical report.

**Interface**:
```python
from typing import List
from pydantic import BaseModel

class ExplanationSegment(BaseModel):
    id: str
    original_text: str          # Text from OCR
    explanation: str            # Simplified explanation
    bounding_box: BoundingBox   # Spatial region
    audio_path: str             # Path to audio file
    priority: int               # 1=critical, 2=important, 3=routine
    medical_terms: List[str]    # Key terms explained

class ExplanationMetadata(BaseModel):
    language: str
    total_segments: int
    processing_time: float
    disclaimer_acknowledged: bool

class GroundedExplanation(BaseModel):
    segments: List[ExplanationSegment]
    metadata: ExplanationMetadata

class GroundingEngine:
    def ground_explanations(
        self,
        ocr_result: OCRResult,
        language: str
    ) -> GroundedExplanation:
        """Map AI-generated explanations to spatial regions."""
        pass
```

**Algorithm**:

The grounding algorithm follows these steps:

1. **Text Region Clustering**: Group nearby text regions into semantic blocks (e.g., "Blood Test Results", "Diagnosis")

2. **Bedrock Explanation Request**: Send clustered text to Claude 3 Haiku with prompt:
   ```
   Analyze this medical report section and provide:
   1. Key medical terms found
   2. Simple explanation for each term in {language}
   3. Whether each finding is normal/abnormal/critical
   
   Format response as JSON with term-explanation pairs.
   ```

3. **Term-to-Region Mapping**: For each explained term:
   - Search OCR text regions for exact or fuzzy match
   - If found, use that region's bounding box
   - If not found, use the parent cluster's bounding box
   - Handle multi-word terms by creating union bounding box

4. **Priority Assignment**: Classify segments based on keywords:
   - Critical: "abnormal", "high", "low", "urgent", "critical"
   - Important: "elevated", "reduced", "borderline"
   - Routine: Everything else

5. **Overlap Resolution**: If bounding boxes overlap >30%:
   - Merge explanations into single segment
   - Use union of bounding boxes
   - Concatenate audio

### 3. Text-to-Speech Service

**Purpose**: Generate vernacular audio for explanations.

**Interface**:
```python
from pydantic import BaseModel

class VoiceProfile(BaseModel):
    language: str
    gender: str  # "male", "female", or "neutral"
    speed: float  # 0.8 to 1.2

class AudioResult(BaseModel):
    audio_path: str
    duration: float      # seconds
    format: str          # "mp3"
    bitrate: int         # kbps
    file_size: int       # bytes

class TTSService:
    def generate_audio(
        self,
        text: str,
        language: str,
        voice: VoiceProfile
    ) -> AudioResult:
        """Generate vernacular audio for explanations."""
        pass
```

**Implementation Notes**:
- Uses Amazon Bedrock's text-to-speech capabilities
- Supports voices for Hindi, Tamil, Telugu, Bengali, Marathi
- Compresses audio to 64kbps MP3 for bandwidth optimization
- Adds 500ms silence between segments for natural pacing
- Generates disclaimer audio in selected language at the start of processing

### 4. Processing Orchestrator

**Purpose**: Coordinate the end-to-end processing pipeline.

**Interface**:
```python
from typing import Optional
from datetime import datetime
from pydantic import BaseModel
import numpy as np

class ProcessingRequest(BaseModel):
    report_image: bytes
    language: str
    user_id: str
    disclaimer_acknowledged: bool

class ProcessingResult(BaseModel):
    job_id: str
    report_path: str
    explanation: GroundedExplanation
    disclaimer_audio: str
    expires_at: datetime          # 24 hours from now

class JobStatus(BaseModel):
    job_id: str
    status: str  # "queued", "processing", "completed", "failed"
    progress: int         # 0-100
    current_step: str
    estimated_time_remaining: int  # seconds
    error: Optional[dict] = None

class ProcessingOrchestrator:
    def process_report(
        self, 
        request: ProcessingRequest
    ) -> ProcessingResult:
        """Coordinate end-to-end processing pipeline."""
        pass
    
    def get_status(self, job_id: str) -> JobStatus:
        """Get current processing status."""
        pass
```

**Pipeline Steps**:
1. Validate request (image format, size, disclaimer acknowledgment)
2. Save image to local uploads/ directory with unique job ID
3. Call OCR Service to extract text and coordinates
4. Call Grounding Engine to map explanations to regions
5. Generate TTS audio for each segment + mandatory disclaimer
6. Save results to outputs/ directory
7. Update in-memory cache with job status
8. Schedule cleanup for files older than 24 hours
9. Return result with file paths

**Error Handling**:
- OCR failure: Suggest image quality improvements
- Bedrock rate limit: Queue with exponential backoff (1s, 2s, 4s, 8s, 16s)
- Bedrock unavailable: Return error with retry suggestion
- Low OCR confidence: Flag regions but continue processing

### 5. Streamlit Application

**Purpose**: Provide interactive visual-audio experience with mandatory medical disclaimer.

**Key Features**:
- Canvas rendering of report with overlay bounding boxes
- Audio player with synchronized highlighting
- Navigation controls (play, pause, next, previous, replay)
- Language selector
- Session state management for current report and playback position
- Mandatory disclaimer display on first launch with audio playback
- Disclaimer acknowledgment checkbox before processing

**State Management**:
```python
from dataclasses import dataclass
from typing import Optional, List
from datetime import datetime

@dataclass
class ProcessedReport:
    report_id: str
    image_path: str
    segments: List[ExplanationSegment]
    disclaimer_audio: str
    expires_at: datetime

@dataclass
class AppState:
    current_report: Optional[ProcessedReport]
    current_segment: int
    playback_state: str  # "playing", "paused", "stopped"
    language: str
    disclaimer_shown: bool
    disclaimer_acknowledged: bool

# Streamlit session state
if 'app_state' not in st.session_state:
    st.session_state.app_state = AppState(
        current_report=None,
        current_segment=0,
        playback_state="stopped",
        language="hi",
        disclaimer_shown=False,
        disclaimer_acknowledged=False
    )
```

## Data Models

### Core Entities

**Medical Report**:
```python
from dataclasses import dataclass
from typing import List
from datetime import datetime
from enum import Enum

class ReportStatus(Enum):
    UPLOADED = "uploaded"
    OCR_PROCESSING = "ocr_processing"
    AI_PROCESSING = "ai_processing"
    TTS_GENERATING = "tts_generating"
    COMPLETED = "completed"
    FAILED = "failed"
    EXPIRED = "expired"

@dataclass
class Page:
    page_number: int
    image_path: str
    width: int
    height: int
    text_regions: List[TextRegion]

@dataclass
class MedicalReport:
    id: str
    user_id: str
    uploaded_at: datetime
    expires_at: datetime
    image_path: str
    pages: List[Page]
    status: ReportStatus
```

**Explanation Segment** (defined above in interfaces)

**User Preferences**:
```python
@dataclass
class UserPreferences:
    user_id: str
    preferred_language: str
    voice_gender: str  # "male", "female", "neutral"
    playback_speed: float
    auto_advance: bool
```

### Storage Architecture

For the MVP hackathon version, we use a simplified local storage approach:

**In-Memory Cache** (Python dictionary):
```python
# Global cache for job status and results
job_cache = {
    "job_id": {
        "status": JobStatus(...),
        "result": ProcessingResult(...) if completed
    }
}

# User preferences cache
user_prefs_cache = {
    "user_id": UserPreferences(...)
}
```

**File System Structure**:
```
medimozhi-ai/
├── uploads/              # Uploaded medical reports (24h TTL)
│   ├── {job_id}/
│   │   ├── original.jpg
│   │   └── metadata.json
├── outputs/              # Processed results (24h TTL)
│   ├── {job_id}/
│   │   ├── report.jpg
│   │   ├── result.json
│   │   └── audio/
│   │       ├── disclaimer.mp3
│   │       ├── segment-1.mp3
│   │       ├── segment-2.mp3
│   │       └── ...
└── logs/                 # Application logs
    └── app.log
```

**Cleanup Strategy**:
- Background thread runs every hour
- Deletes directories in uploads/ and outputs/ older than 24 hours
- Clears expired entries from in-memory cache

## API Specifications

### FastAPI Endpoints

**Base URL**: `http://localhost:8000/api/v1`

#### 1. Upload Medical Report

```http
POST /reports
Content-Type: multipart/form-data

Request Body:
- file: Image file (JPEG, PNG, PDF)
- language: string (hi, ta, te, bn, mr)
- user_id: string
- disclaimer_acknowledged: boolean

Response (202 Accepted):
{
  "job_id": "uuid",
  "status": "queued",
  "status_url": "/reports/status/{job_id}"
}
```

#### 2. Get Processing Status

```http
GET /reports/status/{job_id}

Response (200 OK):
{
  "job_id": "uuid",
  "status": "processing",
  "progress": 65,
  "current_step": "Generating audio explanations",
  "estimated_time_remaining": 12
}
```

#### 3. Get Processed Report

```http
GET /reports/{job_id}

Response (200 OK):
{
  "report_id": "uuid",
  "report_path": "/outputs/uuid/report.jpg",
  "explanation": {
    "segments": [
      {
        "id": "seg-1",
        "original_text": "Hemoglobin: 10.2 g/dL",
        "explanation": "आपका हीमोग्लोबिन 10.2 है जो सामान्य से कम है",
        "bounding_box": { "x": 120, "y": 450, "width": 200, "height": 30 },
        "audio_path": "/outputs/uuid/audio/segment-1.mp3",
        "priority": 2,
        "medical_terms": ["Hemoglobin"]
      }
    ],
    "metadata": {
      "language": "hi",
      "total_segments": 8,
      "processing_time": 28.5,
      "disclaimer_acknowledged": true
    }
  },
  "disclaimer_audio": "/outputs/uuid/audio/disclaimer.mp3",
  "expires_at": "2024-01-15T10:30:00Z"
}
```

#### 4. Update User Preferences

```http
PUT /users/preferences
Content-Type: application/json

Request Body:
{
  "user_id": "user123",
  "preferred_language": "hi",
  "voice_gender": "female",
  "playback_speed": 1.0,
  "auto_advance": true
}

Response (200 OK):
{
  "success": true,
  "preferences": { ... }
}
```

### Error Responses

```python
from pydantic import BaseModel
from typing import Optional, List

class ErrorResponse(BaseModel):
    error: dict
    
# Example error structure
{
  "error": {
    "code": "INVALID_IMAGE_FORMAT",
    "message": "Unsupported file type. Please upload JPEG, PNG, or PDF.",
    "details": {
      "field": "file",
      "value": "document.docx",
      "constraint": "Must be JPEG, PNG, or PDF"
    },
    "suggestions": [
      "Convert your document to PDF format",
      "Take a photo of the document"
    ]
  }
}
```

**Common Error Codes**:
- `INVALID_IMAGE_FORMAT`: Unsupported file type
- `IMAGE_TOO_LARGE`: File exceeds 10MB limit
- `OCR_FAILED`: Text extraction failed
- `LOW_IMAGE_QUALITY`: OCR confidence too low
- `BEDROCK_UNAVAILABLE`: AI service temporarily unavailable
- `RATE_LIMIT_EXCEEDED`: Too many requests (10 requests/hour per user)
- `DISCLAIMER_NOT_ACKNOWLEDGED`: User must accept disclaimer before processing

## Visual-Text Grounding Algorithm

### Detailed Algorithm

The core innovation of Medimozhi AI is the visual-text grounding algorithm that maps AI-generated explanations to spatial regions on medical reports.

**Input**:
- OCR result with text regions and bounding boxes
- Target language for explanations

**Output**:
- List of explanation segments with mapped bounding boxes
- Audio URLs for each segment
- Priority ordering

**Algorithm Steps**:

```python
def ground_explanations(ocr_result, language):
    # Step 1: Cluster text regions into semantic blocks
    clusters = cluster_text_regions(ocr_result.text_regions)
    
    # Step 2: For each cluster, get AI explanation
    segments = []
    for cluster in clusters:
        # Extract text from cluster
        cluster_text = " ".join([region.text for region in cluster.regions])
        
        # Call Bedrock for explanation
        explanation_data = call_bedrock_for_explanation(
            text=cluster_text,
            language=language
        )
        
        # Step 3: Map each explained term to spatial region
        for term_explanation in explanation_data.terms:
            # Find matching text region
            matched_region = find_matching_region(
                term=term_explanation.term,
                regions=cluster.regions
            )
            
            if matched_region:
                bbox = matched_region.bounding_box
            else:
                # Use cluster bounding box as fallback
                bbox = cluster.bounding_box
            
            # Step 4: Assign priority
            priority = classify_priority(term_explanation.explanation)
            
            # Step 5: Generate audio
            audio_url = generate_audio(
                text=term_explanation.explanation,
                language=language
            )
            
            segments.append(ExplanationSegment(
                id=generate_id(),
                original_text=term_explanation.term,
                explanation=term_explanation.explanation,
                bounding_box=bbox,
                audio_url=audio_url,
                priority=priority,
                medical_terms=[term_explanation.term]
            ))
    
    # Step 6: Resolve overlapping bounding boxes
    segments = resolve_overlaps(segments)
    
    # Step 7: Sort by priority and spatial order (top-to-bottom, left-to-right)
    segments = sort_segments(segments)
    
    return GroundedExplanation(
        segments=segments,
        metadata=create_metadata(language, segments)
    )
```

### Text Region Clustering

Groups nearby text regions into semantic blocks using spatial proximity and layout analysis.

```python
def cluster_text_regions(text_regions):
    # Use DBSCAN clustering based on spatial distance
    # Parameters tuned for medical report layouts
    clusters = []
    
    # Sort regions by y-coordinate (top to bottom)
    sorted_regions = sorted(text_regions, key=lambda r: r.bounding_box.y)
    
    current_cluster = []
    for region in sorted_regions:
        if not current_cluster:
            current_cluster.append(region)
            continue
        
        # Check if region is close to cluster
        last_region = current_cluster[-1]
        vertical_distance = region.bounding_box.y - (
            last_region.bounding_box.y + last_region.bounding_box.height
        )
        
        # If within 50 pixels vertically, add to cluster
        if vertical_distance < 50:
            current_cluster.append(region)
        else:
            # Start new cluster
            clusters.append(Cluster(regions=current_cluster))
            current_cluster = [region]
    
    # Add final cluster
    if current_cluster:
        clusters.append(Cluster(regions=current_cluster))
    
    return clusters
```

### Term Matching

Finds the text region that best matches an explained medical term.

```python
def find_matching_region(term, regions):
    # Try exact match first
    for region in regions:
        if term.lower() in region.text.lower():
            return region
    
    # Try fuzzy match (Levenshtein distance)
    best_match = None
    best_score = 0
    
    for region in regions:
        score = fuzzy_match_score(term, region.text)
        if score > best_score and score > 0.8:
            best_score = score
            best_match = region
    
    return best_match
```

### Priority Classification

Assigns priority based on medical significance keywords.

```python
def classify_priority(explanation):
    critical_keywords = [
        "abnormal", "critical", "urgent", "high risk",
        "असामान्य", "गंभीर", "तत्काल"  # Hindi examples
    ]
    
    important_keywords = [
        "elevated", "reduced", "borderline", "attention",
        "बढ़ा हुआ", "कम", "ध्यान"  # Hindi examples
    ]
    
    explanation_lower = explanation.lower()
    
    if any(kw in explanation_lower for kw in critical_keywords):
        return 1  # Critical
    elif any(kw in explanation_lower for kw in important_keywords):
        return 2  # Important
    else:
        return 3  # Routine
```

### Overlap Resolution

Merges segments with overlapping bounding boxes.

```python
def resolve_overlaps(segments):
    resolved = []
    skip_indices = set()
    
    for i, seg1 in enumerate(segments):
        if i in skip_indices:
            continue
        
        merged_segment = seg1
        
        for j, seg2 in enumerate(segments[i+1:], start=i+1):
            if j in skip_indices:
                continue
            
            overlap = calculate_overlap(
                seg1.bounding_box,
                seg2.bounding_box
            )
            
            if overlap > 0.3:  # 30% overlap threshold
                # Merge segments
                merged_segment = merge_segments(merged_segment, seg2)
                skip_indices.add(j)
        
        resolved.append(merged_segment)
    
    return resolved

def calculate_overlap(bbox1, bbox2):
    # Calculate intersection over union (IoU)
    x1 = max(bbox1.x, bbox2.x)
    y1 = max(bbox1.y, bbox2.y)
    x2 = min(bbox1.x + bbox1.width, bbox2.x + bbox2.width)
    y2 = min(bbox1.y + bbox1.height, bbox2.y + bbox2.height)
    
    if x2 < x1 or y2 < y1:
        return 0.0
    
    intersection = (x2 - x1) * (y2 - y1)
    area1 = bbox1.width * bbox1.height
    area2 = bbox2.width * bbox2.height
    union = area1 + area2 - intersection
    
    return intersection / union if union > 0 else 0.0
```

## Audio Generation and Synchronization

### Audio Generation Strategy

**Text-to-Speech Pipeline**:
1. Prepare explanation text with proper punctuation for natural pauses
2. Call Amazon Polly (via Bedrock) with language-specific voice
3. Add 500ms silence between segments
4. Compress to 64kbps MP3
5. Upload to S3 with 24-hour TTL
6. Return CDN URL

**Voice Selection**:
- Hindi: Aditi (female), Raveena (female)
- Tamil: Use neural voices when available
- Telugu: Use neural voices when available
- Bengali: Use neural voices when available
- Marathi: Use neural voices when available

**Audio Optimization**:
- Bitrate: 64kbps (balance between quality and file size)
- Sample rate: 22.05 kHz
- Format: MP3 (universal browser support)
- Average file size: ~50KB per 30-second segment

### Synchronization Approach

**Streamlit-Based Synchronization**:

```python
import streamlit as st
from typing import List
import time

class AudioVisualSynchronizer:
    def __init__(self, segments: List[ExplanationSegment]):
        self.segments = segments
        self.current_segment_index = 0
        
        # Initialize session state
        if 'playback_state' not in st.session_state:
            st.session_state.playback_state = 'stopped'
        if 'current_segment' not in st.session_state:
            st.session_state.current_segment = 0
    
    def play_segment(self, index: int):
        """Play a specific segment and highlight its bounding box."""
        if index < 0 or index >= len(self.segments):
            return
        
        st.session_state.current_segment = index
        segment = self.segments[index]
        
        # Highlight bounding box in UI
        self.highlight_bounding_box(segment.bounding_box)
        
        # Play audio using Streamlit audio widget
        st.audio(segment.audio_path, format='audio/mp3')
        
        # Update playback state
        st.session_state.playback_state = 'playing'
    
    def highlight_bounding_box(self, bbox: BoundingBox):
        """Update UI to highlight the current bounding box."""
        # Store highlighted bbox in session state
        st.session_state.highlighted_bbox = bbox
        # Trigger UI rerender with highlighted box
        st.rerun()
    
    def play_next_segment(self):
        """Auto-advance to next segment."""
        if st.session_state.current_segment < len(self.segments) - 1:
            self.play_segment(st.session_state.current_segment + 1)
    
    def pause(self):
        """Pause playback."""
        st.session_state.playback_state = 'paused'
    
    def resume(self):
        """Resume playback."""
        st.session_state.playback_state = 'playing'
    
    def seek_to_segment(self, index: int):
        """Jump to a specific segment."""
        self.play_segment(index)

# Usage in Streamlit app
def render_interactive_report(report: ProcessedReport):
    """Render medical report with interactive bounding boxes."""
    
    # Display disclaimer audio first
    if not st.session_state.get('disclaimer_played', False):
        st.warning("⚠️ Please listen to the medical disclaimer before proceeding")
        st.audio(report.disclaimer_audio, format='audio/mp3')
        if st.button("I acknowledge the disclaimer"):
            st.session_state.disclaimer_played = True
            st.rerun()
        return
    
    # Create synchronizer
    sync = AudioVisualSynchronizer(report.segments)
    
    # Display report image with bounding boxes
    col1, col2 = st.columns([2, 1])
    
    with col1:
        # Render image with bounding boxes using st.image or canvas
        st.image(report.image_path)
        
        # Overlay bounding boxes (using streamlit-drawable-canvas or custom component)
        # Highlight current segment's bounding box
        
    with col2:
        st.subheader("Explanations")
        
        # Navigation controls
        col_prev, col_play, col_next = st.columns(3)
        with col_prev:
            if st.button("⏮️ Previous"):
                sync.play_segment(st.session_state.current_segment - 1)
        with col_play:
            if st.session_state.playback_state == 'playing':
                if st.button("⏸️ Pause"):
                    sync.pause()
            else:
                if st.button("▶️ Play"):
                    sync.resume()
        with col_next:
            if st.button("⏭️ Next"):
                sync.play_next_segment()
        
        # Display current segment explanation
        if st.session_state.current_segment < len(report.segments):
            current = report.segments[st.session_state.current_segment]
            st.info(f"**{current.original_text}**")
            st.write(current.explanation)
            
            # Audio player for current segment
            st.audio(current.audio_path, format='audio/mp3')
```

**Preloading Strategy**:
- Streamlit automatically handles audio loading
- Use st.cache_data for processed reports
- Store audio files locally for fast access

## Technology Stack

### Backend

**Runtime**: Python 3.10+
- Modern Python features (type hints, dataclasses, async/await)
- Excellent library ecosystem for ML/AI
- Strong AWS SDK (boto3) support

**Framework**: FastAPI
- High-performance async framework
- Automatic API documentation (OpenAPI/Swagger)
- Built-in validation with Pydantic
- Easy integration with AWS services

**External Services**:
- **EasyOCR**: Python-based OCR engine for text extraction
- **Amazon Bedrock**: Claude 3 Haiku for AI explanations and TTS
- **Local File System**: Temporary storage with automatic cleanup

### Frontend

**Framework**: Streamlit
- Rapid prototyping for data applications
- Built-in widgets for file upload, audio playback
- Session state management
- Easy canvas rendering for bounding boxes
- Perfect for MVP/hackathon development

**UI Components**:
- `st.file_uploader`: Medical report upload
- `st.selectbox`: Language selection
- `st.audio`: Audio playback
- `st.canvas`: Interactive bounding box visualization
- `st.checkbox`: Disclaimer acknowledgment
- `st.progress`: Processing status

### Infrastructure (MVP)

**Hosting**: Local development server
- FastAPI backend: `uvicorn main:app --reload`
- Streamlit frontend: `streamlit run app.py`
- No cloud deployment for hackathon MVP

**Storage**: Local file system
- `uploads/`: Temporary uploaded reports
- `outputs/`: Processed results and audio
- In-memory Python dict for caching

**Monitoring**: Python logging
- Console output for debugging
- File-based logs in `logs/app.log`

### Development Tools

- **Package Manager**: pip with requirements.txt
- **Virtual Environment**: venv or conda
- **Testing**: pytest for unit and property tests
- **Linting**: black (formatter) + flake8 (linter)
- **Type Checking**: mypy for static type analysis
- **API Documentation**: FastAPI auto-generated Swagger UI

## Implementation Considerations

### Performance Optimization

**OCR Processing**:
- Run EasyOCR with GPU support if available (CUDA)
- Use CPU fallback for development machines
- Cache OCR results in memory during processing

**API Response Times**:
- Target: < 30 seconds for single-page report
- Parallel processing where possible (OCR + Bedrock calls)
- Use FastAPI background tasks for long-running operations

**Frontend Performance**:
- Streamlit caching for processed reports
- Lazy load images and audio
- Use st.spinner for loading states

### Security Measures

**Data Protection**:
- Local file system with restricted permissions
- No permanent storage of medical reports
- Automatic deletion after 24 hours via cleanup thread

**API Security**:
- Basic rate limiting (10 requests/hour per user)
- Input validation with Pydantic models
- File size limits (10MB max)

**Disclaimer Enforcement**:
- Mandatory disclaimer display on first app launch
- Audio disclaimer playback before processing
- Checkbox acknowledgment required before upload
- Processing blocked if disclaimer not acknowledged

### Scalability (Future Considerations)

For production deployment beyond MVP:
- Migrate to cloud storage (S3)
- Add Redis for distributed caching
- Use message queue (SQS) for async processing
- Deploy on AWS Lambda or ECS

### Localization

**Language Support**:
- i18n for UI strings in Streamlit
- Language-specific prompts for Bedrock
- Voice selection based on language
- Supported languages: Hindi, Tamil, Telugu, Bengali, Marathi

**Cultural Considerations**:
- Use culturally appropriate medical terminology
- Avoid direct translations; use natural phrasing
- Test with native speakers for each language

### Accessibility

**Visual Accessibility**:
- High contrast bounding boxes
- Adjustable text size in Streamlit
- Clear visual indicators for active segments

**Audio Accessibility**:
- Adjustable playback speed (0.8x to 1.2x)
- Replay functionality for each segment
- Visual progress indicator during playback

### Error Recovery

**Retry Logic**:
- Exponential backoff for Bedrock API (1s, 2s, 4s, 8s, 16s)
- Retry OCR on transient failures (max 3 attempts)
- Log failed jobs for manual review

**Graceful Degradation**:
- If TTS fails, show text explanation only
- If grounding fails, show explanations without bounding boxes
- If OCR confidence low, flag regions but continue

**User Communication**:
- Clear error messages in vernacular language
- Actionable suggestions (e.g., "Try better lighting")
- Progress indicators during processing
- Estimated time remaining

### MVP Limitations

**Known Constraints for Hackathon**:
- Single-user local deployment (no multi-tenancy)
- No authentication/authorization
- No offline mode (requires internet for Bedrock)
- No persistent user preferences
- Limited to 10MB file uploads
- Basic rate limiting (in-memory counter)
- No production-grade monitoring

**Future Enhancements**:
- Multi-user support with authentication
- Cloud deployment (AWS/Azure/GCP)
- Offline mode with cached models
- Mobile app (React Native)
- Advanced analytics and reporting
- Integration with hospital systems


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property Reflection

After analyzing all acceptance criteria, I identified several areas of redundancy:

1. **File format validation (1.1)** and **OCR output structure (7.2)** both test input/output validation but at different layers
2. **Spatial accuracy (2.5)** is subsumed by the broader **grounding property (2.1)** when we test with tolerance
3. **Performance requirements (3.5, 7.5)** can be combined into a single end-to-end timing property
4. **Configuration requirements (3.2, 6.1, 7.1, 7.4, 8.1, 8.5)** are better tested as examples rather than properties
5. **Error message localization (10.1)** and **disclaimer audio (11.2)** both test language-specific content generation
6. **Data deletion (8.2, 8.3)** can be combined into a single retention policy property

The following properties represent the unique, testable behaviors after eliminating redundancy.

### Core Visual-Text Grounding Properties

**Property 1: Explanation-to-Region Mapping**

*For any* medical report processed by the system, every explanation segment must have a corresponding bounding box that maps to a valid text region on the report.

**Validates: Requirements 2.1**

**Property 2: Bounding Box Non-Overlap**

*For any* set of explanation segments generated for a report, the bounding boxes should have less than 30% overlap with each other (measured by intersection over union).

**Validates: Requirements 2.2**

**Property 3: Audio-Visual Synchronization**

*For any* explanation segment, when its audio plays, the corresponding bounding box must be highlighted in the UI, and when a bounding box is clicked, the correct audio segment must play.

**Validates: Requirements 2.3, 2.4**

**Property 4: Spatial Grounding Accuracy**

*For any* medical term that appears in both the OCR text and an explanation, the bounding box for that explanation must be within 10 pixels of the actual text region containing the term.

**Validates: Requirements 2.5**

### Document Processing Properties

**Property 5: Format Validation**

*For any* file upload, the system must accept files with extensions .jpg, .jpeg, .png, .pdf and reject all other formats with an appropriate error message.

**Validates: Requirements 1.1**

**Property 6: OCR Completeness**

*For any* uploaded medical report image, the OCR result must contain at least one text region with valid bounding box coordinates (x, y, width, height all non-negative).

**Validates: Requirements 1.2**

**Property 7: Layout Preservation**

*For any* medical report, the relative spatial ordering of text regions (top-to-bottom, left-to-right) in the OCR output must match the visual ordering in the original document.

**Validates: Requirements 1.3**

**Property 8: Corrupted Image Handling**

*For any* corrupted or unreadable image file, the system must return an error response with a descriptive error code and message, rather than crashing or hanging.

**Validates: Requirements 1.4**

**Property 9: Multi-Page Ordering**

*For any* multi-page PDF document, the pages in the processing result must appear in the same sequential order as in the original document.

**Validates: Requirements 1.5**

### Language and Audio Properties

**Property 10: Language-Specific Audio Generation**

*For any* supported language (Hindi, Tamil, Telugu, Bengali, Marathi), when a user selects that language, all generated audio URLs must return audio content in that language.

**Validates: Requirements 3.1**

**Property 11: Processing Time Bound**

*For any* standard single-page medical report (< 2MB, < 500 words), the total processing time from upload to completion must be less than 30 seconds.

**Validates: Requirements 3.5, 7.5**

### Medical Content Properties

**Property 12: Medical Term Extraction**

*For any* medical report containing test results or diagnoses, the system must identify and extract at least one medical term for explanation.

**Validates: Requirements 4.1**

**Property 13: Test Result Status Indication**

*For any* explanation of a test result (identified by numeric values with units), the explanation must contain a status indicator such as "normal", "high", "low", "elevated", or "reduced" in the target language.

**Validates: Requirements 4.2**

**Property 14: Priority Ordering**

*For any* set of explanation segments, segments with priority 1 (critical) must appear before segments with priority 2 (important), which must appear before segments with priority 3 (routine) in the output array.

**Validates: Requirements 4.4**

### Interactive Navigation Properties

**Property 15: Bounding Box Visibility**

*For any* processed report displayed in the UI, all bounding boxes from all explanation segments must be rendered and visible on the canvas.

**Validates: Requirements 5.1**

**Property 16: Selection Interaction**

*For any* bounding box, when a user clicks or taps on it, the system must zoom to that region and begin playing the associated audio segment.

**Validates: Requirements 5.2**

**Property 17: Auto-Advance Behavior**

*For any* audio segment that completes playback, if there is a next segment in the sequence, the system must automatically begin playing that next segment.

**Validates: Requirements 5.3**

**Property 18: Navigation Controls Presence**

*For any* processed report, the UI must provide functional controls for play, pause, next, previous, and replay operations.

**Validates: Requirements 5.4**

**Property 19: Pause-Resume Consistency**

*For any* audio segment, if playback is paused at time T and then resumed, playback must continue from time T (within 100ms tolerance).

**Validates: Requirements 5.5**

### Integration Properties

**Property 20: Bedrock API Integration**

*For any* medical report processing request, the system must make at least one API call to Amazon Bedrock with the extracted text as input.

**Validates: Requirements 6.2**

**Property 21: Bedrock Response Parsing**

*For any* valid response from Amazon Bedrock, the system must successfully parse the explanation and create at least one explanation segment with a mapped bounding box.

**Validates: Requirements 6.3**

**Property 22: Exponential Backoff on Failure**

*For any* Bedrock API failure, the system must retry with exponentially increasing delays (1s, 2s, 4s, 8s, 16s) up to a maximum of 5 attempts.

**Validates: Requirements 6.4**

**Property 23: Rate Limit Handling**

*For any* Bedrock API rate limit error (429 status), the system must queue the request and retry without losing the request data.

**Validates: Requirements 6.5**

**Property 24: OCR Output Structure**

*For any* successful OCR operation, the result must contain text content, bounding box coordinates (x, y, width, height), and a confidence score for each text region.

**Validates: Requirements 7.2**

**Property 25: Low Confidence Flagging**

*For any* text region with OCR confidence score below 0.7, the system must mark that region with a flag indicating potential inaccuracy.

**Validates: Requirements 7.3**

### Security and Privacy Properties

**Property 26: Data Retention Policy**

*For any* uploaded medical report, the system must not store the report in permanent storage, and all temporary files must have a TTL of exactly 24 hours.

**Validates: Requirements 8.2, 8.3**

### Offline and Connectivity Properties

**Property 27: Offline Report Access**

*For any* previously processed report that has been cached, when the system is in offline mode, the user must be able to view the report and play all cached audio segments.

**Validates: Requirements 9.1**

**Property 28: Sync on Reconnection**

*For any* processing request queued while offline, when internet connectivity is restored, the system must automatically submit that request for processing.

**Validates: Requirements 9.2**

**Property 29: Audio Compression**

*For any* generated audio file, the bitrate must be 64kbps or lower to minimize bandwidth usage.

**Validates: Requirements 9.4**

**Property 30: Connectivity Status Display**

*For any* application state, the UI must display the current connectivity status (online/offline) and indicate which features are available.

**Validates: Requirements 9.5**

### Error Handling Properties

**Property 31: Localized Error Messages**

*For any* error that occurs during processing, the error message returned to the user must be in the language selected by the user.

**Validates: Requirements 10.1**

**Property 32: OCR Failure Suggestions**

*For any* OCR extraction failure, the error response must include at least one actionable suggestion for improving image quality (e.g., "better lighting", "increase resolution", "improve focus").

**Validates: Requirements 10.2**

**Property 33: Unexplained Terms Reporting**

*For any* medical report where the AI engine cannot explain certain terms, the response must include a list of those unexplained terms.

**Validates: Requirements 10.3**

**Property 34: Progress Reporting**

*For any* report processing operation, the system must emit progress updates at least every 5 seconds, including current step and estimated time remaining.

**Validates: Requirements 10.4**

**Property 35: Completion Notification**

*For any* successfully completed processing operation, the system must send a completion notification and return the full annotated report with all bounding boxes.

**Validates: Requirements 10.5**

### Medical Safety Properties

**Property 36: Disclaimer Acknowledgment Required**

*For any* report processing request, the system must reject the request if the disclaimerAcknowledged field is false or missing.

**Validates: Requirements 11.3**

**Property 37: Audio Disclaimer Generation**

*For any* report processing request, the system must generate an audio disclaimer in the selected language and include it in the response.

**Validates: Requirements 11.2**

## Error Handling

### Error Categories

**1. Input Validation Errors**:
- Invalid file format
- File too large (> 10MB)
- Corrupted image
- Missing required fields

**Response**: 400 Bad Request with error code and suggestions

**2. Processing Errors**:
- OCR extraction failure
- Low OCR confidence across entire document
- Bedrock API timeout
- TTS generation failure

**Response**: 500 Internal Server Error with retry suggestion

**3. External Service Errors**:
- Bedrock API unavailable
- Bedrock rate limit exceeded
- S3 upload failure

**Response**: 503 Service Unavailable with exponential backoff retry

**4. Authentication Errors**:
- Invalid or expired token
- Missing authorization header

**Response**: 401 Unauthorized

**5. Rate Limiting Errors**:
- User exceeded request quota (10 requests/hour)

**Response**: 429 Too Many Requests with retry-after header

### Error Response Format

```typescript
interface ErrorResponse {
  error: {
    code: string
    message: string
    details?: {
      field?: string
      value?: any
      constraint?: string
    }
    suggestions?: string[]
    retryAfter?: number  // seconds
  }
}
```

### Error Recovery Strategies

**OCR Failures**:
1. Retry with different preprocessing (contrast adjustment, noise reduction)
2. If still fails, return error with image quality suggestions
3. Log failure for manual review

**Bedrock Failures**:
1. Implement exponential backoff (1s, 2s, 4s, 8s, 16s)
2. After 5 attempts, queue for later retry
3. If queue exceeds 100 items, reject new requests temporarily

**TTS Failures**:
1. Retry once immediately
2. If fails, return text-only explanations
3. Mark audio as unavailable in response

**S3 Upload Failures**:
1. Retry with exponential backoff
2. If fails after 3 attempts, return error to user
3. Clean up any partial uploads

### Graceful Degradation

**Scenario 1: TTS Service Unavailable**
- Continue processing without audio
- Return text explanations only
- Indicate audio unavailable in response

**Scenario 2: Low OCR Confidence**
- Flag low-confidence regions
- Continue with available text
- Warn user about potential inaccuracies

**Scenario 3: Partial Bedrock Failure**
- Process successfully extracted terms
- Report unexplained terms
- Return partial results

**Scenario 4: Offline Mode**
- Serve cached reports
- Queue new uploads
- Disable features requiring connectivity

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit tests and property-based tests to ensure comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and integration points
- Specific file format validation examples
- Error handling for known failure scenarios
- Integration between components
- UI component rendering

**Property-Based Tests**: Verify universal properties across all inputs
- Generate random medical reports with varying characteristics
- Test grounding algorithm with diverse text layouts
- Validate audio-visual synchronization across different segment counts
- Verify error handling with randomly generated invalid inputs

Together, these approaches provide comprehensive coverage: unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across the input space.

### Property-Based Testing Configuration

**Testing Library**: Hypothesis (for Python)

**Configuration**:
- Minimum 100 iterations per property test
- Seed-based reproducibility for failed tests
- Shrinking enabled to find minimal failing examples

**Test Tagging**: Each property test must include a comment referencing the design property:

```python
import pytest
from hypothesis import given, strategies as st
from hypothesis import settings

# Feature: medimozhi-ai, Property 1: Explanation-to-Region Mapping
@given(report=st.from_type(MedicalReport))
@settings(max_examples=100)
def test_every_explanation_has_valid_bounding_box(report):
    """Every explanation segment must have a valid bounding box."""
    result = process_report(report)
    
    for segment in result.explanation.segments:
        assert segment.bounding_box is not None
        assert segment.bounding_box.x >= 0
        assert segment.bounding_box.y >= 0
        assert segment.bounding_box.width > 0
        assert segment.bounding_box.height > 0
```

### Test Generators (Strategies)

**Medical Report Generator**:
```python
from hypothesis import strategies as st
from hypothesis.strategies import composite
import numpy as np

@composite
def medical_report_strategy(draw):
    """Generate random medical report for testing."""
    language = draw(st.sampled_from(['hi', 'ta', 'te', 'bn', 'mr']))
    disclaimer_ack = draw(st.booleans())
    
    # Generate random image data
    width = draw(st.integers(min_value=800, max_value=2000))
    height = draw(st.integers(min_value=1000, max_value=3000))
    image = np.random.randint(0, 255, (height, width, 3), dtype=np.uint8)
    
    return ProcessingRequest(
        report_image=image.tobytes(),
        language=language,
        user_id=draw(st.text(min_size=5, max_size=20)),
        disclaimer_acknowledged=disclaimer_ack
    )

@composite
def text_region_strategy(draw):
    """Generate random text region with bounding box."""
    return TextRegion(
        text=draw(st.text(min_size=1, max_size=100)),
        bounding_box=BoundingBox(
            x=draw(st.integers(min_value=0, max_value=1000)),
            y=draw(st.integers(min_value=0, max_value=1000)),
            width=draw(st.integers(min_value=10, max_value=500)),
            height=draw(st.integers(min_value=10, max_value=100))
        ),
        confidence=draw(st.floats(min_value=0.0, max_value=1.0)),
        language=draw(st.sampled_from(['en', 'hi', 'ta', 'te', 'bn', 'mr']))
    )

@composite
def ocr_result_strategy(draw):
    """Generate random OCR result."""
    num_regions = draw(st.integers(min_value=1, max_value=50))
    text_regions = [draw(text_region_strategy()) for _ in range(num_regions)]
    
    return OCRResult(
        text_regions=text_regions,
        page_metadata=PageMetadata(
            page_number=draw(st.integers(min_value=1, max_value=10)),
            image_width=draw(st.integers(min_value=800, max_value=2000)),
            image_height=draw(st.integers(min_value=1000, max_value=3000)),
            dpi=draw(st.sampled_from([72, 150, 300]))
        ),
        processing_time=draw(st.floats(min_value=0.1, max_value=15.0))
    )
```

### Unit Test Coverage

**Component Tests**:
- OCR Service: Test with sample medical reports
- Grounding Engine: Test term matching and overlap resolution
- TTS Service: Test audio generation for each language
- Processing Orchestrator: Test pipeline coordination
- Disclaimer Module: Test mandatory display and acknowledgment

**Integration Tests**:
- End-to-end processing of sample reports
- Bedrock API integration with mock responses
- File system upload and retrieval
- Error handling flows
- Disclaimer enforcement in processing pipeline

**UI Tests** (Streamlit):
- Bounding box rendering
- Audio playback controls
- Language selection
- Session state management
- Disclaimer display and acknowledgment flow

### Performance Testing

**Load Testing**:
- Simulate 100 concurrent users
- Measure API response times
- Monitor Bedrock API rate limits
- Test auto-scaling behavior

**Stress Testing**:
- Process large multi-page documents (50+ pages)
- Test with high-resolution images (10MB)
- Verify memory usage stays within limits

**Benchmarks**:
- OCR processing: < 15 seconds per page
- End-to-end processing: < 30 seconds for single page
- Audio generation: < 5 seconds per segment
- API response time: < 200ms (excluding processing)

### Security Testing

**Penetration Testing**:
- Test for SQL injection (if applicable)
- Test for XSS vulnerabilities
- Test authentication bypass attempts
- Test rate limiting effectiveness

**Data Privacy Testing**:
- Verify TLS 1.3 encryption
- Verify 24-hour data deletion
- Verify no data leakage in logs
- Verify secure credential storage

### Accessibility Testing

**Manual Testing**:
- Screen reader compatibility
- Keyboard navigation
- High contrast mode
- Text scaling

**Automated Testing**:
- WCAG 2.1 AA compliance checks
- Color contrast validation
- Alt text presence

### Localization Testing

**Language Testing**:
- Verify UI strings in all supported languages
- Verify audio generation in all languages
- Verify error messages in all languages
- Test with native speakers

**Cultural Testing**:
- Verify medical terminology appropriateness
- Verify voice selection appropriateness
- Test with cultural consultants

