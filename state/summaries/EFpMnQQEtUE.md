## O QUE CAI DE MATEMÁTICA FINANCEIRA NO EXAME DE SUFICIÊNCIA 2026.3?

**Em uma frase:** A professora Larissa Guimarães faz uma revisão rápida de matemática financeira para o Exame de Suficiência, com foco no que a FGV vem cobrando: juros compostos, sistemas de amortização e análise de investimentos.

### Principais pontos

1. **Custo-benefício do conteúdo.** Matemática financeira costuma ter uma questão na prova, às vezes duas. Estatística às vezes nem aparece. A professora separa as questões "obrigatórias" das "erráveis". As erráveis são as que fogem do nível da prova e exigiriam muito estudo para pouco retorno. Uma questão de taxa de inflação já cobrada é dada como exemplo de errável.

2. **Tendência recente da banca.** Antes caíram juros compostos, uma questão teórica e uma de inflação. De 2025 para cá, a cobrança se concentrou em análise de investimentos e amortização:
   - duas provas seguidas com payback;
   - três provas seguidas com sistema de amortização;
   - na edição mais recente, com duas questões, uma de amortização e uma de juros compostos.

3. **Juros simples.** A recomendação é resolver por raciocínio (porcentagem ou regra de três) em vez de decorar fórmula, porque o cálculo é proporcional.

4. **Juros compostos.** Aqui é preciso saber a fórmula. Os juros incidem sobre o capital e também sobre os juros acumulados, por isso a multiplicação pelo tempo vira potência. Em ambos os regimes, o montante é o capital somado aos juros.

5. **Comparação entre simples e composto.** O composto nem sempre é maior. Com taxa anual:
   - prazo menor que 1 ano: o simples é maior;
   - prazo de exatamente 1 ano: os dois são iguais;
   - prazo maior que 1 ano: o composto é maior, que é a situação mais comum em prova.

   Segundo a professora, isso já apareceu em uma questão teórica.

6. **Exemplo resolvido de juros compostos.** Aplicação de R$ 25.000 por 2 anos a 8% ao ano. O montante é 25.000 × (1,08)², ou seja, 25.000 × 1,1664. O alerta é que se eleva ao quadrado, e não se multiplica por 2. Na HP12C, basta informar 25.000 em PV, 8 em i e 2 em n, e pedir FV.

7. **Descontos.** O tema nunca caiu, então é uma aposta fraca. Desconto é o abatimento por antecipar um pagamento, ou seja, a retirada dos juros da operação.
   - **Desconto racional (por dentro):** usa as mesmas fórmulas de juros simples e compostos, só que com outros nomes. O valor nominal corresponde ao montante e o valor atual corresponde ao capital.
   - **Desconto comercial (por fora):** é o único diferente. É calculado sobre o valor nominal (o valor futuro), com os termos trocados de lado e subtração no lugar da soma. A professora recomenda decorar.

8. **Sistemas de amortização, uma aposta forte da FGV.** A lógica é comum a todos:
   - parcela = amortização + juros;
   - juros = saldo devedor × taxa.

   O que muda é o elemento que fica fixo:
   - **Price:** a parcela é constante. Amortização e juros variam. No início se paga quase só juros e, à medida que o saldo devedor cai, os juros diminuem e a amortização cresce. A parcela sai por fórmula (que precisa ser decorada e já foi cobrada) ou pela tecla PMT da HP12C.
   - **SAC:** a amortização é constante. Como os juros caem com o saldo devedor, as primeiras parcelas são as mais caras e o valor da parcela diminui ao longo do tempo.
   - **SAM (misto):** é a média simples entre as parcelas do SAC e do Price.

9. **Exemplo resolvido de SAC.**
   - Empréstimo de R$ 240.000 em 30 meses, com taxa de 4%.
   - Amortização mensal: 240.000 ÷ 30 = R$ 8.000.
   - Para a 5ª parcela, quatro parcelas já foram pagas (R$ 32.000 amortizados), então o saldo devedor é R$ 208.000.
   - Juros: 208.000 × 4% = R$ 8.320.
   - Parcela: 8.000 + 8.320 = R$ 16.320.

   Para qualquer outra parcela, o passo a passo é o mesmo. Para a 10ª, por exemplo, considera-se o saldo após 9 pagamentos.

10. **Análise de investimentos, outro tema que a FGV gosta.**
    - **Valor presente (VP):** valor futuro dividido por (1 + i) elevado a n. Mostra quanto um valor futuro vale na data zero.
    - **Valor presente líquido (VPL):** soma dos retornos trazidos a valor presente menos o investimento inicial. Se o resultado for negativo, o projeto não compensa.
    - **Taxa interna de retorno (TIR):** a taxa que torna o VPL igual a zero, ou seja, a que iguala retornos e investimento.
    - **Taxa mínima de atratividade (TMA):** o retorno mínimo que o investidor aceita. O projeto vale a pena se a TIR for maior que a TMA.
    - **Payback:** o tempo para recuperar o investimento. No simples, usam-se os fluxos sem ajuste. No descontado, os fluxos são trazidos a valor presente antes do cálculo.

11. **Exemplo resolvido de payback simples.** Investimento de R$ 100.000. Primeiro se calcula o lucro de cada ano (receita menos despesa) e depois se acumula:
    - 2024: R$ 15 mil (ainda no prejuízo);
    - 2025: acumulado de R$ 50 mil;
    - 2026: acumulado de R$ 100 mil.

    O payback ocorre ao final de 2026. A partir daí, o que entra é lucro.

### Detalhes que valem atenção

- **Banca:** FGV.
- **Prioridades de estudo:** sistemas de amortização (SAC, Price e SAM), análise de investimentos (VPL, TIR, TMA, payback) e juros compostos. Descontos nunca caíram.
- **Exemplos de juros simples:** 3% ao ano por 3 anos dão 9%. 2% ao mês por 6 meses dão 12%.
- **Taxa em decimal:** é sempre preciso converter (8% vira 0,08).
- **(1,08)² = 1,1664:** um cuidado clássico para não multiplicar por 2.
- **Teclas da HP12C:** PV (valor presente), FV (valor futuro), i (taxa), n (tempo) e PMT (parcela do Price). A ordem de entrada dos dados não importa.
- **Exemplo de Price:** com parcela de R$ 2.500, saldo devedor de R$ 1.000 e taxa de 10%, os juros são R$ 100 e a amortização é R$ 2.400.
- **Exemplo de SAC:** com amortização fixa de R$ 2.000, juros de R$ 1.000 no 1º mês dão parcela de R$ 3.000. Juros de R$ 800 no 2º mês dão parcela de R$ 2.800.
- **Exemplo de VPL:** investimento de R$ 2.000 com retornos de R$ 500, R$ 1.000 e R$ 2.000. Se os retornos trazidos a valor presente somarem R$ 2.500, o VPL é de R$ 500.
- **Exemplo de desconto:** uma dívida de R$ 10 mil para daqui a 6 meses, quitada em 3 meses por R$ 8 mil, gera desconto de R$ 2 mil.
- **Material da aula:** a professora mostra um resumo com as fórmulas na tela e sugere tirar print. O próximo vídeo da série será sobre estatística.

### Para quem é útil

Para estudantes e bacharéis em Ciências Contábeis que vão prestar o Exame de Suficiência do CFC e querem uma revisão objetiva de matemática financeira, focada no que a FGV tem cobrado.
