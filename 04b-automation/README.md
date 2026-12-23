# ⏰ Projeto 04b - Automação com tarefas agendadas usando Spring Boot

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5-brightgreen?logo=springboot)
![Maven](https://img.shields.io/badge/Maven-3.6.3%2B-red?logo=apachemaven)
![projeto de estudo](https://img.shields.io/badge/projeto-de%20estudo-blue)

Uma API em Java com Spring Boot que faz tarefas **sozinha, em horários marcados**. Toda semana ela monta um **relatório de progresso** e um **plano de estudo** de Matemática, usando as ferramentas e o ciclo do agente do projeto 04. Ninguém precisa pedir. Como não há uma pessoa na hora, a regra de segurança é: as tarefas agendadas só usam ferramentas de **leitura**, e qualquer **ação** fica pendente até uma pessoa confirmar. Ele funciona de dois jeitos:

| Modo | Chave de API | Custo | O que faz |
|------|--------------|-------|-----------|
| **Simulado** (padrão) | Não precisa | Nenhum | O relatório e o plano são montados por regras simples, sem chamar API |
| **Real** | Precisa | Pago por uso | O modelo de IA escreve o relatório e o plano a partir dos dados do aluno |

## ✨ O que este projeto mostra

- **Tarefas agendadas**: o Spring executa uma tarefa num horário marcado (`@Scheduled` com expressão cron).
- **Automação com agente**: o ciclo do agente (decidir, chamar ferramenta, ler o resultado) roda sozinho, sem pedido da pessoa.
- **Segurança sem ninguém olhando**: a tarefa agendada só usa ferramentas de leitura. Se ela quiser fazer uma ação, a ação vira uma **ação pendente**, e uma pessoa decide depois.
- **Dados que sobrevivem ao reinício**: o progresso do aluno fica guardado em arquivo.
- **Resultados em arquivos `.md`**: cada relatório e cada plano são salvos como texto Markdown.
- **Rodar agora**: rotas para executar as tarefas na hora, sem esperar o horário. Isso facilita testar.
- **Reaproveitamento**: as ferramentas e o ciclo do agente vêm do projeto 04 (copiados para este projeto).
- **Interface e duas implementações**, **segredo fora do código**, **DTOs com validação**, **tratamento de erros** (400 e 502) e **testes sem custo**, como nos projetos anteriores.

## 🔄 Como funciona

```mermaid
flowchart LR
    R[Agendador do Spring] -->|chegou o horário| T[Tarefas agendadas]
    X[Rota executar agora] --> T
    T --> A[AgenteService]
    A <--> L{LlmClient}
    A -->|só ferramentas de leitura| F[Ferramentas]
    F --> P[(Progresso em arquivo)]
    A -->|ação proposta| Q[Ações pendentes]
    T -->|salva| S[Relatórios em arquivos md]
    Q -->|a pessoa decide| D[Confirmar ou recusar]
```

## 🗓️ Tarefas agendadas

| Tarefa | Quando (padrão) | O que faz | Ferramentas |
|--------|-----------------|-----------|-------------|
| **Relatório semanal** | Segunda-feira, 8h | Resume a semana: sessões de exercícios, acertos, tema mais forte e tema mais fraco | `consultar_progresso` |
| **Plano de estudo semanal** | Segunda-feira, 8h30 | Monta um plano de 5 dias, com o curso do dia e alguns exercícios, e propõe uma meta de exercícios | `consultar_progresso`, `listar_cursos`, `gerar_exercicio` |

O horário é o do seu computador. Os horários ficam em `application.properties`, nas propriedades `automation.report-cron` e `automation.plan-cron`. O formato é: segundos, minutos, horas, dia do mês, mês e dia da semana.

## 🧰 Ferramentas

| Ferramenta | Tipo | O que faz |
|------------|------|-----------|
| `listar_cursos` | Leitura | Mostra os cursos do AminMath (número, nome e nível). Vem do projeto 04 |
| `gerar_exercicio` | Leitura | Cria um exercício de um tema. Vem do projeto 04 |
| `consultar_progresso` | Leitura | Resume as pontuações guardadas de um aluno nos últimos dias |
| `registrar_meta_semanal` | Ação | Guarda a meta de exercícios da semana. **Só roda depois de confirmação** |

As outras ferramentas do projeto 04 (`calcular_expressao`, `verificar_resposta` e `registrar_progresso`) não são usadas aqui.

## 📁 Estrutura

```
04b-automation/
├── pom.xml
├── README.md
└── src/
    ├── main/
    │   ├── java/com/amintech/automation/
    │   │   ├── AutomationApplication.java
    │   │   ├── agent/         (AgenteService)
    │   │   ├── client/        (LlmClient, SimuladoLlmClient, AnthropicLlmClient)
    │   │   ├── config/        (AutomationProperties)
    │   │   ├── controller/    (AutomacaoController, ProgressoController)
    │   │   ├── dto/           (RegistroProgresso, ResultadoTarefa, AcaoPendente)
    │   │   ├── exception/     (GlobalExceptionHandler, AutomacaoException)
    │   │   ├── scheduling/    (TarefasAgendadas)
    │   │   ├── store/         (RepositorioDeProgresso, RepositorioDeRelatorios, FilaDePendentes)
    │   │   └── tools/         (Ferramenta, RegistroDeFerramentas e as 4 ferramentas)
    │   └── resources/
    │       ├── application.properties
    │       └── static/index.html
    └── test/java/com/amintech/automation/AutomacaoControllerTests.java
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

> [!NOTE]
> As tarefas agendadas só rodam enquanto o programa estiver ligado. As pastas `dados/` e `relatorios/` são criadas na primeira execução e **não devem ir para o GitHub**.

## 🔌 Endpoints

| Método | Rota | O que faz | Resposta |
|--------|------|-----------|----------|
| POST | `/progresso` | Registra o resultado de uma sessão de exercícios | 200 ou 400 |
| GET | `/progresso/{alunoId}` | Mostra o histórico guardado de um aluno | 200 |
| POST | `/automacao/executar/{tarefa}` | Executa agora a tarefa `relatorio` ou `plano` | 200, 400 ou 502 |
| GET | `/relatorios` | Lista os relatórios e planos gerados | 200 |
| GET | `/relatorios/{nome}` | Mostra o texto de um relatório ou plano | 200 ou 400 |
| GET | `/pendentes` | Lista as ações propostas, esperando decisão | 200 |
| POST | `/pendentes/{id}/decidir` | Confirma ou recusa uma ação pendente | 200 ou 400 |
| GET | `/status` | Mostra provedor, modelo, se a chave existe e os horários das tarefas | 200 |

Exemplo de corpo (JSON) para `POST /progresso`:

```json
{"alunoId": "aluno-1", "curso": "c05-calculo-literal", "tema": "potências", "acertos": 7, "total": 10}
```

Exemplo de resposta de `POST /automacao/executar/relatorio` (modo simulado):

```json
{
  "tarefa": "relatorio",
  "provedor": "simulado",
  "modelo": "nenhum (simulado)",
  "arquivo": "relatorios/relatorio-2026-12-28.md",
  "texto": "[Relatório simulado] Semana de 21 a 27/12: 3 sessões, 21 de 30 acertos (70%). Tema mais forte: potências. Tema mais fraco: equações do 1º grau.",
  "passos": [
    {"ferramenta": "consultar_progresso", "parametros": {"alunoId": "aluno-1", "dias": 7}, "resultado": "3 sessões; 21 de 30 acertos"}
  ],
  "acoesPendentes": []
}
```

Exemplo de corpo para `POST /pendentes/{id}/decidir`:

```json
{"confirmar": true}
```

## 🧪 Como testar

| O quê | Como |
|-------|------|
| Painel de teste | `http://localhost:8080/` |
| Status e horários | `http://localhost:8080/status` |
| Relatórios gerados | `http://localhost:8080/relatorios` |
| Ações pendentes | `http://localhost:8080/pendentes` |
| Testes automáticos | `mvn test` |

Para testar sem esperar até segunda-feira, use as rotas de executar agora (ou o painel). Para ver o agendador funcionando de verdade, troque por um momento o valor de `automation.report-cron` para `0 * * * * *` (roda a cada minuto) e volte ao valor original depois.

## ⚠️ Limites (é um projeto de estudo)

- As tarefas só rodam enquanto o programa estiver ligado. Se o computador estiver desligado na hora marcada, aquela execução não acontece depois.
- O progresso e os relatórios ficam em arquivos no seu computador. Não existe banco de dados.
- As ações pendentes ficam na memória do programa e somem quando ele reinicia.
- No modo simulado, o relatório e o plano são montados por regras simples. O texto é mais curto e mais rígido do que no modo real.
- O resultado fica só salvo em arquivo. O projeto não envia e-mail nem notificação.
- As ferramentas são classes do próprio programa. Este projeto não usa MCP (Model Context Protocol): isso fica para o projeto `04c-mcp-tools`.
- Este projeto não consulta as lições do AminMath. Isso é o RAG, que fica no projeto 05.
- Os testes automáticos cobrem só o modo simulado e não esperam o horário: eles usam as rotas de executar agora.

> [!CAUTION]
> Não há login nem limite de uso. Quem alcançar a API vê e muda o progresso do aluno e pode gastar os créditos da sua chave. No modo real, cada execução das tarefas usa créditos. Não publique este projeto na internet sem proteção.
