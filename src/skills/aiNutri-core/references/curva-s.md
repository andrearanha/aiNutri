# Painel diário de progresso

O [template HTML](curva-s.html) define o visual padrão de toda parcial,
fechamento ou consulta de progresso diário. A cada atualização, abra o template,
preencha o JSON com os dados do dia e apresente o cartão renderizado quando
a conversa oferecer esse recurso. Se não houver HTML interativo no chat, mas
for possível renderizar o template como imagem, exiba a prévia na resposta.
Se houver apenas geração de arquivos, entregue o cartão HTML preenchido para
abrir e apresente a versão compacta no chat.
Em uma interface somente de texto, mantenha um bloco por dia, com ingestão,
divisória, Curva S e divisória antes de exercício informado. A falta de dados
afeta apenas os indicadores correspondentes. Nunca substitua o cartão inteiro
por uma barra isolada nem peça dados só para habilitar o visual.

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
   origem temporal. Sem hora confiável, inclua as kcal no total. No eixo de
   horas, deixe esse consumo fora da linha; no eixo por refeição, use a refeição
   identificada. Não distribua o valor ao acaso. Em novas
   versões, reconstrua os eventos atuais, sem repetir IDs ou usar totais antigos.
3. Monte o **planejado** com as refeições previstas para o dia inteiro. Respeite
   as kcal ou os percentuais que o plano já atribui a cada refeição. Com meta
   diária pontual, prefira estimar a participação das demais refeições pelo porte
   relativo descrito na dieta. Converta cada participação em kcal para o template
   (`meta × percentual / 100`) e marque `kcalEstimada:true` quando a fração for
   estimada. Isso dispensa calcular cada alimento e permite estimar a refeição
   mesmo quando ela oferece várias opções de composição semelhante.
   Ao distribuir a meta inteira, confira se as parcelas somam 100%. Havendo
   valores prescritos ou margem flexível explícita, reserve-os antes de estimar
   as demais parcelas. Se parte do plano estiver indisponível, identifique a
   cobertura parcial e preserve a lacuna. Sem meta pontual, ou quando as porções
   derem uma referência melhor, estime pelas porções disponíveis conforme a
   [meal-analyzer](../../meal-analyzer/SKILL.md). Conte cada refeição uma vez,
   respeite as condições do plano e mantenha o previsto independente do consumo.
4. Com horários ou janelas do plano, desenhe o previsto acumulado no eixo de
   horas. Use também a rotina habitual documentada, identificando o horário como
   estimado. Quando ao menos uma refeição estimável ficar sem horário, envie
   todas em ordem de refeição e deixe os horários desconhecidos ausentes. O
   template passa a usar esse eixo para o previsto. Associe consumos às refeições
   identificadas no diário para comparar os acumulados no mesmo eixo. No chat
   textual, mostre o percurso da mesma forma, por exemplo “Café ~350 → almoço
   ~900 → jantar ~1.400 kcal acumuladas”. Os horários reais conhecidos continuam
   disponíveis no detalhamento. Dispense perguntas sobre o relógio para isso.
5. A meta diária pontual, quando prescrita, alimenta a barra. A soma das refeições
   estimadas define o último ponto do previsto e pode diferir da meta. Não a
   transforme em meta. Escolha as frações pelas refeições daquele plano, sem tabela
   fixa de percentuais.
   Identifique eventual margem flexível somente se configurada. Com apenas a meta
   ou sem base para estimar nenhuma refeição, preserve o cartão e os dados reais.
   No eixo de horas use o horizonte diário configurado ou 06h–24h por padrão,
   ampliando-o para incluir os eventos conhecidos.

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
  "consumos": [{"id":"c1", "nome":"Água de coco", "refeicao":"Café da manhã", "minuto":490, "kcal":40}],
  "plano": [{"nome":"Café da manhã", "kcal":350, "kcalEstimada":true}, {"nome":"Almoço", "kcal":550, "kcalEstimada":true}],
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
inferir eventos. Para uma dieta vigente, use `plano` mesmo se as kcal das
refeições foram estimadas. Use `kcalEstimada:true` para a energia aproximada
e `estimado:true` para o horário aproximado. `inicio` e `fim` são opcionais:
informe ambos para uma janela, use valores iguais para um instante e omita
ambos se desconhecidos. Envie `plano` na sequência alimentar. Use nomes
distintos para refeições diferentes (por exemplo, “Lanche da manhã” e
“Lanche da tarde”). Em `consumos[].refeicao`, use o nome correspondente
somente se a associação for conhecida. No eixo temporal, agrupe intervalos
sobrepostos comprovadamente aplicáveis e preserve nomes e calorias. Se
forem fornecidas opções individuais, `grupo` identifica alternativas exclusivas;
`condicional:true` identifica um evento condicional e `aplicavel` deve ser um
booleano conhecido. O componente descarta `false` e rejeita condição não
resolvida ou mais de uma opção `true` no mesmo grupo; nunca escolha por conta
própria para satisfazer essa validação. Exclua opções ainda não resolvidas do
JSON e informe a lacuna em `observacao`.
`minuto:null` preserva consumo sem hora; `incompleto:true` marca kcal pendentes,
e `historicoIndisponivel:true` impede barra diária não conferida. A nota da
parcial/dia, quando válida, fornece `conceito`; sem nota use barra neutra.

No eixo horário, a curva real termina no último consumo com hora conhecida.
A referência usa os intervalos das refeições e se estende até o fim do dia.
No eixo por refeição, cada ponto representa o acumulado até aquela refeição.
A curva real nesse eixo exige associação inequívoca dos consumos às refeições.
Caso contrário, preserve o total ingerido e o detalhamento dos registros.
Mostre as energias aproximadas e seus acumulados com “~”. A barra visual
limita-se a 100%, mantendo o percentual real e o excedente em texto.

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
