# Handbook de Diagramas Funcionais e Lógicos

Material de estudo interativo para **leitura de diagramas de proteção e controle de subestações**. Em vez de figuras paradas, cada circuito é um diagrama que você mexe: liga e desliga entradas, aperta botões, acelera o tempo e vê o que acontece com os relés, os intertravamentos e o disjuntor.

**[Abrir o handbook](https://handbook-diagramas-funcionais.vercel.app)** · [Abrir pelo GitHub Pages](https://mrbabu.github.io/handbook-diagramas-funcionais/)

![Capa do handbook](docs/capa.jpg)

## O que dá para fazer

- **Mexer nos circuitos.** Troque as entradas entre 0 e 1 e veja a lógica responder: portas E, OU e NEG, flip-flop SET/RESET, temporizadores de pickup, dropout e pulso, selos, relé de bloqueio 86 e relé de disparo 94.
- **Simular manobras.** Comande fechar e abrir seccionadoras e disjuntores e veja os intertravamentos liberarem ou bloquearem o comando, com os tempos de falha de comando do curso.
- **Diagnosticar defeitos.** Dois exemplos práticos guiados: disjuntor que não fecha pelo COS e disparo indevido por válvula de alívio de pressão em reator shunt.
- **Estudar pelo celular ou pelo computador.** Modo noturno, navegação por capítulos e exportação em PDF pelo botão "PDF / Imprimir".

![Comando de seccionadora](docs/comando-seccionadora.jpg)

## Conteúdo

| Cap. | Assunto |
|---|---|
| 1 | Diagrama funcional: relés, mini disjuntores, binárias e blocos de teste |
| 2 | Circuitos de abertura e fechamento, níveis de comando, alarmes, disparo e bloqueio 86 |
| 3 | Diagrama unifilar de proteção |
| 4 | Diagrama trifilar: TCs, TPs, Flex-Test e IEDs |
| 5 | Diagrama lógico: portas, flip-flop, temporizadores, comparador, GOOSE e variáveis |
| 6 | Comandos e intertravamentos: seccionadora, disjuntor, sincronismo e rearme |
| 7 | Exemplo prático 1: falha de fechamento do DJ 52-12 |
| 8 | Exemplo prático 2: atuação indevida de proteção intrínseca de reator shunt |

![Trifilar do IED](docs/trifilar-ied.jpg)

## Como funciona por dentro

- Um único arquivo [`index.html`](index.html), sem build, sem backend e sem banco de dados.
- Os diagramas são SVG gerados por um pequeno motor de lógica digital em JavaScript, que avalia E, OU, NÃO, SR e temporizadores com um relógio simulado.
- Tailwind e fontes do Google carregados por CDN, então é preciso estar online.
- Para rodar localmente, abra o `index.html` no navegador.

## Aviso

Projeto independente de estudo, **não oficial**. Resume e redesenha, com explicações próprias, o conteúdo do curso *Noções Básicas sobre Diagramas Funcionais e Lógicos* (Florianópolis-SC, 2022), de Mayke Dessbesell, Fernando Lima de Souza e Rafael José Pereira. Os direitos do conteúdo original pertencem aos autores.

- Valores marcados como "ilustrativos" não são do curso.
- Onde o texto de um slide contradiz o desenho, a figura segue o desenho e mostra uma nota de revisão.
- Não use este material para operar instalações reais: confira sempre os diagramas, os manuais e os procedimentos da instalação.