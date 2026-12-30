# 01 — User Research

**Project:** TrustFlow AI (working concept)  
**Assignment:** AntBox Product Intern take-home - B2B AI Workflow Copilot  
**Research method:** 3 qualitative interviews  
**Research status:** Completed from the three interview transcripts supplied by the researcher  
**Transcript source:** User-provided PDF transcripts (`p1.pdf`, `p2.pdf`, `p3.pdf`), transcribed by TurboScribe

> **Important scope note:** The three participants are students involved in academic, research, and student-organisation work. They are valid participants under the assignment's allowance for people handling repetitive student-organisation/admin work. However, none is confirmed to be a professional Customer Support Team Lead. These interviews therefore provide directional evidence about AI trust and operational workflows, not direct validation of the B2B customer-support persona. Do not present these findings as if they came from support-team leads.

---

## 1. Research objective

Understand how people use AI in recurring work, where trust breaks down, how they detect errors, what they do when AI outputs conflict, and what would make AI-assisted work safer and easier to review.

The research is intended to inform a workflow copilot that supports human judgement instead of asking users to accept AI output blindly.

## 2. Participants

Participants are anonymised as P1, P2 and P3. Descriptions below are limited to information stated in the transcripts.

| Participant | Role / context stated in interview | Relevant work or activities |
|---|---|---|
| P1 | Third-year BA Sociology student | Organising committee member for the annual departmental conclave; student initiator of a departmental magazine that accepts global entries |
| P2 | Student active in approximately 14–15 organisations; Vice President of Chronicle debating society; founder/lead roles in other societies | Society events, project management, content, PR, research, sponsorship and collaboration work |
| P3 | Debadrata, B.Tech Computer Science and Engineering student at SRM Chennai | College work, coding, research, learning and project-related tasks |

**Participant selection fit:** P1 and P2 have direct student-organisation and event/admin experience. P3 provides a complementary perspective on frequent AI use for research and coding, including verification and conflicting answers. The sample is small and not representative of professional support teams.

## 3. Interview findings

### P1 - Departmental conclave and magazine organiser

**Context**

P1 is a third-year BA Sociology student. They participate in the organising committee for their department's annual conclave and helped initiate the departmental magazine *Resone*. Their work includes logistics, PR, outreach, media and reviewing magazine submissions.

**Tasks and AI usage**

- Described logistics as the most time-consuming event responsibility because it involves organising and administering the event.
- Uses Gemini for general, study and research purposes.
- Uses AI to generate or shortlist ideas rather than prepare an entire final draft.
- Used AI to identify editorial mistakes and gaps in abstracts submitted to the departmental magazine.
- Said AI can provide an initial direction when the team is unsure, but the output needs human review.

**Pain points and trust breakdowns**

1. **Wrong context can produce a confidently irrelevant answer.** A request for a summary of a Bengali textbook chapter titled “Otithi” was reportedly answered with a summary/trailer of a film with the same name. Some classmates relied on the wrong material before discovering the mismatch close to the exam.
2. **Poor summaries waste time and reduce future use.** P1 stopped using Gemini for shortening lengthy semester chapters after receiving summaries they considered irrelevant to what needed to be studied.
3. **AI output is not considered a final decision.** P1 expects to edit outputs and verify information using Google and their own knowledge.
4. **Trust depends on the situation.** P1 said the decision to seek another opinion depends on how vulnerable the situation is.

**Verbatim quotes from transcript**

> “logistics is a bit more time consuming because it involves a lot of organising activities and the basic administrating control”

> “the output given by the AI need not be the final verdict”

> “at least we can get a general or rough idea”

> “it gave the, what do you say, the trailer of that movie”

> “I stopped using Gemini.”

> “Like blindly relying or trusting on AI is a bit risky.”

> “I feel to some extent, yeah.”  
> *(In response to whether sources, references or confidence levels would help verification.)*

**Product-relevant insight**

The tool should detect ambiguity in the user's reference or source material and make the context it used visible before presenting an answer as ready to use. A review step is especially important when the result will be shared with other people or used for a consequential task.

---

### P2 - Multi-society organiser and debating society Vice President

**Context**

P2 said they are involved in around 14–15 organisations and are the Vice President of Chronicle, a debating society. They also described founder/lead responsibilities in other societies, event work, project management, NGO involvement and internship experience.

**Tasks and AI usage**

