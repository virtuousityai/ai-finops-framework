<!--
Working draft. Not for publication.
Author of draft: Valmiki-book, for Sathiyan Kutty
Draft version: 0.9
Date: 2026-11-29
Version history:
  0.1  2026-11-29  First full draft of paper v2.0, from Nebula audit A and Scout brief B. In archive/.
  0.2  2026-11-29  Rebuilt as a story from public cases. Applied Nebula fact check D and Scout brief B2. In archive/.
  0.3  2026-11-29  Applied Nebula check E (13 wrong or overstated claims fixed or cut; opening moved to the enterprise cases; title given its denominator). Merged the three pieces of original analysis from C2 as the spine. Seth confirmed no engagement records exist; all field claims removed.
  0.4  2026-11-29  Approval draft. Applied Nebula final review F: Ito retry figure recast as a hypothetical, identity scoped to metered token cost on one cohort, stopping distance defined as overshoot with the incident figures labeled as reported charges, distribution table corrected, Ramp inference removed, prior work credited (Uber, Fireworks and Notte, AgentBudget), Appendix B made consistent with exact field names. Source-status note moved to the plan.
  0.5  2026-11-29  Approval draft. Applied Nebula confirmation H: Ito retry figure removed, overshoot definition and provider caveats corrected, Appendix B cache mapping generalized and token cost separated from tool charges, reference titles corrected.
  0.6  2026-11-29  Rewritten at Seth's direction in a research register: abstract, sources and method with evidence types, evidence separated from analysis, formal statement of the decomposition, expanded limitations, conclusion. Slogans, imperative headings and promotional phrasing removed. Facts, figures and references unchanged from 0.5 except one addition from Scout brief B2 already in the plan (Ito: about 97% of input tokens are cache reads; confirmed by Nebula in review E). New title.
  0.6a 2026-11-29  Title changed at Seth's request, first to "AI FinOps Revisited", then to his choice, "The Unit Economics of AI FinOps: Cost per successful outcome in published cases". No other change.
  0.7  2026-11-29  Applied Nebula review I of the research-register draft: abstract, introduction, method and conclusion narrowed to what the cases establish; identity conditions and overshoot definition tightened; signposting and repeated caveats cut; stages table dropped in favor of Appendix A; provider control details moved to new Appendix C; proposed AI-assistance disclosure added for Seth's decision. Corrections, Appendix A, Appendix B and references unchanged.
  0.8  2026-11-29  Added two items at Seth's request: a break-even condition for switching models (section 4.1, with a short table) and a minimum disclosure for published cost cases (new section 6.2). Abstract, introduction, section 5, limitations, conclusion and Appendix A updated to match.
  0.9  2026-11-29  Applied Seth's decisions: set affiliation to "Chief AI Officer, Emids", removed AI-assistance disclosure block, removed v1.0 replacement line under title, closed open items. All placeholders cleared.
  0.10 2026-11-29  Applied Nebula's delta-review: corrected the Ito break-even illustration in 4.1, split 6.2 into six core and five optional items, rewrote the 6.2 opening, removed references to the earlier version and March date.
Evidence cutoff: 2026-11-29. Bracketed numbers are references.
-->

# The Unit Economics of AI FinOps

## Cost per successful outcome in published cases

**Sathiyan Kutty**
Chief AI Officer, Emids
Version 2.0, December 2026.

## Abstract

A 2026 survey reports that respondents' AI spending exceeded their plans. This paper examines metered language-model costs using public reports, principally engineering accounts from Uber and Ito. It expresses token cost per successful outcome as the product of effective token price, tokens per attempt and attempts per success. In Ito's matched sample of successful steps, the new model used more tokens and had a lower median token cost. The published figures leave metered cost per successful outcome across all attempts undetermined. From the decomposition it derives a break-even condition for switching to a cheaper model. It defines budget overshoot as the charges accrued after a threshold is crossed and proposes a way to test it. Differences in spending across firms motivate measuring the distribution within a firm. Because neither engineering case reports all the inputs for a single outcome cohort, the paper proposes a minimum disclosure for published cost cases. The evidence consists of published reports and illustrative calculations. The paper also records corrections to an earlier draft.

## 1. Introduction

An earlier draft argued that cloud financial management must be replaced for AI systems. It also claimed that dedicated tooling did not exist, cited sources that did not support several market figures, and reported enterprise results I cannot document. I withdraw those claims. The corrections section records the changes.

It asks a narrower question. Which parts of metered token cost per successful outcome can be inferred from public accounts of language-model workloads? Uber and Ito have each reported changes in token use and cost [4][5]. Their accounts are detailed enough to illustrate a decomposition of that cost, although neither supplies all of its inputs for a single use case. From the decomposition I derive a condition under which a cheaper model saves money. I also examine reported spending, and I propose measurements for the overshoot of spending controls and for the distribution of cost, and a minimum disclosure for published cost cases.

## 2. Sources and method

This is a purposive review of publicly accessible sources identified in November 2026. Searches emphasized engineering accounts, spending surveys and indices, and provider documentation on language-model costs. The bibliography of the earlier draft was audited first. Later reviews compared the figures and quotations in each draft with the accessible source passages and recorded the claims that could not be resolved. The cases illustrate mechanisms. They were not sampled to estimate how common those mechanisms are.

The table classifies the sources used for the main cases. It is not a classification of every reference.

| Type | Sources |
|---|---|
| First-party report of an organization's own work | Uber [4], Ito [5], Pinterest [6], Dropbox [7], Anthropic [9] |
| Survey | Menlo with Morning Consult [1], FinOps Foundation [35] |
| Observational transaction data | Ramp [2][27] |
| Benchmark-based analysis | Epoch AI [25], Stanford AI Index [26] |
| Forecast | Gartner [28] |
| Journalism, including reports of other reports | Fortune [3], The Register [19] |
| Unverified first-person account | Two posts on unauthorized usage [17][18], one bug report [11] |
| Supplier-published customer evidence | Baseten on Sully.ai [8] |
| Provider documentation | [10], [12] to [16], [20] to [24] |

Four kinds of number appear below: figures reported by a source, ratios I derived from reported figures, assumed values in a hypothetical example, and thresholds I propose for a pilot. Each is identified where it is used. Prices, field names and product behavior are as documented on November 29, 2026.

This paper reports no new workload measurements and no tests of the controls it discusses.

## 3. Evidence

### 3.1 Planned and reported spending

