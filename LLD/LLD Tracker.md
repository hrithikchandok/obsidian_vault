Must Known Topics OOPS 
1. Constructor 
2. Class 
3. Objects 
4. Enums 
5. Interface 
6. Abstract classes 
7. 4 Pillars of Oops 
	 1. Encapsulation 
	 2. Abstraction 
	 3. Inheritance 
	 4. Polymorphism 
8. Relationship 
		1. Association (has a single object ) engineering team has a developer 
		2. Aggregation (has list of object ) engineering team has list of developers 
		3. Composition (Strict association maintains Creation as well ) Order has orderItems (order items cant exist without order )
		4. Dependency  (When we use object in diff class just to use it features ) same as association
	



Most Asked Design Pattern 

	***Creational Design 
		1.Singleton 
		2.Factory
		3.Builder 
    ***Structoral Design 
		1.Adapter
		2.Facade
		4.Decorator 
		5.Composite  //Need to add 
	***Behavioral Design
		1.Strategy 
		2.Observer
		3.State
		4.Command // need to add 


Singleton Design Pattern 
``` java
class DatabaseConnection {
  private static DatabaseConnection instance;

  private DatabaseConnection() {
    // Private constructor prevents external instantiation
  }

  public static DatabaseConnection getInstance() {
    if (instance == null) {
      instance = new DatabaseConnection();
    }
    return instance;
  }

  public void query(String sql) {
    // Database operations
  }
}

// Usage
DatabaseConnection db = DatabaseConnection.getInstance();
db.query("SELECT * FROM users");


```

Factory Design Pattern 
~~~java
interface Notification {
  void send(String message);
}

class EmailNotification implements Notification {
  public void send(String message) {
    // Email sending logic
  }
}

class SMSNotification implements Notification {
  public void send(String message) {
    // SMS sending logic
  }
}

class NotificationFactory {
  public static Notification create(String type) {
    if (type.equals("email")) {
      return new EmailNotification();
    } else if (type.equals("sms")) {
      return new SMSNotification();
    }
    throw new IllegalArgumentException("Unknown type");
  }
}

// Usage
Notification notif = NotificationFactory.create("email");
notif.send("Hello");

~~~

Builder Design Pattern 
~~~java class HttpRequest {
  private String url;
  private String method;
  private Map<String, String> headers;
  private String body;

  private HttpRequest() {}

  public static class Builder {
    private HttpRequest request = new HttpRequest();

    public Builder url(String url) {
      request.url = url;
      return this;
    }

    public Builder method(String method) {
      request.method = method;
      return this;
    }

    public Builder header(String key, String value) {
      if (request.headers == null) {
        request.headers = new HashMap<>();
      }
      request.headers.put(key, value);
      return this;
    }

    public Builder body(String body) {
      request.body = body;
      return this;
    }

    public HttpRequest build() {
      // Validate required fields
      if (request.url == null) {
        throw new IllegalStateException("URL is required");
      }
      return request;
    }
  }
}

// Usage
HttpRequest request = new HttpRequest.Builder()
  .url("https://api.example.com")
  .method("POST")
  .header("Content-Type", "application/json")
  .body("{\"key\": \"value\"}")
  .build();

~~~~


Decorator Pattern 


![[Screenshot 2026-12-31 at 10.33.36 PM.png]]


``` java
abstract class BasePizza {
    public abstract int cost();
}

class FarmhousePizza extends BasePizza {
    @Override
    public int cost() {
        return 200;
    }
}

class MargheritaPizza extends BasePizza {
    @Override
    public int cost() {
        return 100;
    }
}

abstract class ToppingDecorator extends BasePizza {
}

class ExtraCheese extends ToppingDecorator {
    BasePizza basePizza;

    public ExtraCheese(BasePizza pizza) {
        this.basePizza = pizza;
    }

    @Override
    public int cost() {
        return this.basePizza.cost() + 10;
    }
}

class Mushroom extends ToppingDecorator {
    BasePizza basePizza;

    public Mushroom(BasePizza pizza) {
        this.basePizza = pizza;
    }

    @Override
    public int cost() {
        return this.basePizza.cost() + 15;
    }
}

public class Main {
    public static void main(String[] args) {
        // Margherita + Extra Cheese
        BasePizza pizza1 = new ExtraCheese(new MargheritaPizza());
        System.out.println("Margherita + Extra Cheese: " + pizza1.cost()); // 110

        // Farmhouse + Extra Cheese + Mushroom
        BasePizza pizza2 = new Mushroom(new ExtraCheese(new  FarmhousePizza()));
        System.out.println("Farmhouse + Extra Cheese + Mushroom: " + pizza2.cost()); // 225
    }
}
```


