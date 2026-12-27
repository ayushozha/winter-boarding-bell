# Reproduce the queue model

Use a recent Node.js release. From the root of this fork, run the following.

```sh
node --test projects/boarding-bell/model.test.mjs
```

The tests include an independent per-rider reference simulation. It enumerates timetables by bit masks and checks 126 seeded inputs against the optimized plan, alongside focused examples, time accounting and invalid records.

All example counts are invented. No service, configuration key or external data is required.
