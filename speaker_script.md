# Full speaker script

**Title:** Building Intelligent Recommendation Systems: Machine Learning Integration with Java REST Frameworks

**Combined topics:** A04 + A23  
**Presenters:** Tomas Parusov (73495) and Daniyar Tolubaev (73588)  
**Target:** 120-minute advanced-track lecture

> The narration below matches the notes embedded in `presentation.pptx`. The 120-minute recording also includes real screen demonstrations as described in `recording_plan.md`.

## Time-coded recording plan

- **00:00–05:00** — Slides 1–4: Opening and combined scope
- **05:00–17:00** — Slides 5–8: Machine Learning foundations
- **17:00–29:00** — Slides 9–16: Recommendation methods and scoring
- **29:00–37:00** — Slides 17–19: Evaluation, bias and privacy
- **37:00–45:00** — Slides 20–24: Architecture and REST contract
- **45:00–58:00** — Slides 25–27: Spring Boot walkthrough and requests
- **58:00–71:00** — Slides 28–30: Quarkus walkthrough and requests
- **71:00–84:00** — Slides 31–33: Micronaut walkthrough and requests
- **84:00–97:00** — Slides 34–36: Javalin walkthrough and comparison
- **97:00–110:00** — Slides 37–40: Live BookMatch ML application demo
- **110:00–117:00** — Slides 41–46: Tests, reproducibility, deployment and security
- **117:00–120:00** — Slides 47–48: Conclusion and references


## Opening

### Slide 01: Building Intelligent Recommendation Systems

*Machine Learning integrated with Spring Boot, Quarkus, Micronaut and Javalin*

Welcome to this combined technical lecture for topics A04 and A23. The subject is Building Intelligent Recommendation Systems with Machine Learning and Java REST Frameworks. The two assigned topics fit together because they describe different layers of one software product. Machine Learning and recommendation techniques produce personalized choices. A REST backend exposes the catalogue, stores interactions, validates requests and gives clients a stable interface. We will examine four Java frameworks that can implement the same contract: Spring Boot, Quarkus, Micronaut and Javalin. We will also build an educational recommendation service that uses a real TF-IDF content model and cosine similarity. The practical example is a book catalogue. The two presenters are Tomas Parusov, student ID 73495, and Daniyar Tolubaev, student ID 73588. This presentation is a learning artefact, not a claim that one technology is universally best. We will compare programming models, explain trade-offs, run repeatable API scenarios, and identify limitations. The goal is to show how the separate technologies cooperate in a coherent, reproducible application.

### Slide 02: Learning objectives and the 120-minute route

*Theory → architecture → four framework implementations → a working recommendation example*

By the end, viewers should be able to explain a basic recommendation pipeline, distinguish content-based and collaborative filtering, and describe how a REST request travels through a backend. They should be able to recognize the main programming model of each Java framework and explain why identical API contracts are important for a fair comparison. Our route is deliberately practical. We begin with Machine Learning and recommendation concepts, then define the application architecture and API contract. We then study the four frameworks in turn. Finally, we run the recommendation service, save ratings, inspect its recommendations, and review testing and limitations. The lecture is paced for approximately two hours. The recording should include the terminal, browser and API-client demonstrations rather than just showing static slides. Exact runtime depends on narration speed and the time needed to show the commands and responses. The slides contain speaker notes; the notes and the video script should remain aligned when the recording is edited.

## Why combine A04 + A23

### Slide 03: Two assigned topics, one software story

*An intelligent product needs both a recommendation method and a dependable service boundary.*

A23 focuses on classical Machine Learning or recommendation techniques integrated into software. Its advanced demonstration calls for a catalogue recommendation or classification system, a real model or reproducible dataset, a REST prediction or recommendation API, a user-facing interface and persisted results. A04 focuses on a comparative tutorial with four small runnable Java REST examples. The course guidance allows teams to combine complementary proposed topics when they form one coherent presentation. This is a natural combination. A recommender without an application interface is difficult for a user to consume. A REST framework without a meaningful domain example can become an abstract CRUD tutorial. We connect them through a book catalogue. The recommendation algorithm determines which unseen books are similar to the user's positive preferences. REST services expose book data and accept ratings. The browser interface lets the viewer interact with the complete flow. We keep framework comparison separate from model evaluation: framework behaviour is judged with common HTTP scenarios, while recommender behaviour is judged with recommendation-specific criteria.

### Slide 04: The application scenario: BookMatch

*A small, transparent domain makes the algorithm and the backend easy to inspect.*

The demonstration application is called BookMatch. It is intentionally compact: a small catalogue, a few sample users, a rating endpoint and a recommendation endpoint. When a user gives a book a high rating, the system treats the book's text and genres as evidence about that user's interests. It then compares that profile with the descriptions of books the user has not yet rated. The application stores ratings in SQLite so they remain available after the service restarts. A browser page allows the user to rate books and immediately request recommendations. This is an instructional content-based baseline, not a commercial recommender. It does not claim to learn taste from a large population. It is useful because every step is inspectable: source text, TF-IDF vocabulary, vector representation, similarity score, database row and JSON response. A small project that can be explained and reproduced is more valuable for this assignment than a visually impressive but opaque demo.

## Machine Learning foundations

### Slide 05: Artificial Intelligence, Machine Learning and a model

*Machine Learning is one way to implement a task that would otherwise require manually written rules.*

