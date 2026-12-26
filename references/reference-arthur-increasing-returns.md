# Increasing Returns and Path Dependence in the Economy — W. Brian Arthur

**A** · University of Michigan Press, ©1994 collection, English electronic ISBN 978-0-472-02240-3. Locators use printed pages. Chapters 3 and 10 include Yuri M. Ermoliev and Yuri M. Kaniovski, chapter 5 David A. Lane and chapter 9 Andrzej Ruszczynski.

**Format**: Markdown from PDF | **Sections**: 10 | **Depth**: study | **Type**: technical

## Mental Model

A buyer can change what the next buyer gets. An early lead can change the available product, the supply of compatible goods, the evidence available to buyers or a rival’s incentive to cut price. When more than one outcome can sustain itself, the order of otherwise ordinary decisions can select the outcome. Identifying that mechanism still leaves open whether another path would have been better and whether buyers can change course. (Chs. 1–2, pp. 2, 15–24, ch. 5 §3, ch. 9 §§6–7)

## Frameworks & Structure

### What increases with use? (chs. 1, 2 and 7, pp. 2, 15–17, 111–14)

- **Large setup or fixed costs** spread across more units, reducing unit cost. **Learning by Using** changes later variants through experience. Aircraft can become more reliable and efficient as service hours reveal design improvements. A user need never meet another user for these gains to accrue.
- **Coordination effects** make matching other choices valuable. More VHS recorders gave outlets reason to carry more compatible tapes, increasing the appeal of the recorder. Either format could benefit from that loop. The technical superiority of Beta enters this illustration as a conditional claim.
- **Self-reinforcing expectations** make anticipated prevalence valuable now. Increased adoption strengthens belief in continued adoption. This differs from an improvement already incorporated in the machine.
- Scarcity can push in the opposite direction. Hydro power becomes more expensive at the margin as favorable sites run out. A rise in cumulative use can therefore encourage a rival.

### What did history select? (ch. 2, pp. 15–24, tables 1 and 3)

A **sponsored** technology has a proprietor who can set a price. The basic model treats **unsponsored**, embodied alternatives. Equally frequent R and S buyers have opposite initial preferences. Their old machines expire at different times. Each takes one current variant and keeps it. Later adoptions improve or impair the options of subsequent buyers while leaving that purchaser’s payoff fixed. The observer knows preferences and returns but lacks the order of replacement. The **historical small events** are details beyond that description.

Four questions separate a predictable outcome from a good one.

| Property | Test in this model | Outcome |
| --- | --- | --- |
| Predictability | Can the observer forecast the eventual share arbitrarily closely? | Constant and diminishing returns yield equal shares under these assumptions. With increasing returns a winner can be expected while its identity remains open. |
| Ergodicity | Do alternative arrival histories almost surely converge to the same share? | Yes under constant and diminishing returns. With rising returns different sequences can select different winners. |
| Flexibility | Can arbitrarily small adjustments to payoffs still influence later choices? | Diminishing returns repeatedly bring choices near a boundary. Constant returns preserve the initial preference gap. After absorption under linear increasing returns the adjustment needed grows without bound. |
| Path-efficiency | When the leader at variant m beats the laggard at k, would any laggard variant from k through m have paid this buyer more? | A better such variant defeats the no-regret test. Only increasing returns among these three regimes can fail it. Maximizing aggregate payoffs is a separate, stronger question. |

The equal-development comparison requires evidence about variants the observed market may never supply. A currently rational decision to keep developing gasoline propulsion can reflect the existing refinery, distribution and maintenance network even if a steam alternative has potential. (Ch. 2, pp. 18, 24–27 and note on Burton)

### How does the probability of the next choice change? (chs. 3 and 10)

In a **generalized Pólya urn**, the current proportion x and the probability q(x) of the next addition are different objects. Where q exceeds x the expected share rises. Below the diagonal it falls. In the standard red and white urn with one of each initially, replacing each draw and adding a matching ball gives q(x) = x everywhere. Individual runs stabilize almost surely, yet their limiting red proportions are uniform on the unit interval. Dependence on early draws allows persistent sharing. (Ch. 3, pp. 36–40, fig. 2 and eq. 1)

