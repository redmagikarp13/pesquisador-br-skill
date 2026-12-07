# Instalação — pesquisador-br-skill

Guia detalhado para instalar as skills no **Google Antigravity** (`agy`, Antigravity IDE, Antigravity 2.0) e no **Claude Code**.

---

## Pré-requisitos

- **Google Antigravity** ou **Claude Code** instalado e configurado
- **Git** instalado
- **Python 3.9+** (apenas se for usar os scripts utilitários)

---

## Google Antigravity (AGY / IDE / 2.0)

As 4 skills (`pesquisador-br`, `revisao-sistematica-br`, `revisor-pares-br` e `tcc-abnt`) seguem o formato aberto `SKILL.md` com carregamento progressivo e funcionam diretamente no Antigravity.

> **Observação de compatibilidade:** o instalador `/plugin marketplace add` e os arquivos em `.claude-plugin/` são recursos específicos do Claude Code. No Antigravity, instale copiando ou criando links simbólicos das pastas de `skills/` para o diretório global ou do workspace.

### Opção A: Instalação global no Antigravity

Fica disponível para todos os seus projetos e workspaces na máquina:

```bash
git clone https://github.com/redmagikarp13/pesquisador-br-skill.git
mkdir -p ~/.gemini/config/skills
cp -r pesquisador-br-skill/skills/* ~/.gemini/config/skills/
```

### Opção B: Instalação por projeto (workspace)

Ideal para versionar junto com o projeto da dissertação, artigo ou TCC:

```bash
mkdir -p .agents/skills
cp -r /caminho/para/pesquisador-br-skill/skills/* .agents/skills/
```

### Opção C: Link simbólico no Antigravity (para desenvolvimento / atualização via `git pull`)

```bash
git clone https://github.com/redmagikarp13/pesquisador-br-skill.git
cd pesquisador-br-skill
mkdir -p ~/.gemini/config/skills
ln -s "$(pwd)/skills/pesquisador-br" ~/.gemini/config/skills/pesquisador-br
ln -s "$(pwd)/skills/revisao-sistematica-br" ~/.gemini/config/skills/revisao-sistematica-br
ln -s "$(pwd)/skills/revisor-pares-br" ~/.gemini/config/skills/revisor-pares-br
ln -s "$(pwd)/skills/tcc-abnt" ~/.gemini/config/skills/tcc-abnt
```

*(Se você também centraliza skills em `~/.agents/skills/`, pode manter links simbólicos apontando de `~/.gemini/config/skills/<skill>` para `~/.agents/skills/<skill>`.)*

Abra uma nova conversa no Antigravity e teste com:

```text
Use a skill pesquisador-br para revisar a estrutura de um artigo científico ABNT.
```

---

## Claude Code

### Método 1: via plugin marketplace (exclusivo do Claude Code)

#### Passo 1: Adicionar marketplace

No Claude Code, execute:

```bash
/plugin marketplace add https://github.com/redmagikarp13/pesquisador-br-skill
```

#### Passo 2: Instalar plugin

```bash
/plugin install pesquisador-br-skill
```

#### Passo 3: Reiniciar Claude Code

Saia do Claude Code e abra novamente. As skills serão detectadas automaticamente.

#### Passo 4: Verificar instalação

Faça uma pergunta que ative a skill:

```
Como faço a estrutura de um TCC ABNT?
```

Se a skill `pesquisador-br` for invocada (você verá a notificação), está funcionando.

---

### Método 2: instalação manual (Claude Code)

#### Passo 1: Clonar repositório

```bash
git clone https://github.com/redmagikarp13/pesquisador-br-skill.git
cd pesquisador-br-skill
```

#### Passo 2: Copiar skills pra Claude Code

##### Linux / macOS
```bash
mkdir -p ~/.claude/skills
cp -r skills/* ~/.claude/skills/
```

##### Windows (PowerShell)
```powershell
$claudeSkills = "$env:USERPROFILE\.claude\skills"
New-Item -ItemType Directory -Force -Path $claudeSkills
Copy-Item -Path .\skills\* -Destination $claudeSkills -Recurse
```

##### Windows (Git Bash)
```bash
mkdir -p ~/.claude/skills
cp -r skills/* ~/.claude/skills/
```

#### Passo 3: Reiniciar Claude Code

Saia e abra novamente.

---

### Método 3: link simbólico (Claude Code — desenvolvimento)

```bash
# Linux/macOS
ln -s "$(pwd)/skills/pesquisador-br" ~/.claude/skills/pesquisador-br
ln -s "$(pwd)/skills/revisao-sistematica-br" ~/.claude/skills/revisao-sistematica-br
ln -s "$(pwd)/skills/revisor-pares-br" ~/.claude/skills/revisor-pares-br
ln -s "$(pwd)/skills/tcc-abnt" ~/.claude/skills/tcc-abnt

# Windows (PowerShell, requer admin)
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\skills\pesquisador-br" -Target "$(pwd)\skills\pesquisador-br"
```

