# Building Intelligent Recommendation Systems: Machine Learning Integration with Java REST Frameworks

**Combined topics:** A04 + A23  
**Course:** Vistula University — Team Project – IT

## Authors

- **Tomas Parusov** — Student ID: **73495**
- **Daniyar Tolubaev** — Student ID: **73588**

**Contribution note:** This is a shared team project. Each student's individual contribution should be represented accurately through the actual work completed and GitHub commit / Pull Request history.

## Submission Links

- **GitHub repository:** `https://github.com/vistula-team-project-73495/Building-Intelligent-Recommendation-Systems`
- **YouTube recording:** `https://youtu.be/wxEd3mRsttE`
- **Editable PowerPoint:** `https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fraw.githubusercontent.com%2Fvistula-team-project-73495%2FBuilding-Intelligent-Recommendation-Systems%2Frefs%2Fheads%2Fmain%2Fpresentation.pptx&wdOrigin=BROWSELINK`
- **PDF presentation:** `https://github.com/vistula-team-project-73495/Building-Intelligent-Recommendation-Systems/blob/main/presentation.pdf`

Each student must publish a complete copy of the shared repository under their own course GitHub account and submit their own repository URL, the shared YouTube video URL, and the direct PowerPoint URL in Platon.

The same shared presentation and recording may be used by both students.

## Learning Objectives

After watching the lecture, viewers should be able to:

1. Explain the content-based recommendation pipeline and its limitations.
2. Describe TF-IDF features and cosine similarity at a practical level.
3. Design a consistent REST contract for a small catalogue service.
4. Compare the programming models of Spring Boot, Quarkus, Micronaut and Javalin.
5. Run the provided examples and verify common success and error scenarios.
6. Explain how a model-serving service can be integrated into a larger application architecture.

## Project Contents

1. Machine Learning foundations and feature representation.
2. Content-based, collaborative and hybrid recommendation methods.
3. TF-IDF, cosine similarity, candidate filtering and evaluation metrics.
4. REST fundamentals and the shared Book API contract.
5. Four independently runnable Java implementations: Spring Boot, Quarkus, Micronaut and Javalin.
6. A working FastAPI + scikit-learn recommendation service with a browser interface and SQLite persistence.
7. Testing, reproducibility, security, deployment trade-offs and limitations.

## Repository Structure

```text
presentation.pptx
presentation.pdf
speaker_script.docx
speaker_script.md
README.md
references.md
recording_plan.md
video-production-guide.md
scripts/
  build_deck.js
  slides_content.json
examples/
  spring-boot/
  quarkus/
  micronaut/
  javalin/
  recommendation-service/
tests/
  verify-frameworks.sh
  verify-frameworks.ps1
doc/
  screenshots/
  evidence/
```

## Prerequisites

- JDK 21
- Apache Maven 3.9 or newer
- Python 3.11 or newer
- pip

The projects were tested using JDK 21, Apache Maven 3.10.2 and Python 3.12.3.

The Java projects use explicit dependency versions in their `pom.xml` files for reproducibility. These are demonstration versions, not a claim that they are the newest versions available.

## Running the Four Java REST Examples

Each project is independent and uses in-memory storage. Start them in separate terminals, or start them one by one to demonstrate each framework.

| Framework | Directory | Port | Run command |
|---|---|---:|---|
| Spring Boot | `examples/spring-boot` | 8081 | `mvn spring-boot:run` |
| Quarkus | `examples/quarkus` | 8082 | `mvn quarkus:dev` |
| Micronaut | `examples/micronaut` | 8083 | `mvn mn:run` |
| Javalin | `examples/javalin` | 8084 | `mvn exec:java` |

Before running a service, build it from its directory:

```bash
mvn clean package
```

The first build may download dependencies.

### Shared Book API Contract

- `GET /api/books` — list books (200)
- `GET /api/books/{id}` — retrieve one book (200 or 404)
- `POST /api/books` — create a book (201; blank title/author rejected)
- `PUT /api/books/{id}` — replace a book (200 or 404)
- `DELETE /api/books/{id}` — delete a book (204 or 404)

