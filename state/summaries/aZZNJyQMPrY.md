## QUEM PRECISA EMITIR NFS-E NACIONAL E QUAIS SÃO AS PRINCIPAIS MUDANÇAS?

**Em uma frase:** a NFS-e no padrão nacional está sendo adaptada à reforma tributária em etapas, e o contador precisa mapear quem é obrigado e quando, além de parametrizar com antecedência os novos códigos (IBS/CBS, NBS, CST, cClassTrib, indicador de operação e código do Simples Nacional) para que os clientes consigam emitir corretamente a partir de janeiro de 2027.

### Principais pontos

1. **Cronograma por tipo de contribuinte**
   - **Lucro Real e Lucro Presumido:** já emitem NFS-e, e o preenchimento de IBS e CBS é obrigatório desde outubro. Parte do leiaute já segue a Nota Técnica 009 de serviços, que está sendo implantada aos poucos por meio de *releases* publicados no portal.
   - **Simples Nacional:** parte dos serviços começa em janeiro e outra parte em março. A nota terá campos para o percentual de crédito e para o valor da receita bruta do Simples, mas esses campos ainda não estão disponíveis no emissor manual do Portal Nacional. A previsão de liberação é 24 de dezembro.
   - **Pessoa física com profissão regulamentada:** precisará de um CNPJ técnico e passará a emitir a partir de janeiro de 2027.
   - **Demais pessoas físicas contribuintes de IBS/CBS que não sejam nanoempreendedoras:** também entram na obrigatoriedade.
   - **Locação, condomínios e operações com imóveis:** começam em 1º de janeiro de 2027.
   - **Nanoempreendedor:** é a nova figura criada pela reforma, para quem receber até R$ 55 mil no ano (como regra geral, metade do limite do MEI). Um ato conjunto o dispensa da emissão de nota e do CNPJ técnico até 2028. O que vem depois ainda não está definido.
   - Emitir documento fiscal ao prestar serviço já é obrigatório. O que muda conforme cada nota técnica e leiaute é o preenchimento de IBS e CBS.

2. **Principais mudanças na NFS-e**
   - **Novos campos de IBS e CBS**, integrados à calculadora e à apuração assistida da reforma tributária.
   - **CST e cClassTrib** obrigatórios para IBS e CBS.
   - **Indicador da operação**, que define para onde o IBS é devido: local do prestador, do adquirente ou da prestação, conforme o tipo de serviço e as regras do art. 11 da LC 214. O portal oferece uma tabela de correlação com sugestões, mas cada caso deve ser analisado.
   - **Novos fatos geradores sem ISS:** locação, cessão onerosa, arrendamento e outras operações com imóveis, com novos códigos de 9902 a 9905. Na data da aula ainda não era possível emiti-los manualmente.
   - **Condomínios** passam a emitir NFS-e.
   - **Comércio exterior:** passa a ser exigido um grupo maior de informações, como número e valor da fatura.
   - **Ajustes na base de cálculo:** foi criado um campo único de deduções que vale para ISS, Simples Nacional e IBS/CBS.
   - **Representação por procuração:** o escritório pode entrar com o próprio certificado digital e indicar qual empresa está representando para emitir, consultar ou cancelar notas. Antes era preciso usar o certificado de cada cliente.

3. **Onde acompanhar o cronograma e a documentação**
   - No portal da NFS-e, use o segundo link (o portal informativo), e não o primeiro, que é o emissor.
   - Na área de *releases* da NT 009 dá para ver o que já está em produção e o que ainda está pendente. Os releases 1, 2 e 3 já estão em produção, com validade jurídica.
   - Em **Documentação técnica → RTC** ficam as notas técnicas da reforma tributária do consumo e as tabelas.
   - O **Anexo VIII** relaciona código de serviço, NBS, cClassTrib e indicador de operação. É apenas uma sugestão do governo e não substitui a análise da legislação. O contador pode ter entendimento diferente.

4. **Códigos de atividade do Simples Nacional na NFS-e.** A lógica é a mesma do PGDAS, mas a informação passa a ser preenchida já na nota, para que a apuração assistida monte a receita bruta. Os códigos citados:
   - **7:** serviços com incidência de ISS tributados no Anexo III.
   - **8:** serviços com ISS fixo pago em guia municipal, fora do Simples, com o restante no Anexo III (caso dos serviços contábeis).
   - **9:** serviços sujeitos ao Fator R (Anexo III ou V), como saúde e software.
   - **10:** transporte municipal rodoviário, que começa em março.
   - **11:** locação de bens imóveis e outras operações sem ISS.
   - **Construção civil:** pode ir para o Anexo III ou IV, conforme o fornecimento de mão de obra.

5. **Passo a passo sugerido para parametrizar cada cliente**
   1. Identificar o serviço prestado.
   2. Verificar como a receita é enquadrada hoje no PGDAS.
   3. Checar a situação do ISS.
   4. Levantar todos os códigos necessários.
   5. Configurar o sistema emissor.

   Quem usa ERP que gera arquivo e transmite ao Portal Nacional já consegue fazer essas configurações. Quem emite manualmente no portal depende da liberação prevista para 24 de dezembro.

