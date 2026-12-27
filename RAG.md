### What is information Retrieval (IR)
is the process of finding relevant information from a large collection of documents based on a user's query.
IR = Searching for the information that best matches a question.


## Chunking
Its the first part in _Retrieval Augmented Generation_ Where you have the row data as large files and you should chunk it into small parts(chunks of text) with a maximum lengh of 2000 charracter. 



---
## Loading the LLM
**Where does the LLM actually live**
First, an LLM is not simply a Python library or a class. It is a trained neural network consisting of millions or billions of parameters (weights).
for example this model : `Qwen/Qwen3-0.6B`
==This is a model identifier on the Hugging Face Hub.==
![[model.png|730]]

> When you execute : 
```python
model = AutoModelForCausalLM.from_pretrained(model_name)
```
Transformers looks for the model files in this order:
1. The local path, if `model_name` points to a local directory.
2. The Hugging Face Hub, if `model_name` is a repository identifier and the files aren't already cached locally.
### 1. Why do we use Transformers?
Think of Transformers as an interface between your Python application and the model.
> Without Transformers you'll need manually Read model configuration, Load millions of parameters from files, Initialize the model...

Transformers provides standardized classes and methods acting like an API to use the llm.

### 2. What the Transformer provide for my project:
```python
from transformers import AutoTokenizer, AutoModelForCausalLM
```
**1. AutoTokenizer**
