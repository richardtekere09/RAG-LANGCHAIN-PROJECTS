# Explain Like I'm 5 (ELI5)


## Introduction
In this notebook, we'll set up a simple application to trace with LangSmith and using GROQ 


## Pre-work

### Create .env file

Follow the example in .env.example to fill in the necessary information to run the application.

### Install dependencies

Create a virtual enviornment
```
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies
```
pip install -r requirements.txt
```

## Running the Project

Now you're ready to run the notebooks! Use the command
```
jupyter notebook
```
in the root directory to open up the notebooks.

The notebooks are designed to be used in the following order:
1. eli5_tracing
2. eli5_prompting
3. eli5_experiment
