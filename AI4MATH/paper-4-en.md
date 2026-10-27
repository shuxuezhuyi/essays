# Building Trustworthy Infrastructure for Math 2.0

**Abstract:** Artificial intelligence (AI) is changing how mathematical results are produced, while formal verification and open libraries make mathematical results easier to accumulate and reuse. Using Lean, Mathlib, and downstream projects with differing aims as examples, this paper examines how trustworthy infrastructure for Math 2.0 can support verification, the organization of mathematical knowledge, and further research. Mechanical proof checking and careful review of what important statements mean provide complementary grounds for reasonable trust; organizing and maintaining open mathematical libraries supports the reuse of those results in further research. When participants have opportunities for sustained inquiry, reviewing results, comparing concepts, and reconstructing theories can together provide a full-fledged route to developing mathematical understanding and research ability. Because humans and machines have different resources and capabilities, further research includes both identifying effective frameworks for machine problem solving and developing mathematical theories that people can understand and use. Accumulating open resources and developing human capacity are distinct public objectives that can support one another. Public funding and support from universities, firms, philanthropic organizations, and the mathematical community can provide participants with sustained research time, training opportunities, and support for collaboration.

**Keywords:** Math 2.0; Lean; Mathlib; formal mathematics; mathematical understanding; public support

<!--
English draft prepared on October 26, 2026, from the Chinese manuscript at Git revision 23bddc9. The primary agent wrote this version, using the English terminology of the sources and papers 1–3. The Chinese manuscript remains the canonical text. Writing and correspondence checks are recorded in ../notes/第四篇论文英文稿写作与中英对应检查.md.
The Chinese manuscript's first REVIEW and REVISION records remain tied to the versions reviewed; they do not constitute a review of this English draft. Argument checks below retain responses to objections outside the visible prose. This version does not revise the separate introductory essay.
-->

Solving a mathematical problem leaves much to investigate. Mathematicians compare proofs, seek better concepts, ask which assumptions do the work, and explore how a new result fits into existing theory. Artificial intelligence (AI) changes both the material available for these activities and the tools used to pursue them. Tao's vision of “Math 2.0” includes systematically exploring variants of statements, identifying patterns, explaining results, and developing theories. Ju and Dong's survey examines how repeated exploration and formal verification can enable AI to accumulate experience and improve its mathematical problem-solving abilities (Tao, 2026; Ju & Dong, 2026, §§3.3, 4). <!--ref:tao2026math2--><!--ref:judong2026-->

As the range of exploration grows, so does the need to preserve, check, and organize its results. A result obtained by one system can become a starting point for other people and AI systems if it is stated accurately, checked, and connected to existing mathematics. Open infrastructure for formal mathematics enables different participants to accumulate and use such results. Marwaha's proposal for a world mathematical commons connects formalization with the organization of mathematical knowledge, the development of unifying theories, and opportunities to participate in mathematics. In “How to formalize all of mathematics,” Avigad and colleagues likewise emphasize the importance of collaborative library building for further exploration, conceptual refinement, and mathematical development (Marwaha, 2026; Avigad et al., 2026). <!--ref:marwaha2026--><!--ref:avigadetal2026-->

This paper uses Lean, Mathlib, and downstream formal mathematics projects to examine the relationships among the accumulation of trustworthy results, human inquiry, and sustained support. Contributors organize results into reusable formal libraries; through review, conceptual comparison, and theoretical reconstruction, they can also develop understanding and research ability. We need to distinguish what a library contains from what people understand before examining how the two can support one another. Training and human inquiry therefore belong among the aims of this undertaking. The paper considers the support these activities require and the reasons for sustained social investment.

The indented “Optional example” sections provide Lean code and mathematical explanations. Readers can follow the main argument without reading them.

## 1. Organizing Mathematical Results into Reusable Open Libraries

### 1.1. Lean, Mathlib, and downstream projects

Open infrastructure for formal mathematics can be developed in layers. Lean supplies a foundation for formal expression and proof checking. Mathlib builds on it with general concepts, theorems, and tools organized by the mathematical community. Downstream projects develop specialized theories or collect a broader range of formalized results according to their research aims, maintenance resources, and review requirements. This arrangement combines a coordinated mathematical foundation with flexibility for projects serving different research needs.

Formalization in Lean expresses mathematical objects, operations, and their properties through explicit definitions and propositions, allowing proofs about them to be checked mechanically. Even the familiar natural numbers are represented by a type introduced through basic constructors; addition, multiplication, and their properties are developed afterward (Lean Developers, n.d.-a). <!--ref:leannat-->

> **Optional example 1: How Lean defines natural numbers**
>
> Lean 4's source code defines the natural number type `Nat` as follows, with documentation comments and surrounding configuration omitted:
>
> ```lean4
> inductive Nat where
>   | zero : Nat
>   | succ (n : Nat) : Nat
> ```
>
> The code specifies two ways to construct a natural number: `zero` denotes zero, and if `n` is a natural number, `succ n` is its successor. Thus `Nat.succ Nat.zero` corresponds to the familiar $1$, and `Nat.succ (Nat.succ Nat.zero)` to $2$. Operations such as addition and multiplication require further definitions. For example, the two recursive branches of `Nat.add` in the same source file are:
>
> ```lean4
>   | a, Nat.zero   => a
>   | a, Nat.succ b => Nat.succ (Nat.add a b)
> ```
>
> They specify $a+0=a$ and $a+(b+1)=(a+b)+1$, from which properties of addition can be proved. The code defines Lean's natural number type and recursive addition; at runtime, Lean uses efficient integer representations and implementations (Lean Developers, n.d.-a). <!--ref:leannat-->
>
> Even this simple example points to a distinction: the precision of Lean code does not mean that formal expressions correspond exactly to the mathematical concepts and claims they represent. The relationship between mathematics expressed in natural language and formal mathematics expressed in Lean is somewhat like that between Chinese and English. Translation can preserve meaning closely even though exact correspondences are rare.

Building on Lean's formal language and proof-checking facilities, Mathlib organizes definitions, theorems, abstract structures, and automation so that later projects can use what the community has already developed. Researchers working on a particular field or problem can build specialized libraries using Mathlib's definitions and results.

Mathematics added for one investigation can then become a tool for another. “The Lean Mathematical Library” reports that the formalization of the cap set problem added substantial linear algebra and finite combinatorics to the library; the later formalization of the sensitivity conjecture reused some of that linear algebra. Although the projects addressed different problems, Mathlib connected them through a common body of definitions, theorems, and structures (The mathlib Community, 2020, §7.2). <!--ref:mathlib2020-->

Reuse across projects also depends on how concepts are organized within the library. Different projects may study the same structure through different representations. If Mathlib already expresses the relationships between those representations, researchers can move between representations and combine methods as needed. Its emphasis on abstraction, generality, and composability helps results developed in particular settings become useful in a wider range of mathematical work (The mathlib Community, 2020, §§1–3). <!--ref:mathlib2020-->

The correspondence between linear maps and matrices is a familiar example. Mathlib provides conversions between the two representations and proves that these conversions are compatible with applying linear maps and performing matrix operations. Researchers can work with abstract maps or perform matrix calculations as a problem requires, using the established relationships to connect the two approaches (Mathlib Contributors, n.d.-b). <!--ref:mathlibmatrix-->

> **Optional example 2: Linear maps and matrices**
>
> Consider two finite-dimensional vector spaces over a field `R`, with chosen bases `v₁` and `v₂`. Mathlib provides both `LinearMap.toMatrix`, which represents a linear map as a matrix, and `Matrix.toLin`, which converts a matrix back to a map. The following theorem statement, with its proof omitted, says that converting a map to a matrix and back recovers the original map. The notation `M₁ →ₗ[R] M₂` denotes an `R`-linear map from `M₁` to `M₂`:
>
> ```lean4
> theorem Matrix.toLin_toMatrix (f : M₁ →ₗ[R] M₂) :
>     Matrix.toLin v₁ v₂ (LinearMap.toMatrix v₁ v₂ f) = f
> ```
>
> The same file proves that multiplying the matrix by a vector's coordinates gives the same coordinate vector as applying the linear map first and then taking coordinates. Here again only the statement is reproduced. The expression `v₁.repr x` gives the coordinates of `x` in the basis `v₁`, and `*ᵥ` denotes matrix–vector multiplication:
>
> ```lean4
> theorem LinearMap.toMatrix_mulVec_repr (f : M₁ →ₗ[R] M₂) (x : M₁) :
>     LinearMap.toMatrix v₁ v₂ f *ᵥ v₁.repr x = v₂.repr (f x)
> ```
>
> These equations express exact relationships between representations. The source states the results more generally for modules with finite bases over commutative semirings; finite-dimensional vector spaces are a special case (Mathlib Contributors, n.d.-b). <!--ref:mathlibmatrix-->

Because reuse depends on coordination among definitions, representations, and theorems, maintaining those relationships is an important part of library building. New research may expose an awkward definition, require a more general lemma, or suggest a clearer organization of the theory. Contributors must weigh existing uses against the needs of further research, revise the relevant material, and help others continue their work. Baanen and colleagues document such activities in Mathlib maintenance, including the role of review in sharing design expertise and helping newcomers contribute (Baanen et al., 2025, §§3, 6–7). <!--ref:baanen2025-->

