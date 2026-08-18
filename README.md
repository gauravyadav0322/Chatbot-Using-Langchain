# Chatbot-Using-Langchain

## About The Project

Welcome to LangChain ChatBot, a streamlined chat application powered by LangChain and OpenAI's text-davinci-003 model. Engage in dynamic conversations by entering your queries and witnessing the model's responses. The app is built using Streamlit, providing an intuitive interface for an immersive language interaction experience. Join the conversation and explore the possibilities of natural language processing!

## Built With

* LangChain
* OpenAI
* HuggingFace Hub
* Streamlit

## Getting Started

This section will help you set up and run the project locally.

To get a local copy up and running, follow these simple steps.

## Installation Steps

### Option 1: Installation from GitHub

Follow these steps to install and set up the project directly from the GitHub repository.

### 1. Clone the Repository

Open your terminal or command prompt and navigate to the directory where you want to install the project.

Run the following command:

```bash
git clone https://github.com/gauravyadav0322/Chatbot-Using-Langchain.git
```

Navigate to the project directory:

```bash
cd Chatbot-Using-Langchain
```

### 2. Create a Virtual Environment

Creating a virtual environment is optional but recommended to manage project dependencies separately.

Using Conda:

```bash
conda create -p <Environment_Name> python=<python_version> -y
```

Activate the environment:

```bash
conda activate <Environment_Name>/
```

Alternatively, you can use Python's built-in virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

Install the required dependencies using:

```bash
pip install -r requirements.txt
```

### 4. Run the Project

Start the application using:

```bash
python app.py
```

### 5. Access the Project

Open your web browser and access the application using the URL provided by the application.

## API Key Usage

This project utilizes the OpenAI API for generating chatbot responses. To run the chatbot, you need to obtain an OpenAI API key.

## Obtaining an OpenAI API Key

### Sign Up on OpenAI Platform

If you don't already have an account, create an account on the OpenAI platform.

### Create a New API Key

After signing in, navigate to the API key section and create a new API key.

### Copy Your API Key

Copy the generated API key and keep it secure.

## Adding API Key to the Project

### 1. Create a `.env` File

In the project's root directory, create a file named:

```text
.env
```

### 2. Add the API Key

Open the `.env` file and add your API key:

```env
OPENAI_API_KEY=your-api-key
```

Replace `your-api-key` with your actual OpenAI API key.

## Using the API Key in the Project

The project reads the API key from the `.env` file using the `python-dotenv` library. Once the API key is configured, the chatbot can use the OpenAI API to generate responses.

> **Note:** Never share your API key publicly or commit your `.env` file to GitHub. Make sure `.env` is included in your `.gitignore` file.

## Contributing

Contributions are welcome and greatly appreciated.

If you have a suggestion that would make this project better, feel free to fork the repository and create a pull request. You can also open an issue for bugs, improvements, or feature requests.

### Contribution Steps

1. Fork the Project
2. Create your Feature Branch
3. Commit your Changes
4. Push the Branch
5. Open a Pull Request

If you find this project useful, don't forget to give it a ⭐ star!

## License

Distributed under the MIT License. See `LICENSE.txt` for more information.

## Contact

**Gaurav Yadav**

GitHub: [@gauravyadav0322](https://github.com/gauravyadav0322)

Repository: [Chatbot-Using-Langchain](https://github.com/gauravyadav0322/Chatbot-Using-Langchain)

## Acknowledgements

We would like to express our gratitude to the developers and organizations whose tools and resources contributed to this project.

Special thanks to:

* LangChain
* OpenAI
* Hugging Face
* Streamlit

Thank you for supporting and contributing to the open-source community.
