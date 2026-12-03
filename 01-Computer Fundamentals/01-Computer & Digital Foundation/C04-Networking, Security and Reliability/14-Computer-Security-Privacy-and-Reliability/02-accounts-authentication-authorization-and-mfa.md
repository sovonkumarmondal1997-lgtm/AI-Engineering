# 02 — Accounts, Authentication, Authorization and MFA

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C04-Networking, Security and Reliability/`  
**Module:** `14-Computer-Security-Privacy-and-Reliability/`  
**File:** `02-accounts-authentication-authorization-and-mfa.md`  
**Level:** Foundational — beginner to applied foundational reasoning  
**Suggested study time:** 90–120 minutes, adjusted to understanding.

## 1. Introduction and learning objectives

Imagine that you are using an online learning platform. You sign in successfully, read your own assessment results, and then try to change another student's score. The platform refuses the last request. Nothing is necessarily broken: the platform has accepted your identity but has not granted permission to perform that operation.

A computer system must answer several different questions:

- Who or what is requesting access?
- What evidence supports the claimed identity?
- What resources and operations may that identity access?
- How does the system recognize the requester on later requests?
- What should happen if a credential is stolen, a device is lost, or the person's access is withdrawn?

This lesson explains those questions using accounts, authentication, authorization, sessions and multifactor authentication (MFA). It builds on the CIA triad and threat-modeling vocabulary from Lesson 01. It does not require building a login service, enrolling a real authenticator or changing any account settings.

By completion, you should be able to:

1. Distinguish an identity, account, identifier, credential, authenticator, role and permission.
2. Explain human and service accounts and why their authentication requirements can differ.
3. Trace a fictional login from an identity claim through verification to an authenticated session.
4. Separate authentication, authorization and access-control enforcement, including explicit deny decisions.
5. Classify authentication factors as knowledge, possession or inherence and recognize genuine MFA.
6. Compare password-only authentication, password plus authenticator OTP, and properly configured passkeys, including their limitations.
7. Explain session expiration, logout, revocation, authenticator replacement and account recovery.
8. Apply the concepts to an AI engineering scenario and justify decisions using safe, synthetic evidence.

### 1.1 Prerequisites and readiness check

| Learning reference | Knowledge to recall |
|---|---|
| [Module README](README.md) | Study order, safety contract and evidence rules |
| `08-Operating-Systems-and-Process-Management/` | Processes, operating system responsibilities and user accounts |
| `10-Filesystems-Files-and-Data-Formats/` | Files, ownership, file access and directories |
| `13-Computer-Networks-and-Internet-Fundamentals/` | Clients, servers, requests, network services and HTTPS |
| [Lesson 01](01-confidentiality-integrity-availability-and-threat-models.md) | Assets, CIA, threats, vulnerabilities, trust boundaries and controls |

Before continuing, answer these three questions in your own words:

- What is the difference between a running process and a saved file?
- Why might one user be allowed to read a file but another user be denied?
- What information travels between a client and a server when a client requests a service?

If any answer is unclear, revisit that earlier concept. You do not need Python, a cloud account, a security key, or cryptographic mathematics. Use paper or a private text editor for this lesson.

## 2. Identities, accounts and credentials

### 2.1 What is an identity?

An identity is a representation of an entity within a particular context. The entity might be a human, an application, a service or a device. A system associates relevant information with that entity so it can make decisions about it.

For example, a fictional training portal represents one student as `USER-DEMO-01`. The identifier distinguishes that record from the record for another student. It does not, by itself, prove that a person typing the identifier is the student.

A real individual can have several digital identities across separate systems. A university account, a personal email account and a workplace account need not share an identifier, credential or access rights. Conversely, not every account represents a unique human: a service account can represent a background process.

### 2.2 What is an account?

An account is a system-managed record through which an identity can interact with a system. It may associate an identifier with authenticators, status, profile attributes, roles and other security information. The exact data model depends on the system.

Consider this **fictional** account record:

| Property | Example |
|---|---|
| Account ID | `USER-DEMO-01` |
| Display label | Demo student |
| Account state | Active |
| Role | Student |
| Authentication methods registered | Password, authenticator app |
| Access | Read own grades |

This is an illustrative record, not an actual system export. No password, authenticator seed, token or personal information is included. A displayed role and account state are not proof that a real system correctly enforces its permissions.

### 2.3 Terminology map

| Term | Meaning | Fictional example |
|---|---|---|
| Entity / subject | Person, process or other actor requesting an operation | Student or training worker |
| Identity | Representation of that actor in a context | Identity associated with a learner |
| Identifier | Label used to identify a record in that context | `USER-DEMO-01` |
| Account | Managed record linking identity and account state | Active student account |
| Authenticator | Mechanism used to demonstrate control of an authentication factor | Password or security key |
| Credential | Evidence or binding material used to support an identity claim or access; usage varies by system | Password credential or registered public-key credential |
| Role | Named grouping of responsibilities or access rights | Student |
| Permission | Allowed operation on a resource under specified conditions | Read own assessment |
| Resource | Object or service being accessed | Assessment record |
| Policy | Rules used to decide whether operations are permitted | Students cannot edit grades |

A username is normally an identifier, not a secret that proves identity. The word *credential* has narrower definitions in formal identity standards than in everyday engineering conversation. Here, use it as a broad introductory term; do not assume that every credential is a secret (a registered public key, for instance, is not one).

### 2.4 Human accounts versus service accounts

| Dimension | Human account | Service or workload account |
|---|---|---|
| Represents | A person | Software acting as a workload |
| Typical interaction | Sign in, use an interface, perform tasks | Run a scheduled job, read data, invoke an API |
| Authentication examples | Password plus another factor, or passkey | Scoped token, certificate or workload identity |
| Access expectation | Rights needed for the person's role | Rights needed for the workload's function |
| Lifecycle | Join, change duties, leave | Provision, deploy, update or retire workload |

In an AI system, a scheduled training process may need to read a dataset and write a model artifact. Its identity need not be the personal account of the engineer who created the job. Giving automated jobs their own identities helps narrow access and attribute activity. Human-interactive MFA should not be assumed to be the right mechanism for an unattended service; workload authentication needs its own appropriately scoped mechanism. Do not create accounts or issue tokens for this lesson.

## 3. Authentication — establishing confidence in an identity

### 3.1 Identification is not authentication

Identification answers **which identity is being claimed?** Authentication evaluates **whether the requester can provide the evidence required to support that claim**.

Saying "I am the demo student" is a claim. Demonstrating control of an authenticator previously associated with that account supplies evidence. Authentication increases confidence according to the quality of enrollment, verification and the authentication method; it cannot guarantee that the true account owner is behind every request.

Identity proofing, when required, is the earlier process of establishing the relationship between a real-world person and a digital identity. Not every account needs the same level of real-world identity proofing. A website may have a pseudonymous account with strong authentication even though it does not know the person's legal identity.

### 3.2 How a typical password-based login works

The following is a conceptual example of a web service with a server-managed account database. It is not a universal implementation or a procedure for testing a real service.

```text
User / client                    Service / verifier
     |                                  |
     |  Identity claim + login evidence  |
     |--------------------------------->|
     |                                  | 1. Find account record
     |                                  | 2. Check account eligibility
     |                                  | 3. Verify authenticator evidence
     |                                  | 4. Apply authentication policy
     |                                  |
     |  Success (session) OR failure     |
     |<---------------------------------|
