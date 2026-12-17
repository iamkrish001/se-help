package de.haw.hamburg.sel.ex_ecommerce;

import java.io.BufferedReader;
import java.io.IOException;

/**
 * Strategy pattern - CONCRETE STRATEGY 2: payment with a credit card.
 * Uses the existing CreditCard class. Card validation is simplified.
 */
public class PayByCreditCard implements PaymentStrategy {

    private final BufferedReader reader;
    private CreditCard card;

    public PayByCreditCard(BufferedReader reader) {
        this.reader = reader;
    }

    @Override
    public void collectPaymentDetails() {
        try {
            System.out.print("Enter the card number: ");
            String number = reader.readLine();
            System.out.print("Enter the card expiration date 'mm/yy': ");
            String date = reader.readLine();
            System.out.print("Enter the CVV code: ");
            String cvv = reader.readLine();
            card = new CreditCard(number, date, cvv);
            // simplified validation: no real check of the card data
        } catch (IOException ex) {
            ex.printStackTrace();
        }
    }

    @Override
    public boolean pay(int paymentAmount) {
        if (card != null && card.getAmount() >= paymentAmount) {
            System.out.println("Paying " + paymentAmount + " using Credit Card.");
            card.setAmount(card.getAmount() - paymentAmount);
            return true;
        }
        return false;
    }
}
