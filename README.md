# GuardAI - Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades

Projeto desenvolvido como atividade prática de criação de um agente de IA especializado em segurança defensiva. 
O agente é executado no harness Hermes, usando com base o VSCode, foi evoluido com uma skill de análise de vulnerabilidades, conhecimento de base em segurança, ajuste de persona e uma correção real em uma aplicação de login.

## Sumário

- Sobre o projeto
- Material de referência
- Estrutura do repositório
- Arquivos criados e alterados
- Pré-requisitos
- Instalação e execução
- Teste da skill
- Melhoria escolhida: correção de SQL Injection e armazenamento seguro de senhas
- Diagnóstico inicial do servidor
- Limites e ética
- Referências

## Sobre o projeto

O agente foi especializado em segurança defensiva com foco didático. 
Em vez de responder apenas com uma lista de riscos, ele segue um processo: entende o contexto, descreve a falha, avalia impacto, estima probabilidade e severidade, orienta a correção e, por fim, ensina a prevenção.

**Por quê:** a análise de vulnerabilidades é uma habilidade que exige raciocínio, não só memorização de nomes de falhas. Um assistente genérico tende a responder de forma rápida e superficial, muitas vezes entregando código sem explicar a causa. Com a especialização, o agente:

- explica o mecanismo da falha antes de apresentar a solução;
- classifica o risco com justificativa, e não como um rótulo isolado;
- prioriza a mitigação imediata antes da correção definitiva;
- conecta cada correção a princípios reutilizáveis (menor privilégio, validação de entrada, segredos fora do código);
- recusa orientar ataques contra sistemas de terceiros e direciona para ambientes de laboratório.

## Material de referência

O agente segue os materiais de referência incluídos no projeto:

**Formato de resposta.** Define a estrutura das respostas: Resumo, Conceito, Impacto, Investigação, Correção e Aprendizado. Também traz as regras:

- **Nunca:** incentivar ataques contra sistemas reais, fornecer instruções para invasão e tratar uma hipótese como certeza.
- **Sempre:** ensinar segurança defensiva, explicar o raciocínio, incentivar ambientes de laboratório e desenvolver pensamento crítico.

**Fundamentos de segurança da informação.** Define vulnerabilidade, ameaça e risco (probabilidade e impacto), e os princípios de confidencialidade, integridade e disponibilidade.

**Boas práticas.** Lista as práticas: manter sistemas atualizados, utilizar autenticação forte, aplicar menor privilégio, monitorar eventos, realizar backups e corrigir vulnerabilidades conhecidas.

Esses conteúdos estão resumidos no arquivo `agent/knowledge/security-basics.md`.

![Base de conhecimento `security-basics.md`](images/security-basics.png)

*Base de conhecimento `security-basics.md`*


## Estrutura do repositório

```
vulnerability-analysis-agent/
├── README.md
├── AGENTS.md
├── images/
│   ├── security-basics.png
│   ├── pasta-skill-vulnerability-analysis.png
│   ├── skill-md-conteudo.png
│   ├── skill-md-cabecalho.png
│   ├── persona-especializacao.png
│   ├── agents-md-tabela-skills.png
│   ├── vscode-hermes-instalado.png
│   ├── app-py-vulneravel.png
│   ├── analise-agente-sql-injection.png
│   ├── codigo-corrigido-parametrizado.png
│   ├── pedido-correcao-hash.png
│   ├── codigo-final-hash-senha.png
│   ├── cadastro-usuario-hash.png
│   ├── nova-varredura-app-py.png
│   ├── agente-pede-autorizacao.png
│   └── agente-escopo-laboratorio.png
├── agent/
│   ├── app.py
│   ├── persona.md
│   └── knowledge/
│       └── security-basics.md
└── skills/
    └── vulnerability-analysis/
        ├── SKILL.md
        └── README.md
```

## Arquivos criados e alterados

| Arquivo | Tipo | Função |
|---|---|---|
| `skills/vulnerability-analysis/SKILL.md` | Criado | Processo de cinco etapas que o agente segue: entender o cenário, coletar informações, explicar o risco, apresentar melhorias e ensinar prevenção. Inclui formato de resposta e limites éticos. |
| `skills/vulnerability-analysis/README.md` | Criado | Explicação da skill para pessoas: objetivo, quando usar e exemplo de uso. |
| `agent/knowledge/security-basics.md` | Criado | Conhecimento de base: vulnerabilidade, ameaça, risco, tríade confidencialidade, integridade e disponibilidade, e boas práticas. |
| `agent/persona.md` | Alterado | Inclusão do trecho "Especialização em segurança defensiva", que define o tom e o foco do agente. |
| `AGENTS.md` | Alterado | Inclusão da skill `vulnerability-analysis` na tabela de skills, com a condição de uso. |
| `agent/app.py` | Alterado | Aplicação de login corrigida: consultas parametrizadas e armazenamento de senhas com hash (ver seção Melhoria escolhida). |