Artificial Intelligence is the broad umbrella. Machine Learning is a family of methods within it. In a rule-based program, a developer explicitly writes decision logic. In a Machine Learning workflow, a method uses examples or input data to construct a model or representation. The distinction does not mean that Machine Learning removes software engineering. A working system still needs input validation, data preparation, versioning, error handling, privacy controls, monitoring and tests. A model is not the whole application. It is one component in a larger system. In BookMatch, the model is a TF-IDF vectorizer fitted on a fixed book catalogue. It converts text into numerical feature vectors. The recommendation layer then measures similarity between a user profile and the catalogue vectors. This model is relatively simple and transparent, which makes it appropriate for a teaching demonstration. We are not claiming to train a deep neural network or to infer human preferences from a large dataset. We are showing a reproducible feature-based method.

### Slide 06: A practical Machine Learning pipeline

*The output is only as reliable as the data and evaluation process behind it.*

A typical Machine Learning workflow begins with data collection. The data must be relevant to the task, permitted for use, and documented. Next comes preparation: removing malformed records, normalizing fields and defining labels or interaction signals. The next step is representation. Algorithms do not understand a book description as a human does; text must be converted into a numerical form. In this example, TF-IDF assigns weights to words and word pairs. The vectorizer is fitted on the catalogue and transforms each book into a vector. The recommendation procedure uses positive ratings to build a preference profile. Evaluation comes before claims about quality. We need a test set or a repeatable scenario that was not used to construct the evaluated result. Finally, serving exposes a request-response interface. The offline fitting step and the online ranking step should be described separately. For a small demo, the model can be built at service startup. A production system may version and deploy the fitted artefact independently. The essential point is that serving a model is an engineering workflow, not merely a call to an algorithm.

### Slide 07: Features: converting books into model inputs

*A feature is a measurable representation used by an algorithm.*

A feature is an input variable or measurable signal used by an algorithm. In a recommendation catalogue, useful content features may include title, genre, description, author, publication date, language or a controlled set of tags. We should choose features because they relate to the task, not because they are easy to collect. The demo concatenates title, genres and description into one text document per book. A TF-IDF vectorizer turns the collection into a sparse document-term matrix. Each row represents a book and each column represents a token or n-gram in the learned vocabulary. The value reflects the importance of a term in that document relative to the catalogue. This representation has limitations. Synonyms may be treated as unrelated words. Context and negation are not deeply understood. A book's marketing description can be incomplete or biased. Better data and richer representations may improve performance, but they also increase complexity. For a course demonstration, this design is simple enough to inspect and reproduce.

### Slide 08: Different learning settings

*The method must match the available data and the question being asked.*

Supervised learning uses examples with known target labels. For instance, a classifier might learn from book records labelled as fiction or non-fiction. Unsupervised learning explores structure without a target label, such as clusters of similar texts. Recommendation systems can use several approaches. Content-based filtering uses attributes of items and a profile of the user's interests. Collaborative filtering uses patterns across many users' interactions with items. These ideas are often combined. Our demonstration is content-based, although ratings are used to identify which items represent a positive preference. This distinction matters: the app does not discover latent communities of readers, because it does not train a user-item collaborative model. It also does not perform supervised genre classification. We should name the method honestly and avoid implying that a single small catalogue can establish general user preferences. The framework implementations are not part of Machine Learning. They expose the API contract and help deliver data to the client. Separating these responsibilities makes the design easier to test and explain.

## Recommendation systems

### Slide 09: What does a recommendation system do?

*It ranks candidate items for a user in a particular context.*

A recommendation system helps a user discover items from a catalogue. It receives signals, constructs or updates a representation of the user's interests, identifies candidate items, assigns relevance scores and returns a ranked list. The system should not describe those scores as certainty. A recommendation is an estimate based on available information. Different products use different signals. A media service may use viewing history, completion, search and explicit ratings. A book store may use clicks, purchases, reviews and saved items. A learning platform may use course topics, enrolments and completion. The choice of signal changes what the model learns. For example, a click can indicate curiosity, not satisfaction. A purchase can be influenced by price or availability. Explicit ratings offer a clearer signal but are often sparse. In our demo, the user explicitly rates a book. Ratings of 4 and 5 are treated as positive evidence. We exclude rated books from the candidate list to avoid recommending the same item again.

### Slide 10: Content-based filtering

*Recommend items with attributes similar to items the user liked.*

Content-based filtering represents items using their own attributes. A user profile is constructed from items that the user has positively rated or otherwise engaged with. The system compares the profile with candidate items and ranks the most similar ones. Its main advantage is that it can recommend an item with no interaction history from other users, provided it has descriptive features. This makes it useful in a new catalogue. It can also be easier to explain: the system recommends a book because its terms and genres are similar to books the user rated highly. But it can over-specialize. A reader who likes software engineering may repeatedly receive similar software books and never discover an unrelated genre. The system is also only as good as item metadata. If descriptions are inconsistent, sparse or promotional, similarity may be misleading. A practical solution may mix content similarity with popularity, diversity constraints or user-controlled exploration. Those are design choices, not automatic guarantees of quality.

### Slide 11: Collaborative filtering

*Use interaction patterns across a population rather than only item descriptions.*

