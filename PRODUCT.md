# PRODUCT.md

## 1. Who loses the most when a question is broken?

Students lose the most. A wrong answer key is the worst case: it marks correct students as wrong, and the students who understood the topic best are hurt most. A missing option, value or figure leaves a student unable to answer at all. This happens to every student who meets the question, until faculty fix it.

The design reflects this:
- Wrong answer keys carry the highest weight in the review queue. Cosmetic fixes such as spelling carry the lowest.
- The urgency of a question is weight × AI confidence × number of different students reporting it, so a problem several students hit rises to the top.
- The student gets a short, kind reply, written for a stressed 17-year-old, in the language they used. The reply promises a fix only when one is safe to promise.

## 2. What would I never let the AI auto-apply?

The AI never writes to a live question. It proposes, code checks the proposal, and a faculty member approves. The route called `auto_apply` only means a proposal passed every safety check and is low-risk enough to approve quickly. The console still records a human decision for each one.

Even with that review step, I would never let the AI apply these on its own:
- **Answer key changes.** JEE and NEET questions involve complex maths and science that a model can get wrong, and a wrong change affects every student. The console asks for a second confirmation, and these are excluded from bulk approval.
- **New or rewritten solutions, and changed numbers in a question.** A confident but wrong fix looks correct to a student.
- **Anything the student's comment asks for.** The comment is treated as a lead, never an instruction. A comment that looks like a command can never be routed to `auto_apply`.

Only word-level fixes (spelling, stray tags, exam labels) are suitable for fast, bulk approval.

## 3. One metric to watch in week 1

**Schema accuracy:** the percentage of model responses that follow the required output format on the first attempt.

The whole pipeline depends on structured output for validation, defect classification and the console. A drop in this number is the earliest sign that a model change or prompt change has broken something, before it shows up as wrong fixes.

## 4. One idea beyond this brief

**Live triage.** Let a reviewer paste a new report into the console and see the verdict, evidence and proposed change straight away, with changes highlighted and nothing applied. A first version of this exists as "Try a new report".

Combined with schema accuracy tracking across benchmark runs, it makes the system easier to test and improve, while final decisions stay with faculty.
