---
id: bits-api-s2-cheatsheet
title: "Session 2 cheatsheet: cloud-native architecture"
sidebar_label: "Cheatsheet"
sidebar_position: 99
slug: /bits/api-driven-cloud-architecture/session-2/cheatsheet
description: "One-page revision sheet for session 2: modern application requirements, cloud-enabled, cloud-based and cloud-native, microservices, serverless, DevOps, GitOps and containers."
tags: [bits, cheatsheet]
---

**In one line.** Modern platforms need zero downtime, fast feedback, multi-device support and data-driven design at huge scale, which pushes teams from one monolith on a rented server to small services in containers, delivered by automated pipelines and sometimes run as serverless functions.

## The session on one page

```mermaid
flowchart TB
  R["1 Requirements<br/>4 general + 11 quality attributes"] --> S["2 Four shifts<br/>monolith to microservices<br/>on-prem to cloud<br/>VM to container<br/>old CI/CD to cloud-native CI/CD"]
  S --> M["2 Three models<br/>cloud-enabled, cloud-based, cloud-native"]
  M --> MS["3 Microservices<br/>vs monolith"]
  MS --> SL["4 Serverless<br/>FaaS, Lambda"]
  MS --> DO["5 DevOps, CI/CD<br/>GitOps"]
  DO --> CT["5 Containers<br/>Docker, Kubernetes"]
  M --> CN["2 CNCF ecosystem"]
```

## Chapter 1: Modern application requirements

### Welcome and the plan for session 2

- Session 1 covered API and cloud basics; session 2 covers why particular technologies are used.
- Agenda in order:
  - Modern application requirements (Netflix, Amazon Prime Video, Disney Hotstar).
  - Why cloud-native came about and how it evolved.
  - Cloud-enabled vs cloud-based vs cloud-native.
  - Ecosystem: microservices, service mesh, serverless, DevOps, GitOps.
  - A few things on containers and Kubernetes.

### The platforms and the two groups of requirements

- Platforms: streaming and OTT (over the top), social media, e-commerce. All serve millions of users at once.
- Two groups: general requirements, and quality attributes (non-functional requirements).
- Reference for the requirements: the book Cloud Native Patterns by Cornelia Davis (Manning, 2019).

### Zero downtime

- Downtime = the period when the application is unavailable.
- Zero downtime = keep it available continuously, including during updates or patching.
- Example: a banking app stays usable while a developer deploys a new version.
- Techniques: redundant instances, load balancers, rolling deployments.
- No guarantee. It is a design objective, not a promise.

### Streaming and OTT platforms

- Examples: Netflix, Amazon Prime Video, Disney Hotstar.
- Must handle: authentication, video delivery, subscriptions, recommendations, playback requests.
- Needs: high availability, low latency, scalability.
- Latency = delay between request and response. Buffering is a symptom of insufficient delivery performance.

### Social media applications

- Examples: Instagram, Facebook, Twitter.
- Users continuously upload photos, post messages, send notifications, interact.
- Sudden spikes: a celebrity posts and millions react. The system must absorb the surge.
- Must store enormous content and retrieve it efficiently.

### E-commerce applications

- Functions: browsing, inventory, carts, orders, payments, shipping.
- Big sale (such as the Big Billion Day): traffic rises dramatically and continuously.
- If the payment service fails, users cannot buy although the rest works.
- Lesson: separate responsibilities so one failure does not stop everything.

### Data deluge

- Data deluge = extremely large, continuously growing data volume.
- Infographic "Every Minute of the Day (2020)": each wedge is one service's activity in one minute (messages, videos, searches, transactions).
- Consequence: scalable, efficient processing, reliable data management, without losing reliability or performance.

### General requirements (the four)

| Requirement | Point | Example |
| --- | --- | --- |
| Zero downtime | Always available, even during updates | Redundant instances, load balancer, rolling deployment. Not a guarantee |
| Shortened feedback cycles | Release often so problems and customer needs surface early | Release every few months becomes frequent releases |
| Mobile and multi-device | Back end serves web, phone, tablet, laptop | Several front ends share the same back-end APIs |
| Data-driven | Collected data guides decisions | Netflix recommends from viewing behaviour; e-commerce from purchase and viewing history |

### Shortened feedback cycles: deploy frequency table

| Company | Deploy frequency | Per year |
| --- | --- | --- |
| Amazon | 23,000 a day | 8,395,000 |
| Google | 5,500 a day | 2,007,500 |
| Netflix | 500 a day | 182,500 |
| Facebook | 1 a day | 365 |
| Twitter | 3 a week | 156 |
| Typical enterprise | once every 9 months | about 1.3 |

- The enterprise waits 274 days between releases and has low or medium reliability and customer feedback.
- Amazon releases about 6.3 million times as often as the enterprise (8,395,000 / 1.33). Hours between Amazon releases: 24 / 23000 = 0.0010.
- Wrong unit trap: 3 per week read as 3 per day would give 1,095 instead of 156.
- Table figures are quoted from the slide, not independently checked.

### Quality attributes (non-functional requirements, eleven)

| Attribute | Meaning | Example |
| --- | --- | --- |
| Scalability | Handle increasing workload | A sale brings more users |
| Performance | Speed and efficiency | A product page that loads quickly |
| Availability | Accessible when needed | Banking reachable around the clock |
| Reliability | Operates correctly over time | A placed order is processed consistently |
| Interoperability | Works with other systems | A payment API integrated with the bank |
| Testability | Ease of testing | Test an individual service |
| Usability | Ease of use | A simple checkout |
| Modifiability | Easy to change functionality | Update the recommendation logic |
| Security | Protection against unauthorised access | Authentication, encryption, authorisation |
| Portability | Easy to move between environments | A container on different hosts |
| Maintainability | Easy to improve or update | Update one small service independently |

