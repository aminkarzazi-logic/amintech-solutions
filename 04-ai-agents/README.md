# 🤖 Projeto 04 - Agente de Matemática com ferramentas usando Spring Boot

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5-brightgreen?logo=springboot)
![Maven](https://img.shields.io/badge/Maven-3.6.3%2B-red?logo=apachemaven)
![projeto de estudo](https://img.shields.io/badge/projeto-de%20estudo-blue)

Uma API em Java com Spring Boot que recebe um pedido de Matemática em linguagem natural, decide quais **ferramentas** usar (calcular, criar um exercício, conferir uma resposta), executa essas ferramentas e devolve a resposta junto com o passo a passo do que foi feito. Isso se chama **agente de IA**. Este projeto prepara o Professor IA de Matemática (projeto 05), que vai reaproveitar estas ferramentas. Ele funciona de dois jeitos:

| Modo | Chave de API | Custo | O que faz |
|------|--------------|-------|-----------|
| **Simulado** (padrão) | Não precisa | Nenhum | O agente escolhe a ferramenta por regras simples de palavras, sem chamar API |
| **Real** | Precisa | Pago por uso | O modelo de IA decide quais ferramentas chamar e escreve a resposta |

## ✨ O que este projeto mostra

- **O ciclo do agente**: decidir, chamar uma ferramenta, ler o resultado e decidir de novo, até ter a resposta. O ciclo tem um limite de passos, para nunca ficar rodando sem parar.
- **Ferramentas como contrato**: cada ferramenta tem nome, descrição e parâmetros. O agente só enxerga as ferramentas registradas.
- **Cálculo exato e seguro**: o modelo de IA pode errar uma conta, então a conta é feita por uma ferramenta. A expressão digitada nunca é executada como código. Só são aceitos números, operações e parênteses.
- **Uso seguro de ferramentas**: lista de ferramentas permitidas, validação dos parâmetros e dois tipos de ferramenta. As de **leitura** rodam direto. As de **ação** (que mudam dados) só rodam depois da confirmação da pessoa.
- **Memória da conversa**: o agente lembra das mensagens anteriores da sessão, do último exercício criado e da pontuação do aluno.
- **Passo a passo visível**: a resposta mostra cada ferramenta usada, os parâmetros e o resultado.
- **Interface e duas implementações**: `LlmClient` define o contrato, e o Spring escolhe o cliente simulado ou o real pela configuração (`@ConditionalOnProperty`).
- **Segredo fora do código**, **DTOs com validação**, **tratamento de erros** (400 e 502) e **testes sem custo** (modo simulado), como nos projetos anteriores.

## 🔄 Como funciona

```mermaid
flowchart LR
    A[Navegador ou painel] -->|POST /agente| B[AgenteController]
    B --> C[AgenteService]
    C -->|1 decidir o próximo passo| D{LlmClient}
    D -->|2 usar a ferramenta X| C
    C -->|3 executar| E[Ferramentas de Matemática]
    E -->|4 resultado| C
    C -->|5 resposta final| B
    C --- M[(Memória da sessão)]
```

O `AgenteService` repete os passos 1 a 4 até o modelo dar a resposta final ou o limite de passos acabar.

## 🧰 Ferramentas disponíveis

| Ferramenta | Tipo | O que faz |
|------------|------|-----------|
| `listar_cursos` | Leitura | Mostra os cursos do AminMath (número, nome e nível), a partir de uma lista guardada no programa |
| `calcular_expressao` | Leitura | Calcula uma expressão numérica de forma exata e segura |
| `gerar_exercicio` | Leitura | Cria um exercício de um tema (números relativos, potências ou equações do 1º grau) |
| `verificar_resposta` | Leitura | Confere a resposta do aluno com a resposta certa do último exercício |
| `registrar_progresso` | Ação | Guarda a pontuação do aluno. Precisa de confirmação |

Os exercícios são criados pelo próprio programa. Eles não são copiados do site AminMath, e este projeto **não consulta as lições** (isso é o RAG, feito no projeto 05).

## 💬 Exemplos de pedidos

| Pedido | Ferramenta usada |
|--------|------------------|
| Quanto é 3 + 4 × (2 + 5)? | `calcular_expressao` |
| Quais cursos existem no nível básico? | `listar_cursos` |
| Me dê um exercício de potências | `gerar_exercicio` |
| Minha resposta é 8 | `verificar_resposta` |
| Salve meu progresso | `registrar_progresso` (pede confirmação) |

## 📁 Estrutura

```
04-ai-agents/
├── pom.xml
├── README.md
└── src/
    ├── main/
    │   ├── java/com/amintech/agents/
    │   │   ├── AgentsApplication.java
    │   │   ├── client/        (LlmClient, SimuladoLlmClient, AnthropicLlmClient)
    │   │   ├── config/        (AgentProperties)
    │   │   ├── controller/    (AgenteController)
    │   │   ├── dto/           (PedidoRequest, RespostaAgente, PassoExecutado)
    │   │   ├── exception/     (GlobalExceptionHandler, AgenteException)
    │   │   ├── memory/        (MemoriaDaSessao)
    │   │   ├── service/       (AgenteService)
    │   │   └── tools/         (Ferramenta, RegistroDeFerramentas e as 5 ferramentas)
    │   └── resources/
    │       ├── application.properties
    │       └── static/index.html
    └── test/java/com/amintech/agents/AgenteControllerTests.java
```

## 🚀 Como executar

Pré-requisitos: Java 17 ou mais novo e Maven. Dentro desta pasta:

### Modo simulado (padrão)

```powershell
mvn spring-boot:run
```

### Modo real

Para usar um modelo de verdade (PowerShell, na mesma janela em que vai rodar):

```powershell
$env:LLM_PROVIDER = "anthropic"
$env:ANTHROPIC_API_KEY = "COLE-SUA-CHAVE-AQUI"
mvn spring-boot:run
```

> [!WARNING]
> Nunca coloque a chave no código nem no GitHub.

> [!NOTE]
> Se outro projeto estiver rodando, pare-o antes (Ctrl + C), porque todos usam a porta 8080.

## 🔌 Endpoints

| Método | Rota | O que faz | Resposta |
|--------|------|-----------|----------|
| POST | `/agente` | Envia um pedido ao agente | 200, 400 ou 502 |
| POST | `/agente/confirmar` | Confirma ou recusa uma ação pendente | 200 ou 400 |
| GET | `/ferramentas` | Lista as ferramentas disponíveis | 200 |
| GET | `/status` | Mostra provedor, modelo, se a chave existe e o número de ferramentas | 200 |

Exemplo de corpo (JSON) para `POST /agente`:

```json
{"sessaoId": "aluno-1", "pedido": "Quanto é 3 + 4 × (2 + 5)?"}
```

Exemplo de resposta (modo simulado):

```json
{
  "resposta": "[Resposta simulada] O resultado é 31.",
  "provedor": "simulado",
  "modelo": "nenhum (simulado)",
  "passos": [
    {"ferramenta": "calcular_expressao", "parametros": {"expressao": "3 + 4 * (2 + 5)"}, "resultado": "31"}
  ],
  "acaoPendente": null
}
```

## 🧪 Como testar

| O quê | Como |
|-------|------|
| Painel de teste | `http://localhost:8080/` |
| Status da configuração | `http://localhost:8080/status` |
| Lista de ferramentas | `http://localhost:8080/ferramentas` |
| Testes automáticos | `mvn test` |

## ⚠️ Limites (é um projeto de estudo)

- No modo simulado, o agente escolhe a ferramenta por palavras-chave. Ele não entende frases complicadas.
- A calculadora só faz contas com números, operações básicas, potências e parênteses. Ela não resolve álgebra com letras.
- Os exercícios são de poucos temas e são criados pelo programa.
- Este projeto não consulta as lições do AminMath. Isso é o RAG, que fica no projeto 05.
- A lista de cursos, a memória e a pontuação ficam na memória do programa e somem quando ele reinicia. Não existe banco de dados. Guardar o progresso de forma permanente fica para o projeto `04b-automation`.
- Este projeto não tem tarefas agendadas. Isso fica para o projeto `04b-automation`.
- As ferramentas são classes do próprio programa. Este projeto não usa MCP (Model Context Protocol): isso fica para o projeto `04c-mcp-tools`.
- A resposta chega inteira de uma vez (sem streaming) e não há nova tentativa em caso de falha.
- Os testes automáticos cobrem só o modo simulado.

> [!CAUTION]
> Não há login nem limite de uso. Quem alcançar a API gasta os créditos da sua chave e pode pedir ações ao agente, então não publique este projeto na internet sem proteção.
