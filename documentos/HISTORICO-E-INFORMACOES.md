# Historico e Informacoes - Pagina Upsell RII

## Projeto

Nome do projeto: Pagina Upsell RII dev

Objetivo: adaptar uma pagina de upsell validada para o produto Revisao Estrategica de Implementacao do Regulamento Interno, preservando a estrutura visual e narrativa da pagina de referencia.

Pagina principal: `index.html`

## Arquivos de origem analisados

- Pagina de referencia: `C:\Users\1trai\OneDrive\Documentos\Pagina Upsell RII\pagina de referencia\landing-page-upsell-refinada-final-local.html`
- Copy oficial: `C:\Users\1trai\OneDrive\Documentos\Pagina Upsell RII\documentos\Página de Upsell - RII.pdf`

## Fase de planejamento executada

Antes da implementacao, foi feito o mapeamento entre a pagina de referencia e a nova copy oficial.

Conclusao do mapeamento: a estrutura da pagina de referencia era altamente compativel com a nova copy, porque ambas seguem a mesma logica de upsell:

1. Retencao da compra.
2. Promessa principal.
3. Oferta imediata.
4. Justificativa da revisao.
5. Identificacao com dores do comprador.
6. Entregaveis.
7. Funcionamento.
8. Escopo e limites.
9. Justificativa de valor.
10. Oferta final.
11. Garantia.
12. CTA final.

## Principais decisoes

- Usar o HTML de referencia como base estrutural principal.
- Preservar o Design System escuro com dourado, cards, botoes, divisores, tipografia, stepper, garantia e rodape.
- Adaptar a narrativa de Contrato de Prestacao de Servicos para Regulamento Interno Inteligente.
- Remover referencias a prestador, PJ, MEI, assinatura, termo aditivo, distrato e escopo de servico.
- Manter os botoes sem redirecionamento por enquanto, conforme orientacao posterior.
- Substituir o mockup especifico de contrato por um mockup visual generico de Regulamento Interno para evitar conflito visual.
- Reutilizar assets locais existentes do projeto CPS apenas para preservar identidade visual onde nao havia assets dentro da pasta RII.

## Conteudo aplicado

Produto base:

- Regulamento Interno Inteligente.

Upsell:

- Revisao Estrategica de Implementacao do Regulamento Interno.

CTA principal:

- SIM, QUERO A REVISAO ESTRATEGICA

Preco:

- 12x de R$ 124,75
- ou R$ 1.497 a vista

Garantia:

- 7 dias para solicitar reembolso, desde que o regulamento ainda nao tenha sido enviado para analise.

Prazo:

- Ate 60 dias apos a compra para preencher e enviar o documento.

## Alteracoes implementadas

- Atualizacao do titulo da pagina para Revisao Estrategica do Regulamento Interno.
- Atualizacao do banner de urgencia.
- Atualizacao do stepper de compra.
- Atualizacao da hero section com promessa voltada para apresentacao do regulamento a equipe.
- Atualizacao da oferta imediata.
- Reescrita da justificativa da revisao com base nas duvidas oficiais da copy.
- Atualizacao dos cards de identificacao.
- Atualizacao dos entregaveis:
  - Revisao humana do regulamento.
  - Mapa de Ajustes Prioritarios.
  - Orientacao de implementacao.
  - Encontro online de ate 1 hora.
  - Analise de pontos sensiveis.
  - Prazo de ate 60 dias.
- Atualizacao da secao Como funciona.
- Atualizacao das listas de Incluso e Importante.
- Atualizacao da justificativa de valor.
- Atualizacao do bloco final de preco.
- Atualizacao da garantia.
- Atualizacao do CTA compacto final.
- Atualizacao do footer e da barra de recusa.

## Validacoes realizadas

- Confirmado que o HTML possui tags principais balanceadas:
  - `section`
  - `div`
  - `button`
- Confirmado que os assets locais referenciados existem.
- Confirmado que nao ha mais referencias residuais ao produto anterior, exceto dados legais do rodape quando aplicavel.
- Confirmado que o servidor local respondeu com status `200`.
- Confirmado que o placeholder de parcela foi removido e substituido por `12x de R$ 124,75`.
- Confirmado que os botoes continuam sem URL de checkout ou redirecionamento.

## Observacoes pendentes

- Inserir URL real de checkout quando a pagina for publicada para venda.
- Inserir video real caso exista material aprovado.
- Validar se o parcelamento de `12x de R$ 124,75` deve considerar juros, taxas da plataforma ou regra comercial diferente.
- Revisar visualmente a pagina final em mobile e desktop antes de uma publicacao definitiva.

## Historico resumido do chat

1. O usuario solicitou que a nova pagina nao fosse implementada imediatamente.
2. Foi feita a analise da pagina de referencia e do PDF da copy oficial.
3. Foi apresentado um plano completo de adaptacao com resumo executivo, mapeamento de secoes, componentes, conteudo, pontos de atencao e riscos.
4. Apos o plano, a pagina foi implementada em `outputs\upsell-rii-site`.
5. A pagina foi validada estruturalmente.
6. O usuario questionou a ausencia de publicacao no Sites.
7. Foi explicado que a pagina local estava pronta, mas faltavam dados comerciais para publicacao final.
8. O usuario pediu para calcular e inserir o valor da parcela.
9. Foi calculado `R$ 1.497 / 12 = R$ 124,75` e aplicado no bloco de preco.
10. O usuario informou que por enquanto nao seriam adicionados redirecionamentos nos botoes e links.
11. O usuario solicitou mover o projeto para a pasta `Pagina Upsell RII dev` e criar este documento Markdown com informacoes e historico.

## Estado atual

O projeto esta pronto como pagina estatica local, com a pagina principal em `index.html`, assets na pasta `assets` e este documento de historico na raiz do projeto.
