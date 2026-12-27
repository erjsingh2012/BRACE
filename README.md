B.R.A.C.E.: A Practical Technique for Understanding Software Systems
Understanding an unfamiliar software system is one of the first challenges an engineer faces when joining a new team, taking ownership of a component, or working on an existing product.

A large codebase can contain multiple applications, services, databases, background workers, external integrations, and platform-specific implementations. Where should we start?

My approach is to start with the business, understand the requirements, map the architecture, trace the code, and finally study how everything executes. I call this technique B.R.A.C.E.

B.R.A.C.E. is a standalone technique for understanding software systems. It uses the C4 Model as its architectural foundation and extends the investigation into requirements, implementation, and execution.

1. Why another technique?
The C4 Model provides a way to describe software architecture at different levels of abstraction:

C1 — System Context
C2 — Containers
C3 — Components
C4 — Code
These levels provide a useful architectural perspective. However, understanding an unfamiliar system requires more than understanding its architecture. We also need to understand:

Why the product exists and who uses it.
What behaviour the product must provide.
Which requirements are implemented.
How components work together.
How the software is built, deployed, operated, and maintained.
B.R.A.C.E. provides a structured way to investigate these questions.

2. The B.R.A.C.E. technique
B — Business
Understand the business domain before exploring implementation details.

Questions:

Why does the product exist?
Who are its users?
What problems does it solve?
What are the important domain concepts?
Which external systems does it depend on?
Architectural connection: C1 — System Context.

R — Requirements
Identify observable product behaviour, including failure conditions and alternate outcomes.

Questions:

What should the system do?
What are the functional requirements?
What happens when something fails?
Which behaviours are verified in the implementation?
Which constraints are inferred?
Architectural connection: C2 — Containers.

A — Architecture
Understand the major components, boundaries, dependencies, and responsibilities.

Questions:

Which components participate in a workflow?
Where does a responsibility belong?
Which components communicate with each other?
What can be reused?
Where are the architectural boundaries?
Architectural connection: C3 — Components.

C — Code
Move from architectural understanding to implementation.

Questions:

Where does execution enter the system?
Which business rules are applied?
Where is authorization performed?
How is data persisted?
How are errors handled?
Which tests verify the behaviour?
Architectural connection: C4 — Code.

E — Execution
Understand how the software actually runs.

Questions:

What starts the process?
Which jobs and queues execute in the background?
What triggers scheduled work?
How do retries and failures work?
Which configuration and feature flags affect behaviour?
How do logs, metrics, and alerts expose problems?
How does a change reach production and the end user?
This extends the architectural study into runtime and operational concerns.

3. How B.R.A.C.E. relates to C4
B.R.A.C.E. is not a replacement for C4. It is a standalone study technique that uses C4 to organise the architectural investigation.

B.R.A.C.E.	C4 relationship	Purpose
Business	C1 — Context	Understand why and for whom
Requirements	C2 — Containers	Understand required behaviour and system boundaries
Architecture	C3 — Components	Understand responsibilities and interactions
Code	C4 — Code	Understand implementation
Execution	Runtime	Understand operation and organisational delivery
The C1-to-C4 role mapping is a personal learning heuristic, not part of the formal C4 definition. C4 defines architectural zoom levels, not job titles.

4. First practical study: eShop
To apply B.R.A.C.E. to a real software system, I selected the eShop reference application, an AdventureWorks-based microservice platform. The repository describes a services-based e-commerce application implemented with .NET and Aspire.

The study investigates customer journeys and the supporting services, storage, messaging, and runtime composition. The diagrams and implementation descriptions below are based on the repository as inspected; they describe the code and configuration, not a claim that every optional integration is enabled in every deployment.

Business: purpose, users, and domain
The system supports an online shopping experience. Its primary user is a customer who browses products, manages a basket, authenticates, checks out, and follows an order. Other participants include:

