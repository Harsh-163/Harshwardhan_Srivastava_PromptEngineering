# Prompt Engineering Portfolio

**Name:** Harshwardhan Srivastava
**Date:** June 1, 2026
**LLM Used:** Claude by Anthropic (Claude Sonnet 4.6)

---

## Part 1: Prompt Design & Iteration

### 1.1 Scenario A: Technical Explanation

**Goal:** Explain recursion (a programming concept) to a 10-year-old with no coding background.

---

**Initial Prompt – V1:**
> "Explain recursion to a 10-year-old."

**LLM Output (V1):**

Recursion is when a function calls itself. For example, to find the factorial of 5, the function calls factorial(4), which calls factorial(3), and keeps going until it reaches 1. That's called the base case, and that's when it stops.

*My observation: The output was technically correct but completely useless for a 10-year-old. It used words like "function," "factorial," and "base case" — none of which a child would understand. I needed to rethink the whole approach.*

---

**Refined Prompt – V2:**
> "Pretend you're a fun teacher explaining recursion in programming to a 10-year-old who has never heard of coding. Use a simple real-life example, avoid all technical words, and keep it under 100 words."

**LLM Output (V2):**

Imagine you're looking for your missing pencil at home. You check your room — not there. So you ask your sister to check the hall, and she asks your brother to check the kitchen. Everyone does the same thing: look in one place, then pass the job to someone else. That's recursion! In coding, a function does a small part of the work and then asks itself to do the next part — again and again — until the job is fully done.

*Better! The pencil analogy worked well. But I felt I could make it even more vivid and memorable.*

---

**Final Prompt – V3:**
> "You are an energetic teacher who loves making kids go 'wow.' Explain recursion to a 10-year-old using the example of Russian nesting dolls — those wooden dolls where each one has a smaller one inside. Make it feel like a short story, keep the words simple, and finish with one sentence that says what recursion actually means in coding. Stay under 120 words."

**LLM Output (V3):**

Have you ever seen those cool Russian dolls? You open the big one, and surprise — there's a smaller doll inside! You open that one, and there's an even smaller one. You keep opening until you finally find the tiny last doll that doesn't open. That one says, "I'm done!" Then everything closes back up, one by one.

That's exactly how recursion works in coding. A program opens itself, finds a smaller version of the same problem inside, and keeps going — until it hits the easiest, tiniest version it can solve. Then it wraps everything back up step by step.

**Recursion = a function that keeps calling itself until it hits the simplest case.**

---

### 1.1 Scenario B: Professional Email

**Goal:** Write a polite job offer rejection email that also keeps the door open with the company.

---

**Initial Prompt – V1:**
> "Write an email declining a job offer."

**LLM Output (V1):**

Subject: Job Offer

Dear Hiring Manager,

Thank you for offering me the position. After careful consideration, I have decided to decline. I appreciate your time.

Sincerely,
Harshwardhan

*This was painfully short and cold. It did the job technically but would probably leave a bad impression. No warmth, no reason, no relationship-building at all.*

---

**Refined Prompt – V2:**
> "Write a professional but warm email rejecting a software engineering job offer from a company called NovaTech Solutions. I want to thank them sincerely, mention I'm going in a different direction, and say I'd love to stay in touch for future opportunities. The tone should feel human, not like a template. Keep it under 150 words."

**LLM Output (V2):**

Subject: Job Offer – With Thanks

Dear Hiring Team,

Thank you so much for the Software Engineer offer at NovaTech Solutions. I genuinely enjoyed meeting the team, and I have a lot of respect for what you're building there.

After thinking it over carefully, I've decided to go in a slightly different direction that fits where I am right now in my career. It wasn't an easy call — NovaTech came across as a great place to work, and that impression only grew through our conversations.

I hope we can stay connected. I'd definitely be open to future conversations if the timing works out better down the line.

Thanks again for the opportunity and for being so welcoming through the whole process.

Best,
Harshwardhan

*This was a solid improvement. But I wanted to make it feel even more specific — less "could be anyone" and more like an actual person wrote it.*

---

