<img width="524" height="550" alt="image" src="https://github.com/user-attachments/assets/98ec4825-a2e8-44a2-836d-9c49248a9c03" /># Ex11 Convert HashSet to ArrayList in Java
## DATE: 09-10-2026
## AIM:
To convert a collection of distinct integers stored in a HashSet into an ArrayList and display its contents.
## Algorithm
1. Start the program.
2. Create a HashSet to store a collection of distinct integers.
3. Add a few integers to the HashSet.
4. Create an ArrayList and initialize it with the elements of the HashSet.
5. Display the elements of both HashSet and ArrayList and End the program.
  

## Program:
```c
/*
Program to To convert a collection of distinct integers stored in a HashSet into an ArrayList and display its contents.
Developed by: Harish P K
RegisterNumber:  212224040104
*/

import java.util.*;

public class HashSetToArrayList {

    public static ArrayList<Integer> convertToArrayList(HashSet<Integer> set) {
        // Type Your Code Here.
        return new ArrayList<>(set);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        HashSet<Integer> set = new HashSet<>();
        for (int i = 0; i < n; i++) {
            int num = sc.nextInt();
            set.add(num);
        }

        ArrayList<Integer> list = convertToArrayList(set);
        System.out.println("ArrayList contents:");
        for (int num : list) {
            System.out.print(num + " ");
        }
        sc.close();
    }
}


```

## Output:

<img width="524" height="550" alt="image" src="https://github.com/user-attachments/assets/2b541b90-d9eb-4d82-b882-d13e531d8523" />


## Result:
The program successfully converts a collection of distinct integers stored in a HashSet into an ArrayList
