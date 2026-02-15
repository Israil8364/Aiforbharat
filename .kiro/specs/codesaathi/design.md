# Design Document: CodeSaathi

## Overview

CodeSaathi is an AI-powered coding companion that provides culturally intelligent debugging assistance to Indian CS students through voice-based Hinglish interaction. The system architecture follows a modular design with offline-first capabilities, supporting voice input processing, multi-language bug detection, roast-based feedback generation, and multiplayer debugging sessions.

The system is designed to run on resource-constrained devices (mobile phones, low-end laptops) with a total app size under 150MB. It uses lightweight local models (Whisper Tiny, Gemma-2B, CodeT5) for offline operation and can sync with cloud services when online for multiplayer features and leaderboards.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        UI[Gradio UI]
        Voice[Voice Input]
        Display[Display Output]
    end
    
    subgraph "API Layer"
        API[FastAPI Server]
        Session[Session Manager]
        Auth[Auth Handler]
    end
    
    subgraph "Processing Layer"
        VP[Voice Processor]
        BA[Bug Analyzer]
        RE[Roast Engine]
        CF[Code Fixer]
        ID[Interview Drill]
        DB[Debug Battle Manager]
    end
    
    subgraph "Model Layer"
        Whisper[Whisper Tiny]
        Gemma[Gemma-2B]
        CodeT5[CodeT5-base]
        Llama[Llama3.1-mini]
    end
    
    subgraph "Storage Layer"
        SQLite[(SQLite DB)]
        Cache[Local Cache]
    end
    
    Voice --> VP
    UI --> API
    API --> Session
    Session --> VP
    Session --> BA
    Session --> RE
    Session --> CF
    Session --> ID
    Session --> DB
    
    VP --> Whisper
    BA --> CodeT5
    BA --> Gemma
    RE --> Gemma
    CF --> CodeT5
    ID --> Llama
    
    Session --> SQLite
    VP --> Cache
    BA --> Cache
    
    Display --> UI
```

### Deployment Architecture

The system supports three deployment modes:

1. **Web Application** (HuggingFace Spaces): Fully online, shared infrastructure
2. **Mobile Application** (Android APK): Offline-first with optional sync
3. **VS Code Extension**: Integrated development environment plugin

### Offline-First Design

The system prioritizes local processing:
- All AI models run locally (Whisper Tiny 39MB, Gemma-2B, CodeT5)
- SQLite database stores all user data locally
- Online features (multiplayer, leaderboards) gracefully degrade when offline
- Background sync when connectivity is restored

## Components and Interfaces

### 1. Voice Processor

**Responsibility**: Convert Hinglish voice input to structured text with code context extraction.

**Interface**:
```python
class VoiceProcessor:
    def transcribe_audio(audio_bytes: bytes, language: str = "hi") -> str:
        """
        Transcribe audio to text using Whisper Tiny.
        
        Args:
            audio_bytes: Raw audio data
            language: Language code (hi, ta, te, bn, mr, etc.)
            
        Returns:
            Transcribed text string
        """
        pass
    
    def extract_code_context(text: str) -> CodeContext:
        """
        Extract code snippet, error description, and context from transcribed text.
        
        Args:
            text: Transcribed Hinglish text
            
        Returns:
            CodeContext with code_snippet, error_desc, keywords
        """
        pass
    
    def filter_noise(audio_bytes: bytes) -> bytes:
        """
        Apply noise reduction to audio input.
        
        Args:
            audio_bytes: Raw audio with potential background noise
            
        Returns:
            Filtered audio bytes
        """
        pass
```

**Dependencies**:
- Whisper Tiny model (39MB)
- Audio preprocessing library (librosa or soundfile)

**Implementation Notes**:
- Use Whisper Tiny with language parameter set to "hi" for Hinglish
- Extract code keywords using regex patterns for common programming terms
- Cache transcription results to avoid reprocessing

### 2. Bug Analyzer

**Responsibility**: Detect and categorize syntax, logic, and runtime errors in Python, JavaScript, and C++ code.

**Interface**:
```python
class BugAnalyzer:
    def analyze_code(code: str, language: str) -> BugReport:
        """
        Analyze code for errors and return detailed bug report.
        
        Args:
            code: Source code string
            language: Programming language (python, javascript, cpp)
            
        Returns:
            BugReport with errors, severity, category
        """
        pass
    
    def detect_syntax_errors(code: str, language: str) -> List[SyntaxError]:
        """
        Detect syntax errors using language-specific parsers.
        
        Args:
            code: Source code string
            language: Programming language
            
        Returns:
            List of syntax errors with line numbers
        """
        pass
    
    def detect_logic_errors(code: str, language: str) -> List[LogicError]:
        """
        Detect logic errors using static analysis and AI models.
        
        Args:
            code: Source code string
            language: Programming language
            
        Returns:
            List of potential logic errors
        """
        pass
    
    def categorize_error(error: Error) -> ErrorCategory:
        """
        Categorize error by type and severity.
        
        Args:
            error: Detected error object
            
        Returns:
            ErrorCategory (syntax/logic/runtime, critical/major/minor)
        """
        pass