In September 2026, Morning Consult surveyed nearly 400 US enterprise decision-makers for Menlo Ventures. The respondents were together responsible for more than $4 billion of AI spending. The mean respondent had planned 2026 AI spending at 1.9 times the 2025 level and reported 4.7 times. The median had planned 1.8 times and reported 2.2 [1]. Menlo attributes the distance between mean and median to a small group of heavy users, which it calls a "fat head." Menlo is a venture investor in AI companies and its market-size estimates are modeled; I rely only on the survey result.

Ramp, a corporate card and bill-payment company, publishes an index built from its customers' transactions. Among firms on its platform that paid for AI in October 2026, the median spent $16.32 per employee per month. The median within the top 1% of those firms was $10,199.20 [2].

### 3.2 Uber

In May 2026, Fortune wrote, citing earlier reports, that Uber had used its 2026 budget for AI coding tools in four months, and described an internal leaderboard that ranked teams by total AI tool usage. It quoted Andrew Macdonald, Uber's president and chief operating officer, from a podcast interview. Asked whether the usage showed up as features shipped, he said, "That link is not there yet," and added that without a direct line from usage to useful features the spending becomes harder to justify [3].

In August 2026 an Uber engineering leader published an account of how the company manages the cost of its AI agents [4]. It does not mention the budget report.

Between February and mid-August 2026, weekly active users across all of Uber's agentic tools, counting all employees, grew 7 times, and weekly agentic requests grew 9.4 times. Uber writes that total AI spend "relatively stabilized since April" [4]. Separately, to isolate its own engineering from changes in the models, Uber held one model fixed. On that basis cost per 1,000 model requests fell almost 34% from its peak and cost per session fell 52% from its June peak [4].

In a configuration with more than 100 tools installed, the tool descriptions added roughly 50,000 to 70,000 tokens to the first prompt of a session and were sent again on later turns [4]. In one test, returning 50 rows from a wide database table through the model's tool interface consumed 1,431,594 tokens, where a short script written by the agent to run the query and return only what was needed consumed 900 [4]. In one comparison using the same question and model, an agent connected to Uber's internal knowledge graph answered in 38 seconds, while an agent without it ran for 20 minutes, started two sub-agents, hit three errors and reached a wrong conclusion [4].

Uber describes several changes to defaults. Sub-agents are given a cheaper model than the lead agent, which Uber calls the most impactful of its model defaults. Reasoning effort defaults to medium. Conversations are compacted at 400,000 tokens even on models with a one-million-token window. Uber moved interactive sessions from a five-minute cache lifetime to one hour after pauses between requests caused the shorter cache to expire, and kept sub-agents at five minutes. Models are selected using benchmarks built from Uber's past work and scored on quality and cost [4].

On governance, Uber reports a running cost display for engineers, a dashboard that flags 16 wasteful session patterns, notifications at 50%, 80% and 100% of expected spend, and manager approval for a move to a higher usage tier. It says this was designed "to avoid imposing strict caps" [4].

Uber identified these costs in session traces.

### 3.3 Ito

Ito sells AI agents that test software. In July 2026 its chief technology officer published the results of moving its highest-volume agent from GPT-5.3-codex to an open-weight model, MiniMax M3, repository by repository over 11 days in late June [5].

Median model cost per pipeline run fell 55%. Weekly spend fell about 28% while workload grew about 8%. Median cost per step fell 60%, the 90th percentile 36% and the 99th percentile 17% [5].

Ito also compared the two models on 156 successful steps each, drawn from the same repositories. On that matched sample the new model took 23% more turns and about 2.5 times the tokens, at a cost 0.46 times the old one. Ito states that the new model's token rates were between one-third and one-twelfth of the old model's. Median step time rose from 23 to 29 minutes. Among steps that finished, the share that failed rose from 2.4% to 4.5% [5].

Ito then compared what it had been billed with the old model's published prices. Per visible output token it had paid about 58% more than the list rate. Ito attributes the difference to reasoning tokens that were billed as output and absent from the counts it used, and concludes: "Derive effective per-token rates from your invoices, not from pricing pages" [5]. It also reports that cache reads account for about 97% of its input tokens in this workload [5].

Ito sells products in this area, and the rollout was staged, with no randomized comparison. The matched samples and failure rates concern steps, whereas the 55% reduction concerns model cost per pipeline run.

### 3.4 Other reports

Anthropic reported in June 2025, from its own usage data, that agents use about 4 times the tokens of a chat interaction and multi-agent systems about 15 times [9].

Three shorter statements concern cheaper models. Pinterest's engineering leaders wrote in December 2025 that open-source models gave similar performance at less than 10% of the cost of leading proprietary models for some workloads [6]. Dropbox wrote in March 2026 that moving a labeling task to a cheaper model let it label 10 to 100 times more data at the same cost, while it kept the more expensive model for the production judgment [7]. Baseten, a supplier, states that its customer Sully.ai reports a reduction of over 90% in inference cost after moving from closed platforms to open-source models [8]; this is the one healthcare example among the sources reviewed.

In June 2026 a user of a coding agent reported that its sub-agents had each started sub-agents of their own, with no limit on depth, and had consumed more than 800,000 tokens for almost no useful output, at an extra charge of $27.60 [11]. The report is unverified and the vendor has not confirmed the cause.

### 3.5 An account of unauthorized usage

In September 2026 a developer posted an account of unauthorized use of a Google Cloud account on July 17 [17]. The account had a budget alert set at $550. According to the post, the alert arrived at 6:14 in the evening, by which time about $87,000 of Gemini API charges had accumulated over the preceding five hours. Normal usage had been about ten cents an hour. The developer reports that Google later approved a credit of about $55,000, leaving about $32,000 owing. The account is unverified and does not establish how the credentials were obtained.

Note. An earlier post describes a similar event at a three-person company in Mexico in February 2026: $82,314.44 over about 48 hours, against a normal bill of $180 a month [18]. The Register reported on it. Google declined to tell the publication who would bear the bill and, responding to separate security research on leaked keys, said it had measures in place to detect and block them [19]. The press account does not independently verify the invoice, and I do not know how the case was resolved.

## 4. Analysis

### 4.1 A decomposition of cost per successful outcome

Let C be the metered token cost of a use case, T the tokens billed, A the number of attempts, and S the number of successful outcomes. Then

**C / S = (C / T) x (T / A) x (A / S)**

In words: cost per successful outcome equals effective price per token, times tokens per attempt, times attempts per success.

The identity requires T, A and S to be positive and all four quantities to use compatible definitions and the same accounting cohort. The effective price C / T is a ratio of totals, so it is weighted by the actual mix of tokens and is not an average of list rates. Multiplying medians, or figures from different scopes, does not reproduce C / S. If spend incurred in a period is divided by outcomes decided in the same period, the result is a throughput ratio that can include outcomes whose attempts came earlier and spend on work still open; a completed-cohort comparison needs all attempts and a consistent outcome window. C covers metered tokens only. Seats, tool fees and commitments are allocated separately. The identity is definitional and identifies no causal effect.

