CONGELADO, confirmação, excesso 0, erro 0, omissão 0

# Dentro

Conceitos, relações e cardinalidades que a Xmiddle tem de distinguir. Multiplicidade `?` no extremo que nenhuma frase fixa. Navegabilidade por especificar. Sem tipos de dados: o universo de discurso não os dá.

## Conceitos

### C1 Xstation
- Atributos: localização; quantidade de compartimentos disponíveis; número de PACK vazias a disponibilizar; número de PACK vazias guardadas internamente
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «mantém o registo de cada Xstation, da sua localização, capacidades e estados»; «A quantidade de compartimentos disponíveis é definida pelo OWNER da Xstation»; «capacidades máximas próprias, definidas pelo OWNER, em número de PACK vazias a disponibilizar aos USER e em número de PACK vazias guardadas internamente»
- Responsabilidade: Sem a Xstation e estas capacidades, a Xmiddle não mantém o registo da máquina nem os limites definidos pelo OWNER que condicionam a guarda de Encomendas e o fornecimento ou a recolha de PACK vazias. Os estados ficam em D3.

### C2 OWNER
- Atributos: nenhum
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «é registada numa única Xmiddle pelo seu OWNER»; «OWNER Entidade que detém e gere uma ou mais Xstation»; «gere o ciclo de vida de cada Xstation, em interação com o respetivo OWNER»
- Responsabilidade: Sem o OWNER, a Xmiddle não sabe quem regista a Xstation nem com quem gere o ciclo de vida.

### C3 SERVEX
- Atributos: nenhum
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «mantém o registo de cada SERVEX autorizado e dos respetivos eventos»
- Responsabilidade: Sem cada SERVEX autorizado, a Xmiddle não intermedia comunicações, não confirma reservas exclusivas nem informa o serviço das Xstation que lhe pode divulgar.

### C4 LEX
- Atributos: nenhum
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «O Xmiddle-lex regista e aplica as regras definidas pelas entidades LEX»; «regras definidas por uma entidade LEX»
- Responsabilidade: Sem a LEX, a Xmiddle não distingue a origem das regras que aplica.

### C5 Xlex
- Atributos: período de validade
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Cada objeto Xlex identifica o respetivo período de validade»; «Xlex Objeto mantido pelo Xmiddle-core que representa regras definidas por uma entidade LEX, o respetivo período de validade e as Xstation ou SERVEX a que se aplicam»
- Responsabilidade: Sem o Xlex e o período de validade, a Xmiddle não distingue que regras estão válidas. A forma da aplicabilidade a Xstation e SERVEX fica em D1.

### C6 Xoperation
- Atributos: nenhum
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «mantém o registo de cada Xoperation, Xoperation-base, Xoperation-team, bem como do ciclo de vida de cada Xoperation-plan»
- Responsabilidade: Sem cada Xoperation, falha o registo que a Xmiddle tem de manter desta estrutura. A ligação às bases e às equipas fica em D11.

### C7 Xoperation-base
- Atributos: nenhum
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «mantém o registo de cada Xoperation, Xoperation-base, Xoperation-team»; «Xoperation-base Armazém que serve de base física a uma ou mais Xoperation-team»
- Responsabilidade: Sem a base, a Xmiddle não distingue o armazém a que a equipa está ligada.

### C8 Xoperation-team
- Atributos: nenhum
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «mantém o registo de cada Xoperation, Xoperation-base, Xoperation-team»; «Cada equipa está associada a uma ou mais Xstation, possui uma base física num armazém Xoperation-base»
- Responsabilidade: Sem a equipa, a Xmiddle não distingue quem recebe o Xoperation-plan nem que equipas estão associadas a que Xstation.

### C9 Xoperation-plan
- Atributos: nenhum
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «bem como do ciclo de vida de cada Xoperation-plan»; «O plano contém uma ou mais ações de fornecimento de PACK vazias, recolha de PACK vazias ou manutenção preventiva»
- Responsabilidade: Sem o plano, a Xmiddle não regista o ciclo de vida do que cria nem informa os SERVEX dessa criação. A ligação do plano à equipa e à Xstation da missão fica em D4.

