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

### Gaps Resueltos ✅
1. [x] `promptRegistry` carga instrucciones via `CustomInstructionsService.getAgentInstructions()` (línea 87, customInstructions.tsx)
2. [x] Attachments se inyectan en `CustomInstructions.render()` (línea 79, customInstructions.tsx)
3. [x] Caching usa `observableFromEvent(onDidChangeConfiguration)` - recarga solo cuando cambia settings
4. [x] Prompts se combinan en `CustomInstructions.tsx` via `@vscode/prompt-tsx` JSX components

### Gaps Pendientes
1. [ ] ¿Cómo evalúa VS Code core el patrón `applyTo` contra archivos activos? (no está en CopilotEngine)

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

---

## Backlog Wishes (Upstream)

> **Contexto**: Funcionalidades que requeriríamos de CopilotEngine para implementar ciertas épicas del Scriptorium.  
> **Política**: CopilotEngine es ReadOnly. Estas son propuestas para upstream consideration.

### WISH-01: Hook de Filtrado Dinámico de Instrucciones

**Épica relacionada**: SCRIPT-2.1.0 (TypedPrompting Context Manager)

**Problema**: Queremos que un agente `@indice` resuelva dinámicamente qué instrucciones cargar basándose en el "foco semántico" de la conversación, no solo en el archivo activo.

**Análisis técnico**:
- El filtrado de instrucciones por `applyTo` se evalúa en **VS Code core** (microsoft/vscode), no en CopilotEngine
- `CustomInstructionsService` usa `observableFromEvent(onDidChangeConfiguration)` que solo dispara cuando cambia `settings.json`, NO por cada request
- El componente `CustomInstructions.tsx` (línea 87) lee instrucciones de forma estática

**Archivos analizados**:
```
src/platform/customInstructions/common/customInstructionsService.ts:118-135
src/extension/prompts/node/panel/customInstructions.tsx:87-95
src/util/vs/workbench/contrib/chat/common/promptSyntax/promptFileParser.ts:190
```

**Hook propuesto** (opciones):

```typescript
// Opción A: Callback de filtrado
interface ICustomInstructionsFilter {
  filter(instructions: ICustomInstructions[], context: IChatContext): ICustomInstructions[];
}

// Opción B: Evento pre-render
interface ICustomInstructionsService {
  onBeforeInstructionsRender: Event<{ instructions: ICustomInstructions[], context: IChatContext }>;
}

// Opción C: Contribution point en package.json
{
  "contributes": {
    "chatInstructionsFilter": [{
      "id": "my-filter",
      "handler": "./dist/instructionsFilter.js"
    }]
  }
}
```

**Workaround actual**: Usar el sistema de `applyTo` existente con patrones glob estáticos, organizando instrucciones por carpetas según contexto esperado.

**Impacto de no tener**: El Context Manager del Scriptorium debe ser manual (Context Packs) en lugar de dinámico.

### WISH-02: API para Acceder a Skills desde Chat Participants

**Problema**: Los skills (`.github/skills/`, `.copilot/skills/`) solo funcionan para el agente `@agent` nativo. No hay forma de que un chat participant registrado por extensión acceda al sistema de skills.

**Análisis técnico**:
- `WORKSPACE_SKILL_FOLDERS` definido en `customInstructionsService.ts` línea ~170
- `_matchInstructionLocationsFromSkills` solo se evalúa si `chat.useAgentSkills = true`
- No hay API pública para extensiones

**Hook propuesto**:
```typescript
// En la API de chatParticipant
interface ChatParticipantOptions {
  skillFolders?: string[];  // Carpetas adicionales de skills
}
```

### WISH-03: ~~Canal de Comunicación UI Externa → VS Code~~ (ARCHIVADO)

**Estado**: ✅ Archivado — Resuelto vía MCP Server

**Épica relacionada**: SCRIPT-2.2.4 (MCP Presets Server)

**Problema original**: Las UIs externas (Zeus/MCPGallery, TypedPromptsEditor, web apps) no tienen forma nativa de comunicarse con VS Code para actualizar configuración de Copilot Chat (ej: activar un Context Pack).

**Solución implementada**: En lugar de un canal directo UI→VS Code, usamos un **MCP Server real** (`PresetsMCPServer`) que:

1. Expone tools invocables por el LLM: `list_presets`, `activate_preset`, `get_preset_tools`
2. Expone resources: `catalog://presets`, `catalog://assignments`
3. El usuario interactúa vía Copilot Chat, el LLM invoca las tools

**Arquitectura**:
```
[Usuario: "Activa preset X"] → [LLM] → [tool activate_preset] → [PresetsMCPServer:3067]
```

**Patrón reutilizado**: `NovelistEditor/mcp-core-sdk` con `BaseMCPServer` + `@modelcontextprotocol/sdk`

**Referencia**: [08_Formacion_McpPresets_MCP_Server.md](../ARCHIVO/DISCO/BACKLOG_BORRADORES/Diciembre_29_TypedPrompting_ContextManager/08_Formacion_McpPresets_MCP_Server.md)

**Fecha de archivo**: 2025-12-29
