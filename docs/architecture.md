
# Shorts Filtering — System Architecture

## 1. Overview

Shorts Filtering is a Chrome extension designed to help users discover YouTube Shorts through category-specific filters.

The current prototype uses a locally running backend and database to manage video and channel metadata. YouTube Data API integration has not yet been implemented.

## 2. Technology Stack

| Component | Technology |
|---|---|
| Browser extension | Chrome Extension Manifest V3 |
| Frontend | React, TypeScript, Vite |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| Database ORM | SQLAlchemy |
| Migrations | Alembic |
| Browser storage | Chrome Storage API |

## 3. Architecture

```mermaid
flowchart TD
    U[User] --> Y[YouTube in Chrome]
    Y --> E[Chrome Extension<br/>React + TypeScript]
    E -->|Local HTTP requests| B[FastAPI Backend]
    B -->|Database queries| D[(PostgreSQL)]
    E --> S[Chrome Storage API<br/>Browsing state and filter selections]

    E -.->|Proposed integration<br/>Not implemented| API[YouTube Data API]
```

## 4. Component Responsibilities

### Chrome Extension

- Provides the user interface for selecting content categories and filters.
- Recognizes registered YouTube channels.
- Displays category-specific filtering options.
- Sends requests to the local backend.
- Displays matching video results.
- Maintains temporary browsing state and filter selections using browser storage.

### FastAPI Backend

- Exposes REST API endpoints used by the extension.
- Handles channel and video metadata operations.
- Retrieves filtering options and matching video records.
- Communicates with the PostgreSQL database.

### PostgreSQL Database

- Stores registered channel information.
- Stores video metadata and category-specific attributes.
- Supports queries used by the extension's filtering functionality.

### Browser Storage

- Maintains temporary browsing state.
- Stores selected categories and related filter state across the extension's browsing flow.

## 5. Current Data Flow

1. The user opens a YouTube channel and launches the extension.
2. The extension identifies whether the channel is registered in the local database.
3. The appropriate category and filtering interface is displayed.
4. The extension sends filtering requests to the FastAPI backend.
5. The backend queries PostgreSQL for matching video records.
6. Matching results are returned to the extension and displayed to the user.
7. The user can select a result and navigate to the corresponding YouTube video.

## 6. YouTube API Integration

YouTube Data API integration is not currently implemented.

A future integration is being considered, subject to the required permissions and compliance with YouTube API Services policies. No API data retrieval or API-based cross-channel aggregation is currently performed by the prototype.

## 7. Deployment Model

The current prototype is designed for local development and individual use.

- The Chrome extension runs in the user's browser.
- FastAPI runs locally.
- PostgreSQL runs in the local development environment.
- The backend is not exposed as a public service.
