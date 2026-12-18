# ✈️ SquadronTrip---A-Multi-Agent-Travel-Planner-with-LangGraph

An open-source AI travel planner that turns a natural-language trip request into a practical travel plan with flight suggestions, hotel ideas, and a day-by-day itinerary. The project uses a multi-agent workflow built with LangGraph, LangChain, and FastAPI.

## Why this project?

Planning a trip usually means jumping between multiple websites, tools, and spreadsheets. This project brings that flow into one experience by combining:

- a flight-search agent,
- a hotel-research agent,
- an itinerary-planning agent, and
- a final response agent,

all coordinated through a LangGraph workflow.

## Features

- ✈️ Flight research using AviationStack
- 🏨 Hotel suggestions using Tavily search
- 🧠 Multi-agent orchestration with LangGraph
- 📝 Structured travel itinerary generation
- 🌐 FastAPI backend with a simple web interface
- 💾 Conversation state persistence using PostgreSQL
- ⚡ LLM-powered responses with Groq

## Tech Stack

- Python 3.10+
- FastAPI
- Jinja2 + HTML/CSS/JavaScript frontend
- LangGraph
- LangChain
- Groq LLMs
- PostgreSQL
- Tavily API
- AviationStack API

## Project Structure

```text
.
├── app.py                # FastAPI app entry point
├── backend.py            # LangGraph travel workflow
├── requirements.txt      # Python dependencies
├── static/               # Static frontend assets
├── templates/            # HTML templates
└── tools/                # Flight and web search integrations
```

## Prerequisites

Before running the project locally, make sure you have:

- Python 3.10 or newer installed
- PostgreSQL running and accessible
- API keys for:
  - Groq
  - Tavily
  - AviationStack

## Environment Variables

Copy `.env.example` to `.env` in the project root and fill in your own values (never commit a real `.env`):

```bash
cp .env.example .env
```

The variables are:

```env
DATABASE_URL=postgresql://user:password@localhost:5432/travel_db
GROQ_API_KEY=your_groq_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
TAVILY_API_KEY=your_tavily_api_key
DEFAULT_ORIGIN_IATA=BOM
```

`DEFAULT_ORIGIN_IATA` is the fallback departure airport (IATA code) used when a trip request does not name an origin city. It defaults to `BOM` (Mumbai) in the code; set it to your own home airport (for example `DEL`, `BLR`, or `PNQ`).

## Architecture

```mermaid
flowchart TD
    USER["User trip request<br/>(natural language)"] --> API["FastAPI backend<br/>POST /api/travel"]
    API --> GRAPH["LangGraph workflow<br/>(state persisted in PostgreSQL)"]
    GRAPH --> FLIGHT["Flight agent<br/>AviationStack API"]
    GRAPH --> HOTEL["Hotel agent<br/>Tavily web search"]
    GRAPH --> ITIN["Itinerary agent<br/>day-by-day plan"]
    FLIGHT --> FINAL["Final response agent<br/>Groq LLM"]
    HOTEL --> FINAL
    ITIN --> FINAL
    FINAL --> API
    API --> USER
```

## Installation

```bash
python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Running the App

Start the FastAPI server:

```bash
python app.py
```

Then open your browser at:

```text
http://127.0.0.1:8000/
```

## API Endpoints

- GET /health - Health check
- POST /api/travel - Submit a travel request

Example request:

```bash
curl -X POST http://127.0.0.1:8000/api/travel \
  -H "Content-Type: application/json" \
  -d '{"message":"Plan a 3-day trip to Tokyo with a budget of $1200"}'
```

## How the Workflow Works

1. The user submits a travel request.
2. The flight agent gathers flight-related information.
3. The hotel agent searches for accommodation suggestions.
4. The itinerary agent creates a practical travel plan.
5. The final agent formats the result into a polished response.

## Limitations

- **API keys required:** Groq, Tavily, and AviationStack keys must be supplied via `.env`; without them the agents cannot run.
- **PostgreSQL required:** conversation state is persisted through LangGraph's Postgres checkpointer, so a reachable PostgreSQL instance (see `DATABASE_URL`) is needed even for local runs.
- **Suggestions, not bookings:** flight and hotel output is research/suggestion material from third-party APIs — the app does not book, pay for, or guarantee availability or prices. Always verify details with the provider before travelling.
- **LLM variability:** itinerary quality depends on the Groq model and live search results, and can vary between runs.

## Contributing

Contributions are welcome. If you want to improve the app, add new travel features, or fix issues:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Open a pull request

## Acknowledgments

This project is built with the help of modern LLM tooling and travel APIs, and it is intended as a practical example of combining LangGraph agents with real-world applications.

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Uday Vijay Diware** — [GitHub](https://github.com/DataScienceEnthusiastic) · [LinkedIn](https://www.linkedin.com/in/uday-diware) · udaydiware@gmail.com
