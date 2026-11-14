11/12/26
* Added backend service to create query URL and send GET request
    * Extended `SearchRequestService` to convert the planner's library search URL into the Primo JSON API URL, send the GET request with connection and read timeouts, and parse the response into `Source` records
* Added formal display of frontend results (links, abstracts, authors)
    * Added a `renderSources()` function to `index.html` that lists each source's title, authors, year, journal, abstract, and link, so students can read and open results directly
* Added loading feature on submit button
    * Added a loading spinner to the search button in `index.html`. It shows while the request runs, since the AI and library calls take several seconds
* Linked Groq API call to the backend to generate queries from the thesis and reason
    * Called `QueryPlanner` from `SearchRequestService.create()` so the thesis and reason become a boolean search query
