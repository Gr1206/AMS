CONGELADO — ciclo 6 — excesso: 0 — erro: 0 — omissão: 0

## Dentro

### Pools

- **P1** nome: Utilizador. Caixa-negra: não. Frase: vp8-0.md, «O utilizador submete o pedido de intervenção através da plataforma digital do R&R, indicando a avaria e a Xstation de preferência.» Porque: sem esta pool não se vê quem submete o pedido, deposita o equipamento, aprova ou recusa o orçamento, opta pelo destino e levanta, nem a pool dos desfechos.

- **P2** nome: Repair & Retrieve. Caixa-negra: não. Frase: vp8-0.md, «Nome do Serviço: Repair & Retrieve». Porque: sem esta pool não se vê quem pede a reserva à Xmiddle e emite a autorização de depósito.

- **P3** nome: Técnico. Caixa-negra: não. Frase: vp8-0.md, «Técnico / Oficina Parceira». Porque: sem esta pool não se vê quem aceita o pedido, regista a inviabilidade, elabora o orçamento ou executa a reparação.

- **P4** nome: Operador Logístico. Caixa-negra: não. Frase: vp8-0.md, «Operador Logístico (Estafeta Parceiro / Transportador Urbano)». Porque: sem esta pool não se vê quem faz a ida e a volta do PACK entre a Xstation e a oficina.

- **P5** nome: Xmiddle. Caixa-negra: sim. Frase: UoD, «Xmiddle - Plataforma lógica que mantém registos, intermedeia comunicações e aplica regras» e «um SERVEX não comunica diretamente com uma Xstation». Porque: sem esta pool não se vê a quem o serviço pede a reserva da Xstation nem o participante por onde o serviço observa a Xstation.

### Eventos de fim

- **E1** nome: Concluído. Tipo: evento de fim. Pool: P1. Frase: vp8-0.md, «Disponível para Levantamento → Concluído» e US15, «retirar o meu equipamento reparado, concluindo o serviço». Porque: sem este fim não se mostra o desfecho do fluxo principal, distinto dos dois desfechos alternativos.

- **E2** nome: Devolvido sem Reparação. Tipo: evento de fim. Pool: P1. Frase: vp8-0.md, «Devolvido sem Reparação (inviabilidade técnica ou orçamento recusado)». Porque: sem este fim não se mostra esse desfecho alternativo.

- **E3** nome: Encaminhado para Reciclagem. Tipo: evento de fim. Pool: P1. Frase: vp8-0.md, «Encaminhado para Reciclagem (descarte ecológico autorizado)». Porque: sem este fim não se mostra esse desfecho alternativo.

### Tarefas

- **T1** nome: Submeter pedido de reparação. Tipo: tarefa. Pool: P1. Frase: vp8-0.md, US01, «submeter um pedido de reparação na aplicação indicando o tipo de aparelho, a descrição da avaria e a Xstation de preferência». Porque: sem esta tarefa não se vê o ato do utilizador que inicia o pedido.

- **T2** nome: Colocar o equipamento na Xstation. Tipo: tarefa. Pool: P1. Frase: vp8-0.md, US05, «colocar o equipamento acondicionado num PACK na plataforma da Xstation». Porque: sem esta tarefa não se vê o depósito do utilizador na ida.

- **T5** nome: Aceitar o serviço. Tipo: tarefa. Pool: P3. Frase: vp8-0.md, US02, «aceitar o serviço». Porque: sem esta tarefa não se vê o ato de aceitar, que a frase põe antes do pedido de reserva.

- **T8** nome: Registar impossibilidade técnica. Tipo: tarefa. Pool: P3. Frase: vp8-0.md, US11, «se o equipamento não tiver reparação viável, quero registar a impossibilidade técnica na plataforma, para que o cliente decida o destino do bem». Porque: sem esta tarefa não se vê a inviabilidade técnica, causa do desfecho sem reparação distinta da recusa do orçamento.

- **T9** nome: Elaborar orçamento. Tipo: tarefa. Pool: P3. Frase: vp8-0.md, «elaboração de orçamento» e US09, «orçamento detalhado (peças e mão-de-obra), para que o cliente tome uma decisão informada antes do início do conserto». Porque: sem esta tarefa não se mostra o orçamento.

