During this engagement we’ll post brief weekly or bi-weekly-ish reports on the activities that have taken place during this project.

---

## PHASE 4 - August 2019 to present

### June 30, 2020

Hello. As you can imagine, recent months have been full of twists and turns, and this initiative has been actively nurturing partnership opportunities while improving the core software package we've built. We're happy to say the Eligibility APIs Initiative is moving forward with a partnership in the state of Virginia, and we crafted a light strategy document to contextualize it. Read on for more details.

#### Eligibility APIs + SNAP Benefit Calculators 

The Human Services Eligibility APIs Initiative is partnering with the [Virginia Poverty Law Center](www.vplc.org) (VPLC) to test out an API-driven SNAP benefit calculator.

Here’s why we are collaborating, what we hypothesize will come from the collaboration, and where we’ll go next if the collaboration is successful. 

#### What is a SNAP benefit calculator?

From the [Center on Budget and Policy Priorities](https://www.cbpp.org/research/food-assistance/snap-online-a-review-of-state-government-snap-websites): 

_Benefit calculators are similar to eligibility screening tools; however, they also provide users with an estimate of the amount of benefits for which they might qualify. In addition to the perception that they are not eligible, a major reason low-income individuals do not participate in SNAP is they often believe that they would only receive a low amount of benefits. By giving interested individuals an estimate of their potential benefit amount, a benefit calculator addresses this concern and helps the individual to assess whether applying for assistance would be worth their time and energy._

#### What is our SNAP Eligibility API prototype? 

A software package that contains logic for the core rules of SNAP eligibility, with the ability to configure per-state. (Each state modifies the core federal SNAP rules to a certain extent.) 

As an API, this software package can be used by other software — such as a benefit calculator — to model and estimate SNAP eligibility. 

#### What do we expect to see by building benefit calculators using the SNAP Eligibility API prototype? 

We hypothesize that building benefit calculators using our SNAP Eligibility API will deliver benefits over the short, medium, and long term: 

* _Short term:_ The SNAP Eligibility API can be used to more quickly spin up benefit calculators that are mobile-friendly, plain language, and user-friendly. 

* _Medium term:_ Because the SNAP Eligibility API is transparent (open-source) and verifiable (automated tests), in the medium term we hypothesize that it will allow more rapid implementation of new rules such as emergency allotments, as we wrote about on the 18F blog. 

* _Long term:_ The API is designed so that it can be used to power more than one benefit calculator, across multiple states and/or organizations. Over the long run, we hypothesize this could be a working example of a shared software component — allowing organizations to pool resources for maintenance, feature development, and translations into other languages. This would also show the value of building eligibility software in an API-driven way. 

#### How will we test the Virginia SNAP calculator? 

We are working with Salaam B. of the Virginia Poverty Law Center to set up usability testing sessions over the next two weeks, with Virginia Legal Aid attorneys and with Virginia SNAP applicants. 

We are also setting up usability testing using usertesting.com, scheduled to start on Wednesday July 1. 

Based on the results of these usability tests, we will go through a round of improvements to the benefit calculator and possibly seek additional visual design input as well. 

We aim to publish an initial version of the calculator on the VPLC website within the next 4-5 weeks. Because the calculator is built purely with HTML, CSS and Javascript, deployment should be as simple as publishing the static content to VPLC’s WordPress site. 

#### Where might we go next in the Virginia SNAP space?

We may learn from our usability testing that our calculator needs to be improved before we can deploy it successfully to the public. We’ll react to that information as we get it.

If usability testing reveals that the minimum viable product (MVP) of the tool doesn’t yet address critical user needs, we may choose to add features to make it more viable (e.g. information about what documents will be required for a successful SNAP application, a document uploader functionality, etc.) and retest. 

If the calculator tests successfully, we will deploy with VPLC and could even use that as a springboard towards deeper usage in Virginia - either by other Virginia nonprofits, or by Virginia Department of Social Services, perhaps eventually as an official Online Application for SNAP in a State (a la GetCalFresh in California). (Depending on the nature of the work, this may extend beyond the remit of the Eligibility APIs Initiative and either spin off a new 10x pitch or, if an appropriate partner is identified, an 18F project.)

#### What will we do to scale Eligibility APIs beyond Virginia SNAP?

If we successfully test and launch a Virginia SNAP benefit calculator in collaboration with VPLC, we will focus our efforts on expanding the breadth of that tool’s usage. There are two primary paths towards this goal:

**1) Increase the number of states using our tool:**

**Eligibility APIs as shared software:** Offer this benefit calculator product to more organizations in different states. 

