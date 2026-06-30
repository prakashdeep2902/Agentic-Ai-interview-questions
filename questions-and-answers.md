# 1) What is Agentic AI? How is it different from Generative AI?

### What is Agentic AI?

**Agentic AI** is an AI system that can **think, plan, make decisions, and perform multiple tasks on its own** to achieve a goal.

Instead of only answering questions, it can:

- Understand the goal
- Break it into steps
- Use different tools
- Check the results
- Continue until the task is completed

**Simple Definition:**

> **Agentic AI is an AI that acts like an intelligent assistant that can complete tasks by itself.**

---

## What is Generative AI?

**Generative AI** creates content based on the user's prompt.

It can generate:

- Text
- Images
- Code
- Music
- Emails
- Stories

But it **waits for your instructions**. It doesn't usually take actions on its own.

**Simple Definition:**

> **Generative AI creates content when you ask it to.**

---

# Real-Life Example

### Generative AI Example

You ask ChatGPT:

> "Write an email for a leave request."

ChatGPT writes the email.

That's it.

It **does not**

- Open Gmail
- Send the email
- Check if it was delivered

It only generates the content.

---

### Agentic AI Example

You say:

> "Book me the cheapest flight to Delhi next Friday."

An Agentic AI could:

1. Search different airline websites
2. Compare prices
3. Find the best flight
4. Ask for confirmation
5. Book the ticket
6. Save it to your calendar
7. Send the ticket to your email

It completes the entire task.

---

# Another Example

Imagine you have a personal assistant.

### Generative AI

You ask:

> "What should I buy for dinner?"

It replies:

> "You can buy rice, vegetables, and chicken."

Done.

---

### Agentic AI

You say:

> "Arrange dinner for tonight."

The AI:

- Checks your fridge
- Finds missing ingredients
- Orders groceries
- Books delivery
- Sets a reminder for dinner

It performs the work, not just gives advice.

---

# Key Difference

| Generative AI                     | Agentic AI                                                  |
| --------------------------------- | ----------------------------------------------------------- |
| Creates content                   | Completes tasks                                             |
| Responds to prompts               | Plans and acts                                              |
| Usually one step                  | Multiple steps                                              |
| Waits for user input              | Can work autonomously (within limits)                       |
| Example: ChatGPT writing an email | AI booking a flight, sending emails, updating your calendar |

---

# One-Line Interview Answer

> **Generative AI creates content like text, images, or code based on a prompt, whereas Agentic AI goes a step further by planning, making decisions, using tools, and completing tasks automatically to achieve a goal.**

---

**Easy way to remember:**

- 📝 **Generative AI = Creates**
- 🤖 **Agentic AI = Creates + Thinks + Acts + Completes Tasks**

# 2) what are the core componets of an AI agent ?

Yes, that's the common way many AI frameworks describe the core components.

### 1. Reasoning 🧠

Reasoning is the agent's ability to **think, analyze, and make decisions** based on the available information.

**Example:**
A GPS app sees traffic and decides to take a different route.

---

### 2. Planning 📋

Planning means **breaking a big task into smaller steps** to achieve the goal.

**Example:**
To book a trip:

1. Search flights
2. Compare prices
3. Book the ticket
4. Send the confirmation

---

### 3. Memory 🧠

Memory helps the agent **remember past conversations, preferences, or previous actions**.

**Example:**
A shopping assistant remembers that you prefer Nike shoes and recommends them next time.

---

### 4. Perception 👀

Perception is the agent's ability to **collect information from its environment**, such as text, images, voice, sensors, or APIs.

**Example:**
A self-driving car uses cameras and sensors to detect traffic lights, pedestrians, and other vehicles.

---

### 5. Action ⚡

Action is the agent **performing the task** after reasoning and planning.

**Example:**
An AI assistant books your flight, sends an email, or updates your calendar.

---

### **Interview Answer**

> **The five core components of an AI agent are Reasoning, Planning, Memory, Perception, and Action. Reasoning helps it make decisions, Planning organizes tasks into steps, Memory stores past information, Perception gathers data from the environment, and Action executes the task.**

# 3) what is diffrent b/w reactive and deliberative Ai Agents

### Reactive AI Agent

A Reactive AI agent **responds immediately to what it sees** without thinking or planning. It only reacts to the current situation.

**Real-life example:** An automatic door opens as soon as it detects a person.

---

### Deliberative AI Agent

A Deliberative AI agent **thinks, plans, and uses memory** before taking an action. It makes decisions based on the goal.

**Real-life example:** A self-driving car checks traffic, plans the best route, and then starts driving.

# 4) how to we choose the right framework for Agentic AI : LangChain,llamaIndex,CrewAi,or AutoGen ?

### How do we choose the right framework for Agentic AI?

Choose the framework based on **your project needs**, such as single-agent, multi-agent, RAG, or workflow automation.

### 1. LangChain

**What is it?**
LangChain is a framework used to build **AI agents and LLM applications**. It connects LLMs with tools, APIs, databases, memory, and workflows.

**Best for:**

- AI chatbots
- AI assistants
- Tool calling
- Workflow automation

**Real-life example:**
A customer support bot that searches company documents, checks an order status through an API, and replies to the customer.

---

### 2. LlamaIndex

**What is it?**
LlamaIndex helps AI **understand and search your own data**, such as PDFs, Word files, databases, and websites. It is mainly used for **RAG (Retrieval-Augmented Generation)**.

**Best for:**

- Document Q&A
- Knowledge base chatbots
- Enterprise AI

**Real-life example:**
A company uploads 1,000 PDF documents, and employees ask questions like, "What is our leave policy?" The AI finds the answer from those documents.

---

