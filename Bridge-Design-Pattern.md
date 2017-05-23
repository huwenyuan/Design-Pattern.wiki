## Bridge design pattern
* Decouple an **abstraction** from its **implementation** so that the two can vary independently.
* Publish interface in an inheritance hierarchy, and bury implementation in its own inheritance hierarchy.
* Beyond encapsulation, to insulation

### Structure
* Abstraction (abstract class)
  * defines the abstract interface
  * maintains the Implementor reference.
* RefinedAbstraction (normal class)
  * extends the interface defined by Abstraction
* Implementor (interface)
  * defines the interface for implementation classes
* ConcreteImplementor (normal class)
  * implements the Implementor interface

![Bridge Design Pattern UML](http://howtodoinjava.com/wp-content/uploads/2015/10/Bridge_pattern_participants.png)
### Example
1. AtssImplBase (Abstraction):
```Java
/**
 * Bridge Design Pattern.
 *
 * This abstract class defines 'Abstraction' operations. It's called by client.
 * The 'Abstraction' class uses EncoderInterface and AtssClientInterface. Both of them can be implemented by different
 * concrete classes.
 * The 'Abstraction' class itself can also be implemented by different concrete classes.
 */
public abstract class AtssImplBase {

    protected EncoderInterface encoder;
    protected AtssClientInterface client;

    public AtssImplBase(EncoderInterface encoder, AtssClientInterface client) {
        this.encoder = encoder;
        this.client = client;
    }

    /** Abstract operation, will be override by sub classes. */
    abstract void sendDbSync();
}
```

2.1 Atss1152 (refined Abstraction):
```Java
/**
 * Refined 'Abstraction' which extend the base 'Abstraction' class.
 */
public class Atss1152Impl extends AtssImplBase {

    public Atss1152Impl(EncoderInterface encoder, AtssClientInterface client) {
        super(encoder, client);
    }

    @Override
    public void sendDbSync() {
        String data = encoder.encode();
        client.sendData(data);
    }
}
```

2.2 Atss1152b (refined Abstraction):
```Java
/**
 * Another refined 'Abstraction' which extend the base 'Abstraction' class.
 */
public class Atss1152bImpl extends AtssImplBase {

    public Atss1152bImpl(EncoderInterface encoder, AtssClientInterface client) {
        super(encoder, client);
    }

    @Override
    public void sendDbSync() {
        String data = encoder.encode();
        client.sendData(data);
    }
}
```

3.1 EncoderInterface (Implementor interface)
```Java
/**
 * This is implementor interface, used by 'Abstraction' class.
 */
public interface EncoderInterface {
    String encode();
}
```

3.2 AtssClientInterface (another Implementor interface)
```Java
/**
 * This is also a implementor interface, used by 'Abstraction' class.
 */
public interface AtssClientInterface {
    void sendData(String data);
}
```

4.1 HttpEncoder (concreate Implementor)
```Java
/**
 * This is concrete implementor.
 */
public class HttpEncoder implements EncoderInterface {
    @Override
    public String encode() {
        return "Encoded as Http";
    }
}
```

4.2 Rfc1006Encoder (concrete Implementor)
```Java
/**
 * This is another concrete implementor.
 */
public class Rfc1006Encoder implements EncoderInterface {
    @Override
    public String encode() {
        return "Encoded as RFC 1006";
    }
}
```

4.3 HttpClient (concrete Implementor)
```Java
/**
 * This is concrete implementor.
 */
public class HttpClient implements AtssClientInterface {
    @Override
    public void sendData(String data) {
        System.out.println("Sending '" + data + "' via HTTP");
    }
}
```

4.4 Rfc1006Client (concrete Implementor)
```Java
/**
 * This is another concrete implementor.
 */
public class Rfc1006Client implements AtssClientInterface {
    @Override
    public void sendData(String data) {
        System.out.println("Sending '" + data + "' via RFC 1006");
    }
}
```

5. AtssClientDemo:
```Java
/**
 * This is the demo class to use Bridge Design Pattern.
 *
 * Bridge Design Pattern:
 *  - Decouple an abstraction from its implementation so that the two can vary independently.
 */
public class AtssClientDemo {

    public static void main(String[] args) {
        // concrete implementors
        EncoderInterface httpEncoder = new HttpEncoder();
        AtssClientInterface client1 = new HttpClient();

        // concrete implementors
        EncoderInterface rfcEncoder = new Rfc1006Encoder();
        AtssClientInterface client2 = new Rfc1006Client();

        // a refined abstraction, it can use any concrete implementor
        AtssImplBase atss1152 = new Atss1152Impl(httpEncoder, client1);
        AtssImplBase atss1152again = new Atss1152Impl(rfcEncoder, client1);

        // another refined abstraction, it can use any concrete implementor
        AtssImplBase atss1152b = new Atss1152bImpl(rfcEncoder, client2);
        AtssImplBase atss1152bagain = new Atss1152bImpl(httpEncoder, client2);

        atss1152.sendDbSync();
        atss1152b.sendDbSync();
        atss1152again.sendDbSync();
        atss1152bagain.sendDbSync();
    }
}
```

### Result
```
Sending 'Encoded as Http' via HTTP
Sending 'Encoded as RFC 1006' via RFC 1006
Sending 'Encoded as RFC 1006' via HTTP
Sending 'Encoded as Http' via RFC 1006
```
