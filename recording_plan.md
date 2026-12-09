# Recording plan — 120-minute advanced lecture

The course brief requires a minimum 120-minute recording for the advanced track. The PowerPoint has full speaker notes for all 48 slides. The narrated notes are approximately 7,600 words; the rest of the planned runtime is filled with visible source-code walkthroughs, actual application starts, API requests, test output and the browser demonstration. Do not leave blank music or artificial waiting time to reach the threshold. Show genuine technical work and explain it.

| Time | Slides | Segment | On-screen activity |
|---|---:|---|---|
| 00:00–05:00 | 1–4 | Opening and combined scope | Introduce both topics and the BookMatch scenario. |
| 05:00–17:00 | 5–8 | ML foundations | Explain model, pipeline, features and learning settings. |
| 17:00–29:00 | 9–16 | Recommendation methods | Compare content-based, collaborative and hybrid methods; explain cold start, TF-IDF and cosine similarity. |
| 29:00–37:00 | 17–19 | Evaluation and responsible use | Discuss held-out data, ranking metrics, feedback loops and privacy. |
| 37:00–45:00 | 20–24 | Architecture and REST contract | Trace the request flow and compare the shared endpoints. |
| 45:00–58:00 | 25–27 | Spring Boot | Show POM, application class, controller, service, request DTO, build/run and HTTP checks. |
| 58:00–71:00 | 28–30 | Quarkus | Show extensions, resource, CDI service, build/run and HTTP checks. |
| 71:00–84:00 | 31–33 | Micronaut | Show annotation processing, controller, service, build/run and HTTP checks. |
| 84:00–97:00 | 34–36 | Javalin and framework comparison | Show route configuration, context handlers, validation, build/run and common contract. |
| 97:00–110:00 | 37–40 | A23 live application demo | Start FastAPI, open the UI, rate books, inspect SQLite-backed interactions, restart service and request recommendations again. |
| 110:00–117:00 | 41–46 | Testing, reproducibility and boundaries | Run shared framework smoke test and pytest; show error cases, README, ports and security limitations. |
| 117:00–120:00 | 47–48 | Conclusion and references | Summarize findings and show references. |

## Preparation checklist for the recording

1. Install JDK 21, Maven 3.9+, Python 3.11+ and dependencies before recording.
2. Build all four Java projects before the recording so dependency downloads do not consume the video time. Then run each service and show its real output.
3. Start the four Java services on ports 8081–8084 or start them sequentially. Run the shared test script only when all four are available.
4. Start the Python service on port 8000. Use a demo user such as `student-1` and sample ratings only.
5. Capture real screenshots and terminal output. Never substitute AI-generated UI mockups for application evidence.
6. Add the final YouTube URL, GitHub repository URL and direct PPTX URL to README.md and submit all three links individually in Platon.

## Suggested voice settings

- English (neutral US accent), professional academic delivery.
- Aim for approximately 105–115 words per minute for the explanatory portions.
- Use clear pauses between sections and leave the application visible while the relevant request or test is explained.
- The recorded narration and PPTX speaker notes must match. If a slide or demo is changed, update the corresponding notes/script before recording.
