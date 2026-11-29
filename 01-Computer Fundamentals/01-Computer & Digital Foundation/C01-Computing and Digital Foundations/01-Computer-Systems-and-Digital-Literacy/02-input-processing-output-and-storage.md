# 02 — Input, Processing, Output and Storage

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `01-Computer-Systems-and-Digital-Literacy/`  
**File:** `02-input-processing-output-and-storage.md`  
**Version:** 1.0 | Beginner | Session A | Core mastery (M)

## 1. Introduction and learning contract

When you type a sentence into a note editor, several things happen. The computer receives information about your typing, software interprets it, the screen displays the updated text, and the system can retain the document as a file. These are related activities, but they are not the same activity. In particular, seeing a sentence on a screen is different from saving a document that can be opened later.

Lesson 01 introduced computation as the transformation of represented information according to rules. This lesson extends that idea into a practical system model: **input, processing, output and storage (IPOS)**. You will learn to identify information entering a task, the work performed on it, the result produced and the information retained for future use. You will also learn that the four roles are not a rigid sequence or four mutually exclusive groups of physical devices.

### 1.1 Why you need this model

A useful engineering explanation identifies what crosses a system boundary and what changes within that boundary. If a document-processing application produces an incorrect result, you need to distinguish invalid input, incorrect processing, problems presenting or transmitting output, and problems retaining the result. A problem in one of these roles may appear to the user as a failure in another. The model helps you decide what to inspect before attempting to fix anything.

This is a foundation for software engineering, data pipelines, backend services, ML inference and AI infrastructure. It does not yet teach the implementation of those systems.

### 1.2 Prerequisites

Complete the overview readiness gate and lesson `01-what-a-computer-is-and-what-computation-means.md`. Be able to distinguish a problem, algorithm, program and executing computer; identify inputs and outputs; use a permitted local practice folder; and separate an expected result from an observed result.

| Readiness question | Expected prerequisite knowledge |
|---|---|
| What operation takes 12 and 8 and returns 20? | Addition; the values are inputs and the sum is a result. |
| What is a program? | Instructions expressed for execution by a computing system. |
| What is a file path? | A reference used to locate a file within a filesystem context. |
| Is an expected result a measurement? | No; an expectation is a prediction, not a direct observation. |
| Where may you practise? | A private, authorized local workspace using disposable data and ordinary privileges. |

If you cannot answer a question independently, review the preceding lesson or relevant overview material. Do not attempt practical work on an unauthorized system. Use the existing safe-lab and command guides when necessary.

### 1.3 Observable learning objectives

At completion, independently:

1. Define input, processing, output and storage with concrete examples.
2. Explain why the roles depend on the task and its system boundary rather than only on a device's physical appearance.
3. Distinguish temporary working state, visible output, persistent files and backups.
4. Trace a note from typing through display, saving and reopening, explaining the conceptual internal steps without claiming to observe them directly.
5. Produce three accurate flow diagrams for a calculator, a phone photograph and a browser request, including whether persistent storage is necessary for the stated task.
6. Save and reopen a fresh disposable note, verify its content, and document evidence and uncertainty.
7. Explain how a device can perform multiple roles and use the model to identify plausible fault locations and safe verification steps.

### 1.4 Depth policy

**M — Master now:** the four functional roles, task boundaries, multiple-role devices, temporary versus persistent information, three flow diagrams and independent file verification. **A — Awareness:** CPU, main memory, persistent storage, operating-system mediation, buffering, concurrent activity and network communication. **D — Deferred:** numeric encoding (module 02), processor execution (04), memory hierarchy (05), storage devices and durability (06), buses and device interactions (07), OS processes and memory (08–09), filesystems (10), networking (13), performance measurement (17). Here, module numbers refer to the Stage 0 modules; lesson numbers refer to files within the current module 01.

No programming, hardware purchase, installation, administrative access, benchmark, network capture or cloud account is required.

## 2. The IPOS functional model

### 2.1 Four questions for a computing task

| Role | Question | Meaning | Simple example |
|---|---|---|---|
| Input | What information enters the task? | Information or signals supplied to the system or operation | Two numbers entered into a calculator |
| Processing | What work is performed? | Operations that interpret, transform, compare, move or otherwise act on information | Adding the two numbers |
| Output | What information leaves the task? | Results presented or communicated to a recipient | The sum displayed on screen |
| Storage | What information is retained for later use? | Keeping represented information available for subsequent access | A saved calculation note |

Input and output are relative to a boundary. A keyboard is an input device for a laptop; a result transmitted by a laptop may be an input to a remote computer. Processing can produce intermediate information as well as a final result. Storage can hold both original input and generated output.

The word *storage* in the general functional model can encompass short-lived retention as well as long-lived retention. In ordinary computer specifications, engineers often use *memory* to refer to working memory and *storage* to refer to persistent devices or services. In this lesson we label those two kinds of retention separately to avoid confusion.

### 2.2 Simple computation versus a complete task

Consider the problem of finding the combined price of two items:

