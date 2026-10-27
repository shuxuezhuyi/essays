# 建设Math 2.0的可信基础设施

**摘要：** 人工智能（AI）正在改变数学成果的生产方式，也使经过形式核验的结果能够被更广泛地积累和复用。本文以Lean、Mathlib及不同定位的下游形式数学项目为例，讨论Math 2.0的可信基础设施如何支持成果核验、数学知识的组织与后续研究。形式证明的机械检查与重要陈述含义的审核，为合理信任提供相互联系的根据；开放数学库的组织与维护，则使这些成果能够进入后续数学活动。在具备持续探索条件时，审核、概念比较和理论重构可以成为形成理解与研究能力的一条完整路径。机器与人的研究条件有所不同，后续研究既包括总结机器的有效解题框架，也包括继续发展适合人理解和运用的数学理论。开放资源的积累与人的能力形成，是需要分别支持、又能相互促进的公共目标。公共财政投入以及大学、企业、慈善组织和数学共同体的支持，可以为参与者提供持续的研究时间、培养机会与合作条件。

**关键词：** Math 2.0；Lean；Mathlib；形式数学；数学理解；公共支持

一个数学问题得到解答以后，研究仍然可以继续：人们会比较不同的证明，寻找更合适的概念，追问哪些假设真正起作用，以及新的结果与已有理论有什么联系。人工智能（AI）参与数学研究，使这些活动所涉及的材料和使用的工具都发生了变化。陶哲轩在“Math 2.0”的构想中，把系统探索命题变式、发现模式、阐释结果和发展理论纳入新的研究图景；Ju与Dong的综述则讨论了AI怎样通过反复探索和形式核验积累经验，继续提高解决数学问题的能力。（Tao，2026；Ju与Dong，2026，第3.3、4节）<!--ref:tao2026math2--><!--ref:judong2026-->

探索范围的扩大，也提出了怎样保存、核验和组织这些成果的问题。一个系统取得的结果，如果能够被准确表达、检查，并与已有数学相衔接，就可以成为其他人和AI继续研究的起点。建设开放的形式数学基础设施，正是为了让不同参与者能够积累和利用这些成果。Marwaha提出建设世界数学共享资源的倡议，将形式化、知识整理、统一理论和进入数学的机会联系起来；Avigad等数学家在《怎样形式化全部数学》中，也强调协作建设数学库对于进一步探索、改进概念和发展数学的意义。（Marwaha，2026；Avigad等，2026）<!--ref:marwaha2026--><!--ref:avigadetal2026-->

本文以Lean、Mathlib及不同定位的下游形式数学项目为案例，讨论可信成果的积累、人的数学探索与持续支持怎样联系起来。建设者把数学成果整理为可复用的形式数学库，也可以在审核、概念比较与理论重构中形成理解、培养研究能力。数学库积累了哪些成果、人实际掌握了哪些数学内容，需要分别考察，再分析成果积累与人的能力发展怎样相互促进。本文由此把人才培养和人的研究活动也纳入建设目标，讨论这项事业需要哪些支持，以及社会为什么有理由持续投入。

文中的“选读”模块提供相应的Lean代码与数学说明；略过这些缩进模块，不影响把握正文的主要论证。

## 一、把数学成果整理为可复用的开放数学库

### 1. 从Lean、Mathlib到不同定位的下游项目

开放的形式数学基础设施可以分层建设：Lean提供形式表达与证明检查的基础；Mathlib在此之上积累经过数学共同体整理的通用概念、定理和工具；不同的下游项目再按照具体研究目标、维护能力和审阅要求，发展专门理论或收纳更广泛的形式化成果。这样的分层建设，可以在保持公共基础协调的同时，让不同项目灵活适应数学研究的需要。

经过Lean形式化，数学对象、运算及其性质有了明确的形式表达，关于它们的论证也就能够接受机械检查。即使是熟悉的自然数，也要从基本构造开始，再定义加法、乘法等运算，建立相关性质。（Lean开发团队，无日期a）<!--ref:leannat-->

> **选读一：Lean怎样定义自然数**
>
> Lean 4源码中的自然数类型`Nat`定义如下，这里略去了文档注释及外围配置：
>
> ```lean4
> inductive Nat where
>   | zero : Nat
>   | succ (n : Nat) : Nat
> ```
>
> 这段代码给出了两种构造自然数的方式：`zero`表示零；如果`n`是一个自然数，`succ n`就是它的后继。因此，`Nat.succ Nat.zero`对应我们熟悉的$1$，`Nat.succ (Nat.succ Nat.zero)`对应$2$。加法、乘法等运算还要另外定义。例如，同一源码中`Nat.add`的两个递归分支是：
>
> ```lean4
>   | a, Nat.zero   => a
>   | a, Nat.succ b => Nat.succ (Nat.add a b)
> ```
>
> 它们分别规定$a+0=a$与$a+(b+1)=(a+b)+1$，由此可以继续证明加法的性质。这是自然数及其运算的逻辑定义；实际运行时，Lean使用高效的整数表示和运算实现。（Lean开发团队，无日期a）<!--ref:leannat-->
>
> 这个例子也提醒我们：Lean代码的精确，并不意味着它与原有数学概念和结论的对应也同样精确。自然语言表达的数学与Lean代码表达的形式数学，有点像中文与英文：可以相互翻译，翻译之后的意思也很接近，却罕有精确的对应。

在Lean提供的形式表达与核验基础上，Mathlib组织定义、定理、抽象结构和自动化工具，让后来的项目能够直接利用数学共同体已有的积累。围绕特定领域或研究问题，研究者可以调用Mathlib的定义和定理，建设专门数学库。

一项研究补充的数学内容，可以在Mathlib中成为另一项研究的工具。《Lean数学库》一文记载，cap set问题的形式化补充了库中的线性代数和有限组合学内容，后来的敏感性猜想形式化又使用了其中的线性代数成果。两个项目研究不同的问题，却能够借助Mathlib中同一部分定义、定理和结构衔接起来。（The mathlib Community，2020，第7.2节）<!--ref:mathlib2020-->

跨项目复用还依赖库内部概念的组织。两个项目可能采用不同的表示研究同一种结构；如果Mathlib已经表达了这些表示之间的关系，后来者就能够在需要时转换表示，衔接不同的方法。Mathlib所重视的抽象、一般性和可组合性，正是为了使许多局部成果能够进入更广泛的数学工作。（The mathlib Community，2020，第1—3节）<!--ref:mathlib2020-->

线性映射与矩阵的对应是一个熟悉的例子。Mathlib提供了两种表示之间的转换，并证明这种转换与映射的作用及矩阵运算相容。研究者因而可以根据问题的需要讨论抽象映射或进行矩阵计算，并利用Mathlib中已经证明的关系衔接这两种方法。（Mathlib贡献者，无日期b）<!--ref:mathlibmatrix-->

> **选读二：线性映射与矩阵**
>
> 取同一域`R`上的两个有限维向量空间，并选定各自的基`v₁`、`v₂`。Mathlib既提供把线性映射写成矩阵的`LinearMap.toMatrix`，也提供把矩阵还原为映射的`Matrix.toLin`。下面摘录定理的陈述，略去证明；它说明先转换再还原会得到原来的映射，其中`M₁ →ₗ[R] M₂`表示从`M₁`到`M₂`的`R`线性映射：
>
> ```lean4
> theorem Matrix.toLin_toMatrix (f : M₁ →ₗ[R] M₂) :
>     Matrix.toLin v₁ v₂ (LinearMap.toMatrix v₁ v₂ f) = f
> ```
>
> 同一文件还证明：用矩阵乘以向量的坐标，所得结果与先施加线性映射再取坐标相同。以下同样只摘录陈述；`v₁.repr x`是向量`x`在基`v₁`下的坐标，`*ᵥ`表示矩阵与坐标向量相乘：
>
> ```lean4
> theorem LinearMap.toMatrix_mulVec_repr (f : M₁ →ₗ[R] M₂) (x : M₁) :
>     LinearMap.toMatrix v₁ v₂ f *ᵥ v₁.repr x = v₂.repr (f x)
> ```
>
> 这些等式表达了不同表示之间的确切关系。源码把结果写在更一般的交换半环与具有有限基的模上；有限维向量空间是其中一种情形。（Mathlib贡献者，无日期b）<!--ref:mathlibmatrix-->

复用依赖定义、表示和定理之间的协调，持续维护这些关系也是数学库建设的重要工作。新的研究可能暴露旧定义不便使用的地方，也可能要求更一般的引理或更清楚的理论组织。建设者需要在现有用途与后续研究的需要之间作出权衡，修订有关内容，并帮助其他参与者继续工作。Baanen等关于Mathlib维护的研究记录了这类活动，也讨论了审阅过程中交流设计经验、帮助新人参与的作用。（Baanen等，2025，第3、6—7节）<!--ref:baanen2025-->

依托Mathlib，不同的下游项目可以按各自的研究目标和建设方式继续发展。Tau Ceti以建设连贯、可复用的数学库为目标：人审定数学路线图，AI编写、维护形式代码，并按人制定的公开标准审阅提交的形式代码。Lean Pool则收纳已经完成、相对独立的形式化项目，接受人或AI编写的成果；项目要求成果通过自动检查和大语言模型审阅，并维护已接收的内容。Lean Pool目前还依赖Tau Ceti，可以直接使用其中已有的模块。（Tau Ceti项目，无日期；Ilin与Asher，无日期）<!--ref:tauceti--><!--ref:leanpool-->