- The biggest day-to-day challenge is tracking responsibilities and deadlines across multiple simultaneous events.
- Uses AI daily for content, drafting, research, PR ideas, event punchlines, event USPs and analysing social-account insights.
- Uses ChatGPT, Claude, Gemini and Grok for different tasks.
- Reviews and edits AI-generated content to make it sound less generic and more like their own writing.
- For research, cross-checks source links or PDFs when AI tools disagree.
- Sometimes asks another AI tool to check the first tool's work.

**Pain points and trust breakdowns**

1. **AI can miss information when processing multiple files.** P2 described attaching several leaderboards and asking for combined lists or averages; AI sometimes omitted information or confused files. Errors were sometimes noticed only after content had already been published.
2. **Data mistakes can damage perceived transparency.** P2 described discrepancies involving budgets, participant lists, dates and records. These can lead others to believe that the organising team is not transparent.
3. **Generated leads may be fabricated or poorly qualified.** P2 rejected AI-generated collaboration/sponsorship lists because the system had not verified whether organisations existed, were relevant, or were suitable contacts.
4. **Personal context can become mixed up.** P2 said that because their AI context spans many societies, it sometimes combines two separate events and returns incorrect information.
5. **Generic writing requires manual correction.** P2 edits outputs to avoid content sounding obviously AI-generated.
6. **Deadline coordination remains a significant unmet need.** P2 described manually writing reminders on their hand or phone to keep urgent tasks visible.

**Verbatim quotes from transcript**

> “following, understanding where exactly am I needed.”

> “multiple events crash at the same time.”

> “I review it and make changes.”

> “I don't want it to sound too generic.”

> “it will go ahead and miss out things.”

> “I have to manually recheck those.”

> “that leads to a lot of issues later on, that you're not transparent”

> “lead generation is something I will never accept from an AI.”

> “sometimes confusing. Since my GPT is also facing 15 different societies, sometimes it gets confused and attaches two events together.”

> “I still prefer manually checking sometimes”

**Product-relevant insight**

For operational workflows, the risk is not only an incorrect sentence. Missing rows, mixed-up records, unverified contacts or incorrect dates can create downstream accountability problems. The product should show which source records were used, flag missing or conflicting data, and make review/approval explicit before information is published or acted on. Keeping separate workspaces or task context for different projects may also reduce cross-contamination.

---

### P3 - Computer Science student and frequent AI user

**Context**

P3 (Debadrata) is a B.Tech Computer Science and Engineering student at SRM Chennai. They use AI for college work, learning, coding, writing, research and exploring ideas.

**Tasks and AI usage**

- Uses AI almost every day and often consults it before Google when a question comes up.
- Uses AI heavily for research and for understanding coding errors.
- Uses ChatGPT Plus for daily work, Claude for more advanced college work, and Gemini for image generation.
- Does not always use the output directly; for basic tasks, they try to understand the answer and complete the work themselves.
- Checks answers by asking follow-up questions, consulting another source/book, or comparing multiple AI tools.

**Pain points and trust breakdowns**

1. **Medical answers can be unsafe or wrong.** P3 described receiving an incorrect analysis for a skin issue and said a dermatologist disagreed with the AI's reasoning. P3 also mentioned seeing a friend worsen after using AI for a medical issue. This is a high-stakes example and should not be generalised beyond the participant's account.
2. **Repeated prompting may be needed to get usable output.** P3 said coding answers can be wrong and require repeated prompt corrections. They also described AI-generated PowerPoint content sometimes being the opposite of what they wanted.
3. **Conflicting AI answers trigger external verification.** When three AI tools gave different answers to an MCQ, P3 turned to Google and did additional research.
4. **Inconsistency, repetition and overconfidence reduce trust.** P3 said they become suspicious when answers are repetitive, vague, overly confident or inconsistent with one another.
5. **Lack of transparency makes trust harder.** P3 wants clear reasons and transparency about how an answer was generated.
6. **Generic answers and lack of human judgement are limitations.** P3 said AI can give generic responses and may not understand human emotions.

**Verbatim quotes from transcript**

> “I use it every day, almost every day”

> “I have to keep on giving the right like the prompt and then I can get the right answer.”

> “if I think that the answer is very repetitive”

> “it sounds overconfident, overly confident”

> “all of the three AIs have given me completely different answers.”

> “I have to go to Google. I have to do some research and then I get that answer.”

> “if I feel that the AI tool is giving me consistent answers”

> “if I get a clear about, clear idea about everything, about each answer, then I can trust an AI”

> “if it maintains transparency about how it generated its response”

> “I would not prefer AI over myself.”

**Product-relevant insight**

Users need more than a confidence label. They need understandable reasoning, evidence they can inspect, visible uncertainty and a clear route to verify or override the answer. When the system detects conflicting information or repeated uncertainty, it should stop presenting the result as settled and ask for human review.

