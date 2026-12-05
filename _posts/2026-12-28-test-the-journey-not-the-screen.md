---
layout: post
title: "Our \"working\" clinic software passed 0 of 9 end-to-end steps"
description: "Why one test that follows a single patient through every role found more bugs than every screen test we had."
date: 2026-12-28 09:00:00 +0530
author: Vaibhav D A
---

We have been building clinic software for small outpatient practices in India. It covers the front desk, the nurse, the doctor, the lab, the pharmacy and billing. After a few weeks, every screen looked good. Patients showed up on the dashboard. Lab reports arrived. The schedule filled up. Each screen had its own tests, and they passed.

Then we wrote one test that followed one brand-new, made-up patient through the whole clinic day. It failed at the first step, and at every step after.

**The one thing to take away:** test the journey, not the screen. Follow one record through every role and across a page reload. Screenshots and per-screen tests cannot tell you whether the screens are connected.

## The journey

Nine steps, one synthetic patient, each step done by the role that does it in a real clinic:

```
 1  Front desk registers the patient, marks them arrived, issues a token
 2  Nurse checks two identifiers, records vitals, sends them to the doctor
 3  Doctor sees them in the queue, writes a note and a prescription, orders a lab test, signs
 4  Lab enters a result, including a critical value -> alert -> the receiver reads it back
 5  "Reports arrived" shows this patient's name; their trend chart updates
 6  Pharmacy dispenses the prescription -> stock goes down
 7  Billing is done; a follow-up is booked on a day the clinic is open; a reminder is drafted
 8  The owner's dashboard numbers move to match all of the above
 9  The audit log has one row per action, and everything survives a reload
```

## The first run: 0 of 9

What we found:

- **Much of the "live" data was made up from the clock and a fixed seed.** It looked real. It was not connected to anything a person typed.
- **Nothing survived a reload.** State lived only in the browser tab. The nurse's browser and the doctor's browser were looking at two different clinics.
- **The home page crashed for any patient who was not in the demo set.** It would have crashed on the first real patient.
- **The follow-up was booked on a Sunday,** when the clinic is closed.

None of these showed up in screenshots. None showed up in the screen tests, because each screen test fed its screen the data it expected. Only a test that carries real data from one role to the next finds them.

## What a journey assertion looks like

The key is to check a step through a *different* role's view than the one that did it, and after a reload:

```ts
// step 6: the pharmacy dispenses; the stock must drop for everyone, not just on the pharmacy screen
const before = await stockOf("Metformin 500 mg", { as: "owner" });
await dispense(patient.visitId, { as: "pharmacy" });
await reloadAll();                                   // every role's browser reloads
const after = await stockOf("Metformin 500 mg", { as: "owner" });
expect(after).toBe(before - 60);                     // 1 tablet twice a day for 30 days
expect(await auditRows(patient.id)).toContainEqual(
  expect.objectContaining({ action: "dispense", role: "pharmacy" }));
```

Three habits made the test useful:

1. **A fresh patient every run.** Seeded demo patients hide the bugs that only a stranger triggers.
2. **Read through another role.** If the pharmacy writes it, the owner and the audit log must see it.
3. **Reload before you check.** If the answer only lives in memory, it is not stored.

## Turning 0 of 9 into a progress bar

Each failed step became a ticket. We ordered them patient safety first: the critical lab value and the prescription before the owner's dashboard. The biggest single fix was giving the clinic a real local database that every role reads and writes, with an audit log that records each action. After every fix we ran the whole journey again.

The pass count climbed one step at a time. That is a progress number you can trust, because it counts things that work end to end rather than screens that look finished.

## If you build anything with several roles

The same failure shows up in any product where different people touch the same record: a loan file passing from sales to credit to operations, a support ticket passing between tiers, an order passing from shop to warehouse. Write one journey test early. Run it after every change. Expect the first run to be humbling.
