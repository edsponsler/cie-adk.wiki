**CIE Data Analysis Agency: A Society of Mind-Inspired Multi-Agent System**

[DRAFT VERSION]

This project is a submission for the **Google ADK Hackathon with Google Cloud**. It demonstrates a novel approach to building robust and reliable multi-agent systems by deconstructing a complex, monolithic AI agent into a "society" of simpler, deterministic components.

### **Quick Links**

* **Hosted Project URL:** \[LINK TO YOUR HOSTED APPLICATION\]  
* **Demonstration Video (2:45):** \[LINK TO YOUR YOUTUBE/VIMEO DEMO\]  
* **Public Code Repository:** [https://github.com/edsponsler/cie-adk](https://github.com/edsponsler/cie-adk)  
* **Branch with this Project:** decon/data-analysis

## ---

**Project Description**

The Collaborative Insight Engine (CIE) is a multi-agent system designed to generate reports from user queries1. The baseline architecture features a CoordinatorAgent that delegates tasks to specialist LLM agents, including a DataAnalysisSpecialist\_v122. While functional, this architecture places the burden of a complex, multi-step analytical workflow onto a single, large language model, which can lead to reliability issues, logical loops, and challenges in debugging.

This project, inspired by Marvin Minsky's **Society of Mind** theory3, deconstructs that monolithic DataAnalysisSpecialist\_v1. The goal was to replace it with a more robust "agency" composed of numerous, individually simple micro-agents whose collective behavior performs the analysis4444.

### **The Key Innovation: The Orchestrator Pattern**

An initial attempt was made to build a new LlmAgent to coordinate the micro-agents. However, this approach proved brittle and difficult to control, as the coordinating LLM would often hallucinate or fail to follow the complex procedural logic.

The key innovation and lesson learned was the development of the **Orchestrator Pattern**. We pivoted away from an LLM-based coordinator and instead implemented a deterministic **Python Orchestrator** (orchestrator.py). This orchestrator executes the data analysis workflow with 100% reliability, calling upon the simple micro-agents to perform specialized tasks like sentence segmentation and keyword extraction.

This hybrid architecture achieves the best of both worlds:

* **Reliability & Speed:** The procedural workflow is managed by fast and predictable Python code.  
* **Specialized Intelligence:** The micro-agents can be simple functions or, in the future, highly-focused LLM calls designed for a single task.  
* **SoM Principles in Practice:** The system embodies the Society of Mind vision where intelligence emerges from a well-organized collection of simpler processes, rather than from a single, all-powerful mind5555.

### **Technical Stack**

* **Framework:** Google Agent Development Kit (ADK) 66  
* **AI Models:** Google Gemini (gemini-2.5-pro-preview-05-06) 7  
* **Cloud Services:** Google Cloud Firestore is used for both the high-level Agent Status Board and the agency's granular Micro-Task Board8888.  
* **Language:** Python

## ---

**Architecture Diagram**

The final architecture demonstrates how the new, deconstructed agency integrates seamlessly into the existing CIE flow. The CoordinatorAgent\_v1 delegates to a simple DataAnalysisSpecialist\_v2, which acts as an "adapter" to the deterministic Python orchestrator.

```mermaid
graph TD
    subgraph "One-Time Preparation Workflow (Admin Task)"
        A["Admin Developer"] -- runs script --> B("BookPreparationCoordinator_v1 Agent");
        B -- uses --> C["GCS Tool (Read Novel)"];
        B -- uses --> D["Translation Tool (Modernize Text)"];
        B -- uses --> E["GCS Tool (Write Prepared JSON)"];
        C -- reads from --> F[("GCS Bucket")];
        E -- writes to --> F;
    end

    subgraph "Real-Time User Interaction Workflow"
        direction LR
        G["User on Web UI"] -- reads --> H["Rendered Novel"];
        F -- loaded into --> H;
        G -- clicks Fun Facts --> I["Flask (app.py)"];
        I -- invokes --> J("FunFactCoordinator_v1 Agent");
        J -- calls tool --> K["FunFactOrchestrator Tool (Python)"];
        K <--> L[("Firestore Micro-Task Board")];
        K -- calls functions --> M["Fun Fact Generators"];
        M -- uses --> N["Vertex AI API"];
        L -- returns aggregated facts --> K;
        K -- returns JSON --> J;
        J -- returns JSON --> I;
        I -- sends JSON to --> G;
    end


    style F fill:#f9f,stroke:#333,stroke-width:2px
    style L fill:#f9f,stroke:#333,stroke-width:2px
    style N fill:#f9f,stroke:#333,stroke-width:2px
```

## ---

**How to Run and Test**

The complete, working code for this project can be found in the decon/data-analysis branch of the repository.

1. **Clone the Repository:**  
   Bash  
   git clone https://github.com/edsponsler/cie-adk.git  
   cd cie-adk  
   git checkout decon/data-analysis

2. **Set up Environment:** Follow the instructions in the main README.md to set up your Python virtual environment, install dependencies, and configure your Google Cloud credentials.  
3. **Run the End-to-End Test:** The run\_cie\_coordinator\_test.py script executes the full report generation workflow, now incorporating the new Data Analysis Agency.  
   Bash  
   python \-m tests.cie\_core.cie\_coordinator\_test

   You will see logs from the main Coordinator, followed by the \--- Orchestrator: \--- logs from the new agency as it executes its workflow.

## ---

**Future Work**

This new architecture provides a robust foundation for realizing more of the Society of Mind vision. Future extensions include:

* **Enhancing the Agency:** Adding more sophisticated micro-agents to the library (e.g., for sentiment analysis, theme clustering, or contradiction detection) and expanding the orchestrator's logic to use them.  
* **Implementing K-Lines:** Using the successful completion of an analysis as a "memorable event" to be captured by a K-Line knowledge system9, allowing the CIE to learn from its problem-solving experiences.  
* **Introducing Resource Contention:** Giving the orchestrator a finite "budget" of processing resources to allocate among the micro-agents, forcing it to make strategic decisions and enabling an emergent focus of attention10.