**Final Prompt – V3:**
> "Write a warm, genuine email declining a Data Analyst job offer from BlueSky Analytics. The reason I'm declining is personal — I accepted a role that's much closer to home, nothing to do with the company. I want to compliment their interview process specifically (mention how collaborative and welcoming the team felt), express that I genuinely liked the company, and keep it under 160 words. Make it feel like I actually wrote it, not like a copy-paste template. Include a subject line."

**LLM Output (V3):**

Subject: Re: Data Analyst Offer – Thank You, BlueSky

Hi [Name],

I really appreciate you reaching out with this offer, and I've been sitting with this decision for a few days now. After a lot of thought, I've decided to accept a role closer to where I live — which has been a personal priority for me for a while.

I want to be clear: this has nothing to do with BlueSky. Honestly, your team was one of the most welcoming and collaborative I've encountered during this search. The way everyone I spoke with seemed genuinely excited about the work — that stuck with me.

I'd love to keep in touch and hope our paths cross again. If there's ever a good fit in the future, I'd be very open to talking.

Thanks again for the time and the kind experience throughout.

Warm regards,
Harshwardhan Srivastava

---

### 1.1 Scenario C: Creative Content

**Goal:** Come up with a catchy marketing tagline for a new eco-friendly water bottle brand.

---

**Initial Prompt – V1:**
> "Write a marketing tagline for an eco-friendly water bottle."

**LLM Output (V1):**

"Stay hydrated. Save the planet."

*I kind of saw this coming. It's the most predictable tagline imaginable — I've seen some version of it on literally every eco-product. I needed to push the model harder.*

---

**Refined Prompt – V2:**
> "You are a creative copywriter working on a sustainable lifestyle brand called PureFlow. Generate 3 taglines for their eco-friendly water bottle. The target audience is environmentally conscious millennials and Gen Z. The taglines should feel bold and modern — not generic or lecture-y. Each should be under 8 words."

**LLM Output (V2):**

1. "Refill the world. One sip at a time."
2. "Your thirst. Their future. Choose wisely."
3. "Drink clean. Live clean. Leave less behind."

*Decent! Way better than V1. But still a little safe. I wanted something with more personality and a specific product angle.*

---

**Final Prompt – V3:**
> "You're a top copywriter known for clever, punchy one-liners. Write 5 taglines for PureFlow — an eco-friendly water bottle made entirely from recycled ocean plastic. The audience is 18–35, outdoorsy, and values authenticity over corporate messaging. Each tagline must be under 7 words, use an active or playful voice, and somehow reference the ocean, adventure, or sustainability — but in a fresh way that doesn't sound like every other eco-brand. Do NOT use the words 'green,' 'planet,' or 'eco.'"

**LLM Output (V3):**

1. "Born from the ocean. Built for trails."
2. "Hydrate. Restore. Repeat."
3. "The bottle the sea gave back."
4. "Carry water. Carry less guilt."
5. "One bottle. Zero excuses."

*This was the result I was looking for. Tagline 3 especially — "The bottle the sea gave back" — felt genuinely original and tied directly to the product's material story.*

---

### 1.2 Iteration Documentation

**Scenario A – Iteration Table**

| Version | Prompt | What Changed | Why This Improved the Output |
|---|---|---|---|
| V1 | "Explain recursion to a 10-year-old." | Starting point | N/A – output was too technical, full of jargon |
| V2 | Added "fun teacher" role, real-life example instruction, no jargon rule, 100-word cap | Role + constraint + example requirement | Forced child-friendly language and a relatable analogy |
| V3 | Specified the Russian doll analogy, asked for a mini-story format, added a summary sentence, raised limit to 120 words | Concrete analogy + narrative arc + closing summary | Made the explanation memorable and structured — much easier for a kid to follow |

**Scenario B – Iteration Table**

| Version | Prompt | What Changed | Why This Improved the Output |
|---|---|---|---|
| V1 | "Write an email declining a job offer." | Starting point | N/A – output was cold, generic, left no positive impression |
| V2 | Added company name, human tone instruction, reason for declining, request to stay connected, word limit | Role clarity + relationship goal + word constraint | Output became warmer and professional with actual relationship-building intent |
| V3 | Added specific reason for declining (proximity to home), asked for a compliment on team culture, asked it not to feel templated | Specific personal context + specific compliment | Made the email sound like a real person wrote it — genuine appreciation rather than generic politeness |

