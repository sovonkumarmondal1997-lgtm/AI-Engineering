# 04 — Password Managers and Safe Credential Handling

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C04-Networking, Security and Reliability/`  
**Module:** `14-Computer-Security-Privacy-and-Reliability/`  
**Lesson:** 04 of 12 — Theoretical foundation with safe lesson-level practice

## 1. Introduction and learning objectives

Lesson 01 introduced security objectives and threat models. Lesson 02 explained how credentials help establish identity and how authentication differs from authorization. Lesson 03 showed why an authenticated identity should receive only the authority needed for its task. We now examine how a person protects the credentials that allow those identities to be used.

Imagine a developer who uses the same password for a discussion forum, a source-code repository and a cloud console. The forum suffers a data breach, and the password becomes known to an unauthorized party. Even if the repository and cloud service themselves have not been breached, the reused credential may now put both accounts at risk. The cloud account may have access to paid computing resources, and the repository may contain valuable intellectual property. An ordinary password-handling decision can therefore become a security, privacy, reliability and financial problem.

The solution is not to memorize dozens of complicated passwords or to change every password every month. It is to adopt a coherent credential lifecycle: choose strong, distinct credentials, protect their storage and use, add appropriate authentication safeguards, plan recovery, and respond safely to suspected compromise.

### 1.1 Prerequisites and readiness

| Earlier lesson | Knowledge to recall |
|---|---|
| 01 — CIA and threat models | Asset, risk, vulnerability, control, residual risk; confidentiality and availability. |
| 02 — Accounts, authentication, authorization and MFA | Credential versus identity, authentication factors, sessions, passkeys and recovery. |
| 03 — Least privilege, admin, root and access boundaries | Permissions, privileges, separation of authority and blast radius. |

Explain in your own words: (1) Why is a password not the same thing as an account? (2) Why can a person who successfully signs in still be denied access to a file? (3) Why might losing a recovery credential be an availability problem? Revisit the relevant lesson if needed.

**Tools:** paper or an existing private plain-text editor. No account creation, internet connection, password generator, vault installation, administrative access or programming is needed for the learning activities. Use only labels such as `DEMO_PASSWORD_A`, which represent fictional credentials and must never be used as real passwords. Suggested study time: 90–150 minutes, adjusted to understanding and practice.

### 1.2 Learning objectives

By completion, you should be able to:

1. Explain why long, unique passwords reduce important credential risks.
2. Distinguish password guessing, credential reuse and phishing at a defensive-awareness level.
3. Explain a password manager's purpose, generation, protected storage, unlocking and autofill.
4. Describe the role and limitations of a master password, device protection, MFA and vault recovery.
5. Distinguish encrypted, retrievable vault records from salted password verifiers.
6. Explain the current password-policy principles without treating every standard as a universal rule.
7. Design a fictional account and vault protection plan, including separately protected recovery information.
8. Explain a safe response to suspected credential compromise and the remaining risks of an unlocked device.
9. Recognize inappropriate credential sharing in engineering work, including automation and AI-assisted development.

### 1.3 Safety and privacy contract

All exercises in this lesson are fictional. Do not inspect, export, copy, photograph or disclose an actual password vault, account credential, authentication code, recovery key, browser credential store or password history. Do not test real login attempts, password strength against live services, account recovery, account lockout or another person's credentials. Do not visit suspicious links or change existing security controls, account settings or passwords merely for the exercise. Do not enter real credentials into a chat, notebook, terminal command, spreadsheet or password-testing website. If you encounter suspected real compromise, stop the learning activity and follow the authorized account owner's incident process. On a managed workstation, respect organizational policy and contact the responsible team instead of independently making changes.

## 2. Passwords, credentials and the risks they create

### 2.1 What is a password?

A password is a secret value used to establish confidence that a claimant is entitled to authenticate to an account. A password is a knowledge factor: it is something the claimant knows or can retrieve from protected storage. It does not by itself identify a person's legal identity, grant every permission, or prove that the person operating the account is its rightful owner.

The service checks a submitted password against its verification mechanism. If the check succeeds and all other required authentication checks are satisfied, the service may establish an authenticated session. Its authorization system then decides which operations that session may perform.

```text
Account identifier + password
             |
             v
     Credential verification
             |
             v
     Additional checks (if required)
             |
             v
       Authenticated session
             |
             v
       Authorization decision
             |
         Allow or deny