It restates existing work in a convenient form. Uber factors its spend into a chain running from users through sessions, turns and requests to tokens per request and price per token [4]. Fireworks, with Notte, has published cost per outcome for browser agents with retries and failed runs included [43]. The FinOps Foundation's Total Cost of AI paper sets out the fully loaded calculation [34].

Ito reports changes in the first two factors for successful steps.

| Quantity | Reported by Ito on 156 successful steps per model [5] | Ratio, new to old |
|---|---|---|
| Token cost for the same work | Fell to 0.46 of the old level | 0.46 |
| Tokens per successful step | About 2.5 times | 2.5 |
| Price per token, proxy | Stated range: one-third to one-twelfth | about 0.18 |

The third row is derived. Dividing 0.46 by 2.5 gives about 0.18, or 18% of the earlier effective price as implied by the reported medians. This is a proxy consistent with the range Ito states. Ito did not publish a blended price.

Ito did not report attempts per successful outcome. The matched comparison covers successful steps only, and although the failed share of finished steps rose from 2.4% to 4.5%, the account gives neither total attempts nor the cost of retries.

When the factors move in opposite directions, the result depends on their combined change. A model at one-fifth the price that needs five times the tokens costs the same per attempt. If a fixed amount spent on attempts yields fewer successes, cost per success rises with the first two factors unchanged.

**Break-even for a model switch.** Let p, t and a be the ratios, new to old, of effective price per token, tokens per attempt and attempts per success. Cost per successful outcome changes by the factor p x t x a, so a switch lowers cost only if

**a < 1 / (p x t)**

The right-hand side is the most that attempts per success can rise, relative to the old model, before the saving disappears. The condition assumes the same use case, workload mix and success criterion for both models, and it assumes that failed attempts use, on average, the tokens that successful ones do. If output quality differs, the comparison is not like for like.

Ito reports a median cost ratio of 0.46 and about 2.5 times as many tokens across 156 matched successful steps per model [5]. Dividing these rounded summaries gives a price proxy of about 0.184. If the ratio of mean token cost per attempt across all attempts were also 0.46, the break-even attempts-per-success ratio would be 1 / 0.46, about 2.17. Ito's published summaries leave that all-attempt cost ratio and the attempts-per-success ratio unknown. Compute all three ratios from the same accounting cohort for each model, including failed attempts and retries, and compare workloads using a common success criterion.

| Assumed ratio of mean token cost per attempt | Break-even ratio for attempts per success |
|---|---|
| 0.46, using Ito's successful-step median ratio as an illustrative input [5] | About 2.17 |
| 0.80, hypothetical | 1.25 |
| 1.00, hypothetical | 1.00 |

Before switching models, estimate the three ratios in a comparable trial that records billed token cost, billed tokens, all attempts and distinct successful outcomes for each model. The condition is a corollary of the identity, and I do not claim it as separate from it.

Uber's changes can be placed against the first two factors, though several act on more than one.

| Factor | Changes described by Uber [4] |
|---|---|
| Effective price per token | Cheaper default model for sub-agents; one-hour cache lifetime for interactive sessions |
| Tokens per attempt | Tool definitions removed from the prompt; queries run in a script; compaction at 400,000 tokens; medium reasoning effort |

A longer cache lifetime costs more to write and helps only when the cache is reused. Selecting models on measured cost per review combines price, usage and quality. Uber's knowledge-graph example compares time and answer quality in a single task and reports no change in success rate.

**Tokens per attempt.** Uber describes agents that send the model the conversation so far together with the latest tool result on every turn [4]. In such a design, input volume increases with each step unless the history is trimmed.

Consider a hypothetical 20-step session. The agent begins with 10,000 tokens of instructions and tool definitions. Each step adds 3,000 tokens to the conversation, counting tool results and the agent's earlier output, and produces 800 billable output tokens including any reasoning. Nothing is trimmed or cached. Over 20 steps the model receives 770,000 input tokens and produces 16,000 output tokens. At the list price of Claude Sonnet 5.5 on November 29, 2026, $2 per million input tokens and $10 per million output tokens [10], the session costs $1.70. The first step costs $0.028, so the session costs about 61 times its first step. A 40-step session takes 3.6 times as much input as the 20-step one.

With prompt caching at the same provider's listed rates, 1.25 times the input price to write to a five-minute cache and 0.05 times to read from it [10], and with every replayed token a cache hit, the session costs about $0.40. The cached estimate assumes a stable, eligible prefix and no cache expirations, retries or tool charges. Real sessions can cost more or less than either figure.

**Effective price.** Ito attributes its 58% gap to billed reasoning tokens absent from the visible counts it used [5]. On the APIs considered here, reasoning is billed at the output rate and, where it is reported, each provider reports it differently. As of November 29, 2026, Anthropic's Messages API and OpenAI's Responses API return a reasoning count that is already included in the output total [12][13][14]. Google's Gemini API returns thinking tokens as a count separate from the visible answer and bills output on the two together [15][16]. A cost log that treats the three alike will overcount or undercount at least one of them. Appendix B gives a mapping.

Token counts change between model generations. Anthropic notes that the tokenizer in Claude 4.7 and later models produces around 30% more tokens for the same text, depending on content [10]. The commercial plan also changes the effective price. When Cursor moved its individual plans from a monthly request count to usage-based pricing in June 2025, it later apologized for how the change had been communicated and offered refunds for unexpected charges [36].

The first factor should therefore be computed as the amount billed for model usage in a period divided by the tokens counted for the same usage and period.

### 4.2 Overshoot of spending controls

Define overshoot as the charges accrued from the moment a threshold is crossed until the workload stops accruing charges. At a steady rate it is approximately

**overshoot = spend rate x (time to detect + time to stop)**

For planning, the rate should be a defensible maximum for the workload, and committed charges are added only if they fall outside the rate estimate. The analogy is a vehicle's stopping distance, which depends on speed and reaction time as well as on the brakes.

The July account in section 3.5 indicates the scale of gross exposure that can precede an alert. Its reported charges of about $87,000 over about five hours imply an average rate of about $17,400 an hour, a derived figure. They were about 158 times the $550 alert threshold, or about $86,450 beyond it, before the reported credit. The account does not separate time to detect from time to stop, and it does not describe a hard limit, so it cannot show what an enforced ceiling would have let through. The February account implies about $1,700 an hour over about 48 hours [18].

