# Building Intelligent Recommendation Systems: Machine Learning Integration with Java REST Frameworks

**Combined topics:** A04 + A23  
**Course:** Vistula University — Team Project – IT  

## Authors

- **Tomas Parusov** — Student ID: **73495**
- **Daniyar Tolubaev** — Student ID: **73588**

> Contribution note: this is a shared team artefact. Before submission, update this section so that each contribution matches the real work and Git history of each team member. Do not claim work that a member did not perform.

## Submission links — complete before Platon submission

- GitHub repository: `ADD_YOUR_INDIVIDUAL_GITHUB_REPOSITORY_URL`
- YouTube recording (unlisted is acceptable): `ADD_SHARED_YOUTUBE_VIDEO_URL`
- Editable PowerPoint: `ADD_DIRECT_GITHUB_PPTX_URL`
- PDF viewing copy: `presentation.pdf`

Each student must publish a complete copy of the shared repository under their own course GitHub account and submit their own repository URL, the shared YouTube URL and the direct PPTX URL in Platon. The same shared slides and recording may be used by both students.

## Learning objectives

After watching the lecture, a viewer should be able to:
1. Explain the content-based recommendation pipeline and its limitations.
2. Describe TF-IDF features and cosine similarity at a practical level.
3. Design a consistent REST contract for a small catalogue service.
4. Compare the programming models of Spring Boot, Quarkus, Micronaut and Javalin.
5. Run the provided examples and verify common success and error scenarios.
6. Explain how a model-serving service can be integrated into a larger application architecture.

## Contents

1. Machine Learning foundations and feature representation.
2. Content-based, collaborative and hybrid recommendation methods.
3. TF-IDF, cosine similarity, candidate filtering and evaluation metrics.
4. REST fundamentals and the shared Book API contract.
5. Four independently runnable Java implementations: Spring Boot, Quarkus, Micronaut and Javalin.
6. A working FastAPI + scikit-learn recommendation service with a browser interface and SQLite persistence.
7. Testing, reproducibility, security, deployment trade-offs and limitations.

## Repository structure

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
  (add real screenshots and an architecture export before submitting)
```

## Prerequisites

- JDK 21
- Apache Maven 3.9 or newer
- Python 3.11 or newer
- pip

The Java projects pin explicit dependency versions in their `pom.xml` files for reproducibility. These are demonstration versions, not a claim that they are the newest versions available. Check compatibility in your environment before recording.

## Run the four Java REST examples

Each project is independent and uses in-memory storage. Start them in separate terminals, or start them one by one to demonstrate each framework.

| Framework | Directory | Port | Run command |
|---|---|---:|---|
| Spring Boot | `examples/spring-boot` | 8081 | `mvn spring-boot:run` |
| Quarkus | `examples/quarkus` | 8082 | `mvn quarkus:dev` |
| Micronaut | `examples/micronaut` | 8083 | `mvn mn:run` |
| Javalin | `examples/javalin` | 8084 | `mvn exec:java` |

Before running a service, build it from its directory with `mvn clean package`. The first build may download dependencies.

### Shared Book API contract

- `GET /api/books` — list books (200)
- `GET /api/books/{id}` — retrieve one book (200 or 404)
- `POST /api/books` — create a book (201; blank title/author rejected)
- `PUT /api/books/{id}` — replace a book (200 or 404)
- `DELETE /api/books/{id}` — delete a book (204 or 404)

Example JSON body:

```json
{"title":"New title","author":"Author name"}
```

### Verify the four Java implementations

With all four services running:

- Linux/macOS/Git Bash: `bash tests/verify-frameworks.sh`
- Windows PowerShell: `./tests/verify-frameworks.ps1`

The shared script performs a create/read/update/delete and not-found smoke test against ports 8081–8084. It does not replace framework-specific unit/integration tests.

## Run the A23 recommendation service

```bash
cd examples/recommendation-service
python -m venv .venv
# Windows PowerShell: .venv\\Scripts\\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

Open <http://127.0.0.1:8000/>. Rate one or more books from 1 to 5. Ratings of 4 and 5 contribute to the user's positive content profile. The recommendation endpoint excludes books already rated and ranks the remaining catalogue by cosine similarity. Interactions are stored in SQLite at `data/recommender.sqlite3` by default.

### Recommendation API

- `GET /health`
- `GET /api/books`
- `GET /api/books/{book_id}`
- `POST /api/users/{user_id}/interactions` with `{"book_id":4,"rating":5}`
- `GET /api/users/{user_id}/interactions`
- `GET /api/recommendations/{user_id}?limit=5`

### Python tests

```bash
cd examples/recommendation-service
pytest -q
```

The included tests cover catalogue lookup, unknown items, rating validation, persisted interactions and personalized recommendation behaviour.

## Architecture note

The four Java projects are independent A04 alternatives implementing the same Book API contract. The A23 recommendation service is a separate Python model-serving example. The presentation explains how a Java backend can call a model service through an internal REST client, but the four Java comparison examples do **not** currently proxy requests to the Python service. This separation is intentional so that each assigned topic can be demonstrated clearly without falsely claiming an integration that is not implemented.

## Important limitations

- Java Book APIs use in-memory storage, as permitted for the A04 four-framework comparison. Their data resets on restart.
- The recommendation service persists ratings in SQLite, but the catalogue is a small hand-curated sample.
- The recommendation model is content-based TF-IDF plus cosine similarity. It is not a collaborative-filtering model and does not use a large real-world interaction dataset.
- Similarity values are not probabilities and should not be presented as measured user satisfaction.
- The demo has no authentication and must not be exposed publicly without additional security controls.
- Do not claim that one framework is faster without a controlled, documented benchmark.

## Validation status in this prepared bundle

- Python recommendation-service tests: **4 passed** in the local preparation environment.
- Slide deck: exported and visually reviewed as a 48-slide PDF; 48 PowerPoint speaker-note pages are embedded.
- Speaker script: 7,615 words of notes, matching the PPTX, plus a time-coded 120-minute recording plan. The remaining runtime is allocated to genuine code walkthroughs and live application demonstrations.
- Maven/Java build verification: **not run in this preparation environment because Maven is not installed here**. Run `mvn clean package` inside each Java directory on a machine with JDK 21 and Maven before recording/submission. Fix any local dependency or compiler issue and keep the actual build output as evidence.

## Evidence to add before submission

- Real screenshots of each of the four Java services returning responses (the `doc/screenshots/` folder contains a checklist, not fabricated images).
- Real screenshot of the BookMatch browser UI after ratings and recommendations.
- Example JSON responses captured from the running local Python service are included in `doc/evidence/`.
- Terminal output from `tests/verify-frameworks.*` and `pytest -q`.
- A screenshot demonstrating that a rating remains after restarting the Python service.
- GitHub commit / PR history showing each member's actual contribution.
- YouTube recording URL and direct editable PPTX URL in this README and in Platon.

## References

See [references.md](references.md) for official framework and scikit-learn documentation.