```text
Input: 12 and 8 --> Processing: addition --> Output: 20
                        ^
                        |
                 working information

Optional: record the result in a persistent file for later use.
```

If your goal is merely to read the total, a separate saved result is not needed. If your goal is to produce a record that you can reopen tomorrow, retaining the result is now part of the acceptance condition. The arithmetic operation is unchanged, but the full task has a different requirement.

This does not mean a calculator operates without memory or that an application has no underlying files. It means the **user's newly computed result** need not be saved to a persistent record for the stated task.

### 2.3 A more realistic functional model

```text
                        Selected system boundary
              +-------------------------------------------+
Input ------->| Processing <--------------------------+   |------> Output
              |     ^  |                              |   |
              |     |  v                              |   |
              | Working memory                        |   |
              |     ^  |                              |   |
              |     |  v                              |   |
              | Persistent file storage --------------+   |
              +-------------------------------------------+
```

The connections represent possible information access and movement, not actual wires or a fixed order of hardware operations. Processing can read and write working information, retrieve previously saved data and retain new information. The operating system and device mechanisms support these activities on an ordinary laptop or desktop. Their detailed responsibilities are introduced later in this module.

A task can repeat a cycle many times. An editor receives another input while existing text is displayed. It may save at intervals while the user continues typing. A service may receive multiple requests while other requests are being processed. The four roles are an analytical model, not a promise that every input must finish before any output begins.

### 2.4 Choose the boundary first

Imagine sending a message from Computer A to Computer B. At A, text supplied by a person is input to the messaging application. A message transmitted by A is output from A. At B, the incoming message is input; B may display it or store it. If the boundary is the entire messaging system, the two computers and the communication channel become internal parts of the model.

Before labeling a diagram, write: `Task: ...; boundary: ...; intended result: ...`. This prevents a common error: arguing whether a particular file or communication is inherently input or output without specifying what task is being studied.

## 3. Input — how information enters a task

### 3.1 Input is not just typing

Input may originate from a person, a device, a stored file, another application or another computer. A keyboard sends information related to key actions; a camera supplies information derived from light; a microphone captures information derived from sound; a file read supplies represented information that was previously retained.

A physical input device does not necessarily send information in the exact form the application needs. For example, keyboard-related events are interpreted by software to produce characters or commands. A camera system converts light into signals and processes them into image information. The exact electrical signaling, encoding and drivers belong to later lessons. For now, identify the source, the information entering the chosen boundary and the purpose for which it is used.

| Input source | Example information | Receiving task |
|---|---|---|
| Keyboard | Key actions interpreted as text | Editing a note |
| Touchscreen | Touch location or gesture | Selecting an application action |
| Camera | Captured image information | Creating a photograph |
| Microphone | Represented sound | Recording or recognizing speech |
| Saved file | Previously stored text or records | Reading or transforming data |
| Network interface | Incoming messages or transferred data | Receiving a web response |

Input can include a control request rather than just the content being transformed. Choosing Save is an input to the editor that requests an operation on the existing document. The document itself and the command to save it serve different purposes.

### 3.2 Input quality matters

Suppose a calculator receives 12 and 9 rather than 12 and 8. Correct addition produces 21, although the intended answer was 20. The computation may have been performed correctly on incorrect input.

For a note, a missing character might originate in typing, interpretation of input or subsequent editing. Do not diagnose a particular component from the visible result alone. Compare the intended text and actual text first. In production software, input validation checks whether information meets specified conditions before relying on it; its implementation belongs to programming and data engineering.

### 3.3 Mini exercise

For each task, identify one input and one control input: choosing a photo to view, playing a saved audio recording, and calculating a total. In a photo viewer, for example, selecting the file is a control action while the file contents are information to be displayed. State the boundary and do not assume that every device involved is exclusively an input device.

## 4. Processing — what happens to information

### 4.1 Processing performs operations

Processing includes arithmetic, comparison, selection, interpretation, transformation and preparation of information for display or transmission. Lesson 01 explained the relationship between an algorithm and the program expressing it. Here, relate those instructions to the actual information moving through the task.

| Operation | Input | Processing rule | Result |
|---|---|---|---|
| Addition | 12, 8 | Add the quantities | 20 |
| Text editing | `cat` and an inserted `s` | Insert at the end | `cats` |
| Filtering | 3, 7, 2 | Keep values greater than 4 | 7 |
| Image adjustment | Image and a brightness setting | Apply an image transformation | Adjusted image |

The first three examples can be reasoned about on paper. The fourth is conceptual: the actual output depends on the implementation and image representation.

### 4.2 A beginner-level internal mechanism

The CPU (central processing unit) executes many kinds of instructions. An application and the operating system arrange for relevant instructions and data to be available to execution resources. Working information may be updated as operations proceed. Other processing units can participate, such as a graphics processor when suitable graphics work is performed.

An ordinary editor does not send raw keyboard signals straight to permanent storage with every keystroke. Software interprets the input, maintains document state and requests changes to the visible presentation. On saving, the application uses facilities provided by the system to retain document information at a selected location. Multiple layers may participate and their details vary by platform.

