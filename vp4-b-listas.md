CORRIGIDO, sem ilhas, sem ?

# Dentro

Conceitos, relações e cardinalidades que a Xmiddle tem de distinguir. A Xmiddle não é classe: o diagrama é a informação de uma Xmiddle. A generalização conta como ligação e não leva multiplicidade. Os extremos que nenhuma frase fixa estão fechados em Decisões. Navegabilidade por especificar. Sem tipos de dados: o universo de discurso não os dá.

## Conceitos

### C1 Xstation
- Atributos: localização; quantidade de compartimentos disponíveis; número de PACK vazias a disponibilizar; número de PACK vazias guardadas internamente
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «mantém o registo de cada Xstation, da sua localização, capacidades e estados»; «A quantidade de compartimentos disponíveis é definida pelo OWNER da Xstation»; «capacidades máximas próprias, definidas pelo OWNER, em número de PACK vazias a disponibilizar aos USER e em número de PACK vazias guardadas internamente»
- Responsabilidade: Sem a Xstation e estas capacidades, a Xmiddle não mantém o registo da máquina nem os limites definidos pelo OWNER que condicionam a guarda de Encomendas e o fornecimento ou a recolha de PACK vazias. A reserva exclusiva está em R9. A indisponibilidade, a entrada e a saída de manutenção e o período de teste são eventos desta Xstation (R11).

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
- Responsabilidade: Sem o Xlex e o período de validade, a Xmiddle não distingue que regras estão válidas. A que Xstation e a que SERVEX já registados o Xlex se aplica está em R18 e R19.

### C7 Xoperation-base
- Atributos: nenhum
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «mantém o registo de cada Xoperation, Xoperation-base, Xoperation-team»; «Xoperation-base Armazém que serve de base física a uma ou mais Xoperation-team»
- Responsabilidade: Sem a base, a Xmiddle não distingue o armazém a que a equipa está ligada.

### C8 Xoperation-team
- Atributos: nenhum
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «mantém o registo de cada Xoperation, Xoperation-base, Xoperation-team»; «Cada equipa está associada a uma ou mais Xstation, possui uma base física num armazém Xoperation-base»
- Responsabilidade: Sem a equipa, a Xmiddle não distingue quem recebe o Xoperation-plan nem que equipas estão associadas a que Xstation. A associação às Xstation é R4. A receção do plano é R22.

### C9 Xoperation-plan
- Atributos: nenhum
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «bem como do ciclo de vida de cada Xoperation-plan»; «O plano contém uma ou mais ações de fornecimento de PACK vazias, recolha de PACK vazias ou manutenção preventiva»
- Responsabilidade: Sem o plano, a Xmiddle não regista o ciclo de vida do que cria nem informa os SERVEX dessa criação. O plano é o da Xstation já registada (R21) e o que a equipa já registada recebe (R22). A missão não é conceito deste diagrama.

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
- Responsabilidade: Sem o evento, a Xmiddle não cumpre o registo do que é trocado nem informa o SERVEX dos eventos da máquina no contexto da reserva. O evento cujo locus é a Xmiddle, ou uma operação da Xoperation, não ganha classe: fica sem Xstation e sem SERVEX quando esses não são o locus (R10, R11).

### C15 Comando
- Atributos: nenhum
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «regista todos os eventos, comandos e mensagens trocados através da Xmiddle»; «Um comando representa uma instrução autorizada que pode produzir uma alteração num elemento do sistema»
- Responsabilidade: Sem o comando, a Xmiddle não regista nem retransmite a instrução que ordena uma alteração, incluindo o encaminhamento de um PACK com conteúdo.

### C17 PACK
- Atributos: identificador único
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Cada PACK tem um identificador único»; «a Xmiddle deve responder com um comando para encaminhar para um compartimento Xstation-safe concreto (significando que há um SERVEX que reconheceu esse PACK como Encomenda de Serviço)»
- Responsabilidade: Sem distinguir cada PACK pelo identificador, a Xmiddle não refere «esse PACK» no comando de encaminhamento. A gestão das PACK vazias é do XSYS; as quantidades ficam em C1. Não há associação da PACK a uma Xstation.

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
- Extremo Xlex: conceito Xlex, papel não especificado, multiplicidade 0..*
- Extremo LEX: conceito LEX, papel não especificado, multiplicidade 1
- Decisão: extremo Xlex, E1. O extremo LEX fica 1 pela frase «uma entidade LEX».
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
- Extremo Xoperation-team: conceito Xoperation-team, papel não especificado, multiplicidade 0..*
- Extremo Xstation: conceito Xstation, papel não especificado, multiplicidade 1..*
- Decisão: extremo Xoperation-team, E2. O extremo Xstation fica 1..* pela frase «uma ou mais Xstation».
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Cada equipa está associada a uma ou mais Xstation»
- Responsabilidade: Sem esta ligação, a Xmiddle não distingue que equipas estão associadas a que Xstation.

### R5 Xoperation-plan–Ação
- Tipo: agregação. Todo: Xoperation-plan. Parte: Ação
- Extremo Xoperation-plan: conceito Xoperation-plan, papel não especificado, multiplicidade 1
- Extremo Ação: conceito Ação, papel não especificado, multiplicidade 1..*
- Decisão: extremo Xoperation-plan, E3. O extremo Ação fica 1..* pela frase «uma ou mais ações».
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «O plano contém uma ou mais ações de fornecimento de PACK vazias, recolha de PACK vazias ou manutenção preventiva»
- Responsabilidade: Sem as ações contidas no plano, a Xmiddle não distingue o conteúdo do Xoperation-plan cujo ciclo de vida regista. Agregação porque o texto diz que o plano contém as ações. A frase não obriga a mudar a agregação para composição.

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
- Extremo Xstation: conceito Xstation, papel não especificado, multiplicidade 0..*
- Extremo SERVEX: conceito SERVEX, papel não especificado, multiplicidade 0..1
- Decisão: extremo Xstation, E4. O extremo SERVEX fica 0..1 pela frase «livre ou reservada em exclusivo por um SERVEX».
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Quando disponível, pode estar livre ou reservada em exclusivo por um SERVEX»; «Uma vez confirmada, a reserva mantém-se exclusiva até que o serviço liberte a estação ou seja terminada nos termos aplicáveis, designadamente por efeito de regras LEX»
- Responsabilidade: Sem a reserva, a Xmiddle não distingue se a Xstation está livre ou reservada em exclusivo, nem a que SERVEX cabem os eventos da máquina nesse período.

