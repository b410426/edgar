## Parent

#1

## What to build

Provide a real public-web search tool that the 辯論資料助理 can use. Given a query, it returns a bounded list of result titles, URLs, and snippets. Empty results, unavailable network, timeouts, rate limits, and malformed responses produce explicit Chinese errors. The tool never invents search results and never modifies project data.

## Acceptance criteria

- [ ] The tool is discoverable and executable through the existing project tool mechanism.
- [ ] A normal query returns bounded, structured result data containing titles, valid HTTP/HTTPS URLs, and snippets.
- [ ] Network failure, timeout, rate limiting, malformed responses, and empty results are reported explicitly without fabricated results.
- [ ] Requests use explicit timeouts and fit within the tool execution limit.
- [ ] The tool contains no credentials, machine-specific paths, or data-modifying behavior.
- [ ] External behavior is exercised through the existing real tool-execution seam, including success and failure cases.