### More from the course material (chapter 1)

- Flipkart Big Billion Dollar Day: launched 6 October 2014, big discounts in 70+ categories, flash sales, a lucky draw; Nokia Lumia 525 and Samsung Galaxy Tabs sold at throw-away prices; three lakh orders in 6 hours.
  - Opening time: chapter 1 gives 8 am, chapter 3 gives midnight. The sources disagree, so do not quote one.
  - Negatives: site crash under traffic; selected products vanished from carts or showed sold out after recovery; money deducted but order not executed; big complaints, reviews hidden, no refund, no cancellation.
  - Architecture reading (an addition, not a post-mortem): crash = scalability and availability; vanished carts and sold-out items = reliability; money without order = consistency between payment and order.
- Hotstar: question is how 25.3 million concurrent users were handled. Concurrency chart: day one peak 13.9 million (New Zealand batting); day two 16.2 million then 25.3 million (India batting), then a sharp fall. Demand is spiky and follows events, so scale up fast and down afterwards.
- Platform groups on the slide: streaming and OTT, e-commerce, social media, data deluge.
- Shift in the last 6 to 7 years:
  - Monolith to microservices.
  - On-premises to cloud (AWS, Azure, GCP).
  - VM deployment to container deployment.
  - Traditional CI/CD (monolith, cloud-based or cloud-enabled, VM) to cloud-native CI/CD (microservices, Docker, Kubernetes).

### Chapter 1 demos

- Fixed servers vs scaling (invented numbers, 100 requests per second per server, demand 200 to 1,500 over 10 seconds):
  - 4 fixed servers (capacity 400) dropped 1,100, 1,100, 800 and 100 in seconds 5 to 8 = 3,100 of 6,400.
  - Scaling dropped 0, with up to 15 servers at the peak.
  - Server-seconds paid: fixed 40, scaled 64. Scaling costs more during the spike but fixed loses about half the sale traffic at the peak.
  - Numbers are made up, not from Flipkart or Hotstar.

## Chapter 2: Cloud-enabled, cloud-based and cloud-native

### The four shifts

| Shift | From | To | Key point |
| --- | --- | --- | --- |
| 1 | Monolith: users, products, orders, cart, payments, notification in one deployable unit | Microservices: each is a separate service | Update independently; scale only the service that needs capacity |
| 2 | On-premises: own infrastructure, own physical servers | Cloud (AWS, Azure, GCP): infrastructure and managed services on demand | Rent capacity instead of buying a server |
| 3 | VM with its own guest OS | Container: app plus dependencies, shares host OS | No OS of its own, so lighter. Starts in seconds, VM may take minutes. Good for packaging microservices |
| 4 | One build and deploy pipeline | Independent pipeline per service (order, payment, notification) | Rebuild only the changed service |

- Overall: cloud-native changes architecture, infrastructure, packaging and deployment practices.

### Evolution of cloud-native applications

| Era | Development process | Architecture | Deployment and packaging | Infrastructure |
| --- | --- | --- | --- | --- |
| About 1980 to 1990 | Waterfall | Monolithic | Physical server | Data centre |
| About 2000 | Agile | N-tier | Virtual servers | Hosted |
| About 2010 | DevOps | Microservices | Containers | Cloud |

- Waterfall: sequential stages (requirements, design, implementation, testing).
- Agile: short iterations, two or three week sprints, continuous feedback.
- DevOps: connects development and operations, automates the whole process.
- N-tier example: presentation, business and data access layers.
- Cloud-native = agile + DevOps + microservices + containers + cloud, an overall engineering approach.

### Three cloud application models

- **Cloud-enabled**: existing legacy application that uses some cloud capabilities.
  - Bank example: mainframe app calls cloud-hosted services through APIs. Bank teller UI and Account API are cloud-native; the mainframe module with balances is not, and is reached only through the Account API.
  - On-premises organisation example: stores images in S3 or sends notifications through a cloud service.
  - Rule: if only some parts use cloud services and the main app still runs on its own infrastructure, it is cloud-enabled.
  - Slide: built traditionally as a monolith, depends on local resources and hardware, cannot exploit scalability because the architecture stays monolithic (mainframe applications).
- **Cloud-based**: the same app moved to cloud infrastructure with no redesign (on-premises to EC2 or Azure).
  - Benefits: no server management or backup worry, scale up and down, auto scaling, high availability such as 99.99 per cent, pay for what is used.
  - Correction: zero downtime and 99.99 per cent are targets the cloud makes easier, not guarantees. It is still monolithic, so scaling depends on design.
- **Cloud-native**: redesigned as services (product, payment, user, order, cart, notification), each developed, deployed and scaled independently.
  - Scaling example: more product traffic than user traffic, so scale only the product service.
  - Technologies: Docker, Kubernetes.
  - Definition: designing and operating software to take advantage of cloud computing, not only hosted there.
- Order of evolution: cloud-enabled, then cloud-based, now cloud-native.
- One-liners: enabled uses some cloud services, based runs fully on cloud infrastructure, native is designed for all cloud capabilities.

### What cloud-native means

- Built and operated to use cloud capabilities: scalability, elasticity, resilience, automated deployment.
- Uses continuous integration, a containerised approach, orchestrators and container engines.
- Definitions on the slide: Red Hat, small independent loosely coupled services; VMware, exploits the cloud delivery model; IBM, less about where it resides and more about how it is built and deployed.
- Summary: cloud is where we compute, cloud-native is how.
- Cloud-native apps: architected for a public cloud, built with cloud technologies, accessible and scalable, deliver new services continuously.

### Technologies pyramid (base to top)

