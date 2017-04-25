from [here](https://sourcemaking.com/design_patterns/template_method/java/2)

## Template Method design pattern Example
### Step:
1) Standardize the skeleton of an algorithm in a base class "template" method
2) Common implementations of individual steps are defined in the base class
3) Steps requiring peculiar implementations are "placeholders" in base class
4) Derived classes can override placeholder methods
5) Derived classes can override implemented methods
6) Derived classes can override and "call back to" base class methods

### Key Points:
* **"template" method consists of individual steps and it's called by user**
* **some individual steps are common, others are different**
* **individual steps should be private, not expose to user**

``` Java
abstract class Generalization {
    // 1. Standardize the skeleton of an algorithm in a "template" method
    void findSolution() {
        stepOne();
        stepTwo();
        stepThr();
        stepFor();
    }
    // 2. Common implementations of individual steps are defined in base class
    private void stepOne() {
        System.out.println("Generalization.stepOne");
    }
    // 3. Steps requiring peculiar implementations are "placeholders" in the base class
    abstract void stepTwo();
    abstract void stepThr();

    void stepFor() {
        System.out.println( "Generalization.stepFor" );
    }
}

abstract class Specialization extends Generalization {
    // 4. Derived classes can override placeholder methods
    // 1. Standardize the skeleton of an algorithm in a "template" method
    protected void stepThr() {
        step3_1();
        step3_2();
        step3_3();
    }
    // 2. Common implementations of individual steps are defined in base class
    private void step3_1() {
        System.out.println("Specialization.step3_1");
    }
    // 3. Steps requiring peculiar implementations are "placeholders" in the base class
    abstract protected void step3_2();

    private void step3_3() {
        System.out.println("Specialization.step3_3");
    }
}

class Realization extends Specialization {
    // 4. Derived classes can override placeholder methods
    protected void stepTwo() {
        System.out.println("Realization.stepTwo");
    }

    protected void step3_2() {
        System.out.println( "Realization.step3_2");
    }

    // 5. Derived classes can override implemented methods
    // 6. Derived classes can override and "call back to" base class methods
    protected void stepFor() {
        System.out.println("Realization.stepFor");
        super.stepFor();
    }
}

public class TemplateMethodDemo {
    public static void main(String[] args) {
        Generalization algorithm = new Realization();
        algorithm.findSolution();
    }
}
```

**Output**

```
Generalization.stepOne
Realization.stepTwo
Specialization.step3_1
Realization.step3_2
Specialization.step3_3
Realization.stepFor
Generalization.stepFor
```

### Use Lambda to implement Template Method Pattern
``` Java
Interface Generalization {
    private void stepOne() {
        System.out.println("Generalization.stepOne");
    }

    void stepTwo();

    void stepThr();

    void stepFor() {
        System.out.println( "Generalization.stepFor" );
    }
}

public class TemplateMethodDemoLambda {
  public static void main(String[] args) {
    /**
     * Using lambda expression to create different 
     * implementation of the abstract workflow
     */
    findSolution(()->System.out.println("Doing StepTwo.1..."));
    findSolution(()->System.out.println("Doing StepTwo.2..."));
    findSolution(()->System.out.println("Doing StepTwo.3..."));
  }
 
  static void findSolution(Generalization generalization){
    System.out.println("Starting the findSolution ...");
    generalization.stepOne();
    generalization.stepTwo();
    generalization.stepThr();
    generalization.stepFor();
  }
}
```

### Further Readings:
* [Patterns I Hate #2: Template Method](http://puredanger.github.io/tech.puredanger.com/2007/07/03/pattern-hate-template/)