### C10 Ação
- Atributos: nenhum
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «O plano contém uma ou mais ações de fornecimento de PACK vazias, recolha de PACK vazias ou manutenção preventiva, podendo combinar livremente ações desses três tipos»
- Responsabilidade: Sem a ação, o plano não tem o conteúdo que a Xmiddle cria e cujo ciclo de vida regista.

### C11 Fornecimento de PACK vazias
- Atributos: nenhum
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «ações de fornecimento de PACK vazias, recolha de PACK vazias ou manutenção preventiva»
- Responsabilidade: Sem este tipo, a Xmiddle não distingue o fornecimento de PACK vazias das outras ações do mesmo plano.

### C12 Recolha de PACK vazias
- Atributos: nenhum
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «ações de fornecimento de PACK vazias, recolha de PACK vazias ou manutenção preventiva»
- Responsabilidade: Sem este tipo, a Xmiddle não distingue a recolha de PACK vazias das outras ações do mesmo plano.

### C13 Manutenção preventiva
- Atributos: nenhum
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «ações de fornecimento de PACK vazias, recolha de PACK vazias ou manutenção preventiva»
- Responsabilidade: Sem este tipo, a Xmiddle não distingue a manutenção preventiva do fornecimento ou da recolha de PACK vazias, nem sabe que ações do plano são de manutenção.

### C14 Evento
- Atributos: nenhum
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «regista todos os eventos, comandos e mensagens trocados através da Xmiddle»; «Um evento representa a ocorrência de um facto relevante numa Xstation, na Xmiddle, num SERVEX ou numa operação da Xoperation»
- Responsabilidade: Sem o evento, a Xmiddle não cumpre o registo do que é trocado nem informa o SERVEX dos eventos da máquina no contexto da reserva. Outros locus do evento ficam em D9.

### C15 Comando
- Atributos: nenhum
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «regista todos os eventos, comandos e mensagens trocados através da Xmiddle»; «Um comando representa uma instrução autorizada que pode produzir uma alteração num elemento do sistema»
- Responsabilidade: Sem o comando, a Xmiddle não regista nem retransmite a instrução que ordena uma alteração, incluindo o encaminhamento de um PACK com conteúdo.

### C16 Mensagem
- Atributos: nenhum
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «regista todos os eventos, comandos e mensagens trocados através da Xmiddle»; «mantendo informação sobre as entidades, eventos, comandos e mensagens relevantes»
- Responsabilidade: Sem a mensagem, o registo da Xmiddle perde um dos três tipos de informação trocada que o texto separa do evento e do comando. Os extremos ficam em D10.

### C17 PACK
- Atributos: identificador único
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Cada PACK tem um identificador único»; «a Xmiddle deve responder com um comando para encaminhar para um compartimento Xstation-safe concreto (significando que há um SERVEX que reconheceu esse PACK como Encomenda de Serviço)»
- Responsabilidade: Sem distinguir cada PACK pelo identificador, a Xmiddle não refere «esse PACK» no comando de encaminhamento. A gestão das PACK vazias é do XSYS; a localização de cada PACK fica em D6.

### C18 Compartimento
- Atributos: nenhum
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «a Xmiddle deve responder com um comando para encaminhar para um compartimento Xstation-safe concreto»
- Responsabilidade: Sem o compartimento concreto, a Xmiddle não distingue para onde encaminha o PACK quando um SERVEX o reconheceu. A quantidade de compartimentos disponíveis em C1 não identifica esse compartimento.

### C19 Plataforma Xstation-pick
- Atributos: nenhum
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «ou para a plataforma Xstation-pick (significando que nenhum SERVEX a reconheceu como Encomenda de Serviço)»; «Cada Xstation tem uma plataforma Xstation-pick»
- Responsabilidade: Sem esta plataforma, a Xmiddle não distingue o destino do comando quando nenhum SERVEX reconheceu o PACK como Encomenda de Serviço.

