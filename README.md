# Questie

Questie is an open-source AI-assisted development tool for Endless Online-compatible servers.

The goal is to provide a simple desktop interface where server developers can chat with an assistant, generate game content, inspect their server files, preview proposed changes, and safely apply those changes.

## Planned Features

- Chat-based development assistant
- Local LLM support
- Optional cloud AI providers
- Endless Online knowledge base
- Server repository indexing
- Quest generation
- NPC and item lookup
- Dialogue writing
- File inspection
- File editing
- Diff preview
- Apply / Reject changes
- Validation
- Undo support
- Multiple server adapters

## Architecture

### Agent_Core

Contains the intelligence and tooling layer.

Responsibilities include:

- conversation handling
- AI provider integration
- tool execution
- repository searching
- file editing
- validation
- change planning
- diff generation

### EO_Knowledge

Contains reusable Endless Online development knowledge.

Examples:

- quests
- NPCs
- items
- maps
- shops
- server concepts
- terminology
- content-writing guidance
- implementation examples

### Web_UI

Contains the user interface.

The initial interface will contain:

- Chat
- Outcome Preview
- Proposed File Changes
- Apply / Reject controls

## Development Principle

Questie follows:

SEARCH → UNDERSTAND → PLAN → MODIFY → VALIDATE

The assistant should inspect the user's server before modifying it and should not invent IDs, file formats, or server behavior when they can be discovered from the repository.