这些安排使不同项目能够按照研究领域、成果形态和维护资源灵活发展，与Mathlib对通用基础的协调维护相互配合。适合广泛复用的下游成果，也可以由Mathlib贡献者进一步整理、改写，再申请合入Mathlib。公共基础的积累与专门研究的推进，由此可以相互促进。（Tau Ceti项目，无日期）<!--ref:tauceti-->

### 2. 让成果脱离产生它的特定系统

AI取得一个引理以后，后续研究者首先需要弄清它的内容、根据与用途。如果成果只保存在某次对话或某个系统的内部表示中，其他人和AI可能还要重新辨认其假设、整理证明，并确定它与自己所用数学的关系。把准确的形式陈述、可以检查的证明和明确的依赖关系公开保存下来，后来者就可以围绕同一份材料开展这些工作；将这些成果与数学库中已经整理的内容衔接起来，又使后续研究能够利用已有积累。

这种安排使数学成果能够脱离产生它的特定AI系统：后来者使用和复核成果，不必依赖原来的AI继续回答；所需的Lean、Mathlib版本及其他依赖环境，则与代码一起保存。不同参与者因而可以检查同一份材料，改进表述，将它用于自己的问题，并在发现问题以后修订它。

怎样组织这些资源，也会影响人如何思考其中的数学。选择一种定义，意味着某些关系容易表达、某些推论容易调用；从一组证明中提炼较一般的原理，可能改变后来者理解问题的方式。Avigad等据此强调，形式化工程应当留下适合后续研究的基础，并认真对待共同设计、复用与维护。按照这一目标，判断建设成效需要考察后续数学工作能够怎样开展。（Avigad等，2026，“担忧”“积极的一面”“迄今的经验”三节）<!--ref:avigadetal2026--><!--anchor:section:The concerns; The positives; Lessons so far-->

可核验的代码与供人理解的数学说明应相互补充；后者还可以记录尚未解决的问题及探索过程。

随着后续研究不断调用这些成果，我们还需要了解已有核验为信任提供了什么根据，以及这些根据应当怎样持续维护。

<!--
论证核对01：本节继承Mathlib共同体和Avigad等关于数学库协作建设与复用的论述，不宣称首次发现共同建设的价值。七位作者对低质量工程扩张的批评涉及研究成本、协作和激励，不只涉及代码是否通过检查。保存材料、推荐依赖和支持一种生产方式分别评价，见下一节；不能据开放材料的机会价值推出批量生成低质量工程值得资助。相关来源与作者既有回应见../../../inquiries/math-2-0/notes/literature/怎样形式化全部数学：共同工程的目标与建设方式.md。
-->

## 二、可信度需要持续维护

### 1. 检查证明与理解陈述

Lean能够机械检查形式证明，为研究者信赖并使用数学结果提供有力根据。研究者可以把大量检查推导的工作交给形式系统，将注意力用于数学内容和后续研究。支撑这种信任的基础仍然需要维护：内核及相关核验机制需要研究、测试和独立检查，发现的缺陷需要修补，相关的数学基础也仍需发展。（Lean开发团队，无日期b）<!--ref:leanvalidation-->

因此，本文用**可信度**来表达我们对一项成果及其核验的信任程度。它会随着已有知识和攻守双方的能力而变化：当生成者更善于利用软件漏洞、隐蔽假设或误导性的表示时，原来的检查可能不再足够；针对这些问题，修补漏洞、增加独立核验和改进数学内容审核，又能增强信任的根据。Lean官方手册也区分了查找无意造成的错误与防范有意欺骗所需的核验方式。形式证明在给定规则下是否成立有确定的标准；我们对实际软件、检查过程和数学表述的信任，则有程度之分，需要持续维护。（Lean开发团队，无日期b）<!--ref:leanvalidation-->

形式核验处理的是代码中实际表达的命题。若研究者声称证明了某个数学结论，人还需要确认代码中的定义、量词和假设是否表达了相应内容。例如，一项形式陈述可能因遗漏一类对象而比原命题更容易证明，也可能因为额外假设已经包含了原本要证明的内容而通过检查。此时需要追问的是究竟证明了什么。Lean官方手册和社区核验指南，都将这一问题与形式证明的检查分别说明。（Lean开发团队，无日期b；Lean社区，无日期a）<!--ref:leanvalidation--><!--ref:didyouproveit-->

> **选读三：费马大定理的形式陈述**
>
> Mathlib中的下面三项定义，依次给出半环上的陈述、自然数上的固定指数版本，以及完整的费马大定理陈述：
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
> 第一项中的`R`指定所谈论的对象属于什么类型，`[Semiring R]`要求它具有半环结构，从而可以使用这里的加法、乘法和乘方；`∀`表示全称量词，箭头`→`把非零条件与结论连接起来。第二项把`R`具体取为自然数`ℕ`，第三项再要求命题对所有$n\geq 3$成立。这里的`def`和`Prop`表明，代码为一个命题规定了名称和含义，尚未给出这个命题的证明。
>
> 人工审核需要读懂的正是这些内容。如果把自然数换成实数，即使$n=3$，相应陈述也不成立；如果没有非零条件，又会允许平凡解。理解这些定义，才能知道形式证明究竟需要建立哪个结论，以及它是否回答了我们关心的问题。（Mathlib贡献者，无日期a）<!--ref:mathlibflt-->

Formal Conjectures曾在审核中修订友好数的定义，具体呈现了理解数学含义怎样影响形式表达。这个基于Mathlib的项目原先允许某些数与自身构成一对，后来在审阅中补入两个数必须互异的条件，使定义与所研究的问题一致。形式检查可以准确处理一个给定的关系，研究者仍要判断这个关系是否表达了要研究的对象。（Formal Conjectures项目贡献者，2026）<!--ref:amicable2026-->

> **选读四：友好数的定义**
>
> Formal Conjectures项目最初用两个关于约数之和的等式定义友好数，后来在审阅中增加了要求两个数互异的最后一行：
>
> ```lean4
> structure IsAmicable (a b : ℕ) : Prop where
>   left : σ 1 a = a + b
>   right : σ 1 b = a + b
>   ne : a ≠ b
> ```
>
> 对正整数$a$，`σ 1 a`是其所有正约数之和，包括$a$自身；三个字段列出这个关系须满足的条件。此前没有`ne`这一条件时，完全数与自身也能构成一对。例如$6$的正约数之和是$1+2+3+6=12$，所以$(6,6)$满足原来的两个等式。若要研究是否存在无穷多对友好数，且要求每对中的两个数不同，那么允许这样的配对就改变了问题。此次修订把数学问题所需的互异条件补入项目所用的定义，后续陈述也随之调整。（Formal Conjectures项目贡献者，2026）<!--ref:amicable2026-->

人工审核的对象应当是重要数学陈述的实际含义，包括它依赖的概念、对象构造、假设及其关系。审核者可以依赖已经检查的背景数学，把证明过程的核验交给形式系统；一个辅助定义、局部命名或缩写是否需要进一步理解，则取决于它对所审陈述有什么作用。审核最终要弄清的是，结果谈论什么、在什么条件下成立，以及它怎样回答当前问题。对那些没有进入人工审核范围的辅助命题，没有必要一律另写一份自然语言解释。

这种理解可以借助自然语言说明、例子、反例和图示形成。形式代码本身表达的也是数学；遇到一个此前没有自然语言表述的新概念，人需要理解它规定了什么对象、允许哪些情形，以及它与当前研究的关系。自然语言说明随后可以帮助其他人进入同一片数学。

### 2. 审核中的理解与进一步的数学评价

理解一个定义，与判断它是否自然、重要或富有解释力，是不同的任务。Coumans与Consoli通过访谈十三位研究数学家，说明数学定义除了逻辑上的规定作用，还承担问题求解、概念组织和理论发展等功能；定义在这些活动中的不同品质，需要结合具体用途评价。（Coumans与Consoli，2023，第4节）<!--ref:coumansconsoli2023-->

这一区分有助于说明审核的范围。一个新结构可以被清楚定义，相关结果也可以得到充分检查，而它能否发展成重要理论，仍有待继续探索。理解这一结构涉及的对象、所要求的条件及其与其他概念的联系，已经构成数学上的理解。要求审核者同时说明它为什么深刻、值得推广，就会把研究价值评价加入对成果可信度的判断；而一个概念的价值可能要在后来出现新的问题和联系时才逐渐显现。

面向多个研究项目的数学库在接纳成果时，还需要考虑其他问题。研究者可能需要检查成果采用的定义是否与库中已有定义协调，判断一个结论是否具有适当的一般性，并整理证明，使后来的维护和使用更加方便。Mathlib的贡献规范明确提出了这类要求。（Lean社区，无日期b）<!--ref:mathlibcontributing--> 因而，判断某一数学陈述是否获得了可靠支持、决定它怎样进入数学库供后续项目使用，以及继续探索它的理论价值，这些活动可以相互联系，同时各有自己的目标。