## Relações

### R1 OWNER–Xstation
- Tipo: associação
- Extremo OWNER: conceito OWNER, papel não especificado, multiplicidade 1
- Extremo Xstation: conceito Xstation, papel não especificado, multiplicidade 1..*
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «OWNER Entidade que detém e gere uma ou mais Xstation»; «é registada numa única Xmiddle pelo seu OWNER»; «em interação com o respetivo OWNER»
- Responsabilidade: Sem esta ligação, a Xmiddle não sabe que OWNER registou e gere o ciclo de vida de que Xstation.

### R2 Xlex–LEX
- Tipo: associação
- Extremo Xlex: conceito Xlex, papel não especificado, multiplicidade ?
- Extremo LEX: conceito LEX, papel não especificado, multiplicidade 1
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «regras definidas por uma entidade LEX»; «objetos Xlex associados às respetivas entidades»
- Responsabilidade: Sem a LEX de cada Xlex, a Xmiddle não distingue que entidade jurisdicional definiu a regra.

### R3 Xoperation-team–Xoperation-base
- Tipo: associação
- Extremo Xoperation-team: conceito Xoperation-team, papel não especificado, multiplicidade 1..*
- Extremo Xoperation-base: conceito Xoperation-base, papel não especificado, multiplicidade 1
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «possui uma base física num armazém Xoperation-base»; «Xoperation-base Armazém que serve de base física a uma ou mais Xoperation-team»; «O mesmo local Xoperation-base pode ser base de várias destas equipas operacionais»
- Responsabilidade: Sem esta ligação, a Xmiddle regista bases e equipas sem saber que armazém é a base de que equipa.

### R4 Xoperation-team–Xstation
- Tipo: associação
- Extremo Xoperation-team: conceito Xoperation-team, papel não especificado, multiplicidade ?
- Extremo Xstation: conceito Xstation, papel não especificado, multiplicidade 1..*
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Cada equipa está associada a uma ou mais Xstation»
- Responsabilidade: Sem esta ligação, a Xmiddle não distingue que equipas estão associadas a que Xstation.

### R5 Xoperation-plan–Ação
- Tipo: agregação. Todo: Xoperation-plan. Parte: Ação
- Extremo Xoperation-plan: conceito Xoperation-plan, papel não especificado, multiplicidade ?
- Extremo Ação: conceito Ação, papel não especificado, multiplicidade 1..*
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «O plano contém uma ou mais ações de fornecimento de PACK vazias, recolha de PACK vazias ou manutenção preventiva»
- Responsabilidade: Sem as ações contidas no plano, a Xmiddle não distingue o conteúdo do Xoperation-plan cujo ciclo de vida regista. Agregação porque o texto diz que o plano contém as ações; o extremo do plano não está fixado como composição exclusiva.

### R6 Ação–Fornecimento de PACK vazias
- Tipo: generalização. Geral: Ação. Específico: Fornecimento de PACK vazias
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «ações de fornecimento de PACK vazias, recolha de PACK vazias ou manutenção preventiva, podendo combinar livremente ações desses três tipos»
- Responsabilidade: Sem esta generalização, o fornecimento de PACK vazias não fica distinguido como tipo de ação do plano.

### R7 Ação–Recolha de PACK vazias
- Tipo: generalização. Geral: Ação. Específico: Recolha de PACK vazias
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «ações de fornecimento de PACK vazias, recolha de PACK vazias ou manutenção preventiva, podendo combinar livremente ações desses três tipos»
- Responsabilidade: Sem esta generalização, a recolha de PACK vazias não fica distinguida como tipo de ação do plano.