```text
User action
    |
    v
Input interpreted by software
    |
    v
Application updates working document state
    |                        |
    |                        +--> display-related operations --> visible text
    |
    +--> on save request --> file-related operations --> retained document
```

This diagram expresses responsibilities, not a direct measurement of CPU instructions, RAM addresses or storage-device activity. The operating system is the software that manages resources and provides facilities to applications; lesson 08 develops that concept.

### 4.3 Intermediate state

*State* is the information describing a system or task at a given point. A calculator may retain the first entered number while waiting for the second. A note editor may maintain the current document text, cursor position and selection. Some state may be needed only for the duration of the operation; other information must be retained beyond it.

A *buffer* is a temporary holding area used while information is being moved or processed. For instance, an audio playback system may keep a portion of upcoming audio available while it plays the current portion. Buffering can reduce interruptions when input delivery varies and can make some operations more efficient. It uses resources and can add delay or create intermediate information not yet retained at its final destination. It does not guarantee better responsiveness for all tasks.

Do not assume that buffering always occurs in exactly one place. Applications, operating systems and devices may maintain different temporary information. Buffer implementation and performance testing are outside this lesson.

## 5. Output — presenting or communicating results

Output is information produced or communicated by the chosen task. A screen is only one possible destination. Speakers produce audible output, a printer produces a physical representation, a network interface sends data to another system and a program may return a result for another program to use.

| Output destination | Example | Is a new persistent result necessarily created? |
|---|---|---|
| Display | Calculator total | No |
| Speaker | Audio played from a file | No |
| Printer | Printed page | No new electronic file necessarily; the paper is a physical output. |
| Network | Response to a request | No; retention is a separate requirement. |
| File | Exported report | Yes, if the intended persistent file is successfully produced. |
| Another operation | Filtered records passed to the next step | No; intermediate state can be temporary. |

Some tasks require multiple outputs. A photo application may show a preview and also save a picture. A report generator may write a file and display a status message. A status message is output about an operation; it is not the same as the underlying result. Seeing “saved” does not by itself establish that you can retrieve the intended file.

### 5.1 Output versus correctness

The existence of output is not proof that it is correct. For the input `12, 8` and a requested addition, displaying `96` would demonstrate that a result was presented, but the output fails the intended arithmetic requirement. Likewise, a beautifully formatted report may contain wrong values.

Verify the result against the requested task rather than against its appearance. A visible note should match the intended text. A saved file should be reopened and compared. A remote response may need separate verification, depending on its purpose. Advanced output evaluation in ML is taught in later disciplines.

### 5.2 Output does not imply persistence

A changing preview or calculation result can be visible while its information exists only as active state. Some applications keep history or automatically save information; others do not. Do not assume either behavior solely because the screen displays content. Conversely, an automated task may save a file or transmit a result without displaying any conventional window.

## 6. Storage, memory and persistence

### 6.1 Temporary working memory versus persistent storage

Main memory, commonly RAM (random access memory), typically holds active information and instructions while work proceeds. Conventional main RAM is volatile: without the necessary power or retention conditions, its contents are not preserved. Persistent storage, such as an SSD or hard disk, is intended to retain saved information across ordinary shutdown and loss of power. Not all forms of memory are volatile, and persistence is a property of the relevant system and operation, not an absolute promise that a device can never lose data.

| Aspect | Main working memory (typical RAM) | Persistent file storage (typical SSD or HDD) |
|---|---|---|
| Functional purpose | Hold active instructions and data | Retain information for later access |
| Typical retention | Temporary during execution | Beyond ordinary power cycles once appropriately persisted |
| Example | Active document state | Saved document file |
| Capacity meaning | Amount of memory available for working information | Space for retained information |
| Important limitation | Volatility and finite working capacity | Finite capacity, access costs and possible failures |

Storage space and RAM capacity cannot simply be exchanged. An operating system may use storage to support virtual memory, but that does not increase installed physical RAM or make storage equivalent to RAM. Actual memory management is deferred to module 09.

The term *disk* is sometimes used informally for storage even if the underlying device has no rotating disk. Do not infer the physical device type from the wording alone.

### 6.2 Reading and writing

A file is a named information object accessed through the filesystem facilities of the operating system. At this level, think of reading as retrieving information and writing as placing or updating information at a destination. When a note is reopened, the saved file serves as input to the editor. When the editor saves a note, the retained file is an output of the task. The same file can change roles between operations.

```text
Create/edit task:
User text --> editor --> working document --> save --> file

Reopen task:
Saved file --> editor --> working document --> display
```

The file is not a processing unit. The editor and system execute operations on the represented information. File access may be mediated by caches or other layers. Reading and writing are conceptual operations, not proof that a physical storage device was accessed at a particular instant.

### 6.3 Persistence is not the same as a backup

Persistence means retaining information so it can be accessed later under the applicable conditions. A backup is an additional recovery copy or recovery arrangement. Saving the only copy of a document does not automatically create a backup. A separate copy on the same device may help recover some accidental changes but can share the original device's failure risk. A backup strategy must address the failures it is intended to recover from; detailed security and recovery engineering belongs to module 14 and later Linux and DevOps work.

