# 🎱 BINGO PRO — Painel de Sorteio & Atendimento ao Vivo

Uma aplicação web completa e moderna de **Bingo (1 a 75)** construída em **HTML5, CSS3 (Tailwind CSS) e JavaScript puro** em um único arquivo (`index.html`), sem necessidade de backend ou banco de dados.

Ideal para eventos, confraternizações, igrejas, escolas e transmissões ao vivo, contando com **chamada por voz estilo painel de atendimento** (hospitais/bancos), **sincronização em tempo real com smartphones via QR Code** e **gestão completa de rodadas e ganhadores**.

---

## ✨ Funcionalidades Principais

* **🎲 Sorteio Completo (1 a 75):**
  * **Sorteio Aleatório:** Com animação de destaque e atalho rápido pela tecla `Espaço`.
  * **Sorteio Manual:** Clique direto nos números do tabuleiro geral (1 a 75) ou digite a pedra retirada de um globo físico.
  * **Modo Automático:** Sorteio contínuo com intervalo configurável (em segundos) e barra de progresso visual.
* **🎙️ Áudio Estilo Painel de Atendimento:**
  * **Campainha Eletrônica:** Som *ding-dong* hospitalar/bancário (2 tons suaves) ou campainha tripla gerados via **Web Audio API**.
  * **Locução em Português (`pt-BR`):** Narração automática da letra e do número sorteado via **Web Speech API**, com escolha de vozes, estilo de frase e velocidade.
* **📱 Acompanhamento ao Vivo nos Smartphones (QR Code + WebRTC):**
  * Gera automaticamente uma sala (`BINGO-XXXX`) com **QR Code** e link direto.
  * Os jogadores apontam a câmera do celular e acompanham em tempo real a bola atual, as últimas 5 chamadas, o tabuleiro de conferência com filtro por coluna (`B-I-N-G-O`), alertas de ganhadores e áudio opcional no próprio aparelho — tudo via **PeerJS (WebRTC Peer-to-Peer)**.
* **🏆 Gestão de Rodadas e Histórico:**
  * Registro dos ganhadores do **Prêmio Principal** e **Prêmio de Consolação**, além de observações da rodada.
  * Salvamento automático no navegador (`localStorage`) com histórico expansível de todas as bolas chamadas e exportação em **JSON** e **CSV** (compatível com Excel).

---

## 🚀 Como Usar

### 1. Modo Apresentador (Telão / Computador)
1. Acesse a página publicada (via GitHub Pages ou servidor local).
2. Clique em **Sortear Aleatório** (ou pressione `Espaço`), ative o modo **Auto** ou clique diretamente nos números do tabuleiro para lançamento manual.
3. Ao final da rodada, preencha os nomes na aba **Ganhadores** e clique em **Encerrar e Salvar Rodada**.

### 2. Modo Jogador (Smartphones)
1. No painel do apresentador, clique no botão **Compartilhar Sala**.
2. Peça para os participantes lerem o **QR Code** com a câmera do celular ou acessarem o link gerado (`?sala=BINGO-XXXX`).
3. O celular abrirá automaticamente a interface mobile sincronizada em tempo real.

---

## 🛠️ Tecnologias Utilizadas

* **HTML5 & JavaScript (ES6+)** — Arquitetura *single-file* sem dependências de build.
* **Tailwind CSS (via CDN)** — Interface responsiva de alto contraste em modo escuro.
* **Web Speech API & Web Audio API** — Síntese de voz nativa e geração de campainha eletrônica.
* **PeerJS (WebRTC)** — Comunicação direta em tempo real entre o navegador do apresentador e os celulares.
* **QRCode.js** — Geração instantânea do QR Code da sala.

---

## 🌐 Como Hospedar Gratuitamente no GitHub Pages

1. Faça upload do arquivo `index.html` na raiz do seu repositório no GitHub.
2. Vá em **Settings** → **Pages**.
3. Em **Build and deployment** → **Branch**, selecione `main` e a pasta `/ (root)`, depois clique em **Save**.
4. Aguarde alguns instantes e acesse o endereço público `https://seu-usuario.github.io/nome-do-repositorio/`.

---

## 📄 Licença

Este projeto é de uso livre para fins recreativos, comunitários e educacionais.