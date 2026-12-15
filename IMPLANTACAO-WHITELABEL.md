# Runbook de Implantação — Open Notebook White-label (marca Open)

Guia para subir uma instância white-label do Open Notebook para um cliente,
do zero até validado. Baseado na implantação de referência feita em 15/12/2026.

> **O que é o produto:** um assistente de conhecimento privado. O cliente
> carrega os documentos internos dele; o assistente responde **com base
> apenas nesses documentos**, citando a fonte, e **recusa** o que não está
> neles. Tudo **armazenado na infraestrutura do cliente** (soberania de dados).

---

## 1. Pré-requisitos

- **VPS** com Docker (ex.: Hostinger KVM 2 — 2 vCPU, 8 GB RAM, 100 GB).
  - ⚠️ Com OCR ligado, o container usa ~5,6 GB de RAM. 8 GB é o mínimo para
    teste; para produção com uso simultâneo, prever mais RAM.
- **EasyPanel** instalado na VPS (plano grátis: até 3 projetos, serviços
  ilimitados — o Open Notebook ocupa **1 serviço**, pode ir num projeto existente).
- **Conta GitHub** com o repositório customizado (este repo).
- **Chave de API da OpenAI** (pré-paga por uso; não é assinatura — o ChatGPT
  Plus NÃO serve). Alternativa: Gemini (também pré-pago).
- **Subdomínio** opcional para HTTPS (ex.: `notebook.cliente.com`).

---

## 2. Preparar o repositório (customização da marca)

Pontos onde a marca vive no código (frontend Next.js):

| O quê | Arquivo |
|---|---|
| Nome exibido | `frontend/src/lib/locales/pt-BR/index.ts` (`appName`, `loginTitle`) e `frontend/src/app/layout.tsx` (title/description) |
| Cor primária | `frontend/src/app/globals.css` → `--primary` e `--fern` (claro e escuro) |
| Logo | `frontend/public/logo-open.png` (usado na sidebar e no login) |
| Ícone/favicon | `frontend/public/icon-open.png` e `frontend/src/app/favicon.ico` |
| Prompt do assistente | `prompts/chat/system.jinja` (regras de grounding — ver seção 7) |

Para um **novo cliente**: trocar logo, cores (`--primary`/`--fern`) e nome, e
dar push. O build do EasyPanel compila o frontend com a nova marca.

---

## 3. Deploy no EasyPanel

1. Abrir um **projeto** existente → `+` → **Compose**.
2. Nomear o serviço (ex.: `open-notebook`).
3. **Source → Git**:
   - Repository: `https://github.com/<user>/<repo>`
   - Branch: `main`
   - Compose file: `docker-compose.easypanel.yml`
4. Definir as **variáveis de ambiente** (seção 4) e salvar.
5. **Implantar** (o primeiro build demora; com OCR, baixa modelos de ML).
6. Configurar o **domínio** (seção 5).

O compose usa a variante **single-container** (`target: single`): app +
SurrealDB embutido num só container. Mais simples de operar.

---

## 4. Variáveis de ambiente

No EasyPanel → serviço → **Ambiente** (toggle "Criar arquivo .env" ligado):

```
OPEN_NOTEBOOK_ENCRYPTION_KEY=<gerar com: openssl rand -hex 32>
OPEN_NOTEBOOK_PASSWORD=<senha de login do cliente>
SURREAL_PASSWORD=root
API_URL=/api
```

- `OPEN_NOTEBOOK_ENCRYPTION_KEY`: criptografa as chaves de API guardadas.
  **Guardar** — se perder, perde o acesso ao que foi salvo.
- `OPEN_NOTEBOOK_PASSWORD`: senha de login. **Sem ela, o app fica sem
  autenticação.**
- `SURREAL_PASSWORD=root`: no single-container o SurrealDB embutido sobe fixo
  com `root/root`. **Tem que ser `root`** ou o app não autentica no banco.
- `API_URL=/api` e `INTERNAL_API_URL`/`OPEN_NOTEBOOK_ENABLE_DOCLING`: já vêm
  no `docker-compose.easypanel.yml`.

---

## 5. Domínio (crítico)

No EasyPanel → serviço → **Domínios** → editar o domínio:

- **Porta: `8502`** (NÃO 80 — o Open Notebook escuta na 8502).
- **Serviço Compose: `open_notebook`**.
- Protocolo HTTP; o EasyPanel coloca HTTPS por cima.

Para domínio próprio: apontar um registro A do subdomínio para o IP da VPS
antes de adicionar o domínio (o EasyPanel emite o certificado).

---

## 6. Configuração dos modelos (dentro do app)