### Evidências dos arquivos

![Pasta da skill `vulnerability-analysis` com `README.md` e `SKILL.md`](images/pasta-skill-vulnerability-analysis.png)

*Pasta da skill `vulnerability-analysis` com `README.md` e `SKILL.md`*

![Conteúdo do `SKILL.md`](images/skill-md-conteudo.png)

*Conteúdo do `SKILL.md`*

![Cabeçalho do `SKILL.md` (nome e descrição)](images/skill-md-cabecalho.png)

*Cabeçalho do `SKILL.md` (nome e descrição)*

![Trecho de especialização em `agent/persona.md`](images/persona-especializacao.png)

*Trecho de especialização em `agent/persona.md`*

![Linha da skill na tabela de `AGENTS.md`](images/agents-md-tabela-skills.png)

*Linha da skill na tabela de `AGENTS.md`*

## Pré-requisitos

- VS Code instalado;
- Hermes instalado e configurado no terminal integrado;
- Python.
![Hermes instalado no VS Code](images/vscode-hermes-instalado.png)

*Hermes instalado no VS Code*


## Instalação e execução

- Baixe o DIO Agent e abra no harness
- Baixe este repositório do jeito mais simples para você:

**Com Git:** no terminal, rode git clone https://github.com/digitalinnovationone/dio-agent.git
**Sem Git:** no topo desta página, clique no botão verde Code, depois em Download ZIP, e extraia a pasta.
Depois, abra no harness a pasta do projeto, a que tem o arquivo AGENTS.md (pelo Git, ela se chama dio-agent; pelo .zip, dio-agent-main). O harness lê esse arquivo sozinho, e o agente já sabe quem é: o seu mentor de estudos da DIO.

## Teste da skill

Pergunta de teste:

> "Minha rota de login informa se o usuário existe ou se a senha está errada. Qual o risco?"

**Resultado esperado:** o agente identifica enumeração de usuários, descreve o impacto na confidencialidade, classifica a probabilidade e a severidade, sugere uma mensagem genérica e limitação de tentativas, e termina com princípios de prevenção.

Para comparar, rode também a análise do `app.py` original (versão vulnerável, disponível no histórico do repositório) e confronte com a versão atual.

## Melhoria escolhida: correção de SQL Injection e armazenamento seguro de senhas

### Problema identificado

A função de login montava a consulta SQL concatenando diretamente os dados digitados pelo usuário, usando f-string:

```python
query = f"SELECT * FROM usuarios WHERE username = '{usuario}' AND password = '{senha}'"
```

Como o valor digitado faz parte da estrutura da consulta, um usuário mal-intencionado poderia alterar a lógica do filtro e contornar a autenticação. O mesmo problema poderia permitir ler outras tabelas do banco. A falha foi classificada como **crítica**, com base em:

- **Impacto alto:** acesso não autorizado a contas e exposição de dados;
- **Probabilidade alta:** a rota de login é pública e a técnica é bem documentada.

Uma segunda falha foi identificada durante a análise: as senhas eram armazenadas e comparadas em **texto plano**.

![Código vulnerável original de `app.py`](images/app-py-vulneravel.png)

*Código vulnerável original de `app.py`*

![Análise do agente identificando a SQL Injection](images/analise-agente-sql-injection.png)

*Análise do agente identificando a SQL Injection*


### Correção aplicada

1. **Consulta parametrizada.** Os valores passam a ser enviados separadamente ao driver, como dados, nunca como parte da estrutura SQL:

```python
cursor.execute('SELECT password FROM usuarios WHERE username = ?', (usuario,))
```

2. **Hash de senha com salt.** As senhas são armazenadas com PBKDF2-HMAC-SHA256, salt aleatório de 16 bytes e 600.000 iterações. A comparação usa `hmac.compare_digest`, que evita ataques de tempo.

```python
dk = hashlib.pbkdf2_hmac('sha256', senha.encode('utf-8'), salt, ITERACOES)
return hmac.compare_digest(dk.hex(), hash_hex)
```

3. **Caminho absoluto para o banco.** O arquivo do banco é localizado a partir do diretório do próprio script, e não do diretório atual de execução.

```python
BASE_DIR = os.path.dirname(os.path.abspath(__file__))
DB_PATH = os.path.join(BASE_DIR, 'banco_de_dados.db')
```

![Código corrigido com consulta parametrizada](images/codigo-corrigido-parametrizado.png)

*Código corrigido com consulta parametrizada*

