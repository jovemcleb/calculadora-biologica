# Feira de Saúde – Calculadora Biológica

Calculadora de **idade biológica** para a estação Confiança da Feira de Saúde. A pessoa responde ao questionário de hábitos e recebe um relatório pronto para imprimir com:

- quantos dos 7 hábitos saudáveis ela pratica;
- a **idade biológica**, isto é, a idade que a saúde dela aparenta;
- a **idade potencial**, que é a idade biológica se ela praticasse os 7 hábitos;
- uma estimativa de **anos de vida que pode ganhar**;
- recomendações para os hábitos que faltam.

É uma única página HTML, sem instalação e sem servidor. Funciona no celular, no tablet e no computador.

> **Aviso.** Esta é uma calculadora educativa independente. **Não é o software oficial "Idade Biológica"** da Health Education Resources (HER), vendido em evangelismodesaude.org, e os resultados podem ser diferentes dos dele. Ela também não é um diagnóstico médico.

## Como usar

1. Acesse https://calculadora-biologica.netlify.app/ ou abra o `index.html` no navegador.
2. Preencha idade, sexo, peso, altura e, se tiver sido medida, a % de gordura corporal.
3. Responda às 6 perguntas de hábitos. O relatório se atualiza enquanto você preenche.
4. Clique em **Imprimir relatório**. Só o relatório vai para o papel, com os logos da Feira.
5. Clique em **Nova pessoa** para limpar o formulário para o próximo visitante.

No celular e no tablet, uma barra fixa no pé da tela mostra a idade biológica e leva até o relatório.

## Como o cálculo funciona

### Os 7 hábitos

Seguimos os critérios rígidos do formulário da Feira:

| Hábito | Conta como saudável quando |
|---|---|
| Sono | dorme de 7 a 8 horas por noite |
| Exercício | faz exercício quase todos os dias |
| Fumo | nunca fumou ou já parou |
| Álcool | não toma nenhuma bebida alcoólica |
| Café da manhã | toma café da manhã quase todos os dias |
| Comer entre as refeições | raramente ou nunca come entre as refeições |
| Peso | a gordura corporal está dentro ou abaixo da faixa ideal da tabela do manual. Sem essa medida, o IMC fica entre 18,5 e 24,9 |

Faixa ideal de gordura corporal, segundo o Manual da Feira de Saúde (p. 64):

| Idade | Mulheres | Homens |
|---|---|---|
| Menos de 30 | 16–18% | 9–13% |
| 30–39 | 18–20% | 12,5–16,5% |
| 40–49 | 18,5–23,5% | 15–19% |
| 50–59 | 21,5–26,5% | 16,5–20,5% |
| 60 ou mais | 22,5–27,5% | 16,5–20,5% |

### Idade biológica e idade potencial

- **Idade biológica** = idade real + ajuste da tabela de Belloc e Breslow (1972), conforme a faixa etária e o número de hábitos.
- **Idade potencial** = idade real + ajuste da coluna de 7 hábitos.

Ajustes, em anos somados à idade real:

| Idade | 0–2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|
| 20–24 | +14,3 | +7,4 | +0,5 | −1,1 | −4,2 | −9,4 |
| 25–29 | +15,6 | +8,2* | +1,8 | −0,9 | −4,5 | −10,2 |
| 30–34 | +16,9 | +9,1 | +3,0 | −0,6 | −4,7 | −11,1 |
| 35–39 | +18,2 | +9,9 | +4,2 | −0,4 | −5,0 | −12,0 |
| 40–44 | +19,4 | +10,7 | +5,3 | −0,1 | −5,2 | −12,9 |
| 45–49 | +20,7 | +11,6 | +6,7 | +0,1 | −5,5 | −13,8 |
| 50–54 | +22,0 | +12,4 | +7,9 | +0,3 | −5,7 | −14,7 |
| 55–59 | +23,3 | +13,2 | +9,0 | +0,6 | −6,0 | −15,5 |
| 60–64 | +24,5 | +14,0 | +10,4 | +0,8 | −6,2 | −16,4 |
| 65–69 | +25,8 | +14,8 | +11,6 | +1,1 | −6,5 | −17,3 |
| 70–74 | +27,1 | +15,7 | +12,8 | +1,3 | −6,8 | −18,2 |

Exemplo: uma pessoa de 45 anos com 4 hábitos soma 6,7 anos. A idade biológica dela é 51,7.

### Anos de vida a ganhar (estimativa)

Usamos o estudo de Harvard de 2018 (Li e colaboradores, *Circulation*). Aos 50 anos, a expectativa de vida restante era:

| | Nenhum hábito | Todos os hábitos | Diferença |
|---|---|---|---|
| Mulheres | 29,0 anos | 43,1 anos | 14,1 anos |
| Homens | 25,5 anos | 37,6 anos | 12,1 anos |

A calculadora divide essa diferença proporcionalmente pelos hábitos que faltam:
**anos a ganhar = diferença × (7 − hábitos) ÷ 7**.

## Suposições e limitações

- **Valor corrigido.** Na fonte consultada, a célula de 25–29 anos com 3 hábitos aparece como +3,3. Esse valor quebra a sequência da coluna, em que cada faixa sobe cerca de 0,8. Usamos +8,2, e o relatório avisa quando esse valor entra no cálculo.
- **Fora de 20 a 74 anos.** A tabela original não cobre essas idades. Usamos a faixa mais próxima, com aviso no relatório.
- **A mesma tabela para os dois sexos.** A tabela de 1972 não separa homens e mulheres. Só os anos a ganhar mudam conforme o sexo.
- **Gordura abaixo da faixa ideal** conta como peso adequado, mas o relatório mostra um alerta.
- **Os anos a ganhar são uma aproximação.** O estudo de Harvard mediu 5 hábitos, aos 50 anos, e não os 7 hábitos da tabela de 1972.
- Pergunta sem resposta conta como hábito não cumprido.

## Fontes

- Belloc, N. B.; Breslow, L. *Relationship of physical health status and health practices*. Preventive Medicine, 1972.
- Tabela de ajustes: "Worksheet No. 5 – Health Status Test", fórum Hope FM (Reino Unido), baseada em Belloc e Breslow (1972).
- Li, Y. et al. *Impact of Healthy Lifestyle Factors on Life Expectancies in the US Population*. Circulation, 2018.
- Organização Mundial da Saúde. Declaração na *The Lancet Public Health*, 2023: não existe nível seguro de consumo de álcool.
- Fraser, G. E.; Shavlik, D. J. *Ten years of life: Is it a matter of choice?* Archives of Internal Medicine, 2001 (Estudo de Saúde Adventista).
- Ministério da Saúde Adventista. *Manual da Feira de Saúde*, 2014: tabela de gordura corporal, identidade visual e logos.

## Publicação

O site está publicado no Netlify: **https://calculadora-biologica.netlify.app/**

É um site estático, só o `index.html`, sem etapa de build. Cada novo commit na branch `main` atualiza o site automaticamente.