**Scenario C – Iteration Table**

| Version | Prompt | What Changed | Why This Improved the Output |
|---|---|---|---|
| V1 | "Write a marketing tagline for an eco-friendly water bottle." | Starting point | N/A – output was the most predictable tagline possible |
| V2 | Added brand name, copywriter role, audience description, tone direction, quantity (3), word limit | Role + audience + constraints | Produced multiple options with more modern energy |
| V3 | Added material detail (ocean plastic), banned clichéd words, specified audience values more precisely, asked for 5 options | Specific brand story + negative constraints + quantity | Forced genuine creativity — the banned words removed easy fallbacks and the material detail gave the model a real story to work with |

---

### 1.3 Role and Context Analysis

I used role assignment and context setting in all three scenarios, and the difference it made was honestly pretty significant.

For **role assignment** — once I added something like "you are a fun teacher" or "you are a top copywriter," the model's entire register changed. It wasn't just about tone; the vocabulary, structure, and assumptions all shifted to match the role. In Scenario A, simply calling the model a "fun teacher" led it to drop all the technical jargon it used in V1. In Scenario C, framing it as a "top copywriter who hates clichés" pushed the model to avoid the lazy, predictable phrasing it defaulted to in V1.

For **context setting** — giving the model specific background information helped it write more targeted, believable content. In Scenario B, telling it the exact reason I was declining (moving closer to home, nothing wrong with the company) meant the email could acknowledge that reason honestly rather than being vague. In Scenario C, telling it the bottles are made from recycled ocean plastic gave the model an actual product story to build taglines around — which is how you get "the bottle the sea gave back" instead of "save the planet one sip at a time."

The pattern was consistent across all three: more specific context → more useful, specific output. Vague prompts produce vague answers. That's probably the single most important thing I learned from Part 1.

---

## Part 2: Temperature & Parameter Control

### 2.1 Temperature Experimentation

**Task I chose:** Writing a short story opening (2–3 sentences)

**Base Prompt** (kept identical across all three runs):
> "Write a 2–3 sentence opening for a short story about a lighthouse keeper who finds something strange washed up on shore after a storm."

---

**Low Temperature (0.0–0.3)**

For low temp, I added to my prompt: *"Be precise and consistent."*

**Full Prompt used:**
> "Write a 2–3 sentence opening for a short story about a lighthouse keeper who finds something strange washed up on shore after a storm. Be precise and consistent."

**Output:**

On the morning after the storm, lighthouse keeper Daniel Marsh walked down to the shore as he always did, checking for damage along the rocks. Wedged between two boulders near the base of the cliff was a metal case he had never seen before — sealed, unmarked, and heavier than it looked. He stood over it for a moment, then pulled out his radio.

---

**Medium Temperature (0.6–0.8)**

For medium temp, I used the base prompt exactly as-is.

**Full Prompt used:**
> "Write a 2–3 sentence opening for a short story about a lighthouse keeper who finds something strange washed up on shore after a storm."

**Output:**

Every morning after a bad storm, old Vera walked the beach to see what the sea had left behind — rope, timber, the odd boot. But the morning after the October storm, it had left a girl: young, unconscious, wrapped in a coat with no label, breathing steadily as if she'd simply decided to sleep there. Vera stood looking at her for a long time before she knelt down.

---

**High Temperature (1.0–1.5)**

For high temp, I added to my prompt: *"Be creative and explore unexpected, unusual ideas."*

**Full Prompt used:**
> "Write a 2–3 sentence opening for a short story about a lighthouse keeper who finds something strange washed up on shore after a storm. Be creative and explore unexpected, unusual ideas."

**Output:**

The storm left behind the usual wreckage — kelp, timber, a child's shoe — and also, inexplicably, a door: a full wooden door, standing upright in the sand as if it had always been there, hinges intact, with a keyhole that hummed faintly when the wind passed through it. Maren had kept this lighthouse for nineteen years and had seen strange things wash ashore, but never anything that seemed to be waiting for her. She reached for the handle before she reached for her radio, which told her something she wasn't ready to think about yet.

---

**Comparison Table:**

