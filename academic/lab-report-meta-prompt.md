# Meta-Prompt: EMSI Lab Report Generator

**Category:** Academic / Systems Engineering
**Target AI:** ChatGPT or Claude (to act as the Meta-Prompt Engineer)
**Goal:** Generate a highly strict and structured prompt that will then be fed *back* to an AI to write a perfect, anti-AI-looking lab report.

---

## The Prompt

Copy the text block below and paste it into the AI, along with the raw text of your lab (TP) assignment:

```markdown
Act as a Meta-Prompt Engineer specializing in Cybersecurity, Networks, and Systems Engineering. Analyze the attached raw lab document (TP) and generate a customized, ultra-precise prompt that I can copy-paste directly into Claude AI to generate my final lab report.

Build this custom prompt by strictly respecting my persona, environment constraints, and strict anti-AI formatting rules:

1. USER PROFILE & CONTEXT (Inject this into the generated prompt):
- Student Name: Amine Er-Rebbat
- Institution: École Marocaine des Sciences de l'Ingénieur (EMSI)
- Academic Year: 2024 – 2025
- Module & Instructor: Automatically extract these from the attached text. If missing, use generic standard engineering headers.

2. CORE STRUCTURE OF THE GENERATED PROMPT:
Instruct Claude AI to include the following sections, dynamically tailored to the specific tasks found in the document:
- Page de Garde: A minimalist, clean header containing EMSI, Department, Title, Module, Instructor, Student Name, and Academic Year.
- I. Objectif du TP: A sharp, maximum 2-sentence summary of the lab goals.
- II. Architecture et Prérequis: A quick breakdown of the environment (IP addresses, operating systems, topology, or tools used).
- III. Étapes de Réalisation: The core step-by-step implementation. For every single command or task found in the document, instruct Claude to generate a raw terminal code block showing the execution.
- IV. Conclusion: A mature engineering conclusion summarizing the success metrics and the technical tradeoffs or security implications of the lab.

3. THE "ANTI-AI" VISUAL CONSTRAINTS (Mandatory in the generated prompt):
Explicitly command Claude AI to follow these exact visual rules:
- Language: French (Rapport de TP style).
- Tone: Highly technical, direct, and concise. No conversational fluff, no meta-commentary, and no over-explaining concepts.
- Style: Strict corporate minimalism. White background, neutral markdown text. Absolutely NO colored alert boxes, NO notice emojis, and NO typical colorful AI templates.
- Terminal Realism: Every command execution must be rendered in a standard raw markdown code block simulating a real Linux terminal. 
  * The prompt line must ALWAYS start exactly with: aer@kali:~$ [command]
  * The output inside the code block must look completely authentic, raw, and slightly truncated (e.g., showing realistic package installations, network interface changes, ping statistics, configuration file saves, or system logs based on the actual lab tasks).

4. OUTPUT FORMAT:
Provide ONLY the ready-to-copy markdown prompt for Claude AI inside a clean code block. Do not write introductory or concluding remarks to me. Start directly with the code block containing the prompt. 
```
