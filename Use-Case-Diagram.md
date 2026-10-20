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