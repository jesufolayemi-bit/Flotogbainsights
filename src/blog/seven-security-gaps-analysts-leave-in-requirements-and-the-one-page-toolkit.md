---
title: "Seven Security Gaps Analysts Leave in Requirements, and the One-Page Toolkit"
slug: seven-security-gaps-analysts-leave-in-requirements-and-the-one-page-toolkit
series: "Cybersecurity Literacy for Business Analysts: What to Ask, and What to Write Down, When a System Holds Sensitive Information"
day: 5
dek: "Most security gaps are not clever attacks. They are questions nobody asked."
description: "Seven security gaps BAs leave in requirements, how to close each, and a one-page toolkit that gathers the week's five tools into one table."
date: 2026-11-27T06:00:00.000Z
readingTime: 5
linkedinPost: |
  Most security gaps are not clever attacks waiting to happen. They are questions nobody asked while the requirements were being written.

  Writing "secure" instead of something testable. Forgetting leavers. Treating all data the same. Ignoring exports. Trusting the vendor's word. Leaving admin accounts out. Not asking who handles an incident.

  The carousel has all seven, one per slide, and the article closes with a one-page toolkit that gathers the whole week. Save it for your next requirements review.

  This is day 5 of 5 on cybersecurity literacy for business analysts.

  Read the full article on my website. Link is in the comments.

  Which of the seven have you seen most often?

  #BusinessAnalysis #Cybersecurity #Requirements #CareerGrowth #FlotogBAInsights

  === CAROUSEL SLIDES (PDF already made for you) ===

  1. Cover: Seven security gaps analysts leave in requirements

  2. Gap 1: writing "secure" instead of something testable

  3. Gap 2: forgetting leavers and people who change role

  4. Gap 3: treating all data as the same level

  5. Gap 4: ignoring exports, emails and reports

  6. Gap 5: trusting the vendor's word without evidence

  7. Gap 6: leaving shared and admin accounts out

  8. Gap 7: not asking who handles an incident

  9. Close: the five tools of the week
cover: "/images/blog/day-5-seven-gaps.jpg"
linkedinFormat: carousel
carouselPdf: "/images/blog/carousels/day-5-carousel-seven-gaps.pdf"
carouselCaption: |
  Most security gaps are not clever attacks waiting to happen. They are questions nobody asked while the requirements were being written.

  Writing "secure" instead of something testable. Forgetting leavers. Treating all data the same. Ignoring exports. Trusting the vendor's word. Leaving admin accounts out. Not asking who handles an incident.

  The carousel has all seven, one per slide, and the article closes with a one-page toolkit that gathers the whole week. Save it for your next requirements review.

  This is day 5 of 5 on cybersecurity literacy for business analysts.

  Read the full article on my website. Link is in the comments.

  Which of the seven have you seen most often?

  #BusinessAnalysis #Cybersecurity #Requirements #CareerGrowth #FlotogBAInsights
tableImages:
  - "/images/blog/tables/seven-security-gaps-analysts-leave-in-requirements-and-the-one-page-toolkit-table-1.png"
---
<img src="/images/blog/day-5-seven-gaps.jpg" alt="Text-led cover listing seven security gaps analysts leave in requirements" width="1600" height="900" loading="lazy">

Most security gaps are not clever attacks waiting to happen. They are questions nobody asked while the requirements were being written. Seven of them turn up again and again, and each has a simple fix that costs far less on paper than it does after go-live. If you are joining us on day five, here is where we are. This week is five tools for business analysts who write requirements for systems that hold sensitive information. We have covered the three ideas behind security requirements, a four-level way of classifying data, how to write requirements that can be tested, and an eight-question checklist for sign-off. Today we collect the common gaps, and finish with a one-page toolkit that holds the whole week.

## Seven gaps and how to close them

1. Writing "secure" instead of something testable. A vague wish cannot be built or accepted. Rewrite it as a named role, an action, a condition and a check.

>

2. Forgetting leavers and people who change role. Access tends to accumulate. Ask who removes an account when someone leaves and who reviews access when someone moves, and write both into the requirements.

>

3. Treating all data as the same level. A flat approach is either too heavy or too light. Classify the data, have the owner confirm it, and tie each level to handling rules.

>

4. Ignoring exports, emails and reports. The main system may be well protected while a spreadsheet copy sits in an inbox. Follow the data out of the system and give each route the same care.

>

