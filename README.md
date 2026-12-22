<div align="center">

# HireFly.ai

**Streamlined hiring with AI-assisted interviews.**

A Flutter recruitment app for **applicants** and **recruiters** — featuring Firebase authentication, real-time job listings, local PDF CV parsing, role-based dashboards, and guided interview scoring.

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-%5E3.11-0175C2?logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%26%20Firestore-FFCA28?logo=firebase&logoColor=black)
![Platforms](https://img.shields.io/badge/platforms-Android%20%7C%20iOS%20%7C%20Linux-6f4ade)
![Status](https://img.shields.io/badge/status-Mid%20prototype-orange)

<img src="docs/screenshots/applicant-dashboard.png" width="240" alt="HireFly.ai applicant dashboard">

</div>

---

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [Screenshots](#screenshots)
- [Workflow](#workflow)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Project structure](#project-structure)
- [Adding a new screen](#adding-a-new-screen)
- [Current limitations](#current-limitations)
- [Roadmap](#roadmap)
- [Team](#team)

## Overview

HireFly.ai brings both sides of early-stage screening into one Flutter app. Applicants can sign up, parse their PDF CV locally to auto-fill their profile, apply to open roles, and take a guided mock interview. Recruiters can publish roles, filter candidates by job, inspect skill matches, compare scores, and manage shortlists.

> **Note:** this repository uses **Firebase Auth & Cloud Firestore** for authentication and recruiter job streams, combined with **`SharedPreferences`** local caching and sample JSON seed data for applicant profiles, submissions, and simulated interview questions. Interview evaluation is currently rule-based / simulated rather than backed by a live LLM API.

## Features

### Authentication & routing
- **Firebase Auth** — email/password sign-up and sign-in with auto-login via `SplashRouter`.
- **Role-based access** — Firestore `users` profiles separate `applicant` (default on sign-up) and `recruiter` flows.
- **Persistent sessions** — returning users are routed directly to their dashboard, with local profile cache restoration for applicants.

### Applicant experience
- **Dashboard & job discovery** — browse active job listings and inspect role requirements.
- **PDF CV upload & parsing** — pick a `.pdf` resume with `file_picker`, extract text locally via `syncfusion_flutter_pdf`, and auto-detect name, email, skills, and experience level.
- **Profile setup & caching** — review parsed details and persist per-user profile snapshots via `ApplicantProfileCache`.
- **Job applications** — apply directly with skill matching and form validation.
- **AI interview simulation** — step through role-based questions and view automated score/verdict results.
- **Application tracking** — review submitted applications and profile details.

### Recruiter experience
- **Recruiter dashboard** — central hub for managing jobs, applicants, and shortlists.
- **Job management** — create, list, and inspect jobs (backed by Cloud Firestore real-time streams via `JobService` and local store helpers).
- **Applicant review** — view applicants, filter by role, and inspect parsed skills and experience.
- **Evaluation & shortlisting** — view interview scores, compare candidates, and shortlist top matches.

### Data & seed assets
- **Cloud Firestore** — `users` and `jobs` collections with real-time `StreamBuilder`-ready snapshots.
- **Local persistence** — `SharedPreferences` stores applicant submissions (`applicant_store.dart`), posted demo jobs (`job_store.dart`), and per-UID CV/profile caches.
- **Seed & helper data** — bundled `assets/applicants.json` and `assets/recruiters.json`, plus dummy jobs, candidates, questions, and skill keyword dictionaries in `lib/data/`.

## Screenshots

### Authentication

Email/password sign-in and applicant sign-up backed by Firebase Auth.

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/screenshots/login.png" width="180" alt="Sign in"><br><sub><b>Sign in</b></sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/signup.png" width="180" alt="Sign up"><br><sub><b>Sign up</b></sub></td>
  </tr>
</table>

### Applicant Flow

Dashboard, CV parsing & profile setup, live job listings, job details, simulated AI interview, results, application history, and profile.

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/screenshots/applicant-dashboard.png" width="180" alt="Applicant dashboard"><br><sub><b>Dashboard</b></sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/profile-setup.png" width="180" alt="Profile setup"><br><sub><b>Profile setup (CV)</b></sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/job-listings.png" width="180" alt="Job listings"><br><sub><b>Job listings</b></sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/job-detail.png" width="180" alt="Job detail"><br><sub><b>Job detail</b></sub></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/screenshots/ai-interview.png" width="180" alt="AI interview"><br><sub><b>AI interview</b></sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/interview-result.png" width="180" alt="Interview result"><br><sub><b>Interview result</b></sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/my-applications.png" width="180" alt="My applications"><br><sub><b>My applications</b></sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/applicant-profile.png" width="180" alt="Applicant profile"><br><sub><b>Profile</b></sub></td>
  </tr>
</table>

### Recruiter Flow

Quick-action dashboard, job creation, active listings, applicant review, candidate ranking/shortlist, and evaluation results.

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/screenshots/recruiter-dashboard.png" width="180" alt="Recruiter dashboard"><br><sub><b>Dashboard</b></sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/create-job.png" width="180" alt="Create job"><br><sub><b>Create job</b></sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/recruiter-jobs.png" width="180" alt="All jobs"><br><sub><b>All jobs</b></sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/applicants.png" width="180" alt="Applicants"><br><sub><b>Applicants</b></sub></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/screenshots/shortlist.png" width="180" alt="Ranked candidates"><br><sub><b>Shortlist / Ranking</b></sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/recruiter-results.png" width="180" alt="Recruiter results"><br><sub><b>Results</b></sub></td>
  </tr>
</table>

## Workflow

| Applicant | Recruiter |
| --- | --- |
| 1. Sign up / sign in | 1. Sign in as recruiter |
| 2. Upload PDF CV & complete profile | 2. Post a new job |
| 3. Browse & apply to jobs | 3. Review incoming applicants |
| 4. Complete the mock AI interview | 4. Compare scores & skills |
| 5. View evaluation results | 5. Shortlist candidates |

## Tech stack

| Area | Choice |
| --- | --- |
| Framework | [Flutter](https://flutter.dev) (Dart `^3.11.0`, Material 3) |
| Backend & Auth | [`firebase_core`](https://pub.dev/packages/firebase_core), [`firebase_auth`](https://pub.dev/packages/firebase_auth), [`cloud_firestore`](https://pub.dev/packages/cloud_firestore) |
| Local persistence | [`shared_preferences`](https://pub.dev/packages/shared_preferences), [`path_provider`](https://pub.dev/packages/path_provider) |
| CV parsing | [`file_picker`](https://pub.dev/packages/file_picker), [`syncfusion_flutter_pdf`](https://pub.dev/packages/syncfusion_flutter_pdf) |
| Formatting / UI | [`intl`](https://pub.dev/packages/intl), [`cupertino_icons`](https://pub.dev/packages/cupertino_icons) |
| Platforms | Android, iOS, Linux |
| Linting | [`flutter_lints`](https://pub.dev/packages/flutter_lints) (`^6.0.0`) |

## Getting started

### Prerequisites

- Flutter SDK (stable) with Dart `^3.11.0` — check with `flutter --version`
- An Android/iOS emulator, connected device, or Linux desktop target
- A configured Firebase project (this repo includes `firebase.json`, `lib/firebase_options.dart`, and `android/app/google-services.json`)

### Run

```bash
git clone https://github.com/iabasraza/HireFly.ai.git
cd HireFly.ai

flutter pub get
flutter run                 # pick a connected device
```

> **Note:** Recruiter accounts are assigned the `recruiter` role directly in the Firestore `users` collection. Public sign-up creates `applicant` accounts by default.

### Quality checks

```bash
flutter analyze
flutter test
```

## Project structure

```text
lib/
├── main.dart                       # Firebase init, Material 3 theme & SplashRouter
├── firebase_options.dart           # Generated Firebase platform configuration
├── models/
│   ├── applicant_model.dart        # Applicant state & submission model
│   └── generated_profile.dart      # Parsed CV profile model
├── services/
│   ├── auth_service.dart           # Firebase Auth & Firestore user-role lookup
│   ├── job_service.dart            # Cloud Firestore job creation & live streams
│   ├── cv_parser_service.dart      # Local PDF picker, text extraction & parsing
│   └── applicant_profile_cache.dart# Per-UID SharedPreferences CV/profile cache
├── data/
│   ├── applicant_store.dart        # Local persistence for submitted applicants
│   ├── applied_candidates.dart     # Runtime applied-candidate helpers
│   ├── job_store.dart              # Local persistence for posted jobs
│   ├── dummy_candidates.dart       # Seed candidate fixtures
│   ├── dummy_jobs.dart             # Seed job fixtures
│   ├── dummy_questions.dart        # Mock interview question bank
│   └── skill_keywords.dart         # Known skill dictionary for CV matching
├── utils/
│   ├── constants.dart              # Shared app constants
│   └── data_helper.dart            # Data utility helpers
└── screens/
    ├── auth/                       # Shared login & signup (2 screens)
    ├── applicants/                 # Dashboard, CV setup, jobs, apply, interview, results, profile (10 screens)
    └── recruiter/                  # Dashboard, jobs, create job, applicants, interview, results, shortlist (9 screens)
assets/
├── applicants.json                 # Bundled demo applicant data
└── recruiters.json                 # Bundled demo recruiter data
test/
└── widget_test.dart                # Widget test entry point
```

## Adding a new screen

1. Create a widget file under `lib/screens/applicants/`, `lib/screens/recruiter/`, or `lib/screens/auth/` matching the existing screen style.
2. Connect any backend calls through `lib/services/` (Firebase) or `lib/data/` (local stores) rather than inside widget build methods.
3. Navigate to it with `Navigator.push` / `MaterialPageRoute` (or `pushReplacement` for auth transitions).
4. Run `flutter analyze` and `flutter test` before committing.

## Current limitations

- AI interview questions, scoring, and verdicts are simulated locally (no live LLM backend yet).
- CV parsing uses local text extraction and keyword matching rather than an NLP/AI extraction pipeline.
- Some flows (applied candidates, CV snapshots, interview results, and fallback seed jobs) still rely on `SharedPreferences` and in-memory lists rather than full Firestore sync.
- `result_screen.dart` and `result_screen_with_scores.dart` both exist in `lib/screens/recruiter/` and can be consolidated.

## Roadmap

- [x] Firebase Auth & role-based routing (`applicant` / `recruiter`)
- [x] Cloud Firestore job creation & real-time job streams
- [x] Local PDF CV upload & keyword-based profile extraction
- [x] Per-user local profile caching (`SharedPreferences`)
- [x] Add app screenshots to `docs/screenshots/`
- [ ] Move all applications, CV profiles, and interview results fully to Firestore
- [ ] Integrate a live LLM for dynamic interview questions & semantic evaluation
- [ ] Add voice/speech-to-text interview mode
- [ ] Consolidate duplicate recruiter result screens & add unit/widget test coverage

## Team

- **iabasrazaa**
- **Amna Bibi**
- **Maryam Fatima**
