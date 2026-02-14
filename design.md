# Design Document: VisionFlow DSA

## Overview

VisionFlow DSA is a vision-aware AI coaching platform that revolutionizes DSA learning by monitoring students' real-time coding behavior through screen capture analysis. The system employs a multi-agent architecture where a Vision_Monitor continuously analyzes screen frames to detect cognitive friction, while a Tutor_Agent generates targeted interventions and personalized learning content.

### Key Design Principles

1. **Real-time Responsiveness**: Frame analysis and intervention generation must occur within seconds to maintain learning flow
2. **Privacy-First**: Screen capture is limited to coding workspace only, with automatic data deletion after processing
3. **Scalable Architecture**: Serverless components enable elastic scaling for concurrent users
4. **Intelligent Intervention**: AI agents coordinate to provide contextual help without overwhelming the student
5. **Data-Driven Personalization**: Historical struggle patterns inform future interventions and content generation

### Technology Stack

- **Vision Processing**: Amazon Bedrock (Claude 3.5 Sonnet multimodal)
- **Agent Orchestration**: LangGraph for stateful multi-agent workflows
- **Storage**: AWS S3 (temporary frames), DynamoDB (struggle profiles and logs)
- **Compute**: AWS Lambda for serverless processing
- **API Gateway**: AWS API Gateway for client communication
- **Monitoring**: CloudWatch for logging and metrics

## Architecture

### High-Level System Architecture

```mermaid
graph TB
    subgraph Client["Client Layer"]
        IDE["Student IDE/Workspace"]
        UI["Web Dashboard"]
    end
    
    subgraph API["API Layer"]
        APIGW["API Gateway"]
    end
    
    subgraph Orchestration["Orchestration Layer"]
        LG["LangGraph Orchestrator"]
    end
    
    subgraph Agents["Agent Layer"]
        VM["Vision Monitor Agent"]
        TA["Tutor Agent"]
    end
    
    subgraph AI["AI Services"]
        Bedrock["Amazon Bedrock<br/>Claude 3.5 Sonnet"]
    end
    
    subgraph Storage["Storage Layer"]
        S3["S3<br/>Frame Storage"]
        DDB["DynamoDB<br/>Struggle Profiles & Logs"]
    end
    
    subgraph Processing["Processing Layer"]
        FrameProc["Frame Processor<br/>Lambda"]
        StateDetect["State Detector<br/>Lambda"]
        ChallengeGen["Challenge Generator<br/>Lambda"]
        ReportGen["Report Generator<br/>Lambda"]
    end
    
    IDE -->|Screen Frames| APIGW
    UI -->|User Requests| APIGW
    APIGW --> LG
    
    LG --> VM
    LG --> TA
    
    VM --> FrameProc
    VM --> StateDetect
    TA --> ChallengeGen
    TA --> ReportGen
    
    FrameProc --> Bedrock
    ChallengeGen --> Bedrock
    
    FrameProc --> S3
    StateDetect --> DDB
    ChallengeGen --> DDB
    ReportGen --> DDB
    
    VM -.->|Read Logs| DDB
    TA -.->|Read Profile| DDB
```


### AWS Architecture Details

```mermaid
graph LR
    subgraph VPC["AWS Cloud"]
        subgraph Public["Public Subnet"]
            APIGW["API Gateway"]
        end
        
        subgraph Private["Private Subnet"]
            Lambda1["Frame Processor<br/>Lambda"]
            Lambda2["State Detector<br/>Lambda"]
            Lambda3["Challenge Generator<br/>Lambda"]
            Lambda4["Report Generator<br/>Lambda"]
        end
        
        subgraph Data["Data Layer"]
            S3["S3 Bucket<br/>visionflow-frames"]
            DDB1["DynamoDB Table<br/>struggle-profiles"]
            DDB2["DynamoDB Table<br/>struggle-logs"]
            DDB3["DynamoDB Table<br/>sessions"]
        end
        
        subgraph AI["AI Services"]
            Bedrock["Amazon Bedrock<br/>us-east-1"]
        end
        
        subgraph Monitoring["Monitoring"]
            CW["CloudWatch<br/>Logs & Metrics"]
            SNS["SNS<br/>Alerts"]
        end
    end
    
    APIGW --> Lambda1
    APIGW --> Lambda2
    APIGW --> Lambda3
    APIGW --> Lambda4
    
    Lambda1 --> S3
    Lambda1 --> Bedrock
    Lambda1 --> DDB2
    
    Lambda2 --> DDB2
    Lambda2 --> DDB3
    
    Lambda3 --> Bedrock
    Lambda3 --> DDB1
    Lambda3 --> DDB2
    
    Lambda4 --> DDB1
    Lambda4 --> DDB2
    
    Lambda1 --> CW
    Lambda2 --> CW
    Lambda3 --> CW
    Lambda4 --> CW
    
    CW --> SNS
```

### Sequence Diagrams

#### Frame Capture and Analysis Flow

```mermaid
sequenceDiagram
    participant Client as Student IDE
    participant API as API Gateway
    participant LG as LangGraph
    participant VM as Vision Monitor
    participant FP as Frame Processor
    participant Bedrock as Amazon Bedrock
    participant S3 as S3 Storage
    participant DDB as DynamoDB
    
    Client->>API: POST /frames (base64 image)
    API->>LG: Route frame event
    LG->>VM: Process frame
    VM->>FP: Invoke frame analysis
    FP->>S3: Store frame (session-id/timestamp.png)
    FP->>Bedrock: Analyze frame (multimodal prompt)
    Bedrock-->>FP: Return analysis (code, errors, cursor)
    FP->>DDB: Append to struggle_log
    FP-->>VM: Return analysis result
    VM-->>LG: Frame processed
    LG-->>API: Acknowledge
    API-->>Client: 200 OK
```

