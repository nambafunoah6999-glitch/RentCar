import java.util.Scanner;

public class RentCar {
    
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        
        Car[] allCars = new Car[3];
        allCars[0] = new Car("Toyota", true);
        allCars[1] = new Car("Honda", true);
        allCars[2] = new Car("Ford", true);
        
        Customer[] allCustomers = new Customer[2];
        allCustomers[0] = new Customer("John", 25);
        allCustomers[1] = new Customer("Mary", 30);
        
        System.out.println("Welcome to Car Rental");
        System.out.println("Which car do you want?");
        
        for (int i = 0; i < allCars.length; i++) {
            if (allCars[i].available) {
                System.out.println((i + 1) + ". " + allCars[i].model);
            }
        }
        
        System.out.print("Enter car number: ");
        int carChoice = input.nextInt() - 1;
        
        System.out.println("\nWhich customer are you?");
        for (int i = 0; i < allCustomers.length; i++) {
            System.out.println((i + 1) + ". " + allCustomers[i].name);
        }