AI生成的形式化材料可以在这些工作尚未全部完成时公开，供有条件的人和AI进一步检查、整理和使用。保存代码、依赖环境及其与原数学问题的对应信息，为后续检查和研究留下材料；数学库的维护者决定接纳哪些成果、推荐使用者依赖哪些成果时，则应当依据已有的检查结果和维护情况。先行公开能提供哪些机会、某项成果值得信赖到什么程度，可以分别说明。有关可靠使用与选择性消化的论证，已在另文中展开。（Yang，2026b）<!--ref:paper2-->

完成审核以后，合理信任、独立复核与后续修订仍然可以共存。一个人能够准确解释有关数学，这可以作为他具备相关理解能力的证据；共同体对既往审核工作的信赖，还涉及实际工作记录、专业交往和必要的复查。使用者也可以根据自己的需要，重新检查有关材料。这样的可信基础设施使人们能够依据现有证据继续研究，并在获得新证据、形成新认识或需求发生变化时修订判断。

在判断成果是否值得信赖的过程中，审核者也会逐渐熟悉其中的数学。比较概念、考察例子和追问假设，都可能带来值得继续研究的问题。由此产生的探索，也为研究者形成能力提供了路径。

<!--
论证核对02：人工审核的重要陈述范围承接作者第7轮修正，不恢复“审核所有定义”，也不要求逐项重建证明代码。答辩证明当前理解，不能独自证明过去认真执行程序；认真审核也不能保证没有疏漏。上述区别不扩展为具体管理设计。Coumans与Consoli研究定义实践，本文将其区分用于AI形式化审核，不把这一应用归为原文结论。
-->

## 三、在形式数学建设中形成理解与研究能力

### 1. 审核与整理怎样成为数学探索

例如，审核者在比较两个定义时，可能发现它们有不同的适用范围；追问一项证明为何需要某个假设时，又可能提出更一般的结果。这些思考可以帮助他完成审核，也为后续探索提供起点。

设想两位年轻数学家都在认真审核AI成果。一位每天需要完成大量任务，在弄清定义、陈述及其适用边界以后，就尽快转向下一项工作。另一位能够持续关注一个数学领域，比较一批结果，围绕意外发现与AI和同行展开讨论；当某个问题引起兴趣时，他有时间继续研究。两人都可能得到训练和启发，后一种经历则为把启发发展成持续探索提供了条件。他可以逐渐学会辨认问题、选择路线、判断何时需要新的概念，并在尝试中修正自己的想法。

当理解、提问、选择路线和检验想法能够这样相互接续时，以审核为起点的数学活动，就可以成为培养创造力、问题意识和研究判断力的一条完整路径。

研究者可以从一个方向明确的具体任务出发，随着认识的增长调整问题和研究兴趣。Schimank对研究议程的分析指出，研究者的选择始终与学科共同体、已有知识、个人能力和现实机会相联系。（Schimank，2025）<!--ref:schimank2025--> 审核者也可以通过研究当前任务涉及的数学工具，进入其他领域。若审核只是其整体数学活动的一部分，他还可以在审核任务之外独立探索其他问题。理解这种自主性，需要看一个人实际能够怎样开展研究，而不是仅看任务最初由谁提出。

Mathlib的审阅过程，也会促使参与者比较概念、发展数学工具。一个借助AI开展的分段线性插值形式化项目，原本服务于常微分方程的数值方法；审阅者在讨论其他用途时，提出了对更一般结论的需求，并发展出可独立使用的通用引理。值得注意的是，原先提交的插值形式化成果没有进入Mathlib，审阅中提炼出的通用引理却进入了Mathlib，并在其他问题中得到使用。对数学条件和用途的重新分析，使这部分工作延伸到了原项目之外。（Mathlib贡献者，2026）<!--ref:mathlibinterpolation2026-->

> **选读五：来自插值问题的引理**
>
> 审阅中提出的一个数学问题是：插值所用的网格为什么一定要等距？连续函数演算和其他数值方法也可能需要不等距的网格。进一步分析以后，审阅者Eric Wieser提炼出了一项不要求网格等距的通用拓扑学结果。基于Mathlib的MathlibAnnex项目后来又用它处理无限多段路径的拼接。对原有假设和用途的重新分析，由此形成了另一项研究可以直接调用的数学成果。（Mathlib贡献者，2026）<!--ref:mathlibinterpolation2026-->
>
> 插值项目审阅中提炼出的结果讨论区间族的局部有限性。下面摘录其中半开区间版本的陈述，略去证明；源码此前已经声明，指标类型`α`是有界区间有限的线性序，取值空间`X`是没有最大元或最小元的线性序空间，并配备了序拓扑：
>
> ```lean4
> theorem locallyFinite_Ico_of_tendsto {l u : α → X}
>     (hl : Tendsto l atTop atTop) (hu : Tendsto u atBot atBot) :
>     LocallyFinite (fun n => Set.Ico (l n) (u n))
> ```
>
> 取整数指标、实数端点来理解：只要$n\to+\infty$时$l_n\to+\infty$，且$n\to-\infty$时$u_n\to-\infty$，每个实数就都有一个邻域，只与区间族$[l_n,u_n)$中的有限多个成员相交。这里`Set.Ico`表示半开区间，`LocallyFinite`表示这种局部有限性。结论不要求端点等距分布。同组定理还有适用于闭区间的版本。
>
> MathlibAnnex在证明无限多段路径拼接以后仍然连续时，使用了闭区间版本。这里保留一项局部断言的证明，以便直接看到另一个项目怎样调用Mathlib中的结果：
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
> 这里使用的区间是$[n,n+1]$，`apply locallyFinite_Icc_of_tendsto`调用闭区间的通用结论，接下来的两步确认端点满足其极限条件。一旦获得这族区间的局部有限性，后续证明就能结合每一段路径的连续性及衔接条件，证明整个拼接映射连续。（Mathlib贡献者，2026）<!--ref:mathlibinterpolation2026-->

学习者同样能够参与实际的建库工作。华盛顿大学Math AI Lab的项目安排学生参加持续讨论，围绕具体数学任务协作；其中的代数几何团队说明了工作中怎样使用AI，其成果经过修改和审阅进入Mathlib。他们围绕局部环扩张中的生成元问题展开工作，还补充了关于单生成元代数的一般构造，供后续论证使用。（UW Math AI Lab，2026）<!--ref:uw2026--> 学生在解决这些问题时学习相关数学，调用已有定理，并补充新的构造；他们可以由此逐渐了解更广泛的数学，所得成果也能在入库后供他人使用。

> **选读六：局部环生成元**
>
> 这个代数几何团队研究的一个问题是：在适当条件下，局部环扩张能否由一个元素生成？下面摘录相关定理的陈述，略去证明。代码所在环境规定`R`、`S`为交换局部环，`S`是`R`上有限且忠实的代数；定理另要求该代数形式非分歧：
>
> ```lean4
> theorem exists_adjoin_eq_top [Algebra.FormallyUnramified R S] :
>     ∃ β : S, Algebra.adjoin R {β} = ⊤
> ```
>
> `Algebra.adjoin R {β} = ⊤`表示，由`R`和一个元素`β`生成的子代数就是整个`S`。证明先在剩余域扩张中找到本原元，再将它提升回原环，并利用已经建立的生成性对应完成论证。团队补充的单生成元代数通用构造，后来又用于有关最小多项式的论证。具体问题中的数学联系因而得到整理，成为Mathlib中能够继续使用的工具。（UW Math AI Lab，2026）<!--ref:uw2026-->

<!--
论证核对03：完整培养路径是作者第8—9轮明确提出的立场，条件是愿意专注、能够持续追问，并有学习与研究条件；不是“处理审核任务本身保证创造力增长”。共同工程记录说明活动可以如何接续，不是长期培养效果调查。具体讨论见../../../inquiries/math-2-0/notes/literature/共同建设怎样通向数学探索：Carleson项目与反例消化.md。
Collas（2026，§3.2.1—3.2.2）反对把学生长期限制在生成链条两端，并主张先接受传统训练，再尽早接触机器。本文同样重视研究循环与自主追问，但允许这些能力在主动审核及其引出的研究中形成，不另设必须先完成传统训练的条件。第四节采用他的理解与生态论述，不表示接受这一具体培养顺序。相关原文已在项目保存，见../../../archive/legacy/materials/ars/phase6_revision/paper-1-r2-2026-10-08/evidence-sources-final/collas2026.txt。
-->

### 2. 总结机器的解题框架，发展人的数学理论

从审核和整理中产生的问题，还可以通向对解题方法与理论结构的研究。机器与人在计算速度、试错成本和可调用的知识范围上有很大差别；适合机器的有效解题框架，未必也适合人直接掌握和运用。后续研究因而有两个彼此联系的方向：总结机器解决问题的有效框架，弄清其中的方法与结构；同时，继续发展适合人理解和运用的概念、一般原理与数学理论。AI可以参与这两方面的研究。