Person or external system	Role
Customer	Uses web or mobile clients to shop, checkout, and follow orders.
Webhook consumer	Registers callback URLs and receives configured product or order events.
Identity provider	IdentityServer and ASP.NET Identity authenticate users and issue OpenID Connect/OAuth tokens.
AI model provider	Microsoft Foundry or Ollama can provide chat and embedding models.
Payment processor	A worker simulates payment success or failure based on configuration.
Azure Container Apps	Optional target configured for Aspire deployment.
Important domain concepts visible in the code include catalog item, brand, type, basket, buyer, order, order item, payment method, order status, stock validation, grace period, and webhook subscription.

C1 — System Context
Web/mobile requests

Subscription management and callbacks

OIDC/OAuth authentication

Chat and embedding requests when enabled

Stock-confirmed payment events

Can be deployed to

Customer
Browses, purchases, and tracks orders

Webhook consumer
Registers callbacks and receives notifications

eShop Reference Application
AdventureWorks e-commerce platform

Identity provider
IdentityServer / ASP.NET Identity

Microsoft Foundry or Ollama
Optional chat and embedding models

PaymentProcessor
Simulated payment workflow

Azure Container Apps
Optional deployment target





Requirements: observable behaviour and boundaries
The following requirements are derived from APIs, handlers, configuration, and the AppHost wiring.

Behaviour	Evidence in implementation	Important alternate outcome
Browse, filter, and search catalog items	Catalog API supports versioned item listing, filters, facets, pictures, and semantic search.	Search/model features are optional; basic catalog endpoints do not require AI.
Manage a buyer's basket	Basket gRPC service reads and changes the buyer basket, backed by Redis.	Unauthenticated update/delete requests are rejected; get for no identity returns an empty response.
Authenticate web and mobile clients	Identity.API configures OpenID Connect/OAuth clients and scopes.	Login and token issuance are handled by Identity.API, not the storefront itself.
Create and manage orders	Ordering.API exposes draft/create/get/cancel/ship operations and requires authorization for order routes.	Requests missing the required request ID for identified operations are rejected; duplicate requests are handled idempotently.
Validate order stock and payment asynchronously	RabbitMQ integration events connect Ordering, Catalog, and PaymentProcessor.	Rejected stock or failed simulated payment changes the order away from the success path.
Manage webhook subscriptions	Webhooks.API provides authenticated subscription CRUD and checks callback grant URLs.	Invalid grant URL verification is rejected.
Notify users about order changes	WebApp subscribes to order-status events and sends status notifications.	Notification delivery is asynchronous and follows event publication.
Run the system locally as a distributed application	Aspire AppHost declares services, databases, Redis, RabbitMQ, and optional AI resources.	Local startup requires the Aspire CLI and a running OCI-compatible container runtime.
Known constraints from the repository: PostgreSQL, Redis, and RabbitMQ are configured as containers. The README warns that this deployment topology is intended for evaluation and demonstrations, not production data. Payment is simulated. Foundry/Ollama are optional. These are repository-level observations, not a full production readiness assessment.

Architecture: containers and interactions
C2 — Container View
Data and messaging

Application services and workers

Gateway and identity

Client applications

OIDC

OIDC

OIDC

HTTP/REST

gRPC

HTTP/REST

HTTP/REST

HTTP through gateway

HTTP through gateway

Catalog and order routes

Order routes

Identity routes

WebApp
ASP.NET Core / Blazor Server

MAUI ClientApp
Cross-platform native client

MAUI HybridApp
Blazor Hybrid client

WebhookClient
Blazor management UI

Mobile BFF
YARP reverse proxy

Identity.API
IdentityServer / ASP.NET Identity

Catalog.API
Versioned REST API and search

Basket.API
gRPC basket service

Ordering.API
REST API and order domain

Webhooks.API
REST subscription service

OrderProcessor
Grace-period background worker

PaymentProcessor
RabbitMQ payment worker

PostgreSQL + pgvector

Redis

RabbitMQ