The definition supports a planning calculation. Subtract any committed exposure outside the rate estimate from the overshoot a team is willing to tolerate on a workload, then divide the remainder by a defensible maximum dollar rate. The result is the allowable time to detect and stop. If the remainder is zero or negative, a faster response does not help that configuration. A limit expressed in requests or tokens per minute bounds the dollar rate only once request size, model rates and concurrency are also bounded.

Overshoot can also be measured. A team can run a harmless test workload into a configured limit and record the charges past the threshold, distinguishing the rejection of a request from the end of the run and from charges still pending. One test characterizes one configuration under one load.

Measurement is warranted because providers document delays and exceptions in their own controls; Appendix C summarizes five of them. This paper reports no enforcement tests.

Uber reports a choice of notifications and manager approval over hard caps for interactive work [4] and publishes no overshoot figure. For unattended runs, I propose testing a configured limit and recording the overshoot under a stated load. AgentBudget's white paper of February 2026 discusses real-time enforcement and bounded overshoot for its own design [44].

### 4.3 Distribution of spending

| Source | Measure | Reported figures |
|---|---|---|
| Menlo survey [1] | 2026 AI spending as a multiple of 2025, reported against planned | Median: 2.2 against 1.8. Mean: 4.7 against 1.9 |
| Ramp [2] | AI spending per employee per month, October 2026, among firms on Ramp that pay for AI | Median firm: $16.32. Median of the top 1%: $10,199.20 |

In the Menlo survey the reported median multiple is about 22% above the planned median and the reported mean about 147% above the planned mean. These are ratios of summary statistics, and the survey summary does not say which respondents exceeded their plans. In Ramp's data the median of the top 1% of firms is about 625 times the median of all AI-paying firms in the sample. That is a comparison of spending per employee and does not measure the concentration of total dollars.

The sources show uneven spending or costs across the populations they describe. They do not measure the share of spend within a firm. Ito's percentiles show that step costs vary widely and that its savings were uneven across the distribution [5]; they do not show which users or sessions account for most of the spending.

Whether spending is concentrated within a firm is therefore a question for each firm's own log. I propose reporting, for each application, session cost at the median, the 95th percentile and the maximum, and the share of spend from the highest-cost sessions and, separately, users. Where spend is concentrated, the next step is to test whether controls such as step limits, depth limits and approvals reduce avoidable cost while preserving outcomes. High spend alone does not establish waste. A flat distribution would count against the hypothesis for that firm.

### 4.4 Price trends and spending

Version 1.0 asserted that token prices fall ten times a year while spending rises, and treated this as an instance of the Jevons paradox.

Epoch AI estimates that the cost of achieving a given level of AI performance has fallen about 13 times per year since 2023, modeled across five benchmarks [25]. Stanford's 2025 AI Index reports that the price of the cheapest model scoring at GPT-3.5's level on the MMLU benchmark fell more than 280 times between November 2022 and October 2024 [26]. The first estimates cost at fixed performance and the second a price at one benchmark threshold. Neither establishes a general trend in price per token, and neither describes the most capable current models.

Ramp reports two weekly observations in its token-spending series. Among businesses using its AI spend product, token volume in the week ending November 15, 2026 was 27.2% above the week ending October 18, and token spending was 12.0% above it, which implies a blended price per token about 12% lower [2]. The blended rate fell while aggregate usage and spending rose. The aggregates cannot establish a cause, and the two weeks are not shown to cover the same businesses. Ramp's separate monthly measure of AI spending rose 1.65% in October over September [27]. Gartner projects worldwide end-user spending on AI models and platforms at $64 billion in 2026, up 63.4% from about $39 billion in 2025 [28].

## 5. Relation to existing work

Version 1.0 claimed that no dedicated tooling for AI cost existed and that cloud financial management had to be replaced. The first claim was false when written, and I withdraw the second.

The FinOps Foundation's recap of its June 2025 conference carries the line "FinOps for AI is just FinOps!", and the same event announced a staged training and certification program for AI [29][30]. Its billing-data specification, FOCUS, has treated credits and tokens as units of account since version 1.2, ratified on May 29, 2025 [31]. Version 1.5 was a release candidate on November 29, 2026, with ratification scheduled for December 3; the candidate adds columns for the model and for cached, uncached, input and output tokens [32]. The Foundation's working group has published guidance on AI spend, which describes maturity as crawl, walk, run, and a method for total cost of AI by product [33][34]. In its 2026 survey of 1,192 practitioners, the Foundation reports that 98% now manage AI spend, against 31% two years earlier [35].

This paper restates the cost-per-outcome framing of Uber, Fireworks and the Foundation as a three-term identity and reads two published cases through it. From the identity it derives a break-even condition for switching models. It defines overshoot, for which AgentBudget is a predecessor [44], and proposes that it be measured. It proposes measuring the distribution of cost within a firm, and a minimum disclosure for published cost cases. That disclosure overlaps in part with the billing fields proposed for FOCUS 1.5 [32] and with the cost pools in the Foundation's Total Cost of AI paper [34]. In the sources reviewed I did not find a published minimum disclosure for cost case studies; that search was bounded. The paper reports no implementation test of any of these.

## 6. Proposals

### 6.1 Questions and a 30-day pilot

Five questions summarize what sections 4.1 to 4.3 ask a team to know.

1. What was spent on AI last month by application and team, and does the total reconcile to the invoices, including seats?
2. For the largest use case, what are the effective price per token from billed usage, the tokens per attempt, and the attempts per success?
3. What does a session cost at the median, the 95th percentile and the maximum, and what share of spend comes from the highest-cost sessions and users?
4. By how much did each unattended agent overshoot its limit when last tested, and under what load?
5. What counts as a successful outcome for the largest use case, and what does one cost with failed attempts included?

A 30-day pilot would answer them for a small scope. In the first week, list every application, agent and seat-based tool that calls a model, with its provider, model and key holder. In the second, add the record in Appendix B to the three largest, at a gateway or in the application. In the third, compare one week of logged cost with the provider's usage report, set a limit or approval step for each production agent in those three applications, and run a test workload into each. An agent should handle a blocked call by ending the run and recording the event. In the fourth week, review the results with engineering and finance together, name an owner for each of the three largest cost drivers, and write down what a successful outcome is for one use case.

I propose three acceptance conditions. The tolerances are mine and have no empirical basis. At least 95% of model calls from the three applications have a log record with usage, counted against an independent request count from the gateway or provider, retries included, for the same period and scope. The logged estimate for the week is within 5% of the provider's usage report for the same accounts, with any remainder listed by category and assigned an owner. Each production agent in the three applications has had its limit or approval step triggered once in a test, with the overshoot recorded. Appendix A lists the same points as a checklist.

