# Use Case Diagram
 
![Evidence Engine use case diagram](images/use_case_diagram.png)

Evidence Engine helps college students find scholarly evidence for the reasons in their papers. The diagram shows one primary actor (the student) and three supporting actors (external systems Evidence Engine relies on), along with six use cases. The main goal, **Find Supporting Sources**, is refined with two `«include»` relationships and one `«extend»` relationship.
 
## Actors
 
| Actor | Type | Description |
|---|---|---|
| Student | Primary | A college student writing a research paper who has a thesis and a supporting reason, and needs scholarly sources to back that reason up. |
| GMU Login Service | Supporting (external system) | George Mason University's sign-in service. It verifies the student's NetID so Evidence Engine can access the GMU library on their behalf. |
| GMU Research Databases | Supporting (external system) | The scholarly databases available through GMU's library. They receive the agent's searches and return articles. |
| AI Model Service | Supporting (external system) | The AI model that powers the agent. It turns the student's thesis and reason into search queries, reads articles, judges evidence, and selects quotes. |
 
## Use Cases
 
### UC1: Connect GMU Library Account
 
- **Actors:** Student, GMU Login Service
- **Description:** The student links their GMU library access to Evidence Engine so the agent can reach articles that GMU subscribes to.
- **Basic flow:**
  1. The student selects "Connect GMU Library."
  2. Evidence Engine opens the GMU sign-in window.
  3. The student signs in with their NetID.
  4. The GMU Login Service confirms the sign-in.
  5. Evidence Engine saves the session and shows a "Connected" status.
- **Alternate flow:** If the saved session expires, Evidence Engine asks the student to sign in again before their next search.
### UC2: Find Supporting Sources
 
- **Actors:** Student
- **Description:** The student enters their paper's thesis and one supporting reason and receives up to 10 scholarly sources, each with one quote that supports the reason.
- **Precondition:** The student has connected their GMU library account (UC1).
- **Basic flow:**
  1. The student enters their thesis and one reason.
  2. The student submits the request, and Evidence Engine shows that the search is in progress.
  3. The agent searches the research databases (UC3, included).
  4. The agent evaluates the articles and extracts quotes (UC4, included).
  5. Evidence Engine displays up to 10 sources, each with its title, authors, publication, one quote, and a link to the full article.
- **Relationships:** Includes UC3 and UC4. Extended by UC5.
### UC3: Search Research Databases
 
- **Actors:** GMU Research Databases, AI Model Service
- **Description:** The agent turns the student's thesis and reason into search queries using the terms researchers use, runs them against GMU's research databases, and refines and repeats its searches until it has enough candidate articles.
- **Relationship:** Included by UC2. Every request to find sources requires this step.
### UC4: Evaluate Sources and Extract Quotes
 
- **Actors:** AI Model Service
- **Description:** The agent reads the articles returned by the search, judges whether each one supports the student's reason and thesis, ranks them, keeps up to 10 of the strongest, and pulls one supporting quote from each.
- **Relationship:** Included by UC2. Every request to find sources requires this step.
### UC5: Report Insufficient Evidence
 
- **Actors:** None directly (the result is shown to the Student through UC2)
- **Description:** If the agent finds no sources with enough evidence to support the reason, Evidence Engine tells the student it could not find sufficient evidence, so they can revise or replace that reason before spending more time on it.
- **Relationship:** Extends UC2 at the point where results are displayed.
- **Condition:** No sources with sufficient evidence were found.
### UC6: View Search History
 
- **Actors:** Student
- **Description:** The student views a list of their past searches, each showing the thesis, reason, and date, and can open any of them to see the sources and quotes that were returned.
## Relationships Used
 
- **`«include»`:** UC2 (Find Supporting Sources) always includes UC3 (Search Research Databases) and UC4 (Evaluate Sources and Extract Quotes). These steps happen every time a student asks for sources, so they are separated into their own use cases to show the main parts of the agent's work.
- **`«extend»`:** UC5 (Report Insufficient Evidence) extends UC2 only under a specific condition: when no sources with sufficient evidence are found. In the normal case, UC2 ends by displaying sources and UC5 does not happen.

# Revised Use Case Diagram Sprint 1
<img width="800" height="600" alt="revised_use_case_diagram_sprint1" src="https://github.com/user-attachments/assets/3349667b-a8f5-4b44-9b9d-cc79ee998c6e" />

The diagram above is the revised version. Blue use cases are being built in Sprint 1, gray dashed use cases are planned for later sprints, and the badges mark use cases that are new or changed. Three use cases are new in Sprint 1: **Submit Search Request**, where the student sends a thesis and reason that the system accepts and logs ([#16](https://github.com/AkshayKuchibhatla/Evidence_Engine/issues/16)); **Rewrite Search Queries**, where the AI model turns the thesis and reason into scholarly search queries ([#17](https://github.com/AkshayKuchibhatla/Evidence_Engine/issues/17)); and **Store Search Request and Results**, which saves each request and its results in a database ([#24](https://github.com/AkshayKuchibhatla/Evidence_Engine/issues/24)). Three use cases changed: **Find Supporting Sources** ([#6](https://github.com/AkshayKuchibhatla/Evidence_Engine/issues/6)) now includes the new use cases as steps of its flow, **Search Research Databases** now runs queries through a connector to a GMU database ([#18](https://github.com/AkshayKuchibhatla/Evidence_Engine/issues/18)), and **Connect GMU Library Account** ([#4](https://github.com/AkshayKuchibhatla/Evidence_Engine/issues/4)) moved to a later sprint so Sprint 1 can focus on the core search pipeline. **Evaluate Sources and Extract Quotes** ([#19](https://github.com/AkshayKuchibhatla/Evidence_Engine/issues/19) to [#22](https://github.com/AkshayKuchibhatla/Evidence_Engine/issues/22)), **Report Insufficient Evidence** ([#11](https://github.com/AkshayKuchibhatla/Evidence_Engine/issues/11)), and **View Search History** ([#5](https://github.com/AkshayKuchibhatla/Evidence_Engine/issues/5)) remain planned for later sprints.
