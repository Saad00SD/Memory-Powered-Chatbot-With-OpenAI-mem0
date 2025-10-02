# Memory-Powered-Chatbot-With-LangChain

This repository contains the implementation of an interactive memory-powered chatbot that uses LangChain and OpenAI (GPT-4o-mini) along with a memory store powered by `mem0ai` and `ChromaDB`. The chatbot retains conversation history and context between queries to provide a more personalized user experience.

## Features:
- Utilizes LangChain for OpenAI API integration.
- Memory storage with `mem0ai` and `ChromaDB`.
- Contextual AI responses based on historical interactions.
- Simple interface for continuous user interactions.

## Requirements:
- `langchain`
- `langchain-core`
- `langchain-groq`
- `mem0ai`
- `chromadb`
- `langchain_openai`
  
You can install the required libraries by running the following command:
```bash
pip install langchain langchain-core langchain-groq mem0ai chromadb langchain_openai
