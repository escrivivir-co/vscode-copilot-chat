# Integración con ALEPH Scriptorium

> **Submódulo #16**: CopilotEngine  
> **Origen**: `https://github.com/escrivivir-co/vscode-copilot-chat`  
> **Rama de integración**: `integration/beta/scriptorium`  
> **Fecha**: 2025-12-29

---

## Arquitectura del Submódulo

```
CopilotEngine/
├── src/
│   ├── extension/              # Extensión VS Code
│   │   ├── agents/             # Sistema de agentes internos
│   │   ├── chat/               # Core del chat
│   │   ├── chatSessions/       # Gestión de sesiones
│   │   ├── context/            # Contexto de conversación
│   │   ├── conversation/       # Modelo de conversación
│   │   ├── mcp/                # Integración MCP
│   │   ├── prompt/             # Sistema de prompts
│   │   ├── prompts/            # Prompts por modelo
│   │   │   └── node/agent/     # ⭐ Prompts específicos por LLM
│   │   │       ├── promptRegistry.ts
│   │   │       ├── anthropicPrompts.tsx
│   │   │       ├── openAIPrompts.tsx
│   │   │       └── defaultAgentInstructions.tsx
│   │   ├── tools/              # Sistema de tools
│   │   └── ...
│   ├── lib/                    # Librerías compartidas
│   ├── platform/               # Abstracción de plataforma
│   └── util/                   # Utilidades
├── docs/
│   ├── prompts.md              # ⭐ Cómo funcionan los prompts
│   └── tools.md                # ⭐ Cómo funcionan las tools
└── package.json                # Contribuciones VS Code
```

---

## Propósito en el Scriptorium

**Rol**: Fuente **ReadOnly** de conocimiento sobre el sistema de mensajería donde operan nuestros agentes.

### Agentes que lo Usarán

| Agente | Uso |
|--------|-----|
| **@ox** | Entender arquitectura del host (VS Code Copilot Chat) |
| **@aleph** | Adaptar instrucciones al formato esperado por el modelo |
| **@indice** | Mapear conceptos Scriptorium ↔ conceptos Copilot |

### Features Clave

1. **System Message Analysis**: Entender la cadena User Prompt → System Message → LLM → Output
2. **Model-Specific Prompts**: Cómo Copilot adapta prompts según el modelo (Claude, GPT, Gemini)
3. **Tool Registry**: Cómo se registran y ejecutan las tools MCP
4. **Context Management**: Cómo Copilot gestiona el contexto de conversación

---

## Mapeo Ontológico

| Concepto Copilot | Concepto Scriptorium | Archivo Clave |
|------------------|---------------------|---------------|
| `IAgentPrompt` | Instrucciones de agente | `promptRegistry.ts` |
| `PromptRegistry` | Carga de instrucciones | `promptRegistry.ts` |
| `languageModelTools` | Tools MCP | `package.json` |
| `chatParticipants` | Agentes del Scriptorium | `extension/agents/` |
| `DefaultAgentPrompt` | `copilot-instructions.md` | `defaultAgentInstructions.tsx` |

---

## Tecnologías

- **TypeScript** (extensión VS Code)
- **TSX/JSX** (sistema de prompts)
- **Prompt-TSX** (`@vscode/prompt-tsx`)
- **JSON Schema** (tools input validation)

---

## Handoffs Propuestos

### H01: Análisis de Flujo de Prompt
> **Objetivo**: Dado un Agente y un Modelo LLM, obtener la secuencia completa desde User Prompt hasta output en el chat, identificando librerías TypeScript y generando flujo Mermaid.

**Archivos a estudiar**:
- `src/extension/prompts/node/agent/promptRegistry.ts` (registro de prompts)
- `src/extension/prompts/node/agent/defaultAgentInstructions.tsx` (prompt base)
- `src/extension/chat/` (core del chat)
- `src/extension/context/` (gestión de contexto)

### H02: Mapeo de Tools
> **Objetivo**: Entender cómo registrar tools personalizadas para el Scriptorium.

**Archivos a estudiar**:
- `docs/tools.md` (guía de creación)
- `src/extension/tools/` (implementaciones)
- `package.json` → `contributes.languageModelTools`

### H03: Integración con TypedPromptsEditor
> **Objetivo**: Usar el conocimiento del sistema de prompts de Copilot para validar prompts del Scriptorium.

**Archivos a estudiar**:
- `docs/prompts.md` (guía de prompts)
- `src/extension/prompts/node/agent/*.tsx` (prompts por modelo)

---

## Dependencias Externas

| Dependencia | Instalación | Notas |
|-------------|-------------|-------|
| VS Code | Requerido | Host de la extensión |
| Node.js | `node >= 18` | Para desarrollo |
| @vscode/prompt-tsx | npm | Sistema de prompts |

---

## Supuestos y Gaps

### Supuestos
- El código fuente es suficiente para entender el sistema (no necesitamos ejecutar la extensión)
- Los archivos `.tsx` de prompts son la fuente de verdad para el system message

### Gaps por Resolver
1. [ ] ¿Cómo interactúa el `promptRegistry` con las instrucciones de `.github/`?
2. [ ] ¿Dónde se inyectan los attachments (archivos adjuntos)?
3. [ ] ¿Cómo funciona el sistema de caching de contexto?
4. [ ] ¿Cómo se combinan los prompts de usuario con los system prompts?

---

## Integración con Submódulos Existentes

| Submódulo | Relación |
|-----------|----------|
| **TypedPromptsEditor** | Usa CopilotEngine para validar estructura de prompts |
| **VsCodeExtension** | Puede replicar patrones de CopilotEngine |
| **MCPGallery** | Comparte modelo de tools MCP |

---

## Referencias

- [Prompts Guide](docs/prompts.md) - Cómo crear prompts por modelo
- [Tools Guide](docs/tools.md) - Cómo crear tools
- [VS Code Chat API](https://code.visualstudio.com/api/extension-guides/chat)
