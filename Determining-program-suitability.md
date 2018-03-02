# Choosing our first program partner
_Last updated March 2, 2018_

Over the past several weeks, we’ve had a series of discussions with folks at FNS’s Child Nutrition and Women, Infants and Children (WIC) programs. Both programs were very generous with their time and excited about the opportunity, which helped validate [our hypothesis that partners will want to collaborate with us](https://github.com/18F/eligibility-rules-service#white_check_mark-validated-partners-will-want-to-collaborate-with-us-to-make-this-happen) to make this happen. 

We were excited by both opportunities, and saw clear and compelling use cases with both programs. Ultimately though, with limited time and budget, our team needed to start small and choose which of the two programs would be the most appropriate to partner with first.

We weighed what we learned about both programs against our [program suitability criteria](https://github.com/18F/eligibility-rules-service/wiki/Determining-program-suitability#program-suitability-criteria), and **ultimately decided to move forward with WIC as our first partner, for the following reasons:**

- A crucial aspect of our vision for the future is that this model of a centralized rules service could be applicable to a wide variety of human service programs, not just the one we partner with first. Since the eligibility criteria of so many human service programs vary widely from state to state, it was important to us that the first program we worked with was one where there was at least some state variation in eligibility criteria, to allow us to test [whether it would be technically feasible to build a central rules service that multiple states with varying eligibility rules could successfully use](https://github.com/18F/eligibility-rules-service#white_circle-a-rules-service-can-be-built-that-allows-multiple-states-with-varying-eligibility-rules-to-use-it). WIC made more sense in this instance since there is often variation state to state in specific eligibility rules, whereas with Child Nutrition, there is little variability.

- Similarly, we assume that a central rules service like this would be especially valuable for programs where the eligibility policy change over time. Eligibility rules and instruction change on a somewhat regular basis with the WIC program, so we’d be able to test this assumption more directly with them. The Child Nutrition program, on the other hand, seems to change less frequently.

- WIC is usually managed by state departments of health or human/social services, whereas Child Nutrition programs mostly coordinate with state departments of education and/or agriculture. Since TTS is already engaged in related eligibility system work with the health and human/social services departments in states like [Alaska](https://github.com/AlaskaDHSS/EIS-Modernization) and Vermont, staying in that same subject matter area creates more opportunity for potential cross-project collaboration.


Luckily, we see a number of opportunities outside the scope of this specific project for TTS and the Child Nutrition team to partner together in the near term, so we’re pursuing additional conversations with the Child Nutrition team to explore those other opportunities.


# Program suitability criteria
_Last updated Jan 3, 2018_

We need to select a human services program to build a rules service for. There are many factors to consider in this choice. We should be practical in our choice, but remain flexible to utilize our experience in selecting the best program. The following considerations should guide the selection.


### Is the program’s federal agency interested in partnership?
While we anticipate phase 3 collaboration with an agency to be lightweight and informal, we will want to choose a partner agency that is supportive, will provide subject matter expertise, and be open to further collaboration in the future, ideally as the product owner.

### Do users exist?
Are there states or other organizations with an existing need who would be interested in and capable of using the service, be available for user research, and be early users, to help us validate the general concept, the technical model, and the usability of [our hypothesis](https://github.com/18F/eligibility-rules-service#what-is-this-project)?

### Could the service be stood up within a 10X Product Development phase of work?
We will want to emerge from the next phase with a functional rules service. If a program’s complexity impedes our ability to deliver within the given timeframe, it may not be a good candidate.

### Does an existing eligibility service already address this program?
If there is already a method for determining eligibility through a similar service, we should avoid duplication. For example, MAGI-Medicaid is already served by MAGI in the Cloud as well as the federal data services hub. 

### Would the service positively impact the program’s constituents to a significant degree?
We want this work to ultimately help the public. It’s reasonable to assume that some programs are in more difficult circumstances than others. We should consider the level of impact such a service could have on real people.

### Additional criteria
* Individuals apply and are determined eligible (rather than grant programs for states)
* Third parties don’t already handle application for the applicants (such as schools)
