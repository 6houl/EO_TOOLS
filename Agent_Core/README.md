# Agent Core

This directory contains Questie's agent system.

Planned components:

- model provider interface
- local LLM provider
- conversation manager
- agent loop
- tool definitions
- file search
- file reading
- patch generation
- validation
- git integration
- permissions

The LLM is responsible for reasoning and content generation.

Deterministic tools are responsible for file operations, IDs, validation, references, and other operations where correctness is important.