```

The account identifier generally identifies which account is being claimed. It is not normally an adequate secret. The password is a credential, not the identity or the permissions themselves. Some systems use other mechanisms instead of a password, such as a passkey.

| Item | Purpose | Handling rule |
|---|---|---|
| Account identifier | Locate or refer to an account | May still be personal information; disclose only as appropriate. |
| Password | Prove control of a knowledge secret | Never share or publish it. |
| One-time authentication code | Satisfy a time- or event-limited check | Treat as sensitive; do not relay to an unsolicited requester. |
| Recovery code | Regain access under defined conditions | Protect separately according to the recovery design. |
| Passkey | Cryptographic authentication credential | Protect the authenticator, associated device and recovery mechanisms. |
| API key or access token | Authenticate or convey scoped access, depending on design | Treat sensitive values as secrets; Lesson 05 covers their lifecycle. |

### 2.2 Why credentials are valuable assets

A stolen password can permit unauthorized sign-in where other controls do not stop it. Consequences depend on the account's authority and on additional checks. A read-only document account and a production administrator account have different possible impacts, even if their passwords are equally strong.

Consider confidentiality (reading private data), integrity (modifying a repository), and availability (locking out an owner). These are possible impacts, not automatic consequences of every exposure. MFA, narrowly scoped roles, session revocation and monitoring can limit risk. They do not make an exposed password harmless.

### 2.3 Distinguish common password-related threats

| Threat | Meaning at awareness level | Defensive response |
|---|---|---|
| Password guessing | Attempts to authenticate using predicted or guessed values. | Long unpredictable secrets, server-side attempt controls and MFA. |
| Credential stuffing | Reuse of account/password pairs obtained from another breach. | Unique passwords per service and additional authentication checks. |
| Password spraying | Attempts using commonly chosen passwords across accounts. | Reject common passwords; apply suitable authentication protections. |
| Phishing | Deception that persuades a user to reveal credentials or approve a fraudulent action. | Verify requests independently; prefer phishing-resistant authentication. |
| Endpoint compromise | Unauthorized software or access on the user's device. | Maintain supported software, protect the device, restrict privileges and report incidents. |
| Accidental exposure | Secrets appear in messages, screenshots, logs or files. | Data minimization, careful handling and approved secret storage. |

These categories can overlap. For example, an account password obtained by phishing might later be reused against another service. Do not attempt any attack as part of this lesson. Understanding a failure mechanism is useful for designing protections, not permission to reproduce it against real accounts.

## 3. Strong, unique passwords and modern password policies

### 3.1 What makes a password strong?

A strong password is difficult for an unauthorized party to guess under the relevant threat model. Length helps, but predictability matters as well. A long sequence built from predictable repetitions, personal details or a familiar quotation may be much easier to guess than a genuinely randomly generated value. Adding a single symbol to a familiar pattern does not necessarily remove the pattern.

A unique password means a distinct password for each independently authenticated service or account. It does not mean a minor variation on a shared base password. A manager can create a new random value for each account so that the user need not remember them all. Where a memorized credential is necessary, a sufficiently long passphrase composed of independently randomly selected words can be more practical than a short complicated string. Words must be selected unpredictably; a favorite sentence is not equivalent to a random selection.

### 3.2 Understanding password choice with a small mathematical model

A mathematical model helps explain why both length and the selection method matter. Suppose a fictional generator selects each of L characters independently and uniformly from an alphabet of A possible symbols. The number of possible strings is:

```text
N = A^L
```

For a uniformly random selection from those possibilities, the uncertainty measured in bits is:

```text
H = log2(N) = L × log2(A)
```

Here `log2` is the base-2 logarithm: it tells us how many binary choices are equivalent to the size of the set. For example, `log2(8) = 3` because `2^3 = 8`.

**Worked example 1 — the effect of length.** Use a deliberately tiny fictional alphabet of four symbols, represented by A, B, C and D. These are teaching symbols, not actual passwords.

| Length | Calculation | Possible strings |
|---:|---|---:|
| 2 | 4 × 4 = 4^2 | 16 |
| 3 | 4 × 4 × 4 = 4^3 | 64 |
| 6 | 4^6 | 4,096 |

Increasing the length from three to six multiplies the number of possibilities by `4^3 = 64`. Since `log2(4) = 2`, the six-character example contains `6 × 2 = 12` bits of uncertainty under the assumed random model. This toy space is not secure enough for a real password.

**Worked example 2 — random word choices.** Suppose a purely hypothetical word list has 1,024 entries and a generator independently chooses four words uniformly, allowing repeats. The number of ordered word sequences is `1,024^4 = (2^10)^4 = 2^40 = 1,099,511,627,776`. The model uncertainty is 40 bits. Six such choices would have 60 bits. This is a demonstration of counting, not a recommendation of a minimum passphrase length or a real password construction exercise.

**Important limitations:** these calculations describe the generator, not any arbitrary human-created password with the same visible length. A fixed or biased pattern violates the random-selection assumption. The calculations do not determine how long a real attacker would need, whether a password has been exposed, or whether a service is secure. Online attempt limits, offline verifier protection, implementation quality, phishing and device compromise change the threat model. Do not use a password strength score as proof of safety.

### 3.3 Why reuse defeats otherwise strong passwords

Suppose a fictional user has four independent accounts. In scenario A, all four use the same secret. In scenario B, every account has its own independent secret.

```text
Scenario A: reused credential

                 +--> Forum
                 |
  One password --+--> Source repository
                 |
                 +--> Cloud console
                 |
                 +--> Issue tracker

Scenario B: distinct credentials

  Password A ------> Forum
  Password B ------> Source repository
  Password C ------> Cloud console
  Password D ------> Issue tracker
```

If the forum credential is disclosed, the reused secret in scenario A is relevant to all four password checks. In scenario B, direct reuse of that single value does not satisfy the other three password checks. This does not establish that any account has actually been compromised: additional factors and service policies matter, and the accounts might share a recovery dependency. It only shows that the reuse pathway has been narrowed.

**Worked example 3 — exposure scope.** In this model, the count of accounts sharing the disclosed value changes from four to one. The reduction is `(4 − 1) / 4 × 100 = 75%`. This measures the modeled reduction in the number of accounts using the same secret. It is not a 75% reduction in actual security risk, and it is not a breach probability.

### 3.4 Current guidance versus outdated password rules

NIST SP 800-63B-4 is a digital identity guideline with defined applicability, not a universal law governing every website or device. The following describes its password verifier guidance in context. Existing applications and organizational policies may differ; do not change or bypass a required policy as part of this lesson.

| Policy area | Modern guidance in the NIST context | Engineering reason |
|---|---|---|
| Minimum length | At least 15 characters for single-factor password use; passwords used exclusively within MFA may have a minimum as low as eight. | Length makes guessing harder, while additional factors alter the authentication design. |
| Maximum accepted length | Support a maximum of at least 64 characters is recommended. | Permit long secrets and passphrases. |
| Composition | Do not force mixtures of character categories. | Mandatory patterns can encourage predictable choices. |
| Scheduled changes | Do not require changes just because a fixed interval has elapsed; require change when compromise is evidenced. | Arbitrary resets can lead to predictable variations and usability problems. |
| Compromised/common choices | Screen proposed passwords against a suitable blocklist. | Avoid easily anticipated or previously exposed values. |
| Managers and input | Allow password managers and autofill; permitting paste is recommended. | Support practical use of stronger distinct passwords. |
| Verification | Limit failed attempts and use a protected authenticated communication channel. | Reduce online guessing and protect password transmission. |

Minimum length is a service-policy floor, not an ideal password strength or a promise of safety. For accounts that require passwords, prefer a long, unique randomly generated value that the legitimate service accepts. The eight-character exception is not a recommendation to choose short passwords merely because MFA is available. The password must still be protected.

A blocklist is not a requirement to send your password to an untrusted checking site. Screening belongs within an appropriately designed trusted verification process. A password manager may also offer an approved health-check feature, but this lesson requires no live check. Do not disclose actual secrets to learn whether they are strong.

### 3.5 Exercise checkpoint

Explain why a long reused password creates a different problem from a short unique one. Which control addresses each problem? Explain why using a manager does not excuse weak recovery or unsafe device behavior.

## 4. Password managers: purpose and internal working

### 4.1 What is a password manager?

A password manager is software designed to create, organize, protect and retrieve credentials. It can reduce the cognitive burden of maintaining distinct passwords. A collection of protected records is often called a **vault**. A record may contain a service identifier, username, password, associated domain and other metadata. Some tools support notes, passkeys or additional credential types; supported features and metadata protection vary.

A manager is different from an ordinary unencrypted document. The purpose of the vault is to protect stored credential material under a defined access and cryptographic design, while still allowing authorized retrieval. The password manager itself becomes an important asset because it may contain credentials for many accounts.

### 4.2 Generation, storage, retrieval and autofill

```text
                 User approves credential creation
                             |
                             v
                     Password generator
                             |
                  New distinct random secret
                             |
                             v
               Protected vault record is stored
                             |
                Authorized unlock / retrieval
                             |
                             v
                  Verified destination context
                             |
                  Fill or enter credential
                             |
                             v
                 Service authenticates user
