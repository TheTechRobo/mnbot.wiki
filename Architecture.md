# Tracker

The tracker keeps track of the queue and stores job results. It uses PostgreSQL as the database; see [Database](Database) for more information on its schema. In previous versions, RethinkDB was used; this can be found in the `rdb` branch.

## Bot

Connects to an http2irc endpoint using [bot2h](https://github.com/TheTechRobo/bot2h), listening for commands to manipulate the queue. Stored in the `irc` subdirectory.

## Server

Serves items to the workers. See [Tracker Protocol](Tracker-Protocol) for information on how exactly that occurs. Authentication is done via Basic authentication, where the username maps to the pipeline ID.

## Dashboard

Provides information on the queue and items. Uses Quart and Jinja2.

# Pipeline

The pipeline does the actual archiving.

## warcprox

[warcprox](https://github.com/internetarchive/warcprox/) is used to write the WARCs. It connects to a local RethinkDB instance for dedupe. Dedupe entries older than seven days are purged whenever a job is completed.

## Worker

The worker does the browsing. It controls a Chrome instance using [brozzler](https://github.com/internetarchive/brozzler). `app.py` contains the main loop, `browse.py` contains the browsing code, `tracker.py` handles communication with the tracker, and `meta.py` contains the version. **The version MUST be updated whenever the worker code is changed so that if a version is broken in some way, the affected jobs can be easily discovered.**

## Uploader

Uploads WARC files to the target. Relies on filename parsing to get certain information without parsing the WARC file.

# Target

Finished WARC files (ones not ending in .open) are uploaded to an rsync target by the uploader. This would generally run [ateam-airsync](https://github.com/Fusl/ateam-airsync/) combined with whatever software to pack and upload IA items.