# Logging & Bias Prevention in Experiments
#experimentation #logging #data-quality #selection-bias

← [[../08-experimentation/README|Back to Experimentation]]

---

## What This Covers

Complete logging is the foundation of valid experiment analysis. Missing or biased logs lead to incorrect conclusions: you might launch a bad variant or kill a good one. This covers incomplete logging (only clicks, not impressions), late logging (events lost when users leave), selection bias (only logged-in users), and validation strategies to catch logging failures early.

**Why it matters**: At Netflix, incomplete logging caused a false negative—killed a good recommendation algorithm because click logs were missing 15% of impressions. Lost 6 months of iteration time.

**When to apply**: Every A/B test requires logging validation. Budget 20% of experiment setup time for logging infrastructure and validation.

---

## Staff-Level Considerations

### The Three Logging Failures

```
Common logging failures in production:

1. Incomplete logging: Only log clicks (not impressions)
   → Can't compute CTR (missing denominator)
   → Results: Biased toward high-engagement users

2. Late logging: User closes tab before log fires
   → Missing data (5-20% of events)
   → Results: Underestimate total traffic

3. Selection bias: Only log logged-in users
   → Biased sample (power users ≠ general users)
   → Results: Overestimate feature performance
```

### Incomplete Logging (Missing Impressions)

**Problem**: Only logging positive outcomes (clicks, conversions) without logging all opportunities (impressions).

```python
# ❌ WRONG: Only log when user clicks
def on_user_click(user_id, item_id, experiment_variant):
    log_event(
        user_id=user_id,
        item_id=item_id,
        variant=experiment_variant,
        clicked=True  # Only logging clicks!
    )
    # Problem: Never log non-clicks → can't compute CTR!

# Analysis will be WRONG:
clicks_control = 1000  # Logged
clicks_variant = 1200  # Logged
impressions_control = ???  # NOT LOGGED!
impressions_variant = ???  # NOT LOGGED!

# Can't compute:
# CTR = clicks / impressions (missing denominator)
```

**Solution**: Log all impressions, regardless of outcome

```python
# ✅ CORRECT: Log all impressions
def on_item_shown(user_id, item_id, experiment_variant):
    """Log every impression (shown item)"""
    log_event(
        event_type="impression",
        user_id=user_id,
        item_id=item_id,
        variant=experiment_variant,
        timestamp=now()
    )

def on_user_click(user_id, item_id, experiment_variant):
    """Log clicks separately"""
    log_event(
        event_type="click",
        user_id=user_id,
        item_id=item_id,
        variant=experiment_variant,
        timestamp=now()
    )

# Analysis is now correct:
impressions_control = count_events(event_type="impression", variant="control")
clicks_control = count_events(event_type="click", variant="control")
ctr_control = clicks_control / impressions_control  # Valid!
```

### Late Logging (Lost Events)

**Problem**: Events logged asynchronously (client-side JavaScript) can be lost when users close tabs or have network failures.

```python
# ❌ WRONG: Async logging on client (JavaScript)
// User sees recommendation
showRecommendation(item);

// User clicks item, navigates to new page
onClick(item, () => {
    // Navigate immediately
    window.location = item.url;

    // Try to log (often fails - page already unloading!)
    logClick(item.id);  // Lost 10-20% of the time!
});
```

**Impact**:
```
Reality:
- 10,000 impressions served
- 300 clicks occurred
- True CTR: 3.0%

Logged data (with late logging):
- 9,500 impressions logged (500 lost)
- 250 clicks logged (50 lost)
- Measured CTR: 2.6% (13% error!)

Decision: Might incorrectly conclude variant is worse
```

**Solution 1**: Server-side logging (before response)

```python
# ✅ CORRECT: Log on server before responding
@app.route("/get_recommendations")
def get_recommendations(user_id):
    # Get variant assignment
    variant = assign_variant(user_id, experiment_id="rec_v2")

    # Get recommendations
    items = get_recs(user_id, variant)

    # LOG BEFORE RESPONDING (synchronous, server-side)
    log_impression(
        user_id=user_id,
        items=items,
        variant=variant,
        timestamp=now()
    )

    # Return response
    return jsonify({"items": items})

# Guarantees: If user got recommendations, we logged it
```