---

## Configuração adicional

### Variáveis de ambiente

A skill **não exige variáveis de ambiente** pra funcionar — todos os scripts usam APIs públicas sem autenticação:

- **SciELO**: API pública, sem key
- **CrossRef**: API pública, sem key (User-Agent já configurado no script)
- **BDTD/IBICT**: acesso direto via web

**Periódicos CAPES** usa autenticação federada (CAFe/Shibboleth com SAML), não token. O acesso é feito pelo navegador do usuário no portal oficial — nenhuma integração programática direta é possível sem credencial institucional.

**Sucupira (Qualis CAPES)**: não tem API pública. Consulta manual via web (o script `verifica_qualis.py` apenas guia o usuário).

Se quiser usar a skill via API direta da Anthropic fora do Antigravity/Claude Code, é necessário `ANTHROPIC_API_KEY`.

### Scripts Python

Pra usar os scripts utilitários:

```bash
# Verificar Python instalado
python --version  # ou python3 --version

# SciELO via ArticleMeta API (por ISSN)
python scripts/busca_scielo.py 0102-311X --max 10

# DOI -> referência ABNT (CrossRef)
python scripts/doi_para_referencia.py 10.1590/S1413-24782020000100008

# Buscar teses via OAI-PMH (UFRGS Lume por padrão)
python scripts/busca_bdtd.py "ensino híbrido"
python scripts/busca_bdtd.py --endpoints              # listar repositórios
python scripts/busca_bdtd.py --sets                   # listar coleções

# Validar formato ABNT 6023 num arquivo de referências
python scripts/valida_referencias.py referencias.txt
python scripts/valida_referencias.py --teste          # auto-teste

# Guia de consulta Qualis (Sucupira não tem API)
python scripts/verifica_qualis.py
```

Não há dependências externas — todos os scripts usam apenas `stdlib` e endpoints públicos.

---

## Troubleshooting

### Skill não é detectada

**Causa**: o arquivo `SKILL.md` não está no diretório esperado pelo agente.

**Solução no Google Antigravity**:
```bash
ls ~/.gemini/config/skills/          # global
ls .agents/skills/                   # ou por projeto
cat ~/.gemini/config/skills/pesquisador-br/SKILL.md | head -10
```

**Solução no Claude Code**:
```bash
ls ~/.claude/skills/
cat ~/.claude/skills/pesquisador-br/SKILL.md | head -10
```

### Triggers não ativam a skill

**Causa**: o pedido não trouxe termos próximos à descrição no `SKILL.md`.

**Solução**: peça **explicitamente** para usar a skill:
```text
Use a skill pesquisador-br pra me ajudar com [tema]
```

### Plugin não instala (marketplace do Claude Code)

**Causa**: URL do repositório errada ou marketplace não configurado.

**Solução**:
```bash
# Listar marketplaces configurados
/plugin marketplace list

# Remover e adicionar de novo
/plugin marketplace remove pesquisador-br-skill
/plugin marketplace add https://github.com/redmagikarp13/pesquisador-br-skill
```

---

## Atualização

### No Antigravity
```bash
cd /caminho/para/pesquisador-br-skill
git pull origin master
# Se instalou por cópia (sem symlink), copie novamente:
cp -r skills/* ~/.gemini/config/skills/
```

### No Claude Code (via plugin)
```bash
/plugin update pesquisador-br-skill
```

### No Claude Code (manual)
```bash
cd /caminho/para/pesquisador-br-skill
git pull origin master
cp -r skills/* ~/.claude/skills/
```

---

## Desinstalação

### Antigravity
```bash
rm -rf ~/.gemini/config/skills/pesquisador-br
rm -rf ~/.gemini/config/skills/revisao-sistematica-br
rm -rf ~/.gemini/config/skills/revisor-pares-br
rm -rf ~/.gemini/config/skills/tcc-abnt
```

### Claude Code (via plugin)
```bash
/plugin uninstall pesquisador-br-skill
```

### Claude Code (manual)
```bash
rm -rf ~/.claude/skills/pesquisador-br
rm -rf ~/.claude/skills/revisao-sistematica-br
rm -rf ~/.claude/skills/revisor-pares-br
rm -rf ~/.claude/skills/tcc-abnt
```

---

## Próximos passos

1. Leia [`docs/USO.md`](USO.md) pra ver exemplos de uso
2. Leia [`docs/ARQUITETURA.md`](ARQUITETURA.md) pra entender a estrutura
3. Conheça as referências de ABNT em [`skills/pesquisador-br/references/abnt/`](../skills/pesquisador-br/references/abnt/)
4. Experimente os scripts em [`scripts/`](../scripts/)

Bem-vindo à pesquisa acadêmica brasileira no Google Antigravity e no Claude Code 🇧🇷
