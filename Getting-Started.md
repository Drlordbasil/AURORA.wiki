
### Getting Started

#### Prerequisites

Before you begin, ensure you have the following installed on your system:

1. **Python 3.12** - [Download Python](https://www.python.org/downloads/)
2. **Git** - [Download Git](https://git-scm.com/downloads)

#### Installation

1. **Clone the Repository**

    Open a terminal and run:
    ```
    git clone https://github.com/Drlordbasil/AURORA.git
    cd AURORA
    ```

2. **Install Dependencies**

    Install the required Python libraries:
    ```
    pip install -r requirements.txt
    ```

3. **Download Models**

    Ensure you have the necessary models downloaded and configured from Groq and Ollama.

    - Groq Models: [Groq Models Documentation](https://console.groq.com/docs/models)
    - Ollama Models: [Ollama Embedding Models](https://ollama.com/blog/embedding-models), [Ollama Llama3](https://ollama.com/library/llama3)

4. **Setup Environment Variables**

    You may need to set up environment variables for accessing certain APIs. Add them to your environment or a `.env` file in the project directory.

    ```
    GROQ_API_KEY=your_groq_api_key

    ```

5. **Install Ollama Python Library**

    Install the Ollama Python library:
    ```
    pip install ollama
    ```

    Ensure you have a local Ollama server running. You can download and set up the server by running:
    ```
    curl https://ollama.ai/install.sh | sh
    ollama serve
    ```

6. **Using the Ollama Python Library**

    Here is a basic example of how to use the Ollama Python library to interact with a language model:
    ```python
    import ollama

    response = ollama.chat(model='llama3', messages=[
        {'role': 'user', 'content': 'Why is the sky blue?'}
    ])
    print(response['message']['content'])
    ```

    For more advanced usage, including streaming responses and custom clients, refer to the [Ollama documentation](https://github.com/ollama/ollama-python)【22†source】【23†source】【24†source】【25†source】【26†source】.

#### Running the Application

To start the application, run:
```
python main.py
```

