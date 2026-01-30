
**Experiment 3: Study of Tuple in Python** 
**Name:** Nakshatra Parshwanath **PRN:** 25070123132

**AIM**: **To study the tuple data type in Python and understand its properties, creation, and basic operations.**

**THEORY**:
A tuple is a built-in data type in Python used to store multiple values in a single variable. Tuples are written using parentheses () and elements are separated by commas.

Characteristics of Tuple
1. Tuples are ordered
2. Tuples are immutable (cannot be changed after creation)
3. Tuples can store different data types
4. Tuples support indexing, slicing, concatenation, repetition, and built-in functions
Because tuples are immutable, they are memory-efficient and faster compared to lists. Tuples are commonly used when data should not be modified, such as fixed records, marks, coordinates, etc.

**ALGORITHM**:

*Program 1: Creation of Tuple with Different Data Types*

       Start
       Create a tuple with integer, float, boolean, and string values
       Print the tuple
       Display results

*Program 2: Accessing Tuple Elements using Indexing*

        Start
        Create a tuple of fruits
        Access element using positive indexing
        Access element using negative indexing
        Display the results
       
*Program 3: Demonstration of Immutability (List vs Tuple)*
           
        Start
        Create a list of elements
        Modify an element using index
        Print the modified list
        Observe that modification works only for list
       
*Program 4: Tuple Repetition and Difference between (10)*5 and (10,)*5*

        Start
        Create a tuple using (10,)*5
        Create a variable using (10)*5
        Print both results
        Create a list and repeat it using *
        Display output

*Program 5: Tuple Concatenation and Memory Location*

          Start
          Create two tuples
          Concatenate them using +
          Store the result in a new tuple
          Display the concatenated tuple

*Program 6: Demonstrating Immutability using id()*

           Start
           Create a tuple
           Print its memory location using id()
           Add a new element using concatenation
           Print new memory location
           Observe that memory location changes

*Program 7: List Modification and Memory Location*

          Start
          Create a list
          Print its memory location
          Add new elements using +=
          Print memory location again
          Observe that memory location remains same

*Program 8: Tuple Operations on Marks*

          Start
          Create a tuple containing marks
          Find maximum marks
          Find minimum marks
          Find total number of subjects
          Calculate average marks
          Sort the marks
          Display all results

*Program 9: Tuple Unpacking (Student Record)*

          Start
          Create a tuple containing subject, marks, and grade
          Unpack tuple into separate variables
          Display each value
          Take input marks from user
          Check if marks are greater than 75
          Display result

*Program 10: Counting Elements in Tuple (Attendance)*

          Start
          Create a tuple representing attendance
          Count number of present days using count()
          Count number of absent days
          Check if employee was absent at least once
          Display results

**CONCLUSION:**

We learned how to create tuples, access their elements using indexing, and perform operations such as concatenation, repetition, counting, and tuple unpacking. The immutability property of tuples was clearly understood by comparing tuples with lists and observing memory locations using the id() function. Built-in functions like max(), min(), len(), sum(), and count() were also used effectively. Thus, this experiment helped in understanding how tuples are efficiently used to store fixed and unchangeable data in Python programs.
