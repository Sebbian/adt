# ADT Discovery Approach

**Version:** 0.1.0  
**Last Updated:** 2026-02-22

---

## Overview

This document defines how ADT discovers, analyzes, and documents system behavior. The discovery process is **autonomous by nature, cooperative by design** — it independently explores while enabling user guidance when needed.

---

## Table of Contents

1. [Target Reconnaissance](#1-target-reconnaissance)
2. [Authentication Discovery](#2-authentication-discovery)
3. [Discovery by Target Type](#3-discovery-by-target-type)
4. [BDD Flow Discovery](#4-bdd-flow-discovery)
5. [User Flow Taxonomy](#5-user-flow-taxonomy)
6. [UX Quality Analysis](#6-ux-quality-analysis)
7. [Assumptions Framework](#7-assumptions-framework)
8. [Run Tracking & Baseline Management](#8-run-tracking--baseline-management)
9. [Output Artifacts](#9-output-artifacts)

---

## 1. Target Reconnaissance

When given a target, ADT first understands **what** it's dealing with.

### Target Type Detection

```
┌─────────────────────────────────────────────────────────────────┐
│                    TARGET RECONNAISSANCE                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Input: URL, App Package, or API Endpoint                      │
│                                                                 │
│   ┌─────────────────┐                                           │
│   │  Target Probe   │                                           │
│   └────────┬────────┘                                           │
│            │                                                    │
│            ▼                                                    │
│   ┌─────────────────────────────────────────────────┐          │
│   │              TARGET TYPE DETECTION              │          │
│   ├─────────────────────────────────────────────────┤          │
│   │  • HTTP Response Headers → Web App / API        │          │
│   │  • Content-Type Analysis → Static / Dynamic     │          │
│   │  • Mobile Deep Link → Mobile App                │          │
│   │  • OpenAPI/Swagger → Documented API             │          │
│   │  • GraphQL Introspection → GraphQL API          │          │
│   └─────────────────────────────────────────────────┘          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Detection Methods

| Signal | Detection Method | Target Type |
|--------|------------------|-------------|
| HTML Content-Type | HTTP header `text/html` | Web Application |
| JSON Content-Type | HTTP header `application/json` | API |
| OpenAPI Spec | `/swagger.json`, `/openapi.json` | Documented API |
| GraphQL | Introspection query at `/graphql` | GraphQL API |
| Mobile Deep Link | URL scheme `myapp://` | Mobile App |
| APK/IPA File | File extension | Mobile App |

---

## 2. Authentication Discovery

ADT handles authentication in a **progressive, cooperative** way.

### Scenario A: No Authentication Required

```
1. Probe target → 200 OK on protected routes
2. Mark as "Public Access"
3. Proceed directly to exploration
```

### Scenario B: Authentication Required (Auto-Detected)

```
1. Probe target → 401/403 or redirect to login
2. Analyze login mechanism:
   - Form-based (username/password fields)
   - OAuth (redirect to IdP)
   - API Key (header-based)
   - JWT/Token-based
3. Generate Auth Requirements Report
4. Ask user (cooperative): "Provide credentials or explore public-only?"
```

### Scenario C: Mobile App Authentication

```
1. Intercept network traffic (proxy setup)
2. Analyze API calls from app
3. Extract auth tokens/headers from traffic
4. Replay auth for discovery
```

### Authentication Strategies

| Strategy | Behavior |
|----------|----------|
| `prompt` | Ask user when auth detected (cooperative) |
| `skip` | Only explore public areas |
| `auto` | Use provided credentials automatically |
| `store` | Use encrypted credential store |

---

## 3. Discovery by Target Type

### 3.1 Web Application Discovery

```mermaid
graph TD
    A[URL Provided] --> B{Accessible?}
    B -->|Yes| C[DOM Analysis]
    B -->|No - Auth Required| D[Request Credentials]
    D --> E{Credentials Provided?}
    E -->|Yes| C
    E -->|No| F[Public-Only Mode]
    
    C --> G[Element Discovery]
    G --> H[Interactive Elements]
    G --> I[Forms & Inputs]
    G --> J[Navigation Links]
    
    H --> K[User Flow Inference]
    I --> K
    J --> K
    
    K --> L[State Exploration]
    L --> M[Generate Behavior Map]
```

**Discovery Steps:**

1. **Surface Scan** - Identify all pages/routes
2. **Element Inventory** - Catalog all interactive elements
3. **Flow Inference** - Discover user journeys (login → dashboard → action)
4. **State Mapping** - What states exist? (logged in/out, empty/populated)
5. **Edge Case Discovery** - What happens with invalid inputs?

### 3.2 API Discovery

```mermaid
graph TD
    A[API Endpoint] --> B{Type?}
    B -->|REST| C[Endpoint Enumeration]
    B -->|GraphQL| D[Introspection Query]
    B -->|Unknown| E[Fuzzing & Probing]
    
    C --> F[Schema Inference]
    D --> F
    E --> F
    
    F --> G[Request Generation]
    G --> H[Response Analysis]
    H --> I[Contract Discovery]
    I --> J[Generate API Map]
```

**Discovery Steps:**

1. **Schema Discovery** - OpenAPI docs, GraphQL introspection, or inference
2. **Endpoint Enumeration** - Find all available endpoints
3. **Parameter Discovery** - What inputs does each endpoint accept?
4. **Response Mapping** - What outputs are possible?
5. **Error State Discovery** - What errors can occur?

### 3.3 Mobile App Discovery

**Discovery Steps:**

1. **Static Analysis** - Decompile APK/IPA, extract endpoints, strings, configs
2. **Dynamic Analysis** - Run app with proxy, capture all network traffic
3. **UI Exploration** - Automated tapping/swiping (accessibility APIs)
4. **State Capture** - Screenshot + DOM at each state

---

## 4. BDD Flow Discovery

ADT automatically generates Gherkin-style scenarios from discovered behaviors.

### 4.1 Adaptive BDD Granularity

The **clarity of design determines the depth of discovery**. ADT reads "design signals" to determine how deep to go.

```
┌─────────────────────────────────────────────────────────────────┐
│              ADAPTIVE BDD GRANULARITY ENGINE                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   DESIGN CLARITY SIGNALS          →    GRANULARITY LEVEL       │
│   ───────────────────────              ───────────────────      │
│                                                                 │
│   ✅ Clear semantic HTML               Level 3: Feature         │
│   ✅ Descriptive labels                    (User goal)          │
│   ✅ Logical grouping                                            │
│   ✅ Obvious intent                        Scenario: Login      │
│   ⬇️ Go deeper                           Given: On login page  │
│                                          When: Submit valid    │
│                                          Then: Dashboard shown │
│                                                                 │
│   ⚠️ Some ambiguity                    Level 2: Flow           │
│   ⚠️ Generic labels                        (Step sequence)      │
│   ⚠️ Unclear grouping                                          │
│   ⚠️ Intent inferable                        Stay at this level │
│                                                                 │
│   ❌ No semantic structure              Level 1: Action         │
│   ❌ Vague/missing labels                  (Raw interaction)    │
│   ❌ No logical grouping                                        │
│   ❌ Intent unclear                          Can't go deeper    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 The 3-Level BDD Hierarchy

#### Level 3: Feature Level (Highest - User Goals)
**Trigger:** High design clarity score (8+/10)

```gherkin
Feature: User Authentication
  As a user
  I want to log in securely
  So that I can access my personal data

  Scenario: Successful authentication
    Given I am a registered user
    When I authenticate with valid credentials
    Then I should access my account
```

#### Level 2: Flow Level (Medium - Step Sequences)
**Trigger:** Medium design clarity score (5-7/10)

```gherkin
Feature: User Authentication

  Scenario: Login flow
    Given I am on the login page
    When I enter "user@example.com" in the email field
    And I enter "password123" in the password field
    And I click the "Sign In" button
    Then I should see the dashboard page
    And I should see "Welcome, User" message
```

#### Level 1: Action Level (Lowest - Raw Interactions)
**Trigger:** Low design clarity score (<5/10)

```gherkin
Feature: Form Interactions

  Scenario: Form submission
    Given I am on page "/form"
    When I enter text in field with id "field1"
    And I click element with text "Submit"
    Then I should see element with class "success"
```

### 4.3 Design Clarity Scoring System

```yaml
design_clarity_metrics:
  
  semantic_structure:
    weight: 0.25
    checks:
      - semantic_html_tags: 2pts    # <button>, <nav>, <main>, etc.
      - aria_labels: 2pts           # Accessibility labels
      - form_grouping: 1pt          # <fieldset>, logical groups
      - heading_hierarchy: 1pt      # h1 → h2 → h3 structure
      
  label_quality:
    weight: 0.30
    checks:
      - descriptive_labels: 2pts    # "Email Address" not "Email"
      - action_oriented_buttons: 2pts # "Create Account" not "Submit"
      - clear_instructions: 1pt     # Helper text present
      - consistent_terminology: 1pt # Same term = same concept
      
  interaction_clarity:
    weight: 0.25
    checks:
      - obvious_affordance: 2pts    # Buttons look clickable
      - clear_state_changes: 2pts   # Loading, success, error states
      - logical_flow: 1pt           # Steps in sensible order
      - feedback_provided: 1pt      # Response to user actions
      
  error_handling:
    weight: 0.20
    checks:
      - specific_messages: 2pts     # "Email required" not "Error"
      - actionable_guidance: 2pts   # How to fix the problem
      - inline_validation: 1pt      # Real-time feedback
      - graceful_recovery: 1pt      # Can continue after error

# Score → Granularity Mapping
# 8-10: Level 3 (Feature)
# 5-7:  Level 2 (Flow)  
# 0-4:  Level 1 (Action)
```

### 4.4 Progressive Deepening

ADT starts at Level 3 and adapts based on clarity:

```
START → Assume Level 3 (Feature)
         ↓
    Clarity Check
         ↓
    ┌────┴────┐
    ↓         ↓
  High       Low
    ↓         ↓
  Level 2   Level 1
    ↓
  Clarity Check
    ↓
  ┌────┴────┐
  ↓         ↓
High       Low
  ↓         ↓
Level 3   Stay L2
(deep)
```

---

## 5. User Flow Taxonomy

ADT categorizes discovered flows into a structured taxonomy.

### 5.1 Flow Categories

```
┌─────────────────────────────────────────────────────────────────┐
│                    USER FLOW TAXONOMY                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ BASIC FLOW (Happy Path)                                 │   │
│  ├─────────────────────────────────────────────────────────┤   │
│  │ • The ideal, error-free journey                         │   │
│  │ • All validations pass                                  │   │
│  │ • Expected outcome achieved                             │   │
│  │                                                         │   │
│  │ Example: Login → Dashboard → Create Item → Save → Done  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ ALTERNATIVE PATHS                                       │   │
│  ├─────────────────────────────────────────────────────────┤   │
│  │ • Valid variations of the basic flow                    │   │
│  │ • Optional steps or branches                            │   │
│  │ • Different ways to achieve same goal                   │   │
│  │                                                         │   │
│  │ Example:                                                 │   │
│  │   Path A: Login → Dashboard → Create → Save             │   │
│  │   Path B: Login → Dashboard → Import → Save             │   │
│  │   Path C: Login → Quick Create Modal → Save             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ ERROR & EXCEPTION HANDLING                              │   │
│  ├─────────────────────────────────────────────────────────┤   │
│  │ • Validation errors (client-side)                       │   │
│  │ • Business rule violations (server-side)                │   │
│  │ • System errors (timeouts, network)                     │   │
│  │ • Edge cases (empty states, boundary values)            │   │
│  │                                                         │   │
│  │ Discovery Questions:                                    │   │
│  │   • What errors CAN occur?                              │   │
│  │   • What errors SHOULD occur?                           │   │
│  │   • Are errors handled gracefully?                      │   │
│  │   • Can user recover from errors?                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 Flow Discovery Output

```yaml
flow:
  name: "User Registration"
  id: "FLOW-001"
  
  basic_flow:
    steps:
      - step: 1
        action: "Navigate to registration page"
        expected: "Registration form displayed"
      - step: 2
        action: "Enter valid email"
        expected: "Email field shows checkmark"
      - step: 3
        action: "Enter valid password"
        expected: "Password strength indicator shows 'Strong'"
      - step: 4
        action: "Click 'Create Account'"
        expected: "Verification email sent, confirmation page shown"

  alternative_paths:
    - name: "Social Sign-up"
      trigger: "User clicks 'Sign up with Google'"
      steps: ["OAuth redirect", "Grant permissions", "Account created"]
      
    - name: "Invite Acceptance"
      trigger: "User clicks invite link in email"
      steps: ["Pre-filled form", "Set password", "Account activated"]

  error_flows:
    - name: "Duplicate Email"
      trigger: "Email already registered"
      error_type: "validation"
      message: "An account with this email already exists"
      recovery: "Offer 'Log in' or 'Reset password' links"
      quality: "good"  # Clear, actionable
      
    - name: "Weak Password"
      trigger: "Password doesn't meet requirements"
      error_type: "validation"
      message: "Password must be at least 8 characters"
      recovery: "Inline guidance shown"
      quality: "good"
      
    - name: "Network Timeout"
      trigger: "Server not responding"
      error_type: "system"
      message: "Something went wrong. Please try again."
      recovery: "None provided"
      quality: "poor"  # Vague, no actionable guidance
```

---

## 6. UX Quality Analysis

ADT evaluates UX quality using industry standards with Pass/Warn/Fail ratings.

### 6.1 Analysis Dimensions

```
┌─────────────────────────────────────────────────────────────────┐
│                    UX QUALITY INTELLIGENCE                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ANALYSIS DIMENSIONS:                                           │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ 1. LABEL QUALITY                                        │   │
│  ├─────────────────────────────────────────────────────────┤   │
│  │ • Clarity: Is the purpose obvious?                      │   │
│  │ • Consistency: Same terms for same concepts?            │   │
│  │ • Brevity: Concise without losing meaning?              │   │
│  │                                                         │   │
│  │ Issues Found:                                           │   │
│  │   ⚠️ "Submit" button - Submit what?                     │   │
│  │   ✅ "Create Account" button - Clear action             │   │
│  │   ⚠️ "Field A" label - Technical, not user-friendly     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ 2. PLACEHOLDER & PROMPT QUALITY                         │   │
│  ├─────────────────────────────────────────────────────────┤   │
│  │ • Helpfulness: Does it guide the user?                  │   │
│  │ • Example format: Shows expected input format?          │   │
│  │ • Not confusing: Doesn't look like pre-filled data?     │   │
│  │                                                         │   │
│  │ Issues Found:                                           │   │
│  │   ⚠️ "Enter text" - Too vague                           │   │
│  │   ✅ "e.g., john@example.com" - Shows format            │   │
│  │   ❌ "MM/DD/YYYY" - No example, format only             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ 3. ERROR MESSAGE QUALITY                                │   │
│  ├─────────────────────────────────────────────────────────┤   │
│  │ • Specific: What exactly is wrong?                      │   │
│  │ • Actionable: How to fix it?                            │   │
│  │ • Polite: Not blaming the user?                         │   │
│  │ • Context: Shown near the problem field?                │   │
│  │                                                         │   │
│  │ Issues Found:                                           │   │
│  │   ❌ "Invalid input" - Not specific, not actionable     │   │
│  │   ⚠️ "Email is invalid" - Specific but not actionable   │   │
│  │   ✅ "Please enter a valid email (e.g., name@domain.com)"│   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ 4. HELPFULNESS & GUIDANCE                               │   │
│  ├─────────────────────────────────────────────────────────┤   │
│  │ • Tooltips on complex fields?                           │   │
│  │ • Help text for required formats?                       │   │
│  │ • Progress indicators for multi-step flows?             │   │
│  │ • Confirmation before destructive actions?              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 6.2 Industry Standards

#### WCAG 2.1 Guidelines

```yaml
wcag:
  - criterion: "1.1.1 Non-text Content"
    check: "All images have alt text"
    pass: "All images have descriptive alt text"
    warn: "Some images missing alt text"
    fail: "Critical images have no alt text"
    
  - criterion: "2.4.6 Headings and Labels"
    check: "Labels describe topic/purpose"
    pass: "All labels are descriptive"
    warn: "Some labels are generic"
    fail: "Labels are missing or misleading"
```

#### Nielsen's Usability Heuristics

```yaml
nielsen:
  - heuristic: "Visibility of system status"
    check: "User feedback on actions"
    pass: "Clear feedback on all actions"
    warn: "Some actions lack feedback"
    fail: "No feedback provided"
    
  - heuristic: "Error prevention"
    check: "Confirmation for destructive actions"
    pass: "All destructive actions confirmed"
    warn: "Some destructive actions lack confirmation"
    fail: "No confirmation for destructive actions"
    
  - heuristic: "Help users recognize and recover from errors"
    check: "Error messages are helpful"
    pass: "Specific, actionable error messages"
    warn: "Generic error messages"
    fail: "No error messages or cryptic codes"
```

### 6.3 UX Quality Report

```markdown
# UX Quality Analysis Report

## Summary
| Category | Score | Issues Found |
|----------|-------|--------------|
| Labels | 7/10 | 3 warnings |
| Placeholders | 5/10 | 2 critical, 1 warning |
| Error Messages | 4/10 | 4 critical, 2 warnings |
| Guidance | 6/10 | 1 critical, 3 warnings |

## Critical Issues

### 1. Vague Error Message
**Location:** Login form → Password field
**Current:** "Invalid input"
**Issue:** User doesn't know what's wrong
**Suggestion:** "Password must be at least 8 characters and include a number"

### 2. Missing Format Guidance
**Location:** Registration → Phone number field
**Current:** Placeholder "Enter phone number"
**Issue:** No format indication (with/without country code?)
**Suggestion:** "e.g., +1 (555) 123-4567"

## Positive Findings

✅ Email field shows inline validation with clear checkmark
✅ Password strength indicator provides real-time feedback
✅ Delete action requires confirmation dialog
```

---

## 7. Assumptions Framework

Every discovery documents what ADT **assumed** to reach its conclusions.

### 7.1 Why Assumptions Matter

- Makes discovery transparent
- Helps users validate findings
- Identifies areas needing clarification
- Builds trust through honesty

### 7.2 Categories of Assumptions

```yaml
assumptions:

  # What we assumed about the target
  target:
    - assumption: "This is a web application"
      evidence: "HTTP response with HTML content"
      confidence: high
      
    - assumption: "Primary language is English"
      evidence: "HTML lang='en' attribute"
      confidence: high
      
    - assumption: "Target is production environment"
      evidence: "No 'staging' or 'test' in URL"
      confidence: medium

  # What we assumed about authentication
  authentication:
    - assumption: "Login is required for full access"
      evidence: "401 response on /dashboard, redirect to /login"
      confidence: high
      
    - assumption: "Session-based authentication"
      evidence: "Set-Cookie header with session token"
      confidence: high
      
    - assumption: "No 2FA required"
      evidence: "No 2FA prompt observed during login"
      confidence: medium

  # What we assumed about user flows
  flows:
    - assumption: "Registration creates a new user account"
      evidence: "POST /api/users returns 201 with user object"
      confidence: high
      
    - assumption: "Password reset sends email"
      evidence: "Success message mentions 'check your email'"
      confidence: medium
      
    - assumption: "Users can have multiple roles"
      evidence: "Role selector in settings, but not tested"
      confidence: low

  # What we assumed about data
  data:
    - assumption: "Email addresses are unique"
      evidence: "Duplicate email shows 'already exists' error"
      confidence: high
      
    - assumption: "Passwords must be 8+ characters"
      evidence: "Validation message on short password"
      confidence: high
      
    - assumption: "Phone number is optional"
      evidence: "Field not marked required, accepted empty"
      confidence: medium
```

### 7.3 Confidence Levels

```
┌─────────────────────────────────────────────────────────────────┐
│                    CONFIDENCE LEVELS                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  HIGH (✅) - Directly observed, tested, or verified             │
│  • Evidence is concrete and unambiguous                         │
│  • Can be reproduced                                            │
│  • No reasonable alternative interpretation                     │
│                                                                 │
│  MEDIUM (⚠️) - Inferred from observation, not fully tested      │
│  • Evidence supports the assumption                             │
│  • Could have alternative explanations                          │
│  • Should be validated before relying on it                     │
│                                                                 │
│  LOW (❓) - Speculative, needs explicit testing                 │
│  • Based on indirect evidence                                   │
│  • Significant uncertainty                                      │
│  • Must be tested before any decisions                          │
│                                                                 │
│  NOT TESTED (🔬) - Assumed but not explored                     │
│  • Would require specific test scenarios                        │
│  • May need different credentials/access                        │
│  • Flagged for future discovery                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 7.4 Assumptions Report

```markdown
# Discovery Report: User Authentication

## Assumptions Made

### High Confidence ✅
| Assumption | Evidence | Validated |
|------------|----------|-----------|
| Web application | HTML response, DOM present | ✅ Yes |
| Session-based auth | Set-Cookie header observed | ✅ Yes |
| Email uniqueness required | Duplicate error shown | ✅ Yes |
| Password min 8 chars | Validation message | ✅ Yes |

### Medium Confidence ⚠️
| Assumption | Evidence | Needs Validation |
|------------|----------|------------------|
| Production environment | No 'staging' in URL | ⚠️ Confirm with team |
| No 2FA required | Not prompted during login | ⚠️ Test with 2FA-enabled account |
| Phone is optional | Field accepted empty | ⚠️ Check business rules |

### Low Confidence ❓
| Assumption | Evidence | Action Needed |
|------------|----------|---------------|
| Concurrent sessions allowed | Not tested | 🔬 Manual test required |
| Rate limiting on login | Not tested | 🔬 Security review needed |
| Multiple user roles | UI shows role selector | 🔬 Test with different roles |

## Recommendations for Validation

1. **Test with 2FA-enabled account** to verify assumption
2. **Verify email delivery** for password reset flow
3. **Security test** for rate limiting and lockout
4. **Role-based testing** to validate permissions
```

---

## 8. Run Tracking & Baseline Management

### 8.1 Run Types

```
┌─────────────────────────────────────────────────────────────────┐
│                    RUN TYPE FLOW                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  DISCOVERY RUN                                                  │
│  ──────────────                                                 │
│  • Explores unknown behavior                                    │
│  • No baseline to compare against                               │
│  • Outputs: Discoveries, BDD scenarios, Assumptions             │
│  • User action: Accept discoveries → Create baseline            │
│                                                                 │
│         │                                                       │
│         ▼                                                       │
│                                                                 │
│  BASELINE CREATION                                              │
│  ──────────────────                                             │
│  • User selects which discoveries to baseline                   │
│  • Generates verification tests                                 │
│  • Outputs: Baseline file, Test files                           │
│                                                                 │
│         │                                                       │
│         ▼                                                       │
│                                                                 │
│  VERIFICATION RUN                                               │
│  ─────────────────                                              │
│  • Runs against existing baseline                               │
│  • Compares actual vs expected behavior                         │
│  • Outputs: Pass/Fail report, Drift detection                   │
│  • User action: Update baseline if change is intentional        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 8.2 Run Identification

```yaml
run:
  id: "RUN-2026-02-22-001"           # Date + sequence
  type: "discovery" | "verification" | "baseline"
  status: "running" | "completed" | "failed" | "aborted"
  
  metadata:
    started: "2026-02-22T10:30:00Z"
    completed: "2026-02-22T10:45:00Z"
    duration: "15m"
    
    target:
      url: "https://example.com"
      version: "v2.3.1"              # Detected or provided
      
    config:
      file: "adt.config.json"
      hash: "sha256:abc123..."       # Config fingerprint
      
    environment:
      adtVersion: "0.1.0"
      browser: "chromium 121.0"
      os: "Windows 11"
      
  parent: null                        # First run has no parent
  baseline: null                      # No baseline for discovery run
```

### 8.3 Baseline Structure

```yaml
baseline:
  id: "BL-2026-02-22-001"
  name: "User Authentication Flows"
  version: "1.0.0"
  
  created:
    fromRun: "RUN-2026-02-22-001"
    date: "2026-02-22T11:00:00Z"
    by: "user@example.com"
    
  target:
    url: "https://example.com"
    version: "v2.3.1"
    
  behaviors:
    - id: "BH-001"
      name: "Successful Login"
      type: "flow"
      gherkin: |
        Feature: User Authentication
        Scenario: Successful login
          Given I am on the login page
          When I enter valid credentials
          And I click "Login"
          Then I see the dashboard
      expectedOutcome:
        page: "/dashboard"
        elements: ["welcome-message", "user-menu"]
        statusCode: 200
```

### 8.4 Drift Detection

```
┌─────────────────────────────────────────────────────────────────┐
│                    DRIFT TYPES                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  MESSAGE DRIFT (Low Severity)                                   │
│  ───────────────────────────                                    │
│  Expected: "Invalid credentials"                                │
│  Actual:   "Incorrect email or password"                        │
│  → Text changed, behavior same                                  │
│  → Action: Update baseline text                                 │
│                                                                 │
│  FLOW DRIFT (Medium Severity)                                   │
│  ────────────────────────────                                   │
│  Expected: Login → Dashboard                                    │
│  Actual:   Login → Onboarding → Dashboard                       │
│  → New step added                                               │
│  → Action: Investigate if intentional                           │
│                                                                 │
│  BEHAVIOR DRIFT (High Severity)                                 │
│  ──────────────────────────────                                 │
│  Expected: Error shown, stay on page                            │
│  Actual:   Redirect to error page                               │
│  → Fundamental behavior changed                                 │
│  → Action: Flag as potential regression                         │
│                                                                 │
│  NEW BEHAVIOR (Discovery Opportunity)                           │
│  ─────────────────────────────────────                          │
│  Baseline: No behavior for "social login"                       │
│  Found:     "Sign up with Google" button                        │
│  → New feature added                                            │
│  → Action: Add to baseline or investigate                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 8.5 Baseline Evolution

```
DISCOVER → BASELINE → VERIFY → DETECT DRIFT → UPDATE → REPEAT
    │          │         │           │           │
    ▼          ▼         ▼           ▼           ▼
  Run-001   BL-001    Run-002    "2 drifted"   BL-002
                               └── 1 bug
                               └── 1 feature
```

---

## 9. Output Artifacts

### 9.1 Directory Structure

```
outputs/
├── reconnaissance/
│   ├── target-profile.json      # What type, auth requirements, tech stack
│   ├── auth-requirements.md     # What's needed to proceed
│   └── assumptions.yaml         # All assumptions made
│
├── discoveries/
│   ├── elements/                # UI elements (web/mobile)
│   ├── endpoints/               # API endpoints
│   ├── flows/
│   │   ├── basic-flows/
│   │   ├── alternative-paths/
│   │   └── error-flows/
│   └── states/                  # System states found
│
├── bdd-scenarios/
│   ├── authentication.feature
│   ├── registration.feature
│   └── user-management.feature
│
├── ux-quality/
│   ├── wcag-compliance.json
│   ├── nielsen-heuristics.json
│   ├── design-clarity.json
│   └── ux-quality-report.md
│
├── assumptions/
│   ├── assumptions.yaml         # All assumptions with confidence
│   ├── unvalidated.md           # What needs testing
│   └── validation-checklist.md  # For user to verify
│
└── artifacts/
    ├── screenshots/
    ├── har-files/
    └── behavior-maps/
```

### 9.2 Run Storage

```
.adt/
├── runs/
│   ├── RUN-2026-02-22-001/
│   │   ├── run.yaml
│   │   ├── config.json
│   │   └── discoveries/
│   │
│   └── RUN-2026-02-23-001/       # Verification run
│       ├── run.yaml
│       ├── baseline-used: "BL-2026-02-22-001"
│       └── results/
│
├── baselines/
│   ├── BL-2026-02-22-001/
│   │   ├── baseline.yaml
│   │   ├── behaviors/
│   │   └── tests/
│   │
│   └── BL-2026-02-25-001/        # Updated baseline
│       └── parent: "BL-2026-02-22-001"
│
└── current-baseline -> baselines/BL-2026-02-22-001/
```

---

## Document Evolution

This document is a living artifact. It will be updated as:
- Discovery engines are implemented
- New target types are supported
- UX quality standards evolve
- Lessons are learned from real-world usage

**Version History:**
- 0.1.0 (2026-02-22) — Initial discovery approach document