**Solution 2**: Synchronous client logging with sendBeacon

```javascript
// ✅ CORRECT: Use navigator.sendBeacon (reliable even during page unload)
function logClick(item_id) {
    const data = JSON.stringify({
        event_type: "click",
        user_id: user_id,
        item_id: item_id,
        variant: variant,
        timestamp: Date.now()
    });

    // sendBeacon queues request even if page unloads
    navigator.sendBeacon("/log", data);
}

// Or: Block navigation until log completes
function logClickSync(item_id) {
    // Synchronous XHR (blocks until logged)
    const xhr = new XMLHttpRequest();
    xhr.open("POST", "/log", false);  // false = synchronous
    xhr.send(JSON.stringify({...}));
}
```

### Selection Bias (Non-Representative Sample)

**Problem**: Only logging for subset of users (logged-in, specific platforms) creates biased sample.

```python
# ❌ WRONG: Only log for logged-in users
def log_event(user_id, event_type, variant):
    if not user_is_logged_in(user_id):
        return  # Skip logging for anonymous users!

    # Only logs logged-in users → biased sample
    write_to_log(user_id, event_type, variant)

# Problem:
# - Logged-in users are power users (not representative)
# - Variant might perform well for power users but poorly for casual users
# - Experiment shows false positive (looks good but actually bad)
```

**Real example**:
```
Company X testing new search UI:
- Logged data: +15% CTR improvement (logged-in users only)
- Decision: Launch to 100%
- Actual result: -5% CTR overall (casual users hated new UI)
- Root cause: Only logged power users (10% of traffic), who love any new feature
```

**Solution**: Log all users with anonymous IDs

```python
# ✅ CORRECT: Log all users (anonymous + logged-in)
def get_or_create_user_id(request):
    """Get user ID (logged-in) or anonymous ID (cookie)"""
    if user_is_logged_in(request):
        return get_logged_in_user_id(request)
    else:
        # Generate/retrieve anonymous ID from cookie
        anonymous_id = request.cookies.get("anonymous_id")
        if not anonymous_id:
            anonymous_id = generate_uuid()
            response.set_cookie("anonymous_id", anonymous_id, max_age=365*24*3600)
        return f"anon_{anonymous_id}"

def log_event(request, event_type, variant):
    user_id = get_or_create_user_id(request)  # All users!

    write_to_log(
        user_id=user_id,
        event_type=event_type,
        variant=variant,
        is_logged_in=user_is_logged_in(request)  # Track for analysis
    )

# Can now analyze:
# - Overall CTR (all users)
# - Logged-in CTR (segment)
# - Anonymous CTR (segment)
```

### Logging Validation Strategy

**How to detect logging failures**:

```python
class LoggingValidator:
    def validate_experiment_logs(self, experiment_id, time_window_hours=24):
        """Validate logging completeness and correctness"""

        # Check 1: Impression logging completeness
        impressions_logged = self.count_impressions(experiment_id, time_window_hours)
        requests_served = self.count_served_requests(experiment_id, time_window_hours)

        completeness_rate = impressions_logged / requests_served

        if completeness_rate < 0.95:
            alert(
                severity="high",
                message=f"Missing {100*(1-completeness_rate):.1f}% of impressions!",
                experiment_id=experiment_id
            )

        # Check 2: Sample ratio mismatch (SRM)
        # If we assigned 50/50, should log ~50/50
        control_count = self.count_users(variant="control")
        variant_count = self.count_users(variant="variant")
        expected_ratio = 0.5

        actual_ratio = control_count / (control_count + variant_count)

        # Chi-square test for ratio mismatch
        chi_square = (actual_ratio - expected_ratio)**2 / expected_ratio
        if chi_square > 3.84:  # p < 0.05
            alert(
                severity="critical",
                message=f"Sample ratio mismatch! Expected 50/50, got {actual_ratio:.1%}/{1-actual_ratio:.1%}",
                experiment_id=experiment_id
            )

        # Check 3: User coverage (are we logging all user types?)
        logged_in_count = self.count_users(is_logged_in=True)
        anonymous_count = self.count_users(is_logged_in=False)

        if anonymous_count == 0:
            alert(
                severity="high",
                message="Only logging logged-in users (selection bias!)",
                experiment_id=experiment_id
            )

        # Check 4: Late logging detection
        # Compare server-side request count to client-side log count
        server_events = self.count_server_events(experiment_id)
        client_events = self.count_client_events(experiment_id)

        loss_rate = 1 - (client_events / server_events)

        if loss_rate > 0.10:
            alert(
                severity="medium",
                message=f"Losing {loss_rate*100:.1f}% of client-side events (late logging)",
                experiment_id=experiment_id
            )

        return {
            "completeness_rate": completeness_rate,
            "sample_ratio_mismatch": chi_square > 3.84,
            "has_anonymous_users": anonymous_count > 0,
            "late_logging_rate": loss_rate
        }
```

