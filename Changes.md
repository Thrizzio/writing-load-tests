$ curl -o /dev/null -s \
-w "\nTime: %{time_total}s\nSize: %{size_download} bytes\n" \
http://localhost:3001/api/quotes/unpaginated

Time: 0.005985s
Size: 140537 bytes


$ curl -o /dev/null -s \
-w "\nTime: %{time_total}s\nSize: %{size_download} bytes\n" \
"http://localhost:3001/api/quotes?page=1&limit=20"

Time: 0.007822s
Size: 2851 bytes


$ curl -X POST http://localhost:3001/api/favorites \
-H "Content-Type: application/json" \
-d '{"quoteId":1}' \
-o /dev/null -s \
-w "\nTime: %{time_total}s\n"

Time: 0.347560s



$ curl "http://localhost:3001/api/quotes?page=999&limit=20"
{"currentPage":999,"totalPages":51,"total":1000,"hasNextPage":false,"hasPrevPage":true,"data":[]}


# Investigation Notes

## Manual Testing

### GET /api/quotes/unpaginated

* Large payload returned.
* Approximately 1000 quotes included in response.
* Response size significantly larger than paginated endpoint.

### GET /api/quotes?page=1&limit=20

* Returned only 20 quotes.
* Included pagination metadata.
* Much smaller payload size.

### POST /api/favorites

* Endpoint accepted JSON body.
* Successfully returned a response.

## Potential Issues Observed

* [ ] Missing CORS headers
* [ ] Incorrect totalPages calculation
* [ ] Invalid page numbers accepted
* [ ] Missing input validation on POST endpoint
* [ ] Performance degradation under load

## Notes

Further investigation was completed using Artillery load testing.
Any performance bottlenecks or unexpected behavior are documented in LOAD_TEST.md.