```

The diagram is conceptual. It does not prescribe a particular vendor's implementation or imply that every operation takes place on the same device. The manager's generator should use an appropriate secure random source. The generated value should fit the legitimate service's constraints. In actual use, the manager should associate the record with the intended service, but this lesson never generates or stores real credentials.

Autofill is a usability and safety aid: it can avoid repeated typing and may refuse to fill when the destination does not match the stored site. Matching logic and user override behavior differ. An absent autofill is a reason to stop and check the destination, not proof that a site is malicious. A successful autofill is not proof that the site, application or device is safe. A legitimate service may itself be compromised, and a user can still be misled into copying a password elsewhere.

### 4.3 How vault encryption and unlocking work conceptually

A common design uses encryption to protect vault data at rest. Some managers derive a key from a master password using a password-based key derivation function (KDF); others combine device-held keys, additional secrets, hardware-backed protection or separately wrapped data-encryption keys. The exact cryptographic design is product-specific.

A KDF transforms input secret material and other parameters into key material. A password-based KDF is designed to make password guessing more resource-intensive. A salt is a nonsecret value used in the derivation to differentiate otherwise identical inputs. Encryption uses a key to transform readable data into protected ciphertext. A correctly implemented authenticated encryption mechanism can also detect unauthorized changes to the encrypted message under its trust assumptions. Lesson 06 studies hashing, encryption and signatures in more depth; do not implement any cryptographic algorithm here.

```text
Illustrative vault design, not a vendor specification

  Master password + salt + cost parameters
                      |
              Password-based KDF
                      |
              Derived key material
                      |
           Unlock / unwrap vault key
                      |
   Encrypted vault ---+---> Authorized decryption
                                 |
                          Selected readable record
                                 |
                         Intended login destination
```

When locked, a well-designed vault limits access to protected credential records. When unlocked, software must be able to retrieve or use the relevant credentials. Therefore, an unlocked session on a compromised endpoint can expose some or all of the credentials available to that session. Encryption at rest does not automatically protect against misuse after authorized decryption.

A master password is not necessarily identical to a password manager's online service login credential. Some products use the same input for related operations, while others separate account authentication, device unlock and vault decryption. Do not assume that an online password reset can decrypt an old vault, or that an account's MFA check protects every offline copy of encrypted vault data.

### 4.4 Comparing storage models

| Model | Typical benefit | Important consideration |
|---|---|---|
| Browser-integrated manager | Convenient association with websites and browser usage. | Account and device security, sync configuration, browser profile isolation and export controls matter. |
| Standalone device-local manager | May keep the vault under local control without mandatory cloud synchronization. | Device loss, backup and transfer arrangements need planning. |
| Synchronizing manager | Authorized access across supported devices. | Remote account protection, encryption design, device enrollment, metadata and recovery policies matter. |
| Organization-managed manager | Approved sharing, access policies and team lifecycle management. | Administrator authority, audit, offboarding and recovery arrangements must be understood. |

These models are not mutually exclusive, and no product category guarantees a particular implementation or security outcome. A browser manager may synchronize data; an organization-managed manager may use cloud storage. Assess the actual design and owner policy, not just the label. No purchase or installation is required for this lesson.

### 4.5 Selecting a manager: a conceptual checklist

Consider whether a prospective design supports maintained software, a trustworthy distribution channel, clear encryption and recovery documentation, appropriate MFA, secure device enrollment, locking behavior, destination-aware autofill, export controls, backup or migration, and approved sharing. Consider what happens if the provider ceases operating or a device fails. Determine which data fields are protected, who may access recovered data and what evidence supports the claimed protection. An independently assessed design may provide useful evidence; a marketing label alone does not establish effectiveness.

For a work account, use the organization's approved credential management process. Avoid placing corporate credentials into an unapproved personal vault. Team sharing is not equivalent to distributing a person's password to everyone: appropriate individual identities, narrowly scoped access and auditable management are preferable.

## 5. Protecting the vault: master credential, MFA and devices

### 5.1 Master credential and concentration of risk

A vault helps replace many reused passwords with distinct ones, but it concentrates access to credential material. If the manager uses a master password, choose a strong, unique one that is not used for a different account. If it relies on device-based access or another mechanism, protect that mechanism according to its design. Do not keep the only way to unlock the vault exclusively inside the same locked vault.

Protecting the master credential is a confidentiality concern; maintaining an authorized recovery option is an availability concern. A good design addresses both instead of treating one as more important in every situation. An overly permissive recovery channel can weaken confidentiality. No recovery plan at all can produce a permanent lockout.

### 5.2 MFA and passkeys

Lesson 02 distinguished knowledge, possession and inherence factors. Where a manager and its account support suitable MFA, use it as an additional safeguard according to policy. Prefer phishing-resistant authentication, such as appropriately implemented passkeys or security keys, when supported. A passkey uses cryptographic authentication bound to the intended relying party. It does not require submitting a reusable site password in the normal passkey sign-in flow.

Do not confuse a passkey with a strong password saved by a manager. A manager may support both. If an account still permits password-based sign-in after adding a passkey, the password and its fallback authentication path still need protection. Recovery paths, device enrollment and existing sessions also matter.

| Situation | What MFA can help address | What remains to consider |
|---|---|---|
| Password exposed but the required independent factor remains protected | Unauthorized sign-in using only the password. | Phishing, recovery abuse, existing sessions and implementation flaws. |
| Remote vault-account sign-in | Unauthorized access to the online account. | Whether offline vault data can be accessed separately and how keys are protected. |
| Vault already unlocked on a compromised device | A new authentication step may protect some operations. | Credentials available to the unlocked process, session theft and local misuse. |
| Password and TOTP seed held in one vault | MFA may still block someone who only steals a site password. | A shared vault failure may expose both values; assess separation needs for sensitive accounts. |

Using separate authenticators can improve independence under certain threat models but may increase recovery complexity. The appropriate choice depends on account sensitivity, manager architecture, supported methods and organizational policy. Do not enroll or remove any real factor as part of the lesson.

### 5.3 Device and session protection

The manager cannot fully compensate for an untrusted endpoint. Use supported software, appropriate device lock and access controls, and avoid opening the vault on shared or untrusted computers. Lock the vault or end the session when it is no longer needed, following product behavior and local policy. Avoid storing export files or plaintext copies in shared or automatically synchronized folders.

A biometric or device PIN may unlock a locally protected key or satisfy part of a device-based authentication process. Do not assume the biometric sample is itself the encryption key. Do not assume all biometric unlock methods implement the same cryptographic protection. A locked device, a locked vault and a signed-out remote account are distinct states.

### 5.4 Defense in depth

```text
                 Legitimate account access
                            |
                 Distinct account credential
                            |
                Additional authentication checks
                            |
                  Session and access policies
                            |
                     Protected resources