AI通过大量探索积累的经验，可以凝结为有效的求解方法。Ju与Dong所讨论的搜索、验证和训练循环，为这种经验积累提供了技术实例。（Ju与Dong，2026，第3.3节）<!--ref:judong2026--> 研究者可以总结这些有效做法，考察搜索、验证与训练怎样配合，以改进解决问题的工具和框架。AI也可能在众多构造之间找到联系，利用复杂的内部表示判断下一步值得尝试什么，而这些联系尚未成为人能够掌握的数学理论。随着AI探索能力的增长，有效解法的积累与人可理解理论的发展，可能以不同的速度推进。

人们也可以从这些构造、解法和规律出发，寻找更统一的概念、一般原理与理论体系。许多原本依赖特殊技巧的问题，可能因此被看成同一种结构的不同表现。即使AI已经能够高效处理这些问题，统一理论仍能改变人理解和发展数学的方式：人可以辨认不同问题为什么相关，看清原来的方法各自适用于哪里，并据此提出新的问题。AI也能够参与提出概念、比较例子和寻找解释的过程，帮助人进一步发展这些认识。

形式化Carleson定理时，参与者就遇到了数学表示的选择与证明条件相互影响的问题。这是一个建立在Mathlib之上的调和分析项目。在处理极大函数时，他们改用允许无穷值的表示，随后需要推广有关定理，使其适用于新的值域。参与者在重新分析证明时发现，其中一些代数条件可以减弱，并据此建立了更一般的结果。（Becker等，2026，第4.2.3—4.2.4节）<!--ref:carleson2026--> 为了完成形式化而进行的表示选择，促使研究者弄清证明真正依赖什么。这个项目留下的既有可调用的定理，也有对概念、条件和证明机制更清楚的认识。

> **选读七：要不要允许无穷值**
>
> Carleson项目的辅助理论需要处理Hardy–Littlewood极大函数。下面是项目冻结版本中对一个给定球族的定义：
>
> ```lean4
> @[expose] public def maximalFunction (μ : Measure X) (𝓑 : Set ι) (c : ι → X) (r : ι → ℝ) (p : ℝ)
>     (u : X → ε) (x : X) : ℝ≥0∞ :=
>   ⨆ i ∈ 𝓑, (ball (c i) (r i)).indicator (x := x)
>     fun _ ↦ (⨍⁻ y in ball (c i) (r i), ‖u y‖ₑ ^ p ∂μ) ^ p⁻¹
> ```
>
> 把`u`取为实值函数、`p`取为$1$来看，这个定义在包含点`x`的各个球上计算$|u|$的平均值，再取上确界；`c`、`r`给出球心和半径，`μ`是测度，`⨆`表示取上确界。值得留意的是返回类型`ℝ≥0∞`：它允许非负实数和无穷值，因而不必在定义时就保证所得上确界处处有限。项目另在相应的可积性和测度条件下证明几乎处处有限。
>
> 项目原来的蓝图曾通过限制球族等办法维持实值表示，改用允许无穷值的表示以后，就需要使插值定理适用于新的值域。参与者重新分析证明，发现代数结构方面的条件可以减弱：算子所作用的函数需要能够相加，算子也需要满足相应的次可加估计；但这些函数的取值空间不必有减法，算子也不必具有标量齐次性。他们据此建立了更一般的插值定理，并把它实际用于极大函数的估计。（Becker等，2026，第4.2.3—4.2.4节）<!--ref:carleson2026-->

Avigad早已追问，一个定理有了证明以后，为什么仍值得寻找新证明，以及某些概念为什么能使原本难以推进的数学研究取得进展。他把这些问题与人开展数学活动的能力联系起来，并进一步分析了形式化中的证明重组、数学库整理和概念设计在人形成理解的过程中发挥什么作用。（Avigad，2010，第2、4节；2023，第3、6—8、11节）<!--ref:avigad2010--><!--ref:avigad2023--> 因而，在可靠结果的基础上继续发展适合人理解的数学，本身就是数学发展的一部分；Math 2.0使这项工作可以借助新的工具，并面对更丰富的探索材料。

对理论不同方面的理解，也可以有不同的进展。一个一般原理可能已有可靠证明，人也已经理解它的概念和陈述，能够用它统一解释许多特殊构造，却尚未看清其证明为什么成功。他已经理解这个原理怎样在理论中起作用，这可以称为功能理解；对证明机制的理解则仍可继续发展。研究者后来理解了这一证明，也可以继续依赖其他尚未完全消化的可靠定理。关于这两类理解及其与认知依赖的关系，已有更详细的讨论。（Yang，2026b）<!--ref:paper2--> 公开的形式数学库保存了相关定义、定理及其依赖关系，研究者可以据此选择自己要进一步理解的部分，并在探索时调用其他已经核验的结论。

探索也不必每次都直接得到统一理论。通过比较例子、改变假设和考察边界，人可能先取得局部而有内容的认识，再据此选择下一步问题。Avigad关于数学理解多样性的讨论提醒我们，概念方法、计算方法及其结合可以支持不同形式的数学认识，其价值需要联系实际开展的活动来说明。（Avigad，2022，第5—6节）<!--ref:avigad2022--> 形式数学库既可以保存一般定理，也可以保存具体构造和反例，供人比较、解释并继续研究。

对反例的分析，可以使人看清原先不易察觉的条件差别。建立在Mathlib之上的等式理论项目，研究一个集合上的二元运算可以满足哪些恒等式，以及不同恒等式之间的蕴含关系。其中两条规律在有限集合上具有蕴含关系，在无限集合上却有反例。项目报告进一步解释了有限与无限情形的差别，将它联系到一个熟悉的事实：有限集合到自身的单射必为满射，无限集合上却未必如此。（Bolan等，2025，第5.2节）<!--ref:etp2025-->

> **选读八：有限与无限**
>
> 等式理论项目中编号为1117和2441的两条规律分别是
>
> $$
> x=y\diamond\bigl((y\diamond(x\diamond z))\diamond z\bigr),\qquad
> x=\bigl(x\diamond((x\diamond x)\diamond x)\bigr)\diamond x.
> $$
>
> 两式都要求对集合中任意相应元素成立。在有限集合上，第一式能够推出第二式；一般情形却不成立。项目在整数上定义了下面的运算，作为反例：
>
> ```lean4
> def op (a b : ℤ) : ℤ := 2 * a - b / 2
> ```
>
> 这个运算是$a\diamond b=2a-\lfloor b/2\rfloor$。它满足第一条规律，而取$x=1$就能反驳第二条。项目据此证明下面的结论，这里只摘录陈述；`Magma`表示配备了一个二元运算的类型，两个`Equation`名称对应上述两式：
>
> ```lean4
> theorem _root_.Equation1117_not_implies_Equation2441 : ∃ (G : Type) (_ : Magma G), Equation1117 G ∧ ¬ Equation2441 G
> ```
>
> 为什么有限情形不同？第一条规律对左右乘法映射施加了约束，从中可以推出某些映射是单射、另一些是满射。在有限集合上，单射与满射的等价关系使这些约束变得更强，从而可以推出第二条规律。上面的整数构造则利用了无限集合上单射与满射未必等价的特点。（Bolan等，2025，第5.2节；等式理论项目贡献者，无日期）<!--ref:etp2025--><!--ref:etpcode-->

理解有限与无限情形的差别以后，研究者就会知道：在这项研究中，无论在多大的有限集合上搜索，都不可能找到反例，必须转向无限对象。这种认识能够直接改变后续搜索的方向。

<!--
论证核对04：这里“寻找理论根基”的对象是机器所得构造、解法和规律所涉及的数学结构。研究AI搜索经验本身也可以形成真正的数学理论，证明复杂性就是现成参照；两者并不互相排斥，但不以彼此为目的，见../../../inquiries/math-2-0/notes/arguments/理论重构与解题能力的分离.md。正文没有把机器可用的内部关系一概称作数学理论，也没有断言人未找到概念便证明不存在人可理解的理论。
AI能够提出概念、解释和理论；支持人的理解不依靠预先划出一组永远属于人的工序。功能理解与机制理解指向不同内容，不是相互替代的两级资格。作者所谓“一半的理论根基”不作数量比例解释，因此正文直接说明两种进展。
-->

### 3. 公开的数学材料与不同的理解路径

同一份公开的数学材料，可以支持不同的人形成各有侧重的理解，并选择各自的研究问题。有人需要弄清某个定理的适用条件，有人想追究证明的关键想法，有人则试图减弱假设或推广结论。AI可以提供针对性的解释，公开保存的定义、命题和证明则为他们的讨论提供参照。

多人协作编写的数学文献中，已经有让读者按需要选择学习路径的实例。Stacks Project把定义、证明和引用关系组织为持续发展的开放教材与参考资料，允许读者从需要的结果出发，顺着相关内容之间的联系，阅读自己需要的部分。借助这类材料，人既能学习已有数学，也能研究有关结论的成立条件及这些知识的组织方式。（The Stacks Project Authors，无日期；de Jong，2010）<!--ref:stacks--><!--ref:dejong2010--> 有了AI，读者还可以沿着这些联系获得针对性的说明、提出新的问题，再回到有关定义和证明中检验自己的理解。

