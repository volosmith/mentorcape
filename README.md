# 🎓 MentoCape

> **Archived B.Sc. Thesis Project (2022):** A university peer-mentorship web platform built with **Angular 13** and **Firebase** to help senior students mentor newcomers. Preserved as an academic archive.

<p>
  <img src="https://img.shields.io/badge/Angular-13-DD0031?style=flat-square&logo=angular&logoColor=white" alt="Angular 13" />
  <img src="https://img.shields.io/badge/TypeScript-66%25-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Firebase-Firestore_%26_Storage-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/Status-Archived_(2022)-64748b?style=flat-square" alt="Archived" />
</p>

---

## Overview

MentoCape was developed as a Bachelor's thesis prototype to streamline student-to-student mentorship inside a university environment — connecting students looking for guidance with peer mentors through a dedicated directory and matching workflow.

## Implemented Features

- **Mentor Onboarding Flow:** Application and role transition flow for students registering as mentors.
- **Students & Mentors Directory:** Searchable/structured views displaying registered students and active mentors.
- **Drag-and-Drop Assignment Tables:** Interactive multi-table layout supporting drag-and-drop management between groups.
- **User Profiles & Theming:** Personal profile management with light/dark theme switching.
- **Firebase Integration & CI:** Configured Cloud Firestore indexes and security rules (`firestore.rules`, `storage.rules`), Firebase Hosting setup, and GitHub Actions deployment workflows.

## Tech Stack

- **Frontend:** Angular 13, TypeScript, SCSS
- **Backend / BaaS:** Firebase (Cloud Firestore, Storage, Hosting)
- **Tooling:** GitHub Actions (`.github/workflows`), Karma / Jasmine

## Running Locally

> **Note:** Built on Angular 13 / Node 16-era tooling (2022). Running locally requires a legacy Node.js LTS runtime and your own Firebase project configuration.

```bash
git clone [https://github.com/volosmith/mentorcape.git](https://github.com/volosmith/mentorcape.git)
cd mentorcape
npm install
npx ng serve
```

---

<sub>Built as a B.Sc. Computer Science thesis project (2022) by <a href="https://github.com/volosmith">Ivan Volos</a>.</sub>
