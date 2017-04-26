## Strategy design pattern
* Define the interface of an interchangeable family of algorithms
* Bury algorithm implementation details in derived classes
* Derived classes could be implemented using the Template Method pattern
* Clients of the algorithm couple themselves strictly to the interface

For our example, we will try to implement a simple Shopping Cart where we have two payment strategies – using Credit Card or using PayPal.

1) define the interface

```Java
public interface PaymentStrategy {
	public void pay(int amount);
}
```

2) Define Credit Card implementation and PayPal implementation

```Java
public class CreditCardStrategy implements PaymentStrategy {
    private String name;
    private String cardNumber;
    private String cvv;
    private String dateOfExpiry;

    public CreditCardStrategy(String nm, String ccNum, String cvv, String expiryDate){
        this.name=nm;
        this.cardNumber=ccNum;
        this.cvv=cvv;
        this.dateOfExpiry=expiryDate;
    }
    @Override
    public void pay(int amount) {
        System.out.println(amount +" paid with credit/debit card");
    }
}
```

```Java
public class PaypalStrategy implements PaymentStrategy {
    private String emailId;
    private String password;

    public PaypalStrategy(String email, String pwd){
        this.emailId=email;
        this.password=pwd;
    }

    @Override
    public void pay(int amount) {
        System.out.println(amount + " paid using Paypal.");
    }
}
```

3) Shopping cart item (not part of Strategy Pattern)
```Java
public class Item {
    private String upcCode;
    private int price;

    public Item(String upc, int cost){
        this.upcCode=upc;
        this.price=cost;
    }

    public String getUpcCode() {
        return upcCode;
    }

    public int getPrice() {
        return price;
    }
}
```

4) Shopping cart (client)
```Java
public class ShoppingCart {
    //List of items
    List<Item> items;

    public ShoppingCart(){
        this.items=new ArrayList<Item>();
    }

    public void addItem(Item item){
        this.items.add(item);
    }

    public void removeItem(Item item){
        this.items.remove(item);
    }

    public int calculateTotal(){
        int sum = 0;
        for(Item item : items){
            sum += item.getPrice();
        }
        return sum;
    }

    public void pay(PaymentStrategy paymentMethod){
        int amount = calculateTotal();
        paymentMethod.pay(amount);
    }
}
```

5) Test program
```Java
public class ShoppingCartTest {
    public static void main(String[] args) {
    ShoppingCart cart = new ShoppingCart();
	
    Item item1 = new Item("1234",10);
    Item item2 = new Item("5678",40);
	
    cart.addItem(item1);
    cart.addItem(item2);
	
    //pay by paypal
    cart.pay(new PaypalStrategy("myemail@example.com", "mypwd"));

    //pay by credit card
    cart.pay(new CreditCardStrategy("Pankaj Kumar", "1234567890123456", "786", "12/15"));
    }
}
```

### Strategy Pattern using Lambda
1) No need to define strategy interface. But we still need to define 2 concrete classes and replace the pay() method with Consumer interface:

```Java
public class CreditCardStrategyLambda {
    private String name;
    private String cardNumber;
    private String cvv;
    private String dateOfExpiry;

    public CreditCardStrategyLambda(String nm, String ccNum, String cvv, String expiryDate) {
        this.name = nm;
        this.cardNumber = ccNum;
        this.cvv = cvv;
        this.dateOfExpiry = expiryDate;
    }

    public Consumer<Integer> pay =
        (amount) -> System.out.println(amount + " paid with credit/debit card: " + cardNumber);
}
```

```Java
public class PaypalStrategyLambda {
    private String emailId;
    private String password;

    public PaypalStrategyLambda(String email, String pwd) {
        this.emailId = email;
        this.password = pwd;
    }

    public Consumer<Integer> pay =
        (amount) -> System.out.println(amount + " paid using Paypal by: " + emailId);
}
```

2) In ShoppingCartLambda class, we call the Consumer interface `pay`:
```Java
public class ShoppingCartLambda {
    //List of items
    List<Item> items;

    public ShoppingCartLambda() {
        this.items = new ArrayList<>();
    }

    public void addItem(Item item) {
        this.items.add(item);
    }

    public void removeItem(Item item) {
        this.items.remove(item);
    }

    public int calculateTotal() {
        int sum = 0;
        for(Item item : items) {
            sum += item.getPrice();
        }
        return sum;
    }

    public void pay(Consumer<Integer> pay) {
        int amount = calculateTotal();
        pay.accept(amount);
    }
}
```

3) The test class:
```Java
public class ShoppingCartTest {
    public static void main(String[] args) {
        ShoppingCartLambda lambdaCart = new ShoppingCartLambda();

        Item item1 = new Item("1234",10);
        Item item2 = new Item("5678",40);

        lambdaCart.addItem(item1);
        lambdaCart.addItem(item2);

        //pay by paypal
        lambdaCart.pay(new PaypalStrategyLambda("myemail@example.com", "mypwd").pay);

        //pay by credit card
        lambdaCart.pay(new CreditCardStrategyLambda("Hu Wenyuan",
            "1234567890123456", "786", "12/22").pay);
    }
}
```