The strong-law results require hypotheses about the limiting urn function and stability, including a suitable Lyapunov function in the general convergence argument. With continuity, limiting outcomes lie among fixed points. Convergence to a vertex requires more. Theorem 6.4 gives a sufficient condition for the specified class using continuity and the strong S-property, including restrictions on upcrossings. A plot of expected movement alone cannot establish those conditions. (Ch. 10 §§5–7, especially pp. 198–99)

### Can concentration persist when a firm can move? (chs. 4 and 6)

Agglomeration benefits can overwhelm the small differences between neighboring sites. A center draws from a widening range of firm preferences, leaving an **agglomeration shadow**. Bounded benefits allow sufficiently distant centers to coexist. In the relocation extension, even free moves can pull firms from an orphaned site toward a populated one. The order of entry and of moves still matters. (Ch. 4, pp. 49–68, agglomeration shadow and extension 3)

In the urban models, independent choices can average toward a given pattern. Spin-offs in proportion to current shares allow many limits. A **watershed** is an unstable share above which a region tends to gain share and below which it tends to lose it. For comparison, figure 4 shows attraction toward a single interior share. Geography and contingent arrivals can both matter. (Ch. 6, pp. 103–09, figs. 4–6)

### Can the information channel alone exclude a good product? (ch. 5, §§2–4)

Sampling previous purchasers yields more observations about a prevalent product. Risk aversion can turn the resulting reduction in uncertainty into more purchases. **Information contagion** needs no improvement in performance. **Information constriction** limits how much of existing experience reaches each buyer.

Full constriction leaves buyers relying on priors and tie-breaking. In the separate **full-public-knowledge** model, everyone sees all earlier performance observations. A run of poor observations can nevertheless end purchases of one option, ending the generation of new evidence about it. Under the theorem’s assumptions one product eventually gets every further purchase almost surely. Even the worse product has a positive chance. Strong domination here exceeds a limiting share of one, which could permit occasional purchases of the rival. (Pp. 69–77, especially theorem 1)

### When does an apparent lock break? (chs. 7–9)

**Recontracting** in a fixed population can keep the size of share changes from shrinking. Without absorbing states, long residence near a peak of the stationary distribution can end in a transition to another peak. The limiting distribution and the history of one market answer different questions. (Ch. 7, recontracting processes and fig. 3)

In the **learning automaton**, sample an action in proportion to its strength, add the observed positive reward to that strength and normalize the strengths again. With stationary reward distributions an expected advantage can coexist with early reinforcement of a worse action. The rate at which the step size declines affects whether exploration continues. This is a model of an individual’s experience. (Ch. 8, pp. 137–42)

In the two-producer switching model, prices depend on market share. High discount rates can induce the leader to cash in and surrender share. More patient rivals can cut hardest near the contested middle to capture future rents. The computational example then shows long, asymmetric episodes and transitions. Its critical discount rate depends on the model specification. (Ch. 9, §2 and §§6–7, pp. 174–79, figs. 2–4, 9–10)

## Worked Example

**Reading the two walks.** Track the difference in cumulative adoptions, A less B. At a small lead, the next R picks A and the next S picks B. With diminishing returns, enough A choices make even an R prefer B. Both types now reduce A’s lead. Figure 2 shows the difference returning inside the barriers. With increasing returns the same direction of lead eventually persuades even an S to pick A. Every subsequent choice widens it. Figure 3 shows the opposite winner, B, after the path crosses the lower barrier. The finite-market qualification matters when there are few choices relative to the distance between the barriers. (Ch. 2, pp. 20–24, figs. 1–3)

## Decision Rules & Judgment

- Where users can replace the product repeatedly or sponsors can subsidize adoption, use the switching and strategic pricing assumptions appropriate to those choices. An irreversible purchase and a recurring contest have different limiting behavior. (Chs. 2, 7, 9)
- Where early adopters cannot capture the benefits of exploration, compensation or public underwriting may encourage it. A central chooser still faces a multi-arm bandit problem and can abandon a promising path after early successes elsewhere. (Ch. 2, p. 28)

## Key Takeaways

Shares can stabilize without a predetermined winner. A rational current choice can coexist with a regrettable development path. Costs of individual relocation can fall to zero while collective reinforcement survives. (Chs. 2–4)
