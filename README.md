# MCP Multi-Server 

This notebook demonstrates an interactive agent chat loop for a fleet agent that can call tools through a live MCP setup.

## How It Works

The notebook:

- Prompts the user to enter a question.
- Sends the question to `agent.ainvoke`.
- Prints tool calls made by the agent, including the tool name and arguments.
- Prints the agent's final response.
- Stops when the user enters `quit`, `exit`, or a blank line.

## Run
Install UV package
Then use `UV sync`
Open `MCP_MultiServer.ipynb` in Jupyter or VS Code and run the notebook cells. Configure and connect the MCP servers and agent before running the interactive loop.

Example:

```text
Ask the fleet agent (or 'quit'): Hello
Agent: ...
```
