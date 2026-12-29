# Bolsavê iOS — como compilar sem ter um Mac

Este projeto é um contêiner **Capacitor** (WebView nativa em Swift) que abre o mesmo app web
de produção usado pelo Android:

- URL carregada: `https://bolsave-app-production.up.railway.app/app`
- Bundle ID: `app.bolsave` · Nome: **Bolsavê** · Versão: **1.0.0** (build 1)
- Ícone e tela de abertura (splash) da logo v3 já estão dentro do projeto
  (`ios/App/App/Assets.xcassets`).
- O projeto usa **Swift Package Manager** (padrão do Capacitor atual) — não precisa de CocoaPods.

Como esta máquina é Linux, **a compilação final acontece num Mac na nuvem**. Duas rotas:

---

## Rota 1 — GitHub Actions (Mac do GitHub, grátis dentro da cota)

Pré-requisitos: este projeto num repositório GitHub (pode ser o mesmo `bolsave/bolsave-app`,
numa pasta separada, ou um repositório novo `bolsave-ios`).

1. Suba esta pasta (`project/`) para o repositório.
2. No GitHub: **Actions → "iOS build (validacao)" → Run workflow**.
   Esse fluxo (`.github/workflows/ios-build.yml`) compila o app **sem assinatura** num
   `macos-14` e serve para provar que o projeto compila. Ele **não** gera o app instalável.
3. Para o app de verdade (assinado), é preciso a conta Apple Developer (ver "Assinatura"
   abaixo) e um passo extra de archive + upload — o jeito mais simples é a Rota 2.

## Rota 2 — Codemagic (recomendada para o envio)

O Codemagic compila, assina e envia ao TestFlight/App Store Connect num fluxo só.

1. Criar conta gratuita em codemagic.io e conectar o repositório GitHub do projeto.
2. Criar um workflow **Capacitor** (ou "Other" apontando para esta pasta) com:
   - Node 20 · comandos: `npm install` e `npx cap sync ios`
   - Build iOS a partir de `ios/App/App.xcodeproj`, esquema `App`.
3. Em **Code signing**, conectar a conta Apple (App Store Connect) — o Codemagic busca/cria
   o certificado e o perfil de distribuição automaticamente quando a conta de desenvolvedor
   está ativa.
4. Ativar **Publish → App Store Connect** para o build cair no TestFlight após compilar.
5. O plano gratuito tem minutos mensais de Mac suficientes para os primeiros envios;
   planos pagos só se o uso crescer.

## Assinatura (o que só o Rafael pode fazer)

Nada disso é pago nesta fase de preparação. Quando for enviar:

1. **Apple Developer Program — US$ 99/ano**, pago pelo Rafael no cartão dele, em
   developer.apple.com, com o Apple ID dele. ⚠️ Conta de **pessoa física** mostra o nome
   dele ("Rafael Santos da Silva") como vendedor na App Store. Para aparecer uma empresa,
   seria conta de organização (exige CNPJ + número D-U-N-S) — decisão dele.
2. No App Store Connect, criar o app com o bundle ID `app.bolsave` e preencher a ficha
   (textos prontos em `../ficha-app-store.md`).
3. Certificado de distribuição + perfil: o Codemagic cria automaticamente (Rota 2). No
   GitHub Actions puro, seria preciso gerar o certificado num Mac uma vez e guardá-lo
   como secret — mais trabalhoso; por isso a Rota 2 é a recomendada para o envio.

## Depois de compilar

- **TestFlight é opcional** (a Apple não exige teste fechado como o Google): dá para ir
  direto para a revisão da loja, ou testar antes com até 10 mil pessoas por link
  (testadores externos passam por uma revisão rápida de beta, ~1 dia).
- A revisão da App Store costuma responder em 1–3 dias.

## O que NÃO fazer

- Não mudar a URL do servidor nem o bundle ID: são os mesmos do Android de propósito.
- Não gerar nova chave/certificado "por fora" sem registrar onde ficou guardado.
