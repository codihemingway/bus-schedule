---
name: Custom issue template
about: Our 2026 Bus Schedule is massive and manually maintained. Automate the entire
  bus schedule population using Claude to.
title: ''
labels: ''
assignees: ''

---

Bus Schedule Automation Hackathon Pitch

The Problem

Our 2026 Bus Schedule is massive and manually maintained. Every year, the team needs to:





Calculate deadline dates working backward from in-home dates using different SLAs for each work type



Track multiple teams (Enrollment Marketing, GROMO, PALM, etc) with different timelines



Account for holiday adjustments and office closures



Manually populate dates for the following year

Current state: Manual date calculations lead to errors, take significant time, and don't dynamically update when capacity constraints emerge.

The Solution

Automate the entire bus schedule population using Claude to:





Auto-generate dates based on pre-defined SLAs for each deployment type



Maintain all existing tabs and structure from the current bus schedule



Integrate with GROMO capacity tracking to flag over-capacity weeks





Pending DSM/Chan methodology 



Automatically extend 12 months forward on a rolling basis



Apply holiday/shutdown adjustments dynamically



How Claude Will Build This

Phase 1: SLA Rule Engine

Claude will extract and codify all existing SLAs from the current bus schedule:

Email Deployments (Standard)





Email List Deadline: 3 calendar days before send



Final Client Updates: 4 days before trigger



"Automation Approved": 3 calendar days before send

Direct Mail - PFL





Mailer List Deadline: 31 calendar days before in-home



"Approved for Automation": 27 calendar days before in-home



Mailer Order Placed: 24 days before Thursday in-home

Direct Mail - SG360





Mailer List Deadline: 31 calendar days before in-home



Trigger Date: 28 days before in-home week



"Approved for Automation": 13 days before trigger

ESI Deployments





Email Only: 3 days before send



DM Only/Multichannel: 49 calendar days before in-home

Custom Deployments





Email Only: 28 days before send



DM Only: 42 days before in-home



Multichannel: 42 days before in-home

Phase 2: Smart Holiday-Aware Date Calculation

Claude will automatically account for holidays when calculating SLAs:

Business Day Calculations





When counting "X days before send," Claude skips weekends and holidays



SLAs are always in business days, not calendar days



Dates auto-adjust forward when they land on non-working days

Holiday Calendar Integration





MLK Day (3rd Monday in January)



Presidents Day (3rd Monday in February)



Memorial Day (last Monday in May)



July 4th (Independence Day)



Labor Day (1st Monday in September)



Thanksgiving (4th Thursday in November)



Valentine's Day, St. Patrick's Day, April Fools Day (no email DNS)

Hinge Health Shutdowns





December holiday closure (typically 12/24 - 1/2)



Special workback schedules for campaigns spanning shutdown periods



Automatic deadline pushing when team is OOO

Example: If a 3-day email SLA lands on MLK Day (Monday, 1/20), Claude automatically pushes the deadline to Friday, 1/17 to ensure the team has working days to complete tasks.

Phase 3: GROMO Capacity Integration

Claude will:





Read the GROMO Quarterly Planning sheet



Count requests by in-home week



Flag weeks in RED when total requests exceed GROMO capacity threshold



Display capacity alerts directly on the bus schedule

Phase 4: Multi-Tab Structure Maintenance

The automation will preserve all existing tabs:





Standard Deployments (Baseline, Aetna, ESI)



Acquisition - Experiments (longitudinal, multi-touchpoint)



GROMO Custom Workback Schedule



Automation/Logic Setup (Campaign Template Type updates)



2025 Bus Schedule (for historical reference)



Technical Approach

Input Sources





Current Bus Schedule structure (Google Sheets)



SLA Rules (extracted from existing columns)



GROMO Capacity Tracker (Google Sheets)



Holiday Calendar (HH shutdowns, federal holidays)

Output





Auto-populated bus schedule extending 8 months forward



Color-coded capacity warnings (red = over capacity)



Automated weekly refresh to roll forward new weeks



Change log tracking any manual overrides

Claude's Role





Parse existing SLA patterns from the bus schedule columns



Generate formulas that calculate backward from in-home dates



Create conditional formatting rules for capacity warnings



Write Apps Script automation to refresh weekly



Build validation checks to ensure date logic accuracy



Expected Outcomes

Time Savings





Eliminate 30-40 hours of manual date entry and verification each year



Reduce scheduling errors by 95%



Enable instant "what-if" scenarios for date changes

Improved Visibility





Real-time capacity alerts prevent GROMO bottlenecks



12-month forward planning always up-to-date



Holiday impacts automatically calculated

Scalability





Easy to add new SLAs as business needs evolve



Supports new deployment types without manual rework



Audit trail for all automated date changes

Stakeholder Benefits





Client Success: Clear visibility to list deadlines



Enrollment Marketing: Accurate approval timelines



GROMO: Capacity planning built into the schedule



Leadership: Better forecasting and resource allocation



Success Metrics

✅ 100% of dates auto-populated for 8 months forward
✅ Zero date calculation errors vs. manual process
✅ Red flags appear automatically when GROMO is over-capacity
✅ Weekly refresh runs without intervention
✅ All existing tabs and structure preserved



Why This Matters

The bus schedule is the operational heartbeat of Growth Marketing. Every campaign deadline, every stakeholder handoff, and every capacity decision flows from this schedule. By automating it, we:





Free up the team to focus on strategy, not spreadsheet maintenance



Prevent costly errors from missed deadlines



Scale our operations without scaling headcount



Create a single source of truth for all deployment planning

Let's build the future of Growth Marketing operations—starting with the bus schedule.



Sources





2026 Bus Schedule



GROMO's Quarterly Planning