* _Value:_ Shows how building in an API-driven way can enable shared software between states, helping states reduce the cost of maintenance and building out new features. 
* _Dependency:_ Partnership/interest from SNAP policy experts or program operators in additional states.
* _Notes:_ The State Software Collaborative at the Beeck Center could be a natural collaborator in this work.

**2) Increase the number of human services eligibility APIs:**

**Eligibility APIs as integrated eligibility:** Write eligibility APIs for additional programs, so a benefit calculator could check eligibility for multiple programs using one user input (we’ve seen in multiple states that checking eligibility for multiple programs is an important user requirement). This would provide evidence for the value of emphasizing API-driven approaches in procurement language. 
 
* _Value:_ Begin to create an eligibility API ecosystem where multiple programs utilize the technology.
* _Dependency:_ Partnership with program policy experts at the state, federal, or local level.


### February 18, 2020 - March 6, 2020
 
Update time! The Eligibility APIs team has gotten a _lot_ done in the last few weeks, despite some sick time, some vacation time, and an overall air of national unease. We hope you’re being safe and taking good care of yourselves and your friends and family.

At 18F, we’re fortunate enough to have a distributed, or “remote first” workplace. If you’re finding yourself faced with distributed work for the first time, due to coronavirus circumstances, we have a couple blog posts about working remotely that you might find helpful for yourself or your organization:
* [18F Blog: Best practices for distributed teams](https://18f.gsa.gov/2015/10/15/best-practices-for-distributed-teams/)
* [forthcoming 18F blog post about distributed work - link to come when it’s published!]

Back to the updates:
 
_What we did in this sprint_
 
* Started to build our understanding of states’ thoughts on the project idea, as well as some concerns they may have with the way our theorized solution allocates control/power over the system outputs. 🤔
* Had a bevy of internal 18F meetings with some of our experienced colleagues in the Human Services portfolio. We learned about a Medicaid precedent for states to team up and build tech together, across state lines, which is very exciting and suggests some alternate routes towards systemic transformation! 🤖
* Attended an Illinois Department of Human Services meeting, learned about many tech challenges facing IL human services systems, and made contacts who could (fingers crossed) help spark a partnership. ⚡️
* Further refined our user interview protocol for building our understanding of the Head Start grantee experience. 📜
* Improved technical section of project README for smoother onboarding and handoffs. 👨‍🏫
* Connected with an expert and friend-of-the-show at Georgetown’s Massive Data Institute to further identify leverage points in the typical state/federal program interaction. 📏 
* Built out a prototype SNAP API as well as a prototype SNAP eligibility pre-screener to show the API’s capability. We checked in with our SNAP partner along the way, and found that our modeling is accurate. 🎯
* Deployed a demo of the prototype to Cloud.gov! ☁️
* Reached out to HHS’s Assistant Secretary for Planning and Evaluation office about the potential to leverage some of our work to create a Federal Poverty Level API. 💻
* Not project-specific, but Alex published a [post on the 18F blog](https://18f.gsa.gov/2020/03/05/readmes-for-you-and-me/) about how people can create READMEs to help their teammates understand how best to work with them. Mike created a README in response. This is a great technique that we’d be thrilled for our readers to learn about and adopt!
 
_What’s up for the next sprint_

* Continue discussion re: Federal Poverty Level API
* Further refinement of SNAP API prototype; adding new eligibility criteria
* Contact several state program staffers who work on SNAP and/or Medicaid eligibility systems, to learn more about their workflow and where/if an eligibility API would make a significant impact.


### January 30, 2019 - February 14, 2020
 
Hi again! Here’s what the 10x Eligibility APIs Initiative has been up to for the last couple weeks.

First off: We’re happy to officially announce our second partner for Phase 4: **Supplemental Nutrition Assistance Program (SNAP)**, within the U.S. Department of Agriculture’s Food and Nutrition Service Agency. SNAP serves roughly 40 million Americans and is a critical service for its recipients. We’re humbled and honored to have an opportunity to partner with them on this work.
 
_What we did in this sprint_
 
* Mike interviewed a Head Start grantee based in Massachusetts to learn more about the on-the-ground challenges inherent in running a Head Start program, and where there may be a good use for an eligibility API. 🎤
* Mike created an interview protocol for our Head Start partners to review with their colleagues as part of recruiting for more grantee interviews this sprint. 📜
* We formally kicked off our partnership with our federal SNAP team and began exploring SNAP’s eligibility rules. 📏
* Alex began modeling financial elements of SNAP’s eligibility, and we reviewed a very early, partial prototype with our partners and got some very useful feedback for tuning it! 👷‍♂️
* Alex built a very simple Federal Poverty Level (FPL) API that could be used to power both the SNAP and Head Start financial calculations. Alex also reached out to former colleagues at Code for America to learn from their experiences running a Federal Poverty Level API. 💻
* We called in TTS’s Office of General Counsel to help us explore and de-risk open-source licensing questions related to our usage of the very helpful OpenFisca rules-as-code tool. 🏛
 
_What’s up for the next sprint_
* Reviewing the grantee interview protocol with Head Start 🔎
* Continued collaborative work with Head Start - and soon, grantees! - to solidify a problem statement to ground an API-powered application  🕵️‍♂️
* Alex will meet with a community organization in Chicago that works with SNAP beneficiaries to learn more 🏢
* Further work with our SNAP partners to show our prototype to some other SNAP federal level staff to get their feedback on it, and learn from their perspectives 📣
* Alex will convert the SNAP Python script he built into an OpenFisca-powered API 🔌


### January 4, 2020 - January 29, 2020

This weekly ship is more like a monthly ship. Apologies for the delay, but on the plus side: we got a **lot** done! 🚀

Here’s what happened during this sprint:

_What we did in this sprint_

* Mike presented the Eligibility APIs Initiative at 10x’s Lightning Talk, a public webcast hosted by digital.gov where active 10x teams shared about their projects ⚡️
* Alex deployed our first Head Start prototype API, powered by OpenFisca, to cloud.gov ☁
* Alex also prototyped a front-end UI pre-screener based on Head Start’s eligibility rules, using the US Web Design System ✨ 🇺🇸
* Connected with the other 18F team working on a project with Head Start to learn from each other 🎓 🤓
* Had several productive coworking meetings with Head Start to better understand their problem space and identify a real-world application for the eligibility API 🔎
* Met with our TTS colleagues working as Presidential Innovation Fellows in the VA to understand their work in the eligibility space and their path towards API-ifying certain parts of the user journey for VA customers 🦅
* Spoke to several very knowledgeable colleagues in the human services space to better identify effective leverage points within the eligibility workflow 🔄
* Connected with colleagues in HUD, via the Centers of Excellence, to explore the applicability of our model within their operational space 🏢
* As always, continued ongoing conversations with other potential partners as we seek 1-2 more partnerships during this phase. If you believe your agency may be a fit, please contact us! 👥 👋

_What's up for the next sprint_
* More collaborative work with Head Start to solidify a problem statement to conceptualize an application around
* Sketch out prototype for a Federal Poverty Level API that could power both the Head Start Eligibility API and an eligibility API for our second human services partner


### December 21, 2019 - January 3, 2020

Happy New Year! We hope all our readers had a happy and restorative holiday season, and we wish everyone the best for 2020.

Here’s what got done during this sprint:

_What we did in this sprint_

* Took some time to hang out with our friends and families for the holidays. ✨
* Alex learned more about OpenFisca and used it to build an early prototype of Head Start’s eligibility rules. 🤖
* Alex also began work on getting the prototype deployable via Cloud.gov! ☁️
* Mike made a new introduction deck that can be delivered in 10 minutes, for those 30 minute meetings where everyone spends the first few minutes getting settled and then has to leave early. 🙃
* Mike started work on a presentation deck for onboarding internal teammates/colleagues who could help us with partner outreach.
* We did some housekeeping, cleaned up all our project notes and improved our WIP tracking in Trello.
* We re-initiated one ongoing partner conversation and solidified a commitment to work together in early 2020! More details to come soon. 🎉
* We scheduled presentations to other future partners/colleagues for the coming sprint.

_What's up for the next sprint_
* Demoing our OpenFisca-powered prototype to our Head Start partners
* Working with Head Start to dive into the conversation about who among their audiences could best utilize an eligibility API, and how
* Regrouping with our new pending partner to iron out expectations and scheduling, and see if we can get a jump on any work before they become available in February/March
* Meeting with GSA colleagues within the Centers of Excellence and the Office of Evaluation Sciences to introduce them to the initiative

### December 9 - December 20

We're happy to announce that we've begun work on our first Phase 4 Discovery Partnership with the *Office of Head Start*! This week we had a kick-off and our first working session. We're digging into understanding the eligibility rules and the unique operational parameters of the Head Start program, as well as its relationship with its grantees and beneficiaries.

*What we did in this sprint*
- Onboarded Alex!
- Kicked off discovery with Head Start
- Began analysis of Head Start eligibility rules and operations
- Began technical investigation to evaluate [OpenFisca](https://openfisca.org/en/) as a possible fit for project needs/goals
- Set a time for a wider combined team check-in in January (perhaps onsite)

*What's up for the next sprint*
- Continued outreach to new potential partners (3 active conversations ongoing)
- Alex will begin technical prototyping to understand what an eligibility API for Head Start rules might look like
- Further collaboration and inquiry into possible real-world applications for a Head Start eligibility API

*Special note*

This week was [Ed Mullen](https://github.com/edmullen)’s last week at 18F. Ed has been in many ways the main architect of this project’s vision and he has guided it purposefully and carefully during its previous phases. He’s been incredibly inspirational to us both and we wish him the best in his future endeavors (and aim to keep him in the loop on this work!). :tada: THANK YOU ED!! We love you. :tada:

### November 12 - December 6

This recap has been a little delayed because some of our prospective partner talks took a little longer to unfurl than expected, and I (Mike) turned my attention towards other projects while waiting so as to preserve our budget. However, we have some exciting news:

* 🎉 Alex Soble, consulting engineer, has joined the team, and is ramping up on previous project phases and our existing codebase! 🎉
* 🚀 We've locked-in the beginning of our first Phase 4 discovery partnership project for the week of December 16! 🚀

Pretty soon these updates will start getting _very substantive_!

### October 28 - November 8

This was a productive sprint! We:

* Met with another potential federal partner and introduced the initiative to them.
* Worked with 18F staffing to identify an engineer who will join the team shortly.
* Identified and planned work for the team to dig into once it's fully staffed.
* Continued other ongoing partnership conversations.

### October 14 - 25

This sprint continued to be about securing partnership and planning for project management. Things took a bit of a slowdown due to some operational yearly 18F/GSA work, but we're back at it now!

* Futures thinking activities and partner rubric definition
* Ongoing staffing conversations for Phase 4 discovery partnership
* Further outreach and conversation with potential discovery partners
* Check-in with some private sector associates about ongoing work in the eligibility rules community

### October 7 - 11

This was an exciting and productive week! We're moving forward with our first Phase 4 discovery partnership (more information to come soon).

* Planning/collaboration sessions with members of the [18F](https://18f.gsa.gov) Human Services Portfolio
* Began staffing inquiry for first Phase 4 discovery partnership
* Further outreach and conversation with three more potential discovery partnerships

### September 23 - October 4

It's time to get back to regular updates.

The team is currently meeting with programs to introduce the APIs Initiative to them and explore what partnership could look like. We're hoping to have at least one partner identified, and to begin ramping up on their eligibility rules, within the next month. We'll introduce an engineer to the project team once it looks like we have a likely partner, so as to keep our burn rate as light as possible until there's active programming work to do.

* Met with 2 potential program partners
* Spoke with the team at the NYC Mayor's Office for Economic Opportunity about parallels between our initiative and their work on [ACCESS NYC](https://access.nyc.gov), a public screening tool that allows NYC residents to check their eligibility for a variety of social services.

### Phase 4 Background

The main purpose of this phase is about expanding our partnership to new programs with different eligibility requirements, so we have to make sure that the story we're telling is clear. This phase began with a couple months of ramp-up for new team member Mike and a review/refinement of our explanatory materials. Mike's ramp-up was a good opportunity to run these materials through the perspective of a new project participant. Our next step is to identify our next partners. Once we've done so, we'll begin to work with policy subject matter experts at the partner agency to build our understanding of the program's eligibility rules.

---
 
## PHASE 3 - October 1, 2018 to June 2019

### Weeks 19, 20: Feb 4-15

Work got back to normal in the last two weeks. Everyone was available and had work to do. Our partners made themselves available to work collaboratively. 

**This week we:**

- Returned to a full development sprint, including bringing all partners into sprint planning and review/retro.
    - See [work completed this sprint](https://github.com/18F/eligibility-rules-service/milestone/3?closed=1) and [work that didn't get finished](https://github.com/18F/eligibility-rules-service/milestone/3).
- 18F, FNS, 10x folks met in Alexandria for a project update and discussion with TMF representatives about possible future funding opportunities. 
- Worked with National Office, Southeast Region, and FL DCF to nail down registration app questions. ( [Mockups](https://gsa.invisionapp.com/share/HGPCH794DE8), [Issue](https://github.com/18F/eligibility-rules-service/issues/118) )
- Convened the first meeting of our [advisory panel](https://github.com/18F/eligibility-rules-service/wiki/Weekly-recaps#18f-advisory-panel)
- Met with DCF IT team for the first time.
- Met with GSA translation services and determined we will be able to deliver a Spanish version of the registration app.

**Risks:**

- Our hope for the registration app has been to build an MVP version for FNS that can be deployed on FL DCF cloud infrastructure. That path is less certain now given our current understanding. This week we need to identify a path forward.

**Upcoming sprint goals:** 

- Complete eligibility rules service
- Finalize all registration app fields/data
- Registration [data persistence](https://www.techopedia.com/definition/8842/persistence-computing) is complete

---

### Week 18: Jan 28-Feb 1 + Shutdown

#### The federal lapse in government funding affected the progress of this project. 

During the partial government shutdown, the team was not able to work on this project. So that set us back five weeks (Weeks 13-17). However, we are able to push out our end date, which we are now projecting as late April, and keep the team together. 

This week we have been getting the gears moving again. There has been a lot of correspondence, planning and scheduling, and development has begun again. Next week we will start [Sprint 3](https://github.com/18F/eligibility-rules-service/milestone/3) with a planning session on Tuesday and Review on Feb 14.

Prior to the shutdown, we failed to report out about weeks 10-12. This was actually a pretty exciting phase, so I'll catch up here. 

#### We're expanding the scope of our MVP.

Our original scope was focused on developing a web service to evaluate anonymous data submitted to the service via the API, run the data against the rules, and send back a response.

![Diagram showing the eligibility rules service — consisting of baseline eligibility rules, disaster specific eligibility rules, and API — receiving data from state system.](https://github.com/18F/eligibility-rules-service/blob/master/assets/mvp-1.jpg)

After learning more about state system capabilities, we expanded our scope. In addition to the rules service portion, we are also going to develop an open source registration app that could be reused and deployed locally to collect applicant data, and then connect to the rules service. These pieces will still be loosely-coupled, so we'll maintain the same separation of responsibilities as previously planned. We think this shift may provide federal agencies with an important resource they could offer to states.

![Same diagram as above, with the addition of an online registration application that is available on GitHub for states to fork and reuse.](https://github.com/18F/eligibility-rules-service/blob/master/assets/mvp-2.jpg)

More information about the MVP is available in [this presentation](https://github.com/18F/eligibility-rules-service/blob/master/assets/Defining-our-MVP.pdf).

#### 18F Advisory Panel

18F primarily hires people on a term basis. Additionally, we always work with partners and work to make ourselves unnecessary. That means transition is in our DNA. We want to make sure there are people at 18F who have background on this project and can potentially help if grow when the inevitable time comes for the current team members to move on. We have established a panel of five 18F folks who will follow the work in a lightweight way. They are [Amy Ashida](https://github.com/amyashida), [Amy Mok](https://github.com/amymok), [Jennifer Damis](https://github.com/jdamis4XD), [Julia Lindpainter](https://github.com/juliaklindpaintner), and [Rebecca Refoy-Sidibe](https://github.com/rrefoy). 🎉

---

### Weeks 8-9: Nov 19-30

The last two weeks have been exciting for Vraj and I. Our research and prototyping is starting to come together and we’re getting a sense of what we hope to be able to complete during this phase of work.

In the last two weeks, we...

- Began a series of research calls with Southeast Regional Office contacts. We’re already learning a lot of the different state operations.
- Have more deeply internalized the lessons learned in Florida observing the diligent work the Florida Dept. of Children & Families.
- We refined our thinking about what our “Minimum Viable Product” (MVP) should include. By MVP, we mean the minimum amount of functionality that allows us to deliver real value to real users to allow them to use it, so that we might learn what we’re doing right and wrong and correct accordingly.
- Shared proposed MVP scope with National Office contact, who will be sharing internally this week.
- Added additional functionality to the rules service.

In the next two weeks, we…

- Hope to re-engage with Florida DCF who were extremely helpful during our trip there.
- Plan to finalize our MVP scope.
- Add a second engineer to the team.
- Pick up the pace of design and development.

---

### Weeks 6-7: Nov 5-16
Our efforts have started moving at a nice clip now. Given some very reasonable delays due to Hurricane Michael response, we now have good forward progress. The highlight of the last two weeks was a research trip to the Tallahassee area to observe a D-SNAP application period first hand.

In the last two weeks, we...

- Travelled to observe the application period for Florida’s Hurricane Michael D-SNAP response in Gadsden County. Ed was able to observe the full onsite experience from customers arriving at the site, applying, being interviewed, receiving a determination, being issued an EBT card, and if needed going through additional integrity screening. He was able to learn about the systems behind the scenes and observe back office operations. It was a really informative trip and the Dept. of Children and Families staff couldn’t have been more helpful.
- Conducted a proper re-kicking off session to clarify our immediate needs around scoping our work for the remainder of this phase.
- Continued a series of working sessions deepening our understanding of the D-SNAP program.
- Posted an explanation of what we look for in future collaborators to our repository.

### Week 5: October 29-November 2
- Had a couple of good meetings with a state and a state vendor consortium who reached out to us after reading our blog posts
- Had a fruitful meeting with the Florida state D-SNAP team; scheduled a trip to Tallahassee next week to observe D-SNAP in action
- Demonstrated the prototype to the Federal D-SNAP team
- Created a web form so that it is easier to demonstrate the API

### Week 4: October 22-26
- Continue to enhance the D-SNAP prototype
- Evaluated using BDD, but decided that writing regular tests would be better bang for the buck!

### Week 3: October 15-19
We were hoping to have a few partner meetings completed by this week, but have been delayed due to a couple of reasons:
- Hurricanes Florence and Michael (we are supposed to be working with the South Eastern Regional Office)
- Restart of project, as we had originally expected that the project would only be staffed by November, 2018

**This week, we:**
- Published the second blog post [Exploring a new way to make eligibility rules easier to implement](https://18f.gsa.gov/2018/10/16/exploring-a-new-way-to-make-eligibility-rules-easier-to-implement/)
- Started a [fresh prototype using `Python`](https://github.com/18F/new_rules/tree/master/new_rules) based on _our interpretation_ of the D-SNAP rules

---

### Week 2: October 8–12

With Ed still wrapping up loose ends on other projects, Vraj has become well acquainted with the prior work and has started to formulate the approach we'll be taking. We've developed a rough plan for the project. Hurricane Michael hit this week and will affect partner availability.

The first four weeks will be a discovery phase of work to develop a clear idea of where we’d like to be at the end of this phase and identify our goal for the Minimum Viable Product of a D-SNAP eligibility web service. After this, we’ll move into a phase of building that MVP, which will involve working with partners to deeply understand the policy and build it. And we anticipate the last phase will be about testing and adjusting that MVP based on feedback from the state partners.

**This week, we:**
- Conducted Phase 3 kick-off with 10x team
- Published the first of two blog posts on the project, [Implementing rules without a rules engine](https://18f.gsa.gov/2018/10/09/implementing-rules-without-rules-engines/)

---

### Week 1: October 1-5

We are just getting rolling this week. Vraj has joined the project and is getting acclimated and reviewing the prior work. Our partner is not able to get started quite yet, as they are supporting the Hurricane Florence recovery effort. 

**This week, we:**
- Onboarded Vraj
- Touched base with federal partner

---

### May through September 2018

After having been approved for funding for Phase 3, we ran into a number of challenges that forced us to slow down and adjust course. These delays set us back for a while, but Ed continued allocating a small amount of time each week to put back in place the conditions needed to proceed.

The agency we'd been working with let us know that they would not be able to provide further assistance. This was a known risk. We believe in rooting our work in real world challenges, so we needed to find another program that we could work with that would meet our [Program suitability criteria](https://github.com/18F/eligibility-rules-service/wiki/Determining-program-suitability#program-suitability-criteria). 

We began speaking with other agencies and programs to identify a good fit. On July 25, Ed and Alex [presented the project](https://github.com/18F/eligibility-rules-service/blob/master/assets/roadshow-brief.pdf) and discussed what the collaboration would look like. This effort paid off, as we will be working with the [D-SNAP program](https://fns-prod.azureedge.net/sites/default/files//snap/D-SNAP_Disaster.pdf) within USDA's Food & Nutrition Service.

Securing a partner took longer than expected. Once secured, we were able to re-open the 18F staffing requests to put together a team. Given the end of the fiscal year, other projects that needed to be completed in FY18 took priority. Once the new fiscal year began, we were able to get [Vraj Mohan](https://github.com/vrajmohan) to join the effort, and Ed was able to complete other work to re-focus in the eligibility rules service.

---

## PHASE 2 - December 2017–April 2018

### April 16–19

This week our work in this phase culminates in presenting our work and findings to TTS leadership and requesting funding to proceed to Phase 3.   

**This week, we:**
- On Monday, we pitched the 10x Program Advisory Board for Phase 3 funding. [View presentation](https://github.com/18F/eligibility-rules-service/blob/master/assets/Pitch%20for%20Phase%203%20-%20Eligibility%20rules%20service.pdf)
- On Friday, we were notified that our funding was approved "to develop minimum viable products, conduct market analysis, create a business strategy, and plan for long-term product sustainability".

**What's next?**
- We'll likely have a brief pause prior to kicking off the next phase of work, but anticipating starting back soon.

--- 

### Weeks 17–18: April 1-14

As we are drawing down the last of our budget, these last two weeks have been focused on Catherine putting the final touches on the prototype. 

**This week, we:**
- Finished work on [the prototype](https://github.com/18F/eligibility-rules-service/tree/master/eligibility_rules_server#using-the-api)
- Finished work on the [Phase 3 pitch presentation](https://github.com/18F/eligibility-rules-service/blob/master/assets/Pitch%20for%20Phase%203%20-%20Eligibility%20rules%20service.pdf)
- Put pencils down until our Phase 2 10x review.

---

### Week 16: March 26-30

Things have been coming together nicely. We're nearing the end of the project and budget, so this will be the last week with the full team working full speed.

**This week, we:**
- Further refined the prototype, building in more eligibility rules
- Drafted our Phase 3 pitch to the the 10x Program Advisory Board for Phase 3 funding
- [Andrew Burnes](https://github.com/apburnes) quickly [created a form](https://eligibility-rules-form.fr.cloud.gov/) that allows folks who aren't comfortable using the command line to try our the prototype 

---

### Weeks 14–15: March 19–23

During these two weeks, we learned a lot more about the state perspective and began work to build out state-specific rules in the prototype.

**This week, we:**
- Conducted research on Arizona and Oregon WIC eligibility rules and systems, including reviews of materials online and conversations with state WIC agencies
- Continued development of the federal baseline rules in the prototype
- Began building out Arizona-specific eligibility rules into the prototype

---

### Week 13: March 5–9

We made a lot of progress this past week. After having spent many weeks getting us to a position where we could start seeing some outcomes, we finally are. The prototype is functional, if incomplete. Our understanding of the policy requirements is far greater, if incomplete. And we’re learning more about the state context, if incomplete. We're progressively filling in blanks.

**This week, we:**
- Conducted fruitful working sessions with WIC team to better understand the regulations and implementation guidance 
- Translated rules into guidance for development
- Have working code of the rudimentary prototype that we demoed to WIC
- Secured our first state partner
- Sketched out the direction for the next phase of work

---

### Week 12: Feb 26–March 2

It’s been a productive week! Selecting a partner to work with took a bit longer than anticipated, but we are excited to have crossed that bridge. Our work has taken a much more concrete turn as we work to validate the [remaining hypotheses](https://github.com/18F/eligibility-rules-service#to-be-validated) from this phase of work and prepare for the next.

**This week we:**

- [Decided to move forward with WIC](https://github.com/18F/eligibility-rules-service/wiki/Determining-program-suitability#choosing-our-first-program-partner) as our first partner, and set up weekly calls with the WIC team moving forward.
- Identified several other potential opportunities outside the scope of this project for 18F/TTS to potentially partner with the Child Nutrition team, which 18F/TTS will be exploring over the coming weeks. 
- Began [translating WIC’s eligibility criteria into plain language](https://github.com/18F/eligibility-rules-service/issues/55) to help with translation into code.
- Began [building the skeleton](https://github.com/18F/eligibility-rules-service/issues/61) of a RESTful web service.
- Started putting thought into our pitch to extend this project into Phase 3.

---

### Weeks 9-11: Feb 5–23

We’ve fallen behind on our weekly update, but after what felt like a slow couple of weeks, we’ve rocketed ahead with some exciting progress in the last week.

- Through continued conversations with both WIC and Child Nutrition programs at FNS, we’ve validated [our next hypothesis](https://github.com/18F/eligibility-rules-service#white_circle-partners-will-want-to-collaborate-with-us-to-make-this-happen) that there are indeed interested partners at the federal level.
- We’ve received detailed responses to our questions for both WIC and Child Nutrition to help us [determine program suitability](https://github.com/18F/eligibility-rules-service/wiki/Determining-program-suitability), and feel confident that we’ll be able to [choose which program](https://github.com/18F/eligibility-rules-service/issues/13) to move forward with this week.
- [Catherine Devlin](https://github.com/catherinedevlin) joined the project full time as our engineer, and has already begun reviewing a few existing, related technologies to inform [our build vs. reuse decision](https://github.com/18F/eligibility-rules-service/issues/16). 
- Catherine’s also determined that [prototyping during this phase](https://github.com/18F/eligibility-rules-service/issues/44) would be worthwhile and should be possible, and has chosen the technology stack for that prototype.

---

### Week 8: Jan 29–Feb 2

This week was a bit slower as other projects required more attention and we were in a bit of a holding pattern on some partner communications. This project continues to be a slow burn effort as we prepare for our engineer to join, at which point we anticipate things will begin to move more quickly.

**This week we:**

- Updated README.md to [explain our phased approach](https://github.com/18F/eligibility-rules-service#eligibility-rules-service) and defined the [assumptions we are seeking to validate](https://github.com/18F/eligibility-rules-service#to-be-validated) over the course of this and subsequent phases.
- Posted our conclusions reports from Phase 1 - [Pitch](https://github.com/18F/eligibility-rules-service/wiki/Phase-1-Recommendations-:-Pitch) - [Longform](https://github.com/18F/eligibility-rules-service/wiki/Phase-1-Recommendations-:-Longform)
- Prepared initial research questions for policy interviews
- Some research into FNS child nutrition programs, which we had previously assumed, possibly incorrectly, wouldn’t be a good fit
- Were reminded of the PIF [School Lunch project](https://github.com/presidential-innovation-fellows/school-meals) which some PIFs worked on with FNS, which is related to our work.

---

### Week 7: January 22–26

The government shutdown affected our work early in the week. While 18F was determined exempt, this project was not and we were not authorized to work on it during the lapse in appropriations. We were able to restart work on Tuesday. Our conversations with potential partners continue to be fruitful. It looks like we will have the opportunity to choose between a couple options for the most suitable path forward. 

**This week we:**

* Made accommodations due to lapse in appropriations on Monday morning; reached out to potential partners regarding scheduled meetings.
* Restarted work on Tuesday.
* Conducted fruitful follow-up calls with potential partners. We are very near validating our hypothesis that federal partners are interested in collaborating on such a service.
* Discussed Vermont’s needs with the 18F Vermont E&E team.
* Continued research on non-MAGI Medicaid requirements.
* Developed high-level roadmap and clarified hypotheses we need to validate.
* Engineer start date pushed back to Feb 19 due to other project constraints.

---

### Week 6: January 15–19

Our work to identify a partner agency and program continued. So far we’ve had positive conversations with the two agencies we’re focusing on. Both have been enthusiastic and led to scheduling follow-up calls. We’re feeling confident we’ll be able to identify a partner. 

* Began compiling a number of assumptions we need to validate
* Fruitful initial conversation with potential partner agency; scheduled follow-ups
* Conducted research into non-MAGI Medicaid programs
* Spent some time thinking through short and long term goals

---

### Week 5: January 8–12

Our week was largely spent preparing for next week’s outreach to potential partner agencies. We now have a fairly focused plan for identifying partner and program. 

This week we:
* Finalized [explanatory pitch](https://github.com/18F/eligibility-rules-service/files/1627544/eligibility-rules-service-explanation.pdf) document to share with potential partners.
* Identified contacts at potential partner agencies 
* Further narrowed down potential programs. We are currently focusing on WIC and non-MAGI Medicaid programs
* Conducted research into WIC program eligibility criteria.

---

### Week 4: January 2–5

Back after the holidays, we dug back in working towards the first two priorities: identifying an agency partner and program.

This week we: 

* Eliminated a number of potential programs that did not align with our criteria, primarily nutritional programs for which people do apply individually.
* Developed draft pitch document to share with potential agency partners.
* Internal 18F meetings to discuss existing contacts within CMS, FNS, ACF.
* Met with potential agency partner. 

---

### Week 3: December 26–29

This was a slower week as part of the team was on leave. 

* Research on potential programs 
* Scheduling internal conversations

---

### Week 2: December 18–22

This week we began research into potential programs ahead of reaching out to the federal agencies that run them. 

* Organizing work into the [Project board](https://github.com/18F/eligibility-rules-service/projects/1)
* Defined [initial criteria](https://github.com/18F/eligibility-rules-service/wiki/Determining-program-suitability) to determine program suitability
* Began research into potential programs for which to build the service. Identifying program information, agency, and contacts. 

---

### Week 1: December 11–15

This week was just getting the project rolling. 

* Initial project planning, time allocation, ritual scheduling
* Initial meetings with @alexpandel
* On-boarding @shawnique
* Organizing Google Drive materials, including project README
* Decision made to conduct project in the open
    * GitHub repository created
    * GitHub Project set up with initial stories 
* Phone conversation with potential future user which produced useful findings