```

A user supplies an identifier and a password through the intended protected interface. The verifier finds the account and evaluates the presented password against a stored password verifier, normally using an appropriate salted password-hashing scheme. Hashing creates a derived value rather than a recoverable plaintext password. The mechanism is introduced here only to explain verification; Lesson 04 and Lesson 06 cover the relevant details.

If the system requires another authentication factor, password verification alone does not complete authentication. The system also evaluates account eligibility and the remaining required evidence. If the checks succeed, it can establish authenticated state. If they fail, it should not establish the requested authenticated session.

Failed login handling may include generic error messages and limiting repeated attempts. Generic errors help avoid disclosing which accounts exist; limiting attempts reduces online guessing, but overly aggressive lockouts can also prevent legitimate access. The appropriate balance depends on the system and its risks.

### 3.3 Authentication does not imply perfect identity knowledge

Consider a password-only login. If a different person obtains the password, the system may accept the evidence even though the actual account owner is absent. The verifier is evaluating evidence, not directly observing the person's intentions. This is why credential protection, stronger authentication and careful session management matter.

Also distinguish a correctly verified authenticator from an eligible account. A disabled account may have a password that would otherwise verify, but the service can still refuse login because the account is not permitted to authenticate.

## 4. Authorization and access control

### 4.1 What is authorization?

Authorization is the decision about whether a particular requester may perform a particular action on a particular resource. Access control is the broader set of mechanisms and rules that enforce those decisions.

Authentication and authorization are separate. Authentication can succeed while authorization fails. An anonymous requester can also be authorized for explicitly public resources without signing in; the requirement for authentication depends on the resource policy.

| Question | Authentication | Authorization |
|---|---|---|
| Main concern | Confidence in the claimed identity | Permission for an action |
| Input | Identity claim, authenticator evidence, authentication policy | Requester context, resource, action, applicable policy |
| Illustrative result | Authenticated / not authenticated | Allow / deny |
| Example | Valid student login | Student cannot edit grades |
| Typical failure | Missing or invalid login evidence | Requested operation is not allowed |

### 4.2 How access decisions work

For a protected resource, a simplified request-processing model is:

```text
Request: read assessment record
            |
            v
Identify requester from valid authentication context
            |
            v
Is authentication required and satisfied?
       |                     |
      No                    Yes
       |                     |
 Reject request             v
                    Evaluate policy for:
                    subject + action + resource + context
                           |             |
                         Allow          Deny
                           |             |
                  Perform operation     Refuse operation
