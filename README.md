# Clone da Interface de Player da Netflix - Android

## 📝 Sobre o Projeto

Este é um projeto de estudo desenvolvido em Android nativo (Kotlin/XML) que recria visualmente a tela de reprodução de vídeo da Netflix. O objetivo principal foi praticar a construção de layouts complexos e responsivos utilizando `ConstraintLayout` e aplicar temas e estilos no Android.

A tela simula a interface que aparece ao assistir um episódio de uma série, incluindo:
-   Barra de aplicativo superior (Toolbar)
-   Informações sobre o título e episódio
-   Controles de interação (gostar, comentar, etc.)
-   Player de vídeo com barra de progresso (SeekBar)
-   Controles de reprodução (play, pause, avançar/retroceder)

---

## 🛠️ Tecnologias Utilizadas

Este projeto foi construído utilizando as seguintes tecnologias e conceitos:

-   **Linguagem:** XML para layouts
-   **Arquitetura de Layout:** `ConstraintLayout` para criar layouts flexíveis e responsivos.
    -   `Guideline` para alinhar elementos de forma proporcional.
    -   `Chain` para distribuir os controles de reprodução.
-   **Componentes de UI:**
    -   `MaterialToolbar`
    -   `ImageView`
    -   `TextView`
    -   `SeekBar`
-   **Estilização e Temas:**
    -   Uso de `themes.xml` e `colors.xml` para centralizar a identidade visual do app.
    -   Aplicação de `tint` em ícones (SVGs) para coloração dinâmica.
-   **Recursos:**
    -   Uso de `drawable` para armazenar ícones vetoriais (SVG) e imagens.

---

    
