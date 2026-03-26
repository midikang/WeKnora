# Converting WeKnora Codebase to Interactive Course

This document explains how the `codebase-to-course` skill has been integrated into the WeKnora repository to transform it into a learnable, interactive course.

## What is Codebase-to-Course?

The `codebase-to-course` skill is a Claude Code skill created by [zarazhangrui](https://github.com/zarazhangrui/codebase-to-course) that transforms any codebase into a beautiful, interactive single-page HTML course. The course includes:

- **Scroll-based modules** with progress tracking and keyboard navigation
- **Code ↔ Plain English translations** showing real code with explanations
- **Animated visualizations** including data flow animations and component interactions
- **Interactive quizzes** that test practical application, not memorization
- **Glossary tooltips** for every technical term
- **Warm, distinctive design** optimized for learning

## Target Audience

The course is designed for **"vibe coders"** — people who build software by instructing AI coding tools in natural language, without a traditional CS education. They want to:

- Effectively steer AI coding tools and make better architectural decisions
- Detect when AI is wrong or suggesting bad patterns
- Debug when AI gets stuck in bug loops
- Build production-level software with quality and reliability
- Acquire precise technical vocabulary to communicate with AI agents

## Installation

The skill has been installed in the WeKnora repository at:

```
WeKnora/
└── skills/
    └── codebase-to-course/
        ├── SKILL.md                          # Main skill instructions
        ├── README.md                         # Skill overview
        └── references/
            ├── design-system.md              # CSS tokens, typography, colors
            └── interactive-elements.md       # Interactive component patterns
```

## How to Use

### Using with Claude Code

If you have Claude Code installed, you can use this skill directly:

1. Open the WeKnora repository in Claude Code
2. Say one of the trigger phrases:
   - "Turn this codebase into an interactive course"
   - "Teach me how this code works"
   - "Make a course from this project"
   - "Interactive tutorial from this code"

3. The skill will:
   - Analyze the entire WeKnora codebase
   - Identify main components and data flows
   - Design a curriculum (typically 5-8 modules)
   - Generate a single HTML file with the complete course
   - Open it in your browser for review

### Using with Specific Subsystems

You can also generate courses for specific parts of WeKnora:

```
"Turn the docreader module into a course"
"Create a course explaining the RAG pipeline"
"Teach me how the agent system works"
"Make a course about the MCP integration"
```

## What Gets Generated

The skill will create a self-contained HTML file (typically named `weknora-course.html` or similar) that includes:

### Module Structure (Example for WeKnora)

1. **What WeKnora Does** — Overview of the RAG framework and core user journey
2. **Meet the Actors** — Main components (docreader, retrieval, agents, etc.)
3. **How the Pieces Talk** — Data flow through the RAG pipeline
4. **The Outside World** — APIs, vector databases, LLM integration
5. **The Clever Tricks** — Caching, chunking, hybrid search strategies
6. **When Things Break** — Debugging patterns and common issues
7. **The Big Picture** — Full architecture and design decisions

### Interactive Elements

Each module includes:
- **Code translations** showing real code from WeKnora with plain English explanations
- **Animated diagrams** showing how data flows through the system
- **Quizzes** testing practical understanding (e.g., "Where would you add a new retrieval strategy?")
- **Glossary tooltips** defining terms like "RAG", "embedding", "vector index", etc.

## Technical Details

### Design System

The course uses a warm, notebook-inspired design:
- Off-white backgrounds like aged paper
- Bricolage Grotesque for headings, DM Sans for body, JetBrains Mono for code
- Vermillion/coral accent colors (avoiding typical AI purple gradients)
- Catppuccin-inspired syntax highlighting
- Generous whitespace and visual breathing room

### Implementation

- **Single HTML file** — completely self-contained (only dependency: Google Fonts)
- **Responsive** — works on desktop, tablet, and mobile
- **Accessible** — keyboard navigation, ARIA attributes, screen reader friendly
- **Performant** — GPU-accelerated animations, throttled scroll listeners

## Customization

You can customize the generated course by:

1. **Editing the curriculum** — Request specific modules or topics
2. **Adjusting the depth** — Ask for more or less technical detail
3. **Focusing on specific areas** — Generate courses for subsystems only
4. **Changing the style** — Request different accent colors or fonts

## Example Usage

```
User: Turn the WeKnora RAG pipeline into a course focusing on how documents
      are processed and retrieved

The skill will:
1. Read the document processing code in docreader/
2. Trace the retrieval pipeline in internal/
3. Map the embedding and vector storage flow
4. Generate modules explaining each stage
5. Create interactive visualizations of the data flow
6. Add quizzes about where to optimize retrieval
7. Output a single HTML file with the complete course
```

## Benefits for WeKnora

This skill makes WeKnora more accessible by:

1. **Onboarding new contributors** — Understanding the architecture faster
2. **User education** — Teaching users how RAG works under the hood
3. **Documentation** — Living, interactive documentation that stays in sync
4. **AI-assisted development** — Helping users better direct AI coding tools
5. **Knowledge transfer** — Sharing architectural decisions and patterns

## Source

This skill is from: https://github.com/zarazhangrui/codebase-to-course

Built by [Zara](https://x.com/zarazhangrui) with Claude Code.

## License

The codebase-to-course skill follows the same license as the original repository. WeKnora is licensed under the MIT License.
