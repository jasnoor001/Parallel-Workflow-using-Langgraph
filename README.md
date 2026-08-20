# Parallel-Workflow-using-Langgraph

# AI Content Safety Analyzer

A LangGraph-based system that evaluates text for multiple content-safety risks using Mistral AI.
It uses a shared `AnalyzerState` to manage input text and aggregated safety scores.
The system analyzes **toxicity**, **copyright/plagiarism risk**, and **cultural sensitivity** independently.
Each analyzer node uses `ChatMistralAI` to generate a **0–100 risk score**.
LangGraph executes all three analysis nodes in parallel from the `START` node.
A custom reducer merges individual scores into a single `safety_score` dictionary.
`TypedDict` provides a structured and type-safe state definition for the workflow.
Invalid LLM responses are safely handled by assigning a default score of `0`.
The compiled graph returns a consolidated safety report for the provided text.
**Tech Stack:** Python, LangGraph, LangChain, Mistral AI, TypedDict, and python-dotenv.