个人形成的认识又可以用来改进这些公开材料。新的例子、更合适的表述、对证明的解释和进一步的数学结果，都可以帮助其他人进入相关研究。不同的人掌握不同部分，借助这些材料、工具和相互交流，把各自的理解联系起来，就能够开展远超任何个人知识范围的数学活动；研究者也可以在参与协作项目的过程中形成新的问题，在项目之外继续研究。

参与者形成了怎样的理解，需要结合这些实际活动来判断。大量使用AI，可以伴随深入的概念比较与自主追问；频繁操作也可能主要是在维持工具运行。在这两种情形下，形式数学库中的内容都可能增加，参与者的收获却可能不同。因此，积累开放的数学成果与支持人的学习和探索，需要分别说明目标，再考察怎样让它们相互促进。

## 四、公共价值与持续支持

### 1. 开放数学资源的积累与人的能力发展

前面主要从数学研究内部讨论形式成果的复用和理解。这里用一个算法验证的实例，考察公共数学基础怎样进入不同机构的实际工作，再讨论这些收益为何未必会转化为长期建设与培养所需的支持。

SampCert展示了Mathlib中的基础数学怎样用于算法验证。这个基于Mathlib的项目研究差分隐私算法的形式验证：向查询结果加入适当的随机噪声，可以限制某一个人的数据变化对输出分布的影响，从而提供隐私保证。项目为此需要比较两个离散高斯分布，并在有关证明中用到了Mathlib的泊松求和公式。研究者利用Mathlib中的分析学，检查通用定理在当前问题中的适用条件，再把关于分布的数学结论与采样程序联系起来。（de Medeiros等，2025；SampCert贡献者，无日期）<!--ref:sampcert2025--><!--ref:sampcertcode-->

> **选读九：隐私算法**
>
> SampCert首先定义高斯函数，再用整数点上的求和作归一化：
>
> ```lean4
> def gauss_term_ℝ (σ μ : ℝ) (x : ℝ) : ℝ :=
>   Real.exp ((-(x - μ)^2) / (2 * σ^2))
>
> def discrete_gaussian (σ μ : ℝ) (x : ℝ) : ℝ :=
>   gauss_term_ℝ σ μ x / ∑' x : ℤ, gauss_term_ℝ σ μ x
> ```
>
> `∑'`表示无穷求和。虽然函数写成了实数变量的形式，把它用于整数输出时，就得到离散高斯的概率质量函数。设两个分布具有相同的尺度参数$\sigma\ne0$，中心$\mu,\nu$是整数，记它们的概率质量函数为$P$、$Q$。用$D_\alpha$表示阶数$\alpha>1$的Rényi散度，即
>
> $$
> D_\alpha(P\Vert Q)=\frac{1}{\alpha-1}\log\sum_{n\in\mathbb Z}P(n)^\alpha Q(n)^{1-\alpha}.
> $$
>
> 这一量衡量两个输出分布的差异。项目中的以下定理给出了上界，这里只摘录陈述：
>
> ```lean4
> theorem Renyi_divergence_bound_pre {σ α : ℝ} (h : σ ≠ 0) (h' : 1 < α) (μ ν : ℤ)   :
>   RenyiDivergence' (fun (x : ℤ) => discrete_gaussian σ μ x)
>                   (fun (x : ℤ) => discrete_gaussian σ ν x)
>                   α ≤ α * (((μ - ν) : ℤ)^2 / (2 * σ^2))
> ```
>
> 这个上界是$\alpha(\mu-\nu)^2/(2\sigma^2)$。当相邻数据集使一个整数值查询的结果变化不超过给定界限时，往结果中加入这样的噪声，就能用此上界约束输出分布随数据变化的程度。这构成该类隐私保证的数学依据。（de Medeiros等，2025；SampCert贡献者，无日期）<!--ref:sampcert2025--><!--ref:sampcertcode-->
>
> 证明这个上界需要用到Mathlib中更深的分析学。将离散高斯分布的表达式代入散度公式，并对指数中的二次式配方以后，会出现一般的实数中心，而不再只是整数中心；研究者因此需要比较中心平移前后的高斯级数。下面保留同一项目中一段完整的短证明，以展示它怎样调用Mathlib中的泊松求和公式：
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
> `gauss_term_ℂ`是高斯函数的复值表示，`𝓕`是傅里叶变换。前几行调用有关高斯函数及其傅里叶变换衰减性质的结果，随后调用`Real.tsum_eq_tsum_fourier_of_rpow_decay`，即符合这些衰减条件时的泊松求和公式。由此得到的高斯级数比较结果，用于证明前面的散度界；项目又证明了采样程序的输出与这个数学分布相符。Mathlib提供的通用定理与SampCert对条件、分布和程序的论证，由此衔接起来。（SampCert贡献者，无日期）<!--ref:sampcertcode-->

Mathlib积累的基础数学，由此进入SampCert对算法的形式验证，成为库外研究与技术工作可以利用的公共资源。

参与者对有关数学的理解，使他们能够实际检查和修订这些成果。研究者可以辨认出某项陈述没有回答原问题，发现两个项目使用的概念存在差别，或者提出更合适的表示，再与同行合作、借助工具将疑问推进到有根据的判断。他们围绕明确的数学对象讨论不同意见，并通过新的论证和核验影响后续工作，使修订成为现实。

这与可修订的认知控制相联系：社会在依赖机器知识时，仍然需要能够提出有内容的异议、形成替代方案并改变行动方向。公开保存、可以独立检查的定义、定理和证明，使来自不同机构和研究背景的人能够借助工具形成自己的判断，提出自己的问题，而不必把理解、检查和修订全部交给最初提供结果的系统。（Yang，2026a）<!--ref:paper1-->

这些能力还需要在新的参与者身上不断形成。Collas指出，定理和证明可以保存、传递，读者理解它们的能力却需要经由学习和实践重新形成；这种能力正是在写作、参加研讨班和审阅等活动中逐渐形成的。（Collas，2026，第1.3节）<!--ref:collas2026--> 形式数学库中的代码可以被程序直接调用，但要使其中的数学也成为人能够掌握的知识，学习者仍需理解有关概念，比较例子，并在使用和讨论中弄清这些成果与其他数学的联系。他们由此取得的认识，又可以帮助后来的人继续学习和研究。

Toivanen从知识吸收的角度提出了相关的公共支持理由。他认为，要形成吸收前沿知识并向学生传递这种知识的能力，研究者需要亲自尝试前沿研究；即使某次尝试没有成功推进知识前沿，它也可能通过提高理解、辨认和传递知识的能力发挥公共作用。（Toivanen，2026，第3.2节）<!--ref:toivanen2026--> 这一论证把能力的形成过程纳入资助目标。对于Math 2.0，值得具体考察的正是前文所述的活动：参与者能否从审核、整理和学习中提出问题，进入概念与理论的探索，并把所得认识用于进一步的数学工作。

亲自追求真理和理解数学，也是一种值得延续的文化实践。人可以从好奇出发，逐渐找到愿意长期研究的问题，在与他人的讨论和探索中发展自己的认识。这些经历构成参与者所珍视的数学生活，也为支持人的数学活动提供了补充理由。

<!--
论证核对05：Toivanen把尝试前沿研究视为前沿吸收能力的必要条件，不是仅要求接触文献，也没有直接验证AI审核或建库的培养效果。本文采用研究、吸收和传递能力之间的联系，再按实际活动讨论新的路径。AI是否改变原有必要条件，保持开放；不借Toivanen把某个任务名称自动等同于前沿研究。原文第3.2节本轮复读依据为../../../archive/legacy/materials/ars/phase6_revision/paper-1-r2-2026-10-08/evidence-sources-final/toivanen2026.txt。
-->

### 2. 让学习与探索能够持续

开放的形式数学库可以使许多使用者受益，建设它的人却未必因此获得继续从事数学的条件。Harris讨论形式化时，借音乐数字化提出了一个值得认真对待的反问：技术能够扩大成果的传播范围和用途，但相关领域的工作者是否仍能持续开展自己珍视的工作？（Harris，2024）<!--ref:harris2024--> 在数学中，更强的基础设施可以帮助AI开发者和成果使用者，而人的学习、理解和自主探索仍可能缺少时间与支持。

回应这一问题，需要把人的成长直接列入支持目标。一个项目可以借助AI迅速扩充数学库；一个年轻人则需要有时间认识数学对象，经历尝试与困惑，逐渐形成自己的问题意识。工具能够提供更好的解释、例子和反馈，参与者也需要连续的学习时间与专业交流，才能把这些帮助用于自己的探索。

要让人能够把数学工作作为长期职业，还需要相应的收入和研究条件。开放文献、AI辅助和可直接调用的形式数学库能够降低某些学习与研究成本，愿意投入的人仍然需要解决谋生问题。稳定岗位提供工资、研究时间和基本工作条件，可以使学习、探索和维护数学库成为持续的职业活动。职业支持的一项理由正在于此：社会不仅需要保存数学成果，也需要让人有时间实际掌握、发展和传授相关数学。（Yang，2026a）<!--ref:paper1-->

