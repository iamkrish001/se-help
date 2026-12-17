package de.haw.hamburg.sel.ex_ecommerce;

/**
 * Strategy pattern - CONTEXT.
 * Order does not know how a payment works. It only holds a PaymentStrategy
 * and delegates to it. Which strategy (PayPal or credit card) is used is
 * decided at runtime in Demo and set with setPaymentStrategy().
 */
public class Order {
    private int totalCost = 0;
    private boolean isOrderClosed = false;
    private PaymentStrategy paymentStrategy;

    public void setPaymentStrategy(PaymentStrategy paymentStrategy) {
        this.paymentStrategy = paymentStrategy;
    }

    /** Lets the chosen strategy collect its payment data. */
    public void processOrder() {
        paymentStrategy.collectPaymentDetails();
    }

    /** Pays with the chosen strategy. */
    public boolean pay() {
        return paymentStrategy.pay(totalCost);
    }

    public void setTotalCost(int cost) {
        this.totalCost += cost;
    }

    public int getTotalCost() {
        return totalCost;
    }

    public boolean isClosed() {
        return isOrderClosed;
    }

    public void setClosed() {
        isOrderClosed = true;
    }
}