Do not delete an original or disconnect a storage device to test this idea. A paper example is sufficient: if a document exists in only one location and that location becomes unavailable, reopening the same copy is not a recovery plan.

### 6.4 What a save-and-reopen exercise proves

A successful save followed by reopening the intended file and checking its content provides direct evidence that the application and system made the file accessible during that session. That is enough for the introductory task. It does not prove that a particular byte reached a particular physical storage location at a particular instant. Systems may temporarily retain changes in memory or device buffers, and a read may be served from cached information. An unexpected failure or sudden power loss may have different outcomes.

Do not force a crash, shut down the machine, disconnect power, pull out a drive, change filesystem settings or issue administrative commands to test persistence. The scope of this lesson is ordinary successful saving and retrieval, not crash consistency or storage durability certification.

| Claim | Appropriate evidence class |
|---|---|
| I saw the exact intended text appear in my practice editor. | O — observed, if actually performed. |
| I reopened the selected saved file and read the same text. | O — observed, if actually performed. |
| The program maintained active document information using working resources. | I — inferred from the task and system model. |
| Conventional main RAM is volatile. | D — documented general technical concept. |
| The exact physical location and timing of each write are known. | U — unknown from this exercise. |

## 7. One device, multiple roles; one task, multiple flows

### 7.1 Devices are not fixed to one role

A role describes how a component participates in a particular task. A touchscreen accepts touches and displays information. A network interface transmits and receives. A storage device is written to during saving and read from during retrieval. A multifunction printer can scan as well as print. Some physical devices also contain their own processing units and memory; that does not change the usefulness of identifying their roles from the host system's perspective.

| Component or object | Input role | Output or retention role |
|---|---|---|
| Touchscreen | Touch event | Visible display |
| Network adapter | Receive data | Transmit data |
| File | Supply records to a reader | Hold produced records after writing |
| External drive | Supply saved information | Retain newly written information |
| Multifunction printer | Scan information | Produce printed output |

The examples are conditional on the device's capabilities. A read-only file cannot be updated merely because files can serve both roles in general. A display without touch capability cannot accept touch input simply because another model can. Specific interfaces and capability verification are developed in lesson 07.

### 7.2 Feedback and concurrent operation

Feedback occurs when an output informs a later input or action. For example, seeing a spelling error leads you to edit the note. An application may also use intermediate results to decide what to do next. Modern systems can have overlapping activities: while an audio player presents sound, it may receive more audio information; while a user edits a note, the system may handle other permitted tasks.

```text
Person -- typing --> editor -- updated display --> person
   ^                                                   |
   +-------------- decide next edit -------------------+
```

The loop shows a causal relationship between seeing and editing. It does not imply a fixed timing interval or that everything else in the system stops. Concurrent execution, resource sharing and scheduling belong to module 08.

## 8. Worked task traces — guided reasoning on paper

Use the following three examples to learn how to draw a task-flow diagram. They are explanatory models, not learner observations. Your mastery diagrams must later be drawn independently without copying the worked diagrams. For each example, specify whether **saving a newly generated result** is necessary for the stated task, rather than confusing that requirement with the existence of stored programs or preexisting information.

### 8.1 Example A — calculator

**Task:** Read the sum of two prices, 12 and 8. **Boundary:** the calculator application and its host resources.

```text
Key/touch input: 12, +, 8, =
             |
             v
     Interpret entered expression
             |
             v
     Perform addition <--> active working state
             |
             v
          Display 20
             |
             +--> optional history or saved record (if supported/required)
```

Input includes the quantities and requested operation. Processing interprets the expression and performs addition. Output presents 20. Working state holds values needed during execution. Saving a separate result is optional for the stated task. If the requirement changes to recording a receipt, persistence becomes necessary for that new task. No assertion about the calculator application's history settings follows from this diagram.

### 8.2 Example B — take a photograph with a phone

**Task:** Capture a photo, view it and retain it for later viewing. **Boundary:** a phone camera application and its relevant device resources.

```text
Scene light + capture action
             |
             v
     Camera sensor / input system
             |
             v
     Image processing <--> working information
          |                      |
          v                      v
     Visible preview       saved image file
                                 |
                                 v
                           later retrieval
```

Light and the capture request provide inputs. Image-processing mechanisms create a represented image, which may be displayed. Retaining a photo requires a successful save or another appropriate persistence mechanism. In a preview-only task, saving the image is optional. Phones may perform additional processing and may save automatically when the shutter is pressed, so do not assume the exact order or behavior of a particular camera application. This example is a paper activity; you do not need a phone or any real photograph.

### 8.3 Example C — browser request

**Task:** Open a public documentation page through a browser, assuming a fresh network retrieval is needed. **Boundary:** the local computer; remote service shown separately.