Downstream projects can develop different research agendas and ways of working on top of Mathlib. Tau Ceti aims to build coherent, reusable mathematical libraries: humans approve mathematical roadmaps, while AI writes and maintains formal code and reviews submissions against publicly stated standards set by humans. Lean Pool accepts completed, relatively self-contained formalization projects written by either humans or AI. Submissions undergo automated checks and large language model review, and accepted content is maintained. In its current configuration, Lean Pool also depends on Tau Ceti and can use its modules directly (Tau Ceti Project, n.d.; Ilin & Asher, n.d.). <!--ref:tauceti--><!--ref:leanpool-->

These arrangements let projects adapt to different fields, kinds of results, and maintenance resources while complementing Mathlib's coordinated development of general foundations. Mathlib contributors can also adapt and reorganize downstream results suitable for broad reuse, then submit them for inclusion in Mathlib. The development of general foundations and specialized research can thus support one another (Tau Ceti Project, n.d.). <!--ref:tauceti-->

### 1.2. Making results independent of the system that produced them

After an AI system obtains a lemma, other researchers need to establish what it says, why it should be trusted, and how it might be used. If it remains in a conversation or an internal representation, people and other AI systems may have to recover its assumptions, organize its proof, and determine how it relates to their own mathematics. Publicly preserving an accurate formal statement, a checkable proof, and explicit dependencies lets them work from the same material. Linking that material to an organized mathematical library also allows later researchers to draw on what has already been established.

A mathematical result can thereby become independent of the particular AI system that produced it. With the required versions of Lean, Mathlib, and other dependencies preserved alongside the code, later users can use or recheck the result without relying on further responses from the original system. Different participants can inspect the same material, improve its formulation, apply it to their own problems, and revise it when problems emerge.

The organization of these resources also shapes mathematical thought. A choice of definition makes some relationships easier to express and some consequences easier to use. Extracting a more general principle from a collection of proofs may change how later researchers understand the problem. Avigad and colleagues accordingly emphasize leaving useful foundations for further research and taking collaborative design, reuse, and maintenance seriously. On this view, the success of library building should be assessed partly by the mathematical work it enables others to undertake (Avigad et al., 2026, “The concerns,” “The positives,” and “Lessons so far”). <!--ref:avigadetal2026--><!--anchor:section:The concerns; The positives; Lessons so far-->

Checkable code and mathematical explanations for human readers should complement one another. Explanations can also record unresolved questions and the course of an investigation.

As later research comes to depend on these results, we need to understand what grounds for trust the existing checks provide and how those grounds can be maintained.

<!--
Argument check 01: This section builds on the mathlib community's and Avigad et al.'s accounts of collaborative libraries and reuse; it makes no novelty claim for the value of collaboration. The seven authors' criticism of expanding low-quality projects concerns research costs, collaboration, and incentives, not just passing a proof checker. Preserving material, recommending reliance on it, and supporting its mode of production require separate judgments, as discussed next. The opportunities created by open material do not by themselves justify funding large-scale production of poor-quality projects. Sources and the author's response are in ../../../inquiries/math-2-0/notes/literature/怎样形式化全部数学：共同工程的目标与建设方式.md.
-->

## 2. Trustworthiness Requires Continuing Work

### 2.1. Checking proofs and understanding statements

Lean's mechanical checking of formal proofs gives researchers strong grounds for trusting and using mathematical results. They can delegate much of the verification of inferences to a formal system and concentrate on mathematical content and further research. The foundations of this trust still require maintenance: the kernel and related validation mechanisms require continuing research, testing, and independent checking; defects need to be repaired; and research on the underlying mathematical foundations must continue (Lean Developers, n.d.-b). <!--ref:leanvalidation-->

Here, **trustworthiness** concerns the degree of confidence we place in a result and its verification. That confidence changes as knowledge grows, as ways to circumvent checks improve, and as defenses against such attempts develop. If a generator becomes better at exploiting software flaws, concealed assumptions, or misleading representations, existing checks may cease to suffice. Repairing flaws, adding independent checks, and improving review of the mathematical content can strengthen the grounds for trust. Lean's official reference distinguishes the validation needed to detect inadvertent errors from that needed to guard against deliberate deception. Whether a formal proof is valid under given rules has a definite criterion; confidence in actual software, checking procedures, and mathematical formulations admits of degrees and requires continuing maintenance (Lean Developers, n.d.-b). <!--ref:leanvalidation-->

Formal checking concerns the proposition actually expressed in the code. When a researcher claims to have proved a mathematical result, someone must still determine whether the definitions, quantifiers, and assumptions express the claimed content. A formal statement may become easier to prove because it omits a class of objects, or because an additional assumption already contains what was to be established. The question in such cases is what has actually been proved. Both Lean's official reference and the community's verification guide distinguish this question from checking the formal proof (Lean Developers, n.d.-b; Lean Community, n.d.-a). <!--ref:leanvalidation--><!--ref:didyouproveit-->

> **Optional example 3: The formal statement of Fermat's Last Theorem**
>
> The following Mathlib definitions specify, in sequence, a statement over a semiring, its fixed-exponent version over the natural numbers, and the full statement of Fermat's Last Theorem:
>
> ```lean4
> def FermatLastTheoremWith (R : Type*) [Semiring R] (n : ℕ) : Prop :=
>   ∀ a b c : R, a ≠ 0 → b ≠ 0 → c ≠ 0 → a ^ n + b ^ n ≠ c ^ n
>
> def FermatLastTheoremFor (n : ℕ) : Prop := FermatLastTheoremWith ℕ n
>
> def FermatLastTheorem : Prop := ∀ n ≥ 3, FermatLastTheoremFor n
> ```
>
> In the first definition, `R` specifies the type of objects under discussion. The requirement `[Semiring R]` supplies the structure needed for addition, multiplication, and powers. The symbol `∀` is the universal quantifier, and the arrows `→` connect the nonzero assumptions to the conclusion. The second definition specializes `R` to the natural numbers `ℕ`; the third requires the proposition for every $n\geq 3$. Here, `def` introduces a named definition, while `Prop` denotes the sort of propositions. These lines define the statements; they do not prove them.
>
> These are precisely the details a human reviewer needs to understand. Replacing the natural numbers with the real numbers makes the corresponding statement false even for $n=3$; omitting the nonzero conditions permits trivial solutions. Understanding the definitions establishes which conclusion the formal proof must reach and whether it answers the question of interest (Mathlib Contributors, n.d.-a). <!--ref:mathlibflt-->

A revision to the definition of amicable numbers in Formal Conjectures illustrates how understanding mathematical meaning affects formal expression. This project, built on Mathlib, initially allowed a number to be paired with itself. Review led to the addition of a distinctness condition, bringing the definition into line with the problem under study. Formal checking can handle a specified relation precisely, while researchers must still determine whether that relation describes the intended objects (Formal Conjectures Contributors, 2026). <!--ref:amicable2026-->

> **Optional example 4: Defining amicable numbers**
>
> Formal Conjectures initially defined amicable numbers using two equations involving sums of divisors. The final line, requiring the numbers to be distinct, was added during review:
>
> ```lean4
> structure IsAmicable (a b : ℕ) : Prop where
>   left : σ 1 a = a + b
>   right : σ 1 b = a + b
>   ne : a ≠ b
> ```
>
> For a positive integer $a$, `σ 1 a` is the sum of all its positive divisors, including $a$ itself. The three fields list the conditions for the relation. Without `ne`, a perfect number could form a pair with itself: the positive divisors of $6$ sum to $1+2+3+6=12$, so $(6,6)$ satisfies the original two equations. Allowing such pairs changes the question if one is asking whether there are infinitely many amicable pairs whose two members are distinct. The revision incorporated the required distinctness condition into the project's definition, and subsequent statements were adjusted accordingly (Formal Conjectures Contributors, 2026). <!--ref:amicable2026-->

Human review should establish the actual meaning of important mathematical statements, including the concepts, constructions, assumptions, and relationships on which they depend. Reviewers can rely on checked background mathematics and leave verification of the proof to the formal system. Whether an auxiliary definition, local name, or abbreviation needs further examination depends on its role in the statement under review. The aim is to establish what a result is about, under what conditions it holds, and how it answers the question at hand. Not every auxiliary proposition outside the scope of human review needs its own natural-language explanation.

Natural-language accounts, examples, counterexamples, and diagrams can help reviewers acquire this understanding. Formal code itself expresses mathematics. When it introduces a concept that has no prior natural-language formulation, the reviewer needs to understand the objects it defines, the cases it covers, and its relationship to the current investigation. A natural-language explanation can then help others approach the same mathematics.

### 2.2. Understanding mathematical content and assessing its research value

Understanding a definition is different from judging whether it is natural, important, or explanatory. In interviews with thirteen research mathematicians, Coumans and Consoli show that definitions serve problem solving, conceptual organization, and theory development as well as their logical, stipulative function. Their qualities must be assessed in relation to the purposes they serve (Coumans & Consoli, 2023, §4). <!--ref:coumansconsoli2023-->

