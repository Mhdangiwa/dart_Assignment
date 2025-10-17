[10/17, 12:11 PM] ChatGPT: Here’s the *completed Dart Assignment* covering *Tasks 1 to 5*:

---

*1. Define Variables*
```dart
void main() {
  int age = 25;
  double height = 5.9;
  String name = "Alex";
  bool isStudent = true;
  List<int> numbers = [1, 2, 3, 4, 5];

  print("Age: age");
  print("Height:height");
  print("Name: name");
  print("Is Student:isStudent");
  print("Numbers: numbers");

  convertAndDisplay("42");

  checkNumber(0);
  checkVotingEligibility(20);
  printDayOfWeek(3);

  printNumbersFor();
  printNumbersWhile();
  printNumbersDoWhile();

  checkList([5, 13, 102]);
“`

—

*2. Type Conversion*
“`dart
int stringToInt(String input) => int.tryParse(input) ?? 0;
double stringToDouble(String input) => double.tryParse(input) ?? 0.0;

String intToString(int value) => value.toString();
double intToDouble(int value) => value.toDouble();
“`

—

*3. Conversion Function*
“`dart
void convertAndDisplay(String number) 
  int intValue = stringToInt(number);
  double doubleValue = stringToDouble(number);
  print("Integer:intValue");
  print("Double: $doubleValue");
}
```

---

*4. Control Flow*
```dart
void checkNumber(int num) {
  if (num > 0) {
    print("Positive");
  } else if (num < 0) {
    print("Negative");
  } else {
    print("Zero");
  }
}

void checkVotingEligibility(int age) {
[10/17, 12:11 PM] ChatGPT: print("Eligible to vote");
   else 
    print("Not eligible");
  

void printDayOfWeek(int day) 
  switch (day) 
    case 1:
      print("Monday");
      break;
    case 2:
      print("Tuesday");
      break;
    case 3:
      print("Wednesday");
      break;
    case 4:
      print("Thursday");
      break;
    case 5:
      print("Friday");
      break;
    case 6:
      print("Saturday");
      break;
    case 7:
      print("Sunday");
      break;
    default:
      print("Invalid day");
  

void printNumbersFor() 
  for (int i = 1; i <= 10; i++) 
    print(i);
  

void printNumbersWhile() 
  int i = 10;
  while (i >= 1) 
    print(i);
    i–;
  

void printNumbersDoWhile() 
  int i = 1;
  do 
    print(i);
    i++;
   while (i <= 5);
“`

—

*5. Combine Data     Control Flow*
“`dart
void checkList(List<int> nums) 
  for (int num in nums) 
    print("Number:num");
    if (num % 2 == 0) {
      print("Even");
    } else {
      print("Odd");
    }

    switch (num) {
      case >= 1 && <= 10:
        print("Small");
        break;
      case >= 11 && <= 100:
        print("Medium");
        break;
      default:
        print("Large");
    }
  }
}
```

---

Let me know if you want this in a file or help uploading it to GitHub!
