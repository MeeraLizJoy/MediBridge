# Design Document: MediBridge-Bharat

## Overview

MediBridge-Bharat is a Python-based healthcare accessibility tool that bridges the gap between complex medical reports and rural healthcare understanding. The system uses a three-stage pipeline: OCR for text extraction, AI-powered analysis via Amazon Bedrock, and voice synthesis in Indian vernacular languages. The architecture prioritizes offline functionality, data privacy, and user-friendly interfaces suitable for rural healthcare workers and patients.

The system is built using Python with a Streamlit frontend for simplicity and rapid deployment. Amazon Bedrock provides the AI analysis capabilities using Claude models, while local OCR and TTS engines ensure core functionality works offline.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[Streamlit Web Interface]
        Voice[Voice Input/Output]
        Camera[Camera/File Upload]
    end
    
    subgraph "Processing Layer"
        OCR[OCR Engine<br/>EasyOCR/Tesseract]
        AI[AI Analyzer<br/>Amazon Bedrock Claude]
        TTS[Text-to-Speech<br/>gTTS/pyttsx3]
        Lang[Language Processor]
    end
    
    subgraph "Data Layer"
        Cache[Local Cache]
        Models[Offline Models]
        Logs[Audit Logs]
    end
    
    subgraph "External Services"
        Bedrock[Amazon Bedrock]
        Storage[AWS S3 - Optional]
    end
    
    UI --> OCR
    Camera --> OCR
    Voice --> Lang
    OCR --> AI
    AI --> TTS
    AI --> Lang
    TTS --> Voice
    
    AI <--> Bedrock
    OCR <--> Models
    TTS <--> Models
    
    Cache <--> OCR
    Cache <--> AI
    Cache <--> TTS
    Logs <--> AI
```

### Data Flow

```mermaid
sequenceDiagram
    participant User
    participant UI as Streamlit UI
    participant OCR as OCR Engine
    participant AI as AI Analyzer
    participant TTS as Voice Synthesizer
    participant Bedrock as Amazon Bedrock
    
    User->>UI: Upload medical report image
    UI->>OCR: Process image
    OCR->>OCR: Extract text (EasyOCR/Tesseract)
    OCR->>UI: Return extracted text
    UI->>User: Show extracted text for verification
    User->>UI: Confirm/correct text
    UI->>AI: Send verified text for analysis
    
    alt Online Mode
        AI->>Bedrock: Send text for analysis
        Bedrock->>AI: Return medical summary
    else Offline Mode
        AI->>AI: Use local models for basic analysis
    end
    
    AI->>UI: Return structured summary
    UI->>TTS: Convert summary to speech
    TTS->>TTS: Generate audio in selected language
    TTS->>UI: Return audio file
    UI->>User: Play audio summary
```

## Components and Interfaces

### 1. OCR Engine Component

**Purpose**: Extract text from medical report images with high accuracy

**Implementation**:
- **Primary**: EasyOCR for multi-language support and better accuracy
- **Fallback**: Tesseract OCR for faster processing when needed
- **Preprocessing**: OpenCV for image enhancement (contrast, noise reduction)

**Interface**:
```python
class OCREngine:
    def extract_text(self, image_path: str, language: str = 'en') -> OCRResult
    def preprocess_image(self, image: np.ndarray) -> np.ndarray
    def validate_extraction(self, text: str, confidence: float) -> bool
    
class OCRResult:
    text: str
    confidence: float
    bounding_boxes: List[BoundingBox]
    processing_time: float
```

**Key Features**:
- Multi-language support (English + Devanagari for Hindi)
- Confidence scoring for quality assessment
- Image preprocessing for better accuracy
- Batch processing for multi-page documents

### 2. AI Analyzer Component

**Purpose**: Process medical text and generate simplified summaries using Amazon Bedrock

**Implementation**:
- **Primary**: Amazon Bedrock with Claude 3 Haiku for cost-effectiveness
- **Fallback**: Local rule-based analysis for offline mode
- **Prompt Engineering**: Specialized prompts for medical text simplification

**Interface**:
```python
class AIAnalyzer:
    def analyze_medical_text(self, text: str, language: str) -> MedicalAnalysis
    def simplify_medical_terms(self, text: str, target_language: str) -> str
    def extract_key_information(self, text: str) -> KeyMedicalInfo
    def assess_urgency(self, analysis: MedicalAnalysis) -> UrgencyLevel
    