### R8 Ação–Manutenção preventiva
- Tipo: generalização. Geral: Ação. Específico: Manutenção preventiva
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «ações de fornecimento de PACK vazias, recolha de PACK vazias ou manutenção preventiva, podendo combinar livremente ações desses três tipos»
- Responsabilidade: Sem esta generalização, a manutenção preventiva não fica distinguida como tipo de ação do plano.

### R9 Xstation–SERVEX
- Tipo: associação. Nome: reserva
- Extremo Xstation: conceito Xstation, papel não especificado, multiplicidade ?
- Extremo SERVEX: conceito SERVEX, papel não especificado, multiplicidade 0..1
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Quando disponível, pode estar livre ou reservada em exclusivo por um SERVEX»; «Uma vez confirmada, a reserva mantém-se exclusiva até que o serviço liberte a estação ou seja terminada nos termos aplicáveis, designadamente por efeito de regras LEX»
- Responsabilidade: Sem a reserva, a Xmiddle não distingue se a Xstation está livre ou reservada em exclusivo, nem a que SERVEX cabem os eventos da máquina nesse período. O extremo da Xstation não está fixado.

### R10 Evento–SERVEX
- Tipo: associação
- Extremo Evento: conceito Evento, papel não especificado, multiplicidade ?
- Extremo SERVEX: conceito SERVEX, papel não especificado, multiplicidade ?
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «mantém o registo de cada SERVEX autorizado e dos respetivos eventos»
- Responsabilidade: Sem esta ligação, a Xmiddle não guarda os eventos respetivos de cada SERVEX autorizado.

### R11 Evento–Xstation
- Tipo: associação
- Extremo Evento: conceito Evento, papel não especificado, multiplicidade ?
- Extremo Xstation: conceito Xstation, papel não especificado, multiplicidade ?
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Os eventos ocorridos numa Xstation são comunicados a uma Xmiddle»; «é informado dos eventos da máquina que lhe sejam devidos no contexto da reserva»
- Responsabilidade: Sem esta ligação, a Xmiddle não distingue de que Xstation é o evento que comunica ao SERVEX no contexto da reserva.

### R12 Comando–Xstation
- Tipo: associação
- Extremo Comando: conceito Comando, papel não especificado, multiplicidade ?
- Extremo Xstation: conceito Xstation, papel não especificado, multiplicidade ?
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «A Xmiddle pode ordenar à Xstation que execute operações»; «pode retransmitir para as Xstation comandos produzidos por esses serviços»
- Responsabilidade: Sem o alvo, a Xmiddle não distingue que Xstation deve executar o comando que ordena ou retransmite.

### R13 Comando–SERVEX
- Tipo: associação
- Extremo Comando: conceito Comando, papel não especificado, multiplicidade ?
- Extremo SERVEX: conceito SERVEX, papel não especificado, multiplicidade ?
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «pode retransmitir para as Xstation comandos produzidos por esses serviços»; «Os comandos entre um SERVEX e uma Xstation são intermediados pela Xmiddle»; «Os eventos e comandos entre SERVEX e Xstation são intermediados pela Xmiddle»
- Responsabilidade: Sem a origem, a Xmiddle não distingue que SERVEX produziu o comando que retransmite para a Xstation.

### R14 Comando–PACK
- Tipo: associação
- Extremo Comando: conceito Comando, papel não especificado, multiplicidade ?
- Extremo PACK: conceito PACK, papel não especificado, multiplicidade ?
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «a Xmiddle deve responder com um comando para encaminhar para um compartimento Xstation-safe concreto (significando que há um SERVEX que reconheceu esse PACK como Encomenda de Serviço) ou para a plataforma Xstation-pick (significando que nenhum SERVEX a reconheceu como Encomenda de Serviço)»
- Responsabilidade: Sem esta ligação, a Xmiddle regista o comando e a PACK sem distinguir qual comando encaminha esse PACK. Nenhum dos extremos está fixado.