#### Stuck State Detection and Intervention Flow

```mermaid
sequenceDiagram
    participant VM as Vision Monitor
    participant SD as State Detector
    participant LG as LangGraph
    participant TA as Tutor Agent
    participant CG as Challenge Generator
    participant Bedrock as Amazon Bedrock
    participant DDB as DynamoDB
    participant Client as Student UI
    
    VM->>SD: Check for stuck patterns
    SD->>DDB: Query recent struggle_log entries
    DDB-->>SD: Return log entries
    SD->>SD: Analyze patterns<br/>(inactivity, errors, deletions)
    
    alt Stuck State Detected
        SD->>LG: Trigger stuck_state event
        LG->>TA: Generate intervention
        TA->>DDB: Retrieve struggle_profile
        DDB-->>TA: Return profile data
        TA->>CG: Generate micro-challenge
        CG->>Bedrock: Generate challenge prompt
        Bedrock-->>CG: Return challenge content
        CG->>DDB: Log intervention
        CG-->>TA: Return challenge
        TA-->>LG: Intervention ready
        LG->>Client: Push intervention notification
        Client->>Client: Display micro-challenge overlay
    else No Stuck State
        SD-->>VM: Continue monitoring
    end
```


#### Reinforcement Question Generation Flow

```mermaid
sequenceDiagram
    participant Client as Student IDE
    participant API as API Gateway
    participant LG as LangGraph
    participant TA as Tutor Agent
    participant CG as Challenge Generator
    participant Bedrock as Amazon Bedrock
    participant DDB as DynamoDB
    
    Client->>API: POST /submit-solution
    API->>LG: Solution submitted event
    LG->>TA: Analyze struggle log
    TA->>DDB: Retrieve struggle_log for session
    DDB-->>TA: Return complete log
    TA->>TA: Identify high-friction concepts<br/>(time spent, error frequency)
    TA->>CG: Generate reinforcement problem
    CG->>DDB: Retrieve struggle_profile
    DDB-->>CG: Return profile (difficulty level)
    CG->>Bedrock: Generate problem prompt<br/>(target concept, difficulty)
    Bedrock-->>CG: Return new DSA problem
    CG->>DDB: Store generated problem
    CG-->>TA: Return problem
    TA-->>LG: Reinforcement ready
    LG->>Client: Display new problem with explanation
```

## Components and Interfaces

### 1. Vision Monitor Agent

**Responsibility**: Continuously capture and analyze screen frames to detect cognitive friction patterns.

**Key Functions**:
- `captureFrame(sessionId: string): Promise<Frame>` - Captures current screen state
- `analyzeFrame(frame: Frame): Promise<FrameAnalysis>` - Invokes Bedrock for multimodal analysis
- `detectStuckState(sessionId: string): Promise<StuckState | null>` - Analyzes recent frames for stuck patterns
- `updateStruggleLog(sessionId: string, analysis: FrameAnalysis): Promise<void>` - Appends analysis to log

**Interfaces**:
```typescript
interface Frame {
  sessionId: string;
  timestamp: number;
  imageData: string; // base64 encoded
  metadata: {
    screenResolution: { width: number; height: number };
    captureRegion: { x: number; y: number; width: number; height: number };
  };
}

interface FrameAnalysis {
  codeContent: string;
  cursorPosition: { line: number; column: number };
  visibleErrors: ErrorMessage[];
  ideState: 'editing' | 'debugging' | 'running' | 'idle';
  activityLevel: 'active' | 'inactive';
  timestamp: number;
}

interface ErrorMessage {
  type: 'syntax' | 'runtime' | 'logical';
  message: string;
  line?: number;
}

interface StuckState {
  type: 'inactivity' | 'repetitive_error' | 'excessive_deletion';
  duration: number; // milliseconds
  context: {
    codeSnapshot: string;
    errors: ErrorMessage[];
    attemptedChanges: number;
  };
}
```

### 2. Tutor Agent

**Responsibility**: Generate interventions, micro-challenges, and reinforcement problems based on struggle analysis.

**Key Functions**:
- `generateMicroChallenge(stuckState: StuckState, profile: StruggleProfile): Promise<MicroChallenge>` - Creates targeted sub-problem
- `generateReinforcementProblem(struggleLog: StruggleLog, profile: StruggleProfile): Promise<DSAProblem>` - Creates follow-up problem
- `validateChallengeSolution(challengeId: string, solution: string): Promise<ValidationResult>` - Checks student's challenge solution
- `generateHint(context: StuckState): Promise<string>` - Creates contextual hint

**Interfaces**:
```typescript
interface MicroChallenge {
  id: string;
  title: string;
  description: string;
  targetConcept: string;
  difficulty: 'easy' | 'medium';
  starterCode?: string;
  testCases: TestCase[];
  hint?: string;
  timeEstimate: number; // minutes
}

interface DSAProblem {
  id: string;
  title: string;
  description: string;
  difficulty: 'easy' | 'medium' | 'hard';
  concepts: string[]; // ['arrays', 'two-pointers', etc.]
  starterCode?: string;
  testCases: TestCase[];
  explanation: string; // Why this problem was chosen
}

interface TestCase {
  input: any;
  expectedOutput: any;
  explanation?: string;
}

interface ValidationResult {
  correct: boolean;
  feedback: string;
  executionTime?: number;
  testResults: { passed: boolean; testCase: TestCase }[];
}
```


