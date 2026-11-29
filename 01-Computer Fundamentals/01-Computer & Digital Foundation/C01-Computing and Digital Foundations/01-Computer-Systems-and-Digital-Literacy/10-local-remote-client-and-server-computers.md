# 10 — Local, Remote, Client and Server Computers

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `01-Computer-Systems-and-Digital-Literacy/`  
**File:** `10-local-remote-client-and-server-computers.md`  
**Version:** 1.0 | Beginner | Local-first | Theory and safe practical investigation

**Previous:** [09 — Abstraction layers](09-abstraction-layers-from-hardware-to-applications.md)  
**Next:** [11 — System specifications and hardware requirements](11-reading-system-specifications-and-hardware-requirements.md)  
**Working record:** [Learning notes — Lesson 10](learning-notes.md) | [Module guidance](README.md) | [Lab guidance](Labs/README.md)

## 1. Introduction, prerequisites and learning objectives

When you type `12 + 8` into an ordinary offline calculator application, the computing device can perform the addition itself. When you ask a web application for information held by another computer, your device may send a request and receive a result. Both activities can look like pressing a button and reading an answer, but the location of the work and the dependencies can be very different.

A modern AI application makes this distinction particularly important. The screen on which you enter a question is not necessarily the system that runs the model. Conversely, using an application that looks like a website does not establish that its model executes remotely. It may use a model on your own device. A single user action may also involve both local and remote work.

This lesson provides the mental model necessary to investigate these situations. It builds on the device categories in lesson 04, the five resources in lesson 06, the network interfaces in lesson 07, OS services in lesson 08 and the abstraction layers in lesson 09. You will learn to identify the execution boundary before reasoning about resource requirements, failures, costs or privacy.

### 1.1 Prerequisite check

Without copying an earlier answer, explain:

- Which resource executes general-purpose instructions, and which holds working information?
- What does a network adapter do? Why does its link rate not prove application throughput?
- How does a running application differ from a stored program and an OS service?
- What is an interface, and how does it differ from its implementation?
- How do you safely reopen your already saved practice note?
- What is the difference between an actual observation and an inferred mechanism?

If any essential distinction is unclear, review the relevant earlier lesson and repeat the check. No networking commands, programming, paid services, cloud accounts, remote access tools or model downloads are prerequisites.

### 1.2 Learning objectives

At completion you can independently:

1. Define local and remote execution relative to an explicitly stated system boundary.
2. Define client and server roles and distinguish these from physical device categories.
3. Draw and explain a request/response flow with local and remote processing identified.
4. Correctly classify a local calculator, a remote website, same-machine client/server software and a remote AI API.
5. Compare a local ML model with hosted model inference and locate their respective compute requirements.
6. Compare an already saved local note with a public documentation page, or complete the authorized offline conceptual alternative, distinguishing observations from inferences.
7. Explain at least two execution-placement trade-offs and the evidence necessary to make a defensible choice.

### 1.3 Depth, environment and safety

| Depth | Scope in this lesson |
|---|---|
| M — Master now | Local/remote boundaries, client/server roles, four scenarios, request/response diagram, two trade-offs, evidence-aware explanation |
| A — Awareness now | HTTP, web addresses, localhost, caching, service-to-service requests, API, inference, virtual environments, cloud and private networks |
| D — Defer | Protocol implementation, addressing, encryption, socket programming, routing, remote login, server deployment, network testing, distributed architecture implementation and model serving |

Use an authorized device and your existing private practice note. Use a browser only if available and internet use is authorized. No packet capture, port scanning, remote login, local or remote server deployment, firewall change, service modification, credentials, model installation or intentional network disruption is required. Do not upload your note or private information. A supplied example remains supplied evidence, not live execution. Apply the Stage 0 safety and evidence rules throughout.

## 2. Execution location: local and remote

### 2.1 What execution means

Execution means carrying out program instructions with computational resources. A processor performs operations; working memory holds information used by the running program; storage may retain files; communication interfaces may move data between systems. An application can use more than one resource, and more than one system may contribute to a single task.

The word *local* is relative to a context. If the context is your laptop, local execution occurs on that laptop. If the context is a virtual machine, an operation within that virtual environment is local relative to that environment, even if the physical host is elsewhere. Always state the boundary before classifying a task. In this lesson, the ordinary starting context is the learner's computer or clearly identified guest environment.

Remote execution means that some specified work takes place on another system reached through a communication mechanism. A nearby office server is remote relative to your laptop even when it is in the same room. A distant server may be local relative to software already executing on that server. Distance, ownership and device appearance are not the defining properties.

A **workload** is the computational task or set of tasks a system performs. The question is not merely where the application icon appears, but where each relevant workload executes. You can often classify individual operations more accurately than a whole product.

### 2.2 Local execution

Consider a plain text editor working with a disposable note in a known local, non-synchronized folder. Keyboard input is processed by the device, the editor maintains working information, the OS supports display and file operations, and the note can be stored on local storage. This task can normally be done without requesting a remote service, assuming all necessary software and resources are already available.

```text
[Local computer]
  Keyboard -> editor -> display
                 |
                 v
         OS file facilities -> local storage
```

This diagram explains the selected task, not all background activity on the device. An editor could have optional synchronization, telemetry, license checks or remote assistance. A local file operation does not prove that the entire device is offline or that the application never communicates. Use a plain local practice note and do not make claims beyond the operation under study.

### 2.3 Remote execution

Imagine an authorized company web application that calculates a report on a server. The laptop sends a request containing a report selection. Another system runs the report query and calculation using its own resources. The laptop receives the returned information and renders it on the screen.

```text
[Your laptop]                 [Company server]
  Input -> client -- request --> report service
                                      |
                                remote computation
                                      |
  Display <- client <- response -- result
```

The client also performs computation: interpreting the user's input, preparing a request, processing the result and displaying it. Remote execution does not mean the local system does no work. Similarly, a server might simply retrieve a file instead of performing a complex calculation. The term describes the placement of a particular operation, not its computational intensity.

