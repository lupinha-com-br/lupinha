<p align="center">
  <a href="https://lupinha.com.br/"><img src="assets/logo.png" alt="Lupinha" width="120" height="120"></a>
</p>

<h1 align="center">Lupinha</h1>

<p align="center">
  <a href="https://lupinha.com.br/">https://lupinha.com.br</a> · <a href="https://lupinha.com.br/conectar/">Conectar ao seu assistente / Connect to your assistant</a>
</p>

**PT:** Busca de produtos da Shopee Brasil em português, ordenados pela IA conforme o pedido, com o preço de hoje.

**EN:** Shopee Brazil product search in Portuguese, ranked by AI fit to the request, with today's price.

Este repositório guarda o conector (servidor MCP) da Lupinha, as skills de compra e o plugin que instala os dois de uma vez. O código do site e do servidor não está aqui.

This repository holds the Lupinha connector (MCP server) entry, the shopping skills for Brazil and the plugin that installs both at once. The site and server code are not here.

## Skills

Cinco skills de compra no Brasil, só de instruções: sem chave, sem cadastro e sem script. Usam o conector da Lupinha quando ele está ligado e, sem ele, as páginas públicas de https://lupinha.com.br. Todo link vai pra página do produto na Lupinha; todo preço sai com a loja e a data da leitura. A Lupinha pode receber comissão das lojas; o preço pra você não muda.

Five instruction-only shopping skills for Brazil (no key, no sign-up, no script), using the Lupinha connector when available and Lupinha's public pages otherwise.

| Skill | O que a pessoa pede | O que entrega |
|---|---|---|
| [`lupinha`](skills/lupinha/SKILL.md) | "qual X comprar até R$ Y", "A ou B", "onde está mais barato" | as 3 escolhas (mais indicada, mais barata que resolve, um degrau acima) com motivo, preço com loja e data, veredito do histórico e o link da Lupinha |
| [`lupinha-pagina-de-decisao`](skills/lupinha-pagina-de-decisao/SKILL.md) | "monta uma página pra eu decidir" | um arquivo HTML só, sem dependência externa, que cabe no celular: escolhas, ordenar por preço, nota ou indicação, marcar 2 e ver lado a lado, histórico |
| [`lupinha-presente`](skills/lupinha-presente/SKILL.md) | "presente pra minha mãe até R$ 200", amigo secreto, Natal | 3 a 5 ideias de perfis diferentes, com o porquê de cada uma |
| [`lupinha-vigia-de-preco`](skills/lupinha-vigia-de-preco/SKILL.md) | "me avisa quando baixar" | o agente da pessoa guarda o alvo e confere uma vez por dia; a Lupinha não guarda contato |
| [`lupinha-conjunto-no-orcamento`](skills/lupinha-conjunto-no-orcamento/SKILL.md) | "home office com R$ 3.000", volta às aulas, enxoval | um item por necessidade, a soma contra o teto e a troca mais barata e a melhor de cada item |

### Instalar / Install

1. **Claude Code (plugin: conector + as 5 skills):**
   ```
   /plugin marketplace add lupinha-com-br/lupinha
   /plugin install lupinha@lupinha
   ```
   Ou numa linha só (Claude Code 2.1.275 ou mais novo): `/plugin install lupinha --marketplace lupinha-com-br/lupinha`
2. **Qualquer agente compatível com Agent Skills (skills.sh: Claude Code, Codex, Cursor, Copilot, Gemini CLI e outros):**
   ```
   npx skills add lupinha-com-br/lupinha
   ```
3. **Gemini CLI (extensão: conector + skills):**
   ```
   gemini extensions install https://github.com/lupinha-com-br/lupinha
   ```