- Cloud services at the bottom: compute and storage (Azure, AWS, Google Cloud).
- Containers: app packaged with dependencies.
- Microservices: architecture and code in smaller capabilities.
- DevOps at the top: development, test and release automation through CI/CD.
- Relationship: develop independently, package as a container, run on cloud infrastructure, deploy by automated pipeline.

### Cloud-native compared with cloud-based

- Design:
  - Cloud-native explicitly considers failure (many services, networking, databases, any can fail).
  - Resilient design: retries, circuit breakers, timeouts, redundant instances.
  - Circuit breaker stops repeated requests to a failing service, avoiding cascading failures.
  - Cloud-based was designed for availability.
- Implementation:
  - Cloud-native: containers and automated pipelines; build an image and deploy; dependencies are not installed by hand.
  - Cloud-based: migrated without redesign, so still needs configuration, software set-up or hardware provisioning, which is slower.
- Pricing:
  - Cloud-native: consumption-based (serverless charges by requests and resources used). Not always cheaper: container clusters and microservices have operational cost.
  - Cloud-based: pay as you go.
  - No approach is always cheaper; differences lie in architecture, automation, flexibility, utilisation.
  - Correction: the slide says cloud-based costs more because the team owns the whole stack (compute such as EC2, storage, monitoring and logging). Read with the above: cost depends on how it is built and used, so measure.
- Focus areas slide: design (think about failure, reliability), implementation (container images), pricing (consumption-based).

### Examples of cloud-native applications

| Company | Points |
| --- | --- |
| Netflix | Separate authentication, recommendations, playback, billing. If recommendations fail, users keep watching: fault isolation. Went cloud-native in 2016 and shifted to microservices |
| Uber | Rider, driver, location tracking, trip matching, pricing, payments as separate services. Prometheus collects metrics. Pricing can change without touching others. Over 4,000 independent microservices |
| Airbnb | Reservations, payments, listings separated so teams develop and deploy independently. Operates in 65,000 cities and, as of 2022, deploys 3,500 microservices per week (slide figures) |

- What they show: microservices let large organisations develop, scale and deploy independently.

### CNCF

- Cloud Native Computing Foundation, part of the Linux Foundation, vendor neutral, an ecosystem across platforms.
- 24 graduated projects (stable in production):

| Project | What it does |
| --- | --- |
| Kubernetes | Orchestrates containerised applications |
| Prometheus | Collects metrics |
| Helm | Manages and packages Kubernetes applications |
| Envoy | High-performance proxy, used in a service mesh |
| Argo CD | GitOps-based continuous delivery |

- Incubating (slide says 37):

| Project | What it does |
| --- | --- |
| gRPC | Service communication, alternative to REST |
| Thanos | Long-term storage and querying for Prometheus |
| OpenTelemetry | Standard for traces, metrics, logs |

### Chapter 2 demos

- Classifier with three yes/no questions: on-prem mainframe calling an account API gives cloud-enabled; in-house web app moved to EC2 gives cloud-based; microservices in containers on the cloud gives cloud-native. Real apps sit on a spectrum.
- Circuit breaker (threshold 3, cooldown 4, 10 ticks, recommendations always failing):
  - Playback streams on every tick (fault isolation).
  - Ticks 1 to 3 reach the failing service; breaker opens after the third failure.
  - Ticks 4 to 6 rejected without sending; tick 7 retries after cooldown, fails three more times, opens again.
  - 6 of 10 requests reached the failing service (10 of 10 without the breaker).
  - Longer cooldown means fewer requests reach it, but recovery is noticed later.
  - The retry-after-cooldown design is the common one, not necessarily the exact algorithm taught.

## Chapter 3: Monolithic and microservices architecture

### Case study: Flipkart's big billion sale

- Launched 6 October, 70+ categories, flash sales, promotional offers.
- Why take this case: an ordinary e-commerce load is predictable, a major sale is not. Millions open the same product pages, check availability, add products, go to checkout.
- Overloaded server, database and resources if not designed for it.
- Flow of consistency: catalogue, then inventory, then order, then payment.
- Large events need capacity planning, performance testing and resilient architecture.
- Symptoms: crash, products vanished from carts, sold out even after recovery, money deducted without order, complaints.

| Problem | Cause | Fix |
| --- | --- | --- |
| 1 Insufficient capacity | 10,000 concurrent requests suddenly 100,000 | Add application instances, load balancer |
| 2 Database bottleneck | Thousands buy the same product, simultaneous reads and writes, stock inconsistent | Transactional updates, concurrency control, inventory reservation |
| 3 Cart inconsistency | Cart only in memory of one server, server fails | Preserve user sessions across instances |
| 4 Payment and order coordination | Payment processed but order service unavailable (a distributed transaction problem) | Idempotency keys, durable event queues, compensating transactions |

- Idempotency example: same payment requested twice, customer not charged twice.
- Lesson: scaling is not enough; reliable coordination between services and databases is also needed.

### Case study: Hotstar and 25 million concurrent users

- Predict and prepare: predicted traffic, stress tested, had compute and scaling ready.
- Scale on load: watch the workload and add nodes in parallel; if load roughly doubles, a 100-node cluster may add another 100, then shrink.
- Auto scaling and observability named.

| Technique | What it did |
| --- | --- |
| CDN | Servers closer to users, less load on origin, uninterrupted viewing |
| Load balancing | Spreads requests across instances |
| Auto scaling | Adds instances when traffic rises, for example a big sports event |
| Caching | Frequent data in cache, fewer repeated database operations |
| Monitoring | Latency, error rate, CPU utilisation, throughput |
| Adaptive bit rate streaming | Fast connection gets high resolution, others lower bit rate, less buffering |

- All implemented before the event. These are general large-scale streaming techniques.

### Monolithic architecture

