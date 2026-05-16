3. How do Generics allow you to build reusable components and functions that stay strictly typed regardless of the data structures passed in?

# Generics in TypeScript
Generics in TypeScript allow developers to create reusable functions, classes, and components that can work with any type of data while still maintaining strong type safety. Instead of writing separate code for strings, numbers, arrays, or objects, developers can write one flexible structure that automatically adapts to different data types. This makes programming more efficient and reduces unnecessary repetition.

# Reusability and Flexibility
One of the biggest advantages of generics is reusability. A single generic function or component can be used in many different situations without changing its core logic. Whether the data is a number, string, object, or custom interface, the same generic structure can handle it smoothly. This flexibility helps developers build scalable and organized applications more easily.

# Maintaining Strict Type Safety
Although generics are flexible, they still preserve strict typing. TypeScript remembers the exact type passed into the generic structure and ensures that all operations follow that type correctly. This prevents type mismatches and reduces runtime errors. As a result, developers get both flexibility and reliability at the same time.

# Supporting Clean and Maintainable Code
Generics also help keep code clean and maintainable by reducing duplicate implementations. Instead of creating multiple versions of the same function for different data types, developers can create one generic solution. This supports the DRY (Don’t Repeat Yourself) principle and makes the codebase easier to understand, update, and manage in large projects.