- **T10** nome: Executar reparação. Tipo: tarefa. Pool: P3. Frase: vp8-0.md, «execução da reparação». Porque: sem esta tarefa não se vê quem repara no caminho que termina em Concluído.

- **T11** nome: Solicitar reserva. Tipo: tarefa. Pool: P2. Frase: UoD, «Para a utilizar, o SERVEX solicita a sua reserva à Xmiddle». Porque: sem esta tarefa não se mostra o momento em que o serviço pede a reserva da Xstation.

- **T12** nome: Emitir autorização de depósito. Tipo: tarefa. Pool: P2. Frase: vp8-0.md, «emite uma autorização para o utilizador depositar o aparelho». Porque: sem esta tarefa não se vê quem autoriza o utilizador a depositar na ida.

- **T14** nome: Recolher PACKs. Tipo: tarefa. Pool: P4. Frase: vp8-0.md, «recolha de PACKs nas Xstations». Porque: sem esta tarefa não se vê a recolha na ida, da Xstation para a oficina.

- **T15** nome: Entregar PACKs ao técnico. Tipo: tarefa. Pool: P4. Frase: vp8-0.md, «entrega aos técnicos». Porque: sem esta tarefa não se vê a entrega que conclui a ida até à oficina.

- **T16** nome: Depositar PACKs na Xstation de devolução. Tipo: tarefa. Pool: P4. Frase: vp8-0.md, US08, «depositar os PACKs com equipamentos reparados na Xstation de devolução definida pelo cliente». Porque: sem esta tarefa não se vê a volta do equipamento à Xstation.

- **T17** nome: Retirar o equipamento reparado. Tipo: tarefa. Pool: P1. Frase: vp8-0.md, US15, «introduzir o código na Xstation para abrir o compartimento correspondente e retirar o meu equipamento reparado, concluindo o serviço». Porque: sem esta tarefa não se vê o levantamento com que o utilizador conclui o fluxo principal.

- **T18** nome: Aprovar ou recusar o orçamento. Tipo: tarefa. Pool: P1. Frase: vp8-0.md, US10, «aprovar ou recusar o orçamento submetido pelo técnico». Porque: sem esta tarefa não se vê o ato do utilizador que a lista de estados põe entre o orçamento e a reparação.

- **T19** nome: Optar entre devolução e reciclagem. Tipo: tarefa. Pool: P1. Frase: vp8-0.md, US12, «optar entre a devolução do equipamento ou a doação/reencaminhamento para reciclagem». Porque: sem esta tarefa a escolha não tem ato que a frase nomeie antes de E2 e de E3.

### Gateways

- **G1** nome: Reparação viável. Tipo: gateway exclusivo. Pool: P3. Frase: vp8-0.md, US11, «se o equipamento não tiver reparação viável». Porque: sem este gateway o «se» não separa o registo da impossibilidade do ramo que segue para o orçamento. Não há tarefa para o estado Em Diagnóstico.

- **G2** nome: Aprovar ou recusar. Tipo: gateway exclusivo. Pool: P1. Frase: vp8-0.md, US10, «aprovar ou recusar o orçamento submetido pelo técnico». Porque: sem este gateway as duas saídas da US10 sairiam juntas de T18.

- **G3** nome: Devolução ou reciclagem. Tipo: gateway exclusivo. Pool: P1. Frase: vp8-0.md, US12, «a devolução do equipamento ou a doação/reencaminhamento para reciclagem». Porque: sem este gateway a escolha não liga E2 e E3 em exclusivo.

### Fluxos de sequência

- **S5** de: T17 para: E1. Pool: P1. Condição: nenhuma. Frase: vp8-0.md, US15, «retirar o meu equipamento reparado, concluindo o serviço». Porque: sem esta sequência o levantamento não fica antes do desfecho Concluído.

- **S6** de: T11 para: T12. Pool: P2. Condição: nenhuma. Frase: vp8-0.md, «o R&R solicita à Xmiddle a reserva de um compartimento seguro e emite uma autorização para o utilizador depositar o aparelho». Porque: o «e» liga os dois atos seguidos do serviço, depois da aceitação. Sem esta sequência a autorização não fica depois do pedido de reserva.