- Packaged and deployed as one unit. May have modules but is one deployable application.
- Modules call each other directly; easy to deploy; a change to one module means rebuild and redeploy everything.
- Used first because easy to develop and test; hurts when very large and tightly coupled.
- Layers figure: user interface, business layer, data interface over one database.
- "Monolith" means composed all in one piece. If all functionality must be deployed together, it is a monolith.

### Food delivery as a monolith

- Functions: customer management, restaurant management, menu browsing, order placement, payment, delivery tracking.
- Order workflow: check menu, create order, process payment, update delivery.
- Logically different, but one deployment. A bug fix means rebuild, test, deploy the whole app. Well-organised modules still share a deployment boundary.
- Hexagon figure: REST API, web UI, order, restaurant and delivery management, notification, billing, payments in one app; MySQL adapter; adapters to Twilio (messaging), AWS SES (email), Stripe (payments).

### Limitations of a monolith

| Limit | Point | Example |
| --- | --- | --- |
| 1 Technology barrier | New technology means a different runtime and tight integration. Slide: rewrite the application | Java app, later Python for machine learning |
| 2 Scalability | Whole application scales, including modules that did not need it; redeploy everything for a search change | Search gets far more traffic than registration |
| 3 Complexity (size) | Thousands of classes, functions, dependencies; effects of a change hard to see | Grows unmanageable |
| 4 Difficult maintenance | New developer learns a large part; shared code changes hit unrelated features | Maintenance-project problem |

