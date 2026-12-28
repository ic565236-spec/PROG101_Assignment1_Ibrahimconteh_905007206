# PROG101_Assignment1_Ibrahimconteh_905007206
Waste management and illegal dumping in Freetown

# COMMUNITY WASTE MANAGEMENT AND REPORTING SYSTEM

## Project Description

This project is designed to address community waste management problems and illegal dumping in Freetown. It allows residents to report waste-related problems and check the status of their complaints using a unique report number. The system aims to encourage proper waste disposal and improve community awareness.

## 1. Pseudocode Solution

```text
BEGIN

    DISPLAY "COMMUNITY WASTE MANAGEMENT AND REPORTING SYSTEM"

    REPEAT

        DISPLAY "1. Report Waste Problem"
        DISPLAY "2. Check Complaint Status"
        DISPLAY "3. Exit"

        INPUT choice

        IF choice = 1 THEN

            INPUT resident_name
            INPUT community
            INPUT waste_type
            INPUT description

            IF all required fields are complete THEN

                GENERATE unique_report_number

                SAVE complaint with status "Pending"

                DISPLAY "Complaint submitted successfully"
                DISPLAY unique_report_number

            ELSE

                DISPLAY "Error: Please complete all required fields"

            ENDIF

        ELSE IF choice = 2 THEN

            INPUT report_number

            SEARCH complaint_records USING report_number

            IF complaint is found THEN

                DISPLAY complaint details
                DISPLAY current complaint status

            ELSE

                DISPLAY "Complaint not found"

            ENDIF

        ELSE IF choice = 3 THEN

            DISPLAY "Thank You for Using the System"

        ELSE

            DISPLAY "Invalid Option. Please Try Again"

        ENDIF

    UNTIL choice = 3

END
```

## 2. Flowchart Solution

The flowchart below illustrates the steps and decisions involved in the Community Waste Management and Reporting System.

![Community Waste Management Flowchart](flowchart.png)