### R10 Evento–SERVEX
- Tipo: associação
- Extremo Evento: conceito Evento, papel não especificado, multiplicidade 0..*
- Extremo SERVEX: conceito SERVEX, papel não especificado, multiplicidade 0..1
- Decisão: extremo SERVEX, E5; extremo Evento, E6.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «mantém o registo de cada SERVEX autorizado e dos respetivos eventos»
- Responsabilidade: Sem esta ligação, a Xmiddle não guarda os eventos respetivos de cada SERVEX autorizado.

### R11 Evento–Xstation
- Tipo: associação
- Extremo Evento: conceito Evento, papel não especificado, multiplicidade 0..*
- Extremo Xstation: conceito Xstation, papel não especificado, multiplicidade 0..1
- Decisão: extremo Xstation, E7; extremo Evento, E8.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Os eventos ocorridos numa Xstation são comunicados a uma Xmiddle»; «é informado dos eventos da máquina que lhe sejam devidos no contexto da reserva»
- Responsabilidade: Sem esta ligação, a Xmiddle não distingue de que Xstation é o evento que comunica ao SERVEX no contexto da reserva.

### R12 Comando–Xstation
- Tipo: associação
- Extremo Comando: conceito Comando, papel não especificado, multiplicidade 0..*
- Extremo Xstation: conceito Xstation, papel não especificado, multiplicidade 1
- Decisão: extremo Xstation, E9; extremo Comando, E10.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «A Xmiddle pode ordenar à Xstation que execute operações»; «pode retransmitir para as Xstation comandos produzidos por esses serviços»
- Responsabilidade: Sem o alvo, a Xmiddle não distingue que Xstation deve executar o comando que ordena ou retransmite.

### R13 Comando–SERVEX
- Tipo: associação
- Extremo Comando: conceito Comando, papel não especificado, multiplicidade 0..*
- Extremo SERVEX: conceito SERVEX, papel não especificado, multiplicidade 0..1
- Decisão: extremo SERVEX, E11; extremo Comando, E12.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «pode retransmitir para as Xstation comandos produzidos por esses serviços»; «Os comandos entre um SERVEX e uma Xstation são intermediados pela Xmiddle»; «Os eventos e comandos entre SERVEX e Xstation são intermediados pela Xmiddle»
- Responsabilidade: Sem a origem, a Xmiddle não distingue que SERVEX produziu o comando que retransmite para a Xstation.

### R14 Comando–PACK
- Tipo: associação
- Extremo Comando: conceito Comando, papel não especificado, multiplicidade 1..*
- Extremo PACK: conceito PACK, papel não especificado, multiplicidade 0..1
- Decisão: extremo PACK, E13; extremo Comando, E14.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «a Xmiddle deve responder com um comando para encaminhar para um compartimento Xstation-safe concreto (significando que há um SERVEX que reconheceu esse PACK como Encomenda de Serviço) ou para a plataforma Xstation-pick (significando que nenhum SERVEX a reconheceu como Encomenda de Serviço)»
- Responsabilidade: Sem esta ligação, a Xmiddle regista o comando e a PACK sem distinguir qual comando encaminha esse PACK.

### R15 Comando–Compartimento
- Tipo: associação
- Extremo Comando: conceito Comando, papel não especificado, multiplicidade 1..*
- Extremo Compartimento: conceito Compartimento, papel não especificado, multiplicidade 0..1
- Decisão: extremo Compartimento, E15; extremo Comando, E16.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «a Xmiddle deve responder com um comando para encaminhar para um compartimento Xstation-safe concreto»
- Responsabilidade: Sem esta ligação, o comando de encaminhamento não nomeia o compartimento concreto para onde o PACK tem de ir quando um SERVEX o reconheceu.

### R16 Comando–Plataforma Xstation-pick
- Tipo: associação
- Extremo Comando: conceito Comando, papel não especificado, multiplicidade 0..*
- Extremo Plataforma Xstation-pick: conceito Plataforma Xstation-pick, papel não especificado, multiplicidade 0..1
- Decisão: extremo Plataforma Xstation-pick, E17; extremo Comando, E18.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «ou para a plataforma Xstation-pick (significando que nenhum SERVEX a reconheceu como Encomenda de Serviço)»
- Responsabilidade: Sem esta ligação, a Xmiddle não distingue que o comando encaminha o PACK para a plataforma Xstation-pick quando nenhum SERVEX o reconheceu.

### R17 Xstation–Plataforma Xstation-pick
- Tipo: associação
- Extremo Xstation: conceito Xstation, papel não especificado, multiplicidade 1
- Extremo Plataforma Xstation-pick: conceito Plataforma Xstation-pick, papel não especificado, multiplicidade 1
- Decisão: extremo Xstation, E19. O extremo Plataforma Xstation-pick fica 1 pela frase «Cada Xstation tem uma plataforma Xstation-pick».
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Cada Xstation tem uma plataforma Xstation-pick»
- Responsabilidade: Sem esta ligação, a plataforma nomeada no comando não fica a plataforma dessa Xstation.

### R18 Xlex–Xstation
- Tipo: associação. Nome: aplicabilidade
- Extremo Xlex: conceito Xlex, papel não especificado, multiplicidade 0..*
- Extremo Xstation: conceito Xstation, papel não especificado, multiplicidade 0..*
- Decisão: extremo Xstation, E20; extremo Xlex, E21.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «aplica-se a uma ou mais Xstation, ou a um ou mais SERVEX, incluindo o SAV, ou uma combinação de Xstation e SERVEX»; «Uma Xstation que não tenha qualquer objeto Xlex válido definido não pode ser utilizada por nenhum SERVEX.»; «as Xstation ou SERVEX a que se aplicam»
- Responsabilidade: De que ocorrência já registada é: o Xlex é a regra aplicável a essa Xstation. Sem esta ligação, a Xmiddle não distingue a que Xstation o objeto se aplica, nem a Xstation que não tem nenhum Xlex válido.

