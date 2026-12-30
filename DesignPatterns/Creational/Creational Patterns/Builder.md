# Builder

## *представим процедурную генерацию,я в начале беру High map,Slope map,Color map*

*Я создаю один раз карту*
*И для нее есть класс билдер он постепенно собирает карту процедурно*

```mermaid
flowchart TD

    A{Plane} --> B[High map]
    B --> P[Lego Block Distribution]
    P --> Q[Transform]
    Q --> A
    A --> C[Slope map]
    C --> P
    P --> Q
    Q --> A
    A --> U[Color map]
    U --> K[Color mask paint]
    K --> L[Environment distribution foliage]
    L --> Q
    Q --> A


```

*это моя лего игра по карте великой Армении ее на время забросил*


![build](https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExa21rYm1wMmhnYmpiMjh1MXMwank3ZnF0Nm9oZ2J0anY2ZzZrNG92cyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/xilBg2PQd7Kik/giphy.gif)