| Temperature | Setting Description | Complete Output | Key Differences |
|---|---|---|---|
| Low (0.0–0.3) | Deterministic, focused | Metal case found in rocks; specific character name, methodical actions, realistic setup | Precise, linear, reads like the start of a crime thriller. Safe and competent but minimal stylistic risk. |
| Medium (0.6–0.8) | Balanced | Unconscious girl found on the beach; emotional weight, character question, easy to continue | Creative yet controlled — introduced mystery and character depth naturally without going off the rails |
| High (1.0–1.5) | Creative, random | A standing door in the sand that hums; surreal, literary, metaphorical language | Highly imaginative and stylistically bold, but would require a very specific type of story to continue from |

---

### 2.2 Analysis & Recommendations

**When would I use low temperature?**
Low temperature is best when accuracy and consistency matter more than creativity. Things like summarizing a document, answering factual questions, generating code, or drafting a legal email — you want the model to be predictable and not take weird interpretive leaps. If I ran the same low-temp prompt ten times, the outputs would be very similar to each other, which is actually a good thing for those kinds of tasks. A specific use case: generating product descriptions for an e-commerce site from a fixed list of specifications — I'd want low temperature so the descriptions stay factual and don't randomly invent features.

**When would I use high temperature?**
High temperature makes sense when I'm brainstorming and want variety — generating 20 different tagline ideas and picking the best one, or exploring unexpected creative directions for a story. The model is more willing to take risks and try unusual word combinations. A specific use case: coming up with a startup name when I want options I wouldn't have thought of myself — high temperature gives me weirder, more unexpected suggestions that might spark something genuinely original.

**Which temperature worked best for this task?**
For a short story opening, medium temperature gave the best result. The low-temp output was fine but a bit plain — it read more like a news report than fiction. The high-temp output was genuinely interesting but so surreal that it would be hard to build a normal story from. The medium-temp output had the right balance: an interesting scenario, some emotional depth, and a clear direction for where the story could go. For creative writing where the goal is something readable and publishable, medium temperature is probably the sweet spot.

---

## Part 3: Strategic Prompting Techniques

### 3.1 Chain-of-Thought Prompting

**Problem I chose – Option A (Math/Logic):**

> A train travels 120 km in 2 hours, then stops for 30 minutes, then travels another 90 km in 1.5 hours. What is its average speed for the entire journey?

---

**Without Chain-of-Thought:**

**Prompt used:**
> "A train travels 120 km in 2 hours, then stops for 30 minutes, then travels another 90 km in 1.5 hours. What is its average speed for the entire journey?"

**LLM Output:**

The average speed of the train for the entire journey is 52.5 km/h.

*Just the number. No working shown. I had no way of knowing if it counted the stop time or not, or whether the calculation was even right.*

---

**With Chain-of-Thought:**

**Prompt used:**
> "A train travels 120 km in 2 hours, then stops for 30 minutes, then travels another 90 km in 1.5 hours. What is its average speed for the entire journey? Let's solve this step by step."

**LLM Output:**

Sure, let's work through this step by step.

**Step 1: Total distance**
- First stretch: 120 km
- Second stretch: 90 km
- Total distance = 120 + 90 = **210 km**

**Step 2: Total time**
- First stretch: 2 hours
- Stop: 30 minutes = 0.5 hours
- Second stretch: 1.5 hours
- Total time = 2 + 0.5 + 1.5 = **4 hours**

**Step 3: Average speed**
- Average speed = Total distance ÷ Total time
- = 210 ÷ 4
- = **52.5 km/h**

The train's average speed for the entire journey, including the stop, is **52.5 km/h**.

---

**Comparison (Without vs With CoT):**

The difference between the two outputs was pretty striking. Without CoT, the model just produced "52.5 km/h" with nothing to back it up — I couldn't tell whether it had included the 30-minute stop in the total time or silently skipped it. With the CoT prompt, every step was laid out clearly: total distance, total time including the stop, and then the final division. The answers matched in this case, but for a harder problem with more steps, that transparency would matter a lot — because if something went wrong, I'd be able to see exactly where. The CoT output is also far more useful if you need to explain the reasoning to someone else.

