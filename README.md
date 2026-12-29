# Finanças

Controle de gastos pessoal com visual minimalista, feito para o celular e para o computador. Tudo em uma única página HTML, sem build.

## O que faz

- **Início:** previsão de quanto dos recebimentos do próximo mês (que pagam as faturas deste) já está comprometido com os gastos do mês, os gastos do mês com a comparação com o mês anterior e o total investido com a rentabilidade da carteira.
- **Recebimentos:** salário, freelas e outras entradas com a data em que entram; podem repetir todo mês.
- **Gastos:** lista do mês agrupada por dia, busca, categorias automáticas (aprende com as suas correções), edição, exclusão com desfazer.
- **Importar fatura:** PDF (inclusive com senha), Excel (.xlsx, .xls), CSV, OFX e, só dentro do Claude, foto ou print. Os gastos passam por uma revisão antes de salvar; repetidos e pagamentos da fatura vêm desmarcados.
- **Divisões:** divide gastos em partes iguais ou com valores diferentes, mostra quanto cada pessoa deve, marca como pago e copia um resumo para enviar. Com o e-mail da pessoa cadastrado, ela entra no app com a própria conta e vê o que te deve.
- **Mensais:** parcelamentos (parcela atual, quanto falta, mês final), assinaturas e contas recorrentes encontradas automaticamente, que também podem ser divididas (cada nova cobrança já entra dividida), e previsão dos próximos 6 meses.
- **Conta:** login com e-mail e senha ou com Google, cada pessoa com os próprios dados. Dá para recuperar a senha, sair, excluir a conta, baixar ou restaurar uma cópia dos dados em arquivo e trazer para ela o que já estava salvo no navegador.
- **Carteira:** ações, FIIs, ETFs, BDRs, cripto e renda fixa (% do CDI, % da Selic, IPCA+, prefixado). Importa a planilha de posição da B3.

## Como os dados são tratados

- PDF, Excel, CSV e OFX são lidos no próprio navegador, sem enviar o arquivo para lugar nenhum.
- Foto ou print de fatura e de posição são lidos pelo Claude, e a página avisa isso antes.
- As cotações e as taxas (CDI, Selic, IPCA) são buscadas na internet pelo Claude; só os códigos dos ativos vão na busca. As cotações podem ter atraso, e a renda fixa é uma estimativa bruta por dia útil, sem imposto e sem feriados.
- Dentro do Claude, os dados ficam salvos na conta de quem usa, numa área privada. Fora do Claude, com o login configurado, eles ficam no Firestore (Firebase), e as regras em `firestore.rules` só deixam cada pessoa ler e gravar a própria conta. A exceção é a dívida compartilhada: quem tem o e-mail informado, e confirmado, lê a descrição, a data e a própria parte dos gastos pendentes. Sem login, a página salva no `localStorage` do navegador.

## Como rodar

Abra o `index.html` num navegador. Fora do Claude, funcionam os gastos, a importação de arquivos, as divisões, os mensais e a carteira com taxas e cotações digitadas à mão. A leitura de imagens e a busca de cotações dependem do ambiente de páginas do Claude.

## Como ativar o login

O login usa o Firebase e funciona no plano gratuito. A constante `FIREBASE` do `index.html` aponta para o projeto deste app; para usar o seu, troque os valores. Com `null`, a página abre sem login.

1. Crie um projeto em [console.firebase.google.com](https://console.firebase.google.com).
2. Em **Authentication**, ative os provedores **E-mail/senha** e **Google**.
3. Em **Firestore Database**, crie o banco no modo de produção (a região não pode ser trocada depois; `southamerica-east1` fica em São Paulo) e publique o conteúdo de `firestore.rules` na aba **Regras**. Sem essas regras o login não protege os dados.
4. Nas configurações do projeto, registre um app da Web e copie o `firebaseConfig` para a constante `FIREBASE` do `index.html`. Esses valores podem ficar públicos.
5. Em **Authentication > Configurações > Domínios autorizados**, inclua o domínio em que a página está publicada.

O `firebase.json` já deixa tudo pronto para publicar no Firebase Hosting com `firebase deploy`.

## Planos

A conta gratuita tem gastos e recebimentos digitados à mão, a previsão do mês, as divisões (com a dívida visível para quem deve) e a cópia dos dados. O Premium acrescenta importar faturas, Mensais e Carteira. O que já foi cadastrado continua visível e editável quando o Premium acaba.

Para liberar o Premium, crie no console do Firestore um documento na coleção `premium` com o e-mail da conta, em minúsculas, como ID. O campo opcional `ate` (timestamp) define quando o acesso termina. Os pedidos feitos pelo app ficam na coleção `pedidos`.

As regras do Firestore recusam recorrentes e investimentos novos fora do Premium. O limite da importação vale só na tela, porque ela grava gastos comuns.

## Tecnologias

HTML, CSS e JavaScript puros. [pdf.js](https://mozilla.github.io/pdf.js/) para PDF e [SheetJS](https://sheetjs.com/) para planilhas, carregados de CDN só quando são usados. [Firebase](https://firebase.google.com/) para login e dados na nuvem fora do Claude.