```

**Dependencies**:
- Language-specific parsers (ast for Python, esprima for JavaScript, clang for C++)
- CodeT5 model for logic error detection
- Gemma-2B for semantic analysis

**Implementation Notes**:
- Use native language parsers for syntax errors (fast, accurate)
- Use CodeT5 for logic error detection (slower but catches subtle bugs)
- Cache analysis results keyed by code hash

### 3. Roast Engine

**Responsibility**: Generate culturally intelligent, humorous feedback with educational value.

**Interface**:
```python
class RoastEngine:
    def generate_roast(bug: BugReport, level: int, language: str) -> Roast:
        """
        Generate roast based on bug type, severity, and user preferences.
        
        Args:
            bug: BugReport from Bug Analyzer
            level: Roast intensity (1=soft, 2=spicy, 3=savage)
            language: Output language for roast
            
        Returns:
            Roast with humor, explanation, and learning takeaway
        """
        pass
    
    def ensure_cultural_appropriateness(roast: str, language: str) -> str:
        """
        Filter roast for cultural appropriateness.
        
        Args:
            roast: Generated roast text
            language: Target language
            
        Returns:
            Filtered roast text
        """
        pass
    
    def extract_learning_takeaway(bug: BugReport) -> str:
        """
        Generate educational takeaway from bug.
        
        Args:
            bug: BugReport from Bug Analyzer
            
        Returns:
            Learning takeaway string
        """
        pass
```

**Dependencies**:
- Gemma-2B model for roast generation
- Cultural context database (common Indian student references)
- Profanity filter for level 3 roasts

**Implementation Notes**:
- Use prompt engineering with Gemma-2B to control humor intensity
- Maintain database of culturally relevant analogies (cricket, Bollywood, college life)
- Ensure educational content percentage: Level 1 (80%), Level 2 (60%), Level 3 (50%)

### 4. Code Fixer

**Responsibility**: Generate corrected code with explanations.

**Interface**:
```python
class CodeFixer:
    def fix_code(code: str, bug: BugReport, language: str) -> FixedCode:
        """
        Generate corrected version of buggy code.
        
        Args:
            code: Original buggy code
            bug: BugReport with error details
            language: Programming language
            
        Returns:
            FixedCode with corrected code, diff, and explanation
        """
        pass
    
    def generate_diff(original: str, fixed: str) -> Diff:
        """
        Generate line-by-line diff between original and fixed code.
        
        Args:
            original: Original code
            fixed: Fixed code
            
        Returns:
            Diff object with highlighted changes
        """
        pass
    
    def explain_fix(diff: Diff, language: str) -> str:
        """
        Generate Hinglish explanation of the fix.
        
        Args:
            diff: Code diff object
            language: Output language
            
        Returns:
            Explanation string
        """
        pass
```

**Dependencies**:
- CodeT5-base model for code correction
- difflib for diff generation
- Gemma-2B for explanation generation

**Implementation Notes**:
- Preserve original variable names and code structure
- Use CodeT5 with constrained decoding to maintain style
- Generate explanations in target language using Gemma-2B

### 5. Interview Drill Manager

**Responsibility**: Manage timed interview practice sessions with scoring.

**Interface**:
```python
class InterviewDrillManager:
    def start_drill(user_id: str) -> DrillSession:
        """
        Start new interview drill session with recent bug.
        
        Args:
            user_id: User identifier
            
        Returns:
            DrillSession with bug, timer, and session_id
        """
        pass
    
    def analyze_response(response: str, bug: BugReport) -> DrillScore:
        """
        Analyze user's explanation and calculate score.
        
        Args:
            response: User's verbal explanation
            bug: Original bug being explained
            
        Returns:
            DrillScore with clarity, root_cause, structure scores
        """
        pass
    
    def generate_feedback(score: DrillScore) -> str:
        """
        Generate improvement feedback for scores below 70%.
        
        Args:
            score: DrillScore object
            
        Returns:
            Feedback string with specific improvement suggestions
        """
        pass
