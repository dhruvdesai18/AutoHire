# AutoHire: one-page overview

**An AI hiring pipeline. Post a role, share one link, and AutoHire reads every resume, interviews the strong candidates and hands you an explained shortlist. You make the final call.**

**Try it:** https://autohire-568278938456.us-central1.run.app (sign in with Google; every recruiter gets a private workspace)
**Code:** https://github.com/dhruvdesai18/AutoHire

---

## The problem
A role gets hundreds of applications. Reading them takes days, and every shortlisted candidate then needs a scheduled phone screen. AutoHire automates that first half of hiring.

## How it works

| # | Step | Who |
|---|---|---|
| 1 | Recruiter publishes a role (or describes a whole project and lets AutoHire plan the team). One shareable apply link is issued. | Recruiter |
| 2 | Candidate applies with **just a resume**: no account, no form. | Candidate |
| 3 | The resume is read (OCR) and scored 0-100 against the job description, with matched and missing skills. | AI |
| 4 | **Gate 1:** below 70, the application ends. The candidate always sees the same "thanks for applying" message and never sees a score. | AI |
| 5 | Five interview questions are written from the candidate's own resume and the role. A personal email follows with the link and a 48-hour deadline. | AI |
| 6 | Candidate records answers in the browser: 30-minute window, 2 tries per question, 90 seconds per try. Nothing to install. | Candidate |
| 7 | Recruiter clicks **Evaluate**. Answers are transcribed and scored. | Recruiter + AI |
| 8 | **Gate 2:** below 70 is rejected, 70 or above is advanced. The dashboard shows the full decision trail. | AI recommends |
| 9 | Recruiter reviews the outcome and decides. | Recruiter |

Both 70-point gates are settings, not fixed rules.

## Highlights
- **Live recruiter dashboard:** roles, candidates, scores, matched and missing skills, status and reasoning, with search, filter and sort.
- **"Describe a project":** describe what you want to build in plain English. A four-step AI agent chain (plan the team, define each role, write the job description, review it) produces a role list with a plain-language explanation of why each role exists.
- **Safe by design:** a human reviews the final decision, candidates never see scores, and each recruiter sees only their own roles and candidates.
- **Resilient:** if a shortlist email can't be sent, the applicant is unaffected and the recruiter sees "Email not sent" with a one-click resend.

## Built with
Flask on **Google Cloud Run**, **Firestore** and **Cloud Storage**, **Document AI** (resume OCR), **Gemini 2.5 Flash on Vertex AI** (scoring, questions, audio evaluation, team planning), **Gmail API** (shortlist email), **Cloud Scheduler**, **Google Sign-In**, browser **MediaRecorder** (interview recording). CI/CD through GitHub Actions: tests, then deploy on every push to `main`. 42 automated tests.

## Status and limits
A working portfolio project, deliberately kept simple. AI scoring is a first filter, not a verdict on a person, which is why the final decision stays with a human.
