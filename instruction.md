Analyze the Apache-style access log located at `/app/access.log` and write the resulting report to `/app/report.json`.

Success criteria:

1. `/app/report.json` must contain a valid JSON object with exactly three keys: `total_requests`, `unique_ips`, and `top_path`. The first two values must be integers, and `top_path` must be a string.
2. `total_requests` must equal the number of non-empty request entries in the complete access log.
3. `unique_ips` must equal the number of distinct client IP addresses appearing in the complete access log.
4. `top_path` must contain the request path that appears more frequently than any other request path in the complete access log.
