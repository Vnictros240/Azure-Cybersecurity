```text
# [ CLASSIFIED // MISSION BRIEFING ]

**CASE:** Project Governance Breach  
**ORGANIZATION:** Ironcrest Financial Group  
**SUBJECT:** Ironcrest Financial Group Intern  
**STATUS:** ACTIVE INVESTIGATION  
**CLEARANCE:** OPERATIVE (Reader)  

## OBJECTIVE

Two days ago, a junior intern at Ironcrest Financial Group was given temporary Contributor access to spin up a "test environment" for an experiment that would not be presented to leadership.

The intern was not familiar with the company's governance standards and cut several corners. They deployed quickly and left for the weekend. I guess they didn't get the no-change Friday memo.

You are the on-call Azure engineer who came in Monday morning and discovered this activity in the company's Azure subscription.

Your job is to assess the damage, identify what governance failed, and document the evidence.

You have Reader access to everything the intern touched. Use the Azure portal and lessons from this chapter.

Do not attempt to modify, remediate, or disrupt any resources. We are operating in observation mode.
```


# Journal 

I was investigating the Azure portal, I'm investigating an incident where a new Azure Resource Group was created in violation of Ironcrest Financial Group Azure resource policy. 

I don't know who did this yet.  -- 0709 hrs, 11/30/2026

![Ironcrest Financial Group -- Azure Resource Group Violation](/media/RG-Violation.png)

---

