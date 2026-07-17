# Relational Operators in Java

## 📖 Overview
This Java program demonstrates the use of **relational operators**. It compares two integer variables (`x` and `y`) using different comparison operators and prints the results.

## 🚀 Features
- Demonstrates all basic relational operators.
- Compares two integer values.
- Prints boolean (`true`/`false`) results.
- Beginner-friendly Java example.

## 🛠️ Technologies Used
- Java
- JDK 8 or later

## 📂 Project Structure

```text
RelationalOperators/
│── RelationalOperators.java
│── README.md
```

## 💻 Code

```java
public class RelationalOperators {

    public static void main(String args[]) {

        int x = 10, y = 5;

        System.out.println("x > y : " + (x > y));
        System.out.println("x < y : " + (x < y));
        System.out.println("x >= y : " + (x >= y));
        System.out.println("x <= y : " + (x <= y));
        System.out.println("x == y : " + (x == y));
        System.out.println("x != y : " + (x != y));
    }
}
```

## ▶️ How to Run

1. Save the file as `RelationalOperators.java`.
2. Open a terminal in the project directory.
3. Compile the program:

```bash
javac RelationalOperators.java
```

4. Run the program:

```bash
java RelationalOperators
```

## 📌 Sample Output

```text
x > y : true
x < y : false
x >= y : true
x <= y : false
x == y : false
x != y : true
```

## 📚 Relational Operators Used

| Operator | Description | Example |
|----------|-------------|---------|
| `>` | Greater than | `x > y` |
| `<` | Less than | `x < y` |
| `>=` | Greater than or equal to | `x >= y` |
| `<=` | Less than or equal to | `x <= y` |
| `==` | Equal to | `x == y` |
| `!=` | Not equal to | `x != y` |

## 🎯 Learning Outcome

This project helps beginners understand:
- How relational operators work in Java.
- How comparison expressions return boolean values (`true` or `false`).
- Basic Java syntax for conditional comparisons.

## 📄 License

This project is open source and available under the MIT License.
