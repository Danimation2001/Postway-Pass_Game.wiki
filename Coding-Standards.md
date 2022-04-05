# PascalCasing
When naming a method/function, class, or struct, use PascalCasing. PascalCasing implies a capital letter for the start of each word. E.g. `private void TakeDamage` note both "Take" and "Damage" begin with a capital.

# camelCasing
When naming a variable, use camelCasing. E.g. `public float playerHealth`.

# Private Variables
If you want to create a private variable (a variable that is not accessable by other scripts), use camelCasing to name it but prefix the name of the variable with an underscore "_". E.g. `private string _playerName`. If you would like to still access a private variable from the Unity Inspector window, add `[SerializeField]` to the line above the variable declaration.