class MedicalAnalysis:
    summary: str
    key_findings: List[str]
    medications: List[Medication]
    urgency_level: UrgencyLevel
    confidence_score: float
    language: str
```

**Prompt Strategy**:
- Medical context awareness
- Simplification for rural users
- Cultural sensitivity for Indian healthcare context
- Structured output format for consistent parsing

### 3. Voice Synthesizer Component

**Purpose**: Convert medical summaries to natural speech in Indian vernacular languages

**Implementation**:
- **Online**: Google Text-to-Speech (gTTS) for high-quality voices
- **Offline**: pyttsx3 with system voices for basic functionality
- **Language Support**: Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi, Odia

**Interface**:
```python
class VoiceSynthesizer:
    def synthesize_speech(self, text: str, language: str, speed: float = 1.0) -> AudioFile
    def get_available_voices(self, language: str) -> List[Voice]
    def adjust_pronunciation(self, text: str, language: str) -> str
    def generate_audio_controls(self) -> AudioControls
    
class AudioFile:
    file_path: str
    duration: float
    format: str
    language: str
```

**Language Mapping**:
- Hindi: 'hi'
- Tamil: 'ta'
- Telugu: 'te'
- Bengali: 'bn'
- Marathi: 'mr'
- Gujarati: 'gu'
- Kannada: 'kn'
- Malayalam: 'ml'
- Punjabi: 'pa'
- Odia: 'or'

### 4. Language Processor Component

**Purpose**: Handle language detection, translation, and cultural adaptation

**Interface**:
```python
class LanguageProcessor:
    def detect_language(self, text: str) -> str
    def translate_medical_terms(self, terms: List[str], target_lang: str) -> Dict[str, str]
    def adapt_cultural_context(self, text: str, target_lang: str) -> str
    def validate_translation_quality(self, original: str, translated: str) -> float
```

### 5. Streamlit Frontend Component

**Purpose**: Provide intuitive web interface for rural users

**Key Features**:
- Large, clearly labeled buttons
- Visual feedback and progress indicators
- Multi-language interface
- Voice navigation support
- Mobile-responsive design

**Interface Structure**:
```python
class MediBridgeUI:
    def render_home_page(self) -> None
    def render_upload_interface(self) -> None
    def render_text_verification(self, extracted_text: str) -> str
    def render_summary_display(self, analysis: MedicalAnalysis) -> None
    def render_audio_player(self, audio_file: AudioFile) -> None
    def render_settings_page(self) -> None
```

## Data Models

### Core Data Structures

```python
@dataclass
class MedicalReport:
    id: str
    original_image_path: str
    extracted_text: str
    ocr_confidence: float
    processing_timestamp: datetime
    user_corrections: Optional[str] = None

@dataclass
class MedicalAnalysis:
    report_id: str
    summary: str
    key_findings: List[str]
    medications: List[Medication]
    test_results: List[TestResult]
    urgency_level: UrgencyLevel
    confidence_score: float
    language: str
    processing_model: str

@dataclass
class Medication:
    name: str
    dosage: str
    frequency: str
    duration: str
    instructions: str

@dataclass
class TestResult:
    test_name: str
    value: str
    normal_range: str
    status: str  # normal, abnormal, critical

@dataclass
class UserSession:
    session_id: str
    preferred_language: str
    accessibility_settings: Dict[str, Any]
    processing_history: List[str]
    created_at: datetime

@dataclass
class AudioOutput:
    file_path: str
    language: str
    duration: float
    text_content: str
    generation_timestamp: datetime
```

### Database Schema (SQLite for Local Storage)

```sql
-- Medical Reports Table
CREATE TABLE medical_reports (
    id TEXT PRIMARY KEY,
    original_image_path TEXT NOT NULL,
    extracted_text TEXT NOT NULL,
    ocr_confidence REAL NOT NULL,
    user_corrections TEXT,
    processing_timestamp DATETIME NOT NULL,
    session_id TEXT,
    FOREIGN KEY (session_id) REFERENCES user_sessions(session_id)
);

-- Medical Analyses Table
CREATE TABLE medical_analyses (
    id TEXT PRIMARY KEY,
    report_id TEXT NOT NULL,
    summary TEXT NOT NULL,
    key_findings TEXT NOT NULL, -- JSON array
    medications TEXT, -- JSON array
    test_results TEXT, -- JSON array
    urgency_level TEXT NOT NULL,
    confidence_score REAL NOT NULL,
    language TEXT NOT NULL,
    processing_model TEXT NOT NULL,
    created_at DATETIME NOT NULL,
    FOREIGN KEY (report_id) REFERENCES medical_reports(id)
);

