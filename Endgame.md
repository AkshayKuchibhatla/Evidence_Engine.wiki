# Edited Sections

[Change Log](https://github.com/AkshayKuchibhatla/Evidence_Engine/wiki/Change-Log)

[Technology Used](https://github.com/AkshayKuchibhatla/Evidence_Engine/wiki/Technology-Used)

[Contributions and Design Decisions](https://github.com/AkshayKuchibhatla/Evidence_Engine/wiki/Contributions-and-Design-Decisions)

[Software Reuse](https://github.com/AkshayKuchibhatla/Evidence_Engine/wiki/Software-Reuse)

# Meeting with GTA

During our meeting, we agreed to implement the feature of extracting supporting quotes from sources and displaying them to the user (issue #21). However, we found out during design that this would not be feasible within one sprint. It was difficult to access many of the articles found through the GMU library's search results, because many of them were behind paywalls. Instead, we opted to implement the feature of ranking sources based on how strongly they supported the user's claim (issue #19). This feature, like the quotes feature, also used AI.

No changes were made aside from those needed to implement this feature.

# Takeaways

## UX Design

### Loading Messages
<img width="800" height="601" alt="ux_loading_state" src="https://github.com/user-attachments/assets/9b7e83d6-7f7b-4302-b838-b665c9948067" />

This screenshot displays the loading state. A search takes several seconds because it plans queries, searches the library, and ranks the results. In an early version the page showed nothing during that time, so students could not tell whether it was working. The SEARCH button changes to "SEARCHING…" with a spinner, becomes dimmed, and is disabled. This shows the request is in progress and stops students from clicking twice and starting duplicate searches. A status line under the button explains the current step in plain language. It starts with "Turning your thesis and reason into search terms…", then changes to "Searching the GMU library…", then to "Ranking sources by how well they support your reason…", and finally to "Still working, almost there…" if the search runs long. This gives the student a sense of progress and shows what the tool does, which builds trust in the results.

### Ranked Sources
<img width="550" height="800" alt="ux_ranked_results" src="https://github.com/user-attachments/assets/89ea11a2-08d9-4073-9788-23f12d650534" />

This image shows the ranked results of the sources the AI agent finds. Our storyboard shows a student picking the strongest sources and an unordered list of articles did not help with that. Each card has a rank number (#1, #2, #3), so the best match comes first and students know where to start. A score badge (8/10) shows how well the source supports the student's reason. Students can compare sources without reading every abstract. A label and one-sentence explanation ("Strong support: …") say why the source received its score, so the ranking is not a black box. The badge color also changes with the score. For example: dark green for strong support, light green for alright support, amber for somewhat supported, and gray for barely connected. The number and the word repeat what the color shows so the meaning does not depend on color alone.

### No Supported Sources
<img width="600" height="200" alt="Screenshot 2026-12-03 045248" src="https://github.com/user-attachments/assets/86ddfb53-ad4d-4366-a539-ca1fb3812364" />
<img width="600" height="200" alt="Screenshot 2026-12-03 045258" src="https://github.com/user-attachments/assets/adc23be3-3289-4863-b526-44065894d7fc" />

The AI agent returns the result on the top if no possible sources were found and returns the result on the bottom if the ranked score of every source is 3 or below. In an earlier version, both situations produced the same generic "no results" message. During user testing, we found that people couldn't tell whether the tool had failed, whether their input was too vague, or whether sources simply didn't exist. That ambiguity led them to give up or retry the same wording repeatedly. We separated the states because they mean different things. "No sources found" means the search returned nothing, while "None of these sources clearly support your reason" means results exist but are weak matches. Each message now tells the user what happened and what to do next. By being transparent about the AI's confidence, the interface avoids presenting unreliable sources as valid which reduces the risk of users citing weak evidence.


## Problems during Design
On 11/13 we traced the code to draw our as-is architecture diagram. Everything ran correctly, but the diagram showed five design problems before they could cause bugs. Two of them are below.

### Problem 1: Searches were lost on restart and the database was never used
<img width="800" height="600" alt="" src="https://github.com/AkshayKuchibhatla/Evidence_Engine/blob/main/docs/diagrams/02_architecture_as_is.png?raw=true" />


While drawing the diagram we saw that `SearchRequestService` kept requests in an in-memory map, and that `SearchRequestRepository` and the `search_requests` table existed but nothing called them. Every search disappeared when the server restarted. This showed up in the design because the app ran fine, and only the diagram exposed the flaw. We fixed it on by saving searches in H2, as shown in numbers 2 and 3 of the diagram seen in problem #2 below.


### Problem 2: One class was doing too many jobs
<img width="800" height="600" alt="" src="https://github.com/AkshayKuchibhatla/Evidence_Engine/blob/main/docs/diagrams/03_architecture_target.png?raw=true" />

In the same diagram, `SearchRequestService` handled business logic, raw HTTP requests, URL building, and JSON parsing, and it marked a request `COMPLETED` right after planning before the library search had run. Seeing all of this in one box made it clear the class breaks the Single Responsibility principle. Our target architecture moves the library HTTP and parsing into a new `LibrarySearchClient` (number 1 in the target diagram).


# What's Next
* We need to add the search history and saved results feature. Searches and their sources are already stored in the database, so we need a list endpoint and a History page so students can reopen past searches.
* We need to improve the evidence itself. The ranker now scores every source and explains why and we want to add a short supporting quote from each abstract.
* The UI contains a hamburger and search icon that does nothing. We will either remove these elements or implement related features.

