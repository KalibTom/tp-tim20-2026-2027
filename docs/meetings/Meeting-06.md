---
title: Meeting 06 - Semester Wrap-up & Holiday Plan
sidebar_position: 6
description: Last meeting of the semester - machine registration and handshake, pipeline validation, JSON import in the pipeline builder, semester evaluation, and the plan for the holidays
---

# Meeting 06: Semester Wrap-up & Holiday Plan

## Meeting Information

| Detail           | Value                          |
|------------------|--------------------------------|
| **Date**         | December 15, 2026              |
| **Time**         | 12:00                          |
| **Location**     | FIIT STU / Online              |
| **Meeting Type** | Regular Meeting                |
| **Team Leader**  | Michal Kačinec                 |
| **Note Taker**   | Tomáš Miklovič                 |

## Attendance

| Team Member           | Present |
|-----------------------|---------|
| Michal Kačinec        | ✅      |
| Adam Kubaliak         | ✅      |
| Jakub Fridrich        | ✅      |
| Tomáš Miklovič        | ✅      |
| Adrián Barňák         | ✅      |
| Patrícia Kovalčíková  | ✅      |
| Timotej Jakubov       | ✅      |

**Attendance:** 7/7 present (some members joined online)

## Meeting Agenda

- **Goals of the Meeting** - Agree on the work for the holidays and the beginning of the year.
- **First Semester Evaluation** - Team website, meeting notes, and the semester report.
- **Sprint Review** - Pipeline builder backend and the dataset editing issue from the last meeting.
- **Machine Registration & Handshake** - Access keys, per-machine Kafka topics, and machine verification.
- **Pipeline Validation** - Backend validation of the pipeline topology and logic.
- **Dynamic Tool Parameters** - How tool arguments will be loaded and offered in the builder.
- **Pipeline JSON Import** - Loading a pipeline from a JSON file into the builder.
- **Work Distribution & Next Steps** - Tasks for the next month and fair distribution of work.

## Meeting Notes

### Goals of the Meeting

This was the last meeting of the semester. The first meeting in January will probably take place only around **mid-January**, so there will be about a month without meetings. The goal was to agree on what each member will work on during the holidays and at the beginning of the year, so that the work does not stop.

### First Semester Evaluation

The supervisors explained what is needed for the first semester evaluation:

- **Team website:** a simple website on the assigned domain is enough, but it must contain **all meeting notes**. The notes should also include a retrospective - what was done, what was not, and what still needs to be finished.
- **Semester report:** a document summarising the whole first semester:
    - for **each member**, what they worked on and all the tasks they did this semester,
    - an **overall evaluation** of the semester,
    - what the team plans to finish in the **second semester**.
- The link has to be sent to the supervisors and also shared with the course teachers. Part of the grade depends on how well the team was organised (meeting notes, reports, etc.).
- The exact deadline is not known yet; an e-mail with the details (e.g. whether to upload it to Drive) should arrive. The team should **not leave it to the last minute** and should start preparing the materials now.

:::warning Individual Evaluation
The team is evaluated **individually** - every member gets points in proportion to how much they contributed. The supervisors noted that so far **three people do most of the work** while the other four do much less. A teacher who does not know the team will look only at the task list, so members with few tasks can lose points.
:::

### Sprint Review

At the last meeting, the team agreed to connect the pipeline builder frontend to a **backend**, so that pipelines can actually be saved and edited, not only shown on a mocked frontend. The supervisors also asked about the dataset editing feature that was marked as done but did not appear in the demo of the merged branch.

- Some members were still working on their own branches and had not pulled the latest merged team branch, so it was not possible to confirm that the merged project still works as a whole.
- The supervisors asked how **save** and **publish** of a pipeline work - whether there are separate tables or the versions are kept in one table. This was not answered in detail during the meeting.

### Machine Registration & Handshake (T03.2)

The machine registration backend was demonstrated:

- In the organisation settings there is a new **Machines** section where a new machine can be registered (any name).
- After registration, GenBoard shows the **access key** together with the environment variables needed for GenFlow. The dialog cannot be closed by accident while the key is shown; the key can be copied.
- Once the dialog is closed, the key cannot be shown again - only a **hash of the key** is stored.
- A machine's key can be **refreshed** (a new key is generated) or **revoked**.
- A **dedicated Kafka topic** is created for each machine. The machine connects to its own topic with the key and sends **heartbeats** there.
- Newly registered machines are in a **pending** status until they connect for the first time.
- Editing and deleting machines is not possible yet and will be added later.

**Open problem - machine verification:** at the moment, anyone with a valid key can communicate with GenBoard from anywhere; it is not verified that the messages really come from that machine. Proposed solution:

1. GenFlow gets a new subcommand (e.g. `genflow link` or `genflow test`) that is run with the key.
2. During the first link, the machine sends identifying metadata (e.g. its MAC address or other machine information).
3. The same metadata is sent again when creating a new run, so GenBoard can check that it is still the same machine.

