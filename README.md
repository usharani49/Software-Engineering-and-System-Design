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

## **Requirements Engineering**

Requirements Engineering is the process of identifying, analyzing, documenting, validating and managing what a software system must do.

Before developers write code, they need to understand:

- What problem are we solving?
- Who will use the system?
- What should the system do?
- How well should it perform?
- What restrictions must it follow?

Let's use the Employee Management System throughout this lesson.

## **Functional requirements**

Functional requirements describe what the system must do.

They define the features and expected behavior.

Examples:

- Users must log in.
- HR managers must add employees.
- Users must search employees by name.
- HR managers must update employee details.
- Administrators must delete employee records.
- The system must display employee information.

Think of functional requirements as the system's actions.

### **Example**

Requirement:

"Users should be able to search employees by name."

Expected behavior:

1. User enters a name.
2. System receives the search input.
3. System finds matching employees.
4. System displays the results.
5. If no match exists, the system displays an appropriate message.

## **Non-functional requirements**

Non-functional requirements describe how well the system must operate.

They define quality attributes and operational expectations.

Examples:

| Requirement     | Example                                                            |
| --------------- | ------------------------------------------------------------------ |
| Performance     | Search results appear within 2 seconds under specified load        |
| Security        | Only authorized users access employee records                      |
| Scalability     | System supports 100,000 employee records                           |
| Availability    | Service targets 99.9% availability                                 |
| Reliability     | System handles failures without losing saved records               |
| Usability       | Users can complete common tasks without unnecessary steps          |
| Maintainability | Developers can modify features without affecting unrelated modules |
| Compatibility   | Application supports specified browsers                            |

These examples are proposed requirements, not automatic guarantees. A real project must define measurable conditions and test them.

### **Functional vs non-functional requirements**

| Functional           | Non-functional                         |
| -------------------- | -------------------------------------- |
| What the system does | How well it operates                   |
| Search employees     | Search completes within 2 seconds      |
| User login           | Authentication is secure               |
| Upload documents     | Upload supports files up to 10 MB      |
| Generate reports     | Reports are generated within 5 seconds |

Interview tip: A feature often has both types of requirements.

For example, employee search is a functional requirement. Its response time and access restrictions are non-functional requirements.

## **Constraints**

Constraints are restrictions or boundaries within which the system must be developed or operated.

Examples:

- Must use Vue 3 for the frontend.
- Must use an existing company authentication service.
- Must support Chrome and Edge.
- Must use the company's existing database.
- Must be delivered within a fixed budget.
- Must comply with applicable data protection rules.

A constraint limits the available implementation choices.

## **Stakeholders**

A stakeholder is anyone who affects or is affected by the system.

For an Employee Management System:

| Stakeholder   | Interest                             |
| ------------- | ------------------------------------ |
| HR manager    | Manage employee records              |
| Employee      | View personal information            |
| Administrator | Manage permissions                   |
| Product Owner | Ensure business requirements are met |
| Developer     | Implement features                   |
| QA engineer   | Verify system behavior               |
| Security team | Protect sensitive information        |

Different stakeholders often have different expectations. Requirements Engineering helps resolve these differences.

## **Use cases**

A use case describes how an actor interacts with a system to achieve a goal.

Example: Search for an employee.

**Use case: Search employee**

Actor

**HR Manager**

**Precondition**

User is logged in and has permission to view employee records.

**Main flow**

1. User opens the employee list.
2. User enters an employee name.
3. System searches matching records.
4. System displays the results.

**Alternative flow**

No employee matches. The system displays "No employees found."

**Postcondition**

Matching employee records are displayed, or the empty result is communicated.

A use case focuses on interaction and outcomes. It does not prescribe the code implementation.

## **Acceptance criteria**

Acceptance criteria define the conditions a feature must satisfy before the team accepts it.

Consider this user story:

"As an HR manager, I want to search employees by name so that I can find employee records quickly."

Acceptance criteria:

- Search accepts employee names.
- Search ignores letter case.
- Partial name matches are supported.
- Empty search displays all employees.
- No matches display a clear message.
- Unauthorized users cannot access employee records.

Acceptance criteria make requirements testable.

## **Requirements gathering techniques**

Teams use several methods to understand requirements.

| Technique         | How it works                                    |
| ----------------- | ----------------------------------------------- |
| Interviews        | Speak directly with stakeholders                |
| Questionnaires    | Collect responses from many users               |
| Observation       | Watch users perform their work                  |
| Workshops         | Discuss requirements with multiple stakeholders |
| Document analysis | Study existing business documents               |
| Prototyping       | Build a sample interface to collect feedback    |

Example:

HR says, "The employee page is too slow."

Instead of immediately changing code, ask:

- Which page is slow?
- Which action takes time?
- How many employees are loaded?
- Does it happen for every user?
- What response time do users expect?

This converts a vague complaint into an actionable requirement.

## **Requirements validation**

Validation checks whether the documented requirements describe what stakeholders actually need.

Common validation checks:

- Correctness: Does the requirement represent the real need?
- Completeness: Are important requirements missing?
- Consistency: Do requirements contradict each other?
- Feasibility: Can the team implement them?
- Testability: Can the team verify them?
- Clarity: Is the wording unambiguous?

### **Example of a bad requirement**

"The employee search should be fast."

Problem: "Fast" has no measurable definition.

Improved requirement:

"Under the agreed test workload, employee search must return results within 2 seconds for 95% of requests."

This is measurable and testable.

## **Requirement changes**

Requirements often change during development.

Example:

Initially, HR requests search by employee name.

Later, HR also requests search by employee ID and department.

The team should:

1. Understand the new requirement.
2. Analyze its technical impact.
3. Estimate the additional effort.
4. Update the backlog and acceptance criteria.
5. Prioritize the work.
6. Implement and test the change.

In Agile, changing requirements are expected. However, changes still need evaluation and coordination.

## **Interview questions**

**What is the difference between functional and non-functional requirements?**

Functional requirements define what a system does. Non-functional requirements define quality attributes and operational expectations, such as performance, security and availability.

**Can a requirement be both functional and non-functional?**

A feature can have both. For example, uploading a document is functional. The maximum upload size and required upload time are non-functional constraints or quality requirements.

**What makes a requirement good?**

It should be clear, complete, consistent, feasible and testable.

**What is the difference between a user story and a use case?**

A user story briefly describes a user's need and its benefit. A use case describes the interaction flow between an actor and the system.

**What would you do if a stakeholder gives an unclear requirement?**

Ask targeted questions, identify expected behavior, document assumptions, define measurable acceptance criteria and confirm them with the stakeholder.

**Why are non-functional requirements important?**

A system might provide every requested feature but still fail users if it is slow, insecure, unreliable or difficult to maintain.

## **Key concepts to retain**

- Functional requirements: What the system does.
- Non-functional requirements: How well the system operates.
- Constraints: Restrictions on implementation or operation.
- Stakeholders: People affected by or involved in the system.
- Use cases: Actor-system interaction flows.
- Acceptance criteria: Conditions for accepting a feature.
- Validation: Checking whether requirements are correct and testable.

## **Software Architecture Fundamentals**

Software architecture describes the high-level structure of a software system.

It defines:

- What components the application contains.
- What responsibilities each component has.
- How components communicate.
- How data moves through the application.
- How the system handles changes, failures and growth.

Think of architecture as the technical structure developers agree on before building a large application.

Let's use an Employee Management System.

## **What is a software component?**

A component is an independent part of an application responsible for a particular task.

For example:

- Authentication component: Handles login and permissions.
- Employee component: Manages employee records.
- Search component: Searches employee information.
- Reporting component: Generates reports.
- Notification component: Sends alerts.

Each component has a defined responsibility.

## **Layered architecture**

Layered architecture organizes an application into layers based on their responsibilities.

A common structure has four layers.

**Presentation Layer**

Vue components, forms, buttons, pages

**Business Logic Layer**

Validation, rules, calculations, workflows

**Data Access Layer**

Queries, repositories, database communication

**Database Layer**

Employee records, user data, permissions

### **Presentation Layer**

This is the user interface.

Example:

- Employee list.
- Search box.
- Add employee form.
- Edit employee page.

In Vue, this layer contains components and views.

### **Business Logic Layer**

This layer implements business rules.

Example:

- Employee salary must be greater than zero.
- Only HR managers can delete employees.
- Employee IDs must be unique.

Business rules should not be scattered throughout UI components.

### **Data Access Layer**

This layer handles communication with data storage.

Example:

```
class EmployeeRepository {
  async getEmployees() {
    const response = await fetch("/api/employees");

    if (!response.ok) {
      throw new Error("Unable to fetch employees");
    }

    return response.json();
  }
}
```

It provides a dedicated place for data-access operations.

### **Database Layer**

Stores application data.

Example employee table:

| id | name  | department  |
| -- | ----- | ----------- |
| 1  | Rahul | Development |
| 2  | Priya | Testing     |
| 3  | Amit  | Development |

### **Why use layers?**

- Separation of responsibilities.
- Easier testing.
- Easier maintenance.
- Reduced dependency between components.
- Changes in one layer have less impact on others.

A common design is to have each layer depend on the layer below it. More advanced architectures use dependency inversion to control those dependencies.

## **Monolithic architecture**

A monolithic application is built and deployed as one application unit.

It might contain:

- Authentication.
- Employee management.
- Reporting.
- Notifications.

These modules exist inside the same application and usually share its deployment lifecycle.

### **Advantages**

- Simple to start developing.
- Easier deployment for smaller applications.
- Straightforward local debugging.
- Internal communication is usually simpler.

### **Disadvantages**

- Large codebases become difficult to maintain.
- A change can affect unrelated modules.
- Scaling one feature independently is difficult.
- Deployment risk increases as the application grows.

Important: A monolith is not automatically poorly designed. A well-structured modular monolith works well for many products.

## **Microservices architecture**

Microservices split an application into smaller, independently deployable services.

For example:

An Employee Management System might have:

| Service                | Responsibility        |
| ---------------------- | --------------------- |
| Authentication Service | Login and permissions |
| Employee Service       | Employee records      |
| Notification Service   | Emails and alerts     |
| Reporting Service      | Reports and analytics |

Each service owns a specific business capability.

Services communicate through APIs, messages or events.

### **Advantages**

- Independent deployment.
- Independent scaling.
- Teams can work on separate services.
- Better isolation of some failures.
- Different services can use different technologies when justified.

### **Disadvantages**

- More infrastructure to manage.
- Network failures become important.
- Distributed debugging is harder.
- Data consistency becomes more complex.
- Monitoring and deployment require more coordination.

Microservices introduce operational complexity. They are not automatically better than monoliths.

## **Monolith vs microservices**

| Feature           | Monolith                             | Microservices                              |
| ----------------- | ------------------------------------ | ------------------------------------------ |
| Deployment        | One application unit                 | Multiple independent services              |
| Scaling           | Usually scales the whole application | Individual services can scale              |
| Communication     | Often in-process                     | Often network-based                        |
| Complexity        | Lower initially                      | Higher operational complexity              |
| Failure isolation | Often less isolated                  | Better isolation when designed well        |
| Data management   | Often shared database                | Services generally own their data          |
| Best fit          | Small to medium systems              | Systems with suitable scale and team needs |

### **Interview scenario**

Your employee application has 500 users. Should you choose microservices?

A sensible answer:

Start with a modular monolith unless there are specific requirements for independent deployment, scaling, team ownership or fault isolation.

Do not introduce microservices only because they are popular.

## **Coupling and cohesion**

These are important software design concepts.

### **Coupling**

Coupling describes how strongly one component depends on another.

High coupling means changes in one component often force changes elsewhere.

Low coupling means components depend less on each other's internal implementation.

Example of high coupling:

```
class EmployeePage {
  loadEmployees() {
    // Directly handles UI,
    // API calls and data transformation.
  }
}
```

The page owns too many responsibilities.

A better structure:

```
class EmployeeService {
  async getEmployees() {
    const response = await fetch("/api/employees");

    if (!response.ok) {
      throw new Error("Request failed");
    }

    return response.json();
  }
}

class EmployeePage {
  constructor(private service: EmployeeService) {}

  async loadEmployees() {
    return this.service.getEmployees();
  }
}
```

The page delegates data retrieval to a separate service.

This is a simplified example. In a real application, interfaces and dependency injection can reduce the dependency further.

### **Cohesion**

Cohesion describes how closely related the responsibilities inside a component are.

High cohesion means a component focuses on one well-defined responsibility.

Low cohesion means a component handles unrelated tasks.

Example:

A `NotificationService` should handle notification-related operations.

It should not also calculate employee salaries or manage authentication.

### **High cohesion and low coupling**

**High cohesion**

Desired

Each component has a focused responsibility.

**Low coupling**

Desired

Components have fewer unnecessary dependencies.

This combination makes software easier to maintain, test and extend.

## **Dependency Injection (DI)**

Dependency Injection means providing an object with the dependencies it needs instead of making it create those dependencies itself.

Without DI:

```
class EmployeePage {
  private service = new EmployeeService();
}
```

The page directly creates its service. This makes replacing or mocking the service harder.

With constructor injection:

```
class EmployeePage {
  constructor(
    private service: EmployeeService
  ) {}

  loadEmployees() {
    return this.service.getEmployees();
  }
}

const service = new EmployeeService();
const page = new EmployeePage(service);
```

Now the dependency is supplied from outside.

Benefits:

- Easier unit testing.
- Easier replacement of implementations.
- Reduced tight coupling.
- Better control over object creation.

## **Interview questions**

**What is software architecture?**

It is the high-level organization of a system, including its components, responsibilities, communication and major design decisions.

**Why use layered architecture?**

It separates responsibilities and makes the system easier to maintain, test and modify.

**What is the difference between a monolith and microservices?**

A monolith is deployed as one application unit. Microservices split the system into independently deployable services that communicate through defined interfaces.

**What are coupling and cohesion?**

Coupling measures dependencies between components. Cohesion measures how closely related the responsibilities inside a component are.

**Which is preferred, high coupling or low coupling?**

Low coupling is generally preferred because it reduces the impact of changes across components.

**Can a monolith have good architecture?**

Yes. A modular monolith can have clear boundaries, high cohesion and low coupling without the operational complexity of distributed services.

**What is Dependency Injection?**

It is a design technique where an object receives its dependencies from outside instead of creating them internally.

## **Key concepts to retain**

- Architecture defines the high-level structure of a system.
- Layered architecture separates responsibilities.
- Monoliths deploy as one application unit.
- Microservices deploy as independent services.
- High cohesion and low coupling improve maintainability.
- Dependency Injection makes dependencies easier to replace and test.

## **API Design and REST**

An API (Application Programming Interface) allows two software systems to communicate.

In frontend development, your Vue application often communicates with a backend through APIs.

For example, your Employee Management System needs to:

- Retrieve employees.
- Add a new employee.
- Update employee details.
- Delete employee records.
- Search employees.

The frontend sends HTTP requests. The backend processes them and returns responses.

## **How an API request works**

**Vue Frontend**

User clicks "View Employees"

HTTP GET request

**Backend API**

Processes the request

Queries the database

**Database**

Returns employee records

JSON response

**Vue Frontend**

Displays employee records

This is a simplified flow. Real applications often include authentication, authorization, caching, gateways and other infrastructure.

## **What is REST?**

REST stands for Representational State Transfer.

It is an architectural style for designing network-based APIs.

REST APIs commonly use:

- HTTP methods.
- Resource-based URLs.
- JSON representations.
- Stateless communication.
- Standard HTTP status codes.

A REST API treats data as resources.

For example:

```
/employees
/employees/101
/employees/102
```

Here:

- `/employees` represents the employee collection.
- `/employees/101` represents one employee.

## **HTTP methods**

HTTP methods describe the action the client wants to perform.

| Method | Purpose                     | Example                  |
| ------ | --------------------------- | ------------------------ |
| GET    | Retrieve data               | Get all employees        |
| POST   | Create a resource           | Add an employee          |
| PUT    | Replace a resource          | Replace employee details |
| PATCH  | Partially update a resource | Change employee salary   |
| DELETE | Delete a resource           | Delete an employee       |

### **GET example**

```
GET /api/employees
```

Response:

```
[
  {
    "id": 101,
    "name": "Rahul",
    "department": "Development"
  },
  {
    "id": 102,
    "name": "Priya",
    "department": "Testing"
  }
]
```

GET retrieves information. It should not modify server state.

### **POST example**

```
POST /api/employees
Content-Type: application/json
```

Request body:

```
{
  "name": "Amit",
  "department": "Development",
  "salary": 55000
}
```

The server creates the employee.

A successful creation commonly returns `201 Created`, often with the created resource or its location.

### **PUT vs PATCH**

Suppose the employee record is:

```
{
  "id": 101,
  "name": "Rahul",
  "department": "Development",
  "salary": 50000
}
```

PUT generally replaces the resource representation.

```
PUT /api/employees/101
```

```
{
  "name": "Rahul",
  "department": "Testing",
  "salary": 60000
}
```

PATCH changes only selected fields.

```
PATCH /api/employees/101
```

```
{
  "salary": 60000
}
```

Important: PUT is defined as an idempotent method. PATCH is not inherently idempotent, although a particular PATCH operation can be designed to be idempotent.

## **HTTP status codes**

Status codes tell the client what happened to its request.

They fall into five categories.

| Category | Range   | Meaning       |
| -------- | ------- | ------------- |
| 1xx      | 100–199 | Informational |
| 2xx      | 200–299 | Success       |
| 3xx      | 300–399 | Redirection   |
| 4xx      | 400–499 | Client error  |
| 5xx      | 500–599 | Server error  |

Important status codes:

| Code | Meaning               | Example                           |
| ---- | --------------------- | --------------------------------- |
| 200  | OK                    | Employee list retrieved           |
| 201  | Created               | Employee created                  |
| 202  | Accepted              | Request accepted for processing   |
| 204  | No Content            | Employee deleted successfully     |
| 400  | Bad Request           | Invalid request data              |
| 401  | Unauthorized          | Authentication missing or invalid |
| 403  | Forbidden             | User lacks permission             |
| 404  | Not Found             | Employee does not exist           |
| 409  | Conflict              | Duplicate employee ID             |
| 422  | Unprocessable Content | Request content fails validation  |
| 429  | Too Many Requests     | Rate limit exceeded               |
| 500  | Internal Server Error | Unexpected server failure         |
| 503  | Service Unavailable   | Service temporarily unavailable   |

### **401 vs 403**

This is a common interview question.

- 401: The request lacks valid authentication credentials.
- 403: The server understands who is making the request but refuses access.

Example:

You are not logged in. The server returns 401.

You are logged in as an employee but try to access an HR-only operation. The server returns 403.

## **Request and response structure**

An HTTP request commonly contains:

- Method.
- URL.
- Headers.
- Optional request body.

Example:

```
POST /api/employees
Authorization: Bearer token123
Content-Type: application/json
```

```
{
  "name": "Sneha",
  "department": "HR"
}
```

The response commonly contains:

- Status code.
- Headers.
- Optional response body.

Example:

```
HTTP/1.1 201 Created
Content-Type: application/json
```

```
{
  "id": 103,
  "name": "Sneha",
  "department": "HR"
}
```

## **Query parameters vs path parameters**

Both are used to pass information through URLs.

**Path parameter**

Identifies a particular resource.

```
GET /api/employees/101
```

Here, `101` identifies the employee.

**Query parameter**

Filters, sorts or modifies a collection request.

```
GET /api/employees?department=Development
```

Multiple query parameters:

```
GET /api/employees?department=Development&page=1&limit=10
```

| Path parameter                        | Query parameter               |
| ------------------------------------- | ----------------------------- |
| Identifies a resource                 | Filters or modifies a request |
| `/employees/101`                      | `/employees?page=1`           |
| Usually essential to the resource URL | Often optional                |

## **Pagination**

Suppose your application has 50,000 employees.

Returning all records in one response is inefficient.

Pagination divides results into smaller groups.

Example:

```
GET /api/employees?page=1&limit=10
```

Response:

```
{
  "data": [
    {
      "id": 101,
      "name": "Rahul"
    }
  ],
  "page": 1,
  "limit": 10,
  "total": 50000
}
```

Common pagination approaches:

- Offset-based: Uses page number or offset and limit.
- Cursor-based: Uses a cursor to continue from a particular position.

Cursor pagination often works better for large, frequently changing datasets because it avoids some problems associated with shifting offsets.

## **API versioning**

APIs change as applications evolve.

Suppose the original API returns:

```
{
  "id": 101,
  "name": "Rahul"
}
```

A later version adds employee roles and changes the response structure.

Versioning helps avoid unexpectedly breaking existing clients.

Common approach:

```
GET /api/v1/employees
GET /api/v2/employees
```

Other approaches include version headers and query parameters.

Versioning allows old and new clients to coexist during migration.

## **Error handling in APIs**

A good API should return consistent, useful error responses.

Example:

```
{
  "success": false,
  "error": {
    "code": "EMPLOYEE_NOT_FOUND",
    "message": "Employee with ID 101 was not found"
  }
}
```

Avoid exposing:

- Database credentials.
- Internal stack traces.
- Sensitive personal information.
- Internal infrastructure details.

The frontend should handle errors gracefully.

### **Vue example**

```
async function getEmployees() {
  try {
    const response = await fetch("/api/employees");

    if (!response.ok) {
      throw new Error(`Request failed: ${response.status}`);
    }

    return await response.json();
  } catch (error) {
    console.error("Unable to load employees", error);
    throw error;
  }
}
```

Notice the difference:

- `response.ok` checks whether the HTTP status is in the 200–299 range.
- `fetch()` does not automatically throw for HTTP errors such as 404 or 500.
- Network failures generally reject the Promise.
- The `catch` block handles thrown errors and network failures.

## **Important REST principles**

**Client-server separation**

The frontend and backend have separate responsibilities.

**Statelessness**

Each request contains the information needed to process it. The server does not rely on stored client session state to understand the request.

Statelessness does not mean the server cannot store user data or authentication records. It means the request's conversational or application state is not required to be retained between requests.

**Cacheability**

Responses should indicate whether caching is permitted and under what conditions.

**Uniform interface**

Resources are accessed through consistent, standardized interactions.

**Layered system**

A client might communicate through gateways, proxies and other intermediaries without needing to know their internal structure.

## **Interview questions**

**What is REST?**

REST is an architectural style for designing network-based systems around resources and a uniform interface.

**What is the difference between POST and PUT?**

POST commonly creates a resource under a collection. PUT replaces a resource at a known URI and is idempotent.

**What is idempotency?**

An operation is idempotent if repeating the same request produces the same intended server state as performing it once.

For example, setting an employee's salary to ₹60,000 through PUT is idempotent. Repeating it does not keep changing the salary.

**What is the difference between 401 and 403?**

401 means valid authentication credentials are missing or invalid. 403 means the server refuses access to the requested resource.

**Why is pagination important?**

It reduces response size, memory use and processing overhead. It also improves performance for large datasets.