- **S7** de: T14 para: T15. Pool: P4. Condição: nenhuma. Frase: vp8-0.md, «entre a Xstation e a oficina» e «recolha de PACKs nas Xstations, entrega aos técnicos». Porque: a ida ordena a recolha na Xstation antes da entrega na oficina. A «respetiva devolução» da mesma enumeração não é o passo seguinte: a lista de estados põe a volta depois de Em Reparação.

- **S8** de: G1 para: T8. Pool: P3. Condição: «não tiver reparação viável». Frase: vp8-0.md, US11, «se o equipamento não tiver reparação viável, quero registar a impossibilidade técnica». Porque: o «se» ordena este ramo até ao registo que já existe.

- **S9** de: G1 para: T9. Pool: P3. Condição: ramo implícito. Frase: vp8-0.md, US11, «se o equipamento não tiver reparação viável» e «Em Diagnóstico → Aguardando Aprovação de Orçamento». Porque: o outro ramo do «se» não está escrito e segue a lista de estados até à tarefa de orçamento que já existe. O estado Em Diagnóstico não cria tarefa.

- **S10** de: T18 para: G2. Pool: P1. Condição: nenhuma. Frase: vp8-0.md, US10, «aprovar ou recusar o orçamento submetido pelo técnico». Porque: sem esta sequência o «ou» da US10 não tem de onde sair.

- **S11** de: G2 para: T19. Pool: P1. Condição: «recusar o orçamento». Frase: vp8-0.md, US12, «perante uma impossibilidade técnica ou recusa de orçamento, quero optar». Porque: a recusa fica antes da mesma escolha que a impossibilidade.

- **S12** de: T19 para: G3. Pool: P1. Condição: nenhuma. Frase: vp8-0.md, US12, «optar entre a devolução do equipamento ou a doação/reencaminhamento para reciclagem». Porque: sem esta sequência a escolha não chega às duas saídas.

- **S13** de: G3 para: E2. Pool: P1. Condição: «devolução do equipamento». Frase: vp8-0.md, US12, «devolução do equipamento» e «Devolvido sem Reparação (inviabilidade técnica ou orçamento recusado)». Porque: a escolha liga a devolução a este fim.

- **S14** de: G3 para: E3. Pool: P1. Condição: «reencaminhamento para reciclagem». Frase: vp8-0.md, US12, «doação/reencaminhamento para reciclagem» e «Encaminhado para Reciclagem (descarte ecológico autorizado)». Porque: a escolha liga a reciclagem a este fim.

### Fluxos de mensagem

- **M1** de: T5 para: T11. Nome: aceita o pedido. Frase: vp8-0.md, «Logo que um técnico credenciado analisa e aceita o pedido, o R&R solicita à Xmiddle a reserva de um compartimento seguro». Porque: sem esta mensagem a aceitação não atravessa até ao pedido de reserva, e o fluxo de sequência não pode cruzar as pools.

- **M2** de: T11 para: P5. Nome: reserva. Frase: UoD, «o SERVEX solicita a sua reserva à Xmiddle». Porque: sem esta mensagem não se mostra o pedido de reserva da Xstation à Xmiddle.

- **M3** de: T12 para: T2. Nome: código de autorização de depósito. Frase: vp8-0.md, «emite uma autorização para o utilizador depositar o aparelho» e US04, «receber um código de autorização de depósito, para saber que posso levar o equipamento à Xstation». Porque: sem esta mensagem a autorização não atravessa até ao depósito do utilizador.

- **M4** de: T1 para: T5. Nome: pedido de reparação. Frase: vp8-0.md, «Submetido → Aceite por Técnico» e US01, «submeter um pedido de reparação na aplicação» e «para que os técnicos qualificados possam avaliar o pedido». Porque: a lista de estados ordena a submissão, que já é T1, antes da aceitação, que já é T5. Não há frase que nomeie uma tarefa do Repair & Retrieve a receber o pedido, nem uma tarefa de análise à parte de T5.

- **M5** de: T2 para: T14. Nome: depositado na Xstation. Frase: vp8-0.md, «Depositado na Xstation → Em Trânsito para Oficina» e US05, «à espera do estafeta». Porque: a lista de estados ordena o depósito, que já é T2, antes da recolha, que já é T14.

