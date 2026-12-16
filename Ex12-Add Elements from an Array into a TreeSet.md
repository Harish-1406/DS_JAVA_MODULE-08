# Ex12 Add Elements from an Array into a TreeSet
## DATE: 13-10-2026
## AIM:
To write a Java program that adds elements from an array into a TreeSet and displays the elements in sorted order.
## Algorithm
1. Start the program.
2. Initialize an array with integer elements.
3. Create an empty TreeSet.
4. Add all elements from the array into the TreeSet.
5. Display the elements of the TreeSet (which are automatically sorted).
6. Stop the program.
 

## Program:
```c
/*
Program that adds elements from an array into a TreeSet and displays the elements in sorted order.
Developed by: 
RegisterNumber:  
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

<img width="624" height="436" alt="image" src="https://github.com/user-attachments/assets/a1d36dc0-db85-407c-ace9-d13126f2754b" />


## Result:
The program successfully adds elements from an array into a TreeSet.
