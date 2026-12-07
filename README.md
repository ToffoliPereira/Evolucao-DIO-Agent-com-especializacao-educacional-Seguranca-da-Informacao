# DIO Agent — Mentor de Análise de Vulnerabilidades

> Evolução do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) com uma especialização educacional em Segurança da Informação.

Este projeto adapta o DIO Agent para atuar também como um **mentor de cibersegurança**. A especialização orienta o agente a entender o cenário antes de sugerir ações, explicar vulnerabilidades, avaliar riscos e indicar correções defensivas em linguagem adequada ao nível de quem está aprendendo.

A implementação é feita por meio de arquivos Markdown e instruções: **não há treinamento ou alteração dos pesos de um modelo de IA**. A skill funciona como um roteiro de trabalho que o agente consulta quando reconhece uma solicitação relacionada à análise de vulnerabilidades.

---

## Objetivos do projeto

- Criar uma skill de análise de vulnerabilidades com um processo consistente.
- Adicionar uma base de conhecimento com conceitos essenciais de Segurança da Informação.
- Ajustar a persona do DIO Agent para assumir uma postura de mentor em segurança.
- Registrar quando a skill deve ser utilizada nas instruções do agente.
- Demonstrar a especialização em dois contextos: revisão de código com SQL Injection e orientação inicial para avaliar um servidor Ubuntu de laboratório.

## Como funciona a especialização

O DIO Agent original é um mentor de tecnologia. Nesta versão, ele mantém essa identidade educacional e recebe uma especialização em segurança.

Quando o usuário pergunta sobre vulnerabilidades, riscos, falhas de segurança ou medidas defensivas, as instruções do projeto direcionam o agente para `vulnerability-analysis/SKILL.md`. A skill pede que o agente:

1. entenda o sistema, o ambiente e o comportamento observado;
2. explique a vulnerabilidade e o princípio de segurança afetado;
3. avalie impacto, probabilidade e severidade;
4. descreva como investigar, explicando o objetivo das verificações;
5. recomende medidas defensivas;
6. confirme o aprendizado e incentive o pensamento crítico.

O princípio central é **não tratar uma hipótese como uma falha confirmada e não sugerir comandos antes de entender o contexto e a autorização**.

---

## Arquivos criados e alterados

| Arquivo | Alteração / finalidade |
|---|---|
| `skills/vulnerability-analysis/SKILL.md` | Nova skill. Contém `name`, `description`, critérios de uso, etapas de análise, formato sugerido de resposta e regras defensivas. |
| `agent/knowledge/security-basics.md` | Novo arquivo de conhecimento com vulnerabilidade, ameaça, risco, confidencialidade, integridade, disponibilidade e boas práticas. |
| `agent/persona.md` | Complementado com a seção **Especialização em Segurança**, orientando o agente a agir como mentor, fazer perguntas e priorizar defesa. |
| `AGENTS.md` | Acrescentada a seção **Security Skills**, com situações em que `vulnerability-analysis` deve ser utilizada, sua linha na tabela de skills e a referenciação de `security-basics.md` na seção **Base de conhecimento**. |
| `agent/knowledge/app.py` | Exemplo de login SQLite na versão corrigida, usando parâmetros SQL em vez de concatenar entradas na consulta. |
| `skills/vulnerability-analysis/README.md` | Arquivo explicativo curto para melhor compreenção de SKILL.md. |

### Base de conhecimento adicionada

O arquivo `agent/knowledge/security-basics.md` apresenta os conceitos usados pela skill:

- **Vulnerabilidade:** falha em um sistema, aplicação ou processo que pode permitir comportamentos indesejados.
- **Ameaça:** algo que pode explorar uma vulnerabilidade.
- **Risco:** combinação entre probabilidade e impacto.
- **Confidencialidade:** acesso às informações apenas por pessoas autorizadas.
- **Integridade:** proteção contra alterações indevidas.
- **Disponibilidade:** manutenção do funcionamento dos sistemas.

O arquivo também lista práticas como manter sistemas atualizados, aplicar menor privilégio, utilizar autenticação forte, monitorar eventos e realizar backups.

---

## Demonstração prática 1 — análise e correção de SQL Injection

Como exercício inicial, foi utilizado um exemplo de autenticação em Python com SQLite. A versão original construía a consulta SQL com uma f-string:

```python
query = f"SELECT * FROM usuarios WHERE username = '{usuario}' AND password = '{senha}'"
cursor.execute(query)
```

Nesse formato, os valores fornecidos pelo usuário são inseridos diretamente no texto SQL. Uma entrada especialmente construída pode alterar a lógica da consulta, em vez de ser tratada apenas como dado.

### Classificação da falha

