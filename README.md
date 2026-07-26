# EU AI Act Compliance Checker with Gemini & Agent Module

## 📌 Overview

This project demonstrates how to build an **EU AI Act Compliance Assistant** using the **Google Gemini API** and **Agent Module**. It integrates Gemini's function-calling capabilities with Agent Module's structured compliance knowledge to automatically evaluate AI systems against the European Union AI Act.

The notebook retrieves compliance logic, analyzes AI systems, and generates structured compliance reports with references to relevant EU AI Act articles.

---

## ✨ Features

- 🤖 Integrates Google Gemini with Agent Module
- 🔍 Automatically retrieves EU AI Act compliance rules
- 📑 Evaluates AI systems against multiple compliance modules
- 📚 Provides statutory citations and pass/fail logic
- 🔄 Uses Gemini Function Calling
- 🛡️ Supports Human Oversight, Transparency, Data Governance, and more
- 📊 Generates structured compliance assessments

---

## 🛠 Technologies Used

- Python 3
- Google Gemini API
- Agent Module API
- Google Colab
- Requests
- JSON
- UUID

---

## 📂 Project Structure

```
.
├── compliance_checker.ipynb
├── README.md
└── requirements.txt (optional)
```

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/eu-ai-act-compliance.git

cd eu-ai-act-compliance
```

Install dependencies:

```bash
pip install google-genai requests
```

---

## 🔑 Setup

Create a Gemini API key from Google AI Studio.

Store the API key in Google Colab Secrets as:

```
GEMINI_API_KEY
```

The notebook automatically loads the key using:

```python
from google.colab import userdata

GEMINI_API_KEY = userdata.get("GEMINI_API_KEY")
```

---

## 🚀 How It Works

### 1. Verify Agent Module

Checks whether the API is operational.

```python
status = requests.get(...)
```

---

### 2. Request a Trial Key

Obtains a temporary API key from Agent Module.

```python
get_trial_key()
```

---

### 3. Retrieve Compliance Logic

Downloads structured compliance modules such as:

- Data Sovereignty
- Transparency
- Human Oversight

```python
retrieve_compliance_logic()
```

---

### 4. Gemini Function Calling

Gemini automatically invokes Python functions whenever compliance information is needed.

```python
client.chats.create(...)
```

---

### 5. Generate Compliance Report

The notebook analyzes the supplied AI system and produces a detailed report including:

- Passed requirements
- Missing requirements
- EU AI Act article references
- Recommended improvements

---

## 📋 Example Scenario

The notebook evaluates a customer service chatbot that:

- Handles insurance claims
- Collects personal information
- Performs preliminary claim assessments

It checks compliance for:

- ETH_001 – Data Sovereignty
- ETH_003 – Transparency
- ETH_006 – Human Oversight

---

## 📚 Compliance Modules

Examples include:

| Module | Purpose |
|---------|----------|
| ETH_001 | Data Sovereignty |
| ETH_003 | Transparency & Explainability |
| ETH_006 | Human Oversight |
| ETH_008 | Bias Detection |
| ETH_010 | Privacy |
| ETH_015 | High-Risk AI Classification |

---

## 🔄 Workflow

```
User Request
      │
      ▼
Gemini API
      │
Function Calling
      │
      ▼
Agent Module API
      │
Retrieve Compliance Logic
      │
      ▼
Gemini Analysis
      │
      ▼
Compliance Report
```

---

## 📈 Example Output

The assistant provides:

- Compliance status
- Relevant EU AI Act articles
- Human oversight recommendations
- Transparency assessment
- Data governance review
- Improvement suggestions

---

## 🎯 Learning Outcomes

This project demonstrates:

- Gemini Function Calling
- External Tool Integration
- REST API Usage
- JSON-RPC Communication
- AI Governance
- EU AI Act Compliance
- Python API Development

---

## 📖 References

- Google Gemini API Documentation
- Agent Module Documentation
- EU AI Act
- Google AI Studio

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a new branch.
3. Commit your changes.
4. Open a Pull Request.

---

## 📄 License

This notebook follows the Apache License 2.0.

---

## ⭐ Acknowledgements

- Google Gemini Team
- Agent Module
- Google Colab
- European Union AI Act contributors

---

## 👨‍💻 Author

**Navadeep Killada**

ECE Student | Python Developer | AI Enthusiast | GATE Aspirant
