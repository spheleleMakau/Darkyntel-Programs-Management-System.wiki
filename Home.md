# Darkyntel Management System Wiki

## Table of Contents
1. [Introduction](#introduction)
2. [Features](#features)
3. [Setup](#setup)
4. [User Authentication](#user-authentication)
5. [Dashboard](#dashboard)
6. [School Management](#school-management)
7. [Program Management](#program-management)
8. [Participant Management](#participant-management)
9. [Results](#results)
10. [View Results](#view-results)
11. [Logout and Exit](#logout-and-exit)
12. [Contributing](#contributing)
13. [Contact](#contact)

## Introduction
Welcome to the Darkyntel Management System Wiki! This resource provides comprehensive documentation for the ongoing project aimed at simplifying event management tasks for Darkyntel NPO.

## Features
1. **User Authentication:**
   - Users can log in using their email and password.
   - Registration and password reset functionalities are under development.

2. **Dashboard:**
   - Upon successful login, users are directed to the dashboard.
   - The dashboard provides an overview of relevant information.

3. **School Management:**
    - The "Schools" section enables users to manage school details,

3. **Program Management:**
   - Users can access the "Program" section to manage program details.
   - Form fields include program name, duration, charges, and description.
   - Functionalities such as save, update, delete, clear, and search are implemented.

4. **Participant Management:**
   - The "Participant" section enables users to manage participant details, including names and IDs.
   - Additional participant-related functionalities are under development.

5. **Results:**
   - The "Results" section allows users to manage event results.

6. **View Results:**
   - Users can view participant results in the "View Results" section.

7. **Logout and Exit:**
   - "Logout" enables users to securely log out from the system.
   - "Exit" closes the application.

## Setup
Follow these steps to run the Darkyntel Management System on your local machine:

1. Clone the repository:

   ```bash
   git clone https://github.com/SpheleleMakau/Darkyntel-Management-System.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Darkyntel-Management-System
   ```

3. Run the script:

   ```bash
   python3 dashboard.py
   ```

## User Authentication
Under development.

## Dashboard
Under development.


## School Management
    Features
    Input Fields:
        - School Name
        - Location
        - Program
        - Date
        - Description
        - Participants

    User Actions:
        - Save: Save school details.
        - Edit: Edit existing school information.
        - Delete: Delete selected school entry.
        - Search: Search for a specific school.

    How to Run:
        - Ensure you have Python3 installed.
        - Run the script using the command: `python3 menus/schools.py`

      Usage:
        - Launch the application to access the GUI.
        - Enter school details in the provided input fields.
        - Use buttons for Save, Edit, Delete actions.
        - Utilize the Search feature to find specific schools.
        - View the school details in the interactive Treeview.

## Program Management

     Features:
     Input Fields:
        - Program Name
        - Duration
        - Charges
        - Description

     User Actions:
        - Save: Save program details.
        - Edit:Edit existing program information.
        - Delete: Delete selected program entry.
        - Search: Search for a specific program.

     How to Run:
        - Ensure you have Python installed.
        - Run the script using the command: `python3 menus/programs.py`

     Usage:
        - Launch the application to access the Program Management GUI.
        - Enter program details in the provided input fields.
        - Use buttons for Save, Edit, Delete actions.
        - Utilize the Search feature to find specific programs.
        - View the program details in the interactive Treeview.

## Participant Management
    Key Features:
    Participant Details Entry:

       * Name
       * Age
       * Gender
       * School
       * Program
       * Notes

   Functional Buttons:

       * Save
       * Edit
       * Delete

   Search Functionality:

       * Search participants by name

   Display of Participant Details:
 
       * Organized table view
       * Columns: Gender ID, Name, Age, Gender, School, Program

   How to Use:
       1. Save Participant Details:

           * Fill in the participant information in the respective entry fields.
           * Click the "Save" button to store the details in the system.

       2. Edit Participant Details:
           * Select a participant from the displayed table.
           * Click the "Edit" button to modify existing participant details.
           * Update the necessary information and save the changes.

       3. Delete Participant:
           * Choose a participant from the displayed table.
           * Click the "Delete" button to remove the participant from the system.

       4. Search for Participants:
           * Enter the name of the participant in the search field.
           * Click the "Search" button to find and display the participant in the table.

   How to Run:
 
           python your_participants.py


Contribution:

          * Feel free to explore, contribute, or customize the ParticipantClass as per your requirements. Your feedback and enhancements are highly appreciated.

## Results
Under development.

## View Results
Under development.

## Logout and Exit
Securely log out or exit the application as needed.

## Contributing
Contributions are welcome! If you have ideas for additional features or improvements, please create a pull request.

## Contact
If you encounter any issues or have questions, feel free to reach out at darkyntel@gmail.com.

Thank you for your interest in the Darkyntel Management System. Stay tuned for updates as we continue to develop and refine the application!