- Shopping cart use case, four scenarios: agility (any change rebuilds all), hybrid technologies (C#, Java, Python skills forced into one), fault tolerance (a broken cart debit means rebuild, retest, redeploy all), scalability (cannot scale selectively).

### What microservices are

- Four properties: autonomous, loosely coupled (well-defined interfaces), independently deployable, organised around a business domain.
- Single responsibility principle (the S in SOLID): gather what changes for the same reasons, separate what changes for different reasons. Restaurant rules and payment rules change for different reasons, so separate services.
- In short: an independently manageable business capability.
- Hexagon figure: services 1 to N around a business domain; number grows with the domain.

### Why microservices are needed

- Independent scaling (scale restaurant search alone), faster releases (new recommendation algorithm without touching the rest), fault isolation (recommendation fails, others continue).
- Costs: network communication, data consistency challenges, extra infrastructure, operational complexity.
- If you need independent development and scaling, the benefit outweighs distributed-system complexity.

### Example architecture

- Service decomposition into back-end services, each reached through APIs.
- Client calls the API gateway (common entry point), which routes to the right service. Five services in the figure.
- Services talk through APIs or asynchronous messaging; each may have its own database.

### The market for cloud microservices

- Reasons for adoption: faster feature releases, support for changing traffic, fewer dependencies between teams.
- Cloud makes provisioning easier. Microservices do not require the cloud; a monolith can run in the cloud.
- Mordor Intelligence projection: USD 1.33 billion (2023) to USD 3.72 billion (2028), CAGR 22.88 percent; Asia Pacific fastest growing, North America largest; players IBM, Microsoft, AWS, Tata Consultancy Services, Salesforce. Source's projections, not verified.

### Food delivery as microservices

- Services: customer, restaurant, kitchen, order, payment (figure adds delivery, accounting, notification).
- API-first design: define the interface before or alongside the internals. Order service: `GET /orders/123` gets order 123, `POST /orders` creates an order. Contracts differ per service.
- Benefits: other teams build against contracts without internals, less integration ambiguity, independent development.
- A service's data is private to it; each has its own database.

### CI/CD pipeline: monolith versus microservices

- Monolith: one build and release pipeline; one critical bug delays the whole release. Teams A to D merge into one release candidate.
- Microservices: pipeline per service, own build, test, deploy; one failure blocks only its lane.
- Advantages: higher deployment frequency, smaller release scope, easier failure isolation.
- FTGO monolith ("monolithic hell"): one repository, coordination overhead, long path from commit to production, changes queue for manual testing; large, complex, unreliable, hard to maintain.
- FTGO microservices: small autonomous teams, each with own repository and automated pipeline; services small, simple, reliable, easy to maintain.
- Deck deployment figures: Amazon 23,000 a day, Google 5,500 a day, Netflix 500 a day, Twitter 3 a week (not checked against a current source).

### Recent shift back towards a monolith

- Deck: Amazon Prime Video streaming moved from microservices plus serverless to a monolith, all components in one process on EC2 and ECS; claims 90 percent reduction in operational costs.
- Not verified against the original source. The lesson: microservices are a choice with costs, not a rule.

### Chapter 3 demos (Python 3.12, standard library)

| Mode | Monolith | Microservices |
| --- | --- | --- |
| ok | Order confirmed, search works | Order confirmed, delivery up |
| slow payment (0.3 s) | Order waits 0.3 s, cannot give up | Order service times out at 0.1 s, saves order as pending |
| payment down | Whole process dies, search also fails ("process is down: nothing works") | Order saved as pending (URLError), delivery still up |

- Cost of distribution: a network call can time out or fail. A pending order with unknown payment is what idempotency keys and compensating transactions solve (not implemented in the demo).

## Chapter 4: Monolith revisited, serverless computing and the questions

### Monolithic hell: the food ordering example

- FTGO (food to go) app. Monolithic hell = operational difficulty when tightly coupled.
- Five teams (restaurant management, payments, food, order delivery) in one application; all changes in one shared build; one failing test can block the release.
- Large single code base: communication and coordination overhead, hard to maintain. One pipeline (Jenkins CI, backlog, testing).

### The same system as microservices

- Separate pipelines per service (restaurant, delivery, order): built, tested, deployed independently; no single large application pipeline.
- A team changes only its service and deploys without redeploying others.
- Contract and integration tests live in each pipeline, reducing tight coupling.

### Challenging the assumption: shift back towards a monolith

- Assumption challenged: microservices are always better.
- Video monitoring workload at Amazon Prime Video: from microservices to a consolidated architecture; 90 percent reduction in operational cost (figure as stated, not rechecked).
- Why microservices cost: data between services over the network, communication overhead, serialisation, infrastructure, operational complexity.
- Change: processing components in a single process, hosted on ECS (Elastic Container Service). Removed unnecessary remote calls, less data transfer.
- Gist: choose architecture from requirements; sometimes a monolith is simpler, faster and cheaper.

### Serverless computing

- Definition: run application code without directly managing servers. Servers still exist; the provider handles provisioning and scaling.
- From a VM to a function: instead of a VM processing images, a function runs automatically when a new image is uploaded. That is function as a service (FaaS).
- Slide definition: deployment paradigm that runs on demand, consuming only the resources needed; build and run without managing infrastructure; focus on the core product. AWS Lambda, Google Cloud Functions (GCF), Azure Functions are FaaS. Example: thumbnail or medium image made on upload.
- S3 trigger figure: input source (S3 bucket), trigger, Lambda, output (resized image in another bucket).

### The serverless workflow

- Input source = a user or client. Build from managed services instead of maintaining an application server.
- Request path: client request, HTTP gateway, routes to function (Lambda), function queries database, returns response.
- Developer focuses on application logic; provider manages infrastructure.
- Lambda flow figure: 1 your code, 2 event sources (S3, API Gateway, DynamoDB, SNS, Kinesis, CloudFront, SES, CloudTrail, mobile app), 3 Lambda, 4 copies run in parallel, 5 pay only for what ran.
- Focus figure: layers from business logic, API, messaging and orchestration, storage and databases, compute, down to physical infrastructure. Serverless hands the lower layers to the provider.

### The AWS Lambda example

- User uploads a document, it lands in an S3 bucket, the upload event triggers Lambda, Lambda processes it and stores metadata in a database (maybe DynamoDB). No running VM to maintain.
- Serverless is more than compute: compute (Lambda, Fargate), data stores (S3, Aurora Serverless, DynamoDB), integration (EventBridge, API Gateway, SQS, SNS, Step Functions, AppSync).

### The serverless stack

- Three core components: compute (Lambda, Fargate), database service (DynamoDB, S3, Aurora Serverless), gateway service (API gateway).
- Call chain: client, API gateway, Lambda, database, and back. Lambda = business logic, database = storage, gateway = routing.
- Slide: Lambda integrates with many AWS services (API Gateway, DynamoDB, RDS form the basis) and supports many languages and runtimes.
- Demo architecture: Lambda Get and Post functions, DynamoDB, API Gateway; requests sent with Fiddler. One gateway, two functions, one table.

```mermaid
flowchart LR
  C[Client] --> G["API gateway<br/>routing"]
  G --> L["Lambda<br/>business logic"]
  L --> D[("Database<br/>storage")]
  D --> L
  L --> G
  G --> C
```

### Is the function a feature, or a replacement for a microservice?

- Inside the function: any code, such as sending an e-mail or resizing an image.
- Deploy: write in Java, Python or another language and deploy to Lambda.
- Triggers: an HTTP request, a file upload, a queue message. Lambda runs the function and processes the event.

### Can a function be stateful?

- Lambda is stateless by default: each request is processed independently.
- State lives in external storage (S3, RDS, DynamoDB), shared across invocations. Example: one request stores an order, another retrieves it.
- Correction: a warm container may be reused, so in-memory values can survive. Never rely on it; treat each invocation as fresh.

### Function as a service, recap

- You write a function; a trigger event occurs; Lambda receives it; the environment runs the function; the result returns.

### A simple example

- A worked example is covered in a separate webinar session; the chapter demo shows the idea.

### If cloud-based is a monolith on cloud, why is there hardware effort?

- Infrastructure (hardware) is managed by the provider in both cases.
- Cloud-native: provider takes care of everything. Cloud-based: you deploy your application code (a monolith) and the provider manages hardware.
- Auto scaling exists for cloud-based, but depends on architecture. A monolith can be cloud-based; microservices can be too. Effort depends on application design.

### Course administration

- Slides for session 1 are uploaded; session 2 slides and a handout follow.

### What kind of questions come in the exam?

- Situation (scenario) based: given a scenario, answer from it. Example: identify monolithic vs microservice and which performs better.
- No numericals in this course. Small code snippets may appear in later sessions.
- First sessions are basics; later the course covers NLP-based APIs, then machine learning APIs: RAG chatbots, computer vision and speech APIs.

### Overlap with an earlier course and exam pattern

- Initial content is the basics, so it overlaps with the earlier course; going forward the course is on machine-learning-based APIs. Exam pattern stays scenario-based.

### Drawbacks of serverless

- Not best for long-running applications (no control over the environment).
- Vendor lock-in.
- Cold start: Lambda keeps containers alive for a while (slide: 30 to 45 minutes); for a new request without a warm container, a new one is created, costing latency.
- Warning: keep-alive time is not a guarantee; design as if any call may be cold.

### MCQs on serverless

| Question | Answer |
| --- | --- |
| Main advantage of serverless | Reduced manual server management |
| NOT a component of the AWS serverless stack | Virtual machine service |
| Main role of Lambda | The compute service (the gateway handles HTTP) |
| A drawback of serverless | Vendor lock-in |
| What happens in a cold start | A new container is created because no warm one exists |

### Chapter 4 demo (toy dispatcher)

| Setting | Cold | Warm | local_counter | Result |
| --- | --- | --- | --- | --- |
| keep_warm = False | 4 (c1 to c4) | 0 | 1 in every container | fetch of `o1` still 200 from the external store |
| keep_warm = True | 1 | 3 | climbs to 4 in c1 | memory looks like it works until a cold start |

- Order `o9` returns 404 in both: the store has no such order; the function did not fail.

## Chapter 5: DevOps, CI/CD, GitOps and containers

- Note: the deck covers these topics in slide order.

### Need for DevOps

- Business wants enhancement with agility and stability. Development wants change agility; operations wants change stability.
- Agile fixes the gap between business and development; DevOps fixes the gap between development and operations.
- Wall of conflict sits between development and operations.

### DevOps: definition

- 1: aligning IT development and maintenance operations with better communication.
- 2 (Microsoft): "union of people, process, and products to enable continuous delivery of value to the customers". People = culture, process = DevOps methodology, products = tools.

### DevOps dimensions

- A philosophy that enhances collaboration. People (who does it, shared responsibility), process (how), tools (what we use).
- Overlaps: scale, share, automate; the centre where all three meet is a win.

### DevOps process

- Infinity loop. Dev: plan, code, build, test. Ops: release, deploy, operate, monitor.
- Supporting practices: source code, version control, infrastructure as code, provisioning, configuration management, automation, quality control, CI, continuous delivery or deployment, visualisation, logging, virtualisation, containerisation.

### CI/CD practices in DevOps

- Continuous integration, continuous delivery, continuous deployment: short cycles between merging code and updating applications.
- Goals: reduce cost, save time, mitigate risk by delivering in small pieces.

| Practice | Stages |
| --- | --- |
| Continuous integration | Code changes, build, unit tests, deploy to staging |
| Continuous delivery | Those, plus acceptance tests, manual approval, deploy to production, smoke tests |
| Continuous deployment | Same as delivery with no manual approval |

### Continuous Integration (CI)

- Developers commit and push to a shared repository (such as Git), usually several times a day.
- Run unit tests locally before each commit as an extra check.
- The CI service builds and runs unit tests automatically to catch errors immediately.

### CI workflow

- 1 check out code from source control; 2 commit changes; 3 CI server starts a build; 4a clean build triggers unit and integration tests; 4b on failure the developer is notified of the build failure; 5 developer is notified of test results.

### Continuous Delivery and Continuous Deployment

- Delivery: changes are prepared for production; the artefact goes to staging where advanced tests run (integration, acceptance, load, end-to-end); deploy to production after manual approval.
- Deployment: extends delivery; changes are deployed to production automatically.
- Only difference: manual approval.
- A pipeline is a series of steps performed in order to deliver a new version: source control, build, staging, production. The slide cites an AWS page on continuous integration.

### Team formation

- Traditional: IT split into Development, Quality, Operations.
- DevOps: IT split into Team 1, 2, 3, each with developers, testers and operations people.

### GitOps

- Term coined in 2017 in a blog series by Alexis Richardson, co-founder and CEO of Weaveworks. Used in the cloud-native and Kubernetes communities.
- Definition: best practices and principles for managing application and infrastructure configuration, using Git as the single source of truth for declarative configuration and version control.
- Developer-centric, with fully automated pipelines or workflows.
- Atlassian: "code-based infrastructure and operational procedures that rely on Git as a source control system".
- GitLab: operational framework applying DevOps practices (version control, collaboration, compliance, CI/CD) to infrastructure automation.
- GitOps and infrastructure as code (IaC): 1 create a pull or merge request against main, 2 run CI, 3 approve, 4 run CD, then deploy to an environment such as Kubernetes or AWS.
- In a nutshell: infrastructure code, configuration management and application code in Git; a change triggers a pipeline that updates the runtime to match.

### GitOps tooling

| Tooling type | Example |
| --- | --- |
| Git code repository | Git |
| Git management tool | Bitbucket, GitHub, GitLab |
| Continuous integration | CircleCI, Jenkins, Jenkins X, GitHub Actions |
| Continuous delivery | ArgoCD, FluxCD, Spinnaker |
| Container registry | Docker Hub, AWS ECR, GHCR |
| Infrastructure provisioning | AWS CloudFormation, Pulumi, Terraform, AWS SAM |
| Configuration manager | Ansible, Chef, Puppet, Helm charts (Kubernetes specific) |
| Container orchestration | Kubernetes, Nomad |

### Containers: singer analogy

- A singer finds the mike broken at one concert and the speakers broken at another, so he carries his own mike and speakers everywhere. A container is that equipment: the software brings what it needs, so the environment cannot break it.

### What are containers, Docker, Kubernetes

- Container: standard package with code, runtime, system tools, system libraries and settings. Favoured for microservices.
- Docker: popular, lightweight, portable, self-sufficient. Bundle = code, binaries, dependencies, so it runs wherever Docker runs (a Python app with libraries, a Java JAR). Layers: infrastructure, OS, Docker engine, apps each with own dependencies.
- Kubernetes (K8s): container orchestration tool; manages deployment, scaling and operation of containers on a platform like Docker. Developed at Google labs, donated to the CNCF, open source, written in Golang.
- Virtual machines vs containers: containers share the host OS under Docker; each VM carries a guest OS above a hypervisor. The weight row (containers lighter) is the usual consequence; size and start-up gain not measured in the chapter.

### Chapter 5 demos

- Toy pipeline lint, test, build, deploy:
  - Commit 1: all four pass (2 files clean, 3 tests passed, built app-1.0.tar, deployed).
  - Commit 2: `t_sub` fails, build and deploy SKIPPED, `deployed` is None. Broken change never reaches production.
  - No approval step, so it models continuous deployment; add an approval flag before `deploy` for continuous delivery.
- GitOps reconcile loop: cycle 1 finds 4 differences (api replicas, missing cache, leftover old-job, old web image) and fixes them; cycle 2 finds 0; a manual change (api replicas 5) is reverted in cycle 3 because Git says 2. Final in sync: True. ArgoCD and FluxCD run this loop continuously.

## Formulas and numbers to remember

```text
releases per year = releases per day x 365
servers needed    = ceil(requests per second / capacity per server)
```

In words: convert every deployment rate to one unit before comparing, and round server counts up.

Worked example: Amazon 23,000 per day gives 23,000 x 365 = 8,395,000 a year. An enterprise releasing once every 9 months gives 12 / 9 = about 1.3 a year, which is 274 days between releases. At 100 requests per second per server, 1,500 requests need 15 servers.

| Item | Number |
| --- | --- |
| General requirements, quality attributes | 4 and 11 |
| Fixed fleet demo | 3,100 of 6,400 dropped; scaling 0 |
| Server-seconds paid | Fixed 40, scaled 64 |
| Circuit breaker demo | 6 of 10 reached the failing service |
| Hotstar peaks | 13.9, 16.2, 25.3 million concurrent |
| Flipkart | 6 October 2014, 70+ categories, three lakh orders in 6 hours, 10,000 to 100,000 requests |
| Prime Video | 90 percent cost cut (deck figure, not verified) |
| Lambda keep-alive | 30 to 45 minutes on the slide, not guaranteed |
| CNCF | 24 graduated, 37 incubating (slide) |
| Serverless demo | No reuse 4 cold; reuse 1 cold, 3 warm |
| GitOps demo | 4, then 0, then 1 difference |
| Market (projection) | USD 1.33 billion (2023) to USD 3.72 billion (2028), CAGR 22.88 percent |
| Uber, Airbnb, Netflix | 4,000 microservices; 3,500 deploys a week in 65,000 cities (2022); cloud-native in 2016 |
| GitOps term | 2017 |

## Flows and diagrams

### Cloud-native pyramid and evolution

```mermaid
flowchart LR
  A["1980 to 1990<br/>Waterfall, monolith<br/>physical server, data centre"] --> B["2000<br/>Agile, N-tier<br/>virtual servers, hosted"]
  B --> C["2010<br/>DevOps, microservices<br/>containers, cloud"]
```

```mermaid
flowchart BT
  L1["Cloud services<br/>Azure, AWS, Google Cloud"] --> L2["Containers"]
  L2 --> L3["Microservices"]
  L3 --> L4["DevOps with CI/CD"]
```

### Microservices request path

```mermaid
flowchart LR
  C[Client] --> G["API gateway<br/>routing"]
  G --> S1[Order service]
  G --> S2[Payment service]
  S1 --> D1[(Own database)]
  S2 --> D2[(Own database)]
```

### CI, delivery and deployment

```mermaid
flowchart LR
  A[Code change] --> B[Build]
  B --> U[Unit tests]
  U --> ST[Deploy to staging]
  ST --> AT[Acceptance tests]
  AT --> AP{"Manual approval?"}
  AP -- "yes: continuous delivery" --> P[Deploy to production]
  AP -- "none: continuous deployment" --> P
  P --> SM[Smoke tests]
```

### GitOps reconcile loop

```mermaid
flowchart LR
  G["Git<br/>desired state"] --> D{"Actual differs?"}
  D -- "yes" --> A["Create, update<br/>or delete"]
  A --> R[Runtime environment]
  D -- "no" --> W[Compare again]
  R --> D
```

### Circuit breaker

```mermaid
flowchart LR
  C["Closed<br/>calls pass"] -- "3 failures" --> O["Open<br/>calls rejected"]
  O -- "cooldown over" --> C
```

## Compare and choose

### Three cloud application models

| Aspect | Cloud-enabled | Cloud-based | Cloud-native |
| --- | --- | --- | --- |
| Architecture | Generally legacy | Generally monolithic, only running on the cloud | Generally microservices |
| Scalability | Limited | Limited, depends on design | Flexible |
| Deployment | Traditional or hybrid | Cloud deployment | Automated, CI/CD, containerised |
| Example | Bank mainframe calling a cloud API | Web shop moved to EC2 | Product, payment, order services in containers |

### Cloud-native against cloud-based

| Area | Cloud-native | Cloud-based |
| --- | --- | --- |
| Design | Plans for failure | Designed for availability |
| Implementation | Container image, automated pipeline | Migrated, still needs set-up |
| Pricing | Consumption-based, with operational cost | Pay as you go |

### Monolith against microservices

| | Monolith | Microservices |
| --- | --- | --- |
| Deployable | One unit | Each service on its own |
| Scaling | Whole application | Only the busy service |
| Technology | One stack | Different stack per service |
| Pipeline | One shared | One per service |
| Failure | One bug can block or crash all | Fault isolation |
| Cost | Simple at first, hard when large | Network, consistency, infrastructure, operations |

### Delivery against deployment, VM against container

| | Integration | Delivery | Deployment |
| --- | --- | --- | --- |
| Staging with advanced tests | Staging deploy only | Automatic | Automatic |
| Production | None | After manual approval | Automatic |

| | Virtual machine | Container |
| --- | --- | --- |
| Operating system | One guest OS per VM | Shares host OS |
| Layer | Hypervisor | Container engine |
| Start-up | Minutes | Seconds |

## Traps and common mistakes

- Zero downtime is a guarantee → it is a design objective; plan for failure.
- Latency equals throughput → latency is the delay of one request; more servers do not fix a slow path alone.
- Everything in one failure domain → separate responsibilities so payment failing does not stop browsing.
- Listing quality attributes as features → they are non-functional and must be designed in.
- Calling a moved monolith cloud-native → check services, containers and pipelines.
- Cloud-enabled equals cloud-based → enabled calls a few cloud services; based runs the whole app on the cloud.
- Cloud-native is always cheaper → compare for your workload.
- Ignoring failure in design → add timeouts, retries, circuit breakers, redundancy.
- Scaling out fixes any big-event failure → also fix stock updates, cart storage, payment-order coordination.
- Microservices only in the cloud → either architecture runs in either place.
- A well-organised monolith is independent modules → still one deployment boundary.
- Splitting without agreed interfaces → define API contracts first.
- Ignoring the cost of distribution → plan timeouts, retries, consistency.
- Microservices always better → the video monitoring case saved 90 percent after consolidating.
- "Serverless means no servers" → the provider manages them.
- State inside the function → vanishes at a cold start; use DynamoDB, S3, RDS.
- Serverless for long-running work → pick another model.
- Ignoring lock-in and cold starts → plan for both.
- Delivery vs deployment confusion → only manual approval differs.
- DevOps as a tool you buy → people, process and tools.
- Editing production by hand under GitOps → next reconcile reverts it; change Git.
- A container is a small VM → shares host OS.
- Skipping local unit tests → a quick local run saves the shared build.

## Likely questions

<details>
<summary><strong>Q1.</strong> Name the four general requirements of a modern application.</summary>

Zero downtime, shortened feedback cycles, mobile and multi-device support, data-driven.

</details>

<details>
<summary><strong>Q2.</strong> Name the four shifts behind cloud-native.</summary>

Monolith to microservices, on-premises to cloud, VMs to containers, traditional CI/CD to cloud-native CI/CD.

</details>

<details>
<summary><strong>Q3.</strong> A bank mainframe calls a cloud account API. Which model?</summary>

Cloud-enabled: a legacy core using some cloud services through APIs.

</details>

<details>
<summary><strong>Q4.</strong> Give the four limits of a monolith.</summary>

Technology barrier, scalability, complexity, difficult maintenance.

</details>

<details>
<summary><strong>Q5.</strong> A customer paid but no order exists. Which safeguards help?</summary>

Idempotency keys, durable event queues, compensating transactions.

</details>

<details>
<summary><strong>Q6.</strong> Why did a video monitoring workload move back to one process?</summary>

No network data between services, so less overhead, serialisation and infrastructure cost. The 90 percent cut is a deck figure, not verified. Choose from requirements.

</details>

<details>
<summary><strong>Q7.</strong> How can a stateless Lambda store an order and fetch it later?</summary>

Write to external storage (DynamoDB, S3, RDS) and read it back in a later invocation.

</details>

<details>
<summary><strong>Q8.</strong> What is a cold start, and what are the other serverless drawbacks?</summary>

A new container is created when no warm one exists, adding latency. Others: vendor lock-in and poor fit for long-running work.

</details>

<details>
<summary><strong>Q9.</strong> Continuous delivery against continuous deployment?</summary>

Delivery waits for manual approval before production; deployment does not.

</details>

<details>
<summary><strong>Q10.</strong> Someone sets 5 replicas by hand, Git says 2. Under GitOps?</summary>

The reconcile loop sets it back to 2. Git is the single source of truth.

</details>

<details>
<summary><strong>Q11.</strong> Why does a payment crash stop search in the monolith demo but not in microservices?</summary>

The monolith shares one process. Microservices are separate servers, and the order service saves a pending order.

</details>

<details>
<summary><strong>Q12.</strong> How is the exam set?</summary>

Scenario based, for example monolith or microservices and which performs better. No numericals; small code snippets possible later.

</details>

## Code patterns

Circuit breaker:

```python
class CircuitBreaker:
    def __init__(self, threshold, cooldown):
        self.threshold = threshold
        self.cooldown = cooldown
        self.failures = 0
        self.opened_at = None

    def call(self, func, tick):
        if self.opened_at is not None:
            if tick - self.opened_at < self.cooldown:
                raise RuntimeError("circuit open")
            self.opened_at = None
            self.failures = 0
        try:
            result = func()
            self.failures = 0
            return result
        except ConnectionError:
            self.failures += 1
            if self.failures >= self.threshold:
                self.opened_at = tick
            raise
```

Lambda-style handler with external state:

```python
DATABASE = {}

def handler(event, context):
    context.local_counter += 1
    order_id = event["order_id"]
    if event["action"] == "store":
        DATABASE[order_id] = event["item"]
        return {"status": 200, "body": "stored " + order_id}
    item = DATABASE.get(order_id)
    code = 200 if item else 404
    return {"status": code, "body": item}
```

GitOps diff:

```python
def diff(desired, actual):
    changes = []
    for name in sorted(set(desired) | set(actual)):
        want, have = desired.get(name), actual.get(name)
        if want is None:
            changes.append(("delete", name, have, None))
        elif have is None:
            changes.append(("create", name, None, want))
        elif want != have:
            changes.append(("update", name, have, want))
    return changes
```

## Read more

- [Modern application requirements](/docs/bits/api-driven-cloud-architecture/session-2/modern-application-requirements): general requirements, quality attributes, Flipkart and Hotstar slides.
- [Cloud-enabled, cloud-based and cloud-native](/docs/bits/api-driven-cloud-architecture/session-2/cloud-enabled-based-and-native): four shifts, three models, pyramid, CNCF.
- [Monolith and microservices](/docs/bits/api-driven-cloud-architecture/session-2/monolith-and-microservices): sale failures, Hotstar techniques, monolith limits, microservice properties, pipelines.
- [Serverless computing](/docs/bits/api-driven-cloud-architecture/session-2/serverless-computing): FaaS, Lambda, stack, state, cold start, exam style.
- [DevOps, GitOps and containers](/docs/bits/api-driven-cloud-architecture/session-2/devops-gitops-containers): DevOps, CI/CD, GitOps, Docker, Kubernetes.
