# Smart Deadline Planner

A context-aware academic deadline planner that helps students understand
**what is due, when to start, and which deadlines need attention
first**.

> **Course project · Air University · Data Structures**
>
> This README describes the project defined in the Product Requirements
> Document (PRD). Features and integrations are proposed project
> functionality; update the implementation status as development
> progresses.

## Overview

Google Classroom provides due dates, but a generic reminder does not
explain how important a task is, how much preparation it may require, or
whether several deadlines are approaching together.

**Smart Deadline Planner** is planned as a Windows laptop application
that fetches coursework from Google Classroom, enriches tasks with
summaries and effort estimates, processes them through a C++ planning
engine, and publishes intelligently timed events to Google Calendar.
Since Google Calendar syncs with a phone, the reminders can also reach
the student's mobile device.

The goal is not to replace Google Classroom or Google Calendar. It is to
add an intelligent planning and alert layer between them.

## Key Features

-   **Google Classroom integration** --- fetch courses, assignments,
    quizzes, and project deadlines.
-   **Task classification** --- identify task types using title
    keywords.
-   **Custom reminders** --- apply different alert timings based on task
    type and importance.
-   **AI-assisted task insights** --- generate a short task summary and
    estimated preparation time.
-   **Deadline conflict detection** --- identify periods when multiple
    deadlines overlap.
-   **Dependency planning** --- represent tasks that depend on other
    tasks and calculate a sensible work order.
-   **Google Calendar publishing** --- create or update events with
    custom reminders while avoiding duplicates.
-   **Scheduled execution** --- optionally run automatically through
    Windows Task Scheduler.
-   **Android-ready architecture** --- keep the C++ planning engine
    independent of the laptop-specific layers.

## How It Works

The application is designed around a pipeline in which Python handles
external services and C++ performs the core planning and data-structure
operations.

``` text
Google Classroom
       |
       v
 Python Fetcher
       |
       v
 Task Data (JSON)
       |
       v
 Python Enrichment -----> LLM summary + effort estimate
       |                            |
       +----------------------------+
                    |
                    v
             C++ Core Engine
       - Classify tasks
       - Calculate alert times
       - Detect deadline conflicts
       - Process dependencies
       - Prioritize upcoming alerts
                    |
                    v
             Calendar Data (JSON)
                    |
                    v
          Python Calendar Publisher
                    |
                    v
             Google Calendar
                    |
                    v
          Phone calendar notifications
```

### Per-run workflow

1.  **Check connectivity** --- if the laptop is offline, log the issue
    and exit safely.
2.  **Fetch coursework** --- retrieve courses and coursework from the
    Google Classroom API using the saved OAuth token.
3.  **Enrich tasks** --- summarize new tasks and estimate effort; reuse
    cached summaries for previously processed tasks.
4.  **Process tasks** --- pass task data to the C++ engine for
    classification, scheduling, conflict detection, and dependency
    handling.
5.  **Publish events** --- create or update Google Calendar events with
    calculated reminders, avoiding duplicates.
6.  **Log the run** --- record a short report and any errors.

## Alert Rules

The initial alert profiles proposed in the PRD are:

  -----------------------------------------------------------------------
  Task type               Default alert           Additional logic
  ----------------------- ----------------------- -----------------------
  Assignment              4 hours before          Escalate when it
                                                  overlaps with other
                                                  deadlines.

  Quiz                    12 hours before         For a morning quiz,
                                                  send the alert the
                                                  previous night while
                                                  avoiding sleeping
                                                  hours.

  Project                 16 hours before, plus   Use the effort estimate
                          an early warning        and dependency graph to
                          (e.g. 3 days)           calculate a start-by
                                                  date.

  High-weight / important Earlier and additional  Prioritize using
  task                    alerts                  urgency, effort, and
                                                  grade weight.
  -----------------------------------------------------------------------

The proposed priority score is:

``` text
Priority Score = Urgency × Effort × Grade Weight
```

Actual alert profiles and run times are intended to be configurable
through `config.json`.

## Data Structures

A central requirement of this course project is to implement and
meaningfully use data structures in **C++**.

  -----------------------------------------------------------------------
  Data structure          Type                    Planned responsibility
  ----------------------- ----------------------- -----------------------
  Queue                   Linear                  Hold processed events
                                                  waiting to be published
                                                  to Google Calendar.

  Trie                    Non-linear              Classify tasks using
                                                  title keywords such as
                                                  `quiz`, `midterm`,
                                                  `lab`, and `project`;
                                                  support
                                                  search/autocomplete.

  Hash Table              Non-linear              Map task types to alert
                                                  profiles, look up task
                                                  IDs, prevent
                                                  duplicates, and cache
                                                  LLM summaries.

  Min-Heap (Priority      Non-linear              Return the next alert
  Queue)                                          with the earliest
                                                  scheduled fire time and
                                                  support deadline
                                                  updates.

  Interval Tree           Non-linear              Detect overlapping
                                                  deadlines, identify
                                                  free slots, and move
                                                  alerts away from
                                                  sleeping hours.

  Directed Acyclic Graph  Non-linear              Model task
  (DAG) + Topological                             dependencies, determine
  Sort                                            a valid work order, and
                                                  calculate start-by
                                                  dates using the
                                                  critical path.
  -----------------------------------------------------------------------

The PRD identifies Queue, Hash Table, Min-Heap, and either Trie or
Interval Tree as the minimum safe set. The remaining structures are
additional project goals.

## Running Modes

