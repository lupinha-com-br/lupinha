<p align="center">
  <a href="https://lupinha.com.br/"><img src="assets/logo.png" alt="Lupinha" width="120" height="120"></a>
</p>

<h1 align="center">Lupinha</h1>

<p align="center">
  <a href="https://lupinha.com.br/">lupinha.com.br</a> · <a href="https://lupinha.com.br/conectar/">Conectar ao seu assistente / Connect to your assistant</a>
</p>

**PT:** Busca de produtos da Shopee Brasil em português, ordenados pela IA conforme o pedido, com o preço de hoje.

**EN:** Shopee Brazil product search in Portuguese, ranked by AI fit to the request, with today's price.

Este repositório guarda a documentação pública e a ficha de registro do servidor MCP da Lupinha. O código do servidor não está aqui.

This repository holds the public docs and the registry metadata of the Lupinha MCP server. The server code is not here.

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

1. `server.json`: a ficha do servidor no registro oficial do MCP / the official MCP Registry entry.
2. `CHANGELOG.md`: versões / versions.
3. `LICENSE`: os textos deste repositório estão sob CC BY 4.0 / the texts in this repository are licensed under CC BY 4.0.
