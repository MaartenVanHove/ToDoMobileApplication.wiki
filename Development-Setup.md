📋 Prerequisites
Before you begin, ensure you have the following installed on your machine:

* Flutter SDK: ^3.19.0 (Latest stable recommended)

* Dart SDK: ^3.3.0

* Android Studio / VS Code (with Flutter & Dart extensions)

* CocoaPods (Only for macOS/iOS development)

* SQLite Viewer: (Optional, recommended for debugging the local DB)


🚀 Getting Started

1. Clone the Repository
Open your terminal and run the following:

Bash
git clone https://github.com/MaartenVanHove/ToDoMobileApplication
cd first_project

2. Install Dependencies
Fetch the required packages from Pub.dev:

Bash flutter: "pub get"

3. Database Initialization
Since this app uses sqflite, the database schema is created automatically on the first run. However, if you are testing migrations, you may need to clear app data or increment the version in database_helper.dart.