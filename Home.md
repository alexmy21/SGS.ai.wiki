# SGS.ai - Collaborative Development with DeepSeek Assistance

## Introduction

This project is a development of a Self-Generative System (SGS.ai), inspired by John von Neumann's pioneering concepts of self-reproducing systems. 

The project represents a unique partnership between a human developer and DeepSeek, an AI assistant.

We recorded collaborative development in publications [2, 3] (see References and .PDF directory). 

These publications are highlighting the importance of transparency in documenting such kind of collaborations, emphasizing the verbatim presentation of DeepSeek's contributions to showcase the potential of human-AI interaction in both creative and technical fields. 

The publications [2, 3] aim to stimulate discussions around human-AI collaboration, intellectual property, and the ethical implications of AI in creative domains.

# SGS.ai project

**SGS.ai is an open-source project, and like any open initiative, it thrives on collaboration. Currently, DeepSeek is the sole contributor to SGS.ai. I would be thrilled to see participation from other intellectuals. I am open to any form of collaboration, provided that SGS.ai remains an open-source project.**

## Core principles
### Foundational principles:
- **Globally stateless, content-based identification** for all entities.
- **Immutability** to ensure consistency.
- **Idempotency** for reliable operations.
- **Metadata-driven design** to isolate user customizations.

### Self-Generative:
- The system generates its own updates, optimizations, and extensions based on user needs and AI-driven insights.
- It evolves over time without requiring manual intervention.
### AI-Driven Development:
- AI (e.g., DeepSeek) acts as the "development team," generating code, testing it, and committing it to GitHub.
- Human developers provide high-level ideas, and AI handles the implementation.
### User-Centric:
- Users define their custom resources and workflows through metadata.
- The system respects user metadata and ensures it is never modified during updates.
### Self-Healing:
- The system performs self-diagnostic checks after updates and rolls back if something goes wrong.
- It ensures high availability and reliability.

## General Architecture
### 1. GitHub as the Central Hub 
- Core Repository:
    - Hosts the SGS.ai core code, tests, and documentation.
    - Acts as the single source of truth for the system.
- AI-Generated Code:
    - AI generates code based on user ideas or system requirements.
    - The code is rigorously tested and committed to GitHub.

### 2. Self-Updating Service 
- GitHub Monitoring:
    - A ‘systemd’ service on the user side monitors the SGS.ai GitHub repository for updates.
    - It compares the local commit ID with the latest commit ID on GitHub.
- Upgrade Process:
    - If a new commit is detected, the service:
        - Downloads the latest version of the SGS.ai core.
        - Performs the upgrade while preserving user metadata.
        - Runs self-diagnostic checks.
        - Rolls back if the checks fail.

### 3. Self-Diagnostic and Rollback 
- Diagnostic Checks:
    - After an upgrade, the service runs a series of tests to ensure the system is functioning correctly.
    - Example checks:
        - Verify that Redis and HDF5 are accessible.
        - Test custom processing units.
        - Ensure the core can read and write metadata.
- Rollback Mechanism:
    - If any check fails, the service rolls back to the previous version.
    - The rollback process restores the previous state of the SGS.ai core while preserving user metadata.

### 4. AI Integration 
- Code Generation:
    - AI (e.g., DeepSeek) generates code based on user ideas or system requirements.
    - The generated code is tested rigorously before being committed to GitHub.
- Testing Pipeline:
    - Automated tests ensure the code is functional, efficient, and backward-compatible.
    - Tests include unit tests, integration tests, and performance tests.
- GitHub Integration:
    - Once the code passes all tests, it is committed to the SGS.ai GitHub repository.

#### Example Workflow 
- User Side 
    - The self-updating service continuously monitors the SGS.ai GitHub repository.
    - If a new commit is detected, the service:
        - Downloads the latest version.
        - Performs the upgrade.
        - Runs self-diagnostic checks.
        - Rolls back if necessary.
- AI Side 
    - AI generates code based on user ideas or system requirements.
    - The code undergoes rigorous testing.
    - Once the code passes all tests, it is committed to GitHub.
