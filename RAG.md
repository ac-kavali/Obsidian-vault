


## Chunking
Its the first part in _Retrieval Augmented Generation_ Where you have the row data as large files and you should chunk it into small parts(chunks of text) with a maximum lengh of 2000 charracter. 



---
## Loading the LLM
**Where does the LLM actually live**
First, an LLM is not simply a Python library or a class. It is a trained neural network consisting of millions or billions of parameters (weights).
for example this model : `Qwen/Qwen3-0.6B
==This is a model identifier on the Hugging Face Hub.==
![[model.png|730]]

> When you execute : 
```python
model = AutoModelForCausalLM.from_pretrained(model_name)
```
Transformers looks for the model files in this order: