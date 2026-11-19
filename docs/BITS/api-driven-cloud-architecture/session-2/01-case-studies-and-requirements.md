---
id: bits-api-s2-requirements
title: "Modern application requirements"
sidebar_label: "1 · Modern requirements"
sidebar_position: 1
slug: /bits/api-driven-cloud-architecture/session-2/modern-application-requirements
description: "What modern applications such as streaming, social media and e-commerce platforms must deliver: zero downtime, short feedback cycles, multi-device support, data-driven design and the quality attributes."
tags: [bits, api]
---

import Infographic from '@site/src/components/Infographic';

**In one line.** Streaming, social media and e-commerce platforms share four general requirements and eleven quality attributes, and meeting them at the scale of millions of users is why cloud-native architecture exists.

:::tip Before you start
- You should know what an API is and how clients call servers: see [API basics](/docs/bits/api-driven-cloud-architecture/session-1/api-basics).
- Reading time: about 15 minutes. The demos run offline in under a second.
- After this chapter you can name the four general requirements and eleven quality attributes of a modern application, say what each means with an example, and explain what went wrong architecturally when a sale site crashed under load.
:::

## In brief

- **Session 2 plan**: modern application requirements, cloud-native evolution, cloud-enabled versus cloud-based versus cloud-native, microservices, serverless, DevOps and GitOps, containers and Kubernetes.
- **Platforms**: streaming and OTT (over-the-top) services, social media apps and e-commerce apps all serve millions of users at once.
- **Two groups of requirements**: general requirements (zero downtime, shortened feedback cycles, multi-device support, data-driven) and quality attributes (also called non-functional requirements).
- **Everyday example**: during a big sale, if the payment service fails, users cannot complete purchases even though the rest of the site works. Separating responsibilities limits such damage.
- **Why it matters**: these needs push teams away from one big application towards small services running on the cloud.

## Words you will meet

| Term | Plain meaning | Tiny example |
| --- | --- | --- |
| Downtime | The period when an application is unavailable | A bank app that is offline while a new version is deployed |
| Latency | The delay between a request and its response | Video buffering is a symptom of poor delivery performance |
| Rolling deployment | Updating instances a few at a time so the service stays up | Replacing 1 of 4 servers, then the next |
| Feedback cycle | The time between building something and learning how it behaves | Releasing weekly instead of every few months |
| Non-functional requirement | A quality the system must have, not a feature | Scalability, security |
| Interoperability | Ability to work with other systems | A payment API that talks to a bank |
| Data deluge | An extremely large and continuously growing volume of data | Messages, videos and searches created every minute |
| OTT | Streaming delivered over the internet | Netflix, Amazon Prime Video, Disney Hotstar |

## Welcome and the plan for session 2

- **Recap of session 1**: the first session covered the basics of APIs and the cloud.
- **This session** goes through why particular technologies are used.
- **Agenda in order**:
  - Modern application requirements, with use cases of Netflix, Amazon Prime Video and Disney Hotstar.
  - Why the need for cloud-native came about, and how cloud-native evolved.
  - The difference between cloud-enabled, cloud-based and cloud-native applications.
  - The cloud-native ecosystem: microservices, service mesh, serverless computing, DevOps, GitOps.
  - A few things on containers and Kubernetes.

## Modern application requirements: the platforms

- **Platforms considered**: streaming and OTT platforms, social media apps, e-commerce.
- **Two groups**: general requirements, and quality attributes.

### Zero downtime

- **General requirement of all these platforms**: there should be zero downtime.
- **Downtime**: the period when the application is unavailable.
- **Zero downtime** is the goal of keeping the application available continuously, including during updates.
  - Example: a banking application should stay usable even when a developer is deploying a new version.
- **Techniques that support the goal**:
  - Redundant instances.
  - Load balancers.
  - Rolling deployments.
- **No guarantee**: even with these techniques it is difficult to guarantee zero downtime, so it is an important design objective rather than a promise.

### Streaming and OTT platforms

- **Examples**: Netflix, Amazon Prime Video, Disney Hotstar. Millions of users open the application at the same time.
- **What the system must handle**: user authentication, video delivery, subscriptions, recommendations, playback requests.
- **These requirements need**:
  - High availability.
  - Low latency, because videos are streamed.
  - Scalability.
- **Latency**: if there is a delay between a request and its response, that is latency.
- **Buffering**: for a video streaming platform, buffering is a symptom of insufficient delivery performance.
- **Summary for streaming and OTT**: highly available, low latency, scalable.

### Social media applications