```

**Dependencies**:
- Llama3.1-mini for response analysis
- Timer utility
- SQLite for session storage

**Implementation Notes**:
- Select bugs from user's recent history (last 20 sessions)
- Use Llama3.1-mini to score responses on three dimensions
- Store drill results for progress tracking

### 6. Debug Battle Manager

**Responsibility**: Manage multiplayer debugging sessions with ranking and scoring.

**Interface**:
```python
class DebugBattleManager:
    def create_session() -> TeamSession:
        """
        Create new team session with unique shareable link.
        
        Returns:
            TeamSession with session_id, link, and expiry (24hrs)
        """
        pass
    
    def join_session(session_id: str, user_id: str) -> bool:
        """
        Add user to existing team session.
        
        Args:
            session_id: Team session identifier
            user_id: User identifier
            
        Returns:
            True if join successful, False if session full/expired
        """
        pass
    
    def rank_bugs(bugs: List[BugReport]) -> BugRankings:
        """
        Rank bugs by Funniest, Most Dangerous, Fresher Classic.
        
        Args:
            bugs: List of bugs from all participants
            
        Returns:
            BugRankings with top bugs in each category
        """
        pass
    
    def calculate_scores(session: TeamSession) -> SessionScores:
        """
        Calculate individual and team scores.
        
        Args:
            session: Completed team session
            
        Returns:
            SessionScores with individual and team rankings
        """
        pass
    
    def export_summary(session: TeamSession) -> str:
        """
        Generate Bug Battle Summary report.
        
        Args:
            session: Completed team session
            
        Returns:
            Formatted summary string
        """
        pass
```

**Dependencies**:
- UUID generator for session links
- WebSocket for real-time updates
- SQLite for session storage

**Implementation Notes**:
- Use UUID4 for unique session identifiers
- Implement 10-participant limit per session
- Rank bugs using heuristics: Funniest (roast quality), Most Dangerous (severity), Fresher Classic (common beginner mistakes)

### 7. Progress Tracker

**Responsibility**: Track user progress, calculate placement scores, and identify weaknesses.

**Interface**:
```python
class ProgressTracker:
    def record_session(user_id: str, session: Session) -> None:
        """
        Record completed session to user history.
        
        Args:
            user_id: User identifier
            session: Completed session data
        """
        pass
    
    def calculate_placement_score(user_id: str) -> int:
        """
        Calculate placement readiness score (0-100).
        
        Args:
            user_id: User identifier
            
        Returns:
            Placement score with recent sessions weighted more heavily
        """
        pass
    
    def identify_weaknesses(user_id: str) -> List[WeaknessArea]:
        """
        Identify top 3 weakness areas from session history.
        
        Args:
            user_id: User identifier
            
        Returns:
            List of weakness areas (loops, arrays, recursion, etc.)
        """
        pass
    
    def recommend_challenges(weaknesses: List[WeaknessArea]) -> List[Challenge]:
        """
        Recommend targeted practice challenges.
        
        Args:
            weaknesses: Identified weakness areas
            
        Returns:
            List of recommended challenges
        """
        pass
```

**Dependencies**:
- SQLite for session history
- Statistical analysis library (numpy)

**Implementation Notes**:
- Use exponential decay for weighting recent sessions (decay factor 0.95)
- Identify weaknesses by clustering bug types
- Recommend challenges from curated database

## Data Models

### CodeContext
```python
@dataclass
class CodeContext:
    code_snippet: str
    error_description: str
    keywords: List[str]
    language: str
```

### BugReport
```python
@dataclass
class BugReport:
    error_type: str  # syntax, logic, runtime
    severity: str  # critical, major, minor
    line_number: int
    error_message: str
    suggested_fix: str
    category: str  # loops, arrays, recursion, etc.
```

### Roast
```python
@dataclass
class Roast:
    humor_text: str
    educational_content: str
    learning_takeaway: str
    intensity_level: int
```

### FixedCode
```python
@dataclass
class FixedCode:
    corrected_code: str
    diff: Diff
    explanation: str
    changed_lines: List[int]