学术认可和实际回报，也会影响研究者是否愿意持续参与。贡献记录、同行认可与职位、经费等实际回报需要区分；参与收益、投入成本和其他机会，会影响研究者的选择。兴趣和成就感可以使人愿意投入；如果理解数学和建设数学库的工作长期得不到相称的认可与回报，参与又意味着承担过重的生活负担、投入资源或放弃其他重要机会，人就可能减少投入。形式数学建设因而也需要让这些工作获得可信的学术认可，并使这些认可在决定资助和职业待遇的评价中得到考虑。（Yang，2026c）<!--ref:paper3-->

支持还应当覆盖能力尚在形成的阶段。大学、研究机构和形式化项目需要在年轻人学习与探索时就提供培养条件，不能等到他们已经具备成熟研究能力、能够迅速交付成果以后才开始投入。

资助和培养可以采用不同安排。一种是在形式数学建设项目中安排学习和研究，让年轻人参与真实任务，通过审阅意见和专业合作逐渐形成能力。他们的探索也可能改进库中的定义、定理和解释。这种安排能够利用项目已有的问题和合作条件，但指导新人、允许他们追问暂时无助于交付的问题，都需要额外时间；项目若只重视建设进度，就容易挤压这些学习和探索机会。

另一种是分别支持数学库建设与人的学习研究：建设团队按项目需要推进工作，大学或资助机构另行支持研究者利用已有形式成果学习、比较方法和探索自己的问题。这样更容易容纳不同的学习节奏和研究兴趣，也不要求每段学习立即为建库作出贡献；不过，仍需有人帮助选择适合学习者的问题、提供专业反馈并建立合作联系，不能假定代码公开以后这些条件就会自行具备。

资助机构、大学和项目负责人需要根据具体数学任务、培养需要和参与者的意愿选择合适的安排，并随着AI能力和学习工具的发展作出调整。

<!--
论证核对06：Harris的反对直接影响本文对支持目标的区分，所以进入正文。音乐类比不作为数学必然受损的经验预测，对资助者动机的推测不采用。支持人的目标落在实际能力、学习与研究条件上，不据此保护任何既有岗位或机构，也不推算未来岗位规模。共同建设与分别支持只作简要比较，不制造二择一的制度难题。

两种培养安排可能依赖同一批审阅者、指导者和维护者。另行提供学习经费可以缓解学习者的生活与时间约束，但反馈和维护仍需专业人员投入；支持这些人员又可能同时改善多名学习者的条件。前文对额外时间和专业反馈的要求，应包括这种共享条件。第三篇的参与、交付与累积支持模型帮助辨认这些条件，不足以估计它们的实际强度。来源：Mathlib Initiative路线图D1（https://mathlib-initiative.org/roadmap/）及Mathlib's values的审阅说明（https://leanprover-community.github.io/contribute/values.html），本轮模型席于2026年10月25日定点核读；机构自述不作为普遍短缺的测量。
-->

### 3. 不同支持方式怎样服务于同一项事业

形式数学领域已有同一项目得到不同来源支持的实践。Formalising Fermat获得英国工程与自然科学研究理事会的多年资助，由大学组织研究与教学合作，相关工作坊又得到企业赞助，并汇集数学、Lean和自动形式化方面的专长。（UKRI，2026；Buzzard，2026a，2026b）<!--ref:ukrifermat--><!--ref:buzzard2026workshop--><!--ref:buzzard2026reflection--> 持续的研究时间、专业讲授、集中合作和使用工具的机会，可以通过不同安排提供，共同支持同一项数学事业。

受益于开放数学资源的机构，也可以把支持公共建设作为推进自身研究的一种方式。非营利研究组织Resolution宣布资助Formal Commons时，明确说明这项建设预计有助于其自身的自动形式化研究。（Brewer，2026）<!--ref:brewer2026--> 这样的投入既服务于资助者自己的任务，也能帮助其他使用者。大学、企业、基金会与自愿参与者可以出于不同动机，以不同方式参与建设。

进一步讨论公共资助，需要考察这些安排持续提供了什么。一个研究团队可能愿意把解决自身问题时取得的成果公开；但将有关定义、定理和证明整理成多个项目都能使用的数学库、处理后续使用中的问题，并长期培养新的建设者，可能超出原项目的任务。这些工作可以由有关机构和研究团队合作承担，也可以成为公共或慈善支持的目标。比较这些安排时，应当考察它们实际怎样改善数学工作和参与条件。

人的理解与培养同样可以成为直接的公共资助目标。某个机构使用形式数学库，可能只需要取得一项经过核验的结论；长期资助他人理解相关数学、培养下一代，未必能给这个机构带来足够的回报。因此，有人需要使用数学库，并不能保证这些培养和研究活动也会得到支持。社会如果重视可修订的认知控制、知识吸收和人类数学活动的延续，就有理由直接支持这些能力的形成，而不必把有助于完成某个出资者的当前任务作为每次资助的条件。公共财政能够在这里提供较稳定的条件，使具有不同目标的研究和长期培养都有发展空间。

这种公共承担应当处在多中心的研究生态中。企业和基金会能够提出问题、支持工具开发和开放数学库建设，大学和公共研究机构可以组织长期研究与培养，自愿参与者也可以依照自己的兴趣作出贡献。公共财政应当使研究者保有不依赖某个具体出资者的研究机会；多种资金来源和合作关系，又有助于限制公共资助者对研究议程的单方面支配。这些支持安排的目标，是让研究者有更多选择、退出和转向的机会，使数学共同体保有多种探索路径。

评价这些安排，需要比较它们给形式数学建设和人的研究活动提供了什么。公共支持可以用于跨项目的数学库维护和长期培养，也可能受到政治干预、低效安排或路径依赖的影响；私人资助者和合作各方有各自的投入动力，也会受到各自目标和时间跨度的限制。选择哪一种安排，应当围绕开放数学库能否持续维护和发展、人的能力能否形成和延续，以及参与者是否保有实际探索空间来判断。同一项数学事业可以采用不同的支持方式，公共目标则为这种比较提供方向。

<!--
论证核对07：受益者投入使“收益不能独占，所以私人不会投入”的推论不成立。本文保留公共、私人、慈善和合作机制的比较，不把“私人优先、公共补缺”当作规范前提，也不由一项公告推断全部公共需要已满足。Resolution是非营利研究组织；公告未独自证明合同及拨付均已完成，正文只采用宣布资助及其所述动机。公共财政的角色承接作者关于多中心生态的回答，不把政府、企业或专业圈子中的任何一方视为天然中立。

Chu（2026）从数学劳动与AI发展的关系提出了进一步的反对。评价具体建设与合作方式时，还应考察：形式数学资源增强自动化能力以后，会怎样反过来改变人的研究机会、合作条件和可选择的数学生活。项目内的学习收益与共同体层面的长期条件可能不同步；资金来源增加，也只有在提供真实的研究选择时才有助于多中心目标。本小节关于能力延续和实际探索空间的比较标准同样适用于这些反馈。这里保留需要检验的机制，不采用原文对行业后果的全称判断，也不据一项可能的不利作用判定所有开放建设应当停止。来源：Tasmin Chu, “The AI Dissenter Viewpoint,” 2026年8月9日，https://proofsandprompts.com/2026/08/09/the-ai-dissenter-viewpoint/；本轮指定席于2026年10月25日完整阅读主文及14条脚注。
-->

## 五、结语：新的数学生活

数学专业的学生和青年研究者已经在面对这些变化。准备申请博士的Pongnakintr担心，机器能够迅速取得成果以后，原先的研究计划和能力证明还具有怎样的意义；Hollom则从自己申请岗位和阐释数学成果的经历出发，追问数学理解能否获得相应的职业承认。（Pongnakintr，2026；Hollom，2026）<!--ref:pongnakintr2026--><!--ref:hollom2026--> 他们需要在变化之中决定怎样学习、研究什么，以及是否愿意把数学作为自己的职业。

建设可信基础设施，为回应这些问题提供了一个值得争取的方向。即使一个问题已经被AI或他人解决，学习者仍然可以利用已有成果比较解法、辨认条件、重组理论，或者提出新的问题。在培养过程中评价学生时，应当认真对待他们通过这些活动获得的能力；如果他们的工作有助于他人理解数学、开展研究和建设数学库，这些贡献也应当获得相应的学术认可。

一位匿名博士生在《谁会成为Math 2.0的新数学家？》中提出了更深一层的追问：今天成熟数学家在有效使用AI时所依靠的判断力从何而来，下一代又能否获得形成这种判断力的经历？（匿名作者，2026）<!--ref:anonymous2026--> 前文所讨论的主动审核、概念比较和理论探索，提供了一条可能的培养路径。年轻人围绕真实的数学问题，在专业交流和自主追问中练习选择研究路线、检验自己的想法，逐渐形成判断力。

这条路径需要实际条件。生活支持、连续的学习与研究时间、专业反馈和合作机会，都影响一个年轻人能否把兴趣发展为长期工作。对理解数学、建设数学库这些工作的赞赏，也需要体现在决定资助、聘任和工作条件的评价中。建设Math 2.0的可信基础设施，因此是一项既要积累数学成果、又要为后来者提供成长条件的共同事业。

不同的人仍可能向往不同的数学生活。有人喜欢Lean的严谨，有人更愿意借助自然语言、图形与直觉探索；有人乐于整理机器成果，也有人特别珍惜在不知道答案时独自寻找证明的经历。答案公开以后，原先的探索体验难以完整重现，新的活动也未必具有同样的吸引力。共同体应当正视这些变化，为不同的研究方式留下空间，并尊重个人了解变化以后所作的选择。

