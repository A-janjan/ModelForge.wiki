<html>

<head></head>

<body>
        <p>This tutorial walks through the evolution of <strong>ModelForge</strong> from an empty project to its
                <strong>current codebase</strong>.</p>
        <p>It is <strong>not a production-ready architecture</strong> and is not necessarily the final design. Instead,
                it documents the practical development path used to build the project so far.</p>
        <hr>
        <h1>1. What Are We Building?</h1>
        <p><strong>ModelForge</strong> is an <strong>ML Model Serving Gateway</strong>.</p>
        <p>The basic problem is straightforward:</p>
        <blockquote>
                <p>Data scientists can train machine learning models, but companies need infrastructure to deploy,
                        manage, version, route, and monitor those models.</p>
        </blockquote>
        <p>A model-serving platform should eventually support capabilities such as:</p>
        <ul>
                <li>
                        <p>Serving trained models through APIs</p>
                </li>
                <li>
                        <p>Managing multiple model versions</p>
                </li>
                <li>
                        <p>Routing traffic between versions</p>
                </li>
                <li>
                        <p>Performing canary deployments</p>
                </li>
                <li>
                        <p>Rolling back failed deployments</p>
                </li>
                <li>
                        <p>Monitoring model usage and performance</p>
                </li>
        </ul>
        <p>For example, suppose we have two versions of a fraud detection model:</p>
        <ul>
                <li>
                        <p><strong>Fraud Model v1</strong></p>
                </li>
                <li>
                        <p><strong>Fraud Model v2</strong></p>
                </li>
        </ul>
        <p>We may want to gradually introduce the new version:</p>
        <pre><code class="language-text">90% of traffic ──→ Fraud Model v1
10% of traffic ──→ Fraud Model v2
</code></pre>
        <p>This is the beginning of a real ML platform.</p>
        <hr>
        <h1>2. High-Level Architecture</h1>
        <p>ModelForge is divided into two major conceptual components:</p>
        <ol>
                <li>
                        <p><strong>Control Plane</strong></p>
                </li>
                <li>
                        <p><strong>Data Plane</strong></p>
                </li>
        </ol>
        <hr>
        <h2>2.1 Control Plane</h2>
        <p>The Control Plane is responsible for <strong>managing models and deployments</strong>.</p>
        <pre><code class="language-text">Admin API
    │
    ▼
Model Registry
    │
    ▼
Deployment Operations
</code></pre>
        <p>It is responsible for operations such as:</p>
        <ul>
                <li>
                        <p>Registering models</p>
                </li>
                <li>
                        <p>Listing model versions</p>
                </li>
                <li>
                        <p>Activating or deactivating models</p>
                </li>
                <li>
                        <p>Changing traffic weights</p>
                </li>
                <li>
                        <p>Rolling back deployments</p>
                </li>
        </ul>
        <hr>
        <h2>2.2 Data Plane</h2>
        <p>The Data Plane is responsible for <strong>serving prediction requests</strong>.</p>
        <pre><code class="language-text">Client
   │
   ▼
Prediction API
   │
   ▼
Inference Service
   │
   ▼
Traffic Router
   │
   ▼
Model Service
   │
   ▼
Prediction
</code></pre>
        <p>Its main responsibility is:</p>
        <blockquote>
                <p>Receive a prediction request, select the correct model version, execute inference, and return the
                        prediction.</p>
        </blockquote>
        <hr>
        <h1>section 1 — Create the Basic Project Structure</h1>
        <p>Start with a basic project layout:</p>
        <pre><code class="language-text">project-root/
├── api/
├── db/
├── middleware/
├── models/
├── repositories/
├── schemas/
├── services/
├── tests/
├── Dockerfile
├── docker-compose.yml
├── main.py
└── requirements.txt
</code></pre>
        <p>The purpose of this structure is to separate the main responsibilities of the application:</p>
        Directory | Responsibility
        -- | --
        api/ | HTTP endpoints
        db/ | Database configuration and models
        middleware/ | Cross-cutting request processing
        models/ | ML model artifacts and training code
        repositories/ | Database access
        schemas/ | Request and response validation
        services/ | Business logic
        tests/ | Automated tests

        <p>The database stores information such as:</p>
        <ul>
                <li>
                        <p>Which model versions exist</p>
                </li>
                <li>
                        <p>Where their artifacts are located</p>
                </li>
                <li>
                        <p>Whether they are active</p>
                </li>
                <li>
                        <p>How much traffic they should receive</p>
                </li>
        </ul>
        <hr>
        <h1>section 8 — Add the Repository Layer</h1>
        <p>Create:</p>
        <pre><code class="language-text">repositories/model_repository.py