-- User Sessions Table
CREATE TABLE user_sessions (
    session_id TEXT PRIMARY KEY,
    preferred_language TEXT NOT NULL,
    accessibility_settings TEXT, -- JSON object
    created_at DATETIME NOT NULL,
    last_active DATETIME NOT NULL
);

-- Audit Logs Table
CREATE TABLE audit_logs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    session_id TEXT,
    action TEXT NOT NULL,
    details TEXT, -- JSON object
    timestamp DATETIME NOT NULL,
    FOREIGN KEY (session_id) REFERENCES user_sessions(session_id)
);
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: OCR Processing Accuracy and Reliability
*For any* medical report image with readable printed text, the OCR engine should extract text with at least 90% accuracy and properly handle different document formats (lab reports, prescriptions, diagnostic reports) while flagging uncertain handwritten content for review.
**Validates: Requirements 1.1, 1.4, 1.5**

### Property 2: Image Quality Validation
*For any* image with poor quality characteristics (blur, low resolution, poor lighting), the OCR engine should detect quality issues and provide appropriate feedback requesting clearer images.
**Validates: Requirements 1.2**

### Property 3: Multi-page Document Consolidation
*For any* set of multiple page images from the same medical report, the system should combine them into a single coherent medical record maintaining proper sequence and content integrity.
**Validates: Requirements 1.3**

### Property 4: Medical Information Extraction Completeness
*For any* medical text containing diagnoses, medications, and test results, the AI analyzer should correctly identify and extract all key medical information including medication details (dosage, frequency, duration) while maintaining medical accuracy.
**Validates: Requirements 2.1, 2.4, 2.5**

### Property 5: Language Simplification with Accuracy Preservation
*For any* complex medical text, the AI analyzer should generate summaries using simple, non-technical language appropriate for rural users while preserving all critical medical information and highlighting urgent findings prominently.
**Validates: Requirements 2.2, 2.3**

### Property 6: Voice Synthesis Quality and Consistency
*For any* medical summary text, the voice synthesizer should convert it to natural-sounding speech with clear pronunciation of medical terminology, maintaining consistent voice quality across all supported vernacular languages.
**Validates: Requirements 3.1, 3.3, 3.5**

### Property 7: Multi-language Support Coverage
*For any* user language selection, the system should support all specified Indian vernacular languages (Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi, Odia) for both voice output and voice input recognition.
**Validates: Requirements 3.2, 8.3**

### Property 8: Error Handling with Localization
*For any* error condition that occurs during system operation, the system should display error messages in the user's selected language with clear next steps and provide appropriate audio feedback.
**Validates: Requirements 4.3, 4.4**

### Property 9: Data Security and Privacy Protection
*For any* patient medical data processed by the system, all information should be encrypted during transmission and storage, with secure local storage mechanisms and proper anonymization when sharing summaries unless explicitly authorized.
**Validates: Requirements 5.1, 5.3, 5.4**

### Property 10: Offline Functionality Preservation
*For any* system operation when internet connectivity is unavailable, the OCR engine, AI analyzer (basic mode), and voice synthesizer should continue to function using locally stored models and processing capabilities.
**Validates: Requirements 6.1, 6.2, 6.4**

### Property 11: Data Synchronization on Connectivity Restoration
*For any* processed data created while offline, when connectivity is restored, the system should properly sync all data and update language models without data loss or corruption.
**Validates: Requirements 6.3**

### Property 12: Quality Assurance with Confidence Scoring
*For any* AI analysis output, the system should provide confidence scores for key medical findings, allow manual corrections, learn from user feedback, and require explicit confirmation for critical medical values.
**Validates: Requirements 7.2, 7.3, 7.4**

### Property 13: Comprehensive Audit Logging
*For any* processing activity performed by the system, appropriate audit logs should be created and maintained for quality review and compliance purposes.
**Validates: Requirements 7.5**

### Property 14: Multi-modal Input Consistency
*For any* system function, the same operation should produce consistent results whether performed via touch gestures, voice commands, or other input modalities, with all functions remaining accessible through voice-only operation.
**Validates: Requirements 8.2, 8.5**

## Error Handling

### Error Categories and Response Strategies

**1. OCR Processing Errors**
- **Image Quality Issues**: Provide specific feedback (blur, lighting, resolution) with visual guides for improvement
- **Unsupported Formats**: Clear error messages with supported format list
- **Processing Failures**: Fallback to alternative OCR engine or manual text entry option

