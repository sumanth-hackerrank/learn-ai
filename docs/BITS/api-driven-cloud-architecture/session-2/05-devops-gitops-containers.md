---
id: bits-api-s2-devops-containers
title: "DevOps, CI/CD, GitOps and containers"
sidebar_label: "5 · DevOps and containers"
sidebar_position: 5
slug: /bits/api-driven-cloud-architecture/session-2/devops-gitops-containers
description: "Why DevOps exists, continuous integration and delivery, GitOps, containers, Docker and Kubernetes, with a toy pipeline and a GitOps reconcile loop."
tags: [bits, api, devops, gitops, containers]
---

import Infographic from '@site/src/components/Infographic';

**In one line.** DevOps joins development and operations through automation, GitOps keeps the wanted state in Git, and containers package software so it runs the same everywhere.

:::note Not covered yet in class
The course deck covers DevOps, CI/CD, GitOps, containers, Docker and Kubernetes. The class had not reached these slides when the session ended, so this chapter follows the deck in slide order.
:::

:::tip Before you start
- You should know why microservices need separate build and release pipelines: [Monolith and microservices](/docs/bits/api-driven-cloud-architecture/session-2/monolith-and-microservices).
- You should have seen function as a service and where deployment fits: [Serverless computing](/docs/bits/api-driven-cloud-architecture/session-2/serverless-computing).
- Reading time about 25 minutes, plus 5 minutes for the demos.
- After this chapter you can explain DevOps and CI/CD, tell continuous delivery from continuous deployment, describe GitOps, and say how containers differ from virtual machines.
:::

## In brief

- **DevOps** closes the gap between the people who build software and the people who run it.
- **CI/CD** is a pipeline: every change is built, tested and moved towards production automatically, in small pieces.
- **GitOps** uses Git as the single source of truth for the wanted state of applications and infrastructure.
- **Containers** pack code and everything it needs into one unit. Docker makes them, Kubernetes runs many of them.
- **Everyday example**: a singer who carries his own microphone and speakers to every concert, so no venue can spoil the show.

## Words you will meet

| Term | Plain meaning | Tiny example |
| --- | --- | --- |
| DevOps | Aligning IT development and operations with better communication | One team owns build and run |
| CI (continuous integration) | Merge small changes often, build and test them automatically | Push several times a day |
| Continuous delivery | Every change is ready to ship, release needs manual approval | Staging tests, then a click |
| Continuous deployment | Every passing change goes to production with no approval | Merge, wait, live |
| GitOps | Git holds the declared state, automation makes reality match | Edit a file, the cluster follows |
| Infrastructure as code | Servers and networks described in files | A Terraform or CloudFormation file |
| Container | A standard package of code, runtime, tools, libraries and settings | A Docker image running |
| Kubernetes (K8s) | A tool that deploys, scales and operates containers | Three copies of a web container |

## Need for DevOps

<Infographic src="/img/bits-api/s2-devops-wall-of-confusion.png" alt="Business, development and operations as three groups separated by a wall of conflict, with agile fixing the gap between business and development and DevOps fixing the gap between development and operations" caption="Find the wall between development and operations. That wall is what DevOps removes." />

- **Reading the figure**: the business asks for product enhancement with agility and stability. Development wants to change quickly (change agility). Operations wants things to stay steady (change stability).
  - Agile fixes the gap between business and development.
  - DevOps fixes the gap between development and operations.
  - The wall of conflict stands between development and operations, because one side wants change and the other wants stability.

## DevOps: definition

- **Definition 1**: DevOps is the process of aligning IT development and maintenance operations with better and improved communication.
- **Definition 2** (Microsoft): DevOps is the "union of people, process, and products to enable continuous delivery of value to the customers".
  - **People** means culture.
  - **Process** means the DevOps methodology.
  - **Products** means tools.

## DevOps dimensions

<Infographic src="/img/bits-api/s2-devops-dimensions.png" alt="Three overlapping circles for people, process and tools, with the overlaps labelled scale, share and automate and the centre labelled win" caption="The centre where all three overlap is the goal." />

- DevOps is a philosophy.
- The dimensions enhance collaboration.
- It involves people, process and tools.
- **Reading the figure**:
  - **People**: who is doing, and sharing responsibility.
  - **Process**: how we are doing it.
  - **Tools**: what we use.
  - The overlaps are named scale, share and automate, and where all three meet is a win.

## DevOps process

<Infographic src="/img/bits-api/s2-devops-process.png" alt="An infinity loop with Dev on the left (plan, code, build, test) and Ops on the right (release, deploy, operate, monitor), surrounded by supporting practices" caption="Follow the loop: what is monitored in operations feeds the next plan." />