### 3. LangGraph Orchestrator

**Responsibility**: Coordinate multi-agent workflows and manage state transitions.

**Key Functions**:
- `routeEvent(event: SystemEvent): Promise<void>` - Routes events to appropriate agents
- `manageAgentState(agentId: string, state: AgentState): Promise<void>` - Tracks agent execution state
- `handleAgentFailure(agentId: string, error: Error): Promise<void>` - Implements retry and recovery logic
- `coordinateIntervention(stuckState: StuckState): Promise<void>` - Orchestrates Vision Monitor → Tutor Agent flow

**LangGraph State Machine**:
```mermaid
stateDiagram-v2
    [*] --> Monitoring
    
    Monitoring --> FrameAnalysis: Frame captured
    FrameAnalysis --> Monitoring: Analysis complete
    FrameAnalysis --> StuckDetection: Check patterns
    
    StuckDetection --> Monitoring: No stuck state
    StuckDetection --> InterventionGeneration: Stuck detected
    
    InterventionGeneration --> DeliverIntervention: Challenge ready
    DeliverIntervention --> Monitoring: Intervention delivered
    
    Monitoring --> SolutionSubmitted: Student submits
    SolutionSubmitted --> ReinforcementGeneration: Analyze log
    ReinforcementGeneration --> Monitoring: Problem delivered
    
    Monitoring --> ReportGeneration: Daily trigger
    ReportGeneration --> Monitoring: Report sent
```

**Interfaces**:
```typescript
interface SystemEvent {
  type: 'frame_captured' | 'stuck_detected' | 'solution_submitted' | 'daily_report';
  sessionId: string;
  timestamp: number;
  payload: any;
}

interface AgentState {
  agentId: string;
  status: 'idle' | 'processing' | 'waiting' | 'error';
  currentTask?: string;
  lastUpdate: number;
}
```

### 4. Frame Processor (Lambda)

**Responsibility**: Process captured frames using Amazon Bedrock multimodal analysis.

**Key Functions**:
- `storeFrame(frame: Frame): Promise<string>` - Stores frame in S3, returns S3 key
- `invokeBedrockAnalysis(s3Key: string): Promise<FrameAnalysis>` - Calls Bedrock with structured prompt
- `parseBedrockResponse(response: string): FrameAnalysis` - Extracts structured data from model output
- `appendToStruggleLog(sessionId: string, analysis: FrameAnalysis): Promise<void>` - Updates DynamoDB

**Bedrock Prompt Template**:
```
You are analyzing a screenshot of a student's coding workspace. Extract the following information:

1. CODE_CONTENT: All visible code in the editor
2. CURSOR_POSITION: Line and column number where the cursor is located
3. ERRORS: Any visible error messages (syntax, runtime, or logical)
4. IDE_STATE: Current state (editing/debugging/running/idle)
5. ACTIVITY_LEVEL: Whether the student appears active or inactive

Respond in JSON format:
{
  "codeContent": "...",
  "cursorPosition": {"line": X, "column": Y},
  "visibleErrors": [...],
  "ideState": "...",
  "activityLevel": "..."
}
```

**Configuration**:
- Model: `anthropic.claude-3-5-sonnet-20241022-v2:0`
- Max tokens: 4096
- Temperature: 0.1 (low for consistent extraction)
- Timeout: 30 seconds

### 5. State Detector (Lambda)

**Responsibility**: Analyze struggle log patterns to detect stuck states.

**Key Functions**:
- `checkInactivity(sessionId: string): Promise<boolean>` - Detects prolonged inactivity
- `checkRepetitiveErrors(sessionId: string): Promise<boolean>` - Detects same error recurring
- `checkExcessiveDeletion(age content
   - Threshold: Same error appearing 5+ times

3. **Excessive Deletion Detection**:
   - Compare code content between consecutive entries
   - Calculate deletion percentage using Levenshtein distance
   - Threshold: >50% deletion within 2 minutes

sessionId: string): Promise<boolean>` - Detects large code deletions
- `classifyStuckState(sessionId: string): Promise<StuckState | null>` - Determines stuck type and context

**Detection Algorithms**:

1. **Inactivity Detection**:
   - Query last 10 minutes of struggle log entries
   - Check if `codeContent` field unchanged across entries
   - Threshold: 10 consecutive minutes with no code changes

2. **Repetitive Error Detection**:
   - Query last 3 minutes of struggle log entries
   - Group errors by mess

### 5. State Detector (Lambda)

**Responsibility**: Analyze struggle log patterns to detect stuck states.

**Key Functions**:
- `checkInactivity(sessionId: string): Promise<boolean>` - Detects prolonged inactivity
- `checkRepetitiveErrors(sessionId: string): Promise<boolean>` - Detects same error recurring
- `checkExcessiveDeletion(sessionId: string): Promise<boolean>` - Detects large code deletions
- `classifyStuckState(sessionId: string): Promise<StuckState | null>` - Determines stuck type and context

**Detection Algorithms**:

1. **Inactivity Detection**:
   - Query last 10 minutes of struggle log entries
   - Check if `codeContent` field unchanged across entries
   - Threshold: 10 consecutive minutes with no code changes

2. **Repetitive Error Detection**:
   - Query last 3 minutes of struggle log entries
   - Group errors by message content
   - Threshold: Same error appearing 5+ times

3. **Excessive Deletion Detection**:
   - Compare code content between consecutive entries
   - Calculate deletion percentage using Levenshtein distance
   - Threshold: >50% deletion within 2 minutes

### 6. Challenge Generator (Lambda)

**Responsibility**: Generate micro-challenges and reinforcement problems using Bedrock.

