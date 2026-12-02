
# Governance Breach

## **Postmortem Executive Summary**

Project Governance Breach is a simulated Azure security investigation into unauthorized resource provisioning at Ironcrest Financial Group.

The investigation identified a noncompliant resource group, examined ownership metadata, reconstructed deployment activity, and uncovered a governance deficiency. The naming convention policy was configured to `Audit` rather than `Deny`, detecting violations without preventing deployment.

The primary recommendation is to strengthen preventive policy enforcement and review temporary access privileges to reduce the risk of unauthorized infrastructure provisioning. Historical policy configuration and identity attribution remain unverified.



> # [ CLASSIFIED // MISSION BRIEFING ]
> 
> **CASE:** Project Governance Breach  
> **ORGANIZATION:** Ironcrest Financial Group  
> **SUBJECT:** Azure -- Intern -- Resource Group Policy Violation  
> **STATUS:** ACTIVE INVESTIGATION  
> **CLEARANCE:** OPERATIVE (Reader)  
> 
> ## OBJECTIVE
> 
> Two days ago, a junior intern at Ironcrest Financial Group was given temporary Contributor access to spin up a "test environment" for an experiment that would not be presented to leadership.
> 
> The intern was not familiar with the company's governance standards and cut several corners. They deployed quickly and left for the weekend. I guess they didn't get the no-change Friday memo.
> 
> You are the on-call Azure engineer who came in Monday morning and discovered this activity in the company's Azure subscription.
> 
> Your job is to assess the damage, identify what governance failed, and document the evidence.
> 
> You have Reader access to everything the intern touched. Use the Azure portal and lessons from this chapter.



# Journal 

My company issued phone sends me alert notifications. Today I was reviewing Azure activity logs and Azure monitor alerts. This is a first layer of defense in depth. 

I was reviewing new resources and I recognized a resource group that didn't match our company naming policies. At Ironcrest Financial Group we follow [Azure Best Practices](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-abbreviations "Abbreviation recommendations for Azure resources").
Resource Groups usually have the abbreviation, `rg`. This one didn't. 
That's unusual. 

I don't know who did this yet.  -- 0709 hrs, 11/30/2026

I'm not sure if this is an incident. 

It could be an accident... I'll have to dig deeper. 

![Ironcrest Financial Group -- Azure Resource Group Violation](/media/01DD_RG-Violation.png)


---

During an investigation of the Azure portal, I identified a resource group, `testdeploy123`, suspected of violating Ironcrest Financial Group's Azure resource governance policy.


## Rogue Resource: 

There's storage attached to this resource group `testdeploy123`. The storage resource is called, `stinternazwdmranjdpy4`.


![Ironcrest Financial Group -- Azure Storage Account](/media/02DD_Azure-Storage.png)

Bingo, we have an `owner: intern-jenkins` tag attached to this storage asset. 

---

# **Incident Investigation**

**Case ID:** IFG-IR-2026-001\
**Classification:** Confidential\
**Incident:** Unauthorized Azure Resource Provisioning\
**Status:** Active Investigation\
**Access:** Reader — Observation Only

## **1. Next Steps**

**The investigation is afoot.**

In total I am after these key points:
- Attribution -> Who did this?
- Exposure -> What's the blast radius?
- Governance -> Why didn't our policies catch this?

The junior intern granted temporary Contributor access. 

## **Subject Profile**

| Attribute          | Intelligence                       |
| ------------------ | ---------------------------------- |
| Subject            | Jenkins                            |
| Identity           | `intern-jenkins`                   |
| Position           | Junior intern                      |
| Privileges         | Temporary Contributor              |
| Classification     | Potential negligent insider        |
| Suspected activity | Noncompliant resource provisioning |
| Malicious intent   | Undetermined                       |
| Attribution        | Pending verification               |


Deployment records confirm the successful creation of a storage account and an RBAC role assignment.

Now we need to figure out what kind of security exposure we had here?

