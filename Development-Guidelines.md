# Replayable Source

# Idempotent Pipeline
* One can run a data pipeline multiple times with the same input, and the output will not change i.e, it will not create any duplicates or schema changes.
* For idempotency to work, we need replayable sources and an overwritable sink

# Self healing Pipeline
* the next pipeline run will “catch up” all the unprocessed data when an error occurs during a run.