```

This example assumes the resource requires authentication. Public-resource policies may follow a different branch. Real systems may distribute the verification and policy enforcement across several components; they must still enforce the relevant checks at the actual resource boundary.

A simple policy might say: a student can read a grade record only if that record belongs to the student; instructors can edit records for their assigned class; a background report service can read only an approved set of report inputs. The role is one input to the decision. Ownership, class assignment and account state can also matter.

A secure design should deny access when no applicable rule grants it. Each protected operation needs an appropriate authorization decision, not just the first page of the application. Hiding a button in the user interface is not equivalent to server-side enforcement, because the underlying operation remains a distinct request.

### 4.3 Worked access matrix

Assume all three fictional accounts below are active, properly authenticated and subject to the stated rules. Assume the instructor is assigned to both students in this example. The report worker is authorized to read only a separate aggregate report, not individual grade records.

| Requested action | Student A | Instructor | Report worker |
|---|---|---|---|
| Read student A's grade | Allow | Allow | Deny |
| Read student B's grade | Deny | Allow | Deny |
| Edit student A's grade | Deny | Allow | Deny |
| Read approved aggregate report | Deny | Deny | Allow |
| Delete all grade records | Deny | Deny | Deny |

The instructor does not automatically receive every permission. The report worker has a limited, separate responsibility. These rules are designed for this invented scenario; actual organizations choose their policies based on legitimate responsibilities.

**Reasoning example:** Student A completes MFA and requests student B's grade. MFA strengthens confidence in student A's identity. It does not change the rule that limits the student to their own grade. The correct result is still deny.

### 4.4 Connection to web and API responses

From the networking module, recall that a client receives a response after sending a request. In HTTP-based applications, two relevant status codes are:

- `401 Unauthorized`: the request lacks valid authentication credentials for the target resource. In a standard HTTP authentication challenge, the response carries the applicable challenge information.
- `403 Forbidden`: the server understood the request but refuses it. A common case is valid credentials that do not grant sufficient access. A 403 is not proof, by itself, that authentication succeeded in every implementation.

For this lesson, a missing valid session can be represented by 401, and an authenticated user denied a specific operation can be represented by 403. These are illustrative expected responses, not captured network traffic. Some services may deliberately return 404 to avoid disclosing the existence of a forbidden resource; real behavior depends on the protocol and application policy.

Do not send test requests to any live service. This comparison is a reasoning exercise.

## 5. Authentication factors and multifactor authentication

### 5.1 The three factor categories

An authentication factor is a category of evidence that can support authentication. A method or authenticator is the mechanism through which a factor is demonstrated.

| Category | Meaning | Example | Limitation |
|---|---|---|---|
| Knowledge — something you know | Secret information the claimant knows | Password or memorized PIN | Can be guessed, disclosed or phished |
| Possession — something you have | Control of an authenticator or its protected secret/key | Security key or registered OTP authenticator | Can be lost, stolen or compromised |
| Inherence — something you are | Biometric characteristic used in verification | Fingerprint or facial recognition | Matching is imperfect; biometric characteristics are not readily replaceable |

A biometric is not simply another password. In modern cryptographic authenticators, a device may verify a biometric locally before allowing the private key to be used. The remote service receives cryptographic evidence and relevant verification information, not necessarily the fingerprint or facial image. Implementations vary. A local biometric check alone is not evidence that a remote service performed MFA; the authentication design must support that conclusion.

### 5.2 Single-factor, two-factor and multifactor authentication

Single-factor authentication relies on one factor category. Two-factor authentication (2FA) uses two distinct categories. MFA uses at least two distinct categories; 2FA is a form of MFA. The count of prompts, devices or passwords is not the count of factors.

| Fictional authentication flow | Factors | Classification |
|---|---|---|
| Username and password | Knowledge | Single factor (username is an identifier) |
| Password and separately memorized PIN | Knowledge + knowledge | Single-factor category, two steps |
| Password and independent registered authenticator-app OTP | Knowledge + possession | Two-factor authentication |
| Password and code delivered to the registered mobile number through SMS | Knowledge + possession, when the phone channel independently demonstrates control | Two-factor authentication, with channel-specific weaknesses |
| Security key used without required local user verification | Possession | Single factor in this example |
| Passkey with possession of the credential and required, verified local PIN or biometric | Possession + knowledge or inherence | MFA when the applicable verification requirements are met |

The OTP digits are entered as something the user sees or temporarily knows, but the OTP method is intended to show control of the associated authenticator. That is why it can demonstrate possession. The method's security depends on how the authenticator was enrolled, how its secret is protected and how the verifier validates the evidence.

Two distinct factors should not be trivially obtainable through compromise of the same factor. Having a password and a code is not enough to conclude strong MFA without knowing how the code is obtained and verified. Similarly, two devices do not automatically mean two factor categories.

### 5.3 Why MFA matters

Suppose a fictional attacker learns a student's password. With password-only login, that disclosure may be enough to authenticate. If an additional independent factor is required, the password alone is insufficient. This is a preventive control that reduces some account-takeover risks from Lesson 01.

However, MFA does not prevent every security failure. An attacker may deceive a user, compromise a device or obtain an existing session. Poor account recovery can undermine a strong primary login method. MFA also does not correct excessive permissions or an application that fails to check them.

## 6. Comparing authentication methods and how they work

### 6.1 Password-only authentication

A user supplies a memorized secret; a verifier checks it against the associated account. The benefit is simplicity and broad compatibility. Its weakness is reliance on one factor: disclosure or successful guessing can defeat it. The following lesson sequence will cover least privilege, password managers and secret handling in more detail.

### 6.2 Password plus authenticator-app OTP

OTP means one-time password. A common authenticator app uses a time-based OTP (TOTP). During enrollment, a secret is associated with both the authenticator and the verifier. The app computes a short code using the secret and a time counter; the verifier calculates the expected value and checks an acceptable time window. The real secret must be protected, and a successfully accepted OTP must not be accepted again within its validity period by a correctly designed verifier.

```text
                 Previously established shared secret
                         /                    \
                        v                      v
              Authenticator app          Service verifier
              Current time counter       Current time counter
                        |                      |
                        v                      v
               Generate short code       Compute expected code(s)
                        |                      ^
                        v                      |
                  User enters code ------------+
                                      Compare and enforce policy
