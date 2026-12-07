# Log Analyzer

Individual project for the Advanced Programming Methods course, academic year 2026-2027.

- **Author:** >>> Your Full Name <<<
- **Group:** >>> Your Group <<<
- **Topic:** 9 – Log Analyzer
- **Language:** TypeScript (Node 22, Express)

## Description

A small web service that receives log files, parses them line by line and reports the periods in which many errors piled up. It supports filtering entries by level and time interval, global statistics, and alert detection. All data is kept in memory.

A log line has a fixed format:

```
2026-03-14 09:31:07 ERROR Connection refused
```

That is: date, time, level and message, separated by single spaces. The valid levels are `DEBUG`, `INFO`, `WARN` and `ERROR`.

## Rules

- Lines that do not match the format are ignored and counted in `ignored`, without causing an error.
- An unknown level makes the line invalid.
- An alert is reported as `{"start", "end", "error_count"}`, where `start` is the time of the first error in the window.
- Alerts do not overlap: after a window has generated an alert, the analysis continues from the first error after the end of that window.
- The window is inclusive at both ends: an error occurring exactly T minutes after the window's first error is counted in the same window.

**Parameters:** K = 5 errors within a window of T = 10 minutes

## Technologies

TypeScript on Node 22, with Express. Tests are written with Vitest. The image is built and published to GitHub Container Registry by GitHub Actions.

## Running

With Docker:

```
docker build -t map-proiect .
docker run -d -p 8080:8080 map-proiect
```

Without Docker:

```
npm ci
npm run build
npm start
```

The application listens on port 8080. Verify with:

```
curl http://localhost:8080/health
curl http://localhost:8080/version
```

## Testing

```
npm ci
npm test
```

## Implemented Routes

| Route | Method | Description |
|---|---|---|
| `/health` | GET | Service status |
| `/version` | GET | Version and the commit the image was built from |
| `/` | GET | Landing page |
| `/reset` | POST | Clears the in-memory data |
| `/logs` | POST | Uploads a log (`{"content"}`); returns `{"accepted","ignored"}` |
| `/entries` | GET | Lists entries, filtered by `level`, `from`, `to`, in chronological order |
| `/stats` | GET | Total, count per level, first and last timestamp |
| `/alerts` | GET | Intervals with at least K `ERROR` lines within T minutes |

## Implementation Decisions

1. **Strict line parsing.** Each line is matched against a single fixed pattern; anything that does not match, or has an unknown level, is counted as ignored. This keeps one bad line from rejecting a whole upload.
2. **Non-overlapping alert windows.** Alerts are found with a single pass over the chronologically sorted `ERROR` entries: when a window reaches K errors, an alert is emitted and the scan resumes after the end of that window. The window end is inclusive.
3. **In-memory storage.** Entries are stored in a list with sequential integer ids starting at 1. `/reset` empties the list and restarts the numbering from 1.