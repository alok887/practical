# practical

MyInterface

import java.rmi.*;

public interface MyInterface extends Remote {
    public String sayHello() throws RemoteException;
}

MyImplementation


import java.rmi.*;
import java.rmi.server.*;

public class MyImplementation extends UnicastRemoteObject
        implements MyInterface {

    public MyImplementation() throws RemoteException {
        super();
    }

    public String sayHello() throws RemoteException {
        return "Hello! RMI is working successfully.";
    }
}

Server

import java.rmi.*;
import java.rmi.registry.*;

public class Server {
    public static void main(String[] args) {
        try {
            MyImplementation obj = new MyImplementation();

            Registry registry =
                LocateRegistry.createRegistry(1099);

            registry.rebind("MyService", obj);

            System.out.println("RMI Server is ready...");
        }
        catch (Exception e) {
            System.out.println(e);
        }
    }
}

Client

import java.rmi.*;
import java.rmi.registry.*;

public class Client {
    public static void main(String[] args) {
        try {
            Registry registry =
                LocateRegistry.getRegistry("localhost", 1099);

            MyInterface obj =
                (MyInterface) registry.lookup("MyService");

            String result = obj.sayHello();

            System.out.println("Server Response: " + result);
        }
        catch (Exception e) {
            System.out.println(e);
        }
    }
}