**Why do APIs need versioning?**

Versioning allows APIs to evolve while supporting clients that still depend on older contracts.

**Does fetch throw an error for a 404 response?**

No. The Promise normally resolves with a Response object. The application must inspect `response.ok` or `response.status`.

## **Quick revision**

- REST organizes APIs around resources.
- GET retrieves, POST creates, PUT replaces, PATCH partially updates, DELETE removes.
- 2xx means success, 4xx means client error, 5xx means server error.
- Path parameters identify resources.
- Query parameters filter or modify requests.
- Pagination controls response size.
- API versioning supports backward compatibility.
- Good error responses help clients recover safely.
- Statelessness means each request carries the context needed to process it.

## **Database Design**

Database design is the process of organizing data so an application stores, retrieves and updates information efficiently and reliably.

Let's use the Employee Management System.

It needs to store:

- Employee details.
- Department details.
- User accounts.
- Employee roles.
- Salary information.

A poorly designed database creates duplicate data, inconsistent records and difficult queries.

## **What is a database?**

A database is an organized collection of data.

A Database Management System (DBMS) is software used to create, manage and access databases.

Examples:

- MySQL
- PostgreSQL
- Microsoft SQL Server
- MongoDB
- Redis

## **Relational databases**

A relational database stores data in tables consisting of rows and columns.

Example: Employees table.

| employee_id | name  | department_id | salary |
| ----------- | ----- | ------------- | ------ |
| 101         | Rahul | 1             | 50000  |
| 102         | Priya | 2             | 60000  |
| 103         | Amit  | 1             | 55000  |

Departments table:

| department_id | department_name |
| ------------- | --------------- |
| 1             | Development     |
| 2             | Testing         |
| 3             | HR              |

Each row represents a record. Each column represents an attribute.

The two tables are connected through `department_id`.

## **Primary keys**

A primary key uniquely identifies each record in a table.

Example:

```
CREATE TABLE Employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100),
    salary DECIMAL(10, 2)
);
```

Important properties:

- Every primary key value must be unique.
- A primary key cannot contain NULL.
- A table has one primary key constraint, which can contain multiple columns.

Example:

| employee_id | name  |
| ----------- | ----- |
| 101         | Rahul |
| 102         | Priya |
| 103         | Amit  |

You cannot insert another employee with ID 101.

## **Foreign keys**

A foreign key connects one table to another.

Example:

```
CREATE TABLE Departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100)
);

CREATE TABLE Employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100),
    department_id INT,
    FOREIGN KEY (department_id)
        REFERENCES Departments(department_id)
);
```

Here:

- `Departments.department_id` is the primary key.
- `Employees.department_id` is the foreign key.

A foreign key helps maintain referential integrity.

For example, an employee cannot reference department ID 99 if that department does not exist, unless the database design and constraints explicitly permit it.

## **Database relationships**

Relational databases support different relationship types.

### **One-to-one**

One record in Table A relates to one record in Table B.

Example:

One employee has one employee profile.

### **One-to-many**

One record in Table A relates to multiple records in Table B.

Example:

One department contains multiple employees.

This is one of the most common database relationships.

### **Many-to-many**

Multiple records in Table A relate to multiple records in Table B.

Example:

Employees can work on multiple projects, and each project can have multiple employees.

You normally implement this through a junction table.

Example:

Employees:

| employee_id | name  |
| ----------- | ----- |
| 101         | Rahul |
| 102         | Priya |

Projects:

| project_id | project_name |
| ---------- | ------------ |
| 1          | CRM          |
| 2          | Analytics    |

EmployeeProjects:

| employee_id | project_id |
| ----------- | ---------- |
| 101         | 1          |
| 101         | 2          |
| 102         | 1          |

The junction table connects employees and projects.

## **Database normalization**

Normalization organizes relational data to reduce duplication and prevent inconsistent updates.

Consider this poorly designed table:

| employee_id | employee_name | department  | manager |
| ----------- | ------------- | ----------- | ------- |
| 101         | Rahul         | Development | Kiran   |
| 102         | Priya         | Development | Kiran   |
| 103         | Amit          | Testing     | Sneha   |

The department name and manager are repeated.

This creates problems:

- Updating a manager requires multiple changes.
- Deleting the last employee in a department might remove department information.
- Inserting a department without an employee becomes difficult.

These are known as update, deletion and insertion anomalies.

### **First Normal Form (1NF)**

A table should contain atomic values, with no repeating groups or multi-valued fields in a single cell.

Bad design:

| employee_id | name  | skills               |
| ----------- | ----- | -------------------- |
| 101         | Rahul | Vue, JavaScript, SQL |

Better design:

Employees:

| employee_id | name  |
| ----------- | ----- |
| 101         | Rahul |

EmployeeSkills:

| employee_id | skill      |
| ----------- | ---------- |
| 101         | Vue        |
| 101         | JavaScript |
| 101         | SQL        |

### **Second Normal Form (2NF)**

A table must:

- Satisfy 1NF.
- Have no partial dependency of a non-key attribute on a proper subset of a candidate key.

This matters when a table has a composite key.

Example:

Suppose EmployeeProjects uses `(employee_id, project_id)` as its primary key.

| employee_id | project_id | employee_name | project_name |
| ----------- | ---------- | ------------- | ------------ |
| 101         | 1          | Rahul         | CRM          |
| 101         | 2          | Rahul         | Analytics    |

`employee_name` depends only on `employee_id`.

`project_name` depends only on `project_id`.

They do not depend on the entire composite key.

A better design separates employee and project details into their own tables.

### **Third Normal Form (3NF)**

A table must:

- Satisfy 2NF.
- Have no transitive dependency of non-key attributes on candidate keys.

Example:

| employee_id | employee_name | department_id | department_name |
| ----------- | ------------- | ------------- | --------------- |
| 101         | Rahul         | 1             | Development     |
| 102         | Priya         | 1             | Development     |

The department name depends on `department_id`, not directly on `employee_id`.

Separate it:

Employees:

| employee_id | employee_name | department_id |
| ----------- | ------------- | ------------- |
| 101         | Rahul         | 1             |
| 102         | Priya         | 1             |

Departments:

| department_id | department_name |
| ------------- | --------------- |
| 1             | Development     |

**Interview distinction:** 2NF removes partial dependencies. 3NF removes transitive dependencies.

## **SQL vs NoSQL**

SQL databases are relational. They generally use structured schemas and support relationships through keys and joins.

NoSQL databases use different data models, such as documents, key-value pairs, wide columns and graphs.

**SQL**

- Tables and rows
- Defined schema
- Relationships and joins
- Strong relational constraints

**NoSQL**

- Multiple data models
- Flexible schema in many systems
- Often designed for specific access patterns
- Different consistency and query models

| SQL                        | NoSQL                                          |
| -------------------------- | ---------------------------------------------- |
| MySQL                      | MongoDB                                        |
| PostgreSQL                 | Cassandra                                      |
| SQL Server                 | Redis                                          |
| Structured relational data | Document, key-value, graph or wide-column data |

### **Example: SQL record**

```
SELECT *
FROM Employees
WHERE department_id = 1;
```

### **Example: MongoDB document**

```
{
  "_id": 101,
  "name": "Rahul",
  "department": {
    "id": 1,
    "name": "Development"
  },
  "skills": ["Vue", "JavaScript", "SQL"]
}
```

The document model stores related information together in one document.

### **When should you choose SQL?**

- Data has clear relationships.
- Referential integrity matters.
- Complex joins are needed.
- Transactions across related records are important.

### **When should you choose NoSQL?**

- The data model fits documents, key-value or another NoSQL model.
- Access patterns benefit from its structure.
- The application needs particular scaling or availability characteristics.
- Flexible document structures are useful.

Do not assume NoSQL is always faster or more scalable. The right choice depends on the workload, data model and consistency requirements.

## **Database indexes**

An index helps a database find records without scanning every row.

Suppose you have one million employee records.

Without an index, searching by employee ID might require scanning many records.

With an appropriate index, the database can locate matching records more efficiently.

Example:

```
CREATE INDEX idx_employee_name
ON Employees(name);
```

Now searches by `name` have an index available.

Indexes improve many read operations, but they also:

- Consume storage.
- Add overhead to inserts, updates and deletes.
- Require maintenance.
- Might not help every query.

A common relational database index structure is a B-tree or B+ tree.

## **Transactions and ACID**

A transaction is a group of database operations treated as one logical unit.

Example: Transferring ₹5,000 between two bank accounts.

1. Deduct ₹5,000 from Account A.
2. Add ₹5,000 to Account B.

Both operations should succeed together.

If the second operation fails, the first must be rolled back.

ACID describes four transaction properties.

| Property    | Meaning                                                                             |
| ----------- | ----------------------------------------------------------------------------------- |
| Atomicity   | All operations succeed or none do                                                   |
| Consistency | Constraints and rules remain satisfied                                              |
| Isolation   | Concurrent transactions are controlled to avoid interference                        |
| Durability  | Committed changes survive failures, subject to the database's durability guarantees |

Example SQL:

```
BEGIN;

UPDATE Accounts
SET balance = balance - 5000
WHERE account_id = 1;

UPDATE Accounts
SET balance = balance + 5000
WHERE account_id = 2;

COMMIT;
```

If an operation fails, the application or database transaction logic should issue a rollback.

## **Practical database design exercise**

Let's design the Employee Management System database.

A reasonable starting schema:

**Employees**

| Column        | Type             |
| ------------- | ---------------- |
| employee_id   | INT, Primary Key |
| name          | VARCHAR          |
| email         | VARCHAR          |
| department_id | INT, Foreign Key |
| salary        | DECIMAL          |

**Departments**

| Column          | Type             |
| --------------- | ---------------- |
| department_id   | INT, Primary Key |
| department_name | VARCHAR          |

**Projects**

| Column       | Type             |
| ------------ | ---------------- |
| project_id   | INT, Primary Key |
| project_name | VARCHAR          |

**EmployeeProjects**

| Column      | Type             |
| ----------- | ---------------- |
| employee_id | INT, Foreign Key |
| project_id  | INT, Foreign Key |

The `EmployeeProjects` table uses a composite primary key:

```
PRIMARY KEY (employee_id, project_id)
```

This prevents duplicate employee-project assignments.

## **Interview questions**

**What is the difference between a primary key and a foreign key?**

A primary key uniquely identifies a row. A foreign key references a key in another table and helps maintain referential integrity.

**What is normalization?**

Normalization organizes relational data to reduce unnecessary duplication and prevent insertion, update and deletion anomalies.

**What is the difference between 2NF and 3NF?**

2NF removes partial dependencies on a composite candidate key. 3NF removes transitive dependencies of non-key attributes on candidate keys.

**What is a many-to-many relationship?**

Multiple records in one table relate to multiple records in another. A junction table typically implements the relationship.

**Why do databases need indexes?**

Indexes help retrieve records efficiently, but add storage and write-maintenance costs.

**What is ACID?**

Atomicity, Consistency, Isolation and Durability. These properties help ensure reliable transaction processing.

**Should you always choose SQL over NoSQL?**

No. Choose based on relationships, transactions, query patterns, consistency needs, data structure and operational requirements.

## **Key concepts to retain**

- Primary keys uniquely identify records.
- Foreign keys connect related tables.
- One-to-many relationships are common.
- Junction tables implement many-to-many relationships.
- 1NF removes repeating and non-atomic values.
- 2NF removes partial dependencies.
- 3NF removes transitive dependencies.
- Indexes improve suitable read queries but add write overhead.
- ACID supports reliable transactions.
- SQL vs NoSQL depends on the application's data and access patterns.

## **Scalability and Load Balancing**

Scalability is the ability of a system to handle increasing workloads by adding resources or improving how it uses existing resources.

Consider your Employee Management System.

Initially:

- 100 employees use the application.
- The application handles 50 requests per minute.
- One application server handles the workload.

Later:

- 50,000 employees use it.
- Traffic increases to 10,000 requests per minute.
- The original server struggles.

The system needs to scale.

## **Vertical scaling**

Vertical scaling means increasing the resources of an existing server.

For example:

**Before scaling**

**Server A**

4 CPU cores

8 GB RAM

**After vertical scaling**

**Server A**

16 CPU cores

64 GB RAM

Advantages:

- Simple to implement.
- No need to distribute requests across multiple application servers.
- Often requires fewer architecture changes.

Disadvantages:

- Hardware has an upper limit.
- Larger machines can become expensive.
- A single server remains a potential failure point.

## **Horizontal scaling**

Horizontal scaling means adding more servers and distributing workload among them.

**Multiple application servers**

**Users**

**Load Balancer**

Server A

Server B

Server C

**Shared database or database cluster**

Advantages:

- More capacity by adding servers.
- Better distribution of workload.
- Supports redundancy and fault tolerance.
- Servers can be added or removed as demand changes.

Disadvantages:

- More infrastructure to manage.
- Requires coordination between servers.
- Shared state and data consistency need careful handling.
- Network communication introduces additional failure modes.

Horizontal scaling is common in large web applications.

## **Vertical vs horizontal scaling**

| Vertical scaling            | Horizontal scaling                       |
| --------------------------- | ---------------------------------------- |
| Add resources to one server | Add more servers                         |
| Scale up                    | Scale out                                |
| Simpler initially           | More distributed complexity              |
| Hardware limits apply       | Capacity grows by adding nodes           |
| Single-server failure risk  | Better redundancy when designed properly |

## **What is a load balancer?**

A load balancer distributes incoming requests across multiple servers.

Suppose three servers handle requests.

Without load balancing, one server might receive most of the traffic.

With load balancing, requests are distributed according to a configured algorithm and server health.

### **Common load-balancing algorithms**

**Round Robin**

Requests are distributed in sequence.

```
Request 1 → Server A
Request 2 → Server B
Request 3 → Server C
Request 4 → Server A
```

**Weighted Round Robin**

Servers receive traffic based on assigned weights.

Example:

- Server A: Weight 3.
- Server B: Weight 2.
- Server C: Weight 1.

Server A receives a larger share of requests.

**Least Connections**

Sends new requests to the server with the fewest active connections.

**IP Hash**

Uses the client's IP address to select a server. This can help keep a client mapped to the same server, although it does not guarantee perfect load distribution.

## **Health checks**

A load balancer needs to know whether servers are healthy.

For example:

```
GET /health
```

A healthy server might return:

```
{
  "status": "healthy"
}
```

If Server B stops responding, the load balancer can stop sending new requests to it.

Health checks help prevent traffic from being sent to unavailable instances.

They do not guarantee that every application operation is healthy. A service might respond to `/health` while its database connection is failing, so production systems often distinguish liveness and readiness checks.

## **Stateless vs stateful application servers**

This is important when horizontally scaling applications.

**Stateful server**

The server stores client-specific session information locally.

Example:

- User logs in on Server A.
- Server A stores the session in its memory.
- The next request reaches Server B.
- Server B does not know the session.

This creates a problem.

**Stateless application server**

The server does not rely on locally stored client session state between requests.

Authentication context is supplied or retrieved through an appropriate shared mechanism.

Common approaches:

- Signed access tokens.
- Shared session storage such as Redis.
- Centralized identity services.

Important: Stateless application servers still use databases and other shared storage. Statelessness refers to how requests are handled, not the absence of stored data.

## **Sticky sessions**

Sticky sessions, also called session affinity, try to route a particular client to the same server.

Example:

```
User A → Server A
User B → Server B
User A → Server A
```

This helps applications that keep session data locally.

However:

- Traffic distribution might become uneven.
- A server failure can disrupt user sessions.
- Scaling and failover become more complicated.

Shared session storage or stateless authentication often provides greater flexibility.

## **Reverse proxy**

A reverse proxy sits in front of backend servers and forwards incoming requests.

It can provide:

- Request routing.
- TLS termination.
- Caching.
- Compression.
- Security controls.
- Load balancing.

Example:

```
Browser
   |
   v
Reverse Proxy
   |
   +----> Application Server A
   |
   +----> Application Server B
```

A reverse proxy acts on behalf of backend servers.

Examples include NGINX and HAProxy.

## **CDN (Content Delivery Network)**

A CDN is a geographically distributed network of servers that delivers content closer to users.

Suppose your application stores:

- Images.
- CSS files.
- JavaScript bundles.
- Videos.
- Fonts.

A user in Hyderabad requests an image.

Instead of always fetching it from your origin server, a nearby CDN edge location might serve a cached copy.

Advantages:

- Lower latency for cached content.
- Reduced load on the origin server.
- Better content delivery during traffic spikes.
- Improved global performance.

A CDN does not automatically make every API request faster. Dynamic requests and uncached content still need appropriate backend processing.

## **Caching at different levels**

Caching stores frequently used data so the system does not repeatedly perform expensive operations.

| Cache type        | What it stores                                           |
| ----------------- | -------------------------------------------------------- |
| Browser cache     | Images, CSS, JavaScript and other HTTP responses         |
| CDN cache         | Content at distributed edge locations                    |
| Application cache | Frequently accessed application data                     |
| Database cache    | Query results or database pages, depending on the system |

Example:

An employee dashboard displays the same department list to thousands of users.

Instead of querying the database on every request, the backend can cache the list for a short period.

However, cached data can become stale. The system needs an invalidation or expiration strategy.

We'll cover caching strategies in detail in the next lesson.

## **Database scaling**

Application servers are not the only bottleneck. Databases also need scaling.

Two important approaches:

**Read replicas**

A primary database handles writes. One or more replicas handle read requests.

```
             Application
                  |
          Database Router
             /        \
            v          v
       Primary       Replica
       (Writes)       (Reads)
```

Advantages:

- Distributes read traffic.
- Reduces load on the primary database.
- Improves read capacity.

Trade-off: Asynchronous replication introduces replication lag. A replica might briefly return older data.

**Sharding**

Sharding divides data across multiple database nodes.

Example:

```
Shard A: Employee IDs 1–100000
Shard B: Employee IDs 100001–200000
Shard C: Employee IDs 200001–300000
```

Each shard stores only part of the total dataset.

Advantages:

- Distributes storage.
- Distributes query workload.
- Supports growth beyond one database server's capacity.

Challenges:

- Choosing a shard key.
- Handling queries across multiple shards.
- Rebalancing data.
- Maintaining consistency.
- Managing transactions involving multiple shards.

## **Bottlenecks**

A bottleneck is the component that limits the overall performance of a system.

Example:

- Application servers can handle 10,000 requests per second.
- Database can handle 1,000 queries per second.
- Incoming workload requires 5,000 database queries per second.

The database becomes the bottleneck.

Adding more application servers will not solve this problem. It might increase pressure on the database.

You first need to identify where the system spends its time and resources.

Common bottlenecks include:

- CPU saturation.
- Memory exhaustion.
- Slow database queries.
- Network latency.
- Disk I/O.
- Lock contention.
- External API delays.

## **Interview questions**

**What is the difference between vertical and horizontal scaling?**

Vertical scaling increases the resources of one machine. Horizontal scaling adds more machines to distribute workload.

**Why do we need a load balancer?**

It distributes incoming requests, helps prevent overloaded servers and supports availability when combined with health checks and redundancy.

**What is the difference between a reverse proxy and a forward proxy?**

A forward proxy acts on behalf of clients. A reverse proxy acts on behalf of backend servers.

**Why are stateless servers useful for horizontal scaling?**

Any healthy server can process a request without relying on session state stored only on another server.

**What is a CDN?**

A geographically distributed network that caches and delivers content closer to users.

**What is database sharding?**

Dividing a dataset across multiple database nodes to distribute storage and workload.

**What is the difference between replication and sharding?**

Replication copies data across nodes. Sharding partitions data across nodes.

**Why doesn't adding more application servers always improve performance?**

Another component, such as the database or an external service, might be the bottleneck.

## **Key concepts to retain**

- Vertical scaling means scaling up.
- Horizontal scaling means scaling out.
- Load balancers distribute traffic.
- Health checks identify unavailable instances.
- Stateless servers simplify horizontal scaling.
- Reverse proxies route and manage incoming requests.
- CDNs deliver cached content closer to users.
- Read replicas distribute database reads.
- Sharding partitions data.
- Always identify the bottleneck before scaling.

## **Caching Strategies in Depth**

Caching stores frequently accessed data in a faster location. Your application retrieves cached data instead of repeatedly accessing a slower source, such as a database or remote API.

### **Why caching matters**

Suppose your Employee Management System has 10,000 employees.

Every time a user opens the employee list, your application queries the database.

Without caching:

```
Browser → API Server → Database
```

With caching:

```
Browser → API Server → Cache
                       ↓
                 Database (if needed)
```

The cache reduces database load and response time.

### **Cache types by location**

| Cache             | Where it lives                     | Example                                 |
| ----------------- | ---------------------------------- | --------------------------------------- |
| Browser cache     | User's browser                     | CSS, JavaScript, images                 |
| CDN cache         | Geographically distributed servers | Product images, static files            |
| Application cache | Application server memory          | Frequently used configuration           |
| Distributed cache | Shared cache service               | Redis                                   |
| Database cache    | Database memory                    | Frequently accessed pages or query data |

### **Cache-aside pattern**

This is one of the most common caching strategies.

The application checks the cache first. If the data is missing, it fetches the data from the database and stores it in the cache.

**Cache-aside flow**

1. Application requests employee 101.
2. Application checks the cache.
3. Cache miss. The employee is not present.
4. Application fetches employee 101 from the database.
5. Application stores the result in the cache.
6. Application returns the employee data.

On the next request, the cache returns the data directly.

Example:

```
async function getEmployee(id) {
  const cachedEmployee = await redis.get(`employee:${id}`);

  if (cachedEmployee) {
    return JSON.parse(cachedEmployee);
  }

  const employee = await database.getEmployee(id);

  if (employee) {
    await redis.set(
      `employee:${id}`,
      JSON.stringify(employee),
      "EX",
      300
    );
  }

  return employee;
}
```

Explanation:

- `employee:${id}` creates a unique cache key.
- `redis.get()` checks whether the employee exists in Redis.
- If found, the cached JSON is returned.
- If missing, the application queries the database.
- `EX 300` sets the cache expiration to 300 seconds, or five minutes.

This is called a cache miss followed by cache population.

### **Write-through caching**

In write-through caching, the application updates the cache and database as part of the same write operation.

```
Application
     |
     v
   Cache
     |
     v
  Database
```

Example:

A user changes an employee's department.

1. Application receives the update.
2. Cache is updated.
3. Database is updated.
4. Application confirms success after both writes succeed.

Advantages:

- Cache stays relatively fresh.
- Subsequent reads find updated data.

Disadvantages:

- Writes take longer.
- Cache and database failures require careful handling.

### **Write-back or write-behind caching**

In this strategy, the application writes to the cache first. The cache updates the database later.

```
Application
     |
     v
   Cache
     |
     v
Database (updated asynchronously)
```

Example:

An application receives thousands of activity updates. It stores them in a cache or write buffer and sends database updates in batches.

Advantages:

- Faster write operations.
- Reduces database write pressure.

