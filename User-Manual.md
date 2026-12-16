# User Manual

## Application Menu

The Student Information System provides
five main menu options:

```text
1. Add Student
2. List Students
3. Update Student
4. Delete Student
0. Exit
```

## Add Student

Select option 1 and enter:

- Student ID
- First name
- Last name
- Department
- Email address

The application validates the information
before saving the record.

## List Students

Select option 2 to display all stored
student records and the total student count.

## Update Student

Select option 3.

Enter the existing student ID and provide
the updated student information.

## Delete Student

Select option 4 and enter the student ID.

Enter y or Y to confirm the deletion.

## Input Validation

Student IDs must contain only digits.

Required fields cannot be empty.

Email addresses must have a valid format.

Student IDs and email addresses must be unique.

Invalid information is rejected without
closing the application.

## Error Handling

Application errors are recorded with timestamps
in the logs/sis.log file.

View the log file using:

```bash
sudo cat logs/sis.log
```

## Exit and Detach

Option 0 closes the application and stops
the application container.

Use Ctrl+P followed by Ctrl+Q to detach
without stopping the application.

## Complete User Manual

[MANUAL.md](https://github.com/Cerendfbu/student-information-system/blob/develop/MANUAL.md)