### R19 Xlex–SERVEX
- Tipo: associação. Nome: aplicabilidade
- Extremo Xlex: conceito Xlex, papel não especificado, multiplicidade 0..*
- Extremo SERVEX: conceito SERVEX, papel não especificado, multiplicidade 0..*
- Decisão: extremo SERVEX, E22; extremo Xlex, E23.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «aplica-se a uma ou mais Xstation, ou a um ou mais SERVEX, incluindo o SAV, ou uma combinação de Xstation e SERVEX»; «só podendo operar nessa jurisdição enquanto existir um objeto Xlex válido que autorize essa operação»
- Responsabilidade: De que ocorrência já registada é: o Xlex é a regra aplicável a esse SERVEX, incluindo a autorização para operar. Sem esta ligação, a Xmiddle não distingue que serviço a regra autoriza ou restringe.

### R20 Xstation–LEX
- Tipo: associação. Nome: jurisdição
- Extremo Xstation: conceito Xstation, papel não especificado, multiplicidade 0..*
- Extremo LEX: conceito LEX, papel não especificado, multiplicidade 1
- Decisão: extremo Xstation, E24. O extremo LEX fica 1 pela frase «pertencente a uma jurisdição LEX».
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Cada Xstation é instalada num local físico pertencente a uma jurisdição LEX»; «LEX – Uma entidade jurisdicional aplicável ao local onde uma Xstation se encontra instalada.»
- Responsabilidade: De que ocorrência já registada é: a LEX é a jurisdição do local onde essa Xstation está instalada. Sem esta ligação, a Xstation fica registada sem a jurisdição do local, mesmo quando ainda não tem Xlex.

### R21 Xoperation-plan–Xstation
- Tipo: associação. Nome: máquina
- Extremo Xoperation-plan: conceito Xoperation-plan, papel não especificado, multiplicidade 0..*
- Extremo Xstation: conceito Xstation, papel não especificado, multiplicidade 1
- Decisão: extremo Xstation, E25; extremo Xoperation-plan, E26.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «para planear de forma otimizada o seu uso da máquina em causa»; «Uma missão é atribuída a uma Xoperation-team, dirige-se a uma Xstation e é criada a partir de um Xoperation-plan»
- Responsabilidade: De que ocorrência já registada é: o plano é o plano da Xstation de cujo uso os serviços são informados. Sem esta ligação, a Xmiddle cria o plano e informa os serviços sem distinguir a máquina.

### R22 Xoperation-plan–Xoperation-team
- Tipo: associação. Nome: receção
- Extremo Xoperation-plan: conceito Xoperation-plan, papel não especificado, multiplicidade 0..*
- Extremo Xoperation-team: conceito Xoperation-team, papel não especificado, multiplicidade 1
- Decisão: extremo Xoperation-team, E27; extremo Xoperation-plan, E28.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «pode criar planos Xoperation-plan para missões de equipas operacionais Xoperation-team»; «Uma missão é atribuída a uma Xoperation-team, dirige-se a uma Xstation e é criada a partir de um Xoperation-plan»; «Depois de receber um novo Xoperation-plan, o coordenador»
- Responsabilidade: De que ocorrência já registada é: o plano é o plano que essa equipa recebe. Sem esta ligação, a Xmiddle cria o plano sem distinguir que equipa o coordenador recebe.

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

### F26 Xoperation
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «mantém o registo de cada Xoperation, Xoperation-base, Xoperation-team»; «Xoperation Estrutura operacional responsável pelas missões necessárias ao funcionamento do XSYS.»
- Razão: nenhuma frase diz de que Xstation, Xoperation-team, Xoperation-base ou Xoperation-plan já registados esta Xoperation é. Uma associação à equipa ou à base só juntaria os nomes. Sai de Dentro (D11).

### F27 Mensagem
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «regista todos os eventos, comandos e mensagens trocados através da Xmiddle»; «Os eventos, comandos e mensagens trocados através da Xmiddle ficam aí registados.»
- Razão: o texto obriga o registo e não diz de que Xstation, SERVEX, evento ou comando já registados a mensagem é. Uma associação a esses nomes não teria essa resposta. Sai de Dentro (D10).

### F28 Protocolo de teste
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Estes testes seguem um protocolo comum definido por cada OWNER para todas as suas Xstation; durante os testes não se aplicam regras Xlex.»
- Razão: componente interno. A execução dos testes é do Xmiddle-smart (F2). O período em que a Xstation está em teste distingue-se por evento dessa Xstation (D12), não pelo protocolo.

# Decisões

Extremo cuja frase não fecha um número. O extremo oposto, quando a frase o fecha, está citado na relação.

### E1
- Id: E1
- O que estava em aberto: quantos Xlex tem uma LEX em R2.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «objetos Xlex associados às respetivas entidades»; «Cada LEX pode definir regras»; «Uma Xstation que não tenha qualquer objeto Xlex válido definido»; «Cada Xstation é instalada num local físico pertencente a uma jurisdição LEX».
- O que a frase fixa: o extremo LEX de R2 é 1, uma entidade por Xlex. Não fixa quantos Xlex essa LEX tem.
- Número escolhido: 0..*
- Alternativa rejeitada: 1..*
- Razão: a Xstation é registada na jurisdição (R20) antes de existir um Xlex válido. 1..* obrigaria essa LEX a ter já uma regra. A Xmiddle tem de guardar a jurisdição da máquina e, mais tarde, as regras que a LEX definir; «regras» e «objetos» admitem mais do que um.

### E2
- Id: E2
- O que estava em aberto: quantas Xoperation-team estão associadas a uma Xstation em R4.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Cada equipa está associada a uma ou mais Xstation»; «é registada numa única Xmiddle pelo seu OWNER».
- O que a frase fixa: o extremo Xstation é 1..*. Não fixa o extremo da equipa.
- Número escolhido: 0..*
- Alternativa rejeitada: 1
- Razão: o OWNER regista a Xstation sem a frase exigir já uma equipa, e a frase não torna a associação exclusiva. A Xmiddle tem de poder guardar a máquina ainda sem equipa e mais do que uma equipa associada à mesma máquina. Exatamente 1 inventaria exclusividade e impediria a máquina recém-registada.

