# bash.ai — Engineering Intern Challenge
## Task 1: Candidate Card Component

Welcome! This is a short practical challenge for the 
bash.ai engineering internship. Take the time you need to do it well
and refer to your email from Bash team for submission deadline.

---

## The Brief

Build a single React component called `CandidateCard` 
that displays a candidate's interview status on a 
hiring dashboard.

---

## Component Props

Your component must accept these props:

```typescript
type CandidateCardProps = {
  name: string
  role: string
  experience: string
  skills: string[]
  status: 'pending' | 'scheduled' | 'completed' | 'rejected'
  interviewDate?: string
}
```

---

## Requirements

These are non-negotiable — your submission must 
meet all of these:

**Functionality**
- Each status value must have a distinct visual 
  treatment — different colour, badge style, or 
  indicator so a user can tell statuses apart 
  at a glance
- Skills must display as pills
- If there are more than 3 skills, show the first 
  3 and a "+N more" indicator for the rest 
  (e.g. "+4 more")
- If interviewDate is provided, display it on 
  the card. If it is not provided, the card 
  should still render cleanly without an 
  empty space

**Code**
- Written in TypeScript — use proper types 
  throughout, avoid using `any`
- Use Tailwind CSS for all styling — no 
  separate CSS files
- Component must be responsive — it should 
  look good on both mobile (375px) and 
  desktop (1280px)

**Demo page**
- Include a page (App.tsx or index.tsx) that 
  renders at least 4 CandidateCard instances 
  showing all 4 different status values with 
  realistic example data

---

## Bonus (optional)

These are not required but will stand out:

- Add a hover state to the card
- Add a click handler that logs the candidate 
  name and status to the console
- Make the component accessible — proper 
  semantic HTML, aria labels where relevant
- Write a short comment in the code explaining 
  one decision you made

---

## Tech Setup

- Use **React** with **TypeScript** — Vite is 
  perfectly fine, Next.js is also fine
- Use **Tailwind CSS** — install it fresh or 
  use a starter template
- No other UI libraries please — we want to 
  see your own component work
- Node.js 18 or higher

---

## What We Expect From Your Submission

**Your forked repo must include:**

1. A working component that meets the requirements
2. A `README.md` in your fork that explains:
   - How to run your project locally 
     (step by step — assume we know nothing)
   - Any decisions you made that you want 
     to explain
   - What you would improve or add with 
     more time
   - Which AI tools you used, if any, and 
     specifically what you used them for
3. A **Loom video** (2–3 minutes) where you:
   - Show the component running in the browser
   - Walk through one part of your code and 
     explain a decision you made
   - Tell us what was hardest and how you 
     got past it

---

## How to Submit

1. Click **"Use this template"** (green button 
   top right) to create your own copy of 
   this repo
2. Build your solution in your copy
3. Fill in the submission form here: 
    [Microsoft Teams Form](https://forms.cloud.microsoft/Pages/DesignPageV2.aspx?prevorigin=shell&origin=RevampFRE&subpage=design&id=a88LwOmZ30ON9VtTFVLBD21w3Rajd8RHsVNd0h2GegpURU9XQ0xXNlVBN1NaUThXQ0VLWlhFT0xNMy4u&analysis=false)
   — include your repo link and Loom URL

---

## A Few Things Worth Knowing

- We actively encourage using AI tools — 
  Cursor, Claude, Copilot, whatever you use 
  normally. Just be honest about it in your 
  README.
- We care about how you think, not just 
  whether it works. A clean, considered 
  solution that does less is better than a 
  messy solution that does everything.
- There is no single right answer. We are 
  looking at your decision-making, not 
  checking against a perfect solution.
- If something in the brief is unclear, 
  make a reasonable assumption and document 
  it in your README. That is what real work 
  looks like.

---

## Questions?

Email **prod@bash.ai** with the subject line 
`Engineering/Intern Challenge Question — [Your Name]`.

We will reply within 24 hours.