This distinction helps delimit review. A new structure can be clearly defined and its associated results thoroughly checked while it remains unclear whether it will develop into an important theory. Understanding its objects, conditions, and relationships with other concepts already constitutes mathematical understanding. Requiring a reviewer also to establish why the structure is profound or worth generalizing would make an assessment of research value part of the judgment of trustworthiness. Yet a concept's value may emerge only as new questions and connections are discovered.

Maintainers of a library serving multiple research projects face additional questions when deciding which contributions to accept. Reviewers may need to determine whether the definitions fit those already in the library, whether a result has an appropriate level of generality, and how its proof should be organized for future maintenance and use. Mathlib's contribution guidelines explicitly set out requirements of this kind (Lean Community, n.d.-b). <!--ref:mathlibcontributing--> Establishing reliable grounds for a statement, deciding how to incorporate it into a library, and exploring its theoretical value are therefore related activities with distinct aims.

AI-generated formal material can be released before all these activities are complete, allowing people and AI systems able to work with it to check, organize, and use it further. Preserving code, dependencies, and information connecting the formalization to the original mathematical problem leaves material for later examination and research. Library maintainers, in deciding what to accept and what to recommend that users rely on, should take account of the checks performed and the state of maintenance. The opportunities afforded by early release can be explained separately from the degree of trust a particular result warrants. The argument for reliable use and selective digestion is developed elsewhere (Yang, 2026b). <!--ref:paper2-->

Researchers can reasonably rely on a result that has passed review while still subjecting it to independent checks and later revision. Someone's ability to explain the mathematics accurately is evidence of their understanding; confidence in the review they previously performed also draws on work records, professional interaction, and rechecking where needed. Users may examine the material again according to their own needs. Trustworthy infrastructure allows people to proceed on the evidence available and revise their judgments as evidence, understanding, or requirements change.

Assessing whether a result deserves trust also gives reviewers opportunities to learn the mathematics involved. Comparing concepts, examining examples, and questioning assumptions can suggest further problems. The resulting inquiry provides a path for developing research ability.

<!--
Argument check 02: The scope of human review follows the author's seventh-round correction. It does not restore the requirement to review every definition or reconstruct every proof. An oral defense provides evidence of current understanding, not proof that a past procedure was conscientiously followed; conscientious review does not exclude oversight. These distinctions are not developed into administrative rules. Coumans and Consoli study mathematical definitions in practice; applying their distinctions to AI-assisted formalization review is this paper's use of their work, not a conclusion attributed to their study.
-->

## 3. Developing Understanding and Research Ability Through Formal Mathematics

### 3.1. How review and curation can become mathematical inquiry

A reviewer comparing two definitions may discover that they apply to different classes of objects. Asking why a proof requires a particular assumption may suggest a more general result. Such questions can help complete the review and provide a starting point for further inquiry.

Consider two young mathematicians who both review AI-generated results carefully. One must process many results each day, moving on as soon as the definitions, statements, and limits of applicability are clear. The other can follow an area over time, compare groups of results, and discuss unexpected discoveries with AI and colleagues. When a question becomes interesting, this researcher has time to pursue it. Both experiences can provide training and inspiration, but the second gives the researcher room to turn an insight into sustained inquiry: learning to recognize problems, choose approaches, judge when new concepts are needed, and revise ideas through attempts to develop them.

When understanding, questioning, choosing approaches, and testing ideas can develop in this way, mathematical activity that begins with review can provide a full-fledged route to developing mathematical creativity, a sense of which problems are worth pursuing, and research judgment.

Researchers can start from a well-defined task and change their questions and interests as they learn. Schimank's analysis of research agendas connects researchers' choices with their disciplinary communities, existing knowledge, abilities, and opportunities (Schimank, 2025). <!--ref:schimank2025--> A reviewer can enter other fields by investigating the mathematical tools used in the current task. If review is only part of their mathematical work, they can also explore other questions independently. To assess this autonomy, we need to consider the researcher's actual opportunities to pursue questions, not simply who assigned the initial task.

Mathlib review can itself lead participants to compare concepts and develop mathematical tools. An AI-assisted project to formalize piecewise linear interpolation originally aimed to support numerical methods for ordinary differential equations. As reviewers discussed other uses, they identified a need for more general results and developed independently useful lemmas. The original interpolation submission was not included in Mathlib, but the general lemmas extracted during review were accepted and later used in other projects. Reexamining the assumptions and potential uses extended part of the work beyond its original project (Mathlib Contributors, 2026). <!--ref:mathlibinterpolation2026-->

> **Optional example 5: Lemmas from an interpolation problem**
>
> One question raised during review was why the interpolation grid had to be equally spaced. Nonuniform grids can also arise in continuous functional calculus and in numerical methods. Further analysis led reviewer Eric Wieser to extract a general topological result that does not require equal spacing. MathlibAnnex, a project built on Mathlib, later used it to concatenate infinitely many paths. Reconsidering assumptions and uses produced a result that another project could invoke directly (Mathlib Contributors, 2026). <!--ref:mathlibinterpolation2026-->
>
> The extracted result concerns local finiteness of families of intervals. Here is its half-open interval version, with the proof omitted. The surrounding source declares `α` to be a linear order with finite bounded intervals and `X` to be a linear order with neither a greatest nor a least element, equipped with the order topology:
>
> ```lean4
> theorem locallyFinite_Ico_of_tendsto {l u : α → X}
>     (hl : Tendsto l atTop atTop) (hu : Tendsto u atBot atBot) :
>     LocallyFinite (fun n => Set.Ico (l n) (u n))
> ```
>
> For integer indices and real endpoints, the statement says that if $l_n\to+\infty$ as $n\to+\infty$ and $u_n\to-\infty$ as $n\to-\infty$, then every real number has a neighborhood meeting only finitely many members of the family $[l_n,u_n)$. Here `Set.Ico` denotes a half-open interval and `LocallyFinite` expresses this local finiteness. No equal spacing of endpoints is required. The same group of theorems includes a version for closed intervals.
>
> MathlibAnnex uses the closed-interval version to prove continuity after concatenating infinitely many paths. The proof of one local assertion is reproduced to show how another project calls the Mathlib result:
>
> ```lean4
>   have hlocal : LocallyFinite
>       (fun n : ℤ => Set.Icc (n : ℝ) (n + 1 : ℝ)) := by
>     apply locallyFinite_Icc_of_tendsto
>     · exact tendsto_intCast_atTop_atTop
>     · exact tendsto_atBot_add_const_right _ 1
>         ((tendsto_intCast_atBot_iff).2 tendsto_id)
> ```
>
> The intervals here are $[n,n+1]$. The line `apply locallyFinite_Icc_of_tendsto` invokes the general theorem for closed intervals; the next two steps establish the required limits for the endpoints. Once local finiteness is available, the subsequent argument combines continuity on each path segment with compatibility at the joins to prove continuity of the entire concatenated map (Mathlib Contributors, 2026). <!--ref:mathlibinterpolation2026-->

Learners can also contribute to library development directly. Projects at the University of Washington's Math AI Lab involve students in continuing discussions and collaboration on concrete mathematical tasks. The lab's algebraic geometry team describes how it used AI, and contributions from the team were incorporated into Mathlib after revision and review. The team worked on generators for extensions of local rings and added general constructions for algebras generated by one element (UW Math AI Lab, 2026). <!--ref:uw2026--> In tackling these problems, students learn the relevant mathematics, use existing theorems, and add new constructions. This work can lead them into a broader body of mathematics while leaving results that others can use.

> **Optional example 6: A generator for a local ring extension**
>
> One of the algebraic geometry team's questions was whether, under suitable conditions, an extension of local rings can be generated by a single element. The following theorem statement omits the proof. In the surrounding context, `R` and `S` are commutative local rings, and `S` is a finite, faithful `R`-algebra. The theorem additionally assumes that this algebra is formally unramified:
>
> ```lean4
> theorem exists_adjoin_eq_top [Algebra.FormallyUnramified R S] :
>     ∃ β : S, Algebra.adjoin R {β} = ⊤
> ```
>
> The equation `Algebra.adjoin R {β} = ⊤` says that the subalgebra generated by `R` and the element `β` is all of `S`. The proof first finds a primitive element in the residue field extension, lifts it to the original ring, and uses an existing generation result to show that this lift generates the whole algebra. The team's general construction for algebras generated by one element was later used in arguments about minimal polynomials. Relationships encountered in a particular problem were thus organized into tools available for further use in Mathlib (UW Math AI Lab, 2026). <!--ref:uw2026-->

<!--
Argument check 03: A complete training pathway is the author's explicit position in discussion rounds 8–9. It requires willingness to attend closely to the mathematics, opportunities for sustained questioning, and conditions for learning and research. It is not a claim that processing review tasks guarantees creativity. Project records illustrate how activities can lead into one another; they are not longitudinal studies of training outcomes. See ../../../inquiries/math-2-0/notes/literature/共同建设怎样通向数学探索：Carleson项目与反例消化.md.
Collas (2026, §§3.2.1–3.2.2) objects to confining students to the two ends of the generation process and advocates traditional training followed by early exposure to machines. This paper likewise values a full research cycle and autonomous questioning, but allows those abilities to develop through active review and the inquiry it generates, without requiring a separate prior course of traditional research training. Section 4's use of his account of understanding and research ecology does not endorse that particular sequence. The source is preserved at ../../../archive/legacy/materials/ars/phase6_revision/paper-1-r2-2026-10-08/evidence-sources-final/collas2026.txt.
-->

