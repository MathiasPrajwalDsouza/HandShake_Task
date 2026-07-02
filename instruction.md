# Log Report

## Task

An Apache-style access log named `access.log` is available in the working directory.

Analyze the log and generate a JSON summary report.

The report **must** be written to the following location:

```
/app/report.json
```

## Required Output Format

The output file must be a valid JSON object containing exactly these keys:

```json
{
	"total_requests": <integer>,
	"unique_ips": <integer>,
	"top_path": "<string>"
}
```

### Field Definitions

- **total_requests** — The total number of HTTP requests contained in `access.log`.
- **unique_ips** — The number of distinct client IP addresses that appear in `access.log`.
- **top_path** — The request path (for example, `/index.html`) that appears most frequently in the log.

## Success Criteria

Your solution is considered correct only if all of the following are true:

1. Create the file `/app/report.json`.
2. The file contains valid JSON.
3. The JSON object contains the key `total_requests`, and its value equals the total number of requests in `access.log`.
4. The JSON object contains the key `unique_ips`, and its value equals the number of unique client IP addresses in `access.log`.
5. The JSON object contains the key `top_path`, and its value equals the most frequently requested request path in `access.log`.

## Notes

- Read the existing `access.log` file.
- Count every non-empty log entry as one request.
- Determine unique IP addresses from the first field of each log entry.
- Determine the most frequently requested request path from the HTTP request portion of each log entry.
- If multiple request paths are tied for the highest frequency, return any one of the tied paths.
- Do not modify `access.log`.
- No additional output files are required.
- Console output is optional and is not evaluated.
- The verifier checks only the contents of `/app/report.json` against the success criteria above.