**Key Functions**:
- `identifyStrugglingConcept(stuckState: StuckState): string` - Extracts the specific concept causing difficulty
- `generateMicroChallenge(concept: string, profile: StruggleProfile): Promise<MicroChallenge>` - Creates simplified problem
- `generateReinforcementProblem(concept: string, difficulty: string): Promise<DSAProblem>` - Creates follow-up problem
- `ensureUniqueness(problem: DSAProblem, history: string[]): boolean` - Prevents duplicate problems

**Bedrock Prompt Template for Micro-Challenge**:
```
You are an expert DSA tutor. A student is stuck on the following concept: {concept}

Context:
- Current code: {codeSnapshot}
- Errors encountered: {errors}
- Student's struggle profile: {profileSummary}

Generate a micro-challenge that:
1. Isolates ONLY the {concept} without other complexities
2. Can be solved in 5-10 minutes
3. Includes 3 test cases
4. Provides a hint if the student is still stuck

Respond in JSON format:
{
  "title": "...",
  "description": "...",
  "starterCode": "...",
  "testCases": [...],
  "hint": "..."
}
```

### 7. Report Generator (Lambda)

**Responsibility**: Generate daily performance reports with visualizations.

**Key Functions**:
- `aggregateMetrics(userId: string, dateRange: DateRange): Promise<Metrics>` - Computes performance metrics
- `generateVisualizations(metrics: Metrics): Promise<Visualization[]>` - Creates charts and heatmaps
- `identifyWeakAreas(profile: StruggleProfile): string[]` - Determines top 3 concepts needing practice
- `compileReport(userId: string): Promise<PerformanceReport>` - Assembles complete report

**Interfaces**:
```typescript
interface Metrics {
  logicMastery: { [concept: string]: number }; // 0-100 score
  implementationSpeed: { [concept: string]: number }; // lines per minute
  frictionTrend: { date: string; avgFriction: number }[]; // 7-day trend
  totalProblems: number;
  successRate: number;
}

interface Visualization {
  type: 'bar_chart' | 'line_chart' | 'heatmap' | 'scatter_plot';
  title: string;
  data: any;
  config: any;
}

interface PerformanceReport {
  userId: string;
  generatedAt: number;
  dateRange: { start: string; end: string };
  metrics: Metrics;
  visualizations: Visualization[];
  weakAreas: string[];
  recommendations: string[];
  featuredHeatmap?: CognitiveHeatmap;
}
```


## Data Models

### DynamoDB Tables

#### 1. struggle-profiles Table

**Purpose**: Store persistent user learning patterns and metrics.

**Schema**:
```typescript
interface StruggleProfile {
  userId: string; // Partition key
  createdAt: number;
  updatedAt: number;
  
  // Aggregated metrics
  conceptMastery: {
    [concept: string]: {
      logicMastery: number; // 0-100
      implementationSpeed: number; // lines per minute
      totalAttempts: number;
      successRate: number;
    };
  };
  
  // Top friction patterns
  topFrictionPatterns: {
    pattern: string; // e.g., "off-by-one errors", "pointer confusion"
    frequency: number;
    lastOccurrence: number;
  }[];
  
  // Intervention effectiveness
  interventionStats: {
    microChallengesOffered: number;
    microChallengesCompleted: number;
    microChallengesSkipped: number;
    avgTimeToComplete: number; // minutes
  };
  
  // Preferences
  preferences: {
    monitoringEnabled: boolean;
    interventionFrequency: 'low' | 'medium' | 'high';
  };
}
```

**Indexes**:
- Primary: `userId` (partition key)
- GSI: `updatedAt` (for finding recently active users)

#### 2. struggle-logs Table

**Purpose**: Store detailed session-level struggle data.

**Schema**:
```typescript
interface StruggleLog {
  sessionId: string; // Partition key
  timestamp: number; // Sort key
  userId: string;
  
  // Session metadata
  problemId: string;
  problemTitle: string;
  startTime: number;
  endTime?: number;
  
  // Frame analysis entries
  entries: FrameAnalysisEntry[];
  
  // Detected events
  stuckStates: StuckStateEvent[];
  interventions: InterventionEvent[];
  
  // Session summary
  summary?: {
    totalDuration: number; // milliseconds
    codeChanges: number;
    errorsEncountered: number;
    interventionsTriggered: number;
    completed: boolean;
  };
}

interface FrameAnalysisEntry {
  timestamp: number;
  analysis: FrameAnalysis;
  s3Key?: string; // Reference to stored frame
}

interface StuckStateEvent {
  timestamp: number;
  type: 'inactivity' | 'repetitive_error' | 'excessive_deletion';
  duration: number;
  context: any;
}

interface InterventionEvent {
  timestamp: number;
  type: 'micro_challenge' | 'hint' | 'reinforcement_problem';
  content: any;
  studentResponse: 'completed' | 'skipped' | 'pending';
  responseTime?: number;
}
```

