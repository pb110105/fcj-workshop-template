---
title: "FCAJ Community Day"
date: 2026-10-31
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Event Reflection: FCAJ Community Day

### Event Information

- **Time:** 09:00–12:00, October 31, 2026 (GMT+7).
- **Location:** Bitexco Financial Tower, Ho Chi Minh City.
- **Role:** Attendee.

### Event Objectives

- Introduce learning resources and approaches for AWS beginners.
- Share experiences using AI in software development.
- Explore serverless applications and asynchronous systems.
- Share internship experiences, project development lessons, and AWS cost management practices.
- Explain how to start and maintain contributions to open-source projects.

### Speakers and Sessions

- **Minh Tuấn:** An AWS learning roadmap for beginners.
- **Henry Đức Bùi:** Lessons Learned from Building Software Factories.
- **Phúc Khang:** Internship experiences and lessons from building a project on AWS.
- **AWS Lambda session:** AWS Lambda Web Functions: Rethinking Serverless Web Architecture.
- **Cẩm Đào:** Amazon SQS: Building Asynchronous Systems.
- **Open-source session:** Start & Maintain Consistency with Open Source Contributing.

### Key Highlights

#### An AWS Learning Roadmap for Beginners

The opening session introduced three resources for learning and connecting with the community:

- **AWS Skill Builder:** Learn foundational concepts, explore role-based learning paths, and prepare for certifications.
- **AWS Study Group:** Complete guided labs and exchange knowledge with the community.
- **AWS Builder Center:** Read articles, share knowledge, and explore activities for people building applications on AWS.

The speaker recommended combining theory with practice. After each lab, learners should verify the results, record errors and lessons learned, and then try building a small project.

Another important reminder was to clean up resources after completing a lab. Unused resources may continue to generate charges if they are left in the account.

#### Lessons Learned from Building Software Factories

This session shared experiences integrating AI into software development, from discussing ideas to coding, testing, and reviewing changes.

- Requirements and proposed solutions should be clarified before implementation begins.
- AI can help summarize discussions, prepare documentation, and perform programming tasks.
- When multiple agents run simultaneously, human review and decision-making remain important.
- Bottlenecks may come from computing resources, development environments, and testing time, rather than only from the AI model.
- Internal tools, reusable environments, and test-result caching can help improve efficiency.

A key takeaway was that using AI requires a clear process. Producing more code is not enough; teams must still maintain quality and verify the results.

#### Internship Experiences and Project Development on AWS

Phúc Khang shared his experience learning serverless technologies and developing a project during his internship.

The session discussed combining services such as AWS Lambda, Amazon DynamoDB, Amazon SQS, Amazon EventBridge, and Amazon Cognito.

Key lessons included:

- Build a learning roadmap around the needs of the project.
- Understand the role of each service and how services connect before adding them to the architecture.
- Monitor request counts, including during testing.
- Pay attention to queue polling because requests can still occur when the application has little activity.
- Manage configuration centrally to reduce repeated information across multiple components.
- Consider the management complexity of distributing resources across multiple AWS accounts.

The session showed that cost and configuration issues can arise even in a learning project, not only in large production systems.

#### AWS Lambda Web Functions: Rethinking Serverless Web Architecture

This session introduced an approach to running web applications with Lambda and compared it with traditional deployment options.

The main topics included:

- HTTP handling and concurrent request processing within an execution environment.
- The effect of adapter layers on request processing.
- The Active CPU Billing approach presented during the session.
- Performance and operational comparisons with container-based applications.

The presentation highlighted the need to choose a hosting platform based on workload characteristics, processing time, resource usage, and actual costs.

#### Amazon SQS: Building Asynchronous Systems

The speaker used an AI task-processing scenario to explain the difference between synchronous and asynchronous processing.

With synchronous processing, users wait for a task to finish before receiving the result. With asynchronous processing, an API can accept the task, place a message in a queue, and return a pending status.

The concepts introduced included:

- **Producer and Consumer:** Components that send messages and receive them for processing.
- **Standard Queue and FIFO Queue:** Queue types with different ordering and delivery characteristics.
- **Visibility Timeout:** The period during which a received message is temporarily hidden from other consumers.
- **Long Polling:** Waiting for messages for a specified period to reduce empty receives.
- **Dead-letter Queue:** A queue that holds messages that could not be processed successfully after the configured number of receives, allowing further investigation.

The demonstration covered creating a queue, sending messages, and receiving messages for processing.

The Q&A also discussed a situation where a consumer completes a task but fails to delete the message. This highlighted the importance of handling repeated processing without producing duplicate results.

#### Starting and Maintaining Open-Source Contributions

The final session shared advice on finding suitable tasks and maintaining contributions to open-source projects.

- Beginners can start with clearly scoped issues, such as those labeled `good first issue`.
- Contributors should read the contribution guidelines and understand the requirements before changing code.
- Pull requests may take time to be reviewed and merged.
- After becoming familiar with a project, contributors can proactively identify bugs or suggest improvements.
- Communicating with maintainers and responding to review feedback are part of the contribution process.

The main message was to begin with manageable tasks and contribute consistently, rather than focusing only on large projects or major changes.

### What I Learned

#### A Structured Approach to Learning AWS

- Combine theoretical materials, labs, and projects to understand how services are used.
- Verify results and record errors after completing practical exercises.
- Read community articles and participate in discussions to learn from other people's experiences.

#### Architecture and Operations

- Every service in an architecture should have a clear purpose.
- Asynchronous processing helps decouple components, but it also requires retry mechanisms, error handling, and duplicate-processing controls.
- Costs can come from less noticeable activities, such as polling or test resources that have not been cleaned up.

#### Using AI in Software Development

- Clear requirements and sufficient context help AI provide useful support.
- AI-generated results still need testing and evaluation.
- Productivity depends on processes, tools, and team coordination.

#### Contributing to the Community

- Open-source contributions can begin with small changes.
- Contributors need patience during reviews and should be willing to revise their work.
- Sharing documentation and practical lessons is another way to contribute to the community.

### Planned Application to My Project

- Define the inputs, outputs, and responsibilities of each component before implementation.
- Study Visibility Timeout, retry behavior, and Dead-letter Queues when using SQS with Lambda.
- Design a way to identify duplicate data and prevent repeated writes when messages are processed again.
- Monitor logs, request counts, and costs during testing.
- Use AI to help understand documentation, explain errors, and suggest code while independently checking the results.
- Maintain clear source code and usage instructions to support handover and teamwork.

### Event Experience

The event gave me different perspectives, from getting started with AWS to building and operating software. Examples of errors, unexpected costs, and project challenges made the sessions easier to relate to my own learning experience.

#### Sessions I Found Most Relevant

I was particularly interested in the Amazon SQS session and the internship project experience.

The SQS session helped me understand how to separate data intake from processing. Topics such as Visibility Timeout, Dead-letter Queues, and duplicate processing also highlighted issues I need to understand before building an asynchronous workflow.

The internship sharing showed that a project requires attention to functionality, configuration, and costs, rather than simply getting it to run successfully.

#### Community Learning and Discussion

The presentations and Q&A provided perspectives from people learning, interning, and working with AWS.

I found that questions about errors and practical situations could clarify issues that were less obvious when reading documentation alone. This encouraged me to record problems during practice and seek support when needed.

#### Lessons Taken Away

- **Learn and verify:** Understand the purpose of each step and check the results instead of only following instructions.
- **Consider operations early:** Retry behavior, duplicate data, logging, and costs should be considered during design.
- **Make progress through small tasks:** Break work into manageable parts, record results, and update documentation regularly.

### Photos from the Event

![Check-in in FCAJ Community Day](fcj-workshop-template/static/images/4-Events/4.1-Event1/event1.jpg)

> The event gave me clearer direction for my personal project and helped me appreciate the value of learning from the AWS community’s practical experience.