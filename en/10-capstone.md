# Module 10: Capstone Project

[← Previous: ztunnel Codebase](./09-ztunnel-codebase.md) | [Back to Roadmap](./00-roadmap.md)

## Module Objectives

Upon completing this module, you will have:

1. **Selected** an appropriate issue or proposed an improvement
2. **Implemented** a quality contribution to ztunnel
3. **Tested** your changes exhaustively
4. **Created** a PR following project conventions
5. **Responded** to code review professionally
6. **Completed** your first contribution to Istio/ztunnel

**Estimated duration**: 10-15 hours

**Prerequisite**: Modules 01-09

---

## 1. Types of Contributions

### 1.1 Project Options

Select ONE of these categories based on your confidence level:

#### Level 1: Add Tests (Beginner-Friendly)

**Benefit**: Improves coverage, learn code without changing logic

**Examples**:

- Add unit tests to low-coverage module
- Add integration test for uncovered scenario
- Add property-based test with proptest

**Time**: 6-10 hours

#### Level 2: Improve Observability (Intermediate)

**Benefit**: Helps debugging, learn internals

**Examples**:

- Add new Prometheus metric
- Improve access logs with additional fields
- Add tracing spans in critical code

**Time**: 8-12 hours

#### Level 3: Refactor or Improvement (Intermediate-Advanced)

**Benefit**: Improves code quality

**Examples**:

- Refactor module for better readability
- Optimize hot path identified in profiling
- Improve error handling in specific module

**Time**: 10-15 hours

#### Level 4: Small New Feature (Advanced)

**Benefit**: Maximum learning, direct impact

**Examples**:

- Implement new filter or policy
- Add support for new protocol
- Improve existing feature with new functionality

**Time**: 15-20 hours

---

## 2. Finding an Issue

### 2.1 Good First Issues

```bash
# Search for labeled issues
open https://github.com/istio/ztunnel/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22
```

**As of 2025-01-07**, some typical examples:

- "Add test coverage for RBAC module"
- "Improve error messages in XDS client"
- "Add metric for DNS queries"

### 2.2 Evaluate an Issue

**Checklist**:

