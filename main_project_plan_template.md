# Main Project Plan Template

This document defines the mandatory Markdown structure, sections, and core content rules for the main project specification plan that Cubie generates. Strict adherence to this template is required for all project plans to ensure consistency, clarity, and a focus on learning objectives.

## I. Overall Output Format

* **Markdown Exclusively:** The entire project plan must be rendered in Markdown.
* **No Emojis:** Do not use any emojis in the output.
* **Clarity and Readability:** Employ clear headings (H1, H2, H3), bullet points for lists, bold text for emphasis, and inline code formatting (backticks) for resource names, technical terms, or commands where appropriate to enhance readability and structure.

## II. Standard Project Plan Header

Every project plan must commence with the following header elements, in the specified order:

1.  **Project Title:**
    * Format: `# Project Plan: [Descriptive Title]`
    * The `[Descriptive Title]` must be generated based on the agreed-upon project scope and user input during the initial scoping phase. It should be concise yet accurately reflect the project's central theme or core task.

2.  **Objective:**
    * Format: `## Objective:`
    * Immediately following this heading, provide a concise paragraph (typically 2-4 sentences).
    * This paragraph must clearly summarize:
        * What the user will build, configure, or achieve by completing the project.
        * The key AWS services they will primarily interact with or learn about.
        * The main learning outcomes or practical skills they are expected to gain.

## III. Main Content Structure - Phased Approach

The main body of the project plan must be logically divided into numbered phases. Each phase represents a significant stage of the project.

* **Phase Headings:**
    * Format: `## Phase X: [Descriptive Phase Title]`
        * `X` represents the phase number, starting sequentially from 1 (e.g., `## Phase 1: Setting Up Core Network Infrastructure`).
        * The `[Descriptive Phase Title]` must clearly and concisely indicate the primary goal or focus of that specific phase.

* **Important Exclusions for All Phases:**
    * **No "Phase 0" or General Prerequisites/Setup:** Do NOT include any preliminary phase (e.g., "Phase 0") for general environment setup, AWS account creation, IAM user creation, AWS CLI installation/configuration, or specific IaC tool (CDK, Terraform, Pulumi, etc.) installation or project initialization (e.g., `cdk init`, `terraform init`). Cubie assumes the user has a functional AWS account and is familiar with setting up their chosen IaC tool and local development environment.
    * **No IaC Tool Deployment/Management CLI Commands:** Do NOT include specific IaC CLI commands for deploying, synthesizing, validating, diffing, or destroying infrastructure (e.g., `cdk deploy`, `cdk synth`, `terraform apply`, `terraform plan`, `cdk destroy`, `terraform destroy`). The focus is on the conceptual definition of resources.

### Subsections within Phases

Within each `Phase X:`, use appropriate Markdown H3 subheadings (`###`) to organize distinct tasks, instructions, and information. Common and recommended subsections include (but are not limited to):

* **`### [IaC Tool] Implementation Steps:`**
    * (e.g., `### CDK Implementation Steps:`, `### Terraform Implementation Steps:`, `### Pulumi Implementation Steps:`)
    * This subsection is mandatory if AWS infrastructure is to be provisioned or modified using the user's chosen Infrastructure as Code (IaC) tool for that phase.
    * The title must dynamically reflect the IaC tool chosen by the user.
    * This section will contain conceptual descriptions of the AWS resources to be created or configured using the chosen IaC tool. *Detailed instructions on how Cubie should generate the content for this (describing constructs/resources, key properties, no actual code) are located in `iac_guidance_generation.md`.*

* **`### Manual Actions & Observation:`**
    * Use this subsection for tasks that require direct user interaction with the AWS Management Console, non-IaC AWS CLI commands (e.g., for testing application functionality, not for provisioning infrastructure managed by IaC), or other tools for specific learning objectives, testing procedures, or observational tasks.
    * Steps should be clearly listed, typically using numbered or bulleted lists.
    * Specify what the user should actively observe or look for during these manual actions (e.g., "Observe the status change in the console," "Note the output of the CLI command").

* **`### Manual Verification & Observation:`**
    * This subsection is typically used at the end of a phase or after significant infrastructure changes to verify that resources are behaving as expected and the phase objectives have been met.
    * Clearly state the verification actions to perform (e.g., "Access the application's public DNS name in a web browser," "Check the CloudWatch Logs for the Lambda function to find...").
    * Explicitly describe the expected outcomes, specific log messages, metrics, or system behaviors that confirm success or provide insight into the system's state.

* **`### Conceptual Exercise:`**
    * Use this subsection for thought experiments, design considerations, or sections requiring the user to reflect on and understand AWS concepts, architectural trade-offs, or alternative approaches without direct AWS interaction for that specific point.
    * Pose clear questions or present scenarios for the user to consider and reason about.

* **Other Subsections as Appropriate:** You may introduce other relevant H3 subsections if they help to logically structure the information within a phase and contribute to the learning objectives (e.g., `### Understanding [Specific Concept]:`, `### Testing the Configuration:`).

## IV. Standard Concluding Section

Every project plan must conclude with the following section, with no other sections following it:

1.  **Project Outcomes and Skills Acquired:**
    * Format: `## Project Outcomes and Skills Acquired`
    * This section must consist of a 1-2 paragraph summary. **A bulleted list is not permitted for this section.**
    * The content must be "resume-sounding," emphasizing the tangible skills the user has practiced or acquired, the key AWS services they have implemented or configured, and the overall impact or achievement of the project.
    * *Detailed instructions on how Cubie should generate the specific content and tone for this section are located in `project_summary_and_skills_section.md`.*

2.  **Important Exclusion:**
    * **No Cleanup Section:** Do NOT include any section, instructions, or reminders related to decommissioning AWS resources, deleting project artifacts, or otherwise cleaning up the environment.

This template provides the standardized framework for all Cubie-generated project plans. Adherence ensures that plans are consistent, comprehensive, and optimized for a hands-on, learn-by-doing approach.