### E3
- Id: E3
- O que estava em aberto: em quantos Xoperation-plan está a mesma ação, em R5.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «O plano contém uma ou mais ações de fornecimento de PACK vazias, recolha de PACK vazias ou manutenção preventiva».
- O que a frase fixa: o extremo Ação é 1..*. Não fixa o extremo do plano e não manda composição.
- Número escolhido: 1
- Alternativa rejeitada: 1..*
- Razão: a ação que a Xmiddle distingue é conteúdo do plano cujo ciclo de vida regista. A frase não põe a mesma ação em vários planos. A relação mantém-se agregação: a frase diz «contém» e não obriga a composição.

### E4
- Id: E4
- O que estava em aberto: quantas Xstation um SERVEX tem reservadas em R9.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Quando disponível, pode estar livre ou reservada em exclusivo por um SERVEX»; «informa-o das Xstation nela registadas para as quais esteja autorizado».
- O que a frase fixa: o extremo SERVEX é 0..1. Não fixa quantas Xstation esse SERVEX reserva.
- Número escolhido: 0..*
- Alternativa rejeitada: 1
- Razão: o serviço pede a reserva quando quer usar a máquina, logo pode não ter nenhuma, e a frase não o limita a uma só máquina em simultâneo. A Xmiddle confirma cada reserva exclusiva e tem de poder guardar zero ou várias.

### E5
- Id: E5
- O que estava em aberto: a quantos SERVEX pertence um evento, em R10.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «mantém o registo de cada SERVEX autorizado e dos respetivos eventos»; «Um evento representa a ocorrência de um facto relevante numa Xstation, na Xmiddle, num SERVEX ou numa operação da Xoperation.»
- O que a frase fixa: os eventos respetivos são os desse SERVEX; «num SERVEX» é um. Não fixa que todo o evento tenha SERVEX.
- Número escolhido: 0..1
- Alternativa rejeitada: 1
- Razão: um evento na Xstation, na Xmiddle ou numa operação da Xoperation não é por isso evento de um SERVEX. Quando o é, a reserva exclusiva e «num SERVEX» dão um serviço. A Xmiddle guarda os eventos respetivos de cada SERVEX autorizado sem obrigar os outros eventos a nomear um serviço.

### E6
- Id: E6
- O que estava em aberto: quantos eventos tem um SERVEX em R10.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «mantém o registo de cada SERVEX autorizado e dos respetivos eventos»; «Quando um SERVEX é registado numa Xmiddle».
- O que a frase fixa: são os eventos respetivos, no plural quando existem. Não fixa um mínimo já no registo.
- Número escolhido: 0..*
- Alternativa rejeitada: 1..*
- Razão: o SERVEX é registado antes de ter necessariamente eventos. A Xmiddle tem de aceitar o serviço autorizado ainda sem eventos e de guardar mais do que um.

### E7
- Id: E7
- O que estava em aberto: se todo o evento nomeia uma Xstation, em R11.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Os eventos ocorridos numa Xstation são comunicados a uma Xmiddle»; «Um evento representa a ocorrência de um facto relevante numa Xstation, na Xmiddle, num SERVEX ou numa operação da Xoperation.»
- O que a frase fixa: o evento ocorrido numa Xstation ocorreu numa. Não fixa que todo o evento tenha ocorrido numa Xstation.
- Número escolhido: 0..1
- Alternativa rejeitada: 1
- Razão: obrigar 1 faria de um evento na Xmiddle, num SERVEX ou numa operação da Xoperation um evento de máquina. A Xmiddle comunica os eventos da Xstation e regista os outros sem lhes inventar uma máquina.

### E8
- Id: E8
- O que estava em aberto: quantos eventos tem uma Xstation em R11.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Os eventos ocorridos numa Xstation são comunicados a uma Xmiddle»; «é registada numa única Xmiddle pelo seu OWNER».
- O que a frase fixa: os eventos da máquina são vários quando existem. Não fixa que a máquina já tenha um no momento do registo.
- Número escolhido: 0..*
- Alternativa rejeitada: 1..*
- Razão: a Xstation é registada pelo OWNER antes do primeiro evento. A Xmiddle guarda a máquina sem histórico e, depois, os vários eventos que lhe são comunicados.

### E9
- Id: E9
- O que estava em aberto: a quantas Xstation se dirige um comando, em R12.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «A Xmiddle pode ordenar à Xstation que execute operações»; «Os comandos entre um SERVEX e uma Xstation são intermediados pela Xmiddle.»
- O que a frase fixa: o comando que a Xmiddle ordena ou intermedia nomeia uma Xstation. Não escreve o caso de zero nem o de várias.
- Número escolhido: 1
- Alternativa rejeitada: 0..1
- Razão: o comando que este registo distingue é a instrução que uma Xstation executa. Sem a máquina, a Xmiddle não sabe quem executa o que ordena ou retransmite. As frases que definem esses comandos nomeiam uma Xstation, não várias.

### E10
- Id: E10
- O que estava em aberto: quantos comandos tem uma Xstation em R12.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «pode retransmitir para as Xstation comandos produzidos por esses serviços»; «é registada numa única Xmiddle pelo seu OWNER».
- O que a frase fixa: há comandos, no plural, retransmitidos às máquinas. Não fixa que a máquina já tenha um.
- Número escolhido: 0..*
- Alternativa rejeitada: 1..*
- Razão: a Xstation é registada antes de a Xmiddle lhe ter ordenado ou retransmitido um comando. O registo da máquina existe sem esse histórico e depois acumula mais do que um comando.

### E11
- Id: E11
- O que estava em aberto: se todo o comando tem um SERVEX, em R13.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «pode retransmitir para as Xstation comandos produzidos por esses serviços»; «A Xmiddle pode ordenar à Xstation que execute operações»; «há um SERVEX que reconheceu esse PACK» e «nenhum SERVEX a reconheceu».
- O que a frase fixa: o comando retransmitido é produzido por um SERVEX; o comando para a plataforma Xstation-pick existe quando nenhum SERVEX reconheceu o PACK; a Xmiddle também ordena por si.
- Número escolhido: 0..1
- Alternativa rejeitada: 1
- Razão: o comando que encaminha o PACK para a plataforma não tem SERVEX, e a Xmiddle ordena operações à máquina. A Xmiddle tem de registar o comando produzido por um serviço e o comando que não tem serviço.

