# Introduction to OpenLearn

On your first visit, enter your name and choose **Continue**. Choose **Open folder**, select a new folder and choose **Import onboarding module**.

**Unit 1 → Start here** opens automatically. Choose **Your first reading** under **Materials**. You can read both units offline. OpenLearn is included and needs an internet connection to give feedback.

## Study with Socrates

In **Socratic** mode, open **Start here** for each unit. Socrates checks off your work automatically.

1. In Unit 1, select a passage in **Your first reading**. Choose **Ask** and send a question. Then submit the quiz using **Answer in chat**.
2. On page 2 of **Reading with purpose.pdf**, select the library rule, situation and question. Explain your decision about Leila.
3. In Unit 2, open **Exercises → AI and human thinking**. Select the question and submit an opinion essay of 90–110 words with a reason and an example.

Ask “What’s my progress?” in chat to see all three. Your answers stay in the unit chat. Clearing the conversation removes the text and keeps completed ticks.

## Practise with Plato

Plato starts with an empty grid. A blue dot appears on Plato’s portrait when you unlock practice. Each exercise opens its own activities, so you can study in any order.

| Complete with Socrates | Unlock in Plato | Optional practice |
| --- | --- | --- |
| Ask a question and take the quiz | Find your way, a five-question quiz | — |
| Apply the library rule | The lab booking | The cancelled booking |
| AI and human thinking | When does a hint help? A 60–90 word reflection | Ask for a better hint |

The quiz and challenges explain each correct answer. For the reflection, use the checklist to review your writing. With coaching on, you earn **2 XP** for each study exercise and **10 XP** for each practice activity. Repeating an activity won’t earn the same points twice.

## Try a question

1. Select the question and all three choices in the reading. For a written response in a PDF, include the rule and the question.
2. Choose **Answer in chat**. The selected text appears in a draft. Nothing is sent yet.
3. Write your choice and explain why, or write your own response to the prompt. Choose **Send** when you’re ready.
4. Use the feedback to check your reasoning.

Choose **Ask** to ask your own question about a passage. Choose **Copy** to paste it into your notes.

## Adapt the course

Each unit has a short summary in `Instructions.md` and readings in `Materials/`. Write questions as ordinary text. For multiple choice, include A, B and C in the text of the options so they travel with the selection.

Export handouts and slides as PDFs with selectable text. Keep the question and any rule it depends on together on one page. Make sure any length instructions agree with the word limits in the activity.

Keep a short Markdown brief for each task in its unit’s `Assignments/` folder. Give it a permanent `id` in [exercises.yaml](.openlearn/exercises.yaml). Each `brief` path starts at the repository root. Set `source` when the selected question lives in a separate reading or PDF. List distinctive question phrases under `includes` and explain what a sufficient answer demonstrates in `criterion`. Optionally require a passage question with `requiresAsk: true` or set inclusive word limits with `words: [90, 110]`. Keep private information and answer keys out of the guide.

Use [plato.yaml](.openlearn/plato.yaml) for Plato’s welcome and practice activities. Keep IDs stable when editing the same activity. Set `exercise` to the study exercise ID. OpenLearn checks that the unit matches. Reuse a topic to connect two activities that practise the same skill. Number answer choices from 1.
