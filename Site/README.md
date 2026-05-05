# Balance by Linedata — Pacote de correções (Pacote C completo)

Pacote com correções dos 17 itens identificados na auditoria do site `balance.ia.br`.

## 📁 Arquivos no pacote

### Modificados
- `index.html` — substitui o atual `Site Balance.html` (renomear no servidor)
- `contato.html` — substitui o atual

### Novos
- `politica-privacidade.html`
- `lgpd.html`
- `termos-uso.html`
- `politica-cookies.html`
- `legal-shared.css` — CSS comum das 4 páginas legais
- `robots.txt`
- `sitemap.xml`

## 🚀 Passos de implantação

### 1. Renomear arquivo principal no servidor
- O arquivo atual `Site Balance.html` deve ser **renomeado para `index.html`**
- Isso faz com que `balance.ia.br/` carregue direto sem precisar de URL com espaço (`Site%20Balance.html`)
- ⚠ Após renomear, qualquer link externo apontando para `balance.ia.br/Site%20Balance.html` quebrará. Se houver muitos, configure um redirect 301 no servidor.

### 2. Subir todos os arquivos do pacote
Para a raiz do site (`/` ou `public_html`).

### 3. Google Analytics 4 — JÁ CONFIGURADO ✅
O Measurement ID **`G-2NHPHX3MXJ`** já está incorporado em `index.html` e `contato.html`. Após subir os arquivos, o tracking começa automaticamente.

Para verificar se está funcionando:
1. Acesse `balance.ia.br` em uma aba anônima
2. Abra o [Google Analytics](https://analytics.google.com) → Relatórios → Tempo real
3. Você deve ver 1 usuário ativo (você mesmo) em até 30 segundos

### 4. Revisar páginas legais com jurídico
Os 4 arquivos legais (`politica-privacidade.html`, `lgpd.html`, `termos-uso.html`, `politica-cookies.html`) são **modelos base**. Antes de publicar definitivamente:

- Preencher todos os campos marcados como `[PLACEHOLDER]` (em destaque visual azul)
- Validar com advogado especializado em LGPD
- Atualizar a "data da última atualização" em cada documento
- Específico de **Privacidade**: listar operadores reais (Web3Forms, GA4, hospedagem, etc.)
- Específico de **Termos**: definir foro

### 5. Imagem para Open Graph
Por enquanto está usando o `logo_clean.png` como preview de compartilhamento. Para melhor resultado em LinkedIn/WhatsApp, criar uma imagem **1200×630px** dedicada e substituir nas tags `og:image` e `twitter:image` (em `index.html`, `contato.html` e nas 4 páginas legais).

### 6. Submeter sitemap ao Google
- Após subir, abrir o [Google Search Console](https://search.google.com/search-console)
- Adicionar a propriedade `balance.ia.br`
- Em **Sitemaps**, submeter `https://balance.ia.br/sitemap.xml`

## ✅ Itens corrigidos (vs. auditoria original)

| # | Item | Status |
|---|------|--------|
| 1 | Erros de português ("sobre deles", "inteligência Conversacional", "atrito.Impacto") | ✅ Corrigido |
| 2 | Páginas legais inexistentes (8 links quebrados) | ✅ 4 páginas criadas (modelo base) |
| 3 | `Site Balance.html` com espaço | ✅ Renomeado para `index.html` |
| 4 | Falta favicon | ✅ Adicionado em todos os arquivos |
| 5 | Falta Open Graph / Twitter Card | ✅ Adicionado em todos os arquivos |
| 6 | Contato sem menu mobile | ✅ Botão "Voltar" agora visível em mobile |
| 7 | Vídeos sem `aria-label` | ✅ Adicionado nos 3 vídeos |
| 8 | `setLang` quebrava checkbox de consentimento | ✅ Tratamento especial via `data-i18n-consent` |
| 9 | Logo sem dimensões (layout shift) | ✅ `width`/`height` adicionados |
| 10 | Vídeos sem `preload` otimizado | ✅ `preload="metadata"` e `preload="none"` |
| 11 | Estado de carregamento | ✅ Já existia no form, melhorado |
| 12 | Atributo `lang` não atualizava | ✅ `setLang` atualiza `<html lang>` |
| 13 | Sem analytics | ✅ GA4 configurado (`G-2NHPHX3MXJ`) |
| 14 | Sem `robots.txt` / `sitemap.xml` | ✅ Criados |
| 15 | Headers de segurança | ⚠ Configurar no servidor (fora do escopo HTML) |
| 16 | Capitalização inconsistente nos taglines | ✅ Padronizada |
| 17 | CTA hero sem pré-seleção do select | ✅ `?interesse=demo` + JS de leitura |

## ⚠ Pontos pendentes (fora do escopo do HTML)

### Headers HTTP (item 15)
No servidor, configure os seguintes headers para ganhar segurança:

```
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Frame-Options: SAMEORIGIN
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: geolocation=(), microphone=(), camera=()
```

Como configurar depende do servidor (Apache `.htaccess`, Nginx, Cloudflare). Se me disser qual é, te mando a configuração específica.

### Form do Web3Forms ainda em teste
Pelo seu print do Office 365, o e-mail `contato@linedata.com.br` deu bounce na verificação. Confirme que:
1. A access key foi verificada com um e-mail funcional
2. O e-mail de destino configurado no painel Web3Forms é o que você quer receber leads
3. Teste o formulário no navegador antes de considerar pronto

## 🧪 Como testar localmente antes de subir

1. Baixe todos os arquivos do pacote
2. Abra `index.html` no navegador (duplo clique)
3. Navegue por todas as páginas (incluindo legais)
4. Teste o lang switcher (PT/EN/ES) — verifique se o checkbox de consentimento mantém os links em todos os idiomas
5. No mobile (DevTools → modo dispositivo), confirme que:
   - Menu hambúrguer no `index.html` funciona
   - Botão "Voltar ao site" no `contato.html` continua visível
6. Abra `index.html?interesse=demo` (manualmente) → não funciona em arquivo local, mas no servidor sim
7. Após subir, teste o formulário com dados reais