```

### DrillSession
```python
@dataclass
class DrillSession:
    session_id: str
    user_id: str
    bug: BugReport
    start_time: datetime
    duration_seconds: int  # 120
    response: str
    score: Optional[DrillScore]
```

### DrillScore
```python
@dataclass
class DrillScore:
    clarity: int  # 0-30
    root_cause: int  # 0-40
    structure: int  # 0-30
    total: int  # 0-100
    feedback: str
```

### TeamSession
```python
@dataclass
class TeamSession:
    session_id: str
    shareable_link: str
    created_at: datetime
    expires_at: datetime
    participants: List[str]  # user_ids
    bugs: List[BugReport]
    rankings: Optional[BugRankings]
    scores: Optional[SessionScores]
```

### Session
```python
@dataclass
class Session:
    session_id: str
    user_id: str
    timestamp: datetime
    bug: BugReport
    roast: Roast
    fixed_code: FixedCode
    resolution_time_seconds: int
```

### User
```python
@dataclass
class User:
    user_id: str
    name: str
    college: Optional[str]
    preferred_language: str
    roast_level: int  # 1, 2, or 3
    placement_score: int
    session_count: int
    created_at: datetime
```

### Database Schema

```sql
-- Users table
CREATE TABLE users (
    user_id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    college TEXT,
    preferred_language TEXT DEFAULT 'hi',
    roast_level INTEGER DEFAULT 2,
    placement_score INTEGER DEFAULT 0,
    session_count INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Sessions table
CREATE TABLE sessions (
    session_id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    bug_type TEXT,
    bug_severity TEXT,
    bug_category TEXT,
    resolution_time_seconds INTEGER,
    code_language TEXT,
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);

-- Interview drills table
CREATE TABLE interview_drills (
    drill_id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    bug_id TEXT,
    response TEXT,
    clarity_score INTEGER,
    root_cause_score INTEGER,
    structure_score INTEGER,
    total_score INTEGER,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);

-- Team sessions table
CREATE TABLE team_sessions (
    session_id TEXT PRIMARY KEY,
    shareable_link TEXT UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP,
    status TEXT DEFAULT 'active'
);

-- Team participants table
CREATE TABLE team_participants (
    session_id TEXT,
    user_id TEXT,
    individual_score INTEGER,
    joined_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (session_id, user_id),
    FOREIGN KEY (session_id) REFERENCES team_sessions(session_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);

-- Leaderboards table
CREATE TABLE leaderboards (
    college TEXT,
    user_id TEXT,
    placement_score INTEGER,
    rank INTEGER,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (college, user_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Voice Processing Properties

**Property 1: Voice transcription performance**
*For any* valid audio input in Hinglish, the Voice_Processor should complete transcription within 3 seconds.
**Validates: Requirements 1.1, 10.3**

**Property 2: Code context extraction completeness**
*For any* transcribed text containing code references, the System should extract code snippet, error description, and keywords.
**Validates: Requirements 1.2**

**Property 3: Programming keyword identification**
*For any* text containing programming keywords in Hindi or English (loop, function, array, variable), the System should correctly identify all programming constructs.
**Validates: Requirements 1.3**

**Property 4: Offline model selection**
*For any* session in offline mode, the Voice_Processor should use the local Whisper Tiny model for speech-to-text conversion.
**Validates: Requirements 1.5**

### Bug Detection Properties

**Property 5: Bug detection performance**
*For any* code submission in Python, JavaScript, or C++, the Bug_Analyzer should identify all errors (syntax, logic, runtime) within 3 seconds.
**Validates: Requirements 2.1, 2.2, 2.3**

**Property 6: Error categorization completeness**
*For any* detected error, the System should assign both a type (syntax, logic, runtime, performance) and a severity level (critical, major, minor).
**Validates: Requirements 2.4, 2.5**

### Roast Generation Properties

**Property 7: Educational content ratio by level**
*For any* bug and roast level (1, 2, or 3), the Roast_Engine should generate content with educational percentage matching the level: level 1 (80%), level 2 (60%), level 3 (50%).
**Validates: Requirements 3.1, 3.2, 3.3**

**Property 8: Learning takeaway presence**
*For any* generated roast, the output should include at least one learning takeaway.
**Validates: Requirements 3.5**

**Property 9: Roast delivery completeness**
*For any* roast delivery, the System should display both the fixed code and a Hinglish explanation alongside the roast.
**Validates: Requirements 3.6, 3.7**

### Code Correction Properties

**Property 10: Code fix performance**
*For any* identified error, the Code_Fixer should generate corrected code within 3 seconds.
**Validates: Requirements 4.1**

**Property 11: Code structure preservation**
*For any* buggy code, the corrected version should preserve the original variable names and code structure.
**Validates: Requirements 4.2**

**Property 12: Change highlighting**
*For any* code fix, the System should identify and highlight the specific lines that were changed.
**Validates: Requirements 4.3**

**Property 13: Fix explanation completeness**
*For any* code fix, the System should provide a line-by-line explanation in Hinglish for all changed lines.
**Validates: Requirements 4.4**

### Multi-Language Properties

**Property 14: Language-specific output**
*For any* selected language (Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi, Odia), all System explanations should be in that language.
**Validates: Requirements 5.1**

**Property 15: Technical term accuracy**
*For any* explanation in a regional language, all technical programming terms should maintain accuracy.
**Validates: Requirements 5.3**

**Property 16: Language switch persistence**
*For any* language switch during a session, all subsequent interactions should use the new language.
**Validates: Requirements 5.4**

### Interview Drill Properties

**Property 17: Drill bug selection from history**
*For any* Interview Drill activation, the presented bug should be from the User's recent session history.
**Validates: Requirements 6.1**

**Property 18: Drill timer initialization**
*For any* Interview Drill start, the countdown timer should initialize to 120 seconds.
**Validates: Requirements 6.2**

**Property 19: Response analysis execution**
*For any* drill completion (timer expiry or submission), the System should analyze the response for clarity, root cause, and structure.
**Validates: Requirements 6.3**

**Property 20: Drill score calculation**
*For any* analyzed response, the total score should equal Clarity (30%) + Root Cause (40%) + Structure (30%), summing to 0-100.
**Validates: Requirements 6.4**

**Property 21: Low score feedback provision**
*For any* drill score below 70%, the System should provide specific improvement feedback and offer a retry option.
**Validates: Requirements 6.5, 6.6**

**Property 22: Drill score persistence**
*For any* completed Interview Drill, saving then retrieving the score from progress history should return the same score value.
**Validates: Requirements 6.7**

### Multiplayer Debug Battle Properties

**Property 23: Team session link uniqueness and expiry**
*For any* created Team_Session, the generated shareable link should be unique across all sessions and have an expiry time exactly 24 hours from creation.
**Validates: Requirements 7.1**

**Property 24: Bug collection from all participants**
*For any* active Team_Session, the System should collect and store bugs from all joined participants.
**Validates: Requirements 7.3**

**Property 25: Bug ranking by categories**
*For any* Team_Session with collected bugs, the System should rank bugs into exactly three categories: Funniest, Most Dangerous, and Fresher Classic.
**Validates: Requirements 7.4**

**Property 26: Session score calculation**
*For any* ended Team_Session, the System should calculate both individual scores (based on bug severity and fix quality) and team scores (aggregate of individual scores).
**Validates: Requirements 7.5, 7.6**

**Property 27: Battle summary export completeness**
*For any* ended Team_Session, the exported Bug Battle Summary should contain all individual scores and team scores.
**Validates: Requirements 7.7**

### Progress Tracking Properties

**Property 28: Session data persistence**
*For any* completed Session, recording then retrieving the session should return the same bug type, severity, and resolution time.
**Validates: Requirements 8.1**

**Property 29: Placement score calculation trigger**
*For any* User with 5 or more completed Sessions, the System should calculate a Placement_Score between 0 and 100.
**Validates: Requirements 8.2**

**Property 30: Recent session weighting**
*For any* Placement_Score calculation, recent sessions should have greater impact on the score than older sessions (exponential decay with factor 0.95).
**Validates: Requirements 8.3**

**Property 31: Weakness pattern identification**
*For any* User with repeated bugs in specific categories, the System should identify the top 3 weakness areas.
**Validates: Requirements 8.4**

**Property 32: Weakness-based recommendations**
*For any* identified weakness areas, the System should recommend at least one targeted practice challenge per weakness.
**Validates: Requirements 8.5**

**Property 33: Dashboard data completeness**
*For any* progress dashboard view, the display should include session count, average bug severity, and Placement_Score trend.
**Validates: Requirements 8.6**

### Offline Mode Properties

**Property 34: Offline model usage**
*For any* operation in offline mode, the System should use local models (Whisper Tiny for STT, Gemma-2B for roasts, CodeT5 for fixes) and not make external network calls.
**Validates: Requirements 9.1, 9.2, 9.3**

**Property 35: Offline feature restriction**
*For any* offline mode activation, multiplayer and leaderboard features should be disabled and return unavailable status.
**Validates: Requirements 9.4**

**Property 36: Offline-to-online data sync**
*For any* transition from offline to online mode, all local session data should be synced to the server and become retrievable via online queries.
**Validates: Requirements 9.5**

**Property 37: Offline debugging functionality**
*For any* single-player debugging operation in offline mode, all core features (voice input, bug detection, roast generation, code fixing) should complete successfully.
**Validates: Requirements 9.6**

### Performance Properties

**Property 38: Response time percentile**
*For any* batch of 100 user requests, at least 95 requests should receive responses within 3 seconds.
**Validates: Requirements 10.1**

**Property 39: Combined roast and fix performance**
*For any* bug processing, the combined time for roast generation and code fixing should be within 3 seconds.
**Validates: Requirements 10.4**

### Privacy and Security Properties

**Property 40: Code transmission consent**
*For any* code submission without explicit user consent, the System should not transmit the code to external servers (verified by network monitoring).
**Validates: Requirements 11.1**

**Property 41: Offline data locality**
*For any* operation in offline mode, all data should be stored in local device storage and not transmitted over network.
**Validates: Requirements 11.2**

**Property 42: Account deletion completeness**
*For any* account deletion, all associated code and session data should be permanently removed and become unretrievable within 24 hours.
**Validates: Requirements 11.3**

**Property 43: Team session data sharing restriction**
*For any* Team_Session participation, shared data with other participants should contain only bug summaries and not include full code snippets.
**Validates: Requirements 11.4**

**Property 44: Data encryption at rest**
*For any* stored user data, code snippets and session history should be encrypted (verified by inspecting storage format).
**Validates: Requirements 11.5**

### Leaderboard Properties

**Property 45: College leaderboard filtering**
*For any* User affiliated with a college, the displayed leaderboard should contain only Users from the same college.
**Validates: Requirements 12.2**

**Property 46: Leaderboard ranking by score**
*For any* leaderboard calculation, Users should be ranked in descending order by Placement_Score.
**Validates: Requirements 12.3**

**Property 47: Leaderboard display limits**
*For any* leaderboard display, exactly the top 10 Users should be shown with anonymized identifiers.
**Validates: Requirements 12.4**

**Property 48: Leaderboard opt-out exclusion**
*For any* User who opts out of leaderboards, their data should not appear in any leaderboard calculations or displays.
**Validates: Requirements 12.5**

## Error Handling

### Voice Processing Errors

**Audio Quality Issues**:
- When audio quality is too poor for transcription, return error message: "Audio quality insufficient. Please try again in a quieter environment."
- When audio contains no speech, return: "No speech detected. Please speak clearly into the microphone."
- When audio format is unsupported, return: "Audio format not supported. Please use WAV or MP3."

**Language Detection Failures**:
- When language cannot be detected, default to Hindi and log warning
- When unsupported language detected, return: "Language not supported. Please use Hinglish or select from supported languages."

### Bug Analysis Errors

**Code Parsing Failures**:
- When code cannot be parsed, return syntax error with line number
- When language cannot be detected, prompt user to specify language
- When code is empty, return: "No code provided. Please submit code for analysis."

**Model Inference Failures**:
- When CodeT5 fails, fall back to rule-based analysis
- When Gemma-2B fails, use template-based roast generation
- Log all model failures for monitoring

### Session Management Errors

**Team Session Errors**:
- When session link is expired, return: "Session expired. Please create a new session."
- When session is full (10 participants), return: "Session full. Maximum 10 participants allowed."
- When session ID is invalid, return: "Invalid session link. Please check the link and try again."

**Database Errors**:
- When database write fails, retry up to 3 times with exponential backoff
- When database read fails, return cached data if available
- When database is locked, wait up to 5 seconds before returning error

### Network Errors

**Offline Mode Transitions**:
- When network becomes unavailable, automatically switch to offline mode
- When network is restored, queue sync operation for background execution
- When sync fails, retry every 5 minutes up to 10 attempts

**Model Download Failures**:
- When model download fails, use cached model if available
- When no cached model exists, return: "Unable to download required models. Please check your internet connection."

## Testing Strategy

### Dual Testing Approach

CodeSaathi requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and integration points
- Example: Test that roast level 1 generates appropriate humor for a specific null pointer bug
- Example: Test that empty audio input returns the correct error message
- Example: Test that session link generation produces valid UUID format
- Edge case: Test 11th participant joining a full team session is rejected
- Edge case: Test audio with extreme background noise is handled gracefully
- Integration: Test that voice input → bug detection → roast generation pipeline works end-to-end

**Property-Based Tests**: Verify universal properties across all inputs
- Property: For any valid audio, transcription completes within 3 seconds
- Property: For any bug, roast contains learning takeaway
- Property: For any code fix, variable names are preserved
- Property: For any offline session, no network calls are made

### Property-Based Testing Configuration

**Framework**: Use Hypothesis (Python) for property-based testing

**Test Configuration**:
- Minimum 100 iterations per property test
- Each test tagged with feature name and property number
- Tag format: `# Feature: codesaathi, Property {N}: {property_text}`

**Example Property Test Structure**:
```python
from hypothesis import given, strategies as st
import pytest

# Feature: codesaathi, Property 8: Learning takeaway presence
@given(
    bug=st.builds(BugReport, 
                  error_type=st.sampled_from(['syntax', 'logic', 'runtime']),
                  severity=st.sampled_from(['critical', 'major', 'minor'])),
    level=st.integers(min_value=1, max_value=3)
)
@pytest.mark.property_test
def test_roast_contains_learning_takeaway(bug, level):
    """For any bug and roast level, generated roast should include learning takeaway."""
    roast_engine = RoastEngine()
    roast = roast_engine.generate_roast(bug, level, language="hi")
    
    assert roast.learning_takeaway is not None
    assert len(roast.learning_takeaway) > 0
    assert any(keyword in roast.learning_takeaway.lower() 
               for keyword in ['learn', 'remember', 'tip', 'सीखो', 'याद रखो'])
```

### Test Coverage Goals

**Unit Test Coverage**:
- 80% code coverage minimum
- 100% coverage for critical paths (bug detection, code fixing)
- All error handling paths tested

**Property Test Coverage**:
- All 48 correctness properties implemented as property tests
- Each property test runs minimum 100 iterations
- Properties cover all 12 requirements

### Testing Priorities

**Phase 1 - Core Functionality** (Must have):
- Voice transcription (Properties 1-4)
- Bug detection (Properties 5-6)
- Code fixing (Properties 10-13)
- Offline mode (Properties 34-37)

**Phase 2 - User Experience** (Should have):
- Roast generation (Properties 7-9)
- Multi-language support (Properties 14-16)
- Progress tracking (Properties 28-33)

**Phase 3 - Social Features** (Nice to have):
- Interview drills (Properties 17-22)
- Multiplayer battles (Properties 23-27)
- Leaderboards (Properties 45-48)

### Performance Testing

**Load Testing**:
- Simulate 1000 concurrent users for web deployment
- Measure response times under load
- Verify 95th percentile stays under 3 seconds

**Mobile Performance Testing**:
- Test on low-end Android devices (2GB RAM)
- Measure battery consumption during 30-minute session
- Verify app size stays under 150MB

**Offline Performance Testing**:
- Test all core features without network
- Measure local model inference times
- Verify offline-to-online sync completes within 10 seconds

### Security Testing

**Privacy Testing**:
- Verify no code transmitted without consent (network monitoring)
- Verify data encryption at rest (storage inspection)
- Verify account deletion removes all data (database queries)

**Input Validation Testing**:
- Test with malicious code inputs (SQL injection, XSS)
- Test with extremely large code files (>10MB)
- Test with invalid audio formats

### Integration Testing

**End-to-End Flows**:
1. Voice input → transcription → bug detection → roast → fix → display
2. User registration → session completion → progress tracking → leaderboard
3. Team session creation → participant joining → bug submission → ranking → summary export
4. Offline session → online transition → data sync → verification

**Model Integration Testing**:
- Verify Whisper Tiny correctly transcribes Hinglish
- Verify Gemma-2B generates culturally appropriate roasts
- Verify CodeT5 produces syntactically correct fixes
- Verify Llama3.1-mini scores interview responses accurately

### Continuous Testing

**Automated Test Execution**:
- Run all unit tests on every commit
- Run property tests nightly (due to longer execution time)
- Run integration tests before each release

**Test Monitoring**:
- Track test execution times
- Monitor property test failure rates
- Alert on test coverage drops below 80%