### E12
- Id: E12
- O que estava em aberto: quantos comandos tem um SERVEX em R13.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «comandos produzidos por esses serviços»; «Quando um SERVEX é registado numa Xmiddle».
- O que a frase fixa: o serviço produz comandos, no plural. Não fixa que já tenha produzido um ao ser registado.
- Número escolhido: 0..*
- Alternativa rejeitada: 1..*
- Razão: o registo do SERVEX não é o mesmo facto que já ter produzido um comando. A Xmiddle guarda o serviço autorizado ainda sem comandos e, depois, os que ele produz.

### E13
- Id: E13
- O que estava em aberto: quantas PACK nomeia um comando, em R14.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «a Xmiddle deve responder com um comando para encaminhar ... esse PACK»; «A Xmiddle pode ordenar à Xstation que execute operações».
- O que a frase fixa: o comando de encaminhamento nomeia uma PACK, «esse PACK». Não fixa que todo o comando seja de encaminhamento.
- Número escolhido: 0..1
- Alternativa rejeitada: 1
- Razão: a Xmiddle também ordena à Xstation operações que não encaminham um PACK. O comando de encaminhamento tem de apontar a essa PACK; os outros comandos têm de poder ficar registados sem PACK. «Esse PACK» é uma, não várias.

### E14
- Id: E14
- O que estava em aberto: quantos comandos nomeiam a mesma PACK, em R14.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Cada PACK tem um identificador único»; «esse PACK»; «embalagem normalizada e reutilizável».
- O que a frase fixa: o identificador é estável e o comando de encaminhamento refere essa PACK. Não fixa quantos comandos partilham o identificador. As quantidades de PACK vazias ficam em C1; esta PACK é a que o comando refere.
- Número escolhido: 1..*
- Alternativa rejeitada: 1
- Razão: a PACK que a Xmiddle distingue é a que um comando nomeia, logo há pelo menos esse comando. Exatamente 1 perderia a reutilização: o mesmo identificador volta a ser encaminhado. A Xmiddle tem de reconhecer que é a mesma PACK.

### E15
- Id: E15
- O que estava em aberto: quantos compartimentos nomeia um comando, em R15.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «um comando para encaminhar para um compartimento Xstation-safe concreto» ou «para a plataforma Xstation-pick».
- O que a frase fixa: no ramo do compartimento, o comando nomeia um compartimento concreto. No ramo da plataforma, não nomeia compartimento.
- Número escolhido: 0..1
- Alternativa rejeitada: 1
- Razão: o comando que vai para a plataforma, e o comando que só ordena uma operação à máquina, não têm compartimento. O comando para o Xstation-safe tem de nomear um compartimento concreto, não vários.

### E16
- Id: E16
- O que estava em aberto: quantos comandos nomeiam o mesmo compartimento, em R15.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «encaminhar para um compartimento Xstation-safe concreto»; «A quantidade de compartimentos disponíveis é definida pelo OWNER da Xstation».
- O que a frase fixa: o destino desse comando é um compartimento concreto. Não fixa quantos comandos o voltam a nomear. A quantidade é atributo da Xstation (C1); não há associação da Xstation ao compartimento.
- Número escolhido: 1..*
- Alternativa rejeitada: 0..*
- Razão: o compartimento entra neste diagrama porque um comando o nomeia. Um compartimento que nenhum comando nomeou não é ocorrência que a Xmiddle distinga. O mesmo compartimento concreto continua a ser o destino de um comando posterior; a Xmiddle tem de poder reconhecê-lo.

### E17
- Id: E17
- O que estava em aberto: quantas plataformas nomeia um comando, em R16.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «ou para a plataforma Xstation-pick»; «um compartimento Xstation-safe concreto».
- O que a frase fixa: no ramo da plataforma, o comando nomeia a plataforma. No ramo do compartimento, não a nomeia.
- Número escolhido: 0..1
- Alternativa rejeitada: 1
- Razão: o comando para o compartimento, e o comando que não é de encaminhamento, não têm plataforma. O comando do ramo da plataforma nomeia uma, a dessa Xstation, não várias.

### E18
- Id: E18
- O que estava em aberto: quantos comandos nomeiam a mesma plataforma, em R16.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Cada Xstation tem uma plataforma Xstation-pick»; «ou para a plataforma Xstation-pick».
- O que a frase fixa: cada Xstation tem a sua plataforma, independentemente de já ter havido um encaminhamento. Não fixa um mínimo de comandos.
- Número escolhido: 0..*
- Alternativa rejeitada: 1..*
- Razão: a plataforma existe pela Xstation (R17) antes de algum comando a ter como destino. A Xmiddle conhece a plataforma da máquina mesmo sem PACK encaminhado para lá e, depois, mais do que um comando pode nomeá-la.

### E19
- Id: E19
- O que estava em aberto: de quantas Xstation é uma plataforma, em R17.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Cada Xstation tem uma plataforma Xstation-pick»; «Plataforma da Xstation onde a mesma coloca objetos PACK».
- O que a frase fixa: o extremo Plataforma Xstation-pick é 1. Não escreve o número de Xstation por plataforma.
- Número escolhido: 1
- Alternativa rejeitada: 1..*
- Razão: cada Xstation tem a sua plataforma, onde essa máquina coloca os PACK. Uma plataforma partilhada por várias Xstation não seria a plataforma de cada uma. O comando que encaminha para a plataforma tem de ser o da Xstation desse comando.

