# VoxyTwitch

Twitch event gateway.

## Database standard

PostgreSQL **19 is the required database major version** for VoxyTwitch across local development, CI and production containers. The planned deployment model is an embedded PostgreSQL 19 instance inside the Pelican/Pterodactyl container, with the database kept private and its data directory persisted across restarts and upgrades.

Redis is not part of the baseline architecture. Database migrations, event deduplication and durable delivery state will use PostgreSQL.

## License

Apache-2.0. See [LICENSE](LICENSE).
