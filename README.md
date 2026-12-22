# Redesign Detran-AL · estudo de caso de UX/UI

> **Projeto conceitual e não oficial.** Exercício de UX feito por Lucas Honório para portfólio.
> Não tem vínculo com o Detran-AL nem com o Governo de Alagoas. Os dados que aparecem nas telas são fictícios.

**Protótipo no Figma:** https://www.figma.com/design/N6ZzrnTeH0xgkDufw7qkE3/NOVO-DETRAN

![Página inicial do redesign](telas/depois/00-pagina-inicial.png)

## O problema

No site atual do Detran-AL, quem chega precisa saber em que menu está o serviço que procura.
Uma tarefa comum, como renovar a CNH ou agendar uma vistoria, passa por várias páginas
com muito texto, formulários longos e pouca indicação de quanto falta para terminar.

## A abordagem

Em vez de partir dos menus, o redesign parte da **situação da pessoa**. Foram criadas três personas,
e cada uma tem um fluxo completo desenhado, com o "antes" (site atual) ao lado do "depois".

| Persona | Situação | Fluxo redesenhado |
|---|---|---|
| **Patrícia** | Comprou um carro usado | Transferência e agendamento de vistoria (desktop) |
| **José** | Precisa renovar a CNH | Renovação em 4 etapas, com pagamento (desktop) |
| **Rafael** | Vai tirar a 1ª CNH | Acompanhamento das etapas e agendamento de exames (celular) |

## Principais decisões

- **Busca e atalhos por situação na página inicial.** "O que você precisa resolver no Detran hoje?",
  com atalhos para "Vou tirar minha 1ª CNH", "Comprei ou vendi um veículo" e "Preciso renovar minha CNH".
- **Selos em cada serviço** ("100% online", "Etapa presencial", "Login gov.br"), para a pessoa saber
  antes de começar se vai precisar sair de casa.
- **Etapas visíveis** em todos os fluxos (ex.: "Etapa 1 de 4 · Seus dados"), com Voltar e Continuar fixos.
- **Menos digitação.** Na renovação da CNH, os dados vêm da conta gov.br: antes eram 8 campos para
  preencher, agora a pessoa só confirma o CEP.
- **Custos claros.** Na 1ª CNH, um quadro "Quanto vou gastar?" soma taxas, exames e aulas.
- **Segurança para o cidadão.** Um bloco para validar boletos e o aviso de que o Detran não cobra por WhatsApp ou SMS.
- **Acessibilidade.** Alto contraste, ajuste de fonte (A− / A+), Libras e link "Ir para o conteúdo" no topo de todas as páginas.
- **Mobile first no fluxo do Rafael.** Uma linha do tempo com progresso ("2 de 6 concluídas") e o botão da próxima ação sempre à vista.

## Antes e depois

### José · renovar a CNH

**Antes:** procedimentos → passo 1 → passo 2 (oito campos) → passo 4 (perguntas) → passo 5

![Site atual · renovação da CNH](telas/antes/jose-antes-sequencia.png)

**Depois:** início → seus dados → perguntas → revisão → pagamento

| | |
|---|---|
| ![](telas/depois/jose-1-renovar-inicio.png) | ![](telas/depois/jose-2-seus-dados.png) |
| ![](telas/depois/jose-3-perguntas.png) | ![](telas/depois/jose-4-revisao.png) |
| ![](telas/depois/jose-5-pagamento.png) | |

### Patrícia · comprou um carro usado

**Antes:** serviços de veículos → transferência → transferência digital → agendamentos → vistoria → lista de motivos → ATPV-e → meus veículos

![Site atual · fluxo da Patrícia](telas/antes/patricia-antes-sequencia.png)

**Depois:** comprei ou vendi → motivo da vistoria → dados do veículo → posto e horário → vistoria agendada

| | |
|---|---|
| ![](telas/depois/patricia-1-comprei-ou-vendi.png) | ![](telas/depois/patricia-2-vistoria-motivo.png) |
| ![](telas/depois/patricia-3-vistoria-dados-veiculo.png) | ![](telas/depois/patricia-4-vistoria-posto-horario.png) |
| ![](telas/depois/patricia-5-vistoria-agendada.png) | |

### Rafael · primeira CNH no celular

**Antes:** página inicial → serviços de habilitação → agendar exames

![Site atual · fluxo do Rafael](telas/antes/rafael-antes-sequencia.png)

**Depois:**

![Fluxo do Rafael no celular](telas/depois/rafael-fluxo-mobile.png)

## Ferramentas

Figma (componentes, auto layout e protótipo navegável).

## Autor

**Lucas Honório** · [GitHub](https://github.com/lucashon) · [Portfólio](https://lucashonorio.vercel.app)