### 6.2 A minimum disclosure for published cost cases

The Uber and Ito reports each provide some inputs to the decomposition in section 4.1. Neither supplies all the inputs for a single outcome cohort. Ito does not publish the all-attempt totals needed to calculate attempts per success or a blended effective token price. Uber's knowledge-graph example does not report a change in success rate.

I propose that an account of the cost of a language-model workload state the following minimum for one use case and period, before and after any change it reports.

| Item | What to state | Used for |
|---|---|---|
| 1. Cohort | Use case, workload mix and volume, inclusion rules, and outcome window for each comparison cohort; attribute every attempt to the cohort whose outcomes are counted | Same-cohort condition in section 4.1 |
| 2. Definitions | What counts as an attempt (call, step or run) and as a successful outcome, and who decided | The denominators |
| 3. Billed cost | Token cost from invoices or provider usage reports, apart from seats, tool fees and commitments | The numerator C |
| 4. Tokens | Tokens billed by category: uncached input, cache writes, cache reads and output, with reasoning shown as part of output | T and effective price |
| 5. Attempts and successes | Counts of all attempts, including retries and failed runs, and of distinct successes | T / A and A / S |
| 6. Effective price | Total billed token cost divided by total billed tokens for the same cohort; if comparing with list prices, use the same token categories and volumes | The first factor |

Where relevant, also report the intervention and comparison design, measured quality, cost distribution, spending controls and provenance.

| Item | What to state | Used for |
|---|---|---|
| 7. What changed | Models, prompts, tools, cache settings and limits changed, and what was held fixed | Attribution |
| 8. Quality | The measure and threshold used for success, and any measured change in quality | The like-for-like condition |
| 9. Distribution | Cost per attempt or session at the median, 95th percentile and maximum | Section 4.3 |
| 10. Controls | Type and threshold of any spending limit, and overshoot measured under a stated load | Section 4.2 |
| 11. Provenance | Whether figures are the reporter's own, how derived figures were computed, and any commercial interest in the result | Section 2 |

The six core disclosures let readers compute the three factors for cohorts with billed tokens, attempts and successful outcomes. The intervention, comparison design and quality measures help readers assess alternative explanations for a before-and-after difference. The disclosure overlaps with billing fields proposed in FOCUS 1.5 [32] and cost categories in the FinOps Foundation's Total Cost of AI paper [34]. It also asks for attempt and outcome counts.

This is a proposal. It has not been reviewed by practitioners or tried on an existing case, and the choice of items is mine. Applying it to the cases in section 3 would be a useful first test and would show which items are hardest to supply.

## 7. Limitations

Public case accounts may preferentially describe favorable results, and their representativeness is unknown. The evidence includes company self-reports, survey and transaction summaries, benchmark-based analyses, a forecast, journalism and unverified first-person accounts. Ito and Baseten sell products in this field and Menlo invests in it. The report about Uber's budget is a press account of earlier reports, and Uber's engineering post does not address it.

Neither engineering case supplies all three factors for a common outcome cohort. I have not applied the identity to raw data. The implied price in the Ito table is computed from rounded summary figures, and the comparisons in section 4.3 are ratios of medians and means that describe no individual firm.

The overshoot argument takes its sense of scale from unverified accounts and its description of controls from documentation. The inference from differences across firms to concentration within them is a hypothesis.

The break-even condition is algebra on the identity. It holds for like-for-like workloads and success criteria, and I have not tested it on observed attempts. The minimum disclosure in section 6.2 is my proposal and has not been tried or reviewed by practitioners.

Estimating which change lowers cost without worsening outcomes would need paired or controlled comparisons on comparable workloads, with all attempts counted and a fixed success criterion.

Prices, field names and product behavior are as documented on November 29, 2026 and will change. FOCUS 1.5 had not been ratified on that date.

## 8. Conclusion

Menlo's respondents reported spending above plan, with a larger gap at the mean than at the median. Uber's session traces show ways to reduce token use. Ito's comparison of successful steps shows that a lower effective token price can coexist with higher token use. Neither case establishes how the changes affected metered cost per successful outcome across all attempts.

A before-and-after study of one use case would settle more than the present evidence can. It should report billed token cost, token volume, all attempts and distinct successful outcomes, using a fixed success criterion and accounting for workload mix. Section 6.2 lists what such an account would state.

## Corrections to an earlier draft

1. The paper said no dedicated AI FinOps tooling existed as of 2026, and the README said the field had no certifications, tooling or personas. Cost tooling for model usage existed before publication; Helicone, for one, launched tooling covering model usage and cost in February 2025 [45]. The FinOps Foundation's existing personas already applied to AI spend, and it had announced AI training and certification in June 2025 [30]. I have not established the date its full certification became available.
2. The claim that cloud FinOps must be replaced for AI is withdrawn.
3. Gartner's prediction was misquoted. Its September 24, 2025 release says companies that fail to optimize their underlying AI compute environment will pay over 50% more by 2030 than those that do [37]. It concerns compute infrastructure and measures no framework. The report ID cited in the earlier draft could not be verified.
4. The figures of $1.5 trillion for 2025 and $2.5 trillion for 2026 were presented as enterprise AI spending. They are Gartner forecasts of worldwide spending across all AI markets, including infrastructure and devices. The first is from a September 2025 forecast [38] and the second from a January 2026 forecast [39], which put 2025 at $1.757 trillion. They are removed.
5. CoreWeave's revenue growth for fiscal 2024 over fiscal 2023 was 737%, per its S-1 [40]. The $55.6 billion figure is the revenue backlog in its third-quarter 2025 results [41] and was not in the S-1. Neither supported the pricing claim attached to it, and the 40 to 66% price advantage had no source for its lower bound. All are removed.
6. I could not verify the Midjourney migration and savings figures. They are removed.
7. The following could not be sourced as stated and are removed: reasoning and agentic loops multiplying consumption by 10 to 1,000 times; token prices falling ten times a year across all model tiers; output priced at three to five times input as a general rule; a price range of $0.05 to $168 per million tokens; reasoning multiplying cost six to ten times; agent sessions of 50,000 to 80,000 tokens or over a million; reasoning at 30 to 70% of spend; and three token categories making up 70 to 90% of cost.
8. The utilization figures of 22% and 66% are real but come from one modeled scenario, a colocated Nvidia DGX H100 system compared with on-demand cloud prices, in an Uptime Institute article by Owen Rogers dated February 26, 2025 [42]. The earlier draft cited a different Uptime publication and presented them as general thresholds. They are left out of this version.
9. The opening scenario of a $250 weekend bill cited documentation that did not substantiate it. It should have been labeled illustrative.
10. The "observed enterprise patterns" and sprint outcomes gave precise figures with no sample, period or method. These included applications at 3 to 5 times believed spend, discovery 11 days earlier, 20 to 35% recovered in 30 days, 20 to 55% in 90 days, 40 to 55% in twelve months, every assessed organization at Level 1, none able to answer more than two of the five questions, agent consumption underestimated by 3 to 10 times, and an anomaly found in every deployment. I cannot document them, and they are withdrawn.
11. Seven bibliography entries were never cited in the text. Others carried wrong authors, titles, dates or identifiers, including the authors of the O'Reilly Cloud FinOps book and the ISBN of the ITIL manual. The reference list here contains only sources opened during this revision.
12. The logging specification pointed to a field for reasoning tokens that Anthropic's API did not have at the time; the current field was added on May 27, 2026 [13]. It also did not say how reasoning relates to billed output, which differs by provider. Appendix B replaces it.
13. Three roles were described as "defined in this paper" and were given no definition. They are dropped.

