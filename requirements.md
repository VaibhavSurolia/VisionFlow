# Requirements Document: VisionFlow DSA

## Introduction

VisionFlow DSA is a vision-aware AI coaching platform designed to enhance Data Structures and Algorithms (DSA) learning by capturing and analyzing students' real-time coding behavior. Unlike traditional platforms that only evaluate final code submissions, VisionFlow DSA monitors the entire problem-solving journey through screen capture analysis, identifying cognitive friction points and providing targeted interventions to accelerate learning.

## Glossary

- **Vision_Monitor**: The multimodal AI agent that captures and analyzes screen frames in real-time
- **Cognitive_Friction**: Mental difficulty or confusion experienced by a student during problem-solving, manifested as prolonged inactivity, repetitive errors, or excessive code rewrites
- **Stuck_State**: A condition where a student shows no meaningful progress for a defined time threshold
- **Micro_Logic_Challenge**: A simplified sub-problem that isolates and teaches a specific logical step the student is struggling with
- **Struggle_Log**: A chronological record of all detected friction points, errors, and hesitations during a coding session
- **Tutor_Agent**: The AI agent responsible for generating interventions, challenges, and feedback based on Vision_Monitor analysis
- **Struggle_Profile**: A persistent user data model storing historical patterns of cognitive friction across multiple sessions
- **Cognitive_Heatmap**: A visual representation overlaying code with intensity indicators showing which lines caused the most friction
- **Logic_Mastery**: A metric quantifying the student's understanding of algorithmic concepts independent of implementation speed
- **Implementation_Speed**: A metric measuring how quickly a student can translate understood logic into working code
- **Frame_Analysis**: The process of extracting semantic information from captured screen images
- **Intervention**: An automated action taken by the system to assist a stuck student

## Requirements

### Requirement 1: Real-Time Screen Capture and Analysis

**User Story:** As a student, I want the system to monitor my coding process in real-time, so that it can understand where I'm struggling without me having to explicitly ask for help.

#### Acceptance Criteria

1. WHEN a student starts a coding session, THE Vision_Monitor SHALL capture screen frames at intervals of 5 seconds or less
2. WHEN a frame is captured, THE Vision_Monitor SHALL store it temporarily in S3 with a session identifier and timestamp
3. WHEN a frame is stored, THE Vision_Monitor SHALL invoke the multimodal analysis agent within 2 seconds
4. WHEN analyzing a frame, THE Vision_Monitor SHALL extract visible code content, cursor position, error messages, and IDE state
5. WHEN frame analysis completes, THE Vision_Monitor SHALL append the extracted data to the current Struggle_Log
6. IF frame capture fails for any reason, THEN THE Vision_Monitor SHALL log the error and continue capturing subsequent frames without interrupting the session

### Requirement 2: Stuck State Detection

**User Story:** As a student, I want the system to automatically detect when I'm stuck, so that I can receive timely help before frustration sets in.

#### Acceptance Criteria

1. WHEN the Vision_Monitor detects no code changes for 10 consecutive minutes, THE System SHALL classify the state as Stuck_State
2. WHEN the Vision_Monitor detects the same syntax error appearing 5 or more times within 3 minutes, THE System SHALL classify the state as Stuck_State
3. WHEN the Vision_Monitor detects code deletion exceeding 50 percent of previously written code within 2 minutes, THE System SHALL classify the state as Stuck_State
4. WHEN a Stuck_State is detected, THE System SHALL record the stuck context including the code snapshot, error messages, and time duration
5. WHEN a Stuck_State is classified, THE System SHALL trigger the Tutor_Agent within 5 seconds

### Requirement 3: Micro-Logic Challenge Generation

**User Story:** As a student, I want to receive simplified practice problems when I'm stuck, so that I can build understanding of the specific concept I'm struggling with.

#### Acceptance Criteria

1. WHEN the Tutor_Agent receives a Stuck_State trigger, THE Tutor_Agent SHALL analyze the code context to identify the specific logical step causing difficulty
2. WHEN the logical step is identified, THE Tutor_Agent SHALL generate a Micro_Logic_Challenge that isolates that step within 10 seconds
3. WHEN a Micro_Logic_Challenge is generated, THE System SHALL present it to the student through a non-intrusive overlay interface
4. WHEN a student completes a Micro_Logic_Challenge, THE System SHALL validate the solution and provide immediate feedback
5. WHEN a Micro_Logic_Challenge solution is correct, THE System SHALL suggest how to apply the learned concept to the original problem
6. IF the student dismisses a Micro_Logic_Challenge, THEN THE System SHALL record the dismissal in the Struggle_Log and continue monitoring

### Requirement 4: Struggle Log Management

**User Story:** As a student, I want the system to maintain a detailed record of my learning journey, so that personalized interventions can be based on my actual behavior patterns.

#### Acceptance Criteria

1. WHEN a coding session begins, THE System SHALL create a new Struggle_Log with a unique session identifier
2. WHEN a Cognitive_Friction event is detected, THE System SHALL append an entry to the Struggle_Log with timestamp, event type, code snapshot, and context
3. WHEN a coding session ends, THE System SHALL persist the complete Struggle_Log to DynamoDB within 5 seconds
4. WHEN storing a Struggle_Log, THE System SHALL associate it with the student's Struggle_Profile
5. WHEN a Struggle_Log is persisted, THE System SHALL delete temporary frame data from S3 to minimize storage costs
6. THE System SHALL retain Struggle_Log data for a minimum of 90 days

### Requirement 5: Intelligent Reinforcement Question Generation

