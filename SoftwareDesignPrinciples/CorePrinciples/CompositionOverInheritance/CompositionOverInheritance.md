# **COI**

*представим такую ситуацию,
у нас есть персонаж 
у него есть разные умения*

у нас есть два выбора...либо наследоватся,
либо композиция

композиция по лучше посколько ближе к идеям DRY

когда ты пишешь огромную систему при полиморфизме
количество классов будет слишком огромной это увеличит количество классов
а это не удобно

```cpp

class Character
{
    public:
    Character();
    virtual void atack() = 0;

}

class fireBallCharacter : public Character
{
    public:
    fireBallCharacter();
    void atack(){/*переопредедение*/ };
//etc
}
//...
//infinity minutes later
//...
class magicFireballSwordCharacter : public Character
{
//etc
}
```
*как видим пересечения могут быть большими и переопределять класс наследуясь неудобно
ведь типов может быть 10000,а персонаж может менятся масштабироватся итд*


**лучше вместо этого использовать композицию**

f(x) • g(x) = f(g(x)

```cpp

class Atack{

    public:
    Atack();
    virtual void atack();
}

class Sword : public Atack
{
    //своя реализация

}

class Character 
{
    vector<std::unqiue_ptr<Atack>> atack;
    public:
    Character(std::unique_ptr<Atack> atack){
        atack.push_back(std::move(atack))
    };
//можно усложнять,но вы поняли логику
}

```

![](https://media.giphy.com/media/D80G19w5FoPuesfoMT/giphy.gif)