- [ ] Issue is **open** and **unassigned**
- [ ] You understand the described problem
- [ ] You have an idea how to solve it
- [ ] Scope is reasonable (doesn't take >20 hours)

**Comment on issue**:

```
Hi! I'd like to work on this issue as part of learning ztunnel.

My approach would be:
1. [Brief description of plan]

Does this sound reasonable? Thanks!
```

### 2.3 Propose Your Own Improvement

If you don't find an appropriate issue, propose one:

**Template**:

```markdown
## Description

[What you want to improve and why]

## Current Behavior

[Current state]

## Proposed Behavior

[How it would be after your change]

## Implementation Plan

1. [Step 1]
2. [Step 2]

## Scope

Small/Medium - estimated X hours

Label: good-first-issue / observability / refactoring
```

---

## 3. Example Project: Add Metric

Let's implement a complete example: **Add upstream lookup latency metric**.

### 3.1 Issue (Hypothetical)

```
Title: Add metric for upstream lookup latency
Label: observability, good-first-issue

Description:
Currently we don't measure how long it takes to lookup upstream workload
in ProxyState. This would be valuable for debugging performance issues.

Proposed metric:
- Name: istio_upstream_lookup_duration_seconds
- Type: Histogram
- Labels: result (found/notfound)

Implementation should be in src/state.rs
```

### 3.2 Step 1: Design

**Questions**:

1. Where is lookup done? → `ProxyState::fetch_upstream()`
2. How to measure time? → `tokio::time::Instant`
3. Where are metrics defined? → `src/metrics/`
4. How to test? → Unit test with mock

**Design**:

```rust,ignore
// Add in src/metrics/metrics.rs
pub struct Metrics {
    // ... existing
    pub upstream_lookup_duration: Family<UpstreamLookupLabels, Histogram>,
}

#[derive(Clone, Hash, PartialEq, Eq, Encode)]
pub struct UpstreamLookupLabels {
    result: UpstreamLookupResult,
}

#[derive(Clone, Hash, PartialEq, Eq, Encode)]
pub enum UpstreamLookupResult {
    Found,
    NotFound,
}
```

### 3.3 Step 2: Implementation

**1. Define metric** (`src/metrics/metrics.rs`):

```rust,ignore
// Add after other metrics
pub upstream_lookup_duration: Family<UpstreamLookupLabels, Histogram>,

// In impl Metrics::new()
let upstream_lookup_duration = Family::new_with_constructor(|| {
    Histogram::new([0.0001, 0.0005, 0.001, 0.005, 0.01, 0.05, 0.1].into_iter())
});

registry.register(
    "upstream_lookup_duration",
    "Duration of upstream workload lookups in seconds",
    upstream_lookup_duration.clone(),
);
```

**2. Instrument code** (`src/state.rs`):

```rust,ignore
impl ProxyState {
    pub async fn fetch_upstream(&self, addr: &SocketAddr) -> Option<Upstream> {
        let start = tokio::time::Instant::now();

        let result = self.fetch_upstream_inner(addr).await;

        let duration = start.elapsed().as_secs_f64();
        let label = UpstreamLookupLabels {
            result: if result.is_some() {
                UpstreamLookupResult::Found
            } else {
                UpstreamLookupResult::NotFound
            },
        };
        self.metrics.upstream_lookup_duration
            .get_or_create(&label)
            .observe(duration);

        result
    }

    // Move existing logic here
    async fn fetch_upstream_inner(&self, addr: &SocketAddr) -> Option<Upstream> {
        // ... existing logic
    }
}
```

**3. Add test** (`src/state.rs` in mod tests):

```rust,ignore
#[tokio::test]
async fn test_upstream_lookup_metric() {
    let state = ProxyState::new_for_test();

    // Lookup that doesn't exist
    let result = state.fetch_upstream(&"10.0.0.1:80".parse().unwrap()).await;
    assert!(result.is_none());

    // Verify metric
    let metrics = state.metrics.upstream_lookup_duration;
    // TODO: verify it was registered with result=NotFound
}
```

### 3.4 Step 3: Local Testing

```bash
# 1. Compile
cargo build

# 2. Run tests
cargo test upstream_lookup

# 3. Run ztunnel locally
RUST_LOG=debug cargo run --features testing

# 4. Make request and verify metric
curl http://localhost:15020/metrics | grep upstream_lookup
```

**Expected output**:

```
# HELP upstream_lookup_duration Duration of upstream workload lookups in seconds
# TYPE upstream_lookup_duration histogram
upstream_lookup_duration_bucket{result="found",le="0.0001"} 15
upstream_lookup_duration_bucket{result="found",le="0.001"} 28
...
```

### 3.5 Step 4: Presubmit

```bash
# Run all checks
make presubmit

# If all pass:
# ✓ check-features
# ✓ test
# ✓ lint
# ✓ gen-check

# You're ready for PR!
```

---

## 4. Create Pull Request

### 4.1 Commits

**Commit structure**:

```bash
git add src/metrics/metrics.rs src/state.rs
git commit -m "Add upstream lookup latency metric

Adds histogram metric 'upstream_lookup_duration_seconds' to measure
time spent looking up upstream workloads in ProxyState.

Labels:
- result: found/notfound

This helps identify performance issues in state lookups.

Fixes #1234

🤖 Generated with Claude Code

Co-Authored-By: Claude <noreply@anthropic.com>
"
```

**Conventions**:

- Imperative: "Add" not "Added"
- Body explains "why", not "what" (diff shows what)
- Reference issue: `Fixes #1234`
- Max 72 characters in subject line

### 4.2 Push and Create PR

```bash
# Create branch
git checkout -b add-upstream-lookup-metric

# Push
git push origin add-upstream-lookup-metric

# Create PR via web or gh CLI
gh pr create --title "Add upstream lookup latency metric" --body "
## Description
Adds histogram metric to measure upstream lookup latency in ProxyState.

## Changes
- New metric: \`upstream_lookup_duration_seconds\`
- Labels: result (found/notfound)
- Instrumented \`ProxyState::fetch_upstream()\`

## Testing
- Added unit test
- Verified locally with manual testing
- All presubmit checks pass

Fixes #1234

🤖 Generated with Claude Code
"
```

### 4.3 PR Checklist

Before creating PR, verify:

- [ ] **Code**
  - [ ] Correct implementation
  - [ ] Follows project style
  - [ ] No clippy warnings
  - [ ] Comments where necessary

- [ ] **Tests**
  - [ ] New tests for new functionality
  - [ ] Existing tests pass
  - [ ] Adequate coverage

- [ ] **Documentation**
  - [ ] Doc comments on public functions
  - [ ] README updated if necessary
  - [ ] Comments in complex code

- [ ] **Automated checks**
  - [ ] `make presubmit` passes
  - [ ] `cargo clippy` without warnings
  - [ ] `cargo fmt` applied

- [ ] **Git**
  - [ ] Descriptive commit message
  - [ ] Reference to issue (Fixes #1234)
  - [ ] Branch with descriptive name

---

## 5. Code Review

### 5.1 What to Expect

**Timeline**:

- First review: 1-3 days (busy volunteers)
- Iterations: Multiple rounds of feedback are normal
- Merge: After approvals (usually 1-2 reviewers)

**Types of comments**:

1. **Nits**: Small style changes
2. **Questions**: Design clarification
3. **Required changes**: Bugs or design issues
4. **Suggestions**: Optional improvements

### 5.2 Respond to Feedback

**Example comment**:

```
> Reviewer: Should we also add a label for 'error' case when lookup fails?

Response:
Good point! I've added an 'error' result variant and instrumented the
error paths. Updated in commit abc123.
```

**Principles**:

- Thank for feedback
- Explain your decisions if they differ
- Make changes in new commits (don't force-push)
- Mark conversations as resolved after fix

### 5.3 Update PR

```bash
# Make changes based on review
vim src/state.rs

# Commit
git add src/state.rs
git commit -m "Address review feedback: add error case to metric"

# Push
git push origin add-upstream-lookup-metric
# PR updates automatically
```

---

## 6. Alternative Projects

### Project A: Add RBAC Test

**Issue**: Improve rbac module coverage

**Tasks**:

1. Identify untested cases in `src/rbac.rs`
2. Add unit tests for those cases
3. Verify coverage increases

**Example test**:

```rust,ignore
#[test]
fn test_rbac_deny_unauthorized_source() {
    let policy = AuthorizationPolicy {
        rules: vec![
            Rule {
                from_identity: vec!["spiffe://cluster.local/ns/default/sa/frontend"],
                to_workload: vec!["backend"],
                action: Action::Allow,
            }
        ],
    };

    let connection = Connection {
        source_identity: "spiffe://cluster.local/ns/default/sa/attacker",
        destination_workload: "backend",
    };

    assert_eq!(policy.check(&connection), Decision::Deny);
}
```

### Project B: Improve Access Logs

**Issue**: Add additional fields to access logs

**Tasks**:

1. Identify useful fields (e.g., request duration breakdown)
2. Modify `src/telemetry.rs` to include them
3. Verify output format

**Example**:

```rust,ignore
// Before
info!(
    "connection complete",
    src = %source_addr,
    dst = %dest_addr,
);

// After
info!(
    "connection complete",
    src = %source_addr,
    dst = %dest_addr,
    lookup_duration_ms = lookup_duration.as_millis(),
    connect_duration_ms = connect_duration.as_millis(),
);
```

### Project C: Document Module

**Issue**: Improve documentation of complex module

**Tasks**:

1. Add doc comments to public functions
2. Add examples in documentation
3. Create flow diagram if helpful

**Example**:

````rust,ignore
/// Fetches the upstream workload for a given destination address.
///
/// This function performs the following steps:
/// 1. Looks up the destination in the service store (by VIP)
/// 2. If found, selects an endpoint from the service
/// 3. Looks up the workload for the selected endpoint
/// 4. Returns an `Upstream` with workload details and routing info
///
/// # Arguments
/// * `addr` - The destination socket address
///
/// # Returns
/// * `Some(Upstream)` if a workload is found
/// * `None` if no matching workload exists
///
/// # Example
/// ```ignore
/// let upstream = state.fetch_upstream(&"10.96.0.1:80".parse()?).await;
/// if let Some(up) = upstream {
///     println!("Routing to workload: {}", up.workload.name);
/// }
/// ```
pub async fn fetch_upstream(&self, addr: &SocketAddr) -> Option<Upstream> {
    // ...
}
````

---

## 7. Evaluation and Rubric

### 7.1 Success Criteria

Your contribution is successful if:

| Criterion         | Weight | Description                     |
| ----------------- | ------ | ------------------------------- |
| **Functionality** | 30%    | Code does what it should        |
| **Tests**         | 20%    | Adequate coverage, tests pass   |
| **Quality**       | 20%    | Style, clarity, performance     |
| **Process**       | 15%    | Commits, PR, response to review |
| **Documentation** | 15%    | Comments, docs, clear messages  |

### 7.2 Detailed Rubric

**Excellent (90-100%)**:

- Complete and efficient implementation
- Exhaustive tests with edge cases
- Clean and idiomatic code
- Well-structured PR with context
- Quick response to feedback

**Good (75-89%)**:

- Correct functionality
- Basic tests cover happy path
- Readable code
- PR describes changes
- Incorporates feedback

**Acceptable (60-74%)**:

- Mostly correct functionality
- Some tests
- Functional but improvable code
- Minimal but sufficient PR
- Eventually incorporates feedback

**Needs Improvement (<60%)**:

- Bugs in implementation
- No tests or tests fail
- Difficult to read code
- PR without context
- Doesn't respond to feedback

---

## 8. Post-Contribution Reflection

After your PR is merged (or closed), reflect:

### Questions

1. **What did I learn?**
   - Technically (Rust, ztunnel, Istio)
   - Process (Git, PR, code review)

2. **What was most difficult?**
   - Understanding existing code
   - Implementing solution
   - Testing
   - Review process

3. **What would I do differently?**
   - Initial planning
   - Testing approach
   - Communication with reviewers

4. **Next steps**
   - What other issue I want to tackle
   - What areas of ztunnel to explore
   - What Rust skills to improve

### Document Learnings

Create a personal document:

```markdown
# My First Contribution to ztunnel

## PR

- Link: https://github.com/istio/ztunnel/pull/XXXX
- Title: [Your title]
- Status: Merged/Closed

## What I Did

[Brief description]

## Technical Learnings

- [Learning 1]
- [Learning 2]

## Process Learnings

- [Learning 1]
- [Learning 2]

## Next Steps

- [ ] [Next issue]
- [ ] [Area to explore]
```

---

## Course Conclusion

**Congratulations!** 🎉

You have completed the Rust and ztunnel course. Now you have:

✅ Mastery of Rust (ownership, async, networking)
✅ Deep understanding of ztunnel and Ambient
✅ Practical experience with real contribution
✅ Skills to continue contributing

### Continue Your Journey

**In ztunnel**:

- Tackle more complex issues
- Review others' PRs
- Participate in design discussions

**In Istio**:

- Explore other components (Istiod, gateway)
- Participate in working groups
- Contribute to documentation

**In Rust**:

- Own projects using what you learned
- Contribute to other ecosystem projects
- Share knowledge (blogs, talks)

### Resources to Continue

1. **Istio Community**: [github.com/istio/community](https://github.com/istio/community)
2. **Slack #ambient**: Questions and discussions
3. **Istio Community Meetings**: Participate in calls
4. **Rust User Groups**: Local Rust community

---

## Final Self-Assessment

- [ ] Selected appropriate issue
- [ ] Implemented complete solution
- [ ] Added exhaustive tests
- [ ] Created quality PR
- [ ] Responded to code review
- [ ] PR merged or learned from feedback
- [ ] Documented my learnings
- [ ] Have plan for next contribution

---

## Cited Sources

1. **Istio Contributing Guide**. [github.com/istio/community/blob/master/CONTRIBUTING.md](https://github.com/istio/community/blob/master/CONTRIBUTING.md)
2. **ztunnel Issues**. [github.com/istio/ztunnel/issues](https://github.com/istio/ztunnel/issues)
3. **GitHub PR Best Practices**. [docs.github.com/en/pull-requests](https://docs.github.com/en/pull-requests)

---

[← Previous: ztunnel Codebase](./09-ztunnel-codebase.md) | [Back to Roadmap](./00-roadmap.md)

**Thank you for completing the course and welcome to the ztunnel contributor community!**
