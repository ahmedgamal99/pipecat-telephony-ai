# Pipecat Telephony AI

[![License](https://img.shields.io/badge/license-BSD%202--Clause-blue.svg)](LICENSE) [![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/) [![Twilio](https://img.shields.io/badge/twilio-telephony-orange.svg)](https://www.twilio.com/)

Repository: https://github.com/ahmedgamal99/pipecat-telephony-ai

Pipecat Telephony AI is a polished, production-oriented example that connects a live phone call to a real-time AI pipeline. The project demonstrates how to route an incoming Twilio call through a streaming pipeline: speech-to-text (Deepgram), natural language processing (LLM), and text-to-speech (Cartesia). It includes ngrok automation to expose a local development server and helper scripts for quick testing.

Why this repo matters:
- Real-time, low-latency voice interactions suitable for virtual receptionists and automated call handlers (or anything that you configrue it to)
- Proven integration pattern connecting telephony services to modern AI providers
- Modular, provider-agnostic pipeline that’s simple to extend, test, or deploy

## Highlights

- End-to-end telephony loop: phone call → STT → LLM → TTS → phone call
- Deepgram for speech-to-text accuracy
- Cartesia for high-quality, expressive TTS
- LLM-driven conversational logic with support for function/tool calls
- ngrok helper to automate Twilio webhook configuration for local dev
- Metrics-ready pipeline for latency and usage monitoring

---

## Quickstart (3–5 minutes)

1. Clone the repo and enter the folder:

```bash
git clone https://github.com/ahmedgamal99/pipecat-telephony-ai.git
cd pipecat-telephony-ai
```

2. Create and activate a virtual environment, then install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

3. Copy the example environment file and fill in the required keys:

```bash
cp env.example .env
# Edit .env and add your keys:
# DEEPGRAM_API_KEY=...
# CARTESIA_API_KEY=...
# CEREBRAS_API_KEY=...  # or OPENAI_API_KEY depending on your LLM
# TWILIO_ACCOUNT_SID=...
# TWILIO_AUTH_TOKEN=...
```

4. (Optional) Start ngrok and auto-configure a Twilio phone number:

```bash
python setup_ngrok_twilio.py
```

The helper will:
- Start an ngrok HTTPS tunnel and print the public URL
- Let you choose a Twilio phone number to configure
- Set the Twilio "A call comes in" webhook to the tunnel URL

5. Start the bot in a separate terminal (use the proxy printed by the helper if using ngrok):

```bash
python bot.py --transport twilio --proxy <ngrok-host>
```

Call your Twilio phone number and start talking to the AI.

---

## Core Concepts & Architecture

- Transport: `FastAPIWebsocketTransport` receives and sends raw audio frames and events. For Twilio, the `TwilioFrameSerializer` is used to correlate streams and call metadata.
- Pipeline stages (ordered):
	1. Transport input (audio frames)
	2. RTVI processor (event routing / frame normalization)
	3. Deepgram STT (caller audio -> text)
	4. LLM context & generation (Cerebras/OpenAI-compatible)
	5. Cartesia TTS (text -> audio)
	6. Transport output (audio back to the caller)

The pipeline is managed by `PipelineTask` and run by `PipelineRunner`, which provide lifecycle control and metrics collection (TTFB, processing time, token usage).

---

## Environment Variables

- `DEEPGRAM_API_KEY` — Deepgram STT API key (required)
- `CARTESIA_API_KEY` — Cartesia TTS API key (required)
- `CEREBRAS_API_KEY` or `OPENAI_API_KEY` — LLM API key (required)
- `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN` — Twilio credentials (required for Twilio operations)
- `NGROK_AUTHTOKEN` — Optional, for longer-lived ngrok tunnels

See `env.example` for a complete list and descriptions.

---

## Troubleshooting

- HTTP 401 errors from Deepgram or Cartesia: verify the corresponding API key is present and valid in `.env`.
- No audio / silence: ensure the Twilio webhook is pointed to your ngrok/host URL and that `bot.py` is running.
- ngrok URLs change on restart (free); rerun `setup_ngrok_twilio.py` or update the Twilio webhook with the new URL.

If you run into issues, check the terminal logs — the runner prints debug info for the pipeline stages and external connections.

---

## Extending the Project

- Swap STT/TTS providers by implementing service adapters in the `pipecat.services` namespace.
- Add application logic by registering LLM functions (see `bot.py` for a sample `check_availability` function). This repo demonstrates how to surface function calls from an LLM to application code.
- Add logging/monitoring integrations or persist call transcripts for analytics.

---

## Contributing

Contributions, issues, and feature requests are welcome. To contribute:

1. Fork the repo
2. Create a feature branch
3. Add tests (where applicable) and documentation
4. Open a pull request describing the change

---

## License

This project is provided under the BSD 2-Clause License. See `LICENSE` for details.

---

## Contact

If you’d like help deploying or customizing this project, open an issue or reach out via GitHub Discussions on the repository.

Happy building! 🚀