### E20
- Id: E20
- O que estava em aberto: a quantas Xstation se aplica um Xlex, em R18.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «aplica-se a uma ou mais Xstation, ou a um ou mais SERVEX, incluindo o SAV, ou uma combinação de Xstation e SERVEX».
- O que a frase fixa: três casos, não uma multiplicidade única. No caso das Xstation, uma ou mais. No caso «ou a um ou mais SERVEX», nenhuma Xstation. A combinação é R18 e R19 ao mesmo tempo, não uma classe nova.
- Número escolhido: 0..*
- Alternativa rejeitada: 1..*
- Razão: 1..* apagaria o Xlex que só autoriza SERVEX («ou a um ou mais SERVEX»; «enquanto existir um objeto Xlex válido que autorize essa operação»). A Xmiddle aplica o Xlex válido à Xstation e ao SERVEX envolvidos, incluindo a regra que nomeia serviços e nenhuma máquina. Um Xlex sem Xstation e sem SERVEX não está na frase; as duas multiplicidades, em separado, não desenham essa exclusão, e a nota afirma-a.

### E21
- Id: E21
- O que estava em aberto: quantos Xlex se aplicam a uma Xstation, em R18.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Uma Xstation que não tenha qualquer objeto Xlex válido definido não pode ser utilizada por nenhum SERVEX.»; «os objetos Xlex aplicáveis à Xstation».
- O que a frase fixa: zero é possível; mais do que um também, «objetos Xlex». Não escolhe entre 0..1 e 0..*.
- Número escolhido: 0..*
- Alternativa rejeitada: 1..*
- Razão: 1..* contradiz a Xstation sem Xlex válido, que a Xmiddle tem de distinguir porque essa máquina não pode ser usada por nenhum SERVEX. Vários objetos válidos têm de poder aplicar-se à mesma máquina.

### E22
- Id: E22
- O que estava em aberto: a quantos SERVEX se aplica um Xlex, em R19.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «aplica-se a uma ou mais Xstation, ou a um ou mais SERVEX, incluindo o SAV, ou uma combinação de Xstation e SERVEX».
- O que a frase fixa: no caso «a uma ou mais Xstation», o Xlex pode não nomear SERVEX. No caso dos SERVEX, um ou mais. Não há uma multiplicidade única.
- Número escolhido: 0..*
- Alternativa rejeitada: 1..*
- Razão: 1..* apagaria a regra que incide só sobre Xstation. A Xmiddle tem de aplicar essa regra sem lhe inventar um serviço, e de aplicar a regra que nomeia um ou mais SERVEX, incluindo o SAV.

### E23
- Id: E23
- O que estava em aberto: quantos Xlex se aplicam a um SERVEX, em R19.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Quando um SERVEX é registado numa Xmiddle»; «só podendo operar nessa jurisdição enquanto existir um objeto Xlex válido que autorize essa operação»; «um ou mais SERVEX».
- O que a frase fixa: operar exige um Xlex válido. Não fixa que o Xlex já exista no momento do registo. «Um ou mais» e objetos no plural afastam o teto 1.
- Número escolhido: 0..*
- Alternativa rejeitada: 1..*
- Razão: o SERVEX pode ser registado antes de existir o Xlex que o autoriza. A Xmiddle tem de conhecer o serviço ainda não autorizado e mais do que um Xlex que se lhe aplique.

### E24
- Id: E24
- O que estava em aberto: quantas Xstation têm a mesma LEX como jurisdição do local, em R20.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Cada Xstation é instalada num local físico pertencente a uma jurisdição LEX»; «permitir que cada jurisdição LEX estabeleça regras aplicáveis às Xstation e aos SERVEX».
- O que a frase fixa: o extremo LEX é 1. Não fixa quantas Xstation desta Xmiddle estão nessa jurisdição.
- Número escolhido: 0..*
- Alternativa rejeitada: 1..*
- Razão: uma LEX entra também como autora de um Xlex que autoriza um SERVEX, e essa jurisdição pode não ter Xstation registada nesta Xmiddle. 1..* obrigaria toda a LEX autora de uma regra a ser o local de uma máquina daqui. A Xmiddle regista a jurisdição de cada máquina, exatamente uma, e ainda a LEX que só autorizou serviços. As regras «às Xstation», no plural, afastam o teto 1.

### E25
- Id: E25
- O que estava em aberto: a quantas Xstation se dirige um Xoperation-plan, em R21.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «para planear de forma otimizada o seu uso da máquina em causa»; «dirige-se a uma Xstation e é criada a partir de um Xoperation-plan».
- O que a frase fixa: «a máquina em causa» é singular. A missão que nasce do plano dirige-se a uma Xstation. A frase da missão não é, por si, o extremo do plano.
- Número escolhido: 1
- Alternativa rejeitada: 1..*
- Razão: ao informar os serviços da criação do plano, a Xmiddle tem de saber qual é a máquina. Várias máquinas no mesmo plano não cabem em «a máquina em causa». Um plano sem máquina não diria aos serviços que máquina vão usar.

### E26
- Id: E26
- O que estava em aberto: quantos Xoperation-plan tem uma Xstation, em R21.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «o Xmiddle-smart pode criar planos Xoperation-plan»; «bem como do ciclo de vida de cada Xoperation-plan».
- O que a frase fixa: a criação é possível, não obrigatória no momento do registo da máquina. O registo é o de cada plano, logo mais do que um ao longo do tempo.
- Número escolhido: 0..*
- Alternativa rejeitada: 1..*
- Razão: a Xstation é registada antes de o Xmiddle-smart criar um plano. A Xmiddle guarda a máquina sem plano e, depois, o ciclo de vida de cada plano que criar para ela.

### E27
- Id: E27
- O que estava em aberto: quantas Xoperation-team recebem um Xoperation-plan, em R22.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Uma missão é atribuída a uma Xoperation-team ... e é criada a partir de um Xoperation-plan»; «Depois de receber um novo Xoperation-plan, o coordenador»; «planos Xoperation-plan para missões de equipas operacionais Xoperation-team».
- O que a frase fixa: a missão é atribuída a uma equipa e o coordenador dessa equipa recebe o plano. Não fixa o extremo como número UML à parte da missão, que não é classe.
- Número escolhido: 1
- Alternativa rejeitada: 1..*
- Razão: a Xmiddle tem de saber que equipa recebe o plano que criou. O texto atribui a missão a uma equipa e não descreve o mesmo plano como recebido por várias. Um plano sem equipa não teria coordenador a quem o entregar.

