# FastReply: Search-Enabled Q&A Bot

A chatbot built with Streamlit, LangChain and Groq that can search the web
using the Google Serper API to answer questions.

## Features
- Fast streaming responses with Groq
- Google search agent tool
- Conversation memory within a session

## Setup
1. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
2. Copy `.env.example` to `.env` and add your own keys:
   - `GROQ_API_KEY` from console.groq.com
   - `SERPER_API_KEY` from serper.dev
3. Run the app:
   ```
   streamlit run 3_qna_bot_with_groq.py
   ```

## What I learned
- Building chatbots with LangChain
- Creating an agent with a search tool
- Streaming responses in Streamlit

## Future improvements
- Filter streamed output so only the model's reply is shown
- Wrap the search function as a named tool
