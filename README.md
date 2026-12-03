# AI Quiz Server

An Express API for generating Turkish multiple-choice programming questions using the OpenAI API.

## Features

- Receives a topic and difficulty at `POST /create-test`.
- Requests one question and four options from the legacy chat completion integration.
- Parses the response into `question`, `answer1`–`answer4` and `correctAnswer`.

## Stack

Node.js, Express, OpenAI SDK v3, dotenv and CORS.

## Local development

Use a newly issued API key in a local, untracked `.env` file:

```dotenv
OPENAI_API_KEY=your_new_key_here
```

```sh
npm ci
node app.js
```

The API listens on port 3001.

## Security and status

Historical educational project. The original Git history contains a previously tracked environment file. Revoke any historical credentials before use. Do not expose this API publicly: it lacks authentication, request limits and robust error handling. The legacy model and SDK have not been verified against current OpenAI services. No live API deployment is provided.

The original implementation and history are preserved apart from removing credential logging and adding documentation.