Collaborative filtering uses collective interaction patterns. Imagine a user-item matrix where rows are users, columns are books and values represent ratings or implicit events. This matrix is usually sparse: most users have interacted with only a tiny fraction of the catalogue. User-based methods look for users whose histories resemble the current user's history. Item-based methods look for items that tend to be interacted with by similar groups. Latent-factor methods learn low-dimensional representations of users and items from observed interactions. Collaborative filtering can discover relationships that are not obvious from item descriptions. Two books may be recommended together because readers often like both, even if their descriptions use different vocabulary. But collaborative methods face cold-start problems for new users and new items, and they require enough interaction data. The BookMatch sample has too few users and ratings to demonstrate a meaningful collaborative model. We discuss it conceptually and implement the content-based baseline to keep the practical result reproducible.

### Slide 12: Hybrid recommendation systems

*Combine different evidence sources to reduce the weaknesses of one method.*

A hybrid recommender combines multiple techniques. A common pattern is to compute a content score and a collaborative score, normalize them to comparable ranges, and combine them with weights. Another strategy uses one method when another lacks data. For example, content-based ranking can help with new catalogue items while collaborative signals become useful as interaction history grows. Business rules may then remove unavailable products, enforce safety constraints, diversify the results or respect user settings. Hybrid systems introduce new questions. The component scores may have different scales. Weights can be arbitrary unless they are tuned and evaluated. One strong signal can dominate another. A production system should log the component scores and version the ranking configuration so changes can be traced. Our demonstration uses a single content-based method and a transparent cold-start fallback. This is intentional: it keeps the algorithm understandable. A future extension could add interaction-based popularity or matrix factorization and compare the methods on a held-out dataset.

### Slide 13: The cold-start problem

*A recommender has limited evidence when a user or an item is new.*

Cold start is the lack of useful interaction evidence for new users or items. A new user has no history, so a collaborative method cannot infer similar readers. A new item has no interaction record, so collaborative ranking may not surface it. Content-based methods can help with new items if metadata is available. New users can be asked to choose interests, select a few favourite items or rate starter examples. A system can also use popularity or editorial lists as a fallback. The fallback should be explicit and should not pretend to be personalized. BookMatch returns a stable catalogue-order fallback for a user who has not rated anything. Once the user rates books, the service uses positive ratings to build a profile. This is a clear demonstration of state transition: no interaction means fallback; positive interactions enable personalized ranking. In a production system, popularity may be computed from trusted aggregate data and updated on a schedule. It should not be confused with relevance to a specific person.

### Slide 14: TF-IDF: from text to weighted terms

*Term Frequency–Inverse Document Frequency reduces the weight of words common to many documents.*

TF-IDF is a classic text representation. Term Frequency reflects how prominent a term is in one document. Inverse Document Frequency reduces the weight of terms that appear in many documents. The combined weight can highlight terms that help distinguish one document from another. Scikit-learn's TfidfVectorizer performs tokenization and TF-IDF transformation and can generate a sparse matrix. In this example, we include single words and pairs of adjacent words with an n-gram range from one to two. The vectorizer is fitted on the catalogue corpus. It then transforms each book into a vector in the same feature space. The approach is computationally manageable for a small catalogue and easy to explain. It is not semantic understanding. It cannot reliably recognize synonyms or infer that two phrases mean the same thing. A semantic embedding model could capture richer relationships, but it would add model selection, runtime and evaluation considerations. For a first recommender, transparent text features are a reasonable baseline.

### Slide 15: Cosine similarity: comparing vectors

*Cosine similarity measures the angle between two non-zero vectors.*

Cosine similarity compares two vectors using their normalized dot product. If two vectors point in similar directions, the similarity is higher. It is commonly used with TF-IDF because document vectors are sparse and direction can be more informative than raw length. The recommendation service creates a user profile by averaging the vectors of books rated four or five, with higher ratings receiving greater weight. It compares this profile with the catalogue matrix, excludes books the user already rated and returns the highest scores. Important caution: a cosine score is not a probability that the user will enjoy an item. A score of 0.7 does not mean a 70 percent chance of satisfaction. It only expresses similarity under the chosen representation. The service also handles the no-positive-rating case. It returns a transparent fallback rather than attempting to rank from an empty profile. Scikit-learn documents cosine similarity as the normalized dot product; the implementation is visible in the reference list.

### Slide 16: Ranking logic and candidate filtering

*A score alone is not the whole recommendation policy.*

Recommendation logic has several steps beyond calculating similarity. First, the service reads stored ratings for a user. It identifies positive ratings and chooses the corresponding item vectors. A weighted average creates a profile. The rating can control the weight: a five-star rating can contribute more than a four-star rating. Next, the system removes items that the user has already rated. This avoids returning a book that has already generated an explicit preference signal. Remaining books are sorted by their similarity scores. The API accepts a limit parameter to cap the result size. The response includes the method and a note that explains what the score means. An API should be explicit about its semantics. Returning a number without documenting its meaning can encourage clients to treat it incorrectly. In a larger system, ranking can also apply availability rules, diversity, business constraints, language preferences and safety filters. Those rules should be applied consistently and tested separately from the scoring algorithm.

## Evaluation and limitations

### Slide 17: How should recommendation quality be evaluated?

*Use held-out interactions or a carefully defined offline test protocol.*

A recommendation demonstration should not claim quality without evaluation. A defensible offline evaluation separates the data used to build the model from the interactions used to assess it. The split must reflect the intended use case. Random splits are common but may leak future information in time-dependent products. A temporal split may be more realistic: train on earlier interactions and test on later ones. A baseline is essential. For example, compare the recommender with a simple popularity ranking. Useful ranking metrics include precision at K, recall at K, mean average precision and normalized discounted cumulative gain. The choice depends on what the system is meant to optimize. A rating prediction task might use an error metric such as RMSE, but that is not the same as ranking quality. BookMatch contains a small hand-curated catalogue and does not include a realistic held-out user-item dataset. Therefore, the demo illustrates the algorithm and endpoint behaviour, not statistically meaningful recommender performance. This limitation must be stated in the recording.

