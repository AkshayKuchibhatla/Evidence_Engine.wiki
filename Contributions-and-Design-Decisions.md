## Contributions
| Piece | Implemented by | Based on |
|---|---|---|
| `SearchController`, `SearchRequest`, `SearchRequestDto`, `SearchRequestService` | David (50%), Akshay (50%) | Conceptual class diagram, target architecture |
| `SearchService`, `settings` | Akshay | Sprint 1 storyboard |
| `EvidenceEngineApplication` | David | Target architecture |
| `schema.sql`, `SearchRequestRepository` | Sean | Target architecture |
| `pom.xml` | David (75%), Sean (25%) | Technology used |
| `application.properties` | Akshay (33%), David (33%), Sean (33%)  | Target architecture |
| `AiConfig`, `AiException`, `GroqClient`, `Json`, `QueryPlan`, `QueryPlanner` | Abinash | Use case diagram, target architecture |
| `RankedSource`, `RankingResult`, `Source`, `SourceRanker` | Abinash (50%), Yinglin (50%) | Use case diagram |
| `webpage.html` | Yinglin | Sprint 1 Storyboard |

## Design Decisions
- **Layered architecture (controller, service, repository).** Teammates could build the page, the AI layer, and the database at the same time without editing the same files.
- **H2 file database with two tables.** Requests and their sources are separate, so a saved search can be shown again exactly as it first appeared, and it survives a server restart.
- **Use GMU's Primo JSON API directly.** It returns titles, authors, abstracts, and links without scraping web pages.
- **Several queries per search, thesis first.** One narrow query missed relevant articles. The thesis is the main topic, so every query is built around it and the thesis-only results are shown first.
- **Mock mode.** The project runs without an API key, so teammates can work without sharing a secret.

## Design Diagrams
[Link (can be found in our repo)](https://github.com/AkshayKuchibhatla/Evidence_Engine/tree/main/docs/diagrams)