## **Preliminary Findings**

| ID    | Finding                                    | Status     |
| ----- | ------------------------------------------ | ---------- |
| F-001 | Suspected resource naming violation        | Confirmed |
| F-002 | Unspecified cost center                    | Confirmed |
| F-003 | Unknown environment classification         | Confirmed |
| F-004 | RBAC role assignment created               | Confirmed |
| F-005 | Potential excessive privileges             | Unverified |
| F-006 | Potential Azure Policy enforcement failure | Unverified |
| F-007 | Potential unauthorized change              | Unverified |

### Storage Account Details:
![Azure Storage - Resource Details](/media/03DD_Azure-Storage-Resource-Creation_details.png)


---

# **3. Evidence Collection**

## **E-001 — Resource Group**

| Attribute         | Value                  |
| ----------------- | ---------------------- |
| Resource group    | `testdeploy123`        |
| Authorization     | Suspected unauthorized |
| Policy compliance | Under investigation    |

## **E-002 — Storage Account**

| Attribute    | Value                   |
| ------------ | ----------------------- |
| Resource     | `stinternazwdmranjdpy4` |
| Account kind | StorageV2               |
| Region       | East US                 |
| Replication  | LRS                     |
| Owner        | `intern-jenkins`        |
| Cost center  | `unspecified`           |
| Environment  | `unknown`               |

## **E-003 — Deployment Operation**

| Attribute                 | Value                                  |
| ------------------------- | -------------------------------------- |
| Deployment                | `interntestdeploy2026`                 |
| Operation                 | Create                                 |
| Timestamp                 | 2026-05-24 14:42:25                    |
| Storage creation duration | 19 seconds                             |
| Status                    | Succeeded                              |
| Correlation ID            | `60741987-1859-4bd7-a241-5d9f7c490aae` |
| Role assignment ID        | `ccb71379-7989-5c0b-b2ac-9ffadb1a0ac6` |

**Significant finding:** The deployment included an RBAC role assignment in addition to the storage account.

Lastly, I need to figure out why corporate governance controls failed to prevent the deployment?

To get there `Home > Resource Group > testdeploy123 > Settings > Policies > Compliance`:

## Policy Compliance

After reviewing the policies it was in violation of two policies:
- Microsoft cloud security benchmark
- Naming Convention

![Azure Storage - Resource Details](/media/04DD_Resource_Group_Policy_Violation.png)

The Naming Convention policy was set to `audit`. If we wanted to prevent this, it would have to be set to `Naming Convention > Effect type: Deny`.

---

# **Root Cause Analysis**

This investigation demonstrated: 
- **Attribution:** Who authorized and executed the deployment?
- **Exposure:** What security and financial risks were introduced?
- **Governance:** Why did preventive controls permit the deployment?

The conclusions identified noncompliant infrastructure, analyzed resource metadata, reconstructed deployment operations, and identified a cloud governance control deficiency.

**Skills demonstrated:** Azure Security, Cloud Forensics, RBAC, Azure Resource Manager, Azure Policy, Incident Investigation, Governance, Risk and Compliance (GRC).

**Exercise status:** Completed.
**Outstanding enterprise investigation:** Definitive identity attribution and historical policy verification.



| Stage | Investigation                                  | Azure Portal           |
| ----- | ---------------------------------------------- | ---------------------- |
| 1     | Inventory affected resources                   | Resource Group |
| 2     | Identify authenticated deployment caller       | Activity Log |
| 3     | Identify role, principal, and assignment scope | Access Control (IAM) |
| 4     | Examine original deployment configuration      | Deployments → Template |
| 5     | Assess storage security exposure               | Storage Account |
| 6     | Identify failed governance controls            | Azure Policy |
| 7     | Assess unauthorized expenditure                | Cost Management |
| 8     | Cross reference changes with Ironcrest Financial Group change management ticketing system. | Service-Now (App) |