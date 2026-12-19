# What is AutoHire?

**AutoHire is a tool that handles the slow, repetitive first half of hiring for you: reading resumes, picking out the strong ones, and running a first-round interview. You only step in to make the final call.**

You post a role. People apply by uploading a resume. The rest happens on its own, and you watch it unfold on a live dashboard.

**Try it:** https://autohire-568278938456.us-central1.run.app (sign in with Google; every recruiter gets a private workspace).

---

## The problem it solves

Anyone who has hired knows the pattern:

- A role gets **hundreds of applications**, and most are not a fit.
- Reading them all takes days. Good candidates get buried or contacted too late.
- Each shortlisted person then needs a phone screen, which means scheduling, calendars, no-shows and repeated questions.

AutoHire takes over that whole stretch. By the time you look at a candidate, they have already been read, scored, interviewed and assessed.

---

## What it looks like for you (the recruiter)

![The recruiter dashboard](screenshots/dashboard.png)

1. **Publish a role.** Type a title and a rough description. AutoHire tidies it into a clean, structured job post and gives you **one shareable link**. Post it on LinkedIn, in an email, anywhere.
2. **Watch candidates arrive.** Each applicant appears on your dashboard with a score, their matched and missing skills, and where they are in the process.
3. **Review the results.** For anyone who completed the interview, click **Evaluate**. AutoHire listens to their answers, writes a transcript, scores each answer, and shows an advance or reject recommendation with the reasoning.
4. **Make the final decision.** AutoHire advises. You decide.

### Don't know what team you need?

If you're starting a project rather than filling one role, there's a **"Describe a project"** option. Describe what you want to build in plain English, for example "a mobile app that tracks deliveries". AutoHire works out which roles the project needs, how many of each, and *why*, then writes a job description for every role.

![Describe a project](screenshots/team-plan.png)

Each role comes with a plain-language explanation, so you can follow the reasoning even if the technical side is unfamiliar.

![Why each role exists](screenshots/team-plan-explanation.png)

---

## What it looks like for the candidate

Candidates get a deliberately simple experience.

![The apply page](screenshots/apply.png)

- **Apply with just a resume.** No account, no long form, no retyping their work history. Drag and drop the file and they're done.
- **A fixed, friendly response.** Everyone sees the same "thanks for applying" message, whether they pass or not. Candidates are never shown a score or an automatic rejection screen.
- **Shortlisted candidates get a personal email** with a link to a short interview, to be completed within 48 hours.
- **The interview is recorded in the browser.** There's nothing to install and nobody to schedule with. It has **5 questions** written specifically from the candidate's own resume and your role. They get **two tries per question** and 90 seconds per try, within a 30-minute window. If they don't finish everything, whatever they recorded is still submitted.

![The interview page](screenshots/interview.png)

---

## The journey of one application

| Step | What happens | Who does it |
|---|---|---|
| 1 | Candidate uploads a resume | Candidate |
| 2 | The text is read out of the file (even from scans or unusual layouts) | AutoHire |
| 3 | The resume is scored 0–100 against your job description, and the candidate's name and skills are picked out | AutoHire |
| 4 | **Gate 1:** below 70, the application ends here. 70 or above moves on | AutoHire |
| 5 | Five interview questions are written from the candidate's own resume | AutoHire |
| 6 | A personalised email goes out with the interview link and a 48-hour deadline | AutoHire |
| 7 | The candidate records their answers | Candidate |
| 8 | You click **Evaluate**. Answers are transcribed and scored | You trigger it, AutoHire does the work |
| 9 | **Gate 2:** below 70 is rejected, 70 or above is advanced | AutoHire recommends |
| 10 | **You review the outcome and decide** | You |

The 70-point cut-offs are settings, not rules carved in stone, and can be changed.

---

## Questions you might have

**Does AI make the hiring decision?**
No. The AI reads, scores and recommends, and every step shows its reasoning on the dashboard. A person reviews the final result.

**Is it fair?**
It scores only what is in the resume text and the interview answers, against the job description you wrote. It doesn't look at photos or anything outside those documents, and it applies the same criteria to every applicant. Like any automated screening, it is a first filter and not a verdict on a person. It works best as a time-saver that surfaces candidates to look at, not as something to rely on blindly. That's why the human review step exists.

**What do rejected candidates see?**
The same polite "thanks for applying" as everyone else. They never see a score.

**Can candidates see each other, or see who runs the system?**
No. The apply and interview pages show only the role and the AutoHire name.

**Is candidate data private?**
Each recruiter only sees their own roles and candidates. A recruiter can delete a role at any time, which also removes its candidates' files. The privacy page on the site explains the details.

**What if the email doesn't go out?**
The applicant is never affected. They still see the normal confirmation. On your dashboard that candidate is flagged **"Email not sent"**, with a one-click **Resend** button.

---

## In one sentence

> Post a role, share one link, and AutoHire reads every resume, interviews the strong candidates, and hands you a ranked, explained shortlist, so your time goes to talking with the best people instead of sorting through everyone else.

---

*AutoHire is a working portfolio project built on Google Cloud. For the technical details, see the [README](../README.md).*