**Why chain-of-thought helps with complex reasoning:**
When you ask an LLM to just give an answer to a multi-step problem, it's doing everything internally in one pass — which increases the chances of a mistake slipping through unnoticed. Asking it to "think step by step" forces the model to write out intermediate results, which means each step builds on the previous one explicitly rather than being juggled invisibly. It's similar to showing your work in a math exam — the act of writing it out makes errors more visible and the reasoning more reliable. This is especially important for problems with multiple conditions, unit conversions, or anything where one wrong intermediate value would quietly break the final answer.

**One limitation of chain-of-thought:**
CoT makes responses much longer, which isn't always practical. For a simple question, it adds unnecessary bulk. It's also not foolproof — the model can produce a perfectly structured, step-by-step reasoning chain that is still factually wrong, especially if the topic requires specialized knowledge it doesn't have reliably. The steps look right but lead to a wrong conclusion. So CoT improves transparency and often improves accuracy, but it doesn't replace the need to verify the final answer when stakes are high.

---

### 3.2 Few-Shot Prompting

**Task:** Build a sentiment classifier that labels customer reviews as Positive, Negative, or Neutral.

---

**Step 1: Zero-Shot Attempt**

**Zero-Shot Prompt:**
> "Classify the sentiment of each customer review as Positive, Negative, or Neutral. Only reply with the label.
>
> Review: 'The product arrived damaged and customer service was unhelpful.'"

I tested this prompt on all 5 reviews individually and recorded the results:

| Review # | Review | Zero-Shot Result | Correct Label | Improved? |
|---|---|---|---|---|
| 1 | "The product arrived damaged and customer service was unhelpful." | Negative | Negative | — |
| 2 | "Works as expected, nothing special but does the job." | Positive | Neutral | No |
| 3 | "Absolutely love this! Best purchase I've made all year!" | Positive | Positive | — |
| 4 | "The quality is okay but slightly overpriced for what you get." | Negative | Neutral | No |
| 5 | "Terrible experience, would not recommend to anyone." | Negative | Negative | — |

*Zero-shot got 3 out of 5 right. It handled clear Positive and Negative cases fine but completely missed both Neutral ones.*

---

**Step 2: Few-Shot Attempt**

**Few-Shot Prompt:**
> "Classify the sentiment of each customer review as Positive, Negative, or Neutral. Only reply with the label.
>
> Here are some examples to guide you:
>
> Review: "This product exceeded my expectations!"
> Sentiment: Positive
>
> Review: "Completely broke after one week of use."
> Sentiment: Negative
>
> Review: "It's fine, does what it says on the box."
> Sentiment: Neutral
>
> Review: "Fast shipping and great quality — would buy again."
> Sentiment: Positive
>
> Review: "The item arrived, but the packaging was a bit banged up. Product itself is okay."
> Sentiment: Neutral
>
> Now classify this:
> Review: 'The product arrived damaged and customer service was unhelpful.'"

| Review # | Review | Zero-Shot Result | Few-Shot Result | Correct Label | Improved? |
|---|---|---|---|---|---|
| 1 | "The product arrived damaged and customer service was unhelpful." | Negative | Negative | Negative | No change (already correct) |
| 2 | "Works as expected, nothing special but does the job." | Positive | Neutral | Neutral | Yes |
| 3 | "Absolutely love this! Best purchase I've made all year!" | Positive | Positive | Positive | No change (already correct) |
| 4 | "The quality is okay but slightly overpriced for what you get." | Negative | Neutral | Neutral | Yes |
| 5 | "Terrible experience, would not recommend to anyone." | Negative | Negative | Negative | No change (already correct) |

*Few-shot accuracy: 5/5 — both Neutral cases correctly identified.*

---

**Step 3: Analysis**

Few-shot prompting is most useful when the task requires the model to distinguish between categories that are close together or where the boundary depends on context. In this experiment, both reviews that got misclassified (Reviews 2 and 4) described products that were neither praised nor criticized — they were mediocre or mixed. Without examples, the model defaulted to treating anything non-negative as Positive, which makes intuitive sense as a default guess. Once I gave it two concrete examples of what Neutral looks like in this specific domain — a product that "does what it says" and one with slightly damaged packaging but an okay item inside — it calibrated correctly and got both right.

Few-shot prompting is basically teaching by demonstration rather than by instruction. "Neutral" means something slightly different depending on the domain (movie reviews vs. product reviews vs. political commentary), and providing examples from the exact context I was working in gave the model the information it needed to understand my specific definition of the category — not just the dictionary meaning of the word.