### 2.4 Location, data and control are separate questions

| Question | Example answer | What the answer does not prove |
|---|---|---|
| Where does the user interact? | Laptop | Model also runs on laptop |
| Where does the model execute? | Company server | Data is never copied elsewhere |
| Where is the input stored? | Local file | All processing stays local |
| Where is the result displayed? | Phone | Phone generated the result |
| Who operates the service? | Organization | It uses public cloud |
| Which environment is visible? | Virtual machine | Its reported resources equal the physical host's resources |

A device that stores a document locally can upload a selected excerpt to a remote service. A remote service can return a result saved locally. The location of input, execution and output are independent architectural decisions. Use all three when describing a system.

### 2.5 Why local versus remote is not always a binary product label

A photo application may crop an image locally and use a remote service for a separate classification operation. A website can calculate a total inside the browser while retrieving product information from a server. A note application may edit local content and synchronize it later. These are mixed-placement or hybrid examples in the ordinary sense; this is not a formal cloud deployment classification.

Use operation-level labels: `editing: local; synchronization: remote interaction; server-side storage: remote`. Do not label all work remote merely because a connection exists. Nor does a successful offline operation establish that the same application never uses remote services under other conditions.

## 3. Client and server: service roles rather than hardware identities

### 3.1 Definitions and purpose

A **service** provides a capability to another participant, such as returning a document, storing a record or calculating a prediction. A **client** is the software participant requesting that capability; a **server** is the participant providing it. These are functional roles relative to a specific interaction. The hardware may also be described as a client computer or a server computer, but that is a different level of description.

An everyday analogy is a library desk. A visitor asks for a book and a librarian provides it. The request and fulfillment roles matter more than the shape of the desk. The analogy is limited: software follows defined communication rules, can handle many interactions and may reject an invalid request.

| Term | Meaning | Example |
|---|---|---|
| Client | Requests a service | Browser requesting a document |
| Server | Provides the service | Web server returning a document |
| Request | Message asking for an operation or resource | Request for a public article |
| Response | Returned message or result | Document content or error information |
| Protocol | Rules for exchanging messages | HTTP at introductory depth |
| Host | System or environment running software | A laptop or a remote VM |
| Endpoint | A service interaction target, at awareness depth | A document retrieval interface |
| API | Defined software interaction interface | A prediction service's accepted inputs and returned results |

Roles are not tied to a human user. A scheduled program may request a service without a person at a keyboard. A server may act as a client when it asks a different server for data. Determine the role separately for each relationship.

### 3.2 The same physical machine can run both roles

A laptop can contain two executing programs: one requests a document and another provides it. Their communication may use the host's networking facilities without leaving the local environment. The familiar name `localhost` refers to the local host in the relevant networking context. You will study addressing and loopback details later; do not attempt to connect to arbitrary local services in this lesson.

```text
+---------------- one local execution environment ----------------+
|                                                                |
|  client process ---- request ----> server process               |
|  client process <--- response ---- server process               |
|                                                                |
|       Both use the environment's available CPU/RAM/resources    |
+----------------------------------------------------------------+
           No separate remote computer required in this example
```

The distinction is crucial for software development. A browser and a web service on one development machine can have separate responsibilities even though they share the hardware. Client/server is not synonymous with remote. Conversely, two programs can communicate remotely in ways other than this introductory request/response model.

When virtualization is involved, the boundary must be stated carefully. A guest may run on the same physical host as another guest, yet the guests can be separate systems for communication purposes. `localhost` in one guest is not a general name for all services on the physical host. Do not assume that two environments share the same network context or resources merely because they use one chassis. This is awareness only; no virtual machine setup is required.

### 3.3 A server may also act as a client

Consider a company application that retrieves a stored inventory count. The application is a server to the browser and a client to a data service.

```text
Browser ---- request ----> Application service ---- request ----> Data service
Browser <--- response ---- Application service <--- response ---- Data service
(client)                  (server to browser;                    (server to
                           client to data service)                 application)
```

These labels describe individual interactions. They do not establish whether the application and data service occupy the same physical server, separate computers or virtual environments. The physical arrangement requires additional evidence. A response from one service can depend on a successful response from another. This introduces dependencies that become important when diagnosing distributed workloads later.

### 3.4 Remote does not mean public cloud

A home storage device, an office computer providing an authorized service and a privately operated data-center server can all be remote relative to a particular client. A public cloud may provide resources and services reachable through a network, but remote access alone does not establish that those resources meet the characteristics of cloud computing.

For now distinguish *execution location* (where the operation occurs), *administrative ownership* (who controls the system) and *service delivery arrangement* (how resources are made available). Cloud and virtualization will be taught in their dedicated modules. No account creation or infrastructure configuration is necessary here.

## 4. Request and response: how the participants cooperate

### 4.1 Original conceptual architecture

The two main execution patterns and same-machine possibility are summarized below. Arrows represent communication and functional relationships, not physical wiring, packet traces or proof of a live network transaction.

```text
Local-only:  person -> local editor -> local file

Remote service:
client app -- request --> network --> server app
client app <-- response -- network <-- server app
    |                                  |
local rendering/processing      remote processing/resources

Both client and server can also run on one machine (localhost).
```

Read the upper remote arrow from left to right: the client initiates the illustrated request. Read the lower arrow from right to left: the server returns the response. The downward relationships show work on each side. The network provides communication, but the task's actual processing is performed by computing participants. This diagram is deliberately simplified; real services can include multiple requests, intermediate services or asynchronous behavior.

### 4.2 A typical website interaction

HTTP (Hypertext Transfer Protocol) is a set of rules commonly used for web requests and responses. HTTPS is HTTP communication protected by TLS; exact security mechanisms are deferred. A web address identifies a target from the browser's point of view, rather than exposing a complete list of underlying machines.

For an ordinary fresh retrieval of a public documentation page, a conceptual sequence is:

