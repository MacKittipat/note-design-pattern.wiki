### Single-responsiblity principle

* A class should have one and only one reason to change
* Meaning that a class should only have one job.

**Benefit** : 
* Class can be reusable.
* Easy to find problem in class.

### Open-Closed Principle

* Classes should be open for extension but closed for modification.
* **Closed for modification** means that once you have developed a class you should never modify it, except to correct bugs. 

```java
public class Warrior {
    public void attack(String weapon) {
        if("sword".equals(weapon)) {
            System.out.println("Slash !");
        } else if ("bow".equals(weapon)) {
            System.out.println("Shoot !");
        } else if ("knife".equals(weapon)) {
            System.out.println("Stab !");
        }
        // More weapon will be add here. This is not good.
    }
}

// TO BE 

public class Warrior {
    public void attack(Weapon weapon) {
        weapon.use();
    }
}

interface Weapon {
    void use();
}

class Sword implements Weapon {
    public void use() {
        System.out.println("Slash !");
    }
}

class Bow implements Weapon {
    public void use() {
        System.out.println("Shoot !");
    }
}

class Knife implements Weapon {
    public void use() {
        System.out.println("Stab !");
    }
}

```

### Liskov substitution principle

* You should design your classes so that client dependencies can be substituted with subclasses without the client knowing about the change.
* Any child type of a parent type should be able to stand in for that parent without things blowing up.

### Interface segregation principle

* Clients should not be forced to depend upon interface members they do not use
* Create multiple, smaller, cohesive interfaces.

### Dependency inversion principle

***

**Reference** 

* https://zeroturnaround.com/rebellabs/object-oriented-design-principles-and-the-5-ways-of-creating-solid-applications/
* https://scotch.io/bar-talk/s-o-l-i-d-the-first-five-principles-of-object-oriented-design
* https://dzone.com/articles/the-solid-principles-in-real-life
* http://deviq.com/solid/