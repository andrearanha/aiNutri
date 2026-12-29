# Painel diário de progresso

Use esta referência em acompanhamentos energéticos parciais ou completos, inclusive
consultas a datas anteriores. O [componente HTML](curva-s.html) é um modelo
autocontido, sem dependências externas; suas funções calculam gráfico e barra a
partir do mesmo conjunto de dados. Não é um serviço conectado ao Drive: o Core
precisa ler os dados e gerar uma nova visualização em cada atualização. A interface
da plataforma pode não executar HTML/JavaScript interativo dentro da conversa;
nesse caso apresente no chat um único bloco com a mesma ordem e divisórias.
Use a barra de segmentos do modelo de resposta e, na seção Curva S, resuma a
evolução cronológica com horários e kcal acumuladas, incluindo o previsto quando
disponível. Entregue também o HTML pelos recursos disponíveis. Não alegue que
o gráfico interativo foi exibido se não puder confirmá-lo.

## Composição do cartão

Use um cartão por data sempre que comunicar o progresso diário, inclusive ao
atualizar um treino ou corrigir um registro. No topo, mostre a data, as kcal
ingeridas em destaque e, ao lado, um nutriente prioritário quando pertinente.
Logo abaixo, coloque a barra da meta alimentar, percentual real, saldo ou excesso.
Uma divisória introduz a Curva S. Outra introduz o exercício, com uma linha por
atividade realizada, sua duração ou distância se informada e o gasto à direita.
Sem treino informado, omita a seção inteira, sem inferir sedentarismo. Com treino
e sem gasto conhecido, preserve a atividade e indique “Gasto não informado”.

Use o gasto da data e identifique estimativas com “~”. Preserve a distinção
entre kcal ativas e totais da fonte. Não some a leitura do relógio e a do app
quando descrevem o mesmo treino. Mantenha ingestão e curva real sempre brutas.
Somente aplique uma operação se o plano vigente prescrever a regra e seus dados
estiverem disponíveis. Se ele alterar a meta alimentar, use essa meta na barra
e explique no rodapé a passagem da meta base à aplicável. Se ele definir saldo
líquido ou outra medida, identifique-a separadamente no rodapé, com a conta e
a unidade. Nunca aplique o mesmo ajuste na meta e no saldo. Se faltarem dados
para um ajuste prescrito, indique a pendência; se a própria meta depender dele,
omita a meta pontual e a barra até ser possível determiná-la.

## Preparação dos dados

1. Leia o diário da data e o plano com vigência comprovada para ela, conforme
   Core e o modelo do diário. Una consumos e energia por ID; não some resumos
   sobrepostos. Se houver apenas total agregado confiável de uma refeição, use-o
   uma única vez como evento agregado, sem atribuí-lo a itens individuais.
   Inclua bebidas e suplementos efetivamente consumidos, mesmo sem gravação
   confirmada, identificando a pendência; exclua intenções e simulações. Itens com
   calorias desconhecidas ficam fora do total conhecido e tornam-no provisório.
2. Ordene pela data e hora do consumo, não da mensagem. Mantenha a precisão e a
   origem temporal. Sem hora confiável, inclua as kcal no total e informe que
   não foram posicionadas no gráfico. Não distribua o valor ao acaso. Em novas
   versões, reconstrua os eventos atuais, sem repetir IDs ou usar totais antigos.
3. Extraia a meta pontual e as alocações do plano aplicável. Selecione apenas
   alternativas identificadas como aplicáveis e condições comprovadas; se a
   escolha ou condição estiver pendente, não some opções nem adivinhe. Indique
   a lacuna. Leia também configurações individuais já existentes de rotina,
   intervalos e margem. Não atribua à diferença entre meta e soma o nome de
   margem flexível sem configuração explícita. Se houver margem configurada,
   mostre-a e explique qualquer diferença adicional não resolvida.
4. Use os horários e intervalos previstos; na ausência, use somente perfil
   horário padrão configurado ou inferência suficientemente fundamentada,
   identificada como estimativa. Sem duração disponível, represente a alocação
   no horário conhecido como salto, sem inventar duração. Não atribua horário
   exato a uma faixa sem informá-la. Se não houver distribuição suficiente,
   mostre apenas os dados sustentados e informe a limitação. Um modelo provisório
   só pode ser usado se configurado com dados e horários explícitos; identifique-o
   como estimativa, nunca prescrição. Não invente meta para construir modelo.
5. Use 06:00–24:00 por padrão; amplie o início ou fim se necessário para conter
   eventos. Uma rotina configurada pode definir outro horizonte, que deve cobrir
   todos os eventos disponíveis. Consumo fora do horário exige ampliação, não corte.
   Eventos sem hora não criam pontos. O eixo vertical acomoda consumo e plano.

## Dados do componente

Copie o HTML e substitua o conteúdo de `script#data` por JSON válido. Nunca
insira dados pessoais no repositório ou no modelo distribuído. Escape `<` em
strings como `\u003c`, para impedir que dados encerrem o elemento script. O
renderizador usa texto literal para nomes e observações. `data` é a data local;
minutos são inteiros desde 00:00 (24:00 = 1440). Envie quantidades como números.
Valores ausentes são `null` ou omitidos, nunca zero inventado.

