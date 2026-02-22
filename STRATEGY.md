# ADT Strategy Document

**Version:** 0.1.0  
**Vision Version:** 0.1.0  
**Last Updated:** 2026-02-22

---

## Purpose

This document outlines the strategic roadmap for implementing ADT based on the current vision. It will evolve alongside the vision as we discover new insights.

---

## Strategic Principles

1. **Start with Discovery** — Build the core discovery capability first; verification follows naturally
2. **One Engine at a Time** — Perfect one discovery engine before adding others
3. **Output Early** — Produce useful artifacts from day one
4. **Cooperative by Default** — Design for user partnership from the start
5. **Evolve the Baseline** — Make baseline management a first-class concern

---

## Phased Approach

### Phase 0: Foundation
**Goal:** Establish the architectural foundation

**Deliverables:**
- [ ] Core framework architecture design
- [ ] Technology stack decisions
- [ ] Project structure and tooling
- [ ] Development environment setup

**Key Decisions:**
- Language/framework selection
- Discovery engine interface design
- Output artifact format standards
- Configuration approach

**Success Criteria:**
- Architecture documented
- Development environment reproducible
- Core interfaces defined

---

### Phase 1: First Discovery Engine
**Goal:** Build a working E2E Explorer

**Deliverables:**
- [ ] E2E Explorer discovery engine
- [ ] Basic GUI element identification
- [ ] Simple user flow inference
- [ ] Initial output artifacts (bug reports, element maps)

**Capabilities:**
- Launch and navigate web applications
- Identify interactive elements
- Discover basic user flows
- Generate element inventories
- Produce initial bug reports

**Success Criteria:**
- Can explore a simple web application autonomously
- Produces meaningful discovery artifacts
- Identifies at least one unknown behavior per session

---

### Phase 2: Knowledge Management
**Goal:** Implement the baseline and verification cycle

**Deliverables:**
- [ ] Baseline storage and versioning
- [ ] Drift detection mechanism
- [ ] Verification test generation
- [ ] Change notification system

**Capabilities:**
- Store discovered behaviors as baselines
- Detect when behavior changes from baseline
- Generate verification tests from discoveries
- Alert users to significant changes

**Success Criteria:**
- Baselines persist across sessions
- Drift detection identifies meaningful changes
- Generated tests are executable and useful

---

### Phase 3: Cooperative Interface
**Goal:** Enable user guidance and nurturing

**Deliverables:**
- [ ] Guidance input mechanisms
- [ ] Discovery prioritization controls
- [ ] Real-time discovery feedback
- [ ] User override capabilities

**Capabilities:**
- Accept user direction on what to explore
- Allow prioritization of discovery areas
- Show discoveries in real-time
- Enable user to accept/reject findings

**Success Criteria:**
- Users can guide discovery focus
- Cooperative mode improves discovery relevance
- User feedback improves future discoveries

---

### Phase 4: Additional Engines
**Goal:** Expand discovery capabilities

**Deliverables:**
- [ ] API Fuzzer engine
- [ ] State Machine engine
- [ ] Pattern Matcher engine
- [ ] CRUD Analyzer engine

**Capabilities:**
- Multi-domain discovery
- Cross-engine correlation
- Unified output artifacts
- Comprehensive system coverage

**Success Criteria:**
- Multiple engines work in parallel
- Discoveries from different engines correlate
- System coverage increases significantly

---

### Phase 5: Intelligence Layer
**Goal:** Add smart exploration and learning

**Deliverables:**
- [ ] Intelligent exploration strategies
- [ ] Pattern learning from discoveries
- [ ] Predictive discovery targeting
- [ ] Self-optimizing exploration

**Capabilities:**
- Learn from past discoveries
- Predict high-value exploration targets
- Optimize exploration efficiency
- Share patterns across projects

**Success Criteria:**
- Discovery efficiency improves over time
- High-value targets identified proactively
- Patterns transfer across projects

---

## Technical Decisions

### Decisions Made
*None yet — to be populated in Phase 0*

### Decisions Needed

| Decision | Options | Status | Impact |
|----------|---------|--------|--------|
| Primary Language | TypeScript, Python, Rust | Open | Core architecture |
| Browser Automation | Playwright, Puppeteer, Selenium | Open | E2E Explorer |
| API Testing | REST Client, k6, custom | Open | API Fuzzer |
| Storage Format | JSON, YAML, Custom | Open | All artifacts |
| Configuration | File-based, CLI, API | Open | User experience |

---

## Risk Assessment

### Technical Risks

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| False positive overload | High | High | Smart filtering, user tuning |
| Performance at scale | Medium | High | Incremental exploration, sampling |
| Browser compatibility | Medium | Medium | Multi-browser testing |
| State explosion | High | Medium | State abstraction, pruning |

### Strategic Risks

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Scope creep | High | Medium | Strict phase boundaries |
| Over-engineering | Medium | Medium | Start simple, iterate |
| User adoption friction | Medium | High | Focus on immediate value |

---

## Success Metrics

### Phase 1 Metrics
- Number of unique elements discovered per session
- Number of user flows identified
- Bug reports generated
- Time to first discovery

### Phase 2 Metrics
- Baseline coverage percentage
- Drift detection accuracy
- Generated test pass rate
- False positive rate

### Phase 3 Metrics
- User guidance adoption rate
- Discovery relevance improvement
- User satisfaction score
- Time to meaningful discovery

### Long-term Metrics
- System coverage percentage
- Unknown-unknown discovery rate
- Test generation quality
- User productivity improvement

---

## Dependencies

### Phase 0
- None (foundation phase)

### Phase 1
- Phase 0 complete
- Target application for testing

### Phase 2
- Phase 1 complete
- Storage infrastructure

### Phase 3
- Phase 2 complete
- UI/UX design decisions

### Phase 4
- Phase 3 complete
- API testing infrastructure

### Phase 5
- Phase 4 complete
- ML/AI infrastructure (if used)

---

## Timeline Estimates

| Phase | Duration | Confidence |
|-------|----------|------------|
| Phase 0: Foundation | 2-4 weeks | Low |
| Phase 1: First Engine | 4-8 weeks | Low |
| Phase 2: Knowledge | 3-6 weeks | Low |
| Phase 3: Cooperative | 4-6 weeks | Low |
| Phase 4: More Engines | 8-12 weeks | Low |
| Phase 5: Intelligence | 6-10 weeks | Low |

*Note: Estimates are highly uncertain for a novel project. Will refine as we learn.*

---

## Next Actions

### Immediate (Phase 0)
1. Define core interfaces for discovery engines
2. Select technology stack
3. Set up project structure
4. Create development environment

### Questions to Resolve
- What is the primary target domain for Phase 1? (Web apps, APIs, etc.)
- What is the simplest useful output we can produce?
- How do we measure "discovery" success?

---

## Document Evolution

This strategy document is a living artifact. It will be updated as:
- Phases complete and lessons are learned
- Vision evolves with new insights
- Technical decisions are made
- Risks are encountered and mitigated

**Version History:**
- 0.1.0 (2026-02-22) — Initial strategy document