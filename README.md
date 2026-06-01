# risk-register-md
Identified Risks for Secure Now Ltd
# SecureNow Ltd Risk Register

## Overview

This risk register identifies key cybersecurity, operational, and AI governance risks facing SecureNow Ltd based on its current environment, systems, and business practices.

| Risk ID | Risk Description | Impact | Likelihood | Risk Level | Existing Controls | Recommended Mitigation | Risk Owner  |


| R001 | Customer financial data may be exposed through unauthorized use of AI tools such as ChatGPT and Draftwise. Staff currently use AI tools without formal approval, oversight, or data handling guidance. | High   | High | Critical   | Informal manager approval process | Develop and enforce an AI Usage Policy, prohibit entering customer data into public AI tools, and provide staff training within 30 days.| CEO / Office Manager |


| R002| SecureNow's planned AI-powered financial advice feature may fail FCA explainability requirements if customers cannot understand how recommendations are generated.| High | Medium | High | None identified | Conduct an AI governance review, document model decision-making processes, and obtain legal/compliance review before deployment.| Product Team Lead|


| R003 | Lack of mandatory MFA on AWS, CRM, and payroll systems increases the risk of account compromise through phishing or credential theft.| High   | High       | Critical   | MFA enabled only on Google Workspace with 60% adoption | Enforce MFA across all business-critical systems and require 100% adoption within 30 days. | Office Manager  |


| R004 | SecureNow relies on Slack as its primary communication platform with no alternative communication channel available during a cyber incident.| Medium | High | High | Slack only | Establish an incident communication plan using phone calls, SMS, or Microsoft Teams/WhatsApp as a backup channel.| Leadership Team |


| R005 | AI tools and third-party vendors were adopted without security, privacy, or data protection assessments. This creates legal, compliance, and data leakage risks.| High   | Medium | High  | Vendor approval based on business need only | Implement a third-party risk assessment process covering security, privacy, regulatory compliance, and contractual obligations before procurement. | CFO |
