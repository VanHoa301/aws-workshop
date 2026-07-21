---
title: "FCAJ Community Day"
date: 2026-05-23
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

## FCAJ Community Day Report

**Date:** May 23, 2026  
**Role:** Attendee

### Event objectives

- Provide career direction and development strategies for IT engineers in the AI era.
- Share best practices for Prompt Engineering and effective AI Context.
- Explain enterprise Multi-Agent architecture for solving complex problems securely.
- Present new Amazon CloudFront pricing options and advanced security capabilities.

### Speakers

- **Nguyễn Gia Hưng** – Solution Architect, AWS Vietnam; founder of SC.
- **Tình Trương** – Platform Engineer, Gotam X.
- **Hải Anh** – Pacific Vietnam.
- **Nguyễn Tuấn Thịnh** – DevOps Engineer.
- **Uyển and Thảo** – Hackathon team, UTM Morpo project.
- **Vy Lam** – AI system implementation specialist for VBBank.

## Key highlights

### Career direction in the AI era

The Jevons paradox suggests that when AI lowers the cost of producing software, demand for software may increase and create new work.

Tasks such as fixing AI-generated defects, maintaining systems, AI DevOps, and Platform Engineering will become increasingly important. Engineers need a strong technical foundation, business knowledge, and practical products rather than demonstrations alone.

### Optimizing Context for AI

Too many unrelated plugins, rules, and data sources can distract an AI model and reduce response quality. Context should be narrow but deep, with a clear **Goal**, **Role**, and **Format** based on the actual business domain.

An AI mindset and the ability to apply AI appropriately are important skills in the modern labor market.

### Reducing LLM variability

An LLM is a probabilistic engine, so results may vary between runs even when temperature is zero. Differences can come from floating-point calculations on GPUs and inference optimization techniques.

Recommended approaches include:

- Run a task multiple times to identify a common result.
- Self-host a model where appropriate.
- Use JSON Mode.
- Test continuously.
- Design downstream systems to validate malformed or unstable output.

### Amazon CloudFront cost and security optimization

Flat Rate Pricing provides Free, Pro, Business, and Premium plans with AWS WAF integration, helping reduce the risk of bill spikes caused by DDoS attacks or abnormal traffic.

VPC Origin hides an origin server from the public internet and permits private connections from CloudFront. CloudFront also supports mTLS, geographic restrictions, and DDoS protection at the edge.

### Lessons from a 36-hour Hackathon

Morpo is an AI interface editor that converts photographs or hand-drawn designs into HTML and CSS. Users can edit the generated interface directly instead of asking AI to regenerate everything, reducing token usage.

Important lessons included focusing on one real problem, avoiding feature creep, assigning work clearly, and maintaining personal health during the competition.

### Building an enterprise Multi-Agent system

The case study addressed credit assessment for startups that lack collateral and rely mainly on intellectual property.

Multi-Agent architecture is appropriate when Context is too large and multiple specialist roles are required, such as finance, market research, and risk management. Separating roles prevents the Context Window from growing unnecessarily and reduces knowledge drift.

Enterprise systems require:

- Input and output guardrails.
- Prompt Injection protection.
- Output filtering.
- API key rotation.
- Audit trails.
- Selective knowledge transfer based on information used by real specialists.

## What I learned

### Design mindset

- **Business-first:** Use Working Backwards to identify who uses the system, what they use, and why.
- A system must be secure and reliable and provide an Audit Trail for accountability.
- AI adoption decisions must connect to user needs and measurable business value.

### Technical architecture

- MCP attack vectors require isolated Agent permissions.
- Infrastructure as Code and Terraform can automate infrastructure management.
- Multi-Agent Orchestration should follow divide-and-conquer, with a clear Role and Goal for each Agent.
- Downstream systems must validate unstable LLM output.

### Modernization strategy

- Engineers should not depend on AI while neglecting core backend skills such as password hashing and JWT authentication.
- An enterprise AI Engineer must first be a Software Engineer who can integrate AI securely.
- ROI should be calculated using real data before implementation.

## Applying the lessons to work

- Standardize prompts, remove unnecessary rules, and provide focused Context.
- Use CloudFront to filter unwanted requests and VPC Origin to protect origin servers.
- Divide Multi-Agent workflows into research, review, and synthesis Agents.
- Practice Terraform to manage infrastructure instead of relying only on the AWS Console.
- Add downstream validation for JSON and other AI-generated output.

## Event experience

The event provided practical career direction and a realistic view of AI capabilities and limitations in enterprise environments.

Sessions ranged from IT career strategy to internal bank credit assessment. Security discussions emphasized that AI-generated code must always be reviewed and tested before entering production.

The Hackathon experience also demonstrated that a product solving one real problem well is more valuable than a product containing many incomplete features.

## Lessons learned

- AI does not eliminate the role of software engineers, but it requires stronger system design, process management, and business knowledge.
- Backend, security, and Infrastructure as Code skills are foundations for safe GenAI implementation.
- Enterprise systems must be secure, reliable, and aligned with real user needs, not merely functional.

## Conclusion

The event helped me develop a more practical understanding of career development, Prompt Engineering, Multi-Agent systems, Amazon CloudFront, security, and enterprise AI implementation.
