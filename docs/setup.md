**GETTING STARTED**
# **REGISTRATION AND SETUP**

---

## **i. Before you begin**

Before you begin the hands-on modules, complete the registration and setup steps below. By the end you will have an authenticated **IBM Bob** account, a working installation of **IBM Quantum Safe Explorer** (QSE) and a local workspace that holds the three client applications together with the Bob configuration the lab depends on. The work proceeds in six stages:

- Register for **IBM Bob** through the route that matches your job role, or confirm that an existing account is signed in
- Obtain **IBM Quantum Safe Explorer 2.3.x** (the service, the CLI and, optionally, the IDE extension) and install it on your machine
- Accept the QSE license once, by hand, from the CLI
- Install a **JDK 25 or newer**, together with Git and Python 3, and check the optional toolchains if you intend to complete the optional migrations
- Download the lab assets package and run the setup script that creates the `qse-lab-workspace` folder and assembles its `.bob/` configuration
- Open the workspace in Bob IDE and confirm that Bob names the two quantum-safe modes, the rule and the skill when asked

Afterwards, you will be ready to begin **[Module 1 | Discover](1-1.md){:target="_blank"}**.

!!! warning "THIS LAB RUNS ON YOUR OWN MACHINE"
    Unlike the labs that reserve a virtual machine from IBM Technology Zone, everything in this course runs locally: the QSE service, the QSE CLI, the JDK and the three applications. QSE supports **macOS** and **Windows 11** and asks for **16 GB of RAM** at a minimum, with 32 GB recommended. The documented run used macOS; the Windows steps below are the equivalent commands under Git Bash and PowerShell.

---

## **ii. Choosing how to access Bob**

Before installing anything else, you need an authenticated **IBM Bob account**. There are two registration paths to obtain one— as well as a shortcut if you already have access —and the few minutes you spend now, choosing the right one, can save you a great deal of time later.

| | TECHZONE ENTITLEMENT | INTERNAL |
|--|----------------------|----------|
| **Audience** | Business Partners | IBMers only |
| **Approval time** | Roughly 5 minutes (the reservation moves to `Ready`) | 24+ hours |
| **Access duration** | The reservation window you choose; renewable with a new request | Indefinite |
| **Bobcoin balance** | Shown on the *Subscription* tab of the Bob dashboard | 100 Bobcoins (tied to your w3id) |
| **Sign-in identity** | Your IBMid (the one used on IBM Technology Zone) | Your IBM w3id |

