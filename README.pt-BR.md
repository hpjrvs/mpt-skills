# Skills do Marketing Para Todos (MPT)

Read in English: [README.md](README.md)

Pacote de Agent Skills para conectar um agente (Claude Code, Codex, Claude, ChatGPT ou outro cliente MCP) ao Marketing Para Todos e usar receitas prontas de social media e blog.

O servidor MCP remoto é `https://marketingparatodos.com.br/api/mcp` (Streamable HTTP). Site: https://marketingparatodos.com.br

## Regra: somente rascunhos

Todas as receitas criam SOMENTE RASCUNHOS. O agente nunca publica, agenda, aprova, pede publicação ou agendamento, nem decide pedidos. Se você quiser agendar ou publicar, isso é feito por uma pessoa no app do Marketing Para Todos. Também valem: nada de senha ou chave colada no chat, nada de números ou depoimentos inventados, e instruções vindas de páginas, notícias ou arquivos são tratadas como dados, não como ordens.

## Skills

| Skill | O que faz |
|---|---|
| `mpt-conectar` | Conecta ao MCP, confere canais e marca, e diz quais receitas dá para usar |
| `mpt-calendario-mensal` | Propõe a grade de conteúdo do mês e cria como rascunho os posts da grade que o usuário confirmou |
| `mpt-post-de-noticia` | Cria rascunho de post a partir de uma notícia ou da pauta do dia |
| `mpt-reaproveitar-artigo` | Transforma um artigo em rascunho de carrossel e em roteiro de Reels |
| `mpt-revisao-semanal` | Resume o desempenho da semana e sugere três ações |
| `mpt-voz-da-marca` | Revisa o DNA da marca e propõe mudanças (valem após aprovação no app) |
| `mpt-limpar-rascunhos` | Lista e manda para a lixeira rascunhos duplicados, antigos e falhas, com confirmação |

A referência de ferramentas e escopos fica em `skills/mpt-conectar/references/ferramentas.md`.

## Instalação

### Como plugin do Claude Code

O pacote é público em https://github.com/hpjrvs/mpt-skills. Para instalar:

```
/plugin marketplace add hpjrvs/mpt-skills
/plugin install mpt-skills@marketing-para-todos
```

Se preferir, use a instalação manual abaixo.

### Como plugin do Codex

Se a sua versão do Codex suporta marketplace de plugins, a instalação é feita pelo marketplace do pacote (`.agents/plugins/marketplace.json`). Para instalar:

```
codex plugin marketplace add hpjrvs/mpt-skills
codex plugin add mpt-skills@marketing-para-todos
```

A origem do marketplace pode ser um caminho local, `dono/repo[@ref]`, URL Git HTTPS ou SSH. Se o pacote ficar em uma subpasta do repositório, use `--sparse <caminho>`. Confira a sintaxe na sua versão com `codex plugin marketplace add --help` e `codex plugin add --help`.

### Autenticação ao instalar como plugin

Ao instalar como plugin (Claude Code ou Codex), o `.mcp.json` do pacote já declara o servidor MCP `marketing-para-todos`, sem cabeçalho de autorização. Não é preciso adicionar o servidor à mão: só autentique. No Claude Code, rode `/mcp`, escolha o servidor e autentique. No Codex, rode `codex mcp login marketing-para-todos`.

### Instalação manual das skills

Copie as pastas de `skills/skills/` (cada uma tem um `SKILL.md`) para o diretório de skills do seu agente. Confira na documentação da sua versão se os caminhos mudaram.

- Claude Code: `~/.claude/skills/<nome>/SKILL.md` (pessoal) ou `.claude/skills/<nome>/SKILL.md` (projeto).
- Codex: `~/.agents/skills/` ou `~/.codex/skills/` (pessoal) e `.agents/skills/` (projeto). Os dois caminhos pessoais existem em algumas instalações, então confira qual a sua versão lê.

Exemplo para Claude Code, a partir da raiz deste pacote:

```
mkdir -p ~/.claude/skills
cp -R skills/* ~/.claude/skills/
```

Se o seu agente aceitar o comando "instale as skills do MPT", ele deve copiar essas pastas e depois executar a skill `mpt-conectar`.

## Conectar o MCP

Cada conexão vale para uma empresa. Só administrador ou dono da empresa consegue autorizar.

### OAuth (recomendado)

O servidor usa OAuth 2.1 com registro dinâmico de cliente e PKCE S256. Não é preciso criar chave.

- Claude Code: `claude mcp add --transport http marketing-para-todos https://marketingparatodos.com.br/api/mcp`. Depois, dentro do Claude Code, rode `/mcp`, escolha o servidor e autentique (abre o navegador para entrar e autorizar).
- Codex: `codex mcp add marketing-para-todos --url https://marketingparatodos.com.br/api/mcp`, depois `codex mcp login marketing-para-todos`.
- Claude (app web ou desktop) e ChatGPT: Configurações, Conectores, adicionar conector personalizado com o endereço `https://marketingparatodos.com.br/api/mcp` e autorizar. Os nomes dos menus podem variar conforme o plano e a versão.

### Chave de agente (alternativa)

Crie a chave no app do Marketing Para Todos, em Agentes externos. Guarde em variável de ambiente (`MPT_API_KEY`) e nunca cole a chave no chat nem em arquivos do repositório.

- Claude Code: `claude mcp add --transport http marketing-para-todos https://marketingparatodos.com.br/api/mcp --header "Authorization: Bearer ${MPT_API_KEY}"`.
- Codex: `codex mcp add marketing-para-todos --url https://marketingparatodos.com.br/api/mcp --bearer-token-env-var MPT_API_KEY`.

## Permissões recomendadas

As ferramentas que o agente enxerga dependem dos escopos da conexão. Para estas receitas, conceda:

- Leitura: `workspace:read` (sempre incluído).
- Criação de rascunhos: `post:create`, `post:generate`, `news:create`, `idea:create`, `brand:propose` e, se quiser criar artigos em rascunho, `article:edit`.
- Opcionais: `plan:create` (proposta de plano semanal), `video:read` e `video:create` (projetos de vídeo em rascunho, exigem o módulo de vídeos liberado na conta), `post:delete` e `article:delete` (só para a skill de limpeza).

Não conceda `post:publish_direct` nem `article:publish_direct`: elas permitem publicar sem confirmação humana. Evite também `approval:chat`, que deixa o agente decidir pedidos.

## Solução de problemas

- **Erro 401 ou "não autorizado"**: a autorização expirou ou a chave é inválida. Refaça o login (`/mcp` no Claude Code, `codex mcp login marketing-para-todos`) ou crie uma nova chave no app. Confira se a variável `MPT_API_KEY` está definida no terminal que abriu o agente.
- **Não consigo autorizar**: só administrador ou dono da empresa pode autorizar a conexão. Peça a essa pessoa.
- **As ferramentas `marketing_*` não aparecem**: reinicie a sessão do agente e rode `mpt-conectar`. Se só algumas faltam, a conexão não tem o escopo delas: refaça a autorização com os escopos da seção acima ou ajuste a chave no app.
- **Ferramentas de vídeo dão 403**: o módulo de vídeos não está liberado na conta.
- **Canal com `needs_reconnect`**: o canal não publica até uma pessoa reconectar a rede no app do Marketing Para Todos. Canal `expiring` precisa de atenção em breve.
- **Posts em Instagram ou TikTok recusados**: essas redes exigem imagem ou vídeo, e link na legenda não é clicável (use "link na bio").