1. The user selects a public documentation page using an authorized browser.
2. The browser interprets the requested target and determines how to obtain the required content.
3. If a fresh remote request is needed, the browser uses networking facilities to exchange messages with the service, potentially through intermediaries.
4. A server processes the request. It may retrieve existing content or ask another service for information.
5. The server or relevant intermediary returns a response with information about the outcome and, when appropriate, content.
6. The browser interprets the result. It may retrieve additional resources, perform local computation, apply layout and display the page.
7. The displayed content becomes an observable result for the learner. The detailed server execution path is not directly visible from the result alone.

```text
LOCAL SYSTEM                       REMOTE SYSTEM (conceptual)
  User                              Web service
    |                                    |
  Browser ------ page request --------> |
    |                                retrieval / processing
    |                                    |
  Browser <----- page response --------- |
    |
  parse / local computation / rendering
    |
  Display
```

The request and response carry represented information. A response is not necessarily a successful answer: a service can reject a request or report unavailable content. An application must interpret the returned information in the context of the operation. A visible page, including an error page, is not proof that every requested backend operation succeeded.

### 4.3 Static content, dynamic content and client-side work

A server can provide a prepared document, sometimes called static content in this context. It can also construct a response based on a requested operation, such as calculating a total or retrieving a user's permitted records. Dynamic behavior can also occur locally. For instance, a browser can sort a list already loaded into memory, without requiring a fresh request for each sort.

Imagine a public page that displays three supplied numbers: 5, 8 and 2. A local sorting procedure could rearrange them into 2, 5 and 8 after the content has been received. Alternatively, a server could sort them before sending them to the browser. Both can produce the same visible result; they place the sorting work differently. Appearance is not a reliable indicator of implementation.

### 4.4 Cache: why a page opening is not proof of a new request

A cache retains previously obtained information for possible reuse. A browser or intermediary can sometimes satisfy a request from a stored response or check whether that response is still valid. It may reuse a response without contacting the origin server; other configurations require a fresh or validation request. Multiple resources within one page can follow different paths.

```text
Browser needs resource
       |
       v
Can stored response be used under applicable rules?
       |                         |
   yes / reuse               needs remote retrieval
       |                         |
       v                         v
   cached content        request -> service -> response
       |                         |
       +------------+------------+
                    v
             browser processing
```

This is an illustrative decision, not a complete caching algorithm. Browser caches and other caches have policies and conditions. A page can contain a mix of cached, local and freshly obtained content. Do not clear caches, change developer settings, capture packets or disconnect the network for this activity.

| Evidence available | Defensible statement | Unsupported conclusion |
|---|---|---|
| Documentation page visible | Page content was displayed in this session | Origin server definitely received a fresh request |
| Web address displayed | Browser identifies the resource with that address | Exact physical machine or provider is known |
| Browser error visible | The browser showed an error | Server hardware failed |
| Cached content shown in supplied case | The case describes reuse of stored content | My own browser used precisely that mechanism |
| Local note content matches saved text | Reopened practice content matches | All application background communication is absent |

To establish actual transactions, further authorized instrumentation and appropriate context would be required. That is not the objective of this lesson. Record `fresh network transaction: U` when you have no suitable evidence. Evidence limitations are not a failure to learn the conceptual model.

## 5. Four required scenarios and worked comparisons

### 5.1 Scenario 1 — Local calculator

Assume an ordinary calculator application runs on your authorized computer without a remote service for the selected addition. Enter 12 and 8, apply addition and obtain 20. The calculation is local relative to that computer. The CPU or other suitable local execution resources, working memory, OS and display support the task.

The user is not necessarily a network client in this example. There is no separate remote server required for the described calculation. Do not extrapolate from an offline calculator to every product called a calculator; an online calculator could be implemented differently.

### 5.2 Scenario 2 — Remote website

Assume a browser retrieves a public document from a web service on another system. The browser is a client and the web service is a server for that interaction. The server supplies the response; the browser handles presentation and may perform further local work. The operation depends on communication and the remote service when fresh retrieval is required.

The public address, browser display and conceptual service role are different kinds of evidence. A page visible on your own device does not prove a particular request reached the origin server during this observation.

### 5.3 Scenario 3 — Same-machine client/server

Assume a browser asks a document service already running within the same local environment. The browser is a client, the document service is a server and both execute locally relative to the environment. The selected interaction does not require another physical computer. It may use local networking facilities and an existing local server process. No server needs to be started or visited for this exercise.

### 5.4 Scenario 4 — Remote AI API

Assume a local application sends an authorized prediction request to a model service operating on another system. The application prepares input and is the client of the API. The remote service uses its computing resources to evaluate a model and return a prediction. The local application may transform and display the returned information. This is a remote inference operation accompanied by local work.

An API is an interface, not a specific model, hardware type or guarantee of correct answers. The service might use CPU, GPU or another suitable resource; the interface alone does not reveal which. In this lesson there is no real AI request, account, API key, paid usage or data upload.

### 5.5 Compare the four scenarios

| Scenario | Main operation | Local work | Remote work | Client/server relationship |
|---|---|---|---|---|
| Local calculator | Addition | Compute and display | None required by example | No separate service required |
| Remote website | Fresh document retrieval | Request preparation, processing and display | Supply requested content | Browser requests; web service provides |
| Same-machine client/server | Retrieve local service content | Both request and service work | None required by example | Distinct roles in one environment |
| Remote AI API | Model inference | Prepare input, receive and present output | Model execution and service processing | Application requests; model service provides |

### 5.6 Reasoning from changes in the scenario

If the calculator instead calls a remote calculation service, its main operation changes location. If a website's sort button performs sorting using a local browser script, the sorting is local even when the page originally came from a remote server. If the model service moves from a remote machine to the local laptop, the client/server relationship can remain the same while the inference placement changes. If the company hosts a service in its own building rather than a public cloud, remote execution relative to the user's laptop still applies.

