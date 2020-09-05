TreeSet - реализация интерфейса SortedSet. Создаёт набор, который, как и все реализации Set, хранит уникальные значения(т.е. Если это набор типа Integer, то можно добавить одно число только 1 раз). Пример кода:

public class Main {

    public static void main(String[] args) {

        Set<Integer> ints = new TreeSet<>();

        ints.add(6);

        ints.add(24);

        ints.add(14);

        ints.add(6);

        ints.add(643);

        ints.add(6);

        ints.forEach(System.out::println);

    }

}

Вывод:
6
14
24
643
----------------------
Как видим, мы добавили число 6 в набор 3 раза, но вывелось оно только один раз, т.к все наборы(Set) хранят уникальные значения.
Теперь возникает вопрос, почему числа вывелись не в порядке добавления?? Всё дело в том, что TreeSet хранит данные в формате дерева(исходя из названия ясно). И по этому все значения сортируются по возрастанию. Числа - в порядке возрастания, строки и символы - по алфавиту. Пример:

public class Main {

    public static void main(String[] args) {

        Set<String> ints = new TreeSet<>();

        ints.add("Привет");

        ints.add("Виктор");
        ints.add("Компьютер");
        ints.add("Алфавит");
        ints.add("Number");
        ints.forEach(System.out::println);
    }
}

Вывод:
Number
Алфавит
Виктор
Компьютер
Привет
--------------------
Сначала идёт сортировка по английскому алфавиту, потом по русскому. Примечательно то, что имеет значение регистр первой буквы, например, если мы изменим "Алфавит" на "алфавит", это слово выведется последним

ints.add("алфавит");

Вывод:
Number
Виктор
Компьютер
Привет
алфавит
-------------
Теперь возникает вопрос, что же делать с пользовательскими типами. Например, создадим класс Human

public class Human {

    private int age;

    private String name;

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        this.age = age;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public Human(int age, String name) {
        this.age = age;
        this.name = name;
    }

}

И как же будет происходить сортировка, если мы создадим TreeSet людей?
Любопытные могут попробовать, но скажу сразу, мы получим ClassCastException. Ключевым является это Human cannot be cast to class java.lang.Comparable.
Для того, чтобы указать TreeSet-у как ему сортировать, необходимо чтобы класс Human имплиментировал интерфейс Comparable<T>, или же, создать другой класс, который будет имплиминтировать интерфейс Comparator<T> и переопределить метод сравнения, который укажет набору, как ему сортироваться. Т.к я больше предпочитаю второй вариант, покажу пример с ним.
Создаём класс CompareByAge, который имплиминтирует интрфейс компаратор с генериком Human.

import java.util.Comparator;

public class CompareByAge implements Comparator<Human> {

    @Override

    public int compare(Human o1, Human o2) {
        return o1.getAge() - o2.getAge();
    }
}

Обратите внимание на метод compare(...). Он возвращает int. Получается, если метод вернул число меньше 0, то тогда o2 больше, чем о1, и TreeSet меняет их местами, если больше 0, то о1 больше о2 и ничего не меняется, если 0, то они равны и так же ничего не меняется. Теперь, всё что нам надо, создать объект класса CompareByAge и передать его в конструктор TreeSet, вот как это выглядит в коде

public class Main {

    public static void main(String[] args) {

        CompareByAge compareByAge = new CompareByAge();

        Set<Human> humans = new TreeSet<>(compareByAge);

        humans.add(new Human(23, "Vasiliy"));

        humans.add(new Human(18, "Vitaliy"));

        humans.add(new Human(15, "Zakhar"));

        humans.add(new Human(30, "Yuriy"));
        for (Human currentHuman:
             humans) {
            System.out.println(currentHuman.getName());
        }
    }
} 

Обратите внимание, выводим мы только имена людей по возрасту, т.е, первый тот, кто младше всех, последний - старше.
Вывод:
Zakhar
Vitaliy
Vasiliy
Yuriy
-------
Спасибо за внимание!