- Developer Side (Optional) 
    - Human developers provide high-level ideas or requirements.

    - AI handles the implementation, testing, and deployment.

### Benefits of SGS.ai 
1. **Automated Updates**:
Users always have the latest version of the SGS.ai core without manual intervention.
2. **Self-Healing**:
The system can detect and recover from failures during upgrades.
3. **User Metadata Isolation**:
User metadata and custom resources are never modified during upgrades.
4. **AI-Driven Development**:
AI acts as the "development team," reducing the need for human intervention.
5. **Scalability**:
The system can handle a large number of users and custom workflows.

### The Future of Programming 
SGS.ai represents the future of programming, where:
- Humans provide ideas and high-level requirements.
- AI generates, tests, and deploys code.
- Systems self-update, self-diagnose, and self-heal.

```
This is not just a tool—it’s a paradigm shift in how we think about software development. 
```


## Formal model
SGS.ai is built on John von Neumann's concept of self-reproducing automata. We can conceptualize it as a system comprising four key components:
 1. **Universal Constructor (A)**
 2. **Universal Copier (B)**
 3. **Universal Controller (C)**
 4. **Universal Interface to the Environment (D)**, akin to a universal perceptron (or working automata).

### Tramsformers and their rolles
- A: Universal Constructor 
    - Role: Constructs new entities (HllSets, relationships, etc.).
    - Operation: A ( Y ) → Z, where  Y is the input and  Z is the constructed output.
- B: Universal Copier 
    - Role: Copies entities.
    - Operation: B ( Y ) → Z, where  Y is the input and  Z is the copied output.
- C: Universal Controller 
    - Role: Orchestrates the operations of the other transformers (A, B, D).
    - Operation: C ( X , Y ) → X ( Y ) , where  X is the transformer (A, B, or D) and  Y is the input.
- D: Universal Interface to Environment (Universal Perceptron) 
    - Role: Interacts with the environment, gathers information, and provides feedback.
    - Operation: D ( Y ) → Z, where  Y is the input and  Z is the processed output.

### Self-Reproduction Loop

#### Step 1: Copying
- The Universal Controller (C) forces the Universal Copier (B) to copy each transformer and its associated entities.
- This creates a new set of transformers and entities that are copies of the originals.

Formally:
- C ( B, B ) → B ( B ) → B′ 
- C ( B, A ) → B ( A ) → A′ 
- C ( B, C ) → B ( C ) → C′ 
- C ( B, D ) → B ( D ) → D′ ​

#### Step 2: Mutating 
- The Universal Controller (C) forces the Universal Interface to Environment (D) to mutate the copied transformers and entities.
- This introduces variations in the copied entities, enabling evolution.

Formally:
- C ( D, B′ ) → D ( B′ ) → B′′ 
- C ( D, A′ ) → D ( A′ ) → A′′ 
- C ( D, C′ ) → D ( C′ ) → C′′ 
- C ( D, D′ ) → D ( D′ ) → D′′ 

#### Step 3: Committing 
- The Universal Controller (C) forces the Universal Constructor (A) to commit the mutated transformers and entities.
- This integrates the new entities into the system, completing the self-reproduction loop.

Formally:
- C ( A, B ′ ′ ) → A ( B′′ ) → B 
- C ( A, A ′ ′ ) → A ( A′′ ) → A 
- C ( A, C ′ ′ ) → A ( C′′ ) → C 
- C ( A, D ′ ′ ) → A ( D′′ ) → D
- C ( C, ( A, B, C, D ) ) → C ( A, B, C, D ) → SGS.ai

This ensures that the system is fully assembled and ready for use after each regeneration.

### Controllable Destruction (Garbage Collection) 
Garbage collection is performed outside the self-reproduction loop to remove entities that are no longer needed. This ensures that the system remains efficient and does not accumulate unnecessary data.
#### Garbage Collection Process 
- Identify Unused Entities:
    - Entities that are no longer referenced by any transformer or relationship are marked for removal.
- Remove Entities:
    - The garbage collector removes the marked entities from the system.