- **Reading the figure**: the loop has two halves.
  - **Dev**: plan, code, build, test.
  - **Ops**: release, deploy, operate, monitor.
  - Around it sit the supporting practices: source code, version control, infrastructure as code, provisioning, configuration management, development, automation, quality control, continuous integration and continuous delivery or deployment, visualisations, logging, virtualisation and containerisation.

## CI/CD practices in DevOps

- **Continuous Integration, Continuous Delivery and Continuous Deployment (CI/CD)** are DevOps practices for producing software in short cycles between merging source code changes and updating applications.
- **The ultimate goal** of these practices:
  - Reduce the costs.
  - Save time.
  - Mitigate risks by delivering software in small pieces.

<Infographic src="/img/bits-api/s2-devops-cicd-stages.png" alt="Three rows of pipeline stages. Continuous integration: code changes, build, unit tests, deploy to staging. Continuous delivery adds acceptance tests, manual approval, deploy to production and smoke tests. Continuous deployment is the same without manual approval" caption="Compare the three rows: only the manual approval box separates delivery from deployment." />

- **Reading the figure**: all three practices are automated.
  - **Continuous integration**: code changes, build, unit tests, deploy to staging.
  - **Continuous delivery**: code changes, build, unit tests, deploy to staging, acceptance tests, manual approval, deploy to production, smoke tests.
  - **Continuous deployment**: the same as delivery, with no manual approval step.

## Continuous Integration (CI)

- **Definition**: a software development practice in which developers regularly commit and push their local changes back to the shared repository (such as Git), usually several times a day.
- **Local check**: before each commit, developers can run unit tests locally on their source code as an extra check before integrating.
- **The CI service**: automatically builds and runs unit tests on the new source code changes, to catch any errors immediately.

## CI workflow

<Infographic src="/img/bits-api/s2-devops-ci-workflow.png" alt="A cycle of five numbered steps between the developer, source control, the CI server, build and test" caption="Follow the numbers 1 to 5 clockwise; steps 4a and 4b are the two outcomes." />

- **Reading the figure**:
  1. The developer checks out code from source control.
  2. The developer commits changes.
  3. The CI server initiates a build.
  4. 4a: a clean build triggers unit and integration tests. 4b: on a failure the developer is notified of the build failure.
  5. The developer is notified of the test results.

## Continuous Delivery (CD)

- Source code changes are automatically prepared for deployment to a production instance.
- After a build, the build artefact with the new changes is deployed to a staging instance, where advanced tests run: integration, acceptance, load, end-to-end and so on.
- If needed, the build artefact is deployed to the production instance after manual approval.

## Continuous Deployment (CD)

- It extends continuous delivery: source code changes are automatically deployed to a production instance.
- **The difference** between continuous delivery and continuous deployment is the presence of manual approval.
  - With continuous delivery, deployment to production occurs automatically after manual approval.
  - With continuous deployment, deployment to production occurs automatically without manual approval.

| | Continuous Integration | Continuous Delivery | Continuous Deployment |
| --- | --- | --- | --- |
| Build and unit tests | Automatic | Automatic | Automatic |
| Staging with advanced tests | Staging deploy only | Automatic | Automatic |
| Production release | None | After manual approval | Automatic, no approval |

## CI/CD pipeline

- A CI/CD pipeline is a series of steps that must be performed in order to deliver a new version of software.

<Infographic src="/img/bits-api/s2-devops-pipeline.png" alt="A pipeline that moves from source control through build and staging to production, with continuous integration, continuous delivery and continuous deployment marked along it" caption="Read left to right: source control, build, staging, production." />

- **Reading the figure**: the four points are source control, build, staging and production. Continuous integration covers the first part, continuous delivery reaches production with an approval, and continuous deployment reaches it automatically.
- The slide cites an Amazon Web Services page on continuous integration as its source.

## Team formation

<Infographic src="/img/bits-api/s2-devops-team-models.png" alt="Two organisation charts under IT: the traditional model with separate Development, Quality and Operations teams, and the DevOps model with Team 1, Team 2 and Team 3 each holding all the roles" caption="Compare how the people are grouped: by function on the left, by product team on the right." />

- **Traditional organisational model**: IT is split into Development, Quality and Operations.
- **DevOps organisational model**: IT is split into Team 1, Team 2 and Team 3. Each team carries developers, testers and operations people.

## GitOps