Disadvantages:

- A cache failure before database synchronization risks losing updates.
- Data in the database can temporarily be stale.
- Requires reliable background processing.

### **Read-through caching**

The application requests data from the cache. If the data is missing, the cache itself loads it from the database.

```
Application → Cache → Database
```

The key difference:

- Cache-aside: application manages database fetching and cache population.
- Read-through: cache manages loading missing data.

### **Comparing the four strategies**

| Strategy      | Read behavior                           | Write behavior                                 |
| ------------- | --------------------------------------- | ---------------------------------------------- |
| Cache-aside   | Application checks cache, then database | Application updates database and handles cache |
| Read-through  | Cache loads missing data                | Depends on write strategy                      |
| Write-through | Reads from cache                        | Cache and database updated together            |
| Write-back    | Reads from cache                        | Cache updated first, database later            |

### **TTL and cache expiration**

TTL means Time To Live.

It determines how long an item remains valid in the cache.

Example:

```
employee:101
Value: {"name":"Rahul","department":"IT"}
TTL: 300 seconds
```

After five minutes, the cached entry expires.

The next request fetches fresh data from the database.

Use different TTL values based on how frequently data changes.

| Data                           | Example TTL           |
| ------------------------------ | --------------------- |
| Employee profile               | 5 minutes             |
| Product catalogue              | 15 minutes            |
| Application configuration      | 1 hour                |
| Frequently changing stock data | Short TTL or no cache |

These are illustrative values. Your application should choose TTLs based on its freshness requirements.

### **Cache eviction policies**

What happens when a cache reaches its memory limit?

It needs to remove entries.

| Policy | Meaning                                                                  |
| ------ | ------------------------------------------------------------------------ |
| LRU    | Least Recently Used. Removes the item not accessed for the longest time. |
| LFU    | Least Frequently Used. Removes the item accessed least often.            |
| FIFO   | First In, First Out. Removes the oldest inserted item.                   |
| Random | Removes a randomly selected item.                                        |

Example:

Suppose the cache holds three employees:

```
101 → accessed recently
102 → accessed 10 minutes ago
103 → accessed 1 hour ago
```

Under LRU, employee 103 is removed first.

Under LFU, the employee with the fewest accesses is removed, regardless of when it was last accessed.

### **Cache invalidation**

Cache invalidation means removing or updating cached data when the original data changes.

Suppose the cache contains:

```
employee:101
Department: IT
```

The database is updated:

```
employee:101
Department: HR
```

If the cache still contains IT, users receive outdated data.

A common solution is to delete the cache entry after a successful database update.

```
async function updateEmployee(id, employeeData) {
  await database.updateEmployee(id, employeeData);

  await redis.del(`employee:${id}`);
}
```

The next read fetches the updated record and repopulates the cache.

This approach is called cache invalidation through deletion.

### **Three common caching problems**

**Cache stampede**

A popular cache entry expires. Many requests arrive simultaneously. All of them query the database.

Solution:

- Use a distributed lock.
- Refresh the cache before expiration.
- Add random variation to TTL values.

**Cache penetration**

Requests repeatedly ask for data that does not exist.

Example: thousands of requests for employee ID 999999.

Solution:

- Cache negative results for a short period.
- Validate input.
- Use a Bloom filter for large datasets where appropriate.

**Cache avalanche**

Many cache entries expire simultaneously. A large number of requests hit the database together.

Solution:

- Add random variation to TTL.
- Expire entries gradually.
- Use preloading and controlled refreshes.

## **Redis fundamentals**

Redis is an in-memory data store often used as a distributed cache.

Common Redis commands:

```
SET employee:101 "Rahul"
GET employee:101
DEL employee:101
EXPIRE employee:101 300
TTL employee:101
```

| Command | Purpose                  |
| ------- | ------------------------ |
| SET     | Store a value            |
| GET     | Retrieve a value         |
| DEL     | Delete a key             |
| EXPIRE  | Set expiration           |
| TTL     | Check remaining lifetime |

Redis supports more than simple strings. It also supports lists, sets, hashes, sorted sets and other data structures.

### **Local cache vs distributed cache**

| Local cache                                | Distributed cache              |
| ------------------------------------------ | ------------------------------ |
| Stored inside one application server       | Shared across multiple servers |
| Fast local access                          | Requires network access        |
| Each server has separate data              | Servers access shared data     |
| Cache consistency is harder across servers | Easier to share cached values  |

For example, if three application servers each maintain their own local cache, an update on server A does not automatically update the caches on B and C.

A shared Redis cache helps solve this problem.

## **Browser caching**

Your browser also caches resources.

Suppose you visit a website. The browser downloads:

- `app.js`
- `styles.css`
- `logo.png`

On a later visit, the browser might reuse these files instead of downloading them again.

The server controls this behavior using HTTP caching headers.

### **Cache-Control**

Example:

```
Cache-Control: public, max-age=3600
```

Meaning:

- `public`: Shared caches such as CDNs are allowed to store the response.
- `max-age=3600`: The response is fresh for one hour.

Important directives:

| Directive      | Meaning                                                             |
| -------------- | ------------------------------------------------------------------- |
| `max-age=3600` | Fresh for 3600 seconds                                              |
| `no-cache`     | Store is allowed, but revalidate before reuse                       |
| `no-store`     | Do not store the response                                           |
| `private`      | Only private caches, such as the browser, may store it              |
| `public`       | Shared caches are allowed to store it                               |
| `immutable`    | Treat the fresh resource as unchanged during its freshness lifetime |

Important interview distinction:

`no-cache` does not mean "do not cache".

`no-store` means "do not store".

### **ETag and conditional requests**

An ETag is a validator for a particular version of a resource.

Example response:

```
HTTP/1.1 200 OK
ETag: "employee-v1"
Cache-Control: no-cache
```

When the browser revalidates, it sends:

```
If-None-Match: "employee-v1"
```

If the resource has not changed, the server responds:

```
HTTP/1.1 304 Not Modified
```

The browser reuses its cached copy.

If the resource changed, the server returns the updated resource with a new ETag.

### **Last-Modified**

The server can also send:

```
Last-Modified: Tue, 01 Dec 2026 10:00:00 GMT
```

The browser later sends:

```
If-Modified-Since: Tue, 01 Dec 2026 10:00:00 GMT
```

The server checks whether the resource changed after that time.

ETag is generally more precise than Last-Modified because timestamps have limited resolution and can be affected by clock differences.

### **Service workers**

A service worker is a JavaScript script that runs separately from the page and can intercept network requests.

It supports:

- Offline experiences.
- Custom caching strategies.
- Background synchronization.
- Progressive Web Apps.

For example, a service worker might return cached application files when the user has no internet connection.

## **CDN caching**

A Content Delivery Network stores copies of content at servers closer to users.

Suppose your application runs in India, but a user visits from the United States.

Without a CDN:

```
US User → India Server
```

With a CDN:

```
US User → Nearby CDN Edge Server
                 |
                 | Cache miss
                 v
             Origin Server
```

The CDN returns cached content when available. On a cache miss, it retrieves content from the origin server and may cache it for later requests.

CDNs work well for:

- Images.
- CSS and JavaScript files.
- Videos.
- Public static assets.

Personalized user data requires careful cache configuration. You do not want one user's private response served to another user.

## **Interview questions with answers**

**Q1. What is caching?**

Caching stores frequently accessed data in a faster storage layer to reduce response time and backend load.

**Q2. Explain cache-aside.**

The application checks the cache first. On a miss, it fetches data from the database, stores it in the cache and returns it.

**Q3. What is the difference between write-through and write-back?**

Write-through updates the cache and database as part of the write operation. Write-back updates the cache first and persists the data to the database later.

**Q4. What is TTL?**

TTL is the duration for which a cache entry remains valid before expiration.

**Q5. What is cache invalidation?**

It is the process of removing or updating cached data when the original data changes.

**Q6. Explain cache stampede.**

It happens when an expired cache entry triggers many simultaneous database requests.

**Q7. What is the difference between LRU and LFU?**

LRU removes the least recently accessed item. LFU removes the least frequently accessed item.

**Q8. What is the difference between&#x20;**`no-cache`**&#x20;and&#x20;**`no-store`**?**

`no-cache` allows storage but requires revalidation before reuse. `no-store` prevents storage.

**Q9. What is an ETag?**

An ETag identifies a particular version of a resource. Browsers use it to check whether their cached copy is still current.

**Q10. Why use Redis instead of local application memory?**

Redis provides a shared cache that multiple application servers can access. Local memory is isolated to each server.

**Q11. Can caching create problems?**

Yes. Stale data, cache stampedes, cache penetration, cache avalanches and memory pressure are common problems.

**Q12. Where would you use caching in an Employee Management System?**

- Cache employee profiles that users frequently view.
- Cache department lists and role definitions.
- Cache public configuration.
- Avoid caching sensitive or frequently changing data unless the invalidation strategy is reliable.

## **Distributed Systems Fundamentals**

A distributed system consists of multiple computers or services that communicate over a network to complete a task.

Instead of running everything on one machine, an application distributes its responsibilities across multiple machines.

### **What is a distributed system?**

Consider an online shopping application.

It has separate services for:

- User authentication
- Product catalogue
- Shopping cart
- Orders
- Payments
- Notifications

These services communicate with each other.

For example, when a customer places an order:

1. Order service creates an order.
2. Inventory service checks product availability.
3. Payment service processes payment.
4. Notification service sends confirmation.

Each service might run on a different server.

### **Why use distributed systems?**

| Benefit         | Explanation                                          |
| --------------- | ---------------------------------------------------- |
| Scalability     | Scale individual services independently              |
| Availability    | Other services might continue working when one fails |
| Fault isolation | A failure in one service need not crash everything   |
| Performance     | Distribute workloads across multiple machines        |
| Flexibility     | Services can use different technologies              |

However, distributed systems introduce complexity.

- Network failures
- Communication delays
- Data inconsistency
- Partial failures
- Duplicate messages
- Difficult debugging

A service might be running correctly while another service cannot reach it.

This is called a partial failure.

## **Synchronous vs asynchronous communication**

These are two important communication models.

### **Synchronous communication**

The caller sends a request and waits for the response.

Example:

Your frontend requests employee details.

```
async function getEmployee(id) {
  const response = await fetch(`/api/employees/${id}`);
  return response.json();
}
```

The frontend waits for the API response before continuing with the dependent operation.

Flow:

```
Frontend
   |
   | Request
   v
Employee Service
   |
   | Response
   v
Frontend continues
```

Advantages:

- Simple request-response model.
- Immediate result.
- Easy to understand and implement.

Disadvantages:

- Caller waits.
- Slow services increase response time.
- Service unavailability affects the caller.

### **Asynchronous communication**

The sender does not wait for the receiver to finish processing the task.

Instead, it sends a message or event. The receiver processes it later.

Example:

A customer places an order. The application sends a notification event. The notification service processes it independently.

```
Order Service
      |
      | Publish event
      v
  Message Queue
      |
      v
Notification Service
      |
      v
  Send Email
```

The order service does not need to wait for the email to be sent.

Advantages:

- Services work independently.
- Better handling of temporary failures.
- Suitable for background processing.
- Helps absorb traffic spikes.

Disadvantages:

- More complex debugging.
- Processing happens later.
- Messages might be delivered more than once.
- Eventual consistency becomes important.

### **Comparison**

| Synchronous               | Asynchronous                          |
| ------------------------- | ------------------------------------- |
| Caller waits for response | Caller does not wait for processing   |
| Usually request-response  | Usually message or event based        |
| Tightly connected in time | Loosely connected in time             |
| Immediate result          | Result might arrive later             |
| Example: REST API call    | Example: queue-based email processing |

Important: `async` and `await` in JavaScript do not automatically make communication between separate services asynchronous in the distributed-systems sense. They control how JavaScript handles promises. The underlying HTTP request still waits for a response.

## **Message queues**

A message queue allows services to communicate without requiring both services to process a task at the same time.

Popular technologies include:

- Apache Kafka
- RabbitMQ
- Amazon SQS

### **Important components**

| Component | Responsibility                  |
| --------- | ------------------------------- |
| Producer  | Sends messages                  |
| Queue     | Stores messages                 |
| Consumer  | Receives and processes messages |
| Broker    | Manages message delivery        |

Example:

An order service produces a message:

```
{
  "event": "ORDER_CREATED",
  "orderId": 501,
  "customerId": 101
}
```

The message enters a queue.

The notification service consumes it and sends an email.

The inventory service might also consume an order event to update stock.

### **Why use a message queue?**

Suppose 10,000 customers place orders within a short period.

Without a queue, the order service might need to wait for every downstream operation.

With a queue:

- Orders are accepted.
- Messages are stored.
- Consumers process them at their own pace.
- Temporary traffic spikes are absorbed.

The queue acts as a buffer.

### **Queue vs direct API call**

| Direct API call                           | Message queue                  |
| ----------------------------------------- | ------------------------------ |
| Caller communicates directly with service | Caller sends message to broker |
| Caller usually waits for response         | Producer usually continues     |
| Receiver must be reachable                | Receiver can process later     |
| Good for immediate results                | Good for background tasks      |

Use direct calls when you need an immediate answer, such as checking whether an employee exists.

Use queues for tasks such as sending emails, generating reports and processing background jobs.

## **Event-driven architecture**

Event-driven architecture is a design where services communicate by producing and consuming events.

An event represents something that has already happened.

Examples:

- `USER_REGISTERED`
- `ORDER_CREATED`
- `PAYMENT_COMPLETED`
- `EMPLOYEE_UPDATED`
- `PASSWORD_CHANGED`

Consider an employee management application.

When an employee is created:

```
Employee Service
       |
       | EMPLOYEE_CREATED
       v
   Event Broker
       |
       +------------------+
       |                  |
       v                  v
Audit Service       Notification Service
       |                  |
Record activity     Send welcome email
```

The employee service does not need to know the internal implementation of the other services.

This reduces direct dependencies.

### **Command vs event**

| Command                   | Event                        |
| ------------------------- | ---------------------------- |
| Requests an action        | Announces something happened |
| Usually imperative        | Describes a completed fact   |
| Example: `CreateEmployee` | Example: `EmployeeCreated`   |

A command can fail because the requested operation might not succeed.

An event generally represents an occurrence that has already happened.

## **Retries and exponential backoff**

Distributed systems experience temporary failures.

Examples:

- Network timeout.
- Service temporarily unavailable.
- Database connection interruption.
- Rate limit exceeded.

A retry attempts the operation again.

Example:

```
async function fetchWithRetry(url) {
  for (let attempt = 1; attempt <= 3; attempt++) {
    try {
      const response = await fetch(url);

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}`);
      }

      return await response.json();
    } catch (error) {
      if (attempt === 3) {
        throw error;
      }
    }
  }
}
```

This example retries immediately. Production systems should use delays and retry only appropriate failures.

### **Exponential backoff**

Instead of retrying immediately, increase the waiting time after each failure.

Example:

| Attempt      | Waiting time |
| ------------ | ------------ |
| First retry  | 1 second     |
| Second retry | 2 seconds    |
| Third retry  | 4 seconds    |
| Fourth retry | 8 seconds    |

Formula:

Delay = InitialDelay * 2^{attempt-1} 

In practice, add jitter, which means a random variation in the delay.

Why?

Suppose 1,000 clients experience a failure simultaneously.

If all retry after exactly two seconds, they create another traffic spike.

Randomized delays spread the retries over time.

Important: Set a maximum retry count and an overall timeout. Retrying forever can overload an unhealthy service.

### **When should you retry?**

Good candidates:

- Temporary network failures.
- Temporary service unavailability.
- Certain rate-limit responses, respecting `Retry-After`.

Be careful with:

- Invalid requests.
- Authentication failures.
- Permanent business-rule failures.
- Payment operations without idempotency protection.

## **Idempotency**

Idempotency means performing the same operation multiple times has the same final effect as performing it once.

Example:

Setting an employee's department to HR:

```
PUT /employees/101/department
```

```
{
  "department": "HR"
}
```

Repeating this operation leaves the employee in HR.

It is idempotent.

Now consider a payment request.

If the client retries because it did not receive the first response, the payment service might charge the customer twice.

That is dangerous.

### **Idempotency keys**

The client sends a unique key with the payment request.

```
POST /payments
Idempotency-Key: payment-abc-123
```

The payment service stores the key and its result.

If the same request arrives again with the same key, the service returns the previous result instead of charging again.

Flow:

```
Client sends payment request
          |
          v
Check idempotency key
          |
      +---+---+
      |       |
    Exists  New key
      |       |
 Return      Process
 previous    payment
 result        |
               v
          Save result
```

Important:

- The key must be unique for each logical operation.
- Store the result associated with the key.
- Define how long keys remain valid.
- Ensure concurrent duplicate requests do not both process the payment.

### **Interview question**

Why is idempotency important in distributed systems?

Answer:

Network failures can cause clients or message brokers to retry operations. Idempotency prevents duplicate effects, such as charging a customer twice or creating duplicate orders.

## **Message delivery guarantees**

Message systems provide different delivery guarantees.

### **At-most-once delivery**

A message is delivered zero or one time.

It is never deliberately redelivered.

Problem: A message might be lost.

Example: A consumer receives a message but fails before processing it. If the broker has already considered it delivered, the task is lost.

### **At-least-once delivery**

A message is delivered one or more times.

The broker retries until it receives acknowledgment, depending on the system's configuration.

Problem: Duplicate processing is possible.

This is common in real-world systems. Consumers should be idempotent.

### **Exactly-once processing**

The goal is to ensure each logical operation has one effect.

This is difficult across multiple independent services and databases.

Some systems offer exactly-once processing guarantees within specific boundaries. Those guarantees do not automatically make an entire multi-service business workflow exactly once.

### **Comparison**

| Guarantee     | Message loss                                          | Duplicates                              |
| ------------- | ----------------------------------------------------- | --------------------------------------- |
| At-most-once  | Possible                                              | No redelivery duplicates                |
| At-least-once | Avoided through retries, subject to system guarantees | Possible                                |
| Exactly-once  | Prevented within defined scope                        | One logical effect within defined scope |

Interview tip: Do not claim that exactly-once delivery is universally guaranteed across distributed systems. Explain the boundaries and how idempotency helps.

## **Message ordering**

Suppose an employee's salary changes twice:

```
Event 1: Salary changed to ₹50,000
Event 2: Salary changed to ₹60,000
```

If Event 2 is processed first and Event 1 later, the database might incorrectly end up with ₹50,000.

This is an ordering problem.

Solutions include:

- Partition messages by employee ID.
- Process messages sequentially within a partition.
- Include version numbers or timestamps.
- Reject outdated updates.

Example:

```
{
  "employeeId": 101,
  "salary": 60000,
  "version": 2
}
```

If version 1 arrives after version 2, the consumer rejects the outdated update.

Important: Ordering guarantees depend on the message broker and its configuration. Global ordering across multiple partitions is not automatic.

## **Consistency in distributed systems**

Suppose your application has two database replicas.

The primary database receives an update:

```
Employee 101
Department: HR
```

The replica has not received the update yet:

```
Employee 101
Department: IT
```

A user reads from the replica and sees old information.

This is called replication lag.

### **Strong consistency**

After a successful write, subsequent reads return the latest committed value, according to the system's consistency guarantee.

Example:

A customer updates their account balance. A subsequent read should not return an older balance.

### **Eventual consistency**

Replicas might temporarily return different values, but they converge if no new updates occur and replication succeeds.

Example:

A social media profile picture changes. Some users might briefly see the previous picture.

### **Comparison**

| Strong consistency                                          | Eventual consistency                                             |
| ----------------------------------------------------------- | ---------------------------------------------------------------- |
| Latest committed data is visible according to the guarantee | Temporary stale reads are possible                               |
| Often requires more coordination                            | Often supports more availability and lower coordination overhead |
| Useful for critical data                                    | Useful for data where brief staleness is acceptable              |

Neither approach is universally better. The choice depends on the business requirement.

## **CAP theorem**

CAP is a fundamental distributed systems concept.

It describes three properties:

- Consistency: Every read receives the latest value or an error, under the formal CAP definition.
- Availability: Every request to a non-failing node receives a response.
- Partition tolerance: The system continues operating despite network communication failures between groups of nodes.

The key idea:

When a network partition occurs, a distributed system must choose between consistency and availability for operations affected by that partition.

**CAP theorem**

**C**

Consistency

Latest value or error

**A**

Availability

Every request gets a response

**P: Partition tolerance**

The system continues operating despite network partitions.

CAP is not a rule that a system can simply choose any two properties under all conditions. The trade-off concerns behavior during a network partition.

Example:

A banking system might reject a transaction if it cannot safely verify the latest balance.

A social media application might continue accepting some updates even if different replicas temporarily disagree.

The first prioritizes consistency for the affected operation. The second prioritizes availability.

## **Circuit breaker pattern**

Suppose your order service calls the payment service.

The payment service becomes unavailable.

Without protection, the order service continues sending requests. These requests consume resources and increase system pressure.

A circuit breaker prevents repeated calls to an unhealthy service.

It has three states:

CLOSED

**Requests are allowed**

The service is working. Failures are monitored.

Failure threshold reached

OPEN

**Requests are blocked**

Calls fail fast instead of repeatedly hitting the unhealthy service.

Wait period expires

HALF-OPEN

**Test requests are allowed**

Success closes the circuit. Failure opens it again.

Example:

- Payment service fails repeatedly.
- Circuit breaker opens.
- New payment calls are rejected quickly.
- After a waiting period, a test request is allowed.
- If successful, normal traffic resumes.

A circuit breaker protects the calling service from repeated failures.

It does not fix the failed service.

## **Interview questions with answers**

**Q1. What is a distributed system?**

A collection of independent computers or services that communicate over a network to complete tasks.

**Q2. What is the difference between synchronous and asynchronous communication?**

Synchronous communication waits for a response. Asynchronous communication allows the sender to continue while the receiver processes the message independently.

**Q3. Why use a message queue?**

It decouples services, buffers traffic spikes and supports background processing.

**Q4. What is event-driven architecture?**

An architecture where services communicate through events representing things that have happened.

**Q5. What is exponential backoff?**

A retry strategy where the waiting time increases exponentially after each failure.

**Q6. Why add jitter to retries?**

To prevent many clients from retrying simultaneously and creating another traffic spike.

**Q7. What is idempotency?**

Repeating an operation produces the same final effect as performing it once.

**Q8. Explain at-least-once delivery.**

The message system retries delivery until acknowledgment, according to its configuration. Consumers might receive duplicates.

**Q9. What is replication lag?**

The delay before a database replica receives changes made on the primary database.

**Q10. What is eventual consistency?**

Replicas might temporarily disagree but eventually converge when updates propagate successfully.

**Q11. Explain CAP theorem.**

During a network partition, a distributed system must trade off consistency and availability for affected operations.

**Q12. What does a circuit breaker do?**

It stops repeated calls to an unhealthy service and allows controlled recovery testing.

**Q13. Why are retries dangerous for payment APIs?**

A retry might process the same payment twice. Idempotency keys prevent duplicate payment effects.

## **Practical system design example**

Design the order confirmation workflow for an online shopping application.

A good architecture:

```
              Customer
                  |
                  v
             Order API
                  |
                  v
             Order Service
                  |
                  v
             Save Order
                  |
                  v
             Event Broker
              /       \
             /         \
            v           v
      Inventory      Notification
       Service         Service
            |           |
            v           v
      Update Stock   Send Email
