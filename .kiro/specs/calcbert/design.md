# Design Document: CalcBERT

## Overview

CalcBERT is a cloud-native, AI-driven pre-payment financial decision system built on AWS serverless architecture. The system orchestrates multiple AI services to provide real-time financial intelligence before users complete transactions. The architecture leverages AWS Step Functions for workflow orchestration, Amazon SageMaker for ML model hosting, AWS Lambda/ECS for compute, and Amazon Bedrock for natural language explanations.

The design follows a microservices pattern where each AI capability (forecasting, behavioral modeling, optimization, simulation) is an independent service. These services are composed through Step Functions to deliver decisions within 3 seconds. The system is designed for horizontal scalability, cost efficiency, and explainability—critical requirements for regulated fintech applications.

## Architecture

### High-Level Architecture

```
┌─────────────────┐
│  Mobile/Web App │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│                    Amazon API Gateway                        │
│  - Authentication (Cognito/IAM)                             │
│  - Rate Limiting (100 req/min/user)                         │
│  - Request Validation                                        │
└────────┬────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│                   AWS Step Functions                         │
│  - Orchestrates AI Workflow                                 │
│  - Parallel Execution                                        │
│  - Error Handling & Retries                                  │
│  - 3-second Timeout Enforcement                             │
└────┬────────────────────────────────────────────────────────┘
     │
     ├──────────────┬──────────────┬──────────────┬───────────┐
     ▼              ▼              ▼              ▼           ▼
┌─────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐
│Forecast │  │Behavioral│  │Optimiza- │  │Simulation│  │Fusion   │
│Service  │  │Service   │  │tion      │  │Service   │  │Service  │
│         │  │          │  │Service   │  │          │  │         │
│SageMaker│  │SageMaker │  │Lambda/   │  │Lambda/   │  │Lambda   │
│Endpoints│  │+ Vector  │  │ECS       │  │ECS       │  │         │
│         │  │Store     │  │          │  │          │  │         │
└────┬────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬────┘
     │            │             │             │             │
     └────────────┴─────────────┴─────────────┴─────────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │ Explanation      │
                    │ Service          │
                    │ (Amazon Bedrock) │
                    └──────────────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │ Decision Response│
                    │ to User          │
                    └──────────────────┘

Data Layer:
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  DynamoDB/   │  │  OpenSearch  │  │     S3       │
│  Aurora      │  │  (Vector DB) │  │  (Archives)  │
│              │  │              │  │              │
│ Financial    │  │ Behavioral   │  │ Historical   │
│ Profiles     │  │ Embeddings   │  │ Data         │
└──────────────┘  └──────────────┘  └──────────────┘

Monitoring & Security:
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  CloudWatch  │  │   AWS IAM    │  │   AWS KMS    │
│  + X-Ray     │  │              │  │              │
└──────────────┘  └──────────────┘  └──────────────┘
```

### Service Interaction Flow

1. **Request Phase** (0-200ms)
   - API Gateway receives Transaction_Request
   - Validates authentication token and request structure
   - Triggers Step Functions workflow

2. **Parallel AI Phase** (200-2000ms)
   - Forecasting Service: Generates income/expense forecasts (1000ms)
   - Behavioral Service: Retrieves persona and risk thresholds (300ms)
   - These run in parallel

3. **Sequential AI Phase** (2000-2800ms)
   - Optimization Service: Computes tax strategies (800ms)
   - Simulation Service: Runs Monte Carlo analysis (1000ms)
   - These depend on forecasting outputs

4. **Fusion Phase** (2800-3000ms)
   - Fusion Service: Combines all AI outputs (200ms)
   - Explanation Service: Generates natural language explanation (500ms, parallel with fusion)
   - Decision Response assembled and returned

### Technology Stack

- **API Layer**: Amazon API Gateway (REST API)
- **Orchestration**: AWS Step Functions (Express Workflows for low latency)
- **ML Hosting**: Amazon SageMaker (Real-time Endpoints + Serverless Inference)
- **Compute**: AWS Lambda (Python 3.11) for lightweight services, ECS Fargate for compute-intensive tasks
- **LLM**: Amazon Bedrock (Claude or Titan models)
- **Data Storage**: 
  - DynamoDB for user profiles and recent transactions (low latency)
  - Aurora PostgreSQL for complex queries and analytics
  - S3 for historical data archives
- **Vector DB**: Amazon OpenSearch Service with k-NN plugin
- **Caching**: Amazon ElastiCache (Redis) for frequently accessed profiles
- **Monitoring**: CloudWatch, X-Ray, CloudWatch Logs Insights
- **Security**: IAM, Cognito, KMS, VPC, Security Groups

## Components and Interfaces

### 1. API Gateway Component

**Responsibilities:**
- Receive and validate Transaction_Request
- Authenticate users via Cognito or IAM
- Rate limiting and throttling
- Route requests to Step Functions

**Interface:**

```typescript
// POST /api/v1/decision
interface TransactionRequest {
  userId: string;
  transactionId: string;
  amount: number;
  currency: "INR";
  category: TransactionCategory;
  timestamp: ISO8601String;
  metadata?: {
    merchantName?: string;
    paymentMethod?: string;
    location?: string;
  };
}

enum TransactionCategory {
  GROCERIES = "groceries",
  UTILITIES = "utilities",
  ENTERTAINMENT = "entertainment",
  HEALTHCARE = "healthcare",
  EDUCATION = "education",
  INVESTMENT = "investment",
  LOAN_PAYMENT = "loan_payment",
  RENT = "rent",
  OTHER = "other"
}

interface APIResponse {
  statusCode: number;
  body: DecisionResponse | ErrorResponse;
  headers: Record<string, string>;
}

interface ErrorResponse {
  error: string;
  message: string;
  requestId: string;
}
```

**Validation Rules:**
- `amount` must be positive and <= 10,000,000 INR
- `userId` must be valid UUID
- `category` must be valid enum value
- `timestamp` must be within last 5 minutes
- Authentication token must be valid and not expired

### 2. Forecasting Service

**Responsibilities:**
- Generate 90-day income forecasts
- Generate 90-day expense forecasts
- Calculate cash flow projections
- Detect liquidity stress events
- Calculate tax slab risk

**Interface:**

