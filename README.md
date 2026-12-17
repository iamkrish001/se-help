package de.haw.hamburg.sel.ex_observer;

import java.util.ArrayList;
import java.util.List;

/**
 * Observer pattern - SUBJECT.
 * Implements Booking «Subject» from our class diagram (ADR-001).
 * Keeps a list of observers and notifies them after every state change.
 * Only the part of Booking that the pattern touches is implemented here.
 */
public class Booking {
    private final String guestName;
    private final String guestEmail;
    private final String ownerEmail;
    private final int roomNumber;
    private String status = "PENDING";
    private final List<BookingObserver> observers = new ArrayList<>();

    public Booking(String guestName, String guestEmail, String ownerEmail, int roomNumber) {
        this.guestName = guestName;
        this.guestEmail = guestEmail;
        this.ownerEmail = ownerEmail;
        this.roomNumber = roomNumber;
    }

    public void attach(BookingObserver o) { observers.add(o); }

    public void detach(BookingObserver o) { observers.remove(o); }

    /** Tells every attached observer what happened. */
    private void notifyObservers(String event) {
        for (BookingObserver o : observers) {
            o.update(this, event);
        }
    }

    // State changes - each one notifies the observers (UC-01, UC-02, UC-03)
    public void confirm() {                 // UC-01 step 6-7
        status = "CONFIRMED";
        notifyObservers("CONFIRMED");
    }

    public void change() {                  // UC-03 step 6-7
        notifyObservers("CHANGED");
    }

    public void cancelByGuest() {           // UC-02 step 4-7
        status = "CANCELLED";
        notifyObservers("CANCELLED_BY_GUEST");
    }

    public void cancelByOwner() {           // UC-02 flow C
        status = "CANCELLED";
        notifyObservers("CANCELLED_BY_OWNER");
    }

    public String getGuestName()  { return guestName; }
    public String getGuestEmail() { return guestEmail; }
    public String getOwnerEmail() { return ownerEmail; }
    public int getRoomNumber()    { return roomNumber; }
    public String getStatus()     { return status; }
}










package de.haw.hamburg.sel.ex_observer;

/**
 * Observer pattern - CONCRETE OBSERVER 1.
 * Implements GuestNotifier «ConcreteObserver» from our class diagram (ADR-001).
 * Informs the guest about every change of their booking.
 */
public class GuestNotifier implements BookingObserver {
    @Override
    public void update(Booking booking, String event) {
        String text;
        switch (event) {
            case "CONFIRMED":          text = "Your booking for room " + booking.getRoomNumber() + " is confirmed. Receipt attached."; break;
            case "CHANGED":            text = "Your booking has been changed."; break;
            case "CANCELLED_BY_GUEST": text = "Your cancellation is confirmed."; break;
            case "CANCELLED_BY_OWNER": text = "The hotel has cancelled your booking. You get a full refund."; break;
            default: return;
        }
        System.out.println("[Email to guest " + booking.getGuestEmail() + "] " + text);
    }
}













package de.haw.hamburg.sel.ex_observer;

/**
 * Observer pattern - CONCRETE OBSERVER 2.
 * Implements OwnerNotifier «ConcreteObserver» from our class diagram (ADR-001).
 * Informs the owner only when a guest cancels (UC-02 step 6); ignores other events.
 */
public class OwnerNotifier implements BookingObserver {
    @Override
    public void update(Booking booking, String event) {
        if (event.equals("CANCELLED_BY_GUEST")) {
            System.out.println("[Email to owner " + booking.getOwnerEmail() + "] Guest "
                    + booking.getGuestName() + " cancelled the booking for room " + booking.getRoomNumber() + ".");
        }
    }
}














package de.haw.hamburg.sel.ex_observer;

/**
 * Demo of the Observer pattern on our hotel booking design (ADR-001).
 * Subject: Booking. Observer: BookingObserver.
 * Concrete observers: GuestNotifier, OwnerNotifier.
 * Adding a new channel (e.g. SMS) = one new class implementing BookingObserver,
 * no change to Booking.
 */
public class Main {
    public static void main(String[] args) {
        Booking booking = new Booking("Anna Schmidt", "anna@example.com", "owner@hotel-kiel.de", 12);
        booking.attach(new GuestNotifier());
        booking.attach(new OwnerNotifier());

        System.out.println("--- Guest pays, booking is confirmed ---");
        booking.confirm();

        System.out.println("\n--- Guest changes the dates ---");
        booking.change();

        System.out.println("\n--- Guest cancels ---");
        booking.cancelByGuest();

        System.out.println("\n--- Second booking, cancelled by the owner ---");
        Booking second = new Booking("Ben Weber", "ben@example.com", "owner@hotel-kiel.de", 7);
        second.attach(new GuestNotifier());
        second.attach(new OwnerNotifier());
        second.cancelByOwner();
    }
}





package de.haw.hamburg.sel.ex_observer;

/**
 * Observer pattern - OBSERVER (interface).
 * Everyone who must react when a booking changes implements this interface.
 * Implements BookingObserver «Observer» from our class diagram (ADR-001).
 */
public interface BookingObserver {
    /**
     * Called by the subject (Booking) after its state has changed.
     * @param booking the booking that changed
     * @param event   what happened: CONFIRMED, CHANGED,
     *                CANCELLED_BY_GUEST or CANCELLED_BY_OWNER
     */
    void update(Booking booking, String event);
}