### Slide 18: Ranking metrics: what do they tell us?

*Metrics answer different questions; no single number captures the entire user experience.*

Precision at K is the fraction of the first K recommended items that are relevant. Recall at K is the fraction of all relevant items that appear within the first K positions. They describe different trade-offs. A system can return a very precise small list but miss many relevant items, or include more relevant items at the cost of precision. Normalized discounted cumulative gain rewards placing highly relevant items near the top of a ranked list. It is useful when rank position matters. RMSE measures the error between predicted numeric ratings and actual ratings. It is suitable for rating prediction but does not directly tell us whether the top recommendations are well ordered. Every metric relies on a definition of relevance and a test dataset. An explicit rating threshold may define relevance, but the threshold should be chosen and justified. We should also consider diversity, novelty, coverage, user satisfaction and unintended bias. During this lecture, these metrics are explained as evaluation options; no made-up numeric benchmark is attributed to the sample BookMatch catalogue.

### Slide 19: Bias, feedback loops and privacy

*Personalization creates product responsibilities as well as technical opportunities.*

Recommendation systems influence what users see. If the system repeatedly recommends items that already receive high engagement, those items may receive even more exposure. This feedback loop can reduce visibility for new or niche items. Content-based systems may also over-specialize and repeatedly show similar content. Privacy is another concern. Ratings, clicks, searches and purchases can reveal personal interests. A responsible system should define why each signal is collected, limit access, protect storage and provide appropriate user controls. The educational example uses a local SQLite database and synthetic demonstration users. It should never be populated with classmates' real personal data. We should not store secrets in source code or commit production credentials. Model explanations should be understandable: in this simple method, the system uses text similarity to positively rated books. This does not fully explain every recommendation, but it is more transparent than an unexplained claim that an AI knows what the user wants.

## System architecture

### Slide 20: End-to-end architecture

*The browser, catalogue APIs, recommendation service and database have separate responsibilities.*

The reference architecture contains a browser client, four alternative Java REST implementations, a separate Python recommendation service and a small SQLite database. The Java examples are independent alternatives, not four services that must all run simultaneously. Each exposes the same book-resource contract. The recommendation service is a separate educational implementation of A23. The browser demonstrates how a user rates a book and requests recommendations. In a production architecture, a Java backend could call a model-serving service through an internal HTTP client, or the model could be embedded inside the Java application. The correct choice depends on language support, deployment, latency, team skills and operational requirements. In this course project, separating the services keeps the ML logic easy to inspect and keeps the framework comparison fair. The diagram is a logical architecture. The demo implementation uses the ML service independently from the Java CRUD comparison projects; do not imply that every Java implementation already contains an HTTP client integration to the recommender.

## REST and Java backend

### Slide 21: REST API essentials

*A REST API exposes resources through HTTP and usually exchanges JSON representations.*

A REST API provides an interface between independent software components. In our examples, books are resources. The collection URI is /api/books and an individual resource is /api/books/{id}. GET retrieves a representation. POST creates a new book. PUT replaces an existing book. DELETE removes it. A successful creation normally returns 201 Created. A successful delete can return 204 No Content. A malformed request should return a client error such as 400 Bad Request. A missing resource should return 404 Not Found. These are contract choices that all four frameworks must implement consistently. JSON is the representation format. Clients should not need to know whether the server is implemented with Spring Boot, Quarkus, Micronaut or Javalin. This is why a shared contract is central to a fair framework comparison. The course guidance recommends common API scenarios and suitable success and error status codes. A framework is not the API design itself; it provides tools for implementing the contract.

### Slide 22: The shared Book API contract

*All four implementations use the same routes, JSON shape, sample data and expected outcomes.*

This is the common contract for the four Java projects. Each implementation begins with the same three sample records. GET on the collection returns the list. GET by ID returns the matching book or a 404 response. POST accepts a title and author, validates that both are non-blank, creates an identifier and returns 201. PUT replaces the book's title and author and returns 200, or 404 if the identifier is unknown. DELETE returns 204 when the resource is removed and 404 otherwise. We keep the in-memory data structure simple because the A04 specification explicitly permits in-memory storage for this dedicated four-framework comparison. Persistence is demonstrated separately by the A23 recommender, whose user ratings survive process restarts in SQLite. This separation is important: it avoids accidentally claiming that the four Java comparison projects contain four different databases. It also makes the comparison manageable and repeatable.

### Slide 23: What a Java REST framework contributes

*Frameworks reduce infrastructure work, but they make different design choices.*

A Java REST framework provides conventions and infrastructure around an HTTP service. Routing connects a method and path to application code. Serialization converts objects into JSON and parses JSON request bodies. Dependency injection or explicit wiring manages component relationships. Validation checks that incoming data satisfies business rules. Exception handling maps application failures to useful HTTP responses. Configuration controls the port, environment and runtime behaviour. Testing tools help verify the service. Packaging produces an artefact that can be launched consistently. These capabilities are present in different forms across the four frameworks. Spring Boot emphasizes a broad ecosystem and convention-based configuration. Quarkus emphasizes a build-time oriented approach and extensions. Micronaut provides compile-time dependency injection and HTTP tooling. Javalin offers a lightweight explicit handler style. These are design tendencies, not a universal ranking. A framework should be selected based on the workload, team experience, ecosystem needs and operational environment.