### R15 Comando–Compartimento
- Tipo: associação
- Extremo Comando: conceito Comando, papel não especificado, multiplicidade ?
- Extremo Compartimento: conceito Compartimento, papel não especificado, multiplicidade ?
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «a Xmiddle deve responder com um comando para encaminhar para um compartimento Xstation-safe concreto»
- Responsabilidade: Sem esta ligação, o comando de encaminhamento não nomeia o compartimento concreto para onde o PACK tem de ir quando um SERVEX o reconheceu.

### R16 Comando–Plataforma Xstation-pick
- Tipo: associação
- Extremo Comando: conceito Comando, papel não especificado, multiplicidade ?
- Extremo Plataforma Xstation-pick: conceito Plataforma Xstation-pick, papel não especificado, multiplicidade ?
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «ou para a plataforma Xstation-pick (significando que nenhum SERVEX a reconheceu como Encomenda de Serviço)»
- Responsabilidade: Sem esta ligação, a Xmiddle não distingue que o comando encaminha o PACK para a plataforma Xstation-pick quando nenhum SERVEX o reconheceu.

### R17 Xstation–Plataforma Xstation-pick
- Tipo: associação
- Extremo Xstation: conceito Xstation, papel não especificado, multiplicidade ?
- Extremo Plataforma Xstation-pick: conceito Plataforma Xstation-pick, papel não especificado, multiplicidade 1
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Cada Xstation tem uma plataforma Xstation-pick»
- Responsabilidade: Sem esta ligação, a plataforma nomeada no comando não fica a plataforma dessa Xstation. O extremo da Xstation não está fixado.

# Fora

### F1 Xmiddle-core, Xmiddle-lex e Xmiddle-smart
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Uma Xmiddle consiste nos componentes Xmiddle-core, Xmiddle-lex e Xmiddle-smart»
- Razão: componente interno

### F2 Representação digital (twin) de cada Xstation
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «O Xmiddle-smart dispõe ainda de uma capacidade de twin que mantém, para cada Xstation, uma representação digital atualizada dos aspetos observáveis»; «A realização interna do Xmiddle-smart está fora do âmbito da arquitetura de referência, devendo este componente ser entendido como uma black-box.»
- Razão: componente interno

### F3 USER
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «USER – Uma entidade que utiliza uma Xstation como cliente ou trabalhador de um SERVEX»; «O XSYS é agnóstico quanto a essas motivações internas, que ficam fora do âmbito do seu contexto.»
- Razão: SERVEX

### F4 Encomenda
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «a gestão das Encomendas é da responsabilidade dos SERVEX»
- Razão: SERVEX

### F5 Encomenda de Serviço
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Encomenda de Serviço – Uma Encomenda acompanhada por um SERVEX»; «a gestão das Encomendas é da responsabilidade dos SERVEX»
- Razão: SERVEX

### F6 SERVplan
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «SERVplan Plano produzido pelo SAV para qualquer combinação de ações de levantamento ou entrega de Encomendas de Serviço»; o registo da Xmiddle nomeia o «ciclo de vida de cada Xoperation-plan», não o SERVplan
- Razão: SERVEX

### F7 SAVcore, SAVsmart, SAVuser, SAVapp e SAVtransfer
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «O SAV é um sistema que inclui: SAVcore»; «SAVsmart»; «SAVuser»; «SAVapp»; «SAVtransfer»
- Razão: SERVEX

### F8 UNECE
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «UNECE – A entidade responsável pela governação e gestão global do XSYS e pelo registo e autorização dos SERVEX.» A Xmiddle regista «cada SERVEX autorizado», não a UNECE.
- Razão: irrelevante para distinguir

### F9 Coordenador, motorista e auxiliar
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Cada Xoperation-team é constituída por um coordenador, um motorista e um auxiliar.» O registo da Xmiddle é o da Xoperation-team.
- Razão: irrelevante para distinguir

### F10 Veículo
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «utiliza um veículo próprio para executar as missões»
- Razão: irrelevante para distinguir

