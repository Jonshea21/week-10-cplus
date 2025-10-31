using System;
using System.Linq; // Used for efficient Min, Max, and Sum calculations

class GradeAnalysisProgram
{
    // --- Input Helper Function ---

    /// <summary>
    /// Prompts the user for integer input and validates it.
    /// </summary>
    /// <param name="prompt">The text prompt displayed to the user.</param>
    /// <returns>A validated integer value.</returns>
    static int GetValidIntInput(string prompt)
    {
        int result;
        Console.Write(prompt);
        // Loop until a valid integer is entered
        while (!int.TryParse(Console.ReadLine(), out result) || result < 0)
        {
            Console.WriteLine("Invalid input. Please enter a non-negative whole number.");
            Console.Write(prompt);
        }
        return result;
    }

    // --- PART 1: Grade Book Application and Statistical Analysis ---
    
    /// <summary>
    /// Performs statistical analysis (Max, Min, Average) on an array of student grades 
    /// and displays the results along with the student who achieved the max score.
    /// </summary>
    static void GradeAnalysis(string[] students, int[] grades)
    {
        Console.WriteLine("\n==============================================");
        Console.WriteLine("    Part 1: Student Grade Analysis");
        Console.WriteLine("==============================================");
        
        // 1. Display all grades
        Console.WriteLine("\n--- Gradebook Summary ---");
        for (int i = 0; i < grades.Length; i++)
        {
            Console.WriteLine($"{students[i],-15}: {grades[i]}");
        }

        // 2. Statistical Analysis: Min, Max, Average
        if (grades.Length == 0)
        {
             Console.WriteLine("\nNo grades to analyze.");
             return;
        }

        // Manual calculation for Maximum value (to demonstrate array looping)
        int maxGrade = grades[0];
        string topStudent = students[0];
        for (int i = 1; i < grades.Length; i++)
        {
            if (grades[i] > maxGrade)
            {
                maxGrade = grades[i];
                topStudent = students[i];
            }
        }
        
        // Using System.Linq for simplicity for min and average
        int minGrade = grades.Min(); 
        double averageGrade = grades.Sum() / (double)grades.Length; 

        Console.WriteLine("\n--- Statistical Analysis ---");
        Console.WriteLine($"Highest Grade : {maxGrade} (Student: {topStudent})");
        Console.WriteLine($"Lowest Grade  : {minGrade}");
        Console.WriteLine($"Class Average : {averageGrade:F2}");
        
        // 3. Extra Feature (Innovation): Identify Passing Grades (>= 70)
        int passingCount = grades.Count(g => g >= 70);
        Console.WriteLine($"\n--- Extra Feature ---");
        Console.WriteLine($"Number of Passing Grades (>=70): {passingCount}");
    }

    // --- PART 2: Matrix Operations with Multi-dimensional Arrays (Utility) ---
    
    /// <summary>
    /// Displays a 2D integer matrix in a readable console format.
    /// </summary>
    static void DisplayMatrix(int[,] matrix)
    {
        for (int i = 0; i < matrix.GetLength(0); i++) // Loop through rows (dimension 0)
        {
            Console.Write("[");
            for (int j = 0; j < matrix.GetLength(1); j++) // Loop through columns (dimension 1)
            {
                Console.Write($"{matrix[i, j],3}"); // Print element with padding
            }
            Console.WriteLine(" ]");
        }
    }
    
    /// <summary>
    /// Adds two matrices (Matrix A + Matrix B) and returns the result.
    /// Assumes both matrices have the same dimensions.
    /// </summary>
    static int[,] AddMatrices(int[,] a, int[,] b)
    {
        int rows = a.GetLength(0);
        int cols = a.GetLength(1);
        int[,] result = new int[rows, cols]; 

        for (int i = 0; i < rows; i++)
        {
            for (int j = 0; j < cols; j++)
            {
                // Perform the addition element by element
                result[i, j] = a[i, j] + b[i, j]; 
            }
        }

        return result;
    }

    static void MatrixOperationsDemo(int[,] matrix1, int[,] matrix2)
    {
        Console.WriteLine("\n==============================================");
        Console.WriteLine("    Part 2: Matrix Operations (3x3 Demo)");
        Console.WriteLine("==============================================");
        
        Console.WriteLine("\nMatrix A:");
        DisplayMatrix(matrix1);
        
        Console.WriteLine("\nMatrix B:");
        DisplayMatrix(matrix2);

        // Perform matrix addition
        int[,] sumMatrix = AddMatrices(matrix1, matrix2);
        Console.WriteLine("\nMatrix A + Matrix B (Sum):");
        DisplayMatrix(sumMatrix);
        
        // Extra Feature (Innovation): Calculate Primary Diagonal Sum
        int diagonalSum = 0;
        // Check if it's a square matrix before calculating diagonal sum
        if (matrix1.GetLength(0) == matrix1.GetLength(1))
        {
            int size = matrix1.GetLength(0); 
            for (int i = 0; i < size; i++)
            {
                diagonalSum += matrix1[i, i];
            }
            Console.WriteLine($"\nSum of Primary Diagonal in Matrix A: {diagonalSum}");
        }
        else
        {
            Console.WriteLine("\nMatrix A is not square, skipping diagonal sum.");
        }
    }

    // --- Main Entry Point (Handles User Input) ---
    
    static void Main()
    {
        Console.WriteLine("--- C# Array Analysis Program Initialized ---");
        
        // --- Input Collection for Grade Analysis ---
        int studentCount = GetValidIntInput("Enter the number of students to analyze: ");

        string[] studentNames = new string[studentCount];
        int[] studentGrades = new int[studentCount];
        
        for (int i = 0; i < studentCount; i++)
        {
            Console.WriteLine($"\n--- Entering data for Student {i + 1} ---");
            Console.Write($"Enter Name for Student {i + 1}: ");
            studentNames[i] = Console.ReadLine();
            
            // Get valid grade input (non-negative integer)
            studentGrades[i] = GetValidIntInput($"Enter Grade for {studentNames[i]} (0-100): ");
        }

        // Call the analysis method with user-provided data
        GradeAnalysis(studentNames, studentGrades);

        // --- Hardcoded Data for Matrix Operations Demo ---
        // This part remains hardcoded as it primarily demonstrates the use of 2D arrays (matrices).
        int[,] matrixA = // Rectangular array (3x3)
        {
            { 1, 0, 0 },
            { 0, 2, 0 },
            { 0, 0, 3 }
        };

        int[,] matrixB = // Rectangular array (3x3)
        {
            { 5, 5, 5 },
            { 5, 5, 5 },
            { 5, 5, 5 }
        };

        MatrixOperationsDemo(matrixA, matrixB);

        Console.WriteLine("\nProgram finished. Press any key to exit.");
        Console.ReadKey();
    }
}