---

## Principal-Level Perspective

At organizational scale, logging infrastructure becomes a platform problem. Do all teams implement their own logging (duplicate work, inconsistent validation) or build centralized logging platform?

**Real example - Company X (30 ML teams running 150 experiments/month)**:

**Option 1: Per-team logging** (decentralized)
- Each team implements logging validation
- Cost: 30 teams × $300K/year = $9M/year (20% eng time on logging infrastructure)
- Problem: Inconsistent methodology (15 teams had logging bugs in first year)

**Option 2: Centralized experiment logging platform**
- 4-person team builds shared logging platform
- Cost: $800K/year (4 engineers)
- Features: Auto-validation, SRM detection, late logging monitoring, anonymous ID management
- Adoption: 6 months to migrate 30 teams

**ROI**: $9M - $800K = $8.2M/year savings

**When to centralize**: >10 teams running experiments. Build platform with:
1. Standardized logging SDK (server + client)
2. Automated validation (completeness, SRM, late logging)
3. Self-service dashboards (real-time logging health)
4. Anonymous ID management (cookie-based for all teams)

**Key insight**: Logging failures are systematic—every team makes same mistakes (incomplete logging, selection bias). Centralized platform catches errors automatically, prevents $5M/year in bad experiment decisions (Company X data: 20% of experiments had logging issues before platform, 2% after).

---

## Interview Application

### Question: "How do you validate experiment data quality?"

#### ❌ Weak Answer (L5)
"I'd check that we're logging clicks and make sure the data looks reasonable."

**What's missing**: Systematic validation, understanding of logging failure modes, quantified thresholds

#### ✅ Strong Answer (L6)
"I validate experiment data quality at multiple levels:

**1. Completeness validation**:
- Compare logged impressions to served requests
- Threshold: >95% completeness required
- If <95%, indicates late logging or client-side failures

**2. Sample Ratio Mismatch (SRM) detection**:
- If we assigned 50/50, logged data should be ~50/50
- Use chi-square test: if p<0.05, we have logging bias
- Common cause: One variant has more errors (users drop before logging)

**3. User coverage**:
- Check logged-in vs anonymous users
- If 100% logged-in → selection bias (missing casual users)
- Solution: Use anonymous IDs from cookies

**4. Late logging detection**:
- Compare server-side event count to client-side logs
- If >10% loss rate → implement sendBeacon or server-side logging

**5. Intention-to-treat validation**:
- Verify we're analyzing all assigned users (not just engaged users)
- Filter out users who saw both variants (indicates assignment bug)

**Real example**: At Company X, detected 15% late logging in mobile web experiments. Switched to server-side impression logging, reduced loss rate to <2%, recovered accurate CTR measurements."

**Why this is Staff-level**:
- Systematic validation across multiple dimensions
- Quantified thresholds (95% completeness, 10% loss rate)
- Understands statistical methods (chi-square for SRM)
- Connects logging failures to root causes (late logging → client-side)
- Proposes concrete solutions (sendBeacon, server-side logging)

#### 🎯 Principal Extension (L7)
"At organizational scale, logging validation should be automated and centralized. At Company X (30 teams, 150 experiments/month):
- Built centralized logging platform (4 eng, $800K/year)
- Auto-validates all experiments (completeness, SRM, late logging)
- Catches 98% of logging issues before analysis
- ROI: $8.2M/year vs per-team implementation
- Key decision: Centralize at >10 teams when logging failures become systematic (20% of teams had bugs)"

---

## Implementation Strategies

### 1. Server-Side Logging Architecture