Adapter Pattern 

![[Screenshot 2026-12-31 at 10.37.34 PM.png]]
``` java 

// Adaptee: Existing class with an incompatible interface (returns weight in Pounds)
class WeightMachineInPounds {
    public double getWeightInPounds() {
        return 100.0;
    }
}

// Target Interface: What the client expects (weight in Kilograms)
interface WeightMachineAdapter {
    double getWeightInKg();
}

// Adapter: Converts the Adaptee's interface into the Target interface
class WeightMachineAdapterImpl implements WeightMachineAdapter {
    private WeightMachineInPounds weightMachine;

    public WeightMachineAdapterImpl(WeightMachineInPounds weightMachine) {
        this.weightMachine = weightMachine;
    }

    @Override
    public double getWeightInKg() {
        return weightMachine.getWeightInPounds() * 0.45;
    }
}

// Client
public class Main {
    public static void main(String[] args) {
        WeightMachineAdapter adapter = new WeightMachineAdapterImpl(new WeightMachineInPounds());
        System.out.println("Weight in Kg: " + adapter.getWeightInKg()); // 45.0
    }
}
```

Facade Design Pattern 

![[Screenshot 2026-12-31 at 10.41.38 PM.png]]
~~~java 
// Subsystem 1
class TV {
    void turnOn() { System.out.println("TV is ON"); }
    void turnOff() { System.out.println("TV is OFF"); }
}

// Subsystem 2
class SoundSystem {
    void turnOn() { System.out.println("Sound System is ON"); }
    void setVolume(int level) { System.out.println("Volume set to " + level); }
    void turnOff() { System.out.println("Sound System is OFF"); }
}

// Subsystem 3
class Lights {
    void dim() { System.out.println("Lights dimmed"); }
    void brighten() { System.out.println("Lights brightened"); }
}

// Facade: Hides the complexity of multiple subsystems behind simple methods
class HomeTheaterFacade {
    private TV tv;
    private SoundSystem sound;
    private Lights lights;

    public HomeTheaterFacade(TV tv, SoundSystem sound, Lights lights) {
        this.tv = tv;
        this.sound = sound;
        this.lights = lights;
    }

    public void watchMovie() {
        lights.dim();
        tv.turnOn();
        sound.turnOn();
        sound.setVolume(20);
        System.out.println("Movie started!");
    }

    public void endMovie() {
        tv.turnOff();
        sound.turnOff();
        lights.brighten();
        System.out.println("Movie ended!");
    }
}

// Client
public class Main {
    public static void main(String[] args) {
        HomeTheaterFacade homeTheater = new HomeTheaterFacade(
            new TV(),
            new SoundSystem(),
            new Lights()
        );

        homeTheater.watchMovie();
        System.out.println("---");
        homeTheater.endMovie();
    }
}
~~~

Strategy Design Pattern 

~~~java interface PaymentStrategy {
  boolean pay(double amount);
}

class CreditCardPayment implements PaymentStrategy {
  private String cardNumber;

  public CreditCardPayment(String cardNumber) {
    this.cardNumber = cardNumber;
  }

  public boolean pay(double amount) {
    // Credit card processing logic
    System.out.println("Paid " + amount + " with credit card");
    return true;
  }
}

class PayPalPayment implements PaymentStrategy {
  private String email;

  public PayPalPayment(String email) {
    this.email = email;
  }