Container	Responsibility
WebApp	Blazor interactive-server storefront: catalog, basket, checkout, order views, authentication, webhook UI, and order-status notifications.
MAUI ClientApp	Cross-platform native app with catalog, basket, identity, location, and order services; it supports mock or live service implementations.
MAUI HybridApp	.NET MAUI Blazor Hybrid client configured to request catalog data through the Mobile BFF.
WebhookClient	Authenticated Blazor client for webhook subscription management.
Mobile BFF	YARP reverse proxy with routes for catalog, orders, and identity used by the mobile clients.
Identity.API	IdentityServer and ASP.NET Identity; account, consent, logout, and token flows.
Catalog.API	Versioned REST catalog API, filtering, facets, item pictures, AI semantic search, EF Core persistence, and catalog events.
Basket.API	Authenticated gRPC basket operations and Redis persistence; consumes order-started events to clear a basket.
Ordering.API	Versioned REST order API, MediatR commands/queries, domain aggregates, PostgreSQL persistence, and integration-event outbox.
Webhooks.API	Authenticated webhook subscription API and event-to-callback handling.
OrderProcessor	Periodically finds submitted orders beyond their grace period and publishes confirmation events.
PaymentProcessor	Consumes stock-confirmed events and publishes simulated payment success/failure events.
Data stores and shared infrastructure
Store/resource	Consumers	Role
PostgreSQL identitydb	Identity.API	ASP.NET Identity and identity data.
PostgreSQL catalogdb	Catalog.API	Catalog data, pgvector embeddings, and catalog integration-event outbox.
PostgreSQL orderingdb	Ordering.API, OrderProcessor	Orders, buyers, payment methods, idempotency requests, and outbox records.
PostgreSQL webhooksdb	Webhooks.API	Webhook subscriptions.
Redis redis	Basket.API	Customer basket JSON keyed by buyer identity.
RabbitMQ eventbus	APIs, clients, and workers	Integration events over the eshop_event_bus exchange.
eShop.ServiceDefaults	.NET service projects	Health checks, OpenTelemetry, HTTP resilience, service discovery, and defaults.
EventBus / EventBusRabbitMQ	Event-producing and consuming apps	Integration-event abstraction, RabbitMQ routing, subscriptions, retries, and trace propagation.
IntegrationEventLogEF	Catalog and Ordering	Transactional outbox persistence and event publication state.
C3 — Component View
Catalog.API

Ordering.API

WebApp

gRPC

HTTP

HTTP

Razor Components

OIDC/cookie auth

BasketState / BasketService

CatalogService / OrderingService

Order status handlers / notifications

Orders API

MediatR pipeline
Logging, validation, transaction

Command/query handlers

Order and Buyer aggregates

Repositories / OrderingContext

Integration-event outbox

Catalog endpoints

CatalogContext

Stock and payment event handlers

Catalog outbox

RabbitMQ

orderingdb

catalogdb

Basket.API

Redis





Key component responsibilities:

WebApp: registers HTTP/gRPC clients, OIDC, event subscriptions, basket state, catalog/order services, and order notifications.
Catalog.API: minimal API endpoints use CatalogContext; semantic search uses an optional embedding generator; event handlers check stock and publish results.
Ordering.API: API endpoints dispatch through MediatR. Pipeline behaviors provide logging, validation, and transaction handling. Handlers apply domain rules through the Order and Buyer aggregates and persist through EF repositories.
Basket.API: gRPC service resolves the authenticated buyer identity and delegates basket storage to RedisBasketRepository.
Identity.API: controllers and IdentityServer configuration use ASP.NET Identity and ApplicationDbContext.
Webhooks.API: API endpoints validate ownership and callback grants; subscribed event handlers send outgoing notifications.
Workers: OrderProcessor owns grace-period polling; PaymentProcessor owns the simulated payment response.
Shared libraries: ServiceDefaults, EventBusRabbitMQ, and IntegrationEventLogEF are shared implementation modules, not separately deployed services.
Code: tracing behaviour to implementation
The AppHost is the distributed application's composition root. Its project path is selected by aspire.config.json, and it registers infrastructure, service endpoints, dependencies, launch profiles, and optional Foundry provisioning.