```text
Local computer                                 Remote computer/service
+---------------------------+                  +----------------------+
| Address/action input      |                  | Receive request      |
|          |                |  request ------->|        |             |
| Browser processing        |                  | Prepare response     |
|          ^                |<---- response    |        |             |
|          |                |                  | Send result          |
| Process response          |                  +----------------------+
|     |       |             |
|     v       v             |
| Display   working memory  |
|             |             |
|       optional retained   |
|       cache/download      |
+---------------------------+
```

The browser interprets the user's action and can send a request. The outgoing request is output from the local system and input to the remote service. The incoming response is input to the local system. The browser processes the received information for presentation. Saving a new local copy is optional if the requirement is only to view the page. Browser caches, stored server resources and previously retrieved content may still be involved. A displayed page by itself does not prove that a new network request occurred. Network protocols and detailed client/server roles are deferred to lesson 10 and module 13.

### 8.4 Compare the three tasks

| Task | Input | Processing | Output | Is a new persistent result required? |
|---|---|---|---|---|
| Read a sum | Quantities and operation | Arithmetic | Displayed total | Optional |
| Capture and keep a photo | Light and capture request | Image processing | Preview and image result | Necessary for the keep requirement |
| View a webpage | Address/action and response information | Browser and remote-service operations | Request, response and displayed page, depending on boundary | Optional for a new local copy |

Notice that the question about persistence cannot be answered without the task requirement. The diagrams do not show all underlying hardware, software, network or memory activity. Each makes selected relationships understandable at the current level of depth.

## 9. Guided practical activity — observe typing, saving and reopening

### 9.1 Objective and preparation

Demonstrate the difference between visible output and a retained file using only the ordinary file manager and a plain-text editor in your authorized private practice workspace. This is a short lesson activity, not the later guided system-inventory laboratory. The content is synthetic and does not contain personal or business information.

Before starting, confirm permission, ordinary non-elevated execution and a private, local, non-synchronized practice folder. Use the setup you verified in the Stage 0 overview. If the computer is managed by an organization, respect its restrictions. Do not change security settings, permissions or system configuration. Do not use real credentials or data. Do not upload your file. Do not perform operations on existing files outside the exercise.

| Required item | Purpose |
|---|---|
| One authorized Windows, macOS or Linux environment | Perform ordinary local application operations. |
| Existing file manager | Verify the intended folder, filename and saved file. |
| Existing plain-text editor | Enter, save and reopen disposable text. |
| Paper or existing learning-notes entry | Record predictions, observations and interpretations. |

Use only one platform. Examples of existing editors are Notepad on Windows, TextEdit in plain-text mode on macOS or an installed plain-text editor on Linux. Menu wording and file dialogs vary; use the documented equivalent on your system. If no authorized editor or workspace is available, complete the paper model and record `live exercise pending`. Do not install a new editor or bypass restrictions for this lesson.

### 9.2 Steps and reasons

1. **Establish the workspace.** Open the private practice folder in your file manager. Choose a previously unused filename such as `ipos-guided-note.txt`; if it already exists, select another unique name. Check that the chosen location is local and authorized. Do not overwrite an existing file. Record a sanitized location, such as `[practice workspace]/ipos-guided-note.txt`.
2. **Predict the result.** Before typing, write that you expect the text `12 + 8 = 20` to appear in the editor, and that after a successful save you expect to reopen the same file with the same content. These are expected outcomes, not observations.
3. **Open a new blank document and type exactly `12 + 8 = 20`.** Observe the text appearing. Identify typing as input and the visible text as output. The editor is not required to evaluate the arithmetic; in a plain-text editor the expression is represented as text. Explain what you think the software must do to update the document state. Label the internal explanation I (inferred), not O (observed).
4. **Save the document under the fresh name inside the practice folder.** Use the editor's ordinary Save or Save As operation. Select plain text if the editor offers a format choice. Confirm the intended folder and exact filename; cancel any unexpected overwrite, permission or cloud-upload prompt. The action requests retention of the represented text. If the editor automatically saves, record the behavior you actually encounter; do not disable autosave to force the example.
5. **Check that the saved file is visible in the file manager.** A matching name and expected location support the claim that a file was created. File-name display may hide extensions; inspect the ordinary file properties if needed. Do not alter global settings. A filename alone does not establish that the contents are correct.
6. **Close only this practice document normally.** Do not close unrelated documents or applications. If a prompt asks to save changes, verify that it concerns your practice document before proceeding. Do not discard unrelated work. Reopen the intended saved file through the file manager or the editor's Open operation, rather than relying on a restored session or an already open tab.
7. **Verify the reopened content.** Compare it character by character with `12 + 8 = 20`. Record what you actually see, the date, environment and action. If it matches, the observable task succeeded. If it differs, keep the actual observation, investigate the chosen path and format safely and retry with a new disposable note if necessary.
8. **Draw and explain the conceptual flow.** Include input, editor processing, working state, visible output, save and later read. Mark the observations separately from the conceptual internal links. Leave the practice file in the authorized workspace; no deletion or cleanup command is required.

### 9.3 Predicted versus observed results