```

Design decisions:

- Use synchronous communication to create the order and return its status.
- Publish an order-created event for background processing.
- Use a message queue to absorb traffic spikes.
- Make consumers idempotent to handle duplicate messages.
- Retry temporary failures with exponential backoff and jitter.
- Use a dead-letter queue for messages that repeatedly fail.
- Monitor queue depth and processing delays.

A dead-letter queue stores messages that the consumer failed to process after the configured retry attempts. Engineers inspect and resolve them separately.

This is a realistic distributed workflow.

## **Reliability and Fault Tolerance**

Reliability means your application performs its intended functions correctly over time.

Fault tolerance means your application continues operating, perhaps with reduced functionality, when some components fail.

Consider an Employee Management System.

Users need to:

- View employee details.
- Update employee information.
- Search employees.
- Generate reports.

Suppose the reporting service fails. Users should still be able to view and update employees.

A reliable system isolates failures instead of allowing one failure to bring down everything.

## **Reliability vs availability**

These terms are related but different.

| Concept         | Meaning                                                          |
| --------------- | ---------------------------------------------------------------- |
| Reliability     | Probability that a system performs correctly over a period       |
| Availability    | Percentage of time a system is operational and accessible        |
| Fault tolerance | Ability to continue operating despite failures                   |
| Resilience      | Ability to recover and return to normal operation after failures |

Example:

A service might be available 99.9% of the time but still produce incorrect results during some requests.

High availability does not automatically mean high reliability.

## **Timeouts**

A timeout defines how long an application waits for an operation before treating it as failed.

Suppose your frontend calls an employee API.

```
Frontend → Employee API
              |
              | No response
              |
          Timeout
              |
              v
       Show error message
