**QUANTUM SAFE READINESS AND REMEDIATION WITH IBM BOB**
# **INTRODUCTION**

---

## **i. Post-quantum readiness has a deadline**

!!! success "RECOMMENDED: *CLIMBING THE AI MATURITY CURVE* (LEVEL 3)"
    This course assumes you have completed the <a href="https://ibm.github.io/bob-l3/" target="_blank">**Climbing the AI Maturity Curve with IBM Bob**</a> Level 3 curriculum and that its concepts are familiar ground: the Agentic Sidebar and its modes, the plan-first delegation discipline, Bob Rules and custom configuration, and the context window and its economics. The material ahead builds on those foundations and refers to them throughout. As in that course, Bob does the building and the engineer stays in control.

On **3 December 2026**, NIST published a <a href="https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security" target="_blank">statement on the implications of recent research for cryptographic security</a>. It responds to research results reported by Anthropic and to reports from the NSA. NIST remains confident in its post-quantum standards. It asks organizations to **aggressively accelerate** their transition to post-quantum cryptography (PQC), to **prioritize high-risk and critical applications and systems**, and it announces that a **revised and more aggressive deprecation timeline** for today's quantum-vulnerable algorithms is on its way. The statement names no algorithm and no date. The latest published anchors come from the draft of NIST IR 8547: algorithms at 112-bit security such as RSA-2048 and P-256 deprecated after 2030, and every quantum-vulnerable public-key algorithm disallowed after 2035. The December statement signals that those dates will move earlier.

For a client, the implication is practical. Every RSA signature, every elliptic-curve key exchange and every Diffie-Hellman handshake in their estate was written by someone who assumed those primitives would hold for the life of the data they protect. Traffic recorded today can be decrypted the day a cryptographically relevant quantum computer exists, which is why the industry speaks of **harvest now, decrypt later**. A firmware signing key fused into a vehicle at the factory has to stay unforgeable for as long as that vehicle is on the road. Classified orders carry a 25-year secrecy requirement whatever the hardware looks like in 2050.

The work the statement asks for is concrete, and it breaks into four jobs:

- **Know** where every key, signature and cipher lives in the code, in every language the estate is written in
- **Decide** which systems move first, using the lifetime of the data and the length of the migration rather than the scanner's severity counts
- **Move** them to ML-KEM and ML-DSA without breaking the tests, the partners or the devices already in the field
- **Prove** it, and keep proving it in every build after the consultants have gone home

Each of those jobs is one module of this lab. By the end, you will have produced the artifact that a CISO can act on: a post-quantum readiness report, written by Bob from IBM Quantum Safe Explorer scans, that ranks three client applications by how late they already are.

![](_attachments/qse-report-mosca-priority.png){ width="700" }

---

## **ii. What is IBM Bob?**

***IBM Bob* is an AI-powered modernization and software engineering partner that supports the entire software development lifecycle.** Where a traditional code-completion tool is anchored to the moment of writing code, Bob is designed to support the lifecycle around it. Bob plans, executes, validates and governs multi-step tasks on a developer's behalf, which lets teams:

- Understand existing applications and analyze their security posture
- Generate technical documentation and the evidence an audit asks for
- Modernize legacy systems and build new features
- Create automated tests and accelerate development workflows in general

Enterprises are entering a phase of AI-driven development in which tools do more than suggest or autocomplete code: they operate and coordinate across systems. Four requirements follow from that shift and each is built into how clients work with IBM Bob:

!!! note ""
    - **Support across the SDLC**, from planning through development. The value appears when AI operates inside the existing delivery pipeline
    - **Understanding of entire applications.** Safe orchestration requires application-wide context, which file-level reasoning cannot provide
    - **Governance, security and human oversight by design**, so that policy and accountability are enforced as the work happens
    - **Execution of multi-step workflows.** Outcomes require orchestration, iteration and validation, and a single prompt rarely supplies all three

The third of those requirements is the one this lab puts under the brightest light. Bob operates directly within the IBM Bob IDE (VS Code-based), and everything it does here is shaped by configuration you can read: two custom modes that define what Bob may and may not touch, three rules that forbid the mistakes a tired developer makes, and a skill that carries the method and the scripts. Throughout the lab, Bob will scan, assess, migrate and govern three client codebases, and you remain in the decision seat for every consequential step along the way.

