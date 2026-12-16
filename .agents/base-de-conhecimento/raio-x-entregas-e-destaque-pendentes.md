# Raio-X da Entrega Final v1 e Destaque dos Pendentes

**Data do registro:** 15/12/2026  
**Referência:** Padrão visual do **Raio-X** e da **Matriz Semafórica** do dashboard de Projeto Integrador 2 (`pi2-live.js` / `pi2-live.css`), adaptado para a aba **4. Projetos Ativos** (`#tab-projetos-ativos`) em `2026-2/index.html`, `2026-2/ice-live.js`, `2026-2/ice-live.css` e `2026-2/ice-config.js`.

---

## 1. Origem do Padrão Visual

O painel **Raio-X da Entrega Final • Artigo Refinado v1** (`#raiox-entregas-v1`) e o destaque visual nos cards de projetos ativos trazem para a UC Iniciação Científica e Extensionista o padrão já consolidado no **Raio-X** e na **Matriz Semafórica** do dashboard de **Projeto Integrador 2** (`pi2-live.js` / `pi2-live.css`):

- **Grade de 4 quadros clicáveis (`.raiox-grid` / `.raiox-card`):** funciona simultaneamente como resumo numérico por status (`v1 Completa`, `v1 Incompleta`, `Sem Entrega`, `Link a Corrigir`) e como filtro interativo dos cards abaixo (`ICE.filtrarEntregaV1`; clicar novamente no mesmo quadro remove o filtro e exibe todos os grupos ativos).
- **Semáforo nos cards (`.entrega-v1-pendente`, `.entrega-v1-parcial`, `.entrega-v1-entregue`) e faixa no topo (`.entrega-v1-faixa*`):** cada card recebe borda colorida e uma faixa superior resumindo a situação ou exatamente o que falta.
- **Destaque pulsante para pendências:** o quadro *Sem Entrega* (quando `> 0`) e os cards `.entrega-v1-pendente` usam animações sutis (`ice-pend-glow` e `ice-pulse-soft`), desativadas automaticamente quando o usuário ativa `@media (prefers-reduced-motion: reduce)`.

---

## 2. Critérios de Classificação da Entrega Final (`situacaoEntregaV1`)

Um projeto ativo é considerado com **`v1 Completa` (`entregue`)** somente quando atende simultaneamente a **todos** os critérios abaixo:

1. **Link de leitura do Overleaf** válido (`statusLinkOverleaf(p.overleaf) === 'ok'`);
2. **Todas as 8 seções em v1** (`sec.v1 === sec.total`, calculado por `contarSecoesProjeto(p.secoes)`);
3. **Gráficos** marcados como presentes (`sec.graficos`);
4. **Tabela** marcada como presente (`sec.tabelas`).

Os três níveis de classificação dos cards são:

| Nível (`nivel`) | Condição | Destaque no card |
|---|---|---|
| `pendente` (**Sem Entrega**) | Sem link do Overleaf (`statusLinkOverleaf === 'pendente'`) | Borda vermelha pulsante + faixa *"Entrega v1 pendente — falta o link do Overleaf"* |
| `parcial` (**v1 Incompleta**) | Possui link do Overleaf, mas falta link de leitura ou algum item (seções em v1, gráficos ou tabela) | Borda âmbar + faixa *"v1 incompleta — falta: ..."* listando os itens ausentes |
| `entregue` (**v1 Completa**) | Link de leitura do Overleaf + 8 seções em v1 + gráficos + tabela | Borda verde + faixa *"Entrega v1 completa"* |

---

## 3. Regra de Validação do Link do Overleaf (`statusLinkOverleaf`)

A validação do link do Overleaf segue exatamente a mesma regra adotada no **PI 2 em 14/12/2026**:

- **`/read/` ou `/share#` (regex `/\/read\/|\/share(?:$|[#?\/])/i`)** → status **`ok`** (conta como **link de leitura** válido).
- **`/project/` sem `/share`** → status **`privado`** (entra no quadro **"Link a Corrigir"** e impede que o projeto seja marcado como *v1 Completa*).
- **URL HTTP fora desses padrões** → status **`edicao`** (também entra em **"Link a Corrigir"**).
- **Vazio ou sem `http`** → status **`pendente`** (entra em **"Sem Entrega"**).

---

## 4. Como Alterar o Prazo da Entrega Final

O contador regressivo (`.ice-prazo-badge`, calculado por `infoPrazoEntregaFinal()`) é controlado exclusivamente pelo campo `prazoEntregaFinal` em `2026-2/ice-config.js`, no formato ISO 8601 com fuso horário (`-03:00`):

```js
// 2026-2/ice-config.js
prazoEntregaFinal: '2026-12-16T23:59:00-03:00',
```

Estados automáticos da badge de prazo conforme o tempo restante:
- **`normal` (azul):** 72h ou mais restantes (`Faltam N dias`);
- **`urgente` (âmbar pulsante):** entre 24h e 72h restantes (`Faltam N dias` ou `Faltam Nh`);
- **`critico` (vermelho pulsante):** menos de 24h restantes (`Faltam Nh`);
- **`vencido` (cinza):** prazo já ultrapassado (`Prazo encerrado`).

Para alterar o prazo em novas edições ou prorrogações, basta atualizar `prazoEntregaFinal` em `2026-2/ice-config.js` e atualizar o parâmetro de cache-busting (`?v=...`) da tag `<script src="ice-config.js?v=...">` em `2026-2/index.html`.
