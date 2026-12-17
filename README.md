package de.haw.hamburg.sel.ex_ecommerce;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.HashMap;
import java.util.Map;

/**
 * World first console e-commerce application.
 *
 * How the Strategy pattern is applied here:
 *  - Context:             Order - holds a PaymentStrategy and delegates
 *                         collectPaymentDetails() and pay() to it.
 *  - Strategy interface:  PaymentStrategy - common interface of all payment methods.
 *  - Concrete strategies: PayByPayPal, PayByCreditCard and PayByVoucher.
 * Demo picks the concrete strategy at runtime from the user's choice and
 * passes it to the order with setPaymentStrategy(). A new payment method
 * means one new class implementing PaymentStrategy plus one menu entry here;
 * Order does not change.
 */
public class Demo {

    private static Map<Integer, Integer> priceOnProducts = new HashMap<>();
    private static BufferedReader reader = new BufferedReader(new InputStreamReader(System.in));
    private static Order order = new Order();

    static {
        priceOnProducts.put(1, 2200);
        priceOnProducts.put(2, 1850);
        priceOnProducts.put(3, 1100);
        priceOnProducts.put(4, 890);
    }

    public static void main(String[] args) throws IOException {
        while (!order.isClosed()) {
            int cost;

            String continueChoice;
            do {
                System.out.print("Please, select a product:" + "\n" +
                        "1 - Mother board" + "\n" +
                        "2 - CPU" + "\n" +
                        "3 - HDD" + "\n" +
                        "4 - Memory" + "\n");
                int choice = Integer.parseInt(reader.readLine());
                cost = priceOnProducts.get(choice);
                System.out.print("Count: ");
                int count = Integer.parseInt(reader.readLine());
                order.setTotalCost(cost * count);
                System.out.print("Do you wish to continue selecting products? Y/N: ");
                continueChoice = reader.readLine();
            } while (continueChoice.equalsIgnoreCase("Y"));

            // Choose the payment strategy at runtime
            System.out.print("Please, select a payment method:" + "\n" +
                    "1 - PayPal" + "\n" +
                    "2 - Credit Card" + "\n" +
                    "3 - Voucher" + "\n");
            String paymentMethod = reader.readLine();
            if (paymentMethod.equals("1")) {
                order.setPaymentStrategy(new PayByPayPal(reader));
            } else if (paymentMethod.equals("3")) {
                order.setPaymentStrategy(new PayByVoucher(reader));
            } else {
                order.setPaymentStrategy(new PayByCreditCard(reader));
            }

            // Order lets the chosen strategy gather the payment data
            order.processOrder();

            System.out.print("Pay " + order.getTotalCost() + " units or Continue shopping? P/C: ");
            String proceed = reader.readLine();
            if (proceed.equalsIgnoreCase("P")) {
                if (order.pay()) {
                    System.out.println("Payment has been successful.");
                } else {
                    System.out.println("FAIL! Please, check your data.");
                }
                order.setClosed();
            }
        }
        System.out.print("Thank you. Goodbye!");
    }
}
