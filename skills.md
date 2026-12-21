# Hands-On Lab - Claude Skills
## Exercise 1: Skills 

**Goal:** Watch Claude load a procedure on its own, only when the task calls for it.

### Load an Existing Skill

**Steps**

1. Click "Customize" in the left sidebar, then the Skills tab.
2. Click the "+" button, then **Skills**, then **Browse skills.**
3. Search for and install the *learn* skill by clicking the '+' button.  Click the "X" in the upper right corner several times to close the windows.
4. Open a new chat and type "/".  You will see all the skills available to your session.  Highlight or type "learn" followed by a topic of your choosing, such as "bitcoin" or "basketball".

**What to notice:** You never said "use the skill." Claude matched the task and loaded it automatically. It works the same way whether you're in a Project or a plain chat.

### Create Your Own Skill
1. Choose something you or your team does the same way every time, such as writing a weekly status update, gaining insights from research, etc. The narrower the task, the more useful the skill. Avoid vague goals like "write better emails."
2. Write down what "good" looks like - Grab a real example of the task done well — an input and the output you'd want from it. This becomes the reference Claude uses to understand the pattern you're teaching it, and it's the single biggest factor in whether the skill actually works.  Examples include:
```
create a skill that will summarize my inbox into the top 5 message that are unanswered
```
**or**
```
I want a skill that turns raw meeting notes into a table of action items with owners and due dates.
Here's an example of notes and the table I'd want back.
```
3. Paste your prompt. Claude will turn this into a skill without you writing any code (Yay!).
4. Check the name and description Claude gave it - Every skill has a short name and a one-line description. Claude reads that description to decide when to use the skill, so it needs to say exactly what the skill is for — "Formats raw meeting notes into an action-item table with owners and due dates" works; "helps with meetings" is too vague and won't trigger reliably.
5. Test it on a fresh example - Confirm the skill actually fires and the output matches the pattern you taught. If it doesn't trigger, the description usually needs to be more specific.
6. Refine one thing at a time - If the output is close but not quite right, tell Claude what to fix and ask it to update the skill. Change one instruction, re-test, and repeat — don't try to fix five issues in the same edit, or you won't know which change worked.
7. If you like what was created, save your skill!

**Reflection question:** A Skill holds procedural knowledge, the how of a task. A Project holds background knowledge, the what and who of a subject. Where's the line for something you do the same way every week, like formatting a status report?

---

## Exercise 4: Connectors 

**Goal:** Give Claude access to a live outside data sources instead of a file you handed it.

> [!NOTE]
> Your IT organization may manage which Connectors you can use, so we recommend that you scroll through the list of approved connectors.

### Steps

1. From your Claude desktop, click "Customize" on the sidebar, then the Connectors tab. 
2. Since your IT organization manages which Connectors you can use, scroll through the list of approved connectors, and if there is one applicable to your role, click on **Connect**.

**What to notice:** Claude didn't summarize a file you gave it. It pulled the actual current record. That's the core difference: Connectors read live systems. Projects and Skills only work with content you've directly provided.



---


