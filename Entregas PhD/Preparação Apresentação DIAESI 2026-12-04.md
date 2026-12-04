# Preparação: 1ª Apresentação DIAESI (04/12/2026)

Versão a apresentar: `1a Apresentação Tese DIAESI - RafaelSilva.pptx` (13 slides, 02/12).

## A regra de ouro

**A HeteroGNN ainda não tem resultados.** O que está feito: Caravels (aceite), revisão sistemática, simulador e pipeline de dados para grafo. O modelo está *desenhado*, não treinado e avaliado. Dizer isto cedo e sem rodeios protege-te: qualquer pergunta difícil sobre a GNN passa a ser "boa questão, é exatamente o que o paper de maio 2027 vai responder".

Frases úteis:
- "Ainda não tenho resultados para isso; o plano de avaliação é X."
- "Comecei por um baseline simples de propósito; isso é uma das extensões."
- "Não sei responder com rigor agora, mas vou verificar." (é perfeitamente aceitável no 1º ano)

## Coisas a corrigir/ajustar nos slides antes de apresentar

1. **Falta o slide de Conclusões.** O template exige-o (1 slide). A versão de 26/11 tinha um bom (slide 11); copiar para antes das Publicações.
2. **C2 (slide 3) diz "resolve conflitos"** como se estivesse feito. O Head B está planeado. Trocar por "vai prever ... e resolver conflitos" ou dizê-lo oralmente.
3. **Slide 8: "p95 < 0,02 ms" no MQTT.** 20 µs é latência local ao broker, não de rede. Se perguntarem: "medido localmente no broker, sem atravessar a rede; a latência entre caravelas é a dos 53 ms".
4. **Slide 13: "IF 6,5" da Neurocomputing.** Confirmar o valor atual no JCR antes de apresentar.
5. **Slide 5: "MCP é norma".** Dizer "norma de facto", não há norma formal.
6. **Tamanho.** O template pede 1 a 3 slides de implementação; tens 6 (7 a 12). Se o tempo for curto, passar os slides 11 e 12 para backup e só os mostrar se perguntarem sobre a GNN.

## Perguntas prováveis sobre GNN (com resposta simples)

### Conceitos base

**O que é uma GNN, numa frase?**
Cada nó atualiza a sua representação agregando a informação dos vizinhos ("message passing"). Com 2 camadas, um nó "vê" até 2 saltos de distância. No nosso caso, o utilizador "sente" a temperatura via sensor → espaço → utilizador.

**O que tem de "heterogénea"?**
Há vários tipos de nó (user, space, sensor, device, actuator) e de aresta (located_in, installed_in, acts_on...). Cada tipo de aresta tem os seus próprios pesos, porque "sensor mede espaço" não é a mesma relação que "pessoa está no espaço". O `to_hetero` do PyTorch Geometric pega num modelo normal e duplica as camadas por tipo de aresta automaticamente.

**Porquê grafo e não uma tabela com XGBoost/MLP?**
- O número de pessoas, quartos e dispositivos varia de casa para casa; o grafo lida com isso naturalmente, uma tabela não.
- O conflito é relacional: duas pessoas no mesmo quarto são duas arestas para o mesmo nó. Uma linha por pessoa perde essa informação.
- Os pesos são partilhados por tipo, por isso o modelo funciona em casas que nunca viu (indutivo).
- **E deves dizer:** um MLP/XGBoost tabular vai ser um dos baselines de comparação. Se a GNN não ganhar, isso também é um resultado.

**Porquê snapshots de 15 min e não uma GNN temporal (TGN, etc.)?**
Baseline primeiro. A dimensão temporal entra como atributos (ex.: minutos desde a chegada). Uma GNN temporal é uma extensão possível se o baseline mostrar que o tempo importa.

### Os dois "heads"

**Head A: o que é (μ, σ)?**
Em vez de prever só "a pessoa quer 21 °C", prevê "21 °C ± 1,5". μ é a preferência, σ é a incerteza do modelo. Treina-se com Gaussian NLL (negative log-likelihood), que penaliza tanto errar o valor como estar confiante demais.
Para que serve σ: pessoa nova (cold start) → σ alto → o sistema pergunta em vez de assumir. Em conflitos, quem tem preferência mais certa pode pesar mais.