## Framework comparison

### Slide 24: How we compare the four frameworks fairly

*One contract, same sample data, same request scenarios and documented environment.*

A fair comparison controls what can be controlled. Each implementation must expose the same routes and use the same sample data. We should use the same HTTP requests and verify the same expected outcomes. If we want to compare startup time or memory, we must record the JDK, framework versions, machine, operating system, packaging mode, warm-up protocol and measurement method. We should not declare a framework faster because one project happened to start before another in an uncontrolled terminal session. We also should not compare a native Quarkus image with an unoptimized JVM Spring application and present the result as a framework-only effect. The primary comparison in this assignment is qualitative and functional: what does the code look like, how is dependency injection configured, how are routes declared, how does validation work, and how reproducible are the tests? Quantitative performance measurements can be an extension only if they are run under comparable conditions and documented.

## Spring Boot

### Slide 25: Spring Boot: convention, ecosystem and REST controllers

*A mature Spring programming model with application-level conventions and a broad library ecosystem.*

Spring Boot builds on the Spring Framework and provides conventions that make it easier to create standalone applications. The @SpringBootApplication annotation combines configuration, component scanning and auto-configuration behaviour. A REST controller maps HTTP methods and paths to Java methods. A service class holds business logic and is registered as a bean. We use constructor injection so dependencies are visible and required when the object is created. The request DTO uses validation annotations such as NotBlank. The framework can apply validation when the request body is annotated with Valid. Our example returns a list of books, retrieves a book, creates, replaces and deletes records. The actual storage is an in-memory concurrent map. This keeps the A04 implementation small. It is not a recommendation to use in-memory storage for a real catalogue. Spring Boot's ecosystem includes many additional integrations, but every dependency should solve a clear problem. A larger ecosystem is an advantage when a project needs those integrations and a maintenance consideration when it does not.

### Slide 26: Spring Boot request lifecycle

*An HTTP request passes through framework infrastructure before application logic returns a response.*

When a client sends GET /api/books/2, the embedded server receives the HTTP request. Spring MVC's DispatcherServlet participates in request dispatch. Handler mapping identifies the controller method for the route. Spring resolves the path parameter and invokes the method. The controller delegates to BookService. The service looks up the record and returns it or indicates that it does not exist. The controller maps the missing case to a 404 response. The message converter serializes the Java record into JSON. This flow shows separation of concerns. The controller handles the HTTP boundary. The service owns the catalogue operation. The domain record represents the response data. In larger systems, a repository would manage persistence and a mapper could transform entities into DTOs. The exact design should be proportional to the complexity. A tiny demo does not need ten layers. But a simple service boundary makes the code easier to test and prepares the project for extension.

### Slide 27: Spring Boot: key code decisions

*The same contract can be expressed with annotations and constructor injection.*

This code snippet illustrates the central Spring Boot programming model. The controller is annotated with RestController and a base request mapping. Constructor injection makes BookService an explicit dependency. GetMapping maps the collection GET route. PostMapping maps POST. Valid activates Bean Validation for the request DTO, and RequestBody tells Spring to deserialize the JSON body. ResponseStatus communicates that creation should return 201. The complete project also has GET by ID, PUT and DELETE methods. A ResponseStatusException is used for not-found cases. The important learning point is that annotations do not remove the need for design. The controller should not contain every data operation. The service owns catalogue logic. Validation should reject malformed input at the boundary, and errors should be translated to a predictable status code. During the demonstration, open the controller, request record and service in sequence. Then send the same curl commands used by the other framework implementations. Avoid claiming that Spring Boot is automatically the fastest or simplest choice for every project.

## Quarkus

### Slide 28: Quarkus: extensions and build-time orientation

*A framework designed around extensions, developer mode and options for JVM or native packaging.*

Quarkus is a Java framework that organizes capabilities through extensions. A project adds the REST and JSON support it needs, along with CDI for dependency injection and validation support. A resource class uses Jakarta REST annotations such as Path, GET, POST, PUT and DELETE. A service class can be application scoped and injected into the resource. Quarkus has a developer mode that supports a rapid local development workflow. It also supports JVM and native packaging options. Native compilation is an option, not a requirement for this assignment. A native executable may change startup and memory characteristics, but it also changes the build process and must be measured under comparable conditions. The project includes a compact resource class and an in-memory service. We use an explicit response for the not-found case. The JSON REST guide and validation guide from Quarkus documentation are included in the references. The demonstration should show the extension dependencies in the POM and how the resource maps the shared API contract.

### Slide 29: Quarkus request lifecycle

*Resource annotations describe HTTP operations; CDI manages application services.*

A POST request reaches the embedded HTTP server and is matched to a resource method using the Jakarta REST annotations. The JSON provider maps the request body into the BookRequest record. Bean Validation checks the constraints when the endpoint parameter is annotated with Valid and validation is configured. The resource receives BookService through injection. The service creates a record with a generated identifier and stores it in the map. The resource returns a response with status 201 and a JSON representation. For an unknown ID in GET, PUT or DELETE, the resource returns 404. This example uses a direct Response return type to make status mapping visible. In a larger Quarkus application, exception mappers can centralize error formatting. The build-time oriented design can be useful for cloud-native deployment targets, but the framework's benefits should be evaluated with the intended runtime mode and dependencies. Keep the comparison honest: this example is a simple JVM application, not a native image benchmark.