Example JSON request body:

```json
{
  "title": "New title",
  "author": "Author name"
}
```

### Verify the Four Java Implementations

With all four services running:

**Linux/macOS/Git Bash:**

```bash
bash tests/verify-frameworks.sh
```

**Windows PowerShell:**

```powershell
./tests/verify-frameworks.ps1
```

The shared script performs create, read, update, delete and not-found smoke tests against ports 8081–8084.

All four framework implementations passed the shared CRUD and 404 verification checks in the local Windows test environment.

These smoke tests do not replace framework-specific unit or integration tests.

## Running the A23 Recommendation Service

Navigate to the recommendation service directory:

```bash
cd examples/recommendation-service
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it:

**Windows PowerShell:**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the application:

```bash
uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

Open the application in a browser:

`http://127.0.0.1:8000/`

Rate one or more books from 1 to 5. Ratings of 4 and 5 contribute to the user's positive content profile.

The recommendation endpoint excludes books already rated and ranks the remaining catalogue by cosine similarity. Interactions are stored in SQLite at `data/recommender.sqlite3` by default.

### Recommendation API

- `GET /health`
- `GET /api/books`
- `GET /api/books/{book_id}`
- `POST /api/users/{user_id}/interactions` with `{"book_id":4,"rating":5}`
- `GET /api/users/{user_id}/interactions`
- `GET /api/recommendations/{user_id}?limit=5`

### Python Tests

From the recommendation service directory:

```bash
pytest -q
```

**Test result: 4 passed.**

The included tests cover catalogue lookup, unknown items, rating validation, persisted interactions and personalized recommendation behaviour.

## Architecture Note

The four Java projects are independent A04 alternatives implementing the same Book API contract.

The A23 recommendation service is a separate Python model-serving example.

The presentation explains how a Java backend can call a model service through an internal REST client, but the four Java comparison examples do **not** currently proxy requests to the Python service.

This separation is intentional: each assigned topic can be demonstrated clearly without claiming an integration that has not been implemented.

## Important Limitations

- Java Book APIs use in-memory storage. Their data resets on restart.
- The recommendation service persists ratings in SQLite, but the catalogue is a small hand-curated sample.
- The recommendation model uses content-based TF-IDF and cosine similarity. It is not a collaborative-filtering model and does not use a large real-world interaction dataset.
- Similarity values are not probabilities and should not be presented as measured user satisfaction.
- The demonstration has no authentication and must not be exposed publicly without additional security controls.
- No claim is made that one framework is faster without a controlled, documented benchmark.

## Validation Status

The following checks were completed in the local test environment:

- **Python recommendation-service tests:** 4 passed.
- **Spring Boot:** Maven build successful; API checks passed.
- **Quarkus:** Maven build successful; API checks passed.
- **Micronaut:** Maven build successful; API checks passed.
- **Javalin:** Maven build successful; API checks passed.
- **Shared Java contract tests:** CRUD and 404 checks passed for all four services.
- **Presentation:** 48 slides exported and visually reviewed as a PDF.
- **Speaker notes:** 48 PowerPoint speaker-note sections embedded.
- **Speaker script:** approximately 7,615 words, aligned with the presentation.
- **Screenshots:** real application and testing screenshots saved in `doc/screenshots/`.

The 83-minute lecture plan allocates time to theory, code walkthroughs and live application demonstrations. The final recording should be checked to ensure its actual duration and content meet the course requirements.

## Evidence

The repository includes screenshots documenting:

- Spring Boot API responses.
- Quarkus API responses.
- Micronaut API responses.
- Javalin API responses.
- BookMatch browser interface and recommendations.
- Recommendation API response.
- Shared framework contract test results.

Additional evidence may include:

- Terminal output from `tests/verify-frameworks.ps1` and `pytest -q`.
- A screenshot demonstrating that a rating remains after restarting the Python service.
- GitHub commit and Pull Request history showing each member's actual contribution.
- Final YouTube recording URL and direct editable PowerPoint URL.

## References

See [references.md](references.md) for official framework and scikit-learn documentation.
