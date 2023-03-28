# Unofficial SOCS SDK

## StudentChoices
The StudentChoices class provides a static method StudentClubs for retrieving student club data from an XML API endpoint.

### Method signature

public static async Task<(List<Choices>,string)> StudentClubs(string academicYear, string term, string category, int schoolID, string apiKey)

**Input parameters**

* academicYear - A string representing the academic year for which to retrieve student club data.
* term - A string representing the term for which to retrieve student club data.
* category - An optional string representing the category of student clubs to retrieve.
* schoolID - An integer representing the ID of the school to retrieve student club data for.
* apiKey - A string representing the API key to use for authentication.

**Return value**

The StudentClubs method returns a tuple of a List<Choices> object and a string error message.

* List<Choices> - A list of Choices objects containing the extracted student club data.
* string - An error message if any errors occurred during the process, or null if the process was successful.

### Usage example

using SocsFeeds.objects;

// Specify the input parameters for the StudentClubs method
string academicYear = "2022-2023";
string term = "Fall";
string category = "Sports";
int schoolID = 12345;
string apiKey = "myAPIkey";

`// Call the StudentClubs method and await the result`
`(List<Choices> choices, string errorMessage) = await StudentChoices.StudentClubs(academicYear, term, category, schoolID, apiKey);`

`// Check for errors and handle them appropriately`
`if (errorMessage != null)`
`{`
    `Console.WriteLine($"Error retrieving student club data: {errorMessage}");`
`}`
`else`
`{`
    `// Use the retrieved student club data`
    `foreach (Choices choice in choices)`
    `{`
        `Console.WriteLine($"Student {choice.PupilID} chose to participate in the {choice.ActivityName} club.");`
    `}`
`}`