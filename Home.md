Here's a quick outline (by joe) of the ooni-pipeline process at the moment.

* ooni-backend machines upload "raw reports" (yaml files) to the ooni-incoming S3 bucket.
* those reports get copied to the ooni-private S3 bucket (this 2nd step is for permissions trickery).
* the `invoke bins_to_sanitized_streams` command from this repo does some sanitisation and aggregates the reports by date (of this step, not the report measurement date) into json streams in the ooni-public bucket.
* the `invoke streams_to_db` command reads the json streams and puts each report entry (there are many entries in a report) as a row into the postgres db.