- **Examples**: Instagram, Facebook, Twitter.
- **What users do**: continuously upload photos, post messages, send notifications, and interact with other users.
- **Sudden spikes**: a celebrity uploads a post and millions of people react to it. The system should process that sudden increase in requests.
- **Storage**: social media applications are expected to store enormous amounts of content and retrieve it efficiently.

### E-commerce applications

- **Functions**: browsing products, inventory management, shopping carts, orders, payments, shipping.
- **Big sale traffic**: during a major sale such as the Big Billion Day, traffic increases dramatically and continuously.
- **Failure example**: if the payment service fails during the sale, users cannot complete their purchases.
- **Lesson**: separating application responsibilities is useful here, so that one failing part does not stop everything.

### Data deluge

- **Data deluge**: an extremely large and continuously growing volume of data.
- **What the infographic shows**: the scale of internet activity within one minute. Users create messages, upload videos, perform searches and generate transactions.

<Infographic src="/img/bits-api/s2-requirements-data-deluge.png" alt="A circular infographic titled Every Minute of the Day (2020) showing how much content people create, share, stream and buy on Zoom, Facebook, Instagram, YouTube, Netflix and other services in one minute" caption="Pick any wedge: each one is a count of activity in a single minute." />

- **Reading the figure**: each wedge is one service with the amount of activity it handles in one minute, which is the scale a modern application must absorb.
- **Consequence**: modern applications need to be scalable, with efficient processing and reliable data management.
- **Goal**: support an enormous number of users and store a large amount of data without sacrificing reliability or performance.

## General requirements

- **The four general requirements**: zero downtime, shortened feedback cycles, mobile and multi-device support, data-driven.

### Zero downtime (again)

- **Goal**: keep the application available continuously, even if updates or patching are going on.
- **Techniques**: redundant instances, load balancing, rolling deployments.
- **No absolute guarantee**: it is an important design objective.

### Shortened feedback cycles

- **Feedback cycle** example: an organisation releases software every few months.
- **With automated development and deployment practices**, teams now release much more frequently.
- **Why shorter cycles help**:
  - Developers discover problems earlier.
  - They can respond to customer requirements sooner.

<Infographic src="/img/bits-api/s2-requirements-deploy-frequency.jpg" alt="Table comparing deploy frequency, deploy lead time, reliability and customer feedback for Amazon, Google, Netflix, Facebook, Twitter and a typical enterprise" caption="Compare the deploy frequency column: from 23,000 a day down to once every 9 months." />

- **Reading the figure**:
  - Amazon deploys 23,000 times a day, Google 5,500 a day, Netflix 500 a day, Facebook once a day, Twitter 3 a week.
  - A typical enterprise deploys once every 9 months, with lead times of months or more and low or medium reliability and customer feedback.

### Mobile and multi-device support

- **Users reach applications** through the web, mobile phones, tablets, laptops and other devices.
- **The back end must support all of them**: a mobile application, and access through tablets, laptops and other devices.
- **APIs help**: multiple front-end applications communicate with the same back-end services. Later chapters show how APIs help in each case.

### Data-driven

- **Data-driven applications** use collected data to guide decisions.
- **Netflix example**: it analyses viewing behaviour to recommend content to the user.
- **E-commerce example**: product recommendations come from analysing a user's purchase history and viewing behaviour.
  - If you purchased something in the past, or viewed a product earlier without buying it, similar products come up as recommendations.
- **These four are the general requirements** for any modern application.

## Quality attributes

- **Quality attributes** are non-functional requirements. There are eleven here, and they are also part of the modern application requirements.

| Attribute | Meaning | Example given |
| --- | --- | --- |
| Scalability | Ability to handle increasing workload | A sale brings more users to the application |
| Performance | Speed and efficiency | An e-commerce product page that does not load quickly is not acceptable |
| Availability | Accessible when needed | Banking services stay reachable around the clock |
| Reliability | Operates correctly over time | A placed order is processed consistently |
| Interoperability | Ability to work with other systems | A payment API integrated with the bank |
| Testability | Ease of testing | Testing an individual service |
| Usability | Ease of use, a simple experience | A simple checkout |
| Modifiability | Changes in functionality are easy | Updating the recommendation logic |
| Security | Protection against unauthorised access | Authentication, encryption, authorisation |
| Portability | Easy to move between environments | Running a container on different hosts |
| Maintainability | Ease of improving or updating the software | Updating one small service independently |

- **Summary**: the general requirements and software quality attributes together describe what any modern application is expected to do.
- **What comes next**: over the last six to seven years there have been four major changes in software engineering, covered in the [next chapter](/docs/bits/api-driven-cloud-architecture/session-2/cloud-enabled-based-and-native).

