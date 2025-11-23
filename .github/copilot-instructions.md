# Seven Songs - AI Coding Instructions

## Project Overview

Seven Songs is a web application for creating daily 7-song playlists with music search powered by Last.fm API. Users can create one playlist per day, searching by artist, song, or album.

## Architecture & Tech Stack

**Confirmed:**
- **Backend**: Python with **FastAPI** (recommended for async support with Last.fm API + PostgreSQL)
- **Database**: PostgreSQL with **SQLAlchemy + SQLAdmin** (provides admin UI for DB management)
- **Music Data**: Last.fm API for search functionality
- **Task Runner**: `mise` for task management
- **Secrets Management**: `fnox` for storing API keys and credentials

**To Be Decided:**
- User authentication/SSO (needs integration with PostgreSQL)
- Frontend framework (must support interactive media display with hover details)
- Playlist playback mechanism (future feature)

## Current Project State

This is a greenfield project in the planning phase. Only `IDEA.md` exists currently - no code has been implemented yet.

## Development Priorities

When implementing this project, follow this sequence:

1. **Backend Foundation**: Set up Python backend with Last.fm API integration for music search
2. **Database Schema**: Design PostgreSQL schema for users, playlists (7 songs max), and daily creation constraints
3. **Authentication**: Implement user authentication service with PostgreSQL integration
4. **Frontend**: Build UI with music search, scrollable playlist display, and hover-based song details
5. **Daily Limit Logic**: Enforce one playlist per user per day

## Key Constraints

- **Playlist Limit**: Exactly 7 songs per playlist
- **Creation Frequency**: One playlist per user per day (based on user's timezone)
- **Search Source**: All music metadata must come from Last.fm API
- **Playlist Visibility**: Public by default; users can mark playlists as `draft` (work in progress)
- **Draft State**: Playlists marked as draft are visible only to the creator until published

## Implementation Guidance

When writing code for this project:
- **FastAPI**: Use async/await for Last.fm API calls and database operations
- **SQLAlchemy + SQLAdmin**: Set up models with admin UI for easy database inspection
- **Type Safety**: Use Pydantic models for request/response validation and Python type hints throughout
- **Database Schema**: Include `user_timezone`, `is_draft` fields; use composite unique constraints for daily limits
- **mise Tasks**: Add all common commands (dev server, migrations, tests) to `mise.toml`
- **Secrets**: Store Last.fm API credentials in `fnox`, never commit to repo

## Initial Setup Steps

1. **Last.fm API Key**: 
   - Visit https://www.last.fm/api/account/create
   - Create a new API application for "Seven Songs"
   - Store `LASTFM_API_KEY` and `LASTFM_API_SECRET` in `fnox`

2. **Dependencies**: Install FastAPI, SQLAlchemy, SQLAdmin, asyncpg (PostgreSQL async driver), httpx (for Last.fm API)

3. **Database**: Set up PostgreSQL with tables: `users` (id, email, timezone), `playlists` (id, user_id, created_date, is_draft), `playlist_songs` (playlist_id, song_data, position)

4. **mise Tasks**: Add tasks for running dev server, database migrations, and testing

## Open Questions to Address During Development

1. **Authentication Service**: Which service best fits FastAPI + PostgreSQL? (Consider: Auth0, Supabase Auth, or FastAPI-Users)
2. **Frontend Framework**: Which handles interactive media/hover states best? (Consider: React, Vue, or Svelte for music UI)
3. **Timezone Storage**: Store user timezone on signup; validate "one per day" against user's local date
4. **Draft UX**: Should draft playlists auto-save? How long before auto-deletion?