### 3.2. Studying machine problem solving and developing theories people can understand

Questions arising from review and curation can lead to research on methods and theoretical structures. Machines and humans differ greatly in computational speed, the cost of trial and error, and the range of knowledge they can draw on. An effective framework for machine problem solving may be difficult for people to grasp and use directly. Further research therefore has two related directions: identifying the methods and structures that make machines effective at solving problems, and developing concepts, general principles, and theories that people can understand and use. AI can contribute to both.

What AI systems learn through extensive exploration can be incorporated into effective problem-solving methods. The cycles of search, verification, and training discussed by Ju and Dong provide technical examples of this process (Ju & Dong, 2026, §3.3). <!--ref:judong2026--> Researchers can study these methods and how the cycles work together to improve mathematical tools and frameworks. An AI system may also identify relationships among many constructions and use complex internal representations to decide what to try next, even when those relationships have not become a mathematical theory that people can grasp. As AI's exploratory capacities grow, the accumulation of effective solutions and the development of theories that people can understand may proceed at different rates.

Researchers can also start from these constructions, solutions, and patterns to seek more unified concepts, general principles, and theories. Problems previously handled through special techniques may come to be understood as instances of a common structure. Even when AI already solves them efficiently, a unifying theory can change how people understand and develop mathematics. It can reveal why problems are related and where different methods apply, enabling researchers to formulate further questions. AI can help by proposing concepts, comparing examples, and seeking explanations.

The formalization of Carleson's theorem provides a case in which a choice of representation led researchers to reconsider proof assumptions. In this harmonic analysis project built on Mathlib, contributors changed the representation of maximal functions to allow infinite values, then needed to generalize the relevant theorems to accommodate the new codomain. Reexamining the proofs revealed that some algebraic assumptions could be weakened, leading to more general results (Becker et al., 2026, §§4.2.3–4.2.4). <!--ref:carleson2026--> A representation chosen for the formalization prompted a closer examination of what the proofs actually required. The project produced reusable theorems together with a clearer understanding of concepts, assumptions, and proof mechanisms.

> **Optional example 7: Whether to allow infinite values**
>
> The auxiliary theory in the Carleson project includes the Hardy–Littlewood maximal function. The frozen project version contains the following definition for a specified family of balls:
>
> ```lean4
> @[expose] public def maximalFunction (μ : Measure X) (𝓑 : Set ι) (c : ι → X) (r : ι → ℝ) (p : ℝ)
>     (u : X → ε) (x : X) : ℝ≥0∞ :=
>   ⨆ i ∈ 𝓑, (ball (c i) (r i)).indicator (x := x)
>     fun _ ↦ (⨍⁻ y in ball (c i) (r i), ‖u y‖ₑ ^ p ∂μ) ^ p⁻¹
> ```
>
> When `u` is real-valued and `p` is set to $1$, the expression takes the average of $|u|$ over each ball containing `x`, then takes the supremum. The functions `c` and `r` specify centers and radii, `μ` is a measure, and `⨆` denotes a supremum. The return type `ℝ≥0∞` allows nonnegative real numbers and infinity, so the definition does not require the supremum to be finite everywhere. The project separately proves almost-everywhere finiteness under appropriate integrability and measure assumptions.
>
> The original blueprint kept the representation real-valued, for example by restricting the family of balls. Allowing infinite values required interpolation theorems applicable to the new codomain. Reexamining the proofs showed that weaker algebraic assumptions sufficed: the functions to which the operator is applied must admit addition, and the operator must satisfy the relevant subadditive estimates, but the functions' codomain need not admit subtraction and the operator need not be homogeneous under scalar multiplication. The resulting more general interpolation theorems were then used in the maximal-function estimates (Becker et al., 2026, §§4.2.3–4.2.4). <!--ref:carleson2026-->

Avigad has long examined why it can be worthwhile to find a different proof of an established theorem, and why some concepts enable progress on previously intractable mathematics. He relates these questions to people's ability to engage in mathematical activity and examines how reorganizing proofs, organizing libraries, and designing concepts in formalization contribute to understanding (Avigad, 2010, §§2, 4; 2023, §§3, 6–8, 11). <!--ref:avigad2010--><!--ref:avigad2023--> Developing mathematics that people can understand on the basis of reliable results is itself part of mathematical progress. Math 2.0 brings new tools and a wider range of material to this work.

Different aspects of a theory can become understood at different times. A general principle may have a reliable proof, and a person may grasp its concepts and statement well enough to use it to explain many special constructions, while still not seeing why its proof succeeds. Here, **functional understanding** refers to understanding the principle's role in the theory; understanding of the proof mechanism can develop further. Even after understanding that proof, the researcher can continue to rely on other reliable theorems they have not fully digested. These two forms of understanding and their relationship to epistemic dependence are discussed in greater detail elsewhere (Yang, 2026b). <!--ref:paper2--> By preserving definitions, theorems, and dependencies, open formal libraries let researchers choose which parts to understand more deeply while using other checked results in their investigations.

Inquiry need not immediately yield a unifying theory. Comparing examples, varying assumptions, and examining boundary cases can first provide specific insights that guide the next question. Avigad's discussion of the varieties of mathematical understanding emphasizes that conceptual methods, computational methods, and their combinations support different forms of understanding, whose value depends on the activities they make possible (Avigad, 2022, §§5–6). <!--ref:avigad2022--> Formal libraries can preserve particular constructions and counterexamples as well as general theorems, making them available for comparison, explanation, and further research.

Analyzing a counterexample can reveal differences between cases that were previously easy to miss. The Equational Theories Project, built on Mathlib, investigates identities satisfied by a binary operation on a set and the implications between those identities. For one pair of identities, an implication holds on finite sets but fails on an infinite set. The project report explains the distinction by relating it to a familiar fact: an injective self-map of a finite set is surjective, whereas an injective self-map of an infinite set need not be (Bolan et al., 2025, §5.2). <!--ref:etp2025-->

> **Optional example 8: Finite and infinite**
>
> The identities numbered 1117 and 2441 in the Equational Theories Project are, respectively,
>
> $$
> x=y\diamond\bigl((y\diamond(x\diamond z))\diamond z\bigr),\qquad
> x=\bigl(x\diamond((x\diamond x)\diamond x)\bigr)\diamond x.
> $$
>
> Each identity is understood to hold for every choice of values of its variables in the underlying set. On a finite set, the first implies the second; in general, it does not. The project defines the following operation on the integers as a counterexample:
>
> ```lean4
> def op (a b : ℤ) : ℤ := 2 * a - b / 2
> ```
>
> This operation is $a\diamond b=2a-\lfloor b/2\rfloor$. It satisfies the first identity, while $x=1$ refutes the second. The project uses it to prove the following result; only the statement is reproduced. `Magma` denotes a type equipped with a binary operation, and the two `Equation` names refer to the identities above:
>
> ```lean4
> theorem _root_.Equation1117_not_implies_Equation2441 : ∃ (G : Type) (_ : Magma G), Equation1117 G ∧ ¬ Equation2441 G
> ```
>
> Why does the finite case differ? The first identity constrains left- and right-multiplication maps, implying that some are injective and others surjective. On finite sets, the equivalence of injectivity and surjectivity strengthens these constraints enough to derive the second identity. The integer construction exploits the failure of that equivalence on infinite sets (Bolan et al., 2025, §5.2; Equational Theories Project Contributors, n.d.). <!--ref:etp2025--><!--ref:etpcode-->

Once researchers understand this distinction, they know that enlarging a finite search cannot produce a counterexample in this case: they must turn to infinite objects. The insight changes where they should search next.

<!--
Argument check 04: The search for theoretical foundations here concerns mathematical structures underlying machine-generated constructions, solutions, and patterns. Studying AI search experience can itself produce mathematical theory; proof complexity is a ready example. These activities can support one another without either having to serve the other's purposes. See ../../../inquiries/math-2-0/notes/arguments/理论重构与解题能力的分离.md. The text neither treats all machine-usable internal relationships as mathematical theories nor infers the impossibility of a humanly comprehensible theory from people's failure to find suitable concepts.
AI can propose concepts, explanations, and theories. Supporting human understanding does not depend on reserving a set of tasks for humans forever. Functional understanding and understanding proof mechanisms concern different content, rather than interchangeable levels of qualification. The author's phrase “half of a theoretical foundation” is not interpreted as a numerical proportion; the text instead distinguishes the two kinds of progress.
-->

### 3.3. Open mathematical resources and different paths to understanding

The same openly available material can support different people's understanding of mathematics and their choices of research problems. One reader may need to establish a theorem's conditions of use, another may seek the key idea in its proof, and another may try to weaken its assumptions or generalize its conclusion. AI can offer explanations tailored to each inquiry, while the publicly preserved definitions, statements, and proofs give their discussions a common reference.