### Slide 30: Quarkus: resource and response handling

*A clear REST resource can remain small while the service owns data operations.*

The resource class is annotated with Path to define its base URI. Produces and Consumes indicate that the endpoint exchanges JSON. Get returns the list directly. Post receives a validated BookRequest and constructs a 201 response around the created book. The service is injected, so the resource does not create it manually. The complete project includes all five required operations. An important point for advanced work is validation and error behaviour. A framework may return a structured validation response by default, but a team should know what the response looks like and document it. The current example uses Quarkus Hibernate Validator. Try a POST body with a blank title and confirm that the service does not store it. Then request a missing ID and confirm 404. The test should capture the actual response from the application rather than assuming it. Compare the structure to Spring Boot; both can implement the same contract while using different annotations and container conventions.

## Micronaut

### Slide 31: Micronaut: compile-time dependency injection

*The framework emphasizes compile-time infrastructure for dependency injection and related features.*

Micronaut is a framework for building JVM applications and services. Its core provides compile-time infrastructure for dependency injection, configuration, AOP and validation. Its HTTP documentation covers server and client APIs, request binding, filters, error handling and related capabilities. In our example, BooksApplication starts the Micronaut runtime. BookController maps the /api/books routes. BookService is a Singleton and is injected through the controller constructor. Book and BookRequest are serializable records. The example uses an annotation-based programming model, but the implementation details differ from Spring Boot. A key design concept is that Micronaut performs important dependency injection and metadata work at compile time. This can influence startup, memory and reflection behaviour, but quantitative benefits must be measured with the actual application and packaging mode. The correct comparison is not to assume that compile-time DI is always faster, but to explain why it exists and what it changes for developers.

### Slide 32: Micronaut: compile-time wiring and HTTP routes

*Controller annotations, an injected service and validated request data form the resource layer.*

Micronaut uses annotation processing to prepare metadata during compilation. When the application starts, it creates the runtime context and starts the Netty-based HTTP server. A request to /api/books is matched to the controller method. The path parameter or body is bound to the Java method argument. The controller delegates to BookService, which manipulates the catalogue. The framework serializes the returned record into JSON. The shared API behaviour should look familiar even though the framework's internal model differs. During the demonstration, show the Maven annotation processor configuration and the Controller class. Explain why compile-time wiring is not the same as manually writing a dependency container. The framework still manages lifecycle and injection, but it prepares metadata earlier in the development lifecycle. If the project uses validation, show a blank title request and capture its actual response. The exact validation behaviour depends on the configured dependencies and annotations, so the recording should be made from a successfully built project.

### Slide 33: Micronaut: a thin controller

*Constructor injection keeps the dependency visible and testable.*

This snippet shows the Micronaut controller with a base path and constructor-injected service. Get maps to the collection route. Post binds a JSON body and requests validation. The method returns HttpResponse.created, making the 201 status explicit. The full implementation also handles missing resources by returning 404 and deleting successfully with 204. Book and BookRequest are annotated for serialization, and the Maven project includes the associated annotation processors. One lesson is that the code may look similar to other annotation-driven frameworks, but the build configuration and runtime model are not identical. To compare fairly, the team should run the same request sequence against all four services. If validation or serialization behaves differently, the difference should be documented and addressed rather than hidden. A consistent external contract is the goal; internal code does not need to be identical.

## Javalin

### Slide 34: Javalin: lightweight, explicit handlers

*A minimal Java and Kotlin web framework that exposes routing and handler behaviour directly.*

Javalin is a lightweight Java and Kotlin web framework. Its programming model exposes the route and handler directly. A handler receives a context object and sets the response using methods such as json, result and status. Javalin provides route handlers, before and after handlers, exception handlers and validation utilities. We use Javalin's route configuration and the same BookService operations as the other examples. This makes the code more explicit. The application creates the service, configures handlers and starts the embedded server. The advantage is that the developer can see the HTTP flow with relatively little framework ceremony. The trade-off is that more wiring and error-handling decisions may be explicit in application code. The current Javalin documentation notes a route configuration change in version 7: routes are declared inside the config.routes block during application creation. The example uses that style. This version-sensitive detail should be checked against the selected dependency before recording.

### Slide 35: Javalin: explicit request and response handling

*The handler receives a context and is responsible for validation and status mapping.*

The Javalin code configures a GET route and a POST route. The context object can deserialize a request body into BookRequest. The application validates that title and author are non-blank. On success, the handler sets status 201 and serializes the newly created book. The complete implementation has corresponding handlers for GET by ID, PUT and DELETE. A custom exception handler converts IllegalArgumentException to a 400 JSON response. This is a deliberately explicit style. Unlike an annotation-driven controller, the code defines the route and its handler in one place. That can be easy to follow for a small service, although large applications still benefit from organizing handlers, services and persistence adapters into separate classes. The example uses Javalin 7 route configuration. The official documentation explains the route block and Validator API; those pages should be checked when updating the framework version.

## Framework comparison

### Slide 36: The four frameworks at a glance

*All can expose the same REST contract; their development models and ecosystem choices differ.*

