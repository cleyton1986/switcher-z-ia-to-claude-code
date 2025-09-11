# Claude Code Environment Switcher

Um script em **bash** que permite alternar facilmente entre o **Claude Code com GLM-4.5 (via Z.AI)** e a instalação original do **Claude Code**.

## Funcionalidades

* Alternar entre Claude Code com GLM-4.5 e o Claude Code original
* Detecção automática do caminho de instalação do Claude Code
* Suporte a argumentos opcionais como `--dangerously-skip-permissions`
* Comportamento padrão: iniciar o Claude Code original quando nenhum parâmetro for fornecido
* Interface simples de linha de comando, com opções claras
* Gerenciamento automático de configuração
* Verificação de status para consultar o ambiente atual
* Script genérico que funciona em qualquer sistema Linux/macOS

## Pré-requisitos

* Claude Code instalado no seu sistema (em qualquer localização padrão)
* Chave de API do Z.AI (para usar o modelo GLM-4.5)
* Ambiente de shell Bash (Linux/macOS)

## Instalação

1. **Clone ou baixe o repositório:**

```bash
git clone https://github.com/seu-usuario/claude-code-switcher.git
cd claude-code-switcher
```

2. **Torne o script executável:**

```bash
chmod +x claude-switcher
```

3. **Copie para um diretório no PATH** (opcional, para uso global):

```bash
# Exemplo para /usr/local/bin
sudo cp claude-switcher /usr/local/bin/
```

4. **Configure sua chave de API do Z.AI:**

```bash
# Adicione ao seu perfil shell (~/.bashrc, ~/.zshrc, etc.)
echo 'export ZAI_API_KEY=sua_chave_aqui' >> ~/.bashrc
source ~/.bashrc
```

5. **Crie um alias** (opcional, para substituir o comando `claude`):**

```bash
echo 'alias claude=claude-switcher' >> ~/.bashrc
source ~/.bashrc
```

Substitua `sua_chave_aqui` pela sua chave real do Z.AI.

## Uso

### Comandos básicos

* `claude-switcher` – Inicia o Claude Code original (comportamento padrão)
* `claude-switcher --zai` – Inicia o Claude Code com GLM-4.5 (via Z.AI)
* `claude-switcher --original` – Força o uso do Claude Code original
* `claude-switcher --status` – Exibe o status do ambiente atual
* `claude-switcher --dangerously-skip-permissions` – Pula verificações de permissão (opcional)

### Exemplos

```bash
# Iniciar Claude Code original
claude-switcher

# Iniciar Claude Code com GLM-4.5
claude-switcher --zai

# Iniciar com skip de permissões
claude-switcher --zai --dangerously-skip-permissions

# Verificar configuração atual
claude-switcher --status

# Com alias configurado
claude --zai
claude --status
```

## Como funciona

O script funciona com as seguintes características:

1. **Detecção automática**: Localiza automaticamente a instalação do Claude Code em caminhos padrão:
   - `~/.claude/local/claude`
   - `which claude`
   - `/usr/local/bin/claude`
   - `/opt/claude/claude`

2. **Configuração dinâmica**: Modifica o arquivo `~/.claude/settings.json` antes de iniciar a aplicação:
   - **Claude Code original**: gera um arquivo de configurações vazio
   - **Claude Code com GLM-4.5**: configura endpoint Z.AI com modelo GLM-4.5 e GLM-4-32B-0414-128K

3. **Backup automático**: Cria backups das configurações existentes antes de qualquer alteração

4. **Argumentos opcionais**: Suporta flags como `--dangerously-skip-permissions`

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
* **GLM-4-32B-0414-128K** como modelo rápido/leve (busca em arquivos, checagem de sintaxe e tarefas auxiliares)

Esse balanceamento garante **desempenho, velocidade e custo otimizados**.

## Solução de problemas

### Erro "Command not found"

Certifique-se de que o script está em um diretório dentro do seu **PATH** e que ele é executável:

```bash
which claude-switcher
chmod +x /caminho/para/claude-switcher
```

### Erro "Claude Code installation not found"

O script não conseguiu localizar o Claude Code. Verifique se está instalado em um dos caminhos padrão ou disponível no PATH:

```bash
which claude
ls -la ~/.claude/local/claude
```

### Erro "ZAI\_API\_KEY environment variable is not set"

Configure sua chave de API do Z.AI:

```bash
export ZAI_API_KEY=sua_chave_aqui
```

### Claude Code não inicia com o modelo esperado

Verifique sua configuração atual:

```bash
claude-switcher --status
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


