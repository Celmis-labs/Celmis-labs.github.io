**Celmis can run pull request review on a model you host yourself: any server that speaks the OpenAI API, such as Ollama, vLLM or llama.cpp, is selected per workspace with a base URL and a model name.** Embeddings can run locally too, set by the server operator in the environment. Review quality then depends on the model you load, and our published benchmark was run on a hosted model, not a local one.

## Which parts can move to your own hardware

The parts of Celmis that call a model are configured separately. These four matter for review and search.

| Part | Who sets it | Where |
|---|---|---|
| Chat (questions about the code) | workspace admin | LLM settings in the web app |
| Pull request review | workspace admin | LLM settings in the web app |
| The agent that turns a sentence into a plan | workspace admin | LLM settings in the web app |
| Embeddings (indexing and search) | server operator | `.env` on the server |

Embeddings are the operator's decision on purpose. Indexing sends your source code to the embedding server, so the person who controls the machine decides where that server runs.

The symbol graph needs no model at all. It is built with tree-sitter.

## Start a model server

The app shows these three commands under "How to connect a self-hosted server", with the base URL each one answers on as seen from the Celmis containers.

**Ollama**

```bash
ollama pull llama3.1:8b && ollama serve
```

Base URL: `http://host.docker.internal:11434/v1`. Keyless by default. Use the exact model tag `ollama list` prints as the model name.

**vLLM**

```bash
vllm serve Qwen/Qwen2.5-7B-Instruct --port 8000
```

Base URL: `http://host.docker.internal:8000/v1`. Started with `--api-key`, the server requires a token. Paste that token as the API key.

**llama.cpp**

```bash
llama-server -m ./model.gguf --port 8080
```

Base URL: `http://host.docker.internal:8080/v1`. It serves one model. Older builds have no `/models` endpoint, so type the model name yourself before testing.

The models in those commands are examples from the in-app guide. They are not recommendations for review, and we have not measured them.

LM Studio is named in the source as another OpenAI-compatible server. There is no command for it in the guide. It should connect the same way, by base URL, and we have not documented a test of it.

## Point review at it

1. Open the LLM settings in the web app and find the PR Review card.
2. Choose **Self-hosted (OpenAI-compatible)** as the provider.
3. Paste the base URL. It must start with `http://` or `https://`.
4. Type the model name exactly as your server serves it, for example `llama3.1:8b`.
5. Leave the API key empty unless your server needs one.
6. Press **Test connection**. A working server answers with the models it lists.

Do the same on the chat card and the agent card if you want those local as well.

## The switch that is easy to miss

Celmis refuses outbound connections to private and loopback addresses by default. This is a guard against a server being tricked into calling internal addresses. A model server on your own machine or LAN is exactly such an address, so the operator has to allow it in `.env`:

```bash
EGRESS_ALLOW_PRIVATE_NETWORK=1
```

Without it the connection test reports that egress to the host is blocked, and embedding errors read `egress_blocked`. The switch opens the LAN and only the LAN. The cloud metadata address stays refused.

## Local embeddings

Add this block to `.env`. The example, taken from `.env.example`, is Ollama serving `nomic-embed-text`. Inside the containers `127.0.0.1` is the container itself, so for Ollama on the host set `EMBEDDING_BASE_URL` to `http://host.docker.internal:11434/v1`:

```bash
EMBEDDING_PROVIDER=openai_compatible
EMBEDDING_BASE_URL=http://127.0.0.1:11434/v1
EMBEDDING_API_KEY=
EMBEDDING_MODEL=nomic-embed-text
EMBEDDING_DIMENSIONS=768
EMBEDDING_TIMEOUT_SECONDS=60
EMBEDDING_DOCUMENT_PREFIX="search_document: "
EMBEDDING_QUERY_PREFIX="search_query: "
EGRESS_ALLOW_PRIVATE_NETWORK=1
```

Three rules from the configuration file:

- `EMBEDDING_DIMENSIONS` must be the width the model really returns: 768 for `nomic-embed-text`, 1024 for `bge-m3` and `e5-large`. A wrong number is refused at the first embedding with `EmbeddingConfigMismatch`.
- The prefixes tell documents from queries. For nomic models they are `search_document: ` and `search_query: `. For e5 models they are `passage: ` and `query: `. Models that want none leave them unset.
- Switching the embedding model or its width means a full re-index. Vectors from two models cannot share one collection.

Any server that answers `POST {base_url}/embeddings` works. The file names Ollama, vLLM, llama.cpp and TEI.

## What the documentation says about model requirements

It gives no minimum model size, context length or hardware. It does say these things:

- **Function calling.** The per-agent settings warn when a model has none: agents that expect structured output may come back unusable.
- **Reasoning.** A lite model without reasoning tends to return an empty list after a few output tokens on a large diff. The summary then carries an `ADJUSTED` line. The advice is to switch those agents to a model with reasoning.
- **Time.** One model call may take 300 seconds by default. For a slow model raise `REVIEW_LLM_TIMEOUT_SECONDS` to about 600, and `REVIEW_TIMEOUT_SECONDS` with it. The [configuration table](/docs/guide/#configuration) gives the rule that binds them. A `local_timeout` in the logs means your own deadline elapsed, not that the server failed.
- **Testing.** Every agent row has a Test button that makes one small real call with the values in the form.

Each review agent can use its own model. You can keep a small local model for most agents and a stronger one for a single agent.

Before the reviewer comments in public, review a handful of pull requests without posting and read the findings against the code. With a local model this step decides whether the setup is worth keeping.

## What it does not do

- **It does not include a model or a model server.** You run Ollama, vLLM or llama.cpp yourself.
- **It has no benchmark for local models.** The published result, 17th of 50 on the Martian Code Review Bench offline set, was measured with `gemini-3.6-flash`. The $0.118 per pull request is the price of that run. Neither number says anything about a model you host.
- **It does not run "Fix from here" on a local model.** That session runs Claude Code on your own Anthropic API key.
- **It does not let a workspace admin move embeddings.** Only the operator can, in the environment.
- **It does not mix embedding models.** One collection, one model, one width.

## Questions

### Can Celmis review code with Ollama?

Yes. Choose the self-hosted provider on the PR Review card, enter `http://host.docker.internal:11434/v1` and the model tag, and set `EGRESS_ALLOW_PRIVATE_NETWORK=1` on the server.

### Which local model is good enough for code review?

The documentation does not name one, and we have not benchmarked any. Dry-run it on your own pull requests and count the findings you would act on.

### Do I still need a cloud API key?

Not for chat, review or embeddings once all of them point at your servers. The quick start lists a provider key as a requirement because the default install uses a hosted model and Gemini embeddings.

### Is running on local models a paid feature?

No. It is part of the free AGPL-3.0 core, and the plans on the [pricing page](/pricing/) differ by seats, analytics, single sign-on, sharing, help with deployment and support.
