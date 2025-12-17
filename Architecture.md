# Wiki Navigation
- [Overview](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Overview)
- [Architecture](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Architecture)
- [UX Flow](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/UX-Flow)
- [Database Schema](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Database-Schema)
- [Metrics](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Metrics)
- [API Documentation](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/API-Documentation)
- [Backend Services](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Backend-Services)

# Welcome to the Architecture page

Purpose

This page describes the technical architecture of Eventure, including the frontend, backend, and how data flows between services.

System Overview

Eventure is a full-stack event discovery and social planning application built using FlutterFlow and Firebase. The frontend is responsible for user interaction, navigation, and UI rendering, while Firebase provides authentication, data storage, file storage, and backend services. External event data is retrieved through third-party APIs and processed securely before being displayed in the app.

High-Level Architecture

Eventure follows a client–server architecture consisting of:

Client: FlutterFlow application (Flutter/Dart)

Backend: Firebase platform

External Services: Third-party event APIs (e.g., Ticketmaster)

Core Components
Frontend (FlutterFlow)

Page-based UI architecture

Reusable components (Calendar, DailyEventsList, AddEvent, EditPreferences)

Handles navigation, form validation, and UI state

Communicates with Firebase services and Cloud Functions

Firebase Authentication

Email/password authentication

Google sign-in

Provides secure user identity across the application

Firestore Database

Stores user profiles and preferences

Stores friend relationships and requests

Stores user-created community events

Supports real-time updates where applicable

Firebase Storage

Stores uploaded images (profile photos, event images)

Image URLs are saved in Firestore documents

Cloud Functions

Securely call third-party event APIs

Keep API keys hidden from the client

Normalize external API responses into a consistent format for FlutterFlow

External APIs

Ticketmaster API for public event discovery

Additional APIs can be added as the app expands

Data Flow Summary

User authenticates using Firebase Authentication.

User preferences (location, radius, interests) are saved in Firestore.

The frontend requests events through Cloud Functions.

Cloud Functions fetch data from third-party APIs and normalize responses.

Event data is returned to the FlutterFlow app and displayed.

User-generated content (profile edits, community events) is saved directly to Firestore.