```

The diagram omits implementation details. Do not generate a real enrollment QR code or inspect an authenticator's secret. The code can be entered into a fraudulent interface, so manually entered OTPs are not intrinsically phishing-resistant. The limited lifetime of a code reduces certain risks but does not remove this problem.

**Worked timing example (illustrative only):** A common TOTP time step is 30 seconds. Assume time is counted from a fictional zero point and a fixed 30-second step. The time counter is the whole number of elapsed steps:

`counter = floor(elapsed_seconds / 30)`

| Elapsed seconds | Calculation | Time counter |
|---:|---|---:|
| 29 | floor(29 / 30) | 0 |
| 30 | floor(30 / 30) | 1 |
| 59 | floor(59 / 30) | 1 |
| 60 | floor(60 / 30) | 2 |
| 74 | floor(74 / 30) | 2 |

The counter changes at each boundary, supplying a different input to code generation; this is not a guarantee that consecutive truncated codes are always numerically different. It does not specify the actual acceptance window of any application. Network delays, clock differences and verifier policy affect acceptance. No actual OTP value is computed in this exercise, and no attempt should be made to guess one.

### 6.3 SMS and push approval

An SMS code relies on the registered phone channel. It can provide a second factor with an independent password, but can be affected by phishing, phone-number takeover and communications-network weaknesses. If stronger authentication is available, consider it according to organizational policy and recovery needs; do not disable an existing second factor to complete this lesson.

A push method sends a request to a registered authenticator application. Simple approval can lead to accidental acceptance when unexpected prompts appear. Number matching adds a confirmation step and can reduce blind approval, but does not make the method equivalent to phishing-resistant origin-bound cryptographic authentication. Never approve a login prompt you did not initiate. Use a known official channel to report unexpected prompts if appropriate.

### 6.4 Passkeys and FIDO/WebAuthn authentication

A passkey is a public-key credential used for authentication without needing to present a reusable password to the service for that sign-in. It may be stored on a device, a security key or managed by a passkey provider that supports synchronization. FIDO/WebAuthn refers to standardized mechanisms supporting this type of authentication. The cryptographic details are reserved for later study; understand the roles first.

**Conceptual registration:** A credential is created for the service. The public key is registered with the service. The private key remains under the control of the authenticator or its protected credential provider, and is not submitted to the relying service as a password. Registration itself must be appropriately authorized because it establishes a future means of accessing the account.

**Conceptual sign-in:**

```text
Service                      Client / authenticator
   |                                    |
   |  Fresh authentication challenge    |
   |----------------------------------->|
   |                                    | Check service binding
   |                                    | Obtain required user verification
   |                                    | Produce signed assertion
   |  Signed assertion                  |
   |<-----------------------------------|
   |                                    |
   | Validate challenge, signature,     |
   | service binding and required flags |
   |                                    |
   | Establish session if checks pass   |
```

A fresh challenge helps prevent reuse of an earlier assertion. The service verifies the returned evidence using the registered public key and verifies the expected service context, challenge and verification requirements. The WebAuthn mechanism binds authentication to the intended relying party and checks relevant origin information. A look-alike site cannot normally obtain a valid assertion for the legitimate relying party. This is the important distinction from manually entering a password or OTP.

A correctly configured passkey can be phishing-resistant. When required user verification establishes a second factor through an appropriate PIN or biometric in addition to the credential's possession, it can meet MFA requirements. A mere presence gesture (for example, touching a key without user verification) is not necessarily a second factor. Passwordless does not automatically mean multifactor, and synced credentials do not necessarily satisfy every organization's assurance or device requirements.

Passkeys do not prevent all account compromise. Enrollment, device security, credential-provider recovery and active-session protection still matter. Avoid enrolling, exporting or deleting real passkeys for this lesson.

### 6.5 Method comparison and engineering trade-offs

| Method | Benefit | Important limitation | Appropriate reasoning |
|---|---|---|---|
| Password only | Broad support, familiar workflow | One factor; reusable secret can be stolen | Understand legacy systems; prefer stronger protection where appropriate |
| Password + app OTP | Independent factor can reduce password-only compromise | Manually entered code can be phished; authenticator loss affects access | Useful when supported stronger options are unavailable |
| Password + SMS OTP | Widely accessible second factor | Phone-channel risks and phishing | Evaluate alternatives and policy; better than relying on a password alone in many circumstances |
| Password + push with number matching | Reduces accidental blind approvals | Social engineering and other attacks remain possible | Confirm only self-initiated requests |
| Properly configured passkey with user verification | Origin-bound cryptographic authentication and potentially MFA | Device/provider recovery, enrollment and compatibility still matter | Prefer phishing-resistant options where supported and appropriate |

Avoid treating this table as a guarantee or a universal compliance ranking. The implementation, threats, accessibility, recovery options and governing policy matter. For an unattended software workload, do not apply human login advice mechanically.

## 7. Sessions — maintaining authenticated state

### 7.1 Why sessions are needed

A web application commonly receives many requests from a user. Re-entering full login evidence for each request would be inconvenient and would repeatedly expose authentication material to handling by the service. Session management allows a system to recognize an established authenticated context over a series of interactions.

Consider this illustrative server-side session:

```text
Client                            Application
   |                                   |
   | Successful authentication         |
   |---------------------------------->| Create authenticated session
   |<----------------------------------| Return protected session identifier
   |                                   |
   | Request + session identifier      |
   |---------------------------------->| Validate session
   |                                   | Evaluate resource permission
   |<----------------------------------| Result: allow or deny
   |                                   |
   | Logout request                    |
   |---------------------------------->| End applicable session
