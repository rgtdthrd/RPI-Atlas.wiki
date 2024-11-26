# Project Overview

## Introduction
This project is an innovative campus navigation application designed to assist users in efficiently navigating their surroundings. The app includes features such as real-time ETA calculation, a settings page for personalized configurations, and the ability to manage accessibility and walking speeds dynamically.

## Features
### 1. Display ETA
The app provides users with real-time Estimated Time of Arrival (ETA) based on their current speed and destination.

### 2. Settings Menu
A user-friendly settings page allows users to configure:
- **Accessibility Mode**: Toggle between accessibility-friendly options.
- **Walking Speed Input**: Choose between Walking, Biking, and Scootering modes to adjust speed calculations.

### 3. PlacePin Functionality
Users can add markers to specific locations on the map for easy navigation.

## Architecture and Design
### Global Variables
Two global variables, `currentSpeed` and `AccessibilityMode`, ensure settings persist throughout the app's lifecycle. These variables are initialized in the MainActivity using Shared Preferences for data storage.

### Core Components
#### **MainActivity**
Handles primary application logic, such as initializing the map and setting up user interactions.

#### **SettingPage**
An independent page for managing user preferences, accessible through the main interface.

#### **Edge and EdgeView**
Manages and visualizes paths on the map. Each `Edge` has its own `EdgeView` to ensure modularity and maintainability.

### Data Persistence
Settings are stored locally using Shared Preferences, ensuring that configurations such as `AccessibilityMode` and `currentSpeed` are retained between app sessions.

## Implementation Details
### Key Classes
1. **Edge**: Represents a path segment on the map.
2. **EdgeView**: Handles the graphical rendering of edges.
3. **Graph**: Manages nodes and edges for map navigation.
4. **SettingPage**: Implements the settings interface.

### Data Flow
1. User inputs are captured through the interface.
2. The settings page modifies global variables.
3. Calculations such as ETA dynamically update based on user settings.

## Setup Instructions
1. Clone the repository:
   ```bash
   git clone https://github.com/your-repo-name
   ```
2. Open the project in Android Studio.
3. Configure your emulator or connect a physical device.
4. Run the application.

## Contribution Guidelines
We welcome contributions to enhance the app’s functionality and usability. Please follow these steps:
1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Submit a pull request with a detailed explanation of your changes.

## Future Enhancements
1. **Real-Time Navigation**: Integrate GPS navigation for turn-by-turn directions.
2. **Dynamic Route Suggestions**: Offer alternative routes based on user preferences.