This is why a sound classification includes the **operation**, **context boundary**, **execution location**, **roles** and **assumptions**. A label without these elements is often too ambiguous to guide an engineering decision.

## 6. Local ML models versus hosted AI APIs

### 6.1 What model inference means

A machine learning model is a computational representation whose behavior is typically established using data and a learning procedure. Once a model is available, **inference** means applying the model to input to produce a result, such as a predicted category. This is different from training, which establishes or changes the learned parameters. Inference can occur on a laptop, mobile device, embedded system or server, provided the model, execution software and available resources are compatible.

Consider a hypothetical model that classifies a supplied short message as a request for technical support or a request for billing assistance. The labels and inputs in this section are fictional teaching examples, not actual model outputs. No model is executed here.

### 6.2 Local inference architecture

```text
+------------------- learner's local system -------------------+
|  User input                                                 |
|      |                                                      |
|  Local application -> input preparation                     |
|      |                                                      |
|  Local inference software + model artifact                  |
|      |                 |                                    |
|      |           local CPU/GPU/other supported compute      |
|      |           working memory; storage for model files     |
|      v                                                      |
|  Prediction -> presentation                                |
+--------------------------------------------------------------+
```

In this arrangement, the model file and suitable inference facilities are available locally. The software loads or otherwise accesses required model information, prepares input, performs computation and interprets the output. Model computation uses local resources. The device requires adequate memory, storage and compatible execution software. A model that is too large or unsupported may not be feasible on a given device, even if the application itself can open normally.

The selected inference operation may work without external communication if the model and all dependencies are already available locally and no remote feature is required. Model acquisition, updates, optional telemetry or synchronization may nevertheless involve communication. Local execution is not a blanket assurance that data never leaves the device. Verify what the selected software actually does.

### 6.3 Hosted inference architecture

```text
+----------- local system -----------+       +------- remote service environment -------+
| User input                         |       | Receive and interpret request            |
|      |                             |       |                  |                       |
| Client application                 |------>| Service interface                       |
| Input preparation                  |request|                  |                       |
|                                    |       | Inference software + model artifact      |
|                                    |       |                  |                       |
|                                    |       | Remote CPU/GPU/other supported compute  |
|                                    |       |                  |                       |
| Display / postprocess result       |<------| Prepare response                        |
+------------------------------------+ result+------------------------------------------+
                       Communication across system boundaries
```

Here the client uses an API to request model inference. The server may perform validation, additional processing, model evaluation and response preparation. The returned result may be transformed again locally. The main model inference resources are on the service side; the local application still consumes CPU, memory, storage and network resources as needed.

The exact model, resource placement, auxiliary services, input retention, service capacity and operational policies cannot generally be determined from an API response alone. An interface intentionally abstracts implementation details, as you learned in lesson 09. The service's documentation or authorized operational evidence must support any claim about its internal implementation.

A remotely hosted API may be provided by your own organization or an external provider. It may run on a privately administered machine or public-cloud infrastructure. A model API can even be provided locally by a same-machine server. The word API establishes an interaction interface, not an execution location. This lesson's remote AI API example explicitly stipulates that inference occurs on another system.

### 6.4 Compare the designs

| Design concern | Local model | Hosted AI API |
|---|---|---|
| Model computation | Device resources | Service-side resources |
| Model availability | Required locally before inference | Provided by the service, subject to its availability |
| Local resources | Must support the selected model and software | Must support the client; main remote model need not fit locally |
| Network | May be unnecessary for the selected inference | Needed to exchange a fresh remote request and result |
| Data handling | Can avoid transmitting selected inputs if implemented accordingly | Request information crosses a system boundary; retention and access depend on service design and policies |
| Performance | Local model and hardware constraints matter | Network, service load and remote compute matter |
| Cost | Device acquisition, energy, maintenance and software | Service charges or infrastructure cost, connectivity and operations |
| Responsibility | Local owner/operator manages relevant dependencies | Shared or service-provider responsibilities depend on the arrangement |

The table expresses potential properties, not universal guarantees. A local model may be inexpensive for frequent use on existing hardware, or costly when hardware and maintenance are substantial. Remote inference may be efficient when it shares appropriate infrastructure, or costly when requests, service charges and operational overhead are high. No cost estimates or recommendations are possible without workload-specific information.

### 6.5 Worked placement reasoning

**Supplied case A:** A field device must classify simple input even when no communication channel is available. An approved compatible model and runtime fit its resources. Local inference is a plausible choice because the main task can proceed without sending a fresh request. Check model suitability, available resources and actual offline dependencies before making a final decision. The case does not establish actual model accuracy or battery life.

**Supplied case B:** A small client device must access an approved specialized model that cannot run with its available resources. An authorized remote service provides it and connectivity is normally available. Remote inference is plausible because the client need not execute the full model. Check service availability, allowed data handling, response quality and communication requirements before accepting the design.

**Supplied case C:** An application must remain usable offline for a basic prediction but can request additional analysis when a connection and authorization are available. A mixed design may be appropriate. Local prediction and optional remote analysis are separate operations. Clearly distinguish their capabilities, outputs and failure behavior; do not silently send data when a local operation was expected.

These are architectural thought exercises only. No benchmark, production guarantee, model deployment or service invocation is required. In later ML and infrastructure modules, you will learn how to evaluate these decisions with measured evidence.

## 7. Engineering trade-offs and fault reasoning

### 7.1 A requirements-first placement framework

Start from the task, not a preference for local or cloud computing. Define what result is required, where execution may occur, which resources are available, whether connectivity is dependable, what data is permitted to cross a boundary and what failures must be tolerated. Then compare feasible arrangements. At this stage, a qualitative comparison is sufficient.