以Lean提供可核验的形式基础，以Mathlib维持可复用的公共数学核心，再由不同定位的下游项目积累、整理和传播成果，可以为Math 2.0建设开放、能够持续扩展的基础设施。围绕形式系统的数学基础、库中概念与定理的组织，以及专门理论的形式化，都可以继续开展数学研究。在这些工程之外，人也可以继续用自然语言、图形和直觉研究数学。可信的形式数学库能够支持人和AI继续获得知识，愿意投入的人则可以借助其中的定义、证明和相关说明理解数学、提出问题并发展自己的理论。支持这项事业，所要延续的正是这样一种数学生活：人有机会亲自追求真理，也有条件参与决定数学今后怎样发展。

<!--
结尾核对：来源与作者取舍见../../paper-3/notes/literature/数学专业学生的焦虑与credit制度：资料与立场核对.md、../../../inquiries/math-2-0/notes/literature/Math 2.0的新数学家：对10月20日文章的回应.md，以及研讨第8—15轮。个案不代表焦虑发生率；Pongnakintr的假设不写成实际退学，Hollom的申请计划变化不写成失去岗位。本文不提出学位、招聘或出版排期的具体规则，不预测岗位规模，不保证个人职业结果。介绍性文章另以学生焦虑为叙述入口，不从本结语机械扩写或从全文缩写。
-->

## 致谢