### 3. CrewAI

**What is it?**
CrewAI lets you build **multiple AI agents that work together**, where each agent has a different role and responsibility.

**Best for:**

- Team-based AI systems
- Task delegation
- Business automation

**Real-life example:**
To write a blog:

- Research Agent collects information.
- Writer Agent writes the article.
- Editor Agent checks grammar and improves the content.

Each agent has a specific job.

---

### 4. AutoGen

**What is it?**
AutoGen is a framework where **multiple AI agents communicate with each other** to solve complex problems. The agents discuss, review, and improve each other's work.

**Best for:**

- Complex reasoning
- Coding assistants
- AI collaboration

**Real-life example:**
One AI agent writes code, another tests it, and a third fixes any errors until the program works correctly.

---

## Quick Comparison (Interview)

- **LangChain:** Build AI agents with tools, memory, and workflows.
- **LlamaIndex:** Connect AI to your own documents and data (RAG).
- **CrewAI:** Multiple AI agents work together like a team.
- **AutoGen:** Multiple AI agents collaborate by talking to each other to solve complex tasks.

# 5) what is the approch to building a Ai agent ?

### 1. Define the Goal

Decide **what task the AI agent should perform**.

**Example:** Build an AI agent that automatically applies for LinkedIn jobs.

---

### 2. Design the Architecture

Plan **how the agent will work**, including the LLM, memory, tools, and workflow.

**Example:** User → LLM → Browser Tool → LinkedIn → Apply Job.

---

### 3. Implement Memory

Add memory so the agent can **remember user preferences and past interactions**.

**Example:** Remember preferred job role, location, and resume.

---

### 4. Integrate Tools

Connect the agent to **external tools** like APIs, databases, web search, or browsers.

**Example:** Use Playwright to fill out and submit job applications.

---

### 5. Set Up Feedback Loops

Let the agent **check its results, learn from mistakes, and improve its actions**.

**Example:** If an application fails, the agent identifies the reason and retries.

---

### 6. Test and Deploy

**Test** the agent to ensure it works correctly, then **deploy** it so users can access it.

**Example:** Test on a few job applications, then deploy it as a web app or cloud service.

4. what is the retrieval-augmented genration (RAG) pipepline and how does it improve AI agent ?

### What is RAG (Retrieval-Augmented Generation)?

**RAG** is a technique where an AI **retrieves relevant information from external data (documents, PDFs, databases, etc.) before generating a response**. This helps the AI give more accurate and up-to-date answers.

**Real-life example:**
A company chatbot searches its HR policy PDF before answering an employee's leave policy question.

---

### How does RAG improve an AI Agent?

- Provides **more accurate and up-to-date answers**.
- Reduces **incorrect or hallucinated responses**.
- Allows the agent to **use private company data** without retraining the model.

**Interview Answer:**

> **RAG is a process where an AI first retrieves relevant information from external sources and then generates a response. It improves AI agents by making their answers more accurate, reliable, and based on real data.**

### RAG 4-Step Architecture

### 1. Indexing

Documents (PDFs, websites, databases) are **processed, split into chunks, and stored as embeddings in a vector database**.

**Example:** A company's HR policy PDFs are stored in a vector database.

---

### 2. Retrieval

When the user asks a question, the system **searches the vector database and retrieves the most relevant information**.

**Example:** User asks, "What is the leave policy?" The system finds the relevant section from the HR document.

---

### 3. Augmentation

The retrieved information is **added to the user's prompt** and sent to the LLM.

**Example:** The AI receives both the question and the relevant HR policy text.

---

### 4. Generation

The LLM **generates the final answer** using the retrieved information.

**Example:** The AI answers the leave policy based on the company's document instead of guessing.

---

### Interview Answer

> **The 4-step RAG architecture consists of Indexing, Retrieval, Augmentation, and Generation. It first stores documents, retrieves relevant data, adds it to the prompt, and then generates an accurate response using that information.**

# Notes : for making search fast and reduce computation time into vector database we are using (LSA)=> Locality Sensitive Hashing

### What is Human-in-the-Loop (HITL)?

**Human-in-the-Loop (HITL)** is an approach where **a human reviews, approves, or corrects an AI agent's decisions before or after it performs an action**. This improves accuracy and reduces mistakes.

**Real-life example:**
An AI agent fills out a job application, but **asks you to review and approve it before submitting**.

### Interview Answer

> **Human-in-the-Loop (HITL) is an approach where humans work with AI by reviewing or approving its decisions, making the system more accurate, reliable, and safe.**

### How do you implement rollback and error handling in autonomous AI agents?

Use **error handling** to detect and fix failures, and **rollback** to return the system to the last safe state if something goes wrong.

**Real-life example:**
A job application agent fails while submitting a form, so it restores the previous state, logs the error, and retries instead of submitting incorrect information.

---

## 5-Step Error Handling Workflow

### 1. Detect the Error

Identify when something goes wrong.

**Example:** LinkedIn returns an error while submitting an application.

---

### 2. Log the Error

Record the error details for debugging.

**Example:** Save the error message, timestamp, and failed step.

---

### 3. Retry or Recover

Try the action again or use an alternative method.

**Example:** Refresh the page and submit the application again.

---

### 4. Rollback

If recovery fails, return to the last safe state.

**Example:** Undo any incomplete application changes and restart the process.

---

### 5. Notify and Monitor

Inform the user or administrator and continue monitoring.

**Example:** Send a message: **"Application failed. Manual review required."**

---

### Interview Answer

> **Error handling detects, logs, and recovers from failures, while rollback restores the system to a safe state. The 5-step workflow is: Detect → Log → Retry/Recover → Rollback → Notify & Monitor.**
