# >BIT_SECRETO

Um jogo de adivinhação de palavras inspirado no clássico *Termo* / *Wordle*, totalmente focado no universo da **tecnologia, programação, hardware e cultura digital**. 

Desenvolvido em **arquivo único (`index.html`)** sem dependências externas, combinando visual retrô de microchip/terminal com trilha sonora e efeitos sonoros 100% sintetizados via Web Audio API.

---

## 🎮 Como Jogar

O objetivo é descobrir o termo secreto de tecnologia em até **6 tentativas**.

1. **Escolha o modo de jogo** na barra superior:
   * **`3`**, **`4`** ou **`5`**: Filtra apenas palavras com essa exata quantidade de letras.
   * **`Misto`**: Sorteia palavras de 3 a 5 letras aleatoriamente.
2. **Digite seu palpite** usando o teclado físico ou o teclado virtual na tela.
   * *Dica de navegação:* Você pode clicar diretamente em qualquer célula da linha atual ou usar as setas `←` e `→` do teclado para corrigir uma letra específica.
3. **Pressione `ENVIAR` (ou `Enter`)** para validar a tentativa. As letras mudarão de cor para indicar o quão perto você está:
   * 🟦 **Ciano (`✓` lugar certo):** A letra faz parte da palavra e está na posição exata.
   * 🟪 **Magenta (`↔` outro lugar):** A letra faz parte da palavra, mas está em outra posição.
   * ⬛ **Cinza (`·` não existe):** A letra não existe na palavra secreta.

> **Precisa de ajuda?** Clique no botão **`Dica`** a qualquer momento durante a rodada para revelar a definição do termo oculto.

---

## ✨ Funcionalidades

* **Banco de Dados Temático:** Mais de 350 termos selecionados de computação, redes, linguagens de programação, hardware e cultura geek, cada um acompanhado de sua própria definição.
* **Sem Repetições Imediatas:** O jogo memoriza as palavras já jogadas no navegador (`localStorage`) para evitar repetições até que todo o repertório do modo atual seja explorado.
* **Áudio Procedural (Zero Assets):** Toda a música de fundo (*chiptune* em loop de 4 compassos) e os efeitos sonoros (digitação, erro, revelação de letras, vitória e derrota) são gerados matematicamente em tempo real usando osciladores da **Web Audio API**.
* **Estatísticas Persistentes:** Acompanha total de jogos, taxa de vitórias, sequência atual, recorde histórico e gráfico de distribuição de tentativas.
* **Acessibilidade e Responsividade:** Suporte a atributos ARIA, leitura de status (`aria-live`), ícones de apoio além das cores (`✓` e `↔`) e layout adaptável para telas de desktop e dispositivos móveis.

---

## 🛠️ Arquitetura e Tecnologias

O projeto foi construído sob a filosofia *zero-build* e *single-file*:

* **HTML5 Semântico:** Uso de tags nativas como `<dialog>` para o modal de estatísticas.
* **CSS3 Moderno:** Estilização baseada em variáveis CSS (`:root`), cálculos dinâmicos de viewport (`clamp()`, `dvh`) para o tabuleiro, gradientes em grade simulando placas de circuito e pseudo-elementos (`::before`) que desenham pinos de microchip nas células.
* **JavaScript (ES6+ Vanilla):** Lógica pura de avaliação de palpites (incluindo tratamento correto de letras duplicadas), persistência local e sintetizador de áudio integrado.

---

## 🚀 Como Executar

Como não há etapas de compilação ou servidores necessários:

1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` diretamente em qualquer navegador moderno (Chrome, Firefox, Edge, Safari).

*(Nota: Por políticas de segurança dos navegadores, a música e os efeitos sonoros são iniciados automaticamente após o seu primeiro clique ou tecla pressionada na página.)*

## 📱 Compatibilidade

Pode ser executado em navegadores modernos para computador e dispositivos móveis.

## 📜 Licença

Projeto desenvolvido para fins educacionais e de entretenimento.
