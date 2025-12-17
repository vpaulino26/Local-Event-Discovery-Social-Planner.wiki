# Wiki Navigation
- [Overview](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Overview)
- [Architecture](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Architecture)
- [UX Flow](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/UX-Flow)
- [Database Schema](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Database-Schema)
- [Metrics](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Metrics)
- [API Documentation](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/API-Documentation)
- [Backend Services](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Backend-Services)

# Welcome to the Architecture page

<img width="1497" height="999" alt="image" src="https://github.com/user-attachments/assets/42932e56-1cc5-40b9-9a00-ca7d77d9c1a6" />
Above is a photo displaying the architecture flow of our project

## Purpose

This page documents the technical architecture of Eventure and explains how the frontend, backend, and external services interact to support event discovery and social planning.

## System Overview

Eventure is a full-stack application built with FlutterFlow on the frontend and Firebase on the backend. FlutterFlow is responsible for all user interface rendering, navigation between screens, and basic client-side state. Firebase provides authentication, persistent data storage, file storage, and backend execution for secure API calls. External event providers supply public event data, which is processed server-side before being displayed to users.

## Frontend Architecture

The frontend is implemented using FlutterFlow, which generates Flutter/Dart code. The application is structured around page-based navigation with reusable components. Core pages include authentication, profile onboarding, event discovery, event details, calendar views, friends, and settings. Reusable components such as calendar widgets, daily event lists, preference editors, and event creation forms are shared across pages to reduce duplication and maintain consistent UI behavior.

Frontend logic is primarily declarative, with FlutterFlow actions handling navigation, Firestore reads and writes, and Cloud Function calls. Local component state is used for temporary UI interactions such as selected dates, sliders, and form inputs.

## Backend Architecture

Firebase Authentication manages user identity and session state using email/password and Google sign-in. Firestore acts as the primary database for storing user profiles, preferences, friend relationships, and community-created events. Firebase Storage is used to store user-uploaded images such as profile photos and event images, with download URLs referenced in Firestore documents.

Firebase Cloud Functions are used to securely interact with third-party APIs. These functions encapsulate all external API logic and prevent sensitive API keys from being exposed to the client. Cloud Functions also normalize external API responses into a consistent structure that can be easily consumed by FlutterFlow.

## Data Flow

When a user logs in, their profile and preferences are loaded from Firestore. These preferences are then used to request event data through Cloud Functions. Cloud Functions query external APIs, transform the results, and return normalized event objects to the client. User actions such as editing profiles, updating preferences, creating community events, or adding events to a calendar write data back to Firestore, enabling persistence and cross-page consistency.