# Exports

Exports deliver your raw event files to your own S3 or GCS bucket.

## Schedules

- **Nightly** — a full day of data, delivered by 04:00 UTC.
- **Live Exports (hourly)** — files delivered within 15 minutes of each hour. Ask support to
  enable hourly delivery for your workspace.

## Path templates

Configure where files land in your bucket using a path template with tokens `{date}`, `{hour}`,
`{workspace}`, and `{dataset}` — for example `plotline/{workspace}/{dataset}/{date}`.

## Troubleshooting

If files stop arriving, check that the bucket policy still grants Plotline's role write access,
then contact support with your workspace ID and the last time files arrived.
