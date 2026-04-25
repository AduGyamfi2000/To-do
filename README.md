# To-Do App

A simple to-do application created using Dart and Flutter.

## Features

- ✅ Add new tasks with title and description
- ✅ Mark tasks as complete/incomplete
- ✅ Delete tasks
- ✅ Clean and intuitive UI
- ✅ Responsive design

## Project Structure

```
lib/
  ├── main.dart           # Main application and UI
  └── models/
      └── todo.dart       # Todo model class
```

## Getting Started

### Prerequisites

- Flutter SDK (3.0.0 or higher)
- Dart SDK

### Installation

1. Clone the repository:
   ```bash
   git clone <repo-url>
   cd To-do
   ```

2. Get dependencies:
   ```bash
   flutter pub get
   ```

3. Run the app:
   ```bash
   flutter run
   ```

## Usage

- **Add Task**: Tap the floating action button (+) to add a new task
- **Complete Task**: Check the checkbox next to a task to mark it as complete
- **Delete Task**: Tap the delete icon to remove a task
- **View Details**: Tasks show title and optional description

## Architecture

The app uses a simple state management approach with:
- `StatefulWidget` for managing task state
- `Todo` model class for data structure
- Material Design 3 for UI components

## Dependencies

- `flutter` - Flutter framework
- `cupertino_icons` - iOS-style icons

## License

This project is open source and available under the MIT License.
