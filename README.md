# Finanças

Controle de gastos pessoal com visual minimalista, feito para o celular e para o computador. Tudo em uma única página HTML, sem build.

## O que faz

- **Início:** previsão de quanto dos recebimentos do próximo mês (que pagam as faturas deste) já está comprometido com os gastos do mês, os gastos do mês com a comparação com o mês anterior e o total investido com a rentabilidade da carteira.
- **Recebimentos:** salário, freelas e outras entradas com a data em que entram; podem repetir todo mês.
- **Gastos:** lista do mês agrupada por dia, busca, categorias automáticas (aprende com as suas correções), edição, exclusão com desfazer.
- **Importar fatura:** PDF (inclusive com senha), Excel (.xlsx, .xls), CSV, OFX e foto ou print. Os gastos passam por uma revisão antes de salvar; repetidos e pagamentos da fatura vêm desmarcados.
- **Divisões:** divide gastos em partes iguais ou com valores diferentes, mostra quanto cada pessoa deve, marca como pago e copia um resumo para enviar.
- **Mensais:** parcelamentos (parcela atual, quanto falta, mês final), assinaturas e contas recorrentes encontradas automaticamente, que também podem ser divididas (cada nova cobrança já entra dividida), e previsão dos próximos 6 meses.
- **Carteira:** ações, FIIs, ETFs, BDRs, cripto e renda fixa (% do CDI, % da Selic, IPCA+, prefixado). Importa a planilha de posição da B3.

## Como os dados são tratados

- PDF, Excel, CSV e OFX são lidos no próprio navegador, sem enviar o arquivo para lugar nenhum.
- Foto ou print de fatura e de posição são lidos pelo Claude, e a página avisa isso antes.
- As cotações e as taxas (CDI, Selic, IPCA) são buscadas na internet pelo Claude; só os códigos dos ativos vão na busca. As cotações podem ter atraso, e a renda fixa é uma estimativa bruta por dia útil, sem imposto e sem feriados.
- Dentro do Claude, os dados ficam salvos na conta de quem usa, numa área privada. Fora do Claude, a página salva no `localStorage` do navegador.

## Como rodar

Abra o `index.html` num navegador. Fora do Claude, funcionam os gastos, a importação de arquivos, as divisões, os mensais e a carteira com taxas e cotações digitadas à mão. A leitura de imagens, a busca de cotações e o salvamento na nuvem dependem do ambiente de páginas do Claude.

## Tecnologias

HTML, CSS e JavaScript puros. [pdf.js](https://mozilla.github.io/pdf.js/) para PDF e [SheetJS](https://sheetjs.com/) para planilhas, carregados de CDN só quando são usados.