</code></pre>
        <p>The repository layer is responsible for <strong>database access only</strong>.</p>
        <p>A useful architectural rule is:</p>
        <blockquote>
                <p><strong>Repositories know SQL. Services do not.</strong></p>
        </blockquote>
        <p>This keeps business logic separate from persistence logic.</p>
        <hr>
        <h2>Implemented Repository Methods</h2>
        <h3><code inline="">create_model()</code></h3>
        <p>Registers a new model and stores its metadata.</p>
        <pre><code class="language-text">Model Metadata
      │
      ▼
INSERT INTO models
</code></pre>
        <hr>
        <h3><code inline="">get_model_by_id()</code></h3>
        <p>Looks up a model using its database ID.</p>
        <hr>
        <h3><code inline="">get_model_by_version()</code></h3>
        <p>Looks up a specific model version.</p>
        <hr>
        <h3><code inline="">list_models()</code></h3>
        <p>Returns all registered models.</p>
        <hr>
        <h3><code inline="">get_active_models()</code></h3>
        <p>Returns models where:</p>
        <pre><code class="language-text">status == active
</code></pre>
        <hr>
        <h3><code inline="">update_traffic_weight()</code></h3>
        <p>Changes the percentage of traffic assigned to a model version.</p>
        <hr>
        <h3><code inline="">update_status()</code></h3>
        <p>Updates the model state, for example:</p>
        <ul>
                <li>
                        <p>Active</p>
                </li>
                <li>
                        <p>Inactive</p>
                </li>
                <li>
                        <p>Testing</p>
                </li>
        </ul>
        <hr>
        <h3><code inline="">rollback_model()</code></h3>
        <p>Conceptually:</p>
        <pre><code class="language-text">Deactivate Current Active Version(s)
              │
              ▼
Activate Target Version
</code></pre>
        <p>This provides the foundation for deployment rollback.</p>
        <hr>
        <h1>section 9 — Add Traffic Routing</h1>
        <p>A real deployment should not always send all traffic to a new model immediately.</p>
        <p>Instead, ModelForge supports weighted traffic routing.</p>
        <p>For example:</p>
        <pre><code class="language-text">Model v1 → 90%
Model v2 → 10%
</code></pre>
        <p>Create:</p>
        <pre><code class="language-text">services/traffic_router.py
</code></pre>
        <p>Its responsibility is:</p>
        <blockquote>
                <p>Select a model version based on configured traffic weights.</p>
        </blockquote>
        <p>Example input:</p>
        <pre><code class="language-python">{
    "1.0.0": 90,
    "2.0.0": 10
}
</code></pre>
        <p>Possible output:</p>
        <pre><code class="language-text">"1.0.0"
</code></pre>
        <p>or:</p>
        <pre><code class="language-text">"2.0.0"
</code></pre>
        <hr>
        <h2>Routing Algorithm</h2>
        <p>The algorithm works conceptually as follows:</p>
        <pre><code class="language-text">1. Calculate total weight
        │
        ▼
2. Generate random number
        │
        ▼
3. Walk through cumulative weight ranges
        │
        ▼
4. Return selected model version
</code></pre>
        <p>For example:</p>
        <pre><code class="language-text">1 ─────────────── 90   → Model v1
91 ────────────── 100   → Model v2
</code></pre>
        <p>This allows simple canary deployment behavior.</p>
        <hr>
        <h1>section 10 — Unit Test the Traffic Router</h1>
        <p>Create:</p>
        <pre><code class="language-text">tests/test_traffic_router.py
