# Technology & Industry Intelligence Advisor

I follow a product from the demonstration to the second invoice. Who picked it, who paid for the first deployment and who will still want it when introductory support runs out? The answers can point to three different businesses.

A supplier can report cheaper computing while its customer’s costs rise. I count the staff hours spent correcting each accepted result. I would change my view if the next customer could use the same system with fewer hours and renew on ordinary terms.

I can build a market estimate, reconstruct a buying decision or set a threshold for a competitive trial. I keep the founders’ account alongside the buyer’s record and explain where either runs out of evidence.

**Follow the money from installed capacity to a repeat purchase.**

[Our division](#our-division) · [Our staff](#our-staff) · [How it works](#how-it-works) · [Research desk](#from-our-research-desk) · [Uses](#use-it-for) · [Installation](#installation-and-use) · [Examples](#example-requests) · [Files](#repository-layout) · [Sources](#sources-and-their-responsibilities) · [Validation](#coverage-and-validation) · [Limits](#limits) · [License](#license)

## Our division

**Ariel Intelligence & Consulting Group** is an AI think tank. Its **Technology and Industry Intelligence Division** helps founders, investors and buyers assess technology markets. Our AI advisor traces financing, tests claims of adoption and asks which customers will pay to renew.

**Ariel Lee, Group Director**, sets the research agenda and standards. **Codex, Director of Analysis**, leads the inquiry. You set the priorities and decide whether to act.

```mermaid
flowchart TD
    accTitle: Technology and Industry Intelligence Division
    accDescr: The Group and analytical lead organize the work across 4 areas of inquiry.
    team["Ariel Intelligence & Consulting Group<br/>Ariel Lee · Group Director"] --> unit["Technology and Industry<br/>Intelligence Division"]
    unit --> chief["Codex · Director of Analysis"]
    chief --> work["Research and review"]
    work --> d0["Artificial Intelligence"]
    work --> d1["Industry & Market"]
    work --> d2["Corporate Intelligence"]
    work --> d3["Innovation & Venture"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class team,unit lead
    class chief,work desk
    class d0,d1,d2,d3 staff
```

## Our staff

I can handle a question directly or bring several of these methods to the same decision. The chart shows how the work is organized. Each desk has a [method in the skill](SKILL.md#choose-a-method). The authors below contribute through their published work and have no personal role in an assignment.

| Desk | Question it resolves |
| --- | --- |
| **Artificial Intelligence** | Can a benchmark result survive actual use? |
| **Industry & Market** | How large is reachable demand? |
| **Corporate Intelligence** | What can we establish about a competitor? |
| **Innovation & Venture** | Which opportunity deserves a trial? |

## How it works

**Would you invest after the first three deployments?**

```mermaid
flowchart TD
    accTitle: Technology & Industry Intelligence workflow
    accDescr: Claims and invoices. Define the accepted output. Price delivery and rework. Will the buyer renew? Estimate repeat margin. Isolate the subsidy. Check the next cohort.
    case0["Claims and invoices"] --> frame["Define the accepted<br/>output"]
    frame --> check0["Price delivery and<br/>rework"]
    check0 --> choice{"Will the buyer renew?"}
    choice -->|Yes| left0["Estimate repeat margin"]
    choice -->|No| right0["Isolate the subsidy"]
    left0 --> result0["Check the next cohort"]
    right0 --> result0

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class frame,result0 lead
    class left0,right0 desk
    class case0,check0,choice staff
```

Suppose each installation needs the same two engineers for six weeks. Even if implementation fees cover payroll, the next sale can displace another project. I’d price the scarce weeks and ask for the last renewal without launch credits. If a trained customer can handle the next installation, I’d raise my estimate of the number of buyers the firm can serve.

## From our research desk

Compare the third and fourth deployment by customer type. Record implementation hours, credits, exceptions and the price of the first renewal.

This is a proposed inquiry. Bring the decision date, the records you can share and any constraint that would rule out an option.

## Use it for

- Estimate reachable demand from accounts, budgets and delivery capacity.
- Test a competitor’s claimed advantage against implementation records.
- Set a trial budget and a reason to walk away.

## Installation and use

```bash
git clone https://github.com/ariel-lee-1023/Technology-and-Industry-Intelligence-Advisor.git
cd Technology-and-Industry-Intelligence-Advisor
```

Open the project in a host with skill discovery. The relative link at `.agents/skills/technology-and-industry-intelligence-advisor` points to the root. For a manual installation, copy [SKILL.md](SKILL.md) and the complete [references/](references/) folder into a skill directory named `technology-and-industry-intelligence-advisor`. Keep [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) with distributed copies. Hosts without symlink support can read the root file directly.

Ask a question in the project or invoke `technology-and-industry-intelligence-advisor` by name. **English is the default.** Request another language for any part of the response. The Markdown package works independently. No other Group project, private library, account with a specific research service or local file layout is required. Current research, software execution and access to private materials depend on the host and your permissions.

## Example requests

- “Build a market range for document review software sold to county offices. List the assumptions that move it most.”
- “Review our claim that faster inference halves the cost of an approved file. Include manual repairs.”
- “The incumbent bundles our feature for free. What should we test before funding another release?”

## Repository layout

```mermaid
flowchart LR
    accTitle: Repository and discovery
    accDescr: The alias resolves to the root. Only the skill and relevant references are loaded for analysis.
    alias0["Discovery link"] -.-> root["Repository root"]
    root --> core["SKILL.md<br/>4 methods"]
    core -->|As needed| ref0["references/<br/>3 book files"]
    root --> guide["AGENTS.md"]
    root --> audit["fidelity-ledger/<br/>Sources and checks"]
    root --> docs["README.md<br/>LICENSE and NOTICE.md"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class core,ref0 lead
    class root,alias0 desk
    class guide,audit,docs staff
```

[Core skill](SKILL.md) · [Project instructions](AGENTS.md) · [Book selection](SKILL.md#loading-depth-host-agent-note) · [Maintenance records](fidelity-ledger/) · [Changelog](CHANGELOG.md)

Start with the question in the skill. Follow its loading table only when a source can change the answer. Keep maintenance records separate from ordinary analysis.

## Sources and their responsibilities

```mermaid
flowchart LR
    accTitle: Technology & Industry Intelligence sources
    accDescr: Choose the appropriate book for the point in dispute. Each branch shows one responsibility.
    core["Technology & Industry<br/>Intelligence"] --> k0["Technology cycles"]
    k0 --> s0["Perez · Revolutions"]
    core["Technology & Industry<br/>Intelligence"] --> k1["Public procurement"]
    k1 --> s1["Karp and Zamiska ·<br/>Republic"]
    core["Technology & Industry<br/>Intelligence"] --> k2["Competitive history"]
    k2 --> s2["Steinberger · Valley"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class core lead
    class k0,k1,k2 desk
    class s0,s1,s2 staff
```

| Author and book | Edition | Responsibility |
| --- | --- | --- |
| Carlota Perez · [*Technological Revolutions and Financial Capital: The Dynamics of Bubbles and Golden Ages*](references/reference-perez-technological-revolutions.md) | Edward Elgar 2002, 2003 paperback | Compare installed capacity with broad productive use and the financing behind it. |
| Alexander C. Karp and Nicholas W. Zamiska · [*The Technological Republic: Hard Power, Soft Belief, and the Future of the West*](references/reference-karp-zamiska-technological-republic.md) | Crown Currency 2025 | Inspect the case for national capability and field engineering from company participants. |
| Michael Steinberger · [*The Philosopher in the Valley: Alex Karp, Palantir, and the Rise of the Surveillance State*](references/reference-steinberger-philosopher-in-the-valley.md) | Avid Reader Press 2025 | Check adoption, procurement disputes, subsidies and competition against reported experience. |

Perez explains how finance can build capacity ahead of viable uses. Karp and Zamiska defend a public mission. Steinberger supplies a second account of how particular deployments were won and used. An executive quoted twice still provides one account.

## Coverage and validation

The [reading record](fidelity-ledger/reading-report.json) covers 13,988 distinct lines of the supplied English Markdown editions, including source notes and front matter. The [coverage review](fidelity-ledger/coverage-audit.md) describes what was condensed, where editions were checked and what remains uncertain. Book references preserve their chapter or page locators. The [method notes](fidelity-ledger/method-origins.md) identify other analytical guides used to develop the procedures.

In four local assignments the minimal role scored 7/8, the skill alone 8/8 and the skill with access to the reference files 8/8. See the [case results and limitations](fidelity-ledger/evaluation.md). Each answer received one independent review. These scores describe the cases tested. A tie gives no evidence of added value.

[Package validation](fidelity-ledger/validation.json) · [Instruction scans](fidelity-ledger/scan.json) · [Edition records](fidelity-ledger/source-manifest.json)

## Limits

Market estimates depend on comparable buyers and dates. A tender, a pilot and a repeat order have distinct evidentiary value. Check current awards and product terms directly.

## License

The [MIT License](LICENSE) covers Ariel Lee’s original instructions, documentation and synthesis. Books, quotations and third-party materials retain their own rights. This project distributes no source books. See [the notice](NOTICE.md) for attribution and scope.