- **Origin**: the term was coined in 2017 in a series of blogs by Alexis Richardson, co-founder and CEO of Weaveworks.
- **Where used**: in the cloud-native community and the Kubernetes community.
- **Definition**: GitOps is a set of best practices and principles for managing application and infrastructure configuration. It uses Git as the single source of truth for declarative configuration and version control.
- **Developer-centric experience** for managing applications, with fully automated pipelines or workflows.
- **Further viewing**: the deck recommends a 10-minute video, "What is GitOps and How it Works".

### GitOps definitions

- **Atlassian**: "code-based infrastructure and operational procedures that rely on Git as a source control system".
- **GitLab**: an operational framework that takes DevOps best practices used for application development, such as version control, collaboration, compliance and CI/CD, and applies them to infrastructure automation.

### GitOps and infrastructure as code (IaC)

<Infographic src="/img/bits-api/s2-devops-gitops-flow.png" alt="A GitOps flow: a branch with a pull or merge request, a CI pipeline, approval of changes, a CD pipeline, then deployment to an environment such as Kubernetes or AWS" caption="Follow the numbered boxes on the left: 1 create the request, 2 run CI, 3 approve, 4 run CD." />

- **Reading the figure**:
  - 1. Create a pull or merge request against the main branch.
  - 2. Run the CI pipeline.
  - 3. Approve the changes.
  - 4. Run the CD pipeline.
  - The result is deployed to an environment, for example Kubernetes or AWS.

<Infographic src="/img/bits-api/s2-devops-gitops-nutshell.png" alt="GitOps in a nutshell: infrastructure code, configuration management and application code held in Git, which triggers a CI/CD pipeline that updates the runtime environment" caption="Git on the left is the source of truth; the runtime environment on the right is made to match it." />

- **Reading the figure**: infrastructure as code, configuration management and application code all sit in Git. Git is the source of truth for the declared state. An update to the source triggers a pipeline, and the pipeline updates the runtime environment to match the source.

## GitOps tooling

| Tooling type | Example |
| --- | --- |
| Git code repository | Git |
| Git management tool | Bitbucket, GitHub, GitLab |
| Continuous integration tool | CircleCI, Jenkins, Jenkins X, GitHub Actions |
| Continuous delivery tool | ArgoCD, FluxCD, Spinnaker |
| Container registry | Docker Hub, AWS ECR, GHCR |
| Infrastructure provisioning | AWS CloudFormation, Pulumi, Terraform, AWS SAM |
| Configuration manager | Ansible, Chef, Puppet, Helm charts (configuration specific to Kubernetes) |
| Container orchestration | Kubernetes, Nomad |

## Containers: Docker and Kubernetes

### Singer analogy

- A singer is invited to a concert. He goes there and the mike does not work.
- He is invited to a second concert, where the speakers do not work.
- The singer now invests in his own mike and speakers, and takes them to whichever concert he goes to.
- This way the vagaries of the environment (mike, speaker) are avoided.
- **The point**: a container is the singer's own equipment. The software brings what it needs, so the environment cannot break it.

### What are containers

- A software container is a standardised package of software.
- Everything needed for the software to run is inside the container.
- The software code, runtime, system tools, system libraries and settings are all inside a single container.
- Container-based deployment is favoured for microservices.

```mermaid
flowchart TB
  subgraph Container
    A[Software code]
    B[Runtime]
    C[System tools]
    D[System libraries]
    E[Settings]
  end
```

### Docker

- Docker is a popular container technology.
- It is lightweight, portable and self-sufficient.

<Infographic src="/img/bits-api/s2-devops-docker-layers.png" alt="Layers from the bottom: infrastructure, operating system, Docker container engine, then several apps each with their own dependencies" caption="Read from the bottom up: all apps share the engine and the operating system, but each carries its own dependencies." />

- **Reading the figure**: infrastructure at the bottom, then the operating system, then the Docker container engine, then App I to App N, each with its own dependencies.

### Docker: a container to package software

- The application bundle is made of the code, the binaries and the dependencies.
- Docker packs these into one container, so the same bundle runs wherever Docker runs.
  - For example, a Python application with its libraries, or a Java application packed as a JAR with its binaries.

### Virtual machines versus containers

<Infographic src="/img/bits-api/s2-devops-vm-vs-container.png" alt="Left: containerised applications A to F on Docker over a host operating system over infrastructure. Right: three virtual machines, each with an application and a guest operating system, over a hypervisor over infrastructure" caption="Count the operating systems: one shared on the left, one per virtual machine on the right." />

- **Reading the figure**:
  - **Containers**: apps A to F run on Docker, on one host operating system, on the infrastructure.
  - **Virtual machines**: each VM holds an app and its own guest operating system. A hypervisor sits between the VMs and the infrastructure.
