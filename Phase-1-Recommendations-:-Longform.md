

> Note: [@edmullen](https://github.com/edmullen), [@alexpandel](https://github.com/alexpandel), and Ric Miller conducted a TTS 10x Incubator “investigation sprint” seeking to identify what role, if any, TTS should play in the public benefits eligibility and legacy modernization space. This document is a deep dive into our findings. See also the shorter [pitch for Phase 2 funding](https://github.com/18F/eligibility-rules-service/wiki/Phase-1-Recommendations-(Pitch)).

## The world we have now...

Time and again, federal agencies that support social service programs provide money and guidance to implementing state offices only to have those resources produce faulty outcomes, redundant spending, long turnarounds, and ultimately, unmet human needs.

There are many reasons for this. Government agencies lacking in-house product management and technical expertise are unprepared for effective, modern development practices. Cumbersome and ineffective procurement methods have led to a market for services that is dominated by a small field of incumbent vendors and technologies and hard to penetrate for new, small businesses. Ultimately, the people these programs are designed to support lose out. 15-40% of US residents who are eligible to receive federal benefits like healthcare and food assistance are not actually receiving those benefits.

## We envision a world where...

#### ...people receive the benefits for which they are eligible.

Our research with USDS in 2016 provided tangible evidence that one of the biggest barriers contributing to this enrollment gap is the fact that people have to painstakingly apply for each benefit one at a time. This research found that helping people enroll for multiple benefits through a single, streamlined application would significantly increase needy families’ access the services they need.

#### ...the experience of enrolling in and receiving those benefits respects people’s dignity and time.

#### ...state government staff have the tools and expertise to effectively run technology projects that successfully deliver services to the public.

Our work with states has taught us government staff should own product. That means they have the in-house capacity to drive their projects to success. This capacity includes the ability to orient work around user needs, prioritize that work on an ongoing basis, deliver value to users on a continual basis, and accumulate learnings. The work should be iterative, conducted in the open (both code and process) by cross-functional and badgeless teams. This work necessitates adoption of modern product management practices, DevOps and DevSecOps methods, and cloud infrastructure and benefits from the embrace of remote work.

#### ...oversight and support from the federal level contributes to states’ success.

Our work has shown us federal agencies that fund and oversee state-administered programs should strive to be accelerants to state success. Their guidance should present easy, preferable choices, rather than heavy prescription. They can codify and deliver policy as executable rules in code, not just in documents, eliminating duplicative work and creating opportunities for quick implementation as well as data-driven testing of policy changes. Their oversight activities should be lightweight, support changing circumstances, and allow for states to break up procurements into meaningful projects as their roadmaps determine.

#### ...successful procurements become the norm (not the exception).

Our expectation as civil servants is that government must deliver services and value to the public in an efficient and consistent manner. When procurements are involved, they must be consistently successful, which includes fast failures that lead to lessons learned and helpful pivots. Our experience in the government procurement space suggests that smaller, modular procurements could deliver better outcomes and have beneficial impacts on the market.

#### ...the market is accessible, vibrant and efficient.

Our broad experiences lead us to envision a market and ecosystem where state systems are comprised of modular components and web services, loosely-coupled together, shared broadly as open source projects, and widely reused. Where components are a mixture of commodity off-the-shelf and custom components built by a variety of parties and mixes of internal government staff, private vendors, and non-governmental organizations. Where government agencies are free of vendor lock-in and have easy access to a range of traditional and non-traditional vendors using modern, user-centered practices. Where the working conditions for vendors, who want to do good work, allows them to do their best work.

As the market becomes more vibrant and open, with greater vendor diversity, and increased flexibility, reuse, and collaboration, we anticipate greater rates of success, increased efficiency, and most importantly, the needs of the public are better served.

## TTS's role

> “Leadership is the ability to enhance the environment so that everyone is empowered to contribute creatively to solving the problem(s).”

> ~ Gerald M. Weinberg

TTS is in a unique position to be a leader, influencing the ecosystem and its actors from a variety of angles due to our ability to work with agencies across the federal government, our experience supporting states through procurement consulting, our ongoing engagement with the vendor community, and our ability to build products and platforms for use across government.

#### Where and how we can help:

* **Federal agencies** - We can help federal agencies achieve better outcomes by improving their methods for delivering policy, oversight, and funding (e.g. through APD reform, etc).
* **States** - We can help states administering federal programs with federal dollars increase their capacity to run these kinds of programs effectively through a variety of consulting and training activities. (e.g. our work with [Alaska E&E](https://github.com/AlaskaDHSS/EIS-Modernization), CA CWDS)
* **The market** - We can influence the market of solutions, vendors who can play, delivery methods/expectations.
* **The ecosystem** - We can contribute to the ecosystem of components making modular approaches more attractive and modeling good practice.
* **The tone** - We can craft influential communications and narrative around these tactics. (Eg. What 18F has done for general gov tech methods, we can do specifically for the public benefits community.)

## How do we bring about this world?

Steadily increase the health of the ecosystem (actors, solutions, incentives, policy, practices) through intentional activities, working with federal public benefits agencies, the states they fund, the vendor community, and ultimately the people these programs are intended to serve.

We see 3 tracts of work:

#### 1. Strategic direction/portfolio management
* Manage this work as an ongoing portfolio of work, i.e. bizdev, incentives, marketing/comms
* Unresolved/out of scope: Currently adhoc/not done, unfunded/overhead, we don’t really have portfolio management aside from state and local, maybe internal funding is a possibility
* Next steps:
    * No immediate Incubator implications
    * Unless, maybe request a possible future subsequent 15K?
    * Should consider formalizing this work and identifying sources of funding

#### 2. State practice transformation
* Empowering states to better deliver for their constituents and federal program agencies; ongoing, funded through state engagements like AcqStack are currently doing with AK
* Next steps:
    * No immediate Incubator implications
    * Brief Robin, encourage more focused business development in the E&E space

#### 3. Create components within the ecosystem that make it a healthier ecosystem

##### A. Front end eligibility application

18F's initial foray into the space was working with USDS and CMS on the [multi-benefit application research project](https://github.com/usds/benefits-enrollment-prototype/blob/master/assets/discovery-findings-mapping-enrollment-Nov2016.pdf?raw=true) and [demonstration prototype for a multi-benefit application](https://github.com/usds/benefits-enrollment-prototype) for eligibility. This work remains valid. We should remain an on-going champion of this work, encourage adoption of the lessons learned, and possibly play a custodial role in the absence of USDS attention. This work is now being carried forward by external parties such as Code for America, so there is not an immediate need for new development along these lines.

##### B. Rules/Incubator

* This is the relevant focus for the Incubator
* A loosely coupled rules engines is the recommended next play. Incur small upfront costs to determine broadly applicable lessons, reusable components, and cost avoidance for fed gov programs.
* Since we fund this work, we have an opportunity to be particularly opinionated.
* Next steps: See _Next phase of incubator work_ below.

## Next phase of incubator work

#### Proposal for 150K Incubator discovery sprint

Deep dive research around [building an API-based rules web service for a human services program](https://github.com/18F/eligibility-rules-service/wiki/Phase-1-Recommendations-(Pitch)), probably around SNAP or TANF.

#### Why this approach

Anecdote: Florida awarded a $12 million contract to a vendor for the implementation of an asset verification service. The project implemented a connection to a web service offered by the asset verification provider. The New Jersey Division of Medical Assistance and Human Services, having a team of around five on-site staff augmentation contractors and utilizing a Salesforce-based platform that supports web services, was able to implement the same service themselves in a couple short sprints.

There are a number of reasons for this approach

* Opportunity to lead the effort to identify shared architectural/design approaches for distributed eligibility services for others to follow
* Make the arguments for transitioning to the new world more compelling (“State X was able to implement program Y in two weeks”)
* Help agencies explore delivering policy as code (Not just health and human services, but a broad segment of agencies who could make this shift)
* Create greater demand for state transformation via procurement consulting services

#### The shape of the work

* Conducting user, technical, and strategic research to prepare for a subsequent build or borrow phase focused on producing and sustaining a reusable rules service for a single human services program.
* Researching and documenting existing state systems and approaches to determine the level of preparedness for modular, service-based world
    * Some work has already been done in this regard
* Reviewing existing codebases produced by states to determine whether reclaiming some aspect of an existing codebase and reworking it into a standalone service is a viable and efficient strategy
    * The engineers involved should be predisposed to this kind of reclamation work rather than have a predisposition to working from scratch.

#### Questions to answer in the next phase

* Does a reclaimable engine exist?
    * Talk with states most likely to have decent code
    * Would it be easier to extract code from existing state-built code and refactor it into a web service or to build from scratch?
* Which human services program should we start with?
    * Is CfA/Nava already working on SNAP?
    * Is TANF a better option to start with?
* What level of alignment/standardization/patterns should exist?
    * MitC has established some opinions (eg. no PII)
    * Nava has opinions, both new work and approaches from MIPS we should learn from
    * What should the design principles be?
* Identify key partners/champions
    * CMS contacts
    * Find our USDA/FNS champion (and/or possibly an HHS/ACF champion?)
* Identify potential first adopters
    * Which states have outstanding needs for integrating human services?
    * Which states are prepared for service-based eligibility
    * Start with previously mentioned
    * Discuss with Alaska
* How do we make these modules most attractive to states? Are there any incentives we could build in?
* What team would we need for the following build/borrow phase?
