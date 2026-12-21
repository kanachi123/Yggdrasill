<<<<<<< HEAD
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

class Attack{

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
    vector<std::unqiue_ptr<Attack>> attack;
    public:
    Character(std::unique_ptr<Atack> attack){
        this->attack.push_back(std::move(attack))
    };
//можно усложнять,но вы поняли логику
}

```

то есть вместо того чтобы наследовать предикат мы дали ее как ссылку,это как если я дам тебе в руки оружие,
а не сделаю тебя с кобурой

это более масштабируемо ведь теперь можно сделать много персонажей,
а типы оружия масштабировать 

![](https://media.giphy.com/media/D80G19w5FoPuesfoMT/giphy.gif)
=======
# CompostionOverInheritance



>>>>>>> f5e469d (f)