---

## **iii. What IBM Quantum Safe Explorer adds**

***IBM Quantum Safe Explorer* (QSE) is the instrument that finds the cryptography.** It is a static analysis product that scans source code for cryptographic assets and produces an inventory of them. Each entry records the algorithm, the key size, the curve, the mode and padding, the library that supplied it and the exact file and line where it is used. For each asset it reports two labels. The **quantum-safe** label says whether the algorithm is breakable by a cryptographically relevant quantum computer, and the **FIPS 140-3** label says where the algorithm stands in QSE's knowledge base of approved algorithms. The two are separate claims, and keeping them separate is a lesson of this lab.

QSE 2.3 arrives in three forms, and the lab uses all three:

| COMPONENT | WHAT IT DOES | WHERE THE LAB USES IT |
| --- | --- | --- |
| **Service** | A backend that runs locally on your machine and performs the analysis on behalf of the IDE extension | Setup; Module 1 (optional visual tour) |
| **IDE extension** | Two command-palette commands inside Bob IDE, *Scan API Discovery* and *Scan Cryptography Analysis*, with a results panel that opens each finding at its line in the source | Module 1, section v |
| **CLI** | A Java command-line scanner that writes the same result files from a reproducible command, which is what a CI pipeline runs | Modules 1 to 4, through the skill's `qse-scan.sh` |

QSE performs two kinds of scan, and knowing which one ran is part of reading its output correctly:

- **Cryptography Analysis** traces data flow through compiled Java classes. It follows a constant such as `SHA1withRSA` from the configuration class where it is declared to the method where it is used, and it attaches CWE findings and both compliance labels to every asset. Python receives the closely related **Usage Analysis**, which writes the same result schema
- **API Discovery** records the cryptographic call sites in C, C++ and the other supported languages, without data flow. It is fast and broad, and it has specific blind spots that an assessor has to know

Every scan also produces a **Cryptography Bill of Materials** (CBOM) in CycloneDX 1.6 format. That is the artifact a client's security team will eventually ask for, and it is the input to IBM Guardium Cryptography Manager where a client runs it.

!!! info "WHAT A SCANNER CANNOT KNOW"
    QSE answers *where* the cryptography is and *what* it is. It cannot know what the cryptography protects, for how long that protection must hold, who else has to change before an algorithm can change, or whether a value it labels *Unknown* is a harmless hash or an unprotected key exchange. Those answers come from reading the code and from asking the client, and that is the work Bob does in the modules ahead. An assessor who passes the scanner's numbers on unreviewed passes a false negative on to the CISO.

---

## **iv. How Bob is configured for this lab**

The Bob configuration you will work in is the **IBM Quantum Safe Toolkit**, a collection from the CE Bob Marketplace that bundles six assets. The lab package carries a copy of all six, and the setup script lays them out in your workspace's `.bob/` folder, so no Marketplace access is required to complete the course. Each asset is a plain text file you can open and read, and each is exercised somewhere in the modules ahead:

| MECHANISM | WHAT IT DOES | LAB SECTION |
| --- | --- | --- |
| **🔐 Quantum-Safe Assessor** mode | Discovers, verifies, triages and prioritizes cryptography. Produces the inventory, the priority order and the readiness report. Its edit permission is restricted to `qse/**`, the exception register, `apps.json` and Markdown notes, so it cannot change application code | Modules 1, 2 and 4 |
| **🛡️ Quantum-Safe Remediator** mode | Migrates code to post-quantum and classically sound cryptography, keeps the tests green, rescans and runs the gate. It must prove the runtime supports an algorithm before it writes code against it | Modules 3 and 4 |
| **`quantum-safe-coding`** rule | The always-on constraints, loaded in **every** mode including the built-in *Agent* mode: no new RSA, ECDH or ECDSA on its own, no broken ciphers or hashes in a security role, no keys in source, no weak random numbers, no algorithm names read from configuration at runtime, and no gaming of the scan | Every module; tested directly in Module 4 |
| **`quantum-safe-assessor-guardrails`** rule | Mode-scoped. Every finding carries `file:line` and the QSE variant string; every claim is labeled *QSE said*, *verified in code* or *assumed*; no *Unknown* is ever reported as safe; the QSE license is never accepted on your behalf | Modules 1, 2 and 4 |
| **`quantum-safe-remediator-guardrails`** rule | Mode-scoped. The test pass count is recorded before the first edit and may never fall; a changed test carries a `CHANGED:` comment and a new test for the new security property; nothing is called quantum-safe without a QSE label or a runtime assertion | Module 3 |
| **`quantum-safe-migration`** skill | The method, loaded only when a task matches it: the six-phase loop, the QSE schemas and flags, the version-specific blind spots, the triage buckets, Mosca's inequality, the target algorithm profiles, the language recipes and the standards timelines | Every module |
| **The skill's four scripts** | `qse-scan.sh` runs one reproducible scan and picks the right mode per language; `qse_summary.py` flattens the results into one inventory; `qse_gate.py` is the CI gate; `make_report.py` writes the HTML readiness report | Modules 1 to 4 |

