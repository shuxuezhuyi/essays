# Mathematical Credit in the Age of AI: A Possible Future

<!-- language-basis: paper-3.md; dependency: one-way; maintenance-record: research/第三篇论文版本对应与维护.md -->

**Abstract:** Artificial intelligence (AI) is changing the relationships among mathematical results, individual abilities, and career rewards. This paper explores one possible future for the recognition and reward of mathematical work, with the aim of supporting valuable work of different kinds and preserving opportunities for human understanding and autonomous inquiry. It distinguishes contributions, records of attribution, recognition by peers, and credit, defined here as the practical consequences of evaluation for contributors' careers and working conditions. Models and analyses of priority competition, collaboration, public provision, and funding decisions illustrate how the value of a result, the evidence it provides about individual ability, and the reasons for allocating resources can come apart. The arrangement envisaged here would retain authorship and explicitly record at least three types of contribution: discovery, verification, and understanding. Different forms of mathematical work could thereby receive credible scholarly recognition and inform substantive evaluation. Institutions would determine practical rewards according to their legitimate purposes. Understanding and reconstruction should have routes to recognition and support in their own right, and recognition of past contributions should be considered separately from the allocation of future research opportunities. This arrangement would allow discoverers who do not understand an entire proof to receive appropriate attribution and, when warranted, support. It accepts that evaluation will be imperfect, that its costs must be kept reasonable, and that institutional practices may differ. Its difficulties include building credible publication venues, addressing the influence of power on professional judgment, and distributing the costs of reform. The conclusion considers students' concerns about being scooped, demonstrating ability, and entering mathematical careers, explaining which opportunities the proposed arrangement aims to expand and which losses and uncertainties it leaves unresolved.

**Keywords:** AI mathematics; credit; contribution assessment; scientific priority; authorship; game-theoretic models

## 1. From Mathematical Results to Career Rewards

Researchers are already using artificial intelligence (AI) to solve publicly posed mathematical problems, generate proofs, and make research manuscripts publicly available. Much of the controversy concerns what happens when these results enter existing academic institutions: who receives recognition for being the first to obtain a result, who is willing to understand and reconstruct it, and which forms of work lead to jobs, funding, and sustained research opportunities. Among the reactions collected by *Proofs and Prompts*, Giulio Tiozzo raises the question of rewards for mathematical digestion, while Martin Bridson is concerned with research autonomy (Proofs and Prompts moderators, 2026, contributions by Tiozzo and Bridson). <!--ref:proofsprompts2026reactions--><!--anchor:section:Giulio Tiozzo; Martin Bridson-->

