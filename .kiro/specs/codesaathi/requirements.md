# Requirements Document: CodeSaathi

## Introduction

CodeSaathi is an AI-powered coding companion designed specifically for Indian CS students, particularly those from Tier 2/3 colleges. The system converts Hinglish voice input describing coding problems into culturally intelligent feedback, bug fixes, and learning opportunities. It supports offline-first operation, multiplayer debugging sessions, and interview preparation through roast-based learning methodology.

## Glossary

- **CodeSaathi**: The AI-powered coding companion system
- **Hinglish**: A hybrid language mixing Hindi and English commonly used by Indian students
- **Roast**: Humorous, culturally-aware feedback about coding mistakes that includes educational value
- **Voice_Processor**: Component that converts spoken Hinglish input to text
- **Bug_Analyzer**: Component that detects and categorizes code errors
- **Roast_Engine**: Component that generates culturally intelligent humorous feedback
- **Code_Fixer**: Component that generates corrected code
- **Interview_Drill**: Timed practice mode for interview preparation
- **Debug_Battle**: Multiplayer session where teams compete on bug fixing
- **Placement_Score**: 0-100 metric indicating interview readiness
- **Session**: A single interaction with the system (voice input → roast → fix)
- **User**: Indian CS student using the system
- **Team_Session**: Multiplayer debugging session with unique shareable link

## Requirements

### Requirement 1: Problem Input Processing

**User Story:** As a student, I want to describe my coding problem in Hinglish using text or voice, so that I can get help in the way that's most convenient for me.

#### Acceptance Criteria

1. WHEN a User types their coding problem in Hinglish, THE System SHALL accept the text input and extract the code snippet reference, error description, and context
2. WHEN a User types code-related keywords in Hindi or English, THE System SHALL correctly identify programming constructs (loop, function, array, variable)
3. WHEN a User optionally activates the microphone and speaks in Hinglish, THE Voice_Processor SHALL convert the audio to text within 3 seconds
4. WHEN the Voice_Processor receives audio input, THE System SHALL extract the code snippet reference, error description, and context from the transcribed text
5. WHEN voice input contains code-related keywords in Hindi or English, THE System SHALL correctly identify programming constructs (loop, function, array, variable)
6. WHEN the User speaks in noisy environments, THE Voice_Processor SHALL filter background noise and prioritize speech recognition
7. WHEN offline mode is active and voice input is used, THE Voice_Processor SHALL use the local Whisper Tiny model for speech-to-text conversion

### Requirement 2: Multi-Language Bug Detection

**User Story:** As a student, I want the system to detect bugs in my Python, JavaScript, or C++ code, so that I can learn from my mistakes.

#### Acceptance Criteria

1. WHEN a User submits code in Python, JavaScript, or C++, THE Bug_Analyzer SHALL identify syntax errors within 2 seconds
2. WHEN a User submits code in Python, JavaScript, or C++, THE Bug_Analyzer SHALL identify logic errors within 3 seconds
3. WHEN a User submits code in Python, JavaScript, or C++, THE Bug_Analyzer SHALL identify runtime errors within 2 seconds
4. WHEN the Bug_Analyzer detects an error, THE System SHALL categorize it by type (syntax, logic, runtime, performance)
5. WHEN the Bug_Analyzer detects an error, THE System SHALL assign a severity level (critical, major, minor)

### Requirement 3: Roast Generation and Delivery

**User Story:** As a student, I want to receive humorous but educational feedback about my bugs, so that learning feels engaging rather than discouraging.

#### Acceptance Criteria

1. WHEN a bug is detected and the User has selected roast level 1, THE Roast_Engine SHALL generate soft humor with 80% educational content
2. WHEN a bug is detected and the User has selected roast level 2, THE Roast_Engine SHALL generate spicy humor with 60% educational content
3. WHEN a bug is detected and the User has selected roast level 3, THE Roast_Engine SHALL generate savage humor with 50% educational content
4. WHEN the Roast_Engine generates a roast, THE System SHALL ensure cultural appropriateness for Indian student context
5. WHEN the Roast_Engine generates a roast, THE System SHALL include at least one learning takeaway
6. WHEN a roast is delivered, THE System SHALL immediately display the fixed code alongside the roast
7. WHEN a roast is delivered, THE System SHALL provide a Hinglish explanation of the fix

### Requirement 4: Code Correction

**User Story:** As a student, I want to see the corrected version of my buggy code, so that I can understand what the right solution looks like.

#### Acceptance Criteria

1. WHEN the Bug_Analyzer identifies an error, THE Code_Fixer SHALL generate corrected code within 3 seconds
2. WHEN the Code_Fixer generates corrected code, THE System SHALL preserve the original code structure and variable names
3. WHEN the Code_Fixer generates corrected code, THE System SHALL highlight the specific lines that were changed
4. WHEN the Code_Fixer generates corrected code, THE System SHALL provide a line-by-line explanation in Hinglish
5. WHEN the corrected code is displayed, THE System SHALL allow the User to copy the fixed code

### Requirement 5: Multi-Language Support

**User Story:** As a student who thinks in my regional language, I want explanations in Hindi, Tamil, Telugu, Bengali, or Marathi, so that I can understand concepts better.

#### Acceptance Criteria

1. WHEN a User selects Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi, or Odia as their language, THE System SHALL provide all explanations in that language
2. WHEN the System generates explanations in a regional language, THE System SHALL use culturally relevant analogies
3. WHEN the System generates explanations in a regional language, THE System SHALL maintain technical term accuracy
4. WHEN a User switches language mid-session, THE System SHALL apply the new language to all subsequent interactions