  public boolean pay(double amount) {
    // PayPal processing logic
    System.out.println("Paid " + amount + " with PayPal");
    return true;
  }
}

class ShoppingCart {
  private PaymentStrategy paymentStrategy;

  public void setPaymentStrategy(PaymentStrategy strategy) {
    this.paymentStrategy = strategy;
  }

  public void checkout(double amount) {
    paymentStrategy.pay(amount);
  }
}

// Usage
ShoppingCart cart = new ShoppingCart();

cart.setPaymentStrategy(new CreditCardPayment("1234-5678"));
cart.checkout(100.00);

cart.setPaymentStrategy(new PayPalPayment("user@example.com"));
cart.checkout(50.00);

~~~

Observer Design Pattern 

Observable  and Observer. On state Change it will update the Observer.

~~~java 
interface Observer {
  void update(String symbol, double price);
}

interface Subject {
  void attach(Observer observer);
  void detach(Observer observer);
  void notifyObservers();
}

class Stock implements Subject {
  private List<Observer> observers = new ArrayList<>();
  private String symbol;
  private double price;

  public Stock(String symbol) {
    this.symbol = symbol;
  }

  public void attach(Observer observer) {
    observers.add(observer);
  }

  public void detach(Observer observer) {
    observers.remove(observer);
  }

  public void setPrice(double price) {
    this.price = price;
    notifyObservers();  // Price changed, tell everyone
  }

  public void notifyObservers() {
    for (Observer observer : observers) {
      observer.update(symbol, price);
    }
  }
}

class PriceDisplay implements Observer {
  public void update(String symbol, double price) {
    System.out.println("Display updated: " + symbol + " = $" + price);
  }
}

class PriceAlert implements Observer {
  private double threshold;

  public PriceAlert(double threshold) {
    this.threshold = threshold;
  }

  public void update(String symbol, double price) {
    if (price > threshold) {
      System.out.println("Alert! " + symbol + " exceeded $" + threshold);
    }
  }
}

// Usage
Stock stock = new Stock("AAPL");

PriceDisplay display = new PriceDisplay();
PriceAlert alert = new PriceAlert(150.00);

stock.attach(display);
stock.attach(alert);

stock.setPrice(145.00);  // Both observers get notified
stock.setPrice(155.00);  // Both observers get notified


~~~




State Machine Design 
``` java 
// State Interface
interface TrafficLightState {
    void next(TrafficLight light);
}

// Concrete State 1
class RedState implements TrafficLightState {
    @Override
    public void next(TrafficLight light) {
        System.out.println("RED - Stop");
        light.setState(new GreenState());
    }
}

// Concrete State 2
class GreenState implements TrafficLightState {
    @Override
    public void next(TrafficLight light) {
        System.out.println("GREEN - Go");
        light.setState(new YellowState());
    }
}

// Concrete State 3
class YellowState implements TrafficLightState {
    @Override
    public void next(TrafficLight light) {
        System.out.println("YELLOW - Slow down");
        light.setState(new RedState());
    }
}

// Context
class TrafficLight {
    private TrafficLightState state;

    public TrafficLight() {
        this.state = new RedState(); // Initial state
    }

    public void setState(TrafficLightState state) {
        this.state = state;
    }

    public void change() {
        state.next(this);
    }
}

// Client
public class Main {
    public static void main(String[] args) {
        TrafficLight light = new TrafficLight();

        light.change(); // RED - Stop
        light.change(); // GREEN - Go
        light.change(); // YELLOW - Slow down
        light.change(); // RED - Stop
    }
}
```


Design Principles 
1. DRY (Don't repeat yourself)
2. KISS (Keep it simple stupid )
3. YAGNI (You don't gonna need it )
4. Law of Demeter / Least knowledge / talk to your immediate Friends 
5. Separation of Concerns (SoC)
6. Coupling and Cohesion (Aim for Low Coupling and High Cohesion )
7. Composition over Inheritance 

Notes 
*Cohesion means -> ==how tightly the methods, fields, and responsibilities inside a single class or module belong together toward one clear purpose==.* 

