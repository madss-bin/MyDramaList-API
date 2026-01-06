# Documentation

This document provides a comprehensive reference for the MyDramaList Unofficial API.

## Base URL

By default, the API runs on:
`http://localhost:8000`

## Response Format

All responses are returned in JSON format.
In case of errors, the API returns a standard error object:

```json
{
  "code": 404,
  "error": true,
  "description": "Not Found"
}
```

## Endpoints

### Search

Search for dramas, movies, and TV shows.

**Endpoint**
`GET /api/search/q/{query}`

**Parameters**
- `query` (string, required): The search term.

**Response Example**
```json
{
  "results": [
    {
      "title": "Vincenzo",
      "slug": "61427-vincenzo",
      "year": "2021",
      "image": "https://...",
      "rating": "9.0",
      "rank": "5",
      "episodes": 20,
      "description": "At the age of eight, Park Joo Hyeong went to Italy after being adopted...",
      "url": "https://mydramalist.com/61427-vincenzo"
    }
  ],
  "total": 15
}
```

### Drama Details

Get detailed information about a specific drama.

**Endpoint**
`GET /api/details/{slug}`

**Parameters**
- `slug` (string, required): The unique identifier for the drama (e.g., `61427-vincenzo`).

**Response Example**
```json
{
  "slug": "61427-vincenzo",
  "title": "Vincenzo",
  "image": "https://...",
  "synopsis": "At the age of eight, Park Joo Hyeong went to Italy...",
  "type": "Korean Drama",
  "episodes": "20",
  "aired": "Feb 20, 2021 - May 2, 2021",
  "original_network": "tvN, Netflix",
  "score_details": "9.0 (scored by 83,452 users)",
  "genres": ["Comedy", "Law", "Romance", "Drama"],
  "tags": ["Revenge", "Sassy Male Lead", "Mafia"],
  "rating": "9.0"
}
```

### Cast

Get the complete cast and crew list.

**Endpoint**
`GET /api/details/{slug}/cast`

**Parameters**
- `slug` (string, required): The unique identifier for the drama.

**Response Example**
```json
{
  "cast": {
    "Main Role": [
      {
        "name": "Song Joong Ki",
        "character": "Vincenzo Cassano / Park Joo Hyeong",
        "image": "https://...",
        "profile_url": "https://mydramalist.com/people/431-song-joong-ki"
      }
    ]
  },
  "total": 54
}
```

### Episodes

Get episode list with specific details.

**Endpoint**
`GET /api/details/{slug}/episodes`

**Parameters**
- `slug` (string, required): The unique identifier for the drama.

**Response Example**
```json
{
  "episodes": [
    {
      "episode_number": "1",
      "title": "Vincenzo Episode 1",
      "air_date": "Feb 20, 2021",
      "image": "https://...",
      "summary": "Vincenzo Cassano sets fire to a vineyard...",
      "rating": "9.0"
    }
  ],
  "total": 20
}
```

### Reviews

Get user reviews.

**Endpoint**
`GET /api/details/{slug}/reviews`

**Parameters**
- `slug` (string, required): The unique identifier for the drama.

**Response Example**
```json
{
  "reviews": [
    {
      "author": "user123",
      "rating": "10.0",
      "content": "This drama is a masterpiece...",
      "date": "May 3, 2021"
    }
  ],
  "total": 10
}
```

### People

Get details about a person (actor/director).

**Endpoint**
`GET /api/people/{people_id}`

**Parameters**
- `people_id` (string, required): The unique identifier for the person (e.g., `431-song-joong-ki`).

**Response Example**
```json
{
  "id": "431-song-joong-ki",
  "name": "Song Joong Ki",
  "image": "https://...",
  "personal_info": {
    "born": "Sep 19, 1985",
    "age": "38"
  },
  "biography": "Song Joong Ki is a South Korean actor...",
  "filmography": {
    "Drama": [
      {
        "year": "2021",
        "title": "Vincenzo",
        "role": "Main Role",
        "rating": "9.0"
      }
    ]
  }
}
```

### Seasonal

Get top dramas for a specific year and quarter.

**Endpoint**
`GET /api/seasonal/{year}/{quarter}`

**Parameters**
- `year` (integer, required): The year (e.g., 2023).
- `quarter` (integer, required): The quarter (1, 2, 3, or 4).

### Drama List

Get a specific user-created list.

**Endpoint**
`GET /api/list/{id}`

**Parameters**
- `id` (string, required): The list ID.

### User Drama List

Get a user's watch list.

**Endpoint**
`GET /api/dramalist/{user_id}`

**Parameters**
- `user_id` (string, required): The user's ID or username.

## Deployment

### Docker

Build the container:
```bash
docker build -t mdl-api .
```

Run the container:
```bash
docker run -p 8000:8000 mdl-api
```
