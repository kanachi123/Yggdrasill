# AbstractFactory

```
Есть случаи когда нам нужно несколько фабрик,например мы монополисты и у нас монолитная архитектура и есть несколько фабрик.
Фабрика военной техники,фабрика гражданской техники и фабрики отверток,
главная фабрика от которой наследуются другие фабрики,
называется Абстрактной фабрикой
```  


```mermaid
flowchart TD

    B{Abstract Factory} --> P{Screwdriver}
    P --> O[SL]
    P --> I[PH]
    B{Abstract Factory} --> W{Civil Factory}
    W --> T[Car]
    W --> Y[Bike]
    W --> Q[Skate]
    B{Abstract Factory} --> C{Military Factory}
    C --> D[Car witch Machine Gun]
    C -->E[Tank]
    C -->F[Aircraft]
```