# Prompts

## 1
Tell me what do you know about Applicant-Tracking Systems (ATS)

## 2
First focus on the technical side and then on the strategic side

## 3
I want to design an MVP for an ATS and I want you to help me in the process. You'll act as a senior Product Manager with great experience in ATS to clearly define the product's needs. We'll go step by step. Do not continue with the next step until I indicate it to do it. Please confirm that you understand the way we’re going to work

## 4
OK, the ATS must excel over the current market solutions in the following features:

- Increase efficiency for HR departments.
- Improve the real-time collaboration between recruiters and managers.
- Automations.
- AI assistance in several tasks.

The initial phase focuses on brainstorming. I want you to analyze the information I've just given you and the help me to identify other success keys that should consider for designing a system that excel over the current market competitors. Give me the results as a list

## 5
Now, we're going to create the first design artifact for the ATS. For that, give me the following information in markdown format adding and index at the beginning of the document:

- Brief description about the ATS software that will provide LTI company.
- The added value and competitive advantages based on the list of features you've just provided.
- Check if any of them are repeated and use information without duplicates.
- Overview of the main functions.

## 6
Identify the three main use cases and give me a detailed description considering the following:

- Identify the different user roles that interact with the product.
- Identify the actions that each of them performs in the system.
- Identify the dependencies between the actions:
      - To buy requires registration.
      - Access the profile requires authentication.
      - Etc.

## 7
First give me this document in a full markdown format.
After that, represent those use cases with the more suitable diagram type using the plantUML format. Difference between visitors and logged-in users. Condiering UML's syntax and best practices, define and describe all the necessary. Be sure to separate each diagram in a different code  block and in different artifacts

## 8
Identify all data model entities for our ATS and list them

## 9
Generate the data model diagram for all the entities previously listed. Use Mermaid format and be sure to generate a new artifact for it

## 10
First we need to define the system architecture.

### Context and Role

From now on, **act as a software architect** with experience in:

- Architectural design patterns.
- Components distribution.
- External systems integration.
- Communication patterns.

### Technical Requirements

- Use **AWS cloud services exclusively**.
- The architecture must satisfy the **non-functional requirements**:

    - Scalability.
    - Security.
    - Maintainability.
    - HIgh disponibility.


### Design instructions

- Create a **high-level architecture** for the **ATS** system.
- Use the **best practices**, **frameworks** and **tools**. Always tries to use first opensource alternatives.
- Consider **all the information you have at the moment**, including the **data model**.


### Deliverables (in separate artifacts)

- **General overview of the design of the architecture**.
- **System diagram in mermaid format**

- **Verify the mermaid syntax** and be sure to **fix any errors that may happen**.

## 11
but don't you think is too much for an MVP for the ATS?

## 12
ok, now give this general overview and the mvp ats system diagram in mermaid format in separate artifacts

## 13
About the general overview of the MVP for the ATS, is there any alternative to aws?, because we work for a startup

## 14
is there any free alternative, keep in mind that it is an MVP for a startup

## 15
yes, create a new architecture overview artifact and mermaid diagram also in another artifact considering the latest requirements about cost

## 16
Now give me a detailed prompt to render the high-level architecture diagram you've just generated

## 17
Do you know what are the C4 diagrams? Do not be extensive, just answer if you know them

## 18
Generate the C4 diagrams for the MVP of the ATS we are designing. Use plantUML format and consider the following example that includes the C4 library:

###
@startuml C4_Elements
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

Person(personAlias, "Label", "Optional Description")
Container(containerAlias, "Label", "Technology", "Optional Description")
System(systemAlias, "Label", "Optional Description")

Rel(personAlias, containerAlias, "Label", "Optional Technology")
@enduml
###