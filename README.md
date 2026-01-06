# MyDramaList Unofficial API

## 📋 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/search/q/{query}` | Search for dramas by query |
| GET | `/api/id/{slug}` | Get drama details by slug |
| GET | `/api/id/{slug}/cast` | Get cast information for a drama |
| GET | `/api/id/{slug}/episodes` | Get episode details for a drama |
| GET | `/api/id/{slug}/reviews` | Get reviews for a drama |
| GET | `/api/people/{people_id}` | Get person details by ID |
| GET | `/api/seasonal/{year}/{quarter}` | Get seasonal dramas (quarter: 1-4) |
| GET | `/api/list/{id}` | Get a specific drama list by ID |
| GET | `/api/dramalist/{user_id}` | Get a user's drama list by user ID |
| GET | `/api/health` | Health check endpoint |
