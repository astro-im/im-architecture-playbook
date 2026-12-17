# One target schema, two paths to get there

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![One target schema, two paths to get there](./assets/cover-16x9.jpg)

A fresh customer installation has a status column. An existing customer running the same application release gets a missing-column error. The developer added status to the table definition in the installation script. The older customer already has that table and all the records accumulated under its previous definition.

## Describe both starting states

The PostgreSQL project convention separates the current initialization scripts from incremental migrations maintained by module. Initialization describes what an empty database should become. A migration describes what must happen to records and structures that already exist in a supported release. Shipping both lets a new customer start at the current schema while existing customers keep their history.

Consider adding a required status. The agreed default for newly inserted records might be a poor description of a record created years ago. Decide with the owner of that field what the missing historical value means. The migration can then create the column, backfill the intended values and apply its constraint after checking the populated rows. A clean install does not have that population step.

![A fresh installation and an incremental migration converging on a common target schema](./assets/diagram-1.png)

## Give both databases the same request

Build one test database from the current installation scripts. Build another from a supported old baseline and seed it with synthetic historical records, including a missing value and a record that used the previous default. Run the applicable incremental scripts. Compare column types, defaults, constraints and indexes across the two outcomes. Matching table names would miss a difference that shows up on the next insert.

Read back the seeded rows and check their intended meaning and count. Then use the same application operation on both databases to insert a new row without specifying status. Compare the saved values, or the errors if the contract requires one. This pairs structural inspection with a behavior a customer would actually observe.

## Interrupt the upgrade between steps

In a disposable copy, stop at a known boundary after the column exists and before the backfill finishes. Record which steps committed and which rows still need work. Can the release procedure recognize that state, continue safely or recover from a verified backup? A blind rerun could repeat work or fail immediately because the column already exists.

Keep the starting version, migration version, validation results and compatible application versions together in the handover. Restoring a previous program package leaves the database at its current state. If the older program can still read and write it, demonstrate that with the upgraded fixture. If it cannot, the incident requires a database recovery decision as well.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