!!! info "WHY THREE LAYERS"
    The **rule** is the non-negotiable that applies whoever is typing and whichever mode is active. The **mode** gives Bob a role, a workflow and a set of permissions, which is why the Assessor cannot edit code and the Remediator cannot skip the runtime proof. The **skill** holds the deep knowledge and the scripts, and Bob loads it only when the task calls for it, which keeps the context window free for the code in front of it. If you completed the *Climbing the AI Maturity Curve* course, you have met each of these mechanisms before. This lab is the first time you will see all three working together on a single engagement, and the last module turns the rule against Bob itself to show that it holds.

---

## **v. The environment: three client applications**

The lab workspace holds three small applications from three fictional clients in three industries, each written in a different language and each scanned by a different QSE mode. All of them compile, all of them carry a passing test suite, and all of them are riddled with cryptography that no client should still be running. Every weakness is one that IBM Client Engineering has seen in a real client estate; every company, person and data item is invented.

| | BANKING | AUTOMOTIVE | DEFENSE |
| --- | --- | --- | --- |
| **Client** | Aurelia Bank | Velora Motors | Sentinel Defence Systems |
| **Application** | `aurelia-payments`, a SEPA payments gateway | `velora-ota-gateway`, a telematics over-the-air update gateway | `sentinel-tactical-messaging`, a tactical secure messaging service |
| **Language and library** | Java, JCA | C++, OpenSSL 3 | Python: `cryptography`, PyCryptodome, `hashlib` |
| **QSE scan** | Cryptography Analysis, data flow traced | API Discovery, call sites only | Usage Analysis, same result schema as the Java scan |
| **What a quantum adversary gets** | Forged payment instructions; partner-bank sessions decrypted after the fact | Forged firmware for the whole fleet | Orders recorded today and decrypted within their 25-year classification |
| **Lifetime the protection must hold (x)** | 10 years of signed-evidence retention | 15 years of vehicle life, with a root key fused at production | 25 years of classification |
| **Target profile** | NIST category 3: ML-DSA-65, X25519 + ML-KEM-768 hybrid | ML-DSA-65 firmware signing, X25519 + ML-KEM-768 hybrid | **CNSA 2.0**: ML-KEM-1024, ML-DSA-87, AES-256, SHA-384 |
| **Planted weaknesses** | RSA-1024 with SHA-1 signatures, ECDH P-256, RSA PKCS#1 v1.5 key wrap, AES-ECB, DES, hardcoded keys, MD5, PBKDF2-SHA1 at 1,000 iterations, `java.util.Random` | RSA-2048 with SHA-1 firmware signatures, a fleet-wide AES key with a zero IV, ECDH P-256 with a SHA-1 KDF, HMAC-MD5 on the CAN bus, a 3DES immobilizer, `rand()` seeds | RSA-OAEP-SHA1 key transport, AES-CBC without a MAC, ECDSA P-256 orders, DSA-1024, a P-384 "CNSA 1.0" link, 3DES-ECB with MD5 on a radio bridge, `random` one-time codes |

The required path through the lab migrates the banking application and leaves the other two to the optional section of Module 3. All three are scanned, assessed and ranked in Modules 1 and 2, because a readiness assessment earns its value from the comparison between applications.