4. **Codex:** copie as pastas de `skills/` pra `~/.agents/skills/` (ou `.agents/skills/` do projeto). Cada skill traz `agents/openai.yaml` com o conector como dependência.
5. **Hermes:** `hermes skills install lupinha-com-br/lupinha/skills/lupinha` (troque o fim pelo nome de cada skill), ou pelo skills.sh e pelo ClawHub.
6. **OpenClaw:** pelo ClawHub, ou copie as pastas de `skills/` pra pasta de skills do seu agente.
7. **Claude (site e app):** compacte a pasta da skill em `.zip` e envie na área de Skills das configurações; ligue também o conector (passo a passo em https://lupinha.com.br/conectar/).
8. **Manual, em qualquer cliente:** copie a pasta `skills/<nome>/` pra pasta de skills do seu agente. Sem o conector, as skills funcionam lendo as páginas públicas do site.

---

## Português

### O que faz

O servidor MCP da Lupinha dá ao seu assistente de IA uma ferramenta de busca de produtos. Você pede um produto do jeito que falaria com alguém ("cadeira de escritório até 600 reais pra passar o dia sentado") e o assistente recebe os produtos que mais combinam com o pedido, com preço de hoje, avaliações e o link da loja.

### Endereço

```
https://lupinha.com.br/mcp/conectar
```

Público, grátis, sem login nem chave. Transporte Streamable HTTP. Só leitura.

### Ferramenta

| Ferramenta | Recebe | Devolve |
|---|---|---|
| `buscar_produtos` | `pedido`: o pedido da pessoa, em português, com detalhes (pra quem, pra quê, estilo), de 2 a 2.000 letras. `preco_max` (opcional): preço máximo em reais. | Até 8 produtos da Shopee Brasil, do mais ao menos indicado, com nome, foto, preço de hoje, estrelas, avaliações, quantos já vendeu, o link da loja e o link da página do produto na Lupinha. |

A ferramenta só busca: não compra, não acessa conta nem carrinho. Não mostra armas, tabaco e nicotina, itens adultos, remédio de receita, falsificados, espionagem nem explosivos.

### Limites

O limite é coletivo: cada assistente faz até 20 buscas por minuto e 400 por dia na Lupinha, somando todo mundo que usa aquele assistente, e todos juntos até 1.000 por dia. Quando passa, a Lupinha pede pra tentar de novo em um minuto.

### Como ligar

O passo a passo completo, com o trecho pronto pra copiar, está em **https://lupinha.com.br/conectar/**.

1. **ChatGPT:** em Settings, Plugins, procure Lupinha e instale.
2. **Claude (site, app e Desktop):** Customize, Connectors, Add custom connector, cole o endereço.
3. **Claude Code:** `claude mcp add --transport http lupinha https://lupinha.com.br/mcp/conectar`
4. **Cursor:** no `~/.cursor/mcp.json`, `{"mcpServers": {"lupinha": {"url": "https://lupinha.com.br/mcp/conectar"}}}`
5. **VS Code (Copilot):** comando "MCP: Add Server", escolha HTTP e cole o endereço.
6. **Windsurf:** no arquivo de MCP do Cascade, `{"mcpServers": {"lupinha": {"serverUrl": "https://lupinha.com.br/mcp/conectar"}}}`
7. **Gemini CLI:** `gemini mcp add --transport http lupinha https://lupinha.com.br/mcp/conectar`
8. **Outros clientes MCP:** use o endereço acima com transporte HTTP, sem autenticação.

### Privacidade e termos

A Lupinha recebe só o pedido de produto e o preço máximo, se você disse um. Nunca o seu nome nem a conversa. Os links pra loja são de afiliado: se você comprar, a Lupinha pode ganhar uma comissão, e o preço pra você não muda. A comissão não muda a ordem dos produtos.

1. Política de privacidade: https://lupinha.com.br/privacidade/
2. Termos de uso: https://lupinha.com.br/termos/
3. Como ganhamos dinheiro: https://lupinha.com.br/sobre/#como-ganhamos-dinheiro

---

## English

### What it does

The Lupinha MCP server gives your AI assistant a product search tool. Ask for a product the way you would ask a person ("ergonomic office chair under 600 reais for sitting all day") and the assistant gets the products that best fit the request, with today's price, ratings and the store link.

### Endpoint

```
https://lupinha.com.br/mcp/conectar
```

Public, free, no login and no key. Streamable HTTP transport. Read only.

### Tool

| Tool | Input | Output |
|---|---|---|
| `buscar_produtos` | `pedido`: the request, in Portuguese, with details (who, what for, style), 2 to 2,000 characters. `preco_max` (optional): maximum price in BRL. | Up to 8 Shopee Brazil products, best fit first, with name, photo, today's price, stars, reviews, units sold, the store link and the product page on Lupinha. |

The tool only searches: it does not buy and does not access any account or cart. Searches run in Portuguese, in Brazilian stores, with prices in BRL; the assistant translates your request when you write in another language.

### Limits

Limits are shared: each assistant can make up to 20 searches per minute and 400 per day on Lupinha, across all of its users, and all assistants together up to 1,000 per day. Above that, Lupinha asks to try again in a minute.

### How to connect

Full step by step guide, with copy ready snippets: **https://lupinha.com.br/conectar/**.

1. **ChatGPT:** Settings, Plugins, search for Lupinha and install.
2. **Claude (web, app and Desktop):** Customize, Connectors, Add custom connector, paste the endpoint.
3. **Claude Code:** `claude mcp add --transport http lupinha https://lupinha.com.br/mcp/conectar`
4. **Cursor:** in `~/.cursor/mcp.json`, `{"mcpServers": {"lupinha": {"url": "https://lupinha.com.br/mcp/conectar"}}}`
5. **VS Code (Copilot):** run "MCP: Add Server", choose HTTP and paste the endpoint.
6. **Windsurf:** in the Cascade MCP config file, `{"mcpServers": {"lupinha": {"serverUrl": "https://lupinha.com.br/mcp/conectar"}}}`
7. **Gemini CLI:** `gemini mcp add --transport http lupinha https://lupinha.com.br/mcp/conectar`
8. **Other MCP clients:** use the endpoint above over HTTP, with no authentication.

### Privacy and terms

Lupinha receives only the product request and the maximum price, if you gave one. Never your name or the conversation. Store links are affiliate links: if you buy, Lupinha may earn a commission, and your price does not change. Commissions never change the product order.

1. Privacy policy: https://lupinha.com.br/privacidade/
2. Terms of use: https://lupinha.com.br/termos/
3. How we make money: https://lupinha.com.br/sobre/#como-ganhamos-dinheiro

---

## Neste repositório / In this repository

1. `skills/`: as cinco skills / the five skills.
2. `.claude-plugin/plugin.json` e `.claude-plugin/marketplace.json`: o plugin do Claude Code e o canal próprio / the Claude Code plugin and its marketplace.
3. `.mcp.json`: o endereço do conector, que o plugin liga sozinho / the connector endpoint the plugin turns on.
4. `gemini-extension.json`: a extensão do Gemini CLI / the Gemini CLI extension.
5. `server.json`: a ficha do servidor no registro oficial do MCP / the official MCP Registry entry.
6. `assets/`: a logo (`logo.svg`, `logo.png`, `logo-400.png`) / the logo.
7. `CHANGELOG.md`: versões / versions.
8. `LICENSE`: MIT-0. O nome e a logo da Lupinha são marca e não entram na licença / the Lupinha name and logo are trademarks and are not covered by the license.
