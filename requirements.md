# Requirements Document: Medimozhi AI

## Introduction

Medimozhi AI is a visual-first medical assistant designed to help rural populations in Bharat understand their medical reports. The system maps spoken vernacular summaries directly onto scanned medical reports using visual bounding boxes, combining visual-text grounding with vernacular audio to bridge the gap between medical documentation and patient comprehension.

## Glossary

- **System**: The Medimozhi AI application
- **Medical_Report**: A scanned or digital document containing medical test results, diagnoses, or prescriptions
- **Bounding_Box**: A rectangular visual overlay that highlights a specific region on a medical report
- **Vernacular_Audio**: Spoken explanations in local Indian languages (Hindi, Tamil, Telugu, Bengali, etc.)
- **Visual_Text_Grounding**: The process of mapping spoken explanations to specific spatial regions on a document
- **OCR_Engine**: EasyOCR component that extracts text and spatial coordinates from medical reports
- **AI_Engine**: Amazon Bedrock (Claude 3 Haiku) component that generates medical explanations
- **User**: A person in rural Bharat seeking to understand their medical report
- **Text_Region**: A specific area on a medical report containing text with known spatial coordinates
- **Audio_Segment**: A portion of vernacular audio explanation linked to a specific text region
- **Medical_Term**: Technical medical vocabulary that requires simplification for lay understanding

## Requirements

### Requirement 1: Medical Report Processing

**User Story:** As a user, I want to upload my medical report, so that the system can analyze and explain it to me.

#### Acceptance Criteria

1. WHEN a user uploads a medical report image, THE System SHALL accept common image formats (JPEG, PNG, PDF)
2. WHEN a medical report is uploaded, THE OCR_Engine SHALL extract all visible text with spatial coordinates
3. WHEN text extraction is complete, THE System SHALL preserve the original document layout and structure
4. IF a medical report is unreadable or corrupted, THEN THE System SHALL return an error message indicating the issue
5. WHEN processing a multi-page report, THE System SHALL process each page sequentially and maintain page order

### Requirement 2: Visual-Text Grounding

**User Story:** As a user, I want to see which parts of my report are being explained, so that I can follow along visually.

#### Acceptance Criteria

1. WHEN the AI_Engine generates an explanation for a Medical_Term, THE System SHALL create a Bounding_Box around the corresponding Text_Region
2. WHEN multiple Medical_Terms are explained, THE System SHALL display distinct Bounding_Boxes for each term without overlap
3. WHEN a user taps or clicks on a Bounding_Box, THE System SHALL play the corresponding Audio_Segment
4. WHEN an Audio_Segment is playing, THE System SHALL highlight the associated Bounding_Box with a distinct visual indicator
5. THE System SHALL map each Audio_Segment to its corresponding Text_Region with spatial accuracy within 10 pixels

### Requirement 3: Vernacular Audio Generation

**User Story:** As a user, I want to hear explanations in my local language, so that I can understand my medical report without language barriers.

#### Acceptance Criteria

1. WHEN a user selects their preferred language, THE System SHALL generate audio explanations in that vernacular language
2. THE System SHALL support at least five major Indian languages (Hindi, Tamil, Telugu, Bengali, Marathi)
3. WHEN explaining a Medical_Term, THE AI_Engine SHALL simplify technical vocabulary into lay terms appropriate for the target language
4. WHEN generating audio, THE System SHALL use natural speech patterns appropriate for the selected vernacular language
5. THE System SHALL complete audio generation for a standard single-page report within 30 seconds

### Requirement 4: Medical Content Understanding

**User Story:** As a user, I want accurate explanations of my medical results, so that I can understand my health condition.

#### Acceptance Criteria

1. WHEN the AI_Engine analyzes a Medical_Report, THE System SHALL identify key medical findings, test results, and diagnoses
2. WHEN explaining test results, THE System SHALL indicate whether values are normal, high, or low
3. WHEN a Medical_Term has multiple meanings, THE AI_Engine SHALL use context from the report to determine the correct interpretation
4. THE System SHALL prioritize explaining critical or abnormal findings before routine information
5. WHEN generating explanations, THE AI_Engine SHALL avoid medical jargon and use simple, accessible language

### Requirement 5: Interactive Visual Navigation

**User Story:** As a user, I want to navigate through different sections of my report, so that I can focus on specific areas of interest.

#### Acceptance Criteria

1. WHEN a Medical_Report is displayed, THE System SHALL show all Bounding_Boxes simultaneously as a visual overview
2. WHEN a user selects a Bounding_Box, THE System SHALL zoom to that Text_Region and play the associated Audio_Segment
3. WHEN audio playback completes, THE System SHALL automatically advance to the next Bounding_Box in logical reading order
4. THE System SHALL provide navigation controls to move forward, backward, or replay any Audio_Segment
5. WHEN a user pauses playback, THE System SHALL maintain the current position and resume from that point when playback restarts