```typescript
interface ForecastRequest {
  userId: string;
  financialProfile: FinancialProfile;
  proposedTransaction: {
    amount: number;
    category: TransactionCategory;
    date: ISO8601String;
  };
}

interface ForecastResponse {
  incomeForecast: TimeSeriesForecast;
  expenseForecast: TimeSeriesForecast;
  cashFlowProjection: CashFlowProjection;
  liquidityStress: LiquidityStressAnalysis;
  taxSlabRisk: TaxSlabRiskAnalysis;
  computeTimeMs: number;
}

interface TimeSeriesForecast {
  predictions: Array<{
    date: ISO8601String;
    value: number;
    confidenceIntervalLower: number;
    confidenceIntervalUpper: number;
  }>;
  modelVersion: string;
  confidence: number; // 0.0 to 1.0
}

interface CashFlowProjection {
  dailyBalances: Array<{
    date: ISO8601String;
    projectedBalance: number;
    minimumSafeBalance: number;
  }>;
  minimumBalance: number;
  minimumBalanceDate: ISO8601String;
}

interface LiquidityStressAnalysis {
  stressDetected: boolean;
  stressEvents: Array<{
    date: ISO8601String;
    severity: "low" | "medium" | "high" | "critical";
    projectedBalance: number;
    shortfall: number;
  }>;
}

interface TaxSlabRiskAnalysis {
  currentTaxSlab: TaxSlab;
  projectedTaxSlab: TaxSlab;
  riskOfSlabChange: boolean;
  additionalTaxLiability: number;
  probabilityOfChange: number;
}

enum TaxSlab {
  ZERO = "0%",
  FIVE = "5%",
  TEN = "10%",
  FIFTEEN = "15%",
  TWENTY = "20%",
  THIRTY = "30%"
}
```

**Implementation Details:**
- Uses SageMaker endpoints hosting LSTM or DeepAR models for time-series forecasting
- Models trained separately for each user type (salaried, freelancer, MSME)
- Incorporates seasonality, trends, and external factors (holidays, festivals)
- Confidence intervals calculated using quantile regression
- Timeout: 1000ms per request

### 3. Behavioral Service

**Responsibilities:**
- Classify users into financial personas
- Calculate personalized risk thresholds
- Store and retrieve behavioral embeddings
- Detect behavioral anomalies

**Interface:**

```typescript
interface BehavioralRequest {
  userId: string;
  financialProfile: FinancialProfile;
  proposedTransaction: {
    amount: number;
    category: TransactionCategory;
  };
}

interface BehavioralResponse {
  persona: FinancialPersona;
  riskThresholds: RiskThresholds;
  behavioralAnomaly: BehavioralAnomalyAnalysis;
  computeTimeMs: number;
}

interface FinancialPersona {
  clusterId: string;
  clusterName: string;
  characteristics: {
    incomeStability: "stable" | "variable" | "irregular";
    spendingPattern: "conservative" | "moderate" | "aggressive";
    savingsRate: "low" | "medium" | "high";
    riskTolerance: "low" | "medium" | "high";
  };
  confidence: number;
}

interface RiskThresholds {
  liquidityStressThreshold: number; // Minimum safe balance in INR
  largeTransactionThreshold: number; // Amount that triggers review
  monthlySpendingLimit: number; // Personalized spending cap
  emergencyFundTarget: number; // Recommended emergency fund
}

interface BehavioralAnomalyAnalysis {
  anomalyDetected: boolean;
  anomalyType?: "unusual_amount" | "unusual_category" | "unusual_frequency";
  anomalyScore: number; // 0.0 to 1.0, higher = more anomalous
  historicalComparison: {
    averageTransactionAmount: number;
    categoryFrequency: number;
    timeSinceLastSimilar: number; // days
  };
}
```

**Implementation Details:**
- Uses SageMaker K-Means or DBSCAN clustering on behavioral features
- Features: income volatility, spending patterns, savings rate, category preferences
- Embeddings stored in OpenSearch vector database for fast similarity search
- New users assigned to default conservative persona until sufficient data collected
- Timeout: 300ms per request

### 4. Optimization Service

**Responsibilities:**
- Compute optimal tax allocation strategies
- Apply Indian tax law constraints
- Rank strategies by tax savings potential
- Generate actionable tax recommendations

**Interface:**

```typescript
interface OptimizationRequest {
  userId: string;
  userType: "salaried" | "freelancer" | "msme";
  taxRegime: "old" | "new";
  incomeForecast: TimeSeriesForecast;
  expenseForecast: TimeSeriesForecast;
  currentAllocations: TaxAllocation;
}

interface OptimizationResponse {
  optimalStrategy: TaxStrategy;
  alternativeStrategies: TaxStrategy[];
  taxSavings: number;
  recommendations: TaxRecommendation[];
  computeTimeMs: number;
}

interface TaxAllocation {
  section80C: number; // Max 150,000 INR
  section80D: number; // Health insurance
  hra: number; // House Rent Allowance
  nps: number; // National Pension System
  homeLoanInterest: number;
  educationLoanInterest: number;
}

interface TaxStrategy {
  strategyId: string;
  allocations: TaxAllocation;
  projectedTaxLiability: number;
  taxSavingsVsCurrent: number;
  feasibilityScore: number; // 0.0 to 1.0
  constraints: string[]; // List of constraints satisfied
}

interface TaxRecommendation {
  action: string;
  category: string; // e.g., "80C", "80D"
  amount: number;
  potentialSavings: number;
  priority: "high" | "medium" | "low";
  deadline?: ISO8601String;
}
```

**Implementation Details:**
- Uses CVXPy or SciPy for convex optimization
- Constraints modeled as linear inequalities (80C <= 150000, etc.)
- Objective function: minimize tax liability
- Runs on Lambda (for simple cases) or ECS Fargate (for complex MSME scenarios)
- Implements both old and new tax regime rules
- Timeout: 800ms per request

### 5. Simulation Service

**Responsibilities:**
- Run Monte Carlo simulations on financial scenarios
- Generate probability distributions for outcomes
- Identify best-case, worst-case, and median scenarios
- Quantify outcome uncertainty

**Interface:**