Collaboratively written mathematics already offers ways for readers to choose what they need to learn. The Stacks Project organizes definitions, proofs, and references into a continuously developing open textbook and reference work. Readers can start from a result they need and follow its connections to the relevant material. They can learn established mathematics while also examining the conditions under which results hold and how the material is organized (The Stacks Project Authors, n.d.; de Jong, 2010). <!--ref:stacks--><!--ref:dejong2010--> With AI, readers can obtain tailored explanations along these paths, ask new questions, and return to the definitions and proofs to test their understanding.

What individuals learn can in turn improve these resources. New examples, better formulations, explanations of proofs, and further results can help others begin working in the area. People who understand different parts of the mathematics can connect their understanding through texts, tools, and discussion, enabling mathematical activity far beyond any individual's knowledge. Participation in a collaborative project can also lead researchers to questions they pursue outside it.

The understanding participants develop must be assessed through what they actually do. Extensive AI use can accompany deep conceptual comparison and independent questioning; frequent interaction with tools can also consist mainly of keeping them running. A formal library may grow in both cases, while participants learn very different things. Accumulating open results and supporting human learning and inquiry therefore require distinct objectives, followed by an examination of how each can advance the other.

## 4. Public Value and Sustained Support

### 4.1. Open mathematical resources and the development of human capacity

The discussion so far has focused on reuse and understanding within mathematical research. An example from algorithm verification shows how general mathematical infrastructure can support practical work in other institutions. It also helps frame the question of why these benefits may not secure the long-term support that library development and training require.

SampCert uses Mathlib's foundational mathematics to verify algorithms for differential privacy. Adding suitable random noise to a query result limits the effect of a change in one person's data on the distribution of outputs, providing a privacy guarantee. The project needs to compare two discrete Gaussian distributions and uses Mathlib's Poisson summation formula in the relevant proofs. Its researchers draw on analysis already in Mathlib, check that the general theorems apply, and connect the mathematical conclusions about distributions to sampling programs (de Medeiros et al., 2025; SampCert Contributors, n.d.). <!--ref:sampcert2025--><!--ref:sampcertcode-->

> **Optional example 9: Privacy algorithms**
>
> SampCert first defines a Gaussian function and then normalizes it by summing over integer points:
>
> ```lean4
> def gauss_term_ℝ (σ μ : ℝ) (x : ℝ) : ℝ :=
>   Real.exp ((-(x - μ)^2) / (2 * σ^2))
>
> def discrete_gaussian (σ μ : ℝ) (x : ℝ) : ℝ :=
>   gauss_term_ℝ σ μ x / ∑' x : ℤ, gauss_term_ℝ σ μ x
> ```
>
> The notation `∑'` denotes an infinite sum. Although these functions have real arguments, restricting the output variable to the integers gives the probability mass function of a discrete Gaussian. Suppose two distributions have the same scale parameter $\sigma\ne0$ and integer centers $\mu,\nu$, with probability mass functions $P$ and $Q$. Write $D_\alpha$ for Rényi divergence of order $\alpha>1$:
>
> $$
> D_\alpha(P\Vert Q)=\frac{1}{\alpha-1}\log\sum_{n\in\mathbb Z}P(n)^\alpha Q(n)^{1-\alpha}.
> $$
>
> This quantity measures a form of divergence between the output distributions. The following theorem gives an upper bound; only its statement is reproduced:
>
> ```lean4
> theorem Renyi_divergence_bound_pre {σ α : ℝ} (h : σ ≠ 0) (h' : 1 < α) (μ ν : ℤ)   :
>   RenyiDivergence' (fun (x : ℤ) => discrete_gaussian σ μ x)
>                   (fun (x : ℤ) => discrete_gaussian σ ν x)
>                   α ≤ α * (((μ - ν) : ℤ)^2 / (2 * σ^2))
> ```
>
> The bound is $\alpha(\mu-\nu)^2/(2\sigma^2)$. If an integer-valued query changes by at most a specified amount between neighboring datasets, adding such noise produces output distributions whose Rényi divergence is bounded by this expression. This supplies the mathematical basis for this kind of privacy guarantee (de Medeiros et al., 2025; SampCert Contributors, n.d.). <!--ref:sampcert2025--><!--ref:sampcertcode-->
>
> Proving the bound uses deeper analysis from Mathlib. Substituting the discrete Gaussian expressions into the divergence formula and completing the square in the exponent introduces general real centers, rather than only integer centers. The proof therefore needs to compare Gaussian sums before and after shifts of the center. The following short proof, reproduced in full from the project, shows a call to Mathlib's Poisson summation formula:
>
> ```lean4
> theorem poisson_gauss_term {σ : ℝ} (h : σ ≠ 0) (x : ℝ) :
>   (∑' n : ℤ, gauss_term_ℂ σ 0 (x + n)) = ∑' (n : ℤ), (𝓕 ((gauss_term_ℂ σ 0 : ℝ → ℂ))) n * (@fourier 1 n) x := by
>   have B := asymptotics_gauss_term h
>   have C := asymptotics_fourier_gauss_term h
>   have D : (1 : ℝ) < 2 := one_lt_two
>   have X := Real.tsum_eq_tsum_fourier_of_rpow_decay
>     (f := ((gauss_term_ℂ σ 0 : ℝ → ℂ))) (gauss_term_ℂ σ 0).continuous_toFun D B C x
>   rw [← X]
> ```
>
> Here `gauss_term_ℂ` is a complex-valued representation of the Gaussian function and `𝓕` denotes the Fourier transform. The first lines invoke decay properties of the Gaussian and its Fourier transform. The proof then calls `Real.tsum_eq_tsum_fourier_of_rpow_decay`, the Poisson summation formula under these decay assumptions. The resulting comparison of Gaussian sums supports the divergence bound, and the project also proves that the sampling program has the specified output distribution. Mathlib's general theorems thereby connect with SampCert's arguments about assumptions, distributions, and programs (SampCert Contributors, n.d.). <!--ref:sampcertcode-->

Foundational mathematics accumulated in Mathlib thus becomes part of SampCert's formal verification of algorithms, supplying a public resource for research and technical work beyond the library itself.

Participants' understanding makes it possible for them to check and revise these results in practice. They can recognize that a statement does not answer the original question, identify differences between the concepts used by two projects, or propose a better representation. Working with colleagues and tools, they can investigate these concerns and reach well-grounded judgments. Explicit mathematical objects give them something precise to disagree about; new arguments and checks allow those disagreements to affect subsequent work and lead to revisions.

This is a form of **revisable epistemic control**: a society relying on machine knowledge still needs effective ways to raise substantive objections, develop alternatives, and change direction. Publicly preserved definitions, theorems, and proofs that can be independently checked allow people from different institutions and research backgrounds to use tools to form judgments and pursue their own questions. Understanding, checking, and revision need not all remain in the hands of the system that first supplied the result (Yang, 2026a). <!--ref:paper1-->

New participants must continually develop these abilities. Collas distinguishes theorems and proofs that can be preserved and transmitted from the capacity to understand them, which each reader develops through learning and practice. Writing, seminars, and review are among the activities through which that capacity takes shape (Collas, 2026, §1.3). <!--ref:collas2026--> Programs can call code in a formal library directly. For these formal mathematical results to become part of people's understanding, learners still need to grasp the concepts, compare examples, and work out connections with other mathematics through use and discussion. What they learn can then help others continue to learn and research.

Toivanen offers a related argument for public support in terms of absorptive capacity. He argues that researchers need to attempt frontier research themselves to develop the capacity to absorb frontier knowledge and transmit it to students. Even an attempt that fails to advance the frontier may serve a public purpose by improving the capacity to understand, recognize, and convey knowledge (Toivanen, 2026, §3.2). <!--ref:toivanen2026--> This argument makes the development of human capacity an explicit rationale for research funding. For Math 2.0, the activities described above deserve examination in precisely these terms: whether reviewing, organizing, and learning mathematics leads participants to formulate questions, investigate concepts and theories, and use what they learn in further mathematical work.

People's pursuit of mathematical truth and understanding is also a cultural practice worth sustaining. Curiosity can lead people to questions they want to study over many years, developing their understanding through inquiry and discussion with others. These experiences are part of the mathematical lives participants value and provide a supplementary reason for supporting human mathematical activity.

<!--
Argument check 05: Toivanen treats attempting frontier research as necessary for frontier absorptive capacity; he does not merely require exposure to literature or directly establish the educational effects of AI review or library building. This paper draws on his connection between research, absorption, and transmission, then considers new paths through the activities actually undertaken. Whether AI changes the earlier necessity claim remains open; a task label is not automatically equated with frontier research. Section 3.2 of the source is preserved at ../../../archive/legacy/materials/ars/phase6_revision/paper-1-r2-2026-10-08/evidence-sources-final/toivanen2026.txt.
-->

### 4.2. Sustaining learning and inquiry

