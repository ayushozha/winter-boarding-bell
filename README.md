# Boarding Bell

A campus shuttle simulator for the [December 2026 305 CodeFest](https://305codefestdec2026.devpost.com/), virtual Session B. This repository is a fork of the official starter.

What changes when the same four departures follow class dismissals? In the included fictional example, 57 students board either way. Moving two departures reduces the sum of observed wait from 425 to 255 person-minutes. The individual maximum remains 15 minutes. These are simulation outcomes for one set of inputs.

## Model

The fictional stop receives eleven groups at five-minute intervals from 9:00 to 9:50. Arrivals precede departures in a shared slot. Riders board in arrival order. Each departure uses a separate, available vehicle. The last departure is fixed at 9:50. Students who are still waiting accrue time through that cutoff. Their unknown later wait is excluded.

The model searches every legal set of departure times on the five-minute grid. It minimizes the number left at 9:50, then total observed person-minutes, then the longest completed wait. Ties go to the lexicographically earliest timetable. Four departures give 84 feasible schedules. A person-minute means one person waiting for one minute.

## Development

[Model and tests](projects/boarding-bell/) · [Reproduce the comparison](prototype/)

The data are fictional. No student records, university branding, transit feeds or prediction service are involved. This teaching exercise omits vehicle repositioning, boarding times, accessibility needs, driver limits and travel after boarding. A real service decision would require local data and operational review.

Ayush Ojha commissioned the project. OpenAI Codex conceived the simulator, implemented and tested the queue and prepared the entry materials. The 305 CodeFest starter supplied the repository structure.