!!! info "WHAT IS MOSCA'S INEQUALITY?"
    The ranking in Module 2 rests on one line of arithmetic from the cryptographer Michele Mosca. Suppose the data must stay secret, or the signature unforgeable, for **x** years. Suppose the migration takes **y** years and a cryptographically relevant quantum computer arrives in **z** years. Whenever **x + y > z**, the organization is already late. The scanner knows none of the three values. The client knows x and y, and z is a scenario rather than a fact, which is why the report shows every application against more than one value of it.

---

## **vi. Lab objectives**

!!! note "YOU CANNOT MIGRATE WHAT YOU HAVE NOT INVENTORIED"

    A post-quantum migration in a real enterprise touches hundreds of applications, several languages and partners who move at their own pace. Replacing an algorithm is seldom the hardest part of the work. The far greater difficulty lies in establishing:

    - Where every cryptographic primitive is used, including the ones the scanner cannot see
    - What each one protects, and for how long that protection has to hold
    - Which findings are broken today and which are quantum-vulnerable, since the two have different clocks
    - Which application moves first, and what "done" means for each of them
    - How the estate stays quantum-safe after the migration, when the next developer pastes in an RSA snippet

    As more of the code is generated by an agent, this discipline grows more important still. The engineer's work moves toward directing, constraining, verifying and correcting what the agent produces, and sound judgment at each of those steps becomes the skill that matters most. That is why the lab starts with discovery and ends with governance. Module 1 inventories the estate and finds what the scanner missed before anything is changed, and Module 4 makes sure the change survives contact with the next sprint.

    Configured with the Quantum Safe Toolkit, IBM Bob accelerates each of these activities: discovery and verification, triage and prioritization, migration with the tests kept green and the evidence that proves it. All the while, the engineer stays in control of the process.

This lab follows the sequence of a real post-quantum readiness engagement. The four required modules take roughly **two and three-quarter hours** of hands-on time once the environment is in place; the optional sections add about an hour.

| CHAPTER | TOPIC | WHAT YOU'LL TAKE AWAY |
|---------|-------|------------------------|
| [**Setup**](setup.md){:target="_blank"} | Register for IBM Bob, obtain and install IBM Quantum Safe Explorer, install the JDK, create the lab workspace from the lab package and confirm that Bob sees the Quantum Safe Toolkit | A Bob IDE with the *Quantum-Safe Assessor* and *Quantum-Safe Remediator* modes live in a workspace that holds the three client applications |
| [**1. Discover**](1-1.md){:target="_blank"} | Read the three codebases before scanning them, run the QSE extension for a visual tour, scan all three reproducibly through the skill, read the labels like an assessor and find the weaknesses the scanner missed | One verified cryptographic inventory across Java, Python and C++, with the blind spots recorded in code |
| [**2. Assess**](2-1.md){:target="_blank"} | Triage every asset into two buckets, interview the client for the lifetimes the scanner cannot know, rank the applications with Mosca's inequality, propose exceptions and generate the readiness report | A CISO-ready HTML readiness report and a five-line executive summary, with the automotive count corrected by hand |
| [**3. Remediate**](3-1.md){:target="_blank"} | Prove the runtime supports ML-KEM and ML-DSA, plan the banking migration, implement it one concern at a time with the tests green, rescan and read what remains | A migrated Java application with 16 passing tests, and a rescan that explains every remaining finding |
| [**3. Remediate (optional)**](3-2.md){:target="_blank"} | **OPTIONAL.** Migrate the C++ automotive gateway and the Python defense messaging service to their own profiles, and compare all three applications before and after | Three remediated applications, and two lessons the Java migration cannot teach: a scan that cannot see OpenSSL 3 names, and a CNSA 2.0 profile |
| [**4. Govern**](4-1.md){:target="_blank"} | Write an exception register that expires, run the CI gate against the baseline and the rescan, prove that the workspace rule stops Bob itself from reintroducing RSA, and optionally wire the gate into a pull-request workflow | A register that reads as an audit trail, a build that fails for a named owner, and the accreditation instructions that close the lab |

---

## **vii. Lab prerequisites**

The hands-on work ahead assumes you have completed the core curriculum of the *Climbing the AI Maturity Curve* L3 course, or that you hold equivalent familiarity with the Bob IDE and the Agentic Sidebar as well as Rules and custom modes. You should be comfortable in a terminal and able to read Java; the optional section of Module 3 also asks you to read C++ and Python. You do **not** need to be a cryptographer. The modules teach the few facts that matter and show you where the tools are wrong.

