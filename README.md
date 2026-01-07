# integer-validation
Validating integer input with a do-while loop in C#.


```
Console.WriteLine("Enter an integer value between 5 and 10");
string? readNumeric;
bool validNumeric = false;
int numeric = 0;
bool validEntry = false;

do
{   
    readNumeric = Console.ReadLine();
    validNumeric = int.TryParse(readNumeric, out numeric);

    if (readNumeric != null)
    {
        if (validNumeric)
        {
            if (numeric >= 5 && numeric <= 10)
            {
                validEntry = true;
            } else
            {
                Console.WriteLine($"You entered {numeric}. Please enter a number between 5 and 10.");
            }
        } else
        {
            Console.WriteLine("Sorry, you entered an invalid number, please try again");
        }
    } else
    {
        Console.WriteLine("Sorry, you entered an invalid number, please try again");
    }
} while(validEntry == false);

Console.WriteLine($"Your input value ({numeric}) has been accepted.");
```
