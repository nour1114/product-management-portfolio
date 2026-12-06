# Tadreeb: Repeat-Booking Decline Analysis

**Case type:** Product analytics and root-cause investigation  
**Primary artifact:** [Tadreeb Problem Brief](Tadreeb_Problem_Brief.pdf)

## 1. Executive overview

This case investigates a reported decline in repeat booking and considers whether changes in product performance may be contributing factors. The analysis uses business and operational indicators to develop hypotheses for further investigation.

## 2. Problem statement

Repeat booking reportedly declined from **65% in November 2025 to 43% in March 2026**, a decrease of **22 percentage points**. During a similar period, the brief describes worsening technical indicators, including higher latency and more freeze/crash errors.

The key question is whether technical friction is associated with the retention decline, and what evidence is needed to establish the underlying causes.

## 3. Signals considered

The supplied brief reports:

- Repeat booking: 65% (Nov 2025) to 43% (Mar 2026)
- Latency: 120 ms (Dec) to 465 ms (Mar)
- Freeze/crash errors: 0.5% (Dec) to 6.7% (Mar)
- Average session duration: 59m 02s (Dec) to 44m 30s (Mar)
- A WebRTC wrapper release (v4.0) in January 2026

These are figures reported in the case materials, not independently reproduced measurements.

## 4. Working hypotheses

1. Increased latency and session instability may be reducing the quality of the user experience.
2. Shorter sessions may indicate disrupted or less valuable sessions, but need segmentation and qualitative context.
3. The January release is a potential investigation point, not proof of causation.
4. Other factors, such as tutor availability, pricing, payment friction, seasonality, or acquisition mix, may also affect repeat booking.

## 5. Recommended investigation

- Build a cohort view comparing users before and after the release.
- Segment retention by device, network quality, tutor, geography, and acquisition channel.
- Compare affected and unaffected sessions.
- Review support-ticket themes and timestamps alongside telemetry.
- Run controlled performance fixes and monitor repeat booking and session-quality metrics.
- Interview churned and retained users to identify non-technical causes.

## 6. Suggested metrics

- Repeat booking by cohort
- Session connection success and completion
- P50/P95 latency
- Freeze/crash rate per session
- Payment failure rate
- Tutor cancellation rate
- Support contacts per 100 sessions

## 7. Deliverable

- [Tadreeb Problem Brief](Tadreeb_Problem_Brief.pdf)

## 8. Limitations

Correlation does not establish causation. The reported figures and the estimated financial exposure in the brief should be treated as case inputs until the underlying datasets, definitions, and calculations are independently checked. The analysis is a set of investigation hypotheses, not a confirmed root-cause finding.