Complete this worksheet only after performing each action. The middle column is supplied as a prediction. The observation and result cells are intentionally unfilled.

| Action | Expected outcome | Actual observation and class | Result / limitation |
|---|---|---|---|
| Type the note | Exact string appears | | |
| Save to unique local filename | File is available at chosen location | | |
| Close only practice document | Document closes normally | | |
| Reopen saved file | Same text appears | | |
| Compare with expected text | Text matches | | |
| Explain internal working state | Conceptual account, not direct measurement | | |

Example of the difference in language (illustrative only, not a completed record): if a learner sees `12 + 8 = 20` after reopening, the learner can report that observation as O. The learner can explain as I that the editor and system managed working data and file access. Neither claim demonstrates the physical write order, byte-for-byte identity of a prior encoding, crash durability or a recovery backup. Comparing visible text is a content-level check appropriate here; checksums, encoding and stronger durability tests belong to later modules.

### 9.4 Troubleshooting without causing new problems

| Symptom | First safe check | What not to do |
|---|---|---|
| Text differs before saving | Compare typed characters, check selection/cursor and edit only the practice note. | Do not blame hardware without evidence. |
| Save dialog opens in a different folder | Select the authorized practice location and verify the unused filename. | Do not save into a shared or system directory. |
| File seems missing | Refresh the authorized folder view, verify the name and extension, and check the editor's save status. | Do not search unrelated private files. |
| Reopened file differs | Verify that you opened the intended file and that the intended content was saved. | Do not overwrite an unrelated file. |
| Permission or elevation prompt | Cancel and use an authorized ordinary workspace, or record a blocker. | Do not elevate or change permissions. |
| Unexpected autosave, restored session or cloud location | Record the behavior and use a fresh authorized local file if possible. | Do not change organization policy or upload data. |

An unexpected result is useful evidence if recorded accurately. Stop before actions outside the permitted scope. Remediate the specific issue using the overview safe-lab guidance and local help, then perform a fresh attempt. A failed or unavailable live attempt cannot be reported as a pass.

## 10. Independent practice — demonstrate transfer

Complete the following without copying the worked diagrams or following the guided transcript line by line. You may consult ordinary local help and the module's resource register if needed. Your reasoning and evidence must be your own.

### 10.1 Three independent diagrams (required)

Draw fresh diagrams for these tasks using paper or plain text:

1. Calculate the total of two different prices, 17 and 6, and read the result; do not require a separately saved record.
2. Take a photograph with a phone, display it and keep it for later viewing. This is conceptual and does not require a real camera or real photograph.
3. Request and view a public documentation page in a browser when a network retrieval is needed. The diagram is a paper exercise; live networking is not required.

For each diagram, specify the task and system boundary, label input, processing, output, working state and persistent storage as applicable, and state whether saving the new result is optional or necessary. Give one assumption or limitation. In the browser example, distinguish the direction of the outgoing request and incoming response. In the phone example, distinguish a preview from a saved photograph. In the calculator example, distinguish temporary state from a saved history.

Use this structure as a recording prompt, not an answer diagram:

```text
Task and intended result:
System boundary:
Inputs and sources:
Operations:
Output and destination:
Working information:
Persistent information (existing / new, optional / required):
Diagram and arrow legend:
Assumption or limitation:
```

### 10.2 Independent file verification (required)

Choose a new unused local filename and different content, for example `17 + 6 = 23` together with the line `Independent practice`. Before using the editor, record the exact expected content. Independently create, save, close and reopen only that practice document, verify the text and record the actual result. Confirm the file is in the intended authorized folder. Do not reuse the guided note or merely quote its evidence.

Explain why the visible text before saving and the accessible file after reopening are different claims. Explain one observed fact and at least one inferred internal step. State one fact you cannot determine from the demonstration, such as the physical write order or recovery after sudden power loss. Mark the evidence class and record a sanitized relative location.

### 10.3 Multiple-role reasoning (required)

Choose a touchscreen, network adapter, multifunction printer or file. Describe two tasks in which it plays different roles, with the boundary stated each time. For example, do not merely say a network adapter is input and output; explain why receiving a response and sending a request have opposite directions relative to the computer. Explain what would change if the boundary included the remote service as well.

### 10.4 Additional transfer problems

These short problems deepen the model without adding new mandatory passing thresholds.

- An editor displays a note correctly but reports that saving failed. Which role's visible result has succeeded and what requirement remains unverified? Propose a safe check.
- A calculator shows 96 instead of 20. Give two distinct explanations involving input and processing. What evidence would help distinguish them?
- A program reads a saved list, keeps only entries greater than 4, and passes the result to another program without saving a new file. For input `3, 7, 2, 9`, predict the result and explain the file's role.
- A team says an application is slow because its screen changes slowly. Name two other plausible causes and explain why the observation does not identify the bottleneck. Do not benchmark or modify the machine.

Answer guidance: the display can succeed while persistence fails; check the intended path and save status. The wrong operation or wrong input can cause an incorrect total; check the actual expression and requested procedure. The filtered result is `7, 9`; the preexisting file supplies input and no new persistent output is required. The apparent delay could involve input handling, processing, memory/storage access, display or communication; identify the task and seek relevant observations before diagnosis.

