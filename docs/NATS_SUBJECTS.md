# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-data-governance.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-data-governance.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-data-governance.state.mcp.create` - Criação de novo MCP
- `mcp-data-governance.state.mcp.update` - Atualização de MCP existente
- `mcp-data-governance.state.mcp.delete` - Exclusão de MCP
- `mcp-data-governance.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-data-governance.state.events.>` - Todos os eventos de estado
- `mcp-data-governance.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-data-governance.state.events.template` - Eventos relacionados a templates
- `mcp-data-governance.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-data-governance.state.cache.invalidate` - Invalidação de cache
- `mcp-data-governance.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-data-governance.mcp.generate` - Geração de projeto MCP
- `mcp-data-governance.mcp.validate` - Validação de projeto MCP
- `mcp-data-governance.mcp.deploy` - Deploy de projeto MCP
- `mcp-data-governance.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-data-governance.mcp.handlers.>` - Todos os handlers MCP
- `mcp-data-governance.mcp.handlers.tools` - Handlers de tools
- `mcp-data-governance.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-data-governance.ai.chat` - Requisições de chat
- `mcp-data-governance.ai.rag` - Operações de RAG
- `mcp-data-governance.ai.memory` - Operações de memória
- `mcp-data-governance.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-data-governance.ai.models.>` - Operações com modelos
- `mcp-data-governance.ai.models.load` - Carregamento de modelo
- `mcp-data-governance.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-data-governance.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-data-governance.infrastructure.storage.>` - Operações de storage
- `mcp-data-governance.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-data-governance.services.orchestration.>` - Operações de orquestração
- `mcp-data-governance.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-data-governance.monitoring.metrics.>` - Publicação de métricas
- `mcp-data-governance.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-data-governance.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-data-governance.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-data-governance.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-data-governance.<componente>.<evento>` ou `mcp-data-governance.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-data-governance-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-data-governance.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-data-governance.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-data-governance.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-data-governance.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