```json
{
  "data": "2026-09-15", "inicio": 360, "fim": 1440,
  "meta": 1700, "conceito": "Bom", "incompleto": false,
  "historicoIndisponivel": false, "explicacaoVista": false,
  "referencia": "plano", "margemFlexivel": 150,
  "consumos": [{"id":"c1", "nome":"Água de coco", "minuto":490, "kcal":40, "estimado":false}],
  "plano": [{"nome":"Café da manhã", "inicio":480, "fim":510, "kcal":432, "estimado":true}],
  "nutriente": {"nome":"Proteínas", "valor":12, "unidade":"g", "estimado":true},
  "exercicios": [{"nome":"Caminhada · 30 min", "kcal":120, "tipoGasto":"ativo", "estimado":true}],
  "observacao": "Exemplo fictício; refeições posteriores omitidas."
}
```

Os campos de apresentação são opcionais. Use `fechamento:true` somente em
fechamento pedido ou confirmado e `ingestaoEstimada:true` quando o total for
aproximado. Em `nutriente.situacao`, descreva a relação com a meta se pertinente.
Em `exercicios`, use `tipoGasto` igual a `ativo` ou `total` somente se a fonte o
especificar. Use `kcal:null` para gasto desconhecido. Em `ajustePlano`, escreva
o efeito da regra prescrita, a conta e o resultado ou a pendência. Exemplo
fictício: “Meta de treino pelo plano: 1.700 + 100 = 1.800 kcal.” Nesse caso,
envie 1800 em `meta`. Para um indicador líquido, mantenha em `meta` a meta
alimentar bruta, se definida. Sem regra de ajuste, omita `ajustePlano`.

O exemplo acima demonstra o contrato, não um plano completo. Na utilização real,
inclua todas as alocações disponíveis no dia. `referencia` é `plano`,
`provisoria` ou `indisponivel`; esta última não desenha linha. Pode existir
referência incompleta: informe isso em `observacao`, sem chamá-la completa ou
inferir eventos. `inicio` e `fim` de uma alocação delimitam o intervalo efetivo
de ingestão planejada; use valores iguais para um instante. Agrupe intervalos
simultâneos ou sobrepostos que sejam comprovadamente aplicáveis, preservando
seus nomes e calorias; o componente rejeita intervalos sobrepostos para não
inventar sua distribuição. `estimado` identifica horário aproximado; o nome ou
observação deve preservar incerteza de energia e origem quando relevante. Se
forem fornecidas opções individuais, `grupo` identifica alternativas exclusivas;
`condicional:true` identifica um evento condicional e `aplicavel` deve ser um
booleano conhecido. O componente descarta `false` e rejeita condição não
resolvida ou mais de uma opção `true` no mesmo grupo; nunca escolha por conta
própria para satisfazer essa validação. Exclua opções ainda não resolvidas do
JSON e informe a lacuna em `observacao`.
`minuto:null` preserva consumo sem hora; `incompleto:true` marca kcal pendentes,
e `historicoIndisponivel:true` impede barra diária não conferida. A nota da
parcial/dia, quando válida, fornece `conceito`; sem nota use barra neutra.

O gráfico real usa degraus e termina no último horário conhecido; a referência
usa segmentos lineares nos intervalos planejados, horizontais fora deles e se
estende ao fim do horizonte. O eixo Y começa em zero. A lista acessível traz
horários, nomes e valores, inclusive em dispositivos sem tooltip. Eventos com
horário desconhecido aparecem no total, mas não na linha; essa diferença é
explicitada. A barra visual limita-se a 100%, mantendo percentual e excedente
em texto. Não ofereça distribuição futura como
obrigação nem replaneje o plano pelo consumo observado.

## Explicação inicial

Leia de `profile.md`, dentro da pasta autorizada, a preferência
`curva_s_explicacao_vista: true` antes de preparar `explicacaoVista`. Sem valor
confirmado, mostre a explicação curta. Quando o usuário disser “Entendi” na
conversa referindo-se a ela, encaminhe à data-writer a atualização pontual do
perfil e confirme a gravação antes de considerá-la persistida. Use a autorização
de perfil já concedida. Se leitura ou escrita falhar, não alegue persistência.
O botão no HTML fecha o painel apenas naquela visualização e orienta o usuário
a confirmar no chat: HTML isolado não tem acesso ao conector do Drive. O botão
“Como ler?” mantém a explicação disponível. Nunca use armazenamento local como
substituto de perfil entre usuários ou dispositivos.

## Verificação

No repositório de desenvolvimento, execute `tests/curva-s.html` em um navegador
com JavaScript habilitado. Eles usam dados fictícios, executam o próprio modelo
e verificam gráfico, barra, atualização e primeira apresentação. A leitura dos
conectores e a persistência entre dispositivos dependem da plataforma e exigem
verificação de integração com uma conta de teste autorizada.