```typescript
interface SimulationRequest {
  userId: string;
  incomeForecast: TimeSeriesForecast;
  expenseForecast: TimeSeriesForecast;
  proposedTransaction: {
    amount: number;
    date: ISO8601String;
  };
  iterations: number; // Default: 1000
}

interface SimulationResponse {
  scenarios: ScenarioDistribution;
  outcomeAnalysis: OutcomeAnalysis;
  uncertaintyMetrics: UncertaintyMetrics;
  computeTimeMs: number;
}

interface ScenarioDistribution {
  worstCase: Scenario;
  bestCase: Scenario;
  medianCase: Scenario;
  percentile25: Scenario;
  percentile75: Scenario;
}

interface Scenario {
  finalBalance: number;
  minimumBalance: number;
  liquidityStressOccurred: boolean;
  daysInStress: number;
}

interface OutcomeAnalysis {
  probabilityOfSuccess: number; // P(no liquidity stress)
  probabilityOfStress: number;
  expectedFinalBalance: number;
  expectedMinimumBalance: number;
}

interface UncertaintyMetrics {
  variance: number;
  standardDeviation: number;
  coefficientOfVariation: number;
  highUncertainty: boolean; // CV > 0.3
}
```

**Implementation Details:**
- Implements Monte Carlo simulation with random sampling from forecast distributions
- Each iteration samples income/expense values from confidence intervals
- Simulates daily cash flow for 90 days
- Runs on Lambda (for 1000 iterations) or ECS Fargate (for >5000 iterations)
- Uses NumPy for efficient array operations
- Timeout: 1000ms per request

### 6. Fusion Service

**Responsibilities:**
- Combine outputs from all AI services
- Apply weighted scoring based on confidence levels
- Generate binary decision (approve/warn) or risk score
- Prioritize safety over optimization

**Interface:**

```typescript
interface FusionRequest {
  forecastResponse: ForecastResponse;
  behavioralResponse: BehavioralResponse;
  optimizationResponse: OptimizationResponse;
  simulationResponse: SimulationResponse;
}

interface FusionResponse {
  decision: "approve" | "warn" | "block";
  riskScore: number; // 0-100, higher = riskier
  confidenceScore: number; // 0.0-1.0
  primaryRiskFactors: RiskFactor[];
  fusionMetadata: {
    forecastWeight: number;
    behavioralWeight: number;
    optimizationWeight: number;
    simulationWeight: number;
  };
  computeTimeMs: number;
}

interface RiskFactor {
  type: "liquidity" | "tax" | "behavioral" | "uncertainty";
  severity: "low" | "medium" | "high" | "critical";
  description: string;
  metric: number;
}
```

**Implementation Details:**
- Weighted scoring algorithm:
  - Liquidity stress: 40% weight (highest priority)
  - Simulation outcomes: 30% weight
  - Behavioral anomalies: 20% weight
  - Tax optimization: 10% weight
- Decision thresholds:
  - Risk score 0-30: approve
  - Risk score 31-70: warn
  - Risk score 71-100: block
- Confidence score reduced when:
  - Input confidence scores are low
  - AI services disagree significantly
  - Historical data is insufficient
- Runs on Lambda
- Timeout: 200ms per request

### 7. Explanation Service

**Responsibilities:**
- Generate natural language explanations
- Explain key decision factors
- Support multiple languages (English, Hindi)
- Simplify technical terms

**Interface:**

```typescript
interface ExplanationRequest {
  fusionResponse: FusionResponse;
  forecastResponse: ForecastResponse;
  behavioralResponse: BehavioralResponse;
  optimizationResponse: OptimizationResponse;
  simulationResponse: SimulationResponse;
  language: "en" | "hi";
}

interface ExplanationResponse {
  summary: string; // 1-2 sentence overview
  detailedExplanation: string; // 3-5 sentences
  keyFactors: string[]; // Bullet points
  recommendations: string[]; // Actionable advice
  confidenceExplanation: string;
  computeTimeMs: number;
}
```

**Implementation Details:**
- Uses Amazon Bedrock (Claude 3 Sonnet or Haiku for speed)
- Prompt engineering to ensure:
  - Simple language (8th grade reading level)
  - Indian financial context
  - Actionable recommendations
  - No jargon without definitions
- Caches common explanation patterns to reduce latency
- Timeout: 500ms per request

### 8. Step Functions Orchestrator

**Workflow Definition:**

```yaml
StateMachine:
  StartAt: ParallelAIPhase1
  States:
    ParallelAIPhase1:
      Type: Parallel
      Branches:
        - StartAt: InvokeForecastingService
          States:
            InvokeForecastingService:
              Type: Task
              Resource: arn:aws:lambda:forecasting-service
              Retry:
                - ErrorEquals: [ServiceException]
                  IntervalSeconds: 1
                  MaxAttempts: 3
                  BackoffRate: 2
              Catch:
                - ErrorEquals: [States.ALL]
                  ResultPath: $.forecastError
                  Next: ForecastFallback
              End: true
            ForecastFallback:
              Type: Pass
              Result: { "error": "forecast_unavailable" }
              End: true
        
        - StartAt: InvokeBehavioralService
          States:
            InvokeBehavioralService:
              Type: Task
              Resource: arn:aws:lambda:behavioral-service
              Retry:
                - ErrorEquals: [ServiceException]
                  IntervalSeconds: 1
                  MaxAttempts: 3
                  BackoffRate: 2
              Catch:
                - ErrorEquals: [States.ALL]
                  ResultPath: $.behavioralError
                  Next: BehavioralFallback
              End: true
            BehavioralFallback:
              Type: Pass
              Result: { "error": "behavioral_unavailable" }
              End: true
      
      Next: SequentialAIPhase
    
    SequentialAIPhase:
      Type: Parallel
      Branches:
        - StartAt: InvokeOptimizationService
          States:
            InvokeOptimizationService:
              Type: Task
              Resource: arn:aws:lambda:optimization-service
              Retry:
                - ErrorEquals: [ServiceException]
                  IntervalSeconds: 1
                  MaxAttempts: 3
                  BackoffRate: 2
              Catch:
                - ErrorEquals: [States.ALL]
                  ResultPath: $.optimizationError
                  Next: OptimizationFallback
              End: true
            OptimizationFallback:
              Type: Pass
              Result: { "error": "optimization_unavailable" }
              End: true
        
        - StartAt: InvokeSimulationService
          States:
            InvokeSimulationService:
              Type: Task
              Resource: arn:aws:lambda:simulation-service
              Retry:
                - ErrorEquals: [ServiceException]
                  IntervalSeconds: 1
                  MaxAttempts: 3
                  BackoffRate: 2
              Catch:
                - ErrorEquals: [States.ALL]
                  ResultPath: $.simulationError
                  Next: SimulationFallback
              End: true
            SimulationFallback:
              Type: Pass
              Result: { "error": "simulation_unavailable" }
              End: true
      
      Next: FusionPhase
    
    FusionPhase:
      Type: Parallel
      Branches:
        - StartAt: InvokeFusionService
          States:
            InvokeFusionService:
              Type: Task
              Resource: arn:aws:lambda:fusion-service
              End: true
        
        - StartAt: InvokeExplanationService
          States:
            InvokeExplanationService:
              Type: Task
              Resource: arn:aws:lambda:explanation-service
              End: true
      
      Next: AssembleResponse
    
    AssembleResponse:
      Type: Task
      Resource: arn:aws:lambda:response-assembler
      End: true
  
  TimeoutSeconds: 3
```