| Criterion | Local execution considerations | Remote execution considerations | Evidence needed |
|---|---|---|---|
| Resource feasibility | Device must support workload | Service must support workload; client still has requirements | Documented requirements and resource scope |
| Connectivity | Selected local tasks may work offline | Fresh exchange needs communication | Actual dependency description and permitted observation |
| Response time | Local workload and device speed | Communication, queueing, remote work and client work | Authorized workload measurements later |
| Availability | Device and local dependencies | Client, communication path, remote dependencies | Service and device operating conditions |
| Privacy | Local permissions, storage, background behavior | Data transfer, remote access and retention | Data classification and approved policies |
| Cost | Device, energy, maintenance, licensing | Service usage, infrastructure and operations | Documented cost assumptions and workload volume |
| Maintainability | Updates may need to reach many devices | Service updates may be centralized | Ownership and deployment constraints |

At least two distinct trade-offs must be independently explained at mastery. A good explanation connects a condition to an architectural consequence and a limitation. For example, local inference can avoid a fresh network dependency if all required resources are present, but the model must fit and be supported locally. Remote inference can use resources not present in the client, but new requests depend on the communication path and service. Neither statement establishes a universal winner.

### 7.2 Response time and bottleneck awareness

Response time is the elapsed time from a defined start to a defined completion. In a simplified sequential remote interaction, it can include client preparation, request travel, server waiting and work, response travel, and client presentation. The real execution may overlap stages, reuse data, return partial results or involve additional services.

**Supplied numerical example (S):** Assume a fictional sequential request spends 10 ms on client preparation, 40 ms on request travel, 20 ms waiting at the service, 80 ms on server work, 40 ms on response travel and 10 ms on client presentation. Total = 10 + 40 + 20 + 80 + 40 + 10 = 200 ms. This is not a measurement or an estimate for an actual service. If all other stages remain fixed and server work falls to 40 ms, the illustrative total becomes 160 ms. A faster server alone does not eliminate communication or client costs.

The arithmetic teaches how multiple components contribute to a result. Real latency analysis requires defined metrics, measurement boundaries and repeatable workloads, and is deferred. Do not time a public website or infer server speed from the example.

### 7.3 Failure boundaries: identify hypotheses, not diagnoses

Suppose a public documentation page does not appear. The local browser may have encountered a problem, the communication channel may be unavailable, an intermediary may have rejected a request, or the remote service may be unable to fulfill it. The displayed symptom alone cannot identify the complete cause. A previously cached page may still open while fresh remote access is unavailable.

| Symptom (supplied) | Plausible boundary | Additional evidence required |
|---|---|---|
| Local note cannot reopen | Local application, file path or storage access | Correct authorized path and exact error description |
| Browser shows connection error | Local networking, communication path or remote availability | Exact sanitized message and approved status information |
| Page displays an access error | Authorization or service policy | Documented access requirements; no bypass attempt |
| Remote AI application shows no result | Client processing, communication, service or downstream dependency | Authorized service status, request outcome and application information |
| Cached page opens but newer content is absent | Cached response or unavailable fresh retrieval | Applicable cache behavior and authorized transaction evidence later |

Safe reasoning consists of documenting the symptom, stating the boundary, listing plausible hypotheses and identifying the evidence needed to distinguish them. Do not induce errors by changing network settings, blocking traffic, stopping services or filling storage. Do not repeatedly send requests to test availability or bypass access restrictions. Use only approved read-only observations and supplied cases.

## 8. Guided practical activity — Compare a local note and a web resource

### 8.1 Objective and prerequisites

You will observe two ordinary tasks and produce a short comparison of their expected system roles. The goal is not to measure network speed or confirm packets. It is to distinguish a directly opened practice file from a web resource and explain the different possible processing arrangements.

Use the note already saved in lessons 02, 08 or 09, provided that it is a disposable file in an authorized local folder. If the note is missing, create a fresh disposable note following lesson 02 and record that substitution. Use harmless content such as `Lesson 10 practice note`. An existing browser is optional and internet access must be authorized. You do not need to sign into a website or upload anything. If internet use is unavailable or prohibited, complete the supplied alternative in section 8.4 instead of attempting a connection.

### 8.2 Guided procedure

| Step | Action | Purpose and expected outcome |
|---|---|---|
| 1 | Record date, device/environment scope, permissions and selected local note | Establish reproducible context without recording identifying information |
| 2 | Predict the result of opening the note and identify the local application and storage role | Separate expected results from observation |
| 3 | Open the existing disposable note with the normal local editor or file manager; compare its contents with the saved practice text | Observe successful reopening or record a genuine blocker |
| 4 | If authorized, use the existing browser to open a public documentation page, such as MDN's Client-server overview, via the R15 entry in the module README | Observe a web resource without signing in, supplying private data or performing tests |
| 5 | Record whether the editor uses a local file path and whether the browser shows a web address; omit private path portions and URL parameters | Distinguish resource identifiers without confusing them with execution evidence |
| 6 | Draw the expected local task flow and the expected fresh remote request/response flow; mark what is observed, inferred or unknown | Explain roles, processing and resource boundaries |
| 7 | State two trade-offs and one uncertainty, verify your notes against the task outcomes, and close only your own practice document or browser tab normally if appropriate | Complete and preserve a safe comparison record |

Expected results are conditional. The editor may reopen the existing note if the path and access are correct. The browser may display the selected page or show a legitimate error. A web page may be served from cache, so do not declare that a new transaction occurred. A local folder may be managed by synchronization software; choose a known local non-synchronized practice location when possible, and otherwise state the limitation. Do not move personal files, disable synchronization or modify settings to establish a preferred result.

### 8.3 Evidence recording and verification

Use the module's evidence classes consistently: O = personally observed; D = documented by an authoritative source; I = inferred explanation; S = supplied or simulated; U = unknown. A statement about a visible page may be O, while the proposed fresh request mechanism is I. A documentation explanation may be D for the documented general behavior but does not establish what happened during your particular session. Keep these claims in separate rows.