Supporting layers: device security, vault protection,
trusted software, recovery safeguards and safe handling.
```

Each layer addresses different failure modes. Unique passwords reduce cross-service reuse. A vault helps manage them. MFA reduces some unauthorized sign-ins. Least privilege limits potential impact. Session controls can reduce continued access. Recovery restores legitimate access. None of these is a substitute for all the others.

## 6. Password verifier storage versus a password vault

### 6.1 Two different engineering requirements

A user needs to retrieve a password to authenticate to services that require it. A normal password-verifying service needs to check whether a submitted password matches the enrolled secret. It generally does not need to retrieve the original password from its database.

These requirements motivate different mechanisms. A vault needs protected recoverability; a verifier should use a suitable salted password hashing scheme designed to resist offline guessing. Password hashing is not encryption: it is intended to support verification without a normal decryption operation. This does not make a weak password safe if the stored verifier data are stolen.

| Feature | User password vault | Service password verifier |
|---|---|---|
| Primary goal | Allow authorized credential retrieval or use. | Check whether a supplied password is correct. |
| Common protected representation | Encrypted credential record. | Salted, costed password hash with parameters. |
| Can recover original password by design? | Yes, for a password record through authorized use. | Not through a normal decryption operation. |
| Main compromise concern | Vault unlocking, endpoint misuse, unauthorized recovery or exposed export. | Offline guesses against stolen verifier records, service compromise or unsafe collection. |
| Recovery when credential is lost | Depends on vault keys and recovery features. | Typically reset the password after appropriate recovery checks, not reveal the old one. |

### 6.2 How a password verifier works

During enrollment, a properly designed service processes the user's password through an established password hashing scheme with a salt and a cost configuration. It stores the resulting verifier value and the information needed to reproduce the calculation during authentication, such as algorithm identifier, salt and parameters. During later login, it processes the submitted password with those stored parameters and checks the result using a suitable library verification operation. Other authentication and authorization checks remain necessary.

```text
Enrollment                              Later verification
----------                              ------------------
Password + salt + cost                  Submitted password
          |                                      |
          v                             Stored salt + cost
Password hashing scheme                          |
          |                                      v
          v                             Password hashing scheme
Stored verifier + parameters                     |
          |                                      v
          +----------------------------> Library verifies match
                                                 |
                                     Continue or reject login
```

This is an abstraction, not implementation code. Modern password hashing uses deliberately expensive computation and, in some schemes, significant memory. A salt differentiates otherwise identical password inputs; salts do not need to remain secret, and they are normally stored with the verifier. Different salts make precomputed comparisons less reusable across many records, but do not stop an attacker from trying a guess against a particular stolen record. A cost parameter controls the work required by the scheme. A service must balance protective work against legitimate authentication performance and resource exhaustion risks.

Examples of established password hashing schemes include Argon2id, scrypt, and PBKDF2; bcrypt is encountered in existing systems and has implementation constraints. Selection depends on approved standards, software libraries, compatibility and threat model. Do not implement or tune these schemes in this foundational lesson. Plain fast SHA-256 by itself is not an appropriate password storage scheme: it was designed for general hashing, not to impose a deliberately expensive password verification cost.

### 6.3 Why salts are not passwords

Consider two fictional verifier records, not real hashes:

| Account | Password label (only in our fictional model) | Salt label | Stored verifier label |
|---|---|---|---|
| A | DEMO_SHARED | SALT_A | HASH_RESULT_A |
| B | DEMO_SHARED | SALT_B | HASH_RESULT_B |

The table uses labels, not computed values. When salts differ, a suitable password hashing scheme is expected to produce different results even for the same password, except for the theoretical possibility of a collision. The service should not store the plaintext password label in the actual verifier database. The salt can be public; the password cannot. A salt is not a second authentication factor and cannot replace a unique password.

### 6.4 Storage, transmission and use are separate boundaries

A properly protected verifier database does not make insecure transmission safe. Use authenticated protected communication channels for password submission; a secure connection protects data in transit to the authenticated endpoint, but the endpoint itself must be trustworthy. Likewise, vault encryption at rest does not protect a password pasted into an unrelated chat or captured by malware on the endpoint. The service should not log passwords or return them in diagnostic responses.

**Engineering checkpoint:** Explain why a legitimate forgotten-password workflow normally replaces a password rather than emailing back its original value. Explain why this differs from unlocking a password vault. Do not trigger an actual recovery workflow for this exercise.

## 7. Safe credential handling throughout the lifecycle

### 7.1 Lifecycle and handling rules

```text
Create / enroll -> Protect storage -> Authenticate / use
       ^                                  |
       |                                  v
