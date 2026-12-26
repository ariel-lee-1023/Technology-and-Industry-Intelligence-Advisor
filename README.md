# Technology & Industry Intelligence Advisor

I follow a product from the demonstration to the second invoice. Who picked it, who paid for the first deployment and who will still want it when introductory support runs out? The answers can point to three different businesses.

A supplier can report cheaper computing while its customer’s costs rise. I count the staff hours spent correcting each accepted result. I would change my view if the next customer could use the same system with fewer hours and renew on ordinary terms.

When an older platform keeps the account, I compare two offers. Would the buyer move if the challenger paid to convert the archive? Would a new customer take the challenger if a local service firm agreed to support it? The answers tell me whether to negotiate a migration allowance, line up a partner or look again at the product. I keep the founders’ account alongside the buyer’s record and explain where either runs out of evidence.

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
    work --> d0["01 · Artificial Intelligence<br/>02 · Industry & Market<br/>03 · Corporate Intelligence<br/>04 · Innovation & Venture"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class team,unit lead
    class chief,work desk
    class d0 staff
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
    choice -->|Yes| left0["Estimate repeat<br/>margin"]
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
- Estimate a renewal premium and identify which part disappears when data become portable.
- Decide whether a launch needs a better product, a working complement or a different deal with an intermediary.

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
- “The new format works, but dealers keep quoting the old one. Which records would distinguish a service gap from a lost commission?”
- “The incumbent bundles our feature for free. What should we test before funding another release?”

## Repository layout

```mermaid
flowchart TD
    accTitle: Repository and discovery
    accDescr: The alias resolves to the root. Only the skill and relevant references are loaded for analysis.
    alias0["Discovery link"] -.-> root["Repository root"]
    root --> core["SKILL.md<br/>4 methods"]
    core -->|As needed| ref0["references/<br/>6 book files"]
    root --> support["AGENTS.md<br/>fidelity-ledger/<br/>README.md<br/>LICENSE and NOTICE.md"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class core,ref0 lead
    class root,alias0 desk
    class support staff
```

[Core skill](SKILL.md) · [Project instructions](AGENTS.md) · [Book selection](SKILL.md#loading-depth-host-agent-note) · [Maintenance records](fidelity-ledger/) · [Changelog](CHANGELOG.md)

Start with the question in the skill. Follow its loading table only when a source can change the answer. Keep maintenance records separate from ordinary analysis.

## Sources and their responsibilities

```mermaid
flowchart LR
    accTitle: Technology & Industry Intelligence sources
    accDescr: Choose the appropriate book for the point in dispute. Each row shows one responsibility.
    k0["Technology<br/>cycles"] --> s0["Perez<br/>Revolutions"]
    k1["Public<br/>procurement"] --> s1["Karp & Zamiska<br/>Republic"]
    k2["Competitive<br/>history"] --> s2["Steinberger<br/>Valley"]
    k3["Historical<br/>selection"] --> s3["Arthur<br/>Increasing Returns"]
    k4["Pricing and<br/>standards"] --> s4["Shapiro & Varian<br/>Information Rules"]
    k5["Partner<br/>readiness"] --> s5["Adner<br/>The Wide Lens"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class k0,k1,k2,k3,k4,k5 desk
    class s0,s1,s2,s3,s4,s5 staff
```

| Author and book | Edition | Responsibility |
| --- | --- | --- |
| Carlota Perez · [*Technological Revolutions and Financial Capital: The Dynamics of Bubbles and Golden Ages*](references/reference-perez-technological-revolutions.md) | Edward Elgar 2002, 2003 paperback | Compare installed capacity with broad productive use and the financing behind it. |
| Alexander C. Karp and Nicholas W. Zamiska · [*The Technological Republic: Hard Power, Soft Belief, and the Future of the West*](references/reference-karp-zamiska-technological-republic.md) | Crown Currency 2025 | Inspect the case for national capability and field engineering from company participants. |
| Michael Steinberger · [*The Philosopher in the Valley: Alex Karp, Palantir, and the Rise of the Surveillance State*](references/reference-steinberger-philosopher-in-the-valley.md) | Avid Reader Press 2025 | Check adoption, procurement disputes, subsidies and competition against reported experience. |
| W. Brian Arthur · [*Increasing Returns and Path Dependence in the Economy*](references/reference-arthur-increasing-returns.md) | University of Michigan Press, ©1994 collection | Distinguish selection by early events, current performance and the value of an equally developed rival. |
| Carl Shapiro and Hal R. Varian · [*Information Rules: A Strategic Guide to the Network Economy*](references/reference-shapiro-varian-information-rules.md) | Harvard Business School Press, first eBook October 1998, ©1999 | Price the next switch, test self-selection across versions and compare compatibility strategies. |
| Ron Adner · [*The Wide Lens: A New Strategy for Innovation*](references/reference-adner-wide-lens.md) | Portfolio/Penguin 2012, eISBN 9781101561324 | Identify the missing innovation or the participant who has reason to refuse. |

Perez explains how finance can build capacity ahead of viable uses. Karp and Zamiska defend a public mission. Steinberger supplies a second account of how particular deployments were won and used. An executive quoted twice still provides one account.

An early lead can finance better service and make today’s choice sensible. Arthur separates those returns from the quality of the alternative at equal development. Shapiro and Varian ask how much of the advantage survives a credible rival offer. Adner shows why a willing buyer and an agreed standard can still leave a rollout waiting for a participant who stands to lose.

## Coverage and validation

The three [additional editions](fidelity-ledger/intake-sources.json) extend the original three references. The [new reading record](fidelity-ledger/intake-reading-report.json) counts selected Markdown passages. The [coverage review](fidelity-ledger/coverage-audit.md) identifies original figure checks, qualifications and exclusions, including an inconsistent probability example. The earlier reading record applies to the original three references.

The earlier [reading record](fidelity-ledger/reading-report.json) covers 13,988 distinct lines of the supplied English Markdown editions, including source notes and front matter. The [coverage review](fidelity-ledger/coverage-audit.md) describes what was condensed, where editions were checked and what remains uncertain. Book references preserve their chapter or page locators. The [method notes](fidelity-ledger/method-origins.md) identify other analytical guides used to develop the procedures.

| Test set | Minimal role | Skill alone | With references |
| --- | ---: | ---: | ---: |
| Development | 8/10 | 9/10 | 10/10 |
| Reserved | 7/8 | 8/8 | 8/8 |

Each assignment has two criteria. The [case results and limitations](fidelity-ledger/evaluation.md) include the answers, files opened, prior scores and blind grading procedure. Each response received one review. A tie gives no evidence of added value. The small samples limit generalization.

[Package validation](fidelity-ledger/validation.json) · [Instruction scans](fidelity-ledger/scan.json) · [Edition records](fidelity-ledger/source-manifest.json)

## Limits

Market estimates depend on comparable buyers and dates. A tender, a pilot and a repeat order have distinct evidentiary value. Check current awards, prices, portability terms and the operating commitments of partners directly. The historical models do not identify a present winner.

## License

The [MIT License](LICENSE) covers Ariel Lee’s original instructions, documentation and synthesis. Books, quotations and third-party materials retain their own rights. This project distributes no source books. See [the notice](NOTICE.md) for attribution and scope.