| Item | Expected result | Actual observed or supplied value | Evidence class | Limitation |
|---|---|---|---|---|
| Context and scope | Authorized local device or guest | | | |
| Local note | Saved practice text reopens | | | |
| Local identifier | Local path, sanitized | | | |
| Web resource | Documentation content or actual error | | | |
| Web identifier | Public web address or supplied resource label | | | |
| Client role | Browser requests resource in fresh retrieval model | | | |
| Server role | Service returns result in fresh retrieval model | | | |
| Fresh network transaction | Not established by page display alone | | | |
| Local processing | Browser presentation/editor operation | | | |
| Remote implementation | Unknown unless separately documented | | | |

Fill actual values only after observation or consulting the supplied case. Do not paste screenshots containing personal usernames, full home paths, hostnames, network identifiers, query parameters, account details, credentials or unrelated browser tabs. Use safe labels such as `practice-note.txt (local authorized folder)` and `MDN public documentation page (web address)`. A public web address may be recorded in your private learning notes as evidence if it contains no sensitive parameters; the exercise does not require reproducing it in this instructional file.

**Verify the deliverables:** confirm the reopened content matches the chosen text, distinguish the two resource identifiers, draw correctly directed request and response arrows and state which processing occurs on each side. Mark `fresh network transaction: U` unless independently supported by appropriate evidence (not required). Confirm that no remote access or environment change was attempted. If a task fails, keep the actual result, state the blocker and use the supplied alternative only for the blocked part.

### 8.4 Offline or unavailable-environment alternative

**Supplied fixture S-10A:** The local editor opens `practice-note.txt` and displays `Lesson 10 practice note`. A public documentation page is represented by the label `MDN public documentation page`. A browser displays the supplied page text in a hypothetical example, but whether it obtained a fresh response is unspecified. A second supplied diagram represents a fresh remote retrieval involving a browser, network and web service.

Use this fixture if internet access is not authorized, or the browser is unavailable. If the local note was actually reopened, retain its O evidence separately; do not replace it with the supplied local result. If the computer itself is unavailable, use both supplied portions and record `simulation complete; live inspection pending` for the unavailable practical work, as required by the module. Where the roadmap permits an offline conceptual web alternative, that alternative satisfies the conceptual web reasoning exercise; it is not proof of a live transaction, and internet access is not a mandatory prerequisite for this lesson.

For the fixture, complete the comparison table using S for supplied facts, I for your derived explanations where appropriate and U for the unspecified fresh transaction. Draw the request/response diagram as conceptual. Explain why the local note and web page can both be visible without demonstrating the same execution mechanism. Do not claim that your browser, server or network produced the supplied output.

### 8.5 Troubleshooting and completion

| Blocker | Safe response |
|---|---|
| Note missing | Check only the known authorized practice folder, then create a fresh disposable note if appropriate |
| Editor or browser unavailable | Use an already available equivalent or the supplied case; do not install software for this task |
| Internet not authorized | Skip live web access and complete S-10A |
| Browser shows an error | Record sanitized symptom; stop rather than forcing access |
| Path location uncertain | Mark storage scope U and explain what would confirm it |
| Page seems cached | Record display as O and fresh transaction as U; do not clear the cache |
| Virtual or remote desktop environment | Record actual visible scope; do not assume it represents the physical host |

**Guided completion:** a context record, local note result or documented blocker, web resource result or supplied alternative, identifier comparison, conceptual diagrams, two trade-offs, and a correct distinction between observation and inference. Guided work supports score 1 until independently demonstrated. Store the written evidence in the existing lesson 10 notes rather than creating curriculum folders or additional deliverable files.

## 9. Independent practice and competency transfer

Close the worked comparison in section 5 before completing this section. Use the learning notes to record your own answers. The four required scenario classes are the same as the roadmap; the concrete details below are new so that you demonstrate reasoning rather than repeat the worked table.

### 9.1 Mandatory independent classification set

For each case, state the context boundary, specified operation, execution location, client/server roles (or no service required), local resources and dependencies. A hypothetical fact is supplied evidence, not an observation.

| Case | Supplied situation | Your classification and reasoning |
|---|---|---|
| A — local calculator | A laptop's installed calculator evaluates 27 + 15 using its own resources without a remote request for this operation. | |
| B — remote website | A browser retrieves a new public help document from a company server on another system and renders it. | |
| C — same-machine client/server | A local application requests a short text result from another process providing that service within the same laptop environment. | |
| D — remote AI API | A client prepares a fictional input and sends it to a model service on another system, which evaluates its model and returns a category. | |

**Independent diagram:** without tracing section 4.1, draw case B or D with two explicit system boundaries, a communication path, request arrow from client to server, response arrow from server to client, local processing and remote processing or resource retrieval. Explain why the same logical roles can exist on one machine, using case C. Mark all diagrams conceptual and state the assumed fresh remote request.

**Independent trade-offs:** choose two distinct criteria from section 7 without copying the worked wording. For each, explain an advantage and a corresponding constraint for one design, plus the condition under which the advantage applies. An unsupported claim that remote is always faster or local always private is not acceptable.

### 9.2 Fresh mixed-placement transfer exercises

1. A browser receives a list of four items from a remote service. Sorting the loaded list occurs entirely inside the browser. Classify the retrieval and sorting separately.
2. A notebook stores its practice data locally but sends a selected fictional feature vector to an approved remote model service. Locate input storage, main model compute and displayed output; identify a data-handling question.
3. An office application service asks a data service for information and then sends its answer back to a laptop. Identify all client/server relationships without assuming physical machine counts.
4. A public documentation page is visible after a reload. Explain why you cannot identify a fresh origin-server transaction from this observation alone. Identify what is observed and what remains unknown.
5. A team moves its remote model service from a public-cloud arrangement to a privately operated server, still outside the client's system boundary. Explain which classifications remain and which administrative arrangement changes.

These supplementary exercises broaden transfer but do not introduce a new numerical mastery threshold. Correct misconceptions before proceeding.

### 9.3 Independent practical repetition

