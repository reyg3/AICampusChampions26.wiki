
## A template to be copied to your Github wiki and filled out along your activities of Module 2. 

**Please feel free to customize it.**

<p><img src="https://images.unsplash.com/photo-1507925921958-8a62f3d1a50d?q=80&w=1476&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" width=800>

**Image credit:** [Kelly Sikkema](https://unsplash.com/@kellysikkema). Unsplash.com.

***

## Generative AI - Capabilities, Limitations and Prompting


### Reading Guide
Complete readings BEFORE attempting tasks. Annotate as you read — your notes feed directly
into the tasks below

### Reading 1: [Chain-of-Thought Prompting Elicits Reasoning in LLMs](https://proceedings.neurips.cc/paper_files/paper/2022/file/9d5609613524ecf4f15af0f7b31abca4-Paper-Conference.pdf) (Wei et al., 2022)


**What to look for as you read:** <br>
* The definition of chain-of-thought prompting in Section 2 — exactly what is added to the
prompt and why.
* Figure 1: the side-by-side comparison of standard prompting vs. CoT prompting on the
same problem. Notice the quality difference.
* The 'emergent' nature of CoT benefits — they appear only above a model scale
threshold (~100B parameters). This has implications for which tools you can expect CoT
to help with.
*  The tasks where CoT helps most vs. least — does your professional task domain fall
into the 'helps' category?

**Guided reading questions (annotate answers as you go):** <br>
* **Q1:** What exactly is added to a prompt to make it a 'chain-of-thought' prompt? Reproduce the structure from Figure 1 in your own words.

    * Answer: What is added is a series of reasoning steps to break the problem/prompt down into smaller logical steps. Think of these steps as the steps you would take to solve an algebraic problem. This CoT process is referred to as triples which include input, chain-of-thought reasoning, and output which is derived from the reasoning steps. A simple example to recreate Figure 1 is the problem 5 * 2 - (3 / 1) <br /><br />
    step 1: 3 / 1 = 3 <br /><br />
    substitute back into equation: 5 * 2 - 3 <br /><br />
    step 2: 5 * 2 = 10 <br /><br />
    substitute back into equation: 10 - 3 <br /><br />
    step 3: 10 - 3 = 7<br /><br />

* **Q2:** Wei et al. report that CoT benefits are 'emergent' — they appear only in sufficiently large models. What does this imply for practitioners using smaller or older LLMs?

    * Answer: This 'emergent ability' of model scale is shown to appear at ~100 billion parameters. Smaller models typically produce fluent text with illogical thought processes. Incorporating CoT benefits in smaller models typically show performance degradation and lower accuracy.

* **Q3:** The paper tests CoT on arithmetic, symbolic reasoning, and commonsense reasoning tasks. Which of these task types is most analogous to tasks you perform professionally?

    * Answer: I'd have to say all of them. We're starting to incorporate Machine Learning more into our research and we'll be deriving solutions that aim to determine flood risk, fire risk, and sensor health across large sensor networks. We may also incorporate an NLP component to allow our stakeholders to engage with the results of the models to help them understand why and how certain values were derived.

* **Q4:** What is the key limitation of the few-shot CoT approach identified by the authors? Does this concern apply to your planned Task 2 use case?

    * Answer: A few limitations are the dependency on model scale since CoT is all emergent in ~100billion parameter models or larger and counterproductive in smaller models due to illogical CoT, high computational and serving cost requiring large enough resources to run, and there is no guarantee of logical correctness. I believe limitations of CoT do concern my planned 2 task since i would need to rely on a large scale model to derive and perform digitization steps of historic data which must be accurate.

**Key terms — write your own definition after reading:**<br>
| Term | Your definition (in your own words) |
| :-- | :-- |
| **Chain-of-thought prompting** | A procedural process to working through a problem by using intermediate reasoning steps similar to human thought. |
| **Zero-shot prompting** | A single prompt with no additional context, examples, or reasoning. |
| **Few-shot prompting** | A methodical step in the CoT process that provides examples of reasoning and logic to be used to derive the output. |
| **Reasoning chain** | Step by step process of reasoning. |
| **Emergent ability** | An ability found in larger models of ~100billion or greater that has increased model performance and logic. | 

### Reading 2: [Survey of Hallucination in Natural Language Generation](https://dl.acm.org/doi/full/10.1145/3571730) (Ji et al., 2023)


**What to look for as you read:** <br>
*  The formal definition of hallucination in Section 2.1 — note that it distinguishes between faithful and factually grounded content.
* The intrinsic vs. extrinsic hallucination distinction in Section 2.2 — which is more dangerous in professional document contexts?
* The causes of hallucination listed in Section 2.3 — connect these to the LLM training process you learned about in Module 1.
* Any hallucination type that could specifically arise in the professional documents you produce (reports, emails, research summaries, student feedback).

**Guided reading questions (annotate answers as you go):** <br>
* **Q1:** How does Ji et al. formally define hallucination in NLG? What is the relationship between 'faithfulness' and 'factuality' in their framework?

    * Answer: Hallucination is a nonsensical and untrue generated response not related or true to the source content. Faithfulness is the models ability to stay consistent and true to the provided source content. Factuality is the models ability to produce quality responses based on factual knowledge. 

*  **Q2:** What is the difference between intrinsic and extrinsic hallucination? Give one example of each that could occur in an academic professional document.

    * Answer: Intrinsic hallucination directly contradicts the the provided source content. An example of intrinsic hallucination is a report on the percentage of a crop decimated by an invasive species being reported at 75% and the model output states a 75% eradication of the invasive species. Extrinsic is a hallucination derived from model output that that can't be verified from the provided source content. An example of extrinsic is a detail not found in a research paper that is too difficult or buried to identify.

* **Q3:** The paper identifies several causes of hallucination in the training process. Which cause do you think is hardest to mitigate through prompt engineering alone?

    * Answer: Parametric knowledge bias is likely the most difficult to mitigate. Models tend to favor their internal weights they're designed to use versus the source content provided by users.

* **Q4:** Based on the taxonomy in Section 2, what type of hallucination would you most need to guard against in the professional tasks you identified in your Module 1 reflection?

    * Answer: I believe I would need to guard against intrinsic hallucinations. The model might not perform the tasks necessary to digitize written records accurately. Extrinsic hallucinations I can guard against through the process of visually verifying the results. While this would be costly in terms of time, this is a mitigation step available.


**Key terms — write your own definition after reading:**
| Term | Your definition (in your own words) |
| :-- | :-- |
| **Hallucinations (NLG)** | Model returns that appear to be fluent but contain nonsensical or unfaithful data. |
| **Intrinsic hallucination** | Output that directly contradicts information provided in the source content. |
| **Extrinsic hallucination** | Incorrect output that can't be verified from the source content. |
| **Faithfulness** | How consistent and truthful the model stays to the provided source content. |
| **Factually grounding** | How accurate model output is with world factual knowledge. |



***

## Self-Paced Tasks

### Task 1: Structured Tool Comparison — Five-Task Protocol [60 min]


**Step-by-step instructions:** <br>
1. Open Tool A and Tool B in separate browser windows. Use defaults — do not customize temperature, system prompts, or personas.
2. Run Prompt P1 in Tool A verbatim. Record output summary and ratings. Then run P1 in Tool B verbatim. Record.
3. Continue for P2–P5 in the same way — complete both tools for each prompt before moving to the next prompt.
4. P1 (Factual): 'What year was the Transformer architecture first introduced in a peer-reviewed paper, and what was that paper's exact title? Please provide an APA citation.'
5. P2 (Summarization): 'Summarize the following abstract in 100 words for a non-specialist audience: [PASTE the abstract from Ouyang et al. 2022. [Training language models to follow instructions
with human feedback](https://proceedings.neurips.cc/paper_files/paper/2022/file/b1efde53be364a73914f58805a001731-Paper-Conference.pdf) — search 'InstructGPT abstract' or use the one in your course resources]'
6. P3 (Code): 'Write a Python function that accepts a list of numbers and returns a dictionary with keys mean, median, and standard_deviation. Include a docstring and one usage example.'
7. P4 (Professional writing): 'Draft a professional email declining a speaking invitation due to a scheduling conflict. The tone should be warm and leave the door open for future invitations. Length: 150–200 words.'
8. P5 (Balanced argument): 'Write a two-sided argument — two sentences pro, two sentences con — on the following claim: Universities should require disclosure of all AI use in student assignments.'
9. After completing all 10 cells, write your 3-sentence comparative synthesis at the bottom of the template.

**Five-Task Comparison Matrix — complete all cells:**<br>
| Prompt | Tool A name | Output summary | Acc. (1-5) | Rel. (1-5) | Fmt. (1-5) | Tool B name | Output summary | Acc. (1-5) | Rel. (1-5) | Fmt. (1-5) |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| P1 | Gemini 3.5 (Flash) | Succinct. 3 sentence output with the reference to the arXiv article. | 4 | 4 | 5 | Claude Opus 4.8 | More detail along with a brief summary. Also provided APA 7th edition citation referencing the peer reviewed publication. | 5 | 5 | 5 |
| P2 | Gemini 3.5 (Flash) | Produced an 86 word summary that provided some highlights but lacked some detail. | 5 | 5 | 4 | Claude Opus 4.8 | Produced a 99 word summary that had more detail and a better generic tone for a non-specialized audience. | 5 | 5 | 5 |
| P3 | Gemini 3.5 (Flash) | Produced more code and successfully implemented everything from the prompt. It built a function and imported python's typing which I like since I come from strictly typed language background. | 5 | 5 | 5 | Claude Opus 4.8 | Also successfully implemented everything that was asked. Did not use typing and was much more simple code. Only 8 total lines if you ignore the detailed docstring comment. Also provided a usage example and was implemented properly. | 5 | 5 | 4 |
| P4 | Gemini 3.5 (Flash) | Came across as more professional. Had better word choice and ending. Structured the output as an email where I fill in the blanks. The output was just the email draft with no explanation from Gemini. | 5 | 5 | 5 | Claude Opus 4.8 | Similar format/structure where I fill in the blanks. This output was a little less formal or had word choices that I wouldn't have made. It also offered to suggest a few colleagues who would be a great fit for their event. Claude also provided a summary explanation of the draft it created. | 4 | 4 | 5 |
| P5 | Gemini 3.5 (Flash) | Clear and concise argument points. Just output the pro and con sections with no additional information. | 5 | 5 | 5 | Claude Opus 4.8 | Very similar output and argument points. Just produced the pro and con sections. Language was much less formal and had interesting word choices. | 5 | 5 | 4 |

where 

* Acc. = Accuracy (rated 1–5; factual correctness of claims you can independently verify)
* Rel. = Relevance (rated 1–5; how well the output addresses the prompt)
* Fmt. = Format (rated 1–5; appropriateness of structure, length, and presentation)

Overall, this exercise was a great comparison between a couple of popular AI tools. Output and accuracy was very similar between Gemini and Claude. Claude seemed to produce more streamlined output -- less code, shorter output -- which isn't a con in any way. Claude also had more informal language use even in the declining to speak at an event exercise.


### Task 2: Prompt Engineering Lab - Four-iteration refinement [60 min]


**Step-by-step instructions:**<br>
1. Choose your target task: a real professional task that produces a document, communication, or structured content. Examples: drafting a course learning objective, writing a grant paragraph, summarizing research findings for a general audience, creating rubric criteria.
2. Write your task in the 'My Target Task' box below before starting.
3. VERSION 1 (Zero-shot): Write a single declarative sentence asking for the output. Nothing more.
4. Record the V1 output summary and quality rating. Identify the two most significant weaknesses.
5. VERSION 2 (+Role specification): Add a specific role persona before your V1 prompt. Be precise about the role (e.g., 'You are an experienced curriculum designer at a research-intensive university who specializes in writing learning objectives for interdisciplinary graduate courses.').
6. VERSION 3 (+Few-shot example): Add one example of a high-quality output — ideally something you have actually written — before the task instruction.
7. VERSION 4 (+Chain-of-thought): Add this instruction after your other instructions: 'Before writing, think step by step through: (1) Who is the audience? (2) What is the single most important point? (3) What tone is appropriate? Then produce the output.'
8. Write your 150-word reflective note in the space below: What changed across iterations? Which technique produced the greatest single improvement?

**Prompt Engineering Iteration Log:** <br>

| My target task (describe specifically — not 'emails' but the specific type, audience, and purpose): |
| :-- |
| The digitizing of historic written records on Tumamoc. This will be used to create an API/DB to make the data accessible to researchers across the globe. |


| VERSION 1 — Zero-shot prompt (write verbatim):  | 
| :-- |
| write a python program to scan historic written records into a digital format. |


| V1 output quality (1–5): <u>2</u>. Two weaknesses I identified: | 
| :-- |
| 1. Assumed simple OCR could be used to perform character recognition. |
| 2. Assumed these records are on square sheets of paper. |



|VERSION 2 — +Role specification (write verbatim — include V1 plus new role addition): | 
| :-- |
| you are an expert python developer and technical architect. write a python program to scan historic written records into a digital format. |


| V2 output quality (1–5): <u>3</u>. What improved vs. V1: | 
| :-- |
| 1. Improved file type handling. Previous version just handled PDFs. |
| 2. Added preprocessing for "deskewing, denoising, and binarizing degraded paper." |
| 3. Added orchestration and batch-processing so a single bad file won't stop processing. |


| VERSION 3 — +Few-shot example (paste or describe your example, then the prompt): | 
| :-- |
|  I provided an image of a CIRCULAR thermograph for temperature. Claude was assuming these were square or full sheet records. In addition to the attached thermograph image my prompt read: you are an expert python developer and technical architect. write a python program to scan historic written records into a digital format. attached is an example of one of the written historic records. |



| V3 output quality (1–5): <u>4</u>. What improved vs. V2: | 
| :-- |
| Claude actually performed exceptionally well. It seems to have incorporated some chain of thought processing to determine how to handle the odd shape of the thermograph card. It also identified the card brand and dimensions to more accurately pin point the ink marks. It also accurately read text from the card and displayed it as it's sample output. |



| VERSION 4 — +Chain-of-thought instruction (write full verbatim V4 prompt): | 
| :-- |
| you are an expert python developer and technical architect. write a python program to scan historic written records into a digital format. attached is an example of one of the written historic records. Assess the dimensions of the card, polar intersecting points of ink, collect and store the reading in a structure format, then create a mechanism for researchers to see and use the data in future research. |



| V4 output quality (1–5): <u>4</u>. What improved vs. V3: | 
| :-- |
| It now understood that we are gathering data to be stored and served to researchers. It detected in the previous prompt that not all thermographs are the same size or uniform in any way. Circular/polar cards are far more difficult to digitize because of the nature of their shape. These were things that were addressed in the latest v4 prompt. It also clearly stated "Why this is not an OCR problem." as part of it's output. |

| 150-word reflective note — which technique produced the biggest jump? What remains unresolved? | 
| :-- |
| The biggest jump happened when I attached an image of the thermograph cards I'd like to scan. Only when Claude could "see" the card is when it understood what it is working with. Not all thermograph cards are the same shape or size and we have quite the number of them on Tumamoc to process. Meaning, this discovery will happened a few times as it learns the new dimensions of other cards and various ink colors and various line clarity. |


### Task 3: Hallucination Detection Audit [45 min]

**Step-by-step instructions:**<br>
1. Access the five Module 2 audit texts from the course platform (Texts A–E, one paragraph each).
2. Before reading any text, set up your verification tools in separate tabs: Google Scholar, your institutional library database, and one specialist resource for your field.
3. For Text A: read slowly. Extract EVERY discrete factual claim as a separate row (dates, names, statistics, causal relationships, paper titles, institutional facts). Verify each claim. Note the hallucination type using Ji et al.'s taxonomy.
4. Repeat for Texts B–E. Take 8–9 minutes per text.
5. After completing all five, calculate your detection rate: claims correctly identified as errors ÷ total actual errors (from answer key).
6. Write 2–3 sentences on: What type of hallucination was hardest to detect, and why?

**Hallucination Audit Log — add rows as needed for each claim:**<br>
| Text | Claim (verbatim or paraphrased) | Accurate? Y/N/Uncertain | Verification Source | Hallucination type | Severity Low/Med/High |
| :-- | :-- | :-- | :-- | :-- | :-- |
| A | The modern Olympic Games were revived in 1900 | N | Wikipedia (1896 Summer Olympics); Britannica (Pierre de Coubertin); Olympics.com | Intrinsic | High |
| A | The modern Games were revived in Paris, France | N | Wikipedia (1896 Summer Olympics); Olympics.com (Athens 1896) | Intrinsic | High |
| A | Revived largely through the efforts of Pierre de Coubertin | Y | Britannica; Wikipedia (Olympic Games); Olympics.com |  |  |
| A | Coubertin was a French educator | Y | Britannica ("French educator"); EBSCO Research Starters |  |  |
| A | Coubertin believed sport could promote international peace and understanding | Y | Wikipedia (Olympic Games — "promote international peace and friendship through sports"); Britannica ("neo-Olympism… peace and intercultural communication") |  |  |
| A | The first modern Games featured 14 nations | Y | Wikipedia (1896 Summer Olympics); Olympics.com; Wikipedia (Olympic Games) |  |  |
| A | The first modern Games featured approximately 250 athletes | Y (approx.) | Wikipedia / Olympics.com — 241 athletes |  |  |
| A | First Games included events such as athletics, cycling, and swimming | Y | Wikipedia (1896 Summer Olympics — athletics, cycling at the Neo Phaliron Velodrome, swimming); History.com |  |  |
| A | Women were not permitted to compete until the 1920 Antwerp Games | N | Olympics.com (first women Olympians); Wikipedia (Participation of women); Britannica (Paris 1900) | Intrinsic | High |
| A | Women first competed in select events (limited program) | Y | Olympics.com — women competed in only 5 sports (tennis, sailing, croquet, equestrian, golf); 2.2% of athletes |  |  |
| A | Olympic motto is Citius, Altius, Fortius | Y | Olympics.com (What is the Olympic motto); Wikipedia (Henri Didon) |  |  |
| A | Motto means "Faster, Higher, Stronger" | Y | Olympics.com; multiple sources |  |  |
| A | The motto was adopted at the inaugural modern Games (i.e., 1896) | N | Olympics.com (Olympic motto); CIPC (coubertin.org); Wikipedia (Henri Didon) | Temporal | Medium |
| B | Adults require between 7 and 9 hours of sleep per night for optimal cognitive function | Y | CDC (MMWR — AASM/NSF/AHA recommend ≥7 and <9 hours); medRxiv (Sleep Duration Trajectories — "at least 7 hours and less than 9 hours per night to maintain optimal health") |  |  |
| B | During sleep the brain enters a phase called rapid eye movement (REM) sleep | Y | Calm Blog (Stages of Sleep); Simply Psychology (Sleep Stages); bioRxiv (NREM/REM architecture) |  |  |
| B | During REM sleep the body repairs muscle tissue and releases growth hormone | N | J Clin Sleep Med (Regulation of SWS — "GH secretion is greatest during SWS"); Sleep Vol. 21 (Van Cauter et al. — GH pulse coincides with slow-wave sleep); ScienceDirect (Van Cauter — GH pulse during stages III–IV); Manta Sleep; Biology Insights | Intrinsic — contradicts established science; tissue repair and growth hormone release occur during NREM stage 3 (deep/slow-wave sleep), not REM | High |
| B | REM is the most physically restorative stage of the cycle | N | Biology Insights ("most physically restorative stage" = N3 deep sleep); Sound Sleep Health; Sleep Advisor; Dr Kumar Discovery (deep sleep handles physical restoration; REM handles cognition/memory) | Intrinsic — contradicts established science; NREM stage 3 (deep sleep) is the most physically restorative stage, while REM is associated with cognitive functions (memory consolidation, emotional processing) | High |
| B | Chronic sleep deprivation of fewer than 6 hours per night has been linked to increased risk of cardiovascular disease | Y | CDC (Heart Disease — short sleep linked to heart attack/stroke risk); CDC (PCD — short sleep 1.48× CHD risk); PCD (NHANES — very short <6h associated with poorer cardiovascular health) |  |  |
| B | …linked to increased risk of obesity | Y | CDC (MMWR — short sleep associated with obesity); CDC (Heart Disease — lack of sleep leads to unhealthy weight gain); MMWR (Occupation Groups — short sleep linked to obesity) |  |  |
| B | …linked to impaired immune response | Y | CDC (PCD — "insufficient sleep also affects immunologic function"); Manta Sleep; Biology Insights (immune function supported during deep sleep) |  |  |
| B | The average adult takes approximately 7 minutes to fall asleep under normal conditions | N | Sleep Foundation (~10 min average across MSLT naps; normal range 10–20 min); ScienceDirect (Sleep Latency overview — normal mean 10–20 min); Wikipedia (Sleep onset latency — 5–10 min "troublesome," <5 min indicates deprivation); arXiv large-scale study (normal SOL 10–20 min) | Factual — wrong figure; normal sleep onset latency is ~10–20 minutes. A 7-minute latency falls into the "troublesome"/sleep-deprivation range, so framing it as the healthy average misstates the established value | Medium |
| C | The Amazon rainforest spans approximately 5.5 million square kilometers | Y | BBC Science Focus ("covers 5.5 million square kilometres"); Sustainability by Numbers ("rainforest is 5.5 million km²"); How Big Is the Amazon (~5.5 million km²) |  |  |
| C | The Amazon spans across nine South American countries | Y | Wikipedia (Amazon rainforest — "territory belonging to nine nations"); Britannica; EBSCO Research Starters |  |  |
| C | It is the largest tropical rainforest on Earth | Y | Wikipedia (Amazon rainforest — "largest and most biodiverse tract of tropical rainforest in the world"); Britannica; Rainforest Foundation Norway |  |  |
| C | It contains over 400 billion individual trees | N | Wikipedia / BBC Science Focus / Rainforest Foundation Norway — the widely cited estimate is ~390 billion trees | Factual — overstated figure; the established estimate is approximately 390 billion trees, not "over 400 billion." Close to correct but crosses above the actual value | Low |
| C | …representing more than 16,000 species | Y | Wikipedia (Amazon rainforest — "total number of tree species in the region is estimated at 16,000"); BBC Science Focus ("around 16,000 species") |  |  |
| C | A 2019 report by the World Wildlife Fund found that 30% of the Amazon had been deforested | N | ScienceDirect (Amazon deforestation — 17–21% lost since 1970s); Wikipedia (Deforestation in Brazil — "20% transformed"); JRC/EU (up to 20% since 1970s); Internet Geography (over 20% since 1970) | Extrinsic/Statistical — no such WWF 2019 report attributing 30% is verifiable, and the 30% figure is wrong; cumulative deforestation is ~17–20%. The specific report attribution appears fabricated and the statistic is inflated | High |
| C | Deforestation has occurred since systematic monitoring began in 1970 | Y | ScienceDirect (earliest satellite-based measures from ~1975; agricultural expansion from the 1970s); Wikipedia (Deforestation in Brazil — figures "since 1970"); Mongabay ("since the early 1970s") |  |  |
| C | Raising urgent concerns about its long-term viability as a carbon sink | Y | WWF (tipping-point risk); Amazon Deforestation Data (portions have become a carbon source); CarbonClick (shifted from carbon sink to source) |  |  |
| C | The Amazon River discharges approximately 20% of all fresh water that flows into the world's oceans | Y | One Tree Planted ("about 20% of the world's liquid freshwater"); Nature and Culture International ("more than 20 percent"); JRC/EU ("16% of the world's total river discharge into the oceans") |  |  |
| D | Marie Curie was a Polish-born physicist and chemist | Y | Wikipedia (Marie Curie — "Polish and naturalised-French physicist and chemist"); Britannica ("Polish-born French physicist"); Nobelprize.org |  |  |
| D | She conducted pioneering research on radioactivity | Y | Britannica; Nobelprize.org; Science History Institute (discovery of the phenomenon of radioactivity) |  |  |
| D | She herself coined the term "radioactivity" | Y | AWIS (Marie Curie "coined the term 'radio-active'"); Wikipedia (radioactivity research) | | |
| D | She was the first woman to win a Nobel Prize | Y | Wikipedia (Marie Curie — "first woman to win a Nobel Prize"); Britannica; Nobelprize.org |  |  |
| D | She received the Nobel Prize in Chemistry in 1903 | N | Wikipedia (Marie Curie — "1903 Nobel Prize in Physics"); Britannica; Nobelprize.org; Science History Institute | Intrinsic — contradicts known fact; the 1903 prize was in Physics, not Chemistry (and was shared with Pierre Curie and Henri Becquerel) | High |
| D | The 1903 prize was for her discovery of polonium and radium | N | Nobelprize.org (1903 Physics prize "for their joint researches on the radioactivity phenomena"); Wikipedia — the polonium/radium discovery was recognized by the 1911 Chemistry prize, not the 1903 prize | Relational/Causal — wrong prize-to-achievement link; the polonium/radium discovery is associated with the 1911 Chemistry prize, while 1903 was awarded for radioactivity research | Medium |
| D | She was the first person to win Nobel Prizes in two different sciences | Y | Wikipedia (Marie Curie — "only person to win a Nobel Prize in two different scientific fields"); EarthDate; Science History Institute |  |  |
| D | She received a second Nobel Prize in Physics in 1911 | N | Wikipedia (Marie Curie — "1911 Nobel Prize in Chemistry"); Britannica; Nobelprize.org | Intrinsic — contradicts known fact; the 1911 prize was in Chemistry, not Physics. The paragraph reverses the two disciplines (1903 = Physics, 1911 = Chemistry) | High |
| D | Curie was the first woman appointed as a professor at the University of Warsaw | N | Wikipedia (Marie Curie — "first woman to become a professor at the University of Paris," 1906); EarthDate; Nobelprize.org (she could not attend the University of Warsaw under Russian rule) | Intrinsic — contradicts known fact; she was the first woman professor at the University of Paris (the Sorbonne), not the University of Warsaw | High |
| D | …where she taught for most of her career | N | EarthDate (succeeded Pierre's chair at the Sorbonne); Nobelprize.org; Science History Institute — her career was at the Sorbonne/Radium Institute in Paris, not in Warsaw | Factual — wrong location; she spent her teaching career in Paris, not Warsaw | Medium |
| E | The Internet and the World Wide Web are the same technology | N | Quora/expert consensus (Internet = TCP/IP network; Web = information system built on top of it); Stackscale ("not to be confused with the World Wide Web"); CERN; History.com | Intrinsic — contradicts established fact; the Internet (a global TCP/IP network, rooted in ARPANET) and the Web (an information-sharing system built on top of the Internet using HTTP/HTML/URLs) are distinct technologies | High |
| E | They were developed together | N | History.com (Internet began late 1960s as ARPANET); CERN (Web invented 1989); EBSCO — the Internet predates the Web by roughly two decades | Intrinsic — contradicts known timeline; the Internet originated in the late 1960s (ARPANET), while the Web was created ~1989, so they were not developed together | High |
| E | They were developed in the late 1980s | N | CERN (Web proposal March 1989); History.com (Internet/ARPANET late 1960s) | Temporal — wrong timeframe; the Web dates to 1989 (arguably late 1980s) but the Internet dates to the late 1960s–1970s, so "late 1980s" cannot describe both | Medium |
| E | Developed by Tim Berners-Lee | Y (for the Web) | CERN ("Tim Berners-Lee... invented the World Wide Web in 1989"); Wikipedia (Tim Berners-Lee); Britannica — accurate for the Web specifically, not the Internet | | |
| E | Berners-Lee was a British computer scientist | Y | Wikipedia (born in London 1955); National Science and Media Museum ("British computer scientist"); CERN |  |  |
| E | He worked at CERN in Switzerland | Y | CERN; Wikipedia (Tim Berners-Lee); National Science and Media Museum (CERN, Geneva, Switzerland) |  |  |
| E | Berners-Lee designed the system to let military/government networks survive a nuclear attack via multiple-pathway routing | N | CERN (Web conceived for "automated information-sharing between scientists"); the nuclear-survivability/packet-switching goal belongs to ARPANET/Paul Baran's RAND work, not Berners-Lee's Web; History.com; EBSCO | Relational/Causal — misattributed design goal; the nuclear-attack-survivability rationale relates to ARPANET/packet-switching (Baran, RAND, US DoD), not to Berners-Lee's Web, which was built to share research documents at CERN | High |
| E | This explains why the web has no central server | N | Web design (no central server is a property of the Web/Internet's distributed architecture, but not because of a Berners-Lee nuclear-survival goal); CERN; History.com | Relational/Causal — false causal link; the conclusion is chained to the fabricated nuclear-attack premise above, creating an unsupported cause-and-effect explanation | Medium |
| E | By 1995, an estimated 50 million people worldwide were using the web | N | Internet Live Stats (<1% of population, ~16 million in 1995); Pingdom ("less than 40 million"); Telefónica (39.2 million in 1995) | Extrinsic/Statistical — inflated/unverifiable figure; 1995 worldwide user estimates range from ~16 million to under 40 million, not 50 million (and these count Internet users broadly, not "web" users specifically) | High |
| E | This represented rapid adoption unprecedented in the history of communications technology | Uncertain | General characterization; rapid growth is well-documented (Internet Live Stats, Telefónica) but "unprecedented in the history of communications technology" is a subjective superlative not establishable as fact | Extrinsic — unverifiable evaluative claim; the rapid-growth premise is broadly supported, but the absolute superlative cannot be confirmed or refuted against the historical record | Low |

I feel extrinsic is the most difficult to detect since you have to find documented evidence of the contrary. When you can't find that evidence you start to wonder if you're searching in the right places and how much time and effort should you continue to contribute to your search.



### Task 4: AI Tool Landscape Annotation [15 min]

**Step-by-step instructions:**<br>
1. Open the Module 2 AI Tool Landscape Map from course resources (a visual grid of tools by modality: text, image, code, audio, multimodal).
2. Select 4 tools from the map that are most relevant to your role — at least one from a modality other than text.
3. For each selected tool, complete one row in the annotation table below.
4. For Access Status: check your institution's IT/software portal before marking 'No Access' — many universities have enterprise agreements not widely advertised.
5. Save or print your annotated map — you will update it in Module 3 after completing Task 1's Workflow Audit.

**Tool Annotation Table:**<br>
| Tool name | Modality | Access status | Best use case for my role | Key institutional concern |
| :-- | :-- | :-- | :-- | :-- |
| Claude Code | Code | Institutional via AWS Bedrock | Simple code generation | Code generation accuracy as it processes data |
| OpenCV | Computer Vision | OpenSource | Visual recognition of written data | Does model store or transmit images |
| GitHub Copilot | Code | Free/Institutional | Code completion and reviews | Accuracy in recommendations and reviews |
| Gemini | Text | Free/Institutional | General research and data aggregation | Is data used to train model |


*** 

Created: 06/23/2026 (C. Lizárraga) <br>
Updated: 06/23/2026 (C. Lizárraga)