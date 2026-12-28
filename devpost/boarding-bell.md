# Boarding Bell

Move campus shuttle departures around class dismissals. Compare every feasible timetable and see who still waits for a seat.

## Inspiration

A shuttle can have enough seats across the whole morning and still leave a line at one departure. A class dismissal makes the mismatch visible. Could moving two trips help without adding a vehicle?

## What it does

Boarding Bell replays a fictional morning in five-minute steps. Change the arrival pattern, seats or trip count. Inspect a departure, compare departure times, apply a different plan, and export the queue as a CSV. A small JSON file captures the plan for another run.

## How it was built

A first-in, first-out simulation tracks arrival groups, available seats and completed waits. A separate search tries all feasible timetables with the same number of trips and the same final departure. The first priority is getting riders aboard. The next two are reducing observed waiting and then reducing the maximum completed wait.

## Challenges

A shorter average can conceal an unfinished journey. A rider still in line at 9:50 has an unknown final wait. The simulator counts the time observed so far and shows the number left alongside the longest completed wait.

## Results

At class change, the example has 57 riders, 16 seats and four trips. Moving two departures reduces total waiting from 425 to 255 person-minutes, with a maximum of 15 minutes in both plans. During exam release, moving departures later gets 18 additional people aboard. The longest completed wait rises from 10 to 20 minutes. These are outcomes for fictional inputs.

## Validation and next steps

The solver agrees with an independent per-rider simulation on 126 seeded cases. A useful next step would be modeling vehicle return times and testing the effect of late arrivals.

## Built with

JavaScript modules, HTML, CSS, SVG, Node.js, Playwright and Motion Studio. The project began in the official Hack University starter fork.

## Contributions

Ayush Ojha commissioned Boarding Bell. OpenAI Codex conceived and implemented the project, tested it and prepared the materials. OpenAI ImageGen created the original campus illustration and OpenAI Sound generated the narration. All riders and service patterns are fictional.

[Repository](https://github.com/ayushozha/winter-boarding-bell) · [Simulator](https://winterlabs.srv1165436.hstgr.cloud/boarding-bell/) · [Film](https://winterlabs.srv1165436.hstgr.cloud/boarding-bell/watch.html)