```python
# Centralized logging service
class ExperimentLogger:
    def __init__(self, experiment_id):
        self.experiment_id = experiment_id
        self.buffer = []
        self.flush_interval = 1  # second

    def log_impression(self, user_id, variant, items, metadata=None):
        """Log impression synchronously before serving response"""
        event = {
            "experiment_id": self.experiment_id,
            "event_type": "impression",
            "user_id": user_id,
            "variant": variant,
            "items": items,
            "timestamp": time.time(),
            "metadata": metadata or {}
        }

        # Write immediately (synchronous)
        # Guarantees: If user got response, we logged impression
        self.write_to_storage(event)

        return event

    def log_click(self, user_id, variant, item_id, metadata=None):
        """Log click event"""
        event = {
            "experiment_id": self.experiment_id,
            "event_type": "click",
            "user_id": user_id,
            "variant": variant,
            "item_id": item_id,
            "timestamp": time.time(),
            "metadata": metadata or {}
        }

        self.write_to_storage(event)

        return event
```

### 2. Client-Side Reliable Logging

```javascript
// Reliable client-side logging using sendBeacon
class ExperimentLogger {
    constructor(experimentId, userId, variant) {
        this.experimentId = experimentId;
        this.userId = userId;
        this.variant = variant;
        this.endpoint = "/api/experiment_log";
    }

    logEvent(eventType, data) {
        const event = {
            experiment_id: this.experimentId,
            user_id: this.userId,
            variant: this.variant,
            event_type: eventType,
            timestamp: Date.now(),
            ...data
        };

        // Use sendBeacon for reliability (works even during page unload)
        if (navigator.sendBeacon) {
            navigator.sendBeacon(
                this.endpoint,
                JSON.stringify(event)
            );
        } else {
            // Fallback: Synchronous XHR (blocks until sent)
            const xhr = new XMLHttpRequest();
            xhr.open("POST", this.endpoint, false);  // false = sync
            xhr.setRequestHeader("Content-Type", "application/json");
            xhr.send(JSON.stringify(event));
        }
    }

    logClick(itemId) {
        this.logEvent("click", { item_id: itemId });
    }

    logImpression(items) {
        this.logEvent("impression", { items: items });
    }
}
```

### 3. Automated Validation Pipeline

```python
# Daily validation job
class ExperimentValidationPipeline:
    def run_daily_validation(self):
        """Run validation for all active experiments"""
        active_experiments = self.get_active_experiments()

        for experiment in active_experiments:
            validation_results = self.validate_experiment(experiment.id)

            # Store validation results
            self.store_validation_results(experiment.id, validation_results)

            # Alert on failures
            if not validation_results["is_valid"]:
                self.send_alerts(experiment.id, validation_results)

    def validate_experiment(self, experiment_id):
        """Validate single experiment"""
        validator = LoggingValidator()

        results = validator.validate_experiment_logs(
            experiment_id=experiment_id,
            time_window_hours=24
        )

        # Determine if experiment is valid for analysis
        is_valid = (
            results["completeness_rate"] >= 0.95
            and not results["sample_ratio_mismatch"]
            and results["has_anonymous_users"]
            and results["late_logging_rate"] < 0.10
        )

        return {
            "is_valid": is_valid,
            "validation_details": results,
            "timestamp": time.time()
        }
```

### 4. Intention-to-Treat Analysis

```python
def analyze_experiment_itt(experiment_id):
    """Intention-to-treat analysis (analyze all assigned users)"""

    # Get ALL users assigned to experiment (from assignment logs)
    assigned_users = get_assigned_users(experiment_id)

    # ❌ WRONG: Only analyze users who had impressions
    # engaged_users = get_users_with_impressions(experiment_id)

    # ✅ CORRECT: Analyze all assigned users
    results = {}
    for variant in ["control", "variant"]:
        variant_users = [u for u in assigned_users if u.variant == variant]

        # Count impressions (some users may have 0)
        impressions = count_impressions(variant_users)

        # Count clicks
        clicks = count_clicks(variant_users)

        # CTR = clicks / impressions (includes users with 0 impressions)
        ctr = clicks / impressions if impressions > 0 else 0

        results[variant] = {
            "total_users": len(variant_users),
            "impressions": impressions,
            "clicks": clicks,
            "ctr": ctr
        }

    return results
```

