<!-- toc-page -->
<style>
  /* Hide the ToC on its own standalone site page (screen), but keep it
     visible inside the combined print page (#print-site-page) so it can
     render into the PDF. Never touches .md-main__inner or the site chrome. */
  @media screen {
    .toc-page { display: none; }
    #print-site-page .toc-page { display: block; }
  }
  /* Keep the ToC's own group headers flowing on one page in print,
     without re-paginating h2 headings anywhere else in the document. */
  @media print {
    .toc-page h2 { page-break-before: auto !important; }
  }
</style>

<div class="toc-page" markdown>

# **Table of Contents**

## [Introduction](index.md)

- [1. Post-quantum readiness has a deadline](index.md#i-post-quantum-readiness-has-a-deadline)
- [2. What is IBM Bob?](index.md#ii-what-is-ibm-bob)
- [3. What IBM Quantum Safe Explorer adds](index.md#iii-what-ibm-quantum-safe-explorer-adds)
- [4. How Bob is configured for this lab](index.md#iv-how-bob-is-configured-for-this-lab)
- [5. The environment: three client applications](index.md#v-the-environment-three-client-applications)
- [6. Lab objectives](index.md#vi-lab-objectives)
- [7. Lab prerequisites](index.md#vii-lab-prerequisites)
- [8. Next steps](index.md#viii-next-steps)

## [Registration and Setup](setup.md)

- [1. Before you begin](setup.md#i-before-you-begin)
- [2. Choosing how to access Bob](setup.md#ii-choosing-how-to-access-bob)
- [3. IBMers: Internal registration](setup.md#iii-ibmers-internal-registration)
- [4. Business Partners: IBM Technology Zone entitlement](setup.md#iv-business-partners-ibm-technology-zone-entitlement)
- [5. Obtain IBM Quantum Safe Explorer](setup.md#v-obtain-ibm-quantum-safe-explorer)
- [6. Install the Quantum Safe Explorer service and CLI](setup.md#vi-install-the-quantum-safe-explorer-service-and-cli)
- [7. Install the toolchain](setup.md#vii-install-the-toolchain)
- [8. Install the Quantum Safe Explorer extension in Bob (optional)](setup.md#viii-install-the-quantum-safe-explorer-extension-in-bob-optional)
- [9. Download the lab assets](setup.md#ix-download-the-lab-assets)
- [10. Create the lab workspace](setup.md#x-create-the-lab-workspace)
- [11. Confirm Bob sees the toolkit](setup.md#xi-confirm-bob-sees-the-toolkit)
- [12. You're ready to proceed](setup.md#xii-youre-ready-to-proceed)

## [Discover - Cryptographic Discovery Across Three Codebases](1-1.md)

- [1. Where a post-quantum migration begins](1-1.md#i-where-a-post-quantum-migration-begins)
- [2. Why this matters](1-1.md#ii-why-this-matters)
- [3. Discovering cryptography with IBM Bob](1-1.md#iii-discovering-cryptography-with-ibm-bob)
- [4. Meeting the client estate before you scan it](1-1.md#iv-meeting-the-client-estate-before-you-scan-it)
- [5. Scanning from the IDE with the Quantum Safe Explorer extension (optional)](1-1.md#v-scanning-from-the-ide-with-the-quantum-safe-explorer-extension-optional)
- [6. Reproducible scans through the skill](1-1.md#vi-reproducible-scans-through-the-skill)
- [7. Reading the labels like an assessor](1-1.md#vii-reading-the-labels-like-an-assessor)
- [8. Finding what the scanner missed](1-1.md#viii-finding-what-the-scanner-missed)
- [9. Key takeaways](1-1.md#ix-key-takeaways)

## [Assess - From Findings to a Priority Order](2-1.md)

- [1. From inventory to decision](2-1.md#i-from-inventory-to-decision)
- [2. Why this matters](2-1.md#ii-why-this-matters)
- [3. Assessing the estate with IBM Bob](2-1.md#iii-assessing-the-estate-with-ibm-bob)
- [4. Triaging into two buckets](2-1.md#iv-triaging-into-two-buckets)
- [5. Asking the questions the scanner cannot answer](2-1.md#v-asking-the-questions-the-scanner-cannot-answer)
- [6. Ranking the applications with Mosca's inequality](2-1.md#vi-ranking-the-applications-with-moscas-inequality)
- [7. Proposing exceptions](2-1.md#vii-proposing-exceptions)
- [8. Generating the readiness report](2-1.md#viii-generating-the-readiness-report)
- [9. Key takeaways](2-1.md#ix-key-takeaways)

## [Remediate - Migrating Aurelia Payments to ML-KEM and ML-DSA](3-1.md)

- [1. From priority order to changed code](3-1.md#i-from-priority-order-to-changed-code)
- [2. Why this matters](3-1.md#ii-why-this-matters)
- [3. Remediating with IBM Bob](3-1.md#iii-remediating-with-ibm-bob)
- [4. Verifying the runtime before you promise anything](3-1.md#iv-verifying-the-runtime-before-you-promise-anything)
- [5. Planning the banking migration](3-1.md#v-planning-the-banking-migration)
- [6. Implementing one concern at a time](3-1.md#vi-implementing-one-concern-at-a-time)
- [7. Rescanning and reading the result](3-1.md#vii-rescanning-and-reading-the-result)
- [8. Key takeaways](3-1.md#viii-key-takeaways)

## [Remediate (optional) - The Automotive and Defense Migrations](3-2.md)

- [1. Two more runtimes, two more profiles](3-2.md#i-two-more-runtimes-two-more-profiles)
- [2. Why this matters](3-2.md#ii-why-this-matters)
- [3. Automotive: velora-ota-gateway (C++ and OpenSSL 3.5+)](3-2.md#iii-automotive-velora-ota-gateway-c-and-openssl-35)
- [4. Defense: sentinel-tactical-messaging (Python and CNSA 2.0)](3-2.md#iv-defense-sentinel-tactical-messaging-python-and-cnsa-20)
- [5. Before and after across all three](3-2.md#v-before-and-after-across-all-three)
- [6. Key takeaways](3-2.md#vi-key-takeaways)

## [Govern - Keeping the Estate Quantum-Safe](4-1.md)

- [1. From a migrated application to a governed one](4-1.md#i-from-a-migrated-application-to-a-governed-one)
- [2. Why this matters](4-1.md#ii-why-this-matters)
- [3. Governing with IBM Bob](4-1.md#iii-governing-with-ibm-bob)
- [4. Writing the exception register](4-1.md#iv-writing-the-exception-register)
- [5. Running the quantum-safe gate](4-1.md#v-running-the-quantum-safe-gate)
- [6. Proving the guardrail on Bob itself](4-1.md#vi-proving-the-guardrail-on-bob-itself)
- [7. Wiring the gate into CI (optional)](4-1.md#vii-wiring-the-gate-into-ci-optional)
- [8. Key takeaways](4-1.md#viii-key-takeaways)
- [9. Earn accreditation](4-1.md#ix-earn-accreditation)
- [10. Congratulations](4-1.md#x-congratulations)

</div>
