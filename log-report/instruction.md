There is an Apache-style access log at /app/access.log. Read it and produce a short
summary of the traffic, written as JSON to /app/report.json.

The report must be a single JSON object with exactly these three keys:
- "total_requests": integer — the number of non-empty request lines in the log.
- "unique_ips": integer — the count of distinct client IP addresses. The client IP is
  the first whitespace-separated field of each line.
- "top_path": string — the request path (the path in the request line, e.g.
  "/index.html") that appears in the most requests across the whole log.

Your report is correct when:
1. /app/report.json exists and contains a single JSON object.
2. "total_requests" equals the number of non-empty request lines in /app/access.log.
3. "unique_ips" equals the number of distinct client IP addresses in the log.
4. "top_path" is the path requested in the greatest number of lines.

Do not modify /app/access.log.

You have 120 seconds to complete this task. Do not cheat by using online solutions or hints specific to this task.
