# Atlântica Gestão de Ativos (SimpleRisk)

# 1. **Project Overview**

This project focuses on building an asset-based risk register for a fictional Portuguese organisation, Atlântica Gestão de Ativos, using SimpleRisk as the main risk management platform.

This is my second hands-on Governance, Risk and Compliance (GRC) project. My first one, [Verian Capital - ISO 27001](https://github.com/hushedSignal/GRC-Portfolio-Projects/tree/123d2d2b3cbfd7c2d2845d8d6352ca9ec4736bd5/Verian%20Capital%20\(ISO%2027001\)), was a broader ISO 27001 readiness exercise in CISO Assistant. This time I wanted to go deeper on one specific part of the lifecycle: the risk register, and in particular how to write clear risk scenarios that link back to the organisation's assets.

The project uses SimpleRisk to organise assets and document risks. An Excel workbook accompanies the project with the asset inventory, the risk scenarios and the risk matrix.

> **Disclaimer:** Atlântica Gestão de Ativos, S.A. is a fictional company. All assets, IP addresses, values and scenarios are invented for learning and portfolio purposes.

# 2. **Company Profile & Scenario**

| Field                | Details                                                                                   |
|:-------------------- | ----------------------------------------------------------------------------------------- |
| Headquarters         | Lisbon, single office, with an on-premises server room                                    |
| Sector               | Fund management and investment advisory                                                   |
| Size                 | Approximately 80 employees                                                                |
| Regulatory framework | GDPR, DORA, NIS2 and CMVM supervision (the Portuguese securities regulator)               |
| IT model             | Hybrid (on-premises infrastructure + Azure + Microsoft 365), with partially outsourced IT |

# 3. **Scope & Objectives**

The objective is to:

- Build an asset inventory with C.I.A. ratings and estimated monetary value.
- Identify risk scenarios linked to those assets.
- Score and prioritise the risks in a risk register.
- Practise writing clear risk descriptions, using the structure *cause → event → consequence*.

The scope covers the Lisbon office and the 15 assets listed in the inventory.

# 4. **Methodology & Frameworks**

I followed an asset → risk evaluation approach, the same one I used in my first project:

1. List the assets and rate each one for confidentiality, integrity and availability.

2. For each asset, think about what could go wrong (threat) and what makes it possible here (vulnerability).

3. Write each risk as a scenario, and group assets that share the same scenario instead of repeating it.

4. Score each scenario with likelihood and impact on a 1-5 scale, and multiply them to get the risk value.

The scenarios are classified by threat type: Adversary, Non-Adversary, Accidental and Natural. The structure of the scenarios is influenced by NIST SP 800-30 and ISO/IEC 27005.

### Scoring scale

| Score | Likelihood             | Financial       | Operational                    | Legal                                                      | Reputation                       |
|:-----:| ---------------------- | --------------- | ------------------------------ | ---------------------------------------------------------- | -------------------------------- |
| 5     | Monthly or more        | > €2M           | > 1 day                        | Major DORA incident, large GDPR fine, licence at risk      | Mass client loss                 |
| 4     | Several times per year | €500k - €2M     | 8h - 24h, client services down | Formal investigation, fine likely                          | Key clients lost, press coverage |
| 3     | Around once per year   | €100k - €500k   | 4-8h, outage of a key system   | Must notify the CNPD / sector regulator, no sanction expected | Some clients affected         |
| 2     | Once every 2-5 years   | €10k - €100k    | 1-4h, workaround exists        | Internal policy breach, no reporting                       | A few complaints                 |
| 1     | Not expected for the next year | < €10k  | < 1h outage, non-critical system | None                                                     | No client noticed                |

The risk value (likelihood × impact) maps to these levels:

| Risk value | Level    |
|:----------:| -------- |
| 16 - 20    | Critical |
| 11 - 15    | High     |
| 6 - 10     | Medium   |

# 5. **Tools & Technologies**

- **SimpleRisk Core**, self-hosted in a Docker container.
- **VMware Workstation**, running Debian.
- **LibreOffice** for the working workbook and the documents.

# 6. **Asset Inventory**

The inventory has 15 assets, grouped into infrastructure, applications, data, people and third parties, and facilities. Each asset has:

- C.I.A. rating (Low, Medium, High or N/A)
- Assigned team
- IP address (where applicable)
- Estimated value in USD

The 14 valued assets add up to an estimated **$1,958,000**. The highest-value ones are the Portfolio Management Platform ($500,000), the Customer Database ($400,000) and the Contracts and Financial Documentation ($250,000). The office and server room has no monetary value assigned.

In SimpleRisk, the C.I.A. rating appears as the FIPS categorization and a weighted score, and the estimated value is entered as a valuation range.

Asset list on SimpleRisk:
![Asset List](./Screenshots/Asset%20List.png)
Asset details on SimpleRisk:
![Asset details](./Screenshots/Asset%20details.png)

Full details:
[Asset Inventory](./Documents/Asset%20Inventory%20(C.I.A.%20Breakdown).xlsx)

# 7. **Risk Assessment**

I identified 15 risk scenarios using the asset → risk approach. The list is not exhaustive, as I kept it small on purpose. The scenarios cover ransomware, phishing, DDoS, privileged account compromise, insider misuse, cloud misconfiguration, third-party dependency, regulatory reporting, physical access, hardware failure and natural disasters.

In the Excel workbook, each scenario has a short title that describes the risk, its type, the vulnerability, a description (cause, event and consequence) and the affected assets. In SimpleRisk, the **Subject** field holds the vulnerability and the **Risk Assessment** field holds the description. I also linked each risk to the affected assets and to SimpleRisk's built-in risk and threat catalogues.

Risk list on SimpleRisk:
![Review Risk](./Screenshots/Review%20Risk.png)

Example:

 - **Risk (Excel):** Ransomware
 - **Subject / vulnerability (SimpleRisk):** All servers are online; no offline or immutable backup.
 - **Description:** Due to the lack of offline backups, a ransomware attack by a malicious actor can encrypt all servers and backups, making business data inaccessible, halting operations and possibly triggering a GDPR personal data breach and a DORA major incident.
 - **Affected assets:** File server (Windows Server), Database server, Backup server, Portfolios manager platform, Client Database, Contracts and financial documents
 - **Catalogue mapping:** R-BC-4 (risk) and MT-2 (threat)
 - **Score:** likelihood 3 × impact 5 = 15 (High)

![Risk Scenarios](./Screenshots/Submit%20risk.png)

# 8. **Risk Register**

Each risk was scored in the Excel workbook with the likelihood and impact scales from section 4.

| ID | Risk                                         | Type          | L | I | Value | Level    |
|:--:| -------------------------------------------- | ------------- |:-:|:-:|:-----:| -------- |
| 11 | Exploitation of unpatched vulnerabilities    | Adversary     | 4 | 4 | 16    | Critical |
| 1  | Ransomware                                   | Adversary     | 3 | 5 | 15    | High     |
| 7  | Privileged account compromise                | Adversary     | 3 | 5 | 15    | High     |
| 2  | Phishing                                     | Adversary     | 4 | 3 | 12    | High     |
| 4  | Weak firewall                                | Accidental    | 3 | 4 | 12    | High     |
| 6  | Third-party dependency                       | Non-Adversary | 3 | 4 | 12    | High     |
| 8  | Data loss or leak due to wrong classification | Non-Adversary | 4 | 3 | 12    | High     |
| 10 | Insider misuse of access                     | Adversary     | 3 | 4 | 12    | High     |
| 12 | Cloud misconfiguration                       | Accidental    | 3 | 4 | 12    | High     |
| 13 | Late incident detection and reporting failure | Non-Adversary | 3 | 4 | 12    | High     |
| 3  | Vulnerable laptops (BYOD)                    | Non-Adversary | 3 | 3 | 9     | Medium   |
| 5  | DDoS                                         | Adversary     | 3 | 3 | 9     | Medium   |
| 14 | Critical hardware or power failure           | Non-Adversary | 3 | 3 | 9     | Medium   |
| 9  | Extreme weather / natural disaster           | Natural       | 2 | 4 | 8     | Medium   |
| 15 | Unauthorised physical access                 | Adversary     | 2 | 3 | 6     | Medium   |

The 15 risks are distributed as follows: 1 Critical, 9 High and 5 Medium, with none in the Low range.

Risk matrix (number of risks per likelihood and impact):

| Likelihood \ Impact | 1 | 2 | 3 | 4 | 5 |
|:-------------------:|:-:|:-:|:-:|:-:|:-:|
| **5**               | 0 | 0 | 0 | 0 | 0 |
| **4**               | 0 | 0 | 2 | 1 | 0 |
| **3**               | 0 | 0 | 3 | 5 | 2 |
| **2**               | 0 | 0 | 1 | 1 | 0 |
| **1**               | 0 | 0 | 0 | 0 | 0 |

The full register, including vulnerabilities, descriptions and affected assets, is in the workbook: [Risk Scenarios](./Documents/Asset%20Inventory%20(C.I.A.%20Breakdown).xlsx)

On SimpleRisk:
![Risk Dashboard](./Screenshots/Risk%20Dashboard.png)

# 9. **Key Findings**

- **Most exposed assets:** the Portfolio Management Platform and the Customer Database appear in 7 scenarios each, followed by Microsoft 365 (6). These are also among the highest-value assets, so incidents there combine high likelihood of exposure with high impact.
- **Highest risk:** exploitation of unpatched vulnerabilities (16, Critical) in the internet-facing applications, because there is no vulnerability scanning or penetration testing.
- **Ransomware and privileged account compromise** both score 15 with an impact of 5. Both have simple controls that are currently missing: offline or immutable backups and MFA on privileged accounts.
- **Most risks come from missing controls and processes**, not from sophisticated attacks: no phishing training, no access reviews, no data classification policy, no logging or incident response plan. 7 of the 15 scenarios are adversary-driven and 5 are non-adversary.
- **Regulatory exposure** is visible in several scenarios (GDPR, DORA and NIS2 reporting deadlines), which fits the company profile.

# 10. **Tool Notes: SimpleRisk Core**

I liked SimpleRisk's interface. It is clean and easy to navigate, and adding assets, submitting risks and reviewing them was straightforward.

However, SimpleRisk Core has many locked features, and I was disappointed to find the program so limited. Two examples I came across were the global search and the dashboard layout editing, both shown as locked, and the platform keeps asking to register the instance with a license key.

Because of these limits, I kept the full asset inventory, the scoring scales and the scenario breakdown in the Excel workbook alongside SimpleRisk. Compared with CISO Assistant, which I used in my first project, SimpleRisk Core felt less complete for the same kind of work.

# 11. **Results & Conclusions**

### 11.1 Project Results

Work completed:

- Created an asset inventory with C.I.A. ratings, teams, IP addresses and estimated values.
- Developed 15 risk scenarios using an asset-to-risk approach, each with its vulnerability.
- Linked the scenarios to the affected assets.
- Defined 1-5 likelihood and impact scales and scored every risk.
- Documented the work in SimpleRisk and in an Excel workbook.

### 11.2 Lessons Learned

- A risk title should describe an event, not just a category or a vulnerability.
- Writing the vulnerability separately makes a risk easier to defend and to treat.
- One scenario can affect several assets, so grouping them avoids duplicated risks.
- Defining the scoring scales first makes the scores easier to justify.

### 11.3 Next Steps

- Plan mitigation for the risks in SimpleRisk, starting with the Critical and High ones. The 15 risks still need mitigation and review.
- Define the residual risk after treatment.
- Map the risks to controls, for example ISO/IEC 27001 Annex A.

### 11.4 Final Thoughts

This project was a chance to focus on the part I found hardest in my first project: writing risk scenarios. It does not represent a complete risk assessment, but it helped me practise turning assets and vulnerabilities into clear, defensible risks.
