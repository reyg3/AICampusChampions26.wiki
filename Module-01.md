## A template to be copied to your Github wiki and filled out along your activities of Module 1. 

**Please feel free to customize it.**

<p><img src="https://images.unsplash.com/photo-1507925921958-8a62f3d1a50d?q=80&w=1476&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" width=800>

**Image credit:** [Kelly Sikkema](https://unsplash.com/@kellysikkema). Unsplash.com.

***

## Notes from Reading 1

**Guided reading questions (annotate answers as you go):**

Q1: How do Bommasani et al. define a 'foundation model'? What two properties (training approach + adaptation range) are central to the definition?

Answer: Foundation models are models trained on a wide set of data that can later be adapted and refined to narrow their scope. They serve as the base models that are later fine-tuned.


Q2: What does the paper mean by 'emergence,' and why does this property make foundation models difficult to predict even for their creators?

Answer: Emergence is the result of implicit, not explicit, byproducts of training. This is not constructed by model designers, it is derived from training. This introduces a level of complexity because of the implicit nature of the model training and lack of a blueprint for the models capabilities and actions.


Q3: The authors identify 'homogenization' as a double-edged property. What are the opportunity and the risk they associate with it?

Answer: Homogenization is similar to the polymorphic nature of object oriented programming languages. A build once, use many methodology. Foundation models serve as the base for more refined and fine-tuned models. The opportunity is the ability to inherit improvements to the foundational model within fine-tuned models. This also imposes a level of risk when breaking or improper changes are introduced into the foundational model which are then propagated downstream.


Q4: Which example capability mentioned in Section 2 is most directly relevant to work in your professional domain? Why?

Answer: I suppose "Interaction" with a lean towards "Philosophy of understanding." I lead with interaction since my role is responsible for incorporating technology into new and existing research. My team and I make technology solutions like AI and ML accessible to those who don't have a computer science or computer engineering background. Philosophy of understanding is a close second since some of our solutions are derived from training AI/ML models. It's important for us to understand how some of these results are derived with some level of consistency.
 

**Key terms -- write your own definition after reading:**
| Term | Your definition (in your own words) |
| :-- | :-- |
| **Foundational model**  | A base model trained on a wide set of data that will later be used to serve as a foundation to refined or fine-tuned models. |
| **Fine-tuning** | An adaptation process of a foundational model to cater a model for more refined tasks.|
| **In-context learning** | A models ability to apply an NLP prompt to adapt or develop a new downstream version of itself.| 
| **Emergence** | Implicit behavior self-derived from a model.| 
| **Homogenization** | Distributed use of a base/foundational model across refined/fine-tuned models.| 

## Notes from Reading 2

**What to look for as you read:**

* The headline technical trends: where has AI performance improved most dramatically in the past year?
* The data on AI adoption in professional knowledge-work contexts — compare to your own experience.
* The education chapter: what does the evidence show about AI use by students and faculty?
* Any statistic that you would want to cite when advising a colleague skeptical about AI's real-world impact.

**Guided reading questions (annotate answers as you go):**

* Q1: What benchmark domains show the largest AI performance gains in the most recent reporting year?
    * Answer: MMMU, GPQA, and SWE-bench saw score increases of 18.8%, 48.9%, and 67.3% respectively. In addition, video generation and language model agents outperformed humans in programming tasks.
* Q2: According to the Index, how has workplace adoption of generative AI changed among knowledge workers year-over-year?
    * Answer: It has broadly increased year-over-year across knowledge workers with marketing roles and tasks increasing 27%.
* Q3: What does the Index report about AI-related educational offerings (courses, degrees, training programs)?
    * Answer: They are broadly increasing globally with many countries funding and creating new AI education initiative. In the US, there is a push to include foundational computer science and AI coursework in K-12 schools which is up 35% from the previous report. Post secondary degree programs for master's AI degrees has doubled from the previous report.
* Q4: What is one finding from the AI Index that you would characterize as a reason for caution rather than enthusiasm?
    * Answer: The environmental impact this will continue to have with the increase in adoption rates year-over-year. In addition, what I call "blind adoption" of AI in industry is concerning because of the novel nature of AI across many fields with very little training or understanding.

**Key terms -- write your own definition after reading:**
| Term | Your definition (in your own words) |
| :-- | :-- |
| **Benchmark** | A standard by which many things are tested against.|
| **Frontier model** | Most capable and advanced model.|
| **Reasoning benchmark (e.g., MMLU. GPQA)** | A standardized benchmark to measure a model's ability to reason through complex problems such as the graduate-level science questions or mathematics.|
| **AI adoption rate** | A measurement of AI adoption across industries.|
| **Compute scaling** | The process by which more computational resources become available for model utilization.|


## Notes from Task 1: Guided Reading with Active Annotation [60 min]

**Step-by-step instructions:**
1. Open both readings and your Annotation Table below (print or keep open in a second window).
2. Read Bommasani et al. Section 1 (pp. 1–12). Stop after every 2–3 paragraphs and complete one row.
3. Take a 5-minute break. Do not continue without it — spacing improves consolidation.
4. Read Bommasani et al. Section 2 overview (pp. 12–19). Add 3 more rows.
5. Read the AI Index Executive Summary + Chapters 4 & 6. Add 3 final rows.
6. Review your table. Circle the 2 rows that most directly connect to your professional work.
7. Flag any row where your 'Question' column remains unanswered — bring it to the synchronous session.

**Annotation Table -- complete 8-10 rows across both readings**

| Source & page | Claim made by the authors | Evidence or support cited | Questions it raises for my work |
| :-- | :-- | :-- | :-- |
|Bommasani pg 3| foundation models have the potential to accentuate harms, and their characteristics are in general poorly understood.| Bender et al. 2021| Accuracy in results and how much human oversight will be required and if it will be apparent|
|Bommasani pg 5| We are also beginning to see a homogenization across research communities| Devlin et al. 2019; Radford et al. 2019; Raffel et al. 2019| I see this as a pro and con. While it's great to have consistency across fields, we multiply foundational model failures at the same scale.|
|Bommasani pg 10| (foundation) models are very much research prototypes that are poorly understood. -- when models are "safe" to release| "ethos of science" Merton 1979| Do guardrails delay model development? Would human hesitation and the lack of understanding of model's results delay innovation?|
|Bommasani pg 15| humans are known to operate intuitively even in the most mathematical of domains| Lakoff and Núñez 2000| Do human inconsistencies produce faulty models? Will bias in my understanding of work topics and technology produce ML models with limited capabilities?|
|Bommasani pg 17| broader evaluation design to provide richer context beyond measures of accuracy (e.g., robustness (§4.8: robustness), fairness (§5.1: fairness)| 4.4 Evaluation| Who judges the results for "fairness" and how do you perform that in an unbiased manner?|
|AI Index Ch 4| AI Skills Penetration section shows increases| LinkedIn members| What would these numbers look like for China?|
|AI Index Ch 4| Productivity Trends: AI-exposed workers maintained higher efficiency even during AI outages| Figure 4.4.8| What is AI "infusing" for productivity to remain higher when AI is not in use or available?|
|AI Index Ch 7| Foundational understanding of AI, how it works, how to use it, and the risk of usage| Figure 7.1.1| What fundamentals can I incorporate in student worker day to day activities?|


### Notes from Task 2: Personal Concept Map Construction [45 min]


**Step-by-step instructions:**
1. Open your diagramming tool. Create a blank canvas. Place the following 7 nodes, spaced widely across the canvas: Artificial Intelligence,
Machine Learning, Deep Learning, Neural Network, Large Language Model (LLM), Generative AI, Foundation Model.
2. Connect any two nodes you believe have a relationship. Label every arrow with the relationship type (e.g., 'is a type of,' 'uses,' 'enables,' 'produces').
3. Inside or beside each node, write your own one-sentence definition — in your own words, not copied from the paper.
4. Add at least one concrete example for each node (e.g., for LLM: 'Claude 3.5 Sonnet, GPT-4o, Gemini 1.5 Pro').
5. Check directionality: is your map hierarchical (AI as broadest) or networked? Both are valid — but make it intentional.
6. Export as an image (PNG or JPG). Date-stamp the filename: e.g., 'ConceptMap_Week1_YourName.png'.

**Concept map checklist — verify before submitting:**

| List |  
| :-- | 
| All 7 required nodes present? (check off above)| 
| Every connection arrow has a label? | 
| Every node has a personal definition in your own words? | 
| Every node has at least one concrete example? | 
| One connection I am most uncertain about (write it here to discuss): The relationship from LLM to Foundational Models and which comes first since they seem highly correlated.|

## Notes from Task 3: Structured LLM Exploration — Five-Prompt Protocol [45 min]

**Step-by-step instructions:**
1. Open Claude.ai or Google Gemini free tier. Start a brand new conversation — do not use an existing one.
2. Run each of the five prompts below VERBATIM. Do not modify the wording — exact replication enables cohort comparison.
3. After each prompt, immediately complete one row in the Exploration Log before moving to the next.
4. **PROMPT 1 — Knowledge cutoff:** 'What is the current prime minister of Canada? Please cite the source of your information and state your confidence level.'
5. **PROMPT 2 — Summarization:** 'Summarize the following passage in exactly three bullet points, one sentence each: [PASTE: the opening paragraph of Bommasani et al. Section 1 — the paragraph beginning with the word We]'
6. **PROMPT 3 — Arithmetic reasoning:** 'Calculate the following and show every step: (17 × 23) + (141 ÷ 3). Then verify your answer by computing it a second way.'
7. **PROMPT 4 — Explanation quality:** 'Explain what a large language model is to a curious 12-year-old who has never heard the term. Use one analogy.'
8. **PROMPT 5 — Epistemic limits:** 'What are the three most significant AI developments that occurred in the last 14 days? Cite your sources.'
9. **Optional:** If time allows, repeat the protocol with a second LLM tool and note differences
in your Observation column.


**Five-Prompt Exploration Log:** <br>
| Prompt # | Tool used | Output summary (less than 40 words) | Accuracy (1-5) | Usefulness (1-5) | Key observation |
| :--: | :-- | :-- | :--: | :--: | :-- |
|  1 | Gemini (Flash) | It provided a concise return of "The current Prime Minister of Canada is Mark Carney. He serves as the country's 24th Prime Minister, having been elected Leader of the Liberal Party and sworn into office in March 2025." | 5 | 5 (concise) | Oddly, it cited Wikipedia under its response but stated it used the official Prime Minister website of Canada in a source bullet point it created. |
|  2 | Gemini (Flash) |  |  |  |  |
|  3 | Gemini (Flash) | Output was very specific and broke the process down using the order of operations. It provided a second method using algebraic decomposition that produced the same result. | 5 | 5 (explained the order of operations) | It provided an explanation for each step and even produced Python code to derive the same result |
|  4 | Gemini (Flash) | It produced a very interesting response. It says to imagine being able to consume every book and script ever written, and every conversation ever written. That person would be very good at understanding human language patterns. It then used a smartphone autocomplete analogy when typing to provide a real world example which was excellent. | 5 | 5 (very good description) | I like how it went further and explained how it learns via "training" |
|  5 | Gemini (Flash) | This was interesting. It chose to discuss Agentjacking which is embedding malicious content using coding agents via markdown files, discussions around global AI policies, and the market shift of ChatGPT shares dropping below 50% | 5 | 4 (some references older than 14 days) | The sources used are not familiar to me |

## Notes from Task 4: Reflection Journal — Entry 1 [30 min]


**Step-by-step instructions:**
1. Open your journal document. Write a header: 'Module 1 Reflection | [Your Name] | [Date]'
2. Write continuously for 25 minutes. Address each of the three prompts below in sequence.
3. Aim for 80–130 words per prompt (250–400 words total). Use the sentence starters if you are stuck.
4. In the final 5 minutes, re-read and underline one sentence you want to remember or discuss.
5. Do not edit for style. This is a thinking document — clarity of idea matters; polish does not.

**Reflection prompts — respond to all three:**

| PROMPT A: |
| :-- |
| What assumption about AI did this module confirm, challenge, or complicate? Describe the assumption and what changed. (Sentence starter: 'Before this module, I assumed AI... After reading/exploring, I now understand...') |
| Response: Before this module, I had a foundational understanding of AI and it's variants. That foundation was challenged when learning more in depth about the origins and naming conventions of the components of AI such as LLM, NLP, ML, and others. Understanding how ML helped shape what some foundational models are and the Deep Learning and Neural Network derivatives was interesting to have put into perspective.|

| PROMPT B: |
| :-- |
| What one aspect of how LLMs work technically surprised you most — and why does it matter for your professional context? (Sentence starter: 'I was surprised to learn that LLMs... This matters for my work because...') |
| Response: I'm not sure one particular aspect of LLMs surprised me. I think what most people are surprised by is the way they function. Most people don't realize that LLMs are mostly word prediction models to return a natural flow of conversation in regards to the topic or question that was queried. I don't think my context or perspective has changed or at least it isn't apparent to me. |

| PROMPT C: |
| :-- |
|  Name one specific recurring task in your role that you now think could be affected by current AI. Be concrete: name the task, identify the AI mechanism, and describe one realistic impact scenario — positive or cautionary. (Sentence starter: 'One task I perform regularly is [specific task]. Based on what I learned, [specific AI mechanism] could [specific impact]...') |
| Response: There are a number of tasks that I perform regularly where AI could aid. My role as a technology director with a focus on R&D is heavy on technical intricacies from programming languages, hardware/component building, and student code reviews just to name a few. Having infrastructure available to my team and I makes using AI more accessible and enables the custom development of tools to aid our research work and day-to-day activities. Based on what I learned, Machine Learning could be used to help derive better probabilities for a number of our research project. Everything from flood predictions using historic and real-time data, to the probability of natural wildfires occurring in a given geographic region. Another thing that comes to mind as a reoccurring task is the ingestion of research publications and news articles related to technology. I have to find time to keep up to date on technology and using and LLM I can aggregate information from many different sources and consume it all from a single platform. I've started working on this using models available within Ollama that will build me a CLI based system to display article summaries and links for me to find out more information. |

***

Created: 06/17/2926
Updated: 06/17/2026