6. **Exemplo prático: escritório de contabilidade no Simples**
   - Opção do Simples e regime de apuração de IBS/CBS pelo Simples (opção 1 no exemplo).
   - Código da LC 116: 17.19. O padrão nacional detalha mais, chegando ao 17.19.01 (serviços de contabilidade).
   - NBS: escolher a de serviços de contabilidade entre as sugeridas no Anexo VIII, que também lista escrituração mercantil e folha de pagamento.
   - Código de atividade do Simples: 7 ou 8, conforme o ISS seja pago dentro do Simples ou em valor fixo.
   - Indicador de operação: para esse serviço, o IBS/CBS é devido no domicílio principal do adquirente.
   - cClassTrib: existe código específico para profissões regulamentadas com redução. Porém, quem recolhe IBS/CBS dentro do Simples não aproveita a redução. Só se beneficia quem recolhe fora do Simples.

7. **Planejamento com terceiros e sistemas**
   - Em locação, administradoras de imóveis podem emitir as notas por procuração. Uma delas informou ao apresentador que já desenvolveu sistema para isso.
   - Isso precisa ser resolvido antes do início da obrigatoriedade, para o escritório não acabar emitindo tudo manualmente.
   - Também é preciso revisar os ERPs para evitar rejeições com o novo leiaute.

8. **Checklist de preparação do cliente**
   - Quais documentos a empresa emite e quando cada um começa.
   - Regime (regular ou Simples) e a decisão pendente sobre a forma de recolhimento no Simples, que agora pode ser tomada porque as alíquotas já são conhecidas.
   - Cadastro de produtos e serviços e classificação fiscal.
   - Para empresas fora do Simples com estoque: o levantamento de estoque na virada do ano gera créditos, então ajustes podem ser necessários.
   - Sistema emissor atualizado, incluindo emissão de nota para multa e juros e nota de baixa de estoque.
   - Testes reais de emissão. Vale pedir ao cliente que teste e envie o resultado.
   - Definir quem gera os eventos (por exemplo, o de crédito): a contabilidade ou o próprio cliente.
   - Mapear clientes por documento, regime e data de início.
   - Parametrizar NBS, CST, cClassTrib, indicador de operação e código do Simples.
   - Treinar a equipe e designar alguém para acompanhar as notas técnicas e repassar as mudanças.
   - Guardar documentação de cada decisão tomada.

9. **PNCT e documentação como defesa**
   - Foi publicado um ato conjunto que enquadra automaticamente as empresas no plano de conformidade do governo.
   - Mesmo assim, o apresentador recomenda guardar provas do esforço de adequação, como e-mails com o fornecedor do sistema, para contestar uma eventual cobrança.
   - Na visão dele, o governo não deve notificar enquanto faltar regulamentação. Depois que tudo for entregue, porém, será preciso estar correto.
   - A prioridade agora é parametrizar as empresas do Simples Nacional para janeiro de 2027.

### Detalhes que valem atenção

- **Datas citadas:**
  - IBS/CBS na NFS-e do Lucro Real e Presumido: obrigatório desde outubro.
  - Novos fatos geradores (locação etc.): previsão de produção em 11 de dezembro.
  - Campos do Simples Nacional no emissor manual do Portal Nacional: previsão de 24 de dezembro.
  - Locação, condomínios, imóveis e pessoa física com profissão regulamentada: janeiro de 2027.
  - Transporte municipal rodoviário no Simples: março.
  - Novos eventos da última nota técnica: um lote previsto para 18 de janeiro de 2027 e outro para 5 de abril.
  - Dia 14: entrada em produção de alterações do Simples Nacional na NF-e e das alterações de locação na NFS-e.
- **Nanoempreendedor:** até R$ 55 mil por ano (metade do limite do MEI), dispensado de nota e de CNPJ técnico até 2028.
- **Normas e referências:** NT 009 da NFS-e e seus releases; art. 11 da LC 214 (local de destino do IBS); LC 116 (lista de serviços); Anexo VIII do portal da NFS-e; PNCT e o ato conjunto de enquadramento automático.
- **Códigos:**
  - 9902 a 9905: novos fatos geradores com imóveis.
  - Atividade do Simples: 7, 8, 9, 10 e 11.
  - Serviço de contabilidade: 17.19 / 17.19.01.
- **Perguntas respondidas na aula:**
  - **CST/cClassTrib no Simples:** a nota técnica não dispensa o preenchimento e não existe código específico para o Simples. O entendimento conservador do mercado é classificar item a item, mesmo sem direito às reduções (por exemplo, um mercadinho com itens de cesta básica). O apresentador discorda dessa exigência. Como a obrigatoriedade para esse caso é em março, ainda pode sair regulamentação.
  - **Locação em município com sistema próprio:** a emissão será obrigatoriamente pelo Portal Nacional, porque a operação não tem ISS e a exigência vem da reforma, não do município.
  - **CNAE x código de serviço:** não existe tabela oficial de correlação e o Portal Nacional não valida esse campo. Na dúvida, consulte o município, que é quem define o ISS. Alguns municípios têm essa correlação.
  - **Nota de baixa de estoque:** depende da legislação de ICMS de cada estado. Em geral, emite-se quando a perda é identificada. Se a contagem é mensal, a nota sai nesse momento.
- **Ferramentas:** portal da NFS-e (área de releases e Documentação técnica → RTC), calculadora e apuração assistida da reforma tributária, procuração com o certificado digital da contabilidade.

### Para quem é útil

Contadores e donos de escritório contábil que precisam adequar clientes, principalmente do Simples Nacional e com atividade de locação, à nova NFS-e. Também serve para equipes fiscais de empresas que emitem nota de serviço e configuram sistemas emissores.