---

What you ***do*** need:

!!! success "REQUIREMENTS"
    - **IBM Bob** installed and authenticated on your local machine
    - Your **IBMid** credentials at hand (IBM regular employees sign in with their w3id)
    - **IBM Quantum Safe Explorer 2.3.x**, which **IBM regular employees** download from the w3 software catalog over the IBM network or VPN, and which **Business Partners** obtain through their IBM entitlement (Passport Advantage) or their IBM team. The *Setup* chapter covers both routes
    - A **macOS** or **Windows 11** machine with at least **16 GB of RAM** (32 GB recommended), since the QSE service and CLI run locally. There is no hosted environment for this lab
    - A **JDK 25 or newer** with `javac`, for building the banking application and for the ML-KEM and ML-DSA support that arrived in the JCA with JDK 24 and 25
    - **Git**, including Git Bash on Windows, since the skill's scripts are shell and Python scripts
    - **Optional**, for the automotive and defense migrations only: **CMake 3.20+ with OpenSSL 3.5+**, and **Python 3.12+** with `cryptography` 46 or newer
    - The **lab assets** package, downloaded from the link in the *Setup* chapter

!!! warning "A WORD ON WORKING WITH GENERATIVE AI"

    IBM Bob is powered by generative AI and LLMs, and a defining trait of these systems is that they are *non-deterministic* — unlike the *deterministic* scanner you will be pairing it with. In practice, that means the same prompt can produce a different plan, a different table or different code from one run to the next. This is both a strength and a quirk of the technology, and it is something to work *with* rather than against.

    **Precision is what tips the odds in your favor.** The more clearly you describe what you want — the application, the file, the profile and the constraints — the more closely Bob's output will mirror your intent. Throughout this lab, your results may differ from the examples shown, and the scan counts themselves can shift by a few between QSE releases. Whenever an output diverges, you have three good options: refine the prompt and try again, correct Bob's work by hand, or proceed if the variation still builds, tests and scans correctly. Human review remains essential at every step, and never more so than when the subject is cryptography.

!!! info "A WORD ON BOBCOINS"
    Every module consumes Bob Resource Units (Bobcoins). The most expensive prompts in this lab are the code reading in Module 1 and the migration in Module 3, where Bob plans, edits, builds and tests in a loop. The skill exists in part to lower that cost: its scripts do the scanning, summarizing and gating deterministically, so Bob spends its context on reading code and reasoning about it rather than on parsing JSON. Finish each module's required prompts before you experiment with the optional variations.

!!! warning "GROUND RULES FOR THE WHOLE LAB"
    - **No git commits.** The rules tell Bob never to commit, push or rewrite history. You decide what gets committed, and the lab workspace is not a repository unless you make it one
    - **Never let Bob accept the QSE license**, edit QSE's output files, its severity file or its knowledge base, or delete a test to get to green. The rules forbid all of it. Watch for it anyway
    - **Everything is synthetic.** The card number is the Visa test PAN, the IBANs are format examples and the "classified" orders are invented. Never paste real client code or keys into a lab workspace
    - **Dates move.** Standards and timelines are quoted from the skill's `references/timelines.md`. Before you quote a deprecation date to a client, verify it against NIST's current publications

---

## **viii. Next steps**

In the chapter ahead, you will register for IBM Bob in accordance with your job role, obtain and install IBM Quantum Safe Explorer, and build the lab workspace that the rest of the lab runs against:

!!! quote ""
    - **IBM regular employees** register through the Internal registration path and download QSE from the w3 software catalog
    - **Business Partners** register through an IBM Technology Zone entitlement and obtain QSE through their IBM entitlement or IBM team

All participants then install the QSE service and CLI and accept the QSE license once by hand. They install a JDK 25 or newer, run the setup script that assembles the workspace and confirm that Bob names the two quantum-safe modes and the skill when asked. The first module begins by having Bob read the three applications before any scan runs, because the hand-made list it produces is the hypothesis that the scanner's inventory is later checked against. Continue to **[Registration and Setup](setup.md){:target="_blank"}**.

---