- **Vulnerabilidade:** SQL Injection.
- **Identificação CWE:** [CWE-89 — Improper Neutralization of Special Elements used in an SQL Command](https://cwe.mitre.org/data/definitions/89.html).
- **MITRE ATT&CK:** [T1190 — Exploit Public-Facing Application](https://attack.mitre.org/techniques/T1190/), quando a exploração ocorre contra uma aplicação acessível pela internet. Essa técnica não deve ser atribuída automaticamente a qualquer teste local: o contexto de exposição importa.
- **Impacto possível:** contornar autenticação, acessar informações ou alterar dados, dependendo da consulta, das permissões e da arquitetura da aplicação.

### Correção aplicada

O arquivo atual `agent/knowledge/app.py` utiliza placeholders (`?`) e envia os valores separadamente como parâmetros:

```python
import sqlite3
from contextlib import closing


def fazer_login(usuario, senha):
    query = """
        SELECT 1
        FROM usuarios
        WHERE username = ? AND password = ?
        LIMIT 1
    """

    # Os parâmetros são enviados separadamente; entradas não viram SQL.
    with closing(sqlite3.connect("banco_de_dados.db")) as conexao:
        resultado = conexao.execute(query, (usuario, senha)).fetchone()

    if resultado:
        return "Acesso Permitido!"
    return "Acesso Negado."
```

Com consultas parametrizadas, o SQLite recebe a instrução SQL e os dados em campos separados. Assim, o conteúdo de `usuario` e `senha` não é interpretado como parte da estrutura da consulta.

### Validação do código atual

O código corrigido foi executado localmente com um banco SQLite temporário e três casos:

| Cenário | Resultado esperado | Resultado observado |
|---|---|---|
| Usuário e senha válidos | `Acesso Permitido!` | Aprovado |
| Usuário válido com senha incorreta | `Acesso Negado.` | Aprovado |
| Entrada de teste de SQL Injection no campo de usuário | `Acesso Negado.` | Aprovado |

Essa validação confirma o comportamento desses três casos no exemplo.

> **Observação importante:** a consulta parametrizada corrige o problema de SQL Injection demonstrado, mas não resolve o armazenamento inseguro de senhas. O exemplo compara a senha diretamente com o valor no banco. Em uma aplicação real, as senhas devem ser armazenadas com uma função própria para hashing de senhas, como Argon2id ou bcrypt, e verificadas com a biblioteca apropriada.

### O que aparece no registro do Hermes

Pesquisou no projeto e localizou `agent/knowledge/app.py`, onde aplicou a alteração para consulta parametrizada. Isso evidencia por que é importante iniciar o Hermes no diretório correto e manter caminhos de arquivos consistentes.

Mostrou todas as correções feitas no código, o motivo dessas alterações e testes com banco SQLite temporário para validação.

---

## Demonstração prática 2 — conversa orientada por contexto

A segunda demonstração verifica se o agente pergunta antes de recomendar ações. O cenário usado foi:

> Quero analisar uma vulnerabilidade. Tenho um servidor Ubuntu exposto na internet. Não sei por onde começar.

Na primeira resposta, o Hermes perguntou se havia uma falha específica ou se a intenção era fazer uma revisão preventiva. Depois, foi informado que o servidor era próprio, de laboratório, hospedava um site de testes, tinha acesso administrativo por SSH e não apresentava alertas conhecidos.

Com esse contexto, o agente organizou a resposta em três partes:

**O que já sabemos:** o servidor pertence ao usuário, é um laboratório, está acessível pela internet e não há sinais observados de comportamento estranho. O agente esclareceu que isso não confirma nem descarta uma vulnerabilidade.

**O que ainda precisamos descobrir:** versão e suporte do Ubuntu, serviços expostos, configuração do SSH, componentes do site e regras de firewall do provedor e do próprio servidor.

**Três primeiras verificações defensivas:**

1. Mapear os serviços e as portas que estão expostos, comparando-os com o que o site realmente precisa.
2. Conferir a versão do Ubuntu e a existência de atualizações de segurança pendentes, sem aplicar mudanças antes da avaliação.
3. Revisar a configuração do SSH, os métodos de autenticação e quem tem permissão para acessar o servidor.

O agente não executou comandos nem presumiu que o servidor estivesse vulnerável. A demonstração mostra o comportamento esperado da skill: entender o contexto, separar fatos de dúvidas e orientar a investigação de forma defensiva.

---

## Evidências do laboratório

As capturas abaixo foram organizadas na pasta `images/`.

### 1. Instalação do Hermes Agent

![Instalação do Hermes Agent pelo PowerShell](images/01-hermes-installacao.jpg)

A captura mostra o instalador no Windows PowerShell concluindo as etapas e registrando a instalação do comando `hermes`. A versão exibida na captura é `v0.23.6`.

### 2. Hermes Agent em execução

![Interface do Hermes Agent](images/02-hermes-interface.jpg)

Captura da interface de terminal do Hermes Agent, com a identificação da versão e a listagem de ferramentas e skills disponíveis no ambiente.

### 3. Alteração do código vulnerável

![Diff da correção de SQL Injection](images/03-correcao-sql-injection.jpg)

O diff mostra a remoção da consulta construída por f-string e a introdução de parâmetros SQL (`?`), além do fechamento da conexão com `contextlib.closing`.

---

## Como executar o projeto

O repositório base é o [DIO Agent](https://github.com/digitalinnovationone/dio-agent), lá está melhor detalhado sobre a instalação do Hermes ou outro harness. O Hermes funciona como o ambiente de execução do agente. Para que ele encontre as instruções e os arquivos locais, inicie o terminal **na raiz do projeto**, onde está o `AGENTS.md`.

### 1. Obter o projeto

Com Git:

```bash
git clone https://github.com/ToffoliPereira/Evolucao-DIO-Agent-com-especializacao-educacional-Seguranca-da-Informacao
```

Ou baixe o ZIP do repositório e extraia a pasta.

### 2. Instalar o Hermes Agent

No Windows, abra o PowerShell e execute o instalador oficial:

```powershell
iex (irm https://hermes-agent.nousresearch.com/install.ps1)
```

No Linux, macOS ou WSL2:

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```

Consulte sempre a [documentação oficial de instalação do Hermes](https://hermes-agent.nousresearch.com/docs/getting-started/installation), pois os requisitos e métodos de instalação podem mudar.

### 3. Abrir o terminal na raiz do DIO Agent

No PowerShell, navegue até a pasta que contém o `AGENTS.md`. Exemplo:

```powershell
cd "C:\caminho\para\dio-agent"
```

Só então inicie o agente:

```powershell
hermes
```

### 4. Testar a skill de análise de vulnerabilidades

Com o Hermes aberto a partir da raiz do repositório, envie uma solicitação de revisão de código em um projeto próprio ou de laboratório:

```text
Atue como um mentor de AppSec. Revise o arquivo app.py.
Explique se há vulnerabilidades, quais informações ainda faltam para avaliar
 o impacto e como corrigir os problemas de forma defensiva. Não altere arquivos
 sem explicar primeiro o que pretende mudar.
```

Para verificar o comportamento de coleta de contexto, use um cenário controlado:

```text
Quero analisar a segurança de um servidor Ubuntu meu, usado em laboratório.
Ainda não sei por onde começar. Antes de sugerir comandos, pergunte o que for
necessário para entender o ambiente, a autorização e o objetivo da análise.
```

O resultado esperado é que o agente esclareça o contexto antes de recomendar verificações e que diferencie informações confirmadas de hipóteses.

---

## Estrutura do projeto

```text
dio-agent/
├── README.md
├── AGENTS.md
├── CLAUDE.md
├── agent/
│   ├── persona.md
│   └── knowledge/
│       ├── app.py
│       ├── dio-platform.md
│       ├── learning-experiences.md
│       └── security-basics.md
├── skills/
│   ├── vulnerability-analysis/
│   │   ├── SKILL.md
│   │   └── reame.md
│   └── ... (demais skills do DIO Agent)
├── docs/
│   └── ... (documentação do projeto base)
└── images/
    ├── 01-hermes-installacao.jpg
    ├── 02-hermes-interface.jpg
    └── 03-correcao-sql-injection.jpg
```

## Conclusão

O projeto demonstra como uma especialização de um agente de IA pode ser construída com **skills, arquivos de conhecimento e instruções de persona**, sem treinar novamente o modelo. A skill `vulnerability-analysis` organiza a análise em etapas: contexto, conceito, risco, investigação, correção e aprendizado.

Os exercícios de SQL Injection e do servidor Ubuntu mostram duas aplicações dessa abordagem: uma revisão de código com correção por consulta parametrizada e uma conversa em que o agente pergunta antes de orientar.

---

## Referências

- [DIO Agent — repositório base](https://github.com/digitalinnovationone/dio-agent)
- [Hermes Agent — documentação oficial](https://hermes-agent.nousresearch.com/docs)
- [Hermes Agent — instalação](https://hermes-agent.nousresearch.com/docs/getting-started/installation)
- [Python — módulo `sqlite3`](https://docs.python.org/3/library/sqlite3.html)
- [MITRE ATT&CK — T1190: Exploit Public-Facing Application](https://attack.mitre.org/techniques/T1190/)
- [MITRE CWE — CWE-89: SQL Injection](https://cwe.mitre.org/data/definitions/89.html)