## More from the course material

:::note Where the class discusses these
The class works through the Flipkart and Hotstar case studies later, after the cloud-native ideas, in [Monolithic and microservices architecture](/docs/bits/api-driven-cloud-architecture/session-2/monolith-and-microservices). The slide facts are kept here for reference.
:::

### Case study: Flipkart Big Billion Dollar Day sale

- **Launched** on 6 October 2014 and opened at 8 am.
- **Offers**: big discounts in 70+ categories, flash sales, a lucky draw.
- **Sold** large numbers of units of the Nokia Lumia 525 and Samsung Galaxy Tabs at throw-away prices.
- **Result**: three lakh orders in 6 hours.
- **Negatives**:
  - The website crashed due to huge traffic and footfalls.
  - Products already selected vanished from carts after recovery, or appeared as sold out.
  - Money was deducted from the account, but the order was not executed.
  - Big complaints from customers. Reviews were hidden, with no refund and no cancellation of orders.
- **Question the slide asks**: from an architecture perspective, what could have gone wrong?
  - See the note below for a reading in terms of the requirements above.

:::note Added for this site
Reading the negatives against this chapter's requirements: the crash points to scalability and availability, the vanished carts and sold-out items to reliability, and the deducted money without an order to consistency between the payment and order parts. This is our reading, not a post-mortem of the real system.
:::

### Case study: Hotstar

- **Question the slide asks**: what steps did the Hotstar cloud architects take to handle 25.3 million concurrent users?

<Infographic src="/img/bits-api/s2-requirements-hotstar-concurrency.png" alt="Line chart of concurrent viewers over two days with peaks of 13.9 million, 16.2 million and 25.3 million, labelled New Zealand batting and India batting" caption="Follow the line up on day two: the peak is 25.3 million." />

- **Reading the figure**: the chart is titled the concurrency pattern. Day one peaks at 13.9 million while New Zealand bats. Day two reaches 16.2 million and then 25.3 million while India bats, and falls sharply afterwards.
- **What it shows**: demand is spiky and follows events, so the architecture must scale up quickly and scale down afterwards.

### Reference and platform examples

- **Reference**: the requirements come from the book Cloud Native Patterns by Cornelia Davis (Manning, 2019).
- **Platform groups on the slide**: streaming and OTT, e-commerce apps, social media apps, and the data deluge infographic.

### Shift in the last 6-7 years

- Monolith to microservices architecture.
- On-premises to cloud (AWS, Azure, GCP) for hosting applications.
- Virtual machine based deployment to container based deployment.
- Traditional CI/CD (monolith, cloud-based or cloud-enabled apps, VM deployment) to cloud-native CI/CD (microservices, Docker, Kubernetes).
- These shifts are explained in order in the [next chapter](/docs/bits/api-driven-cloud-architecture/session-2/cloud-enabled-based-and-native).

## Code you can run

### Releases per year from the deploy frequency table

The first block turns the deploy frequency figure into releases per year, so the gap between the companies is a number rather than an impression.

```python
rows = [
    ("Amazon", "23000 per day", 23000 * 365),
    ("Google", "5500 per day", 5500 * 365),
    ("Netflix", "500 per day", 500 * 365),
    ("Facebook", "1 per day", 1 * 365),
    ("Twitter", "3 per week", 3 * 52),
    ("Typical enterprise", "once every 9 months", 12 / 9),
]
print(f"{'Company':<20}{'Deploy frequency':<22}{'Releases per year':>18}")
for name, text, per_year in rows:
    print(f"{name:<20}{text:<22}{per_year:>18,.1f}")
enterprise = rows[-1][2]
amazon = rows[0][2]
print()
print(f"Amazon releases {amazon / enterprise:,.0f} times as often as a typical enterprise")
print(f"Days between enterprise releases: {365 / enterprise:.0f}")
print(f"Hours between Amazon releases: {24 / 23000:.4f}")
```

- **Reading the output**:
  - Amazon works out to 8,395,000 releases a year at 23,000 a day, against about 1.3 for an enterprise releasing once every 9 months.
  - The enterprise waits 274 days between releases. That is a feedback cycle of most of a year.
  - A wrong unit, for example reading 3 per week as 3 per day, would inflate Twitter from 156 to 1,095.
- **Line by line**:
  - The third tuple item is the yearly figure, so each row is comparable.
  - `12 / 9` is releases per year when one release takes 9 months.
  - The last three prints use the first and last rows as the extremes.