### F11 Xoperation-app
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «a análise da Xoperation-app, que deve ser entendida como interface black-box»
- Razão: implementação

### F12 Objeto
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Quando é detetado um objeto na Xstation-counter, a Xstation analisa os dados dos sensores e classifica o objeto». A Xmiddle só tem de responder com um comando quando o objeto já foi aceite como PACK com conteúdo.
- Razão: irrelevante para distinguir

### F13 Tipo de PACK
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Cada PACK pode pertencer a um tipo (por exemplo: carta, caixa de cartão, caixa com isolamento térmico, caixa almofadada, etc.), mas por simplicidade isso deve ser considerado por agora fora do âmbito do problema.»
- Razão: irrelevante para distinguir

### F14 Componentes locais da Xstation
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «cuja execução física é responsabilidade dos componentes locais da Xstation»; módulos e sensores nomeados no UoD: Xstation-safe, Xstation-pack, Xstation-counter, Xstation-mng, Xstation-DAQ, Xstation-robot, Xstation-HYPER, Xstation-WEIGHT, Xstation-SOFT, Xstation-COMM, Xstation-PROC, Xstation-UPS. A plataforma Xstation-pick está em C19.
- Razão: irrelevante para distinguir

### F15 Outras Xmiddle
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «As Xmiddle não comunicam nem se coordenam por causa desses registos. Cabe ao SERVEX manter a informação própria necessária para distinguir as Xmiddle»
- Razão: irrelevante para distinguir

### F16 Interfaces de comunicação da Xmiddle
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «disponibiliza interfaces para comunicação com Xstation, SERVEX, Xoperation e restantes entidades autorizadas»
- Razão: implementação

### F17 Efeitos concretos das regras no Xlex
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «A definição das técnicas utilizadas para expressar e registar as regras nos objetos Xlex está fora do âmbito da arquitetura de referência»; «representando-as como conceitos black-box»
- Razão: irrelevante para distinguir

### F18 Decisão e intervenção operacional
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «tornar relacionáveis e auditáveis os eventos, comandos, decisões e intervenções operacionais relevantes»; o que a Xmiddle regista é «todos os eventos, comandos e mensagens trocados através da Xmiddle»
- Razão: irrelevante para distinguir

### F19 Relatório da missão
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «termina a missão, submete os relatórios necessários através das aplicações utilizadas»
- Razão: irrelevante para distinguir

### F20 Aplicação lógica própria do SERVEX e dispositivo móvel do utilizador do serviço
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «um SERVEX é um sistema autónomo que deve ter pelo menos uma aplicação lógica que interage com o Xmiddle»; «disponham de dispositivos móveis inteligentes através dos quais comuniquem ao serviço»
- Razão: SERVEX

### F21 Organizações autorizadas a usar o SAV e Xstation que cada uma pode utilizar
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «A UNECE mantém no SAV a lista de organizações autorizadas a usar este serviço e as Xstation que cada organização pode utilizar.»
- Razão: SERVEX

### F22 Higienização, reparação, reciclagem e não reutilização da PACK
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «devendo ser depois higienizada e reacondicionada, ou ser considerada não reusável, o que por agora está fora do âmbito do problema»; «a produção, higienização, reparação ou reciclagem das PACK»
- Razão: irrelevante para distinguir

### F23 Capacidade operacional própria de um SERVEX que não é o SAV
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Qualquer outro SERVEX que necessite de capacidade operacional deve assegurá-la por meios próprios.»
- Razão: SERVEX

### F24 Tecnologias de comunicação, criptografia e algoritmos internos
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «a seleção das tecnologias concretas de comunicação»; «a especificação detalhada dos mecanismos criptográficos ou de cibersegurança»; «os algoritmos internos de análise hiperespectral, previsão, otimização ou planeamento»
- Razão: implementação