```

The session identifier should be difficult to predict and treated as sensitive when it can be used to access an account. A browser often holds it in a cookie. The service can store the associated session state separately, including identity, time and authentication context. Other designs use different token or state arrangements. The identifier is not the password, and a cookie is a storage/transport mechanism rather than a factor category.

The application needs both a valid session and any required authorization to perform a protected operation. A stolen bearer-style session credential may be usable by whoever possesses it, even after the legitimate user completed MFA. Session protection therefore complements authentication.

### 7.2 Session lifetime, expiration and reauthentication

| Event | Meaning |
|---|---|
| Creation | Successful authentication establishes an applicable session |
| Idle timeout | Session ends after a configured period of inactivity |
| Absolute timeout | Session ends after a maximum lifetime even if active, unless policy defines a permitted renewal |
| Reauthentication | Request fresh authentication evidence when required, such as for sensitive actions or session continuation |
| Logout | End the selected session according to the system design |
| Revocation | Invalidate an applicable credential or session before it would otherwise expire |

**Worked example — fictional policy:** a session begins at 09:00, with a 15-minute idle timeout and a 60-minute absolute timeout. A qualifying request at 09:10 resets the idle timer. If no other qualifying activity occurs, idle expiration is 09:25, earlier than the absolute expiration of 10:00. A request at 09:26 must not succeed under that expired session. If activity continues regularly, the maximum lifetime still ends at 10:00 in this simplified scenario unless the system establishes a new valid session. These durations are chosen for arithmetic practice, not recommended defaults for all services.

Logout, closing a browser tab and revoking a credential are different actions. Closing a tab need not invalidate a server session. Revoking a password, token or passkey need not automatically terminate every existing session unless the system also enforces that behavior. An engineer must understand the scope and timing of invalidation instead of assuming one action affects every application and device.

### 7.3 Session-related risk reasoning

| Fictional failure | Potential CIA effect | Relevant control | Residual limitation |
|---|---|---|---|
| An unattended unlocked session | Confidentiality or integrity | Device lock, session policy, reauthentication | Application policy still matters |
| Session credential disclosed in diagnostic output | Confidentiality or integrity | Protect session credentials and exclude them from logs | Existing exposed sessions may require invalidation |
| Session expires during important work | Availability or loss of unsaved work | Appropriate lifetime and safe work-saving design | Longer lifetimes can increase exposure |

Do not inspect browser cookies, session storage, network headers or live tokens to perform this lesson. Use only the diagrams and invented timing example.

## 8. Account and authenticator lifecycle, recovery and revocation

Identity protection is not a one-time login task. Access requirements change when an employee changes responsibilities, a service is retired or an authenticator is lost. A reliable system must provide ways to manage access safely over time.

```text
Account provisioned
       |
       v
Authorized authenticator enrollment
       |
       v
Normal authentication and authorized use
       |
       +----> Access review / permitted changes ----+
       |                                             |
       +<--------------------------------------------+
       |
       +----> Loss or compromise reported
       |              |
       |              v
       |      Approved recovery / invalidation / replacement
       |              |
       |              v
       |      Verify account eligibility and safe return to use
       |
       +----> Account disabled or retired
```

The diagram is a conceptual lifecycle, not an instruction to change a real account. Actual processes differ across organizations and services.

### 8.1 Recovery versus authentication

Account recovery restores an authorized user's ability to access an account when normal authenticators are unavailable. It may use pre-established recovery authenticators, securely held recovery codes or an approved support/identity verification process, depending on the service and risk. A weak recovery path can undermine a strong primary login. A process must not assume that knowing a public identifier or being able to answer easily obtainable personal questions proves account ownership.

A backup authenticator can improve availability when the primary one is unavailable. It also creates another access path that needs protection. The system's policy must balance reliable recovery with prevention of unauthorized re-enrollment. Maintain approved backup and recovery arrangements outside this learning exercise, without exposing recovery codes.

### 8.2 Lost authenticator scenario

An employee in a fictional company loses a phone used for authentication. A safe conceptual response is:

1. Stop using the lost-device assumption as proof that the account is safe; do not approve unexpected requests.
2. Contact the appropriate support or security team using an independently known channel.
3. Follow the approved recovery and identity-verification process; do not send passwords, OTPs or recovery codes to another person.
4. The authorized owner or operator determines which authenticators, sessions and related access should be revoked, suspended or replaced.
5. When permitted, enroll a replacement through the approved process, review affected access and confirm normal use safely.

This is a paper workflow, not an instruction to simulate loss by deleting a real authenticator. Actual incidents need their own incident-response procedure. A lost device is an observation; compromise of the account is a possible consequence, not a confirmed result without evidence.

### 8.3 What revocation changes

Removing a role changes the set of permissions. Disabling an account changes its eligibility. Revoking an authenticator removes or invalidates a means of authentication. Ending a session invalidates an established authenticated context within the system's supported scope. These events should be coordinated when necessary; they are not interchangeable. In distributed systems, propagation and the handling of existing sessions must be considered. Advanced implementation belongs to later engineering modules.

## 9. Worked example — access to an AI model workspace

**Scenario:** A fictional AI team has a private workspace containing a training dataset, model artifacts and an aggregate evaluation report. A human analyst may read the report, a training service may read the dataset and write draft artifacts, and a reviewer may read the report and approve a draft. No account is given permission to delete the dataset in this scenario.

```text
Human analyst ---- authentication ----+
                                     |