These changes already affect the choices facing students and early-career researchers. Hollom describes how rapid research developments have altered his plans for job applications and questions whether explanatory work will receive professional recognition. Pongnakintr, writing as a prospective doctoral applicant, asks whether evaluating students by the work they produce might undermine the purpose of training when machines can obtain results increasingly easily (Hollom, 2026, main text; Pongnakintr, 2026, main text and author's October 7 reply). <!--ref:hollom2026threeyears--><!--anchor:section:Main text--><!--ref:pongnakintr2026phd--><!--anchor:section:Main text; Comments, Sirawit Pongnakintr, October 7--> The relationships among mathematical work, ability, and career opportunities are changing, but students must decide now what to learn and where to invest their time.

A reliable result can be discovered, verified, and released before others understand it, reconstruct its proof, or develop it further. These activities are increasingly undertaken by different people. The mathematical community needs to know who contributed what, and contributors need opportunities to secure continued support on the strength of their respective work.

This paper uses **credit** in a deliberately restricted sense: the practical consequences of how a person's contributions are evaluated and recognized, including employment, funding, performance assessments, research conditions, and professional standing. Making a contribution, recording it through authorship or acknowledgment, receiving recognition from peers, and **obtaining practical benefits** are related but separable events. Someone may explain mathematics clearly, help many colleagues, and receive considerable praise, yet lack the time or funding to continue. For someone else, being named as an author on a paper may count toward an institution's workload requirements and directly improve their professional situation. For changes in attribution to affect mathematical activity, universities and funders must use contribution records when deciding what opportunities and resources people receive.

Merton situates disputes over scientific priority within institutions of recognition and reward; Strevens further examines how the priority rule affects the allocation of research effort (Merton, 1957; Strevens, 2003, §§3–5). <!--ref:merton1957--><!--anchor:section:INSTITUTIONAL NORMS OF SCIENCE--><!--ref:strevens2003--><!--anchor:section:3; 4; 5--> Ringelberg distinguishes individuals' positive evaluative attitudes, the reputations that emerge within a community, and the information conveyed through institutional channels such as publications, citations, and awards. He also examines how these attitudes, reputations, and institutional signals relate to career opportunities, emphasizing that professional norms and career incentives can diverge when institutions fail to convey information about work that the community values (Ringelberg, 2026, §§3.2–3.5, 4.1, and note 9). <!--ref:ringelberg2026--><!--anchor:section:3.2; 3.3; 3.4; 3.5; 4.1; Notes--> His concept of credit is broader than the one used here. We distinguish its practical consequences for contributors in order to examine how records of contribution translate into opportunities to undertake and continue research.

Mathematical research needs both new results and people who can understand, build on, and develop them. Thurston discussed work that helps others understand mathematics and the place of that work within established systems of recognition (Thurston, 1994, §§5–6). <!--ref:thurston1994--><!--anchor:section:5; 6--> AI changes the relative difficulty of different activities and the conditions under which they are undertaken, bringing existing problems of evaluation into sharper focus. If discoveries that can be made with relatively little effort continue to confer substantial career advantages, people who spend years understanding and reconstructing mathematics may lack comparable opportunities. If evaluators respond by reducing rewards for discovery across the board, valuable exploration may also lose support.

Our aim is to enable researchers to obtain sustained support through valuable contributions to discovery, understanding, and the further development of mathematics, while giving students and early-career researchers opportunities to enter this work and choose questions of their own. We therefore propose closer connections among contribution records, scholarly recognition, and practical rewards. Different forms of mathematical work should be eligible for recognition and support, while institutions should retain room to evaluate them according to their respective legitimate purposes. The analysis examines how such changes might affect people's choices and the costs and trade-offs that pursuing these aims may involve.

We begin with the information that discovery records provide about individual ability and the effects of priority rewards on subsequent collaboration. We then consider who would still undertake and release mathematical work if some rewards were reduced. These analyses support a discussion of credible scholarly recognition, its use in funding and employment decisions, and the reform responsibilities of individuals and institutions. Payoff parameters in the models represent the interests participants expect to advance when making particular choices.

## 2. Discovery Records, Priority Rewards, and Signals of Ability

### 2.1. The Cost of Solving a Problem and the Reward for Being First

Suppose a mathematical problem has been clearly stated and researchers can obtain a reliable result using AI services of comparable capability. Once someone obtains and releases the result, the others can stop working on the same task. The spending rate must therefore be distinguished from total expenditure before the competition ends: spending at a higher rate may also yield the result sooner and end the need for further expenditure.

Consider a model in which all researchers stop when the first result is obtained. There are $n\geq2$ researchers already running AI systems, with the following assumptions and notation:

- Researcher $i$ pays at a constant rate $r_i>0$ while their system runs; $R=\sum_{j=1}^{n}r_j$ is the aggregate spending rate.
- The expected cost for any researcher to obtain the result alone is $c>0$. The instantaneous success rate is proportional to the spending rate: if researcher $i$ did not stop when someone else succeeded, their potential completion time $T_i$ would be exponentially distributed with rate $r_i/c$. These times are mutually independent.
- The first success occurs at $T=\min_i T_i$. The successful researcher releases the result immediately, everyone stops immediately, and each pays only for resources consumed up to $T$. There are no nonrefundable expenditure commitments.
- The additional private reward for being first is $V>0$, valued equally by all researchers. Rewards and costs are expressed in the same utility units. Benefits that do not depend on who wins are omitted from the payoff calculation.
- Researcher $i$ has probability $\pi_i$ of being first and expected net payoff $U_i$, calculated from this reward and the running cost.

At the given spending rates, independence yields, for $t\geq0$,

$$
\Pr(T>t)=\prod_{j=1}^{n}e^{-r_jt/c}=e^{-Rt/c},
\qquad
\mathbb{E}[T]=\frac{c}{R}.
$$

The probability that researcher $i$ succeeds first is

$$
\pi_i=\int_0^\infty\frac{r_i}{c}e^{-Rt/c}\,dt
=\frac{r_i}{R}.
$$

Since their actual expenditure is $r_iT$,

$$
U_i=V\pi_i-r_i\mathbb{E}[T]
=(V-c)\frac{r_i}{R},
\qquad
\mathbb{E}\left[\sum_{i=1}^{n}r_iT\right]
=R\mathbb{E}[T]=c.
$$

In this model, a higher aggregate spending rate shortens the expected duration of the competition, while expected total expenditure remains $c$. If the priority reward satisfies $V>c$, then, holding the others' rates fixed, a researcher can increase both their probability of winning and their expected net payoff by increasing their spending rate. A large reward can therefore sustain incentives to race even though the expected total cost of obtaining the result remains $c$.

The model separates the cost of solving the problem, the attribution of priority, and the associated career reward. The task and the available tools determine the expected cost of working alone. Spending rates determine the probability of finishing first, and chance determines the outcome of a particular race; evaluation rules determine what the winner receives. A result obtained at little AI expense may still bring substantial professional benefits under existing rules. Assessing those benefits requires asking what contribution they reward, what subsequent work they encourage, and what useful information the discovery provides about the individual.

### 2.2. The Value of a Discovery and Its Evidence of Ability

Priority rewards can serve different purposes. An institution may reward an important discovery already made or use a discovery record as evidence of future research ability. AI particularly affects the latter use.

Consider the ability to understand and reconstruct proofs. A simple model divides applicants into two types and asks how a discovery record changes an institution's assessment:

- $H$ and $L$ denote higher and lower levels of this ability. The types are mutually exclusive and exhaustive within the model.
- The institution's prior probability that an applicant has type $H$ is $\theta=\Pr(H)\in(0,1)$, so $\Pr(L)=1-\theta$.
- $E$ is the event that the applicant obtains a specified AI-assisted discovery. The probabilities $\Pr(E\mid H)$ and $\Pr(E\mid L)$ describe success under the same tool conditions and are both positive.
- $\Pr(H\mid E)$ and $\Pr(L\mid E)$ are the institution's posterior probabilities after observing the discovery record.

Bayes' rule expresses the posterior odds as the prior odds multiplied by the likelihood ratio:

$$
\frac{\Pr(H\mid E)}{\Pr(L\mid E)}
=\frac{\theta}{1-\theta}
\frac{\Pr(E\mid H)}{\Pr(E\mid L)}.
$$

When the likelihood ratio is close to $1$, the record does little to distinguish the two levels of ability. If these two likelihoods are equal, the posterior probability equals the prior probability. An institution must then look to other work to assess the applicant's ability to understand and reconstruct proofs.

Evaluators therefore need to identify which features of the achievement matter to their decision. An institution seeking evidence of human understanding should give such discovery records less weight and examine what applicants have actually done in understanding and reconstructing mathematics and organizing research. Rewards justified mainly by the discovery's value as a signal of ability should be adjusted accordingly. An institution committed to supporting important discoveries may nevertheless provide substantial funding if it accurately understands the applicant's contribution and abilities and has reason to expect the funding to advance its legitimate aims. The discovery's mathematical value and the record's information about individual ability play different roles in these decisions.

What discoverers receive also affects which resources later researchers can obtain and whom they need to work with. We next examine the relationship between discoverers and those who subsequently make the results understood.

## 3. Subsequent Understanding, Collaboration, and Cumulative Advantage

Even with truthful contribution disclosure, funding decisions, hiring, and performance assessments influence what people work on and whom they collaborate with. Someone who makes an important contribution to understanding a result may still struggle to obtain the conditions for independent research.

### 3.1. Why Those Who Develop Understanding May Depend on Earlier Discoverers

Hill and Stein's study of structural biology shows how publication and evaluation practices can shape priority rewards. Scooped papers subsequently received fewer citations, with differences in publication venues accounting for a substantial part of the gap. Yet later papers still received a substantial share of the combined citations to the earlier and later work (Hill & Stein, 2025, §§IV.C, VIII). <!--ref:hillstein2025--><!--anchor:section:IV.C; VIII--> Decisions by editors, journals, and readers jointly affect the rewards received by the two groups. In AI mathematics, later work may also differ in kind from the initial discovery: it may explain a key idea, connect the result to another theory, or find a proof that people can understand more readily. Such contributions need suitable routes to recognition.

Suppose researcher A uses AI to obtain and release a result, and researcher B can understand, reconstruct, and develop it. B can pursue this work independently, collaborate with A, or turn to other activities. Taking the last option as the baseline, we express B's benefits and costs in the same utility units and use the following notation:

- Subscripts $I$, $C$, and $0$ denote independent work, collaborative work, and the alternative activity, respectively.
- $R_I$ and $R_C$ are the expected rewards accruing to B from independent and collaborative work.
- $K_I$ and $K_C$ are the costs B bears under each arrangement, including effort, expenditure, and the opportunity cost of forgoing other activities.
- $U_I$, $U_C$, and $U_0$ are the expected net payoffs relative to the baseline, with $U_0=0$.

Then

$$
U_I=R_I-K_I,\qquad
U_C=R_C-K_C,\qquad
U_0=0.
$$

When

$$
R_I-K_I<0<R_C-K_C,
$$

collaboration is B's best option among the three. If the costs are equal, $K_I=K_C=K$, this condition simplifies to

$$
R_I<K<R_C.
$$

Working with A can improve B's prospects in several ways. A's research assistance may reduce $K_C$, while A's reputation, funding, and professional networks may make the joint work more likely to be read, accepted, and recognized, raising $R_C$. If B's independent explanations are consistently treated as ancillary to the original discovery, however, $R_I$ may be too low to sustain the work. B may then be formally free to work independently and release an explanation, yet be able to continue in practice only through collaboration with A. A may also welcome the arrangement: B's explanation and further development make the original result easier to use and bring A additional recognition and research opportunities.

Even when this collaboration is voluntary and mutually beneficial, we should ask why B has so little opportunity to pursue valuable work independently. Suppose A's work in obtaining the theorem could readily have been done by others, whereas B's understanding and reconstruction create important mathematical value that would be difficult to replace. If evaluation practices continue to overvalue A's role in the AI-assisted discovery, treating it as a major personal research achievement and thereby making B dependent on A for career recognition, there is strong reason to question the allocation of resources. A's real assistance and the benefits of collaboration must be assessed alongside this disparity in opportunities.

### 3.2. How Priority Advantages Accumulate Through Resources and Reputation

The priority reward represented by $V$ can give the first person to release a result advantages that translate into funding and other resources for subsequent research. These advantages affect who can participate next and which problems they can choose. Reputation can also help researchers attract collaborators, secure funding, and organize work. These cumulative effects can generate two contrasting feedback loops.

In a **virtuous cycle**, valuable contributions and research conditions reinforce one another. Recognition enables contributors to continue working and organize collaborations that produce further valuable mathematics:

$$
\begin{aligned}
\text{Valuable mathematical contributions}
&\longrightarrow \text{Commensurate reputation and resources}\\
&\longrightarrow \text{Greater research and organizational capacity}\\
&\longrightarrow \text{Further valuable contributions}
\longrightarrow \cdots
\end{aligned}
$$

In a **vicious cycle**, an evaluative bias reinforces itself. If readily replaceable AI-assisted discoveries remain overvalued while independent work on understanding receives persistently low rewards, earlier discoverers can use their resources to buy more computing power and attract collaborators. Further publication records then bring further resources. Others have fewer opportunities to work independently and face greater pressure to join the same competition or attach themselves to earlier discoverers:

$$
\begin{aligned}
\text{An initial discovery contribution is overvalued}
&\longrightarrow \text{Reputation and resources concentrate on earlier discoverers}\\
&\longrightarrow \text{Greater advantages in priority races and collaboration}\\
&\longrightarrow \text{Existing rules amplify their rewards}\\
&\longrightarrow \text{Further concentration of reputation and resources}
\longrightarrow \cdots
\end{aligned}
$$

The cycles can intertwine. Someone whose contribution was initially overvalued may later acquire real organizational abilities through an established reputation and make important contributions. Those contributions deserve recognition. When allocating the next round of resources, however, an institution still needs to compare what B or other suitable researchers could accomplish with similar support through other channels. Recognizing A's later achievements does not remove the initial bias or the disparities in opportunity it created.

Strevens's analysis of the Matthew effect offers a reason to support some reputational advantages. A reliable reputation can justify trusting a result that has not yet been independently tested, encouraging beneficial uses of that result. Under certain incentive conditions, this additional benefit can justify unequal rewards. Independent testing gradually displaces reputation in this role (Strevens, 2006, §§5–6, especially §§5.5, 6.3). <!--ref:strevens2006matthew--><!--anchor:section:5; 5.5; 6; 6.3--> Applying this analysis to AI mathematics requires identifying which judgment reputation helps people make. As formal verification becomes more widespread, reputation may matter less for confidence in the correctness of a derivation. Its value as evidence of research significance, explanatory quality, or organizational ability must be assessed separately.

Bol and colleagues compared applicants near a funding threshold in a Dutch early-career grant scheme. Those who initially received funding later obtained more funding, while applicants who narrowly missed out were less likely to enter subsequent competitions. Publication counts, citation counts, and h-indices showed no corresponding discontinuity at the same threshold (Bol et al., 2018, “Data,” “Results,” and “Discussion”). <!--ref:bol2018--><!--anchor:section:Data; Results; Discussion--> The initial funding difference thus affected both subsequent decisions to apply and later funding awards. To assess how such accumulation changes mathematical research, we need to examine the conditions it creates for different researchers and the contributions those conditions enable.

If some priority rewards are reduced to create more opportunities for subsequent work, we must also ask who will still undertake and release the initial results. The fact that many people can perform a task does not establish that someone will do it in time.

## 4. Participation and Public Provision After Rewards Change

### 4.1. Motivations for Participation

Career rewards are one reason to engage in mathematics. Interest, a need to use a result, and satisfaction from helping the community or receiving recognition can also motivate action. Consider a potential participant $i$ deciding whether to try to obtain and release a result. Nonparticipation is the baseline, and all benefits and costs are expected values at the time of the decision, expressed in the same utility units:

- $R_i$ is the external career and material reward from participation.
- $B_i$ comprises other private benefits, such as enjoyment of mathematics, the value of a result for one's own use, and satisfaction from helping the community or receiving recognition.
- $C_i\geq0$ is the cost of doing the work and releasing the result, including time, resources, and opportunities forgone.
- $D_i\geq0$ comprises additional expected losses not already included in $C_i$, such as reputational damage or sanctions.
- $G_i$ is the expected net payoff from participating rather than not participating.

Thus

$$
G_i=R_i+B_i-C_i-D_i.
$$

People can differ substantially in their benefits $B_i$ and costs $C_i$. Work that is sufficiently interesting or inexpensive may yield a positive net payoff even when $R_i=0$, whereas work requiring sustained effort may depend more heavily on professional support. The effect of reducing external rewards therefore depends on participants' existing motivations and costs.

To express how these considerations affect participation, let:

- $p_i\in[0,1]$ be the probability that researcher $i$ participates.
- $F_i:\mathbb{R}\to[0,1]$ be a function giving researcher $i$'s probability of participation, nondecreasing in expected net payoff when other conditions are held constant. Different researchers may have different functions $F_i$.

Then

$$
p_i=F_i(G_i)=F_i(R_i+B_i-C_i-D_i).
$$

Holding other conditions fixed, reducing $R_i$ may reduce participation, but $R_i=0$ does not imply $p_i=0$: other benefits and low costs may still make participation attractive. Knowing that some people remain willing to participate is not enough to establish that needed results will be supplied reliably. We also need to know when they will act and whether each is waiting for someone else to do the work.

McKelvey and Palfrey's account of quantal response equilibrium relates relative expected utilities to choice probabilities and requires mutually consistent expectations about others' behavior (McKelvey & Palfrey, 1995, §2). <!--ref:mckelveypalfrey1995--><!--anchor:section:2--> When mathematical results are publicly available, the prospect that someone else will undertake the work affects one's own payoff. The volunteer's dilemma provides a specific game in which to examine that interdependence.

### 4.2. The Volunteer's Dilemma: Who Bears the Cost?

Consider a mathematical task that needs to be completed only once, after which everyone can use the released result. Participants weigh the benefit of this public result against the cost of doing the work, with no additional individual reward:

- There are $n\geq2$ potential participants, each choosing simultaneously whether to act or abstain.
- The cost of completing the task and releasing the result is $c>0$. Each person who acts pays $c$ and is certain to complete the task.
- Each person receives a benefit $v>c$ if at least one person completes the task. Duplicated work adds no further benefit, and there is no additional individual academic reward.
- Each person acts with probability $p\in[0,1]$. We consider symmetric mixed strategies in which choices are independent and everyone uses the same $p$.
- $U_{\mathrm{act}}$ and $U_{\mathrm{abstain}}$ are an individual's expected net payoffs from the respective actions; $P$ is the probability that at least one person completes the task and releases the result.

Diekmann's volunteer's dilemma captures this interdependence: everyone wants the public good to be provided, and everyone would prefer someone else to bear the cost (Diekmann, 1985, abstract and notes 1–3). <!--ref:diekmann1985--><!--anchor:section:Abstract; Notes--> When each other person acts with probability $p$, the expected payoffs are

$$
U_{\mathrm{act}}=v-c,
\qquad
U_{\mathrm{abstain}}=v\bigl[1-(1-p)^{n-1}\bigr].
$$

Writing $\Delta U$ for the difference gives

$$
\Delta U=U_{\mathrm{act}}-U_{\mathrm{abstain}}=v(1-p)^{n-1}-c.
$$

Assuming that each person maximizes their expected net payoff, we seek a Nash equilibrium: no participant can improve their expected payoff by changing their strategy while all others keep theirs unchanged. Specifically, we consider a symmetric interior mixed equilibrium, in which everyone acts with the same probability $p\in(0,1)$ and abstains with probability $1-p$.

If acting had a strictly higher expected payoff than abstaining, a person could improve their payoff by always acting. If abstaining had a strictly higher expected payoff, always abstaining would be better. In either case, the mixed strategy would fail to be a best response and could not be part of the proposed equilibrium. For both actions to be chosen with positive probability in equilibrium, their expected payoffs must therefore be equal: $U_{\mathrm{act}}=U_{\mathrm{abstain}}$. Setting $\Delta U=0$ yields

$$
p^*=1-\left(\frac{c}{v}\right)^{1/(n-1)}.
$$

The corresponding probability that the group provides the result is

$$
P^*=1-(1-p^*)^n
=1-\left(\frac{c}{v}\right)^{n/(n-1)}.
$$

Holding $c$ and $v$ fixed while increasing the number of potential participants gives

$$
\lim_{n\to\infty}P^*=1-\frac{c}{v}<1.
$$

In this symmetric mixed equilibrium, a larger group makes each person more inclined to wait for someone else. The growth in potential participants is accompanied by a decline in individual participation, and the probability of failure approaches $c/v$. Even when many people can perform the task and each retains a positive probability of acting, reliance on others can leave the task undone.

The game also has pure-strategy equilibria in which exactly one person acts. That person would lose the positive payoff $v-c$ by withdrawing, while anyone else would only incur an unnecessary cost by joining. Provision then occurs with probability one. The difference between these equilibria shows why coordinating to identify who will do the work can matter, even without a large individual reward.

AI offers another route to improved provision by reducing costs. In the symmetric mixed equilibrium, with $n$ fixed, $c/v\to0$ implies $P^*\to1$. If the task is sufficiently inexpensive, participants' need for the result itself may sustain a high probability of provision. Whether results will still be supplied after priority rewards fall must therefore be assessed under the relevant cost conditions. Removing a large career reward may leave inexpensive tasks adequately supplied, while more costly tasks require additional organization.

### 4.3. From Participation to Usable Public Results

The mathematical community needs usable results to become available when they are needed for further research. For a given task and time window, index the researchers with positive participation probabilities by $i=1,\ldots,n$, and distinguish participation from successful delivery:

- $p_i\in(0,1]$ is researcher $i$'s participation probability, as in Section 4.1.
- $q_i\in[0,1]$ is the conditional probability, given participation, of obtaining the target result, providing appropriate grounds for its reliability, and releasing it in a traceable, usable form.
- $P$ is the probability that the group obtains at least one public result meeting these requirements.

Researcher $i$ delivers such a result with probability $p_iq_i$. If successful delivery events are independent across researchers, then

$$
P=1-\prod_{i=1}^{n}(1-p_iq_i).
$$

One arrangement may attract many participants yet produce few usable results: $p_i$ is high, but $q_i$ is low. Another may attract fewer participants while providing tools and release procedures that make successful delivery more likely. Neither the number of participants nor the number of uploaded documents shows which arrangement yields more usable results. Reducing duplicated attempts motivated chiefly by career rewards, while improving what each attempt delivers, may allow the community to obtain as many usable results in time, or even more.

Lean and reusable formal libraries can reduce the cost of establishing reliable grounds for a result and increase the probability of successful delivery. Buzzard's account of formalized counterexamples and rapid checking illustrates this practice (Buzzard, 2026a). <!--ref:buzzard2026counterexamples--><!--anchor:section:Group schemes of order n; The Jacobian Conjecture--> In the notation of this section, such improvements can lower the cost $C_i$ and increase the success probability $q_i$, making effective provision easier to sustain with lower external rewards.

Existing public knowledge projects also exhibit varied forms of participation. Mathlib combines broad voluntary contributions with professional maintenance support. In a randomized field experiment at Wikipedia, Gallus found that symbolic awards increased the proportion of new contributors who went on to make further contributions (Lean, n.d.; Gallus, 2017, §§4–5). <!--ref:leanmathliboverview--><!--anchor:section:Library Maintenance; Community and Education--><!--ref:gallus2017--><!--anchor:section:4; 5--> Professional support, recognition, and participants' interests can all operate within the same research community. Reforms can combine them according to the work involved.

A case for retaining large rewards on grounds of increased provision must identify which important results would otherwise fail to become reliably available when needed, and how many such failures the rewards could prevent. If lower rewards already sustain an almost adequate level of provision, increasing the priority reward can add relatively little. If important tasks do go unperformed, institutions can compare priority rewards, limited task payments, direct funding for public projects, and better tools. The comparison should consider both the resources each arrangement consumes and the opportunities it creates for discovery, understanding, and other research.

### 4.4. How Different Feedback Loops May Shape Outcomes

As researchers, evaluators, and other participants respond to one another, these mechanisms can produce different institutional trajectories.

| Trajectory | Conditions sustaining it | Implications for credit reform |
| --- | --- | --- |
| Priority competition persists | The additional reward $V$ remains high, and earlier records bring resources that help researchers win again. | Reform must address how priority records translate into practical rewards. |
| Rewards for discovery decline across the board | Discovery records convey less information about ability, while evaluators struggle to distinguish discovery processes and individual contributions. | Readily obtained results and valuable sustained exploration may lose rewards together. |
| Different contributions receive differentiated evaluation | Valuable contributions can be identified, the information is used in resource decisions, and subsequent work has opportunities for independent support. | Contribution records must inform professional judgments in funding, hiring, and assessment if they are to support varied mathematical work. |
| Commercial incentives play a larger role in discovery | Firms and other actors continue to benefit through model demonstrations, products, and technological competition. | The human mathematical community needs resources for choosing questions and organizing research on its own terms. |

The second trajectory deserves particular attention. If institutions cannot distinguish individual contributions across discovery processes, they may downgrade all discovery records. Valuable long-term exploratory work by human researchers could then lose its support. Using the notation above, suppose an exploratory project receives its external reward only upon success:

- $s_i\in[0,1]$ is the probability of success conditional on participation.
- $V_i\geq0$ is the expected external reward conditional on success, so $R_i=s_iV_i$.

When

$$
s_iV_i+B_i<C_i+D_i,
$$

the expected benefits do not cover the costs and losses. If institutions reduce $V_i$ without distinguishing discovery processes, the participation probability $p_i=F_i(s_iV_i+B_i-C_i-D_i)$ may fall, other things equal. When researchers then reduce sustained exploratory work or leave it altogether, the losses extend beyond current projects to later opportunities to gain experience, train students, and organize new work. At the same time, AI may reduce the costs of explanation, problem selection, and research planning. Moving large rewards from records labeled “discovery” to records labeled “understanding” does not ensure that evaluation will continue to identify important contributions.

These trajectories can coexist or develop into one another. Universities may reduce priority rewards while firms continue investing to demonstrate model capabilities. Machine-generated results could then expand while resources for human-initiated inquiry become scarcer. Evaluation reforms must therefore consider both the effective supply of discoveries and the practical support available for valuable long-term exploration, understanding, and autonomous choice of problems.

Gowers worries that the existing credit system could collapse and that the social structures sustaining human mathematical digestion and transmission could become difficult to maintain (Gowers, 2026). <!--ref:gowers2026selection--><!--anchor:quote:credit%20system--><!--ref:gowers2026selection--><!--anchor:quote:social%20structures--> To support human understanding, valuable explanatory work needs scholarly recognition, and universities and funders need to use that recognition when providing opportunities for continued research. The next two sections examine these stages in turn.

## 5. Contribution Records and Credible Scholarly Recognition

### 5.1. Recording Roles and Responsibilities Within Authorship

Traditional authorship identifies a paper's contributors, helps readers judge whether work is trustworthy and whom to question, and affects authors' practical rewards. Habgood-Coote analyzes the difficulties of bundling these functions. Rennie and colleagues and Holcombe propose reforms involving contributorship, guarantor responsibilities, and specific contribution records (Habgood-Coote, 2024, §§2–4; Rennie et al., 1997, abstract; Holcombe, 2019, §§4, 6). <!--ref:habgood2024authorship--><!--anchor:section:2; 3; 4--><!--ref:rennie1997--><!--anchor:section:Abstract--><!--ref:holcombe2019--><!--anchor:section:4; 6--> Following this established contributorship approach, we propose retaining authorship while distinguishing at least three kinds of mathematical contribution:

- **Discovery:** producing candidate mathematical results, including new theorems, proofs, counterexamples, constructions, and methods.
- **Verification:** establishing reasonable grounds for believing those results to be correct.
- **Understanding:** helping people grasp the ideas behind a proof, the significance of a result, and its connections to existing mathematics.

These activities often overlap. Reconstructing a proof may produce a new method; finding a counterexample may reveal mathematical structure and clarify a theory's limits. One person may take several roles, and several people may share a contribution. Role statements should accurately describe what each person did. Contributions to infrastructure, including tool development, can be recognized through relevant papers, software citations, acknowledgments, and other evaluation channels. AI itself would be recorded as part of the tools and infrastructure used.

Contributors should agree on how their roles are described, based on the work each actually performed, and take responsibility for their public contribution statements. Someone who obtains a new proof with AI but does not understand the entire proof may be listed as an author contributing to discovery when the result is released. They should state what they did, what grounds support confidence in the result, what explanations the work provides, and who supplied each contribution.

The record should also identify responsibilities. Verifiers should accurately describe what they checked; those providing explanations are responsible for those explanations. Responsibility for organizing responses, maintaining materials, or revising results depends on the work undertaken and the commitments made. Collaborators can jointly produce a piece of research through a division of labor, with corresponding responsibilities for vouching for it and communicating about it.

Some participants in the current debate demand more understanding from authors. Hairer emphasizes digesting the mathematical content, tracing its sources, and developing one's own explanation. Etingof similarly requires researchers to understand the mathematics they use and assigns those who release proofs responsibility for connecting new ideas to shared knowledge (Hairer, 2026; Etingof, 2026, §5 and Remark 5.1). <!--ref:hairer2026--><!--anchor:section:Mathematical content; Attribution; Writing style--><!--ref:etingof2026--><!--anchor:section:5--> Our proposal uses differentiated authorship roles to identify who undertakes discovery, verification, and explanation, aligning communication responsibilities with actual participation. A journal devoted to explanation may require the work as a whole to explain its mathematics adequately, with the contributors collectively meeting that requirement through their respective contributions.

The Contributor Roles Taxonomy (CRediT), maintained by the National Information Standards Organization (NISO), already provides a way to record different contributions while explicitly separating contribution records from decisions about authorship eligibility (NISO, n.d.). <!--ref:nisocreditimplementing--><!--anchor:quote:CRediT%20is%20NOT%20intended%20to%20define%20what%20constitutes%20authorship--> These records inform evaluation; funders, universities, and other institutions then determine practical credit in light of the contributions and their own purposes.

### 5.2. Credible Recognition for Different Mathematical Contributions

Understanding and exposition already have an established place in mathematical scholarship. Bourbaki seminars and their published accounts explain important advances, allowing speakers to write valuable expositions of other people's results. The contents of the Société Mathématique de France's 2023–2024 volume identify both speakers and the researchers whose results they discuss (Société Mathématique de France, 2024, table of contents). <!--ref:smf2024bourbaki--><!--anchor:section:Table des matières--> The recently established *Mathematical Discourse* peer-reviews recorded research talks. The results presented need not originate with the speaker; its current rules exclude the closing question-and-answer session from acceptance decisions (Mathematical Discourse, n.d., “About” and “Submissions FAQ”). <!--ref:mathematicaldiscourse--><!--anchor:section:About; Submissions FAQ-->

Mathematics should continue to pursue deep and important advances in the age of AI. Two kinds of work merit particular attention. One gives a deep, clear explanation of a solution to a recognized major problem, enabling the community to understand the breakthrough even if AI produced most of the original solution. The other develops a theory with broad explanatory power, revealing deep connections among important mathematical phenomena. Such works may have substantial scholarly value even when their principal contribution is not a new theorem proved by the author. They should be eligible for formal recognition as papers, monographs, or research talks.

In *Mathematics in the age of AI*, Tao emphasizes digestion, exposition, and theoretical integration. He also proposes requiring authors, before publication, to demonstrate to peers that they can give a clear, correct, and properly attributed expert-level presentation of their work (Tao, 2026, §§6, 8). <!--ref:tao2026mathematicsai--><!--anchor:section:6; 8--> For work whose main contribution is understanding and explanation, we favor making an expert presentation followed by substantive questioning central to peer review. Written papers, proofs, and formal materials allow reviewers to check correctness and completeness and support later re-examination. Presentations and discussion help peers assess the value of the ideas, the depth of the explanation, the scope of the results, and the speaker's ability to address mathematical questions.

The scholarly value of a work and the research abilities of each collaborator require separate judgments. If A obtains a candidate result and B verifies and explains it, B's presentation may satisfy the work's communication requirements and provide strong evidence of B's understanding. A should be assessed primarily through A's own contribution record. Collaborators can meet publication requirements through a division of labor, while the resulting publication provides different evidence about each person's abilities.

Universities facing large applicant pools need to screen out clearly unsuitable applicants at reasonable cost before examining shortlisted candidates in detail. Publication records help them assess the achievements and contributions attributed to an applicant. Prior scholarly review assesses the work's quality and supplies evidence of relevant research ability. In the debate on hiring in the age of AI, Nigam observes that committees cannot closely read large numbers of papers at the initial screening stage, so publication venues perform part of the screening function (Nigam, 2026). <!--ref:nigam2026screening--><!--anchor:section:Comments, Nilima Nigam--> Reliance on a small number of highly reputable venues can be a reasonable initial filter when there is no comparably credible and affordable alternative.

The mathematical community, in turn, needs publication and evaluation arrangements through which explanations of AI discoveries, proof reconstructions, and work revealing theoretical connections can receive credible recognition. These arrangements would give employers and funders usable evidence. Established journals could improve how they receive and review such work; the community could also develop specialized journals, book series, and outlets for research talks. If existing venues persistently exclude these works while new venues cannot gain recognition, the prestige of established publication venues may cease to be a reliable signal of scholarly quality and instead become an exclusionary barrier protecting the existing publishing structure.

After initial screening, evaluators can draw on specific contribution records, research experience, interviews, and research discussions to assess candidates in greater detail. Research ability depends partly on collaborators, environment, resources, the problems pursued, and opportunities that arise. The aim should be sufficiently reliable screening at reasonable cost, accepting the uncertainty that remains in collaborative research and judgments of ability.

Such evaluation depends on professional judgment. We favor a plurality of publication routes, institutional purposes, and opportunities for independent collaboration, so that researchers can turn to other evaluators, collaborators, or funders.

### 5.3. Evaluating What Contributions Accomplish Mathematically

Discovery, verification, and understanding identify kinds of work. The credit a particular contribution warrants depends on what that work accomplishes. A discovery may open a new theoretical direction or be readily obtainable by anyone using the same tools. An explanation may reveal a key mechanism or merely rewrite an existing text more fluently. Evaluation should consider the mathematical value of the result, the participant's marginal contribution, public value and positive externalities, and the relative scarcity of that kind of contribution under current research conditions.

Harlev argues that rewarding AI-assisted and unassisted results differently creates an incentive to conceal AI use when it is difficult to verify. He therefore proposes assessing results on the assumption that AI could have been used in proving them, regardless of whether it actually was (Harlev, 2026). <!--ref:harlev2026evaluation--><!--anchor:quote:we must therefore evaluate all results published from here on out as if they were proven using AI--> We endorse this standard: nonuse of AI does not by itself justify additional credit. On the basis of truthful disclosure, evaluators should distinguish deep understanding, important discovery, effective organization, and readily replaceable operations, asking what each participant added under the conditions at the time.

Von Neumann includes structural elegance, unity, and explanatory power in his account of mathematical choices and achievements. In the current AI debate, Idrissi distinguishes establishing a result from helping people understand it and argues that different explanations of the same result should remain eligible for recognition (von Neumann, 1947, pp. 8–9 of the retypeset version; Idrissi, 2026). <!--ref:vonneumann1947mathematician--><!--anchor:page:8-9--><!--ref:idrissi2026--><!--anchor:section:Two kinds of paper--> Evaluating an explanation requires asking whether it reveals important connections, makes key ideas intelligible, or enables people to formulate new questions and pursue further research.

Both obtaining a result first and subsequently explaining its proof, theoretical connections, and limits can advance mathematics. A's choice of problem, organization of tools, and discovery should be assessed for what they contribute, as should B's explanation, simplification, verification, or connections to other knowledge. A third researcher's later explanation may reveal a different structure or serve different readers; it may also merely repeat existing work. Evaluation should identify the added mathematical value and give valuable later explanations an opportunity for recognition.

Mathematicians also disagree about the aims of their field. Buzzard places greater weight on the more readily measurable growth in the number of correct theorems and expects AI to become increasingly good at explaining mathematics to people (Buzzard, 2026b, “Other views of mathematics,” “‘Understanding’ mathematics,” and “An AI optimist”). <!--ref:buzzard2026grieve--><!--anchor:section:Other views of mathematics; “Understanding” mathematics.; An AI optimist.--> Different funders and fields may reasonably value discovery, understanding, and tools differently in light of their purposes. Both human understanding and organizational capacity can develop with AI assistance. The question for evaluation is what participants effectively enable under actual conditions.

Marginal contributions should be judged against the knowledge, technology, and feasible alternatives available when the work was done. If difficult work organizing mathematical material helped many people understand it, that value was realized. Later technological advances can change the marginal value of similar future work without erasing past contributions.

Developing one's own understanding and helping others understand also warrant distinct assessments. The first increases the range and depth of mathematics that the individual understands; the second helps other people grasp the mathematics concerned. Both have effects worth recognizing.

## 6. Practical Credit, Future Support, and Responsibilities for Reform

### 6.1. Recognizing Past Contributions and Allocating Future Support

Recognizing a contribution already made and deciding who should receive the next grant are different judgments. Contributions already realized can receive appropriate credit. Work with a reasonable prospect of future value can also receive support now, while its unrealized impact remains for later assessment. A single funding decision may both reward past contributions and enable future research, but the reasons for each should be stated separately.

Researchers who previously received better support may indeed have made more and better contributions. If the next funding round aims to sustain broadly distributed human mathematical capacity, however, the institution must also compare what the same resources could enable different people to do. Mongeon and colleagues distinguish funding as a means of conducting research from funding as a reward for previous achievements (Mongeon et al., 2016, “Discussion”). <!--ref:mongeon2016--><!--anchor:section:Discussion--> A ranking of past contributions does not directly establish how much additional support would benefit each person's research.

Consider two rules: funding the highest-ranked researcher every time, or holding a weighted lottery that gives that researcher the highest probability of selection. Weighted lotteries have already received dedicated study; Sorzano and Pueche-Granados, for example, discuss them in relation to decision objectives and the degree of funding concentration (Sorzano & Pueche-Granados, 2026, §2.2). <!--ref:sorzano2026--><!--anchor:section:2.2--> Here we ask how support helps already qualified researchers develop and sustain the capacity for further research. Assume:

- A cohort of $n\geq2$ qualified researchers competes for funding from one source over $L\geq2$ rounds. Each round has one award, and repeat awards are allowed. The ranking by past contributions remains fixed, with researcher $1$ ranked highest. The assessment of past contributions is assumed to be accurate.
- Researcher $i$ receives support $b_i$ from employment, other funders, and collaborators; this remains fixed over the comparison period. Let $N_i$ be the number of awards they receive from the funding source under consideration, so $\sum_iN_i=L$.
- For researcher $i$ with other support $b_i$, let $f_i(k;b_i)\in[0,1]$ denote the probability that, after receiving $k$ awards, the researcher both meets a specified research-capacity requirement and actually undertakes research during a subsequent observation period. The baseline $f_i(0;b_i)$ may be positive.
- The effects of support depend on the number of awards and $b_i$. The comparison does not separately model award timing or spillovers among team members. Let $C$ be the number of researchers who meet the stated conditions during the observation period. The quantity compared is $\mathbb E[C]$, with $C_R$ and $C_W$ denoting the counts under the two rules below.
- Rule $R$ funds the highest-ranked researcher in every round. Rule $W$ uses independent lotteries across rounds: researcher $i$ is selected with probability $p_i>0$, where $\sum_ip_i=1$ and $p_1>p_i$ for $i>1$. These probabilities remain fixed throughout the $L$ rounds.

Under rule $R$, the highest-ranked researcher receives all $L$ awards, giving

$$
\mathbb E[C_R]=f_1(L;b_1)+\sum_{i=2}^{n}f_i(0;b_i).
$$

Under rule $W$, each person's award count $N_i$ is binomial with parameters $L,p_i$. Taking the expectation of each person's probability of meeting the conditions and then summing gives

$$
\mathbb E[C_W]
=\sum_{i=1}^{n}\sum_{k=0}^{L}
\binom Lk p_i^k(1-p_i)^{L-k}f_i(k;b_i).
$$

Even an accurate ranking of past contributions cannot determine which rule better serves this funding objective. We must also know how different allocations help people develop capacity. Two examples produce opposite rankings of the funding rules.

First, suppose the additional effect of these awards, relative to each person's baseline, is described by a common function $g$:

$$
f_i(k;b_i)=f_i(0;b_i)+g(k),\qquad g(0)=0.
$$

Past contributions and baseline capacities may still differ; what is common is the increment attributable to this source of support. Suppose $g$ is nondecreasing, its marginal increments $g(k+1)-g(k)$ do not increase with $k$, and the resulting values of $f_i(k;b_i)$ remain in $[0,1]$. The average gain from the first $k$ awards is then at least as large as the average gain from all $L$ awards, so

$$
g(k)\geq\frac{k}{L}g(L),\qquad 0\leq k\leq L.
$$

For every realized allocation,

$$
\sum_{i=1}^{n}g(N_i)
\geq\sum_{i=1}^{n}\frac{N_i}{L}g(L)
=g(L).
$$

The right-hand side is the increase in the expected number meeting the conditions when all support goes to the highest-ranked researcher. Hence $\mathbb E[C_W]\geq\mathbb E[C_R]$. For example, if one full award is enough to supply the conditions needed for the target capacity, let $f_i(k;b_i)=\mathbf1\{k\geq1\}$. Then

$$
\mathbb E[C_R]=1,\qquad
\mathbb E[C_W]=\sum_{i=1}^{n}\bigl[1-(1-p_i)^L\bigr]>1.
$$

The strict inequality follows because $1-(1-p_i)^L>p_i$ when $0<p_i<1$ and $L>1$. Dispersing support enables more people to conduct research here because repeated awards quickly yield smaller increments. A lottery is one way to achieve that dispersion.

Conversely, suppose developing the relevant capacity requires all $L$ awards during the comparison period. With $f_i(k;b_i)=\mathbf1\{k=L\}$,

$$
\mathbb E[C_R]=1,\qquad
\mathbb E[C_W]=\sum_{i=1}^{n}p_i^L<1.
$$

Because $p_i^L<p_i$, spreading awards across researchers reduces the expected number who meet the capacity requirement and actually conduct research in this example. The comparison turns on how much additional funding raises the probability of developing capacity and whether that development requires crossing a funding threshold. Mongeon and colleagues' finding of diminishing marginal returns between funding and bibliometric output suggests a mechanism to examine. Assessing the development of human mathematical capacity also requires attention to sustained research time, training, and collaboration (Mongeon et al., 2016, “Results” and “Discussion”). <!--ref:mongeon2016--><!--anchor:section:Results; Discussion-->

Suppose successive cohorts have the same distributions of capacity development, and everyone who meets the target conditions remains active for $H$ cohort periods, where $H$ is a positive integer. Once $H$ cohorts have completed the funding stage, the expected number concurrently active is $H\mathbb E[C]$. Comparing the range of research directions that the community can cover would further require examining capacity development and exit within each direction. Other sources of support are already represented by $b_i$; a program dedicated to high-level breakthroughs can complement broader training supported elsewhere.

These comparisons show why, after acknowledging A's past achievements, an institution still needs to assess what additional support would enable A, B, and other qualified researchers to do in relation to the next round's objectives. Some work requires concentrated investment. Under other conditions, giving more qualified people opportunities may better support training and mathematical development.

### 6.2. Turning Recognition into Research Opportunities

The appropriate reform depends on where the obstacle lies. If substantial work on understanding cannot obtain formal publication or proportionate scholarly recognition, journals and other routes to recognition should be the first focus. If the work already receives appropriate recognition but its contributors still lack time and working conditions, funding, hiring, and performance assessment warrant scrutiny. B might be able to publish independently while funders and employers continue to treat the work as ancillary to the original discovery, leaving $R_I$ too low to sustain it.

Universities and funders can raise $R_I$ by recognizing B's understanding and reconstruction in hiring, assessment, and funding decisions. Providing suitable working conditions and opportunities for exchange can also reduce $K_I$. Once B can obtain these forms of support through the work itself, B is better placed to decide freely whether to collaborate with A.

If a class of work is already reliably and adequately supplied under lower rewards, institutions can consider reducing additional priority benefits and directing more opportunities toward understanding and exploration. Important work with high organizational costs or a need for sustained effort requires corresponding support. Institutions concerned with important discoveries can allocate resources according to how effectively the funding promotes those discoveries. Institutions seeking to support understanding and reconstruction should identify people suited to carrying out or organizing that work and provide them directly with the necessary time and conditions.

Researchers' freedom to choose questions also matters. If support is available only for explaining existing results, the range of human mathematical activity will remain narrow. Understanding machine-generated results, posing new problems, trying different representations, reorganizing theories, and organizing research should all be possible routes to support when they yield valuable contributions.

Basic public support can provide continuity, task-specific funding can organize particular activities, and rewards can recognize accomplished contributions. We favor combining these arrangements so that sustained exploration, work serving the community, and subsequent understanding receive support appropriate to their characteristics. Researchers should have opportunities to continue working without repeatedly having to win competitions tied to particular results.

### 6.3. Individual and Institutional Responsibilities During Transition

Institutions can reform at different times. Researchers can begin with truthful contribution disclosure, publishers can gradually adopt it, and universities and funders can use the resulting information to change evaluation practices. While institutional practices remain uneven, researchers should still be able to release work, list authors with accurately described roles, and report their achievements for evaluation.

In principle, researchers may accept legitimate opportunities awarded under current rules on the basis of truthful contribution information. They need not surrender those opportunities to repair institutional failures themselves. They must not conceal or fabricate contributions to obtain credit, however, and should not use their position as beneficiaries to obstruct necessary reforms. Universities and funders with evaluative authority are responsible for their own allocation decisions.

Whether a particular institution should change its rules depends on whether the change would better serve its academic and educational purposes. Institutions may support important discoveries, understanding and reconstruction, or infrastructure according to their respective legitimate missions. In addressing imbalances in research recognition and support, they should compare the consequences of reform with those of retaining existing rules and ask whether their evaluation practices obstruct their purposes.

Suppose a university needs to recruit people capable of sustained research, teaching, and organizing work that develops mathematical understanding. It has found that certain AI-assisted priority records reveal little about differences in applicants' abilities in these respects, so allocating positions mainly through those records no longer serves its mission. Yet external funding and rankings still reward such records, and recruiting people who hold them continues to bring resources to the university. The university may acknowledge the need for reform while retaining the old criteria for competitive advantage.

If many institutions make the same choice, external rules, university assessments, and researcher behavior may reinforce one another. Priority records bring resources, universities allocate opportunities accordingly, and researchers continue competing to obtain those records. A university that changes first may lose ground in rankings, funding competitions, or recruitment under the old system.

Even when early reform incurs such losses, universities must correct well-established defects in evaluation within their authority as part of their responsibilities for academic evaluation, education, and research. Regional and national bodies have broader responsibilities because they possess greater power over rules and resources. Universities can improve their own assessments while higher-level bodies change funding and ranking rules; reform can proceed at several levels together.

The costs of reform must be compared with those of continuing the old arrangements and must also be fairly distributed. If an institution continues to spend substantial sums inefficiently while imposing losses first on its least powerful members, the merit of its reform objectives cannot justify that distribution of burdens.

## 7. Conclusion: A Possible Future and Its Trade-offs

The future envisaged here would give researchers opportunities to continue their work on the strength of valuable contributions to discovery, verification, understanding, and further mathematical development. Differentiated authorship records would identify who did what; publication and peer review would recognize the mathematical value of the work; and universities and funders would determine practical rewards according to their legitimate purposes. We want these changes to support human understanding and autonomous inquiry and to give students and early-career researchers opportunities to enter this shared endeavor.

The proposal accepts outcomes that some readers may find uncomfortable. Someone who does not understand an entire proof may be accurately listed as an author and receive funding, while someone who spent longer and worked out the proof themselves would not automatically deserve more credit on those grounds alone. Reasonable initial screening will still miss excellent candidates. External ranking and funding rules may continue to reward institutions using older practices, putting early reformers at a competitive disadvantage.

Building and maintaining new publication and review channels requires sustained expert work. Because evaluation still depends on professional communities, existing reputations and relationships may carry over, reproducing exclusion and opportunities for rent-seeking. New indicators of “understanding” may encourage applicants to repackage their work to fit the indicators. How to address these problems remains an open institutional question.

For students, the proposed arrangement aims to expand opportunities. When another person or an AI system solves a problem first, evaluation should still recognize the abilities students have developed and the value of subsequent explanation, reconstruction, and theoretical connections. Hollom, mentioned at the outset, later updated his account in the comments: writing expository material had taught him considerable mathematics, he had enjoyed it, and he was willing to continue (Hollom, 2026, author's October 10 update). <!--ref:hollom2026threeyears--><!--anchor:section:Comments, Lawrence Hollom, October 10--> A student's understanding of established mathematics can provide evidence of educational achievement; explanations, proof reconstructions, and theoretical connections supplied to the community should receive recognition for their scholarly value.

Determining whether a student has met graduation requirements and comparing applicants' research abilities and potential in hiring can draw on different evidence. Journals that accept work centered on understanding and exposition can provide scholarly recognition. That recognition will improve young people's prospects for entering and sustaining professional mathematical careers only when universities and funders use it in hiring, assessment, and resource allocation. We want students to be able to seek opportunities by developing real abilities and contributing valuable understanding and exploration, without staking everything on obtaining a new result first.

Some losses cannot be repaired by credit reform. Once a solution has been made public, the experience of exploring without knowing it cannot be fully recovered. Some people may no longer enjoy practicing mathematics under these changed conditions, even if their pay, support, and professional standing remain unchanged. Broadening what evaluation recognizes cannot guarantee everyone a mathematical job. We nevertheless hope that people will retain opportunities to try different forms of mathematical work, choose their own problems, methods, and collaborators, and help decide which directions are worth pursuing in mathematics.

## Acknowledgments

In developing this research and writing the paper, I used Academic Research Skills (ARS) and its Codex adaptation, [ARS-Codex](https://github.com/Imbad0202/academic-research-skills-codex), to organize AI-assisted literature searches, source verification, conceptual clarification, argument analysis, drafting, and revision. An earlier combined manuscript also underwent internal review using these workflows (Wu, 2026). <!--ref:wu2026ars--><!--anchor:quote:Academic%20Research%20Skills%20for%20Claude%20Code--> I thank the developers and maintainers for these tools and methodological resources. The positions taken in the paper and the final editorial decisions are my own, and I take responsibility for the views expressed and for any errors.

## References

- Bol, T., de Vaan, M., & van de Rijt, A. (2018). The Matthew effect in science funding. *Proceedings of the National Academy of Sciences, 115*(19), 4887–4890. [DOI and article](https://www.pnas.org/doi/10.1073/pnas.1719557115). <!--bib:bol2018-->
- Buzzard, K. (2026a, July 20). Human mathematicians are being outcounterexampled. *Xena*. [Article](https://xenaproject.wordpress.com/2026/07/20/human-mathematicians-are-being-outcounterexampled/). <!--bib:buzzard2026counterexamples-->
- Buzzard, K. (2026b, October 1). To grieve, or not to grieve? *Xena*. [Article](https://xenaproject.wordpress.com/2026/10/01/to-grieve-or-not-to-grieve/). <!--bib:buzzard2026grieve-->
- Diekmann, A. (1985). Volunteer's dilemma. *Journal of Conflict Resolution, 29*(4), 605–610. [Publisher's page and DOI](https://journals.sagepub.com/doi/10.1177/0022002785029004003). <!--bib:diekmann1985-->
- Etingof, P. (2026). *Use of AI in mathematical research: A guide for young mathematicians*. May manuscript, updated September 14. Parts specifically identified in the manuscript were written by Andrew Sutherland. [Author's manuscript](https://math.mit.edu/~etingof/aiuse.pdf). <!--bib:etingof2026-->
- Gallus, J. (2017). Fostering public good contributions with symbolic awards: A large-scale natural field experiment at Wikipedia. *Management Science, 63*(12), 3999–4015. Published online in 2016. [DOI](https://doi.org/10.1287/mnsc.2016.2540); [publisher's full text](https://pubsonline.informs.org/doi/epdf/10.1287/mnsc.2016.2540). <!--bib:gallus2017-->
- Gowers, T. (2026, September 17). Why I didn't sign the Fields medallists' letter. *What's New*. Guest post. [Article](https://terrytao.wordpress.com/2026/09/17/why-i-didnt-sign-the-fields-medallists-letter/). <!--bib:gowers2026selection-->
- Habgood-Coote, J. (2024). What's the point of authors? *The British Journal for the Philosophy of Science, 75*(2), 487–517. [DOI](https://doi.org/10.1086/715539); [accepted manuscript in institutional repository](https://eprints.whiterose.ac.uk/175704/1/whats%20the%20point%20of%20authors%3F%20FINAL.pdf). Author listing follows the repository record; the article also lists multiple contributors and identifies writing, spokesperson, and guarantor roles. <!--bib:habgood2024authorship-->
- Hairer, M. (2026, August 7). Writing mathematics in the age of AI. *Proofs and Prompts*. [Article](https://proofsandprompts.com/2026/08/07/writing-mathematics-in-the-age-of-ai/). <!--bib:hairer2026-->
- Harlev, A. (2026, September 25). Dear conferences, journals, and hiring committees: don't wait for everyone else. *Proofs and Prompts*. [Article](https://proofsandprompts.com/2026/09/25/dear-conferences-journals-and-hiring-committees-dont-wait-for-everyone-else/). <!--bib:harlev2026evaluation-->
- Hill, R., & Stein, C. (2025). Scooped! Estimating rewards for priority in science. *Journal of Political Economy, 133*(3), 793–845. [DOI](https://doi.org/10.1086/733398); [published version hosted by an author](https://carolynstein.github.io/files/papers/scooped.pdf). <!--bib:hillstein2025-->
- Holcombe, A. O. (2019). Contributorship, not authorship: Use CRediT to indicate who did what. *Publications, 7*(3), 48. [Article and DOI](https://doi.org/10.3390/publications7030048). <!--bib:holcombe2019-->
- Hollom, L. (2026, October 10). What will you achieve in the next three years? *Proofs and Prompts*. Includes the author's same-day update in the comments. [Article and comments](https://proofsandprompts.com/2026/10/10/what-will-you-achieve-in-the-next-three-years/). <!--bib:hollom2026threeyears-->
- Idrissi, N. (2026, September 13). YAPOAI (Yet Another Post on AI): AI, understanding, and mathematical work. [Article](https://idrissi.eu/post/yapoai/). <!--bib:idrissi2026-->
- Lean. (n.d.). *Mathlib*. [Official overview](https://lean-lang.org/use-cases/mathlib/). Accessed October 10, 2026. <!--bib:leanmathliboverview-->
- Mathematical Discourse. (n.d.). *About* and *Submissions FAQ*. [About](https://www.mathematicaldiscourse.org/about); [submissions FAQ](https://www.mathematicaldiscourse.org/submissions-faq). Accessed October 12, 2026. <!--bib:mathematicaldiscourse-->
- McKelvey, R. D., & Palfrey, T. R. (1995). Quantal response equilibria for normal form games. *Games and Economic Behavior, 10*(1), 6–38. [DOI](https://doi.org/10.1006/game.1995.1023); [institutional record and abstract](https://authors.library.caltech.edu/records/4fh4n-4c340); [published text consulted](https://econweb.ucsd.edu/~jandreoni/Econ264/papers/McKelvey%20Palfrey%20GEB%201995.pdf). <!--bib:mckelveypalfrey1995-->
- Merton, R. K. (1957). Priorities in scientific discovery: A chapter in the sociology of science. *American Sociological Review, 22*(6), 635–659. [DOI](https://doi.org/10.2307/2089193); [copy of published article](https://joelvelasco.net/teaching/3330/Merton%20Priorities%20in%20Science%201957.pdf). <!--bib:merton1957-->
- Mongeon, P., Brodeur, C., Beaudry, C., & Larivière, V. (2016). Concentration of research funding leads to decreasing marginal returns. *Research Evaluation, 25*(4), 396–404. [DOI](https://doi.org/10.1093/reseval/rvw007); [open author manuscript](https://arxiv.org/pdf/1602.07396). <!--bib:mongeon2016-->
- Nigam, N. (2026, September 25). Comment on “Dear conferences, journals, and hiring committees: don't wait for everyone else.” *Proofs and Prompts*. [Article and comments](https://proofsandprompts.com/2026/09/25/dear-conferences-journals-and-hiring-committees-dont-wait-for-everyone-else/). <!--bib:nigam2026screening-->
- NISO. (n.d.). *How to implement CRediT*. [Implementation guidance](https://credit.niso.org/implementing-credit/). <!--bib:nisocreditimplementing-->
- Pongnakintr, S. (2026, October 6). Opinions against the PhD, from an incoming PhD applicant. *Proofs and Prompts*. Includes the author's October 7 reply in the comments. [Article and comments](https://proofsandprompts.com/2026/10/06/opinions-against-the-phd-from-an-incoming-phd-applicant/). <!--bib:pongnakintr2026phd-->
- Proofs and Prompts moderators (Eds.). (2026, October 8). 100+ reactions to 100+ solutions. *Proofs and Prompts*. [Article](https://proofsandprompts.com/2026/10/08/100-reactions-to-100-solutions/). Accessed October 9, 2026. <!--bib:proofsprompts2026reactions-->
- Rennie, D., Yank, V., & Emanuel, L. (1997). When authorship fails: A proposal to make contributors accountable. *JAMA, 278*(7), 579–585. [DOI](https://doi.org/10.1001/jama.1997.03550070071041); [publisher's abstract](https://jamanetwork.com/journals/jama/article-abstract/417997). <!--bib:rennie1997-->
- Ringelberg, T. (2026). The value of credit in science. *European Journal for Philosophy of Science, 16*, Article 24. [Article and DOI](https://doi.org/10.1007/s13194-026-00731-2). <!--bib:ringelberg2026-->
- Société Mathématique de France. (2024). *Séminaire Bourbaki, volume 2023/2024, exposés 1211–1226*. *Astérisque, 454*. [DOI](https://doi.org/10.24033/ast.1227); [publication record and contents](https://smf.emath.fr/publications/seminaire-bourbaki-volume-20232024-exposes-1211-1226). Publisher's description and table of contents consulted. <!--bib:smf2024bourbaki-->
- Sorzano, C. O. S., & Pueche-Granados, B. (2026). *Research funding as a decision problem under heavy-tailed uncertainty* (arXiv:2604.22793v1). [DOI](https://doi.org/10.48550/arXiv.2604.22793); [full text](https://arxiv.org/html/2604.22793v1). <!--bib:sorzano2026-->
- Strevens, M. (2003). The role of the priority rule in science. *The Journal of Philosophy, 100*(2), 55–79. [DOI](https://doi.org/10.5840/jphil2003100224); [author's bibliography and abstract](https://strevens.org/research/scistruc/prioritas.shtml); [author's manuscript](https://strevens.org/research/scistruc/Prioritas.pdf). <!--bib:strevens2003-->
- Strevens, M. (2006). The role of the Matthew effect in science. *Studies in History and Philosophy of Science, 37*, 159–170. [Author's bibliography and abstract](https://strevens.org/research/scistruc/matthew.shtml); [author's manuscript consulted](https://strevens.org/research/scistruc/Matthew.pdf). Section references follow the author's manuscript. <!--bib:strevens2006matthew-->
- Tao, T. (2026). *Mathematics in the age of AI* (arXiv:2608.16753v1). [DOI](https://doi.org/10.48550/arXiv.2608.16753); [full text, version 1](https://arxiv.org/html/2608.16753v1). <!--bib:tao2026mathematicsai-->
- Thurston, W. P. (1994). On proof and progress in mathematics. *Bulletin of the American Mathematical Society (N.S.), 30*(2), 161–177. [DOI](https://doi.org/10.1090/S0273-0979-1994-00502-6); [arXiv record](https://arxiv.org/abs/math/9404236); [full text](https://arxiv.org/html/math/9404236). <!--bib:thurston1994-->
- von Neumann, J. (1947). The mathematician. In R. B. Heywood (Ed.), *The works of the mind* (pp. 180–196). University of Chicago Press. [Extract](https://math.bme.hu/~petz/vnmathematician.html); [retypeset full text consulted](https://hsnamkoong.github.io/assets/pdf/TheMathematician.pdf). Page references in the text refer to the retypeset version, not the original edition. <!--bib:vonneumann1947mathematician-->
- Wu, C.-I. (2026). *Academic Research Skills for Claude Code* (Version 3.23.0) [Software]. [Version citation metadata](https://github.com/Imbad0202/academic-research-skills/blob/v3.23.0/CITATION.cff); [DOI](https://doi.org/10.5281/zenodo.20696614). This research used the Codex adaptation, ARS-Codex 3.23.0. <!--bib:wu2026ars-->
