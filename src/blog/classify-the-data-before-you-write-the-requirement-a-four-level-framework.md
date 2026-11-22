---
title: "Classify the Data Before You Write the Requirement: A Four-Level Framework"
slug: classify-the-data-before-you-write-the-requirement-a-four-level-framework
series: "Cybersecurity Literacy for Business Analysts: What to Ask, and What to Write Down, When a System Holds Sensitive Information"
day: 2
dek: "Not all data needs the same protection. Say which is which before anyone builds anything."
description: "Classify data into four levels before writing requirements, let the business owner decide, and run the exercise in an hour. A framework for BAs."
date: 2026-11-24T06:00:00.000Z
readingTime: 5
linkedinPost: |
  A system that treats every piece of data as top secret is slow and expensive. One that treats everything as ordinary is a breach waiting for a date.

  The way out is a short sorting exercise most projects skip: classify the data before you write the requirement. Four levels, an owner who decides, and an hour of your time.

  The carousel walks through the framework in eight slides. Save it for your next requirements workshop.

  This is day 2 of 5 on cybersecurity literacy for business analysts.

  Read the full article on my website. Link is in the comments.

  Does your organisation have a data classification scheme, and do you know where to find it?

  #BusinessAnalysis #Cybersecurity #DataProtection #Requirements #FlotogBAInsights

  === CAROUSEL SLIDES (PDF already made for you) ===

  1. Cover: Classify the data before you write the requirement

  2. The problem: too tight is slow and costly, too loose is a breach waiting to happen

  3. Four levels: public, internal, confidential, restricted

  4. The highest level in a record sets the level for the whole record

  5. The business owner decides the level, not IT

  6. Run it in an hour: list the fields, propose a level, confirm, record

  7. Follow the data: exports, emails, reports and integrations carry the level with them

  8. Tomorrow: turn the levels into requirements you can test
cover: "/images/blog/day-2-classify-data.jpg"
linkedinFormat: carousel
carouselPdf: "/images/blog/carousels/day-2-carousel-classify-data.pdf"
carouselCaption: |
  A system that treats every piece of data as top secret is slow and expensive. One that treats everything as ordinary is a breach waiting for a date.

  The way out is a short sorting exercise most projects skip: classify the data before you write the requirement. Four levels, an owner who decides, and an hour of your time.

  The carousel walks through the framework in eight slides. Save it for your next requirements workshop.

  This is day 2 of 5 on cybersecurity literacy for business analysts.

  Read the full article on my website. Link is in the comments.

  Does your organisation have a data classification scheme, and do you know where to find it?

  #BusinessAnalysis #Cybersecurity #DataProtection #Requirements #FlotogBAInsights
tableImages:
  - "/images/blog/tables/classify-the-data-before-you-write-the-requirement-a-four-level-framework-table-1.png"
---
<img src="/images/blog/day-2-classify-data.jpg" alt="Text-led cover listing four data classification levels from public to restricted" width="1600" height="900" loading="lazy">

A system that treats every piece of data as top secret is slow, expensive and annoying to use. One that treats everything as ordinary is a breach waiting for a date. The way between the two is a short act of sorting that most projects skip, and it belongs to the business analyst: classify the data before you write the requirement. If you are joining us on day two, here is where we are. This week is five tools for business analysts who write requirements for systems that hold sensitive information. On day one we met the three ideas behind most security requirements, confidentiality, integrity and availability, and saw where security enters everyday analysis work. Today's tool is a way of deciding how much protection each kind of data needs, so that the requirements that follow are proportionate.

## What classification is, and why analysts should lead it

Data classification means giving each kind of information a label that says how sensitive it is, and attaching rules to each label. The rules cover who may see the data, how it must be stored and sent, and how it is handled when it is shared or deleted. Most organisations of any size already have a scheme, usually in an information security policy. The first step is always to find it and use its names, because a requirement that uses the organisation's own words is far easier to get accepted.

Analysts are well placed to lead the exercise because they hold the list of data. Every requirements document, data dictionary or screen design names the fields a system will collect and show. A security team sees a system from the outside, while the analyst knows what is inside it, field by field. Sorting those fields into levels is a natural extension of work already being done.