</code></pre>
        <p>The traffic router is an important component because small mistakes can cause incorrect traffic distribution.
        </p>
        <p>Implemented tests include:</p>
        <h2><code inline="">test_select_model_rejects_empty_models</code></h2>
        <p>Verifies that an empty routing configuration fails.</p>
        <hr>
        <h2><code inline="">test_select_model_rejects_zero_weight</code></h2>
        <p>Verifies that invalid zero-weight configurations are rejected.</p>
        <hr>
        <h2><code inline="">test_select_model_selects_v1</code></h2>
        <p>Verifies that the router correctly selects the first model range.</p>
        <hr>
        <h2><code inline="">test_select_model_selects_v2</code></h2>
        <p>Verifies that the router correctly selects the second model range.</p>
        <hr>
        <h2><code inline="">test_select_model_selects_v3</code></h2>
        <p>Verifies that the router correctly selects the third model range.</p>
        <hr>
        <h2>Boundary Tests</h2>
        <p>Special attention is given to boundaries such as:</p>
        <ul>
                <li>
                        <p>v1 upper boundary</p>
                </li>
                <li>
                        <p>v2 lower boundary</p>
                </li>
                <li>
                        <p>v2 upper boundary</p>
                </li>
                <li>
                        <p>v3 lower boundary</p>
                </li>
                <li>
                        <p>v3 upper boundary</p>
                </li>
        </ul>
        <p>For example:</p>
        <pre><code class="language-text">90 → v1
91 → v2
</code></pre>
        <p>Boundary testing is important because routing bugs frequently occur at exactly these transitions.</p>
        <hr>
        <h1>section 11 — Support Multiple Loaded Models</h1>
        <p>Serving a single model version is not sufficient for versioned deployments.</p>
        <p>The <code inline="">ModelService</code> is upgraded to support multiple versions simultaneously.</p>
        <p>Example:</p>
        <pre><code class="language-python">loaded_models = {
    "1.0.0": model_v1,
    "2.0.0": model_v2
}
</code></pre>
        <p>Now the service can keep multiple active models in memory.</p>
        <hr>
        <h2>Startup Flow</h2>
        <p>Conceptually:</p>
        <pre><code class="language-text">Application Startup
        │
        ▼
repository.get_active_models()
        │
        ▼
For Each Active Model
        │
        ▼
Load Model Artifact
        │
        ▼
Store in loaded_models
</code></pre>
        <hr>
        <h2>Prediction Flow</h2>
        <pre><code class="language-text">Selected Version
        │
        ▼
Lookup Loaded Model
        │
        ▼
Run Prediction
        │
        ▼
Return Result
</code></pre>
        <p>This is the foundation for serving multiple model versions concurrently.</p>
        <hr>
        <h1>section 12 — Create the Inference Service</h1>
        <p>Create:</p>
        <pre><code class="language-text">services/inference_service.py
</code></pre>
        <p>The Inference Service is responsible for <strong>orchestration</strong>.</p>
        <p>The API should not directly know about:</p>
        <ul>
                <li>
                        <p>Traffic routing</p>
                </li>
                <li>
                        <p>Database queries</p>
                </li>
                <li>
                        <p>Model loading</p>
                </li>
        </ul>
        <p>Instead, the architecture becomes:</p>
        <pre><code class="language-text">Prediction API
       │
       ▼
Inference Service
       │
       ├──► Repository
       │
       ├──► Traffic Router
       │
       └──► Model Service
</code></pre>
        <h2>Inference Workflow</h2>
        <h3>Step 1 — Get Active Models</h3>
        <pre><code class="language-text">repository.get_active_models()
</code></pre>
        <hr>
        <h3>Step 2 — Build the Routing Configuration</h3>
        <p>For example:</p>
        <pre><code class="language-python">{
    "1.0.0": 90,
    "2.0.0": 10
}
</code></pre>
        <hr>
        <h3>Step 3 — Select a Model Version</h3>
        <pre><code class="language-text">router.select_model()
</code></pre>
        <hr>
        <h3>Step 4 — Run Inference</h3>
        <pre><code class="language-text">model_service.predict()
</code></pre>
        <hr>
        <h3>Step 5 — Return the Result</h3>
        <pre><code class="language-json">{
  "prediction": "...",
  "model_version": "1.0.0"
}
</code></pre>
        <hr>
        <h1>section 13 — Connect the Prediction API to the Inference Service</h1>
        <p>Before this change:</p>
        <pre><code class="language-text">Prediction API
       │
       ▼
Model Service
</code></pre>
        <p>After the change:</p>
        <pre><code class="language-text">Prediction API
       │
       ▼
Inference Service
       │
       ▼
Traffic Router
       │
       ▼
Model Service
</code></pre>
        <p>Prediction requests now flow through the complete serving architecture.</p>
        <p>The API remains responsible for HTTP concerns, while the Inference Service coordinates the underlying
                components.</p>
        <hr>
        <h1>section 14 — Add Model Service Tests</h1>
        <p>Create:</p>
        <pre><code class="language-text">tests/test_model_service.py