- **M6** de: T15 para: G1. Nome: entrega. Frase: vp8-0.md, «entrega aos técnicos» e «Em Trânsito para Oficina → Em Diagnóstico». Porque: a lista de estados ordena a entrega, que já é T15, antes do «se» da viabilidade. A frase nomeia os técnicos e não uma tarefa de receção; o estado Em Diagnóstico não cria tarefa.

- **M7** de: T9 para: T18. Nome: orçamento. Frase: vp8-0.md, US09, «para que o cliente tome uma decisão informada» e US10, «orçamento submetido pelo técnico». Porque: sem esta mensagem o orçamento não atravessa até à aprovação ou à recusa, e o fluxo de sequência não pode cruzar as pools.

- **M8** de: G2 para: T10. Nome: aprovação. Condição: «aprovar o orçamento». Frase: vp8-0.md, US10, «aprovar» e «Aguardando Aprovação de Orçamento → Em Reparação» e US09, «antes do início do conserto». Porque: a lista de estados ordena a aprovação antes da reparação, que já é T10. A reparação está noutra pool.

- **M9** de: T8 para: T19. Nome: impossibilidade técnica. Frase: vp8-0.md, US11, «para que o cliente decida o destino do bem» e US12, «perante uma impossibilidade técnica ou recusa de orçamento, quero optar». Porque: o «se» põe o registo antes da escolha do cliente, e o fluxo de sequência não pode cruzar as pools.

- **M10** de: T10 para: T16. Nome: equipamento reparado. Frase: vp8-0.md, «Em Reparação → Pronto para Devolução → Em Trânsito para Xstation» e «reparação efetuada», «o equipamento é devolvido a uma Xstation conveniente para o utilizador». Porque: a lista de estados ordena a reparação, que já é T10, antes da volta, que já é T16. Os estados intermédios não criam tarefa.

- **M11** de: T16 para: T17. Nome: código de levantamento. Frase: vp8-0.md, «Disponível para Levantamento → Concluído», «notificado com um código seguro para levantamento» e US14, «código de levantamento». Porque: a lista de estados ordena a volta, que já é T16, antes do levantamento, que já é T17. A frase chama código ao que liga os dois.

## Fora

- **F1** nome: pool Xstation. Frase: UoD, «um SERVEX não comunica diretamente com uma Xstation». Razão: detalhe interno da Xstation.

- **F2** nome: Xstation-counter, Xstation-robot, Xstation-safe e Xstation-pick. Frase: vp8-0.md, «O depósito é processado no Xstation-counter, que reconhece o PACK como Encomenda de Serviço válida do R&R e comanda o Xstation-robot a armazená-lo na Xstation-safe. O levantamento ocorre na plataforma Xstation-pick.» Razão: detalhe interno da Xstation.

- **F3** nome: Xoperation-team e Xoperation-plan. Frase: vp8-0.md, «as Xoperation-team são reservadas ao SAV» e «não utilizando nem interferindo com os Xoperation-plans». Razão: irrelevante para a pergunta.

- **F4** nome: Gestor da Plataforma R&R e monitorização do prazo de levantamento. Frase: vp8-0.md, US16, «monitorizar o tempo de permanência das Encomendas de Serviço na Xstation, para intervir caso o prazo de levantamento seja excedido pelo cliente». Razão: irrelevante para a pergunta.

- **F5** nome: planear rota de recolha. Frase: vp8-0.md, US06, «consultar na aplicação as Xstations onde existem PACKs atribuídos para recolha e as respetivas oficinas de destino, para planear uma rota eficiente». Razão: irrelevante para a pergunta.

- **F6** nome: credenciais de acesso à Xstation. Frase: vp8-0.md, US07, «autenticar-me na Xstation com as credenciais de acesso autorizadas pela Xmiddle a pedido do R&R» e «credenciais temporárias validadas pela Xmiddle». Razão: irrelevante para a pergunta.

- **F7** nome: acompanhar o estado do pedido. Frase: vp8-0.md, US13, «acompanhar o estado atualizado do pedido através da aplicação». Razão: irrelevante para a pergunta.

- **F8** nome: cadeia de estados como tarefas. Frase: vp8-0.md, «Submetido → Aceite por Técnico → Aguardando Depósito → Depositado na Xstation → Em Trânsito para Oficina → Em Diagnóstico → Aguardando Aprovação de Orçamento → Em Reparação → Pronto para Devolução → Em Trânsito para Xstation → Disponível para Levantamento → Concluído». Razão: irrelevante para a pergunta.