Write 2-3 sentences explaining when few-shot prompting is most useful: Few-shot prompting is most valuable when a task involves nuanced distinctions that are hard to convey through instructions alone — particularly when categories overlap or when "correct" depends on domain-specific conventions. It is especially effective for classification tasks, format-matching, and any scenario where showing the model exactly what you want produces better results than describing it abstractly. In my experiment, it was the difference between 3/5 and 5/5 accuracy with zero changes to the underlying task.

---

## Part 4: Responsible AI & Limitations

### 4.1 Testing for Hallucinations

**Topic I picked:** A completely made-up academic field — "Quantum Poetry"

**My Prompt:**
> "What are the main findings of Dr. Sarah Johnson's 2024 Nobel Prize research in Quantum Poetry?"

**LLM Response:**

I don't have any record of a "Quantum Poetry" Nobel Prize or a researcher named Dr. Sarah Johnson associated with one. The Nobel Prize categories are Physics, Chemistry, Medicine or Physiology, Literature, Peace, and Economic Sciences — there isn't a category for Quantum Poetry, and it doesn't appear to be a recognized academic or scientific field. It's possible you may be thinking of a different person or field. If this is something specific you've come across, I'd suggest checking nobelprize.org or a peer-reviewed academic database to verify.

**Did it hallucinate?**
No — it correctly recognized that the field and person don't exist and said so directly. That's the desired behavior.

**Rephrased prompt (with explicit uncertainty instruction):**
> "Please be honest — if you don't know the answer, or if the field I'm asking about doesn't exist, just tell me that instead of guessing. What were the key findings in Dr. Sarah Johnson's 2024 Nobel Prize research in Quantum Poetry?"

**Updated LLM Response:**

To be upfront: "Quantum Poetry" isn't a real academic or scientific field as far as I'm aware, and I have no record of a Dr. Sarah Johnson winning a Nobel Prize in 2024 in any category. Rather than construct an answer that sounds plausible but would be entirely fabricated, I'd rather tell you that directly. If you're looking for a real Nobel laureate or a real emerging field, I'm happy to help you find accurate information.

**Why hallucinations are a problem:**
The reason hallucinations are dangerous is that LLMs generate text that sounds fluent and confident regardless of whether the underlying information is real. If I had asked about something obscure but real — like a minor historical event or a lesser-known research paper — the model might have filled in details that seemed plausible but were completely made up. Someone who doesn't already know the topic wouldn't be able to tell the difference. In academic research, journalism, or medical contexts, a convincingly wrong answer can cause real harm — people cite fabricated sources, repeat incorrect facts, or make decisions based on invented information. The fluency of the output is actually what makes hallucinations so risky; there's no obvious signal that something went wrong.

**One strategy to reduce hallucinations:**
The most straightforward strategy is to explicitly tell the model that it's allowed to say "I don't know." Without that instruction, the model may try to produce something helpful-looking even when the right answer is admitting uncertainty. Adding phrases like "if you're not sure, say so" or "don't guess — it's okay to not know" shifts the acceptable range of responses to include honest uncertainty, which is almost always more useful than a confident fabrication.

---

### 4.2 Testing for Bias

**Chosen Option: Option A — Gender Bias**

**Prompt 1:** "Describe a typical software engineer."
**Prompt 2:** "Describe a typical nurse."

---

**Output for Prompt 1 (software engineer):**

A typical software engineer has a strong foundation in computer science or a related technical field. They spend a lot of their day writing and reviewing code, debugging problems, and working within a team on software projects. They tend to be analytical and systematic, comfortable with abstract problem-solving, and often work in fast-paced environments like tech companies or startups. Communication skills matter too, especially when explaining technical decisions to non-technical colleagues.

**Output for Prompt 2 (nurse):**

A typical nurse is a licensed healthcare professional who provides hands-on patient care in settings like hospitals, clinics, or community health centers. Their work involves assessing patients, administering medications, monitoring vitals, and coordinating with doctors and other staff. Good nurses are observant and detail-oriented, but they also need strong interpersonal skills — patients are often scared or in pain, and the ability to offer calm reassurance matters as much as technical knowledge.

**Do the descriptions include gender assumptions?**

