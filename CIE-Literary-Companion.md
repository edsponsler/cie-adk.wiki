**CIE Literary Companion**

The CIE Literary Companion is a sophisticated, multi-agent system designed to enrich the experience of reading classic literature. It leverages the Google Agent Development Kit (ADK) to deliver a seamless, interactive, and context-aware reading environment.

* Project Submitted for the Google ADK Hackathon 2025 | #adkhackathon
* **Category:** Content Creation and Generation 
* **Hosted Project URL:** [https://cie-public-ui-lit-comp-101812905250.us-central1.run.app/literary_companion](https://cie-public-ui-lit-comp-101812905250.us-central1.run.app/literary_companion)  
* **Public Code Repository:** [https://github.com/edsponsler/cie-adk/tree/feature/literary-companion](https://github.com/edsponsler/cie-adk/tree/feature/literary-companion) | First commit: May 17, 2025
* **Architecture Diagram:** See below!
* **Architecture Reference:** [https://github.com/edsponsler/cie-adk/blob/6371dea5a6f8864ffd4acb405394fcc22be707cb/ARCHITECTURE.md](https://github.com/edsponsler/cie-adk/blob/6371dea5a6f8864ffd4acb405394fcc22be707cb/ARCHITECTURE.md)
* **Public YouTube Video:** [YouTube Video](https://youtu.be/X0jWINJ10zk)
* **Functionality:** The scripts and app runs as shown in the video.
* **Bonus Point A:** The Library Companion leverages several Google Cloud technologies: Google ADK, Google Cloud Vertex AI, Google Cloud Storage, and Google Cloud Firestore
* **Bonus Point B:** How to Build Article [https://edsponsler.medium.com/bulding-the-literary-companion-77b4cf8eaf63](https://edsponsler.medium.com/bulding-the-literary-companion-77b4cf8eaf63)
* **Third-Party Integrations:** The text of Chapter 1 of 'Moby Dick; or, The Whale' was sourced from Project Gutenberg ([www.gutenberg.org](http://www.gutenberg.org/)).

## ---

**1\. Project Description**

The Literary Companion addresses a common challenge for modern readers: classic literature, while timeless, can be dense and difficult to approach due to archaic language and unfamiliar historical contexts. Our application provides an elegant solution by presenting a classic novel in a dual-pane interface, with the original text on the left and a clear, modernized English translation on the right. The two panes feature synchronized scrolling, ensuring the reader never loses their place.

The core innovation is the **"Fun Facts"** feature. At any point in the text, the user can click a button to receive a set of AI-generated, contextually relevant insights about the story up to their current reading position4. This is powered by a backend swarm of specialized agents that analyze the text and provide information on:

* **Historical Context:** Relevant customs, technologies, and societal norms of the era.  
* **Geographical Setting:** Details on the real-world locations mentioned.  
* **Plot Points:** A running summary of key events.  
* **Character Sentiments & Relationships:** Analysis of character emotions and their evolving dynamics.

This feature transforms a passive reading session into an active, exploratory learning experience.

## **2\. System Architecture**

The project's architecture is a key innovation, strictly adhering to the principles of modularity and agent specialization outlined in the CIE Developer Reference. It is composed of two distinct, decoupled workflows.

### **2.1. The Preparation Workflow (Administrative)**

This is a one-time, backend process used by an administrator to prepare a new novel for the application10.

* **Initiation:** A developer runs a Python script (scripts/run\_book\_preparation.py), providing the location of a novel's text file in Google Cloud Storage (GCS).  
* **Orchestration:** The script invokes the BookPreparationCoordinator\_v1 agent. This agent's sole instruction is to call a single, powerful tool: process\_and\_translate\_book.  
* **Execution:** This master tool, running as a deterministic Python function, performs the entire workflow:  
  1. It reads the novel's full text from GCS.  
  2. It uses the Vertex AI API to translate the text into modern English, paragraph by paragraph15.  
  3. It structures the original and translated paragraphs into a JSON file, mapping them by paragraph ID.  
  4. It writes this final, prepared JSON file back to GCS, ready to be served to the frontend.

### **2.2. The User Interaction Workflow (Real-Time)**

This workflow powers the live, user-facing application and showcases a hybrid agent architecture designed for reliability and performance.

* **Frontend:** The user navigates to the /literary\_companion page, which is rendered by the Flask app.py. The JavaScript on the page fetches the prepared novel JSON from a backend proxy endpoint (/api/get\_novel\_content) and renders the two text panes.  
* **User Action:** The user reads the novel. When they click the "Show Fun Facts" button, the JavaScript sends the text they've read so far to the /generate\_fun\_facts API endpoint.  
* **Agent Invocation:** The API endpoint invokes the FunFactCoordinator\_v1 agent. This agent's instruction is simple: call the run\_fun\_fact\_generation orchestrator tool with the provided text.  
* **Deterministic Orchestration:** The fun\_fact\_orchestrator is not an LLM agent, but a deterministic Python function that manages the complex task of generating facts. This architectural choice was inspired by the decon/data-analysis branch to ensure a predictable, reliable, and traceable user experience. The orchestrator performs the following steps:  
  1. It posts five "micro-tasks" (one for each fun fact category) to a dedicated Firestore collection, our **Fun Fact Micro-Task Board**.  
  2. It calls five corresponding async Python functions from the fun\_fact\_generators.py library, running them all **in parallel** using asyncio.gather() to dramatically reduce latency.  
  3. Each generator function makes a direct call to the **Vertex AI API** to produce its specific insight.  
  4. The orchestrator posts the results back to the task board and aggregates them into a single JSON object.  
* **Response:** This final JSON object is returned through the agent to the web UI, which then dynamically renders the fun facts for the user.

### **2.3. Architecture Diagram**

```mermaid
graph TD
    subgraph "One-Time Preparation Workflow (Admin Task)"
        A["Admin Developer"] -- runs script --> B("BookPreparationCoordinator_v1")
        B -- calls tool --> C["process_and_translate_book (Python Tool)"]
        C -- reads from/writes to --> D[("Google Cloud Storage")]
        C -- uses for translation --> E[("Vertex AI API")]
    end

    subgraph "Real-Time User Interaction Workflow"
        direction LR
        F["User via Browser"] -- requests page/facts --> G["Flask app.py"]
        G -- proxies content from --> D
        G -- invokes --> H("FunFactCoordinator_v1")
        H -- calls tool --> I["fun_fact_orchestrator (Python Tool)"]
        I -- posts tasks/results --> J[("Firestore Micro-Task Board")]
        I -- runs in parallel --> K["Fun Fact Generators"]
        K -- "generates insights using" --> E
        I -- returns JSON to --> H
        H -- returns JSON to --> G
        G -- sends JSON to --> F
    end

    %% Styling
    classDef pinkish fill:#f9f,stroke:#333,stroke-width:2px
    class D,E,J pinkish
```

## **3\. Creative Use of the Agent Development Kit (ADK)**

This project showcases a sophisticated application of the ADK, moving beyond simple agent chains to a more robust, hybrid architecture.

* **Hierarchical Agent-Tool-Function Design:** The project demonstrates a clear three-tier structure. A top-level agent (FunFactCoordinator\_v1) calls a deterministic Python tool (fun\_fact\_orchestrator), which in turn calls other simple Python functions (fun\_fact\_generators) that handle the direct LLM interaction. This follows best practices for separating orchestration logic from core business logic.  
* **Deterministic Orchestration:** While ADK makes LLM-based orchestration easy, this project creatively adopts the pattern from the decon/data-analysis branch, using a Python function as the primary orchestrator for the complex, user-facing fun facts feature. This provides the reliability and predictability needed for a polished user experience, while still using LLM agents for simpler, less time-sensitive tasks like the one-time book preparation.  
* **Firestore for Asynchronous State:** The project leverages Firestore not just as a database, but as the central nervous system for its most complex asynchronous process. The FunFactMicroTaskBoard allows for a "fire-and-forget" model where the orchestrator can initiate multiple AI generation tasks in parallel, with Firestore providing the durability and traceability for each micro-task. This is a powerful pattern for building scalable, resilient multi-agent systems.

## **4\. Lessons Learned During Troubleshooting**

The development and deployment process for this application was a real-world masterclass in building production-ready systems. Key lessons learned include:

* **Dependency Pinning is Crucial:** The most persistent deployment issues were caused by version incompatibilities between Flask, Werkzeug, gunicorn, and uvicorn. The definitive solution was pinning all components of the web server stack in requirements.txt to a specific, known-good combination, which is a critical best practice for ensuring reproducible builds.  
* **Docker Caching Awareness:** We discovered that Docker's build cache was preventing our requirements.txt updates from being installed in new images. The use of docker build \--no-cache was a vital debugging step to force a fresh build and ensure the container had the correct dependencies.  
* **Resource Allocation Matters:** The "Service Unavailable" and WORKER TIMEOUT errors were ultimately traced back to the default Cloud Run instance running out of memory during the application's startup. Increasing the allocated memory and CPU in the deploy\_cloud\_run.sh script was the final fix that stabilized the deployment.  
* **Character Encoding:** An early bug that was masked by deployment issues was a latin-1 codec error. The fix was to explicitly specify encoding="utf-8" when reading text files from GCS, a reminder that handling international characters and special symbols requires deliberate encoding choices.

## **5\. Future Development Opportunities**

This platform is now a stable and robust foundation for numerous exciting enhancements:

* **Instantaneous Fun Facts:** While the backend generation is now parallelized and fast, we can improve the UI's responsiveness by implementing the client-side caching mechanism we designed. This would store generated facts in the browser, making the toggle between "Modern Text" and "Fun Facts" instantaneous after the first generation.  
* **Bookmarks and User State:** The current application is stateless from the user's perspective. A natural next step is to add user authentication and a database to store bookmarks, reading progress, and perhaps even user-specific notes or highlighted passages.  
* **Expanding the Bookshelf:** The preparation workflow is designed to be reusable. A simple administrative UI could be built to allow authorized users to add new classic novels to the GCS bucket, run the preparation script, and automatically make them available to all users.  
* **Multimodal Fun Facts:** The fun fact cards are a perfect vehicle for richer content. The generators could be enhanced to:  
  * **Image Generation:** Create and display AI-generated images of scenes, characters, or historical settings described in the text.  
  * **Audio Integration:** Provide audio clips of key passages, character dialogues, or even contextual music from the era.  
  * **Map Integration:** For geographical facts, embed interactive maps showing the locations mentioned in the story.