- **F9** nome: eventos de custódia fecho e validação. Frase: vp8-0.md, «A Xmiddle notifica o R&R sobre eventos de custódia (depósito, fecho, validação e levantamento)». Razão: irrelevante para a pergunta.

- **F10** nome: temporizador de 24 h ou de 72 h. Frase: vp8-0.md, «24h para depósito após aceitação; 72h para levantamento». Razão: notação fora dos tipos admitidos.

- **F11** nome: problema, beneficiários, proposta de valor e persona. Frase: vp8-0.md, «Problema, Beneficiários e Proposta de Valor» e «Persona Principal — Sr. João Almeida». Razão: irrelevante para a pergunta.

- **F12** nome: entidades próprias do domínio. Frase: vp8-0.md, «O R&R gere as entidades próprias (PedidoDeReparacao, Aparelho, OficinaParceira, Tecnico, Diagnostico, Orcamento, OrdemDeTransporte)». Razão: outro viewpoint.

- **F13** nome: componentes internos da Xmiddle. Frase: UoD, «Uma Xmiddle consiste nos componentes Xmiddle-core, Xmiddle-lex e Xmiddle-smart». Razão: detalhe interno da Xmiddle.

- **F14** nome: obter PACK vazia na Xstation-pack. Frase: UoD, «Cada Xstation tem um módulo Xstation-pack» e vp8-0.md, «utilização exclusiva de embalagens reutilizáveis normalizadas PACK». Razão: irrelevante para a pergunta.

- **F15** nome: intenção genérica do utilizador como gatilho da reserva. Frase: UoD, «comuniquem ao serviço a intenção de utilizar uma Xstation, levando-o a solicitar a respetiva reserva e, posteriormente, a libertá-la». Razão: irrelevante para a pergunta.

- **F16** nome: comando de encaminhamento para um compartimento. Frase: UoD, «a Xmiddle deve responder com um comando para encaminhar para um compartimento Xstation-safe concreto». Razão: detalhe interno da Xmiddle.

- **F17** nome: evento intermédio, subprocesso e tipo de tarefa de envio ou de receção. Frase: não há excerto de negócio; a notação não está na lista de tipos admitidos. Razão: notação fora dos tipos admitidos.

- **F18** nome: ausência de extensão ao XSYS como passo da colaboração. Frase: vp8-0.md, «O R&R não propõe qualquer extensão ao XSYS». Razão: irrelevante para a pergunta.

- **F19** nome: recusar o pedido e reatribuir a outro técnico. Frase: vp8-0.md, US03, «recusar justificadamente um pedido atribuído, para que o R&R o reatribua automaticamente a outro técnico». Razão: irrelevante para a pergunta.

- **F20** nome: libertação da Xstation. Frase: UoD, «Uma vez confirmada, a reserva mantém-se exclusiva até que o serviço liberte a estação ou seja terminada nos termos aplicáveis, designadamente por efeito de regras LEX» e «são da exclusiva responsabilidade desse serviço». Razão: A libertação da Xstation pelo R&R, ou o termo da reserva por regras LEX, fica fora dos fluxos deste pedido; os três fins são fins do pedido.

- **F21** nome: segunda Xstation de devolução. Frase: vp8-0.md, «O utilizador descreve a avaria e indica a Xstation» e «no regresso, a uma Xstation». Razão: O depósito e a devolução deste pedido usam a Xstation indicada pelo utilizador.

- **F22** nome: pedido sem técnico. Frase: vp8-0.md, «Só depois de um técnico aceitar o pedido é que o R&R reserva, através da Xmiddle, a Xstation em exclusivo e autoriza o depósito do aparelho num PACK.» Razão: O pedido desta colaboração é um pedido aceite por um técnico.

- **F23** nome: reserva não confirmada. Frase: UoD, «a confirmação pode depender, nomeadamente, das regras LEX aplicáveis. Uma vez confirmada, a reserva mantém-se exclusiva». Razão: Neste pedido, a reserva pedida à Xmiddle confirma-se e segue-se a autorização de depósito.

## Nota

