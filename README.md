# Carbon Footprint Management for Sustainability

Professional WSQ courseware for identifying carbon-emission hotspots, prioritising reduction initiatives and building an implementable carbon-footprint reduction plan.

| Course detail | Information |
|---|---|
| Course code | `TGS-2023021099` |
| Programme | WSQ |
| Duration | 2 days / 16 hours, including 2 hours of assessment |
| Skills Framework | Carbon Footprint Management — `PRE-ENV-4001-1.1` |
| Registration | [View course details and register](https://www.tertiarycourses.com.sg/wsq-carbon-footprint-management-for-sustainability.html) |
| Funding | Up to 70% WSQ course-fee funding for eligible learners and employers. Eligibility and terms apply; see the course page. |
| Courseware version | v7 |

![Carbon Footprint Management for Sustainability courseware](screenshot.png)

## About the course

Learners analyse where an organisation's emissions really come from, using recognised standards, boundaries and reliable activity data; compare and prioritise reduction options with projections, feasibility, cost-benefit and decision tools; and turn the result into a governed reduction plan with targets, monitoring and continual improvement. Each activity uses a realistic Singapore use case.

## Learning outcomes

1. Analyse carbon emission hotspots using recognised standards, boundaries and reliable activity data.
2. Prioritise carbon-footprint reduction initiatives using projections, feasibility, cost-benefit and decision tools.
3. Develop an implementable carbon-footprint reduction plan with governance, targets, monitoring and continual improvement.

## Topics covered

1. Identifying and Analysing Carbon Footprint Hot Spots
2. Prioritising Carbon Footprint Reduction Initiatives
3. Implementing a Carbon Footprint Reduction Plan

## Activities

Each activity folder holds the scenario, questions, procedure and CSV data.

1. [Map a Multi-Site Corporate Inventory](activities/activity-01-boundary-and-scope-mapping/)
2. [Use the SG Carbon Calculator as an Engagement Tool](activities/activity-02-personal-screening-with-sg-carbon-calculator/)
3. [Find Hotspots in a Farm-to-Table Value Chain](activities/activity-03-farm-to-table-hotspot-analysis/)
4. [Model a Singapore Fleet Transition](activities/activity-04-logistics-emissions-scenario-model/)
5. [Screen a Smart-Factory Carbon Initiative](activities/activity-05-smart-factory-feasibility-screen/)
6. [Prioritise a Reduction Portfolio with MACC and MCDA](activities/activity-06-macc-and-mcda-portfolio/)
7. [Prepare a Singapore MR and Carbon-Tax Readiness Plan](activities/activity-07-singapore-carbon-tax-and-mr-readiness/)
8. [Design an Employee UN ActNow Programme](activities/activity-08-employee-actnow-programme/)
9. [Build the Board-Ready Carbon Reduction Plan](activities/activity-09-capstone-reduction-plan/)

## Public package contents

- [Trainer slide deck (PPTX)](courseware/Carbon-Footprint-Management-for-Sustainability-v7.pptx) and [slide PDF](courseware/Carbon-Footprint-Management-for-Sustainability-v7.pdf)
- [Learner Guide (DOCX)](courseware/LG-Carbon-Footprint-Management-for-Sustainability-v7.docx) and [Learner Guide (PDF)](courseware/LG-Carbon-Footprint-Management-for-Sustainability-v7.pdf)
- [Lesson Plan (DOCX)](courseware/LP-Carbon-Footprint-Management-for-Sustainability-v7.docx) and [Lesson Plan (PDF)](courseware/LP-Carbon-Footprint-Management-for-Sustainability-v7.pdf)
- [Activities](activities/) and the [source register](SOURCES.md)

## Repository structure

```text
build/             Single-source models and generators
courseware/        PPTX, PDF, Learner Guide and Lesson Plan
activities/        One self-contained folder per activity
SOURCES.md         Evidence register and source-use rules
```

## Distribution boundary

This repository publishes the learner-facing courseware only. The assessment (Written Assessment and Case Study question papers and answer keys, in `assessment/`), source references (`reference/`), and the Facilitator Guide and Assessment Plan are trainer-only and are never pushed to GitHub. Learners download the course material from the LMS at https://lms-tms.tertiaryinfotech.com.

## Build

```bash
python3 build/build_slides.py
python3 build/build_activities.py
python3 build/build_documents.py
python3 build/build_assessment.py
```

Regulatory rates, thresholds, emission factors and formal standards must be verified against current primary sources before external reporting or implementation.

## Provider

Developed and delivered by [Tertiary Infotech Academy Pte Ltd](https://www.tertiarycourses.com.sg/) (UEN 201200696W).