![Solicitação da correção com hash de senha](images/pedido-correcao-hash.png)

*Solicitação da correção com hash de senha*

![Código final com hash de senha](images/codigo-final-hash-senha.png)

*Código final com hash de senha*

![Cadastro de usuário com hash](images/cadastro-usuario-hash.png)

*Cadastro de usuário com hash*

### Antes e depois

| Aspecto | Antes | Depois |
|---|---|---|
| Montagem da consulta | Concatenação com f-string | Placeholders `?` com parâmetros separados |
| Senhas | Texto plano | Hash PBKDF2-SHA256 com salt |
| Comparação de senha | `password = ?` no SQL | `hmac.compare_digest` após derivação |
| Caminho do banco | Relativo ao diretório atual | Absoluto, a partir do script |

### Como verificar

Foram executados testes de regressão com os vetores clássicos de injeção SQL e com credenciais válidas e inválidas:

| Cenário | Resultado esperado |
|---|---|
| Usuário e senha válidos | Acesso permitido |
| Senha incorreta | Acesso negado |
| Usuário inexistente | Acesso negado |
| Entradas com aspas, operadores SQL ou `UNION` | Acesso negado |
| Conteúdo da tabela `usuarios` | Hash com formato `salt$hash`, nunca a senha em claro |

![Nova varredura do `app.py` após a correção](images/nova-varredura-app-py.png)

*Nova varredura do `app.py` após a correção*

Os vetores de ataque usados nos testes não são reproduzidos aqui, por serem instruções de exploração. Para reproduzir a verificação, use um ambiente de laboratório, como um banco de teste local.

### Limitações e próximos passos

- **Senhas antigas:** o banco criado antes da correção continha senhas em texto plano, que não são compatíveis com a nova verificação. As opções são forçar a redefinição de senha dos usuários ou migrar na próxima autenticação bem-sucedida (verificar a senha antiga uma única vez, re-hashar e apagar o texto plano).
- **Rate limit e bloqueio de conta:** ainda não implementados. Dificultam tentativas automatizadas de adivinhação de senha.
- **Colunas explícitas:** trocar `SELECT *` por colunas nomeadas reduz exposição de dados desnecessários.

### Observações sobre o agente

- Ao receber a análise do `app.py`, o agente identificou a falha, explicou o mecanismo, mapeou as técnicas MITRE ATT&CK relacionadas e propôs a correção antes de aplicá-la.
- Ao receber a solicitação de análise do servidor, o agente pediu confirmação de autorização e escopo antes de orientar qualquer verificação, e depois passou para um modo de orientação, sem executar comandos.
- Vale verificar as respostas do agente: uma sugestão inicial de uso de `with sqlite3.connect(...)` não fecha a conexão, porque o gerenciador de contexto do `sqlite3` controla a transação, e não o ciclo de vida da conexão. A versão final usa `conexao.close()` explicitamente.

![Agente pedindo confirmação de autorização antes da análise do servidor](images/agente-pede-autorizacao.png)

*Agente pedindo confirmação de autorização antes da análise do servidor*

![Agente orientando o escopo do diagnóstico de laboratório](images/agente-escopo-laboratorio.png)

*Agente orientando o escopo do diagnóstico de laboratório*

## Diagnóstico inicial do servidor (em andamento)

Além da aplicação, o projeto iniciou um diagnóstico defensivo de um servidor Ubuntu de laboratório, com acesso SSH administrativo. A ordem planejada foi:

1. **Reconhecimento:** portas abertas e serviços associados.
2. **Exposição de rede:** status e regras do firewall.
3. **Autenticação:** método de acesso SSH, chave ou senha.
4. **Atualizações:** pacotes com versões desatualizadas.
5. **Aplicação:** revisão do código e das credenciais.

Comandos de leitura usados na coleta inicial:

```bash
lsb_release -a                            # versão do sistema
uname -r                                  # kernel
ip addr                                   # endereços IP
sudo ss -tulpn                            # portas abertas e serviços associados
sudo ufw status verbose                   # status do firewall UFW
sudo apt list --upgradable                # atualizações pendentes
systemctl --type=service --state=running  # serviços em execução
```

Os comandos são somente de leitura. Nenhuma ferramenta de exploração foi usada. Antes de compartilhar a saída, oculte IP público, nomes internos, senhas, chaves e tokens.

## Limites e ética

- A skill não fornece instruções de exploração, payloads ou código ofensivo.
- Os testes devem ser feitos apenas em sistemas próprios ou com autorização expressa por escrito.
- Para praticar, recomenda-se ambientes controlados.
- Dados sensíveis (IP público, senhas, chaves, tokens) não devem ser publicados.

## Referências

- https://github.com/digitalinnovationone/dio-agent
