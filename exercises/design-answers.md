# Course notes design exercises

## Chapter 3. From UML to Java

The two account types inherit the balance and deposit operation. Interest is a separate capability of a savings account. The constructors below also set the overdraft limit or interest rate. Method bodies are included so the declarations can be compiled together.

~~~java
abstract class Account {
    protected double balance;

    public Account(double balance) {
        this.balance = balance;
    }

    public void deposit(double amount) {
        balance += amount;
    }

    public abstract boolean withdraw(double amount);
}

interface InterestBearing {
    void addInterest();
}

class ChequingAccount extends Account {
    private double overdraftLimit;

    public ChequingAccount(double balance, double overdraftLimit) {
        super(balance);
        this.overdraftLimit = overdraftLimit;
    }

    @Override
    public boolean withdraw(double amount) {
        if (amount < 0 || balance - amount < -overdraftLimit) {
            return false;
        }
        balance -= amount;
        return true;
    }
}

class SavingsAccount extends Account implements InterestBearing {
    private double rate;

    public SavingsAccount(double balance, double rate) {
        super(balance);
        this.rate = rate;
    }

    @Override
    public boolean withdraw(double amount) {
        if (amount < 0 || balance < amount) {
            return false;
        }
        balance -= amount;
        return true;
    }

    @Override
    public void addInterest() {
        balance += balance * rate;
    }
}
~~~

The reverse exercise is the [vehicle class diagram](../plantuml/exercises/vehicles-uml-starter.puml). An electric car inherits the implementation of a car and implements the charging interface. Any vehicle must implement or inherit a concrete maximum-speed method before it can be instantiated.
