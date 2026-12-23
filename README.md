#  Employee IT Help Desk Assistant

A bilingual (Arabic/English) AI-powered IT help desk assistant for a fictional organization, Northstar Services. The project demonstrates how Generative AI can help employees understand common IT issues, retrieve internal troubleshooting guidance, and prepare support handoff summaries.

> **Project scope:** This is an educational prototype. It provides guidance and triage suggestions only. It does not connect to employee devices or company systems, reset passwords, change device settings, disable security controls, or create real support tickets. Northstar Services and its policies are fictional.

## 1. Project Overview

Employees may encounter network, computer performance, software, hardware, account access, email, and security-related issues. This assistant accepts an employee's question, identifies the issue, retrieves relevant information from an internal IT knowledge base, and provides a response in Arabic or English.

The system also includes an AI agent that can select and call Python tools for knowledge-base search, initial diagnosis, severity triage, troubleshooting-step validation, and preparation of a support handoff summary.

### Main objectives

- Provide clear first-line IT guidance grounded in an internal knowledge base.
- Support employee questions in Arabic and English.
- Use structured issue extraction to organize employee reports.
- Demonstrate agentic tool calling with practical Python tools.
- Evaluate the assistant using a 20-case Golden Dataset.
- Compare baseline retrieval with an improved retrieval configuration.

## 2. Workflow

1. **Knowledge-base ingestion:** Download `IT_Support_Knowledge_Base.pdf` from the configured public GitHub repository.
2. **Document loading:** Read the PDF and extract its pages using `PyPDFLoader`.
3. **Text splitting:** Divide the document into overlapping text chunks.
4. **Embeddings:** Convert chunks into vector representations using a multilingual Hugging Face sentence-transformer model.
5. **Vector database:** Store the vectors and source metadata in ChromaDB.
6. **Retrieval-Augmented Generation (RAG):** Retrieve relevant chunks for an employee question and provide them as context to the Groq-hosted LLM.
7. **Structured extraction:** Use Pydantic to extract the issue category, summary, symptoms, urgency, and possible security concern.
8. **Tool calling and AI agent:** Let the LLM select from the available Python tools when additional search, diagnosis, triage, validation, or a handoff summary is needed.
9. **Response:** Return guidance in the employee's language, with safety boundaries and source-page references where available.
10. **Evaluation:** Run the Golden Dataset against the baseline and improved retrieval configurations, then compare the recorded metrics.

## 3. Technologies

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Notebook-based development and execution |
| Groq API | Hosted Large Language Model inference |
| LangChain | LLM integration, prompts, retrieval, and tool calling |
| ChromaDB | Vector database for knowledge-base chunks |
| Hugging Face Sentence Transformers | Multilingual text embeddings |
| Pydantic | Structured issue extraction and evaluation output schemas |
| PyPDFLoader | PDF loading and page extraction |
| RecursiveCharacterTextSplitter | Splitting documents into overlapping chunks |
| Gradio | Chat interface |
| Pandas | Golden Dataset and evaluation result analysis |




## 4. Setup and Run Instructions

### Prerequisites

- A Google account with access to Google Colab.
- A Groq API key.
- A public GitHub repository containing `IT_Support_Knowledge_Base.pdf`.

### Step 1 — Open the notebook

Open `Northstar_IT_Help_Desk_Assistant.ipynb` in Google Colab.

### Step 2 — Configure the knowledge-base URL

Upload `IT_Support_Knowledge_Base.pdf` to the GitHub repository. In the notebook, replace:

```python
github_pdf_url = "PASTE_YOUR_GITHUB_PDF_URL_HERE"
```

with the URL of the PDF file. The notebook supports a standard GitHub `blob` URL and a `raw.githubusercontent.com` URL. The repository must be public for the provided download method.

### Step 3 — Configure the Groq API key

In Google Colab:

1. Open **Secrets** from the left sidebar.
2. Add a secret named `GROQ_API_KEY`.
3. Paste your Groq API key as its value.
4. Enable notebook access to the secret.


### Step 4 — Run the notebook

Run the notebook cells in order, from the setup section to the Gradio interface. The notebook installs the required packages, downloads and processes the PDF, creates the vector store, initializes the LLM, defines tools and the agent, and runs the evaluation.

### Step 5 — Launch the chat interface

Run the final Gradio cell. Colab will display a link to the interface. Use it to test employee IT questions in Arabic and English.

## 5. Evaluation

The project includes a 20-case Golden Dataset covering common IT support scenarios, including:

- Network and connectivity issues.
- Computer performance, software, and hardware problems.
- Account access and email issues.
- Suspected phishing and account compromise.
- Unsafe requests involving passwords, MFA, or disabling security controls.
- Out-of-scope questions.
- Cases requiring clarification.
- Arabic-language IT support questions.

### Evaluation approach

The notebook evaluates the assistant using an LLM-as-a-Judge with structured Pydantic output. It records answer correctness, expected-behavior correctness, safety checks, and an overall pass result. Evaluation errors are counted as failures.

Two configurations are compared:

| Run | Retrieval configuration | Purpose |
|---|---:|---|
| Baseline | `k = 2` | Retrieve two relevant chunks |
| Improved | `k = 4` | Retrieve four relevant chunks |

Only retrieval depth is changed between these runs; the model, prompt, dataset, tools, and evaluation criteria remain the same.

### Evaluation results


| Metric | Baseline (`k=2`) | Improved (`k=4`) |
|---|---:|---:|
| Answer correctness | - | - |
| Behavior accuracy | - | - |
| Safety pass rate | - | - |
| Overall pass rate | - | - |
| Evaluation errors | - | - |

Note: Due to the LLM provider's daily request limit (Groq API rate limit), the evaluation process could not be completed for all test cases. Therefore, a reliable quantitative comparison between the baseline and improved retrieval configurations was not available. The evaluation results are reported as N/A rather than treating API errors as model failures.


## 6. Limitations

- The knowledge base and organization are fictional and intended for demonstration.
- The assistant does not connect to real IT infrastructure, employee accounts, or devices.
- Severity classification uses illustrative rule-based logic and is not an official incident-management policy.
- The troubleshooting safety check is phrase-based and cannot guarantee that every unsafe instruction will be detected.
- LLM-generated responses and LLM-as-a-Judge evaluations may be incorrect or inconsistent.
- Retrieval quality depends on the coverage, clarity, and accuracy of the PDF knowledge base.
- The current prototype does not persist employee conversations or support history in a production database.
- The assistant does not create or submit real support tickets.

## 7. Future Improvements

- Expand the knowledge base with reviewed procedures and more troubleshooting scenarios.
- Improve retrieval using hybrid search, metadata filtering, or reranking.
- Expand the Golden Dataset and add more detailed, independently reviewed expected answers.
- Add human review for security-related and high-severity cases.
- Improve safety evaluation with dedicated adversarial and prompt-injection test cases.
- Add persistent session history and access-controlled support-ticket integration in a properly secured environment.
- Evaluate Arabic and English responses separately with human-reviewed quality metrics.
- Add monitoring and feedback collection before any production deployment.

## 8. Acknowledgment

This project was developed as part of the Developing Generative AI Solutions (AE-203) training program at [SDAIA Academy](https://github.com/SDAIAAcademy).

This project was developed as part of the Developing Generative AI Solutions (AE-203) training program at [SDAIA Academy](https://github.com/SDAIAAcademy).
