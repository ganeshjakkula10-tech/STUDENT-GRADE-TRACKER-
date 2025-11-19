import java.util.ArrayList;
import java.util.Scanner;

public class StudentGradeTracker {

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        ArrayList<Integer> grades = new ArrayList<>();
        int choice;

        do {
            System.out.println("\n--- Student Grade Tracker ---");
            System.out.println("1. Add Grade");
            System.out.println("2. View Summary Report");
            System.out.println("3. Exit");
            System.out.print("Enter your choice: ");
            choice = sc.nextInt();

            switch (choice) {
                case 1:
                    System.out.print("Enter grade (0–100): ");
                    int grade = sc.nextInt();
                    if (grade >= 0 && grade <= 100) {
                        grades.add(grade);
                        System.out.println("Grade added successfully.");
                    } else {
                        System.out.println("Invalid grade! Enter a value between 0 and 100.");
                    }
                    break;

                case 2:
                    if (grades.isEmpty()) {
                        System.out.println("No grades available yet.");
                    } else {
                        displaySummary(grades);
                    }
                    break;

                case 3:
                    System.out.println("Exiting program...");
                    break;

                default:
                    System.out.println("Invalid choice. Try again.");
            }

        } while (choice != 3);

        sc.close();
    }

    // Method to display summary
    public static void displaySummary(ArrayList<Integer> grades) {
        int total = 0;
        int highest = grades.get(0);
        int lowest = grades.get(0);

        for (int g : grades) {
            total += g;
            if (g > highest)
                highest = g;
            if (g < lowest)
                lowest = g;
        }

        double average = (double) total / grades.size();

        System.out.println("\n--- Summary Report ---");
        System.out.println("Total Students: " + grades.size());
        System.out.println("Grades: " + grades);
        System.out.println("Average Score: " + average);
        System.out.println("Highest Score: " + highest);
        System.out.println("Lowest Score: " + lowest);
    }
}