</code></pre>
        <p>Implemented tests include:</p>
        <h2><code inline="">test_predict</code></h2>
        <p>Conceptually:</p>
        <pre><code class="language-text">Load Model
    │
    ▼
Run Prediction
    │
    ▼
Verify Prediction Exists
</code></pre>
        <hr>
        <h2><code inline="">test_predict_version_missing</code></h2>
        <p>Conceptually:</p>
        <pre><code class="language-text">Request Unloaded Model Version
        │
        ▼
Expect ValueError
</code></pre>
        <p>This verifies that the service correctly handles missing versions.</p>
        <hr>
        <h1>section 15 — Add Prediction API Tests</h1>
        <p>Create:</p>
        <pre><code class="language-text">tests/test_prediction.py
</code></pre>
        <h2><code inline="">test_health</code></h2>
        <pre><code class="language-text">GET /health
     │
     ▼
Expect HTTP 200
</code></pre>
        <hr>
        <h2><code inline="">test_predict</code></h2>
        <pre><code class="language-text">POST /predict
      │
      ▼
Expect HTTP 200
      │
      ▼
Verify Response Contains:
    - prediction
    - model_version
</code></pre>
        <p>These tests verify that the HTTP layer works correctly.</p>
        <hr>
        <h1>section 16 — Add Infrastructure</h1>
        <p>The project dependencies are defined in:</p>
        <pre><code class="language-text">requirements.txt
</code></pre>
        <p>Current dependencies include:</p>
        <ul>
                <li>
                        <p>FastAPI</p>
                </li>
                <li>
                        <p>Uvicorn</p>
                </li>
                <li>
                        <p>Scikit-learn</p>
                </li>
                <li>
                        <p>NumPy</p>
                </li>
                <li>
                        <p>Joblib</p>
                </li>
                <li>
                        <p>Pytest</p>
                </li>
                <li>
                        <p>HTTPX</p>
                </li>
                <li>
                        <p>SQLAlchemy</p>
                </li>
                <li>
                        <p><code inline="">psycopg2-binary</code></p>
                </li>
                <li>
                        <p>Alembic</p>
                </li>
                <li>
                        <p><code inline="">python-dotenv</code></p>
                </li>
        </ul>
        <hr>
        <h2>Docker</h2>
        <p>A <code inline="">Dockerfile</code> is added to containerize the application.</p>
        <p>The goal is:</p>
        <pre><code class="language-text">Application Code
      │
      ▼
Docker Image
      │
      ▼
Runnable Container
</code></pre>
        <hr>
        <h2>Docker Compose</h2>
        <p>A <code inline="">docker-compose.yml</code> file is added to run the main infrastructure together.</p>
        <p>Conceptually:</p>
        <pre><code class="language-text">Docker Compose
      │
      ├── API
      │
      └── PostgreSQL
</code></pre>
        <p>This simplifies local development and deployment.</p>
        <hr>
        <h1>section 17 — Initial Placeholder Components</h1>
        <p>Several components are created as placeholders for the next stages of development.</p>
        <hr>
        <h2><code inline="">api/admin.py</code></h2>
        <p>This will eventually provide endpoints for:</p>
        <ul>
                <li>
                        <p>Registering models</p>
                </li>
                <li>
                        <p>Listing models</p>
                </li>
                <li>
                        <p>Updating traffic weights</p>
                </li>
                <li>
                        <p>Updating model status</p>
                </li>
                <li>
                        <p>Rolling back deployments</p>
                </li>
        </ul>
        <hr>
        <h2><code inline="">schemas/model.py</code></h2>
        <p>This will contain schemas such as:</p>
        <ul>
                <li>
                        <p><code inline="">ModelCreate</code></p>
                </li>
                <li>
                        <p><code inline="">ModelUpdate</code></p>
                </li>
                <li>
                        <p><code inline="">ModelResponse</code></p>
                </li>
        </ul>
        <hr>
        <h2><code inline="">services/cache_service.py</code></h2>
        <p>This will eventually support:</p>
        <ul>
                <li>
                        <p>Prediction caching</p>
                </li>
                <li>
                        <p>Cache lookup</p>
                </li>
                <li>
                        <p>Cache invalidation</p>
                </li>
        </ul>
        <hr>
        <h2><code inline="">middleware/api_key_auth.py</code></h2>
        <p>This will handle:</p>
        <ul>
                <li>
                        <p>API key validation</p>
                </li>
                <li>
                        <p>Authentication for protected endpoints</p>
                </li>
        </ul>
        <hr>
        <h2><code inline="">middleware/rate_limit.py</code></h2>
        <p>This will implement:</p>
        <ul>
                <li>
                        <p>Request rate limiting</p>
                </li>
                <li>
                        <p>Protection against excessive API usage</p>
                </li>
        </ul>
        <hr>
        <h1>Current Architecture</h1>
        <p>The current serving flow is:</p>
        <pre><code class="language-text">                    ┌─────────────────────┐
                    │   Prediction API    │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Inference Service  │
                    └───────┬───────┬─────┘
                            │       │
                            │       ▼
                            │  ┌───────────────┐
                            │  │ Traffic Router│
                            │  └───────┬───────┘
                            │          │
                            ▼          ▼
                    ┌──────────────┐  ┌───────────────┐
                    │  Repository  │  │ Model Service │
                    └──────┬───────┘  └───────┬───────┘
                           │                  │
                           ▼                  ▼
                    ┌──────────────┐   ┌──────────────┐
                    │ PostgreSQL   │   │ Loaded Models│
                    └──────────────┘   └──────────────┘
