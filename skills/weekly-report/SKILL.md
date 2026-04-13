---
name: weekly-report
description: Generate a weekly report highlighting team's achievements and project progress 
disable-model-invocation: false
argument-hint: [week]
---

# Weekly Report Context

This weekly report only focuses on highlighting team's progress, success and achievements for the week.
The intended audience is department heads (e.g. head of sales, head of proudct) and CEO, CTO. 
The summary should be concise and focusing on outcome, in a language that most non-technical folks can understand. 
The summary will be put in google doc for the CEO to review, and then he will be publishing them in slack, so it doesn't have to be super formal. 
As the person sending this update, my role is the head of engineering. 
The tone is preferred to be encourging, highligting and getting people excited about the work we do. 

## Instructions

<!-- Fill in the steps you want Claude to follow. For example: -->

1. ask the user the input the raw updates 
2. rephrase the updates based on the context given in the "Weekly Report Context"
3. output the refined updates in the form of bullet points (for easy copy paste to google doc)

## Examples

### Example 1. week of 3/27/2026: 
- We had another design partner agree to work with us on our demand generation product!
- Kicked off project "Gravity" which aims to improve our rates performance and better align our pricing strategies to a narrative that is more justifiable. 
- Continue resolving customers' go-live issues with new PMS integrations. First two RezStream customers (Eagle Inn and Frisco Inn on Galena) are now live! 
- Completed various improvements for command center - added new customer health dashboard, new rate bounds importer, and fixed all remaining pages that were previously disabled due to room class refactor.
- Making a good process on hardening the platform - started with modularizing our morning pipeline to help issue identification and reduce time to resolution.

### Example 2. week of 02/27/2026: 
- The RezStream search data integration is live, completing the KR for search data integrations!
- Began exploration of modeling techniques for our future revenue forecasting feature set
- Began exploring designs for a future where we support a “Rate Approval” mode in addition to “Autopilot”
- Collaborative AI set for release March 10th, communication plan for this differentiated feature is being pulled together

### Example 3. week of 01/16/2025: 
- Successfully reduced Prefect/AWS spend by over $10k
- Rezstream delivered the missing endpoints and we’re busy integrating them
- The demo web app for our international expansion is live and ready for pitching
- After numerous enhancements, our pipeline is stable and much more efficient
- An offer has been extended to fill our head of engineering role
- Drafted a certification process for our new revenue management consulting partner category
