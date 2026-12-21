# Smart Project Milestone Management System (SPMMS)

A centralized web-based Agile Scrum project management system designed to streamline software project coordination, manage development activities, monitor project milestones, and support data-driven project decision-making.

## Overview

The **Smart Project Milestone Management System (SPMMS)** is a web-based project management application proposed for Universiti Malaysia Terengganu (UMT)'s Digital Ecosystem Center.

The system aims to address the challenges of fragmented project management practices by providing a centralized platform for managing software development projects throughout the Software Development Life Cycle (SDLC).

Built around Agile Scrum principles, SPMMS provides dedicated functionalities for project management, product backlog refinement, sprint scheduling, task management, team assignments, and document management.

Beyond conventional project management functionalities, the system incorporates project analytics and an external risk prediction service to support project monitoring, performance evaluation, and informed decision-making.

## Key Features

### 1. Project Management
- Create, update, archive, and manage software development projects.
- Maintain project information, schedules, and project status.
- Monitor ongoing projects through a centralized dashboard.

### 2. Product Backlog Management
- Create and manage product backlog items and user stories.
- Maintain acceptance criteria, priorities, and story points.
- Support backlog refinement by Product Owners and Developers.
- Record approval and rejection feedback.

### 3. Sprint Management
- Create, update, and manage project sprints.
- Organize sprint activities using a Scrum board.
- Associate backlog items and tasks with their respective sprints.
- Record sprint reviews and retrospective outcomes.

### 4. Task Management
- Create and manage development tasks.
- Assign tasks to developers.
- Track task status and development progress.
- Maintain planned and actual task schedules.

### 5. Team and Assignment Management
- Assign team members to software projects.
- Manage developer assignments at the task level.
- Support role-based access for different project stakeholders.

### 6. Document Management
- Upload and manage project-related documents.
- Associate documents with specific projects and backlog items.
- Maintain centralized access to project documentation.

### 7. Project Analytics
Provide project performance insights through key performance indicators (KPIs) and interactive visualizations.

**Key Performance Indicators:**
- Average Sprint Velocity
- Sprint Success Rate
- Cycle Time
- Rejection Rate

**Analytical Visualizations:**
- Team Velocity Chart
- Sprint Burndown Chart
- Approval Rate Chart
- Rework Trends Chart

### 8. Project Risk Prediction
Integrates with an external Flask-based REST API to provide project risk prediction services.

The integration extends the system's project monitoring capabilities by incorporating risk-related insights into project management activities.

### 9. Automated Email Notifications
Integrates with the Gmail API to support automated email notifications and project-related communication.

## System Architecture

SPMMS adopts a four-layer Model-View-Controller (MVC) architecture, separating application responsibilities into distinct layers to improve modularity, maintainability, and overall system organization. The following diagram illustrates the system's architecture and the interactions between its layers.

![Architecture Diagram](screenshots/SPMMSArchitectralDiagram.drawio%20.png)

| Layer | Responsibility |
|---|---|
| Presentation | JSP, HTML, CSS and JavaScript interfaces |
| Controller | Java Servlets for HTTP request handling, validation and application flow |
| Business Logic | Service classes for business rules and application operations |
| Data Access | DAO classes and JavaBeans for data management and database interaction |

The application uses a modular structure to separate presentation, request handling, business logic, and database operations.


## Application Interfaces

The following screenshots showcase the user interfaces of SPMMS, demonstrating its role-based dashboards and core functionalities for managing Agile Scrum projects, from project planning and backlog refinement to sprint execution and performance monitoring.

### 1. Role-Based Dashboards

SPMMS provides dedicated dashboards for different Scrum team roles, displaying relevant project information, activities, and functionalities according to each user's responsibilities.

**Project Manager Dashboard**

Provides an overview of project activities and progress, enabling project managers to monitor ongoing projects and access project management functionalities.

![SPMMS Project Manager Dashboard](screenshots/Project%20Manager%20Dashboard.png)

**Product Owner Dashboard**

Presents relevant project and backlog information, supporting the Product Owner in managing product requirements and overseeing backlog-related activities.

![SPMMS Product Owner Dashboard](screenshots/Product%20Owner%20Dashboard.png)

**Scrum Master Dashboard**

Displays information relevant to sprint activities and team progress, supporting the Scrum Master in monitoring Scrum practices and coordinating development activities.

![SPMMS Scrum Master Dashboard](screenshots/Scrum%20Master%20Dashboard.png)

**Developer Dashboard**

Provides developers with access to their assigned tasks and relevant project activities, helping them monitor their development responsibilities.

![SPMMS Developer Dashboard](screenshots/Developer%20Dashboard.png)

### 2. Project Management and Risk Prediction

The project management module allows users to manage project information and monitor project details.

![Project Management](screenshots/Project%20Dashboard.png)