Login → **Settings → Models**:

1. Seção **OpenAI** → **+ Adicionar Configuração** → colar a chave da API.
2. Botão **Modelos** da configuração → janela "Descobrir Modelos":
   - **Tipo do Modelo = Language** → marcar o modelo de chat (ver nota abaixo).
   - **Tipo do Modelo = Embedding** → marcar `text-embedding-3-small`.
3. Em **Atribuições de Modelo Padrão**:
   - **Modelo de Chat** = o modelo de language escolhido.
   - **Modelo de Embedding** = `text-embedding-3-small`.
   - O aviso vermelho de "modelos obrigatórios ausentes" deve sumir.

> **Nota sobre modelos (dez/2026):** os modelos da OpenAI mudam rápido e
> contas diferentes têm acessos diferentes. Se um modelo der
> `404 model_not_found`, a conta não tem acesso — trocar por outro.
> Para RAG com bom custo/qualidade, `gpt-6.1-terra` foi uma boa escolha;
> alternativas: `gpt-6-astra` (topo), `gpt-5.6-sol` (contexto grande),
> `gpt-6-luna` (econômico). **Confirmar sempre o que a conta do cliente
> tem acesso.**

---

## 7. Comportamento do assistente (grounding)

Por padrão, o Open Notebook responde de conhecimento geral quando a pergunta
não está nos documentos (risco de alucinação). O prompt
`prompts/chat/system.jinja` foi ajustado com **regras estritas de grounding**:

- Responder **só** com base no CONTEXT (documentos do caderno).
- Toda afirmação precisa de citação de fonte.
- Se não estiver nos documentos: dizer que **não encontrou** e parar.
- Se for fora do escopo: avisar, não responder.
- Responder no idioma da pergunta.

Esse ajuste é **essencial para a confiança do produto**. Já está no repo.

---

## 8. OCR para documentos escaneados

Leis/decretos oficiais costumam ser PDFs escaneados (sem texto). O OCR
(Docling) está habilitado via `OPEN_NOTEBOOK_ENABLE_DOCLING=true` no compose.

- Os modelos de OCR são cacheados em `/app/data/.cache` (volume persistente),
  então **só baixam na primeira vez**.
- OCR sem GPU é **lento** (minutos por documento) e **pesado** (~5 GB RAM).
- Fontes que falharam com "Could not extract any text content" = escaneadas →
  após o OCR subir, clicar em **Tentar Processamento Novamente**.

---

## 9. Checklist de validação de qualidade

Antes de entregar a um cliente, testar os dois comportamentos:

- [ ] **Dentro do escopo**: pergunta respondida com base nos documentos,
      **com citações** `[source:...]`, e com cautela onde a fonte é ambígua.
- [ ] **Fora do escopo**: pergunta sem resposta nos documentos → o assistente
      **admite que não encontrou** em vez de inventar. (Testar com algo
      claramente externo, ex.: câmbio, esporte.)
- [ ] **Escaneados**: PDFs digitalizados processam após o OCR.

Só considerar validado quando os três passam.

---

## 10. Produção vs. teste (próximos passos por cliente)

- **Soberania total:** com a API da OpenAI, os trechos consultados **transitam**
  pela OpenAI (não ficam armazenados lá; não há treino com dados de API). Se o
  cliente exigir que **nada** saia, usar **modelo local (Ollama)** — exige GPU.
- **Capacidade:** OCR + modelos pesam na RAM. Para produção com volume,
  dimensionar mais RAM ou processar escaneados em lotes.
- **Backup:** fazer backup dos volumes Docker (`/app/data` e os dados do
  SurrealDB) — é onde vivem os documentos e o banco do cliente.
- **Build próprio:** o EasyPanel builda do repositório Git do cliente; cada
  push atualiza a instância. Dá para manter o upstream (`lfnovo/open-notebook`)
  como referência e trazer melhorias quando quiser.

---

## Resumo das "pegadinhas" descobertas (economize tempo)

1. Domínio tem que apontar para a **porta 8502**, não 80.
2. `SURREAL_PASSWORD` tem que ser **`root`** no single-container.
3. **`API_URL=/api`** no container (senão o frontend procura a API em
   `localhost:5055` do navegador do usuário e falha).
4. Modelo da OpenAI pode dar **`404 model_not_found`** — a conta não tem acesso;
   trocar.
5. `text-embedding-3-small` tem que ser cadastrado no **tipo Embedding**, senão
   não aparece no dropdown de embedding.
6. Grounding estrito no prompt é o que impede a alucinação.
7. OCR é pesado (RAM) e lento sem GPU, mas o cache evita re-download.
