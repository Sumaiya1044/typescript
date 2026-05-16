2. How do Pick and Omit utility types prevent code duplication while creating specialized "slices" of a master interface? Discuss how this keeps your code DRY (Don't Repeat Yourself)? 

## Pick Utility Type
Pick utility type is used to create a new type by selecting only specific properties from a master interface. It helps developers reuse existing structures instead of writing the same properties again. This reduces repetition and keeps the code organized and maintainable.

## Omit Utility Type
Omit utility type is used to create a new type by removing certain properties from an existing interface. Instead of manually creating a separate interface without those fields, developers can simply exclude unwanted properties. This saves time and reduces unnecessary duplicate code.

### Preventing Code Duplication
Both Pick and Omit prevent code duplication by allowing developers to derive multiple specialized types from one central interface. Since all types are connected to the original structure, there is no need to rewrite similar property definitions repeatedly.

### Keeping Code DRY
These utility types support the DRY (Don’t Repeat Yourself) principle because they maintain a single source of truth. If the main interface changes, all related types automatically stay updated. This improves consistency, reduces bugs, and makes the codebase cleaner, easier to maintain, and more scalable.
