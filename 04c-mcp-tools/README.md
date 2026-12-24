# 🔌 Projeto 04c - Servidor MCP com ferramentas de Matemática usando Spring Boot

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5-brightgreen?logo=springboot)
![Maven](https://img.shields.io/badge/Maven-3.6.3%2B-red?logo=apachemaven)
![MCP](https://img.shields.io/badge/MCP-servidor-blueviolet)
![projeto de estudo](https://img.shields.io/badge/projeto-de%20estudo-blue)

Um servidor **MCP** (Model Context Protocol) em Java com Spring Boot. Ele pega as ferramentas de Matemática do projeto 04 e as oferece de forma padronizada, para que **qualquer aplicativo de IA que aceite MCP** possa usá-las, sem uma conexão nova para cada aplicativo. Diferente dos outros projetos, **este não chama nenhum modelo de IA e não precisa de chave de API**: quem usa o modelo é o aplicativo que se conecta ao servidor. Ele aceita dois jeitos de conexão:

| Conexão | Como funciona | Quando usar |
|---------|---------------|-------------|
| **Local (STDIO)** | O aplicativo de IA liga o seu programa e conversa com ele pelo terminal | Aplicativos de IA instalados no mesmo computador |
| **HTTP** | O programa fica rodando e o aplicativo se conecta pelo endereço `http://localhost:8080/mcp` | Testes e ferramentas de teste |

## ✨ O que este projeto mostra

- **O que é um servidor MCP**: as mesmas ferramentas do projeto 04, agora disponíveis para qualquer aplicativo de IA com suporte a MCP.
- **Os três tipos de oferta do MCP**: **ferramentas** (ações que o modelo chama), **recurso** (dados para ler) e **prompt** (instrução pronta).
- **Descrições claras**: o modelo de IA decide qual ferramenta usar lendo a descrição dela. Por isso cada ferramenta tem nome, descrição e parâmetros bem explicados.
- **Ferramentas sem memória de sessão**: cada exercício recebe um identificador, e a verificação funciona a partir dele.
- **Segurança**: só ferramentas de leitura, validação de todos os parâmetros, cálculo seguro (a expressão nunca é executada como código) e conexão HTTP só no próprio computador.
- **Dois jeitos de conexão** (STDIO e HTTP) com o mesmo conjunto de ferramentas.
- **Sem chave de API e sem custo**: o servidor não usa modelo de IA.
- **Testes sem custo**: os testes chamam as ferramentas sem nenhum modelo de IA.

## 🔄 Como funciona

```mermaid
flowchart LR
    U[Pessoa] --> H[Aplicativo de IA - cliente MCP]
    H <--> M{{Modelo de IA}}
    H -->|1 quais ferramentas existem| S[Servidor MCP - este projeto]
    H -->|2 executar a ferramenta X| S
    S --> T[Ferramentas de Matemática]
    T -->|3 resultado| S
    S -->|4 resposta| H
```

1. O aplicativo pergunta ao servidor quais ferramentas existem.
2. O modelo de IA lê as descrições e escolhe uma ferramenta.
3. O aplicativo pede ao servidor para executar a ferramenta, com os parâmetros.
4. O servidor devolve o resultado, e o modelo escreve a resposta final para a pessoa.

## 🧰 O que o servidor oferece

### Ferramentas

| Ferramenta | Tipo | O que faz |
|------------|------|-----------|
| `calcular_expressao` | Leitura | Calcula uma expressão numérica de forma exata e segura |
| `listar_cursos` | Leitura | Mostra os cursos do AminMath (número, nome e nível), a partir de uma lista guardada no programa |
| `gerar_exercicio` | Leitura | Cria um exercício de um tema (números relativos, potências ou equações do 1º grau) e devolve um identificador |
| `verificar_resposta` | Leitura | Confere a resposta do aluno usando o identificador do exercício |

### Recurso e prompt

| Nome | Tipo | O que oferece |
|------|------|---------------|
| `aminmath://cursos` | Recurso | A lista dos cursos em texto, para o aplicativo ler como dado |
| `professor_de_matematica` | Prompt | Uma instrução pronta: explique passo a passo, em português simples, e use as ferramentas para calcular |

> [!NOTE]
> A ferramenta de ação do projeto 04 (`registrar_progresso`) **não é oferecida**. O servidor não controla se o aplicativo de IA pede confirmação à pessoa antes de chamar uma ferramenta. Por isso ele só oferece ferramentas de leitura.

## 📡 O que passa pelo fio

As mensagens usam JSON-RPC 2.0. Você não precisa escrever isso à mão, mas ver ajuda a entender. Para saber quais ferramentas existem, o aplicativo envia `tools/list`. Para executar uma, envia `tools/call`:

```json
{"jsonrpc": "2.0", "id": 1, "method": "tools/call", "params": {"name": "calcular_expressao", "arguments": {"expressao": "3 + 4 * (2 + 5)"}}}
```

E o servidor responde:

```json
{"jsonrpc": "2.0", "id": 1, "result": {"content": [{"type": "text", "text": "31"}]}}
```

## 📁 Estrutura

```
04c-mcp-tools/
├── pom.xml
├── README.md
└── src/
    ├── main/
    │   ├── java/com/amintech/mcp/
    │   │   ├── McpToolsApplication.java
    │   │   ├── config/        (McpProperties)
    │   │   ├── ferramentas/   (FerramentasDeMatematica, CalculadoraSegura, GeradorDeExercicios)
    │   │   ├── recursos/      (CatalogoDeCursos)
    │   │   └── prompts/       (PromptsDeEnsino)
    │   └── resources/
    │       └── application.properties
    └── test/java/com/amintech/mcp/FerramentasMcpTests.java
```

## 🚀 Como executar

Pré-requisitos: Java 17 ou mais novo e Maven. Dentro desta pasta:

### Conexão HTTP

```powershell
mvn spring-boot:run
```

O servidor MCP fica em `http://localhost:8080/mcp`.

### Conexão local (STDIO)

Primeiro gere o arquivo do programa:

```powershell
mvn clean package
```

Depois, adicione o servidor na configuração do seu aplicativo de IA. O formato exato depende do aplicativo. Um exemplo comum:

```json
{
  "mcpServers": {
    "amintech-matematica": {
      "command": "java",
      "args": ["-jar", "C:\\caminho\\para\\04c-mcp-tools\\target\\mcp-tools-0.0.1-SNAPSHOT.jar", "--spring.profiles.active=stdio"]
    }
  }
}
```

> [!NOTE]
> Não existe chave de API neste projeto. Se outro projeto estiver rodando, pare-o antes (Ctrl + C), porque o modo HTTP usa a porta 8080.

> [!NOTE]
> No modo STDIO, o programa não pode escrever mais nada na saída do terminal, porque ela é usada pelo protocolo. Por isso esse modo desliga o banner e as mensagens do Spring.

## 🧪 Como testar

| O quê | Como |
|-------|------|
| Testes automáticos | `mvn test` (chamam as ferramentas, sem modelo de IA) |
| Servidor no ar (modo HTTP) | `http://localhost:8080/status` |
| Aplicativo de IA com suporte a MCP | Adicione o servidor e peça: "Quanto é 3 + 4 × (2 + 5)?". O aplicativo deve usar `calcular_expressao` |
| Ferramenta de teste de MCP | Lista e chama as ferramentas sem precisar de um modelo de IA |

### Exemplos de pedidos para o aplicativo

| Pedido | Ferramenta usada |
|--------|------------------|
| Quanto é 3 + 4 × (2 + 5)? | `calcular_expressao` |
| Quais cursos existem no nível básico? | `listar_cursos` |
| Me dê um exercício de potências | `gerar_exercicio` |
| Minha resposta para o exercício é 8 | `verificar_resposta` |

## ⚠️ Limites (é um projeto de estudo)

- O servidor só oferece ferramentas de leitura. Ele não faz ações nem guarda dados.
- Quem decide quando usar cada ferramenta é o aplicativo de IA, com o modelo dele. O servidor só executa. O comportamento pode mudar de um aplicativo para outro.
- Os exercícios são de poucos temas e são criados pelo programa. Este projeto não consulta as lições do AminMath: isso é o RAG, que fica no projeto 05.
- A biblioteca de MCP para Java muda com frequência. Ao atualizar as versões, confira a documentação.
- Os testes cobrem as ferramentas. Eles não testam um aplicativo de IA de verdade.
- A lista de cursos fica dentro do programa.

> [!CAUTION]
> O modo HTTP não tem login. Ele deve ficar acessível só no seu computador. Não publique este servidor na internet sem proteção, porque qualquer pessoa conectada poderia chamar as ferramentas.
