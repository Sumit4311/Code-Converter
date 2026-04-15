# README.md

# Code Converter

This project is a Python-based code converter that utilizes AI models to convert Python code into C++. It includes various functions for optimizing code, executing both Python and C++ code, and provides a user-friendly interface using Gradio.

## Purpose

The main goal of this project is to facilitate the conversion of Python code to high-performance C++ code, enabling users to leverage the speed and efficiency of C++ while maintaining the functionality of their original Python code.

## Setup

To set up this project, you need to install the required dependencies. You can do this by running:

```
pip install -r requirements.txt
```

## Usage

1. Open the `code.ipynb` file in a Jupyter Notebook environment.
2. Follow the instructions in the notebook to input your Python code.
3. Choose the desired AI model for conversion (GPT or GEMINI).
4. Click the "Convert code" button to generate the C++ code.
5. You can also run the converted C++ code directly from the interface.

## Dependencies

This project requires the following Python libraries:

- openai
- google-generativeai
- gradio
- python-dotenv

Make sure to have these installed before running the project.