An open formal library can benefit many users without securing the conditions its contributors need to continue doing mathematics. Harris (2024) draws an analogy with the digitization of music to raise a question about formalization: as technology extends the reach and uses of a field's products, can its practitioners still sustain the work they value? <!--ref:harris2024--> Better mathematical infrastructure can help AI developers and users of mathematical results while leaving people with too little time or support to learn mathematics, deepen their understanding, and pursue questions of their own.

Responding requires making the development of people's mathematical abilities an explicit objective. A project can expand a library rapidly with AI, while a young researcher needs time to become familiar with mathematical objects, try ideas and work through difficulties, and develop a sense of worthwhile questions. Tools can supply better explanations, examples, and feedback, but participants also need sustained study time and professional exchange to make those resources part of their own inquiry.

A long-term mathematical career also requires income and working conditions. Open literature, AI assistance, and directly usable formal libraries can reduce some costs of learning and research, but those who devote substantial time to this work still need to support themselves. Stable positions provide salaries, research time, and basic working conditions, allowing learning, exploration, and library maintenance to become sustained professional activities. This is one reason for professional support: society needs both preserved mathematical results and people with time to understand, develop, and teach the mathematics (Yang, 2026a). <!--ref:paper1-->

Recognition and practical rewards also affect whether researchers continue to participate. Contribution records, peer recognition, and benefits such as positions and funding are distinct; the benefits of participating, the costs of doing so, and other opportunities influence people's choices. Interest and satisfaction can motivate involvement. Yet if work on understanding and library building receives inadequate recognition or rewards, the costs of participation can lead researchers to reduce their involvement. Those costs include pressure on their livelihoods, substantial demands on their resources, and the loss of other important opportunities. Formal mathematics therefore needs credible scholarly recognition for this work and evaluation practices that take such recognition into account in funding and employment decisions (Yang, 2026c). <!--ref:paper3-->

Support must also reach people while their abilities are still developing. Universities, research institutes, and formalization projects need to provide opportunities for young people to learn and explore, rather than begin investing only once they are accomplished researchers able to deliver results quickly.

Funding and training can take different forms. One arrangement incorporates learning and research into formal mathematics projects. Young participants work on real tasks, developing their abilities through review and collaboration; their inquiries may improve the library's definitions, theorems, and explanations. This draws on the project's existing problems and working relationships. Mentoring newcomers and allowing them to pursue questions with no immediate use for the project, however, take additional time. A project focused exclusively on delivery can squeeze out those opportunities.

Another arrangement funds library building and human learning separately. The development team works to meet the project's requirements, while universities or funders separately support researchers who use existing formal results to learn, compare methods, and pursue their own questions. This more readily accommodates different learning paces and interests without requiring every period of study to contribute immediately to the library. It still requires help in choosing suitable problems, obtaining expert feedback, and forming collaborations; publishing the code does not automatically provide these conditions.

Funders, universities, and project leaders should choose arrangements suited to the mathematical tasks, training needs, and participants' preferences, adjusting them as AI capabilities and learning tools develop.

<!--
Argument check 06: Harris's objection directly informs the distinction between support objectives and therefore appears in the visible text. The music analogy is not treated as an empirical prediction that mathematics must be harmed; speculation about funders' motives is not adopted. Supporting people concerns actual capacities and conditions for learning and research, without protecting every existing position or institution or estimating future employment levels. Integrated and separately funded arrangements receive a brief comparison, not an artificial either-or institutional dilemma.

Both arrangements may draw on the same reviewers, mentors, and maintainers. Separate study funding can ease learners' time and livelihood constraints, but feedback and maintenance still require specialist effort; supporting those specialists may improve conditions for several learners at once. The discussion of additional time and professional feedback includes these shared conditions. Paper 3's models of participation, delivery, and cumulative support identify relevant conditions without estimating their magnitudes. Sources: Mathlib Initiative roadmap D1 (https://mathlib-initiative.org/roadmap/) and the review discussion in Mathlib's values (https://leanprover-community.github.io/contribute/values.html), checked by the designated model reviewer on October 25, 2026. Institutional statements are not measurements of a general shortage.
-->

### 4.3. Different forms of support for a shared undertaking

Formal mathematics already provides examples of single projects supported by multiple sources. Formalising Fermat has multiyear funding from the UK's Engineering and Physical Sciences Research Council, university-organized research and teaching collaboration, and corporate sponsorship for workshops bringing together expertise in mathematics, Lean, and autoformalization (UK Research and Innovation, 2026; Buzzard, 2026a, 2026b). <!--ref:ukrifermat--><!--ref:buzzard2026workshop--><!--ref:buzzard2026reflection--> Different arrangements can supply sustained research time, specialist teaching, concentrated collaboration, and access to tools in support of one mathematical undertaking.

Institutions that benefit from open mathematical resources may support their development as a way to advance their own research. When the nonprofit research organization Resolution announced funding for Formal Commons, it explicitly connected the expected benefits to its own autoformalization research (Brewer, 2026). <!--ref:brewer2026--> Such investment can serve the funder's aims while helping other users. Universities, firms, foundations, and volunteers can contribute in different ways and for different reasons.

To assess the case for public funding, we need to examine what these arrangements sustain. A research team may willingly release results obtained in solving its own problem. Organizing the definitions, theorems, and proofs into a library usable by several projects, responding to later users' difficulties, and training new contributors over many years may extend beyond its remit. Institutions and research teams can share this work, and it can also become an objective of public or charitable support. Comparisons should examine how the arrangements improve mathematical work and the conditions for participation.

Human understanding and training can likewise be direct objectives of public funding. An institution using a formal library may need only a checked result. Long-term support for the learning and research through which others come to understand the mathematics, and for training the next generation, may yield insufficient returns for that institution. Demand for the library therefore does not ensure support for these educational and research activities. If society values revisable epistemic control, knowledge absorption, and the continuation of human mathematical activity, it has reason to support those capacities directly, without making each award conditional on advancing a particular funder's immediate task. Public funding can provide relatively stable conditions for research with varied aims and for long-term training.

Public support should operate within a research ecology with multiple centers of initiative. Firms and foundations can pose problems and support tools and open libraries; universities and public research institutes can organize long-term inquiry and training; volunteers can contribute according to their interests. Public funding should preserve research opportunities independent of any particular sponsor, while diverse funding sources and collaborations can limit public funders' unilateral control over research agendas. The aim is to give researchers meaningful choices, opportunities to leave particular arrangements, and room to change direction, sustaining several paths of inquiry within the mathematical community.

These arrangements should be assessed by what they provide for formal mathematics and human research. Public support can sustain maintenance across projects and long-term training, but it can also suffer from political interference, inefficiency, and path dependence. Private funders and collaborators have their own incentives to contribute, as well as limits set by their objectives and time horizons. The choice should turn on whether open mathematical libraries can be maintained and developed, whether people can acquire and sustain mathematical abilities, and whether participants have real scope for inquiry. A single mathematical undertaking can draw on several forms of support, and public objectives should guide the comparison between these arrangements.

<!--
Argument check 07: Investment by beneficiaries defeats the inference that an inability to capture all returns means private actors will not invest. The paper compares public, private, charitable, and collaborative arrangements without assuming “private provision first, public funding only to fill gaps,” or inferring from one announcement that all public needs have been met. Resolution is a nonprofit research organization; its announcement alone does not establish completion of contracts or disbursement. The text uses the funding announcement and its stated rationale. Public funding's role follows the author's account of a multicenter ecology, without treating government, firms, or professional circles as inherently neutral.

Chu (2026) raises a further objection concerning mathematical labor's relationship with AI development. Specific arrangements should also be examined for feedback: as formal resources improve automation, how do they change research opportunities, collaboration, and the kinds of mathematical lives available to people? Learning within a project and long-term conditions across the community may develop differently. More funding sources advance the multicenter aim only when they provide genuine research choices. The standards concerning continuing capacity and actual room for inquiry apply to these feedbacks as well. This retains a mechanism to investigate without adopting universal claims about industry-wide consequences or inferring that all open library building should stop because one adverse effect is possible. Source: Tasmin Chu, “The AI Dissenter Viewpoint,” August 9, 2026, https://proofsandprompts.com/2026/08/09/the-ai-dissenter-viewpoint/. The designated reviewer read the main text and all fourteen notes on October 25, 2026.
-->

## 5. Conclusion: New Ways of Living a Mathematical Life

Students and early-career mathematicians are already confronting these changes. Pongnakintr, preparing to apply for a doctorate, asks what existing research plans and demonstrations of ability mean when machines can obtain results rapidly. Hollom draws on his experience of job applications and mathematical exposition to ask whether understanding will receive appropriate professional recognition (Pongnakintr, 2026; Hollom, 2026). <!--ref:pongnakintr2026--><!--ref:hollom2026--> They must decide what to learn, what to investigate, and whether to pursue mathematics as a career while the conditions are changing.

Building trustworthy infrastructure is one worthwhile way to address these concerns. Even when AI or another person has solved a problem, learners can use the result to compare methods, identify the role of assumptions, reorganize theory, or ask new questions. Educational assessment should take seriously the abilities students develop through these activities. When their work helps others understand mathematics, conduct research, or build mathematical libraries, it should also receive appropriate scholarly recognition.

An anonymous doctoral student (2026), writing in “Who will become the new mathematicians of Math 2.0?”, raises a deeper question: how did today's accomplished mathematicians develop the judgment that helps them use AI effectively, and will the next generation have opportunities to develop that judgment? <!--ref:anonymous2026--> The active review, conceptual comparison, and theoretical inquiry discussed here offer one possible training path. Working on real mathematical problems, young researchers can practice choosing approaches and testing ideas through professional exchange and independent questioning, gradually developing their judgment.

This path requires practical support. A livelihood, sustained time for learning and research, expert feedback, and opportunities to collaborate all affect whether a young person can turn an interest into long-term work. Recognition of the value of mathematical understanding and library building must also shape the evaluations that determine funding, appointments, and working conditions. Building trustworthy infrastructure for Math 2.0 is thus a shared undertaking that must both accumulate mathematical results and provide conditions in which new participants can develop.

People may still want different mathematical lives. Some enjoy Lean's rigor; others prefer to explore through natural language, diagrams, and intuition. Some welcome the work of organizing machine-generated results, while others particularly value searching for a proof without knowing the answer. Once an answer is public, the earlier experience of discovery is difficult to recreate fully, and new activities may not have the same appeal. The community should acknowledge these changes, leave room for different ways of doing research, and respect the choices people make with an understanding of the changing conditions.

Lean can supply a checkable formal foundation, and Mathlib can maintain a reusable mathematical core available to all. Downstream projects with different purposes can then accumulate, organize, and share further results. Together they can provide open infrastructure for Math 2.0 that continues to expand. Researchers can investigate the foundations of formal systems, study how concepts and theorems are organized within libraries, and work on formalizing specialized theories. Outside these projects, people can continue to pursue mathematics through natural language, diagrams, and intuition. Trustworthy formal libraries can help humans and AI acquire further knowledge, while those who wish to take part can use the definitions, proofs, and explanations to understand mathematics, pose questions, and develop their own theories. Supporting this undertaking sustains a mathematical life in which people can seek truth themselves and help determine how mathematics develops.

<!--
Conclusion check: Sources and author choices are recorded in ../../paper-3/notes/literature/数学专业学生的焦虑与credit制度：资料与立场核对.md, ../../../inquiries/math-2-0/notes/literature/Math 2.0的新数学家：对10月20日文章的回应.md, and discussion rounds 8–15. Individual accounts do not establish the prevalence of anxiety. Pongnakintr's hypothetical situation is not described as an actual withdrawal, and Hollom's changed application plans are not described as a lost job. The paper proposes no specific degree, hiring, or publication-scheduling rules, predicts no employment scale, and guarantees no individual's career outcome. The separate introductory essay has its own purpose and is not a condensed version of this paper.
-->

## Acknowledgments

This paper and the research leading to it used Academic Research Skills (ARS), including its Codex adaptation, [ARS-Codex](https://github.com/Imbad0202/academic-research-skills-codex). These workflows supported literature searches and source verification, conceptual clarification, Socratic discussion, argument analysis, and writing. I thank the developers and maintainers for these tools and methods. AI assisted the writing; the author determined the substantive positions and choices and is responsible for the views expressed and any errors.

## References

Dates of consultation are provided for documents that change over time. Preprints are cited by the versions used.

<!--
Code provenance: The excerpts come from public projects; the accompanying explanations and source records identify omissions and the relevant mathematical context. They are not a sequence of fragments that can be assembled into a standalone program. The Chinese manuscript's source checks covered code text, assumptions, and actual calls. This English draft preserves all fifteen code blocks exactly and does not claim to have recompiled the projects.
-->

- Anonymous (doctoral student). (2026, October 20). Who will become the new mathematicians of Math 2.0? *Proofs and Prompts*. [Article](https://proofsandprompts.com/2026/10/20/who-will-become-the-new-mathematicians-of-math-2-0/). <!--bib:anonymous2026-->
- Avigad, J. (2010). *Understanding, formal verification, and the philosophy of mathematics*. Author manuscript dated August 23, 2010; cited here by section. [Author manuscript](https://www.andrew.cmu.edu/user/avigad/Papers/understanding2.pdf). <!--bib:avigad2010-->
- Avigad, J. (2022). Varieties of mathematical understanding. *Bulletin of the American Mathematical Society, 59*, 99–117. [DOI](https://doi.org/10.1090/bull/1726); [author text](https://arxiv.org/html/2310.20100v1). <!--bib:avigad2022-->
- Avigad, J. (2023). *Mathematics and the formal turn*. arXiv:2311.00007v1. The journal version appeared in 2024 in *Bulletin of the American Mathematical Society, 61*, 225–240; section references here follow preprint v1. [Cited version](https://arxiv.org/html/2311.00007v1); [journal DOI](https://doi.org/10.1090/bull/1832). <!--bib:avigad2023-->
- Avigad, J., Buzzard, K., Commelin, J., Degenne, R., Morrison, K., Nash, O., & Topaz, A. (2026, October 16). How to formalize all of mathematics. *Xena*. [Article](https://xenaproject.wordpress.com/2026/10/16/how-to-formalize-all-of-mathematics/). <!--bib:avigadetal2026-->
- Baanen, A., Ballard, M. R., Commelin, J., Chen, B. G., Rothgang, M., & Testa, D. (2025). *Growing Mathlib: maintenance of a large scale mathematical library*. arXiv:2508.21593v2, revised October 7. [Cited version](https://arxiv.org/html/2508.21593v2). <!--bib:baanen2025-->
- Becker, L., et al. (2026). *Formalizing Carleson's Theorem in Lean*. arXiv:2609.31334v1. [Cited version](https://arxiv.org/html/2609.31334v1); [maximal-function code in the frozen version](https://github.com/fpvandoorn/carleson/blob/AFM-frozen/Carleson/ToMathlib/HardyLittlewood.lean); [interpolation theorems in that version](https://github.com/fpvandoorn/carleson/blob/AFM-frozen/Carleson/ToMathlib/RealInterpolation/Main.lean). <!--bib:carleson2026-->
- Bolan, M., et al. (2025). *The Equational Theories Project: Advancing Collaborative Mathematical Research at Scale*. arXiv:2512.07087v2, revised December 16. [Cited version](https://arxiv.org/html/2512.07087v2). <!--bib:etp2025-->
- Brewer, W. (2026, October 13). Resolution Grants \$1M to Mathlib's Formal Commons. *Resolution*. [Funding announcement](https://resolution.org/post/formal-commons-grant). <!--bib:brewer2026-->
- Buzzard, K. (2026a, May 15). Formalizing Fermat workshop. *Xena*. [Article](https://xenaproject.wordpress.com/2026/05/15/formalizing-fermat-workshop/). <!--bib:buzzard2026workshop-->
- Buzzard, K. (2026b, July 20). Human mathematicians are being outcounterexampled. *Xena*. Cited here for the account of the workshop and its support arrangements. [Article](https://xenaproject.wordpress.com/2026/07/20/human-mathematicians-are-being-outcounterexampled/). <!--bib:buzzard2026reflection-->
- Collas, B. (2026). *Fundamental Mathematics in the Age of AI: The Residue, the Journey, and the Ecology*. arXiv:2608.12816v2. [Cited version](https://arxiv.org/pdf/2608.12816v2). <!--bib:collas2026-->
- Coumans, V. J. W., & Consoli, L. (2023). Definitions in practice: An interview study. *Synthese, 202*, Article 23. [DOI and article](https://doi.org/10.1007/s11229-023-04240-0). <!--bib:coumansconsoli2023-->
- de Jong, A. J. (2010, September 19). What is the stacks project? *Stacks Project Blog*. [Article](https://www.math.columbia.edu/~dejong/wordpress/?p=866). <!--bib:dejong2010-->
- de Medeiros, M., et al. (2025). Verified Foundations for Differential Privacy. *Proceedings of the ACM on Programming Languages, 9*(PLDI), Article 191. This paper uses arXiv:2412.01671v3, revised April 29. [DOI](https://doi.org/10.1145/3729294); [cited version](https://arxiv.org/html/2412.01671v3). <!--bib:sampcert2025-->
- Equational Theories Project Contributors. (n.d.). Nonimplication from Equation 1117 to Equation 2441 [Source code]. Consulted October 25, 2026. [`Equation1117.lean`](https://github.com/teorth/equational_theories/blob/main/equational_theories/ManuallyProved/Equation1117.lean); [project dependencies](https://github.com/teorth/equational_theories/blob/main/lakefile.toml). <!--bib:etpcode-->
- Formal Conjectures Contributors. (2026). Revisions to the definition of amicable numbers and related problems [Source code and review record]. [Pull request #5483](https://github.com/google-deepmind/formal-conjectures/pull/5483); [definition source](https://github.com/google-deepmind/formal-conjectures/blob/main/FormalConjecturesForMathlib/NumberTheory/Amicable.lean). Checked October 25, 2026. <!--bib:amicable2026-->
- Harris, M. (2024, February 14). Kevin's all-synth techno band covers Andrew's greatest hit. Second post, subtitled “What will Lean understand?” *Silicon Reckoner*. [Article](https://siliconreckoner.substack.com/p/kevins-all-synth-techno-band-covers-f73). <!--bib:harris2024-->
- Hollom, L. (2026, October 10). What will you achieve in the next three years? *Proofs and Prompts*. Main text and the author's update of the same date. [Article and discussion](https://proofsandprompts.com/2026/10/10/what-will-you-achieve-in-the-next-three-years/). <!--bib:hollom2026-->
- Ilin, V., & Asher, J. (n.d.). *Lean Pool* [Project README and contribution guidelines]. Version committed October 22, 2026; consulted October 26. [Project description](https://github.com/LeanPool/lean-pool/blob/edbe5bd56f476cc2965564676b66199f281ab714/README.md); [contribution and acceptance rules](https://github.com/LeanPool/lean-pool/blob/edbe5bd56f476cc2965564676b66199f281ab714/CONTRIBUTING.md). <!--bib:leanpool-->
- Ju, H., & Dong, B. (2026). *AI for Mathematics: Progress, Challenges, and Prospects*. arXiv:2601.13209v4, revised February 6. [Cited version](https://arxiv.org/html/2601.13209v4). <!--bib:judong2026-->
- Lean Community. (n.d.-a). *Did you prove it?* Consulted October 2026. [Verification guide](https://leanprover-community.github.io/did_you_prove_it.html). <!--bib:didyouproveit-->
- Lean Community. (n.d.-b). *Contributing to mathlib*. Consulted October 2026. [Contribution guidelines](https://leanprover-community.github.io/contribute/index.html). <!--bib:mathlibcontributing-->
- Lean Developers. (n.d.-a). Natural number type and operation definitions [Source code], and “Natural Numbers.” Consulted October 25, 2026. [`Init/Prelude.lean`](https://github.com/leanprover/lean4/blob/master/src/Init/Prelude.lean); [official documentation](https://lean-lang.org/doc/reference/latest/Basic-Types/Natural-Numbers/). <!--bib:leannat-->
- Lean Developers. (n.d.-b). Validating a Lean Proof. *The Lean Language Reference*. Consulted October 25, 2026. [Official documentation](https://lean-lang.org/doc/reference/latest/ValidatingProofs/). <!--bib:leanvalidation-->
- Marwaha, K. (2026, October 23). Towards a world mathematical commons. *Proofs and Prompts*. [Article](https://proofsandprompts.com/2026/10/23/towards-a-world-mathematical-commons/). <!--bib:marwaha2026-->
- Mathlib Contributors. (n.d.-a). Basic definitions and properties for Fermat's Last Theorem [Source code]. Consulted October 25, 2026. [`Mathlib/NumberTheory/FLT/Basic.lean`](https://github.com/leanprover-community/mathlib4/blob/master/Mathlib/NumberTheory/FLT/Basic.lean). <!--bib:mathlibflt-->
- Mathlib Contributors. (n.d.-b). Linear maps and matrices [Source code]. Consulted October 25, 2026. [`Mathlib/LinearAlgebra/Matrix/ToLin.lean`](https://github.com/leanprover-community/mathlib4/blob/master/Mathlib/LinearAlgebra/Matrix/ToLin.lean). <!--bib:mathlibmatrix-->
- Mathlib Contributors. (2026). Piecewise linear interpolation: formalization, review, general lemmas, and subsequent uses [Collaboration records and source code]. [Original submission #35753](https://github.com/leanprover-community/mathlib4/pull/35753); [general lemmas #38091](https://github.com/leanprover-community/mathlib4/pull/38091); [local finiteness of interval families](https://github.com/leanprover-community/mathlib4/blob/master/Mathlib/Topology/Order/AtTopBotIxx.lean); [use in periodic lattice constructions](https://github.com/openai/math/blob/main/lean/OAI/Analysis/PeriodicLattice/Profiles.lean); [use in path concatenation](https://github.com/r-tanaka-math/mathlib-annex/blob/main/MathlibAnnex/Topology/InfinitePath.lean). Checked October 25, 2026. <!--bib:mathlibinterpolation2026-->
- Pongnakintr, S. (2026, October 6). Opinions against the PhD, from an incoming PhD applicant. *Proofs and Prompts*. Main text and the author's October 7 reply. [Article and discussion](https://proofsandprompts.com/2026/10/06/opinions-against-the-phd-from-an-incoming-phd-applicant/). <!--bib:pongnakintr2026-->
- SampCert Contributors. (n.d.). Discrete Gaussian distributions, Poisson summation, and divergence bounds [Source code]. Consulted October 25, 2026. [Distributions and Poisson summation](https://github.com/leanprover/SampCert/blob/main/SampCert/Util/Gaussian/DiscreteGaussian.lean); [normalization bounds](https://github.com/leanprover/SampCert/blob/main/SampCert/Util/Gaussian/GaussBound.lean); [divergence bounds](https://github.com/leanprover/SampCert/blob/main/SampCert/DifferentialPrivacy/ZeroConcentrated/ConcentratedBound.lean); [sampler distribution properties](https://github.com/leanprover/SampCert/blob/main/SampCert/Samplers/GaussianGen/Properties.lean); [Poisson summation in the Mathlib dependency version](https://github.com/leanprover-community/mathlib4/blob/v4.34.1/Mathlib/Analysis/Fourier/PoissonSummation.lean). <!--bib:sampcertcode-->
- Schimank, U. (2025). Who decides a scientist's research agenda? Choices and constraints. *European Review, 33*(S1), S128–S142. [DOI](https://doi.org/10.1017/S1062798725100100). <!--bib:schimank2025-->
- Tao, T. (2026, October 10). Math 2.0. *What's New*. [Blog post](https://terrytao.wordpress.com/2026/10/10/math-2-0/). <!--bib:tao2026math2-->
- Tau Ceti Project. (n.d.). *Tau Ceti* [Project README]. Version revised October 15, 2026; consulted October 26. The discussion draws principally on the division of responsibilities and the sections “Relationship to Lean Pool,” “Review,” “Mathlib dependency,” and “What Tau Ceti is, and is not.” [Cited version](https://github.com/TauCetiProject/TauCeti/blob/9966ddc4179b83143f3a213d277ff91b728fcd3a/README.md); [project repository](https://github.com/TauCetiProject/TauCeti). <!--bib:tauceti-->
- The mathlib Community. (2020). The Lean Mathematical Library. *Proceedings of the 9th ACM SIGPLAN International Conference on Certified Programs and Proofs*, 367–381. This paper uses arXiv:1910.09336v2. [DOI](https://doi.org/10.1145/3372885.3373824); [cited version](https://arxiv.org/html/1910.09336v2). <!--bib:mathlib2020-->
- The Stacks Project Authors. (n.d.). *About*. Consulted October 24, 2026. [Project description](https://stacks.math.columbia.edu/about). <!--bib:stacks-->
- Toivanen, O. (2026). *Public Funding of Universities: Why and How?* Preliminary chapter, April 20, 2026, for M. MacGarvie and R. Veugelers (Eds.), *The Economics of Science: Taking Stock and Looking Ahead*. [Full text used](https://www.nber.org/system/files/chapters/c15345/c15345.pdf). <!--bib:toivanen2026-->
- UK Research and Innovation (UKRI). (2026). *Formalising Fermat*. Project record EP/Y022904/1, updated July 6. [Funding record](https://gtr.ukri.org/projects?ref=EP%2FY022904%2F1). <!--bib:ukrifermat-->
- UW Math AI Lab. (2026). *Spring 2026 Projects*. [Project page](https://ai.math.uw.edu/projects/spring-2026/); [algebraic geometry team submission #36421](https://github.com/leanprover-community/mathlib4/pull/36421); [subsequent submission #37527](https://github.com/leanprover-community/mathlib4/pull/37527); [local ring result and proof](https://github.com/leanprover-community/mathlib4/blob/master/Mathlib/RingTheory/LocalRing/Etale.lean); [general construction for algebras generated by one element](https://github.com/leanprover-community/mathlib4/blob/master/Mathlib/RingTheory/IsAdjoinRoot.lean). Source code checked October 25, 2026. <!--bib:uw2026-->
- Yang, W. (2026a). *The Public Value of Human Mathematical Capacity*. [English version](https://gitee.com/mathist/essays/blob/master/AI4MATH/paper-1-en.md); [Chinese version](https://gitee.com/mathist/essays/blob/master/AI4MATH/paper-1.md). <!--bib:paper1-->
- Yang, W. (2026b). *Early Release of AI-Generated Mathematics and Human Understanding: Reliable Use, Compression, and Distributed Knowledge*. [English version](https://gitee.com/mathist/essays/blob/master/AI4MATH/paper-2-en.md); [Chinese version](https://gitee.com/mathist/essays/blob/master/AI4MATH/paper-2.md). <!--bib:paper2-->
- Yang, W. (2026c). *Mathematical Credit in the Age of AI: A Possible Future*. [English version](https://gitee.com/mathist/essays/blob/master/AI4MATH/paper-3-en.md); [Chinese version](https://gitee.com/mathist/essays/blob/master/AI4MATH/paper-3.md). <!--bib:paper3-->