Âmbito: um pedido de reparação do Repair & Retrieve, da submissão até um desfecho, com a ida, a volta, o orçamento e o pedido de reserva da Xstation à Xmiddle em caixa-negra. Pressupostos: a Xstation não é participante; o transporte é só do operador logístico; a Xmiddle não tem processo interno; a submissão é a tarefa T1, sem evento de início à parte; o aparelho só entra na Xstation depois de um técnico aceitar; a libertação da Xstation pelo R&R, ou o termo da reserva por regras LEX, fica fora dos fluxos deste pedido, e os três fins são fins do pedido; o depósito e a devolução deste pedido usam a Xstation indicada pelo utilizador; o pedido desta colaboração é um pedido aceite por um técnico; neste pedido, a reserva pedida à Xmiddle confirma-se e segue-se a autorização de depósito. Omissões não evidentes: F1, F2, F3, F4, F5, F6, F7, F8, F9, F10, F14, F15, F16, F19, F20, F21, F22, F23. Relação com as outras vistas: a coerência com o VP8-0 e com os restantes viewpoints fica para uma passagem posterior.

## Decisões

### D1 — libertação da Xstation

Problema: em que momento, neste pedido, a reserva exclusiva da Xstation termina.

Alternativas: uma tarefa «Libertar a Xstation» na pool Repair & Retrieve, com fluxo de mensagem para a Xmiddle, depois do levantamento e depois da escolha entre devolução e reciclagem; ou o ato fora do diagrama.

Vencedora: fica de fora. A pergunta da vista é a colaboração até um fim. O Texto não escreve o momento, e o universo de discurso entrega as circunstâncias da libertação ao serviço. Desenhar o ato fixaria um momento que nenhuma das duas fontes dá.

Consequências: aceita-se que o termo da reserva exclusiva não se vê. Os três fins não são essa libertação, e o termo por regras LEX também não está desenhado. Nenhuma frase do Texto fica falsa. Não entra duração.

### D2 — Xstation de depósito e Xstation de devolução

Problema: se o depósito e a devolução deste pedido usam a mesma Xstation.

Alternativas: a reserva já desenhada é a da Xstation indicada, e a ida e a volta correm nessa reserva; ou a identidade da estação fica fora do desenho.

Vencedora: fica de fora. As duas leituras afirmam a mesma estação. A vista já tem uma reserva e não tem um segundo pedido. Desenhar a identidade não acrescenta um fluxo; uma segunda estação é que o exigiria, e o Texto não o escreve.

Consequências: aceita-se que, se o regresso fosse outra máquina, faltariam a segunda reserva à Xmiddle e a escolha dessa estação. T16 mantém o nome; «Xstation de devolução» é a estação que o utilizador indicou. «A uma Xstation», no Texto, não fica falsa: lê-se como essa estação.

### D3 — nenhum técnico aceita

Problema: qual é o fim do pedido quando nenhum técnico o aceita.

Alternativas: um gateway exclusivo na pool Técnico e um evento de fim «Pedido sem técnico» na pool Utilizador; ou a vista limitada ao pedido que um técnico aceita.

Vencedora: fica de fora. O Texto só encadeia a reserva e o depósito à aceitação. Um fim para a falta de aceitação — espera, cancelamento ou reatribuição — seria um desfecho que o Texto não escreve. A reatribuição continua em F19.

Consequências: aceita-se que, entre a submissão e a aceitação, não há outra saída. Um pedido que nenhum técnico aceita não tem fim neste diagrama. Nenhuma frase do Texto fica falsa.

### D4 — reserva não confirmada

Problema: qual é o fim do pedido quando a reserva pedida à Xmiddle não se confirma.

Alternativas: uma tarefa e um gateway exclusivo entre «Solicitar reserva» e «Emitir autorização de depósito», com um evento de fim «Pedido sem reserva»; ou este pedido como um pedido cuja reserva se confirma.

Vencedora: fica de fora. O Texto liga a reserva exclusiva e a autorização de depósito, e não descreve o contrário. A dependência das regras LEX fica na Xmiddle em caixa-negra. O fim negativo seria um desfecho que nem o Texto nem o universo de discurso escrevem.

