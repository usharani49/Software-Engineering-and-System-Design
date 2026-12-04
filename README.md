## **Software Engineering and System Design**

## **Software Development Lifecycle (SDLC)**

SDLC is the structured process teams follow to build, release and maintain software.

A typical lifecycle has these phases:

1. **Requirement gathering**

   Understand what users and the business need.
2. **Planning**

   Estimate effort, identify risks and divide work into tasks.
3. **Design**

   Define architecture, components, APIs and database structure.
4. **Development**

   Developers write code and implement features.
5. **Testing**

   Verify functionality, performance, security and reliability.
6. **Deployment**

   Release the application to users.
7. **Maintenance**

   Fix bugs, monitor production and improve the application.

### **Practical example: Employee Management System**

Suppose your company wants an employee management application.

| SDLC phase   | Real-world activity                                 |
| ------------ | --------------------------------------------------- |
| Requirements | Employees must be searchable and editable           |
| Planning     | Create development tasks and estimates              |
| Design       | Decide components, API endpoints and data structure |
| Development  | Build employee list, search and edit features       |
| Testing      | Test search, validation and API failures            |
| Deployment   | Release the feature to production                   |
| Maintenance  | Fix reported bugs and improve performance           |

### **Important interview distinction**

SDLC describes the complete software development process.

Agile is one approach to managing and delivering work within that process.

Waterfall and Agile are different development methodologies.

### **Interview questions with answers**

**What is SDLC?**

SDLC is a structured process for planning, designing, developing, testing, deploying and maintaining software.

**Why is testing performed before deployment?**

To detect defects before users encounter them. It also reduces production failures and regression risks.

**Does SDLC end after deployment?**

No. Maintenance, monitoring, bug fixes and improvements continue after release.

**What happens if requirements change during development?**

The team evaluates the impact, updates requirements and priorities, adjusts estimates and implements the changes through its development process.

## **Agile Software Development**

Agile is an approach to software development where teams build and deliver software in small, repeated cycles.

Instead of developing the entire application and releasing it at the end, teams deliver smaller working features regularly.

### **Waterfall vs Agile**

**Waterfall**

1. Requirements
2. Design
3. Development
4. Testing
5. Deployment

Phases usually progress sequentially.

**Agile**

Plan

Develop

Test

Review

The team repeats this cycle for each increment of work.

| Waterfall                         | Agile                                      |
| --------------------------------- | ------------------------------------------ |
| Sequential phases                 | Iterative development                      |
| Changes are harder to accommodate | Changes are handled throughout development |
| Often delivers at the end         | Delivers working increments                |
| Testing often follows development | Testing happens throughout iterations      |

Agile does not mean skipping planning or documentation. It means adapting plans as the team learns.

## **Scrum framework**

Scrum is a framework teams use to apply Agile principles.

It defines specific accountabilities, events and work artifacts.

### **Scrum accountabilities**

**Product Owner**

- Defines product priorities.
- Manages the Product Backlog.
- Clarifies business requirements.
- Maximizes product value.

**Scrum Master**

- Helps the team follow Scrum.
- Removes or helps resolve impediments.
- Facilitates Scrum events.
- Supports continuous improvement.

**Developers**

- Design, build and test the product.
- Plan how to complete Sprint work.
- Maintain quality.
- Deliver a usable increment.

The Scrum Guide calls these three accountabilities, not traditional job titles. One person might perform multiple responsibilities in a real company.

## **Scrum events**

1. **Sprint Planning**

   The team decides what to accomplish during the Sprint and how to approach the work.
2. **Daily Scrum**

   Developers inspect progress toward the Sprint Goal and adapt their plan.

   Usually 15 minutes.
3. **Sprint Review**

   The team and stakeholders inspect the completed increment and discuss what to do next.
4. **Sprint Retrospective**

   The team discusses what went well, what went wrong and how to improve.

A Sprint is a fixed-length period of one month or less. Many software teams use two-week Sprints.

## **Scrum artifacts**

| Artifact        | Meaning                                             |
| --------------- | --------------------------------------------------- |
| Product Backlog | Ordered list of product work                        |
| Sprint Backlog  | Work selected for the current Sprint, plus the plan |
| Increment       | Completed, usable product work                      |

Each artifact has a commitment:

- Product Backlog: Product Goal.
- Sprint Backlog: Sprint Goal.
- Increment: Definition of Done.

## **Practical example: Your Employee Management System**

Suppose your team plans a two-week Sprint.

The Product Backlog contains:

- Add employee.
- Edit employee.
- Delete employee.
- Search employees.
- Filter by department.

During Sprint Planning, the team selects employee search and department filtering.

The Sprint Goal is:

"Allow users to find employees quickly using search and department filters."

During the Sprint:

- Developers implement the features.
- QA tests functionality.
- Developers fix defects.
- The team reviews progress in Daily Scrums.

At the Sprint Review, stakeholders inspect the working features.

At the Retrospective, the team discusses improvements for the next Sprint.

## **User stories and acceptance criteria**

A user story describes a feature from the user's perspective.

Common format:

"As a [user], I want [functionality], so that [benefit]."

Example:

"As an HR manager, I want to search employees by name so that I can find employee records quickly."

Acceptance criteria define the conditions the feature must satisfy.

Example:

- The user enters an employee name.
- Matching employees appear.
- Search is case-insensitive.
- An appropriate message appears when no employee matches.

A user story explains the need. Acceptance criteria define how the team verifies it.

## **Jira workflow**

A typical development ticket follows this workflow:

To Do

Ticket is ready for development.

In Progress

Developer is working on it.

Code Review

Another developer reviews the changes.

Testing

QA verifies the feature.

Done

Acceptance criteria are satisfied.

Actual Jira workflows differ between organizations. Some include additional states such as Blocked, Ready for QA or Reopened.

### **What happens during code review?**

Before merging code, another developer checks:

- Does the code meet the requirements?
- Is the implementation correct?
- Are there edge cases?
- Is the code readable and maintainable?
- Are tests sufficient?
- Does the change introduce security or performance issues?

A code review is not simply checking whether the code runs.

## **Interview questions with answers**

**What is Agile?**

Agile is an iterative approach to software development that emphasizes working software, collaboration, feedback and adapting to change.

**What is Scrum?**

Scrum is an Agile framework that organizes work into Sprints using defined accountabilities, events and artifacts.

**What is the difference between Sprint Review and Retrospective?**

- Sprint Review focuses on the product and feedback from stakeholders.
- Retrospective focuses on the team's process and improvements.

**What is the difference between Product Backlog and Sprint Backlog?**

- Product Backlog contains the ordered work for the product.
- Sprint Backlog contains the work selected for the current Sprint and the team's plan to achieve the Sprint Goal.

**What is a Definition of Done?**

It is the shared formal description of the quality measures an increment must meet to be considered complete.

**Can a Sprint's scope change?**

Yes. The team and Product Owner can clarify and renegotiate scope as they learn more, provided the Sprint Goal is not endangered.