**User Story:** As a student, I want to receive follow-up problems that target my weak areas, so that I can strengthen my understanding through deliberate practice.

#### Acceptance Criteria

1. WHEN a student successfully submits a solution, THE Tutor_Agent SHALL analyze the associated Struggle_Log within 10 seconds
2. WHEN analyzing the Struggle_Log, THE Tutor_Agent SHALL identify the logical step or concept where the student spent the most time
3. WHEN the high-friction concept is identified, THE Tutor_Agent SHALL generate a new DSA problem that specifically exercises that concept
4. WHEN generating a reinforcement problem, THE Tutor_Agent SHALL ensure the difficulty level is appropriate based on the student's Struggle_Profile
5. WHEN a reinforcement problem is generated, THE System SHALL present it to the student with an explanation of why this problem was chosen
6. THE Tutor_Agent SHALL generate reinforcement problems that are distinct from the original problem but share the same core concept

### Requirement 6: Struggle Profile Persistence

**User Story:** As a student, I want my learning patterns to be remembered across sessions, so that the system can provide increasingly personalized guidance over time.

#### Acceptance Criteria

1. WHEN a new student registers, THE System SHALL create a Struggle_Profile in DynamoDB with a unique user identifier
2. WHEN a Struggle_Log is persisted, THE System SHALL update the associated Struggle_Profile with aggregated metrics
3. WHEN updating a Struggle_Profile, THE System SHALL compute Logic_Mastery and Implementation_Speed metrics for each DSA concept category
4. THE Struggle_Profile SHALL store the top 10 most frequent Cognitive_Friction patterns for the student
5. THE Struggle_Profile SHALL track the student's response rate to Micro_Logic_Challenges and their effectiveness
6. WHEN retrieving a Struggle_Profile, THE System SHALL return the data within 200 milliseconds

### Requirement 7: Cognitive Heatmap Generation

**User Story:** As a student, I want to see a visual representation of where I struggled in my code, so that I can reflect on my problem-solving process and identify patterns.

#### Acceptance Criteria

1. WHEN a student completes a problem, THE System SHALL generate a Cognitive_Heatmap from the Struggle_Log
2. WHEN generating a Cognitive_Heatmap, THE System SHALL assign intensity values to each line of code based on time spent, rewrites, and error frequency
3. WHEN displaying a Cognitive_Heatmap, THE System SHALL use a color gradient where red indicates high friction and green indicates low friction
4. WHEN a student hovers over a heatmap region, THE System SHALL display detailed metrics including time spent, number of edits, and error types
5. THE Cognitive_Heatmap SHALL overlay the final submitted code, not intermediate versions
6. WHEN a Cognitive_Heatmap is generated, THE System SHALL complete the visualization within 3 seconds

### Requirement 8: Multimodal Performance Reports

**User Story:** As a student, I want to receive daily analytical reports with visualizations, so that I can track my progress and understand my learning patterns.

#### Acceptance Criteria

1. THE System SHALL generate a performance report for each student once every 24 hours
2. WHEN generating a performance report, THE System SHALL include visualizations for Logic_Mastery versus Implementation_Speed across all DSA concept categories
3. WHEN generating a performance report, THE System SHALL include a trend chart showing Cognitive_Friction reduction over the past 7 days
4. WHEN generating a performance report, THE System SHALL include the top 3 concept areas requiring additional practice based on Struggle_Profile data
5. WHEN generating a performance report, THE System SHALL include at least one Cognitive_Heatmap from the student's most challenging problem of the day
6. WHEN a performance report is ready, THE System SHALL notify the student and make the report accessible through the platform interface
7. THE System SHALL retain performance reports for a minimum of 180 days

### Requirement 9: Privacy and Data Security

**User Story:** As a student, I want my screen captures and learning data to be handled securely, so that my privacy is protected.

#### Acceptance Criteria

1. WHEN capturing screen frames, THE System SHALL only capture the designated coding workspace area, not the entire screen
2. WHEN storing frames in S3, THE System SHALL encrypt the data using AES-256 encryption
3. WHEN storing Struggle_Logs in DynamoDB, THE System SHALL encrypt sensitive fields at rest
4. WHEN transmitting data between components, THE System SHALL use TLS 1.3 or higher
5. WHEN temporary frame data is no longer needed, THE System SHALL delete it from S3 within 1 hour of session completion
6. THE System SHALL provide students with the ability to pause screen monitoring at any time
7. WHEN a student requests data deletion, THE System SHALL remove all associated Struggle_Logs and Struggle_Profile data within 48 hours

### Requirement 10: System Orchestration and Agent Coordination

**User Story:** As a system administrator, I want the Vision_Monitor and Tutor_Agent to coordinate seamlessly, so that the platform provides a cohesive learning experience.

#### Acceptance Criteria

1. THE System SHALL use LangGraph or CrewAI to orchestrate communication between Vision_Monitor and Tutor_Agent
2. WHEN the Vision_Monitor detects a Stuck_State, THE System SHALL route the context to the Tutor_Agent with priority handling
3. WHEN the Tutor_Agent generates an intervention, THE System SHALL deliver it to the student interface within 2 seconds
4. WHEN multiple agents require access to the same Struggle_Log, THE System SHALL ensure data consistency through proper synchronization
5. IF an agent fails or times out, THEN THE System SHALL log the failure and attempt recovery without disrupting the student's session
6. THE System SHALL maintain agent health metrics and alert administrators when error rates exceed 5 percent over a 1-hour period

### Requirement