The planned Windows launcher is named `DeadlinePlanner`.

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `DeadlinePlanner run`               Run the complete fetch, process,
                                      and publish pipeline once.

  `DeadlinePlanner schedule`          Register a Windows Task Scheduler
                                      job (planned default: every 6
                                      hours, plus a 6 a.m. run).

  `DeadlinePlanner status`            Display the last run time, tasks
                                      found, alerts created, and errors
                                      from the log.
  -----------------------------------------------------------------------

Scheduled runs are intended to require network connectivity and retry
missed jobs when possible. Calendar events already published contain
their own reminders, so notifications can still fire when the laptop is
switched off afterwards.

## Technology Stack

  ---------------------------------------------------------------------------------------
  Area                                Technology
  ----------------------------------- ---------------------------------------------------
  Core planning engine                C++

  JSON parsing in C++                 [nlohmann/json](https://github.com/nlohmann/json)

  Google Classroom data fetching      Python + Google Classroom API

  Google Calendar event publishing    Python + Google Calendar API

  Authentication                      Google OAuth 2.0

  AI summaries and effort estimates   Gemini or Groq API (free-tier options)

  Laptop scheduling                   Windows Task Scheduler

  Optional scheduling alternative     GitHub Actions

  Planned Android extension           Kotlin, Android NDK, JNI, and WorkManager
  ---------------------------------------------------------------------------------------

## Project Structure

The final repository layout should reflect the actual implementation.
The following is a suggested starting point, not a claim that these
files already exist:

``` text
Smart-Deadline-Planner/
├── cpp/
│   ├── include/
│   ├── src/
│   └── tests/
├── python/
│   ├── classroom_fetcher/
│   ├── task_enrichment/
│   └── calendar_publisher/
├── config/
│   └── config.example.json
├── data/
├── logs/
├── docs/
├── README.md
└── .gitignore
```

## Configuration and Credentials

Application settings are intended to live in `config.json`, including
alert profiles, scheduled run times, and API settings.

For safety:

-   Do **not** commit OAuth client secrets, access tokens, refresh
    tokens, API keys, or personal account data.
-   Keep local credentials and `config.json` out of version control when
    they contain secrets.
-   Provide a sanitized `config.example.json` containing placeholder
    values for setup.
-   Follow the Google API consent and authorization requirements for the
    account being used.

## Setup

> **Implementation note:** Exact build commands, Python dependencies,
> Google Cloud configuration, and API authorization steps should be
> added once the repository's source code and dependency files are in
> place.

A typical setup will involve:

1.  Clone this repository.
2.  Install a C++ compiler that supports the project's C++ standard.
3.  Install the required Python version and project dependencies.
4.  Configure Google Classroom and Google Calendar API access in Google
    Cloud.
5.  Set up OAuth 2.0 credentials and authorize the Google account.
6.  Create a local configuration file based on `config.example.json`.
7.  Build the C++ core and run the application.

## Development Roadmap

The PRD divides development into these phases:

-   [ ] **Phase 1:** Verify Google API access with the student account,
    or select the Classroom iCal/ICS fallback.
-   [ ] **Phase 2:** Implement the C++ core, JSON handling, hash table,
    trie classification, and min-heap scheduler.
-   [ ] **Phase 3:** Implement the interval tree, dependency graph,
    queue, console demonstration, and test cases.
-   [ ] **Phase 4:** Build the Python fetcher and Calendar publisher;
    complete the end-to-end `run` command.
-   [ ] **Phase 5:** Add LLM summaries, scheduled mode, internet checks,
    and polish.
-   [ ] **Phase 6 (stretch):** Explore an Android port using the same
    C++ core.

## Android Extension

The architecture is intended to keep the C++ engine portable:

-   The core accepts JSON input and returns JSON output.
-   It contains no OS-specific file paths, operating-system calls, or
    network code.
-   Google API and LLM integrations remain outside the core.

For a future Android version, the same C++ engine could be compiled with
the Android NDK and called through JNI. Kotlin could replace the Python
fetch and publish scripts, while WorkManager could handle periodic
background scheduling.

## Risks and Fallbacks

  -----------------------------------------------------------------------
  Risk                                Planned fallback
  ----------------------------------- -----------------------------------
  University account blocks           Use the Classroom calendar iCal/ICS
  third-party API access              feed as input, or publish to a
                                      personal Gmail calendar.

  Classroom calendar does not sync to Check Google Calendar web settings
  the phone                           and phone account synchronization.

  C++ OAuth or HTTP implementation    Keep Google API calls in Python;
  becomes complex                     let C++ process JSON only.

  Laptop is off or offline during a   Retry missed scheduled work when
  scheduled run                       the laptop is online; existing
                                      Calendar reminders remain
                                      available.

  Limited development time            Prioritize the C++ core and one-run
                                      pipeline; treat scheduling and
                                      Android as stretch goals.

  LLM rate limits or failures         Cache summaries and continue
                                      creating alerts without summaries.
  -----------------------------------------------------------------------

## Success Criteria

The project will be considered successful when:

-   Required data structures are implemented in C++ and demonstrably
    used in the pipeline.
-   A single application run can turn a real Google Classroom assignment
    into a Google Calendar event with a custom alert and summary.
-   Different task types receive different alert timings.
-   Overlapping deadlines are detected and flagged.
-   Scheduled mode can run unattended and safely skip execution while
    offline.
-   The C++ core remains independent of operating-system-specific code,
    preserving the Android migration path.

## License

No license has been specified yet. Add a `LICENSE` file and update this
section before distributing or reusing the project.
