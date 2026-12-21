# CivicConnect AI

A full-stack web application for reporting and resolving civic issues. Citizens take a photo, drop a pin and describe a problem. An AI assistant classifies it, estimates its severity and suggests the right municipal department. Admins triage complaints, update their status and track resolution metrics.

![CivicConnect AI](src/assets/civic-hero.jpg)

## Table of contents

- [Problem and solution](#problem-and-solution)
- [Live demo](#live-demo)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [How reporting works](#how-reporting-works)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Routes](#routes)
- [Server functions](#server-functions)
- [Database](#database)
- [Security and privacy](#security-and-privacy)
- [Limitations and roadmap](#limitations-and-roadmap)

## Problem and solution

| Problem | How CivicConnect AI helps |
|---------|---------------------------|
| Citizens don't know which department handles an issue | AI suggests the category and department from the photo and description |
| Manual queues have no sense of urgency | Each report gets a severity: low, medium, high or critical |
| Repeat complaints add noise | Similar nearby reports of your own are flagged before you file again |
| Citizens don't hear back | Every complaint has a status and a timeline |

## Features

### Citizens

- Report an issue with a photo, description and map location (GPS or draggable pin).
- Get an AI-suggested category, severity, department and summary. Category and severity can be changed before submitting.
- See a warning for your own similar open reports within 150 m.
- Track each complaint with its number (`CIV-XXXX`) and timeline.
- Confirm a fix, or reopen the complaint if the problem persists.
- View your reports on a dashboard and a map.
- Ask **Civi**, the built-in assistant, about your complaints.

### Administrators

- City dashboard: total and open reports, resolution rate and average resolution time.
- Complaint queue with search and filters for status, priority and category.
- Triage view with photo, location, AI assessment and history.
- City map with issue markers and hotspot circles.
- Analytics charts for trends, categories and statuses.
- Department overview and user role management.
