## A template to be copied to your Github wiki and filled out along your activities of Module 3. 

**Please feel free to customize it.**

<p><img src="https://images.unsplash.com/photo-1507925921958-8a62f3d1a50d?q=80&w=1476&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" width=800>

**Image credit:** [Kelly Sikkema](https://unsplash.com/@kellysikkema). Unsplash.com.

***


## AI for Productivity — Practical Integration in Academic Work



***

### Before You Begin — Pre-Module Checklist
* Identify your target real work task for Task 2 before the session — a low-to-medium- stakes document or communication task.
* Confirm your [institution's current AI use guidance](https://responsibleai.arizona.edu/ai-arizona/ai-guidelines-principles) — have the URL or document title ready.
* Download or bookmark a diagramming tool for Task 4's workflow sketch (same tools as Module 1).
* Have the Module 3 [Scenario Set from the course platform](https://github.com/UA-AI2S/AI-Champions/blob/main/docs/AcademicIntegrityScenarios.md) — four scenarios for Task 3.

***

## Reading Guide 

### Reading 1: [Experimental Evidence on the Productivity Effects of Generative AI](https://economics.mit.edu/sites/default/files/inline-files/Noy_Zhang_1_0.pdf) (Noy & Zhang, 2023)

**What to look for as you read:** <br>
* The experimental design: who were the participants, what tasks did they perform, how was 'quality' measured?
* The 37% time reduction and quality improvement findings — but also WHICH workers benefited most and why.
* The finding that lower-skilled workers benefited MORE from AI access than higher-skilled workers — what does this suggest about the distributional effects of AI?
* The limitations the authors themselves acknowledge — what can and cannot be generalized from this study to your work context?

**Guided reading questions (annotate answers as you go):** <br>
* **Q1:** What type of tasks were used in the Noy & Zhang experiment? Are these tasks
representative of the most cognitively demanding work in your professional role?

    * ANSWER: The tasks were mostly types of writing from press releases, short reports, analysis, and emails. While we all engage in types of writing throughout the day, these are not the most cognitively challenging parts of my role. I'm tasked with developing technical research solutions for 14 Centers & Programs under ORP in addition to working on our own funded research projects.

* **Q2:** The study found that AI 'compressed' the skill distribution — lower-skilled workers
improved more. What are the institutional implications of this finding for how AI tools are
deployed in higher education staff contexts?

    * ANSWER: The "equalizer" finding is interesting. I feel if the task being performed is lacking the criticality for accuracy, then AI can be useful. I'm not saying various roles and tasks are not important but there is a level of human touch that is required to ensure things are done properly and the way we're required to perform those tasks. In my field of research technology development and support there is a similar "equalizer" effect but with great consequences. For example, AI makes everyone a "developer." Folks can have AI produce code that performs a certain task accurately without understanding what the code is doing or if it's written properly. Depending on what this product is, there could be a level of criticality in how the product is written that requires an experienced human developers touch. In addition, we have different types of infrastructure and automation we've built into our solutions and a generic AI coding product generally lacks the nuance of the environments the code needs to run within. This could have major performance impacts or tie up compute for longer than necessary thereby slowing systems down.

* **Q3:** The paper found quality improvements in addition to time savings. What metric was
used to assess 'quality,' and is that metric applicable to the documents you produce?

    * ANSWER: Blind peer evaluation, quality scoring from 1-7, and grades for writing quality, content quality, and writing originality were used. In my role we have something similar we used for code reviews that are called Pull Requests and is a feature of GitHub. This is a practice we perform daily to ensure the code we've written is achieving what we need it to in addition to being written properly. Once that is verified, we then merge the code into the existing "main" code base to be live.

* **Q4:** What is one methodological limitation of this study that would affect your confidence
in applying its findings to your specific work context?

    * ANSWER: I touched on this as part of my previous responses. The tasks performed were general in nature and didn't necessarily require domain knowledge or expertise. Not to say these methodologies can't apply to those other domains. They just require a level of nuance and adaptation to be useful and impactful.

**Key terms — write your own definition after reading:** <br>
| Term | Your definition (In your own words) |
| :-- | :-- |
| **Randomized controlled trial (RCT)** | Participants are randomly assigned either to the treatment or control groups where treatment is given access to what's being tested (ChatGPT) and control which are not given access. |
| **Treatment effect** | The measured effect of the treatments group expose to what's being tested. |
| **Skill compression** | The closing of the gap between highly skilled and non-skilled individuals. |
| **Task completion time** | Total time spent in minutes to complete and assigned task. That time is the metric used to measure productivity. |
| **Output quality assessment** | The process used to grade work performed by participants. |

### Reading 2: [Navigating the Jagged Technological Frontier](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4573321) (Dell'Acqua et al., 2023)


**What to look for as you read:** <br>
* The 'jagged frontier' definition: AI performs well on tasks INSIDE its frontier, poorly on
tasks OUTSIDE — but the boundary is irregular and non-obvious.
* The 'centaur' vs. 'cyborg' collaboration styles identified in Section 5 — which best
describes how you used AI in your Module 2 tasks?
* The inside-the-frontier vs. outside-the-frontier performance differences — what tasks in
YOUR professional context sit inside vs. outside?
* The authors' discussion of over-reliance: why did consultants who used AI on outside-
frontier tasks perform WORSE than those who didn't use AI?

**Guided reading questions (annotate answers as you go):** <br>
* **Q1:** What is the 'jagged frontier' and why is it 'jagged' rather than a smooth capability boundary?

    * ANSWER: The jagged frontier speaks to the variance of performance of AI. Some things it works exceptionally well at. Others, like qualitative data analysis, are lacking the human touch, understanding, or intuition.

* **Q2:** How did Dell'Acqua et al. identify which tasks were 'inside' vs. 'outside' the frontier experimentally? What implications does this classification method have for practitioners who cannot run experiments?

    * ANSWER: Inside the frontier were tests, identified through pretesting, that AI was exceptional at. Outside the frontier are more complex tasks designed so AI would struggle unless given human guidance. For those who don't have the ability to pretest, it is recommended to test via trial and error which isn't feasible in all cases and sometimes difficult to vet the results of the output.

* **Q3:** What does the 'centaur' collaboration style mean in this paper? What does the 'cyborg' style mean? Which is more appropriate for the task you will complete in Task 2?

    * ANSWER: Centaur collaboration style is where the human acts as the "strategic director" for AI and delegates tasks. The Cyborg collaboration style is where the human and AI work back and forth on the same task and building off each other's output in real time. For the task I'm choosing I will be using a Centaur collaboration style. 

*  **Q4:** The paper found performance degradation for AI-assisted workers on outside- frontier tasks. What cognitive mechanism do the authors propose to explain this? Do you find the explanation convincing?

    * ANSWER: The paper cites overreliance or "falling asleep at the wheel." AI exceptional performance on inside the frontier tasks creates a false sense of security and can lead folks to a false sense of security. AI's ability to produce highly coherent and persuasive output makes incorrect solutions seem believable. This was proven in the study when consultants using AI for outside the frontier tasks were shown to be incorrect 19% of the time. This suggest that AI is actively distracting or persuading humans from applying their own touch and understanding of qualitative data that contradicted the AI output.


**Key terms — write your own definition after reading:** <br>
| Term | Your definition (In your own words) |
| :-- | :-- |
| **Jagged technological frontier** | This is the concept of AI improving performance for some tasks and worsening it for others. A simple example is the human understanding of qualitative data where AI operates in a more qualitative manner. |
| **Centaur collaboration** | A style of AI collaboration where the human acts as the "strategic director" delegating tasks to AI. |
| **Cyborg collaboration** | A style of AI collaboration where the human and AI work back-and-forth on the same task and building on each other's output in real-time. |
| **Over-reliance** | Also known as "falling asleep at the wheel" is the tendency for users to automatically accept AI output as correct even when flawed due to a false sense of security derived from AI's exceptional performance on other tasks. |
| **Inside-frontier task** | Tasks that AI is exceptional at and falls with in the AI's current capabilities. Outputs are correct and accurate. |
| **Outside-frontier task** | Tasks that AI cannot yet handle reliably. Output needs human attention to ensure correctness and accuracy. |


***

## Self-Paced Tasks

### Task 1: Professional Task Workflow Audit Matrix [30 min]

**Step-by-step instructions:** <br>
1. In the table below, list five tasks you perform at least monthly in your current role.
2. Rate each task on four dimensions (1–5 scale): (a) Time per instance, (b) Cognitive
demand required, (c) AI integration potential (based on Module 2 knowledge), (d) Data
sensitivity (1=Low, 5=High — reverse scored for integration).
3. For each task, rate Data Sensitivity: 1=No personal/confidential data; 3=Aggregated/de-
identified data; 5=Student PII, FERPA, HIPAA, or proprietary research data.
4. Using the scores, identify your top two candidates (highest integration potential + lowest data sensitivity).
5. Write 2–3 sentences per selected candidate explaining your selection reasoning, referencing at least one Dell'Acqua et al. concept (jagged frontier, centaur/cyborg).


**Workflow Audit Matrix:** <br>
| Task name | Frequency | Time/Instance | Cognitive demand (1-5) | AI integration potential (1-5) | Data sensitivity (1-5) | Top candidate? Y/N |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| Operations Meetings | weekly | 1hr | 3 | 1 | 5 | N |
| Budget Review | monthly | 1hr | 3 | 5 | 1 | Y |
| Code Writing | multiple times per week | 2hrs | 5 | 4 | 5 | N |
| Code Review | weekly | 3hrs | 5 | 4 | 4 | Y |
| Technical R&D | weekly | 5hrs | 5 | 3 | 4 | N |

ANSWER: Based on the scoring instructions my 2 candidates are my monthly budget reviews and weekly code review. The weekly code reviews technically contain private unreleased research data but the scoring instructions made this the second candidate.

My monthly budget reports are produced by our ORP business team and are for review for expenditures and salaries within my subaccount. I could potentially produce projections for expenses by instructing (centaur) AI to look at historic trends in spending and the time of year it takes place. This could potentially give me a better understanding of what the overall subaccount budget will look like later in the fiscal year.

The second candidate which might work if I use an offline model within Ollama is the manual process of performing code reviews for our full-time and student developers. We use GitHub for our codebase repository and I can take a simple/small pull request and find an Ollama model that is designed for coding and determine if I derive an inside or outside the frontier output from the model.

One of the tasks I have with my Technical R&D task is the review of a Sr. engineering student project from this past school year. Engineering students are tasked with a year long project to demonstrate what they've learned over their time in the engineering college programs. I was a mentor along with some researchers from B2 on a shipping container agriculture project. While a lot of my Technical R&D tasks usually contain private research data, the idea behind the Sr. engineering student project is to design an open source framework using open hardware to replicate a commercial project that no longer exists. This document review will be the subject of my Task 2.

### Task 2: AI-Assisted Task Completion with Full Documentation [90 min]

**Step-by-step instructions:** <br>
1. Select one of your top candidates from Task 1. Confirm data sensitivity is Low or Medium — if High, choose a different task.
2. Record your normal (unassisted) completion time for this task type from memory.
3. Complete the task using your chosen AI tool. Document EVERY prompt in sequence in the log below.
4. For each prompt, record the output (summarized) and the edits you made — specifically WHAT you changed and WHY.
5. After completion, record actual time spent and rate output quality vs. your typical unassisted quality (1–5).
6. Complete the Disclosure Decision box: Would you disclose AI use in this output? To whom? How? Reference your institution's policy by name.
7. Save both the raw AI output and your final edited version as separate documents.

**Task Completion Log:** <br>
| Task description (specific — not 'email' but the exact type, audience, and purpose): |
| :-- |
| Reviewing Sr. engineering student design day project looking at designing an open framework for growing leafy greens in enclosed shipping containers. |

| Tool(s) used. Data sensitivity confirmed: Low / Medium: |
| :-- |
| Claude |


| Normal time for this task (from memory): <u>5hrs</u>. Actual time this session: ___ |
| :-- |
|  <br>   |

| PROMPT SEQUENCE — add rows for each prompt used: |
| :-- |
| INPUT: Please review this final report and provide a concise summary. <br />OUTPUT: Provided a concise review of the final report in sections: The Problem, The Solution, Key Decisions and Requirements, and Results. |
| INPUT: The project mentors are going to have a discussion about the final report. What are some areas to focus on to determine what a second iteration would look like and what it would take to complete the project in its entirety. <br />OUTPUT: Claude produced a very detailed output by section. 7 in total. It accurately shows what students completed and what they informed us of that needs some additional work. It also outlined institutional challenges such as networking and IAM via AWS and the university network at a remote site like B2.|
| INPUT: Provide a concise list of unfinished items that could be part of a second Sr. engineering student design project. This will be a guide for our mentor project review discussion and potentially a draft outline of what we'll look for the next cohort of students to work on. <br />OUTPUT: Produced a detailed output indicating what was left unfinished and what a potential new cohort of students could work on. It also offered to produce a one-pager outline to use as a discussion guide with mentors. In addition to the existing work done that might need some completion, it also flagged the need to migrate away from proprietary sensors that lock users into some proprietary systems. One of the main goals is to use off the shelf or open source hardware to avoid vendor lock in. It concluded that the next student cohort could either continue finishing the existing implementation or start on a new second phase working on open hardware. Claude then offered: Want me to turn this into a one-page outline with suggested scope boundaries and exit criteria for each area, formatted as a handout for the review?|
| INPUT: Yes please provide your one-page outline. <br />OUTPUT: A short markdown document of 10 steps and exit criteria to ensure the next step can be worked on or nothing is pending preventing students from working through the document. Also offered to export as pdf or word doc.|


### Task 3: Academic Integrity Scenario Analysis [30 min]

**Step-by-step instructions:** <br>
1.  Open the [four scenarios from the Module 3 course platform resource](https://github.com/UA-AI2S/AI-Champions/blob/main/docs/AcademicIntegrityScenarios.md).
2. For each scenario, write your verdict in the form below BEFORE discussing with peers.
3. Reference at least one named policy source per verdict (your institution's policy, or [IEEE/ACM ethical use guidelines](https://www.acm.org/code-of-ethics)).
4. Note where your institution's policy is silent on the scenario — gaps are important findings for AI Champions.

**Scenario Verdict Form:** <br>
| Scenario | Appropriate? Y/N/Depends | Disclose? Y/N | To whom | Policy cited | 1-sentence reasoning |
| :-- | :-- | :-- | :-- | :-- | :-- |
| 1 | Depends | Y | Students | AI Tools & Data Use Guide / ISO-1500-G4 (data use) / Code of Academic Integrity | While use of an approved AI tool might not go against policy, disclosure to students should be made if the same expectation is required for them. |
| 2 | Y | Y (simple footnote) | Newsletter recipients and dept. chair | AI Tools & Data Use Guide — free tools approved for Public data | Reviewed public data being disseminated using free tools. |
| 3 | Depends | Y | Committee | AI Tools & Data Use Guide — non-Public data on a non-enterprise tool would violate the decision table | Must use and approved tool for data pertaining to a faculty member. |
| 4 | N | Y | Supervisor (DRC) / ISO / FERPA | AI Tools & Data Use Guide decision table (non-enterprise tools = No for FERPA/Restricted & Regulated) + FERPA footnote; FERPA (federal law, applies regardless of institutional policy gap) | Not acceptable to use student disability data in a non-approved university tool. |




### Task 4: Personal AI Workflow Sketch [30 min]


**Step-by-step instructions:** <br>
1. Using your Task 2 documentation as source material, complete the seven-box workflow canvas below.
2. Each box represents one decision point in your workflow. Be specific — name the tool, the data type, the check.
3. Identify at least ONE step where human verification is non-negotiable, regardless of AI output quality.
4. Add a brief note on the 'centaur vs. cyborg' style (Dell'Acqua et al.) that best describes your workflow.


**AI Workflow Canvas — complete all seven boxes:** <br>
| BOX 1 — Task entry point: What triggers this workflow? What is the desired output? |
| :-- |
| The need to review and evaluate a final engineering report to determine the feasibility and next steps for the next student cohort. |
| Desired output is a clear concise guide and set of talking points to determine the next best steps. | 

| BOX 2 — Data inputs: What information goes in? Data sensitivity classification (Low/Med/High): |
| :-- |
| The non-confidential student report for their open source solution is what is provided. I'd rank this as a low to medium classification since the intended product and solution outline will eventually be freely available. | 

| BOX 3 — AI tool selected + rationale: Why this tool for this task? Is it institutionally approved? |
| :-- |
| Claude within the GenAI university platform was used. |

| BOX 4 — Prompt strategy: What prompting approach (zero-shot, few-shot, CoT)? Role specification? |
| :-- |
| Initially, I used zero-shot and provided a basic input which produced the output I was looking for. The findings in Claude's output was going to steer the next set of inputs so I can focus and learn about the items that need the most attention. |

| BOX 5 — AI output review checkpoint: What specifically do you check? For accuracy? Tone? Bias? Completeness? |
| :-- |
| This report is very long at 168 pages, 30,000 words, and technical diagrams. I was able to get specific areas and pages to focus on to verify the output that was produced. These checks were for accuracy and to verify completeness of the information. |

| BOX 6 — Human verification step (REQUIRED): What human action confirms quality before the output is used? |
| :-- |
| The verification of the output information to the document provided for the analysis. |

| BOX 7 — Output + disclosure decision: Format, destination, and disclosure action (if any): |
| :-- |
| Having Claude produce a talking points guide for the mentor conversation is useful and should be disclosed. Especially if the talking points were not all verified against the final student report. There may be some inaccuracies an overreliance should not take place for the sake of time. |


***

## Peer Participation Guide & Self-Assessment Rubric


### Peer Participation Guide

**What to post in the course forum:**<br>
Post one concrete finding from your Task 2 Completion Log: what did AI do well, what did it get
wrong, and what specific edit you made to correct or improve it. Do not include the full
document — one specific example is enough.

**How to respond to peers:**<br>
Read your peer's finding and respond with one sentence that connects their experience to either
Noy & Zhang (2023) or Dell'Acqua et al. (2023). For example: 'Your experience with [specific
finding] illustrates the jagged frontier concept — [specific connection].'

**Discussion prompts to deepen the conversation:** <br>
* Looking at your Workflow Audit matrix: did your highest data-sensitivity tasks also have
high AI integration potential? What does that tension mean for your institution?
* Did your Task 2 documentation show you operating as a 'centaur' or a 'cyborg'
(Dell'Acqua et al.)? Which style do you think is more appropriate for your professional
context — and why?
*In your Scenario Analysis, did you find any scenario where your institution's current
policy was clearly silent? What would you need a policy to say to make that scenario
navigable?

**Forum etiquette for this module:**<br>
* Do not share full documents from Task 2 in the forum — they may contain institutional or
sensitive content. Share specific, anonymized examples only.
* When connecting a peer's experience to a paper's finding, cite the paper specifically
(author, year, concept name) rather than paraphrasing vaguely. This models the
reference practice AI Champions use.



***

Created: 06/10/2026 