# Brazos Family Health Clinics: Project Governance & PMIS Platform

An end-to-end Project Management Information System (PMIS) built on **Microsoft Power Platform** (Dataverse, model-driven Power Apps, Power Automate, AI Builder, and Copilot Studio) to govern a $625,000 healthcare portal rollout across five primary care clinics.

## Business Problem
Brazos Family Health Clinics serves roughly 40,000 active patients across five locations. Because patients could only book appointments by phone, morning call queues regularly exceeded 10 minutes, and about 1 in 5 callers hung up before reaching the front desk. 

Delivering a HIPAA-compliant Patient Scheduling Portal within an eight-month timeline required strict coordination across scope, schedule, quality, staffing, and compliance. Relying on disconnected spreadsheets risked scope creep, double-booked staff, and missed regulatory sign-offs.

## Solution Architecture
We designed a relational **Dataverse** data model paired with custom **Power Apps** forms, **Power Automate** workflows, and specialized **AI agents** across eight core governance modules:

1. **Project Charter:** State-machine approval flow (`Draft` to `Approved`) with automated version tracking and few-shot JSON drafting.
2. **Scope & Change Control:** Business rules requiring deliverable exclusions on save, paired with Copilot agents that quote exact user inputs to prevent missing requirements from slipping through.
3. **WBS & Dictionary:** Automated decomposition of 37 work packages and 380 dictionary fields traced directly to approved charter milestones and roles.
4. **Schedule & Critical Path:** 170-working-day master schedule benchmarked against an automated scheduling flow to separate AI task estimation from deterministic critical-path math.
5. **Quality Management:** Deliverable-linked quality thresholds (including 10-second EHR sync and zero duplicate bookings across 5,000 concurrent requests) with automated role coverage audits.
6. **Resource & Capacity Planning:** Skill matching across 50 candidate profiles, pre-task training schedules, and flow-level capacity math that automatically caps overlapping tasks at 40 hours per week.
7. **RACI Accountability:** Database-level unique alternate keys (`Accountable_Lock_Key`) that block duplicate sign-off owners on any work package.
8. **Consolidated Risk Register:** Formula-driven risk scoring, on-demand risk brainstorming, and a scheduled Monday morning monitoring flow that tracks score trends.

## Key Design Takeaways
* **Deterministic Rules First, AI Second:** Dataverse business rules, currency fields, and unique keys enforce hard boundaries every single time, while AI agents handle drafting, gap detection, and risk spotting.
* **Evidence-Based Prompting:** Requiring AI agents to quote exact input text (or flag `MISSING`) stopped models from guessing or inventing plausible-sounding project details.
* **Human-in-the-Loop Governance:** Every AI output stays in `Draft` or `Pending Approval` until a human reviewer verifies the logic and commits it to the project baseline.

## System Visuals
![Scope Completeness Gate](images/scope_completeness_gate.png)
![WBS Generation Flow](images/wbs_generation_flow.png)
![Master Gantt Chart](images/project_gantt_chart.png)
![Live Weekly Capacity Check](images/hr_capacity_dashboard.png)

## Repository Contents
* `Brazos_Clinic_PMIS_Portfolio.pdf`: Full technical documentation covering Dataverse table designs, Power Apps validation rules, Power Automate flow diagrams, JSON schemas, and system benchmarks.
* `images/`: High-resolution screenshots of the Power Apps interfaces, Power Automate flows, and project schedule.

## Project Team
Developed by **Ally Herleth, Adriana Guerrero, Arielle Shaver, and Tammy Marley**.
