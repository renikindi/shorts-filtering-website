
# Shorts Filtering — User Flow

## 1. Overview

The extension provides a separate interface for discovering YouTube Shorts using category-specific filters.

The original YouTube interface is not modified.

## 2. User Journey

```mermaid
flowchart TD
    A[Open a YouTube channel] --> B[Launch Shorts Filtering]
    B --> C{Is the channel registered?}

    C -->|Yes| D[Load registered category]
    C -->|No| E[Select a content category]

    E --> F[Display category-specific filters]
    D --> F

    F --> G[Select filtering criteria]
    G --> H[Submit filters]
    H --> I[Backend retrieves matching records]
    I --> J[Display matching Shorts]

    J --> K[Select a video]
    K --> L[Return to original YouTube tab]
    L --> M[Open selected Short]
```

## 3. Channel Recognition

When the extension is opened:

- The current YouTube channel is identified.
- The extension checks whether the channel is registered in the local backend.
- If registered, its associated category is loaded.
- If not registered, the user can select a category to explore the available filtering interface.

## 4. Filtering Categories

### Cooking

Users can filter cooking videos using:

- Ingredients
- Cuisine
- Equipment

### Cover Songs

Users can filter cover-song videos using:

- Language
- Original song
- Original singer

## 5. Result Retrieval

- Selected filters are sent to the FastAPI backend.
- The backend queries the local PostgreSQL database.
- Matching video records are returned to the extension.
- Results are displayed on the extension's separate page.

For ingredient-based filtering, results are expected to contain all selected ingredients.

## 6. Video Navigation

When a user selects a result:

1. The extension identifies the selected video.
2. The extension closes its separate results tab.
3. The original YouTube tab is reused.
4. The selected YouTube Short is opened.

## 7. Current Limitations

- Results depend on the video and channel metadata available in the local database.
- The prototype does not currently retrieve video metadata through YouTube Data API.
- API-based discovery and cross-channel aggregation are not implemented.