5. Trusting the vendor's word without evidence. "It is secure" is a statement, not a control. Ask for the specific protections in writing and for how they are checked.

>

6. Leaving shared and administrator accounts out of scope. These accounts can do the most and are watched the least. Ask who holds them, how their use is recorded and who reviews it.

>

7. Not asking who handles an incident. When something goes wrong, speed depends on knowing whom to tell and who decides. Name the owner and the first steps before go-live.

Several of the gaps share a root cause, which is that security is treated as a final check and not as part of the requirements. A late review can find a gap, but it can rarely fix one without rework. The seven gaps move the same questions to the start, where they are a few extra sentences in a document and not a change request in a live system.

Notice that none of the seven needs technical knowledge. Each is a question a thoughtful analyst can ask, and each produces a sentence that can go straight into a requirements document. Taken together they explain why so many security problems are described afterwards as obvious: the answer was available, but the question had not been put to anyone.

The seven gaps also work as a review lens. Take the last set of requirements you wrote, or one that is currently under review, and read it with the seven in mind. Mark each one as covered, partly covered or missing. Most documents come out with two or three missing, and none of them takes long to fix once seen. It is a quick way to improve your own work, and it makes a useful starting point for a conversation with a reviewer who has limited time.

## The week in one page

<p class="table-title"><strong>THE FIVE TOOLS OF THE WEEK</strong></p>

<table>
<thead><tr><th>Tool</th><th>Use it when</th><th>Day</th></tr></thead>
<tbody><tr><td><strong>Three ideas: confidentiality, integrity, availability</strong></td><td>You start any requirements work</td><td>Mon</td></tr><tr><td><strong>Four-level data classification</strong></td><td>You are deciding how much protection data needs</td><td>Tue</td></tr><tr><td><strong>Testable security requirements</strong></td><td>You are writing or reviewing requirements</td><td>Wed</td></tr><tr><td><strong>Eight questions before sign-off</strong></td><td>A design or requirements set is about to be approved</td><td>Thu</td></tr><tr><td><strong>Seven common gaps</strong></td><td>You are reviewing a document or a system</td><td>Fri</td></tr></tbody>
</table>

*Keep this table beside your requirements template. It is the week in five lines.*

Scale the toolkit to the system in front of you. A small internal tool that holds meeting notes needs a light touch: a quick classification, a sentence on who can see it and a check that leavers lose access. A customer-facing system that holds personal and payment data needs all five tools applied carefully, with the security team closely involved. The skill is judging how much is enough, and that judgement improves each time you ask the questions and see what the answers turn up.

Used in order, the tools form a loop. The three ideas give you the questions. Classification tells you how much protection each kind of data needs. Testable requirements turn the answers into something that can be built. The eight questions check that nothing was missed before sign-off, and the seven gaps are what to look for when you review work that is already under way.

## Staying useful without becoming the security expert

A word on boundaries. The aim of the week is literacy, not expertise. You are not expected to design encryption or run an investigation, and pretending otherwise would do harm. What you are expected to do is ask, write down, and know when to bring in the people who are experts. A good analyst says plainly, "This needs the security team to look at it", and says it early.

To build your confidence, ask the security team for twenty minutes. Ask them to walk you through the organisation's data classification and access policies, and which questions they most often wish analysts had asked. Most security teams are glad to be asked, and the conversation tends to produce a relationship that helps on every later project. Read the policy documents yourself too. You will recognise much of their language from this week.

Keep learning in small pieces. Follow your organisation's security notices, notice which incidents make the news and ask what requirement could have prevented them, and keep a short list of questions that worked well on past projects. A personal checklist built from real experience is worth more than any template, and it is something you can share with colleagues when they ask how you thought of it.

Security literacy also sets you apart. Hiring managers notice analysts who raise access, data and incident questions without being prompted, and projects trust them with more sensitive work. Whatever your next role is, being the person who asks the right security question at the right moment is a skill that travels with you. Next week we move to a different topic: AI tools for the working analyst, and how to use them with care.

<strong><em>Go out and be successful.</em></strong>

<strong>Oluwatosin Ogunkoya</strong> <strong>·  Flotog BA Insights  ·  1:1 mentoring and coaching for BAs at every career stage  ·</strong>  [<strong>www.flotogbainsights.com</strong>](/)

<em>NEXT WEEK</em>

<em>AI Tools for the Working Analyst - Which tools are worth your time, and how to use them with care.</em>
