# llmdep - Distributed LLM Evaluation Benchmark

[![Python](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)


Welcome to the llmdep tutorial. This document will help you quickly get started with this evaluation protocol to perform standardized assessments of Large Language Models (LLMs).

We always welcome user suggestions to continuously improve the llmdep protocol.

## Quick Start Roadmap

For a quick start, we recommend the following workflow:

* For first-time users, it is recommended to read the [System Overview](#System-Overview) and [Getting Started](#Getting-Started) sections to understand the overall architecture of the protocol.
* For users who want to start evaluating immediately, please read the [Client User Guide](#Client-User-Guide) section.
* If you need to integrate a new model, please refer to the [LLM Integration Guide](#LLM-Integration-Guide).
* If you need to add a new benchmark, please refer to the [Server Development Guide](#Server-Development-Guide).

---

## Table of Contents

* [System Overview](#System-Overview)
* [Getting Started](#Getting-Started)
* [Client User Guide](#Client-User-Guide)
* [LLM Integration Guide](#LLM-Integration-Guide)
* [Server Development Guide](#Server-Development-Guide)
* [Best Practices](#Best-Practices)

---

## System Overview

This protocol is a framework designed to evaluate the performance of Large Language Models (LLMs) across various benchmarks. Through a modular design, it achieves seamless collaboration between the Client, Server, and LLM components, supporting efficient evaluation workflows, congestion control, and flexible scalability.

The evaluation protocol utilizes a **three-tier architecture** design, including:

* **Client**: The control center of the evaluation process, responsible for coordinating interactions between models and benchmarks.
* **LLM**: The unified interface layer for Large Language Models, supporting standardized integration of multiple models.
* **Server**: The implementation layer for benchmarks, responsible for specific data preparation, evaluation logic, and metric calculation.

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                            Client                           │
│  ┌──────────────┐  ┌───────────────┐  ┌──────────────┐      │
│  │   API Layer  │  │Execution Logic│  │ Config Mgmt  │      │
│  └──────────────┘  └───────────────┘  └──────────────┘      │
└────────────────────┬────────────────────┬───────────────────┘
                     │                    │
                     ▼                    ▼
┌──────────────────────────┐    ┌──────────────────────────┐
│            LLM           │    │          Server          │
│  ┌──────────────────┐    │    │  ┌──────────────────┐    │
│  │    BaseModel     │    │    │  │   prepare_ques   │    │
│  │   (Base Class)   │    │    │  │ (Data Prep)      │    │
│  └──────────────────┘    │    │  └──────────────────┘    │
│  ┌──────────────────┐    │    │  ┌──────────────────┐    │
│  │    model.py      │    │    │  │   eval_script    │    │
│  │ (Implementation) │    │    │  │ (Eval Execution) │    │
│  └──────────────────┘    │    │  └──────────────────┘    │
└──────────────────────────┘    └──────────────────────────┘
```

![System Architecture Diagram](./source/tutorial_fig0.png)
---
## Getting Started

### Installation

#### Basic Installation

1. Install dependencies using a Conda environment

```bash
conda create -n benchserver python=3.9
conda activate benchserver

```

2. Install benchserver

```bash
pip install llmdep

```

## Client User Guide

The Client is the core control module of the evaluation system, responsible for connecting the Server and LLM components to implement automated evaluation workflows. For details, see the [Client Documentation](Client-en.md).

### Core Features

| Feature | Description |
| :---: | :--- |
| Modular Design | Clearly separates key functions such as Execution Logic, configuration management, and API interfaces |
| Auto-Discovery Mechanism | Automatically scans and loads available models and evaluation benchmarks |
| Congestion Control | Traffic control based on the token bucket algorithm, supporting dynamic concurrency adjustment |
| Rich API Interfaces | Supports full task lifecycle management including start, pause, resume, and query |
| Command Line Tools | Provides convenient CLI tools for direct control of the evaluation process |

### Directory Structure

```text
mep_client/
├── API/                  # API Interface Layer
│   ├── __init__.py
│   ├── auto_discover.py  # Auto-discovery Module
│   ├── clear_api.py
│   ├── evaluation_api.py # Evaluation API
│   └── main.py
├── run/                  # Execution Logic Layer
│   ├── utils/            # Utility Functions
│   │   ├── __init__.py
│   │   ├── generate_user_answers.py  # Generate User Answers
│   │   └── server_data_access.py     # Server Data Access
│   ├── all.json                      # Record of batch evaluation datasets
│   ├── generate_and_evaluate.py      # Generate and Evaluate a Single Model
│   ├── generate_and_evaluate_all.py  # Generate and Evaluate All Models
│   └── run.py            # Run Evaluation
├── config.py             # Configuration Management
├── final_results/        # Final Result Storage                
└── log/                  # Log Storage
    ├── ......  
    └── task_records.json # Task Status Log

```
### Quick Start

Parameters accepted by the llmdep toolkit:

```
positional arguments:
  {gen_eval,evaluate,list,batch,loadllm,loadbench,loadconfig,where,exportall,importall}
                        Available commands
    gen_eval            Generate model answers (with optional evaluation)
    evaluate            Evaluate existing results only
    list                List available benchmarks and models
    batch               Batch process multiple tasks from config file
    loadllm             Load a custom LLM model into llmdep
    loadbench           Load a custom benchmark into llmdep
    loadconfig          Load LLM configuration file
    where               Show llmdep package installation path
    exportall           Export all user configurations (models, benchmarks, config)
    importall           Import all configurations from an exported folder

optional arguments:
  -h, --help            show this help message and exit
```

#### 1. Single Model Evaluation

```bash
llmdep gen_eval \
    --model <model_name> \
    --benchmark <benchmark_name> \
    --batch_size 4 \
    --worker_nums 4 \
    --rate_limit 5 \
    --bucket_capacity 10 \
    --evaluate

```

**Parameter Descriptions**:

| Parameter | Description | Default Value |
| :---: | :--- | :---: |
| `--model` | Model name | - |
| `--benchmark` | Benchmark name | - |
| `--batch_size` | Batch size | 4 |
| `--worker_nums` | Number of worker threads | 2 |
| `--rate_limit` | Rate limit (requests/second) | 5 |
| `--bucket_capacity` | Token bucket capacity | 10 |
| `--limited_test` | Limited test mode | False |
| `--evaluate` | Execute evaluation | - |

#### 2. Batch Evaluation

Edit the `run/all.json` configuration file:

```json
[
    {
        "model": "qwen-plus",
        "benchmark": "M3KE"
    },
    {
        "model": "deepseek-r1",
        "benchmark": "BiPaR"
    }
]

```

Run batch evaluation:

```bash
llmdep batch
```

#### 3. Resume Evaluation

If an evaluation task is interrupted, you can use the resume function:

```bash
llmdep gen_eval \
    --run_id <task_run_tag> \
    --continue_generate \
    --evaluate

```

#### 4. Execute Evaluation Only

If answers have already been generated and you only want to run the evaluation:

```bash
llmdep evaluate \
    --run_tag <run_id> \
    --benchmark <benchmark_name>

```

#### 5. View Leaderboard

**Query results for all models on the same Benchmark**:

```python
from mep_client.API.evaluation_api import get_dataset_ranking

ranking = get_dataset_ranking(dataset_name="<benchmark_name>")
print(ranking)

```

Results are stored in `mep_client/final_results/<Benchmark>/all_results.json`, aggregating the leaderboard for all evaluations.

**Query results for all Benchmarks on the same model**:

```python
from mep_client.API.evaluation_api import get_model_benchmark_results

ranking = get_model_benchmark_results(model_name="<model_name>")
print(ranking)

```

### Other API Interfaces

You can also execute the following command in the project root directory to start the backend service and call the corresponding interfaces: mep_client/API/main.py

The specific functions and parameters are as follows, and the interface can be called using a `POST` request.

#### Start Evaluation Task

```python
from mep_client.API.evaluation_api import start_evaluation

result = start_evaluation(
    model_name="qwen-plus",
    benchmark="M3KE",
    batch_size=4,
    worker_nums=4,
    rate_limit=5.0,
    bucket_capacity=10.0
)
# Returns: {"run_id": "xxx"}

```

#### Pause/Resume Task

```python
from mep_client.API.evaluation_api import pause_evaluation, continue_evaluation

# Pause task
pause_evaluation(run_id="xxx")

# Resume task
continue_evaluation(run_id="xxx")

```

#### Query Task Status

```python
from mep_client.API.evaluation_api import get_task_status

status = get_task_status(run_id="xxx")
# Returns: {"status": "running|paused|completed|failed", ...}

```

#### Query Evaluation Results

```python
from mep_client.API.evaluation_api import get_evaluation_result_by_run_id

results = get_evaluation_result_by_run_id(run_id="xxx")

```

### Task Status Descriptions

| Status | Meaning |
| --- | --- |
| `running` | The task is currently executing |
| `completed` | The task has successfully finished |
| `paused` | The task is paused and can be resumed later |
| `failed` | The task execution failed |

---
## LLM Integration Guide

The LLM component is responsible for the unified management of various Large Language Model integrations, providing a standardized invocation interface. For details, see the [LLM Documentation](LLM-en.md).

### Directory Structure

```
llm/
├── BaseModel.py           # Model base class
├── config.py              # Model configuration
├── deepseek-chat/         # DeepSeek model
│   ├── model.py
│   ├── model_card.json
│   └── __init__.py
├── qwen_plus/             # Qwen model
│   ├── model.py
│   ├── model_card.json
│   └── __init__.py
└── ...

```

### Steps to Integrate a New Model

#### 1. Create Model Directory

```bash
mkdir llm/<model_name>
touch llm/<model_name>/__init__.py
llmdep loadllm <model_name>
```

#### 2. Register Model Configuration

Register the model in `config.py`:

```Python
MODEL_REGISTRY = {
    "new_model": {
        "module": "new_model_module.model",  # Path to the model implementation module
        "class": "Model",  # Name of the model class
        "args": {  # Model configuration parameters
            "api_url": os.getenv(
                "NEW_MODEL_API_URL",
                "https://api.newmodel.com/v1/chat/completions"
            ),  # API endpoint URL
            "api_key": os.getenv(
                "NEW_MODEL_API_KEY",
                "sk-newmodel-api-key"
            ),  # API key for authentication
            "max_retries": int(
                os.getenv("MAX_RETRIES", "5")
            ),  # Maximum number of retry attempts
        },
    },
}
```

Then:
```
llmdep loadconfig config.py
```
Next, you need to create a dedicated subdirectory for the new model and add two files within this directory:

- **`model_card.json`**: Defines the basic configuration and metadata of the new model.
- **`model.py`**: Contains the implementation code of the new model.

#### 3. Write model.py

```python
# llm/<model_name>/model.py
from llm.BaseModel import BaseModel
import requests
import json

class Model(BaseModel):
    def __init__(self, args):
        super().__init__(args)
        self.api_url = args.api_url
        self.api_key = args.api_key
        self.max_retries = args.max_retries
    
    def call_with_prompt(self, input_data):
        """
        Core invocation function, must be implemented
        Returns a unified format: {"code": 200, "content": "...", "error": "NULL"}
        """
        # Process input
        prompt = ""

        if isinstance(input_data, str):
            prompt = input_data
        elif isinstance(input_data, (list, tuple)) and len(input_data) > 0:
            prompt = input_data[0]
        elif isinstance(input_data, dict):
            prompt = input_data.get("prompt", "")
        if not prompt:
            return json.dumps({
                "code": 400,
                "content": "",
                "error": "No prompt provided"
            })
        
        # Call API
        # ... Implement model invocation logic
        
        return json.dumps({
            "code": 200,
            "content": generated_text,
            "error": "NULL"
        })

```

The status code mapping should satisfy the protocol requirements. Refer to the [Status Code Specification](#Status-Code-Specification) for details.

#### 4. Define the Model Configuration in `model_card.json`

```json
{
  "model_name": "new_model",
  "engine": "new_model_engine",
  "api_entry": "new_model.model.Model",
  "rate_limit": {
    "rpm": 50,
    "tpm": 30000
  },
  "batch_size": 5,
  "supports": {
    "max_tokens": 2048,
    "streaming": false,
    "few_shot": true,
    "json_mode": true
  }
}

```

- **`model_name`**: Specifies the name of the new model.
- **`engine`**: Specifies the engine name used by the model.
- **`api_entry`**: Specifies the API entry path of the model.
- **`rate_limit`**: Defines API rate-limiting constraints, including requests per minute (`rpm`) and tokens per minute (`tpm`).
- **`batch_size`**: Specifies the batch size per request.
- **`supports`**: Describes additional capabilities supported by the model, such as `max_tokens` (maximum token limit), `streaming` (whether streaming generation is supported), `few_shot` (whether few-shot learning is supported), and `json_mode` (whether JSON mode is supported).

### Status Code Specification

Status codes are used to indicate the outcome of request processing. Their specific meanings are defined as follows:

| Code |        Meaning        |                        Usage / Notes                        |
| :--: | :-------------------: | :---------------------------------------------------------: |
| 200  |          OK           |       Request successful; content contains the result       |
| 400  |      Bad Request      |    Invalid parameters, input too long, or missing prompt    |
| 401  |     Unauthorized      |           Invalid API key or unauthorized access            |
| 402  |    Quota Exhausted    |                 Insufficient account quota                  |
| 403  |       Forbidden       |           Content violation or LLM safety refusal           |
| 404  |       Not Found       |                Requested resource not found                 |
| 429  |   Too Many Requests   | Concurrency or rate limit exceeded; auto-throttling applied |
| 500  | Internal Server Error |              Server error or unknown exception              |
| 503  |  Service Unavailable  |        Maximum retries exceeded or model unavailable        |

---
## Server Development Guide

The Server is the implementation module for evaluation benchmarks, responsible for evaluation data preparation, answer assessment, and metric calculation. For details, see the [Server Documentation](Server-en.md).

### Directory Structure

```
method_server/
└── <Benchmark Name>/           # Benchmark name, e.g., BiPaR, M3KE, etc.
    ├── dataset_card.json       # Benchmark metadata configuration file
    ├── data/                   # Evaluation data directory
    │   └── files               # Evaluation data files
    ├── methods/                # Evaluation method implementation
    │   ├── __init__.py         # Package initialization file
    │   ├── prepare_ques.py     # Question preparation module
    │   └── eval_script.py      # Evaluation execution module
    └── cache/                  # Runtime cache directory (auto-generated)
        └── <Model Name>/       # Organized by model name
            └── <Run ID>/       # Organized by run ID
                ├── <Subtask>.jsonl  # Answers generated by the model
                └── evaluation_report.json  # Evaluation report

```

### Developing a New Evaluation Benchmark

#### 1. Create Directory Structure

```bash
mkdir -p <Benchmark_Name>/data/
mkdir -p <Benchmark_Name>/methods
touch <Benchmark_Name>/methods/__init__.py
llmdep loadbench <Benchmark_Name>
```

#### 2. Create dataset_card.json

```json
{
  "benchmark_name": "Benchmark Name",
  "description": "Benchmark detailed description",
  "version": "Version number",
  "created_date": "Creation date",
  "task_type": "Task type",
  "domains": ["Domain 1", "Domain 2"],
  "metrics": ["Metric 1", "Metric 2"],
  "subtasks": ["Subtask 1", "Subtask 2"],
  "data_size": {
    "total": Total Number of Questions,
    "subtasks": {
      "Subtask 1": Number of Questions,
      "Subtask 2": Number of Questions
    }
  },
  "author": "Author information",
  "license": "License information",
  "evaluation_settings": {
    "max_length": Maximum answer length,
    "timeout": Timeout duration,
    "other_settings": "Other settings"
  },
  "prepare_function": "Function path for preparing the question list",
  "evaluate_function": "Function path for executing the evaluation"
}

```

#### 3. Prepare Data

Prepare the data and place it in the designated path (`method_server/<Benchmark Name>/data/`); any format (e.g., JSON, CSV, etc.) is supported.

#### 4. Implement prepare_ques.py

Define `prepare_question_list()` to return a list of questions; `get_golden_answers()` and `get_generated_answers()` are used to load answers. Example:

```python
# method_server/<Benchmark_name>/methods/prepare_ques.py
import json
import os

def prepare_question_list():
    """
    Prepare a list of evaluation questions.
    Return format: {subtask_name: {"queries": [...], "ids": [...]} }
    """
    data_dir = os.path.join(os.path.dirname(__file__), "..", "data", "user_ques")
    result = {}
    
    # Load data files
    for filename in os.listdir(data_dir):
        if filename.endswith('.json'):
            subtask_name = filename.replace('.json', '')
            filepath = os.path.join(data_dir, filename)
            
            with open(filepath, 'r', encoding='utf-8') as f:
                data = json.load(f)
            
            queries = []
            ids = []
            for item in data:
                # Combine prompt
                query = f"{item['Prompt']}\n{item['Input']}\n{item['Post']}"
                queries.append(query)
                ids.append(item['Id'])
            
            result[subtask_name] = {
                "queries": queries,
                "ids": ids
            }
    
    return result

def get_golden_answers():
    """Get the golden standard answers"""
    answer_dir = os.path.join(os.path.dirname(__file__), "..", "data", "answer")
    # ... Implement the logic to load answers
    return golden_answers

def get_generated_answers(model_name, run_tag):
    """Get the answers generated by the model"""
    cache_dir = os.path.join(
        os.path.dirname(__file__), "..", "cache",
        model_name, run_tag
    )
    # ... Implement the logic to read the answers
    return generated_answers
```

#### 5. Implement eval_script.py

```python
# method_server/MyBenchmark/methods/eval_script.py

from operator import itemgetter
from method_server.eval.icl_evaluator import EMEvaluator, F1Evaluator
from method_server.eval.utils.text_postprocessors import filter_unrecorded_data
from method_server.MyBenchmark.methods.prepare_ques import get_golden_answers, get_generated_answers

def evaluate(model_name, run_tag):
    """
    Execute evaluation and calculate performance metrics
    
    Args:
        model_name: Model name
        run_tag: Run identifier
        
    Returns:
        dict: Evaluation results
    """
    # Get standard answers and generated answers
    golden_map = get_golden_answers()
    generated_map = get_generated_answers(model_name, run_tag)
    
    subtask_performance = {}
    detailed_scores = []
    
    # Evaluate each subtask
    for subtask_name, golden_answers in golden_map.items():
        generated_answers = generated_map.get(subtask_name, [])
        
        # Sort by ID
        golden_sorted_by_id = sorted(golden_answers, key=itemgetter('Id'))
        generated_sorted_by_id = sorted(generated_answers, key=itemgetter('id'))
        
        # Prepare evaluation data
        processed_golden_list = []
        golden_id_list = []
        for item in golden_sorted_by_id:
            processed_golden_list.append([item['Golden Answer']])
            golden_id_list.append(item['Id'])
        
        processed_generated_list = []
        generated_id_list = []
        for item in generated_sorted_by_id:
            processed_generated_list.append(item['ans'])
            generated_id_list.append(item['id'])
        
        # Filter unrecorded data
        filtered_preds, filtered_refs, filtered_ids = filter_unrecorded_data(
            processed_generated_list, generated_id_list, 
            processed_golden_list, golden_id_list
        )
        
        # Calculate evaluation metrics
        em_evaluator = EMEvaluator()
        f1_evaluator = F1Evaluator()
        
        performance = em_evaluator.score(filtered_preds, filtered_refs)
        performance.update(f1_evaluator.score(filtered_preds, filtered_refs))
        performance.update({
            "count_of_submitted_valid_data": len(filtered_refs),
            "count_of_total_data": len(golden_id_list)
        })
        
        subtask_performance[subtask_name] = performance
        
        # Collect detailed scores
        for i in range(len(filtered_preds)):
            item_metrics = em_evaluator.score([filtered_preds[i]], [filtered_refs[i]])
            item_metrics.update(f1_evaluator.score([filtered_preds[i]], [filtered_refs[i]]))
            record = {
                "id": filtered_ids[i],
                "golden_answer": filtered_refs[i][0],
                "generated_answer": filtered_preds[i]
            }
            record.update(item_metrics)
            detailed_scores.append(record)
    
    # Calculate overall performance
    overall_performance = {}
    if subtask_performance:
        metrics = ["exact_match", "f1_score"]
        for metric in metrics:
            total = sum(perf.get(metric, 0.0) for perf in subtask_performance.values())
            overall_performance[metric] = total / len(subtask_performance)
        
        total_valid = sum(perf.get("count_of_submitted_valid_data", 0) for perf in subtask_performance.values())
        total_data = sum(perf.get("count_of_total_data", 0) for perf in subtask_performance.values())
        overall_performance["count_of_submitted_valid_data"] = total_valid
        overall_performance["count_of_total_data"] = total_data
    
    # Build evaluation report
    evaluation_report = {
        "overall_performance": overall_performance,
        "subtask_performance": subtask_performance,
        "detailed_scores": detailed_scores
    }
    
    return evaluation_report

```

Developers can also choose not to use the evaluation metric scripts provided by the system and instead implement completely custom evaluation logic. Custom evaluation logic is suitable for benchmarks with special evaluation needs, such as multiple-choice questions, subjective questions, code evaluation, etc. Below are the detailed steps and examples for implementing custom evaluation:

**Basic Steps for Custom Evaluation**:

1. **Load Reference Answers**: Load standard answers from data files or other sources.
2. **Read Model Answers**: Read model-generated answers from the cache directory.
3. **Data Preprocessing**: Perform necessary preprocessing on model answers and reference answers, such as format conversion and cleaning.
4. **Implement Evaluation Logic**: Design evaluation algorithms based on task characteristics.
5. **Calculate Performance Metrics**: Compute the model's performance metrics on the benchmark.
6. **Construct Evaluation Report**: Build the evaluation report according to the specified format.

As shown below:

```python
# method_server/MyBenchmark/methods/eval_script.py

import os
import json
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity


def evaluate(model_name, run_tag):
    """
    Execute evaluation and calculate performance metrics
    
    Args:
        model_name: Model name
        run_tag: Run identifier
        
    Returns:
        dict: Evaluation results
    """
    # 1. Load standard answers
    golden_answers = get_golden_answers()
    
    # 2. Read model answers
    generated_answers = get_generated_answers(model_name, run_tag)
    
    subtask_performance = {}
    detailed_scores = []
    
    # 3. Evaluate each subtask
    for subtask_name, golden_data in golden_answers.items():
        generated_data = generated_answers.get(subtask_name, [])
        
        total_count = len(golden_data)
        valid_count = len(generated_data)
        
        # 4. Calculate semantic similarity
        similarity_scores = []
        
        for golden_item in golden_data:
            qid = golden_item['Id']
            golden_answer = golden_item['Golden Answer']
            
            # Find the corresponding model answer
            generated_item = next((item for item in generated_data if item['id'] == qid), None)
            if not generated_item:
                # Model did not generate an answer, treat similarity as 0
                similarity_scores.append(0.0)
                detailed_scores.append({
                    "id": qid,
                    "golden_answer": golden_answer,
                    "generated_answer": "",
                    "similarity": 0.0
                })
                continue
            
            model_answer = generated_item['ans']
            
            # Calculate semantic similarity
            similarity = calculate_similarity(golden_answer, model_answer)
            similarity_scores.append(similarity)
            
            detailed_scores.append({
                "id": qid,
                "golden_answer": golden_answer,
                "generated_answer": model_answer,
                "similarity": similarity
            })
        
        # 5. Calculate average similarity
        avg_similarity = sum(similarity_scores) / len(similarity_scores) if similarity_scores else 0.0
        
        subtask_performance[subtask_name] = {
            "average_similarity": avg_similarity * 100,
            "count_of_submitted_valid_data": valid_count,
            "count_of_total_data": total_count
        }
    
    # 6. Calculate overall performance
    overall_performance = {}
    if subtask_performance:
        total_similarity = sum(perf['average_similarity'] * perf['count_of_total_data'] for perf in subtask_performance.values())
        total_data = sum(perf['count_of_total_data'] for perf in subtask_performance.values())
        overall_similarity = total_similarity / total_data if total_data > 0 else 0.0
        
        overall_performance = {
            "average_similarity": overall_similarity,
            "count_of_submitted_valid_data": sum(perf['count_of_submitted_valid_data'] for perf in subtask_performance.values()),
            "count_of_total_data": total_data
        }
    
    # 7. Build evaluation report
    evaluation_report = {
        "overall_performance": overall_performance,
        "subtask_performance": subtask_performance,
        "detailed_scores": detailed_scores
    }
    
    return evaluation_report


def calculate_similarity(text1, text2):
    """
    Calculate semantic similarity between two texts
    
    Args:
        text1: First text
        text2: Second text
        
    Returns:
        float: Similarity score, range 0-1
    """
    # Use TF-IDF and cosine similarity to calculate semantic similarity
    vectorizer = TfidfVectorizer(stop_words='english')
    try:
        tfidf_matrix = vectorizer.fit_transform([text1, text2])
        similarity = cosine_similarity(tfidf_matrix[0:1], tfidf_matrix[1:2])[0][0]
        return similarity
    except:
        # Handle exceptions
        return 0.0

```

The function returns a dictionary containing the following fields:

- **overall_performance**: Dictionary, overall performance metrics
- **subtask_performance**: Dictionary, performance metrics for each subtask (optional, can be omitted for single-task benchmarks)
- **detailed_scores**: List, detailed score for each question (optional, depending on benchmark requirements)

Example:

```
{
    "overall_performance": {
        "<Metric Name 1>": Value,  # e.g., exact_match, f1_score, etc.
        "<Metric Name 2>": Value,
        "count_of_submitted_valid_data": Integer,  # Amount of valid submitted data
        "count_of_total_data": Integer  # Total amount of data
    },
    "subtask_performance": {  # Required for multi-subtask benchmarks
        "<Subtask Name 1>": {
            "<Metric Name 1>": Value,
            "<Metric Name 2>": Value,
            "count_of_submitted_valid_data": Integer,
            "count_of_total_data": Integer
        },
        "<Subtask Name 2>": {
            # Same as above
        }
    },
    "detailed_scores": [  # Optional, depending on benchmark requirements
        {
            "id": "Question unique identifier",
            "golden_answer": "Standard answer",
            "generated_answer": "Answer generated by the model",
            "<Metric Name 1>": Value,
            "<Metric Name 2>": Value
        },
        {
            # Detailed scores for more questions...
        }
    ]
}

```

### Built-in Evaluation Metrics

| Evaluator | Description | Use Case |
| :--- | :--- | :--- |
| `EMEvaluator` | Exact Match | High precision requirements |
| `F1Evaluator` | F1 Score | Answers with multiple valid phrasings |
| `AUCROCEvaluator` | AUC-ROC Score | Classification tasks |
| `MatchAccEvaluator` | Matching Accuracy | Logic/Judgment in answers |
| `JiebaRougeEvaluator` | Chinese ROUGE | Chinese text generation |
| `AccEvaluator` | Accuracy | Classification tasks |
| `RougeEvaluator` | ROUGE Score | Text generation tasks |
| `SacreBleuEvaluator` | SacreBLEU | Machine translation |
| `SquadEvaluator` | SQuAD F1 | Question answering tasks |

### Using Built-in Evaluators

Example below: Refer to the Server documentation for more details.

```python
from method_server.eval.icl_evaluator import EMEvaluator, F1Evaluator
from method_server.eval.icl_evaluator import SacreBleuEvaluator

# Initialize evaluators
sacrebleu_evaluator = SacreBleuEvaluator()
em_evaluator = EMEvaluator()
f1_evaluator = F1Evaluator()
...

# Calculate scores
# predictions: List of model predictions
# references: List of reference answers (2D list)
em_score = em_evaluator.score(predictions, references)
f1_score = f1_evaluator.score(predictions, references)
performance = sacrebleu_evaluator.score(predictions, references)

```

---
## Best Practices

### Performance Optimization Suggestions

1. **Set Concurrency Parameters Reasonably**
* Adjust `rate_limit` and `worker_nums` according to the rate limits of the model API.
* Recommended initial values: `rate_limit=5`, `worker_nums=4`.


2. **Use Batch Evaluation**
* Configure batch tasks via `all.json` to improve efficiency.



### Troubleshooting

| Issue | Solution |
| --- | --- |
| Frequent 429 Errors | Decrease `rate_limit` or `worker_nums` |
| Task Interrupted | Use `--continue_generate` to resume |
| Model Not Found | Check `model_card.json` and `config.py` configurations |
| Benchmark Not Found | Check the function paths in `dataset_card.json` |

### LLM Best Practices

#### Error Handling and Retry Mechanism

When the API returns a non-`200` status code, the function handles the error based on its specific type:

- If the error is related to authentication failure, content policy violations, or rate limiting, the function immediately returns the corresponding error message.
- For other types of errors, the function retries the request multiple times (with the maximum number of retries specified by `max_retries`). The retry strategy is dynamically adjusted based on the error type, such as using exponential backoff.

**Example code:**

```Python
retry_count = 0
last_error = "NULL"

while retry_count <= self.max_retries:
    try:
        # Send request and get response
        response = requests.post(self.api_url, headers=headers, json=body, timeout=30)

        # Handle successful response
        if response.status_code == 200:
            data = response.json()
            text = data.get("choices", [{}])[0].get("message", {}).get("content", "")
            unified_code = self._map_deepseek_code_to_unified_code(200)
            return json.dumps(self._create_response_json(unified_code, text, "NULL"), ensure_ascii=False)

        else:
            # Handle error response
            try:
                error_data = response.json()
            except:
                error_data = {"error": response.text}
            
            unified_code = self._map_deepseek_code_to_unified_code(response.status_code, error_data)

            # Handle specific errors
            if unified_code == 401 or unified_code == 403:
                return json.dumps(self._create_response_json(unified_code, "", "Authentication or Access Error"), ensure_ascii=False)

            # Retry
            retry_count += 1
            last_error = str(error_data)
            time.sleep(0.5 * retry_count)  # Exponential backoff

    except Exception as e:
        retry_count += 1
        last_error = traceback.format_exc()
        if retry_count <= self.max_retries:
            time.sleep(0.5 * retry_count)
```

### Server Best Practices

#### 1. Handling Edge Cases

When implementing custom evaluation logic, pay attention to handling the following edge cases:

1. **Model did not generate an answer**: The model might fail to generate an answer due to timeout, errors, etc.
2. **Incorrect answer format**: The answer generated by the model might not match the expected format
3. **Multiple correct answers**: Some questions might have multiple correct answers
4. **Partially correct**: Some questions might need to consider partially correct situations
5. **Special characters and spaces**: Special characters and spaces in the text need to be handled

#### 2. Best Practices for Constructing Evaluation Reports

1. **Ensure correct report format**: Strictly build the evaluation report according to the specified format
2. **Include detailed information**: Include enough detailed information in detailed_scores to facilitate analysis
3. **Process all subtasks**: Ensure all subtasks are evaluated
4. **Calculate valid data amount**: Accurately calculate the amount of valid submitted data and the total amount of data
5. **Provide meaningful metrics**: Choose meaningful performance metrics relevant to the task

---