**2. AI Analysis Errors**
- **Network Connectivity Issues**: Automatic fallback to offline mode with user notification
- **API Rate Limits**: Queue requests and provide estimated wait times
- **Analysis Failures**: Provide basic rule-based analysis as fallback

**3. Voice Synthesis Errors**
- **Language Model Unavailable**: Fallback to alternative TTS engine or text display
- **Audio Generation Failures**: Retry with different voice settings or provide text alternative
- **Playback Issues**: Multiple audio format options and troubleshooting guidance

**4. Data Security Errors**
- **Encryption Failures**: Prevent data storage and alert user
- **Authentication Issues**: Clear re-authentication prompts
- **Storage Errors**: Secure cleanup and user notification

**5. User Interface Errors**
- **Input Recognition Failures**: Alternative input method suggestions
- **Navigation Issues**: Voice-guided recovery options
- **Display Problems**: High contrast mode and text size adjustments

### Error Recovery Mechanisms

```python
class ErrorHandler:
    def handle_ocr_error(self, error: OCRError, context: ProcessingContext) -> ErrorResponse
    def handle_ai_analysis_error(self, error: AIError, context: ProcessingContext) -> ErrorResponse
    def handle_voice_synthesis_error(self, error: TTSError, context: ProcessingContext) -> ErrorResponse
    def handle_network_error(self, error: NetworkError, context: ProcessingContext) -> ErrorResponse
    def log_error_for_analysis(self, error: Exception, context: ProcessingContext) -> None
```

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit testing and property-based testing to ensure comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and error conditions
- Integration points between components
- Specific medical report formats and edge cases
- Error handling scenarios
- UI component functionality

**Property Tests**: Verify universal properties across all inputs
- OCR accuracy across diverse medical documents
- AI analysis consistency and accuracy
- Voice synthesis quality across languages
- Security and privacy protection mechanisms

### Property-Based Testing Configuration

**Testing Framework**: Hypothesis (Python property-based testing library)
**Configuration**: Minimum 100 iterations per property test
**Test Tagging**: Each property test references its design document property

**Example Property Test Structure**:
```python
@given(medical_report_image=medical_report_strategy())
def test_ocr_accuracy_property(medical_report_image):
    """
    Feature: medibridge-bharat, Property 1: OCR Processing Accuracy and Reliability
    """
    result = ocr_engine.extract_text(medical_report_image)
    assert result.confidence >= 0.90
    assert len(result.text) > 0
    assert result.processing_time < 30.0  # seconds
```

### Test Data Strategy

**Medical Report Test Dataset**:
- Synthetic medical reports in multiple formats
- Various image quality levels (high, medium, low, poor)
- Different languages and scripts
- Handwritten and printed text combinations

**Language Testing**:
- Text samples in all supported vernacular languages
- Medical terminology in regional contexts
- Cultural adaptation validation

**Security Testing**:
- Encryption validation for all data paths
- Privacy protection verification
- Audit log completeness testing

### Performance Testing

**OCR Performance Targets**:
- Processing time: < 30 seconds per page
- Memory usage: < 500MB per document
- Accuracy: ≥ 90% for printed text

**AI Analysis Performance Targets**:
- Response time: < 10 seconds online, < 30 seconds offline
- Summary quality: Readability score appropriate for target audience
- Accuracy: ≥ 95% key information extraction

**Voice Synthesis Performance Targets**:
- Generation time: < 5 seconds per summary
- Audio quality: Clear pronunciation of medical terms
- Consistency: Similar quality across all supported languages

### Integration Testing

**End-to-End Workflows**:
- Complete medical report processing pipeline
- Offline mode functionality
- Multi-language switching
- Error recovery scenarios

**External Service Integration**:
- Amazon Bedrock API integration
- AWS S3 storage (if used)
- Network connectivity handling

### Accessibility Testing

**Voice Navigation Testing**:
- Complete system operation using voice only
- Multi-language voice command recognition
- Audio feedback quality and clarity

**Visual Accessibility Testing**:
- High contrast mode functionality
- Large text display options
- Screen reader compatibility

### Security and Privacy Testing

**Data Protection Validation**:
- Encryption verification for all data states
- PII anonymization testing
- Secure data deletion verification

**Compliance Testing**:
- Healthcare data regulation compliance
- Audit log completeness and security
- User consent and authorization workflows