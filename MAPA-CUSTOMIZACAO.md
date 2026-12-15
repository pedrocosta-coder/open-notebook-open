# Mapa de Customização — Fork "Open" (white-label do Open Notebook)

Este documento registra **tudo** que foi alterado no seu fork em relação ao
projeto original. É o seu mapa para resolver conflitos rápido ao atualizar:
você bate o olho e sabe exatamente o que precisa proteger.

- **Base:** Open Notebook **v1.16.0**
- **Seu fork (origin):** `https://github.com/pedrocosta-coder/open-notebook-open.git`
- **Original (upstream):** `https://github.com/lfnovo/open-notebook.git`

---

## Princípio: fork mínimo

Apenas **11 arquivos** foram alterados em relação ao original. Quanto menos
muda, mais fácil atualizar. **Não aumente essa lista sem necessidade** — recursos
novos devem ir por fora (ex.: n8n), não dentro do código.

---

## 1. Arquivos EDITADOS (ATENÇÃO: podem dar conflito ao atualizar)

Estes arquivos existem no original e nós mexemos neles. São os únicos que podem
gerar conflito num `merge`. Se o conflito desfizer sua marca, reaplique os valores abaixo.

### Marca visual (frontend)

| Arquivo | O que mudamos |
|---|---|
| `frontend/src/app/layout.tsx` | Título da aba e descrição → "Open" |
| `frontend/src/lib/locales/pt-BR/index.ts` | Nome do app nos textos → "Open" |
| `frontend/src/app/globals.css` | Cores da marca (verde Open) |
| `frontend/src/components/layout/AppSidebar.tsx` | Logo na barra lateral |
| `frontend/src/components/auth/LoginForm.tsx` | Logo na tela de login |
| `frontend/src/app/favicon.ico` | Favicon da marca |

### Comportamento da IA

| Arquivo | O que mudamos |
|---|---|
| `prompts/chat/system.jinja` | Grounding estrito: a IA só responde com base nas fontes e cita de onde tirou |

---

## 2. Arquivos NOVOS (NÃO dão conflito)

Estes arquivos não existem no original — nós criamos. Um `merge` do original
nunca mexe neles, então são seguros.

| Arquivo | Para que serve |
|---|---|
| `frontend/public/logo-open.png` | Logo da marca Open |
| `frontend/public/icon-open.png` | Ícone (versão compacta) |
| `docker-compose.easypanel.yml` | Compose single-container para deploy no EasyPanel |
| `IMPLANTACAO-WHITELABEL.md` | Runbook de implantação |
| `MAPA-CUSTOMIZACAO.md` | Este documento |
| `RUNBOOK-ATUALIZACAO.md` | Passo a passo para atualizar o fork |

---

## 3. Valores da marca (para reaplicar se um conflito apagar)

### Cores (em `frontend/src/app/globals.css`)

**Tema claro:**
- `--fern: #189648`  (verde Open principal)
- `--fern-deep: #147a3a`
- `--primary: #189648`
- `--primary-hover: #147a3a`

**Tema escuro:**
- `--fern: #22b35a`
- `--fern-deep: #2bc466`
- `--primary: #22b35a`
- `--primary-hover: #2bc466`

Cinza da marca: `#bababa`

### Nome
- Nome curto: **Open**
- Nome completo: **Open Comunicação & Conhecimento**

---

## 4. Configuração que vive FORA do código (no EasyPanel)

Estas NÃO estão no Git — ficam nas variáveis de ambiente do serviço no EasyPanel.
Ao recriar o serviço, lembre-se delas:

- `OPEN_NOTEBOOK_ENCRYPTION_KEY` (chave de criptografia — guarde em local seguro)
- `OPEN_NOTEBOOK_PASSWORD` (senha de acesso ao app)
- `SURREAL_PASSWORD=root` (o SurrealDB single-container usa root fixo)
- `SURREAL_USER=root`, `SURREAL_NAMESPACE=open_notebook`, `SURREAL_DATABASE=production`
- `API_URL=/api` (essencial: faz o frontend achar a API na mesma origem)
- `INTERNAL_API_URL=http://localhost:5055`
- `OPEN_NOTEBOOK_ENABLE_DOCLING=true` (liga o OCR; o motor de processamento é
  escolhido na tela Configurações → "Simples" p/ texto, "Docling" p/ escaneado)

### Modelos de IA (configurados na tela Modelos do app, não no Git)
- Chat / Contexto Grande / Transformação: `gpt-6.1-terra`
- Embedding: `text-embedding-3-small`
