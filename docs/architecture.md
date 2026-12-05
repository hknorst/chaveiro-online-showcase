# Architecture

The documented architecture assigns artwork generation to OpenAI, with manufacturing constraints in the generation brief. The browser handles vectorization, 3D geometry, preview, configuration and export. A FastAPI backend is intended to manage authentication, subscriptions, credits and API access; PostgreSQL and MinIO are designated for structured records and artwork/files respectively. This describes the documented design, not a verified deployed SaaS.

[Back to case](../README.md)
