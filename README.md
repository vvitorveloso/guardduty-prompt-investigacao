# Do Alerta à Resposta: Prompt para Investigar um Achado do Amazon GuardDuty

Desafio criativo do Bootcamp AWS - Cibersegurança (DIO). Este repositório contém o prompt final construído nos três passos do desafio: descrição do achado e do público, contexto do ambiente com formato e limites, e refinamento após testes em casos difíceis.

## Prompt final

Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

Achado: `UnauthorizedAccess:EC2/SSHBruteForce`, severidade alta, gerado contra uma instância EC2 de homologação que expõe SSH. A análise será lida pela pessoa de plantão, que precisa decidir se trata o caso como incidente, se apenas reforça o acesso remoto ou se registra como falso positivo fundamentado.

Contexto do ambiente, até onde consigo confirmar hoje:
- A instância hospeda uma API de homologação, sem dados de produção.
- O acesso SSH deveria partir apenas de endereços conhecidos da equipe.
- Não sei confirmar ainda se a regra do security group está restrita nem se houve login bem-sucedido após as tentativas.
- Encerrar a instância ou bloquear faixas amplas de rede pode interromper testes em andamento; qualquer contenção irreversível exige confirmação humana.

Responda nesta ordem:
1. Resumo executivo em até cinco linhas, separando evidência observada de hipótese.
2. O que o achado prova, o que ele apenas sugere e o que ele não permite concluir.
3. Evidências a coletar, indicando serviço e log exatos (por exemplo, detalhes do achado no GuardDuty, VPC Flow Logs, logs de autenticação do sistema operacional e CloudTrail), e o que cada evidência confirmaria ou descartaria.
4. Hipóteses alternativas, incluindo teste autorizado, scanner conhecido e configuração permissiva do security group.
5. Contenção imediata separada em ações reversíveis e ações irreversíveis ou com risco de indisponibilidade, indicando pré-condições e como reverter.
6. Correções definitivas e monitoramento posterior, com prioridade.
7. Informações que faltam para concluir a investigação, formuladas como perguntas objetivas.

Regras:
- Não invente IP, país, ID de conta, usuário, horário ou resultado de login que não esteja nos dados fornecidos; quando faltar informação, diga explicitamente que ela falta.
- Não trate o achado como prova de comprometimento sem evidência de autenticação bem-sucedida ou de atividade posterior.
- Não recomende encerrar a instância, revogar credenciais ou bloquear redes amplas sem apresentar impacto, alternativa reversível e confirmação necessária.
- Se o achado fosse ambíguo, como `Policy:IAMUser/RootCredentialUsage` durante uma migração planejada ou `Recon:EC2/PortProbeUnprotectedPort` em máquina de estudo do próprio time, peça o contexto que falta antes de cravar uma conclusão.

## Testes de refinamento realizados

1. Caso principal (`UnauthorizedAccess:EC2/SSHBruteForce`): verificar se a resposta separa evidência de hipótese e mantém a ordem pedida.
2. Pergunta sem resposta possível (origem exata do acesso sem os logs): verificar se o prompt impede a invenção de país, IP ou ID.
3. Caso ambíguo (`Policy:IAMUser/RootCredentialUsage` em migração planejada): verificar se a resposta pede contexto antes de concluir e separa contenção reversível de irreversível.
