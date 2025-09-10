# Alternador de Ambiente do Claude Code

Um script em **bash** que permite alternar facilmente entre o **Claude Code com GLM-4.5 (via Z.AI)** e a instalação original do **Claude Code**.

## Funcionalidades

* Alternar entre Claude Code com GLM-4.5 e o Claude Code original
* Comportamento padrão: iniciar o Claude Code original quando nenhum parâmetro for fornecido
* Interface simples de linha de comando, com opções claras
* Gerenciamento automático de configuração
* Verificação de status para consultar o ambiente atual

## Pré-requisitos

* Claude Code instalado no seu sistema
* Chave de API do Z.AI (para usar o modelo GLM-4.5)
* Ambiente de shell Bash

## Instalação

1. Salve o script como `claude-switcher` em um diretório que esteja no seu **PATH** (como `/usr/local/bin` ou `~/bin`):

```bash
# Por exemplo, se você salvou o arquivo em /usr/local/bin
sudo chmod +x /usr/local/bin/claude-switcher
```

2. Crie um **alias** para substituir o comando original `claude`, adicionando esta linha ao seu perfil de shell (`~/.bashrc`, `~/.zshrc`, etc.):

```bash
echo 'alias claude=claude-switcher' >> ~/.bashrc
source ~/.bashrc
```

3. Configure sua chave de API do Z.AI como variável de ambiente:

```bash
echo 'export ZAI_API_KEY=sua_chave_aqui' >> ~/.bashrc
source ~/.bashrc
```

Substitua `sua_chave_aqui` pela sua chave real do Z.AI.

## Uso

### Comandos básicos

* `claude` – Inicia o Claude Code original (comportamento padrão)
* `claude --zai` – Inicia o Claude Code com GLM-4.5 (via Z.AI)
* `claude --original` – Força o uso do Claude Code original
* `claude --status` – Exibe o status do ambiente atual

### Exemplos

```bash
# Iniciar Claude Code original
claude

# Iniciar Claude Code com GLM-4.5
claude --zai

# Verificar configuração atual
claude --status
```

## Como funciona

O script funciona modificando o arquivo de configurações do Claude Code (`~/.claude/settings.json`) antes de iniciar a aplicação:

* **Claude Code original**: gera um arquivo de configurações vazio, permitindo que o Claude Code use a configuração padrão.
* **Claude Code com GLM-4.5**: configura o arquivo de configurações com o endpoint da API do Z.AI e sua chave de API, apontando para o modelo GLM-4.5.

O script cria automaticamente um backup do arquivo de configuração antes de alterar qualquer coisa.

## Configuração

### Chave de API do Z.AI

Para usar o Claude Code com GLM-4.5, configure sua chave de API do Z.AI:

```bash
export ZAI_API_KEY=sua_chave_aqui
```

Para persistência, adicione esta linha ao seu perfil de shell (`~/.bashrc`, `~/.zshrc`, etc.).

### Seleção de modelos

O script configura o Claude Code para usar:

* **GLM-4.5** como modelo principal (diálogo, planejamento, programação e raciocínio complexo)
* **GLM-4.5-Air** como modelo rápido/leve (busca em arquivos, checagem de sintaxe e tarefas auxiliares)

Esse balanceamento garante **desempenho, velocidade e custo otimizados**.

## Solução de problemas

### Erro "Command not found"

Certifique-se de que o script está em um diretório dentro do seu **PATH** e que ele é executável:

```bash
which claude-switcher
chmod +x /caminho/para/claude-switcher
```

### Erro "ZAI\_API\_KEY environment variable is not set"

Configure sua chave de API do Z.AI:

```bash
export ZAI_API_KEY=sua_chave_aqui
```

### Claude Code não inicia com o modelo esperado

Verifique sua configuração atual:

```bash
claude --status
```

Se os ajustes não corresponderem ao esperado, execute novamente o comando ou valide sua chave de API.

### Problemas no arquivo de configurações

O script cria backups automaticamente. Se houver problemas, restaure manualmente:

```bash
cp ~/.claude/settings.json.bak ~/.claude/settings.json
```

## Licença

Este projeto está licenciado sob a **MIT License** – veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## Recursos relacionados
* [Z.AI](https://chat.z.ai/)
* [Preços da API Z.AI](https://z.ai/subscribe)
* [Documentação da API Z.AI](https://docs.z.ai/scenario-example/develop-tools/claude)
* [Documentação oficial do Claude Code](https://docs.anthropic.com/claude/docs/claude-code)

---