Code area	Implementation concern
AppHost.cs	Creates resources and wires service references/startup dependencies.
WebApp/Program.cs	Web host entry point, Razor Components, middleware, and routes.
WebApp/Extensions.cs	Web authentication, client registrations, event subscriptions, and application services.
CatalogApi.cs	Catalog endpoints, versioning, filters, and item operations.
CatalogContext.cs	Catalog EF Core model, pgvector extension, and outbox mapping.
BasketService.cs	gRPC basket operations and authenticated buyer identity handling.
RedisBasketRepository.cs	Basket JSON serialization and Redis key/value operations.
OrdersApi.cs	Order HTTP endpoints and request-ID validation.
CreateOrderCommandHandler.cs	Create-order business flow and persistence request.
Order.cs	Aggregate invariants and order status transitions.
OrderingContext.cs	EF Core Unit of Work and domain event dispatch.
RabbitMQEventBus.cs	RabbitMQ exchange, publish/subscribe, retry, acknowledgements, and trace context.
Extensions.cs	OpenTelemetry, resilience, service discovery, and health endpoints.
Code-level model: order domain
«AggregateRoot»

Order

+OrderStatus OrderStatus

+Address Address

+IReadOnlyCollection<OrderItem> OrderItems

+SetAwaitingValidationStatus()

+SetStockConfirmedStatus()

+SetPaidStatus()

+SetShippedStatus()

+SetCancelledStatus()

«AggregateRoot»

Buyer

+string IdentityGuid

+string Name

«ValueObject»

Address

+string Street

+string City

+string Country

OrderItem

+int ProductId

+string ProductName

+decimal UnitPrice

+int Units

PaymentMethod

«UnitOfWork»

OrderingContext

+SaveEntitiesAsync()

+BeginTransactionAsync()

+CommitTransactionAsync()





The ordering implementation follows DDD and CQRS patterns. Order controls its items and status transitions; MediatR separates endpoint concerns from command/query handlers; OrderingContext.SaveEntitiesAsync dispatches domain events; and integration events are recorded in an outbox as part of the database transaction before publication.

Execution: startup, workflows, and operations
Runtime deployment view
optional mode

Optional AI resources

Microsoft Foundry

Ollama / Open WebUI

.NET application processes

Identity.API

Catalog.API

Basket.API

Ordering.API

Webhooks.API

WebApp

WebhookClient

OrderProcessor

PaymentProcessor

Mobile BFF / YARP

OCI-compatible container runtime

PostgreSQL + pgvector

Redis

RabbitMQ

Aspire AppHost
Distributed application model

Aspire Dashboard





The documented local start command is aspire run from the repository root. The AppHost starts the .NET processes and local infrastructure, and the Aspire dashboard reports endpoints and resource status. The AppHost also configures an Azure Container Apps environment for deployment. Refer to the repository README for prerequisites and deployment commands.

Checkout and order lifecycle
Webhooks.API
PaymentProcessor
OrderProcessor
Catalog.API
RabbitMQ
orderingdb
Ordering.API
Basket.API
Identity.API
WebApp
Webhooks.API
PaymentProcessor
OrderProcessor
Catalog.API
RabbitMQ
orderingdb
Ordering.API
Basket.API
Identity.API
WebApp
alt
[Payment succeeds]
[Payment fails]
alt
[Stock available]
[Stock rejected]
Customer
Sign in
OIDC authorization code flow
Tokens
Add items to basket
gRPC basket operation
Basket response
Checkout
Create order with x-requestid
Persist order and outbox in transaction
API response
OrderStarted
Delete customer basket
Find submitted orders past grace period
GracePeriodConfirmed
Confirm grace period
Move order to validation
OrderStatusChangedToAwaitingValidation
Validate stock
OrderStockConfirmed
Set stock confirmed
OrderStatusChangedToStockConfirmed
Process simulated payment
OrderPaymentSucceeded
Set paid
OrderStatusChangedToPaid
OrderPaymentFailed
Handle payment failure
OrderStockRejected
Cancel/reject order
Order status integration events
Relevant events for catalog behavior
Relevant events for webhook delivery
Customer




