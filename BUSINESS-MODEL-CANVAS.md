# Business Model Canvas — Retrofit de Conhecimento (Open)

> Reconstruído a partir da conversa de planejamento. Os blocos marcados **[a validar]**
> ainda não foram decididos em detalhe — confirmar antes de levar a cliente.

**Conceito central:** "retrofit de conhecimento" — transformar o acervo de
treinamentos/EAD (um passivo que se deprecia) num **ativo de conhecimento consultável
24/7**, com a marca Open, hospedado pela Open, usando a **chave de IA do próprio
cliente (BYOK)**.

## 1. Segmentos de Clientes
- **RH / T&D corporativo (B2B)** — foco principal.
- O conteúdo a ser "retrofitado" é do **próprio cliente** (zero risco de direito autoral).

## 2. Proposta de Valor (voltada a resultado, não a característica)
1. **Seu investimento em treinamento volta a render** — o acervo parado vira assistente 24/7.
2. **Menos tempo perdido procurando informação** — a dúvida se resolve na hora, sem reassistir cursos.
3. **Mais resultado do mesmo orçamento de T&D** — custo de reprodução zero sobre o que já pagou.
4. **Novato produtivo rápido, e conhecimento que não vai embora** — onboarding ágil, menos dependência de pessoa-chave.
5. **Informação confiável pra decidir e treinar** — responde citando a fonte, sem "chute".
6. **Solução dedicada com a cara da empresa** — white-label.
7. **Custo de IA transparente e no controle do cliente** — chave própria (BYOK), sem markup nem surpresa.

## 3. Fontes de Receita (3 linhas)
1. **Curadoria do conhecimento** (montar/organizar a base) — pontual (setup/retrofit).
2. **Treinamento no uso** — pontual / por turma.
3. **Fee mensal (assinatura)** — recorrente, o motor do negócio.

Sem markup de IA — o cliente paga a própria API via BYOK.

## 4. Estrutura de Custos
- **Custo de IA ≈ zero** (BYOK — a conta de tokens é do cliente).
- **LGPD:** a Open hospeda dados de terceiros → vira **operador de dados** (contrato de tratamento, medidas de segurança). Obrigação legal, não opcional.
- **Infra de hospedagem** (VPS/servidores), escalável conforme o nº de clientes.
- **Tempo** (curadoria, treinamento, suporte) + **manutenção do fork**.

## 5. Parcerias-Chave
- **OpenAI** (via chave do próprio cliente — BYOK).
- **Hostinger** (VPS) / **EasyPanel** (deploy).
- **lfnovo/open-notebook** (projeto upstream, base do fork).

## 6. Canais — [a validar]
- LinkedIn (principal), indicação / boca a boca, eventos e palestras, representantes locais (Angola).

## 7. Relacionamento com Clientes — [a validar]
- Consultoria próxima / proximidade (parte do fosso); onboarding assistido ("ajudamos você a configurar sua chave").

## 8. Recursos-Chave — [a validar]
- O fork white-label (`pedrocosta-coder/open-notebook-open`) + a infra (VPS/EasyPanel).
- Expertise de IA aplicada e de domínio (vertical).
- A marca Open.

## 9. Atividades-Chave — [a validar]
- Curadoria e estruturação da base de conhecimento do cliente.
- Treinamento no uso.
- Deploy, manutenção e atualização do fork.

---

## Fossos (defensibilidade)
O recurso "chat com curso" **vira commodity** (os LMS vão ter, o NotebookLM já tem, qualquer um pode forkar). O fosso **não** é o recurso — é:

1. **Custo de troca / lock-in** — virar a "fonte única da verdade" do conhecimento do cliente, integrada ao dia a dia.
2. **Especialização vertical** — dominar um nicho (compliance bancário; óleo & gás / logística, tipo SONILS) com templates e expertise de domínio.
3. **Presença local** — Brasil e Angola, mercado subatendido pelas Big Techs (provavelmente o maior fosso real).
4. **Reputação / marca** — virar "o cara de IA para treinamento corporativo no Brasil e em Angola".

**Defesa estratégica:** vender **transformação** (adoção, conhecimento retido, gente mais produtiva), não "a ferramenta" — para não competir por preço de feature.

## Pontos de atenção
- **Margem:** a precificação precisa cobrir o custo real (hospedagem + tempo); o BYOK tira o risco do custo de IA.
- **Concorrência:** plataformas (Hotmart e afins) podem lançar "chat com curso" nativo.
- **Adoção:** o comprador de RH não é técnico — embutir "ajudamos a configurar" no onboarding.
- **LGPD:** operador de dados (obrigação legal).

## Pendência
- **Precificar as 3 faixas** com números reais (porte do cliente × custo de hospedagem) para achar a margem-alvo.
