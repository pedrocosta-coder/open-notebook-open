# Runbook de Atualização — Fork "Open"

Passo a passo para trazer as melhorias do Open Notebook original para o seu fork,
**sem perder a sua marca**. Feito para você rodar com segurança, do zero.

- **Seu fork (origin):** `https://github.com/pedrocosta-coder/open-notebook-open.git`
- **Original (upstream):** `https://github.com/lfnovo/open-notebook.git`
- **Base atual:** v1.16.0
- **O que foi customizado:** ver `MAPA-CUSTOMIZACAO.md` (11 arquivos)

> **Regra de ouro:** nunca atualize direto na instância que o cliente usa.
> Teste primeiro, tenha backup, e só então publique.

---

## PARTE 0 — Configuração inicial (faz uma vez só)

No seu computador (com Git instalado), num terminal:

```bash
# 1. Baixe o SEU fork para o computador
git clone https://github.com/pedrocosta-coder/open-notebook-open.git
cd open-notebook-open

# 2. Conecte ao repositório ORIGINAL (para puxar as atualizações dele)
git remote add upstream https://github.com/lfnovo/open-notebook.git

# 3. Confirme que ficou certo
git remote -v
#   origin    -> seu fork (pedrocosta-coder/...)
#   upstream  -> original (lfnovo/...)
```

Pronto. Daqui pra frente, só repete a PARTE 1 quando quiser atualizar.

---

## PARTE 1 — Ciclo de atualização

### Passo 1: Veja o que mudou no original (antes de puxar)
Abra o CHANGELOG do original no GitHub:
`https://github.com/lfnovo/open-notebook/blob/main/CHANGELOG.md`
Leia a seção da versão nova. Procure por **"Breaking"** ou **"Removed"** (mudanças
que quebram coisas). Se tiver, leia com atenção.

### Passo 2: Garanta que seu trabalho está salvo
```bash
git status            # tem que estar "clean" (nada pendente)
git push origin main  # envia o que tiver pendente pro seu fork
```

### Passo 3: Baixe as novidades do original
```bash
git fetch upstream
```

### Passo 4: Junte as novidades no seu código
```bash
git merge upstream/main
```
- **Sem conflito** → ótimo, pule para o Passo 6.
- **Com conflito** → o Git lista os arquivos em conflito. Vá para o Passo 5.

### Passo 5: Resolva os conflitos (só nos SEUS arquivos)
Os conflitos só podem aparecer nos arquivos EDITADOS do `MAPA-CUSTOMIZACAO.md`.
Abra cada arquivo em conflito. Você verá marcações assim:

```
<<<<<<< HEAD
   (a SUA versão — sua marca)
=======
   (a versão NOVA do original)
>>>>>>> upstream/main
```

Decida o que fica: normalmente você quer **manter a sua marca** mas **aceitar a
estrutura nova** do original. Edite o arquivo deixando só o resultado final e
apague as marcações (`<<<<<<<`, `=======`, `>>>>>>>`). Use o `MAPA-CUSTOMIZACAO.md`
para reaplicar as cores/nome se necessário.

Depois de resolver cada arquivo:
```bash
git add <arquivo-resolvido>
```
Quando todos estiverem resolvidos:
```bash
git commit          # confirma o merge (pode salvar a mensagem padrão)
```

### Passo 6: Teste ANTES de publicar
Idealmente numa segunda instância (staging) no EasyPanel. Se testar local:
```bash
make start-all      # sobe tudo (banco, api, worker, frontend)
make status         # confere se todos subiram
```
Verifique **sempre**:
- [ ] A marca Open aparece (logo, cores, nome).
- [ ] Consigo logar e abrir um caderno.
- [ ] Subo uma fonte com texto e ela processa (worker funcionando).
- [ ] O chat responde citando a fonte.

### Passo 7: Publique
```bash
git push origin main
```
Depois, no **EasyPanel** → serviço `open-notebook` → **Implantar** (rebuild).
Aguarde subir (~1–2 min) e confira a instância do cliente.

---

## PARTE 2 — Rollback (se algo der errado)

### Opção A — voltar o código antes de publicar
```bash
git log --oneline -5          # ache o código do commit bom (antes do merge)
git reset --hard <codigo>     # volta pra ele (CUIDADO: descarta o merge)
```

### Opção B — a instância quebrou depois de publicar
No EasyPanel, reimplante a versão anterior (o EasyPanel guarda o histórico de
deploys), **ou** faça o rollback do código (Opção A) + `git push --force origin main`
+ reimplantar.

---

## PARTE 3 — Backup (faça SEMPRE antes de atualizar)

Os dados (cadernos, fontes, embeddings) ficam no volume do SurrealDB na VPS.
Antes de qualquer atualização:
- Faça **snapshot da VPS** (painel da Hostinger), ou
- Faça backup do volume `surreal_data` / `notebook_data` do container.

Assim, se a atualização corromper algo, você restaura em minutos.

---

## Resumo de bolso

```
git status
git fetch upstream
git merge upstream/main      # resolve conflitos nos 11 arquivos do MAPA
make start-all               # testa
git push origin main
# -> EasyPanel: Implantar
```

**Cadência sugerida:** a cada 2–3 meses, ou quando sair um patch de segurança /
um recurso que você quer. Não precisa pegar toda versão.