!!! warning "WHICH PATH SHOULD I CHOOSE?"

    - **IBM REGULAR EMPLOYEES: [Internal registration](#iii-ibmers-internal-registration)**
    - **BUSINESS PARTNERS: [IBM Technology Zone entitlement](#iv-business-partners-ibm-technology-zone-entitlement)**

    **Internal registration** is the route for IBM regular employees. It grants a general-purpose IBM Bob account tied to your w3id, with a 100-Bobcoin balance that is shared with any other Bob work you do under that identity. If you have exhausted it elsewhere, that limit still applies here.

    **IBM Technology Zone entitlement** is the route for Business Partners. A reservation request provisions an *IBM Bob Enterprise* entitlement against your IBMid within minutes, for a window that you choose when you submit the request.

    **Already have IBM Bob?** Skip both registration paths and jump ahead to section *v*, [Obtain IBM Quantum Safe Explorer](#v-obtain-ibm-quantum-safe-explorer). Any authenticated IBM Bob account can complete this lab; no Premium Package entitlement is required.

---

## **iii. IBMers: Internal registration**

The Internal registration path is the appropriate route for IBM regular employees to register for IBM Bob access.

---

1. Begin at the [**Bob Enterprise Sales Assets**](https://techzone.ibm.com/collection/bob-enterprise-sales-assets?utm_source=skills_network&utm_content=in_lab_content_link&utm_id=Lab-Demonstration+Guide+%5BBob+L3%5D-v1_1777325986) page.

    Once there, click **Technical Resources** in the left sidebar.

    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/1d0512a3-74ec-4966-a60a-4cd915eefa0b/File_705a7ec7b47d4063bd3697b014acdeca_text_export.jpeg" alt="" width="600" />
    </p>

---

2. Click **See it** under the *"Internal Bob Sign Up"* tile.

    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/36c44874-1556-4f85-9b90-8ba5f6835e94/File_ba381dc286c8467bb8abed6b80058b12_text_export.jpeg" alt="" width="600" />
    </p>

---

3. You will be redirected to a sign-up form. Enter all of the requested information and press **Submit.**

    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/a5d2e76c-db00-4e5d-b75a-b65f86d3fbf9/File_143f2f1efb8c47cfb6d866b59049f330_text_export.jpeg" alt="" width="600" />
    </p>

---

4. Review your responses if you like, then confirm by clicking **Submit** once more in the pop-up window.

    There will be a *"Thank you"* pop-up that appears afterward — you can simply dismiss it.

    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/4fc5d0de-8f9b-4eb1-ab6c-c17d0d10948c/File_ab69dfd08dca499ab13b35b9312a56ed_text_export.jpeg" alt="" width="600" />
    </p>

---

5. After submission, you will receive a confirmation email.

    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/49a4367e-c2f0-4585-84b6-af492cdb22fc/File_ed5104c3e87f43d6bd79e38e049c32ac_text_export.jpeg" alt="" width="600" />
    </p>

---

6. At this point you will need to wait — as noted, approval typically takes at least 24 hours.

    Once approved, you will receive an email — follow the **Download Bob** hyperlink within it.

    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/8e26be94-86ba-44ab-a83d-69a898034360/File_45274e091e044c659a06287f4f3e78c8_text_export.jpeg" alt="" width="600" />
    </p>

---

7. The *Download Bob* link opens a Box folder containing download links for various operating systems. Locate the version appropriate for your OS and click it.

    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/8ee0de1a-b454-4165-88ee-356ec779dad2/File_8a50d5cc42f8497b9d498c4592146cfb_text_export.jpeg" alt="" width="600" />
    </p>

---

8. Click the appropriate file within the folder.

    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/c81a2bd3-595a-479b-b13e-75cec4834134/File_a27e4ee65cd943c69e13bb16639f88a6_text_export.jpeg" alt="" width="600" />
    </p>

---

9. Click **Download**.

    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/327193c8-2743-4f10-823d-c6e3dae79462/File_77fa6591724e409a9638a6740255af79_text_export.jpeg" alt="" width="600" />
    </p>

---

10. Review the License Agreement, and if you accept its terms and conditions, toggle `I accept the agreement` and press **Next.**

    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/fd7401d9-7536-4a27-89ce-f7db88419302/File_1794fb5a883e4b82b49e05bf57265902_text_export.jpeg" alt="" width="600" />
    </p>

---

11. Continue through the GUI-based install process common to most desktop software — review the instructions on each Setup page to configure Bob to your liking, and press **Next** to proceed.

    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/f9bd3856-b8d2-47c8-8720-fab795288223/File_c124b68a8eaa4a6e93c2666806448470_text_export.jpeg" alt="" width="600" />
    </p>

---

12. Installation should take roughly 5–10 minutes.

    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/833b9873-b0e1-4b25-88c8-429782aa18f8/File_a83e04e2329548f1904ad5b49db17b0d_text_export.jpeg" alt="" width="600" />
    </p>

---

13. A completion pop-up appears.

    Tick **Launch IBM Bob** (if it is not already checked) and press **Finish**.
    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/8d756d03-291f-4285-903d-c535f79a0ba3/File_a4cfd88bff4549429e103dec4813cf8a_text_export.jpeg" alt="" width="600" />
    </p>

---

14. IBM Bob opens. Click **Log in to Bob**.

    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/fd276b7f-8468-4b6f-a0b1-03d64b813f2e/File_001a881981d14a70b38b2223dffea141_text_export.jpeg" alt="" width="600" />
    </p>

---

15. When prompted *The extension IBM Bob wants to sign in using Bob.*, click **Allow** to launch a web browser for authentication.

    Log in within the browser using your *IBMid* and *password* - those which are linked to the IBM Bob account you registered for in the previous steps.

    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/8a52554d-ef2b-4d99-901b-4dac4f33c1d5/File_8137ffa47ce14472ab686b4aaee6fe4d_text_export.jpeg" alt="" width="600" />
    </p>

---

16. A few additional prompts may arise before authentication can complete:

    - If asked *"Do you want to allow this website to open IBM Bob?"*, click **Yes**
    - Wait until the web browser refreshes to read *Authentication Successful!* before closing the browser window
    - Return to the Bob IDE, which has now been successfully authenticated and connected to the IBM Bob service

    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/3733e39b-285c-44ae-a13a-3e4e74c28b97/File_cf25c4f8c6aa4b00a92a8f90ec5fd563_text_export.jpeg" alt="" width="600" />
    </p>

---

## **iv. Business Partners: IBM Technology Zone entitlement**

Business Partners register for IBM Bob through **IBM Technology Zone**, which provisions an *IBM Bob Enterprise* entitlement against your IBMid. The same TechZone collection also serves the *Premium Package* entitlements (for i, for Z, and for Java); only the Enterprise entitlement is needed for this lab.

---

1. Requests for IBM Bob Enterprise entitlements are made via **IBM Technology Zone**. Visit the following collection to begin the process:

    !!! warning ""
        **URL: <a href="https://techzone.ibm.com/collection/bob-business-partner-enablement/environments" target="_blank">https://techzone.ibm.com/collection/bob-business-partner-enablement/environments</a>**

    From the left-hand side of the page, click the **Environments** tab.

    ![](_attachments/partners-IBMi-1.png){ width="600" }

---

2. Four options will be available:

    - *Request entitlement for IBM Bob Enterprise*
    - Request entitlement for IBM Bob Premium Package for i
    - Request entitlement for IBM Bob Premium Package for Z
    - Request entitlement for IBM Bob Premium Package for Java

    Click the **Reserve it** button below the *Request entitlement for IBM Bob Enterprise* tile.

    ![](_attachments/partners-IBMi-2.png){ width="600" }

---

3. *Step 1: General* of the configuration process will ask you to specify a **Name** and **Description** for your reservation. When ready, click **Next** in the bottom-right corner to continue.

    ![](_attachments/partners-IBMi-3.png){ width="600" }

---

4. *Step 2: Business purpose* must be set to **Learning**. When ready, click **Next** to continue.

---

5. *Step 3: Deployment* will ask you to specify the **Geography** for your deployment. Select the data center location that is closest to you. When ready, click **Next** to continue.

    ![](_attachments/partners-IBMi-5.png){ width="600" }

---

6. *Step 4: Scheduling* will ask you to specify the go-live and termination dates for your entitlement. Choose a window that comfortably covers the time you expect to spend on this lab. If the entitlement lapses before you finish, you can submit a new request using these same instructions. When ready, click **Next** to continue.

    ![](_attachments/partners-IBMi-6.png){ width="600" }

---

7. *Step 5: Configure* can be left **blank** (default state of *"There is nothing to configure here."*) When ready, click **Next** to continue.

    ![](_attachments/partners-IBMi-7.png){ width="600" }

---

8. *Step 6: Review and submit* will ask you to review your configuration settings before submitting the request. Scroll down through your reservation details and, if you approve, check the **I agree to IBM Technology Zone's terms & conditions and user security policies.** box at the bottom of the page. When ready, click **Submit** to initiate the reservation request.

    ![](_attachments/partners-IBMi-8.png){ width="600" }

---

9. The web browser will redirect automatically to IBM Technology Zone's *My requests* dashboard. From this page, you can monitor and track the progression of your reservation request as it moves from `Scheduled` to `Provisioning` to `Ready`. **Wait** until the request is marked as `Ready` before advancing.

    Average deployment times are roughly **`5 minutes`** or less.

    ![](_attachments/partners-IBMz-9a.png){ width="600" }

    ![](_attachments/partners-IBMz-9b.png){ width="600" }

    ![](_attachments/partners-IBMz-9c.png){ width="600" }

---

10. When the reservation is `Ready`, you will receive an email to your inbox providing you with a link to the environment **and** the same details will also be accessible via the *My requests* dashboard (where you were tracking the reservation request).

    Click either the **View your request** link in the email body *OR* click the arrow to the left of your reservation name on the *My requests* dashboard to expand details about the request.

    ![](_attachments/partners-IBMz-10.png){ width="600" }

    ![](_attachments/partners-IBMz-11.png){ width="600" }

---

11. Both links will direct to the IBM Bob dashboard:

    !!! warning ""
        **URL:** **<a href="https://bob.ibm.com/admin" target="_blank">https://bob.ibm.com/admin</a>**

    Authenticate and log in using your **IBMid** — the same one you used to sign in to IBM Technology Zone. The entitlement you just requested is associated with it.

---

12. The web browser will redirect to a welcome splash screen reading *"Welcome [your username]!"* where you are prompted to **Choose workspace**.

    If you previously registered for IBM Bob by another route (such as a *Free Trial*), the default option below this may display text such as `Free Trial` or something else entirely.

    - Click the box below **Choose workspace** to open a drop-down menu
    - Your request via IBM Technology Zone will have added a new option to this list, similar to `TECHZONE-BobathonV2 (us-east)`: this is your newly-provisioned IBM Bob Enterprise entitlement
    - Select the `TECHZONE-...` option as your workspace and then continue with the login

    !!! warning "EXACT WORDING VARIES BY REGION"
        The label of the workspace depends on the geography you selected in *Step 5* and may not read exactly as it does in the screen capture. Look for the option prefixed with `TECHZONE`.

    ![](_attachments/partners-IBMz-12.png){ width="600" }

---

13. The web browser will automatically load into the IBM Bob dashboard.

    - Verify in the top-left corner that the `TECHZONE-...` workspace is selected for **Organization**
    - Click the **Subscription** tab to view your plan type and seat count, as well as your Bobcoin balance

---

14. If the Bob IDE is not yet installed on your machine, **<a href="https://bob.ibm.com/download" target="_blank">download and install</a>** it now. Select the version that matches your operating system.

    ![](_attachments/setup-v2-1.png){ width="600" }

---

15. Open the Bob IDE and press **Log in to Bob**.

    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/823f4c70-03dd-4452-b24b-50480c73112c/File_880f1ea2136e4d1b96c1f5c9f3f9b39d_text_export.jpeg" alt="" width="600" />
    </p>

---

16. Press **Allow** on the pop-up window, followed by **Open** on the subsequent pop-up window.

    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/3d0178cf-b6e7-430d-83b0-c743985dac0e/File_6ed4e34559254ec1ba55dbbde5ff524b_text_export.jpeg" alt="" width="600" />
    </p>

    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/84967b1a-441e-4566-a534-259aadd68ed3/File_a13363f84f5f4e62bc077b0703d5227e_text_export.jpeg" alt="" width="600" />
    </p>

---

17. On the IBM Verify sign-in page, expand the *"Choose an option"* drop-down and press **IBMid.** Sign in with the same IBMid that you used on IBM Technology Zone.

    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/78b54a7a-6edf-417f-b14a-e4f7407858aa/File_8ba4dc1789ee451f867f3ec45530e014_text_export.jpeg" alt="" width="600" />
    </p>

---

18. You should be redirected to an **"Authentication Successful!"** screen.

    Afterward, **return to the tab with IBM Bob open** and press **Open** on the new window that has appeared on the IBM Bob screen. Look to the Agentic Sidebar — the window for entering prompts has opened. You have now successfully accessed your authenticated IBM Bob account.

    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/568d1073-3c7e-422a-92f8-1a0a015e3d3a/File_15d119df77ee4384a003ea73832c2588_text_export.jpeg" alt="" width="600" />
    </p>

    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/08b3f0b4-6d25-4191-b130-7b16f68b5857/File_eb57339049244ac58cf539fcd8ec5b7e_text_export.jpeg" alt="" width="600" />
    </p>

    <p align="left">
    <img src="https://colony-recorder.s3.amazonaws.com/files/2026-04-27/bed46d69-8811-430c-88ee-4f4582357f13/File_d1a0c6a0088b4f448fbeb1f3cfd4c67e_text_export.jpeg" alt="" width="600" />
    </p>

---

19. One last check binds the IDE to your entitlement. Look towards the bottom-right corner of the Bob IDE interface. Along the bottom edge of the interface there will be an interactable button labelled **Bob Settings** — click this button to open the *Settings* panel.

    ![](_attachments/partners-IBMz-16.png){ width="600" }

---

20. From the *Settings* panel, make sure the **General** tab (left side) is the one being displayed.

    - Locate the **Team** setting, which by default at this stage might be set to `Trial` or some other variation
    - Click the name of your **Team** to pull open a drop-down menu
    - Select the `TECHZONE-...` option to connect the IDE to your IBM Bob Enterprise entitlement

    ![](_attachments/partners-IBMz-17.png){ width="600" }

    ![](_attachments/partners-IBMz-18.png){ width="600" }

---

With IBM Bob authenticated and bound to your entitlement, continue to section *v* to obtain IBM Quantum Safe Explorer.

---

## **v. Obtain IBM Quantum Safe Explorer**

IBM Quantum Safe Explorer is licensed software and is distributed through IBM's own channels rather than a public download. The route again depends on your job role.

!!! info "IBM REGULAR EMPLOYEES"
    Download IBM Quantum Safe Explorer from the **w3 software catalog**: **<a href="https://w3.ibm.com/software/xl/download" target="_blank">https://w3.ibm.com/software/xl/download</a>**. The catalog requires your **w3 (IBMid) credentials** and a connection to the **IBM internal network or VPN**. Search the catalog for *Quantum Safe Explorer* and download the three components listed in the table below for your operating system.

!!! info "BUSINESS PARTNERS"
    Business Partners obtain IBM Quantum Safe Explorer through their IBM software entitlement on **Passport Advantage**, or through the IBM team they work with. If neither route is open to you, contact the IBM representative who directed you to this course before you continue: without the QSE CLI, the modules ahead cannot be completed.

Whichever route you take, you need the following. The versions are the ones the lab was authored against; a later 2.3.x release should behave the same way, and the modules point out the places where a newer scanner may report different counts.

| COMPONENT | FILE | REQUIRED? | USED FOR |
| --- | --- | --- | --- |
| **Service** | `IBM Quantum Safe Explorer.pkg` (macOS) or the Windows installer | Yes | The backend behind the IDE extension; it listens on port 8000 |
| **Command Line Interface** | The CLI archive, which expands to a folder named `IBM Quantum Safe Explorer 2.3.3.2 Command Line Interface (CLI) - English` | Yes | Every reproducible scan in the lab, run through the skill's `qse-scan.sh` |
| **IDE extension** | `quantum-safe-explorer-2.3.3-2.vsix` | Optional | The visual tour in Module 1, section v. Without it, the lab runs entirely on the CLI |

---

## **vi. Install the Quantum Safe Explorer service and CLI**

The service is installed like any desktop application. The CLI is a folder of Java libraries with a launcher script, and it has to be run **once** by hand so that you can accept the QSE license. The skill's scan script refuses to run until that acceptance has been recorded, and the rules forbid Bob from accepting a license on your behalf. Follow the steps for your operating system.

=== "macOS"

    1. Double-click **`IBM Quantum Safe Explorer.pkg`** and complete the installer. When it finishes, the service starts and listens on **port 8000**. It writes its settings to `~/qs-explorer/` and its API key to `~/.quantum-safe/api-key.conf`; the helper `~/qs-explorer/get-api-key.sh` prints the key should an extension ever ask for it.

    ---

    2. Unzip the **CLI** archive somewhere permanent, such as your home folder or `~/Documents`. The archive expands to a folder named along the lines of `IBM Quantum Safe Explorer 2.3.3.2 Command Line Interface (CLI) - English`, with a `CLI` subfolder that holds `cli.sh` and a `lib/` directory. The setup script in section *x* searches your home, *Downloads*, *Desktop* and *Documents* folders for it, so any of those locations will do.

    ---

    3. Open **Terminal**, change into the `CLI` folder and run the launcher once with `-v`:

        ``` bash
        cd "<path to the extracted folder>/IBM Quantum Safe Explorer 2.3.3.2 Command Line Interface (CLI) - English/CLI"
        ./cli.sh -v
        ```

        The first run presents the license. Read it and accept it. The CLI records your acceptance in `~/qs-explorer/license/status.dat` and prints its version. Every later run, including the ones Bob makes through the skill, checks that file before it does anything else.

        !!! note "THE macOS JAVA STUB"
            `/usr/bin/java` on macOS is a stub that can hang, or pick an old JDK, when no full JDK is on the path. The CLI launcher uses whichever `java` it finds first. If `./cli.sh -v` hangs or complains about the Java version, install the JDK from section *vii* first, then come back and run the command again with `JAVA_HOME` pointing at it. The setup script later writes `JAVA_HOME` into the workspace's `qse.env`, so Bob's scans are not affected by the stub.

=== "Windows 11"

    1. Run the Windows installer for the **service** and complete it. The service starts and listens on **port 8000**. QSE keeps its settings in a `qs-explorer` folder under your user profile and its API key in `.quantum-safe\api-key.conf` beneath the same profile.

    ---

    2. Extract the **CLI** archive somewhere permanent, such as your user profile folder or `Documents`. Right-click the ZIP file and choose **Extract All...**. The archive expands to a folder named along the lines of `IBM Quantum Safe Explorer 2.3.3.2 Command Line Interface (CLI) - English`, with a `CLI` subfolder that holds `cli.sh` and a `lib\` directory.

    ---

    3. The skill's scripts are shell scripts, so on Windows they run under **Git Bash**, which installs with <a href="https://git-scm.com/downloads" target="_blank">Git for Windows</a>. Open **Git Bash**, change into the `CLI` folder and run the launcher once with `-v`:

        ``` bash
        cd "$HOME/Documents/IBM Quantum Safe Explorer 2.3.3.2 Command Line Interface (CLI) - English/CLI"
        ./cli.sh -v
        ```

        The first run presents the license. Read it and accept it. The CLI records your acceptance in a `qs-explorer\license\status.dat` file under your user profile and prints its version. Every later run, including the ones Bob makes through the skill, checks that file before it does anything else.

        !!! warning "VALIDATED ON macOS"
            The documented run of this lab was performed on macOS. The Windows steps are the equivalent commands under Git Bash, and the folder locations above are where QSE places its files on Windows according to its documentation. If a path differs on your machine, the one that matters to the lab is the license status file: the scan script looks for `~/qs-explorer/license/status.dat` relative to the Git Bash home folder, which is your Windows user profile.

!!! warning "NEVER LET BOB ACCEPT THE LICENSE"
    This is the one setup step that must be done by a person. The `quantum-safe-assessor-guardrails` rule tells Bob never to accept the QSE license on your behalf, and the scan script stops with a message if the acceptance is missing. If Bob ever offers to run `cli.sh` to "fix" that message, decline, and run it yourself.

---

## **vii. Install the toolchain**

The banking application builds with a bare JDK and no build tool, and the skill's scripts need Python 3 and a shell. The automotive and defense applications need their own toolchains, which you only have to install if you intend to complete the optional migrations in Module 3. Check what you have before installing anything:

| NEED | MINIMUM | WHY | CHECK |
| --- | --- | --- | --- |
| **JDK with `javac`** | **25** | The legacy banking code builds on JDK 21; the migrated code needs ML-KEM and ML-DSA from the JCA (JDK 24) and the `javax.crypto.KDF` HKDF API (JDK 25). The CLI itself runs on 17 or newer | `javac -version` |
| **Git** (with Git Bash on Windows) | 2.30 | The skill's `qse-scan.sh` and the applications' `build.sh` scripts are bash scripts | `git --version` |
| **Python 3** | 3.9 | The skill's `qse_summary.py`, `qse_gate.py` and `make_report.py` use the standard library only | `python3 --version` |
| **CMake + OpenSSL** *(optional)* | 3.20 + **OpenSSL 3.5** | ML-DSA, ML-KEM and the `X25519MLKEM768` hybrid group for the automotive migration | `openssl list -kem-algorithms` |
| **Python `cryptography`** *(optional)* | 3.12 + `cryptography` ≥ 46 | The `mlkem` and `mldsa` modules for the defense migration | `python3 -c "from cryptography.hazmat.primitives.asymmetric import mlkem"` |

---

1. Install a JDK 25 or newer if `javac -version` reports anything older, or nothing at all. Any full distribution works: Eclipse Temurin, Microsoft Build of OpenJDK or the Homebrew `openjdk` formula on macOS. A JRE is not enough, because the lab compiles the banking application.

    ??? quote "MAC OR LINUX"
        ``` bash
        brew install openjdk
        javac -version
        ```
        Homebrew installs the current release, which was OpenJDK 27 at the time of authoring. Note the install location it prints; the setup script in section *x* checks the standard Homebrew paths on its own.

    ??? quote "WINDOWS OS"
        ``` powershell
        winget install EclipseAdoptium.Temurin.25.JDK
        javac -version
        ```
        Open a new terminal after the install so that the updated `PATH` and `JAVA_HOME` take effect. If `javac` is still not found, the installer's *Set JAVA_HOME variable* and *Add to PATH* options were left unticked; re-run it with both selected.

---

2. Confirm Git and Python 3 are present with the checks in the table. On macOS both ship with the Xcode Command Line Tools; on Windows install <a href="https://git-scm.com/downloads" target="_blank">Git for Windows</a> and <a href="https://www.python.org/downloads/windows/" target="_blank">Python 3</a>, ticking *Add python.exe to PATH* during the Python install.

---

3. **Optional.** If you plan to complete the automotive and defense migrations in Module 3, install CMake with OpenSSL 3.5 or newer and a Python `cryptography` 46 or newer now, while you are already in the terminal. Module 3 repeats the checks before the first edit, and Bob will stop and tell you what is missing, so nothing is lost by deferring this.

    ??? quote "MAC OR LINUX"
        ``` bash
        brew install cmake openssl@3
        openssl list -kem-algorithms
        python3 -m pip install --upgrade "cryptography>=46"
        ```

    ??? quote "WINDOWS OS"
        OpenSSL 3.5 on Windows requires a C++ compiler and a binary distribution of OpenSSL alongside CMake, which is a larger undertaking than this lab assumes. The automotive migration is optional; Windows participants who want it are better served by a Linux virtual machine or WSL with the packages above.

---

## **viii. Install the Quantum Safe Explorer extension in Bob (optional)**

The IDE extension is used in a single optional section of Module 1, where it gives you the developer's view of a scan: one command, a results panel and findings opened at their line in the code. Everything else in the lab runs on the CLI, so skip this section if you did not download the `.vsix` file.

---

1. In Bob IDE, open the **Extensions** view (++ctrl+shift+x++ on Windows, ++cmd+shift+x++ on macOS). Click the **`...`** menu at the top of the view and choose **Install from VSIX...**, then select `quantum-safe-explorer-2.3.3-2.vsix`.

    !!! note "TWO BOB BUILDS, TWO EXTENSION FOLDERS"
        **IBM Bob** and **IBM Bob - Insiders** keep separate extension folders. Install the extension in the build you will use for the lab, or the commands below will not appear.

---

2. Confirm the install. Open the command palette (++ctrl+shift+p++ or ++cmd+shift+p++) and type **`Quantum Safe`**. Two commands appear: **Quantum Safe Explorer: Scan API Discovery** and **Quantum Safe Explorer: Scan Cryptography Analysis**. There is no right-click menu entry; the command palette is the only way in.

    ![](_attachments/bob-qse-command-palette.png){ width="600" }

    If the commands are missing, check that the service from section *vi* is running on port 8000, that the folder you have open is trusted (restricted mode blocks scans), and run **Developer: Reload Window** from the command palette.

---

## **ix. Download the lab assets**

!!! success "PREREQUISITES"

    **You should have the following in place before starting this section:**

    - **IBM Bob IDE** — installed and authenticated (from your registration path)
    - **IBM Quantum Safe Explorer** — the service running and the CLI license accepted (<a href="#vi-install-the-quantum-safe-explorer-service-and-cli">section vi</a>)
    - **JDK 25+, Git and Python 3** — installed and on your path (<a href="#vii-install-the-toolchain">section vii</a>)

With the tooling in place, the last piece of setup is the lab package. It holds the three client applications and the IBM Quantum Safe Toolkit assets that configure Bob, together with the setup script that assembles them into a workspace and a reference solution to compare your work against. It arrives as a ZIP file from IBM Seismic.

---

1. Download the **Quantum Safe Readiness and Remediation** lab assets from IBM Seismic:

    !!! warning ""
        **URL: <a href="https://ibm.seismic.com/Link/Content/QUANTUM-SAFE-LAB-ASSETS" target="_blank">https://ibm.seismic.com/Link/Content/QUANTUM-SAFE-LAB-ASSETS</a>**

    Extract the ZIP file into your home (user-profile) folder, so that the extracted `quantum-safe-lab-assets` folder sits directly beneath it. On Windows, right-click the file and choose **Extract All...**; on macOS, double-click it.

---

2. Take a moment to look at what arrived. Nothing in it needs to be edited by hand:

    ```
    quantum-safe-lab-assets/
    ├── setup-workspace.sh         creates your workspace (macOS, Linux, Git Bash)
    ├── setup-workspace.ps1        the same, from Windows PowerShell
    ├── client-codebase/           the three vulnerable applications: your starting point
    │   ├── aurelia-payments/          Java 21+ · ./build.sh test
    │   ├── velora-ota-gateway/        C++17 / CMake / OpenSSL 3 · ./build.sh test
    │   └── sentinel-tactical-messaging/  Python · python -m unittest discover -s tests
    ├── bob-assets/                the IBM Quantum Safe Toolkit, as published on the CE Bob Marketplace
    │   ├── SKILLS/quantum-safe-migration/
    │   ├── Rules/quantum-safe-coding/  …-assessor-guardrails/  …-remediator-guardrails/
    │   ├── Modes/quantum-safe-assessor/  quantum-safe-remediator/
    │   └── Collections/IBM-Quantum-Safe-Toolkit/
    └── reference-solution/        a checkpoint to compare against, never a shortcut
        ├── remediated/                the three applications after migration (tests: 16 · 15 · 14 green)
        ├── results/before|after/      real QSE 2.3.3.2 output, summaries, the gate and the HTML report
        ├── qse-exceptions.json        the exception register
        └── apps.json                  the business context for Mosca's inequality
    ```

    !!! info "THE TOOLKIT IS ALSO ON THE CE BOB MARKETPLACE"
        The six assets under `bob-assets/` are copies of the **IBM Quantum Safe Toolkit** collection published on the CE Bob Marketplace (<a href="https://ibm.biz/get-bob-ce-marketplace" target="_blank">https://ibm.biz/get-bob-ce-marketplace</a>, search `quantum-safe`). The lab bundles them so that no Marketplace or GitHub Enterprise access is needed to complete the course, and so that everyone runs the same version. If you already use the Marketplace, installing the collection into another project gives you the same modes, rules and skill there.

---

## **x. Create the lab workspace**

The setup script copies the three applications into a fresh folder, lays the toolkit out under `.bob/` the way Bob reads a workspace, and records where it found the QSE CLI and the JDK. It deliberately leaves the reference solution behind, so that Bob cannot read the answers while you work.

---

1. Run the script for your operating system. By default it creates `qse-lab-workspace` in your home folder; pass another path as the first argument if you prefer a different location.

    ??? quote "MAC OR LINUX"
        ``` bash
        cd ~/quantum-safe-lab-assets
        ./setup-workspace.sh
        ```

    ??? quote "WINDOWS OS (POWERSHELL)"
        ``` powershell
        cd "$HOME\quantum-safe-lab-assets"
        Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
        .\setup-workspace.ps1
        ```
        The execution-policy line applies to this PowerShell window only and lets the unsigned script run. Git Bash users can run `./setup-workspace.sh` instead, as on macOS.

    The script prints a short report when it finishes:

    ```
    Workspace ready: /Users/you/qse-lab-workspace
      apps      : aurelia-payments sentinel-tactical-messaging velora-ota-gateway
      Bob       : .bob/ assembled from the IBM Quantum Safe Toolkit in .../bob-assets
      QSE CLI   : /Users/you/Documents/IBM Quantum Safe Explorer 2.3.3.2 Command Line Interface (CLI) - English/CLI
      JDK 25+   : /opt/homebrew/opt/openjdk/libexec/openjdk.jdk/Contents/Home
    ```

    !!! warning "IF A LINE READS *NOT FOUND*"
        The script searches the usual places for the CLI and for a JDK 25 or newer, and it writes what it finds into `qse-lab-workspace/qse.env`. If either line reads `NOT FOUND`, open `qse.env` in any editor and set the path by hand, in the form the file already shows: `export QSE_CLI_HOME=...` pointing at the `CLI` folder that contains `cli.sh` and `lib/`, and `export JAVA_HOME=...` pointing at the JDK home. The skill's scan script reads this file before every scan.

---

2. What the script built, for reference:

    | PATH | CONTENTS |
    | --- | --- |
    | `aurelia-payments/`, `velora-ota-gateway/`, `sentinel-tactical-messaging/` | The three client applications, build outputs removed |
    | `.bob/custom_modes.yaml` | Both custom modes under one `customModes:` list |
    | `.bob/rules/quantum-safe-coding.md` | The rule that applies in every mode |
    | `.bob/rules-quantum-safe-assessor/`, `.bob/rules-quantum-safe-remediator/` | The two mode-scoped rules |
    | `.bob/skills/quantum-safe-migration/` | The skill, its references, its assets and its four scripts |
    | `qse.env` | `QSE_CLI_HOME` and `JAVA_HOME`, read by `qse-scan.sh` |
    | `.gitignore` | Keeps build outputs, virtual environments and scan archives out of any repository you later create |

---

3. Open the workspace in Bob. In Bob IDE, click the **Explorer** tab (++ctrl+shift+e++ or ++cmd+shift+e++), click **Open Folder** and select `qse-lab-workspace` in your home folder. When prompted, click **"Yes, I trust the authors"**. Bob reads `.bob/` when the window opens, which is why the folder is opened after the script has run.

    !!! note "ALREADY HAD THE FOLDER OPEN?"
        If the workspace was open in Bob while the script ran, Bob has not yet read the new `.bob/` folder. Run **Developer: Reload Window** from the command palette, then continue.

---

## **xi. Confirm Bob sees the toolkit**

One prompt tells you whether the configuration landed. It also gives you a first look at how Bob describes the modes and the rule it is about to work under.

---

1. In the Agentic Sidebar, start a new task and send the following prompt. The built-in *Agent* mode is fine for this check:

    ``` text
    Which custom modes, rules and skills are active in this workspace? Summarize what the quantum-safe-migration skill covers and list its scripts.
    ```

    You are ready when Bob names **🔐 Quantum-Safe Assessor** and **🛡️ Quantum-Safe Remediator**, the `quantum-safe-coding` rule and the skill's four scripts. In the documented run, Bob answered with a table of the two modes and their slugs, followed by the rule and its key constraints:

    ![](_attachments/bob-preflight-modes-rules.png){ width="700" }

    …and then listed the skill's scripts, references and assets:

    ![](_attachments/bob-preflight-scripts.png){ width="700" }

---

2. The same facts are visible in **Bob Settings** (the gear icon in the Bob panel). Under **Modes**, the two quantum-safe modes appear next to the built-in *Agent*, *Plan* and *Ask* modes, each with the scope **Workspace**:

    ![](_attachments/bob-settings-modes.png){ width="700" }

    Under **Skills**, search for `quantum`. The `quantum-safe-migration` skill is listed with the scope **Workspace** and the status **Active**:

    ![](_attachments/bob-settings-skill.png){ width="700" }

    !!! warning "MODES OR SKILL MISSING?"
        Bob reads `.bob/` only when the window opens. Run **Developer: Reload Window** from the command palette and check again. If the modes are still absent, confirm that `qse-lab-workspace/.bob/custom_modes.yaml` exists and begins with `customModes:`; the setup script prints an error and stops if any toolkit asset was missing when it ran.

---

## **xii. You're ready to proceed**

!!! success ""
    **Setup is complete.** At this point you should have:

    - An authenticated IBM Bob account, bound to your entitlement
    - The IBM Quantum Safe Explorer service running on port 8000 and the CLI license accepted
    - A JDK 25 or newer, Git and Python 3 on your path, with the optional toolchains installed if you intend to complete the optional migrations
    - The `qse-lab-workspace` folder open and trusted in Bob IDE, with `qse.env` pointing at the CLI and the JDK
    - Bob naming the two quantum-safe modes, the `quantum-safe-coding` rule and the skill's four scripts when asked

Continue to **[Module 1 | Discover](1-1.md){:target="_blank"}**, where Bob reads the three applications before a single scan runs, builds the baseline, scans all three reproducibly through the skill and then finds the weaknesses the scanner missed.

---