## Data Models

### FinancialProfile

```typescript
interface FinancialProfile {
  userId: string;
  userType: "salaried" | "freelancer" | "msme";
  createdAt: ISO8601String;
  updatedAt: ISO8601String;
  
  // Income data
  incomeHistory: Array<{
    date: ISO8601String;
    amount: number;
    source: string;
    type: "salary" | "freelance" | "business" | "investment" | "other";
  }>;
  
  // Expense data
  expenseHistory: Array<{
    date: ISO8601String;
    amount: number;
    category: TransactionCategory;
    merchantName?: string;
  }>;
  
  // Current state
  currentBalance: number;
  lastUpdated: ISO8601String;
  
  // Tax information
  taxProfile: {
    panNumber: string; // Encrypted
    taxRegime: "old" | "new";
    currentAllocations: TaxAllocation;
    financialYear: string; // "2024-25"
  };
  
  // Behavioral data
  behavioralMetrics: {
    averageMonthlyIncome: number;
    averageMonthlyExpense: number;
    savingsRate: number;
    incomeVolatility: number;
    spendingVolatility: number;
    categoryPreferences: Record<TransactionCategory, number>;
  };
  
  // Metadata
  dataQuality: {
    historyDays: number;
    completeness: number; // 0.0 to 1.0
    lastTransactionDate: ISO8601String;
  };
}
```

### DecisionResponse

```typescript
interface DecisionResponse {
  requestId: string;
  userId: string;
  transactionId: string;
  timestamp: ISO8601String;
  
  // Core decision
  decision: "approve" | "warn" | "block";
  riskScore: number; // 0-100
  confidenceScore: number; // 0.0-1.0
  
  // Warnings
  warnings: Array<{
    type: "liquidity" | "tax" | "behavioral" | "uncertainty";
    severity: "low" | "medium" | "high" | "critical";
    message: string;
    metric?: number;
  }>;
  
  // Recommendations
  recommendations: Array<{
    action: string;
    category: string;
    priority: "high" | "medium" | "low";
    potentialBenefit: string;
  }>;
  
  // Explanation
  explanation: {
    summary: string;
    detailedExplanation: string;
    keyFactors: string[];
    confidenceExplanation: string;
  };
  
  // Supporting data (optional, for debugging)
  supportingData?: {
    forecastSummary: {
      projectedMinimumBalance: number;
      liquidityStressDetected: boolean;
      taxSlabRisk: boolean;
    };
    behavioralSummary: {
      persona: string;
      anomalyDetected: boolean;
    };
    simulationSummary: {
      probabilityOfSuccess: number;
      expectedFinalBalance: number;
    };
  };
  
  // Performance metrics
  performanceMetrics: {
    totalLatencyMs: number;
    forecastLatencyMs: number;
    behavioralLatencyMs: number;
    optimizationLatencyMs: number;
    simulationLatencyMs: number;
    fusionLatencyMs: number;
    explanationLatencyMs: number;
  };
}
```

### Model Training Data