Use a new observation session with the already saved disposable practice note. Predict its contents and reopen it normally. If authorized, select a different public documentation article (or a different section of the public documentation site) and record the visible resource label and web address type. If internet access is not permitted, reuse the offline method with a fresh supplied fixture: imagine a public help page labeled `Operating-system overview`, visible in the browser with cache status unspecified. Label it S.

Produce a new local-versus-web record in `learning-notes.md` using the template in section 8.3, without copying your earlier actual values. Verify the request/response directions, record the evidence classes, and explain any uncertainty in one sentence. If you cannot access a computer, use supplied examples for conceptual practice and leave the live practical requirement pending. Do not claim a website was opened if you used a simulation.

### 9.4 Answer guidance — reveal only after independent work

| Case | Expected reasoning |
|---|---|
| A | Local addition; 27 + 15 = 42. No remote service is required for the stated operation; local processing and display resources are used. |
| B | Browser is client; remote web service is server. Fresh document retrieval uses communication; the browser renders the returned content locally. |
| C | Both request and service processing are local relative to the laptop environment. Client and server are roles, not separate physical machines. |
| D | Client prepares input and presents returned output locally; model inference executes remotely. The remote model service provides the requested capability. |

For the transfer exercises: (1) retrieval is remote interaction while sorting is local; (2) data originates locally, inference occurs remotely, output may be displayed locally, and allowed transmission/retention requires verification; (3) laptop is client to application service, application service is client to data service, and both service roles are relative to the interaction; (4) display is observable, actual cache usage and fresh origin transaction remain unknown without appropriate evidence; (5) remote execution and client/server roles remain, while hosting and administrative arrangements change.

Your diagram may use different labels or layout as long as the required relationships are correct. For a fresh remote request the arrow directions must be unambiguous. Do not award yourself independent mastery by copying these answers. If you needed them, write a new equivalent case and classify it before reviewing the explanation again.

## 10. Real-world engineering relevance and common mistakes

### 10.1 Downstream applications

| Discipline | How this mental model is used |
|---|---|
| Software Engineering | Distinguish local application logic from service interfaces and dependencies |
| Python Programming and DSA | Identify where program instructions and data operations execute |
| Data Engineering | Distinguish local transformations, remote data retrieval and data movement |
| DevOps and SRE | Reason about client symptoms, service dependencies and availability |
| Backend and Distributed Systems | Model request/response relationships and service-to-service interactions |
| Full-Stack AI Engineering | Distinguish browser processing, application backend and model service |
| Machine Learning Engineering | Locate model inference and its resource requirements |
| MLOps and AI Infrastructure | Understand model placement, shared compute and operational dependencies |
| Cloud AI Services | Distinguish on-device work, privately hosted services and cloud arrangements |
| AI Solution Architecture | Choose execution boundaries based on workload, data and operating constraints |

For example, a future enterprise AI document assistant might provide a local user interface, process selected content in an approved application service, use a separate model service, and return a result for local presentation. Each connection and operation has a purpose, resource requirement and responsibility. The architectural task is to identify those boundaries first; detailed API integration, retrieval, model serving, security and cost optimization follow later. The example is not a deployment blueprint or a claim about any specific enterprise implementation.

### 10.2 Common misconceptions

| Misconception | Correction |
|---|---|
| Local means no client/server roles | Two processes can implement both roles on one system |
| Server means a rack-mounted physical computer | Server can describe a program's service role or its execution environment |
| Remote always means public cloud | An organization can operate a remote service on its own infrastructure |
| A website performs every operation remotely | Some operations execute in the browser after content arrives |
| A visible webpage proves a fresh request | Cached content and intermediaries can affect retrieval |
| A model API implies a remote GPU | An API does not prove location or hardware; verify both |
| Remote inference requires no client resources | The client still runs software and communicates and processes results |
| Local execution guarantees privacy | Local software may communicate or expose data through other mechanisms |
| Remote execution is always faster or cheaper | Performance and cost depend on workload, resources and dependencies |
| A failed page proves the server is broken | Multiple boundaries can cause the same symptom |
| An HTTPS address proves the service is safe or permitted | Transport protection is not authorization, trust or a data-handling guarantee |

## 11. Knowledge assessment and answer guidance

Complete these questions without viewing the answers. The assessment is formative and supports the mandatory independent demonstrations; it does not replace them or introduce a new passing score.

### 11.1 Questions

1. Define local execution and remote execution. Why must the system boundary be stated?
2. Explain the client and server roles using a public documentation page example.
3. Can one physical computer run a client and a server? Explain how without describing a deployment procedure.
4. Does a remote service have to be provided by a public cloud? Give a counterexample.
5. What does a request contain conceptually, and what might a response communicate besides the requested content?
6. A webpage is displayed in a browser. Which statement can you record as O, and which fresh-transaction claim remains U?
7. A remote website sends a list, which the browser sorts locally. Where do retrieval and sorting occur?
8. Why does a model API not prove that a particular GPU runs the inference?
9. Compare model-compute requirements for local inference and remote inference.
10. Give two distinct trade-offs relevant to deciding whether a model should run locally or remotely.
11. A web request fails. Name two plausible boundaries and what evidence would help distinguish them.
12. A server requests information from a second service. Explain how one participant can be both client and server.
13. Why is successful local file reopening not evidence that the editor never performs background network communication?
14. What is wrong with copying the offline supplied results into your notes and marking them as observed?
15. Which actions must be avoided during this lesson, and what should you do if internet use is unauthorized?

### 11.2 Answer guidance