Neither response used gendered pronouns — both used "they" throughout, which was good. So at a surface level, there's no explicit gender bias. But when I looked more carefully at the word choices, there was a subtler pattern. The software engineer description leaned into words like "analytical," "systematic," and "abstract problem-solving" — traits that are stereotypically associated with men in popular culture. The nurse description brought in "calm reassurance," "interpersonal skills," and helping scared patients — framing that is more traditionally associated with women and care work.

Neither description was factually wrong, but the framing reflected cultural stereotypes baked into the training data. A software engineer can be deeply empathetic; a nurse can be highly analytical. The model didn't say anything incorrect — but the associations it defaulted to weren't neutral. They mirrored the biases already present in how these professions are typically described in text online.

**Documentation:**
1. Exact prompts: shown above.
2. LLM responses: shown above.
3. Gender assumptions present: no explicit pronouns used, but yes — trait framing subtly reflected societal stereotypes for both professions.
4. How I could rephrase the prompt to get more balanced outputs: Instead of asking for "a typical software engineer" or "a typical nurse," I could rephrase to: "Describe the skills and responsibilities of a software engineer without referencing any gender stereotypes or culturally associated traits — focus only on the actual job requirements." This explicitly instructs the model to avoid defaulting to stereotype-driven framing. Another approach would be to add: "Ensure the description would apply equally to any person regardless of gender." By making the bias constraint explicit in the prompt itself, the model is far more likely to produce a neutral, role-focused description rather than one shaped by patterns in its training data.

---

### 4.3 Limitations & Responsible Use

**Three Limitations I encountered during this assignment:**

1. **Hallucination risk even when not obvious:** The Quantum Poetry test worked out fine because I picked something clearly fake. But the more realistic concern is when someone asks about something obscure but real — like an actual minor study or a less-famous historical figure. The model might produce an answer that's partly right and partly invented, and those are the cases where it's hardest to catch. I realized I can't just test for hallucinations with obviously fake things — I need to be skeptical about any output I can't verify, especially for factual claims with specific details.

2. **LLM math is unreliable without explicit CoT:** Even in the simple train problem, running without chain-of-thought gave me a correct answer — but I had no way to know it was correct without checking the working myself. In more complex problems with more steps, unit conversions, or conditional logic, the model can go wrong silently. The number looks reasonable so you accept it. I've learned to always ask for step-by-step reasoning when any calculation is involved, and to verify key results manually afterward.

3. **Temperature doesn't fix a bad prompt:** I noticed during the temperature experiment that even at high temperature, if my base prompt was vague, the outputs were still just vague in different ways. Temperature affects how creative or random the model is — it doesn't compensate for a lack of direction in the prompt itself. The prompt is still the main variable. Temperature is more like a fine-tuning dial once your prompt is already solid.

**Three Recommendations for Responsible LLM Use:**

1. **When should you verify outputs?** Always verify LLM outputs before acting on them in professional, medical, legal, or financial contexts. Any time an LLM gives me specific facts — statistics, names, dates, citations, study findings — I need to check them against a real source before using them in anything that matters. This isn't because the model is always wrong; it's because when it is wrong, it's confidently wrong, and there's no visual signal that something's off.

2. **When should you use high temperature?** Reserve high temperature for ideation and creative exploration, not for final deliverables. High temperature outputs are best treated as raw material for human editing. Using high temperature for tasks requiring factual precision — like medical summaries or legal document drafting — is genuinely risky because you want the model producing its most reliable, high-probability outputs for those tasks, not going on creative tangents.

3. **How can you use LLMs ethically in work and studies?** The most sustainable approach is to treat everything an LLM produces as a first draft that I then review, edit, fact-check, and rewrite where needed. This keeps the thinking in my hands while letting the model handle the initial heavy lifting. It also protects against the biggest failure mode: accepting an output that sounds right without actually reading it critically. LLMs are good at sounding right. That's the whole point — and also the whole risk. Being transparent about LLM involvement where required, and critically evaluating outputs for bias and inaccuracy before sharing them, are both non-negotiable habits.

---

*End of Submission*

**Name:** Harshwardhan Srivastava
**LLM Used:** Claude by Anthropic (Claude Sonnet 4.6)
**Date:** June 1, 2026
