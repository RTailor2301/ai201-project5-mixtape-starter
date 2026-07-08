# AI Usage

# Codebase

## Files
- app.py: init sqlalchemy and register the initial blueprints
- models.py: includes all tables (user, song, tag, listeningevent, etc)
- routes/: http to route to a service
- services/: processing logic
- seed_data.py: test data

## Data pipeline

POST /songs/songid/rate
routes/songs.py rate()
services/notification_service.py rate_song()
saves rating to database

## Pattern

Routes move immediately into a designated services