```

Without a timeout, requests might remain pending for too long.

Example using JavaScript:

```
async function getEmployee(id) {
  const controller = new AbortController();

  const timeout = setTimeout(() => {
    controller.abort();
  }, 5000);

  try {
    const response = await fetch(
      `/api/employees/${id}`,
      { signal: controller.signal }
    );

    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`);
    }

    return await response.json();
  } finally {
    clearTimeout(timeout);
  }
}
```

Explanation:

- `AbortController` creates a cancellation mechanism.
- The timer aborts the request after five seconds.
- `signal` connects the cancellation mechanism to `fetch`.
- `finally` clears the timer whether the request succeeds or fails.

A timeout does not always mean the server stopped processing. The server might have completed the operation even though the client never received the response.

This is especially important for payment and order APIs.

## **Retry strategies**

A retry attempts an operation again after failure.

But retries need rules.

Consider these situations:

| Failure                         | Retry?                                       |
| ------------------------------- | -------------------------------------------- |
| Temporary network failure       | Often yes                                    |
| Service temporarily unavailable | Often yes                                    |
| HTTP 429 rate limit             | Respect `Retry-After`                        |
| HTTP 400 invalid request        | Usually no                                   |
| HTTP 401 unauthorized           | Usually no, unless credentials are refreshed |
| Payment timeout                 | Only with idempotency protection             |

### **Exponential backoff with jitter**

Suppose an API request fails.

A retry policy might look like this:

| Retry | Base delay |
| ----- | ---------- |
| 1     | 1 second   |
| 2     | 2 seconds  |
| 3     | 4 seconds  |
| 4     | 8 seconds  |

Add a random delay to avoid synchronized retries.

Example:

```
function getRetryDelay(attempt) {
  const baseDelay = 1000;
  const maximumDelay = 10000;

  const exponentialDelay =
    Math.min(baseDelay * 2 ** attempt, maximumDelay);

  return Math.random() * exponentialDelay;
}
```

The random delay ranges from zero to the calculated maximum.

Production retry policies also need:

- Maximum retry attempts.
- An overall deadline.
- Error classification.
- Cancellation support.
- Idempotency for operations with side effects.

### **Retry storms**

A retry storm happens when many clients repeatedly retry a failing service.

Example:

1. Payment service becomes unavailable.
2. Thousands of clients retry.
3. The payment service receives even more requests.
4. Recovery becomes harder.

Solutions:

- Exponential backoff.
- Jitter.
- Retry limits.
- Circuit breakers.
- Rate limiting.

## **Circuit breakers**

You studied the three circuit breaker states in the previous lesson. Let's connect them to reliability.

CLOSED

**Normal operation**

Requests reach the service.

OPEN

**Failure protection**

Requests are rejected quickly.

HALF-OPEN

**Recovery testing**

A limited number of test requests are allowed.

Example:

Your order service calls the payment service.

If payment repeatedly fails, the circuit breaker opens. The order service stops sending requests for a configured period.

This prevents the failure from consuming all available resources in the order service.

## **Bulkhead pattern**

A bulkhead isolates resources so a failure in one part of the system does not consume resources needed by another part.

The name comes from compartments in a ship. If one compartment floods, the others remain protected.

Consider an application with three services:

- Employee API
- Reporting API
- Notification API

Suppose report generation takes 30 seconds per request.

If all services share the same thread pool, report requests might consume every available thread.

Employee requests then become slow or fail.

With bulkheads:

**Shared resources without bulkheads**

Shared thread pool

Reports consume all available threads.

Employee and notification requests are affected.

**Isolated resources with bulkheads**

**Employee**

Pool A

**Reports**

Pool B

**Notify**

Pool C

A problem in the reporting pool does not exhaust the employee pool.

Bulkheads can isolate:

- Thread pools.
- Database connection pools.
- Service instances.
- Request concurrency.
- Queues.

Interview distinction:

- Circuit breaker stops calls to an unhealthy dependency.
- Bulkhead isolates resources between workloads.
- Timeout limits how long an operation waits.

These patterns often work together.

## **Graceful degradation**

Graceful degradation means the application continues providing its most important functions when some optional features fail.

Example:

An online shopping application has:

- Product browsing.
- Product recommendations.
- Reviews.
- Checkout.

Suppose the recommendation service fails.

Bad design:

The entire product page fails.

Better design:

The product page loads without recommendations.

Other examples:

| Failure                      | Graceful behavior                       |
| ---------------------------- | --------------------------------------- |
| Recommendation service fails | Hide recommendations                    |
| Profile image service fails  | Show default avatar                     |
| Analytics service fails      | Continue normal application use         |
| Notification service fails   | Queue notifications for later           |
| Reporting service fails      | Keep core employee operations available |

The goal is to protect essential functionality.

## **Redundancy**

Redundancy means maintaining extra components or resources so the system continues working when a component fails.

Example:

Without redundancy:

```
Application → One Database
```

If the database fails, the application loses database access.

With database redundancy:

```
             Application
                  |
                  v
             Primary DB
                  |
             Replication
                  |
                  v
             Replica DB
```

If the primary fails, a replica might be promoted.

Redundancy also applies to:

- Application servers.
- Network connections.
- Power supplies.
- Storage systems.
- Availability zones.

Redundancy improves fault tolerance but adds cost and operational complexity.

## **Failover**

Failover is the process of switching to a backup component when the primary component fails.

Example:

```
          Application
               |
               v
          Primary DB
               |
          Failure detected
               |
               v
          Backup DB
```

A failover system needs:

- Failure detection.
- A healthy backup.
- A promotion or switching process.
- Connection updates.
- Data consistency safeguards.

### **Active-active vs active-passive**

**Active-active**

**Server A**

Active

**Server B**

Active

Both servers handle traffic. If one fails, the other handles more traffic.

**Active-passive**

**Server A**

Active

**Server B**

Standby

One server handles traffic. The backup takes over when the primary fails.

| Active-active                                  | Active-passive                     |
| ---------------------------------------------- | ---------------------------------- |
| Both components handle traffic                 | One handles traffic                |
| Better resource utilization                    | Backup resources might remain idle |
| More complex coordination                      | Often simpler to operate           |
| Both must handle increased load during failure | Backup must be ready to take over  |

## **Health checks**

A health check helps determine whether a service is operating properly.

Two common types:

### **Liveness check**

Answers:

"Is this application process alive?"

If it fails repeatedly, an orchestrator might restart the process.

### **Readiness check**

Answers:

"Is this application ready to receive traffic?"

A service might be alive but not ready because it is still connecting to the database or loading configuration.

| Liveness                                   | Readiness                             |
| ------------------------------------------ | ------------------------------------- |
| Checks whether the process is alive        | Checks whether it can handle requests |
| Failure might trigger restart              | Failure removes it from traffic       |
| Does not necessarily test every dependency | Often checks required dependencies    |

For example, a newly started application might pass its liveness check but fail readiness until the database connection is established.

## **SLI, SLO and SLA**

These three terms appear frequently in software engineering and site reliability engineering.

### **SLI: Service Level Indicator**

An SLI is a measurement of service performance.

Examples:

- Request success rate.
- API response latency.
- Availability.
- Error rate.

Suppose your API receives 100,000 requests. Of those, 99,500 succeed.

Success Rate = (99,500/100,000) * 100

 =99.5%

The success rate is an SLI.

### **SLO: Service Level Objective**

An SLO is the target you set for an SLI.

Example:

"The employee API should achieve 99.9% availability over a rolling 30-day period."

This is an internal or agreed operational target.

### **SLA: Service Level Agreement**

An SLA is a formal agreement with customers about service expectations and consequences if those expectations are not met.

Example:

A cloud provider promises 99.9% monthly availability. The contract specifies service credits if the commitment is not met.

### **Comparison**

| Term | Meaning            | Example                                 |
| ---- | ------------------ | --------------------------------------- |
| SLI  | Actual measurement | 99.95% availability                     |
| SLO  | Target             | 99.9% availability                      |
| SLA  | Customer agreement | 99.9% availability with service credits |

Remember:

- SLI = What you measure.
- SLO = What you target.
- SLA = What you promise contractually.

## **Availability calculations**

Availability is often calculated as:

Availability = (Uptime/(Total Time)) * 100

Another form:

Availability = MTBF/(MTBF+MTTR)

Where:

- MTBF = Mean Time Between Failures.
- MTTR = Mean Time To Repair or Recover.

Example:

A service runs for an average of 999 hours before a failure and takes one hour to recover.

Availability = (999/(999+1)) * 100

 =99.9%

### **Downtime at different availability levels**

For a 30-day month:

| Availability | Approximate downtime  |
| ------------ | --------------------- |
| 99%          | 7 hours 12 minutes    |
| 99.9%        | 43 minutes 12 seconds |
| 99.99%       | 4 minutes 19 seconds  |
| 99.999%      | 26 seconds            |

Small percentage differences represent large differences in allowed downtime.

## **Interview questions with answers**

**Q1. What is fault tolerance?**

The ability of a system to continue operating when some components fail.

**Q2. What is the difference between reliability and availability?**

Reliability measures how consistently a system works correctly over time. Availability measures how often it is operational and accessible.

**Q3. Why are timeouts important?**

They prevent requests from waiting indefinitely and help release resources when dependencies are slow or unresponsive.

**Q4. What is exponential backoff?**

A retry strategy where the delay between attempts increases exponentially, usually with jitter.

**Q5. What is a circuit breaker?**

A pattern that stops repeated calls to an unhealthy dependency and allows controlled recovery testing.

**Q6. What is a bulkhead?**

A pattern that isolates resources so one failing workload does not exhaust resources needed by other workloads.

**Q7. What is graceful degradation?**

Keeping essential features available when optional features fail.

**Q8. What is redundancy?**

Maintaining additional components or resources to reduce the impact of failures.

**Q9. Explain failover.**

Switching from a failed primary component to a backup component.

**Q10. What is the difference between active-active and active-passive?**

Active-active components all handle traffic. Active-passive uses one active component while another waits as a backup.

**Q11. What is the difference between liveness and readiness?**

Liveness checks whether a process is alive. Readiness checks whether it is prepared to receive traffic.

**Q12. Explain SLI, SLO and SLA.**

SLI measures performance, SLO defines a target, and SLA is a formal customer agreement with service commitments.

**Q13. What is MTTR?**

Mean Time To Repair or Recover. It measures the average time needed to restore a failed service.

## **Practical system design scenario**

Your Employee Management System has three services:

- Employee Service
- Reporting Service
- Notification Service

The Reporting Service starts consuming too many resources and becomes slow.

A reliable design should:

1. Set request timeouts for report generation.
2. Give reporting its own resource pool through bulkheads.
3. Use a circuit breaker if a required dependency becomes unhealthy.
4. Queue long-running report jobs.
5. Allow users to continue employee CRUD operations.
6. Monitor API latency, failure rate and queue depth.
7. Use health checks to keep unready instances out of traffic.

This design prevents one slow feature from affecting the entire application.

## **Rate Limiting and Traffic Management**

Rate limiting controls how many requests a client can send to a service within a specific period.

It protects applications from:

- Excessive traffic.
- Accidental request loops.
- API abuse.
- Brute-force attempts.
- Sudden traffic spikes.
- Resource exhaustion.

### **Why rate limiting matters**

Suppose your Employee Management API receives requests from 1,000 users.

One user accidentally creates a frontend loop that sends 10,000 requests per minute.

Without protection, this user might consume server resources and affect everyone else.

A rate limiter controls the request volume.

Example:

```
Maximum: 100 requests per minute

User A:
  80 requests → Allowed

User B:
  150 requests → First 100 allowed
                 Remaining 50 rejected
```

The limit might apply per user, API key, IP address, tenant or endpoint.

## **Rate limiting vs throttling**

These terms are related but different.

| Rate limiting                    | Throttling                                         |
| -------------------------------- | -------------------------------------------------- |
| Defines a maximum request rate   | Controls or slows traffic                          |
| Often rejects excess requests    | Might delay, queue or reject requests              |
| Example: 100 requests per minute | Example: slow processing to 10 requests per second |

In practice, some systems use these terms interchangeably.

## **Fixed window algorithm**

The fixed window algorithm divides time into fixed intervals.

Example:

Maximum 5 requests per minute.

```
10:00:00 to 10:00:59
Maximum 5 requests

10:01:00 to 10:01:59
Counter resets
```

Suppose a user sends:

| Time     | Requests |
| -------- | -------- |
| 10:00:10 | 3        |
| 10:00:40 | 2        |
| 10:01:05 | 4        |

The first five requests are allowed in the first window. The next four are allowed in the second window.

### **Problem: Boundary burst**

A user can send five requests just before the window ends and five immediately after it resets.

**Fixed-window boundary problem**

10:00:00

10:01:00

10:02:00

Five requests before the boundary and five immediately after it.

The system allows ten requests in a very short period, even though the limit is five per minute.

Advantages:

- Simple to implement.
- Low memory usage.
- Easy to understand.

Disadvantage:

\- Allows boundary bursts.

## **Sliding window log algorithm**

This algorithm stores the timestamp of each request.

When a new request arrives:

1. Remove timestamps older than the allowed time window.
2. Count the remaining requests.
3. Allow the request if the count is below the limit.
4. Otherwise reject it.

Example:

Limit: 5 requests per minute.

At 10:00:30, the system checks requests made between 09:59:30 and 10:00:30.

It counts only requests within this rolling 60-second period.

Advantages:

- Accurate rolling time window.
- Prevents fixed-window boundary bursts.

Disadvantages:

- Stores request timestamps.
- Uses more memory at high traffic volumes.

## **Sliding window counter**

This algorithm combines fixed windows with a weighted estimate from the previous window.

It reduces boundary bursts without storing every request timestamp.

Example:

- Previous window count: 80.
- Current window count: 20.
- Current window progress: 25%.

Estimated request count:

Estimated = Previous * (1-Progress) + Current

 = 80 * 0.75 + 20

 = 80

If the limit is 100, another request is allowed.

This is an estimate, not an exact count.

Advantages:

- Less memory than a sliding-window log.
- Smoother traffic control.
- More accurate than a fixed window.

## **Token bucket algorithm**

This is one of the most commonly used rate-limiting algorithms.

Imagine a bucket containing tokens.

- Tokens are added at a fixed rate.
- Each request consumes one token.
- If a token is available, the request is allowed.
- If the bucket is empty, the request is rejected or delayed.

Example:

```
Bucket capacity: 10 tokens
Refill rate: 2 tokens per second
Request cost: 1 token
```

The user can send ten requests immediately.

After that, the bucket refills at two tokens per second.

Advantages:

- Allows short bursts.
- Controls the average request rate.
- Flexible configuration.

Disadvantages:

- Requires token state management.
- Distributed implementations need coordination.

### **Token bucket example**

Initial bucket: 10 tokens.

| Event              | Tokens remaining |
| ------------------ | ---------------- |
| Initial state      | 10               |
| Request 1          | 9                |
| Request 2          | 8                |
| Request 3          | 7                |
| Five more requests | 2                |
| Two more requests  | 0                |
| One second passes  | 2                |

The bucket cannot exceed its capacity.

## **Leaky bucket algorithm**

The leaky bucket algorithm processes incoming requests at a controlled, steady rate.

Think of water entering a bucket and leaving through a small hole.

- Requests enter a queue.
- Requests are processed at a fixed rate.
- Excess requests are rejected if the queue becomes full.

Example:

```
Queue capacity: 10 requests
Processing rate: 2 requests per second
```

Even if 10 requests arrive simultaneously, the system processes them at a steady rate.

Advantages:

- Smooths sudden traffic spikes.
- Produces a predictable processing rate.

Disadvantages:

- Requests might wait in the queue.
- Full queues cause rejection.
- Adds processing latency.

### **Token bucket vs leaky bucket**

| Token bucket                            | Leaky bucket                         |
| --------------------------------------- | ------------------------------------ |
| Controls request admission using tokens | Controls processing through a queue  |
| Allows bursts up to bucket capacity     | Smooths outgoing traffic             |
| Average rate is controlled              | Processing rate is controlled        |
| Empty bucket rejects or delays requests | Full queue rejects incoming requests |

A useful interview distinction: token bucket permits bursts. A traditional leaky bucket smooths them.

## **Comparing rate-limiting algorithms**

| Algorithm              | Burst handling           | Memory use       |
| ---------------------- | ------------------------ | ---------------- |
| Fixed window           | Boundary bursts possible | Low              |
| Sliding window log     | Accurate rolling limit   | Higher           |
| Sliding window counter | Reduced boundary bursts  | Moderate to low  |
| Token bucket           | Allows controlled bursts | Low              |
| Leaky bucket           | Smooths output traffic   | Depends on queue |

## **HTTP 429 Too Many Requests**

When a client exceeds its rate limit, the server often returns:

```
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

This tells the client it has exceeded the limit and should wait 30 seconds before retrying.

An API might also return:

```
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
```

```
{
  "error": "rate_limit_exceeded",
  "message": "Too many requests. Try again later."
}
```

Some APIs expose rate-limit headers:

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1796200000
```

These header names are conventions. Their exact names and formats depend on the API.

## **Quotas**

A quota defines the total amount of usage allowed within a larger period.

Example:

| API plan   | Quota                      |
| ---------- | -------------------------- |
| Free       | 1,000 requests per day     |
| Basic      | 10,000 requests per day    |
| Enterprise | 1,000,000 requests per day |

Rate limit and quota are different.

- Rate limit: How quickly you can send requests.
- Quota: How many requests you can consume over a period.

A user might have 5,000 requests remaining for the day but still exceed a limit of 100 requests per minute.

## **Backpressure**

Backpressure is a mechanism that prevents a fast producer from overwhelming a slower consumer.

Suppose your application generates 1,000 report jobs per second, but the report workers process only 100 jobs per second.

The queue grows continuously.

Without backpressure, the system eventually runs out of memory or storage.

Possible solutions:

- Slow down producers.
- Limit queue capacity.
- Reject low-priority requests.
- Add more consumers.
- Apply admission control.
- Return a retry response.

**Without backpressure**

Producer: 1,000 jobs/sec

Queue grows continuously

Memory pressure and failures

**With backpressure**

Producer is slowed or excess jobs are rejected

Queue remains controlled

Consumer processes manageable traffic

### **Rate limiting vs backpressure**

| Rate limiting                              | Backpressure                                 |
| ------------------------------------------ | -------------------------------------------- |
| Controls how many requests a client sends  | Controls workload flowing between components |
| Protects a service from excessive requests | Protects consumers from faster producers     |
| Often uses request limits                  | Often uses queue and processing capacity     |

## **Where should rate limiting happen?**

Rate limiting can happen at different layers.

| Layer            | Example                                |
| ---------------- | -------------------------------------- |
| API Gateway      | Limit requests per API key             |
| Load balancer    | Limit incoming connections or requests |
| Application      | Limit password attempts per user       |
| Database         | Control expensive query workloads      |
| Message consumer | Limit message processing rate          |

For a distributed application, the rate limiter often needs shared state.

Example:

Your application has three servers.

Each server independently allows 100 requests per minute.

A user sends:

- 100 requests to Server A.
- 100 requests to Server B.
- 100 requests to Server C.

The user has now sent 300 requests.

A shared rate limiter, often backed by Redis, helps enforce one consistent limit across all three servers.

## **Interview questions with answers**

**Q1. What is rate limiting?**

It restricts how many requests a client can make within a defined period.

**Q2. Why is rate limiting important?**

It protects APIs from excessive traffic, abuse and resource exhaustion.

**Q3. What is the fixed window algorithm?**

It divides time into fixed intervals and allows a configured number of requests in each interval.

**Q4. What is the main problem with fixed windows?**

Boundary bursts. A client can send requests at the end of one window and immediately after the next begins.

**Q5. How does a sliding window log work?**

It stores request timestamps and counts only requests within the rolling time window.

**Q6. Explain token bucket.**

Tokens are added at a configured rate. Each request consumes a token. Requests are allowed while tokens remain.

**Q7. Explain leaky bucket.**

Requests enter a queue and are processed at a controlled rate, smoothing incoming traffic.

**Q8. What is the difference between token bucket and leaky bucket?**

Token bucket allows controlled bursts. Leaky bucket smooths processing to a steady rate.

**Q9. What is HTTP 429?**

It indicates the client has sent too many requests.

**Q10. What is a quota?**

A quota defines the total usage allowed over a longer period, such as 10,000 requests per day.

**Q11. What is backpressure?**

It slows or restricts producers when consumers cannot process incoming work quickly enough.

**Q12. Why use Redis for distributed rate limiting?**

Redis provides shared, fast state that multiple application servers can access.

## **Practical system design scenario**

Your Employee Management API has three application servers behind a load balancer.

You need to enforce these rules:

- Maximum 100 requests per user per minute.
- Maximum 5 login attempts per account within 10 minutes.
- Maximum 10,000 API requests per day for a free customer.

A suitable design:

1. Use a shared Redis-based rate limiter.
2. Use a token bucket for general API traffic.
3. Apply a stricter limit to login attempts.
4. Maintain a separate daily quota counter.
5. Return HTTP 429 when a request exceeds its limit.
6. Include `Retry-After` where appropriate.
7. Monitor rejected requests and suspicious traffic.

This separates normal traffic management from abuse prevention.

## **Logging, Monitoring, Observability and Security**

These concepts help engineers understand application behavior, identify failures, protect data and maintain production systems.

Consider your Employee Management System running in production.

A user reports:

"The employee page is not loading."

You need to determine:

- Did the frontend fail?
- Did the API return an error?
- Is the database unavailable?
- Is the request taking too long?
- Is the user unauthorized?

Logging, monitoring and observability help answer these questions.

# **Logging**

Logging records events that happen inside an application.

Example:

```
2026-12-04 10:15:30 INFO Employee API started
2026-12-04 10:16:02 INFO Employee 101 requested
2026-12-04 10:16:03 ERROR Database connection failed
```

These records help developers understand what happened.

### **Log levels**

| Level | Purpose                                          | Example                                        |
| ----- | ------------------------------------------------ | ---------------------------------------------- |
| TRACE | Extremely detailed execution information         | Function-level execution details               |
| DEBUG | Diagnostic information                           | SQL query parameters, without sensitive values |
| INFO  | Normal application events                        | User logged in                                 |
| WARN  | Unexpected condition that did not stop execution | Cache unavailable, fallback used               |
| ERROR | Operation failed                                 | Database query failed                          |
| FATAL | Application cannot continue                      | Critical startup failure                       |

Example:

```
logger.info("Employee service started");

logger.warn("Cache unavailable. Using database");

logger.error("Employee lookup failed", {
  employeeId: 101,
  error: error.message
});
```

In production, avoid logging:

- Passwords.
- Authentication tokens.
- Full credit card numbers.
- Sensitive personal information.
- Secret API keys.

### **Structured logging**

Instead of storing logs as plain text, applications often store structured JSON.

```
{
  "timestamp": "2026-12-04T10:16:03Z",
  "level": "ERROR",
  "service": "employee-service",
  "message": "Database connection failed",
  "requestId": "req-123",
  "employeeId": 101
}
```

Advantages:

- Easier searching.
- Easier filtering.
- Better aggregation.
- Easier integration with monitoring tools.

### **Correlation IDs**

Suppose one user request passes through four services.

```
Frontend
   |
   v
API Gateway
   |
   v
Employee Service
   |
   v
Database Service
```

Each service should log a shared request identifier.

Example:

```
requestId: req-123
```

This lets engineers search all logs related to the same request.

Without correlation IDs, connecting events across services becomes difficult.

# **Monitoring**

Monitoring tracks the health and performance of an application over time.

It answers questions such as:

- Is the API responding?
- How many requests are failing?
- Is CPU usage too high?
- Is database memory running out?
- Is response time increasing?

### **Important metrics**

| Metric               | Meaning                                   |
| -------------------- | ----------------------------------------- |
| CPU usage            | Processor utilization                     |
| Memory usage         | RAM consumption                           |
| Request rate         | Requests per second                       |
| Error rate           | Percentage of failed requests             |
| Latency              | Time taken to process requests            |
| Throughput           | Amount of work processed per unit of time |
| Queue depth          | Number of waiting messages                |
| Database connections | Active database connections               |

### **Latency percentiles**

Suppose an API processes 10,000 requests.

Average response time is 100 ms.

But the average alone does not tell you whether some users experience very slow responses.

Percentiles help.

| Metric | Meaning                                 |
| ------ | --------------------------------------- |
| P50    | 50% of requests finish within this time |
| P90    | 90% finish within this time             |
| P95    | 95% finish within this time             |
| P99    | 99% finish within this time             |

Example:

```
P50 = 80 ms
P90 = 150 ms
P95 = 250 ms
P99 = 900 ms
```

Most requests are fast, but the slowest 1% take up to around 900 ms.

This matters because a small percentage of slow requests can affect many users at scale.

### **Dashboards**

Dashboards display application metrics visually.

Common monitoring tools include:

- Prometheus
- Grafana
- Datadog
- New Relic

# **Alerting**

Monitoring collects information. Alerting notifies engineers when a condition needs attention.

Example rules:

```
IF API error rate > 5%
FOR 5 minutes
THEN send an alert
```

Other examples:

- CPU usage above 90%.
- Database connection pool exhausted.
- P99 latency above 2 seconds.
- Queue depth continuously increasing.
- Availability below the target.

Good alerts should identify actionable problems.

Too many unnecessary alerts create alert fatigue. Engineers start ignoring notifications.

# **Observability**

Observability helps engineers understand the internal state of a system by examining its outputs.

The three main pillars are:

**Logs**

What happened?

**Metrics**

How much or how often?

**Traces**

Where did time go?

### **Distributed tracing**

Suppose an API request travels through several services.

```
Frontend
   |
   v
API Gateway        20 ms
   |
   v
Employee Service   50 ms
   |
   v
Database           800 ms
   |
   v
Response
```

The total request takes approximately 870 ms, excluding other overhead.

Distributed tracing helps identify which service consumed the most time.

A trace represents the complete journey of a request.

A span represents one operation within that trace.

Example:

```
Trace: employee-request-123
  |
  +-- API Gateway       20 ms
  |
  +-- Employee Service  50 ms
  |
  +-- Database Query   800 ms
```

The database query is the bottleneck.

A common tracing standard is OpenTelemetry.

### **Logs vs metrics vs traces**

| Logs                 | Metrics                | Traces                          |
| -------------------- | ---------------------- | ------------------------------- |
| Individual events    | Numerical measurements | Request journey                 |
| Detailed context     | Aggregated trends      | Service-to-service timing       |
| Useful for debugging | Useful for monitoring  | Useful for locating bottlenecks |

# **Security fundamentals**

Security protects applications, users and data from unauthorized access and attacks.

Start with two fundamental concepts.

## **Authentication vs authorization**

Authentication answers:

"Who are you?"

Authorization answers:

"What are you allowed to do?"

Example:

An employee logs into the application.

Authentication verifies the employee's identity.

Authorization checks whether the employee has permission to access the admin dashboard.

| Authentication    | Authorization          |
| ----------------- | ---------------------- |
| Verifies identity | Checks permissions     |
| Happens first     | Follows authentication |
| Example: Login    | Example: Admin access  |
| Who are you?      | What can you do?       |

### **Role-based access control**

RBAC means Role-Based Access Control.

Permissions are assigned to roles.

Example:

| Role     | Permissions                               |
| -------- | ----------------------------------------- |
| Admin    | Create, read, update and delete employees |
| Manager  | View and update assigned employees        |
| Employee | View own profile                          |

The application checks the user's role before allowing an operation.

Important: Hiding a button in Vue does not secure an API.

The backend must enforce authorization on every protected operation.

## **Session-based authentication**

A session-based authentication system works like this:

1. User submits login credentials.
2. Server verifies them.
3. Server creates a session.
4. Server stores session information.
5. Browser receives a session identifier, usually in a cookie.
6. Browser sends the cookie with later requests.
7. Server checks the session.

```
Browser
   |
   | Login credentials
   v
Server
   |
   | Verify credentials
   v
Create session
   |
   | Session cookie
   v
Browser
   |
   | Cookie with future requests
   v
Server validates session
```

A secure session cookie often uses:

```
Set-Cookie: sessionId=abc123; HttpOnly; Secure; SameSite=Lax
```

Meaning:

- `HttpOnly`: JavaScript cannot read the cookie.
- `Secure`: Browser sends it over HTTPS.
- `SameSite`: Controls cross-site cookie sending behavior.

## **Token-based authentication**

Another common approach uses tokens.

A server issues a token after successful authentication.

The client sends it with future requests.

```
Authorization: Bearer eyJhbGciOi...
```

The server validates the token.

This approach is common in REST APIs and distributed systems.

## **JWT**

JWT means JSON Web Token.

It has three parts:

```
header.payload.signature
```

Example structure:

```
xxxxx.yyyyy.zzzzz
```

### **Header**

Describes the token type and signing algorithm.

```
{
  "alg": "HS256",
  "typ": "JWT"
}
```

### **Payload**

Contains claims.

```
{
  "sub": "user101",
  "role": "admin",
  "exp": 1796400000
}
```

### **Signature**

Protects the token's integrity.

It helps the server detect modifications to the header or payload.

Important:

JWT payloads are usually Base64URL encoded, not encrypted. Anyone holding the token can decode the payload.

Never put passwords, secrets or sensitive personal data in an ordinary signed JWT payload.

### **JWT authentication flow**

```
User logs in
     |
     v
Server verifies credentials
     |
     v
Server creates JWT
     |
     v
Client stores token
     |
     v
Client sends token with API request
     |
     v
Server validates signature and claims
     |
     v
Access granted or rejected
```

JWTs should have appropriate expiration times. Applications also need a strategy for logout, token revocation and refresh.

### **Session vs JWT**

| Session                                                             | JWT                                         |
| ------------------------------------------------------------------- | ------------------------------------------- |
| Server stores session state                                         | Token carries claims                        |
| Browser sends session cookie                                        | Client commonly sends bearer token          |
| Server can invalidate session centrally                             | Revocation requires additional design       |
| Session lookup often requires shared storage in distributed systems | Signature validation is often local         |
| Cookie-based CSRF protection matters                                | Bearer tokens need protection against theft |

Neither approach is automatically more secure. Implementation matters.

## **OAuth 2.0**

OAuth 2.0 is an authorization framework.

It allows an application to obtain limited access to another service on behalf of a user.

Example:

You use a third-party application and choose to access your Google Drive files.

The application should receive only the permissions you approve.

OAuth involves:

- Resource owner: Usually the user.
- Client: The application requesting access.
- Authorization server: Issues tokens.
- Resource server: Hosts the protected data.

For user authentication through an identity provider, OpenID Connect (OIDC) builds an identity layer on top of OAuth 2.0.

Important interview distinction:

OAuth 2.0 is primarily about authorization. OpenID Connect adds authentication.

# **Common web security vulnerabilities**

## **Cross-Site Scripting (XSS)**

XSS occurs when an attacker injects malicious script into a web page viewed by another user.

Example:

An application displays user comments without safely handling HTML.

An attacker submits:

```
<script>
  alert("Malicious script");
</script>
```

If the application executes this script, it has an XSS vulnerability.

Possible impact:

- Stealing accessible session information.
- Performing actions as the user.
- Modifying page content.
- Redirecting users.

### **XSS prevention**

- Escape untrusted output.
- Sanitize HTML when rich HTML is required.
- Avoid unsafe DOM manipulation.
- Use Content Security Policy (CSP).
- Keep frameworks and dependencies updated.

In Vue, normal interpolation is escaped:

```
<template>
  <p>{{ employeeComment }}</p>
</template>
```

Be careful with:

```
<div v-html="employeeComment"></div>
```

`v-html` inserts HTML directly. Do not use it with untrusted content unless you sanitize it correctly.

## **Cross-Site Request Forgery (CSRF)**

CSRF tricks an authenticated user's browser into sending an unwanted request to a website.

Example:

1. User logs into a banking application.
2. The browser has an active authentication cookie.
3. User visits a malicious website.
4. The malicious website triggers a request to the banking application.
5. The browser might automatically attach the authentication cookie.
6. The banking application processes the request if it lacks adequate CSRF protection.

### **CSRF prevention**

- Use CSRF tokens.
- Configure `SameSite` cookies appropriately.
- Validate request origins where appropriate.
- Avoid state-changing GET requests.
- Use secure cookie configuration.

### **XSS vs CSRF**

| XSS                                                     | CSRF                                                |
| ------------------------------------------------------- | --------------------------------------------------- |
| Injects malicious script into a trusted site            | Tricks the browser into sending an unwanted request |
| Attacks the application's content and execution context | Abuses the user's authenticated browser             |
| Output escaping and sanitization help                   | CSRF tokens and cookie controls help                |

Both need separate defenses.

## **SQL injection**

SQL injection occurs when untrusted input is inserted into SQL commands without safe parameterization.

Unsafe example:

```
const query =
  `SELECT * FROM employees WHERE name = '${name}'`;
```

An attacker might supply specially crafted input to alter the SQL statement.

Use parameterized queries:

```
const query =
  "SELECT * FROM employees WHERE name = ?";

database.execute(query, [name]);
```

The database treats the supplied value as data rather than executable SQL syntax.

## **Encryption**

Encryption protects data by converting readable information into ciphertext.

Two major categories:

| Type                  | How it works                          | Example                          |
| --------------------- | ------------------------------------- | -------------------------------- |
| Symmetric encryption  | Same secret key encrypts and decrypts | AES                              |
| Asymmetric encryption | Public/private key pair               | RSA, elliptic-curve cryptography |

### **Encryption in transit**

Protects data while it moves across a network.

Example: HTTPS uses TLS to protect communication between a browser and server.

### **Encryption at rest**

Protects stored data.

Examples:

- Encrypted database storage.
- Encrypted backups.
- Encrypted disks.

Encryption does not replace access control. An application still needs proper authorization.

## **Secrets management**

Secrets include:

- Database passwords.
- API keys.
- Private keys.
- Signing secrets.
- Access tokens.

Do not hardcode them in source code.

Bad:

```
const apiKey = "my-secret-key";
```

Better:

```
const apiKey = process.env.API_KEY;
```

In production, use a secure secrets manager, restrict access and rotate secrets when needed.

Never commit real secrets to GitHub. If a secret leaks, remove it from use and rotate it. Deleting the visible line alone does not invalidate a leaked key.

# **Practical production debugging scenario**

A user reports that employee details fail to load.

A good debugging process:

1. Check the dashboard for API error rate and latency.
2. Find the failing request using its correlation ID.
3. Inspect frontend and backend logs.
4. Follow the distributed trace.
5. Identify whether the failure comes from the API, database or another dependency.
6. Check authentication and authorization results.
7. Fix the root cause.
8. Add a regression test.
9. Monitor the service after deployment.

This combines observability, reliability and security.

# **Interview questions with answers**

**Q1. What is logging?**

Logging records application events that help engineers debug and understand system behavior.

**Q2. What is the difference between logging and monitoring?**

Logging records individual events. Monitoring tracks metrics and system health over time.

**Q3. What are the three pillars of observability?**

Logs, metrics and traces.

**Q4. What is distributed tracing?**

It follows a request across multiple services and records the time spent in each operation.

**Q5. What is a correlation ID?**

A unique identifier used to connect logs and operations belonging to the same request.

**Q6. What is P99 latency?**

The response time within which 99% of requests complete. The remaining 1% take longer.

**Q7. What is alert fatigue?**

It occurs when engineers receive too many low-value alerts and begin ignoring them.

**Q8. What is the difference between authentication and authorization?**

Authentication verifies identity. Authorization determines permissions.

**Q9. What is JWT?**

A compact token format containing claims, protected by a digital signature or message authentication code, depending on its configuration.

**Q10. Is a JWT payload encrypted?**

Not by default. Ordinary signed JWT payloads are encoded, not encrypted.

**Q11. What is OAuth 2.0?**

An authorization framework that allows applications to obtain limited access to protected resources.

**Q12. What is the difference between OAuth and OpenID Connect?**

OAuth handles authorization. OpenID Connect adds an authentication and identity layer.

**Q13. What is XSS?**

An attack where malicious scripts execute in another user's browser through a vulnerable web application.

**Q14. What is CSRF?**

An attack that tricks an authenticated browser into sending an unwanted request to a website.

**Q15. What is SQL injection?**

An attack that manipulates SQL queries through unsafe handling of user input.

**Q16. How do you prevent SQL injection?**

Use parameterized queries, safe database APIs and input validation.

**Q17. What is the difference between encryption at rest and in transit?**

Encryption at rest protects stored data. Encryption in transit protects data moving across networks.

**Q18. Why should secrets not be stored in GitHub?**

Repositories can be copied or exposed. Leaked credentials allow unauthorized access even if the code is later removed.

# **System Design Methodology**

System design interviews test how you break down a large problem and turn it into a reliable, scalable system.

You do not need to jump straight into architecture diagrams. Follow a repeatable process.

## **The system design workflow**

1. **Clarify requirements**

   Understand what the system must do and what it must support.
2. **Define scope and constraints**

   Decide what you will build and what you will leave out.
3. **Estimate scale**

   Calculate users, requests, storage, and bandwidth.
4. **Design APIs**

   Define how clients and services communicate.
5. **Design the data model**

   Choose entities, relationships, and storage.
6. **Draw high-level architecture**

   Connect clients, services, databases, caches, and queues.
7. **Deep dive into important components**

   Examine bottlenecks, scaling, reliability, security, and consistency.
8. **Explain trade-offs**

   Justify your decisions and identify limitations.

## **Clarify requirements**

This is your first task in any system design interview.

Requirements fall into two categories.

### **Functional requirements**

These describe what users can do.

Example: Design an employee management system.

- Add an employee.
- View employee details.
- Update employee information.
- Delete an employee.
- Search employees.
- Filter employees by department.

### **Non-functional requirements**

These describe how well the system must work.

- Scalability: support increasing users and requests.
- Availability: remain accessible when components fail.
- Performance: respond quickly.
- Security: protect employee information.
- Reliability: process operations correctly.
- Consistency: show accurate employee data.

Functional requirements describe features. Non-functional requirements describe system quality and constraints.

## **Define scope and assumptions**

You cannot design everything in one interview.

Set boundaries.

For our employee management system, assume:

- Only authenticated HR employees use the system.
- Employees can belong to one department.
- HR users have permission to manage employee records.
- The system supports search and pagination.
- We will not include payroll or attendance in the first version.

These assumptions prevent unnecessary complexity.

Also distinguish requirements from assumptions. A requirement is something the interviewer specifies. An assumption is something you introduce and should confirm.

## **Estimate the scale**

Before choosing architecture, understand the expected workload.

Suppose the interviewer gives you these assumptions:

| Metric                   | Value   |
| ------------------------ | ------- |
| Registered users         | 100,000 |
| Daily active users       | 20,000  |
| Requests per active user | 50/day  |
| Average employee record  | 2 KB    |
| Employee records         | 100,000 |

### **Calculate daily requests**

20,000 * 50 = 1,000,000

The system receives 1 million requests per day.

### **Calculate average requests per second**

1,000,000/86,400 ~= 11.6

Average traffic is approximately 12 requests per second.

But traffic is rarely uniform.

Assume peak traffic is 5 times the average:

11.6 * 5 = 58

Plan for approximately 58 requests per second.

### **Estimate storage**

Each employee record occupies approximately 2 KB.

100,000 * 2 KB = 200,000 KB

Approximately 200 MB of raw employee data.

Real storage will be higher because of indexes, metadata, backups, and database overhead.

These calculations are estimates, not exact infrastructure requirements.

## **Identify read and write patterns**

Understand how users interact with the system.

For example:

| Operation        | Daily requests |
| ---------------- | -------------- |
| View employee    | 600,000        |
| Search employees | 250,000        |
| Add employee     | 50,000         |
| Update employee  | 90,000         |
| Delete employee  | 10,000         |

Read requests:

600,000 + 250,000 = 850,000

Write requests:

50,000 + 90,000 + 10,000 = 150,000

Read-to-write ratio:

850,000 : 150,000 = 5.67 : 1

This system is read-heavy.

That information helps you decide whether caching and database read replicas are useful.

## **Design APIs**

Now define how the frontend communicates with the backend.

| Method | Endpoint             | Purpose                   |
| ------ | -------------------- | ------------------------- |
| POST   | `/api/employees`     | Add employee              |
| GET    | `/api/employees`     | List employees            |
| GET    | `/api/employees/101` | Get employee              |
| PUT    | `/api/employees/101` | Replace employee          |
| PATCH  | `/api/employees/101` | Partially update employee |
| DELETE | `/api/employees/101` | Delete employee           |

Example request:

```
GET /api/employees?page=1&limit=20&department=Engineering
```

Example response:

```
{
  "data": [
    {
      "id": 101,
      "name": "Arun",
      "department": "Engineering"
    }
  ],
  "page": 1,
  "limit": 20,
  "total": 85
}
```

Why pagination?

Without pagination, a request might return thousands of records. This increases database work, network transfer, and frontend rendering time.

## **Design the data model**

Start with the main entities.

For our example:

**Employee**

- id
- name
- email
- department_id
- joining_date
- status

**Department**

- id
- name

Relationship:

```
Department
    |
    | One-to-Many
    |
 Employee
```

One department has many employees. Each employee belongs to one department.

A relational database such as PostgreSQL or MySQL fits this structured data and its relationships.

## **Draw the high-level architecture**

**Frontend**

Vue application

HTTPS requests

**Load Balancer**

Distributes incoming traffic

**Backend API Service**

Authentication, authorization, business logic

**Cache**

Frequently accessed data

**Database**

Persistent employee records

A typical request:

1. The user opens the employee list.
2. Vue sends an HTTPS request.
3. The load balancer routes it to a backend instance.
4. The backend checks authentication and permissions.
5. The backend checks the cache.
6. If data is missing, it queries the database.
7. The backend returns the response to Vue.

This is a starting architecture. You add components only when requirements justify them.

## **Deep dive into bottlenecks and trade-offs**

An interviewer will often ask: What happens when the system grows?

Consider these situations:

| Problem                    | Possible solution                     |
| -------------------------- | ------------------------------------- |
| Too many incoming requests | Horizontal scaling and load balancing |
| Repeated database reads    | Caching                               |
| Database read bottleneck   | Read replicas                         |
| Slow search                | Appropriate indexes                   |
| Large employee dataset     | Pagination                            |
| Backend instance failure   | Health checks and failover            |
| Unauthorized access        | Authentication and RBAC               |
| Database failure           | Backups and recovery strategy         |

Do not add Redis, Kafka, microservices, or multiple databases automatically. Explain why each component is needed.

For example, if the application has only 500 users, a simple backend with one relational database might be enough. A distributed architecture would add operational complexity without much benefit.

## **How to communicate your design in an interview**

Use this sequence:

- First, clarify what the interviewer expects.
- State your functional and non-functional requirements.
- Explain your assumptions.
- Estimate the workload.
- Present APIs and the data model.
- Draw the architecture.
- Explain how requests flow through the system.
- Identify bottlenecks and propose solutions.
- Discuss trade-offs and failure scenarios.

The interviewer wants to understand your reasoning, not see how many technologies you can name.

## **Interview questions with answers**

**Why do you clarify requirements before designing?**

Because different requirements produce different architectures. A real-time chat application needs different communication patterns from an employee management system.

**Why do you estimate traffic?**

To understand the capacity the system needs and identify likely bottlenecks.

**Why shouldn't you introduce microservices immediately?**

Microservices introduce network communication, deployment complexity, service discovery, monitoring, and distributed failure handling. A monolith is often simpler for smaller systems.

**What is a read-heavy system?**

A system where read operations significantly outnumber write operations. Caching and read replicas often help.

**What is a bottleneck?**

A component that limits the overall system's performance or throughput. For example, a database that cannot handle incoming queries becomes a bottleneck.

**What is a trade-off in system design?**

A decision where improving one property affects another. For example, caching improves read performance but introduces cache invalidation and stale-data concerns.

# **System Design Practice**

## **Design a URL Shortener**

A URL shortener converts a long URL into a short link.

Example:

Original URL

`https://example.com/products/electronics/mobile-phones/samsung-galaxy`

Short URL

# [**https://short.ly/aB92xK**]

When someone opens the short URL, the system redirects them to the original URL.

Examples of real services include Bitly and TinyURL.

Let's design a simplified version of this system.

## **Understand the requirements**

First, clarify what the application should do.

### **Functional requirements**

- Create a short URL from a long URL.
- Redirect users to the original URL.
- Allow users to specify a custom alias.
- Support link expiration.
- Track basic click counts.

### **Non-functional requirements**

- Fast redirects.
- High availability.
- Unique short URLs.
- Ability to handle high traffic.
- Reliable URL storage.
- Protection against malicious URLs.

### **Scope**

For our first design:

- No user accounts.
- No advanced analytics.
- No advertising.
- No custom domains.
- Basic click counting.

This keeps the design focused.

## **Estimate the scale**

Assume the following:

| Metric                    | Assumption  |
| ------------------------- | ----------- |
| New URLs per day          | 1 million   |
| Redirects per day         | 100 million |
| Average stored URL record | 500 bytes   |
| Storage retention         | 5 years     |

### **Calculate write requests**

One million URLs are created daily.

1,000,000/86,400 ~= 11.6

Average write traffic is approximately 12 requests per second.

### **Calculate read requests**

One hundred million redirects daily.

100,000,000/86,400 ~= 1,157

Average read traffic is approximately 1,157 requests per second.

This is a read-heavy system.

### **Estimate storage**

Five years of URL creation:

1,000,000 * 365 * 5 = 1.825 billion URLs

At 500 bytes per record:

1.825 billion * 500 = 912.5 GB

Approximately 912.5 GB of raw storage, excluding indexes, replicas, and other database overhead.

This estimate helps us select storage and scaling strategies.

## **Design the short-code generation system**

This is the most important part of a URL shortener.

We need to convert a long URL into a unique short code.

For example:

```
Original URL:
https://example.com/products/phones

Short code:
aB92xK
```

There are several approaches.

### **Approach A: Sequential ID with Base62 encoding**

First, generate a unique numeric ID.

```
1001
1002
1003
1004
```

Then convert each number into Base62.

Base62 uses:

- 0–9: 10 characters
- a–z: 26 characters
- A–Z: 26 characters

Total:

10 + 26 + 26 = 62

The resulting short code uses these 62 possible characters.

For example:

```
Numeric ID: 1001

Base62 encoded:
gH
```

The exact output depends on the encoding implementation.

The process:

Generate unique ID

Convert ID to Base62

Short code

Advantages:

- Short codes.
- No random collision if IDs are unique.
- Easy to implement.

Disadvantages:

- Sequential IDs are predictable.
- A distributed system needs a reliable way to generate unique IDs.
- Users might guess other links.

### **Approach B: Random short codes**

Generate a random six-character string.

Example:

```
aB92xK
```

Store the mapping in the database.

Advantages:

- Harder to guess than sequential codes.
- Easy to distribute generation across servers.

Disadvantages:

- Two requests might generate the same code.
- You must check for collisions and retry.

### **How many six-character codes are possible?**

Each position has 62 possibilities.

62^6 = 56,800,235,584

Approximately 56.8 billion possible codes.

That provides a large code space, but collisions remain possible as the number of generated codes increases.

For this design, let's use random Base62 codes with collision checking.

## **Design the database**

We need to store the relationship between the short code and original URL.

A relational table could look like this:

**URL table**

| Column       | Type        | Purpose           |
| ------------ | ----------- | ----------------- |
| id           | BIGINT      | Primary key       |
| short_code   | VARCHAR(10) | Unique short code |
| original_url | TEXT        | Original URL      |
| created_at   | TIMESTAMP   | Creation time     |
| expires_at   | TIMESTAMP   | Expiration time   |
| click_count  | BIGINT      | Total clicks      |

Important database constraints:

- `id` is the primary key.
- `short_code` has a unique constraint.
- `original_url` cannot be empty.

Why a unique constraint?

Two requests might generate the same random code. The database must reject the duplicate. The application then generates another code and retries.

## **Design the APIs**

We need two primary APIs.

### **Create a short URL**

```
POST /api/urls
Content-Type: application/json
```

Request:

```
{
  "originalUrl": "https://example.com/products/phones"
}
```

Response:

```
{
  "shortUrl": "https://short.ly/aB92xK",
  "shortCode": "aB92xK"
}
```

### **Redirect to the original URL**

```
GET /aB92xK
```

Response:

```
HTTP/1.1 302 Found
Location: https://example.com/products/phones
```

The browser follows the `Location` header and opens the original URL.

Why 302?

It represents a temporary redirect. It also avoids permanently instructing browsers and intermediaries to cache the redirect in the same way a 301 might be cached.

Use 301 when permanent redirect caching is intended.

## **Design the high-level architecture**

**Client / Browser**

**Load Balancer**

**URL Shortener Service**

**Redis Cache**

Short code → original URL

**Database**

Persistent URL mappings

The service accesses the cache first during redirects. It queries the database on a cache miss.

## **Understand the complete request flow**

### **Flow A: Creating a short URL**

1. The user submits a long URL.
2. The backend validates the URL.
3. The backend generates a random Base62 code.
4. It attempts to insert the mapping into the database.
5. If the code already exists, it generates another code and retries.
6. It returns the short URL.

Example:

```
Input:
https://example.com/products/phones

Generated code:
aB92xK

Database:
aB92xK → https://example.com/products/phones

Output:
https://short.ly/aB92xK
```

### **Flow B: Redirecting**

1. The user opens `short.ly/aB92xK`.
2. The request reaches the URL shortener service.
3. The service checks Redis.
4. If the mapping exists, it retrieves the original URL.
5. If it does not exist, it queries the database.
6. It checks whether the link has expired.
7. It returns an HTTP redirect response.

This is called the cache-aside pattern.

## **Improve performance and scalability**

Our system receives far more redirects than URL creation requests.

We should optimize the read path.

### **Caching with Redis**

Store frequently accessed mappings.

```
Key:
url:aB92xK

Value:
https://example.com/products/phones
```

When a user requests this link, Redis returns the original URL without requiring a database query.

Benefits:

- Faster redirects.
- Lower database load.
- Better handling of repeated requests.

### **Horizontal scaling**

Run multiple backend instances behind a load balancer.

```
                 Load Balancer
                 /     |     \
                /      |      \
           Server 1  Server 2  Server 3
```

If one instance fails, traffic can go to the healthy instances.

### **Database scaling**

As traffic grows:

- Add database indexes on `short_code`.
- Use read replicas for read-heavy workloads.
- Partition or shard data if a single database becomes insufficient.
- Keep database backups and recovery procedures.

### **Handle popular links**

A popular short URL might receive thousands of requests per second.

Redis helps absorb repeated lookups.

You should also consider protecting the database from cache stampedes and distributing traffic across service instances.

## **Reliability and security**

A production URL shortener needs more than fast redirects.

| Risk                       | Protection                          |
| -------------------------- | ----------------------------------- |
| Expired links              | Check `expires_at`                  |
| Duplicate short codes      | Unique database constraint          |
| Malicious destination URLs | URL validation and threat detection |
| Automated abuse            | Rate limiting                       |
| Database outage            | Replication and backups             |
| Cache outage               | Fall back to the database           |
| Predictable links          | Random short codes                  |
| Click-count write overload | Asynchronous event processing       |

One important security issue is phishing.

A URL shortener hides the original destination. Attackers might use it to disguise malicious websites. Validate URLs and consider warning users about suspicious destinations.

For click analytics, avoid updating a heavily used database row synchronously for every redirect. Publish click events to a queue and process them asynchronously.

## **Important trade-offs**

| Decision              | Benefit                                   | Cost                                   |
| --------------------- | ----------------------------------------- | -------------------------------------- |
| Random codes          | Harder to predict                         | Collision handling                     |
| Base62 sequential IDs | Simple and collision-free with unique IDs | Predictable                            |
| Redis cache           | Faster redirects                          | Cache invalidation and infrastructure  |
| 302 redirects         | Flexible redirect behavior                | More requests reach the shortener      |
| Async click tracking  | Less redirect latency                     | Analytics become eventually consistent |
| SQL database          | Strong constraints and transactions       | Scaling needs planning                 |

## **Interview questions with answers**

**Why is a URL shortener read-heavy?**

Because creating links happens less often than users opening existing links.

**Why use Base62?**

It produces compact codes using 62 characters, making numeric IDs shorter.

**How do you prevent duplicate short codes?**

Use a unique database constraint. If an insert fails due to a duplicate, generate a new code and retry.

**Why use Redis?**

It stores frequently accessed URL mappings in memory and reduces database reads.

**What happens if Redis goes down?**

The service falls back to the database. Redirects continue, although performance might decrease.

**Why use a message queue for click analytics?**

It keeps analytics processing away from the redirect's critical path. Redirects remain fast while click events are processed asynchronously.

**Why choose a random code instead of a sequential ID?**

Random codes are harder to enumerate. However, random generation requires collision handling.

**How do you handle a very popular short URL?**

Cache its mapping, distribute traffic across backend instances, and protect the database from excessive requests.

# **System Design Practice**

## **Design a Notification System**

A notification system sends messages to users through different channels.

Examples:

- An e-commerce application sends an order confirmation email.
- A banking application sends an SMS when money is withdrawn.
- A social media application sends a push notification when someone likes your post.
- An employee management application sends an email when HR assigns a task.

We will design a system that supports email, SMS, and push notifications.

## **Understand the requirements**

### **Functional requirements**

The system should:

- Accept notification requests from other applications.
- Support email, SMS, and push notifications.
- Send notifications to one or multiple users.
- Support immediate and scheduled notifications.
- Track notification status.
- Retry failed deliveries.
- Prevent accidental duplicate notifications.
- Allow users to manage notification preferences.

### **Non-functional requirements**

- High availability.
- Reliable delivery.
- Low notification latency.
- Scalability.
- Security and privacy.
- Monitoring and failure recovery.

### **Define the scope**

For this design:

- Applications submit notification requests through an API.
- The system supports three delivery channels.
- External providers handle actual email, SMS, and push delivery.
- The system tracks delivery attempts and results.
- We will not design the internal infrastructure of external providers.

## **Estimate the scale**

Assume:

| Metric                         | Value      |
| ------------------------------ | ---------- |
| Daily active users             | 5 million  |
| Notifications per user per day | 4          |
| Total notifications per day    | 20 million |
| Average notification payload   | 1 KB       |
| Peak traffic multiplier        | 5          |

Daily notifications:

5,000,000 * 4 = 20,000,000

Average notifications per second:

20,000,000/86,400 ~= 231

Peak notifications per second:

231 * 5 = 1,155

The system should handle approximately 1,155 notification requests per second at peak, under these assumptions.

This is the workload entering the notification system. Actual provider delivery capacity must also be considered.

## **Design the high-level architecture**

The important decision is to use asynchronous processing.

Why?

Suppose an e-commerce application places an order. It should not wait for an email provider to finish sending an email before confirming the order.

Instead, it submits a notification request. The notification system processes it separately.

**Applications**

Order service, banking service, social media

**Notification API**

Validates and accepts requests

**Message Queue**

Stores pending notification jobs

**Email Worker**

**SMS Worker**

**Push Worker**

**External Providers**

Email, SMS and push delivery services

**Status Database**

Tracks delivery attempts and outcomes

This architecture separates accepting notifications from delivering them.

## **Design the API**

An application submits a notification request.

### **Create notification**

```
POST /api/notifications
Content-Type: application/json
```

Request:

```
{
  "userId": "U101",
  "channel": "EMAIL",
  "templateId": "ORDER_CONFIRMATION",
  "data": {
    "orderId": "ORD5001",
    "amount": 2500
  },
  "idempotencyKey": "order-ORD5001-email"
}
```

Response:

```
{
  "notificationId": "N9001",
  "status": "QUEUED"
}
```

The API returns a notification ID without waiting for the provider to deliver the message.

### **Check notification status**

```
GET /api/notifications/N9001
```

Response:

```
{
  "notificationId": "N9001",
  "status": "DELIVERED",
  "channel": "EMAIL"
}
```

Possible statuses:

| Status     | Meaning                       |
| ---------- | ----------------------------- |
| QUEUED     | Waiting for processing        |
| PROCESSING | A worker is handling it       |
| SENT       | Provider accepted the message |
| DELIVERED  | Delivery was confirmed        |
| FAILED     | Delivery failed               |
| RETRYING   | Another attempt is scheduled  |

Important distinction: SENT does not always mean DELIVERED. An email provider accepting a message does not guarantee it reached the recipient's inbox.

## **Understand the message queue**

A message queue temporarily stores work until a worker processes it.

For example:

```
Notification API
       |
       v
    Queue
       |
       |---- Notification 1
       |---- Notification 2
       |---- Notification 3
       |---- Notification 4
       |
       v
    Workers
```

Popular technologies include Apache Kafka and RabbitMQ.

The queue provides:

- Decoupling between applications and delivery workers.
- Buffering during traffic spikes.
- Independent scaling of workers.
- Retry and failure-handling support.

### **Why asynchronous processing?**

Consider a synchronous design:

```
Order Service
      |
      v
Notification API
      |
      v
Email Provider
      |
      v
Wait for response
      |
      v
Return response
```

If the email provider takes 5 seconds, the order service waits.

With asynchronous processing:

```
Order Service
      |
      v
Notification API
      |
      v
Queue
      |
      v
Return QUEUED
```

The worker sends the email separately.

The order service responds faster and remains less dependent on the email provider.

## **Design the workers**

Each worker handles one channel.

### **Email worker**

- Reads email notification jobs.
- Retrieves the recipient's email address.
- Loads the email template.
- Replaces template variables.
- Calls the email provider.
- Updates notification status.

Example:

```
Subject: Order Confirmed

Hello Arun,

Your order ORD5001
for ₹2,500 has been confirmed.
```

### **SMS worker**

- Retrieves the phone number.
- Builds the SMS content.
- Calls the SMS provider.
- Tracks the provider response.

### **Push notification worker**

- Retrieves the user's registered device tokens.
- Sends the push notification.
- Handles invalid or expired device tokens.
- Updates delivery status.

Separate workers let you scale each channel independently.

For example, if SMS traffic increases, you add SMS workers without increasing email workers.

## **Design the database**

We need to store notification details and delivery attempts.

### **Notifications table**

| Column          | Purpose              |
| --------------- | -------------------- |
| notification_id | Primary key          |
| user_id         | Recipient            |
| channel         | EMAIL, SMS, PUSH     |
| template_id     | Message template     |
| status          | Current status       |
| idempotency_key | Duplicate prevention |
| created_at      | Creation time        |
| updated_at      | Last status update   |

### **Delivery Attempts table**

| Column          | Purpose              |
| --------------- | -------------------- |
| attempt_id      | Primary key          |
| notification_id | Related notification |
| attempt_number  | Attempt count        |
| provider        | Delivery provider    |
| status          | Attempt result       |
| error_message   | Failure details      |
| attempted_at    | Attempt time         |

Why separate these tables?

One notification might have multiple delivery attempts.

For example:

```
Notification N9001
       |
       |---- Attempt 1: FAILED
       |
       |---- Attempt 2: FAILED
       |
       |---- Attempt 3: SENT
```

This is a one-to-many relationship.

## **Handle failures with retries**

External providers sometimes fail.

Possible causes:

- Network timeout.
- Temporary provider outage.
- Rate limit exceeded.
- Invalid recipient information.
- Service unavailable.

A common strategy is exponential backoff.

Suppose retry delays start at 1 second.

| Attempt | Delay     |
| ------- | --------- |
| 1       | Immediate |
| 2       | 1 second  |
| 3       | 2 seconds |
| 4       | 4 seconds |
| 5       | 8 seconds |

In practice, add random jitter to avoid many workers retrying simultaneously.

### **Not every error deserves a retry**

| Error                  | Action                |
| ---------------------- | --------------------- |
| Network timeout        | Retry                 |
| HTTP 503               | Retry                 |
| HTTP 429               | Respect `Retry-After` |
| Invalid email address  | Do not retry          |
| Invalid phone number   | Do not retry          |
| Authentication failure | Alert and investigate |

Use a maximum retry count.

After repeated failures, move the job to a Dead Letter Queue (DLQ).

A DLQ stores messages that could not be processed successfully after the retry policy was exhausted. It allows investigation and controlled reprocessing.

## **Prevent duplicate notifications**

This is an important distributed systems problem.

Suppose the application submits the same request twice because its first API response timed out.

Without protection, the user might receive two emails.

Use an idempotency key.

Example:

```
{
  "userId": "U101",
  "channel": "EMAIL",
  "idempotencyKey": "order-ORD5001-email"
}
```

The database enforces uniqueness for the appropriate idempotency scope.

When the same request arrives again:

1. Check whether the key already exists.
2. If it exists, return the existing notification ID.
3. Do not create another notification.

But there is another problem.

A worker might successfully send an email and crash before updating the database. The queue might deliver the job again.

The worker needs duplicate protection too.

However, exactly-once delivery across your database, queue, and external provider is difficult to guarantee. A practical design uses at-least-once processing, idempotent operations, and provider-supported idempotency where available.

## **Handle traffic spikes**

Suppose a bank sends notifications to 2 million customers after a major account update.

Sending all messages immediately might overload the provider.

Use:

- Queue buffering.
- Worker concurrency limits.
- Provider-specific rate limits.
- Backpressure.
- Priority queues when some notifications are more urgent.

For example, security alerts might have higher priority than promotional messages.

A queue absorbs temporary spikes, but it does not create unlimited delivery capacity. Workers must process messages at a sustainable rate.

## **Handle scheduled notifications**

Suppose a user schedules a reminder for tomorrow at 9 AM.

Store:

- Notification ID.
- Scheduled timestamp.
- Recipient.
- Channel.
- Message template.
- Status.

A scheduler identifies notifications whose scheduled time has arrived and publishes them to the appropriate queue.

For large volumes, use a scheduling mechanism that supports efficient time-based lookup rather than repeatedly scanning the entire notifications table.

## **Security and user preferences**

A production notification system must respect user preferences.

Examples:

- User disabled marketing emails.
- User opted out of promotional SMS.
- User enabled security alerts.
- User changed their registered phone number.

Before dispatching a notification, check the user's preferences and applicable consent rules.

Also:

- Encrypt sensitive data.
- Protect provider API credentials.
- Avoid logging passwords, OTPs, or sensitive message contents.
- Restrict access to notification records.
- Validate message templates and recipient details.

## **Monitoring the system**

Track these metrics:

| Metric                | Why it matters               |
| --------------------- | ---------------------------- |
| Queue depth           | Detects growing backlog      |
| Queue processing time | Measures delay               |
| Delivery success rate | Measures reliability         |
| Failure rate          | Identifies provider problems |
| Retry count           | Detects repeated failures    |
| Notification latency  | Measures end-to-end speed    |
| DLQ size              | Identifies stuck jobs        |

For example, if the queue depth keeps increasing, workers are not processing messages as fast as applications submit them.

Possible solutions:

- Increase worker count.
- Improve worker performance.
- Increase provider capacity.
- Reduce unnecessary notifications.
- Apply backpressure to producers.

## **Complete request flow**

Let's trace an order confirmation email.

```
1. User places an order
          |
          v
2. Order Service creates the order
          |
          v
3. Notification API receives request
          |
          v
4. Validate preferences and request
          |
          v
5. Save notification record
          |
          v
6. Publish job to message queue
          |
          v
7. Email worker consumes job
          |
          v
8. Email provider receives request
          |
          v
9. Provider reports delivery status
          |
          v
10. Update notification status
```

One important production consideration: saving a database record and publishing a queue message are two separate operations. A crash between them might leave a notification record without a queued job.

A common solution is the Transactional Outbox Pattern:

- Save the notification and an outbox event in the same database transaction.
- A separate publisher reads unsent outbox events.
- It publishes them to the queue.
- It marks them as published.

This prevents the database-and-queue dual-write gap from silently losing work.

## **Interview questions with answers**

**Why use a message queue?**

It decouples notification creation from delivery. It absorbs traffic spikes and supports asynchronous processing.

**Why use separate workers for email, SMS, and push?**

Each channel has different providers, rate limits, failure patterns, and processing requirements. Separate workers allow independent scaling.

**What is a Dead Letter Queue?**

A queue for messages that failed processing after the configured retry policy.

**What is idempotency?**

Repeating the same operation produces the same intended result without creating duplicate effects.

**Why is exactly-once delivery difficult?**

The queue, database, worker, and external provider do not share one atomic transaction. A failure can occur after delivery but before the worker records success.

**What is backpressure?**

A mechanism that slows or limits incoming work when downstream components cannot process it quickly enough.

**What is the Transactional Outbox Pattern?**

It stores business data and an event in the same database transaction. A separate process publishes the event to the message queue.

**How would you prioritize notifications?**

Use separate priority queues or priority-aware scheduling. Security and transactional alerts should receive higher priority than promotional messages.

# **System Design Practice**

## **Design a Real-Time Chat Application**

Think about applications like WhatsApp, Telegram, and Slack.

Users expect messages to appear quickly, even when:

- Millions of people are online.
- Users connect from different devices.
- One person goes offline.
- A server crashes.
- Messages arrive out of order.

We will design a simplified real-time chat application.

## **Understand the requirements**

### **Functional requirements**

The application should support:

- User registration and login.
- One-to-one messaging.
- Group messaging.
- Real-time message delivery.
- Online and offline users.
- Message history.
- Sent, delivered, and read receipts.
- Multiple devices per user.
- Basic online presence.

### **Non-functional requirements**

- Low message latency.
- High availability.
- Message durability.
- Scalability.
- Message ordering.
- Security and privacy.

### **Define the scope**

For this design:

- Text messages only.
- One-to-one and group chats.
- No voice or video calls.
- No end-to-end encryption implementation details.
- Support multiple devices.
- Support offline message delivery.

## **Estimate the scale**

Assume:

| Metric                           | Value       |
| -------------------------------- | ----------- |
| Registered users                 | 100 million |
| Daily active users               | 20 million  |
| Messages per active user per day | 40          |
| Average message size             | 1 KB        |
| Peak traffic multiplier          | 5           |

### **Calculate daily messages**

20,000,000 * 40 = 800,000,000

800 million messages per day.

### **Calculate average messages per second**

800,000,000/86,400 ~= 9,259

Approximately 9,259 messages per second.

Peak traffic:

9,259 * 5 ~= 46,295

Approximately 46,295 messages per second.

### **Estimate raw message storage**

800,000,000 * 1 KB = 800 GB/day

One year:

800 * 365 = 292,000 GB

Approximately 292 TB of raw message data per year.

This excludes indexes, replicas, metadata, and backups.

Group messages introduce additional delivery traffic. One message sent to a group of 100 members might require up to 100 recipient deliveries.

## **Understand the communication protocol**

A chat application needs continuous, two-way communication.

Two common approaches are HTTP polling and WebSockets.

### **HTTP polling**

The client repeatedly asks the server for new messages.

```
Client                 Server
  |                       |
  |---- GET messages ---->|
  |<--- No new messages --|
  |                       |
  |---- GET messages ---->|
  |<--- New message ------|
  |                       |
  |---- GET messages ---->|
```

Problems:

- Many unnecessary requests.
- Higher server load.
- Delayed message discovery between polls.

### **Long polling**

The client sends a request, and the server holds it open until new data arrives or a timeout occurs.

This reduces repeated empty responses, but still requires recurring HTTP requests.

### **WebSockets**

WebSockets provide a persistent, two-way communication channel.

```
Client                 Server
  |                       |
  |---- HTTP Upgrade ---->|
  |<--- 101 Switching ----|
  |                       |
  |<==== WebSocket ======>|
  |                       |
  |<---- New message -----|
  |                       |
  |---- Send message ---->|
```

After the initial HTTP upgrade handshake:

- The connection stays open.
- Both sides send messages independently.
- The server pushes new messages to the client.
- The client does not need to poll continuously.

Good fit for real-time chat

WebSockets are a natural choice for interactive chat applications.

## **Design the high-level architecture**

**Mobile and Web Clients**

Users on multiple devices

WebSocket connections

**Load Balancer**

**Chat Server 1**

**Chat Server 2**

**Message Broker**

Routes messages between servers

**Message Database**

Stores chat history

**Redis**

Presence and connection mapping

Each component has a separate responsibility.

| Component              | Responsibility                             |
| ---------------------- | ------------------------------------------ |
| Load balancer          | Distributes incoming connections           |
| Chat servers           | Maintain WebSocket connections             |
| Message broker         | Routes messages between servers            |
| Message database       | Stores messages                            |
| Redis                  | Tracks online users and active connections |
| Authentication service | Verifies user identity                     |

## **Understand the message flow**

Suppose Arun sends a message to Priya.

Arun is connected to Chat Server 1.

Priya is connected to Chat Server 2.

```
Arun
  |
  v
Chat Server 1
  |
  v
Message Database
  |
  v
Message Broker
  |
  v
Chat Server 2
  |
  v
Priya
```

Detailed process:

1. Arun sends a message through WebSocket.
2. Chat Server 1 authenticates the connection and validates the request.
3. The server creates a unique message ID.
4. It stores the message in the database.
5. It publishes a delivery event to the message broker.
6. Chat Server 2 receives the event.
7. It forwards the message to Priya's active connection.
8. Priya's client acknowledges receipt.
9. The system updates the delivery status.

Why store the message before delivering it?

If the server crashes after receiving the message, the system still has a durable copy to deliver later.

The exact ordering of persistence and acknowledgment must be designed carefully. A successful send acknowledgment should not imply durable storage unless the message has been persisted.

## **Design the database**

We need to store users, conversations, participants, and messages.

### **Users table**

| Column     | Purpose           |
| ---------- | ----------------- |
| user_id    | Primary key       |
| username   | Display name      |
| email      | Login identifier  |
| created_at | Registration time |

### **Conversations table**

| Column          | Purpose             |
| --------------- | ------------------- |
| conversation_id | Primary key         |
| type            | ONE_TO_ONE or GROUP |
| created_at      | Creation time       |

### **Conversation Participants table**

| Column          | Purpose                |
| --------------- | ---------------------- |
| conversation_id | Conversation reference |
| user_id         | User reference         |
| joined_at       | Joining time           |

This represents a many-to-many relationship.

One conversation has multiple users. One user participates in multiple conversations.

### **Messages table**

| Column          | Purpose                |
| --------------- | ---------------------- |
| message_id      | Unique message ID      |
| conversation_id | Conversation reference |
| sender_id       | Sender                 |
| content         | Message content        |
| sequence_number | Conversation ordering  |
| created_at      | Message timestamp      |

### **Message Receipts table**

| Column     | Purpose            |
| ---------- | ------------------ |
| message_id | Message reference  |
| user_id    | Recipient          |
| status     | DELIVERED or READ  |
| updated_at | Status update time |

For large systems, message storage often uses partitioning or sharding by conversation ID or another suitable key.

## **Handle message ordering**

This is one of the hardest parts of chat design.

Suppose Arun sends:

```
Message 1: Hi
Message 2: How are you?
Message 3: Are you free?
```

The recipient should see them in the correct order.

But network delays might cause delivery like this:

```
Message 2
Message 1
Message 3
```

How do we solve this?

### **Assign sequence numbers**

Assign an increasing sequence number within each conversation.

```
Message 1 → Sequence 101
Message 2 → Sequence 102
Message 3 → Sequence 103
```

The client can use these numbers to order messages.

For concurrent messages, the system needs a consistent way to assign sequence numbers, such as a per-conversation sequencing mechanism.

A timestamp alone is not always enough because clocks on different servers can differ.

Important distinction:

- Message creation time tells you when a server recorded an event.
- Sequence number tells you the intended order within a conversation.

## **Handle offline users**

Suppose Priya closes the application.

Arun sends her a message.

What happens?

1. The system persists Arun's message.
2. It checks Priya's connection status.
3. Priya has no active connection.
4. The system retains the undelivered message.
5. Priya opens the application later.
6. Her client requests messages after its last acknowledged sequence number.
7. The server returns the missing messages.
8. Priya acknowledges delivery.

This is why durable message storage matters.

A message should not disappear because the recipient was offline.

## **Design online presence**

Users expect to see whether someone is online.

We can use Redis to maintain connection information.

Example:

```
user:101 → Chat Server 1
user:102 → Chat Server 2
user:103 → Offline
```

A user might have several active devices.

A better mapping is:

```
user:101
   |
   |---- Device A → Server 1
   |
   |---- Device B → Server 2
```

### **Why use heartbeats?**

A mobile device might lose its network connection without sending a clean disconnect event.

The server therefore cannot rely only on disconnect messages.

The client periodically sends a heartbeat.

```
Client → Heartbeat → Server
Client → Heartbeat → Server
Client → Heartbeat → Server
```

Redis can store a last-seen timestamp or use a TTL-based presence record.

If heartbeats stop, the system marks the connection offline after a timeout.

Presence is approximate. A temporary network interruption should not always mean the user has intentionally gone offline.

## **Handle group messaging**

Suppose Arun sends a message to a group of 100 members.

There are two common approaches.

### **Fan-out on write**

When a message arrives, the system creates or distributes a delivery event for each group member.

Advantages:

- Fast retrieval for recipients.
- Convenient for delivery tracking.

Disadvantages:

- A single message creates many delivery operations.
- Large groups create heavy write traffic.

### **Fan-out on read**

Store the message once in the conversation.

When each member opens the group, retrieve messages using the conversation ID.

Advantages:

- Fewer writes when a message is sent.
- Efficient for large groups.

Disadvantages:

- More work when users retrieve messages.
- Delivery and unread tracking need additional design.

A hybrid approach often works best. Use fan-out on write for small groups and fan-out on read for very large groups.

## **Scale WebSocket connections**

A single server cannot maintain unlimited connections.

Run multiple chat servers.

```
                 Load Balancer
                /      |      \
               /       |       \
         Server 1   Server 2   Server 3
             |          |         |
          Users       Users     Users
```

But there is a challenge.

Arun is connected to Server 1. Priya is connected to Server 2.

Server 1 cannot directly write to Priya's WebSocket connection.

This is where a message broker helps.

The broker distributes events between servers.

Examples include Kafka, RabbitMQ, and Redis Pub/Sub. Each has different delivery, persistence, ordering, and scaling characteristics.

For durable message delivery, a persistent broker or a carefully designed database-backed delivery process is preferable to relying only on ephemeral pub/sub.

## **Handle failures**

| Failure                    | Solution                                                          |
| -------------------------- | ----------------------------------------------------------------- |
| Chat server crashes        | Reconnect client to another server                                |
| User loses connection      | Reconnect and fetch missing messages                              |
| Message broker unavailable | Retry publishing and recover pending events                       |
| Database unavailable       | Reject or defer sends rather than falsely acknowledge persistence |
| Duplicate message delivery | Deduplicate using message ID                                      |
| Out-of-order delivery      | Use sequence numbers                                              |
| Redis unavailable          | Recover connection state through reconnection                     |
| Recipient offline          | Persist and deliver later                                         |

### **Reconnection and duplicate handling**

Suppose Arun sends a message, but the acknowledgment never reaches his device.

His client retries the send.

Without duplicate protection, Priya might receive the same message twice.

The client should generate a unique client message ID. The server stores it with the sender and conversation context.

If the same request arrives again, the server returns the existing message result instead of creating another message.

This is another application of idempotency.

## **Security considerations**

Chat messages contain private information.

Use:

- HTTPS and secure WebSocket connections (`WSS`).
- Authentication before establishing access to a chat connection.
- Authorization checks for every conversation.
- Encryption at rest.
- Rate limiting to prevent spam.
- Input validation.
- Protection against malicious attachments and links.

For end-to-end encryption, message content is encrypted on the sender's device and decrypted on the recipient's device. The server routes encrypted content without needing access to the plaintext. This requires a separate key-management and device-verification design.

## **Interview questions with answers**

**Why use WebSockets instead of regular HTTP polling?**

WebSockets provide persistent, bidirectional communication. The server pushes messages without waiting for the client to poll.

**Why use a message broker?**

It allows chat servers to exchange events. It also decouples message processing from active WebSocket connections.

**How do you guarantee message ordering?**

Assign sequence numbers within each conversation and have clients process messages according to those numbers. The sequence assignment mechanism must handle concurrent sends.

**What happens when a user is offline?**

Persist the message. When the user reconnects, fetch messages after the last acknowledged sequence number.

**Why use Redis for presence?**

It provides fast access to temporary connection and presence information. TTLs help remove stale connection records.

**Why are heartbeats necessary?**

They help detect connections lost without a proper disconnect event.

**What is fan-out on write?**

The system distributes a message to recipients when it is sent.

**What is fan-out on read?**

The system stores a message once and retrieves it when recipients open the conversation.

**How do you prevent duplicate messages?**

Use unique client message IDs and server-side idempotency checks.

**Why is a timestamp insufficient for message ordering?**

Different servers can have clock differences. A conversation-level sequence number provides a more reliable ordering mechanism.


## **Design a File Upload and Storage System**

Think about applications such as Google Drive, Dropbox, and OneDrive.

Users expect to upload files, store them securely, retrieve them later, and share them with others.

The challenge becomes harder when users upload large files, have unstable internet connections, or access files from different devices.

Let's design a scalable file storage system.

## **Understand the requirements**

### **Functional requirements**

The system should support:

- Uploading files.
- Downloading files.
- Uploading large files.
- Resuming interrupted uploads.
- Deleting files.
- Renaming files.
- Sharing files with other users.
- Viewing file metadata.
- Managing file permissions.

### **Non-functional requirements**

- High availability.
- Durability.
- Scalability.
- Fast uploads and downloads.
- Data security.
- Access control.
- Reliable recovery from interrupted uploads.

### **Define the scope**

For this design:

- Support files up to 10 GB.
- Support multiple users.
- Support private and shared files.
- Support resumable uploads.
- Use cloud object storage.
- No real-time collaborative editing.

## **Estimate the scale**

Assume:

| Metric                          | Value      |
| ------------------------------- | ---------- |
| Registered users                | 10 million |
| Daily active users              | 2 million  |
| Uploads per active user per day | 2          |
| Average file size               | 10 MB      |
| Downloads per day               | 20 million |

### **Calculate daily uploads**

2,000,000 * 2 = 4,000,000

Four million uploads per day.

### **Calculate daily storage growth**

4,000,000 * 10 MB = 40,000,000 MB

Approximately 40 TB of new file data per day.

### **Calculate annual storage growth**

40 * 365 = 14,600 TB

Approximately 14.6 PB per year, before compression, deduplication, deletion, and storage replication.

This shows why storing every file directly inside a relational database is not a good choice.

## **Understand file storage options**

There are three common storage types.

### **Block storage**

Stores data in fixed-size blocks.

Common uses:

- Virtual machine disks.
- Operating system storage.
- Database volumes.

### **File storage**

Stores data in files and directories.

Common uses:

- Shared network folders.
- Network-attached storage.
- Shared application filesystems.

### **Object storage**

Stores data as objects in buckets.

An object generally contains:

- Object data.
- Object key.
- Metadata.

Examples include:

- Amazon S3.
- Google Cloud Storage.
- Azure Blob Storage.

Best fit for this design

Object storage is suitable for large files because it supports massive storage capacity and durable access without requiring the application to manage individual storage disks.

## **Design the high-level architecture**

**Web / Mobile Client**

Selects and uploads files

**Load Balancer**

**File Service**

Authentication, permissions, upload coordination

**Metadata Database**

File names, owners, sizes, permissions

**Object Storage**

Actual file contents

**CDN**

Delivers frequently accessed files closer to users

Notice that the metadata database and object storage have different responsibilities.

| Component         | Stores                                          |
| ----------------- | ----------------------------------------------- |
| Metadata database | File name, owner, size, permissions, object key |
| Object storage    | Actual file bytes                               |
| CDN               | Cached file content                             |

## **Design the database**

Create a Files table.

| Column       | Purpose                       |
| ------------ | ----------------------------- |
| file_id      | Unique file identifier        |
| owner_id     | File owner                    |
| file_name    | Original file name            |
| object_key   | Storage location identifier   |
| file_size    | Size in bytes                 |
| content_type | MIME type                     |
| status       | UPLOADING, AVAILABLE, DELETED |
| created_at   | Creation timestamp            |

Example record:

```
{
  "fileId": "F1001",
  "ownerId": "U101",
  "fileName": "project-report.pdf",
  "objectKey": "users/U101/F1001",
  "fileSize": 5242880,
  "contentType": "application/pdf",
  "status": "AVAILABLE"
}
```

The `objectKey` identifies the object in cloud storage.

The database does not store the actual PDF contents.

### **Sharing and permissions**

Create a File Permissions table.

| Column     | Purpose                  |
| ---------- | ------------------------ |
| file_id    | File reference           |
| user_id    | User receiving access    |
| permission | VIEW or EDIT             |
| created_at | Permission creation time |

This lets the owner share a file with another user without duplicating its contents.

## **Understand the upload process**

There are two common upload methods.

### **Simple upload**

For smaller files, the client uploads the entire file in one request.

```
Client
   |
   |---- Entire file ---->
   |
File Service
   |
   v
Object Storage
```

This is simple but becomes unreliable for large files.

Suppose a user uploads a 2 GB file. The network disconnects when 1.8 GB has transferred.

The user might need to restart the upload from the beginning.

### **Multipart upload**

For large files, divide the file into smaller chunks.

Example: A 100 MB file divided into 10 MB chunks.

```
Original File: 100 MB

Chunk 1: 10 MB
Chunk 2: 10 MB
Chunk 3: 10 MB
Chunk 4: 10 MB
Chunk 5: 10 MB
Chunk 6: 10 MB
Chunk 7: 10 MB
Chunk 8: 10 MB
Chunk 9: 10 MB
Chunk 10: 10 MB
```

Each chunk uploads separately.

## **Multipart upload flow**

**Original file**

Split into chunks

Chunk 1

Chunk 2

Chunk 3

Chunk 4

Upload independently

**Object Storage**

**Complete multipart upload**

The actual number of chunks depends on file size and storage-provider limits.

Advantages:

- Failed chunks can be retried independently.
- Uploads can run in parallel.
- Interrupted uploads can resume.
- Large files become easier to transfer reliably.

## **Design the multipart API**

The upload process needs multiple API operations.

### **Initiate upload**

```
POST /api/files/upload/initiate
```

Request:

```
{
  "fileName": "video.mp4",
  "fileSize": 104857600,
  "contentType": "video/mp4"
}
```

Response:

```
{
  "uploadId": "UP1001",
  "fileId": "F1001",
  "chunkSize": 10485760
}
```

The backend creates an upload session and obtains a multipart upload identifier from the object storage provider.

### **Upload a chunk**

```
PUT /api/files/upload/UP1001/parts/1
```

The client uploads chunk 1.

Repeat for the remaining chunks.

In a cloud object storage implementation, the backend might issue presigned URLs so the client uploads directly to object storage.

### **Complete upload**

```
POST /api/files/upload/UP1001/complete
```

Request:

```
{
  "parts": [
    {
      "partNumber": 1,
      "etag": "etag-1"
    },
    {
      "partNumber": 2,
      "etag": "etag-2"
    }
  ]
}
```

The server verifies the uploaded parts and asks object storage to assemble the final object.

It then marks the file as `AVAILABLE` in the metadata database.

## **Understand presigned URLs**

A presigned URL gives a client temporary permission to perform a specific operation on an object.

Example:

```
https://storage.example.com/upload/F1001
?signature=abc123
&expires=300
```

The URL might permit uploading a particular object for five minutes.

Why use it?

Without presigned URLs:

```
Client → File Service → Object Storage
```

The backend handles all file bytes.

With presigned URLs:

```
Client ───────────────> Object Storage
   |
   | Request permission
   v
File Service
```

The backend authorizes the upload and returns a temporary URL. The client transfers the file directly to storage.

Benefits:

- Lower backend bandwidth consumption.
- Less load on application servers.
- Better upload scalability.

Security considerations:

- Short expiration time.
- Restrict the permitted object and operation.
- Validate the user's permission before issuing the URL.
- Enforce size and content restrictions.
- Never expose permanent storage credentials.

## **Handle interrupted uploads**

Suppose the client successfully uploads chunks 1, 2, and 3.

Chunk 4 fails because the internet connection drops.

The client reconnects.

It asks the backend for the upload status:

```
GET /api/files/upload/UP1001/status
```

Response:

```
{
  "uploadId": "UP1001",
  "uploadedParts": [1, 2, 3],
  "remainingParts": [4, 5, 6, 7, 8, 9, 10]
}
```

The client uploads only the missing chunks.

This is a resumable upload.

Incomplete multipart uploads should also have an expiration policy. Otherwise, abandoned chunks consume storage.

## **Design the download process**

Suppose a user requests a file.

```
GET /api/files/F1001/download
```

The request flow:

1. The backend authenticates the user.
2. It checks whether the user owns the file or has permission.
3. It retrieves the object's storage location.
4. It generates a temporary download URL.
5. The client downloads the file directly from object storage or through a CDN.

The CDN helps when the same files are downloaded repeatedly by many users.

### **Why use a CDN?**

A Content Delivery Network stores cached copies of content at geographically distributed edge locations.

Without CDN:

```
User → Origin Storage
```

With CDN:

```
User → Nearby CDN Edge → Origin Storage if cache misses
```

Benefits:

- Reduced download latency.
- Lower origin storage traffic.
- Better handling of popular files.

Private files need careful CDN authorization. Do not make private objects publicly accessible just to improve download performance.

## **Handle deletion and consistency**

Suppose a user deletes a file.

The system must update both:

- Metadata database.
- Object storage.

These are separate systems. A single database transaction cannot atomically update both.

A practical workflow:

1. Mark the file as `DELETING`.
2. Schedule object deletion.
3. Delete the object.
4. Mark the metadata record as `DELETED`.
5. Retry failed object deletion operations.

This avoids marking a file as fully deleted when the object still exists.

For recovery, you might use a soft-delete period before permanently deleting the object.

## **Security and reliability**

| Risk                     | Protection                           |
| ------------------------ | ------------------------------------ |
| Unauthorized download    | Access-control checks                |
| Malicious file upload    | File scanning and content validation |
| Upload interruption      | Multipart and resumable uploads      |
| Incomplete uploads       | Expiration and cleanup jobs          |
| Storage failure          | Replication and backups              |
| URL theft                | Short-lived presigned URLs           |
| Data exposure            | Encryption at rest and in transit    |
| Excessive upload traffic | Rate limits and quotas               |
| Corrupted chunks         | Checksums and integrity verification |

Do not trust the filename extension alone to identify file content. Validate the actual content and enforce allowed file types.

## **Interview questions with answers**

**Why use object storage instead of a relational database for files?**

Object storage is designed for large-scale file storage. It separates file content from structured metadata and scales more efficiently for this workload.

**What is multipart upload?**

It divides a large file into smaller parts, uploads them independently, and combines them into the final object.

**What is a resumable upload?**

An upload process that continues from successfully uploaded parts instead of restarting the entire file transfer.

**What is a presigned URL?**

A temporary, signed URL that grants permission to perform a specific operation on an object.

**Why upload directly to object storage?**

It reduces backend bandwidth and processing load.

**What is a CDN?**

A distributed network of servers that caches and delivers content closer to users.

**How do you protect private files?**

Authenticate users, verify ownership or permissions, and issue short-lived authorized download URLs.

**How do you prevent incomplete uploads from consuming storage forever?**

Track upload sessions and configure expiration and cleanup for abandoned multipart uploads.

**Why are checksums useful?**

They help detect corrupted or incomplete data during file transfer.

**Why is deleting a file across the database and object storage difficult?**

They are separate systems without one shared atomic transaction. Use a recoverable workflow with retries and explicit deletion states.

## **Design an Employee Management System**

This design brings together the concepts we have studied.

Imagine a company with thousands of employees. HR teams need a centralized application to manage employee records, departments, roles, and leave requests.

We will design a production-oriented system with a Vue frontend and a backend API.

## **Understand the requirements**

### **Functional requirements**

The system should support:

- Employee registration.
- Employee profile management.
- Employee search and filtering.
- Department management.
- Role-based access control.
- Leave application and approval.
- Employee status management.
- Audit history.
- Pagination and sorting.

### **User roles**

| Role       | Permissions                          |
| ---------- | ------------------------------------ |
| Admin      | Full system access                   |
| HR Manager | Manage employees and departments     |
| Manager    | View team details and approve leave  |
| Employee   | View own profile and apply for leave |

### **Non-functional requirements**

- Secure employee information.
- High availability.
- Fast search and page loading.
- Data consistency.
- Scalable architecture.
- Reliable audit history.
- Maintainable frontend and backend.

### **Define the scope**

Assume:

- 50,000 employees.
- 2,000 HR and manager users.
- Employees access their own profiles.
- HR users manage employee records.
- Managers approve leave for their teams.
- Payroll is outside the scope.

## **Estimate the scale**

Assume 10,000 daily active users.

Each user generates 30 API requests per day.

10,000 * 30 = 300,000

Daily API requests: 300,000.

Average requests per second:

300,000/86,400 ~= 3.47

Assume a peak multiplier of 5.

3.47 * 5 ~= 17.35

Approximately 18 requests per second at peak.

This is a moderate workload. We do not need an unnecessarily complex distributed architecture at the beginning.

## **Choose the architecture**

For this system, start with a modular monolith.

What does that mean?

- One deployable backend application.
- Internally separated modules.
- Shared database.
- Clear boundaries between business responsibilities.

Why not microservices immediately?

Because the expected scale does not justify the extra network communication, deployment complexity, and distributed failure handling.

We can split modules into independent services later if the requirements demand it.

## **High-level architecture**

**Vue 3 Frontend**

Admin dashboard, HR dashboard, employee portal

HTTPS / REST APIs

**Load Balancer**

**Backend Application**

Authentication and authorization

Employee Module

Department Module

Leave Module

Audit Module

**PostgreSQL**

Persistent data

**Redis**

Frequently accessed data

**Background Worker and Message Queue**

Email notifications and other asynchronous tasks

## **Design the database**

We need several related tables.

### **Employees**

| Column        | Type    |
| ------------- | ------- |
| employee_id   | BIGINT  |
| first_name    | VARCHAR |
| last_name     | VARCHAR |
| email         | VARCHAR |
| department_id | BIGINT  |
| manager_id    | BIGINT  |
| joining_date  | DATE    |
| status        | VARCHAR |

### **Departments**

| Column          | Type    |
| --------------- | ------- |
| department_id   | BIGINT  |
| department_name | VARCHAR |
| description     | TEXT    |

### **Users**

| Column        | Type    |
| ------------- | ------- |
| user_id       | BIGINT  |
| employee_id   | BIGINT  |
| username      | VARCHAR |
| password_hash | VARCHAR |
| status        | VARCHAR |

### **Roles**

| Column    | Type    |
| --------- | ------- |
| role_id   | BIGINT  |
| role_name | VARCHAR |

### **User Roles**

| Column  | Type   |
| ------- | ------ |
| user_id | BIGINT |
| role_id | BIGINT |

### **Leave Requests**

| Column      | Type    |
| ----------- | ------- |
| leave_id    | BIGINT  |
| employee_id | BIGINT  |
| start_date  | DATE    |
| end_date    | DATE    |
| reason      | TEXT    |
| status      | VARCHAR |
| approved_by | BIGINT  |

### **Audit Logs**

| Column      | Type      |
| ----------- | --------- |
| audit_id    | BIGINT    |
| user_id     | BIGINT    |
| action      | VARCHAR   |
| entity_type | VARCHAR   |
| entity_id   | BIGINT    |
| created_at  | TIMESTAMP |

### **Understand the relationships**

```
Department
    |
    | One-to-Many
    |
 Employees
    |
    | One-to-One or One-to-Zero-or-One
    |
   Users
    |
    | Many-to-Many
    |
   Roles
```

An employee belongs to a department. A user account is associated with an employee. Users can have multiple roles.

An employee can also manage other employees through `manager_id`, which references another employee.

## **Design the APIs**

### **Employee APIs**

| Method | Endpoint             | Purpose                       |
| ------ | -------------------- | ----------------------------- |
| POST   | `/api/employees`     | Create employee               |
| GET    | `/api/employees`     | List employees                |
| GET    | `/api/employees/:id` | Get employee                  |
| PATCH  | `/api/employees/:id` | Update employee fields        |
| DELETE | `/api/employees/:id` | Deactivate or delete employee |

### **Search employees**

```
GET /api/employees?page=1&limit=20&department=Engineering&status=ACTIVE
```

Response:

```
{
  "data": [
    {
      "employeeId": 101,
      "name": "Arun Kumar",
      "department": "Engineering",
      "status": "ACTIVE"
    }
  ],
  "page": 1,
  "limit": 20,
  "total": 120
}
```

### **Leave APIs**

| Method | Endpoint                  | Purpose             |
| ------ | ------------------------- | ------------------- |
| POST   | `/api/leaves`             | Apply for leave     |
| GET    | `/api/leaves`             | List leave requests |
| GET    | `/api/leaves/:id`         | View leave request  |
| PATCH  | `/api/leaves/:id/approve` | Approve request     |
| PATCH  | `/api/leaves/:id/reject`  | Reject request      |

The backend must verify the user's permissions for every operation.

## **Understand the frontend architecture**

Since this system uses Vue 3, organize the frontend by feature.

```
src/
|
|-- components/
|   |-- common/
|   |-- employee/
|   |-- department/
|
|-- views/
|   |-- LoginView.vue
|   |-- DashboardView.vue
|   |-- EmployeeListView.vue
|   |-- EmployeeDetailsView.vue
|   |-- LeaveRequestsView.vue
|
|-- services/
|   |-- employeeService.ts
|   |-- departmentService.ts
|   |-- leaveService.ts
|
|-- stores/
|   |-- authStore.ts
|   |-- employeeStore.ts
|
|-- router/
|   |-- index.ts
|
|-- types/
|   |-- employee.ts
|   |-- department.ts
|
|-- App.vue
```

### **Component responsibilities**

| Component           | Responsibility            |
| ------------------- | ------------------------- |
| EmployeeListView    | Displays employee records |
| EmployeeForm        | Adds and edits employees  |
| EmployeeDetailsView | Displays employee details |
| DepartmentList      | Displays departments      |
| LeaveRequestsView   | Handles leave requests    |
| DashboardView       | Shows summary information |

### **Why separate services from components?**

Consider this API call:

```
// employeeService.ts

export async function getEmployees() {
  const response = await fetch("/api/employees");

  if (!response.ok) {
    throw new Error("Failed to fetch employees");
  }

  return response.json();
}
```

The component calls the service:

```
<script setup lang="ts">
import { onMounted, ref } from "vue";
import { getEmployees } from "../services/employeeService";

const employees = ref([]);

onMounted(async () => {
  employees.value = await getEmployees();
});
</script>
```

Benefits:

- Components focus on UI.
- Services handle API communication.
- API logic is reusable.
- Testing becomes easier.
- Future API changes require fewer component modifications.

This is separation of concerns.

## **Design authentication and authorization**

Authentication answers:

"Who are you?"

Authorization answers:

"What are you allowed to do?"

Example:

Arun logs in.

1. Backend verifies his credentials.
2. Backend establishes an authenticated session or issues a token.
3. Frontend accesses protected APIs.
4. Backend checks Arun's permissions.
5. Backend allows or rejects the operation.

Example permissions:

| Action             | Admin | HR  | Manager   | Employee    |
| ------------------ | ----- | --- | --------- | ----------- |
| Create employee    | Yes   | Yes | No        | No          |
| Edit employee      | Yes   | Yes | Team only | Own profile |
| View all employees | Yes   | Yes | No        | No          |
| Approve leave      | Yes   | No  | Team only | No          |
| Apply for leave    | Yes   | Yes | Yes       | Yes         |

Frontend route guards improve navigation and user experience. They are not security boundaries. The backend must enforce authorization independently.

## **Handle caching and performance**

Consider the department list.

It changes infrequently but is accessed frequently.

This is a good candidate for caching.

```
GET /api/departments
       |
       v
   Check Redis
       |
       |---- Cache hit → Return data
       |
       |---- Cache miss
                  |
                  v
              PostgreSQL
                  |
                  v
              Update Redis
                  |
                  v
              Return data
```

Employee records require more care because HR users update them frequently.

Use:

- Pagination.
- Database indexes on frequently filtered columns.
- Search optimization.
- Appropriate caching for read-heavy data.
- Cache invalidation after updates.

Do not cache every employee record automatically. Consider access patterns and data freshness requirements.

## **Handle employee updates reliably**

Suppose an HR manager updates an employee's department.

The operation involves:

1. Verify the HR manager's permissions.
2. Validate the new department.
3. Update the employee record.
4. Write an audit record.
5. Invalidate relevant cached data.
6. Trigger any required notifications.

The employee update and audit record should be committed in one database transaction when they share the same database.

If a notification must be published reliably, use a transactional outbox rather than relying on a separate database write followed by a queue publish.

## **Handle leave approval**

Suppose an employee applies for leave.

The system creates a leave request with status `PENDING`.

The manager approves it.

The backend should:

- Verify the manager has authority over the employee.
- Check the request is still pending.
- Update the status.
- Record who approved it.
- Record the approval timestamp.
- Trigger a notification.

Use a database transaction to protect related changes.

For concurrent approval attempts, use conditional updates or suitable locking so two managers do not process the same pending request independently.

## **Scale the system**

At 50,000 employees, a modular monolith with PostgreSQL might be sufficient.

If the application grows:

| Problem                       | Solution                       |
| ----------------------------- | ------------------------------ |
| More API traffic              | Horizontal backend scaling     |
| Slow employee searches        | Indexes and query optimization |
| Repeated department reads     | Redis caching                  |
| Database read pressure        | Read replicas                  |
| Slow email sending            | Background workers             |
| Large audit history           | Partition audit data           |
| Growing deployment complexity | Consider service extraction    |

A key point: scaling decisions should respond to measured bottlenecks, not assumptions.

## **Reliability and monitoring**

Monitor:

- API response time.
- HTTP error rates.
- Database query latency.
- Cache hit rate.
- Queue depth.
- Background worker failures.
- Authentication failures.
- Employee update failures.

Also maintain:

- Database backups.
- Recovery procedures.
- Audit logs.
- Health checks.
- Alerting.
- Secure secrets management.

## **Interview questions with answers**

**Why choose a modular monolith for this system?**

It keeps deployment and operations simple while preserving clear internal module boundaries. The expected workload does not require microservices initially.

**Why use PostgreSQL?**

Employee records have structured relationships and require transactions, constraints, and consistent updates.

**Why use Redis?**

It reduces repeated database reads for frequently accessed data, such as department lists and dashboard summaries.

**Why maintain audit logs?**

They provide a history of sensitive operations, including who changed an employee record and when.

**Why should authorization happen on the backend?**

Frontend checks can be bypassed. The backend controls access to actual data and operations.

**Why use background workers for notifications?**

Sending emails should not delay employee updates or leave approvals.

**How would you prevent two managers from approving the same leave request?**

Use a conditional database update that succeeds only when the request remains pending, or use appropriate transaction locking.

**When would you migrate to microservices?**

When independent scaling, deployment, ownership, or reliability requirements justify the added distributed-system complexity.


# **Comprehensive Assessment**

## **Software engineering fundamentals**

### **Question 1. What happens during the software development lifecycle?**

**Answer:**

The Software Development Life Cycle (SDLC) follows these stages:

1. Requirements gathering: Understand what users and the business need.
2. Planning: Estimate time, resources, cost, and risks.
3. Design: Define architecture, APIs, database structures, and components.
4. Development: Write and integrate code.
5. Testing: Verify functionality, performance, security, and reliability.
6. Deployment: Release the application.
7. Maintenance: Fix defects, monitor the system, and deliver improvements.

Example: For an employee management application, requirements define employee creation and leave approval. Design defines the database and APIs. Development implements them. Testing verifies the workflows before release.

### **Question 2. What is the difference between Agile and Waterfall?**

| Agile                                      | Waterfall                                  |
| ------------------------------------------ | ------------------------------------------ |
| Iterative development                      | Sequential development                     |
| Frequent releases                          | Usually later-stage delivery               |
| Adapts to changing requirements            | Changes are harder to accommodate          |
| Continuous feedback                        | Feedback often comes at defined milestones |
| Work is divided into sprints or iterations | Work follows planned phases                |

Agile suits products with evolving requirements. Waterfall suits projects with stable requirements and strict phase-based delivery.

### **Question 3. What is the difference between Scrum and Agile?**

**Answer:**

Agile is a set of values and principles for iterative software development.

Scrum is a framework used to apply Agile principles.

Scrum defines:

- Accountabilities: Product Owner, Scrum Master, Developers.
- Events: Sprint Planning, Daily Scrum, Sprint Review, Sprint Retrospective.
- Artifacts: Product Backlog, Sprint Backlog, Increment.

### **Question 4. What makes a good user story?**

**Answer:**

A user story describes a feature from the user's perspective.

Example:

> As an HR manager, I want to view employee records so I can manage employee information.

Acceptance criteria define when the story is complete:

- HR managers can view employee details.
- Unauthorized users cannot access restricted records.
- The application displays an error when the employee does not exist.

A user story describes the need. Acceptance criteria define expected behavior.

## **Architecture and API design**

### **Question 5. What is the difference between a monolithic and microservices architecture?**

**Answer:**

A monolithic application packages multiple application modules into one deployable unit.

A microservices architecture separates functionality into independently deployable services.

| Monolith                                       | Microservices                                |
| ---------------------------------------------- | -------------------------------------------- |
| One deployable application                     | Multiple deployable services                 |
| Simpler initial development                    | More distributed complexity                  |
| Often easier local debugging                   | Requires distributed tracing and monitoring  |
| Modules typically share a process              | Services communicate over network boundaries |
| Scaling often applies to the whole application | Services can scale independently             |

For a small employee management system, a modular monolith is often a sensible starting point. Microservices introduce operational complexity and are not automatically better.

### **Question 6. What is dependency injection?**

**Answer:**

Dependency injection means providing an object with the dependencies it needs instead of making it create those dependencies itself.

Example:

```
class EmployeeService {
  constructor(private employeeRepository: EmployeeRepository) {}

  getEmployees() {
    return this.employeeRepository.findAll();
  }
}
```

`EmployeeService` receives `EmployeeRepository` through its constructor.

Benefits:

- Easier unit testing.
- Lower coupling.
- Easier replacement of implementations.
- Better separation of responsibilities.

### **Question 7. What is the difference between PUT and PATCH?**

**Answer:**

- PUT generally replaces the target resource representation.
- PATCH applies partial modifications.

Example:

```
PUT /employees/101
```

```
{
  "name": "Ravi",
  "department": "Engineering",
  "email": "ravi@example.com"
}
```

A PATCH request might update only the department:

```
PATCH /employees/101
```

```
{
  "department": "Finance"
}
```

PUT is defined as idempotent. PATCH is not inherently idempotent, although an individual PATCH operation can be designed to be idempotent.

### **Question 8. What is idempotency, and why does it matter?**

**Answer:**

An operation is idempotent when repeating the same operation produces the same intended result as performing it once.

For example:

```
PUT /employees/101
```

Setting an employee's department to Finance repeatedly leaves the employee in Finance.

Idempotency matters when:

- Network requests time out.
- Clients retry failed requests.
- Message queues deliver duplicate messages.
- Payment or notification operations must avoid duplicate processing.

For operations such as payment creation, an idempotency key helps prevent duplicate transactions.

### **Question 9. How would you design pagination for an employee API?**

**Answer:**

For smaller datasets, use offset pagination:

```
GET /employees?page=2&limit=20
```

Example response:

```
{
  "data": [],
  "page": 2,
  "limit": 20,
  "total": 250
}
```

For large or frequently changing datasets, cursor pagination is often more efficient:

```
GET /employees?limit=20&cursor=eyJpZCI6MTAwfQ
```

Cursor pagination avoids some of the performance and consistency problems associated with large offsets.

## **Database and scalability**

### **Question 10. Why do we normalize database tables?**

**Answer:**

Normalization reduces duplicate data and prevents update anomalies.

Consider this poorly designed table:

| Employee | Department  | Manager |
| -------- | ----------- | ------- |
| Ravi     | Engineering | Kumar   |
| Priya    | Engineering | Kumar   |
| Arun     | Finance     | Meera   |

Department and manager information repeats.

A normalized design separates employees and departments:

```
Employees
---------
id
name
department_id

Departments
-----------
id
department_name
manager_id
```

The employee table references the department using a foreign key.

### **Question 11. What is an index? What is its disadvantage?**

**Answer:**

An index helps a database locate rows without scanning the entire table.

Example:

```
CREATE INDEX idx_employee_email
ON Employees(email);
```

This helps queries such as:

```
SELECT *
FROM Employees
WHERE email = 'ravi@example.com';
```

Disadvantages:

- Requires additional storage.
- Slows down inserts, updates, and deletes because indexes need maintenance.
- Too many indexes increase database maintenance costs.

Create indexes based on actual query patterns.

### **Question 12. How would you scale an application receiving 100,000 requests per second?**

**Answer:**

First, identify the workload and bottlenecks. Then consider:

- Load balancers to distribute traffic.
- Horizontal application scaling.
- CDN caching for static content.
- Redis for frequently accessed data.
- Database indexes and query optimization.
- Read replicas for read-heavy workloads.
- Partitioning or sharding if database capacity requires it.
- Message queues for asynchronous work.
- Rate limiting to protect services.

There is no single architecture that solves every workload. Measure first, then scale the bottleneck.

### **Question 13. What is the difference between replication and sharding?**

**Answer:**

Replication copies data across multiple database servers.

Example:

```
Primary Database
      |
  Replication
   /       \
Replica 1  Replica 2
```

It helps improve read capacity and availability.

Sharding divides data across multiple database servers.

Example:

```
Employees 1–1000     → Shard 1
Employees 1001–2000  → Shard 2
Employees 2001–3000  → Shard 3
```

It helps distribute storage and query workload.

Replication copies data. Sharding partitions data.

## **Distributed systems and reliability**

### **Question 14. What is the CAP theorem?**

**Answer:**

CAP describes three properties of distributed data systems:

- Consistency: Reads reflect the latest successful write according to the system's consistency guarantee.
- Availability: Every request to a non-failing node receives a response.
- Partition tolerance: The system continues operating despite network communication failures between nodes.

During a network partition, a distributed system must trade off consistency and availability for the affected operations.

CAP does not mean every system simply chooses two properties under all conditions. Network partitions are the key condition.

### **Question 15. What is a circuit breaker?**

**Answer:**

A circuit breaker prevents repeated calls to a failing service.

It has three common states:

- Closed: Requests flow normally.
- Open: Requests are rejected temporarily.
- Half-open: A limited number of test requests check whether the service has recovered.

Example:

An employee application calls a notification service. If the notification service repeatedly fails, the circuit breaker temporarily stops requests. Employee management operations continue without waiting for every failed notification call.

### **Question 16. What is a dead-letter queue?**

**Answer:**

A dead-letter queue (DLQ) stores messages that fail processing after the configured retry policy.

Example:

```
Message Queue
     |
   Worker
     |
 Processing fails
     |
 Retry with backoff
     |
 Still failing
     |
Dead-Letter Queue
```

A DLQ helps engineers investigate failed messages without repeatedly blocking normal processing.

### **Question 17. How do you achieve reliable database updates and message publication?**

**Answer:**

Use the transactional outbox pattern.

Suppose an employee's department changes. The application must:

1. Update the employee record.
2. Record an event for notification.

If the database update succeeds but publishing the message fails, the two systems become inconsistent.

With an outbox:

- Update the employee record.
- Insert an event into an outbox table.
- Commit both operations in one database transaction.
- A background worker publishes pending outbox events.
- Mark successfully published events as processed.

The worker and consumers must handle duplicate processing safely.

## **Security and observability**

### **Question 18. What is the difference between authentication and authorization?**

**Answer:**

Authentication answers: Who are you?

Authorization answers: What are you allowed to do?

Example:

- An employee logs in with valid credentials. Authentication succeeds.
- The employee tries to access HR salary records. Authorization checks whether the employee has permission.

Authorization must be enforced on the backend. Hiding a button in Vue is not a security control.

### **Question 19. What is the difference between logging, monitoring, and tracing?**

**Answer:**

| Concept    | Purpose                          | Example                   |
| ---------- | -------------------------------- | ------------------------- |
| Logging    | Records events                   | Employee update failed    |
| Monitoring | Tracks system health             | API error rate increased  |
| Tracing    | Tracks a request across services | Frontend → API → database |

Together, they support observability.

### **Question 20. What is the difference between SLI, SLO, and SLA?**

**Answer:**

- SLI: A measured service indicator, such as successful request percentage.
- SLO: An internal or agreed target, such as 99.9% successful requests.
- SLA: A formal service agreement with users or customers, often including consequences for missing targets.

An SLO is a target. An SLI is the measurement. An SLA is the agreement.

## **System design scenarios**

These scenarios test whether you can apply the concepts rather than only define them.

### **Scenario 1. Design an employee management system**

**Requirements:**

- HR creates and updates employee records.
- Managers approve leave requests.
- Employees view their own details.
- All sensitive changes are audited.

**Suggested architecture:**

```
Vue 3 Frontend
      |
   REST API
      |
Backend Application
      |
  -------------------------
  |          |            |
Employee   Leave        Auth
Module     Module       Module
  |          |            |
  -------- PostgreSQL ----
             |
           Redis
             |
       Background Worker
             |
        Notification
```

**Key decisions:**

- Use PostgreSQL for relational employee data.
- Use role-based access control.
- Enforce authorization in the backend.
- Store audit records for sensitive operations.
- Use transactions for employee updates and audit records.
- Use background jobs for notifications.
- Use pagination and indexes for employee searches.

### **Scenario 2. A notification service is sending duplicate messages. How do you fix it?**

**Answer:**

Investigate the source of duplication:

- Queue redelivery.
- Worker crashes after sending but before acknowledging.
- Missing idempotency checks.
- Duplicate event publication.
- Retry configuration.

Then implement:

1. A unique notification or event ID.
2. An idempotency record in persistent storage.
3. Safe consumer-side duplicate detection.
4. Provider idempotency keys when supported.
5. Retry limits and a DLQ.
6. Metrics for duplicate processing and delivery failures.

Do not assume the queue guarantees exactly-once delivery.

### **Scenario 3. Your API response time increases from 100 ms to 2 seconds. What do you do?**

**Answer:**

Do not immediately add servers.

Investigate:

- API latency percentiles.
- Database query duration.
- Slow SQL queries and missing indexes.
- Cache hit rate.
- External service latency.
- CPU and memory usage.
- Network latency.
- Recent deployments.

Use logs, metrics, and distributed traces to locate the bottleneck.

Then fix the specific issue. For example, add an index if a query performs an expensive table scan, or introduce caching if repeated reads dominate the workload.

### **Scenario 4. Two managers approve the same leave request at the same time. How do you prevent it?**

**Answer:**

Use a conditional database update:

```
UPDATE LeaveRequests
SET status = 'APPROVED',
    approved_by = 501
WHERE id = 9001
  AND status = 'PENDING';
```

Check the affected row count.

- One manager updates the pending request.
- The other manager's update affects zero rows.
- The application reports that the request has already been processed.

This prevents both managers from successfully approving the same pending request.

### **Scenario 5. A chat application must support offline users. How would you design it?**

**Answer:**

- Persist messages in a database.
- Use WebSockets for real-time delivery.
- Assign sequence numbers within each conversation.
- Track user delivery or read status where required.
- Store undelivered messages durably.
- Deliver pending messages when users reconnect.
- Use message IDs to prevent duplicate processing.
- Use a message broker to distribute messages across application servers.

Do not rely only on WebSocket connections or ephemeral pub/sub for message durability.