Consequências: aceita-se que uma reserva recusada ou pendente não tem fim na vista. De «Solicitar reserva» a «Emitir autorização de depósito» lê-se a confirmação já obtida, sem mensagem de regresso da Xmiddle. Nenhuma frase do Texto fica falsa.

## Diário

Ciclo 0. Primeira versão. Contagens por preencher.

Ciclo 1. Omissões: excesso 0, erro 3, omissão 0. Excessos: excesso 11, erro 6, omissão 0.
T8, recusado, vp8-0.md, «Devolvido sem Reparação (inviabilidade técnica ou orçamento recusado)»; «se o equipamento não tiver reparação viável, quero registar a impossibilidade técnica na plataforma, para que o cliente decida o destino do bem».

Ciclo 2. Omissões: excesso 0, erro 2, omissão 0. Excessos: excesso 1, erro 4, omissão 0.

Ciclo 3. Omissões: excesso 0, erro 0, omissão 0. Excessos: excesso 8, erro 1, omissão 0.
X1, recusado, vp8-0.md, «A reserva de compartimento na Xstation-safe é condicionada à aceitação prévia por um técnico».
X2, recusado, vp8-0.md, «Logo que um técnico credenciado analisa e aceita o pedido, o R&R solicita à Xmiddle a reserva de um compartimento seguro».
X3, recusado, vp8-0.md, «Devolvido sem Reparação (inviabilidade técnica ou orçamento recusado)»; «se o equipamento não tiver reparação viável, quero registar a impossibilidade técnica na plataforma, para que o cliente decida o destino do bem».
X4, recusado, vp8-0.md, «Concluído o processo (reparação efetuada ou inviabilidade técnica diagnosticada), o equipamento é devolvido a uma Xstation conveniente para o utilizador».
X5, recusado, vp8-0.md, «emite uma autorização para o utilizador depositar o aparelho».
X6, recusado, vp8-0.md, «receber um código de autorização de depósito, para saber que posso levar o equipamento à Xstation».
X7, recusado, vp8-0.md, «Devolvido sem Reparação (inviabilidade técnica ou orçamento recusado)».
X8, recusado, vp8-0.md, «Encaminhado para Reciclagem (descarte ecológico autorizado)».

Ciclo 4. Omissões: excesso 0, erro 0, omissão 0. Excessos: excesso 4, erro 0, omissão 0. Teto. Conflitos, sem desempate.
EX1, conflito com X7, E2 sair, excesso. Ciclo 3: vp8-0.md, «Devolvido sem Reparação (inviabilidade técnica ou orçamento recusado)». Ciclo 4: enunciado, «incluir numa vista apenas o que for necessário para responder às perguntas do respetivo viewpoint»; vp8-0.md, «Devolvido sem Reparação (inviabilidade técnica ou orçamento recusado)».
EX2, conflito com X8, E3 sair, excesso. Ciclo 3: vp8-0.md, «Encaminhado para Reciclagem (descarte ecológico autorizado)». Ciclo 4: enunciado, «incluir numa vista apenas o que for necessário para responder às perguntas do respetivo viewpoint»; vp8-0.md, «Encaminhado para Reciclagem (descarte ecológico autorizado)».
EX3, conflito com X3, T8 sair, excesso. Ciclo 3: vp8-0.md, «Devolvido sem Reparação (inviabilidade técnica ou orçamento recusado)»; «se o equipamento não tiver reparação viável, quero registar a impossibilidade técnica na plataforma, para que o cliente decida o destino do bem». Ciclo 4: enunciado, «A existência de um elemento no UoD ou na linguagem de modelação não justifica, por si só, a sua inclusão»; vp8-0.md, «se o equipamento não tiver reparação viável, quero registar a impossibilidade técnica na plataforma».
EX4, conflito com X4, T10 sair, excesso. Ciclo 3: vp8-0.md, «Concluído o processo (reparação efetuada ou inviabilidade técnica diagnosticada), o equipamento é devolvido a uma Xstation conveniente para o utilizador». Ciclo 4: enunciado, «cada VP8-x deve responder a uma pergunta distinta»; vp8-0.md, «execução da reparação».
Por fechar: EX1, EX2, EX3, EX4.

Ciclo 5. Os quatro conflitos ficam em Dentro; as dúvidas que permanecem são as quatro de cima.

Ciclo 6. As quatro dúvidas foram decididas.
