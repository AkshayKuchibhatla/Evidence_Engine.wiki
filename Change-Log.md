11/05/26
* Added the database and AI layers
    * `schema.sql` and `SearchRequestRepository` store each request as a row in the `search_requests` table. `GroqClient`, `QueryPlanner` and `SourceRanker` make up the AI package
    * Sprint 1 use case revision, which added Rewrite Search Queries ([#17](https://github.com/AkshayKuchibhatla/Evidence_Engine/issues/17)) and Store Search Request and Results ([#24](https://github.com/AkshayKuchibhatla/Evidence_Engine/issues/24))

11/12/26
* Added backend service to create query URL and send GET request
    * Extended `SearchRequestService` to convert the planner's library search URL into the Primo JSON API URL, send the GET request with connection and read timeouts, and parse the response into `Source` records
* Added formal display of frontend results (links, abstracts, authors)
    * Added a `renderSources()` function to `index.html` that lists each source's title, authors, year, journal, abstract, and link, so students can read and open results directly
* Added loading feature on submit button
    * Added a loading spinner to the search button in `index.html`. It shows while the request runs, since the AI and library calls take several seconds
* Linked Groq API call to the backend to generate queries from the thesis and reason
    * Called `QueryPlanner` from `SearchRequestService.create()` so the thesis and reason become a boolean search query

11/19/26
* Added database capability to `SearchRequestService`
    * Changed the previous code of `SearchRequestService`, which simply stored past searches in a temporary store object on the stack, to instead store them in an H2 database.

12/02/26
* AI now returns multiple search queries and gives the thesis more weight than the reason
    * `QueryPlanner` returns up to 3 queries (thesis only, thesis plus reason, thesis in different words) instead of one list of words. The prompt says the thesis is the main topic and the reason only narrows it
    * `SearchRequestService` searches the library once per query and merges the results without duplicates. `SearchRequest.withPlans` saves all queries and the library link of the first one
    * Identified: while testing results, we saw the AI skewed toward the reason and that one query was too narrow
* Sources are now ranked by how related they are to the user input