## Appendix A. Self-check

Fifteen prompts for a team conversation. There is no score.

1. Every production application that calls a model writes a request log.
2. Each record carries application, team, session and agent.
3. Logged cost is compared with provider usage reports every month, and the difference is explained by category.
4. Effective price per token is computed from billed usage.
5. Reasoning tokens are recorded using the right rule for each provider.
6. Cache writes and reads are recorded separately from uncached input.
7. Seats and commitments are allocated to teams alongside metered usage.
8. Cost per session is reported at the median, the 95th percentile and the maximum, with the share of spend from the top 1% of sessions.
9. Every unattended agent has a limit at the provider or gateway.
10. Keys have a rate ceiling as well as a total.
11. The overshoot of each limit has been measured in a test.
12. Agents that can start other agents have a depth limit.
13. Model and reasoning effort are written down per application, with the reason.
14. Each use case has a written definition of a successful outcome, and failed attempts are counted in its cost.
15. Before switching models, compute the break-even condition from billed cost, billed tokens, all attempts and distinct successful outcomes in a comparable trial.

## Appendix B. Request log record

One record per attempt at a model call, written at a gateway or in the application. A retry is a new record with the same `operation_id`. Records are written or updated by `attempt_id`, so late-arriving usage replaces an earlier incomplete record.

| Field | Type | Notes |
|---|---|---|
| `operation_id` | string | The logical step. Shared by an attempt and its retries |
| `attempt_id` | string | Unique per attempt |
| `provider_request_id` | string or null | From the provider. May be missing when a call fails |
| `started_at`, `ended_at` | ISO 8601 UTC; `ended_at` nullable | Null if the call never completed |
| `application_id`, `team_id`, `use_case_id` | string | Set by the application; a gateway can carry them |
| `feature_id`, `customer_ref` | string or null | Optional. `customer_ref` is a pseudonymous identifier |
| `session_id` | string | Shared by all calls in one task |
| `agent_id`, `parent_agent_id`, `depth`, `step` | string, string or null, integer, integer | Position in the agent tree and loop |
| `provider`, `endpoint`, `model_id`, `service_tier`, `region` | string | The mappings below depend on provider and endpoint |
| `billing_account` | string | Provider project, workspace or key alias used to reconcile |
| `raw_usage` | object or null | The usage counters returned by the provider. Counts only, no content |
| `usage_status` | enum | reported, partial, not_reported, incomplete_stream |
| `input_uncached_tokens` | integer or null | Normalized |
| `cache_writes` | array of {tokens, rate_key}, or null | Separately billed cache-write counts by the provider's rate bucket, on the same attempt record |
| `cache_read_tokens` | integer or null | Normalized |
| `output_billed_tokens` | integer or null | Normalized billable output, reasoning included |
| `reasoning_tokens` | integer or null | A breakdown of `output_billed_tokens`. Never added to it |
| `tool_calls`, `tool_billable_units` | integer or null | Tool charges billed separately from tokens |
| `stop_reason`, `limit_hit` | string or null, boolean | Includes completed, error, limit reached |
| `status` | enum | success, error. Describes the call, not the business outcome |
| `billed` | enum | yes, no, unknown |
| `rate_card_id` | string | The price table and effective date used |
| `estimated_token_cost`, `currency` | decimal or null, string | Estimated metered token cost until reconciled. Null when a required count or rate is unknown |
| `estimated_tool_cost` | decimal or null | Tool charges, kept separate from token cost |
| `outcome_id` | string or null | The business outcome this attempt contributed to |

Outcomes are kept in a separate table keyed by `outcome_id`, with `use_case_id`, a status of success, failure or pending, and the time it was decided. A model call that succeeds does not make its outcome a success.

Normalizing usage, as of November 29, 2026:

- Anthropic Messages. `input_uncached_tokens` = `usage.input_tokens`. `cache_writes` takes one entry each for `usage.cache_creation.ephemeral_5m_input_tokens` and `usage.cache_creation.ephemeral_1h_input_tokens` where the breakdown is returned; `usage.cache_creation_input_tokens` is their total and is not added again. `cache_read_tokens` = `usage.cache_read_input_tokens`. `output_billed_tokens` = `usage.output_tokens`. `reasoning_tokens` = `usage.output_tokens_details.thinking_tokens`.
- OpenAI Responses. `cache_read_tokens` = `usage.input_tokens_details.cached_tokens`, which is a subset of reported input. On models that report cache writes separately, `cache_writes` takes `usage.input_tokens_details.cache_write_tokens` under the configured lifetime (30 minutes or 12 hours where supported). `input_uncached_tokens` = `usage.input_tokens` minus both. `output_billed_tokens` = `usage.output_tokens`. `reasoning_tokens` = `usage.output_tokens_details.reasoning_tokens`.
- Google Gemini generateContent, text rates. `cache_read_tokens` = `cachedContentTokenCount`, a subset of the prompt count. `input_uncached_tokens` = `promptTokenCount` minus `cachedContentTokenCount`. `output_billed_tokens` = `candidatesTokenCount` + `thoughtsTokenCount`. `reasoning_tokens` = `thoughtsTokenCount`. If a thinking model returns no thought count, record null for both output fields and set `usage_status` to partial. Cache storage is billed separately from tokens and belongs in reconciliation.

Check each mapping against one real response per provider and endpoint before relying on it, and again when a provider changes its API.

Rules:

- Null means the value is unknown or does not apply to that provider. Use zero for an omitted optional counter only where the provider's API contract establishes zero. `usage_status` says whether usage arrived in full, in part or not at all, and the mapping above says which fields apply. When a required rate bucket is unknown, leave the estimate null.
- `estimated_token_cost` is computed from the billable token counts and the rate card. Reasoning is already inside billed output. Tool charges go in `estimated_tool_cost`.
- Reconcile in two steps each month. First compare logged usage and `estimated_token_cost` by `billing_account` with the provider's usage report for the same period. Report two coverage figures beside the totals: the share of attempts, against the gateway's or provider's request count, that have a record; and the share of records with a non-null estimate. A sum that skips null estimates looks better than it is. Then explain the remaining difference from the invoice by category: seats and subscriptions, commitments, tool and platform charges, cache storage, credits and discounts, taxes, currency, late adjustments.
- Metered token cost per successful outcome: for a use case and period, divide known `estimated_token_cost` on all attempts recorded in the period by the number of distinct successes decided in the period. Retries, failed attempts, unresolved outcomes and outcomes that never succeed all count in the numerator. This is a throughput measure for the period and can mix cohorts at the boundary. For a completed-outcome analysis, fix a starting cohort and follow all its attempts to closure. Report missing estimates, unassigned attempts and pending outcomes beside the ratio. With no successes, report spend and mark the ratio undefined.
- Do not store prompts, responses or reasoning text in this log. In healthcare settings they can contain protected health information.

Two synthetic records (Claude Sonnet 5.5 list prices of November 29, 2026). The first attempt fails mid-stream with no usage returned. The retry succeeds as a call. The outcome it belongs to is decided later and recorded in the outcomes table.

```json
{
  "operation_id": "op-7f3a", "attempt_id": "att-7f3a-1", "provider_request_id": null,
  "started_at": "2026-11-29T18:04:02Z", "ended_at": null,
  "application_id": "claims-triage", "team_id": "payment-integrity", "use_case_id": "claim-review",
  "feature_id": null, "customer_ref": null,
  "session_id": "sess-2291", "agent_id": "lead", "parent_agent_id": null, "depth": 0, "step": 7,
  "provider": "anthropic", "endpoint": "messages", "model_id": "claude-sonnet-5-5",
  "service_tier": "standard", "region": "global", "billing_account": "ws-claims-prod",
  "raw_usage": null, "usage_status": "incomplete_stream",
  "input_uncached_tokens": null, "cache_writes": null,
  "cache_read_tokens": null, "output_billed_tokens": null, "reasoning_tokens": null,
  "tool_calls": null, "tool_billable_units": null,
  "stop_reason": "error", "limit_hit": false, "status": "error", "billed": "unknown",
  "rate_card_id": "anthropic-2026-11-29", "estimated_token_cost": null, "estimated_tool_cost": null, "currency": "USD",
  "outcome_id": "synthetic-outcome-001"
}
```

```json
{
  "operation_id": "op-7f3a", "attempt_id": "att-7f3a-2", "provider_request_id": "req_synthetic_02",
  "started_at": "2026-11-29T18:04:11Z", "ended_at": "2026-11-29T18:04:19Z",
  "application_id": "claims-triage", "team_id": "payment-integrity", "use_case_id": "claim-review",
  "feature_id": null, "customer_ref": null,
  "session_id": "sess-2291", "agent_id": "lead", "parent_agent_id": null, "depth": 0, "step": 7,
  "provider": "anthropic", "endpoint": "messages", "model_id": "claude-sonnet-5-5",
  "service_tier": "standard", "region": "global", "billing_account": "ws-claims-prod",
  "raw_usage": {"input_tokens": 0, "cache_creation_input_tokens": 3000,
                "cache_creation": {"ephemeral_5m_input_tokens": 3000, "ephemeral_1h_input_tokens": 0},
                "cache_read_input_tokens": 19000, "output_tokens": 800,
                "output_tokens_details": {"thinking_tokens": 500}},
  "usage_status": "reported",
  "input_uncached_tokens": 0, "cache_writes": [{"tokens": 3000, "rate_key": "5m"}],
  "cache_read_tokens": 19000, "output_billed_tokens": 800, "reasoning_tokens": 500,
  "tool_calls": 1, "tool_billable_units": 0,
  "stop_reason": "tool_use", "limit_hit": false, "status": "success", "billed": "yes",
  "rate_card_id": "anthropic-2026-11-29", "estimated_token_cost": 0.0174, "estimated_tool_cost": 0, "currency": "USD",
  "outcome_id": "synthetic-outcome-001"
}
```

Second record: 3,000 x $2.50 per million + 19,000 x $0.10 per million + 800 x $10 per million = $0.0075 + $0.0019 + $0.0080 = $0.0174. If the gateway independently counted two attempts, record coverage is 100% and estimate coverage is 50%. The known estimated token subtotal is $0.0174, with one attempt's charges unresolved. The failed attempt's `billed` field changes only if the provider's records can be tied to it.

## Appendix C. Documented limits of spending controls

As documented on November 29, 2026. None was tested for this paper.

| Control | Documented behavior |
|---|---|
| OpenAI hard spend limits (optional, by project or organization) | Can be exceeded while the limit propagates [20] |
| Anthropic monthly workspace caps | May miss some usage in the Default Workspace; the organization cap applies to that usage [21] |
| Google Gemini API project-level caps | Described as experimental; agent sessions may run over [22] |
| Vercel AI Gateway budgets | Further in-scope calls are rejected once a budget is reached; authentication scope and bring-your-own-key arrangements affect what counts [23] |
| Cloudflare AI Gateway spend limits | Can block requests or route them to a fallback; concurrent calls can overshoot before spend is updated [24] |

## References

