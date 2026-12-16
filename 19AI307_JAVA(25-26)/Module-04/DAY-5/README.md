# Ex.No:4(D) DESIGN PATTERN  ---- BEHAVIOUR PATTERN

## QUESTION:

Create a program that sends different types of notifications: "email", "sms", and "push". Use the Factory Pattern to generate the appropriate notification sender and call its notifyUser() method.

## AIM:

To write a Java program using the Factory Design Pattern to create different types of notification senders such as Email, SMS, and Push notifications and call the notifyUser() method.

## ALGORITHM :
1. Start the program.
2. Create a Notification interface with the notifyUser() method.
3. Create three classes: Email, SMS, and Push that implement the interface.
4. Create a NotificationFactory class to generate the required notification object based on the input type.
5. Call the notifyUser() method using the created object.
6. Display the notification message and stop the program.

## PROGRAM:
 ```
/*
Program to implement a Behaviour Pattern using Java
Developed by: Lakshiya Rajkumar
RegisterNumber:  212225240076
*/
```

## SOURCE CODE:

```java

interface Notification {
    void notifyUser();
}

class Email implements Notification {
    public void notifyUser() {
        System.out.println("Email Notification Sent");
    }
}

class SMS implements Notification {
    public void notifyUser() {
        System.out.println("SMS Notification Sent");
    }
}

class Push implements Notification {
    public void notifyUser() {
        System.out.println("Push Notification Sent");
    }
}

class NotificationFactory {
    public Notification getNotification(String type) {
        if (type.equalsIgnoreCase("email"))
            return new Email();
        else if (type.equalsIgnoreCase("sms"))
            return new SMS();
        else if (type.equalsIgnoreCase("push"))
            return new Push();
        else
            return null;
    }
}

public class Main {
    public static void main(String[] args) {
        NotificationFactory factory = new NotificationFactory();

        Notification n1 = factory.getNotification("email");
        n1.notifyUser();

        Notification n2 = factory.getNotification("sms");
        n2.notifyUser();

        Notification n3 = factory.getNotification("push");
        n3.notifyUser();
    }
}
```
## OUTPUT:

<img width="683" height="314" alt="image" src="https://github.com/user-attachments/assets/edf5fe49-f708-4e83-be44-62fb79f933b2" />


## RESULT:
Thus, the program demonstrating the Behavioral Pattern using Factory Method to generate different notification types was successfully implemented and executed.
