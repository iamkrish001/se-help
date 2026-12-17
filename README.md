package de.haw.hamburg.sel.ex_ecommerce;

import java.io.BufferedReader;
import java.io.IOException;

/**
 * Strategy pattern - CONCRETE STRATEGY 3: payment with a voucher.
 * The payment succeeds if the voucher code is not empty.
 */
public class PayByVoucher implements PaymentStrategy {

    private final BufferedReader reader;
    private String voucherCode = "";

    public PayByVoucher(BufferedReader reader) {
        this.reader = reader;
    }

    @Override
    public void collectPaymentDetails() {
        try {
            System.out.print("Enter the voucher code: ");
            String input = reader.readLine();
            voucherCode = (input == null) ? "" : input.trim();
        } catch (IOException ex) {
            ex.printStackTrace();
        }
    }

    @Override
    public boolean pay(int paymentAmount) {
        if (!voucherCode.isEmpty()) {
            System.out.println("Paying " + paymentAmount + " using voucher " + voucherCode + ".");
            return true;
        }
        return false;
    }
}
