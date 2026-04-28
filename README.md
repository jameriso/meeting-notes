# Meeting Notes
Notes and action items from team meetings

### DATE
2026-04-24

### Attendees
* Product Manager: Nese Karabocek
* Engineering Lead: Diego Paramo
* QA Lead: Beatriz Khal
* Customer Success: Greg Hardy

### Topics

* Performance improvements update
* Customer feedback review
* Upcoming release readiness

### Notes

* API response times improved by ~35%
* Customers reported fewer timeouts but still occasional delays
* QA completed regression testing for critical flows

### Decisions

* Proceed with phased release next week
* Continue monitoring performance post-release

### Action Items

* [ ] Finalize release checklist — QA — 2026-04-26
* [ ] Prepare customer communication — Customer Success — 2026-04-27
* [ ] Set up post-release monitoring dashboard — DevOps — 2026-04-28

### DATE
2026-04-17

### Attendees

* Product Manager: Nese Karabocek
* Engineering Team
* DevOps
* QA

### Topics

* Incident review (API slowdown)
* Infrastructure scaling
* Sprint progress

### Notes

* Root cause identified: database query inefficiencies
* Temporary fix deployed, monitoring ongoing
* DevOps proposed autoscaling adjustments

### Decisions

* Move forward with database optimization plan
* Implement autoscaling changes in staging first

### Action Items

* [ ] Optimize database queries — Engineering — 2026-04-22
* [ ] Configure autoscaling in staging — DevOps — 2026-04-20
* [ ] Monitor system metrics daily — Operations — Ongoing

### DATE
2026-04-10

### Attendees

* Product Manager: Nese Karabocek
* Engineering Lead: Diego Paramo
* QA Lead: Beatriz Khal
* Operations: Pedro Pasco

### Topics

* Q2 roadmap review
* Current system performance issues
* Release planning

### Notes

* Q2 roadmap approved with focus on stability improvements
* Increased API latency reported in EU region
* QA raised concerns about regression coverage

### Decisions

* Prioritize performance optimization over new feature development
* Delay minor feature release by 2 weeks

### Action Items

* [ ] Investigate API latency — Engineering — 2026-04-12
* [ ] Expand regression test suite — QA — 2026-04-18
* [ ] Update roadmap documentation — Product — 2026-04-11
