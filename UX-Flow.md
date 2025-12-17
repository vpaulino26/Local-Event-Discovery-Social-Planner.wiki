# Wiki Navigation
- [Overview](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Overview)
- [Architecture](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Architecture)
- [UX Flow](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/UX-Flow)
- [Database Schema](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Database-Schema)
- [Metrics](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Metrics)
- [API Documentation](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/API-Documentation)
- [Backend Services](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Backend-Services)

# Welcome to the UX Flow page

<img width="1065" height="1049" alt="image" src="https://github.com/user-attachments/assets/ede7ad4f-eb56-47fe-aa3c-8574f36f2d2d" />
Above is an image of our Flutterflow storyboard

## Purpose

This page describes how users interact with Eventure from initial login through everyday usage, highlighting major screens and navigation paths.

## Authentication Flow

Users begin on the signup and login screen where they can create an account using email and password or authenticate with Google. Upon successful authentication, users are routed into the profile onboarding sequence to ensure required preferences are collected before showing events.

## Profile Onboarding Flow

The onboarding process is split across multiple screens to reduce cognitive load. Users first enter basic profile information such as name, username, and birthday. They then provide location information, including city, state, and an event search radius. Finally, users select between three and five interests, which are used to personalize event recommendations. Once onboarding is complete, users are navigated to the main events list.

## Event Discovery Flow

The events list is the primary home screen of the app. It displays events filtered by the user’s preferences and supports manual searching. Users can switch between public events and community-created events. Selecting an event navigates to a detailed view with additional information and actions.

## Event Details and Calendar Flow

The event details page displays event metadata including location, venue, pricing, and a ticket link. Users can add events to their calendar, which makes them visible in the calendar view. The calendar page provides a monthly overview and a list of upcoming events for selected dates, allowing users to plan ahead.

## Social and Settings Flow

The friends page allows users to search for other users by username, manage friend requests, and view their current friends. The settings page acts as a central hub where users can edit their profile, update location and preferences, or log out. Preference updates can also be made through an in-app bottom sheet without leaving the current context.