- **Difference**: containers share the host operating system. VMs each carry a full guest operating system.

| | Virtual machine | Container |
| --- | --- | --- |
| Operating system | One guest OS per VM | Shares the host OS |
| Layer between app and hardware | Hypervisor | Container engine (Docker) |
| Weight | Heavier | Lightweight |

:::note Added for this site
The weight row is the usual consequence of the figure (one operating system against many). The deck states only that Docker is lightweight, so the exact size and start-up gain was not measured here.
:::

### Kubernetes (K8s)

- Kubernetes is a container orchestration tool. It manages applications and services available on a container platform like Docker.
- It was developed by Google labs and later donated to the CNCF (Cloud Native Computing Foundation).
- It is open source.
- It is written in Golang.
- Kubernetes manages the deployment, scaling and operation of application containers.

## Code you can run

Two small, offline demos. The first is a toy CI pipeline: the four stages are functions, the run stops at the first failure, and a table lists each stage. It uses only the standard library.

```python
class StageFailed(Exception):
    pass

def lint(ctx):
    bad = [n for n, src in ctx["files"].items() if "\t" in src]
    if bad:
        raise StageFailed("tabs in " + ", ".join(bad))
    return str(len(ctx["files"])) + " files clean"

def test(ctx):
    failed = [name for name, ok in ctx["tests"].items() if not ok]
    if failed:
        raise StageFailed("failing: " + ", ".join(failed))
    return str(len(ctx["tests"])) + " tests passed"

def build(ctx):
    ctx["artifact"] = "app-" + ctx["version"] + ".tar"
    return "built " + ctx["artifact"]

def deploy(ctx):
    ctx["deployed"] = ctx["artifact"]
    return "deployed " + ctx["deployed"]

STAGES = [("lint", lint), ("test", test), ("build", build), ("deploy", deploy)]

def run_pipeline(ctx):
    rows = []
    stopped = False
    for name, fn in STAGES:
        if stopped:
            rows.append((name, "SKIPPED", "earlier stage failed"))
            continue
        try:
            rows.append((name, "PASS", fn(ctx)))
        except StageFailed as err:
            rows.append((name, "FAIL", str(err)))
            stopped = True
    return rows

def show(title, ctx):
    print(title)
    print("%-7s %-8s %s" % ("stage", "result", "detail"))
    for row in run_pipeline(ctx):
        print("%-7s %-8s %s" % row)
    print("deployed:", ctx.get("deployed"))
    print()

good = {"version": "1.0", "files": {"a.py": "x = 1", "b.py": "y = 2"},
        "tests": {"t_add": True, "t_sub": True, "t_mul": True}}
bad = {"version": "1.1", "files": {"a.py": "x = 1", "b.py": "y = 2"},
       "tests": {"t_add": True, "t_sub": False, "t_mul": True}}
show("commit 1", good)
show("commit 2", bad)
```

Output:

```text
commit 1
stage   result   detail
lint    PASS     2 files clean
test    PASS     3 tests passed
build   PASS     built app-1.0.tar
deploy  PASS     deployed app-1.0.tar
deployed: app-1.0.tar

commit 2
stage   result   detail
lint    PASS     2 files clean
test    FAIL     failing: t_sub
build   SKIPPED  earlier stage failed
deploy  SKIPPED  earlier stage failed
deployed: None
```

- **Reading the output**
  - Commit 1 passes all four stages and ends with an artefact deployed.
  - Commit 2 fails at `test` because `t_sub` fails. `build` and `deploy` are marked SKIPPED, and `deployed` stays `None`. A broken change never reaches production.
  - This is also the difference between delivery and deployment. Here the deploy runs without any approval, so it models continuous deployment. Adding an approval flag before `deploy` would make it continuous delivery.
- **Line by line**
  - `StageFailed` is the signal a stage uses to say "stop".
  - `STAGES` is an ordered list. The order is the pipeline.
  - `stopped` in `run_pipeline` turns every later stage into SKIPPED after the first failure.
  - The shared `ctx` dictionary carries the artefact from `build` to `deploy`, like a build artefact moving through a pipeline.

The second demo is a GitOps reconcile loop. The desired state stands for what Git declares. The actual state stands for what runs. Each cycle prints the differences and fixes them.

