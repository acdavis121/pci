# pci

# Articles about AI usage from the PCI Security Standards Blog

https://blog.pcisecuritystandards.org/


## [AI Principles: Securing the Use of AI in Payment Environments](https://blog.pcisecuritystandards.org/ai-principles-securing-the-use-of-ai-in-payment-environments)

Provides the most complete guidance on AI models and usage, including what "Must be", "Should be", "Should not be" and "May be" done.

### AI Systems Must Be:
- AI systems must be deployed and managed in compliance with applicable PCI SSC requirements
### AI Systems Should Not Be:
- Trusted with high-impact secrets or unprotected sensitive data
- Given agency to perform operations which require the formal acceptance of responsibility 
- Used to generate security-sensitive random or secret values 
- Implemented with full agency over the creation and deployment process chain without a human-in-the-loop
- Provided with access to systems and information not required for their operation 

### AI Systems Should Be:
- Provided with access to account data only when it is suitably protected

- Deployed so that the actions performed by the AI can be logged and monitored, and a (human) individual held responsible for those actions

- Validated prior to, and throughout, deployment to confirm they continue to work as expected

- Implemented so that they can be easily disabled if required

- Protected against malicious input and malformed output

- Provided with limited, use case, and context specific credentials for any required access 

- Considered as a potential ‘malicious insider’ during threat analysis exercises and incident response walk-throughs 

- Implemented in a way that secures the operational environment, context / user-specific data from other users and other AI systems.


### AI Systems May Be:
- Provided with access to protected payment data

- Used to provide input to an approval decision and perform actions after an approval decision has been made

- Trusted to autonomously perform fail-secure actions 

- Used to gather, review, and summarize content 

- Used to generate content, as part of a product development or deployment process

- Used as part of user-interaction systems 

## Excerpts from blog posts highlighting current AI usage in other companies


### [The AI Exchange: Innovators in Payment Security Featuring Flywire](https://blog.pcisecuritystandards.org/the-ai-exchange-innovators-in-payment-security-featuring-flywire)

> **How have you most recently incorporated artificial intelligence within your organization?**
>
> Internally, we’re also leveraging AI to improve engineering productivity and operational workflows. Our development teams use AI-assisted 
> tooling to accelerate software development, automate routine tasks, and improve code quality. We’ve also begun introducing AI into support and 
> operational processes to help triage issues faster and surface insights from large volumes of operational data. 



### [The AI Exchange: Innovators in Payment Security Featuring Toast, Inc.](https://blog.pcisecuritystandards.org/the-ai-exchange-innovators-in-payment-security-featuring-toast-inc)

> **How have you most recently incorporated artificial intelligence within your organization?**
> 
> Internally, we’re applying and exploring many AI use cases including to accelerate the engineering lifecycle.



### [The AI Exchange: Innovators in Payment Security Featuring Checkout.com](https://blog.pcisecuritystandards.org/the-ai-exchange-innovators-in-payment-security-featuring-checkout-com)

nothing specifically about engineering/development of software, though "engineers", "engineering" and "engineering teams" are mentioned.



### [The AI Exchange: Innovators in Payment Security Featuring Bank of America](https://blog.pcisecuritystandards.org/the-ai-exchange-innovators-in-payment-security-featuring-bank-of-america)

> **How have you most recently incorporated artificial intelligence within your organization?**
> 
> We run hundreds of AI and machine-learning models across the organization for fraud, risk and customer experience to name a few. While it is difficult to pick out how it has been most recently incorporated, I can say that it has already become ubiquitous across the organization and we see it used in unique and different ways every day.


### [The AI Exchange: Innovators in Payment Security Featuring Soft Space](https://blog.pcisecuritystandards.org/the-ai-exchange-innovators-in-payment-security-featuring-soft-space)

>How have you most recently incorporated artificial intelligence within your organization?
>
>We are still in the experimental phase, but we have started pilots that use AI to support engineering, operations, and compliance workflows. We rely on both local and public LLM models depending on data sensitivity. AI assists with documentation, code analysis, operational insights, and interpreting security and compliance requirements. The focus is on building a safe foundation that respects data boundaries and regulatory expectations.


### [The AI Exchange: Innovators in Payment Security Featuring Jscrambler](https://blog.pcisecuritystandards.org/the-ai-exchange-innovators-in-payment-security-featuring-jscrambler)

>How have you most recently incorporated artificial intelligence within your organization?
>
>We’ve also adopted AI internally across our engineering and product teams, leveraging code assistants for secure software development, LLMs for reverse-engineering analysis, and multi-agent flows to support our research pipeline and content generation. But our biggest leap has been putting AI into our customers' hands, in production, with full human accountability. 



### [The AI Exchange: Innovators in Payment Security Featuring Block, Inc.](https://blog.pcisecuritystandards.org/the-ai-exchange-innovators-in-payment-security-featuring-block-inc)

>How have you most recently incorporated artificial intelligence within your organization?
>
>Our organization is incorporating AI into nearly all aspects of our work: software engineering, machine learning, security operations, and marketing.


### [The AI Exchange: Innovators in Payment Security Featuring Elavon Inc.](https://blog.pcisecuritystandards.org/the-ai-exchange-innovators-in-payment-security-featuring-elavon-inc)

>How have you most recently incorporated artificial intelligence within your organization?
>
>We have enabled engineers to complete their code through AI assistance using GitHub Copilot. We are also looking at how AI agents can work from user story through deploying to production, including automating code generation quality gates, deployment, and monitoring. In addition, we are exploring AI to support the generation of API integrations for merchants and partners.


### [The AI Exchange: Innovators in Payment Security Featuring Cloud Security Alliance](https://blog.pcisecuritystandards.org/the-ai-exchange-innovators-in-payment-security-featuring-cloud-security-alliance)

>How have you most recently incorporated artificial intelligence within your organization?
>
>We have used AI to accelerate coding and SQL query development, built internal bots that dynamically collect and surface organizational knowledge, and developed code snippets with the help of AI-assisted “vibe coding.” We also use AI to help developers troubleshoot code, including cases where a developer pastes a snippet of code as an image for suggestions and analysis.


### [The AI Exchange: Innovators in Payment Security Featuring Salesforce](https://blog.pcisecuritystandards.org/the-ai-exchange-innovators-in-payment-security-featuring-salesforce)

>How have you most recently incorporated artificial intelligence within your organization?
>
>We are using AI to automate the analysis of large regulatory documents, provide real-time feedback on control effectiveness, and support real-time security and architecture reviews. We are also applying it to continuous control testing and identifying control failures before they become larger risks.