Replace when needed <- Report / revoke / recover
```

Every transition creates a potential exposure boundary. Store credentials only in an appropriate approved system. Use the intended authentication interface. Verify the destination through a known legitimate route rather than trusting an unsolicited link. Never send an actual password or recovery code to someone who claims to be a support agent. A support workflow may request authentication through a legitimate service interface; that differs from a person asking you to reveal the secret to them.

| Location or activity | Safe handling principle |
|---|---|
| Email or chat | Do not transmit passwords, OTPs or recovery codes as ordinary messages. |
| Screenshots and screen sharing | Avoid showing password fields, vaults, secret-bearing pages or recovery material. |
| Clipboard | Prefer trusted autofill where appropriate; avoid copying secrets into unrelated apps or clipboard-history tools. |
| Notes and spreadsheets | Use fictional labels for learning; do not create an unprotected credential inventory. |
| Source code or notebooks | Never hard-code personal credentials or share them with collaborators; Lesson 05 covers machine secrets. |
| Terminal and diagnostic logs | Do not place sensitive values in commands or share raw outputs that may contain them. |
| AI tools and assistants | Never provide real passwords or recovery information in prompts, files or debugging sessions. |
| Vault exports | Do not export for this lesson; real migration requires an approved protected workflow and awareness of plaintext copies. |

A masked password field or a hidden dot on the display is not proof that the secret is encrypted or absent from underlying data. Similarly, clearing one visible clipboard entry does not prove that every clipboard history, synchronized device or application copy has disappeared. Avoid unnecessary copying in the first place.

### 7.2 Phishing awareness and destination verification

A fictional message says: “Your developer account will expire immediately unless you provide your password and a recovery code.” It claims to be from IT. The request creates urgency, asks for secrets and tries to move the user outside normal authentication channels.

The appropriate response is not to test the supplied link or share a partial secret. Stop, use an independently known service address or approved support contact, and report the suspicious request if appropriate. A password manager may help recognize a mismatched destination, but it cannot determine the legitimacy of every request. An unexpected MFA prompt should not be approved just to make it disappear. Lesson 09 develops threat awareness further; no suspicious content is opened here.

### 7.3 Personal credentials versus team automation

A teammate may need access to a repository or a cloud deployment. Sharing a personal password with the teammate makes accountability and revocation difficult, and can give authority beyond the actual task. Prefer authorized individual accounts and role assignments. For automated systems, use appropriate scoped non-human credentials or workload identities under an approved lifecycle, rather than borrowing a person's password. Lesson 05 addresses secrets, API keys and environment variables. Do not create real keys or configure services in this lesson.

## 8. Recovery, compromise response and engineering trade-offs

### 8.1 Why recovery is part of security

Consider a vault that holds the passwords for a person's email, repository and cloud accounts. If the user loses the only decryption credential, the vault's confidentiality design may prevent even the legitimate user from accessing those records. A recovery mechanism can improve availability, but it creates additional paths that need protection.

Distinguish account recovery (regaining access to a service identity), authenticator recovery or replacement (re-establishing authentication capability), and vault data recovery (regaining the ability to decrypt protected records). The three may be linked in a particular implementation, but they are not identical. An account reset does not necessarily recover encrypted vault contents.

| Recovery option, where supported | Benefit | Limitation or risk |
|---|---|---|
| Protected recovery code or recovery key | May provide a predefined path when normal factors are unavailable. | Anyone who gains the relevant secret may misuse that path; protect it. |
| Additional trusted authenticator/device | May preserve access after one device is lost. | Additional device lifecycle and access protections are required. |
| Authorized organization-managed recovery | Supports approved continuity and offboarding. | Administrator authority and approval processes must be properly bounded. |
| Recovery email or phone | May allow a service's recovery procedure. | Compromise or loss of the recovery channel can affect dependent accounts. |
| Protected vault backup, if supported | May preserve encrypted records if the primary device is lost. | Backup access, keys, compatibility and actual restoration all matter. |

Designs vary; do not assume all tools provide these options or that combining every option improves security. Store recovery information privately and protect it independently from the failure it is meant to address. For example, a recovery code stored only inside the locked vault it is needed to recover is a circular dependency. A code kept only on the same device that may be lost does not address loss of that device. The separate location must itself be protected and authorized, not publicly accessible.

### 8.2 Recovery dependency diagram

```text
      Fictional repository account
                   |
          Recovery relies on
                   v
          Fictional email account
                   |
          Recovery relies on
                   v
          Protected recovery method

      Vault unlock must also have its own
      protected, documented recovery path,
      where the selected design supports one.