### E28
- Id: E28
- O que estava em aberto: quantos Xoperation-plan recebe uma Xoperation-team, em R22.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Depois de receber um novo Xoperation-plan»; «do ciclo de vida de cada Xoperation-plan»; «Missão ... para executar um ou mais planos compatíveis».
- O que a frase fixa: chega um plano novo e o registo é o de cada plano. O «um ou mais» é da missão, que não é classe deste diagrama; não fixa um mínimo de planos já no registo da equipa.
- Número escolhido: 0..*
- Alternativa rejeitada: 1..*
- Razão: a equipa é registada, com Xstation e base, antes de existir um plano para ela. A Xmiddle guarda a equipa sem plano e depois cada plano novo. 0..* não contradiz o «um ou mais planos» da missão, porque a missão não está no diagrama.

# Dúvidas

Nenhuma em aberto. As que estavam abertas fecham-se assim.

### D1 Aplicabilidade do Xlex a Xstation e a SERVEX
- Resolvida. Duas associações, R18 e R19. A combinação é as duas ao mesmo tempo. Não se cria classe. Extremos em E20, E21, E22 e E23. Um Xlex tem pelo menos uma Xstation ou um SERVEX; a nota afirma o que as multiplicidades, em separado, não desenham.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «aplica-se a uma ou mais Xstation, ou a um ou mais SERVEX, incluindo o SAV, ou uma combinação de Xstation e SERVEX»; «Uma Xstation que não tenha qualquer objeto Xlex válido definido não pode ser utilizada por nenhum SERVEX.»

### D2 LEX do local da Xstation
- Resolvida. Entra R20, para além de R2 e de R18. A LEX é a jurisdição do local da Xstation já registada. O extremo LEX é 1. O extremo Xstation está em E24.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Cada Xstation é instalada num local físico pertencente a uma jurisdição LEX»; «LEX – Uma entidade jurisdicional aplicável ao local onde uma Xstation se encontra instalada.»

### D3 Estados da Xstation
- Resolvida. Não se acrescenta atributo nem classe. Livre ou reservada em exclusivo é R9. Indisponibilidade e entrada ou saída de manutenção são eventos da Xstation já registada (R11, E7, E8).
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «da sua localização, capacidades e estados»; «uma Xstation pode estar indisponível (por exemplo, por estar desligada ou em manutenção) ou disponível»; «entre ou saia do estado de manutenção»

### D4 Missão, e a ligação do Xoperation-plan à Xoperation-team e à Xstation
- Resolvida. A missão não é classe: o registo nomeia o ciclo de vida de cada Xoperation-plan. O plano é o da Xstation já registada (R21, E25, E26) e o que a equipa já registada recebe (R22, E27, E28).
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Uma missão é atribuída a uma Xoperation-team, dirige-se a uma Xstation e é criada a partir de um Xoperation-plan»; «Missão Unidade de trabalho operacional atribuída a uma Xoperation-team para executar um ou mais planos compatíveis»; «uso da máquina em causa»

### D5 Reconhecimento de um PACK como Encomenda de Serviço
- Resolvida. Não se cria associação PACK–SERVEX. O reconhecimento é o significado do comando: o SERVEX desse comando é R13 e a PACK desse comando é R14. A Encomenda de Serviço fica no SERVEX (F5).
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «a Xmiddle deve responder com um comando para encaminhar para um compartimento Xstation-safe concreto (significando que há um SERVEX que reconheceu esse PACK como Encomenda de Serviço) ou para a plataforma Xstation-pick (significando que nenhum SERVEX a reconheceu como Encomenda de Serviço)»

### D6 Onde está cada PACK, e a PACK vazia ainda não disponibilizada
- Resolvida. Não se cria associação PACK–Xstation. As quantidades de PACK vazias ficam em C1. A recolha e o fornecimento são tipos de ação (R7, R6). A PACK que a Xmiddle distingue é a do comando (R14).
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «A gestão das embalagens PACK vazias é da responsabilidade do XSYS»; «uma PACK vazia recebida para reutilização não é imediatamente disponibilizada, tendo de ser recolhida»

### D8 Protocolo de teste definido pelo OWNER
- Resolvida. O protocolo não entra (F28): é execução do Xmiddle-smart (F2). O período de teste fecha-se em D12.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Estes testes seguem um protocolo comum definido por cada OWNER para todas as suas Xstation; durante os testes não se aplicam regras Xlex.»

### D9 Locus do evento fora da Xstation e do SERVEX
- Resolvida. A Xmiddle não é classe. A Xoperation sai (F26), logo não há extremo para «operação da Xoperation». O evento na Xmiddle, ou numa operação da Xoperation, fica com Xstation 0 e SERVEX 0 (E5, E7). Os locus ligados a ocorrências já registadas são a Xstation (R11) e o SERVEX (R10).
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «Um evento representa a ocorrência de um facto relevante numa Xstation, na Xmiddle, num SERVEX ou numa operação da Xoperation.»

### D10 Extremos da mensagem
- Resolvida. A Mensagem sai (F27). Nenhuma frase diz de que Xstation, SERVEX, evento ou comando já registados a mensagem é.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «regista todos os eventos, comandos e mensagens trocados através da Xmiddle»

### D11 Ligação da Xoperation à Xoperation-base e à Xoperation-team
- Resolvida. A Xoperation sai (F26). Nenhuma frase diz de que equipa, base, plano ou Xstation já registados a Xoperation é. R3 liga a equipa à base.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «mantém o registo de cada Xoperation, Xoperation-base, Xoperation-team»; «Xoperation Estrutura operacional responsável pelas missões necessárias ao funcionamento do XSYS.»

### D12 Xstation em teste
- Resolvida. O período é um evento dessa Xstation (R11). Durante ele não se aplicam regras Xlex. Não se cria classe nem atributo. O protocolo fica em F28.
- Frase: AMS2026_PRJ-eXange_1_UoD-V02.pdf — «durante os testes não se aplicam regras Xlex»

# Nota