**Head B: como resolve conflitos?**
Junta as previsões das pessoas presentes num setpoint para o quarto, com pesos de atenção α que dependem do contexto. Está planeado, não implementado.
Pergunta de seguimento provável: *"É justo? Quem tem mais peso?"* → "A justiça é precisamente o tema do paper 3 (out 2027). No baseline os pesos são aprendidos; depois vou impor e medir critérios de justiça."
Cuidado: não dizer que a atenção "explica" a decisão; é um indicador, não uma explicação garantida.

### Dados e avaliação (as perguntas mais perigosas)

**"Se o simulador foi feito por ti, a GNN não aprende só o que tu programaste?" (circularidade)**
É a crítica mais provável. Resposta:
- Na casa real é impossível saber a preferência verdadeira; no simulador ela é conhecida (μ* oculto), por isso dá para medir exatamente se o modelo a recupera.
- O simulador está calibrado com dados reais (HETUS para rotinas, modelo de ocupação de Page et al., ASHRAE 55 para conforto).
- Por isso existe a validação na casa real (Home Assistant, mesmo formato de eventos) e o escritório em 2027 (sim-to-real é o paper 7).

**"Quais são os rótulos? Carregar no botão é um bom sinal?"**
O rótulo é o setpoint quando a pessoa mexe no AVAC. Limitação real: as pessoas só mexem quando estão desconfortáveis, e muitas vezes não mexem de todo (feedback enviesado e esparso). Reconhecer isso; é parte do motivo para usar σ e perguntar ativamente (RQ3).

**"Como evitas data leakage?"**
- A aresta user → prefers → device é só rótulo, nunca entra no modelo.
- Corte temporal (treina no passado, testa no futuro).
- Holdout de casas inteiras e de pares (utilizador, contexto) nunca vistos.

**"Contra o quê comparas?"**
Baselines sensatos (confirmar com o orientador se já estão definidos): setpoint fixo/ASHRAE, média histórica por utilizador, MLP ou XGBoost tabular, GNN homogénea (sem tipos). Métricas: erro de μ face ao μ* (MAE), calibração de σ (NLL, cobertura dos intervalos).

**"100 casas é pouco para deep learning?"**
Cada casa dá um grafo por janela de 15 min: 100 casas × 60 dias × 96 janelas ≈ 576 mil snapshots. O desafio é a diversidade (179 pessoas), não a quantidade bruta; daí o holdout de casas.

### Ligação com o resto

**"No Caravels usaste uma árvore + Q-learning. Porquê mudar para GNN?"** (muito provável, os slides 7 e 10 mostram as duas)
A estrutura do Caravels era construída à mão e por utilizador: funciona e é explicável, mas não aprende a partir dos sensores nem generaliza para casas novas. A GNN aprende a estrutura a partir dos dados e partilha conhecimento entre casas. O Caravels validou a infraestrutura e o conceito; a GNN é o passo seguinte.

**"Porque não usar só um LLM?"**
LLMs não têm memória numérica calibrada sobre cada ocupante. O grafo é essa memória; o LLM é a interface e o raciocínio. Se σ é alto, o LLM pergunta.

**"E a privacidade, a GNN corre onde?"**
No edge, por edifício (caravela). Como os pesos são partilhados por tipo, há a porta aberta para aprendizagem federada entre edifícios, mas não está no âmbito atual.

## Perguntas gerais (não GNN)

- **"5 RQs e 4 contributos é muito. Qual é o núcleo?"** → C2 (preferência calibrada multi-ocupante em grafo). O resto é a infraestrutura (C1, feita) e a interface/controlo (C3, C4) à volta dela.
- **"7 artigos até junho 2028 é realista?"** → O 1 é o baseline; os 2 a 7 são extensões sobre o mesmo modelo e simulador, cada uma isola uma variável. Se for preciso cortar, cortam-se do fim.
- **"O que é aliestesia?"** → O mesmo estímulo térmico é sentido como agradável ou desagradável conforme o estado atual da pessoa (ex.: ar fresco sabe bem quando se tem calor).