```typescript
interface TrainingDataset {
  datasetId: string;
  userType: "salaried" | "freelancer" | "msme";
  modelType: "forecasting" | "clustering" | "anomaly_detection";
  createdAt: ISO8601String;
  
  // Data location
  s3Location: string;
  recordCount: number;
  
  // Features
  features: string[];
  targetVariable?: string;
  
  // Data quality
  qualityMetrics: {
    missingValueRate: number;
    outlierRate: number;
    classBalance?: Record<string, number>;
  };
  
  // Split information
  trainTestSplit: {
    trainSize: number;
    testSize: number;
    validationSize: number;
  };
}

interface ModelMetadata {
  modelId: string;
  modelType: "forecasting" | "clustering" | "anomaly_detection";
  userType: "salaried" | "freelancer" | "msme";
  version: string;
  
  // Training info
  trainingJobArn: string;
  trainedAt: ISO8601String;
  trainingDatasetId: string;
  
  // Model performance
  performanceMetrics: {
    mape?: number; // Mean Absolute Percentage Error (forecasting)
    rmse?: number; // Root Mean Squared Error (forecasting)
    silhouetteScore?: number; // Clustering quality
    f1Score?: number; // Anomaly detection
  };
  
  // Deployment info
  endpointName: string;
  endpointStatus: "InService" | "Creating" | "Updating" | "Failed";
  instanceType: string;
  deployedAt: ISO8601String;
  
  // Monitoring
  driftDetected: boolean;
  lastEvaluatedAt: ISO8601String;
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Before defining the correctness properties, let me analyze the acceptance criteria for testability:


### Property Reflection

After analyzing all acceptance criteria, I've identified several areas where properties can be consolidated:

**Consolidation Opportunities:**
1. Properties 2.1 and 2.2 (income and expense forecasts for 90 days) can be combined into a single property about forecast completeness
2. Properties 3.2 and 3.5 (liquidity stress detection and safe indicator) are complementary - can be combined into one property about stress detection correctness
3. Properties 4.1, 4.3, and 4.4 (tax slab risk calculation) can be combined into a comprehensive tax risk property
4. Properties 10.1 and 10.5 (warning generation and approval) are complementary - can be combined
5. Properties 12.1 and 12.2 (confidence score presence and range) can be combined
6. Properties 16.1 and 17.1 (persistence to different stores) are both round-trip properties that can be generalized
7. Properties 23.2 and 23.3 (user-type-specific models) can be combined into one property about model selection

**Properties to Keep Separate:**
- Validation properties (1.2, 1.3) - different aspects of validation
- Forecast properties with different behaviors (2.4 confidence intervals, 2.5 wider intervals for less data)
- Service-specific properties that test unique behaviors
- Error handling properties (14.3, 14.5, 15.3, 15.4) - each tests different failure modes

### Correctness Properties

Property 1: Request Validation Completeness
*For any* Transaction_Request, validation should accept requests with all required fields (userId, transactionId, amount, category, timestamp) and valid authentication, and reject requests missing any required field or with invalid authentication.
**Validates: Requirements 1.2, 1.3, 1.5**

Property 2: Workflow Triggering
*For any* valid Transaction_Request, the API Gateway should trigger the Step Functions workflow exactly once.
**Validates: Requirements 1.4**

Property 3: Forecast Completeness
*For any* valid ForecastRequest, the Forecasting_Service should return both income and expense forecasts containing exactly 90 daily predictions each.
**Validates: Requirements 2.1, 2.2**

Property 4: Confidence Interval Validity
*For any* forecast prediction, the confidence interval lower bound should be less than or equal to the upper bound (confidenceIntervalLower <= confidenceIntervalUpper).
**Validates: Requirements 2.4**

Property 5: Data Quality and Confidence Intervals
*For any* two FinancialProfiles where Profile A has fewer days of history than Profile B, the confidence intervals for Profile A should be wider than or equal to those for Profile B (metamorphic property).
**Validates: Requirements 2.5**

Property 6: Cash Flow Projection Completeness
*For any* forecast response, the cash flow projection should contain exactly 90 daily balance entries.
**Validates: Requirements 3.1**

Property 7: Liquidity Stress Detection Correctness
*For any* cash flow projection, liquidity stress should be flagged if and only if at least one projected balance falls below the user-specific threshold.
**Validates: Requirements 3.2, 3.5**

Property 8: Liquidity Stress Event Details
*For any* liquidity stress detection, the response should include the date and severity of each stress event.
**Validates: Requirements 3.3**

Property 9: Transaction Impact on Cash Flow
*For any* ForecastRequest, the cash flow projection with the proposed transaction should differ from the projection without the transaction by exactly the transaction amount on the transaction date (metamorphic property).
**Validates: Requirements 3.4**

Property 10: Tax Slab Risk Calculation
*For any* income forecast, if the projected income crosses a tax bracket boundary, Tax_Slab_Risk should be flagged with quantified additional liability; if income remains within the current bracket, Tax_Slab_Risk should be zero.
**Validates: Requirements 4.1, 4.3, 4.4**

Property 11: Tax Regime Support
*For any* tax calculation request with regime parameter set to "old" or "new", the Forecasting_Service should return valid tax calculations following the respective regime rules.
**Validates: Requirements 4.5**

Property 12: Persona Assignment
*For any* valid FinancialProfile, the Behavioral_Service should assign exactly one financial persona cluster.
**Validates: Requirements 5.1**

Property 13: Persona Reclassification on Drift
*For any* user whose behavioral metrics change significantly (beyond cluster boundaries), the Behavioral_Service should update the persona classification.
**Validates: Requirements 5.3**

Property 14: Persona Embedding Round-Trip
*For any* persona embedding generated by the Behavioral_Service, storing it to the Vector_Store and then retrieving it should yield an equivalent embedding.
**Validates: Requirements 5.4**

Property 15: Default Persona for New Users
*For any* FinancialProfile with fewer than 30 days of history, the Behavioral_Service should assign the default conservative persona.
**Validates: Requirements 5.5**

Property 16: Risk Threshold Calculation
*For any* financial persona, the Behavioral_Service should calculate all required risk thresholds (liquidityStressThreshold, largeTransactionThreshold, monthlySpendingLimit, emergencyFundTarget).
**Validates: Requirements 6.1**

Property 17: Income Stability and Thresholds
*For any* two users where User A has more stable income than User B, User A's liquidity stress threshold should be different from User B's (metamorphic property).
**Validates: Requirements 6.2**

Property 18: Spending Volatility and Thresholds
*For any* two users where User A has higher spending volatility than User B, User A's spending warning threshold should differ from User B's (metamorphic property).
**Validates: Requirements 6.3**

Property 19: Cash Reserves and Risk Tolerance
*For any* user with consistently high cash reserves (above 6 months of expenses), risk tolerance thresholds should be higher than the default (metamorphic property).
**Validates: Requirements 6.4**

Property 20: Past Crises and Risk Tolerance
*For any* user with past liquidity crises in their history, risk tolerance thresholds should be lower than the default (metamorphic property).
**Validates: Requirements 6.5**

Property 21: Optimal Tax Strategy Computation
*For any* valid OptimizationRequest, the Optimization_Service should return at least one tax strategy (the optimal one).
**Validates: Requirements 7.1**

Property 22: Tax Constraint Satisfaction
*For any* TaxStrategy returned by the Optimization_Service, all allocations should satisfy Indian tax law constraints (section80C <= 150000, etc.).
**Validates: Requirements 7.3**

Property 23: Strategy Ranking by Savings
*For any* OptimizationResponse with multiple strategies, the strategies should be ordered by taxSavingsVsCurrent in descending order.
**Validates: Requirements 7.4**

Property 24: Infeasible Optimization Fallback
*For any* optimization problem with no feasible solution, the Optimization_Service should return the current allocation as the optimal strategy.
**Validates: Requirements 7.6**

Property 25: Monte Carlo Simulation Execution
*For any* valid SimulationRequest with iterations parameter N, the Simulation_Service should generate at least N scenario outcomes.
**Validates: Requirements 8.1, 8.2**

Property 26: Probability Distribution Validity
*For any* simulation outcome analysis, the sum of all outcome probabilities should equal 1.0 (within floating-point tolerance).
**Validates: Requirements 8.3**

Property 27: Scenario Ordering
*For any* ScenarioDistribution, the scenarios should be correctly ordered: worstCase.finalBalance <= medianCase.finalBalance <= bestCase.finalBalance.
**Validates: Requirements 8.4**

Property 28: Uncertainty Flagging
*For any* simulation with coefficient of variation > 0.3, the uncertaintyMetrics.highUncertainty flag should be true.
**Validates: Requirements 8.6**

Property 29: Fusion Service Integration
*For any* set of AI service responses (forecast, behavioral, optimization, simulation), the Fusion_Service should produce a FusionResponse combining all inputs.
**Validates: Requirements 9.1**

Property 30: Confidence-Based Weighting
*For any* two fusion inputs where Input A has higher confidence than Input B, Input A should receive higher weight in the fusion calculation (metamorphic property).
**Validates: Requirements 9.2**

Property 31: Liquidity Priority
*For any* fusion scenario where liquidity stress is detected and optimization suggests high-risk investments, the decision should prioritize liquidity safety (warn or block).
**Validates: Requirements 9.3**

Property 32: Decision and Risk Score Validity
*For any* FusionResponse, the decision should be one of {approve, warn, block} and the riskScore should be in the range [0, 100].
**Validates: Requirements 9.4**

Property 33: Warning Generation on High Risk
*For any* FusionResponse with riskScore > 70, the Decision_Engine should generate at least one pre-payment warning.
**Validates: Requirements 10.1, 10.5**

Property 34: Warning Categorization
*For any* warning in a DecisionResponse, the warning type should be one of {liquidity, tax, behavioral, uncertainty}.
**Validates: Requirements 10.2**

Property 35: Warning Severity Ordering
*For any* DecisionResponse with multiple warnings, the warnings should be ordered by severity in descending order (critical > high > medium > low).
**Validates: Requirements 10.3**

Property 36: Warning Metric Inclusion
*For any* warning generated, it should include a specific metric or description explaining the risk.
**Validates: Requirements 10.4**

Property 37: Recommendation Presence
*For any* DecisionResponse, at least one strategic recommendation should be included.
**Validates: Requirements 11.1**

Property 38: Recommendation Prioritization
*For any* DecisionResponse with multiple recommendations, they should be ordered by priority (high > medium > low).
**Validates: Requirements 11.2**

Property 39: Tax Optimization Recommendations
*For any* DecisionResponse where tax optimization opportunities exist (taxSavings > 0), at least one tax-related recommendation should be included.
**Validates: Requirements 11.3**

Property 40: Liquidity Stress Recommendations
*For any* DecisionResponse where liquidity stress is predicted, at least one recommendation for expense reduction or income acceleration should be included.
**Validates: Requirements 11.4**

Property 41: Recommendation Count Limit
*For any* DecisionResponse, the number of recommendations should be at most 3.
**Validates: Requirements 11.5**

Property 42: Confidence Score Presence and Range
*For any* DecisionResponse, a confidenceScore should be present and in the range [0.0, 1.0].
**Validates: Requirements 12.1, 12.2**

Property 43: Data Quality and Confidence
*For any* two decision scenarios where Scenario A has lower data quality than Scenario B, Scenario A's confidenceScore should be lower than or equal to Scenario B's (metamorphic property).
**Validates: Requirements 12.3**

Property 44: Model Disagreement and Confidence
*For any* two decision scenarios where Scenario A has higher model disagreement than Scenario B, Scenario A's confidenceScore should be lower than or equal to Scenario B's (metamorphic property).
**Validates: Requirements 12.4**

Property 45: Confidence Explanation Presence
*For any* DecisionResponse, the explanation should include a non-empty confidenceExplanation string.
**Validates: Requirements 12.5**

Property 46: Natural Language Explanation Generation
*For any* DecisionResponse, the Explanation_Service should generate a non-empty explanation with summary, detailedExplanation, and keyFactors.
**Validates: Requirements 13.1, 13.3**

Property 47: Multi-Language Support
*For any* ExplanationRequest with language parameter set to "en" or "hi", the Explanation_Service should return a valid explanation in the requested language.
**Validates: Requirements 13.6**

Property 48: Decision Response Completeness
*For any* DecisionResponse, all required fields should be present: decision, riskScore, confidenceScore, warnings array, recommendations array, and explanation object.
**Validates: Requirements 14.2**

Property 49: Timeout Partial Response
*For any* decision request that exceeds the timeout, the Decision_Engine should return a partial DecisionResponse with available data and a reduced confidenceScore.
**Validates: Requirements 14.3**

Property 50: Workflow Failure Safe Default
*For any* Step Functions workflow failure, the Decision_Engine should return a DecisionResponse with decision="warn" and a conservative warning message.
**Validates: Requirements 14.5**

Property 51: Service Orchestration
*For any* valid Transaction_Request, the Step Functions should invoke all four AI services (Forecasting, Behavioral, Optimization, Simulation).
**Validates: Requirements 15.1**

Property 52: Service Retry on Failure
*For any* AI service call that fails, the Step Functions should retry the call up to 3 times before proceeding.
**Validates: Requirements 15.3**

Property 53: Degraded Operation on Service Unavailability
*For any* AI service that remains unavailable after retries, the Step Functions should proceed with available data and set a flag indicating reduced confidence.
**Validates: Requirements 15.4**

Property 54: Financial Profile Persistence Round-Trip
*For any* FinancialProfile, persisting it to storage and then retrieving it should yield an equivalent profile.
**Validates: Requirements 16.1**

Property 55: Transaction History Retention
*For any* transaction stored in the system, it should be retrievable for at least 365 days from the transaction date.
**Validates: Requirements 16.3**

Property 56: Data Deletion Completeness
*For any* user data deletion request, all personal financial data for that user should be removed from all storage systems.
**Validates: Requirements 16.4**

Property 57: Data Encryption at Rest
*For any* financial data stored in the system, it should be encrypted using AWS KMS.
**Validates: Requirements 16.5**

Property 58: Vector Embedding Round-Trip
*For any* persona embedding, storing it to the Vector_Store and retrieving it should yield an equivalent embedding (within floating-point tolerance).
**Validates: Requirements 17.1**

Property 59: Vector Search Recall
*For any* similarity search query, the Vector_Store should return results with at least 95% recall compared to exact nearest neighbor search.
**Validates: Requirements 17.4**

Property 60: Embedding Update on Behavior Change
*For any* user whose behavioral metrics change significantly, the system should update the vector embedding in the Vector_Store.
**Validates: Requirements 17.5**

Property 61: Model Evaluation Before Deployment
*For any* new model candidate, the system should evaluate it against a holdout test set before deploying to production endpoints.
**Validates: Requirements 18.2**

Property 62: Model Deployment on Performance Improvement
*For any* new model that outperforms the current production model on evaluation metrics, the system should deploy the new model.
**Validates: Requirements 18.3**

Property 63: Model Version Retention
*For any* model deployment, the system should maintain at least 2 model versions (current and previous) in storage.
**Validates: Requirements 18.4**

Property 64: Authentication Validation
*For any* Transaction_Request, the API_Gateway should validate the authentication token and reject requests with invalid or expired tokens.
**Validates: Requirements 19.1**

Property 65: Security Event Logging
*For any* detected suspicious activity, the system should log a security event to CloudWatch.
**Validates: Requirements 19.4**

Property 66: Rate Limiting Enforcement
*For any* user making more than 100 requests in a 60-second window, subsequent requests should be rejected with a rate limit error.
**Validates: Requirements 19.5**

Property 67: Cache Consistency
*For any* FinancialProfile data cached in ElastiCache, the cached data should match the source data in DynamoDB/Aurora.
**Validates: Requirements 21.4**

Property 68: User Type Capture on Registration
*For any* user registration, the system should capture and store the user type (salaried, freelancer, or MSME).
**Validates: Requirements 23.1**

Property 69: User-Type-Specific Model Selection
*For any* forecasting or behavioral analysis request, the system should use the model corresponding to the user's type.
**Validates: Requirements 23.2, 23.3**

Property 70: Freelancer Income Confidence Intervals
*For any* freelancer with irregular income patterns, the Forecasting_Service should use wider confidence intervals than for salaried users with stable income (metamorphic property).
**Validates: Requirements 23.4**

Property 71: MSME Business Tax Rules
*For any* MSME user, the Optimization_Service should apply business tax rules (depreciation, business expenses) in addition to individual tax rules.
**Validates: Requirements 23.5**

Property 72: Indian Tax Law Compliance
*For any* tax optimization output, all allocations should comply with Indian Income Tax Act provisions (80C, 80D, HRA limits).
**Validates: Requirements 24.1**

Property 73: Tax Regime Calculation Support
*For any* tax calculation with regime parameter "old" or "new", the system should apply the correct tax slab rates and deduction rules for that regime.
**Validates: Requirements 24.2**

Property 74: Indian Financial Year Handling
*For any* forecast spanning April 1st, the Forecasting_Service should correctly handle the financial year boundary in projections.
**Validates: Requirements 24.3**

Property 75: Indian Payment Method Recognition
*For any* transaction with payment method UPI, NEFT, or IMPS, the system should correctly categorize and process the transaction.
**Validates: Requirements 24.4**

Property 76: Indian Currency Formatting
*For any* explanation containing currency amounts, the Explanation_Service should use Indian formatting (₹ symbol, lakhs/crores notation).
**Validates: Requirements 24.5**

Property 77: Audit Log Creation
*For any* DecisionResponse generated, the system should create an audit log entry containing all input data, model versions, and decision factors.
**Validates: Requirements 25.1**

Property 78: Audit Log Retention
*For any* audit log entry, it should be retrievable for at least 7 years from the creation date.
**Validates: Requirements 25.2**

Property 79: Decision Reconstruction from Logs
*For any* DecisionResponse, the system should be able to reconstruct the complete decision from audit logs, producing an equivalent decision.
**Validates: Requirements 25.3**

Property 80: Audit Log Export
*For any* audit log, the system should support exporting it in both JSON and CSV formats.
**Validates: Requirements 25.5**

## Error Handling

### Error Categories

1. **Validation Errors** (4xx)
   - Malformed requests
   - Missing required fields
   - Invalid authentication
   - Rate limit exceeded
   - Response: Immediate rejection with descriptive error

2. **Service Unavailability** (5xx)
   - AI service timeout
   - Database connection failure
   - External service failure
   - Response: Retry with exponential backoff, then degraded operation

3. **Data Quality Errors**
   - Insufficient historical data
   - Missing financial profile
   - Corrupted data
   - Response: Use conservative defaults, flag low confidence

4. **Timeout Errors**
   - 3-second deadline exceeded
   - Individual service timeout
   - Response: Return partial results with available data

### Error Handling Strategies

**Graceful Degradation:**
- If Forecasting_Service fails: Use historical averages, flag high uncertainty
- If Behavioral_Service fails: Use default conservative persona
- If Optimization_Service fails: Skip optimization recommendations
- If Simulation_Service fails: Use deterministic forecast only
- If Explanation_Service fails: Return structured data without natural language

**Retry Logic:**
- Exponential backoff: 1s, 2s, 4s
- Maximum 3 retries per service
- Circuit breaker pattern for persistent failures

**Fallback Responses:**
- Always return a valid DecisionResponse
- Default to conservative warnings when uncertain
- Include error context in response metadata
- Log all errors for debugging

**Data Validation:**
- Validate all inputs at API Gateway
- Validate all service outputs before fusion
- Sanitize user inputs to prevent injection attacks
- Enforce schema validation using JSON Schema

### Error Response Format

```typescript
interface ErrorResponse {
  error: string; // Error code (e.g., "VALIDATION_ERROR", "SERVICE_UNAVAILABLE")
  message: string; // Human-readable error message
  requestId: string; // For tracing
  timestamp: ISO8601String;
  details?: {
    field?: string; // For validation errors
    constraint?: string; // For constraint violations
    retryAfter?: number; // For rate limiting (seconds)
  };
}
```

## Testing Strategy

### Dual Testing Approach

CalcBERT requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests:**
- Specific examples demonstrating correct behavior
- Edge cases (empty data, boundary values, extreme scenarios)
- Error conditions (invalid inputs, service failures, timeouts)
- Integration points between services
- Indian tax law calculations with known examples

**Property-Based Tests:**
- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization
- Metamorphic properties (relationships between inputs and outputs)
- Round-trip properties (serialization, persistence)
- Invariants (constraints that always hold)

### Property-Based Testing Configuration

**Library Selection:**
- Python: Hypothesis
- TypeScript/JavaScript: fast-check
- Minimum 100 iterations per property test (due to randomization)

**Test Tagging:**
Each property test must reference its design document property:
```python
# Feature: calcbert, Property 1: Request Validation Completeness
@given(transaction_requests())
def test_request_validation_completeness(request):
    # Test implementation