```python
desired = {"web": {"image": "shop:2.0", "replicas": 3},
           "api": {"image": "api:1.4", "replicas": 2},
           "cache": {"image": "redis:7", "replicas": 1}}

actual = {"web": {"image": "shop:1.9", "replicas": 3},
          "api": {"image": "api:1.4", "replicas": 1},
          "old-job": {"image": "job:0.1", "replicas": 1}}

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

def apply(change, actual):
    kind, name, _, want = change
    if kind == "delete":
        del actual[name]
    else:
        actual[name] = dict(want)

for cycle in range(1, 4):
    changes = diff(desired, actual)
    print("cycle", cycle, "differences:", len(changes))
    for c in changes:
        print("  %-6s %-8s %s -> %s" % c)
        apply(c, actual)
    if cycle == 2:
        actual["api"]["replicas"] = 5
        print("  manual change: api replicas set to 5")
print("in sync:", actual == desired)
```

Output:

```text
cycle 1 differences: 4
  update api      {'image': 'api:1.4', 'replicas': 1} -> {'image': 'api:1.4', 'replicas': 2}
  create cache    None -> {'image': 'redis:7', 'replicas': 1}
  delete old-job  {'image': 'job:0.1', 'replicas': 1} -> None
  update web      {'image': 'shop:1.9', 'replicas': 3} -> {'image': 'shop:2.0', 'replicas': 3}
cycle 2 differences: 0
  manual change: api replicas set to 5
cycle 3 differences: 1
  update api      {'image': 'api:1.4', 'replicas': 5} -> {'image': 'api:1.4', 'replicas': 2}
in sync: True
```

- **Reading the output**
  - Cycle 1 finds four differences: an api with too few replicas, a missing cache, a leftover job and an old web image. All are fixed.
  - Cycle 2 finds none, so the system is in sync.
  - A manual change (api set to 5 replicas) is undone in cycle 3, because Git says 2. The declared state wins, which is why GitOps says Git is the single source of truth.
- **Line by line**
  - `diff` compares the union of names in both dictionaries, so it finds items to create, update and delete.
  - `apply` copies the desired entry (`dict(want)`) so the two states never share one object.
  - The loop is the whole idea: compare, then act, repeat. Tools such as ArgoCD and FluxCD run this loop continuously against a real cluster.

## Common mistakes

- **Confusing continuous delivery with continuous deployment.** Both end with a production release. Delivery waits for manual approval, deployment does not.
- **Treating DevOps as a tool you buy.** Tools are one third of it. People (culture) and process (methodology) are the other two.
- **Changing production by hand under GitOps.** It feels faster. The next reconcile reverts it. Change the file in Git instead.
- **Thinking a container is a small virtual machine.** A container shares the host operating system. A VM carries its own guest operating system.
- **Skipping local unit tests before the commit.** The CI service will catch the error, but a quick local run saves the shared build.

## Practice questions

<details>
<summary><strong>Q1 (Easy).</strong> What is the only difference between continuous delivery and continuous deployment?</summary>

Manual approval. With delivery, production deployment happens after a manual approval. With deployment, it happens with no approval.

</details>

<details>
<summary><strong>Q2 (Easy).</strong> What are the three dimensions of DevOps?</summary>

People (culture), process (DevOps methodology) and products or tools.

</details>

<details>
<summary><strong>Q3 (Medium).</strong> Someone edits the live cluster by hand to run 5 copies of a service, but Git says 2. What happens in a GitOps setup, and why?</summary>

The reconcile loop sees actual differ from desired and sets the service back to 2. Git is the single source of truth for declarative configuration.

</details>

<details>
<summary><strong>Q4 (Medium).</strong> Why is the singer analogy a good picture of a container?</summary>

The singer carries his own mike and speakers, so the venue cannot break the show. A container carries its code, runtime, tools, libraries and settings, so the environment cannot break the software.

</details>

<details>
<summary><strong>Q5 (Stretch).</strong> In the pipeline demo, how would you change it to model continuous delivery?</summary>

Add a stage before `deploy` that waits for manual approval, for example by checking an `approved` flag in `ctx` and failing or pausing when it is false. Then production is reached only after approval.

</details>

## Check yourself

- I can define DevOps in the two ways the course gives.
- I can name the three dimensions and map them to culture, methodology and tools.
- I can draw the five CI workflow steps and the two outcomes of step 4.
- I can tell continuous delivery from continuous deployment.
- I can say what GitOps means and name tools for each tooling type.
- I can explain a container with the singer analogy.
- I can contrast virtual machines and containers, and say what Kubernetes adds.

## Where to go next

- Next: the later chapters of this course move on to machine learning APIs. Return to the [course map](/docs/bits/api-driven-cloud-architecture/course-map) for the order.
- Related: [Serverless computing](/docs/bits/api-driven-cloud-architecture/session-2/serverless-computing) for the other deployment model in this session.
