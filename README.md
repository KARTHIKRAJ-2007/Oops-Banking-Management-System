# Oops-Banking-Managemimport java.util.ArrayList;
import java.util.Scanner;

interface BankingOperations {
    void deposit(double amount);
    void withdraw(double amount);
    void checkBalance();
}

abstract class BankAccount implements BankingOperations {
    private final String accountNumber;
    private String accountHolder;
    protected double balance;
    private final ArrayList<String> transactions = new ArrayList<>();

    public BankAccount(String accountNumber, String accountHolder, double openingBalance) {
        this.accountNumber = accountNumber;
        this.accountHolder = accountHolder;
        this.balance = openingBalance;
        transactions.add("Account opened with balance: " + openingBalance);
    }

    public String getAccountNumber() { return accountNumber; }
    public String getAccountHolder() { return accountHolder; }

    public void setAccountHolder(String accountHolder) {
        if (accountHolder == null || accountHolder.trim().isEmpty())
            throw new IllegalArgumentException("Name cannot be empty.");
        this.accountHolder = accountHolder.trim();
    }

    protected void addTransaction(String message) { transactions.add(message); }

    public void showTransactions() {
        System.out.println("\\n--- Transaction History ---");
        for (String transaction : transactions) System.out.println(transaction);
    }

    @Override
    public void deposit(double amount) {
        if (amount <= 0) throw new IllegalArgumentException("Amount must be greater than zero.");
        balance += amount;
        addTransaction("Deposited: " + amount);
        System.out.println("Deposit successful.");
    }

    @Override
    public void withdraw(double amount) {
        if (amount <= 0) throw new IllegalArgumentException("Amount must be greater than zero.");
        if (amount > balance) throw new IllegalArgumentException("Insufficient balance.");
        balance -= amount;
        addTransaction("Withdrawn: " + amount);
        System.out.println("Withdrawal successful.");
    }

    @Override
    public void checkBalance() {
        System.out.printf("Available balance: %.2f%n", balance);
    }

    public abstract void displayAccountDetails();
}

class SavingsAccount extends BankAccount {
    private final double interestRate;

    public SavingsAccount(String number, String holder, double openingBalance, double rate) {
        super(number, holder, openingBalance);
        interestRate = rate;
    }

    @Override
    public void displayAccountDetails() {
        System.out.println("\\nAccount Type: Savings Account");
        System.out.println("Account Number: " + getAccountNumber());
        System.out.println("Account Holder: " + getAccountHolder());
        System.out.printf("Balance: %.2f%n", balance);
        System.out.println("Interest Rate: " + interestRate + "%");
    }
}

class CurrentAccount extends BankAccount {
    private final double overdraftLimit;

    public CurrentAccount(String number, String holder, double openingBalance, double limit) {
        super(number, holder, openingBalance);
        overdraftLimit = limit;
    }

    @Override
    public void withdraw(double amount) {
        if (amount <= 0) throw new IllegalArgumentException("Amount must be greater than zero.");
        if (amount > balance + overdraftLimit)
            throw new IllegalArgumentException("Amount exceeds the demo overdraft limit.");
        balance -= amount;
        addTransaction("Withdrawn: " + amount);
        System.out.println("Withdrawal successful.");
    }

    @Override
    public void displayAccountDetails() {
        System.out.println("\\nAccount Type: Current Account");
        System.out.println("Account Number: " + getAccountNumber());
        System.out.println("Account Holder: " + getAccountHolder());
        System.out.printf("Balance: %.2f%n", balance);
        System.out.printf("Overdraft Limit: %.2f%n", overdraftLimit);
    }
}

public class Main {
    private static final Scanner scanner = new Scanner(System.in);
    private static final ArrayList<BankAccount> accounts = new ArrayList<>();

    public static void main(String[] args) {
        accounts.add(new SavingsAccount("S101", "Arun", 5000, 4.0));
        accounts.add(new CurrentAccount("C102", "Priya", 8000, 2000));

        int choice;
        do {
            showMenu();
            choice = readInt("Enter your choice: ");
            try {
                switch (choice) {
                    case 1: createAccount(); break;
                    case 2: getAccount().deposit(readDouble("Enter deposit amount: ")); break;
                    case 3: getAccount().withdraw(readDouble("Enter withdrawal amount: ")); break;
                    case 4: getAccount().checkBalance(); break;
                    case 5: getAccount().displayAccountDetails(); break;
                    case 6: getAccount().showTransactions(); break;
                    case 0: System.out.println("Thank you for using the demo banking system."); break;
                    default: System.out.println("Invalid choice.");
                }
            } catch (IllegalArgumentException e) {
                System.out.println("Error: " + e.getMessage());
            }
        } while (choice != 0);
        scanner.close();
    }

    private static void showMenu() {
        System.out.println("\\n===== BANKING MANAGEMENT SYSTEM =====");
        System.out.println("1. Create Account");
        System.out.println("2. Deposit");
        System.out.println("3. Withdraw");
        System.out.println("4. Check Balance");
        System.out.println("5. Display Account Details");
        System.out.println("6. View Transaction History");
        System.out.println("0. Exit");
    }

    private static void createAccount() {
        System.out.print("Enter account number: ");
        String number = scanner.nextLine().trim();
        if (findAccount(number) != null)
            throw new IllegalArgumentException("Account number already exists.");

        System.out.print("Enter account holder name: ");
        String name = scanner.nextLine().trim();
        if (name.isEmpty()) throw new IllegalArgumentException("Name cannot be empty.");

        double opening = readDouble("Enter opening balance: ");
        if (opening < 0) throw new IllegalArgumentException("Opening balance cannot be negative.");

        System.out.println("1. Savings Account");
        System.out.println("2. Current Account");
        int type = readInt("Choose account type: ");
        if (type == 1) accounts.add(new SavingsAccount(number, name, opening, 4.0));
        else if (type == 2) accounts.add(new CurrentAccount(number, name, opening, 2000));
        else throw new IllegalArgumentException("Invalid account type.");
        System.out.println("Account created successfully.");
    }

    private static BankAccount getAccount() {
        System.out.print("Enter account number: ");
        String number = scanner.nextLine().trim();
        BankAccount account = findAccount(number);
        if (account == null) throw new IllegalArgumentException("Account not found.");
        return account;
    }

    private static BankAccount findAccount(String number) {
        for (BankAccount account : accounts)
            if (account.getAccountNumber().equalsIgnoreCase(number)) return account;
        return null;
    }

    private static int readInt(String prompt) {
        System.out.print(prompt);
        while (!scanner.hasNextInt()) {
            System.out.print("Enter a valid whole number: ");
            scanner.next();
        }
        int value = scanner.nextInt();
        scanner.nextLine();
        return value;
    }

    private static double readDouble(String prompt) {
        System.out.print(prompt);
        while (!scanner.hasNextDouble()) {
            System.out.print("Enter a valid amount: ");
            scanner.next();
        }
        double value = scanner.nextDouble();
        scanner.nextLine();
        return value;
    }
