---
title: "FCAJ Community Day – Cloud and AI Agents"
date: 2026-06-27
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

## FCAJ Community Day Report

**Date:** June 27, 2026  
**Role:** Attendee

### Event objectives

- Share practical cloud computing experiences and perspectives from enterprise environments.
- Introduce AI Agent solutions for Cloud Operations, Vietnamese voice processing, and human resources.
- Present standard security architecture practices for integrating AI into internal enterprise systems.

### Speakers

- **Steve Trần** – Founder, Cloud Thinker.
- **Hiếu Nghị** – Renova Cloud.
- **Kiệt** – Student Builder Group.
- **Trung** – CEO, Re AI.
- **Bảo and Nguyên** – Cloud Engineers, Cloud Kinetics.
- **Trường** – AI Solution, Noventiq.
- **Minh Anh** – Solution Sales, Noventiq.
- **Toàn Nguyễn** – AWS Security Builder.

## Key highlights

### AI Agents in Cloud Operations

As microservice systems become more complex, manual operations require more time and cost and become difficult to scale.

AI Agents can assist DevOps engineers with incident investigation, code reviews, FinOps optimization, and automated security assessments or penetration testing. AI acts as an analytical assistant that proposes actions, helping technical teams work faster and more systematically.

### Building Voice AI for Vietnamese

Traditional Speech-to-Speech models still face limitations with lower-resource languages such as Vietnamese.

The architecture is separated into three stages:

1. **STT (Speech-to-Text):** Convert speech into text.
2. **LLM (Large Language Model):** Analyze context and generate a response.
3. **TTS (Text-to-Speech):** Convert the response back into speech.

Separating the stages makes content easier to control and reduces hallucination. Tool Calling, context recognition, gender recognition, and interruption timing can make interactions more natural.

### Incident response with AWS DevOps Agent

AWS DevOps Agent helps address Fragmented Telemetry, where logs and traces are distributed across multiple sources.

The automated workflow includes:

1. Classify information.
2. Investigate the root cause.
3. Recommend remediation.
4. Improve the system.

A Human-in-the-loop model remains essential: AI proposes actions, while people review and decide whether to execute them.

### Transforming HR workflows with Amazon Q

Manual CV screening can be subjective and may overlook suitable candidates.

Amazon Q can understand job descriptions, extract information from CVs including PDFs and scanned images, compare candidates, and provide more objective scores. This reduces repetitive HR work and allows staff to focus on deeper evaluation.

### Security architecture for Amazon Q

Public endpoints can increase the risk of DDoS attacks, interception, or data leakage during transmission.

A secure connection flow can use VPC connections, private subnets, and an Application Load Balancer to protect internal data. Private connectivity and access permissions should be designed from the beginning when integrating AI into production systems.

## What I learned

### Design mindset

- **Human-in-the-loop:** AI supports and amplifies human capability rather than completely replacing specialists.
- **Business-first approach:** AI tools and technology processes should begin with real business problems and needs.
- AI adoption requires clear review mechanisms, permissions, and decision-making responsibilities.

### Technical architecture

- How STT, LLM, and TTS modules can be separated for Vietnamese voice recognition and responses.
- How VPCs, private subnets, and Application Load Balancers create closed network environments for AI systems and MCP servers.
- The roles of logs, metrics, traces, and observability in AI-assisted incident investigation.

### Modernization strategy

- AI is suitable for repetitive tasks such as reading CVs, summarizing error logs, and assisting root-cause analysis.
- Automation gives employees more time for strategic work and decision-making.
- Effective AI adoption requires sufficiently mature infrastructure, particularly observability and clear operational data.

## Applying the lessons to work

- **AWS DevOps Agent:** Experiment with project integration to reduce MTTR when incidents occur.
- **GenAI in business workflows:** Use Amazon Q Developer or AI Agents to help non-technical teams such as HR and Admin analyze data.
- **Security improvements:** Review API connections to third-party AI services and prefer private connections.
- **Human-in-the-loop:** Require human review before actions that affect production environments.

## Event experience

Attending FCAJ Community Day was a practical and in-depth experience that helped me learn about current AI Agent trends on AWS.

### Learning from experienced professionals

The Founder, CEO, Cloud Engineer, and Security Builder speakers provided perspectives from startups through large enterprises. Their sessions covered technology as well as real operational, HR, and security challenges.

### Visual technical demonstrations

Live demonstrations such as a responsive Voice Bot, AI-assisted system troubleshooting, and AI CV analysis made the workflows easier to understand. The examples showed how AI Agents combine analysis with Tool Calling to support operational work.

### Networking and discussion

The event provided opportunities to ask speakers about regional Vietnamese accents, data transfer costs, and real deployment issues. The discussion helped clarify the gap between technical demonstrations and production systems.

## Lessons learned

- AI is evolving from simple chatbots into Agent ecosystems that can analyze information and invoke tools.
- Data Security and Observability are essential foundations before integrating AI into enterprise operations.
- New technology must include role-based access control, review mechanisms, and clearly limited actions.
- AI is most effective when it helps people make faster, more accurate, data-informed decisions.

## Conclusion

FCAJ Community Day expanded my knowledge of cloud computing, AI Agents, Voice AI, DevOps automation, and AWS security architecture. It also provided clearer direction for applying these technologies to practical projects.
