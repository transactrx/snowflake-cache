# Changelog

## v0.1.2

- Skip stream registration when the monitored table already appears in `CACHE_LOG`. Restarts preserve unconsumed changes and avoid forcing other caches to reload.
