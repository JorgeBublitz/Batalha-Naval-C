<div align="center">
  <img src="./assets/banner.svg" alt="Jogo do Caderno — Batalha Naval em C" width="100%" />
</div>

<div align="center">

<h1>Jogo do Caderno — Batalha Naval em C</h1>

<p>
  <strong>Jogo clássico de Batalha Naval para terminal em C com modos solo, 2 jogadores e tabuleiros personalizados</strong>
</p>

<p>
  <img src="https://img.shields.io/badge/Language-C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C" />
  <img src="https://img.shields.io/badge/Compiler-GCC_%2F_MinGW-00599C?style=flat-square" alt="GCC" />
  <img src="https://img.shields.io/badge/Interface-Terminal_ANSI-222222?style=flat-square" alt="Terminal ANSI" />
  <img src="https://img.shields.io/badge/Modos-Solo_%7C_2P_%7C_Custom-10B981?style=flat-square" alt="Modos de Jogo" />
</p>

<p>
  <a href="#visão-geral">Visão Geral</a> ·
  <a href="#funcionalidades">Funcionalidades</a> ·
  <a href="#arquitetura--estrutura">Arquitetura</a> ·
  <a href="#como-rodar">Como Rodar</a>
</p>

</div>

---

## Visão Geral

O **Jogo do Caderno — Batalha Naval em C** é um jogo interativo de linha de comando desenvolvido em **C puro** como projeto acadêmico em grupo (**Grupo do Caderno**) na disciplina de Programação (Prof. Leonardo Angelo Virginio de Souto). O projeto exercita manipulação de matrizes bidimensionais, passagem por referência com ponteiros, geração pseudoaleatória sem colisão, validação de entradas do usuário e renderização colorida via códigos de escape ANSI.

---

## Funcionalidades

- **Modo Um Jogador (5×5):** sorteia automaticamente 3 navios sem sobreposição (`iniciaNaviosSozinho`) e contabiliza tentativas até o afundamento completo.
- **Modo Dois Jogadores (5×5):** cada jogador posiciona seus 3 navios manualmente e alterna disparos contra o adversário, com placar dinâmico (início em 100 pontos, `+100` por acerto e `-20` por erro).
- **Modo Personalizado:** permite configurar dimensões customizadas de linhas e colunas — de `2×2` até `15×15` no modo solo (`TAM_MAX_PERSONALIZADO`) e até `10×10` no modo para dois jogadores (`TAM_MAX_PERSONALIZADO_MULT`).
- **Interface visual em terminal ANSI:** renderiza água (`~` azul), erro (`*` vermelho), acerto (`X` verde) e cabeçalhos em amarelo, com limpeza de tela adaptada para Windows (`cls`) e Linux/macOS (`clear`).
- **Menus interativos completos:** telas dedicadas de regras por modo de jogo, créditos da equipe e retorno seguro entre menus.

---

## Arquitetura & Estrutura

```mermaid
flowchart LR
    Menu["Menu Principal\n(main)"] --> Solo["Solo 5×5\niniciaNaviosSozinho"]
    Menu --> PvP["2 Jogadores 5×5\niniciaNavios + Score"]
    Menu --> Custom["Personalizado\nSolo (2–15) / 2P (2–10)"]
    Menu --> Docs["Regras & Créditos"]
    Solo --> Loop["Loop de Turnos\ndarTiro -> acertou -> alteraTabuleiro"]
    PvP --> Loop
    Custom --> Loop
```

```text
batalha-naval-c/
├── main.c              # Implementação completa do jogo, menus, renderização ANSI e regras
├── Makefile.win        # Makefile gerado para compilação via Dev-C++ / MinGW64
├── Project2.dev        # Arquivo de projeto do Dev-C++
├── Project2.layout
└── README.md
```

---

## Endpoints / Módulos Principais

| Módulo / Grupo de Funções | Funções em `main.c` | Responsabilidade |
| :--- | :--- | :--- |
| **Inicialização de Estado** | `inicializaTabuleiro`, `inicializaShot`, `inicializaTabuleiroPersonalizado`, `iniciarTabuleiroPersonalizadoMult` | Preenche matrizes de exibição e histórico de disparos com `-1` |
| **Posicionamento de Frota** | `iniciaNavios`, `iniciaNaviosSozinho`, `iniciaNaviosPersonalizado`, `iniciaNaviosPersonalizadoMult` | Posicionamento manual validado ou sorteio aleatório (`rand()`) com verificação anti-colisão para `NUM_NAVIOS = 3` |
| **Renderização ANSI** | `mostraTabuleiroSozinho`, `mostraTabuleiro`, `mostraTabuleiroPersonalizado`, `mostraTabuleiroPersonalizadoMult` | Exibe grade numerada com símbolos coloridos (`~`, `*`, `X`) e pontuação |
| **Entrada & Validação de Tiros** | `darTiroSozinho`, `darTiro`, `darTiroPersonalizado`, `darTiroPersonalizadoMult` | Lê linha/coluna com validação numérica, limites da grade e bloqueio de células repetidas |
| **Avaliação & Pontuação** | `acertou*`, `alteraTabuleiro*` | Verifica colisão com a frota adversária, atualiza matriz e ajusta placar/acertos via ponteiros |

---

## Qualidade & Segurança

- **Proteção contra buffer overflow na entrada:** todas as leituras de coordenadas utilizam `scanf("%9s", ...)` em buffers de 10 bytes antes da conversão com `atoi()`.
- **Validação rigorosa de entrada:** verificação de dígitos com `isdigit()`, checagem de faixa válida (`1..linhas`, `1..colunas`) e prevenção de coordenadas duplicadas tanto no posicionamento de navios quanto nos disparos (via matrizes `shot1`/`shot2`/`shotPersonalizado`).
- **Portabilidade de limpeza de tela:** diretiva `#ifdef _WIN32` alterna automaticamente entre `cls` e `clear`.

---

## Como Rodar

### Windows (GCC / MinGW ou Dev-C++)

```bash
git clone https://github.com/JorgeBublitz/batalha-naval-c.git
cd batalha-naval-c

gcc main.c -o batalha_naval.exe
.\batalha_naval.exe
```

> Também é possível abrir `Project2.dev` no Dev-C++ ou compilar utilizando o `Makefile.win` incluído.

### Linux / macOS

```bash
git clone https://github.com/JorgeBublitz/batalha-naval-c.git
cd batalha-naval-c

gcc main.c -o batalha_naval
./batalha_naval
```

### Equipe (Grupo do Caderno)

- **Jorge Luis Heringer Bublitz** · **Íris C. do C. Lins** · **Vitor Ferreira Gonçalves Silva** · **Rafael Queiroz Almeida**

---

Desenvolvido por Jorge Bublitz