This is a distributed workflow: checkout is a synchronous API interaction, while grace-period processing, stock validation, payment, and status notifications proceed asynchronously. The outbox makes event records transactional with the owning database changes; RabbitMQ carries integration events between services.

Catalog and semantic search
Embedding model
catalogdb
Catalog.API
WebApp
Embedding model
catalogdb
Catalog.API
WebApp
Customer
Browse or filter products
Versioned catalog request
Query items and facet counts
Catalog results
Paginated response
Search by meaning
Semantic search request
Generate query embedding
Embedding vector
Similarity query with pgvector
Ranked items
Search results
Customer




Semantic search depends on an embedding model configured through Foundry or Ollama. The AppHost's Foundry path is enabled with UseFoundry; the Ollama integration exists in the AppHost extension, but its current local boolean is disabled by default. Treat this as configuration-specific rather than assuming an AI provider is always running.

Execution and operational concerns
Concern	Repository evidence and boundary
Startup and composition	aspire run selects the configured AppHost; the AppHost declares dependencies and startup ordering.
Background scheduling	OrderProcessor loops at a configured interval and queries submitted orders older than the configured grace period.
Messaging and retry	RabbitMQEventBus uses a retry pipeline for publishing and acknowledges consumed messages. Its source notes that a real-world dead-letter exchange should be considered; failures are logged, but a message is still acknowledged.
Transactional events	Ordering and Catalog use IntegrationEventLogEF to persist outbox records alongside database work, then publish them to RabbitMQ.
HTTP resiliency	ServiceDefaults applies standard resilience and service discovery to configured HTTP clients.
Health	Development hosts expose /health and /alive through ServiceDefaults.
Observability	ServiceDefaults configures OpenTelemetry logging, metrics, and tracing, and enables OTLP exporters when an OTLP endpoint is configured.
Feature configuration	Foundry is controlled by UseFoundry; Ollama and embedding/chat clients depend on configuration; simulated payment depends on PaymentOptions.PaymentSucceeded.
Production delivery	The repository documents Azure Container Apps deployment, but does not by itself establish a particular organization's release pipeline, alert policy, or production service-level objectives.
5. Evidence matters
A system study should distinguish what has been verified from what is only inferred. This document uses three labels:

V — Verified: confirmed through code, configuration, tests, contracts, or migrations.
L — Likely: inferred from available evidence but not yet confirmed.
U — Unknown: not examined or not established.
The architecture and runtime descriptions above are V when tied to the cited repository code/configuration. Business goals beyond the e-commerce use cases in the README and application behavior are L unless confirmed by product stakeholders. Production topology, operational ownership, actual service-level objectives, alerting, and release practices are U from this repository study alone.

A plausible explanation is not automatically a verified fact. The objective is not to document everything, but to develop an accurate understanding of the system and make unknowns visible.

6. Where this technique can be used
B.R.A.C.E. can be applied to:

Understanding an unfamiliar codebase.
Joining a new engineering team.
Taking ownership of an existing service.
Investigating a production issue.
Evaluating an architectural change.
Preparing to contribute to an open-source project.
Understanding a feature before implementing it.
The depth of the study should match the problem. A complete system study and a small pull-request review do not need the same amount of documentation.

Conclusion
Understanding software requires more than reading code. It requires connecting business intent, requirements, architecture, implementation, and execution.

B.R.A.C.E. provides a structured technique for doing that, using the C4 Model as its architectural foundation.

B.R.A.C.E. is the technique. C4 provides the architectural model. eShop is the first study.

Author: Jatinderpal Singh
Domain: Software Architecture · System Understanding · Distributed Systems
Technique: B.R.A.C.E.
Architectural foundation: C4 Model
First practical study: eShop Architecture Study

