# Fluxograma - Jogo de Adivinhação

```mermaid
flowchart TD
    A([Início]) --> B[Sortear número secreto de 1 a 100]
    B --> C[Tentativas = 0]
    C --> C1[Limite de tentativas = 6]
    C1 --> C2[Acertou = Falso]
    C2 --> C3[/Exibir mensagem de boas-vindas e limite/]
    C3 --> D{Não acertou e tentativas menores que 6?}

    D -->|Sim| E[/Solicitar palpite/]
    E --> F[Tentativas = Tentativas + 1]
    F --> G{Palpite igual ao número secreto?}

    G -->|Sim| H[Acertou = Verdadeiro]
    G -->|Não| I{Palpite menor que o número secreto?}

    I -->|Sim| J[/Informar que o número é maior/]
    I -->|Não| K[/Informar que o número é menor/]

    H --> D
    J --> D
    K --> D

    D -->|Não| L{Acertou?}
    L -->|Sim| M[/Parabenizar e mostrar tentativas/]
    L -->|Não| N[/Informar derrota e revelar número secreto/]

    M --> O([Fim])
    N --> O

    classDef inicioFim fill:#263238,color:#ffffff,stroke:#263238
    classDef acao fill:#dbeafe,color:#1e3a8a,stroke:#2563eb
    classDef decisao fill:#fef3c7,color:#92400e,stroke:#d97706
    classDef sucesso fill:#dcfce7,color:#166534,stroke:#16a34a
    classDef derrota fill:#fee2e2,color:#991b1b,stroke:#dc2626

    class A,O inicioFim
    class B,C,C1,C2,C3,E,F,J,K acao
    class D,G,I,L decisao
    class H,M sucesso
    class N derrota
```