This table summarizes tendencies rather than ranking the frameworks. Spring Boot is often selected when teams want the Spring ecosystem and convention-based application structure. Quarkus is attractive when extension selection, developer mode and cloud-native packaging options are central. Micronaut's compile-time dependency injection and modular HTTP facilities may suit teams that value this model. Javalin offers a lightweight explicit handler approach that can be easy to learn for small services. Every framework can implement the required Book API. The right choice depends on project constraints. Existing team experience, available libraries, observability, security support, integration requirements, support lifecycle and deployment targets can matter more than a simplified feature list. Performance claims should not be inferred from architecture alone. We have not measured these four implementations in a controlled benchmark. Our main comparison is about programming model and observable API behaviour.

## Integrated practical demonstration

### Slide 37: The A23 service: endpoints and persisted data

*The Python service is independent from the four Java comparison projects.*

We now move from concepts to the A23 implementation. The recommendation service is written in Python using FastAPI and scikit-learn. It has a catalogue endpoint, an interaction endpoint, a stored-interactions endpoint and a recommendation endpoint. User ratings are persisted to SQLite using Python's standard database library. The recommendation service fits a TF-IDF vectorizer on the included catalogue. It then constructs a weighted profile from books rated four or five. It computes cosine similarity against the catalogue and excludes already rated books. The service returns a structured JSON response with the user identifier, method, ranked books and a note. The note explains cold start and score meaning. The browser UI is served from the same API process. This design keeps the project reproducible and avoids requiring a paid model provider or GPU. It is an actual feature-based Machine Learning pipeline, not a static response pretending to be generated by a model.

### Slide 38: Model implementation: inspect the TF-IDF pipeline

*A few lines of code perform the feature transformation and ranking.*

Open app.py and find the build_model function. It concatenates the title, genres and description for each book. TfidfVectorizer is configured to remove common English stop words and include one-word and two-word features. fit_transform creates the sparse document-term representation. The service stores the vectorizer and matrix in memory for reuse. When a request arrives, the code reads stored ratings for the user. It selects books with ratings of four or five and builds a weighted average vector. The weight is rating minus three, so a five contributes more than a four. Cosine similarity compares that profile with every book vector. Candidates already rated by the user are excluded. The remaining items are sorted by score and truncated to the requested number. During the screen demonstration, do not merely scroll past the algorithm. Pause on the code and explain the shapes conceptually: one row per book, one column per token feature, and a one-row preference profile. The exact vocabulary depends on the included catalogue.

### Slide 39: User interaction and SQLite persistence

*The model is stateless with respect to the user profile; interactions are stored and rebuilt into a profile on request.*

The browser sends a POST request with a book identifier and rating. Pydantic validates that the rating is between one and five. The endpoint checks that the book exists and then writes the interaction to SQLite. The table uses a composite primary key of user ID and book ID. If the same user rates the same book again, the row is updated rather than duplicated. The recommendation endpoint reads that user's current interactions and constructs the profile dynamically. This means we do not need a separate model file for every user in this small project. The persisted interaction history is the user-specific state. During the recording, rate a machine-learning book with five stars, show the returned 201 response, and request recommendations. Then restart the service and repeat the request to show that SQLite retained the rating. Use only the synthetic sample user IDs in the demonstration. Do not enter real private user data.

### Slide 40: Browser walkthrough: from rating to recommendation

*The UI makes the API behaviour visible without adding a separate frontend build system.*

Open the service at localhost port 8000. The page loads the book catalogue through GET /api/books. Choose a demo user such as student-one. Rate a book about Machine Learning with five, and rate a book about software architecture with four. The browser sends the POST requests and then refreshes the recommendations. Show the method label. It should report TF-IDF content profile plus cosine similarity when at least one positive rating exists. Explain that rated books are excluded from the result. Show the scores and clarify that they are similarity values, not probabilities. Now change the user ID to a new value and request recommendations without adding ratings. The system should return the cold-start catalogue fallback. This contrast demonstrates that user state matters. The frontend is deliberately small and served as a static HTML response from FastAPI. It is enough to show the user-facing interface required for the topic without spending time building a separate SPA. In a production product, accessibility, authentication, rate limiting, robust client error states and richer controls would need additional work.

## Testing and verification

### Slide 41: Testing the same API contract

*A shared verification script checks observable behaviour instead of comparing code appearance alone.*

The four-framework comparison includes a shared verification script. Start all four projects on their documented ports and run the shell script. For each port, it retrieves the book list, creates a book, reads it, updates it and deletes it. It then checks that the deleted identifier returns 404. This gives us evidence that the services implement a common external behaviour. The Python recommendation service has separate pytest tests. They check the catalogue, unknown books, persistence of a user rating, personalised ranking and rating validation. Tests should be run from a clean checkout after installing the documented dependencies. A green test result is useful evidence, but it does not prove that the system is free of defects. It verifies only the scenarios included in the tests. For a higher-grade submission, expand the shared test suite to include invalid JSON, blank fields, repeated updates, delete on a missing ID, content-type handling and stable response schemas. Save terminal output or screenshots from actual runs for the repository.

### Slide 42: Error handling is part of the API contract

*A useful API explains failures consistently and does not silently accept invalid input.*

Error handling must be observable and documented. A blank title or author violates the input constraints. The server should reject the request with a client error rather than create an incomplete record. A missing book identifier should return 404. A successful delete returns 204 and does not need a JSON body. These behaviours are not cosmetic. They help clients determine whether to retry, show a validation message or update their local state. Frameworks may format validation errors differently by default. When an exact shared error schema is required, the application should normalize those responses explicitly. In the current compact examples, the important common contract is the status code and success behaviour. For advanced comparison, inspect the JSON error shape and add a common exception mapping strategy. During the recording, show at least one successful request and one failure request for each framework. The A23 service has its own validation rules: ratings must be between one and five, and book IDs must exist in the catalogue.

