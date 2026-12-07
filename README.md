# introflect

A personal "agentic" LLM coach that uses high-quality data about me to help
change my habits. Development notes are on the
[dev blog](https://introflect-dev.blogspot.com/).

## How it works

- **Interface:** a Telegram bot (`telegram_bot/`) backed by Firebase Cloud
  Functions (`functions/main.py`)
- **Context tools:** the model can pull in recovery and sleep data from WHOOP,
  notes from Notion, checklists, and a personal social graph
  (`src/llm/context/tools/`)
- **Mixture of experts:** each message is routed to the best-suited coaching
  persona before the reply is generated (`src/llm/intelligence/mixture_of_experts/`)
- **Memory:** chat history, a personality profile and the social graph live in
  Firestore (`src/utils/firebase/`)

## Run it

```bash
./init.sh     # set up the environment
./deploy.sh   # deploy the Cloud Functions
```

API keys for OpenAI, Telegram, WHOOP and Notion are read from the environment.