[1] Menlo Ventures. "2026: The State of Enterprise AI." https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/
[2] Ramp Economics Lab. Ramp AI Index. Data through October 2026; token tables for the weeks ending October 18 and November 15, 2026. https://ramp.com/data/ai-index
[3] Angelo, J. "Uber burned through its entire 2026 AI budget in four months. Now its COO is questioning whether it's worth it." Fortune, May 26, 2026. https://fortune.com/2026/05/26/uber-coo-ai-spending-tokens-claude-code/
[4] Medisetty, U. K. "Running a Software Factory Efficiently at Uber Scale." Uber Engineering, August 27, 2026. https://www.uber.com/us/en/blog/efficient-software-factory/
[5] Marshall, E. "What we learned after moving 100B tokens/week to open-weight models." Ito, July 13, 2026. https://www.ito.ai/blog/measuring-100b-tokens-week-open-weight-models
[6] Pinterest Engineering. "On the (re)-prioritization of open-source AI." December 4, 2025. https://medium.com/pinterest-engineering/on-the-re-prioritization-of-open-source-ai-86f7279481e3
[7] Dropbox Tech. "Optimizing Dropbox Dash relevance judge with DSPy." March 17, 2026. https://dropbox.tech/machine-learning/optimizing-dropbox-dash-relevance-judge-with-dspy
[8] Baseten. "How Sully.ai returned 30M+ clinical minutes to healthcare using open-source models." Customer story. https://www.baseten.co/resources/customers/sully-ai-returns-30m-clinical-minutes-using-open-source/
[9] Anthropic Engineering. "How we built our multi-agent research system." June 13, 2025. https://www.anthropic.com/engineering/multi-agent-research-system
[10] Anthropic. Pricing. Claude Platform Docs. https://platform.claude.com/docs/en/about-claude/pricing
[11] GitHub, anthropics/claude-code, issue 69578. Opened June 19, 2026. https://github.com/anthropics/claude-code/issues/69578
[12] Anthropic. Extended thinking. Claude Platform Docs. https://platform.claude.com/docs/en/build-with-claude/extended-thinking
[13] Anthropic. Release notes, May 27, 2026. https://platform.claude.com/docs/en/release-notes/overview#may-27-2026
[14] OpenAI. Reasoning guide. https://developers.openai.com/api/docs/guides/reasoning
[15] Google. Gemini API, generate content reference. https://ai.google.dev/api/generate-content
[16] Google. Gemini API pricing. https://ai.google.dev/gemini-api/docs/pricing
[17] Reddit, r/googlecloud. "Hit with a bill of 82k usd within 5 hours." September 2026. https://www.reddit.com/r/googlecloud/comments/1wccarj/hit_with_a_bill_of_82k_usd_within_5_hours/
[18] Reddit, r/googlecloud. "$82,000 in 48 Hours from stolen Gemini API Key. My monthly Usage Is $180. Facing Bankruptcy." February 2026. https://www.reddit.com/r/googlecloud/comments/1reqtvi/82000_in_48_hours_from_stolen_gemini_api_key_my/
[19] Lyons, J. "Dev stunned by $82K Gemini bill after unknown API key thief goes to town." The Register, March 3, 2026. https://www.theregister.com/security/2026/03/03/dev-stunned-by-82k-gemini-api-key-bill-after-theft/4925029
[20] OpenAI. Spend limits guide. https://developers.openai.com/api/docs/guides/spend-limits
[21] Anthropic. Workspaces. Claude Platform Docs. https://platform.claude.com/docs/en/manage-claude/workspaces
[22] Google. Gemini API billing. https://ai.google.dev/gemini-api/docs/billing
[23] Vercel. AI Gateway budgets. https://vercel.com/docs/ai-gateway/observability-and-spend/budgets
[24] Cloudflare. AI Gateway spend limits. https://developers.cloudflare.com/ai-gateway/features/spend-limits/
[25] Emberson, L. and Roodman, D. "The plunging price of thought." Epoch AI, September 22, 2026. https://epoch.ai/publications/the-plunging-price-of-thought
[26] Stanford HAI. AI Index Report 2025, chapter 1. https://hai.stanford.edu/assets/files/hai_ai-index-report-2025_chapter1_final.pdf
[27] Ramp Economics Lab. AI Index, November 2026. https://ramp.com/data/ai-index-nov-2026
[28] Gartner. "Gartner Forecasts Worldwide AI Platforms and Models Market to Grow 63% in 2026." July 20, 2026. https://www.gartner.com/en/newsroom/press-releases/2026-07-20-gartner-forecasts-worldwide-ai-platforms-and-models-market-to-grow-63-percent-in-2026
[29] FinOps Foundation. FinOps X 2025 Day 2 keynote recap. June 4, 2025. https://www.finops.org/insights/finops-x-2025-day-2-keynote/
[30] FinOps Foundation. FinOps X 2025 Day 1 keynote recap. June 3, 2025. https://www.finops.org/insights/finops-x-2025-day-1-keynote/
[31] FinOps Foundation. "FOCUS 1.2 available." June 3, 2025. https://www.finops.org/insights/focus-1-2-available/
[32] FOCUS. FOCUS 1.5 release scope. https://focus.finops.org/focus-1-5-release-scope/
[33] FinOps Foundation. FinOps for AI Overview. https://www.finops.org/wg/finops-for-ai-overview/
[34] FinOps Foundation. The Total Cost of AI (TCA) and per Product TCA. https://www.finops.org/wg/total-cost-of-ai-tca/
[35] FinOps Foundation. State of FinOps 2026. https://data.finops.org/
[36] Cursor. "Clarifying our pricing." July 4, 2025. https://cursor.com/blog/june-2025-pricing
[37] Gartner. "AI-Enabling Cloud Services are the Future of Cloud." September 24, 2025. https://www.gartner.com/en/newsroom/press-releases/2025-09-24-ai-enabling-cloud-services-are-the-future-of-cloud
[38] Gartner. "Gartner Says Worldwide AI Spending Will Total $1.5 Trillion in 2025." September 17, 2025. https://www.gartner.com/en/newsroom/press-releases/2025-09-17-gartner-says-worldwide-ai-spending-will-total-1-point-5-trillion-in-2025
[39] Gartner. "Gartner Says Worldwide AI Spending Will Total $2.5 Trillion in 2026." January 15, 2026. https://www.gartner.com/en/newsroom/press-releases/2026-1-15-gartner-says-worldwide-ai-spending-will-total-2-point-5-trillion-dollars-in-2026
[40] CoreWeave, Inc. Form S-1, March 3, 2025. https://www.sec.gov/Archives/edgar/data/1769628/000119312525044231/d899798ds1.htm
[41] CoreWeave. Third quarter 2025 results. https://investors.coreweave.com/news/news-details/2025/CoreWeave-Reports-Strong-Third-Quarter-2025-Results/
[42] Rogers, O. "Neoclouds: a cost-effective AI infrastructure alternative." Uptime Institute Journal, February 26, 2025. https://journal.uptimeinstitute.com/neoclouds-a-cost-effective-ai-infrastructure-alternative/
[43] Fireworks AI. "Agents don't fail on intelligence. They fail on execution." Browser-agent benchmark conducted by Notte. May 20, 2026. https://fireworks.ai/blog/agent-execution-tax-browser-agent-benchmark
[44] AgentBudget. "AgentBudget: Real-Time Cost Enforcement for AI Agents." White paper, February 2026. https://agentbudget.dev/agentbudget_whitepaper_v1.pdf
[45] Gottdank, C. "Introducing Helicone V2: A Complete Development Lifecycle for LLM Applications." Helicone, February 19, 2025. https://www.helicone.ai/blog/introducing-helicone-v2

All URLs accessed November 29, 2026.

