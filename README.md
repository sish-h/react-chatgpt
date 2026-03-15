# react-chatgpt
A React app that integrates with ChatGPT, allowing you to interact with the AI model directly in your browser.

## What it does
This app provides a simple interface to ask questions, provide prompts, and receive responses from ChatGPT. It's a great way to test the model's capabilities and explore its potential.

## Installation and Running
To get started, clone this repo and install the dependencies:
```bash
git clone https://github.com/your-username/react-chatgpt.git
cd react-chatgpt
npm install
```
Then, start the app:
```bash
npm start
```
Open your browser and navigate to `http://localhost:3000` to start interacting with ChatGPT.

## Example Usage
Try asking a question like "What is the capital of France?" or provide a prompt like "Write a short story about a character who discovers a hidden world." You can also experiment with different input formats, such as code or images.

Note: You'll need to provide your own ChatGPT API key to use this app. You can obtain one by signing up for the ChatGPT API through the official website. Once you have your API key, create a `.env` file in the root of this repo with the following content:
```makefile
REACT_APP_CHATGPT_API_KEY=your_api_key_here
```