</code></pre>
        <hr>
        <h1>Current State</h1>
        <p>The following components are currently implemented:</p>
        <ul>
                <li>
                        <p>Prediction API</p>
                </li>
                <li>
                        <p>Model Service</p>
                </li>
                <li>
                        <p>Inference Service</p>
                </li>
                <li>
                        <p>Traffic Router</p>
                </li>
                <li>
                        <p>Repository Layer</p>
                </li>
                <li>
                        <p>Multi-Version Model Loading</p>
                </li>
                <li>
                        <p>PostgreSQL Integration</p>
                </li>
                <li>
                        <p>Traffic Router Tests</p>
                </li>
                <li>
                        <p>Model Service Tests</p>
                </li>
                <li>
                        <p>Prediction API Tests</p>
                </li>
                <li>
                        <p>Docker Setup</p>
                </li>
        </ul>
        <hr>
        <h1>Immediate Next Milestone</h1>
        <p>The next major step is to complete the <strong>Control Plane</strong>.</p>
        <h2>Implement</h2>
        <pre><code class="language-text">schemas/model.py
api/admin.py
tests/test_admin_api.py
</code></pre>
        <h2>Add Endpoints</h2>
        <pre><code class="language-http">POST /admin/models
GET  /admin/models
PUT  /admin/models/{version}/weight
PUT  /admin/models/{version}/status
POST /admin/rollback/{version}
</code></pre>
        <p>The resulting flow will be:</p>
        <pre><code class="language-text">Admin Client
     │
     ▼
Admin API
     │
     ▼
Repository / Service Layer
     │
     ▼
PostgreSQL Model Registry
</code></pre>
        <hr>
        <h1>Next Major Milestone: Caching</h1>
        <p>After completing the Admin API, the next major milestone is:</p>
        <pre><code class="language-text">CacheService
     │
     ▼
Redis
     │
     ▼
Prediction Caching
</code></pre>
        <p>The eventual prediction flow will become:</p>
        <pre><code class="language-text">Client
   │
   ▼
Prediction API
   │
   ▼
Cache Lookup
   │
   ├── Cache Hit ──→ Return Cached Prediction
   │
   └── Cache Miss
          │
          ▼
   Inference Service
          │
          ▼
   Traffic Router
          │
          ▼
   Model Service
          │
          ▼
   Store Result in Cache
          │
          ▼
   Return Prediction
</code></pre>
        <hr>
        <h1>Summary</h1>
        <p>ModelForge has evolved from a simple single-model prediction API into the foundation of an <strong>ML
                        model-serving platform</strong>.</p>
        <p>The current architecture already supports the core serving pipeline:</p>
        <pre><code class="language-text">Model Registry
      │
      ▼
Active Model Versions
      │
      ▼
Weighted Traffic Routing
      │
      ▼
Multi-Version Model Serving
      │
      ▼
Prediction Response
</code></pre>
        <p>The next focus is expanding the <strong>Control Plane</strong> with model management APIs, followed by
                <strong>Redis-based prediction caching</strong> and additional production features such as
                authentication, rate limiting, monitoring, and deployment management.</p>
        <blockquote>
                <p><strong>Current goal:</strong> Build the system incrementally, understand each architectural layer,
                        and gradually evolve ModelForge from a learning project into a more production-oriented ML
                        serving platform.</p>
        </blockquote>
</body>

</html>