```

A central email account or identity provider may be able to recover multiple services. Protect it accordingly. This diagram is not a universal dependency graph; real account recovery policies differ. Before choosing a real setup, understand which systems can reset which credentials, who has recovery authority and how lost factors are replaced. In this lesson, make the diagram entirely fictional.

### 8.3 What to do if a real password may have been exposed

The following is general defensive guidance for the authorized account owner, not an exercise to perform on live accounts. In an organization, report promptly through the approved incident channel and follow its instructions; avoid actions that destroy evidence or interfere with containment. If the device itself may be compromised, avoid entering fresh secrets on it and use an appropriate trusted device or authorized support process.

1. Stop the unsafe disclosure or interaction. Do not repost the credential or follow suspicious links.
2. Verify the alert or incident through a trusted route; distinguish suspected exposure from confirmed unauthorized access.
3. Follow the service's official account-security procedure and owner policy to replace a compromised password with a new unique one. Where a password was reused, address affected accounts through their authorized procedures, prioritizing critical recovery and identity accounts as appropriate.
4. Review active sessions, trusted devices, authentication factors and recovery settings through authorized channels. A password change may not automatically revoke existing sessions or other credentials; use the service's supported options where applicable.
5. If a vault or endpoint may be compromised, determine the likely scope with the responsible owner. Additional account recovery, credential replacement and device remediation may be necessary; do not assume replacing the master password alone resolves the exposure.
6. Retain only appropriate sanitized incident notes; do not include the original credential. Document uncertainties and escalate unresolved issues.

Do not change passwords merely because this lesson discusses compromise. The distinction between scheduled rotation of human passwords and responding to evidence of compromise is important. Machine credentials can have different expiry and rotation policies; the next lesson addresses that separate topic.

### 8.4 Trade-offs

A synchronized manager can improve availability and convenience across devices, but introduces account, enrollment and synchronization considerations. A local-only vault can reduce some remote access paths but requires careful backup and recovery. Stronger factor separation may reduce shared-failure exposure while making recovery more demanding. Strict attempt limits may reduce online guessing but can affect legitimate availability if poorly designed. An automatically locking vault limits some unattended-access risks but may create usability friction. These trade-offs are design questions, not arguments to weaken protections or bypass policy.

## 9. Worked example — fictional AI engineer credential protection plan

### 9.1 Scenario and scope

A fictional junior AI engineer needs access to four accounts for a learning project: an email identity, a repository, a cloud console and an issue tracker. None of these accounts exists in this exercise. Every label represents a fictional credential; there are no real domains, API calls or passwords. The engineer needs repository editing but only read access to cloud billing reports, not administrator privileges. The team uses an approved vault model with protected storage, domain-aware autofill, MFA for remote account sign-in and a documented recovery option.

### 9.2 Account policy and mock vault

| Fictional account | Necessary capability | Password label | Extra authentication | Recovery dependency |
|---|---|---|---|---|
| EMAIL-DEMO | Receive project notifications and approved recovery messages | DEMO_EMAIL_ONLY | Phishing-resistant method where supported | Independent protected recovery method |
| REPO-DEMO | Edit approved repository | DEMO_REPO_ONLY | MFA | EMAIL-DEMO in this model |
| CLOUD-DEMO | Read approved billing reports | DEMO_CLOUD_ONLY | MFA | Approved owner process |
| TRACKER-DEMO | View and update own issues | DEMO_TRACKER_ONLY | MFA where supported | EMAIL-DEMO in this model |

The labels are symbolic identifiers for distinct values, not passwords to use. The table intentionally does not record master credentials or recovery values. For learning evidence, it is enough to show that each password label is different and that a recovery path has been designed.

```text
Mock protected vault (logical view)
+-------------------------------------------+
| EMAIL-DEMO    -> encrypted credential     |
| REPO-DEMO     -> encrypted credential     |
| CLOUD-DEMO    -> encrypted credential     |
| TRACKER-DEMO  -> encrypted credential     |
+-------------------------------------------+
       ^                           |
       |                      authorized use
  Protected unlock                 v
  and recovery design       intended service