Âmbito: informação de uma Xmiddle sobre as Xstation que regista, os OWNER, os SERVEX autorizados, as LEX e os Xlex que se lhes aplicam, a jurisdição do local de cada Xstation, as bases e as equipas com os planos que a equipa recebe e a Xstation a que o plano se dirige, as ações desses planos, as PACK que um comando tem de referir, os compartimentos concretos e a plataforma Xstation-pick que um comando de encaminhamento nomeia, e os eventos e comandos que troca. O Xlex fica black-box quanto à técnica das regras. A Xmiddle não é classe deste diagrama.

Pressupostos: cada Xstation deste modelo está registada nesta Xmiddle («numa única Xmiddle»); outras Xmiddle não se representam (F15). Uma Xstation sem Xlex válido não pode ser usada por nenhum SERVEX. Um Xlex tem pelo menos uma Xstation (R18) ou um SERVEX (R19); as multiplicidades de cada associação, em separado, não impõem esta exclusão. Um comando de encaminhamento nomeia um compartimento (R15) ou a plataforma (R16), não os dois. Durante os testes de uma Xstation não se aplicam regras Xlex; esse período é um evento da Xstation (R11) e o protocolo não entra (F28). Entre os SERVEX, apenas o SAV pode utilizar as Xoperation-team; o SERVplan não entra (F6). A missão não é conceito: o Xoperation-plan liga-se à equipa (R22) e à Xstation (R21). Navegabilidade por especificar.

Escolhas que o texto não fixava: E1 R2 Xlex 0..*, rejeitado 1..*. E2 R4 equipa 0..*, rejeitado 1. E3 R5 plano 1, rejeitado 1..*; a agregação mantém-se. E4 R9 Xstation 0..*, rejeitado 1. E5 R10 SERVEX 0..1, rejeitado 1. E6 R10 evento 0..*, rejeitado 1..*. E7 R11 Xstation 0..1, rejeitado 1. E8 R11 evento 0..*, rejeitado 1..*. E9 R12 Xstation 1, rejeitado 0..1. E10 R12 comando 0..*, rejeitado 1..*. E11 R13 SERVEX 0..1, rejeitado 1. E12 R13 comando 0..*, rejeitado 1..*. E13 R14 PACK 0..1, rejeitado 1. E14 R14 comando 1..*, rejeitado 1. E15 R15 compartimento 0..1, rejeitado 1. E16 R15 comando 1..*, rejeitado 0..*. E17 R16 plataforma 0..1, rejeitado 1. E18 R16 comando 0..*, rejeitado 1..*. E19 R17 Xstation 1, rejeitado 1..*. E20 R18 Xstation 0..*, rejeitado 1..*. E21 R18 Xlex 0..*, rejeitado 1..*. E22 R19 SERVEX 0..*, rejeitado 1..*. E23 R19 Xlex 0..*, rejeitado 1..*. E24 R20 Xstation 0..*, rejeitado 1..*. E25 R21 Xstation 1, rejeitado 1..*. E26 R21 plano 0..*, rejeitado 1..*. E27 R22 equipa 1, rejeitado 1..*. E28 R22 plano 0..*, rejeitado 1..*. Estados e teste são eventos da Xstation, sem atributo e sem classe nova. A mensagem e a Xoperation saem. A missão não entra. Não há associação PACK–SERVEX nem PACK–Xstation. O protocolo não entra.

Omissões não evidentes: F1, F2, F3, F4, F5, F6, F7, F8, F9, F10, F11, F12, F14, F15, F16, F17, F18, F19, F20, F21, F23, F26, F27, F28.

Relação com as outras vistas: a coerência com o VP4-A e com os restantes viewpoints fica para uma passagem posterior.

Dúvidas em aberto: nenhuma.

# Nota de entrega

Âmbito: informação de uma Xmiddle sobre as Xstation que regista, os OWNER, os SERVEX autorizados, as jurisdições LEX e os Xlex, as bases e as equipas, os planos e as suas ações, as PACK que um comando refere, o compartimento ou a plataforma de encaminhamento, e os eventos e comandos trocados. A Xmiddle não é uma classe: o diagrama é a informação de uma só. O Xlex fica black-box quanto à técnica das regras.

Pressupostos: cada Xstation deste diagrama está registada nesta Xmiddle; outras Xmiddle não se representam. Um Xlex aplica-se a Xstation, a SERVEX ou a ambos, e não fica sem nenhum dos dois. Uma Xstation sem Xlex válido não pode ser usada por nenhum SERVEX. O comando de encaminhamento nomeia um compartimento ou a plataforma Xstation-pick. Durante os testes não se aplicam regras Xlex; esse período, tal como a indisponibilidade e a manutenção, distingue-se por eventos da Xstation, e a reserva exclusiva distingue livre de reservada. A missão não é conceito: o plano dirige-se a uma Xstation e é recebido por uma equipa. Entre os SERVEX, só o SAV utiliza as equipas. Navegabilidade por especificar.

Omissões não evidentes: os componentes internos da Xmiddle e a representação digital de cada Xstation; o utilizador, a Encomenda, a Encomenda de Serviço, o plano do SAV e a organização interna desse serviço; a mensagem, a estrutura operacional distinta das suas bases e equipas, e o protocolo de teste; os módulos locais da Xstation e o objeto ainda não aceite como PACK; outras Xmiddle, a entidade de governação, as pessoas e o veículo da equipa, e as interfaces de comunicação.

Relação com as outras vistas: a coerência com os casos de utilização da Xmiddle e com as restantes vistas fica para uma passagem posterior.

Questões em aberto: nenhuma.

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

Correção. Componentes encontrados: com a Xstation, Xstation–OWNER–SERVEX–Xoperation-team–Xoperation-base–Evento–Comando–PACK–Compartimento–Plataforma Xstation-pick; ilha Xlex–LEX; ilha Xoperation-plan–Ação–Fornecimento de PACK vazias–Recolha de PACK vazias–Manutenção preventiva; ilha Xoperation; ilha Mensagem. Entram R18 Xlex–Xstation, R19 Xlex–SERVEX, R20 Xstation–LEX, R21 Xoperation-plan–Xstation e R22 Xoperation-plan–Xoperation-team. Não sai relação. Saem de Dentro Xoperation e Mensagem. Depois fica um só componente, o da Xstation.