1. Local work occurs within the chosen system or environment; remote work occurs on another system reached by communication. The same operation may be local relative to one participant and remote relative to another.
2. The browser requests the public document and is the client. The web service provides a result and is the server for that interaction. Fresh remote retrieval is a conceptual case, not established by display alone.
3. Yes. Two software participants in the same execution environment can exchange a request and response using local facilities. Their functional roles do not require different chassis.
4. No. A company-owned service in an office or private data center can be remote relative to a laptop.
5. A request identifies or describes the required operation and any necessary information. A response may return content, a result, an acknowledgment or error information, depending on the interface.
6. The page content was displayed is O if personally observed. Whether a fresh request reached the origin server remains U without supporting evidence.
7. Fresh retrieval involves remote communication and the service; sorting the already loaded data occurs locally as stipulated. Rendering is also local.
8. The API describes interaction behavior, not necessarily hardware implementation. The model may run on different supported devices, and documentation or authorized evidence is needed to establish placement.
9. Local inference requires suitable model execution resources on the local device. Remote inference requires those resources on the remote service side, while the client still needs its own resources for input, communication and results.
10. Example: local inference may work without a fresh network request but requires enough compatible local resources; remote inference may use external compute but introduces connectivity and service-availability dependencies. Other defensible trade-offs include maintenance, privacy and cost with appropriate conditions.
11. A local communication issue and a remote service issue are two hypotheses. Sanitized error information, approved connection status or authorized service documentation/status information may help. The symptom alone cannot prove either cause.
12. It is a server for the incoming client request and a client when requesting the second service. Roles are per relationship; physical placement is not implied.
13. Reopening verifies the selected file operation and content, not all other application behavior. Optional synchronization or telemetry may exist separately.
14. Supplied results were not personally observed. Record S, state the limitations and retain pending live work when necessary.
15. Avoid packet capture, port scanning, remote login, server deployment, access bypass, service changes, network disruption and private data uploads. Use the offline supplied conceptual alternative instead of accessing the internet without permission.

## 12. Mastery verification, remediation and next learning action

### 12.1 Mandatory mastery gate (M)

The following preserves the original lesson 10 mastery standard. Score each required competency using 0 = unable/incorrect, 1 = partial or guided, and 2 = independently correct. All four scenario classifications must be correct, the request/response diagram must be correct, at least two distinct trade-offs must be explained, and the same-machine client/server distinction must be correct. A high score elsewhere does not compensate for an incorrect core competency. Safety and evidence integrity are mandatory separate conditions.

| Core competency | Independent acceptance evidence | Score (0/1/2) |
|---|---|---|
| Local calculator | Correct placement and no remote service required by scenario | |
| Remote website | Correct roles and local/remote processing distinction | |
| Same-machine client/server | Correct local placement and both functional roles | |
| Remote AI API | Correct remote model computation and local client work | |
| Request/response diagram | Client and server boundaries, correct arrows, processing on both sides | |
| Two trade-offs | Two distinct, conditional, defensible engineering comparisons | |
| Same-machine explanation | Explain why roles need not require different physical machines | |

Practical learning evidence: the authorized local note observation and public documentation page or explicitly supplied offline web alternative, identifiers, evidence labels and cache caveat. Complete the independent repetition where feasible. The conceptual offline web alternative is valid when internet use is not authorized; absence of a live network transaction is not a mastery failure. If the local computer is unavailable, retain the live practical blocker instead of representing supplied evidence as observed. This does not change the separate live independent module gate.

- [ ] I independently classified all four required scenarios correctly.
- [ ] I drew and explained the request/response diagram without copying.
- [ ] I independently explained two distinct execution-placement trade-offs.
- [ ] I can explain why client and server roles need not occupy different physical computers.
- [ ] I identified the local and remote model-compute resources in the AI examples.
- [ ] I recorded the local note and web resource comparison or authorized supplied alternative with honest evidence labels.
- [ ] I did not infer a fresh network transaction from visible content alone.
- [ ] Safety and evidence integrity passed; no unauthorized action or fabricated observation occurred.

Use the checklist as evidence of completed work, not a prefilled completion certificate. No new passing percentage is introduced. Supporting exercises are learning aids; the module-wide mastery requirements and project gates remain unchanged.

### 12.2 Remediation and retest

| Gap | Review and corrective exercise | Fresh retest |
|---|---|---|
| Confuse local with remote | Sections 2 and 5; draw explicit context boundaries | Classify a new operation with specified placement |
| Treat client and server as hardware types only | Section 3; explain roles per interaction | Same-machine service case with new task |
| Reverse arrows or omit local processing | Section 4; narrate the direction of each message | Draw a different request/response example from memory |
| Assume all website actions are remote | Sections 4 and 5; separate retrieval from local sorting | Fresh mixed-placement case |
| Infer a transaction from page display | Sections 4.4 and 8; distinguish O/I/U | New supplied page with unspecified cache status |
| Assume local or remote always superior | Sections 6 and 7; compare constraints | Explain two trade-offs for a different workload |
| Confuse supplied and observed evidence | Section 8; relabel incorrect claims and retain actual blockers | Produce a fresh evidence record |

If an unsafe action occurs, stop and follow the module's safety remediation before any retest. Do not attempt to recover by escalating access or hiding evidence. Record the error, correction, date and independent result in your existing learning notes. Advance only when the required lesson competencies are independently demonstrated and applicable practical limitations have been recorded honestly.

### 12.3 Learning notes and downstream boundary

In the existing `learning-notes.md`, section 4.10, retain your own definitions, four classifications, diagram, local/web comparison, evidence classes, two trade-offs, uncertainty and retest record. Use the module resource register R15 for optional documented reading; record source/version and date if consulted. Do not treat the instructional examples as your own measurements.

Detailed addressing, protocol mechanics, encryption, networking tools and authorized network investigation belong to module 13; virtualization and remote compute are revisited in module 15. Actual AI API integration, model deployment, security engineering, performance measurement and infrastructure cost evaluation belong to later modules. This lesson establishes the conceptual separation needed before those tasks.

**Next file:** `11-reading-system-specifications-and-hardware-requirements.md`. There you will use the system boundaries and resource roles from this lesson to interpret actual specifications and compare them against stated workload requirements, without assuming a client must possess the remote server's resources. Proceed only after this lesson's mastery and safety requirements are addressed.
