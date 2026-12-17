package de.haw.hamburg.sel.ex_ecommerce;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.HashMap;
import java.util.Map;

/**
 * Strategy pattern - CONCRETE STRATEGY 1: payment with PayPal.
 * Contains the PayPal logic that used to be inside Order.
 */
public class PayByPayPal implements PaymentStrategy {

    private static final Map<String, String> PAYPAL_DATA_BASE = new HashMap<>();
    private final BufferedReader reader;
    private boolean signedIn;

    static {
        PAYPAL_DATA_BASE.put("Passw0rd", "studi@haw.de");
        PAYPAL_DATA_BASE.put("qwertz", "prof@haw.de");
    }

    public PayByPayPal(BufferedReader reader) {
        this.reader = reader;
    }

    @Override
    public void collectPaymentDetails() {
        try {
            while (!signedIn) {
                System.out.print("Enter the user's email for PayPal: ");
                String email = reader.readLine();
                System.out.print("Enter the password: ");
                String password = reader.readLine();
                if (verify(email, password)) {
                    System.out.println("Data verification has been successful.");
                } else {
                    System.out.println("Wrong email or password!");
                }
            }
        } catch (IOException ex) {
            ex.printStackTrace();
        }
    }

    private boolean verify(String email, String password) {
        signedIn = email.equals(PAYPAL_DATA_BASE.get(password));
        return signedIn;
    }

    @Override
    public boolean pay(int paymentAmount) {
        if (signedIn) {
            System.out.println("Paying " + paymentAmount + " using PayPal.");
            return true;
        }
        return false;
    }
}