The system also integrates a Python Flask REST API to expose the machine learning model, allowing SPMMS to obtain project risk predictions.

### 3. Product Backlog Management

The product backlog management module supports the creation, organisation, and refinement of product backlog items. It enables the Product Owner to manage project requirements and user stories throughout the development process.

![Product Backlog Management](screenshots/Backlog%20Module%20UI.png)

### 4. Project and Team Assignment

The assignment module facilitates the allocation of team members to projects based on their roles and responsibilities, supporting effective Scrum team organisation.

![Project and Team Assignment](screenshots/TeamAssignment.png)

### 5. Sprint and Task Scheduling

The sprint scheduling module supports sprint planning by organising development activities within defined sprint periods. It allows the Scrum team to coordinate scheduled work and manage sprint-related tasks.

![Sprint Scheduling](screenshots/Sprint%20UI.png)

### 6. Document Management

The document management module provides a centralised interface for handling project-related documents, allowing users to organise and access relevant project documentation.

![Document Management](screenshots/Project%20Dashboard.png)

### 7. Project Analytics

The project analytics module provides visual insights into project progress and team performance through analytical charts and metrics.

**Project Analytics – Overview**

Presents project performance indicators and analytical visualisations to help users evaluate overall project progress.

![Project Analytics Overview](screenshots/Analytics%201.png)

**Project Analytics – Detailed Metrics**

Provides additional analytical visualisations for monitoring sprint performance, team velocity, and other project-related metrics.

![Project Analytics Detailed Metrics](screenshots/Analytics%202.png)

### 8. Profile Management

The profile management module allows users to view and update their personal account information, maintaining their user details within the system.

![Profile Management](screenshots/Profile.png)


## Database Design

The Entity Relationship Diagram (ERD) illustrates the database structure of SPMMS, including its entities, attributes, primary keys, foreign keys, and relationships.

![SPMMS Entity Relationship Diagram](screenshots/SPMMSERD.png)

## Technology Stack

# Smart Project Milestone Management System (SPMMS)

## Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Java |
| Server-side Rendering | JavaServer Pages (JSP) |
| Web Controller | Java Servlets |
| Frontend | HTML, CSS, JavaScript, Bootstrap |
| Data Representation | JavaBeans |
| Database Access | Data Access Object (DAO) |
| Database | MySQL |
| Application Server | Apache Tomcat |
| External API | Gmail API |
| Risk Prediction Service | Python Flask REST API |
| Architecture | Four-layer MVC |

## Machine Learning Integration

SPMMS integrates a Python Flask REST API to expose the machine learning model to the system. This allows SPMMS to communicate with the model through API requests and obtain project risk predictions.

## External API Integration

- **Gmail API:** Used to support automated email notifications within the system.

## Development Methodology

The project follows the Agile Scrum methodology, emphasizing iterative development, structured sprint planning, continuous progress monitoring, and collaboration between project stakeholders.

The system supports four primary user roles:

- **Project Manager** – Manages projects, project assignments, and project-level activities.
- **Product Owner** – Maintains product backlogs, user stories, priorities, and backlog documentation.
- **Scrum Master** – Organizes sprints, manages tasks, and coordinates developer assignments.
- **Developer** – Creates and updates backlog items and manages assigned task progress.

## Project Scope and Limitations

SPMMS focuses on Agile Scrum project management and project monitoring.

The following functionalities are outside the defined project scope:

- Financial and budget management.
- Native Android and iOS applications.
- Client billing and payment processing.
- Third-party cloud storage integrations.
- Multi-language support.
- Advanced AI capabilities beyond the defined project risk prediction functionality.

## Installation and Setup

### Prerequisites

- JDK 17
- Apache Tomcat
- MySQL Server
- NetBeans IDE or a compatible Java IDE
- Git

### Setup Instructions

1. Clone the repository:

   ```bash
   git clone <repository-url>
   ```

2. Open the project using NetBeans or your preferred Java IDE.

3. Configure the MySQL database connection.

4. Create the required database and import the database schema.

5. Configure Apache Tomcat as the application server.

6. Configure the required API credentials and external service endpoints.

7. Build and deploy the application.

8. Start the Tomcat server and access SPMMS through your browser.

*Additional configuration instructions and environment variables will be documented as the deployment setup is finalized.*

## Project Information

| Information | Details |
|---|---|
| Project | Smart Project Milestone Management System |
| Abbreviation | SPMMS |
| Project Type | Final Year Project |
| Institution | Universiti Malaysia Terengganu |
| Stakeholder | Digital Ecosystem Center |
| Methodology | Agile Scrum |
| Architecture | Four-layer MVC |
| Development Status | Working Prototype |

---

Developed as part of the Bachelor of Computer Science (Software Engineering) with Honours programme at Universiti Malaysia Terengganu.