## 11. Engineering relevance, limitations and trade-offs

### 11.1 Transfer to later disciplines

| Engineering context | Functional model | What you will study later |
|---|---|---|
| Software engineering | Input form or file, application rules, result, optional saved state | Validation, error handling, tests and program design |
| Data engineering | Source records, transformation, resulting data, destination storage | ETL, data quality, orchestration and persistence |
| Backend engineering | Incoming request, service logic, returned response, optional state | Service interfaces, concurrency and reliability |
| Full-stack AI engineering | User action, local or remote processing, displayed or transmitted answer | UI/API integration and error handling |
| ML and AI engineering | Input example, trained-model computation, prediction or generated content | Training, inference, evaluation and deployment |
| AI infrastructure and DevOps | Workload input, resource consumption, outputs and saved artifacts | Capacity, observability, performance, recovery and automation |

An ETL (extract, transform, load) workflow retrieves source information, transforms it according to defined rules and loads it into a destination. This can be understood using IPOS, but real data workflows may overlap operations or hold intermediate data in memory or temporary storage. Do not treat ETL as a synonym for the entire IPOS model.

A file upload has at least two relevant boundaries: the local system reads a selected file and transmits information; the receiving service receives and may validate, transform or retain it. A progress indicator is output from the user interface, not automatically evidence that the server has committed the file. The destination's actual acceptance conditions determine what counts as success. No upload is required here.

In model inference, a trained model is applied to input information to produce a prediction or generated result. The application may display or transmit the result, and it may or may not retain it depending on its design and policy. Model execution uses working resources; a stored model or data file can be input to a computation. This lesson does not assume all models run on a GPU or that sending a prompt implies it is saved. No model or API is required.

### 11.2 Trade-offs to recognize

| Design choice | Potential advantage | Limitation or question |
|---|---|---|
| Temporary working state | Supports active operations without requiring every intermediate result to be persisted | May be lost if the environment stops; resource use is finite. |
| Buffered movement | Can smooth variations in input/output and reduce some repeated work | Consumes memory, may add latency and creates state that may not yet be retained. |
| Persistent result | Can be retrieved, reviewed or used again | Requires storage resources and can add write time and data-management obligations. |
| Immediate presentation | Gives feedback to a person or another task | Presentation does not by itself prove successful persistence or correctness. |
| Concurrent tasks | Can improve responsiveness or utilization | Competing resources and intermediate state complicate diagnosis. |

Which trade-off matters depends on the requirement. A calculator displaying a quick result and an application recording an important business transaction have different acceptance conditions. Learn to state these conditions explicitly. Do not measure latency, throughput or storage performance for this introductory lesson; the later performance module will define those methods.

### 11.3 Fault-localization reasoning

A functional diagram helps you ask questions rather than immediately prescribe fixes. For a missing result, first ask whether the input was accepted, whether processing produced the intended information, whether output reached the correct destination, and whether persistence was required and verified. These checks may lead to further questions about permissions, network services, software behavior or resource capacity. The model does not establish a root cause by itself.

Use hypothetical faults on paper. Never fill storage, terminate processes, disconnect devices, change network settings or trigger a crash to illustrate a failure.

## 12. Knowledge assessment and misconception correction

Attempt these questions without the lesson open; then compare your answer with the guidance. Explain the reason, not merely a keyword. These are supplemental formative questions, not a replacement for the required independent practical demonstrations or the module-wide assessment.

| No. | Question |
|---:|---|
| 1 | Define the four IPOS roles and give an example of each. |
| 2 | Why is a keyboard event different from a final character displayed in an editor? |
| 3 | How does a saved file become input to another operation? |
| 4 | Why are main RAM and persistent storage not interchangeable? |
| 5 | Can an output exist without a new saved file? Give two examples. |
| 6 | Can an application produce output without a screen? Give an example. |
| 7 | How can one touchscreen participate in input and output? |
| 8 | Explain a network adapter's roles relative to the local computer. |
| 9 | What is a buffer, and why can buffering involve trade-offs? |
| 10 | Why does saving and reopening a note not prove crash durability? |
| 11 | Why is saving a file not automatically making a backup? |
| 12 | Describe one observed fact and one inferred step in the note exercise. |
| 13 | Why does a browser displaying a page not prove that it just contacted a remote service? |
| 14 | Why is the IPOS diagram not a mandatory physical or timing sequence? |
| 15 | If a tool requires elevated privileges to complete an ordinary note task, what should you do? |

### Answer guidance (read after attempting)

