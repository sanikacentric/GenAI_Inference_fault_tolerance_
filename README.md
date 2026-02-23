# GenAI Inference Fault Tolerance

A production-grade fault-tolerant GenAI inference service built with Flask and Google Cloud, implementing circuit breaker patterns, Redis caching, retry logic with exponential backoff, Cloud Monitoring metrics, and graceful fallbacks for high-availability LLM deployments.

## Description

Running GenAI inference in production requires more than just calling an LLM API — it demands resilience. This repository demonstrates how to build a fault-tolerant inference layer on Google Cloud Platform using Vertex AI (AI Platform), with Redis-based response caching, circuit breaker state machine, custom Cloud Monitoring metrics, and automatic failover to prevent cascading failures during outages or high-latency periods.

## Features

- **Circuit Breaker Pattern** — Automatically opens the circuit after repeated failures, preventing requests from hitting a failing backend; closes again after a cool-down period
- - **Retry Logic with Exponential Backoff** — Retries failed inference calls with increasing delays to handle transient errors gracefully
  - - **Redis Response Caching** — Caches LLM responses in Redis (Cloud Memorystore) to reduce latency and cost for repeated queries
    - - **Graceful Fallback Responses** — Returns cached or default responses when the primary model is unavailable, maintaining service continuity
      - - **Custom Cloud Monitoring Metrics** — Records inference latency, success rates, and failure counts to Google Cloud Monitoring for observability
        - - **Cloud Logging Integration** — Structured audit logging for all inference events, errors, and circuit state changes
          - - **Flask REST API** — Exposes inference endpoints via a lightweight Flask web server for easy integration
            - - **Vertex AI Integration** — Connects to Google Cloud AI Platform (Vertex AI) for scalable LLM inference
              - - **Thread-Safe Circuit State Management** — Uses threading locks for safe concurrent access to circuit breaker state
               
                - ## Architecture
               
                - ```
                  Client Request
                        ↓
                  [Flask API Server]
                        ↓
                  [Circuit Breaker]
                    ├── CLOSED → Allow requests through
                    ├── OPEN → Return fallback immediately (circuit tripped)
                    └── HALF-OPEN → Test with single request
                        ↓
                  [Redis Cache Check]
                    ├── HIT → Return cached response
                    └── MISS → Proceed to inference
                        ↓
                  [Vertex AI Inference — AI Platform]
                    ├── Success → Cache response + record metrics
                    └── Failure → Retry with backoff → Circuit breaker update
                        ↓
                  [Cloud Monitoring Metrics]
                    ├── custom.googleapis.com/inference/latency
                    ├── custom.googleapis.com/inference/success
                    └── custom.googleapis.com/inference/failure
                        ↓
                  [Cloud Logging — Audit Trail]
                  ```

                  ## Circuit Breaker States

                  | State | Description | Behavior |
                  |---|---|---|
                  | CLOSED | System healthy | All requests pass through |
                  | OPEN | Failure threshold exceeded | Requests rejected immediately with fallback |
                  | HALF-OPEN | Testing after cool-down | One test request allowed; reopens on failure |

                  ## Tech Stack

                  | Component | Technology |
                  |---|---|
                  | Web Framework | Flask |
                  | LLM Inference | Google Vertex AI (AI Platform) |
                  | Caching | Redis / Google Cloud Memorystore |
                  | Metrics | Google Cloud Monitoring |
                  | Logging | Google Cloud Logging |
                  | Language | Python 3 |
                  | Notebook | Jupyter (Google Colab) |

                  ## Setup Instructions

                  ### Prerequisites

                  - Python 3.8+
                  - - A Google Cloud project with:
                    -   - Vertex AI API enabled
                        -   - Cloud Monitoring API enabled
                            -   - Cloud Logging API enabled
                                -   - Cloud Memorystore for Redis (optional — can use local Redis)
                                    - - Redis installed locally or a Memorystore instance
                                     
                                      - ### Installation
                                     
                                      - ```bash
                                        git clone https://github.com/sanikacentric/GenAI_Inference_fault_tolerance_.git
                                        cd GenAI_Inference_fault_tolerance_
                                        pip install flask google-cloud-aiplatform google-cloud-monitoring google-cloud-logging redis jupyter
                                        ```

                                        ### Running Locally

                                        ```bash
                                        # Start a local Redis instance (required for caching)
                                        redis-server

                                        # Set GCP credentials
                                        export GOOGLE_CLOUD_PROJECT=your-project-id
                                        gcloud auth application-default login

                                        # Run the notebook
                                        jupyter notebook fault_Tolerance_GenAI_Inference.ipynb
                                        ```

                                        ### Configuration

                                        Set the following environment variables or update the notebook:

                                        ```python
                                        PROJECT_ID = "your-gcp-project-id"
                                        LOCATION = "us-central1"
                                        ENDPOINT_ID = "your-vertex-ai-endpoint-id"
                                        REDIS_HOST = "localhost"  # or your Memorystore IP
                                        REDIS_PORT = 6379
                                        CIRCUIT_BREAKER_THRESHOLD = 5    # failures before opening
                                        CIRCUIT_BREAKER_TIMEOUT = 60     # seconds before trying half-open
                                        CACHE_TTL = 3600                 # seconds to cache responses
                                        ```

                                        ### API Endpoints

                                        Once the Flask server is running:

                                        | Endpoint | Method | Description |
                                        |---|---|---|
                                        | `/predict` | POST | Submit an inference request |
                                        | `/health` | GET | Check service and circuit breaker status |
                                        | `/metrics` | GET | View current inference metrics |

                                        ### Example Request

                                        ```bash
                                        curl -X POST http://localhost:8080/predict \
                                          -H "Content-Type: application/json" \
                                          -d '{"prompt": "Explain the concept of fault tolerance in distributed systems"}'
                                        ```

                                        ## Key Design Patterns

                                        The implementation demonstrates several production engineering patterns: the circuit breaker prevents cascading failures by failing fast when the upstream model is degraded, Redis caching reduces load and improves latency for frequently asked questions, and exponential backoff handles transient network issues without overwhelming a partially-recovered service.

                                        ## License

                                        Open source — for educational and cloud architecture demonstration purposes.