Human reviewer --- authentication ----+--> Identity / session context
                                     |                |
Training worker -- workload identity +                v
                                              Authorization decision
                                                       |
                                   +-------------------+------------------+
                                   v                   v                  v
                               Dataset            Draft artifacts    Evaluation report
```

This is a logical model; it does not assert that all three actors use the same authentication technology. Assume the human accounts use correctly configured MFA, and the training worker has a valid scoped workload credential. Assume all accounts are active and the application enforces the following policy for this exercise.

| Request | Actor | Authentication context | Expected decision |
|---|---|---|---|
| Read evaluation report | Analyst | Valid | Allow |
| Read raw dataset | Analyst | Valid | Deny |
| Write draft model | Training worker | Valid | Allow |
| Approve draft model | Training worker | Valid | Deny |
| Approve draft model | Reviewer | Valid | Allow |
| Delete dataset | Reviewer | Valid | Deny |
| Read report | Analyst | Expired session | Reject until authenticated as required |

**Trace request 4:** The training worker presents valid evidence for its workload identity. The application recognizes that identity. The worker asks to approve a model. The policy gives approval to the reviewer only. The application denies the operation. This is an authorization denial, not evidence that the worker's credential is invalid.

**Trace request 7:** The analyst had a valid session earlier, but it has expired. The service cannot accept the expired session as sufficient authentication for this protected request. It may require a new login. Once authenticated, the analyst can request the report again; the permission check remains necessary.

### 9.1 Relating the example to the CIA triad

| Risk | CIA concern | Control | What still needs attention |
|---|---|---|---|
| Unauthorized person obtains analyst access | Confidentiality | Strong human authentication, session protection | Allowed report contents and recovery paths |
| Worker approves its own output without authority | Integrity | Separate approval permission enforced by service | Correct policy and enforcement |
| Lost authenticator blocks reviewer access | Availability | Authorized recovery and backup authenticators | Recovery assurance and operational continuity |

The table shows why security controls should work together. A valid login is not a substitute for resource policy, and correct resource policy is not a substitute for reliable authentication. This foundation will later apply to repositories, cloud consoles, data pipelines, AI model registries, APIs and agent tool permissions.

## 10. Guided practical activity — trace a login and access decision

**Purpose:** Practise reasoning about authentication evidence, sessions and authorization without interacting with a real service. This is a lesson-level exercise, not the module's later workstation audit or a security test.

**Tools:** Paper or an already available private text editor. No network connection, installations, administrator access, new accounts or real credentials are necessary. If saving notes, use your authorized private learning workspace. All examples below are fictional.

### 10.1 Establish an invented policy

Create two fictional accounts: `LEARNER-A` (Reader) and `LEARNER-B` (Editor). The resource is `DEMO-NOTES`. Readers may read it but cannot edit it; editors may read and edit it. Both roles are denied deletion. Authentication is required for every listed action. The fictional login policy requires password plus independent app-based OTP. Assume the account is active unless stated otherwise.

### 10.2 Predict the results

Complete the following table before reading the expected answers. The terms `verified` and `invalid` are given facts within the invented scenario, not results of executing a real login.

| Case | Requester and evidence | Action | Your authentication decision | Your access decision |
|---|---|---|---|---|
| G1 | A: password verified, OTP not provided | Read | ... | ... |
| G2 | A: both factors verified, valid session | Read | ... | ... |
| G3 | A: both factors verified, valid session | Edit | ... | ... |
| G4 | B: both factors verified, valid session | Edit | ... | ... |
| G5 | B: both factors verified, valid session | Delete | ... | ... |
| G6 | B: previously authenticated, now expired session | Read | ... | ... |
| G7 | B: account disabled; valid password and OTP presented at login | Edit | ... | ... |

Expected reasoning:

| Case | Authentication context | Access decision | Why |
|---|---|---|---|
| G1 | Incomplete | Reject | Required factor missing |
| G2 | Valid | Allow | Reader has read permission |
| G3 | Valid | Deny | Reader lacks edit permission |
| G4 | Valid | Allow | Editor has edit permission |
| G5 | Valid | Deny | No rule grants deletion |
| G6 | Expired | Reject | Protected action requires a valid session |
| G7 | Login refused | Reject | Account is ineligible despite authenticator evidence |

The expected results refer to the given fictional policy. Do not interpret them as observations of your own operating system or any application.

### 10.3 Compare authentication methods

On paper, draw three login flows for the same invented user:

- Password only.
- Password plus independent authenticator-app OTP.
- Passkey requiring local user verification as well as possession of the credential.

For each, label the factor categories, what the verifier checks, whether the method resists phishing by design, and a recovery consideration. Explain why none of the flows independently grants edit permission.

### 10.4 Record evidence honestly

In your private learning notes, use a table such as:

| Case ID | Given facts | Expected result | Your reasoned result | Evidence class | Limitation |
|---|---|---|---|---|---|
| G3 | Reader; valid session; edit requested | Deny | Fill after reasoning | Simulated / paper | No actual policy engine executed |
| G6 | Expired session; read requested | Reject | Fill after reasoning | Simulated / paper | No live session tested |

A completed paper exercise demonstrates your reasoning, not that a real application enforces its rules. Do not label hypothetical verification as actual execution. If you cannot complete an exercise independently, mark it pending and revisit the relevant explanation.

**Safety boundary:** Do not attempt real logins, intentionally enter incorrect credentials, trigger MFA prompts, read password manager vaults, collect OTPs, inspect cookies, copy authentication headers, enroll or revoke authenticators, or change permissions. Do not share screenshots, account identifiers, recovery information or raw logs. If an unexpected real prompt or suspected compromise occurs, stop and follow the authorized owner process. Clean up only the synthetic materials you created; retain sanitized notes privately if useful.

## 11. Independent practice

Complete these exercises without referring to the guided answers. Use invented identifiers only. Check your reasoning against the checkpoints afterward.

### Exercise A — classify four fictional login/access cases

1. A student submits a username, password and separately memorized PIN. Has the student demonstrated two distinct factors? Does that imply permission to change another student's grade?
2. A student signs in with password and independent OTP. The student requests their instructor's private notes, which are not allowed by policy. Classify the authentication and authorization results.
3. A reviewer uses an origin-bound passkey with required, verified local user verification. Explain why this can constitute MFA, why phishing resistance is useful, and why a valid session still needs protection.
4. A report worker has a valid scoped service credential permitting report reads. It requests model deletion. What should happen, and is an interactive human MFA prompt necessarily an appropriate remedy?

### Exercise B — design a small access matrix

Invent a document-processing workspace with a Reader, Processor and Reviewer. Define three resources: uploaded synthetic documents, draft extraction results and approved results. Define which actor may read, write or approve each resource. Assign only needed actions and deny actions not explicitly allowed. Then trace one allowed and two denied requests. For each request, assume authentication succeeds and explain the permission decision separately.

### Exercise C — session timing

A fictional session begins at 14:00, with an idle limit of 10 minutes and an absolute limit of 40 minutes. The last qualifying activity is at 14:24. Assume no later activity, renewal or revocation. Calculate both expiration times and identify the first one. Then consider a different scenario in which qualifying activity continues every five minutes: what is the absolute expiration time under the given policy?

### Exercise D — lost device and safe recovery

An invented reviewer loses a primary authenticator. Draw a conceptual recovery flow. Include reporting through a known channel, authorized verification, revocation or replacement decisions, session review and evidence limitations. Identify how an overly easy recovery process can threaten confidentiality and how an unusable recovery process can threaten availability. Do not access or change any real account.

### Independent exercise checkpoints

- **A:** Case 1 uses knowledge twice and cannot grant the grade edit. Case 2 has successful MFA but an authorization denial. Case 3 can establish possession plus knowledge or inherence when the user verification requirements are met; origin binding mitigates phishing, not every session or device risk. Case 4 is denied by scope; changing human MFA does not grant a workload permission.
- **B:** There is no unique correct matrix. Every allowed action needs a stated responsibility; an unlisted operation is denied. At least one authenticated request is denied by resource policy, and the reviewer alone has any approval right you assign to that role.
- **C:** Idle expiration = 14:24 + 10 minutes = 14:34; absolute expiration = 14:00 + 40 minutes = 14:40. With no later activity, 14:34 is first. Continuing activity does not extend the given absolute deadline beyond 14:40.
- **D:** Your flow must not rely on an easy-to-obtain identifier as proof of identity, expose recovery material, or assume all sessions are automatically invalidated by authenticator replacement. State that the scenario is simulated and that no real compromise has been confirmed.

## 12. Common misconceptions and engineering considerations

| Misconception | Correct reasoning |
|---|---|
| Knowing a username proves identity. | An identifier names a record; authentication requires appropriate evidence. |
| All accounts belong to people. | Services and workloads may have distinct identities. |
| Login success permits every action. | Protected operations require applicable authorization. |
| Hiding an edit button protects a resource. | Enforcement is required at the trusted operation boundary. |
| Two passwords are MFA. | Both are knowledge factors. |
| A one-time code is automatically phishing-resistant. | A manually entered code can be submitted to a fraudulent interface. |
| Every passkey sign-in is necessarily MFA. | Factor claims depend on the credential and verified user-verification requirements. |
| Fingerprints are ordinary passwords. | Biometrics have different matching and replacement properties and may activate a local authenticator. |
| MFA stops every account takeover. | Recovery, endpoint compromise, session exposure and authorization remain relevant. |
| Closing a browser tab necessarily logs out. | Server-side session state may remain valid. |
| Resetting a password guarantees all sessions end. | Invalidation behavior depends on the system and must be handled deliberately. |
| A 403 response proves an attack occurred. | It only describes refusal of a request; the cause and intent require further evidence. |

### 12.1 Security, usability and reliability trade-offs

Strong authentication and narrow permissions reduce some risks but can introduce operational friction. For example, a highly restrictive login policy without an accessible recovery method may block a legitimate reviewer during an urgent task. Too permissive a recovery process may admit an unauthorized requester. A sensible design addresses both risks rather than optimizing a single control in isolation.

Likewise, brief sessions limit the duration of exposure but can interrupt work; long sessions can increase the opportunity for misuse. Sensitive operations may require fresh authentication or additional authorization according to risk and policy. There is no universal session duration appropriate for every system.

### 12.2 Industry applications

| Engineering area | Application of this lesson |
|---|---|
| Software engineering | Separate sign-in and server-side resource access checks. |
| Data engineering | Use distinct workload identities and restrict dataset permissions. |
| DevOps and SRE | Protect operator accounts and manage reliable recovery without bypassing controls. |
| Cloud engineering | Separate human and workload authentication; evaluate access using the applicable policy. |
| MLOps | Limit who can read training data, publish artifacts or approve model deployments. |
| Generative AI and agentic AI | Enforce tool and data access on behalf of the appropriate identity; a model's instruction is not authority to access a resource. |

These are conceptual connections, not implementation assignments. Later modules will teach the relevant platforms and mechanisms in detail.

## 13. Knowledge assessment and mastery verification

### 13.1 Closed-notes questions

Answer first in your own words. Then compare with the explanations.

| # | Question |
|---:|---|
| 1 | What is the difference between an identity, identifier and account? |
| 2 | Why might a training process use a different account from its developer? |
| 3 | What is the difference between identification and authentication? |
| 4 | Why can an authenticated user be denied an operation? |
| 5 | Explain authentication, authorization and access-control enforcement using a file example. |
| 6 | Name the three factor categories. Is a password plus a memorized PIN MFA? |
| 7 | Why can an independent authenticator-app OTP demonstrate possession even though a user types a code? |
| 8 | Why is manual OTP entry not inherently phishing-resistant? |
| 9 | What makes a properly configured passkey resistant to phishing, and when can it meet MFA requirements? |
| 10 | Why must a session credential be protected after MFA succeeds? |
| 11 | Distinguish idle expiration, absolute expiration and session revocation. |
| 12 | Why does account recovery affect security and availability? |
| 13 | What is the difference between revoking an authenticator and removing a permission? |
| 14 | What should you do if you receive an unexpected real MFA approval prompt? |
| 15 | Does a paper-based access-matrix exercise establish that a real system correctly enforces authorization? Explain. |

### 13.2 Answer explanations

1. Identity represents an entity in a context; an identifier labels a record; an account is the managed record through which that identity interacts with a system.
2. The workload has a different responsibility and lifecycle. A separate scoped identity helps restrict and attribute automated activity without giving it the developer's personal access.
3. Identification names the claimed identity; authentication evaluates the required evidence supporting that claim.
4. The requested resource or action may not be allowed for that identity even if the identity is authenticated.
5. A user proves control of an authenticator; policy decides that the user may read but not write a file; access-control enforcement refuses a write operation.
6. Knowledge, possession and inherence. A password and separately memorized PIN are both knowledge and therefore do not establish two distinct factors.
7. The code is evidence that the requester controls the registered authenticator or its associated secret. Security depends on enrollment, independence and verification.
8. The user can be deceived into entering a still-valid code into a fraudulent interface. A short lifetime does not bind it to the legitimate service.
9. The cryptographic assertion is bound to the intended relying party, with the service validating the challenge, context and signature. Verified local user verification in addition to possession can establish the second factor, subject to implementation and assurance policy.
10. A compromised bearer-style session credential can permit access without repeating the original login; strong authentication does not replace session protection.
11. Idle expiration follows a period of inactivity; absolute expiration limits total duration under policy; revocation invalidates applicable access before normal expiration.
12. Recovery must restore legitimate access but prevent unauthorized enrollment or takeover. Poor design can undermine confidentiality, integrity or availability.
13. Authenticator revocation invalidates a means of proving identity; permission removal changes the allowed actions. Existing sessions may need separate handling.
14. Do not approve it. Stop the exercise and use a known official reporting or support channel under the applicable owner process. Do not disclose codes or credentials.
15. No. The exercise evaluates reasoning over supplied fictional rules; it does not observe real policy enforcement. Record the result as simulated.

### 13.3 Mastery checklist

Mark a checkpoint only when you can demonstrate it independently with fictional examples. This is a lesson-level self-assessment, not the final module project rubric.

- [ ] I distinguish identity claims, accounts, authenticators, roles and permissions.
- [ ] I can explain both human and workload accounts with appropriate authentication examples.
- [ ] I can trace a login, session establishment and resource authorization separately.
- [ ] I correctly classify factor categories and explain why two knowledge factors are not MFA.
- [ ] I can compare OTP and origin-bound passkey authentication, including user verification and residual risks.
- [ ] I can calculate fictional session expiration times and explain revocation and recovery.
- [ ] I can construct an access matrix and justify at least one allow and one deny decision without confusing them with authentication results.
- [ ] I can respond safely to an invented lost-authenticator or unexpected-prompt scenario and distinguish simulated from observed evidence.

If a checkpoint fails, revisit the relevant section and solve a different fictional example. Prioritize correct identity/permission distinctions, MFA reasoning, safe recovery and evidence honesty. Record unresolved questions in `learning-notes.md` as it becomes available. No real-system execution is required for this lesson's conceptual mastery. Full module practical mastery will require the later applicable laboratory and project evidence.

## 14. Summary and next lesson

Authentication evaluates evidence for a claimed identity. Authorization decides whether that requester may carry out a specific action, and access-control mechanisms enforce the decision. MFA combines distinct factor categories; two prompts alone do not establish MFA. OTP-based authentication can reduce password-only risks but is not inherently phishing-resistant. Correctly implemented origin-bound cryptographic authentication, such as passkeys, provides a different security property. Sessions, recovery, authenticator lifecycle and permission changes require their own protections.

The next lesson, [03-least-privilege-admin-root-and-access-boundaries.md](03-least-privilege-admin-root-and-access-boundaries.md), extends this mental model to ordinary and elevated operating-system privileges, resource permissions and limiting the damage an account or process can cause.

Proceed when you can explain why an authenticated requester might legitimately receive access denied, classify four fictional cases correctly, and explain why a successful MFA login does not prove every later request is authorized or safe.