One point of ownership matters. The level is decided by the person who owns the data in the business, not by the project team and not by IT. The owner understands what harm would follow if the data were exposed, altered or lost, and can say whether a customer list is merely internal or truly confidential. The analyst's job is to facilitate: propose a level, explain the reasoning and record the owner's decision.

Be clear about what classification is not. It is not a judgement about the people who use the data, and it is not a one-off label that never changes. A field can move up a level when it is combined with others, or down when it becomes public. Plan to review the levels when the system changes, and note in the requirements who is responsible for doing so.

## A four-level scheme

Schemes vary, but four levels are common and enough for most projects. The table below shows one version with examples. Treat the names as illustrative and swap in your organisation's own wording.

<p class="table-title"><strong>A FOUR-LEVEL CLASSIFICATION SCHEME</strong></p>

<table>
<thead><tr><th>Level</th><th>What it means</th><th>Examples</th><th>Handling</th></tr></thead>
<tbody><tr><td><strong>Public</strong></td><td>Approved for anyone to see.</td><td>Published marketing text, job adverts.</td><td>No special controls.</td></tr><tr><td><strong>Internal</strong></td><td>For staff. Low harm if it leaks.</td><td>Meeting notes, internal phone lists.</td><td>Staff access only.</td></tr><tr><td><strong>Confidential</strong></td><td>Real harm if shared outside the organisation.</td><td>Contracts, pricing, customer contact details, salaries.</td><td>Named roles only, with access recorded.</td></tr><tr><td><strong>Restricted</strong></td><td>Serious harm or a legal duty if exposed.</td><td>Identity numbers, payment card data, health records, passwords.</td><td>Tightest access, protected in storage and transfer.</td></tr></tbody>
</table>

*Illustrative scheme. Use the names and rules in your own organisation's policy.*

Two rules make the scheme easier to apply. First, the highest level in a record sets the level for the whole record. A customer form that holds a name, an address and one identity number is a restricted record, because the strictest field decides how the whole thing must be handled. Second, personal data about people usually deserves extra care, and many countries have laws that govern it. The rules differ by market, so check what applies to your organisation. This series gives general guidance and is not legal advice.

Classification changes what you write next. A field marked restricted might be masked on screen except for the people who need it, left out of standard reports and blocked from bulk export. A field marked internal might need none of that. The same screen can therefore carry different requirements for different fields, and the classification column is what tells you which. Without it, teams tend to apply one rule to everything, and either the system becomes unusable or the sensitive fields are left exposed.

## How to run the exercise in an hour

Start from the list of fields you already have. For each field or group of fields, propose a level, using the scheme in the table and the examples as a guide. It is quicker to propose and correct than to ask a room an open question, so come with a first draft. Take the draft to the data owner, talk through the fields where you are unsure, and record the decision. A simple extra column in the data dictionary, with the level beside each field, is enough.

Then follow the data. A classification is only useful if it travels with the information, so ask where each kind of data goes after it leaves the main system. Does it appear in reports? Is it exported to a spreadsheet? Is it emailed, printed, or sent to another system or an outside company? Each of those routes needs the same level of care as the original. Many real leaks come not from the system itself but from a copy that nobody remembered to include.

Sometimes a data owner will not engage, saying it is an IT matter or that everything is sensitive. Do not let that stall the work. Offer your draft as a starting point, explain in a sentence what each level means for the people who use the system, and ask only for corrections. If no owner can be found for a set of data, that is itself a finding, and it belongs on the risk list with the sponsor's name beside it.

Watch for two opposite mistakes. The first is labelling everything as confidential to be safe, which sounds careful but makes the controls so heavy that people work around them, often with a personal spreadsheet or a messaging app. The second is leaving data unclassified because nobody was sure, which leaves the project with no basis for any requirement. A reasonable draft, confirmed by the owner, is better than either. Tomorrow we take the levels and turn them into requirements that can be tested.

<strong><em>Go out and be successful.</em></strong>

<strong>Oluwatosin Ogunkoya</strong> <strong>·  Flotog BA Insights  ·  1:1 mentoring and coaching for BAs at every career stage  ·</strong>  [<strong>www.flotogbainsights.com</strong>](/)

<em>TOMORROW</em>

<em>Writing Security Requirements That Can Be Tested - Turn "the system must be secure" into requirements that can be built, tested and accepted.</em>