**Indexes**:
- Primary: `sessionId` (partition key), `timestamp` (sort key)
- GSI: `userId-startTime-index` (for querying user's sessions)

#### 3. sessions Table

**Purpose**: Track active coding sessions for real-time monitoring.

**Schema**:
```typescript
interface Session {
  sessionId: string; // Partition key
  userId: string;
  problemId: string;
  startTime: number;
  lastActivity: number;
  status: 'active' | 'paused' | 'completed' | 'abandoned';
  
  // Real-time state
  currentStuckState?: StuckState;
  pendingInterventions: string[]; // Intervention IDs
  
  // TTL for automatic cleanup
  ttl: number; // Expires 24 hours after lastActivity
}
```

**Indexes**:
- Primary: `sessionId` (partition key)
- GSI: `userId-lastActivity-index` (for finding user's active sessions)
- TTL: `ttl` field (automatic cleanup)

### S3 Bucket Structure

**Bucket**: `visionflow-frames`

**Structure**:
```
visionflow-frames/
├── sessions/
│   ├── {sessionId}/
│   │   ├── {timestamp1}.png
│   │   ├── {timestamp2}.png
│   │   └── ...
│   └── ...
└── heatmaps/
    ├── {userId}/
    │   ├── {problemId}-{sessionId}.png
    │   └── ...
    └── ...
```

**Lifecycle Policies**:
- Session frames: Delete after 1 hour
- Heatmaps: Transition to S3 Glacier after 90 days, delete after 180 days

**Encryption**:
- Server-side encryption: AES-256
- Bucket policy: Restrict access to Lambda execution roles only


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: Frame Capture Timing Consistency

*For any* active coding session, screen frames should be captured at intervals of 5 seconds or less, ensuring continuous monitoring without gaps.

**Validates: Requirements 1.1**

### Property 2: Frame Storage Round-Trip

*For any* captured frame with session identifier and timestamp, storing it to S3 and then retrieving it should return a frame with identical metadata and content.

**Validates: Requirements 1.2**

### Property 3: Analysis Invocation Timing

*For any* frame stored in S3, the multimodal analysis agent should be invoked within 2 seconds of storage completion.

**Validates: Requirements 1.3**

### Property 4: Frame Analysis Completeness

*For any* frame analysis result, it should contain all required fields: code content, cursor position, visible errors list, and IDE state.

**Validates: Requirements 1.4**

### Property 5: Struggle Log Growth Invariant

*For any* struggle log and completed frame analysis, appending the analysis should increase the log's entry count by exactly one.

**Validates: Requirements 1.5**

### Property 6: Capture Failure Resilience

*For any* frame capture failure, the system should log the error and successfully capture the next scheduled frame without session interruption.

**Validates: Requirements 1.6**

### Property 7: Inactivity Stuck State Detection

*For any* sequence of frames spanning 10 consecutive minutes where code content remains unchanged, the system should classify the state as Stuck_State with type 'inactivity'.

**Validates: Requirements 2.1**

### Property 8: Repetitive Error Stuck State Detection

*For any* sequence of frames within a 3-minute window containing the same syntax error 5 or more times, the system should classify the state as Stuck_State with type 'repetitive_error'.

**Validates: Requirements 2.2**

### Property 9: Excessive Deletion Stuck State Detection

*For any* pair of frames within a 2-minute window where the second frame's code is more than 50% shorter than the first (measured by Levenshtein distance), the system should classify the state as Stuck_State with type 'excessive_deletion'.

**Validates: Requirements 2.3**

### Property 10: Stuck State Context Completeness

*For any* detected stuck state, the recorded context should contain all required fields: code snapshot, error messages list, and time duration.

**Validates: Requirements 2.4**

### Property 11: Stuck State Intervention Timing

*For any* classified stuck state, the Tutor_Agent should be triggered within 5 seconds of classification.

**Validates: Requirements 2.5**

### Property 12: Concept Identification from Stuck State

*For any* stuck state received by the Tutor_Agent, the analysis should produce an identified concept string representing the logical step causing difficulty.

**Validates: Requirements 3.1**

### Property 13: Micro-Challenge Generation Timing and Relevance

*For any* identified struggling concept, a Micro_Logic_Challenge should be generated within 10 seconds and its target concept should match the identified concept.

**Validates: Requirements 3.2**

### Property 14: Challenge Solution Validation

*For any* student solution to a Micro_Logic_Challenge, the validation should return a result indicating correctness and provide feedback.

**Validates: Requirements 3.4**

### Property 15: Correct Solution Suggestion Generation

*For any* correct Micro_Logic_Challenge solution, the system should generate a suggestion explaining how to apply the learned concept to the original problem.

**Validates: Requirements 3.5**

### Property 16: Challenge Dismissal Logging

*For any* dismissed Micro_Logic_Challenge, the dismissal should be recorded in the Struggle_Log and monitoring should continue without interruption.

**Validates: Requirements 3.6**

### Property 17: Session Identifier Uniqueness

*For any* set of created coding sessions, all session identifiers should be unique (no duplicates).

**Validates: Requirements 4.1, 6.1**

### Property 18: Friction Event Logging Completeness

*For any* detected Cognitive_Friction event, the appended Struggle_Log entry should contain all required fields: timestamp, event type, code snapshot, and context.

**Validates: Requirements 4.2**

### Property 19: Session End Persistence Timing

*For any* completed coding session, the complete Struggle_Log should be persisted to DynamoDB within 5 seconds of session end.

**Validates: Requirements 4.3**

### Property 20: Profile Association Integrity

*For any* persisted Struggle_Log, querying the associated Struggle_Profile should return a profile containing a reference to that log.

**Validates: Requirements 4.4**

### Property 21: Frame Cleanup After Persistence

*For any* persisted Struggle_Log, all temporary frame data in S3 for that session should be deleted within 1 hour.

**Validates: Requirements 4.5, 9.5**

### Property 22: Solution Submission Analysis Timing

*For any* successful solution submission, the Tutor_Agent should complete Struggle_Log analysis within 10 seconds.

**Validates: Requirements 5.1**

### Property 23: High-Friction Concept Identification

*For any* analyzed Struggle_Log, the identified high-friction concept should be the one where the student spent the most cumulative time across all friction events.

**Validates: Requirements 5.2**

### Property 24: Reinforcement Problem Concept Targeting

*For any* generated reinforcement problem, its concept tags should include the identified high-friction concept.

**Validates: Requirements 5.3**

### Property 25: Difficulty Level Matching

*For any* generated reinforcement problem and associated Struggle_Profile, the problem's difficulty level should match the student's mastery level for that concept category.

**Validates: Requirements 5.4**

### Property 26: Reinforcement Problem Explanation Presence

*For any* generated reinforcement problem, the presentation should include an explanation field describing why this problem was chosen.

**Validates: Requirements 5.5**

### Property 27: Problem Uniqueness with Concept Preservation

*For any* generated reinforcement problem and original problem, they should have different problem IDs but share at least one common concept tag.

**Validates: Requirements 5.6**

### Property 28: Profile Metric Updates

*For any* persisted Struggle_Log, the associated Struggle_Profile's metrics should be updated to reflect the new session data.

**Validates: Requirements 6.2**

### Property 29: Concept Metric Computation

*For any* Struggle_Profile update, Logic_Mastery and Implementation_Speed metrics should be computed for each DSA concept category present in the new session.

**Validates: Requirements 6.3**

### Property 30: Friction Pattern List Size Invariant

*For any* Struggle_Profile, the topFrictionPatterns list should contain at most 10 entries.

**Validates: Requirements 6.4**

### Property 31: Intervention Tracking Updates

*For any* Micro_Logic_Challenge offered, completed, or skipped, the Struggle_Profile's interventionStats should be updated to reflect the event.

**Validates: Requirements 6.5**

### Property 32: Heatmap Generation from Completion

*For any* completed problem with an associated Struggle_Log, the system should successfully generate a Cognitive_Heatmap.

**Validates: Requirements 7.1**

### Property 33: Heatmap Intensity Calculation

*For any* generated Cognitive_Heatmap, every line of code in the final submission should have an assigned intensity value based on time spent, rewrites, and error frequency.

**Validates: Requirements 7.2**

### Property 34: Heatmap Code Version Correctness

*For any* generated Cognitive_Heatmap, the overlaid code should exactly match the final submitted code, not any intermediate version.

**Validates: Requirements 7.5**

### Property 35: Heatmap Generation Timing

*For any* Cognitive_Heatmap generation request, the visualization should be completed within 3 seconds.

**Validates: Requirements 7.6**

### Property 36: Performance Report Completeness

*For any* generated performance report, it should include all required elements: Logic_Mastery vs Implementation_Speed visualizations, 7-day friction trend chart, top 3 weak concept areas, and at least one Cognitive_Heatmap.

**Validates: Requirements 8.2, 8.3, 8.4, 8.5**

### Property 37: Capture Region Boundary Constraint

*For any* captured frame, the image dimensions should match the designated coding workspace region dimensions, not the full screen dimensions.

**Validates: Requirements 9.1**

### Property 38: S3 Frame Encryption

*For any* frame stored in S3, the object metadata should indicate AES-256 encryption is enabled.

**Validates: Requirements 9.2**

### Property 39: Monitoring Pause Control

*For any* student request to pause monitoring, subsequent frame capture attempts should be skipped until monitoring is resumed.

**Validates: Requirements 9.6**

### Property 40: Data Deletion Completeness

*For any* student data deletion request, all associated Struggle_Logs and the Struggle_Profile should be removed from DynamoDB.

**Validates: Requirements 9.7**

### Property 41: Stuck State Routing

*For any* stuck state detected by Vision_Monitor, the Tutor_Agent should receive the stuck state context through the orchestrator.

**Validates: Requirements 10.2**

### Property 42: Intervention Delivery Timing

*For any* generated intervention by Tutor_Agent, it should be delivered to the student interface within 2 seconds.

**Validates: Requirements 10.3**

### Property 43: Concurrent Access Data Consistency

*For any* Struggle_Log accessed concurrently by multiple agents, all agents should read consistent data (no partial writes visible).

**Validates: Requirements 10.4**

### Property 44: Agent Failure Recovery

*For any* agent failure or timeout, the system should log the failure and continue processing subsequent events without session disruption.

**Validates: Requirements 10.5, 11.5**

### Property 45: Analysis Prompt Structure

*For any* frame sent to Bedrock for analysis, the prompt should include requests for code extraction, error identification, and activity classification.

**Validates: Requirements 11.2**

### Property 46: Response Validation and Parsing

*For any* Bedrock analysis response, the Vision_Monitor should successfully parse it into a FrameAnalysis structure or identify it as malformed.

**Validates: Requirements 11.3**

### Property 47: Malformed Response Retry Logic

*For any* malformed or incomplete Bedrock response, the Vision_Monitor should retry the analysis up to 2 additional times before logging failure.

**Validates: Requirements 11.4**

### Property 48: Rate Limiting Compliance

*For any* sequence of Bedrock API calls within a time window, the total number of calls should not exceed the configured rate limit.

**Validates: Requirements 11.6**

### Property 49: Profile Caching Effectiveness

*For any* Struggle_Profile retrieved multiple times within a caching window, only the first retrieval should query DynamoDB (subsequent retrievals should hit cache).

**Validates: Requirements 12.5**


## Error Handling

### Error Categories and Strategies

#### 1. Frame Capture Errors

**Scenarios**:
- Screen capture API failure
- Permission denied for screen access
- Invalid capture region coordinates

**Handling Strategy**:
- Log error with context (timestamp, session ID, error type)
- Continue with next scheduled capture (don't break session)
- After 5 consecutive failures, notify student and pause monitoring
- Provide clear UI feedback about monitoring status

**Recovery**:
- Automatic retry on next interval
- Student can manually restart monitoring
- System resumes normal operation once capture succeeds

#### 2. Bedrock API Errors

**Scenarios**:
- API rate limit exceeded
- Model invocation timeout (>30s)
- Malformed response from model
- Service unavailable (503)

**Handling Strategy**:
- Implement exponential backoff for retries (up to 2 retries)
- Queue frames for later analysis if rate limited
- Parse and validate all responses before use
- Fall back to basic heuristics if model unavailable

**Recovery**:
- Retry with exponential backoff: 1s, 2s, 4s
- If all retries fail, log and continue with next frame
- Monitor error rates and alert if >5% over 1 hour

#### 3. Storage Errors

**S3 Errors**:
- Upload failure
- Insufficient permissions
- Storage quota exceeded

**DynamoDB Errors**:
- Write throttling
- Conditional check failures
- Item size exceeded (400KB limit)

**Handling Strategy**:
- Implement retry logic with exponential backoff
- Use batch writes where possible to reduce API calls
- Compress large struggle logs before storage
- Implement circuit breaker pattern for repeated failures

**Recovery**:
- S3: Retry upload up to 3 times, then store locally temporarily
- DynamoDB: Use exponential backoff, implement write buffering
- Alert administrators if storage errors persist >10 minutes

#### 4. Agent Coordination Errors

**Scenarios**:
- Agent timeout (no response within expected time)
- Agent crash or exception
- Message routing failure
- State synchronization conflicts

**Handling Strategy**:
- Set timeouts for all agent operations (default: 30s)
- Implement health checks for each agent
- Use dead letter queues for failed messages
- Implement optimistic locking for shared state

**Recovery**:
- Restart failed agents automatically
- Replay failed messages from dead letter queue
- Resolve conflicts using "last write wins" with timestamps
- Maintain agent health metrics for monitoring

#### 5. Data Consistency Errors

**Scenarios**:
- Concurrent updates to same struggle log
- Profile update race conditions
- Orphaned data (log without profile)

**Handling Strategy**:
- Use DynamoDB conditional writes for critical updates
- Implement idempotency keys for all operations
- Run periodic reconciliation jobs to fix orphaned data
- Use transactions for multi-item updates

**Recovery**:
- Retry failed conditional writes with fresh data
- Reconciliation job runs daily to fix inconsistencies
- Alert on high conflict rates (>1% of writes)

#### 6. Student-Facing Errors

**Scenarios**:
- Challenge generation failure
- Report generation failure
- Intervention delivery failure

**Handling Strategy**:
- Never show raw error messages to students
- Provide friendly, actionable error messages
- Offer alternative actions (e.g., "Try again" button)
- Degrade gracefully (continue monitoring even if interventions fail)

**User Messages**:
- "We're having trouble generating a challenge right now. Your progress is still being tracked."
- "Your report is taking longer than expected. We'll notify you when it's ready."
- "Monitoring is temporarily paused. Click here to resume."

### Error Monitoring and Alerting

**CloudWatch Metrics**:
- Frame capture success rate
- Bedrock API error rate
- Storage operation latency
- Agent health status
- End-to-end intervention delivery time

**Alert Thresholds**:
- Frame capture failure rate >10% over 5 minutes → P2 alert
- Bedrock error rate >5% over 1 hour → P2 alert
- Storage errors >10 in 10 minutes → P1 alert
- Agent down for >2 minutes → P1 alert
- Intervention delivery time >10 seconds → P3 alert

**Alert Channels**:
- P1: PagerDuty + Slack + Email
- P2: Slack + Email
- P3: Email only


## Testing Strategy

### Dual Testing Approach

VisionFlow DSA requires both unit tests and property-based tests to ensure comprehensive correctness:

- **Unit tests**: Verify specific examples, edge cases, error conditions, and integration points
- **Property-based tests**: Verify universal properties across all inputs through randomization

Both approaches are complementary and necessary. Unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across a wide input space.

### Property-Based Testing

**Framework Selection**: 
- **Python**: Use `hypothesis` for property-based testing
- **TypeScript/JavaScript**: Use `fast-check` for property-based testing

**Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `Feature: visionflow-dsa, Property {number}: {property_text}`

**Example Property Test Structure** (Python with hypothesis):
```python
from hypothesis import given, strategies as st
import pytest

@given(
    session_id=st.uuids(),
    frames=st.lists(st.builds(Frame), min_size=120, max_size=120)
)
def test_property_7_inactivity_detection(session_id, frames):
    """
    Feature: visionflow-dsa, Property 7: Inactivity Stuck State Detection
    
    For any sequence of frames spanning 10 consecutive minutes where code 
    content remains unchanged, the system should classify the state as 
    Stuck_State with type 'inactivity'.
    """
    # Ensure all frames have identical code content
    code_content = "def solve(): pass"
    for frame in frames:
        frame.analysis.codeContent = code_content
    
    # Run detection
    detector = StateDetector()
    stuck_state = detector.detect_stuck_state(session_id, frames)
    
    # Verify stuck state detected with correct type
    assert stuck_state is not None
    assert stuck_state.type == 'inactivity'
    assert stuck_state.duration >= 600000  # 10 minutes in ms
```

**Example Property Test Structure** (TypeScript with fast-check):
```typescript
import fc from 'fast-check';
import { describe, it, expect } from 'vitest';

describe('Property 17: Session Identifier Uniqueness', () => {
  it('should generate unique session IDs for all sessions', () => {
    fc.assert(
      fc.property(
        fc.array(fc.record({ userId: fc.uuid() }), { minLength: 10, maxLength: 100 }),
        (sessionRequests) => {
          // Feature: visionflow-dsa, Property 17: Session Identifier Uniqueness
          const sessionIds = sessionRequests.map(req => 
            createSession(req.userId).sessionId
          );
          
          const uniqueIds = new Set(sessionIds);
          expect(uniqueIds.size).toBe(sessionIds.length);
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

### Unit Testing Strategy

**Focus Areas**:
1. **Specific Examples**: Test known scenarios with concrete inputs
2. **Edge Cases**: Empty inputs, boundary values, special characters
3. **Error Conditions**: Invalid inputs, missing data, malformed responses
4. **Integration Points**: Component interactions, API contracts

**Avoid Over-Testing**:
- Don't write exhaustive unit tests for scenarios covered by property tests
- Focus unit tests on specific examples that demonstrate correct behavior
- Use unit tests for integration testing between components

**Example Unit Test**:
```python
def test_stuck_state_detection_empty_log():
    """Test that empty struggle log doesn't trigger stuck state"""
    detector = StateDetector()
    stuck_state = detector.detect_stuck_state("session-123", [])
    assert stuck_state is None

def test_bedrock_response_parsing_malformed():
    """Test that malformed Bedrock response is handled gracefully"""
    processor = FrameProcessor()
    response = "This is not JSON"
    
    with pytest.raises(MalformedResponseError):
        processor.parse_bedrock_response(response)
```

### Integration Testing

**Key Integration Points**:
1. **Vision Monitor ↔ Frame Processor**: Test frame capture and analysis flow
2. **State Detector ↔ Tutor Agent**: Test stuck state detection and intervention generation
3. **Challenge Generator ↔ Bedrock**: Test prompt construction and response parsing
4. **All Components ↔ DynamoDB**: Test data persistence and retrieval

**Integration Test Approach**:
- Use LocalStack for local AWS service emulation (S3, DynamoDB, Bedrock)
- Mock external dependencies (Bedrock API) for deterministic tests
- Test complete workflows end-to-end
- Verify data flows correctly through the system

**Example Integration Test**:
```python
@pytest.mark.integration
def test_stuck_state_to_intervention_flow(localstack):
    """Test complete flow from stuck state detection to intervention delivery"""
    # Setup
    session_id = create_test_session()
    
    # Simulate stuck state
    for _ in range(120):  # 10 minutes of frames
        capture_frame(session_id, code="def solve(): pass")
    
    # Trigger detection
    orchestrator = LangGraphOrchestrator()
    orchestrator.check_stuck_state(session_id)
    
    # Verify intervention generated
    interventions = get_pending_interventions(session_id)
    assert len(interventions) == 1
    assert interventions[0].type == 'micro_challenge'
```

### Test Coverage Goals

**Minimum Coverage Targets**:
- Overall code coverage: 80%
- Critical paths (frame analysis, stuck detection, intervention): 95%
- Error handling paths: 90%
- Property tests: All 49 correctness properties implemented

**Coverage Exclusions**:
- Infrastructure code (AWS SDK calls)
- Configuration files
- Type definitions
- Generated code

### Performance Testing

**Load Testing Scenarios**:
1. **Concurrent Sessions**: Test 100 concurrent sessions with frame capture
2. **Burst Traffic**: Test sudden spike in frame uploads
3. **Long-Running Sessions**: Test 4-hour continuous monitoring session
4. **Report Generation**: Test daily report generation for 1000 users

**Performance Benchmarks**:
- Frame analysis: <3 seconds (p95)
- Stuck state detection: <1 second (p95)
- Intervention generation: <10 seconds (p95)
- Report generation: <30 seconds (p95)

**Tools**:
- Artillery or Locust for load testing
- CloudWatch for production monitoring
- X-Ray for distributed tracing

### Test Data Management

**Test Data Strategy**:
- Use property-based testing generators for randomized data
- Maintain fixture files for specific edge cases
- Use factory patterns for creating test objects
- Clean up test data after each test run

**Example Test Data Factory**:
```python
class FrameFactory:
    @staticmethod
    def create_frame(
        session_id: str = None,
        code_content: str = "def solve(): pass",
        has_errors: bool = False
    ) -> Frame:
        return Frame(
            sessionId=session_id or str(uuid.uuid4()),
            timestamp=int(time.time() * 1000),
            imageData=generate_test_image(),
            metadata=FrameMetadata(
                screenResolution={"width": 1920, "height": 1080},
                captureRegion={"x": 0, "y": 0, "width": 1200, "height": 800}
            )
        )
```

### Continuous Integration

**CI Pipeline**:
1. **Lint**: Run code linters (pylint, eslint)
2. **Type Check**: Run type checkers (mypy, tsc)
3. **Unit Tests**: Run all unit tests
4. **Property Tests**: Run all property-based tests (100 iterations each)
5. **Integration Tests**: Run integration tests with LocalStack
6. **Coverage Report**: Generate and enforce coverage thresholds
7. **Security Scan**: Run dependency vulnerability scans

**CI Configuration**:
- Run on every pull request
- Block merge if tests fail or coverage drops
- Run extended property tests (1000 iterations) nightly
- Run performance tests weekly

### Monitoring and Observability in Tests

**Test Instrumentation**:
- Log all test failures with full context
- Track test execution time trends
- Monitor flaky test rates
- Alert on test suite degradation

**Production Validation**:
- Implement canary deployments with synthetic tests
- Run smoke tests after each deployment
- Monitor real-world property violations
- Collect and analyze production errors for new test cases