---

## 4. Cross-interview synthesis

| Theme | Evidence across interviews | Implication for the product |
|---|---|---|
| Users do not want to rely blindly on AI | P1 edits and verifies; P2 manually checks data and rejects unverified leads; P3 cross-checks inconsistent answers | Make human review a first-class workflow, not an afterthought |
| Errors are often discovered after the output has been used | P1's classmates found the chapter/movie mismatch late; P2 described errors noticed after content was published | Add pre-publication/pre-action checks and explicit approval gates |
| Missing or mixed context is a major failure mode | P1's chapter title was confused with a film; P2 described missed data across files and merged society/event contexts | Show the source/context used and flag ambiguity or incomplete extraction |
| Conflicting answers trigger external verification | P1 and P3 described using Google or other sources; P2 checks source PDFs/links and sometimes another AI | Provide inspectable source references and a clear conflict-resolution state |
| Generic outputs create extra work | P2 edits content to sound human; P3 said AI can become generic | Let users correct outputs and retain their preferred context/style, while keeping corrections reviewable |
| Human accountability matters | P1 does not treat AI as the final verdict; P2 links data errors to transparency and trust; P3 prefers their own judgement | AI should recommend and explain; humans should approve consequential actions |

## 5. Assumptions invalidated

The table below records two assumptions that are contradicted by the interviews and the resulting change in product direction.

| Assumption before interviews | What the interviews showed | How the direction changed |
|---|---|---|
| **Assumption 1: If an AI answer sounds clear and confident, users mainly need a confidence score to trust it.** | Participants described checking the underlying source, comparing answers, noticing inconsistent context, and manually reviewing data. P3 specifically said consistency, reasons and transparency matter. P1 said sources/references would help only “to some extent.” | Do not rely on a confidence badge alone. Show the source material or records used, explain the basis of the recommendation in plain language, and expose uncertainty or conflicting evidence. |
| **Assumption 2: The main trust problem is an obviously wrong answer that a user can catch before using it.** | P1 described a context mismatch that classmates discovered late. P2 described missing records and discrepancies that could be noticed only after content was published, as well as unverified leads that looked complete. | Design for errors that look plausible or complete. Add checks for missing data, source/context mismatch and unverified entities, and require approval before outputs are published or used for consequential actions. |

## 6. What this means for the prototype

Based on these interviews, the prototype should demonstrate the following behaviours:

1. **Evidence visibility:** Show the source record(s) or reference used for each important recommendation.
2. **Uncertainty and conflict handling:** If sources disagree, context is ambiguous, or required data is missing, label the case for review instead of presenting a definitive answer.
3. **Human override and approval:** Allow a user to correct the AI, add a reason, and approve or reject the proposed action.
4. **Audit trail:** Keep a visible record of the AI suggestion, evidence, user correction and final decision.
5. **Context separation:** Keep work items and source data clearly associated with the correct project/customer/task to reduce mix-ups.

These are research-informed prototype directions, not yet validated requirements for a professional customer-support team.

## 7. Research limitations and next validation

- **Small sample:** Three interviews are useful for qualitative discovery but cannot establish how common each problem is.
- **Persona gap:** The participants are students and student-organisation organisers, not confirmed Customer Support Team Leads. The current assignment persona should therefore be treated as a hypothesis until directly interviewed.
- **Different workflows:** Research/coding, event administration, content and participant-data handling differ from refunds and support escalations. Transfer the trust patterns cautiously.
- **Transcript accuracy:** Quotes are reproduced from the supplied TurboScribe transcripts. Automated transcription may contain misspellings, malformed phrases or speaker-attribution errors. Audio was not independently re-transcribed for this document.
- **Next step:** Interview at least two or three actual customer-support team leads or people who review refunds/escalations. Validate whether the same failures—missing evidence, conflicting sources, context mix-ups and late discovery—occur in their workflow, and ask what approval and audit evidence they require.

---

## 8. Research conclusion

Across the three interviews, participants valued AI for speed, research, drafting and reducing repetitive effort, but none described wanting to surrender final judgement to it. Trust weakened when AI omitted information, mixed contexts, produced irrelevant answers, failed to verify sources or gave inconsistent explanations. Participants responded by checking manually, comparing tools, consulting external sources, editing outputs or stopping use for a task.

**Research takeaway:** A useful trust-oriented copilot should not simply produce an answer with a confidence score. It should make its evidence inspectable, surface uncertainty and missing information, and give the human a clear way to correct and approve the result.