### F25 Contratos e modelos de negócio de OWNER, SERVEX ou Xmiddle
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Eventuais modelos de negócio ou aspetos relacionados relativos a qualquer OWNER ou SERVEX, ou exploração comercial de Xmiddle»
- Razão: irrelevante para distinguir

# Dúvidas

### D1 Aplicabilidade do Xlex a Xstation e a SERVEX
- O que ficou por fixar: os extremos e o tipo de relação. A frase abre três casos (só Xstation, só SERVEX, ou uma combinação) e não fecha uma multiplicidade única nem distingue duas associações de uma combinação de pares.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «aplica-se a uma ou mais Xstation, ou a um ou mais SERVEX, incluindo o SAV, ou uma combinação de Xstation e SERVEX»; «Uma Xstation que não tenha qualquer objeto Xlex válido definido não pode ser utilizada por nenhum SERVEX.»

### D2 LEX do local da Xstation
- O que ficou por fixar: se a Xmiddle regista uma associação direta entre a Xstation e a LEX do local, para além da origem do Xlex (R2) e da aplicabilidade (D1).
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Cada Xstation é instalada num local físico pertencente a uma jurisdição LEX»; «LEX – Uma entidade jurisdicional aplicável ao local onde uma Xstation se encontra instalada.»

### D3 Estados da Xstation
- O que ficou por fixar: o registo de «estados» não fixa se disponível, indisponível e manutenção são atributo, conceito, ou apenas evento. Não se fecha isto com um atributo de estado.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «da sua localização, capacidades e estados»; «uma Xstation pode estar indisponível (por exemplo, por estar desligada ou em manutenção) ou disponível»; «entre ou saia do estado de manutenção»

### D4 Missão, e a ligação do Xoperation-plan à Xoperation-team e à Xstation
- O que ficou por fixar: se a missão é conceito que a Xmiddle regista, distinto do Xoperation-plan, e se a equipa e a Xstation se ligam à missão ou ao plano. O dicionário fala em um ou mais planos compatíveis; o corpo fala em um Xoperation-plan. Não se inventa a multiplicidade.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Uma missão é atribuída a uma Xoperation-team, dirige-se a uma Xstation e é criada a partir de um Xoperation-plan»; «Missão Unidade de trabalho operacional atribuída a uma Xoperation-team para executar um ou mais planos compatíveis»; «uso da máquina em causa»; o registo nomeia o «ciclo de vida de cada Xoperation-plan», não a missão.

### D5 Reconhecimento de um PACK como Encomenda de Serviço
- O que ficou por fixar: se a Xmiddle distingue uma associação entre esse PACK e o SERVEX que o reconheceu, ou só o comando e o evento que decorrem desse reconhecimento.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «a Xmiddle deve responder com um comando para encaminhar para um compartimento Xstation-safe concreto (significando que há um SERVEX que reconheceu esse PACK como Encomenda de Serviço) ou para a plataforma Xstation-pick (significando que nenhum SERVEX a reconheceu como Encomenda de Serviço)»

### D6 Onde está cada PACK, e a PACK vazia ainda não disponibilizada
- O que ficou por fixar: se a gestão das PACK vazias, que é do XSYS, exige associação corrente entre PACK e Xstation, e se «não é imediatamente disponibilizada» é facto distinto das ações de recolha e de fornecimento.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «A gestão das embalagens PACK vazias é da responsabilidade do XSYS»; «uma PACK vazia recebida para reutilização não é imediatamente disponibilizada, tendo de ser recolhida»

### D8 Protocolo de teste definido pelo OWNER
- O que ficou por fixar: se o protocolo é informação que a Xmiddle regista ou apenas a regra de execução dos testes, da responsabilidade do componente interno já em F1 e F2.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Estes testes seguem um protocolo comum definido por cada OWNER para todas as suas Xstation; durante os testes não se aplicam regras Xlex.»

