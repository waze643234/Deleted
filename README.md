```csharp
namespace Basics {
    internal class Program {
        static void Main(string[] args) {
            Console.Write("Введіть текст: ");
            string text = Console.ReadLine();

            Console.Write("Введіть кількість слів для видалення (X): ");
            int x = int.Parse(Console.ReadLine());

            string[] words = text.Split(' ');

            string result = "";
            for (int i = x; i < words.Length; i++) {
                result += words[i];
                if (i < words.Length - 1) {
                    result += " ";
                }
            }

            Console.WriteLine($"Результат: {result}");
        }
    }
}
