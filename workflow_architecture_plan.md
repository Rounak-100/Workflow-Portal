# Workflow Automation Platform --- Architecture Plan

## 1. Objective

Build a workflow platform where administrators design and publish
workflows in **Workflow Studio**, while employees use the existing
**Optimas** application to start requests, complete tasks and track
progress.

## 2. Architecture

``` mermaid
flowchart TB
    subgraph ADMIN["Admin / Design-time"]
        SUI["Workflow Studio UI"]
        SBE["Workflow Studio Backend"]
        SUI -->|"Studio APIs"| SBE
    end

    subgraph SHARED["Workflow Platform"]
        REG[("Workflow Registry\nMetadata • Form schemas • Versions")]
        CAM["Camunda 7\nBPMN execution engine"]
    end

    subgraph EMP["Employee / Runtime"]
        OUI["Optimas UI"]
        OBE["Optimas Backend / Workflow Service"]
        OUI -->|"Runtime APIs"| OBE
    end

    SBE -->|"Deploy BPMN"| CAM
    SBE -->|"Publish configuration"| REG
    OBE -->|"Read published configuration"| REG
    OBE <-->|"REST APIs: start processes • tasks • status"| CAM

    OBE <-->|"Approved APIs / data access"| ENT["Enterprise Systems\nEmployee • HR • Business data"]
```

## 3. Component responsibilities

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  **Workflow Studio UI**              Separate admin interface for BPMN
                                      design, form design, data sources,
                                      assignments and publishing.

  **Workflow Studio Backend**         Saves and validates designs,
                                      manages versions, deploys BPMN to
                                      Camunda and publishes
                                      configuration.

  **Workflow Registry**               Stores published workflow metadata,
                                      form schemas, configuration and
                                      version information.

  **Optimas UI**                      Existing employee interface,
                                      extended with workflow discovery,
                                      dynamic forms, My Tasks and request
                                      tracking.

  **Optimas Backend / Workflow        Reads published configurations,
  Service**                           validates submissions, starts
                                      processes, manages tasks and
                                      integrates with enterprise systems.

  **Camunda 7**                       Executes BPMN processes and manages
                                      process instances and runtime user
                                      tasks.

  **Enterprise Systems**              Provide authorised employee, HR and
                                      business data through approved APIs
                                      or integrations.
  -----------------------------------------------------------------------

## 4. End-to-end flow

1.  Admin designs BPMN and forms in Workflow Studio.
2.  Workflow Studio Backend validates and deploys the BPMN to Camunda.
3.  It publishes the workflow metadata and form schema to the Workflow
    Registry.
4.  Optimas Backend retrieves published workflows and form schemas from
    the Registry.
5.  Optimas UI displays the workflows and renders forms dynamically.
6.  Employee submits a form; Optimas Backend validates the data and
    starts the process in Camunda.
7.  Optimas Backend retrieves and manages Camunda tasks, while Optimas
    UI displays task and request status.

## 5. Deployment model

  -----------------------------------------------------------------------
  Deployable component                Deployment
  ----------------------------------- -----------------------------------
  Workflow Studio UI                  Separate frontend deployment

  Workflow Studio Backend             Separate backend deployment

  Optimas UI                          Existing frontend, updated with
                                      workflow screens and dynamic form
                                      renderer

  Optimas Backend                     Existing backend, extended with
                                      Workflow Service/runtime APIs

  Camunda 7                           Independent deployment; reuse the
                                      existing server if available

  Workflow Registry                   Dedicated logical database/schema;
                                      can initially use an existing
                                      PostgreSQL server
  -----------------------------------------------------------------------

## 6. Key architecture rules

-   **Separate ownership:** Studio owns workflow authoring and
    publication; Optimas owns employee-facing runtime operations.
-   **No runtime dependency on Studio:** Optimas reads published
    configuration from the Registry, not from Studio APIs on every
    employee request.
-   **Versioning:** Preserve the published form/configuration version
    used by each running process.
-   **Publish only after deployment:** A workflow becomes available to
    employees only after BPMN deployment and configuration publication
    both succeed.
-   **Security:** Use company SSO, role-based access, task authorization
    and protected service-to-service communication.
-   **Data access:** Do not let browser clients access company databases
    directly. Use approved backend APIs or controlled integrations.
-   **Camunda data:** Use Camunda APIs; never write directly to
    Camunda's internal database tables.

## 7. Target outcome

**Two independent applications + one workflow engine + one published
configuration repository.**

Workflow Studio is the admin/design-time platform. Optimas is the
employee/runtime platform. Camunda executes the processes, and the
Workflow Registry makes published workflow configurations available
independently of Workflow Studio.