```

**Property Test Implementation:**
- Each correctness property (Property 1-80) must be implemented as a single property-based test
- Tests should generate random valid and invalid inputs
- Tests should verify the property holds across all generated inputs
- Tests should fail fast with counterexamples when properties are violated

### Test Coverage Goals

- Unit test coverage: >80% line coverage
- Property test coverage: All 80 correctness properties implemented
- Integration test coverage: All service-to-service interactions
- End-to-end test coverage: Critical user journeys

### Testing Environments

1. **Local Development:**
   - Mocked AWS services (LocalStack)
   - Mocked SageMaker endpoints
   - In-memory databases

2. **CI/CD Pipeline:**
   - Automated unit and property tests on every commit
   - Integration tests on staging environment
   - Performance tests on production-like infrastructure

3. **Staging:**
   - Full AWS infrastructure
   - Real SageMaker models (non-production versions)
   - Synthetic test data

4. **Production:**
   - Canary deployments
   - A/B testing for model updates
   - Continuous monitoring and alerting

### Key Test Scenarios

**Forecasting Service:**
- Property tests for forecast completeness, confidence intervals, cash flow calculations
- Unit tests for specific tax slab boundaries
- Edge cases: new users, data gaps, extreme income volatility

**Behavioral Service:**
- Property tests for persona assignment, threshold calculation
- Unit tests for specific behavioral patterns
- Edge cases: users with no history, anomalous behavior

**Optimization Service:**
- Property tests for constraint satisfaction, strategy ranking
- Unit tests for known optimal solutions
- Edge cases: infeasible problems, boundary conditions

**Simulation Service:**
- Property tests for probability distributions, scenario ordering
- Unit tests for specific Monte Carlo outcomes
- Edge cases: high variance, extreme scenarios

**Fusion Service:**
- Property tests for decision validity, confidence scoring
- Unit tests for conflict resolution
- Edge cases: missing service data, conflicting signals

**End-to-End:**
- Property tests for complete request-response cycle
- Unit tests for specific user journeys
- Edge cases: timeouts, service failures, degraded operation

## Deployment Architecture

### Infrastructure as Code

All infrastructure defined using AWS CDK (TypeScript):
- API Gateway configuration
- Lambda functions and layers
- Step Functions state machines
- SageMaker endpoints and models
- DynamoDB tables and indexes
- OpenSearch domains
- IAM roles and policies
- CloudWatch alarms and dashboards

### Deployment Pipeline

1. **Build Stage:**
   - Compile TypeScript/Python code
   - Run linters and formatters
   - Build Docker images for ECS tasks
   - Package Lambda functions

2. **Test Stage:**
   - Run unit tests
   - Run property-based tests
   - Run integration tests
   - Generate coverage reports

3. **Deploy to Staging:**
   - Deploy infrastructure changes
   - Deploy application code
   - Run smoke tests
   - Run end-to-end tests

4. **Deploy to Production:**
   - Canary deployment (10% traffic)
   - Monitor metrics for 30 minutes
   - Gradual rollout to 100%
   - Automatic rollback on errors

### Monitoring and Alerting

**Key Metrics:**
- Request rate and latency (p50, p95, p99)
- Error rate by error type
- Service availability (uptime %)
- Model prediction accuracy
- Decision confidence distribution
- Cost per request

**Alarms:**
- Error rate > 1%
- Latency p99 > 3 seconds
- Service availability < 99.9%
- Model drift detected
- Cost anomalies

**Dashboards:**
- Real-time request monitoring
- Service health status
- Model performance trends
- Cost analysis
- User behavior analytics

## Security Considerations

### Data Protection

- All data encrypted at rest (KMS)
- All data encrypted in transit (TLS 1.3)
- PII fields encrypted with field-level encryption
- Data retention policies enforced automatically
- Data deletion on user request

### Access Control

- Least-privilege IAM policies
- Service-to-service authentication via IAM roles
- User authentication via Cognito
- API key rotation every 90 days
- MFA for administrative access

### Compliance

- GDPR compliance for data handling
- Indian data protection regulations
- Audit logs for all decisions
- Data residency in Indian AWS regions
- Regular security audits

### Threat Mitigation

- Rate limiting to prevent abuse
- Input validation to prevent injection
- DDoS protection via AWS Shield
- WAF rules for common attacks
- Anomaly detection for suspicious patterns

## Performance Optimization

### Latency Optimization

- Parallel service execution where possible
- Caching frequently accessed data (ElastiCache)
- SageMaker Serverless Inference for variable load
- Lambda provisioned concurrency for critical functions
- Connection pooling for database access

### Cost Optimization

- Serverless architecture (pay per use)
- Auto-scaling based on demand
- S3 Intelligent-Tiering for archives
- Spot instances for training jobs
- Reserved capacity for predictable workloads

### Scalability

- Horizontal scaling via Lambda/Fargate
- DynamoDB on-demand capacity mode
- SageMaker multi-model endpoints
- API Gateway throttling and quotas
- CloudFront CDN for static assets

## Future Enhancements

1. **Advanced AI Capabilities:**
   - Reinforcement learning for personalized recommendations
   - Graph neural networks for relationship modeling
   - Federated learning for privacy-preserving training

2. **Extended Features:**
   - Investment portfolio optimization
   - Loan repayment strategy optimization
   - Insurance coverage recommendations
   - Retirement planning projections

3. **Integration Opportunities:**
   - Bank account aggregation APIs
   - Payment gateway integrations
   - Credit bureau data integration
   - Government tax filing systems

4. **User Experience:**
   - Voice interface (Alexa/Google Assistant)
   - WhatsApp bot for notifications
   - Gamification for savings goals
   - Social features for financial challenges

## Conclusion

CalcBERT's design prioritizes real-time performance, explainability, and scalability while maintaining strict security and compliance standards. The architecture leverages AWS-managed services to minimize operational overhead and maximize reliability. The comprehensive property-based testing strategy ensures correctness across all system behaviors, while the graceful degradation approach maintains availability even during partial failures.

The system is designed to evolve with user needs and regulatory changes, with clear extension points for new AI capabilities and integrations. By focusing on pre-payment intelligence rather than post-payment tracking, CalcBERT represents a paradigm shift in personal financial management for Indian users.