```

### 9.3 Threat-to-control reasoning

| Fictional failure | CIA impact | Proposed control | Residual risk |
|---|---|---|---|
| Repository password disclosed | C/I, possibly A | Unique value, MFA, owner-approved replacement and session review | Existing sessions or recovery abuse may remain. |
| Lost vault device | A, possibly C | Device protection and separately protected recovery | Recovery option might be unavailable or exposed. |
| Fake support message | C, possibly I/A | Independent verification and refusal to disclose secrets | User may still be deceived through another channel. |
| Unlocked endpoint compromised | C/I/A | Device protection, bounded permissions, incident response | Vault records or sessions may still be accessible. |
| Credential copied into project notebook | C/I/A | Prohibit plaintext credentials in shared artifacts | Copies or history may persist after visible deletion. |

CIA categories describe plausible consequences in this fictional scenario, not observed incidents. The correct response depends on the scope, privileges and evidence. A read-only cloud role limits the permitted operations but can still expose sensitive billing information if misused.

### 9.4 Compare two fictional service password policies

| Policy element | Policy A | Policy B |
|---|---|---|
| Password-only minimum | 8 characters | 15 characters |
| Maximum supported | 16 characters | At least 64 characters |
| Composition | Mandatory mixed categories | No forced character categories |
| Routine change | Every 30 days | Change on compromise evidence |
| Managers and paste | Blocked | Supported |
| Common/compromised password screening | Not specified | Included |
| Failed attempt controls | Not specified | Included |

For a password-only verifier following the NIST guidance described earlier, Policy B aligns more closely. Policy A's routine resets and short maximum can encourage problematic patterns. Neither table establishes that a real implementation is secure; the policy may be poorly enforced and other authentication and recovery requirements must still be evaluated. Missing information means unknown, not necessarily absent.

## 10. Guided practical activity — design a fictional vault and recovery plan

**Purpose:** demonstrate the difference between password strength, uniqueness, safe storage, additional factors and recoverability. This is a lesson-level activity, not the later guided workstation audit or project.

**Tools and scope:** paper or an existing private text editor; only new fictional notes in an authorized workspace. No vault software, actual credentials, internet access or account changes. If paper is the only available tool, all learning objectives for this activity can still be met. All account and vault states below are hypothetical.

### 10.1 Procedure

1. Draw four imaginary accounts named SERVICE-A to SERVICE-D. Assign a legitimate capability to each, such as reader or editor, using Lesson 03 principles.
2. Draw a reuse scenario in which all four share the label DEMO_SHARED. Draw a distinct scenario with labels DEMO_A, DEMO_B, DEMO_C and DEMO_D. State why neither set of labels is a real password.
3. Assume the SERVICE-A password value is exposed. Count accounts sharing it in both scenarios. Explain why this count is not a count of successful compromises.
4. Design a mock vault inventory with account labels, symbolic credential labels, required authentication methods and access scope. Represent the protected master credential with the label MASTER-PROTECTED; do not specify a value.
5. Draw the vault unlock and authorized retrieval path. Add a separately protected recovery path. Mark whether the recovery method is a design assumption and identify a circular dependency to avoid.
6. Compare Policy A and Policy B from Section 9.4 without consulting the worked explanation. Write two strengths of Policy B and one unanswered implementation question.
7. Respond to three fictional events: a stolen account password, an unexpected MFA approval prompt, and a lost vault device. For each, distinguish prevention, authorized response, recovery and residual risk.
8. Draw the verifier workflow separately from the vault workflow. Explain why one needs recoverable encryption and the other normally needs salted password verification.
9. Review your notes. Remove any accidentally included real account details or sensitive identifiers before retaining or sharing the exercise. If you accidentally entered a real credential, stop, do not share it, and follow authorized incident guidance.

### 10.2 Expected results and evidence

| Check | Expected result | Your result |
|---|---|---|
| Distinct credential assignment | Four distinct symbolic labels. | Fill after completing. |
| Exposure scope calculation | Four versus one; 75% reduction in modeled shared-secret count. | Fill after completing. |
| Recovery independence | No recovery value stored solely behind the lock it must recover. | Fill after completing. |
| MFA reasoning | Exposure of a password is not proof of access; additional factors and sessions matter. | Fill after completing. |
| Storage distinction | Vault retrieval versus salted verification correctly explained. | Fill after completing. |
| Safe notes | Only fictional labels and sanitized reasoning retained. | Fill after completing. |

Record evidence as a completed paper/synthetic design exercise, not a verified live vault configuration. The table contains expected results, not observations from your device. No real password quality, MFA effectiveness, vault encryption or account recovery has been tested. If you did not complete a step, mark it pending.

## 11. Independent practice

Attempt these tasks without copying the guided answers. Use labels only, not real credential examples.

**Exercise 1 — reuse and risk.** A fictional team member has six accounts, three sharing one password, and three using separate values. Assume only the shared value is exposed. Draw the reuse group, calculate the number of accounts directly affected by that reuse relationship, then redesign the inventory with six distinct values. Explain how MFA and shared recovery services change the interpretation of this model.

**Exercise 2 — vault threat model.** Draw an imaginary synchronized vault, two trusted devices, a remote vault-account authentication boundary, and a protected recovery mechanism. Identify at least four failures: password exposure, endpoint compromise, loss of a device and unsafe vault export. For each, provide a control, expected evidence and residual risk. State which facts would depend on the actual manager architecture.

**Exercise 3 — policy critique.** Compare two fictional services. Service X forces a password change every 45 days, refuses paste, and requires a short character-pattern password. Service Y supports long passwords, a suitable compromised-password screen, autofill and attempt throttling, with replacement on evidence of compromise. Describe which policy better aligns with the principles in Section 3.4 and what neither policy proves about implementation. Do not attempt to test either service.

**Exercise 4 — credential handling and recovery.** A teammate requests another person's repository password to run automation. An unsolicited message requests a vault recovery code. A fictional learner has stored the only vault recovery code inside the same vault. Explain the issue in each case and propose an authorized, safer design. Include an explanation of when to report a suspected incident.

### 11.1 Independent self-check (after attempting)

For Exercise 1, three accounts share the exposed value initially and one after the redesign; the modeled reduction is `(3 − 1) / 3 × 100 ≈ 66.67%`, not a breach-probability estimate. For Exercise 2, the remote account, offline encrypted data, local endpoint and recovery paths are distinct boundaries; no single authentication check establishes all four protections. For Exercise 3, Service Y better reflects the cited principles as described in the lesson, but policy text alone does not verify the actual code or service controls. For Exercise 4, use approved individual or workload identities rather than shared personal passwords; do not respond with the recovery code; remove the fictional circular dependency through a separately protected recovery design. No live account changes are needed to demonstrate these conclusions.

## 12. Misconceptions, engineering applications and mastery verification

### 12.1 Common misconceptions

| Misconception | Correct understanding |
|---|---|
| A strong password can be reused everywhere. | Reuse creates a cross-account exposure path regardless of original strength. |
| More mandatory symbols always make a better password. | Length and unpredictability matter; forced patterns do not guarantee strength. |
| Every human password must be changed monthly. | Current NIST guidance does not prescribe routine resets absent compromise evidence in its stated context. |
| A vault means the device no longer needs protection. | Unlocked credentials and sessions can be misused on an unsafe endpoint. |
| MFA makes password disclosure safe. | MFA addresses some sign-in risks; disclosure still requires appropriate response. |
| Resetting a vault-account password always restores its encrypted contents. | Data recovery depends on encryption keys and the manager's design. |
| A password hash is just encrypted text. | Password hashing supports verification without normal decryption. |
| A salt must be hidden like a password. | Salts are normally stored alongside the verifier and are not credentials. |
| Autofill proves a website is safe. | Destination matching is helpful but not comprehensive assurance. |
| A passkey removes all other account risks. | Recovery, fallback passwords, devices, sessions and permissions remain relevant. |

### 12.2 Engineering applications

| Discipline | Application of this lesson |
|---|---|
| Software engineering | Protect repository and development accounts; use suitable verifier libraries when designing authentication later. |
| Data engineering | Separate operator identities and protect access to datasets and administration interfaces. |
| DevOps and SRE | Protect deployment and monitoring accounts; maintain authorized recovery and incident processes. |
| Cloud and AI infrastructure | Protect console access, especially identities that can alter resources or incur charges. |
| ML and MLOps | Limit model-registry and training-platform access; prevent credential exposure in experiments and shared notebooks. |
| AI solution engineering | Avoid accepting customer passwords in chat, support workflows or diagnostic prompts; design bounded access and recovery. |
| Agentic AI engineering | Do not pass personal passwords to agents; later study appropriately scoped workload identities, tool permissions and secret mediation. |

These are downstream applications of the foundational principles, not additional implementation assignments. Enterprise identity federation, privileged access management architecture, cryptographic implementation, security operations and production secret stores belong to later studies.

### 12.3 Knowledge assessment

Answer without notes before reading the key.

1. What distinguishes a password, account identifier and authorization permission?
2. Why can password reuse create cross-service risk even if the password was originally generated randomly?
3. Why is visible length alone insufficient to estimate the uncertainty of a password?
4. A fictional uniform generator has eight choices per position and four positions. How many strings are possible, and how many bits of uncertainty does this model have?
5. In a group of five independent accounts using one password, what does redesigning for unique passwords accomplish when one value is exposed? Does it prove zero compromise elsewhere?
6. What does current NIST SP 800-63B-4 say about forced character mixtures and periodic password changes for its applicable password verifiers?
7. Why support password managers and autofill? Why is autofill not proof of website safety?
8. What is the role of a master credential in a common vault design, and why can vault recovery differ from account reset?
9. Distinguish protected vault retrieval and salted password verification. Why is plain fast SHA-256 insufficient for normal password storage?
10. Why does a salt not act as a second authentication factor?
11. Why might vault-account MFA not prevent all offline vault or unlocked-device exposure?
12. Why should a recovery code not be stored exclusively inside the locked vault it is meant to recover?
13. What should an engineer do when receiving an unsolicited request for a real password or unexpected MFA approval?
14. Why should a real password not be pasted into an AI chat, a project notebook or a diagnostic log? What should an authorized owner consider after suspected exposure?
15. What has been demonstrated by completing the fictional vault design? What has not been verified?

### 12.4 Answer explanations

1. An identifier locates an account, a password is a knowledge secret used in authentication, and a permission defines an allowed operation. Authentication does not grant unlimited authority.
2. Exposure at one service can make the same secret useful at other services. Randomness before exposure does not prevent reuse of a known value.
3. The selection distribution matters. Predictable repetition and familiar patterns may offer less uncertainty than a truly random string of the same length.
4. `8^4 = 4,096` strings; `4 × log2(8) = 4 × 3 = 12` bits, under the stated assumptions.
5. It removes the direct reuse pathway for that value to the other four passwords; shared recovery, endpoints, factors or unrelated vulnerabilities can still cause compromise. No real breach outcome follows from the model.
6. NIST does not require character-type mixtures and prohibits mandatory routine changes in its applicable verifier requirements; it requires replacement when evidence shows compromise. Applicable policies and context must still be respected.
7. Managers reduce the burden of maintaining distinct strong credentials; destination-aware filling can reduce some accidental disclosures. Matching behavior varies and does not prove the destination or device is trustworthy.
8. In many designs a master credential helps unlock or derive protected key material; account reset may restore login access without restoring the keys needed to decrypt existing data.
9. A vault needs authorized retrieval, commonly with protected encryption. A verifier normally stores a salted, costly password hash and parameters to check guesses, not recover the original value. A fast general-purpose hash alone lacks suitable password-specific cost.
10. A salt is nonsecret derivation data, not an independent authenticator controlled by a claimant. It helps distinguish verifier computations but does not establish identity.
11. Remote sign-in checks, offline encrypted data and local unlocked records are separate boundaries. Actual protections depend on key design and device state.
12. That makes recovery depend on already having the access that was lost. A separately protected method must address the intended failure without becoming an easy bypass.
13. Do not provide the secret or approve the unexpected prompt. Verify independently through an authorized channel and report the suspicious request as appropriate.
14. Those destinations can retain or redistribute secrets. Stop disclosure, report suspected exposure as appropriate, follow authorized replacement/revocation and session review procedures, and account for reuse and possible device compromise. Do not repost the credential.
15. The exercise shows conceptual design and reasoning using fictional data. It does not verify a real vault's implementation, password entropy, MFA, recovery effectiveness, or the security of a workstation.

### 12.5 Mastery checkpoints

- [ ] I can explain strength, unpredictability and uniqueness as different properties.
- [ ] I can calculate the small search-space examples and explain their assumptions without claiming real attack times.
- [ ] I can explain password manager generation, protected storage, unlock and autofill.
- [ ] I can distinguish the master credential, vault-account MFA, device unlock, recovery path and passkey authentication.
- [ ] I can compare two fictional policies and explain modern length, screening and change-on-compromise principles.
- [ ] I can draw and explain encrypted vault retrieval and salted password verification separately.
- [ ] I can design a fictional independent recovery path and describe an authorized response to suspected compromise.
- [ ] I can retain sanitized learning evidence, refuse unsafe credential sharing and distinguish simulated designs from observed results.

Suggested lesson-level target: answer at least 13 of the 15 questions accurately and correctly answer questions 2, 6, 9, 11, 12, 13, 14 and 15. Complete the guided exercise and all four independent activities. This is a proposed self-study checkpoint, not the module's final project rubric. If a critical answer is incorrect, revisit the relevant section and use a different fictional example before reassessment.

### 12.6 Learning notes

In `learning-notes.md`, record your fictional reuse diagram, policy comparison, mock vault/recovery design, one misconception corrected, one trade-off and one residual risk. Include your expected versus completed paper results and any unresolved questions. Never retain a real credential, recovery value, vault export, identifying account information or raw screenshot in your learning notes.

## 13. Summary and next lesson

Long, unpredictable and distinct passwords reduce guessing and cross-service reuse risks. Password managers help create and retrieve such credentials while protecting their storage, but the master credential, authenticator, endpoint and recovery design must also be protected. Modern password guidance emphasizes meaningful length, screening of known weak values, manager compatibility, attempt controls and response to compromise rather than arbitrary scheduled resets and mandatory character mixtures.

A user vault commonly requires recoverable encrypted records; an authentication service normally uses a salted password hashing scheme with appropriate cost parameters to verify a submitted password. These mechanisms address different requirements. Additional factors, phishing-resistant methods, limited privileges and separately protected recovery options contribute complementary safeguards. None guarantees complete security.

The central engineering habit is to keep credentials within approved boundaries, minimize exposure and preserve reliable legitimate access. When exposure is suspected, use the authorized incident and recovery process; do not transmit the credential to prove the incident or perform unauthorized changes.

**Next lesson:** `05-secrets-api-keys-environment-variables-and-leak-prevention.md` — extend the credential-handling principles to application and service secrets, their lifecycle and accidental exposure pathways. Proceed only when ready and explicitly authorized to start the next file.