---

## Common Pitfalls

### 1. Async Logging Without Reliability Guarantees

❌ **Anti-pattern**: Fire-and-forget logging
```python
# Logs impression asynchronously, no guarantee it completes
async_log_impression(user_id, variant, items)
return response  # Response sent before log completes!
```

✅ **Fix**: Synchronous logging or reliable async (sendBeacon)
```python
# Log before responding (synchronous)
log_impression(user_id, variant, items)  # Blocks until logged
return response  # Guaranteed logged
```

### 2. Only Logging Conversions (Not All Steps)

❌ **Anti-pattern**: Only log final conversion
```python
# Only log purchases, not impressions or clicks
if user_purchased:
    log_event("purchase", user_id, variant)
# Can't compute conversion funnel!
```

✅ **Fix**: Log full funnel
```python
log_event("impression", user_id, variant)  # Step 1
log_event("click", user_id, variant)       # Step 2
log_event("add_to_cart", user_id, variant) # Step 3
log_event("purchase", user_id, variant)    # Step 4
# Can now analyze: impression → click → cart → purchase
```

### 3. Ignoring Sample Ratio Mismatch (SRM)

❌ **Anti-pattern**: Ignore logging bias
```python
# Assigned 50/50, but logged 60/40
# Ignore and analyze anyway (WRONG!)
```

✅ **Fix**: Investigate and fix root cause
```python
# Detect SRM
if abs(logged_ratio - expected_ratio) > 0.02:  # >2% difference
    # Don't analyze! Fix logging first.
    alert("SRM detected - logging is biased")
    # Common causes:
    # - One variant has higher error rate (users drop before logging)
    # - Client-side logging failure in one variant
    # - Assignment bug (hash collision)
```

### 4. Selection Bias from Filtering

❌ **Anti-pattern**: Filter to "engaged users"
```python
# Only analyze users who clicked at least once (WRONG!)
engaged_users = [u for u in users if u.num_clicks > 0]
# Biased sample (these are power users, not representative)
```

✅ **Fix**: Intention-to-treat (analyze all assigned users)
```python
# Analyze ALL assigned users (even those with 0 clicks)
all_assigned_users = get_assigned_users(experiment_id)
# This is the true population for the experiment
```

---

## Related Notes

1. [[a-b-testing-fundamentals|A/B Testing Fundamentals]] - Assignment mechanics that generate logs
2. [[assignment-consistency|Assignment Consistency]] - Ensures same user logged to same variant
3. [[statistical-pitfalls|Statistical Pitfalls]] - Selection bias in analysis
4. [[../02-data-layer/data-quality-validation|Data Quality Validation]] - Logging is data quality for experiments
5. [[../10-reliability/monitoring-alerting|Monitoring & Alerting]] - Automated logging validation

---

## Key Takeaways

1. **Log all events, not just successes**: Impressions + clicks (not just clicks) to compute CTR
2. **Server-side logging is more reliable**: Client-side logs lost 5-20% due to page unload, network failures
3. **Validate logging completeness**: >95% of served requests must be logged (detect missing data early)
4. **Sample Ratio Mismatch (SRM) indicates logging bias**: If assigned 50/50 but logged 60/40, logging is broken
5. **Avoid selection bias**: Log all users (anonymous + logged-in), not just power users
6. **Intention-to-treat analysis**: Analyze all assigned users, not just engaged users

**Staff principle**: Logging failures are the #1 cause of invalid experiment results. Incomplete logging (missing impressions), late logging (client-side failures), and selection bias (only logged-in users) create systematic errors that invalidate analysis. Proactive validation (completeness >95%, SRM detection, user coverage) catches failures before analysis. Server-side logging is more reliable than client-side.

**Principal principle**: At scale (>10 teams), centralized logging platform prevents systematic failures across organization. Platform cost ($800K/year) < per-team cost ($9M/year duplicate work). Automated validation catches 98% of logging issues before analysis, prevents $5M/year in bad experiment decisions. Key insight: Logging bugs are not random—every team makes same mistakes. Centralized platform with standardized SDK, auto-validation, and monitoring eliminates 90% of logging failures at organizational scale.

---

← [[../08-experimentation/README|Back to Experimentation]]
