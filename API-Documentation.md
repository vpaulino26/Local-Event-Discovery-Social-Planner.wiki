# Wiki Navigation
- [Overview](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Overview)
- [Architecture](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Architecture)
- [UX Flow](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/UX-Flow)
- [Database Schema](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Database-Schema)
- [Metrics](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Metrics)
- [API Documentation](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/API-Documentation)
- [Backend Services](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Backend-Services)

# Welcome to the API Documentation page

## Purpose

This page documents the external web APIs and custom backend endpoints used by Eventure. It describes how the frontend communicates with Firebase Cloud Functions, how third-party APIs are accessed securely, and the structure of request and response data exchanged between components.

Eventure uses Cloud Functions to centralize all external API logic, protect sensitive credentials, and normalize data for consistent frontend consumption.

## Overview of APIs Used

Eventure integrates with external event and AI services through Firebase Cloud Functions. The FlutterFlow frontend never communicates directly with third-party providers. Instead, all requests are routed through HTTPS Cloud Function endpoints that validate inputs, perform data transformation, and return structured JSON responses.

The two primary backend endpoints are getTicketmasterEvents for event discovery and askEventAssistant for AI-powered event assistance.

API Endpoint: getTicketmasterEvents
Endpoint

GET https://us-east1-eventure-c3558.cloudfunctions.net/getTicketmasterEvents

This endpoint is called from FlutterFlow using a custom action and is responsible for retrieving public event data from the Ticketmaster Discovery API.

## Purpose

The getTicketmasterEvents endpoint retrieves a list of events based on user preferences including location, radius, and selected interests. It converts user-friendly input values into Ticketmaster-compatible query parameters, fetches matching events, and returns a normalized event list suitable for direct UI binding.

## Request Parameters

The endpoint accepts query parameters when called with the GET method.

city is a string representing the city selected by the user.

state is a string representing either a full U.S. state name or a two-letter state code. The backend normalizes full names into state codes internally.

radius is a numeric value representing the search radius in miles. The backend enforces minimum and maximum bounds.

interests is an array of strings representing the user’s selected interest categories. These are mapped to Ticketmaster segment IDs on the server.

searchQuery is an optional string used to filter events by keyword.

Requests missing required parameters or containing invalid values return a descriptive error response.

## Backend Processing

When a request is received, the function validates all required parameters and converts the provided state into a valid two-letter state code. User interest labels are mapped to Ticketmaster segment IDs, and duplicate segments are removed.

The function constructs a Ticketmaster API request using validated parameters and securely injects the API key. The external response is parsed and transformed into a simplified event structure that contains only relevant fields needed by the frontend.

## Response Format

A successful response returns JSON containing a list of normalized events along with metadata describing the search criteria used.

{
  "success": true,
  "events": [
    {
      "id": "string",
      "name": "string",
      "imageUrl": "string",
      "formattedDate": "string",
      "formattedTime": "string",
      "location": "string",
      "venueName": "string",
      "priceRange": "string",
      "ticketUrl": "string",
      "description": "string",
      "categorySegment": "string",
      "categoryGenre": "string",
      "categorySubGenre": "string",
      "currency": "string",
      "minPrice": "number",
      "maxPrice": "number",
      "saleStart": "string",
      "saleEnd": "string",
      "venueAddressLine1": "string",
      "venuePostalCode": "string",
      "venueCountryCode": "string",
      "parkingDetail": "string",
      "accessibilityInfo": "string",
      "distance": "number",
      "distanceUnits": "string",
      "seatmapUrl": "string",
      "externalLinks": {
        "homepage": "string",
        "facebook": "string",
        "instagram": "string",
        "twitter": "string",
        "youtube": "string"
      }
    }
  ],
  "totalEvents": "number",
  "searchCriteria": {
    "city": "string",
    "state": "string",
    "radius": "number",
    "interests": ["string"],
    "searchQuery": "string"
  }
}


If an error occurs, the endpoint returns an error object with a descriptive message.

API Endpoint: askEventAssistant
Endpoint

POST https://us-east1-eventure-c3558.cloudfunctions.net/askEventAssistant

This endpoint powers the AI Assist feature in Eventure.

## Purpose

The askEventAssistant endpoint provides AI-generated responses to user questions about a specific event. It uses event metadata supplied by the frontend to build contextual prompts and generates helpful, event-specific answers using a large language model.

## Request Format

The request body is sent as JSON and includes the user’s question along with contextual event information.

{
  "userQuestion": "string",
  "name": "string",
  "formattedDate": "string",
  "formattedTime": "string",
  "location": "string",
  "venueName": "string",
  "priceRange": "string",
  "ticketUrl": "string",
  "description": "string",
  "categorySegment": "string",
  "categoryGenre": "string",
  "categorySubGenre": "string",
  "venueAddressLine1": "string",
  "parkingDetail": "string",
  "accessibilityInfo": "string",
  "distance": "number",
  "seatmapUrl": "string",
  "homepageUrl": "string"
}


At minimum, the request must include userQuestion and name.

## Backend Processing

The function constructs a structured context using all provided event information and forwards the request to an AI model hosted via the Groq API. The model is instructed to prioritize event-specific data while using general venue knowledge when appropriate.

For parking-related questions, the function attempts to enhance the response using available venue and location data.

## Response Format

A successful response returns a single AI-generated answer.

{
  "answer": "string"
}


If an internal error occurs, the endpoint returns a fallback response advising the user to consult the official event or venue website.

## Authentication and Security

All external API credentials are stored server-side and are never exposed to the frontend. The Ticketmaster API key is used exclusively within Cloud Functions. The AI assistant API key is loaded from environment variables. This design prevents credential leakage and ensures secure access to third-party services.

Cloud Functions include CORS headers to support FlutterFlow HTTPS requests while restricting all sensitive operations to the backend.

## Summary

Eventure’s API layer centralizes external integrations, enforces consistent data structures, and enables secure communication between the FlutterFlow frontend and third-party services. This approach simplifies frontend logic, improves maintainability, and supports future feature expansion.