### Requirement 6: Interview Drill Mode

**User Story:** As a placement-season student, I want timed practice explaining bugs, so that I can improve my interview performance.

#### Acceptance Criteria

1. WHEN a User activates Interview Drill mode, THE System SHALL present a recent bug from the User's history
2. WHEN Interview Drill mode starts, THE System SHALL start a 2-minute countdown timer
3. WHEN the timer expires or the User submits their response, THE System SHALL analyze the response for clarity, root cause identification, and structure
4. WHEN response analysis is complete, THE System SHALL calculate a score: Clarity (30%), Root Cause (40%), Structure (30%)
5. WHEN the score is below 70%, THE System SHALL provide specific improvement feedback
6. WHEN the score is below 70%, THE System SHALL offer a retry option
7. WHEN the User completes an Interview Drill, THE System SHALL save the score to their progress history

### Requirement 7: Multiplayer Debug Battles

**User Story:** As a hackathon team member, I want to compete with my teammates on debugging challenges, so that we can learn together in a fun way.

#### Acceptance Criteria

1. WHEN a User creates a Team_Session, THE System SHALL generate a unique shareable link valid for 24 hours
2. WHEN multiple Users join via the shareable link, THE System SHALL allow up to 10 participants per Team_Session
3. WHEN a Team_Session is active, THE System SHALL collect bugs from all participants
4. WHEN a Team_Session has collected bugs, THE System SHALL rank them by three categories: Funniest, Most Dangerous, Fresher Classic
5. WHEN a Team_Session ends, THE System SHALL calculate individual scores based on bug severity and fix quality
6. WHEN a Team_Session ends, THE System SHALL calculate team scores based on aggregate performance
7. WHEN a Team_Session ends, THE System SHALL export a Bug Battle Summary with individual and team scores

### Requirement 8: Progress Tracking and Analytics

**User Story:** As a student preparing for placements, I want to track my improvement over time, so that I know which areas need more practice.

#### Acceptance Criteria

1. WHEN a User completes a Session, THE System SHALL record the bug type, severity, and resolution time
2. WHEN a User has completed 5 or more Sessions, THE System SHALL calculate a Placement_Score from 0 to 100
3. WHEN the System calculates a Placement_Score, THE System SHALL weight recent sessions more heavily than older sessions
4. WHEN the System detects weakness patterns in specific topics (loops, arrays, recursion), THE System SHALL identify the top 3 weakness areas
5. WHEN weakness areas are identified, THE System SHALL recommend targeted practice challenges
6. WHEN a User views their progress dashboard, THE System SHALL display session count, average bug severity, and Placement_Score trend

### Requirement 9: Offline Mode Operation

**User Story:** As a student with unreliable internet, I want core debugging features to work offline, so that I can practice anytime.

#### Acceptance Criteria

1. WHEN offline mode is activated, THE System SHALL use local Whisper Tiny model for speech-to-text
2. WHEN offline mode is activated, THE System SHALL use local Gemma-2B model for roast generation and logic analysis
3. WHEN offline mode is activated, THE System SHALL use local CodeT5 model for bug fixing
4. WHEN offline mode is activated, THE System SHALL disable features requiring internet (multiplayer, leaderboards)
5. WHEN the System transitions from offline to online, THE System SHALL sync local session data to the server
6. WHEN the System is in offline mode, THE System SHALL maintain full functionality for single-player debugging

### Requirement 10: Performance and Scalability

**User Story:** As a user, I want the system to respond quickly even during peak usage, so that my learning flow is not interrupted.

#### Acceptance Criteria

1. WHEN a User submits a request, THE System SHALL respond within 3 seconds for 95% of requests
2. WHEN 100,000 concurrent Users are active, THE System SHALL maintain response times within 5 seconds
3. WHEN the System processes voice input, THE Voice_Processor SHALL complete transcription within 3 seconds
4. WHEN the System generates a roast and fix, THE combined processing SHALL complete within 3 seconds
5. WHEN the mobile app is installed, THE total download size SHALL be less than 150MB

### Requirement 11: Privacy and Data Security

**User Story:** As a student, I want my code to remain private, so that I can practice without fear of plagiarism or data leaks.

#### Acceptance Criteria

1. WHEN a User submits code, THE System SHALL not transmit code to external servers without explicit User consent
2. WHEN offline mode is active, THE System SHALL store all data locally on the User's device
3. WHEN a User deletes their account, THE System SHALL permanently remove all associated code and session data within 24 hours
4. WHEN a User participates in a Team_Session, THE System SHALL only share bug summaries, not full code, with other participants
5. WHEN the System stores User data, THE System SHALL encrypt all code snippets and session history

### Requirement 12: College Leaderboards

**User Story:** As a competitive student, I want to see how I rank against peers in my college, so that I stay motivated to improve.

#### Acceptance Criteria

1. WHEN a User registers, THE System SHALL allow optional college affiliation
2. WHEN a User has affiliated with a college, THE System SHALL display a college-specific leaderboard
3. WHEN the System calculates leaderboard rankings, THE System SHALL rank Users by Placement_Score
4. WHEN the System displays a leaderboard, THE System SHALL show top 10 Users with anonymized identifiers
5. WHEN a User opts out of leaderboards, THE System SHALL exclude their data from all leaderboard calculations
