# PascalCasing
When naming a method/function, class, or struct, use PascalCasing. PascalCasing implies a capital letter for the start of each word. E.g. `private void TakeDamage` note both "Take" and "Damage" begin with a capital.

# camelCasing
When naming a variable, use camelCasing. E.g. `public float playerHealth`.

# Private Variables
If you want to create a private variable (a variable that is not accessable by other scripts), use camelCasing to name it but prefix the name of the variable with an underscore "_". E.g. `private string _playerName`. If you would like to still access a private variable from the Unity Inspector window, add `[SerializeField]` to the line above the variable declaration.

# Commenting
Please, _**please**_ comment your code. It not only helps all of us understand what the code does but it also helps you remember weeks down the road too. You can single-line comment with `//`, followed by the comment, and multi-line comment with `/*` at the beginning and `*/` at the end of the comment.

If you write some code and later come up with a better way of writing it or maybe you want to test something out but don't want to delete your code outright, you can comment out code blocks using multi-line comments. That way, if you want to get that code functioning again, you just need to un-comment it rather than type it again.