### Slide 43: Reproducibility: what another person must be able to do

*A lecturer should be able to clone the repository, follow commands and reproduce the demonstration.*

Reproducibility means more than including source files. The repository must state prerequisites, versions, configuration, exact build and run commands, expected ports and test commands. Each Java service should run independently. The Python service should install from a requirements file and create its SQLite database automatically. The shared verification script assumes that the four Java services are already running on ports 8081 through 8084. The Python tests use a temporary SQLite database, so they do not depend on prior local state. The repository should also contain real screenshots from a successful run. Screenshots must show the actual application or API response, not an AI-generated mockup. The course guide specifically requires source code for all demonstrated projects, reproducible instructions and actual screenshots for advanced work. The recording should show at least one clean start and one successful API request from each implementation. If the lecturer cannot reproduce the project from the submitted repository, the demonstration is not fully supported by the artefacts.

## Deployment and design trade-offs

### Slide 44: Packaging and deployment choices

*Choose a deployment model based on runtime, cost, operational skills and verification needs.*

For this assignment, local reproducibility is enough for the four A04 comparison services. We can run them on different local ports and record the results. A production deployment may use a JVM process, a native executable, or a container. Each approach has trade-offs. JVM packaging has broad compatibility and a familiar runtime. Native images may improve some startup and memory characteristics but require additional build steps and careful dependency support. Containers package the application and its runtime environment, but they do not remove the need to configure secrets, networking and persistent storage. Managed hosting can simplify deployment but should be checked for service availability, quotas and cold starts. The ML service stores data in a local SQLite file in this educational version. A cloud deployment would need persistent volume handling or a managed database. Do not store credentials in the repository. Public deployment is a separate requirement for some final grade pathways described in the course assessment; it should not be confused with the local-only A04 demonstration exception.

## Architecture and responsibility

### Slide 45: Where should the ML model live?

*Embedding and model-service architectures are both valid; choose deliberately.*

There are several ways to connect a recommender with a Java application. One option is to embed the model in the Java process. This avoids a network hop and simplifies deployment, but it may require a Java-compatible model runtime or a language bridge. Another option is a Python model service. Python has a mature data science ecosystem, and the model can be deployed and versioned independently. The trade-off is that an additional service introduces network latency, availability dependencies, authentication and API versioning. A third option is batch ranking. The system precomputes recommendation lists and serves them from a database or cache. This can be efficient for stable catalogues but introduces freshness and scheduling concerns. The BookMatch demo uses a standalone Python service to keep the ML code clear, while the Java services demonstrate A04 independently. The reference architecture shows how a Java backend could call this service through an internal REST client. That integration is an architectural option, not a claim that the current sample Java projects already proxy those calls.

### Slide 46: Security and operational boundaries

*Even a student demo should demonstrate safe configuration and minimal data collection.*

A student demonstration should still respect basic security engineering. Never commit credentials or personal data. If a cloud model provider is added, its key should remain on the server side and be loaded from an environment variable or secret manager. Public endpoints should use HTTPS. If the Java service calls an ML endpoint internally, access should be restricted and authenticated. Input validation should reject invalid ratings, unknown items and malformed payloads. Production systems also need rate limiting, request size limits, timeout handling and protection against abuse. Logging should support debugging without storing unnecessary personal data. Interaction histories can reveal sensitive interests, so retention and access policies should be considered. The current app uses demo users and a local SQLite database. It has no authentication and should not be deployed publicly without additional controls. This limitation is part of the project documentation, not something to hide. A responsible engineering explanation describes both what the system does and what it does not yet protect against.

## Conclusion

### Slide 47: Key conclusions

*An intelligent feature becomes a usable product only when its model, API and operational design work together.*

We have combined two topics into one application story. Machine Learning explains how a system can represent catalogue content and rank candidate books. Recommendation systems add user preference signals, candidate filtering, cold-start handling and evaluation. REST defines the contract through which a client communicates with the backend. Spring Boot, Quarkus, Micronaut and Javalin offer different ways to implement that contract. A shared request suite makes their observable behaviour comparable. The A23 demo uses a real TF-IDF vectorizer, cosine similarity, a browser page and SQLite persistence. It is a transparent baseline, not a production recommender. We should not claim that one Java framework is best without a controlled measurement and a defined workload. We should also avoid reporting synthetic quality metrics as empirical evidence. The strongest submission is one another person can clone, run, inspect and understand. Thank you for watching. The final slides contain the official framework and algorithm references used to prepare the lecture.

## References

### Slide 48: Official references and course sources

*Use official documentation for implementation details; record the exact versions used in the repository.*

The principal framework references are the official Spring Boot reference documentation, Quarkus REST and validation guides, Micronaut documentation, and Javalin documentation. For the recommendation method, use the scikit-learn documentation for TfidfVectorizer and cosine_similarity. The Vistula course materials govern the assignment requirements, including duration, advanced demonstration, speaker notes, repository structure, README content, actual screenshots and individual submission. The sources are listed as direct URLs in the repository references file. Framework documentation evolves, so the project should record the actual dependency versions used in the POM files. The code examples in this bundle use explicit versions for reproducibility, not because those versions are guaranteed to be the newest available when the lecturer reviews the repository. Before the final recording, build every project from a clean checkout and update any dependency that cannot be resolved in the environment. The references slide is not a substitute for in-text source attribution in the written report or speaker notes.