:::note Added for this site
The figure comes from the table on the slide. The yearly arithmetic is ours, and the table's numbers are quoted as given, not independently checked.
:::

### Fixed servers against scaling

The second block shows why scalability matters, using made-up numbers. No traffic figure for Flipkart or Hotstar is used.

```python
import math

PER_SERVER = 100
FIXED_SERVERS = 4
demand = [200, 300, 300, 400, 1500, 1500, 1200, 500, 300, 200]

def scaled_servers(requests):
    return max(1, math.ceil(requests / PER_SERVER))

print(f"Each server handles {PER_SERVER} requests per second")
print(f"{'second':>6}{'demand':>8}{'fixed served':>14}{'fixed dropped':>15}{'scaled servers':>16}{'scaled dropped':>16}")
fixed_dropped_total = 0
scaled_dropped_total = 0
for second, requests in enumerate(demand, start=1):
    fixed_capacity = FIXED_SERVERS * PER_SERVER
    fixed_served = min(requests, fixed_capacity)
    fixed_dropped = requests - fixed_served
    servers = scaled_servers(requests)
    scaled_dropped = max(0, requests - servers * PER_SERVER)
    fixed_dropped_total += fixed_dropped
    scaled_dropped_total += scaled_dropped
    print(f"{second:>6}{requests:>8}{fixed_served:>14}{fixed_dropped:>15}{servers:>16}{scaled_dropped:>16}")

print()
print(f"Total demand: {sum(demand)}")
print(f"Dropped with {FIXED_SERVERS} fixed servers: {fixed_dropped_total}")
print(f"Dropped with scaling: {scaled_dropped_total}")
print(f"Server-seconds paid, fixed: {FIXED_SERVERS * len(demand)}")
print(f"Server-seconds paid, scaled: {sum(scaled_servers(r) for r in demand)}")
```

- **Reading the output**:
  - With 4 fixed servers (capacity 400 requests per second), seconds 5 to 8 drop 1,100, 1,100, 800 and 100 requests. Total dropped is 3,100 of 6,400.
  - Scaling to demand drops nothing, with up to 15 servers at the peak.
  - Scaling paid 64 server-seconds against 40 for the fixed fleet. It costs more during the spike, but the fixed fleet loses half of its sale traffic at the peak.
- **Line by line**:
  - `scaled_servers` rounds up, so 1,500 requests at 100 per server needs 15.
  - `fixed_dropped` is demand above the fixed capacity, which is the lost sale.

:::note Added for this site
The per-server capacity of 100 and the demand numbers are invented to illustrate the idea. They are not figures from any real company.
:::

## Common mistakes

- **Treating zero downtime as a guarantee**: redundant instances, load balancing and rolling deployments help, but it stays a design objective. Plan for failure as well.
- **Confusing latency with throughput**: latency is the delay between one request and its response, and buffering is its symptom. More servers do not fix a slow response path by themselves.
- **Putting everything in one failure domain**: a failing payment service should not stop browsing. Separate responsibilities.
- **Listing quality attributes as features**: scalability or security are not things users click. They are non-functional requirements and must be designed in.

## Practice questions

<details>
<summary><strong>Q1 (Easy).</strong> Name the four general requirements of a modern application.</summary>

Zero downtime, shortened feedback cycles, mobile and multi-device support, and data-driven.

</details>

<details>
<summary><strong>Q2 (Medium).</strong> Why does a payment service failing during a sale justify separating application responsibilities?</summary>

If payments sit in a separate service, its failure stops purchases but not browsing, carts or orders already placed. Failure is contained, and the team can scale or fix that one service.

</details>

<details>
<summary><strong>Q3 (Stretch).</strong> In the capacity demo the scaled fleet paid for more server-seconds than the fixed fleet. Why is it still the better choice for a sale?</summary>

The fixed fleet dropped 3,100 of 6,400 requests, which are lost orders. The extra 24 server-seconds are only paid while the spike lasts, then capacity falls again.

</details>

## Check yourself

- I can explain zero downtime and the three techniques that support it.
- I can define latency and say why buffering signals a delivery problem.
- I can describe the four general requirements with an example each.
- I can list the quality attributes and give one example of each.
- I can say what likely went wrong architecturally when a big sale site crashed.

## Where to go next

- Next: [Cloud-enabled, cloud-based and cloud-native applications](/docs/bits/api-driven-cloud-architecture/session-2/cloud-enabled-based-and-native).
- Related: [API basics](/docs/bits/api-driven-cloud-architecture/session-1/api-basics), for how multiple front ends share the same back-end APIs.
