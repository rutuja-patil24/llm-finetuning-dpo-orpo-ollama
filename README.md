<div align="center">

# 🦥 LLM Fine-Tuning: Use Cases, DPO/ORPO & Ollama

**Fine-tuning open-weight LLMs with Unsloth, from task-specific training to preference alignment and local deployment**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Unsloth](https://img.shields.io/badge/Unsloth-111827?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)

🎥 **[Watch the demo video](https://youtu.be/q3JzcdSDRs4)**

</div>

---

## 📊 At a glance

| | Area | What's covered |
|:-:|---|---|
| 🎯 | **Task fine-tuning** | Four models fine-tuned for chat, coding, sentiment and summarization |
| 🌍 | **Continued pretraining** | Teaching a model a low-resource language from raw text |
| 🧩 | **Training techniques** | Chat templates, Alpaca format, context-window extension, multi-task training |
| ⚖️ | **Preference alignment** | DPO and ORPO |
| 🔁 | **Checkpoints** | Continuing fine-tuning from a custom checkpoint |
| 💬 | **Applied chatbot** | Supportive mental-health conversation model |
| 🚀 | **Deployment** | Exporting a fine-tuned model to Ollama for local inference |

All notebooks run on Google Colab with [Unsloth](https://github.com/unslothai/unsloth) for fast, memory-efficient training.

---

## 🎯 A. Fine-tuning for four use cases

Each model is fine-tuned with a dataset and chat template suited to its task.

| Use case | Model | Colab |
|---|---|---|
| 💬 Chat | TinyLlama | [Open](https://colab.research.google.com/drive/1EVOxgaJhmhh4xhOT5TnOg1dEcaNd2R8c?usp=sharing) |
| 💻 Coding | Phi-3 | [Open](https://colab.research.google.com/drive/1lOEumeR9nVJHCs8lHr-zqlmYg0_61hfj?usp=sharing) |
| 😊 Sentiment classification | Qwen-0.5B-Chat | [Open](https://colab.research.google.com/drive/1limuoqbY_83Plz4jRZbegNkXDpXZmvZn?usp=sharing) |
| 📄 Summarization | Llama 2 | [Open](https://colab.research.google.com/drive/13KpEzX56a-GgyJ07mk1Yi-20675-FJlC?usp=sharing) |

## 🌍 B. Continued pretraining: learning a new language

Continued pretraining on unlabeled text, so the model picks up a low-resource language before any task fine-tuning.

[Open in Colab](https://colab.research.google.com/drive/1ezbn_w2u3e8Gx2iNVzT2j9gxUxclcRcQ?usp=sharing)

## 🧩 C. Chat templates & training techniques

| Experiment | Colab |
|---|---|
| Classification with chat templates | [Open](https://colab.research.google.com/drive/10CtN2HMid-emcLVrZ-tZXxzKM_WZLmXB?usp=sharing) |
| Conversational fine-tuning in Alpaca format | [Open](https://colab.research.google.com/drive/1lxj1k4PwL6kNXdBFI6ml8Oakj-hrCx8g?usp=sharing) |
| Context-window extension for TinyLlama | [Open](https://colab.research.google.com/drive/18nOuelbT9TdJVocDRpr2pasuzHmsihss?usp=sharing) |
| Multi-task fine-tuning: datasets from several tasks in one training run | [Open](https://colab.research.google.com/drive/1vDjhX1luZ9LXa0s41IRw3JpDZ9EHpiiL?usp=sharing) |

## ⚖️ D. Preference alignment: DPO & ORPO

Training models to prefer better answers using pairs of preferred and rejected responses.

| Method | What it is | Colab |
|---|---|---|
| **DPO** | Direct Preference Optimization: learns from preference pairs directly, without a separate reward model | [Open](https://colab.research.google.com/drive/1KdZIeE2Q3A03kTagdFxkfaXzqJ73TjZ5?usp=sharing) |
| **ORPO** | Odds Ratio Preference Optimization: combines fine-tuning and preference alignment in a single step | [Open](https://colab.research.google.com/drive/1VG-JKBV89KGSn-r97wsB1z6hszvwYy-f?usp=sharing) |

## 🔁 E. Continued fine-tuning from a custom checkpoint

Resumes training from an earlier fine-tuned (SFT) checkpoint of **Llama 3** to strengthen domain-specific dialogue.

[Open in Colab](https://colab.research.google.com/drive/1YV4dMOBqGM6dn8YwfOlremI6oi_q28Bs?usp=sharing)

## 💬 F. Mental-health support chatbot

Fine-tunes **Phi-3** for supportive, empathetic conversation.

- **Data:** EmpatheticDialogues and a mental-health Q&A dataset
- **Template:** OpenChat

[Open in Colab](https://colab.research.google.com/drive/1N2ATLJezR7wOQ7C26CwcNNINBaFpqoqn?usp=sharing)

## 🚀 G. Export to Ollama & local inference

Exports a fine-tuned Unsloth model to **Ollama** and runs chat inference locally.

[Open in Colab](https://colab.research.google.com/drive/1faXDCrutStPdt43JiI0Hd57mEdufkRA6?usp=sharing)

---

## ▶️ Running the notebooks

Open a notebook in Google Colab, select a GPU runtime (**Runtime → Change runtime type → T4 GPU**) and run all cells. Unsloth is installed in the first cell.

---

<div align="center">

🔗 **See also:** [llm-finetuning-unsloth](https://github.com/rutuja-patil24/llm-finetuning-unsloth): full fine-tuning, LoRA, preference RL, GRPO reasoning training and continued pretraining of small LLMs

<sub>Built as part of CMPE 258 (Deep Learning) · MS Software Engineering · San José State University · Spring 2025</sub>

</div>