1. Input supplies information or signals; processing performs operations; output presents or transfers results; storage retains information. Use a coherent example such as entering, editing, viewing and saving a note.
2. A key action is input interpreted by software; the displayed character reflects the resulting representation and presentation operations.
3. A reader retrieves retained information from the file and uses it as input to a new task.
4. Main RAM typically holds active, volatile working information; persistent storage retains saved data. Storage capacity is not installed RAM, even when an OS uses storage in memory management.
5. A calculator total or audio playback can be presented without saving a new result. Actual history or other retained state depends on application behavior.
6. A service can return a response over a network, or a program can write a file without a foreground display.
7. Touch events supply input; the display presents output. These capabilities can coexist in one device.
8. Incoming information is input; outgoing information is output relative to the local boundary.
9. A buffer temporarily holds information for transfer or processing. It can improve some workflows but requires memory and can introduce delay or intermediate state.
10. A successful reopen shows accessible content during the observed session; caches, buffers and other mechanisms may participate. It does not test recovery after a crash or power loss.
11. Saving may create or update the only working copy; a backup provides separate recovery capability appropriate to a failure scenario.
12. An actual visible matching string is O when observed; a statement about internal working-memory activity is I unless separately measured. A model or expectation alone is not an observation.
13. The browser may use cached or otherwise available content. Display alone does not establish a fresh network transaction.
14. The roles describe relationships. Inputs, outputs, computation and retention can overlap, repeat and cross different boundaries.
15. Cancel, use a permitted ordinary alternative or document the blocker; never elevate or bypass restrictions merely to pass.

### Common misconceptions to correct

| Misconception | Correct mental model |
|---|---|
| A monitor is the entire computer. | A conventional monitor is a presentation device; a system may contain many components, and some smart displays contain their own computers. |
| Every displayed result is a saved file. | Display output can be transient. Verify retention independently when required. |
| RAM is equivalent to disk space. | Working memory and persistent storage serve distinct roles. |
| All outputs pass through a screen. | Results may be transmitted, printed, played as sound, retained or consumed by another operation. |
| Input always comes from a person. | Existing files, sensors and remote services may supply information. |
| Every device has exactly one role. | Roles depend on the task and boundary; a device can be bidirectional. |
| A diagram proves how my device is wired. | A functional diagram is a conceptual model; actual topology requires appropriate evidence. |
| A successful save proves there is a backup. | Persistence and recovery copies are separate requirements. |

For a missed question, identify the misconception, explain a different example and attempt a fresh variation. Do not simply memorize the guidance. Keep any unverified claim or unavailable observation marked as such.

## 13. Mastery verification, learning notes and next action

### 13.1 Required mastery checklist

The original lesson requires independent performance of all demonstrations. Use the overview's score convention: 0 = cannot explain or do; 1 = guided or partial performance; 2 = independent performance and explanation. Apply it at this lesson's required depth; do not claim knowledge of deferred internals. Safety and evidence integrity remain mandatory and non-compensatory.

| Required competency | Independent acceptance evidence | Current score / status |
|---|---|---|
| Three accurate flow diagrams | Calculator, photo and browser request; roles, boundaries, working state and storage necessity correctly explained | Not assessed |
| Disposable file demonstration | Fresh authorized note saved, closed, reopened and verified with matching content | Not assessed |
| Observation versus inference | Correctly separates visible/reopened evidence from conceptual internal steps and states a limitation | Not assessed |
| Multi-role device explanation | Correctly explains at least one device or object performing more than one role with concrete task context | Not assessed |
| Safety and evidence integrity | Ordinary privileges, disposable local data, no prohibited actions or fabricated evidence | Not assessed |

**Lesson gate:** all four required competency demonstrations must reach independent score 2; safety and evidence integrity must pass. An absent device or permission leaves the live file demonstration pending, even if all paper exercises are complete. No supplemental quiz score can compensate for a failed required demonstration. Remediate and repeat the affected task with fresh inputs before progressing.

### 13.2 Complete the lesson note

Record your work in the lesson 02 section of `learning-notes.md`, using the existing note template. Include the actual date and environment, the question answered, your own explanation, three key terms, the three diagrams (or sanitized locations), predictions, actual observations and evidence classes, interpretation and uncertainty, a corrected misconception or a fresh test that found none, independent variation, deferred topics and revisit owners, self-score and retest date. Consult the module root README resource register when verifying external claims and record the actual source and access details in your own notes. Do not include personal identifiers in shared evidence. The learning notes and project tree do not need additional mandatory files.

Use the following reminder for a blocker or reassessment record:

```text
Attempt date and environment:
Task and expected result:
Actual result / evidence class:
Gap or uncertainty:
Safe remediation:
Fresh independent task:
Retest date and evidence location:
Result (record only after performing):
```

### 13.3 Summary and handoff

Information enters a task as input, is acted upon through processing, leaves as output and may be retained in storage. Working memory supports ongoing operations; a saved file supports later access. The same device or file can serve different roles depending on the task boundary. Successful observation must be distinguished from conceptual explanation, and a saved result is not automatically a backup. These ideas prepare you to classify physical components, instructions and information in the next lesson and to construct evidence-backed system diagrams in the later lab and project.

After all mandatory lesson 02 requirements are satisfied, proceed to `03-hardware-software-firmware-and-data.md`. Do not begin later laboratory investigations until the theoretical prerequisites and lab entry requirements are met.
