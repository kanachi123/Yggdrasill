# FectoryMethod

```
Есть ситуации когда у нас разные объекты,но по абстракции у них много общего,как мы изучали ранее,мы можем сократить код,используя принцип DRY,теперь ситуация такая,что у нас объект может иметь тип из которого он рождается,мы можем наследоватся,можем создать композицию
```  

## например у нас компания,которая создает разные виды военного транспорта или не только военный транспорт

```mermaid
flowchart TD
    B --> C{Military Factory}
    C --> D[Car witch Machine Gun]
    C -->E[Tank]
    C -->F[Aircraft]
```
```cpp


//лучше композиция,но все же пример наследования

class Transport{

    public:
    Transport(){};
    virtual void attack() = 0;
    virtual ~Transport() = 0;
};

class Car : public Transport{

    public:
    void attack()override{
        std::cout<<"machine gun attack"<<std::endl
        //...other implemetations
    }
    ~Car()override = default;

}


class Tank : public Transport{

    public:
    void attack()override{
        std::cout<<"Tank attack"<<std::endl
        //...other implemetations
    }
    ~Tank()override = default;

}
class AirCraft : public Transport{

    public:
    void attack()override{
        std::cout<<"AirCraft attack"<<std::endl
        //...other implemetations
    }
    ~AirCraft()override = default;

}


class MilitaryFactory{

    public:
    MilitaryFactory();
    virtual Transport* factoryMethod() = 0;

};


class CarFabric: public MilitaryFactory{

    public:
    
     Transport* factoryMethod() override{
        return new Car();
     };
    
};
class TankFabric:MilitaryFactory {

    public:
    Transport* factoryMethod() override{

        return new Tank();
    };
    
};


class AirCraftFabric:MilitaryFactory {

    public:
    Transport* factoryMethod() override{

        return new AirCraft;
    };
    
};




```