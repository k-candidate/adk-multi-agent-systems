# Build Multi-Agent Systems with ADK

This repository contains two hands-on examples of [Google Agent Development Kit (ADK)](https://google.github.io/adk-docs/) multi-agent systems:

- **Parent/sub-agent routing** for a travel-planning conversation.
- **Workflow agents** for generating a movie pitch from historical research, iterative writing, and preproduction reports.

The examples build on the ADK basics: an agent has a model, instructions, an optional description, tools, and sub-agents. ADK organizes sub-agents in a hierarchical tree, while session state provides shared context across agents and turns.

## Repository layout

```text
adk_multiagent_systems/
├── callback_logging.py        # Logs model requests, responses, and function calls
├── parent_and_subagents/      # Parent/sub-agent routing example
│   └── agent.py
├── workflow_agents/           # Sequential, loop, and parallel workflow example
│   └── agent.py
├── movie_pitches/             # Generated pitch documents
└── requirements.txt           # Wikipedia and LangChain dependencies
adk_utils/
└── plugins.py                 # Graceful 429 fallback plugin
docs/images/
```

## Parent and sub-agent example

Run:

```bash
cd adk_multiagent_systems
adk run parent_and_subagents
```

The `steering` root agent routes the conversation to:

- `travel_brainstormer`, which helps the user choose a destination.
- `attractions_planner`, which recommends and saves attractions.

The parent-to-sub-agent relationship is defined only through `sub_agents=[...]`. Sub-agents do not need a separate `parent` parameter. A parent normally uses sub-agent descriptions to decide whether to transfer control; instructions can make those routing decisions more explicit. Peer transfers are also allowed by default; set `disallow_transfer_to_peers=True` when a sub-agent must not transfer to another peer.

The attractions planner demonstrates ADK session state:

- `ToolContext.state` reads and updates the session state dictionary.
- `save_attractions_to_state` appends selected attractions to `state["attractions"]`.
- `{ attractions? }` in an instruction inserts the state value. The `?` makes the template optional when the key does not exist yet.

The conversation is not merely passed to another agent: the session retains conversation history and state, so later agents and later turns can use that information.

![Hierarchical agent tree](docs/images/hierarchical-agent-tree.png)

## Workflow-agent example

Run:

```bash
cd adk_multiagent_systems
adk run workflow_agents
```

Start with `hello`, then provide a historical figure or a type of historical character. The final pitch is written to `adk_multiagent_systems/movie_pitches/`.

The workflow demonstrates the three built-in workflow agents:

| Agent | Behavior | Role here |
| --- | --- | --- |
| `SequentialAgent` | Runs sub-agents once, in order | Coordinates the overall film-concept pipeline |
| `LoopAgent` | Repeats its sub-agent sequence until an exit condition or iteration limit | Repeatedly researches, writes, and critiques the plot |
| `ParallelAgent` | Runs independent sub-agent branches concurrently | Creates casting and box-office reports together |

The `writers_room` loop contains a researcher, a screenwriter, and a critic. The critic can call `exit_loop` when the outline is ready or add feedback to session state for another pass. `max_iterations=5` provides a hard safety limit.

The complete workflow is:

1. `greeter` asks for a historical figure or character type and stores the request.
2. `writers_room` loops through research, writing, and critical review.
3. `preproduction_team` runs the box-office and casting agents concurrently.
4. `file_writer` creates a marketable title and saves the plot, box-office report, and casting report to a text file.

`output_key` stores an agent's complete response in session state. Other agents read those values through state templates such as `{ PLOT_OUTLINE? }`, `{ box_office_report? }`, and `{ casting_report? }`.

![Film-concept workflow-agent architecture](docs/images/workflow-agent-architecture.png)

## Primitives used in this repository

- **Hierarchy:** `sub_agents` expresses parent/child relationships and bounds the possible routing paths.
- **Session state:** tools can modify `ToolContext.state`, and instructions can interpolate state with `{ key? }`.
- **Workflow agents:** `SequentialAgent`, `LoopAgent`, and `ParallelAgent` coordinate agents without waiting for a user turn between each step.
- **Tools:** the Wikipedia/LangChain tool gathers research; local function tools append state and write generated files.
- **Callbacks:** model-request and model-response callbacks log prompt, response, and function-call activity.
- **Resilience:** `Graceful429Plugin` converts model rate-limit errors into a fallback response.

## Prerequisites

- Python 3.10 or newer
- [Google Cloud CLI](https://cloud.google.com/sdk/docs/install) and a Google Cloud project
- Vertex AI enabled for the project
- Google Cloud credentials with permission to call Gemini

## Setup

From the repository root, create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade pip
python3 -m pip install "google-adk[otel-gcp]==1.30.0" -r adk_multiagent_systems/requirements.txt
```

Create Application Default Credentials:

```bash
gcloud auth application-default login
gcloud auth application-default set-quota-project YOUR_PROJECT_ID
```

Create `adk_multiagent_systems/parent_and_subagents/.env` and `adk_multiagent_systems/workflow_agents/.env`:

```dotenv
GOOGLE_GENAI_USE_VERTEXAI=TRUE
GOOGLE_CLOUD_PROJECT=YOUR_PROJECT_ID
GOOGLE_CLOUD_LOCATION=global
MODEL=YOUR_GEMINI_MODEL_ID
```

Both examples load `.env` and use the `MODEL` value. The location must match a location supported by your chosen model. Do not commit credentials or `.env` files.

## Run the ADK Web UI

From `adk_multiagent_systems/`, start the development UI:

```bash
adk web --reload_agents
```

Open the URL printed by ADK (normally `http://localhost:8000`), select `parent_and_subagents` or `workflow_agents`, and begin a new session. The Web UI's event graph shows agent transfers and tool calls; the State panel shows session-state changes.

To use the command-line interface instead:

```bash
cd adk_multiagent_systems
adk run parent_and_subagents
# or
adk run workflow_agents
```

Type `exit` to end a CLI session.

## Notes

- `Google Cloud Logging` is initialized by both agents, so local runs also require usable Application Default Credentials.
- The workflow writes files relative to `movie_pitches/`; run it from `adk_multiagent_systems/` as shown above.
- `max_iterations=5` prevents the loop from refining forever, even if the critic does not call `exit_loop`.
- The workflow's quality depends on model instructions and research data. It is a demonstration of orchestration, not a production-ready editorial or box-office prediction system.
- Custom workflow logic can be implemented with `CustomAgent` when the built-in sequential, loop, and parallel patterns are insufficient.
