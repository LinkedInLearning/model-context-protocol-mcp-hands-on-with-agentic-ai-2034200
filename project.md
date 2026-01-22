# Project Overview: Model Context Protocol (MCP): Hands-On with Agentic AI

This project serves as a hands-on guide to understanding and implementing the Model Context Protocol (MCP), a universal protocol designed to augment Large Language Models (LLMs) with agent-like behaviors.

## Course Description

The Model Context Protocol (MCP) enables developers to integrate agent behavior into LLMs by providing a consistent framework for context provision. This allows LLMs to interact seamlessly with data and applications. MCP servers expose *resources* (data), *tools* (actions), and *prompts* (instructions) that LLMs and users can leverage for more complex operations. This course explores MCP's functionality within Claude Desktop and guides you through building your own MCP servers using Python and TypeScript to equip LLMs with enhanced capabilities, including interacting with external APIs and performing advanced multi-step actions on a computer.

## Contents

This repository includes various examples and templates to facilitate learning and development with MCP.

### Example MCP Servers

*   [`mcp-server-examples/text-assist`](mcp-server-examples/text-assist): A Python MCP server demonstrating tools to count characters and words in text.
*   [`mcp-server-examples/open-meteo-weather`](mcp-server-examples/open-meteo-weather): A Python MCP server featuring tools to fetch current and forecasted weather data from Open-Meteo.
*   [`mcp-server-examples/projectDocumenter`](mcp-server-examples/projectDocumenter): A TypeScript MCP server with tools to summarize projects and generate comprehensive `README.md` documents.
*   [`mcp-server-examples/gh-models-comparison`](mcp-server-examples/gh-models-comparison): A TypeScript MCP server equipped with tools to list available GitHub Models, compare them, and run completion comparisons.

### Hands-on Practice

*   [`gh-models-helper`](gh-models-helper): The starting point for building an advanced MCP server using TypeScript, as covered in the course.

### MCP Server Templates

*   [`templates/mcp-server-python-template`](templates/mcp-server-python-template): Contains a `README.md` with step-by-step instructions for setting up a basic MCP server using the Python MCP SDK.
*   [`templates/mcp-server-typescript-template`](templates/mcp-server-typescript-template): Provides scaffolding and instructions for setting up a basic MCP server using the TypeScript MCP SDK.
