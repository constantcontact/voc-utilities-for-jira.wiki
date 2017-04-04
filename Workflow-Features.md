### Validators
- "**Priority Field Validator**" constrains the transition if the issue is one of {Bug, Defect} issue types and requires the Priority field to not be the value "None".
- "**Severity Field Validator**" constrains the transition if the issue is one of {Bug, Defect} issue types and requires the Severity field to not be null ("None").
### Post Function
- "**Mail Send Post Function**" enables a transition to send email with custom body and a footer showing the transition and a link back to the issue.
### JQL
- "**LinkedIssueTypeCreatedBefore**" and "**LinkedIssueTypeCreatedBeforeQuery**" jql functions. These query functions retrieve a list of issues that were created before the issue to which they are linked. This is used to correlate the Defect/Bug report with the Support Request report, such that the relationship is reflected in the visualization of defect density.