### D9 Locus do evento fora da Xstation e do SERVEX
- O que ficou por fixar: o extremo quando o evento ocorre na Xmiddle ou numa operação da Xoperation. R10 e R11 não cobrem esses dois casos, e a frase não fixa o tipo de relação.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Um evento representa a ocorrência de um facto relevante numa Xstation, na Xmiddle, num SERVEX ou numa operação da Xoperation.»

### D10 Extremos da mensagem
- O que ficou por fixar: com que conceitos a mensagem se relaciona. O texto obriga a registá-la e não fixa os extremos.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «regista todos os eventos, comandos e mensagens trocados através da Xmiddle»

### D11 Ligação da Xoperation à Xoperation-base e à Xoperation-team
- O que ficou por fixar: se existe relação e, existindo, o tipo e os extremos. O registo nomeia as três e não diz como se ligam. R3 liga a equipa à base sem passar pela Xoperation.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «mantém o registo de cada Xoperation, Xoperation-base, Xoperation-team»; «Xoperation Estrutura operacional responsável pelas missões necessárias ao funcionamento do XSYS.»

### D12 Xstation em teste
- O que ficou por fixar: se a Xmiddle distingue que a Xstation está em teste como estado, evento ou atributo. Sem distinguir esse período, aplica regras Xlex quando o texto o proíbe. O protocolo de teste continua em D8; aqui não se fecha a forma.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «durante os testes não se aplicam regras Xlex»

# Nota

Âmbito: informação de uma Xmiddle sobre as Xstation que regista, os OWNER, os SERVEX autorizados, as LEX e os Xlex, a estrutura Xoperation com bases, equipas e planos, as PACK que tem de referir, os compartimentos concretos e a plataforma Xstation-pick que um comando de encaminhamento nomeia, e os eventos, comandos e mensagens que troca. O Xlex fica black-box quanto à técnica das regras.

Pressupostos: cada Xstation deste modelo está registada nesta Xmiddle («numa única Xmiddle»); outras Xmiddle não se representam (F15). Uma Xstation sem Xlex válido não pode ser usada por nenhum SERVEX; a forma dessa aplicabilidade está em D1. Durante os testes de uma Xstation não se aplicam regras Xlex; o protocolo está em D8 e a forma de distinguir que a Xstation está em teste está em D12. Entre os SERVEX, apenas o SAV pode utilizar as Xoperation-team; o SERVplan não entra (F6). Navegabilidade por especificar.

Omissões não evidentes: F1, F2, F3, F4, F5, F6, F7, F8, F9, F10, F11, F12, F14, F15, F16, F17, F18, F19, F20, F21, F23.

Relação com as outras vistas: a coerência com o VP4-A e com os restantes viewpoints fica para uma passagem posterior.

Dúvidas em aberto: D1, D2, D3, D4, D5, D6, D8, D9, D10, D11, D12.

# Diário

Ciclo 0. Primeira versão. Contagens por preencher.

Ciclo 1. Excesso 0, erro 2, omissão 4.

Ciclo 2. Excesso 0, erro 1, omissão 3.

Ciclo 3. Excesso 0, erro 0, omissão 3.

Ciclo 4. Excesso 0, erro 1, omissão 1.
Por fechar, sem novo ciclo: id 1, destino plataforma Xstation-pick, aceite. Id 2, compartimento Xstation-safe concreto, aceite.

Confirmação. Avaliadores: excesso 0, erro 0, omissão 1.
id 1, omissão, associação Xstation–Compartimento, entrar.
id 1, recusado. AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Cada Xstation tem um módulo Xstation-safe com compartimentos adequados para armazenar as PACK aceites como Encomenda»; «A quantidade de compartimentos disponíveis é definida pelo OWNER da Xstation»; «a Xmiddle deve responder com um comando para encaminhar para um compartimento Xstation-safe concreto». Os compartimentos da primeira frase são do módulo Xstation-safe (F14). A quantidade está em C1. O compartimento concreto do comando está em R15 e a Xstation desse comando em R12.
Contagens após recusa: excesso 0, erro 0, omissão 0.