本文及其前期研究使用了Academic Research Skills（ARS）及其Codex适配版[ARS-Codex](https://github.com/Imbad0202/academic-research-skills-codex)，借助其中的工作流开展文献检索与核查、概念澄清、苏格拉底式讨论、论证分析和写作。感谢项目开发者与维护者提供的工具与方法支持。本文采用AI辅助写作，研究立场与实质取舍由作者决定，文中观点及可能的错误由作者负责。

## 参考文献

外文文献的中文题名和正文引述均为中文转述或翻译。持续更新的文档按实际查阅时间注明；预印本按实际使用的版本引用。

<!--代码核对：代码摘自公开项目，具体省略及适用环境见配文和本轮来源记录；片段不是可以依次拼接运行的独立程序。本轮核对了代码文本、数学条件与实际调用，没有在本地重新编译这些项目。-->

- Avigad, J.（2010）。《理解、形式验证与数学哲学》（Understanding, formal verification, and the philosophy of mathematics）。2010年8月23日作者稿；本文按节号引用。[作者稿](https://www.andrew.cmu.edu/user/avigad/Papers/understanding2.pdf)。<!--bib:avigad2010-->
- Avigad, J.（2022）。《数学理解的多种形式》（Varieties of mathematical understanding）。*Bulletin of the American Mathematical Society*, 59, 99–117。[DOI](https://doi.org/10.1090/bull/1726)；[作者文本](https://arxiv.org/html/2310.20100v1)。<!--bib:avigad2022-->
- Avigad, J.（2023）。《数学与形式化转向》（Mathematics and the formal turn）。arXiv:2311.00007v1。期刊版2024年发表于*Bulletin of the American Mathematical Society*, 61, 225–240；本文采用预印本v1的节号。[所引版本](https://arxiv.org/html/2311.00007v1)；[期刊DOI](https://doi.org/10.1090/bull/1832)。<!--bib:avigad2023-->
- Avigad, J., Buzzard, K., Commelin, J., Degenne, R., Morrison, K., Nash, O., & Topaz, A.（2026年10月16日）。《怎样形式化全部数学》（How to formalize all of mathematics）。*Xena*。[原文](https://xenaproject.wordpress.com/2026/10/16/how-to-formalize-all-of-mathematics/)。<!--bib:avigadetal2026-->
- Baanen, Anne, Matthew Robert Ballard, Johan Commelin, Bryan Gin-ge Chen, Michael Rothgang, & Damiano Testa.（2025）。《Mathlib的成长：维护大型数学库》（Growing Mathlib: maintenance of a large scale mathematical library）。arXiv:2508.21593v2，10月7日修订。[所引版本](https://arxiv.org/html/2508.21593v2)。<!--bib:baanen2025-->
- Becker, L., 等。（2026）。《用Lean形式化Carleson定理》（Formalizing Carleson’s Theorem in Lean）。arXiv:2609.31334v1。[所引版本](https://arxiv.org/html/2609.31334v1)；[冻结版本的极大函数代码](https://github.com/fpvandoorn/carleson/blob/AFM-frozen/Carleson/ToMathlib/HardyLittlewood.lean)；[同版本的插值定理](https://github.com/fpvandoorn/carleson/blob/AFM-frozen/Carleson/ToMathlib/RealInterpolation/Main.lean)。<!--bib:carleson2026-->
- Bolan, M., 等。（2025）。《等式理论项目：推进大规模数学协作研究》（The Equational Theories Project: Advancing Collaborative Mathematical Research at Scale）。arXiv:2512.07087v2，12月16日修订。[所引版本](https://arxiv.org/html/2512.07087v2)。<!--bib:etp2025-->
- Brewer, W.（2026年10月13日）。《Resolution向Mathlib的Formal Commons提供100万美元资助》（Resolution Grants \$1M to Mathlib’s Formal Commons）。*Resolution*。[资助公告](https://resolution.org/post/formal-commons-grant)。<!--bib:brewer2026-->
- Buzzard, K.（2026a，5月15日）。《费马大定理形式化工作坊》（Formalizing Fermat workshop）。*Xena*。[原文](https://xenaproject.wordpress.com/2026/05/15/formalizing-fermat-workshop/)。<!--bib:buzzard2026workshop-->
- Buzzard, K.（2026b，7月20日）。《人类数学家在寻找反例方面正被赶超》（Human mathematicians are being outcounterexampled）。*Xena*。本文使用其中对工作坊及支持安排的回顾。[原文](https://xenaproject.wordpress.com/2026/07/20/human-mathematicians-are-being-outcounterexampled/)。<!--bib:buzzard2026reflection-->
- Collas, B.（2026）。《AI时代的基础数学：成果残余、探索历程与生态》（Fundamental Mathematics in the Age of AI: The Residue, the Journey, and the Ecology）。arXiv:2608.12816v2。[所引版本](https://arxiv.org/pdf/2608.12816v2)。<!--bib:collas2026-->
- Coumans, V. J. W., & Consoli, L.（2023）。《实践中的定义：一项访谈研究》（Definitions in practice: An interview study）。*Synthese*, 202, Article 23。[DOI及原文](https://doi.org/10.1007/s11229-023-04240-0)。<!--bib:coumansconsoli2023-->
- de Jong, A. J.（2010年9月19日）。《Stacks Project是什么？》（What is the stacks project?）。*Stacks Project Blog*。[原文](https://www.math.columbia.edu/~dejong/wordpress/?p=866)。<!--bib:dejong2010-->
- de Medeiros, M., 等。（2025）。《经过验证的差分隐私基础》（Verified Foundations for Differential Privacy）。*Proceedings of the ACM on Programming Languages*, 9(PLDI), Article 191。本文采用arXiv:2412.01671v3，4月29日修订。[DOI](https://doi.org/10.1145/3729294)；[所引版本](https://arxiv.org/html/2412.01671v3)。<!--bib:sampcert2025-->
- Formal Conjectures项目贡献者。（2026）。友好数定义及相关问题的修订［源码与审阅记录］。[PR #5483](https://github.com/google-deepmind/formal-conjectures/pull/5483)；[友好数定义源码](https://github.com/google-deepmind/formal-conjectures/blob/main/FormalConjecturesForMathlib/NumberTheory/Amicable.lean)。2026年10月25日核查。<!--bib:amicable2026-->
- Harris, M.（2024年2月14日）。《凯文的全合成器电子乐队翻奏安德鲁的热门作品》，第二篇，副标题《Lean会理解什么？》（Kevin’s all-synth techno band covers Andrew’s greatest hit; What will Lean understand?）。*Silicon Reckoner*。[原文](https://siliconreckoner.substack.com/p/kevins-all-synth-techno-band-covers-f73)。<!--bib:harris2024-->
- Hollom, L.（2026年10月10日）。《未来三年，你将取得什么成果？》（What will you achieve in the next three years?）。*Proofs and Prompts*。采用正文及作者同日更新。[原文及评论](https://proofsandprompts.com/2026/10/10/what-will-you-achieve-in-the-next-three-years/)。<!--bib:hollom2026-->
- Ilin, V., & Asher, J.（无日期）。Lean Pool［项目README及贡献说明］。采用2026年10月22日提交版本，10月26日查阅。[项目说明](https://github.com/LeanPool/lean-pool/blob/edbe5bd56f476cc2965564676b66199f281ab714/README.md)；[贡献与接收规则](https://github.com/LeanPool/lean-pool/blob/edbe5bd56f476cc2965564676b66199f281ab714/CONTRIBUTING.md)。<!--bib:leanpool-->
- Ju, H., & Dong, B.（2026）。《AI用于数学：进展、挑战与前景》（AI for Mathematics: Progress, Challenges, and Prospects）。arXiv:2601.13209v4，2月6日修订。[所引版本](https://arxiv.org/html/2601.13209v4)。<!--bib:judong2026-->
- Lean开发团队。（无日期a）。自然数类型及运算定义［源码］与《自然数》（Natural Numbers）文档。2026年10月25日查阅。[`Init/Prelude.lean`](https://github.com/leanprover/lean4/blob/master/src/Init/Prelude.lean)；[官方文档](https://lean-lang.org/doc/reference/latest/Basic-Types/Natural-Numbers/)。<!--bib:leannat-->
- Lean开发团队。（无日期b）。《验证Lean证明》（Validating a Lean Proof）。*The Lean Language Reference*。2026年10月25日查阅。[官方文档](https://lean-lang.org/doc/reference/latest/ValidatingProofs/)。<!--bib:leanvalidation-->
- Lean社区。（无日期a）。《你真的证明了它吗？》（Did you prove it?）。2026年10月查阅。[核验指南](https://leanprover-community.github.io/did_you_prove_it.html)。<!--bib:didyouproveit-->
- Lean社区。（无日期b）。《向Mathlib贡献》（Contributing to mathlib）。2026年10月查阅。[贡献规范](https://leanprover-community.github.io/contribute/index.html)。<!--bib:mathlibcontributing-->
- Marwaha, K.（2026年10月23日）。《迈向世界数学共享资源》（Towards a world mathematical commons）。*Proofs and Prompts*。[原文](https://proofsandprompts.com/2026/10/23/towards-a-world-mathematical-commons/)。<!--bib:marwaha2026-->
- Mathlib贡献者。（无日期a）。费马大定理的基本定义与性质［源码］。2026年10月25日查阅。[`Mathlib/NumberTheory/FLT/Basic.lean`](https://github.com/leanprover-community/mathlib4/blob/master/Mathlib/NumberTheory/FLT/Basic.lean)。<!--bib:mathlibflt-->
- Mathlib贡献者。（无日期b）。线性映射与矩阵的对应［源码］。2026年10月25日查阅。[`Mathlib/LinearAlgebra/Matrix/ToLin.lean`](https://github.com/leanprover-community/mathlib4/blob/master/Mathlib/LinearAlgebra/Matrix/ToLin.lean)。<!--bib:mathlibmatrix-->
- Mathlib贡献者。（2026）。分段线性插值形式化及其审阅、通用引理和后续使用［协作记录与源码］。[原提交#35753](https://github.com/leanprover-community/mathlib4/pull/35753)；[通用引理#38091](https://github.com/leanprover-community/mathlib4/pull/38091)；[区间族局部有限性源码](https://github.com/leanprover-community/mathlib4/blob/master/Mathlib/Topology/Order/AtTopBotIxx.lean)；[周期格点构造中的使用](https://github.com/openai/math/blob/main/lean/OAI/Analysis/PeriodicLattice/Profiles.lean)；[路径拼接中的使用](https://github.com/r-tanaka-math/mathlib-annex/blob/main/MathlibAnnex/Topology/InfinitePath.lean)。2026年10月25日核查。<!--bib:mathlibinterpolation2026-->
- Pongnakintr, S.（2026年10月6日）。《一位准备申请博士的人对博士制度的反对意见》（Opinions against the PhD, from an incoming PhD applicant）。*Proofs and Prompts*。采用正文及10月7日作者回应。[原文及评论](https://proofsandprompts.com/2026/10/06/opinions-against-the-phd-from-an-incoming-phd-applicant/)。<!--bib:pongnakintr2026-->
- SampCert贡献者。（无日期）。离散高斯分布、泊松求和应用与散度界［源码］。2026年10月25日查阅。[分布定义及泊松求和](https://github.com/leanprover/SampCert/blob/main/SampCert/Util/Gaussian/DiscreteGaussian.lean)；[归一化因子界](https://github.com/leanprover/SampCert/blob/main/SampCert/Util/Gaussian/GaussBound.lean)；[散度界](https://github.com/leanprover/SampCert/blob/main/SampCert/DifferentialPrivacy/ZeroConcentrated/ConcentratedBound.lean)；[采样器的分布性质](https://github.com/leanprover/SampCert/blob/main/SampCert/Samplers/GaussianGen/Properties.lean)；[依赖版本中的Mathlib泊松求和公式](https://github.com/leanprover-community/mathlib4/blob/v4.34.1/Mathlib/Analysis/Fourier/PoissonSummation.lean)。<!--bib:sampcertcode-->
- Schimank, U.（2025）。《谁决定科学家的研究议程？选择与约束》（Who decides a scientist’s research agenda? Choices and constraints）。*European Review*, 33(S1), S128–S142。[DOI](https://doi.org/10.1017/S1062798725100100)。<!--bib:schimank2025-->
- Tao, T.（2026年10月10日）。《Math 2.0》。*What’s New*。[固定文章](https://terrytao.wordpress.com/2026/10/10/math-2-0/)。<!--bib:tao2026math2-->
- Tau Ceti项目。（无日期）。Tau Ceti［项目README］。采用2026年10月15日修订版本，10月26日查阅；主要依据分工说明、Relationship to Lean Pool、Review、Mathlib dependency及What Tau Ceti is, and is not各节。[所引版本](https://github.com/TauCetiProject/TauCeti/blob/9966ddc4179b83143f3a213d277ff91b728fcd3a/README.md)；[项目仓库](https://github.com/TauCetiProject/TauCeti)。<!--bib:tauceti-->
- The mathlib Community.（2020）。《Lean数学库》（The Lean Mathematical Library）。*Proceedings of the 9th ACM SIGPLAN International Conference on Certified Programs and Proofs*, 367–381。本文采用arXiv:1910.09336v2。[DOI](https://doi.org/10.1145/3372885.3373824)；[所引版本](https://arxiv.org/html/1910.09336v2)。<!--bib:mathlib2020-->
- The Stacks Project Authors.（无日期）。《关于Stacks Project》（About）。2026年10月24日查阅。[项目说明](https://stacks.math.columbia.edu/about)。<!--bib:stacks-->
- Toivanen, O.（2026）。《大学的公共资助：为何与如何？》（Public Funding of Universities: Why and How?）。拟收入M. MacGarvie与R. Veugelers编*The Economics of Science: Taking Stock and Looking Ahead*，2026年4月20日章节预备稿。[所引全文](https://www.nber.org/system/files/chapters/c15345/c15345.pdf)。<!--bib:toivanen2026-->
- UK Research and Innovation（UKRI）。（2026）。《费马大定理形式化》（Formalising Fermat）项目记录，EP/Y022904/1，7月6日更新。[资助记录](https://gtr.ukri.org/projects?ref=EP%2FY022904%2F1)。<!--bib:ukrifermat-->
- UW Math AI Lab.（2026）。《2026年春季项目》（Spring 2026 Projects）。[项目页](https://ai.math.uw.edu/projects/spring-2026/)；[代数几何组提交#36421](https://github.com/leanprover-community/mathlib4/pull/36421)；[后续提交#37527](https://github.com/leanprover-community/mathlib4/pull/37527)；[局部环结论及证明](https://github.com/leanprover-community/mathlib4/blob/master/Mathlib/RingTheory/LocalRing/Etale.lean)；[单生成元代数的通用构造](https://github.com/leanprover-community/mathlib4/blob/master/Mathlib/RingTheory/IsAdjoinRoot.lean)。源码于2026年10月25日核查。<!--bib:uw2026-->
- 等式理论项目贡献者。（无日期）。等式1117与2441之间的不蕴含关系［源码］。2026年10月25日查阅。[`Equation1117.lean`](https://github.com/teorth/equational_theories/blob/main/equational_theories/ManuallyProved/Equation1117.lean)；[项目依赖](https://github.com/teorth/equational_theories/blob/main/lakefile.toml)。<!--bib:etpcode-->
- 匿名作者（博士生）。（2026年10月20日）。《谁会成为Math 2.0的新数学家？》（Who will become the new mathematicians of Math 2.0?）。*Proofs and Prompts*。[原文](https://proofsandprompts.com/2026/10/20/who-will-become-the-new-mathematicians-of-math-2-0/)。<!--bib:anonymous2026-->
- Yang, W.（2026a）。《人类数学能力的公共价值》。[中文公开稿](https://gitee.com/mathist/essays/blob/master/AI4MATH/paper-1.md)；[英文公开稿](https://gitee.com/mathist/essays/blob/master/AI4MATH/paper-1-en.md)。<!--bib:paper1-->
- Yang, W.（2026b）。《AI数学的先行公开与人类理解：可靠使用、压缩表示和分布式知识》。[中文公开稿](https://gitee.com/mathist/essays/blob/master/AI4MATH/paper-2.md)；[英文公开稿](https://gitee.com/mathist/essays/blob/master/AI4MATH/paper-2-en.md)。<!--bib:paper2-->
- Yang, W.（2026c）。《AI时代数学credit制度的一种可能性》。[中文公开稿](https://gitee.com/mathist/essays/blob/master/AI4MATH/paper-3.md)；[英文公开稿](https://gitee.com/mathist/essays/blob/master/AI4MATH/paper-3-en.md)。<!--bib:paper3-->
