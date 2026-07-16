# MyBookCatalog

A simple Android application that displays a catalog of books and shows detailed information for each book.

## Features
- **Book List**: Displays a list of books with their titles.
- **Detail View**: Shows the title, author, and a brief description of the selected book.

## Development Process
1.  **Project Setup**: Initialized an Android project with a single activity (`MainActivity`).
2.  **Data Modeling**: Created a `Book` class to represent book entities.
3.  **UI Design**:
    - Updated `activity_main.xml` with a `ListView` to show books.
    - Created `activity_book_detail.xml` for the book details screen.
4.  **Navigation Implementation**:
    - Modified `MainActivity` to populate the list with `Book` objects.
    - Added an `OnItemClickListener` to `MainActivity`'s `ListView` to navigate to `BookDetailActivity` using an `Intent`.
5.  **Manifest Update**: Registered `BookDetailActivity` in `AndroidManifest.xml`.

## How to Run
1.  Open the project in Android Studio.
2.  Sync the project with Gradle files.
3.  Run the application on an emulator or a physical Android device.
