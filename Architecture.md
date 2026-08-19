> [!NOTE]
> This applies to the PostgreSQL rewrite, which has not yet been fully released.

# Tracker

The tracker keeps track of the queue and stores job results. It uses PostgreSQL as the database; see [Database](Database) for more information on its schema.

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

The worker does the browsing. It controls a headless Chrome instance using [brozzler](https://github.com/internetarchive/brozzler). `app.py` contains the main loop, `browse.py` contains the browsing code, `tracker.py` handles communication with the tracker, and `meta.py` contains the version. **The version MUST be updated whenever the worker code is changed so that if a version is broken in some way, the affected jobs can be easily discovered.**

## Uploader

Uploads WARC files to the target. Relies on filename parsing to get certain information without parsing the WARC file.

# Target

The target will probably be removed soon, being replaced with a more generic solution.

Runs [bullseye](https://github.com/TheTechRobo/bullseye).

The three mnbot-specific parts are:

## Verifier

Verifies WARCs by decompressing them and checking them with warc-tiny.

## Packer

Packs verified WARCs into a megawarc.

## Uploader

Uploads old megawarcs to IA.