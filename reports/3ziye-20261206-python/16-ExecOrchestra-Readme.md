<div align="center">
  <p>
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="execorchestra/docs/assets/wordmark-dark.svg">
      <img src="execorchestra/docs/assets/wordmark-light.svg" width="440" alt="ExecOrchestra">
    </picture>
  </p>
  <h3>Heterogeneous Resource Routing and Orchestration</h3>
  <p>Coordinate tools, models, skills, and agents through executable plans.</p>
  <p>
    <a href="#quick-start"><img src="execorchestra/docs/assets/nav-start-en.svg" height="28" alt="Quick start"></a>&nbsp;
    <a href="#documentation"><img src="execorchestra/docs/assets/nav-docs-en.svg" height="28" alt="Documentation"></a>&nbsp;
    <a href="https://huggingface.co/datasets/Some-thy/CoEvoke"><img src="execorchestra/docs/assets/nav-hugging-face.svg" height="28" alt="View CoEvoke on Hugging Face"></a>
  </p>
  <p><strong>English</strong> · <a href="README-zh.md">简体中文</a></p>
</div>

<a id="overview"></a>

## ✨ Overview

**ExecOrchestra** is a heterogeneous resource orchestration framework for complex tasks. It combines tools, models, skills, and agents into executable workflows, allocating generative processing and direct execution as needed. Tools handle explicitly specified operations, while models and agents contribute where generation, judgment, or interaction is required. Clear execution records, intermediate artifacts, and delivered results help developers follow progress, diagnose issues, and extend their applications.

<a id="framework"></a>

## 🧩 System framework

<p align="center">
  <a href="execorchestra/docs/assets/framework-overview.png">
    <img src="execorchestra/docs/assets/framework-overview.png" width="100%" alt="ExecOrchestra framework: task workflow, typed candidate construction across heterogeneous resources, and Direct, Localized, and Extended execution modes.">
  </a>
</p>

Organize heterogeneous resources around task requirements and determine the generative scope of each subtask.
<a id="execution-modes"></a>

### Three execution modes

A plan gives the model as much control as the subtask calls for:

| Execution mode | How the work gets done |
| --- | --- |
| <img src="execorchestra/docs/assets/mode-direct.svg" width="28" height="28" align="middle" alt=""> **Direct** | The plan fixes the operations and their inputs. Tools carry them out without an intermediate model call. |
| <img src="execorchestra/docs/assets/mode-localized.svg" width="28" height="28" align="middle" alt=""> **Localized** | The plan gives a model a specific job, such as writing a short processing script. Tools do the reading, writing, or computation. |
| <img src="execorchestra/docs/assets/mode-extended.svg" width="28" height="28" align="middle" alt=""> **Extended** | A model or agent can inspect a tool’s response and choose its next action within the permitted tools and session limits. |

<a id="quick-start"></a>

## 🚀 Quick start

### 📋 Prerequisites

- **Operating system**: Linux x86-64
- **Python**: 3.11 or higher
- **Tools**: Git, Conda, and a running Docker Engine accessible to your user
- **Model services**: A compatible LLM API and Embedding model services (`Qwen3-Embedding-4B` by default).

### 📦 Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/AgenticOrgLab/ExecOrchestra.git
   cd ExecOrchestra/execorchestra
   ```
2. **Set the environment and install dependencies**

   ```bash
   conda create -n execorchestra python=3.11 -y
   conda activate execorchestra
   python -m pip install torch==2.11.0 --index-url https://download.pytorch.org/whl/cpu
   python -m pip install -r requirements.txt
   python -m scripts.prepare_release init
   test -f .env || cp .env.example .env
   ```

3. **Build the Docker tool environment**

   ```bash
   docker build -f sgar_mvp/docker/Dockerfile.runtime -t sgar-runtime:rc1 .
   python -m sgar_mvp.scripts.seal_rc1_runtime
   ```

4. **Prepare the embedding model service**

   For local deployment, install the embedding environment and download the pinned model and tokenizer.

   ```bash
   conda create -n execorchestra-embedding python=3.11 -y
   conda run -n execorchestra-embedding python -m pip install -r requirements-embedding.txt
   python -m scripts.download_embedding
   ```

   Downloads are stored under `.cache/embedding-model` and `.cache/embedding-tokenizer`.

<details>
<summary>Using an existing embedding service instead</summary>

Skip the embedding environment and model-weight download above. Download only the matching tokenizer:

```bash
python -m scripts.download_embedding --tokenizer-only
```

In `sgar_mvp/config/embedding_release.json`, set `runtime.api_endpoint_url` to the full embeddings URL and `runtime.api_model_id` to its served model name. Keep `runtime.tokenizer_path` as `.cache/embedding-tokenizer`. The endpoint must use the configured Qwen3-Embedding-4B revision and return normalized 2,560-dimensional vectors.

</details>

### 🔑 Configuration

1. **Fill in API endpoints and keys**

   Edit `ExecOrches