### Requirement 6: Amazon Bedrock Integration

**User Story:** As a system administrator, I want to use Amazon Bedrock for AI processing, so that we have reliable and scalable medical explanation generation.

#### Acceptance Criteria

1. THE System SHALL use Amazon Bedrock with Claude 3 Haiku model for all AI-powered explanation generation
2. WHEN the AI_Engine processes a Medical_Report, THE System SHALL send extracted text and context to Amazon Bedrock API
3. WHEN Amazon Bedrock returns a response, THE System SHALL parse the explanation and map it to corresponding Text_Regions
4. IF the Amazon Bedrock API is unavailable, THEN THE System SHALL queue the request and retry with exponential backoff
5. THE System SHALL handle Amazon Bedrock API rate limits gracefully without data loss

### Requirement 7: EasyOCR Integration

**User Story:** As a system administrator, I want to use EasyOCR for text extraction, so that we can accurately capture text and spatial coordinates from medical reports.

#### Acceptance Criteria

1. THE OCR_Engine SHALL use EasyOCR for all text extraction operations
2. WHEN EasyOCR processes a Medical_Report, THE System SHALL capture text content, bounding box coordinates, and confidence scores
3. WHEN OCR confidence is below 70%, THE System SHALL flag the Text_Region as potentially inaccurate
4. THE OCR_Engine SHALL support recognition of English and major Indian language scripts (Devanagari, Tamil, Telugu, Bengali)
5. WHEN processing a report, THE OCR_Engine SHALL complete text extraction within 15 seconds for a standard single-page document

### Requirement 8: Data Privacy and Security

**User Story:** As a user, I want my medical information to be kept private and secure, so that my health data is protected.

#### Acceptance Criteria

1. WHEN a user uploads a Medical_Report, THE System SHALL encrypt the data in transit using TLS 1.3
2. THE System SHALL not store Medical_Reports permanently after processing is complete
3. WHEN processing is complete, THE System SHALL delete all uploaded medical images within 24 hours
4. THE System SHALL not share user medical data with third parties without explicit consent
5. WHEN accessing Amazon Bedrock, THE System SHALL use secure API credentials and follow AWS security best practices

### Requirement 9: Offline Capability and Rural Accessibility

**User Story:** As a user in a rural area with limited connectivity, I want to use the system with minimal internet requirements, so that I can access medical explanations despite connectivity challenges.

#### Acceptance Criteria

1. WHERE offline mode is enabled, THE System SHALL allow users to view previously processed reports and play cached audio
2. WHEN internet connectivity is restored, THE System SHALL synchronize any pending processing requests
3. THE System SHALL provide a lightweight mobile interface optimized for low-bandwidth connections
4. WHEN downloading audio explanations, THE System SHALL compress audio files to minimize data usage
5. THE System SHALL indicate current connectivity status and available offline features to the user

### Requirement 10: Error Handling and User Feedback

**User Story:** As a user, I want clear feedback when something goes wrong, so that I understand what happened and what to do next.

#### Acceptance Criteria

1. WHEN an error occurs during report processing, THE System SHALL display a user-friendly error message in the selected vernacular language
2. IF OCR extraction fails, THEN THE System SHALL suggest image quality improvements (better lighting, focus, resolution)
3. WHEN the AI_Engine cannot interpret a Medical_Term, THE System SHALL indicate which terms could not be explained
4. THE System SHALL provide a progress indicator during report processing showing current step and estimated time remaining
5. WHEN processing completes successfully, THE System SHALL notify the user and display the annotated report with all Bounding_Boxes

### Requirement 11: Medical Safety and Responsibility

**User Story:** As a user, I want to understand that this is an informational tool, so that I make appropriate medical decisions with qualified healthcare professionals.

#### Acceptance Criteria

1. WHEN a user first launches the application, THE System SHALL display a mandatory disclaimer stating: "This is an AI-generated summary for information only. Please consult a qualified doctor for medical decisions."
2. WHEN a user begins processing a Medical_Report, THE System SHALL play an audio disclaimer in the selected vernacular language with the same message
3. THE System SHALL require user acknowledgment of the disclaimer before proceeding with report analysis
4. THE System SHALL NOT provide medical diagnoses, treatment recommendations, or prescriptive medical advice
5. WHEN generating explanations, THE AI_Engine SHALL focus exclusively on simplifying and explaining existing report findings without adding clinical interpretations or recommendations