A MAC address may not be ideal (it changes when a different network interface is used), so the exact metadata is still to be decided. The supervisors offered to implement the GenFlow side of this validation.

**Machine type:** a machine type should be added when registering a machine, because e.g. a Slurm cluster will be accessed through a single (master) node. Initial types:

| Machine type |
| :----------- |
| Physical machine |
| Kubernetes cluster |
| Docker Swarm |
| Slurm |

### Pipeline Validation (T04.3)

- The tool catalogue tables in the backend were filled with tool data (configurations from the GenFlow repository), and the validation checks were added.
- Validation runs on the **backend before a pipeline is published**. The frontend also shows warnings, e.g. about a wrong topology, before the pipeline is sent.
- There are two types of errors. One of them checks **inputs and outputs** of the stages against the records in the catalogue tables.
- It is not certain that the catalogue was filled correctly, so some errors may currently look illogical. The supervisors will look at the data and give feedback.
- **Feedback:** show the errors in **separate pop-ups / messages**, so that they are easier to read.
- In the previous task, the parsing of the Conda environment (JSON/YAML) so that it is displayed correctly in the table was fixed.

### Dynamic Tool Parameters

- Every tool has a set of common parameters and its own tool-specific arguments. When adding a tool, only the arguments that are valid for that tool should be offered.
- The supervisors are working on a tool that **automatically scrapes tool arguments** into a standardised **JSON** format. They will send the format, so that GenBoard can parse it and get the list of all available arguments for a tool.
- In the future, a **super admin** could upload a new tool through this JSON, but this is not a high priority now.
- Proposed UI: a **"+" button** → a **dropdown** with the arguments supported by the tool → a field to select or type the value.
- A first version with the option to add arguments was tried and will be shown when it is finished.

### Pipeline JSON Import

- The pipeline builder can now **load a pipeline from a JSON file** ("Load JSON"). The stages from the JSON are displayed in the editor immediately, together with the JSON itself.
- An invalid JSON (broken format) causes the import to fail.
- The supervisors tested a **cycle** (adding BWA-MEM as a dependency of fastp, while fastp is a dependency of BWA-MEM). The import did not work as expected in this case.
- **Requested behaviour:**
    - if the JSON is **logically wrong** (e.g. wrong topology, cycle), the pipeline should still be loaded into the editor and the **validation errors/warnings** should be shown, so the user can fix it in the editor,
    - if the JSON is **not valid** (broken format or a missing key value), the import should be refused.
- Smaller frontend change: a text field was stretched to the full row width.

### Work Distribution & Next Steps

- The supervisors will not assign the tasks for the next month in the meeting. Instead, the team should agree on them, send them to the **project manager**, and the project manager will send the supervisors a **list of tasks each member takes**, by **Friday (December 18, 2026)**.
- The team should also **update the task board** and check what should still be finished by the end of this week.
- Based on this, the supervisors will prepare a **work package for the next month** - not too large, since the exam period is coming.
- Members should look at the upcoming tasks and say which ones they would like to work on; the supervisors will try to take it into account.
- **Split the work more fairly:** large tasks should be divided and given to other members. If someone does not have enough work, they should tell the supervisors so the scope can be increased, or take over part of the work from busier colleagues.

## Action Items

| Task | Assignee |
| :--- | :--- |
| Send the list of tasks each member takes for the next month to the supervisors (by December 18). | Michal Kačinec / All team members |
| Update the task board and finish the tasks planned for this week. | All team members |
| Prepare the team website with all meeting notes, including retrospectives. | Tomáš Miklovič |
| Prepare the first semester report (tasks per member, overall evaluation, plan for the second semester). | All team members |
| Add editing and deleting of registered machines. | Adam Kubaliak |
| Add a machine type (physical machine, Kubernetes, Docker Swarm, Slurm) to machine registration. | Adam Kubaliak |
| Design the machine verification (identifying metadata sent on link and on new runs). | Adam Kubaliak / Supervisors |
| Implement the `genflow link` / test subcommand on the GenFlow side. | Supervisors |
| Review the tool catalogue data used by the validation and give feedback. | Supervisors |
| Show validation errors in separate pop-ups / messages. | Pipeline validation developer |
| Send the JSON format of the scraped tool arguments. | Supervisors |
| Implement dynamic tool parameters ("+" button, dropdown, value field). | Pipeline builder developers |
| Load logically invalid pipelines from JSON with validation warnings; refuse only invalid JSON. | Pipeline builder developers |
| Finish the pipeline builder backend (save, publish, versions) and pull/test the merged team branch. | Pipeline builder developers |

## Next Steps

1. **Next Meeting:** around mid-January 2027 (date to be confirmed).
2. By **Friday, December 18, 2026**, send the list of tasks for the next month and update the task board.
3. Prepare the team website with all meeting notes and the first semester report.
4. Distribute the work more evenly so that every member has their own tasks.
5. Continue the pipeline builder backend, machine verification, and dynamic tool parameters during the holidays, taking the exam period into account.
