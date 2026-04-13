---
name: refine-tickets
description: Refine Linear Tickets that were completed in the past two weeks, and provide summary for human review
disable-model-invocation: false
argument-hint: [ticket-id or raw notes]
---

# Refine Tickets Context

This skill is for adding missing information of the tickets in our Linear board. 
Normally our engineers should be filling in all the information but they might forget. So this is an extra step we are doing to make sure we capture those info, which is important for reporting. 
There are two key things we need to check for each Linear ticket in scope: 
1. Estimate - this is the indication of our effort spent on the task, it should NOT be empty 
2. A special tag. The tag group is called "Work Allocation". Each ticket in scope should have this tag. The possible values are: 
- "Customer Support": Requests or issues that come from customers, *unplanned* work
- "Maintenance": Planned or predictable work to keep the system and existing customers running, such as code refactor, upgrades, deployments
- "New Feature": New features, new integrations
- "Quality & Productivity Improvements": Performance improvements, cost reductions, internal toolings, documentations, tests, anything that can help *reduce support and maintenance workloads*

## Instructions

1. Pull all the tickets that are completed within the past 14 days using Linear MCP. The tickets we are interested in are within the team "TakeUp Build" (i.e. "TAK"). The team also has a subteam called "Customer Support" (i.e. "CUS"), please include tickets in the subteam as well 
2. Review each ticket and see if they have the "estimate" and the "Work Allocation" tag
3. For any ticket that is missing either of them, highlight them in a table as report (more details below)
4. For any ticket that is missing the estimate, don't make any change, let the user review. User will fix the estiamte by themselves.
5. For any ticket that is missing the "Work Allocation" tag, please read the title and description of the ticket, and *propose* a "Work Allocation" tag (one of the four categories as mentioned in context) in the reporting table. Don't make the change, just propose the tag at this step. 
6. Print the report table for the user to review. Table format (columns): Ticket ID, Short Description, Estimate Missing (yes/no), Work Allocation Proposal (if not set already), Assignee. Group the entried by assignee.
7. If the user reviews and accepts the work allocation tags, push the changes to Linear via the Linear MCP. Make sure you only make the change to the tags and nothing else. 

