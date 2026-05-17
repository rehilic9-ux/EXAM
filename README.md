#include <stdio.h>

int main() {

    // The 5 subjects
    char subjects[5][20] = {"Math", "English", "Science", "History", "Computer"};

    float cat1, cat2, finalExam, finalScore;

    // Create and open the HTML report file
    FILE *file = fopen("report.html", "w");

    // Write the page heading and table header
    fprintf(file,
        "<html><body>"
        "<h1>GREENFIELD HIGH SCHOOL</h1>"
        "<table border='1'>"
        "<tr>"
            "<th>Subject</th>"
            "<th>CAT 1 (30%%)</th>"
            "<th>CAT 2 (30%%)</th>"
            "<th>Final Exam (40%%)</th>"
            "<th>Final Score</th>"
        "</tr>"
    );

    // Loop through each subject
    for (int i = 0; i < 5; i++) {

        // Ask the user for marks
        printf("\n--- %s ---\n", subjects[i]);
        printf("CAT 1:      "); scanf("%f", &cat1);
        printf("CAT 2:      "); scanf("%f", &cat2);
        printf("Final Exam: "); scanf("%f", &finalExam);

        // Calculate the weighted final score
        finalScore = (cat1 * 0.30) + (cat2 * 0.30) + (finalExam * 0.40);

        // Write this subject's row into the table
        fprintf(file,
            "<tr>"
                "<td>%s</td>"
                "<td>%.2f</td>"
                "<td>%.2f</td>"
                "<td>%.2f</td>"
                "<td>%.2f</td>"
            "</tr>",
            subjects[i], cat1, cat2, finalExam, finalScore
        );
    }

    // Close the table and the page, then close the file
    fprintf(file, "</table></body></html>");
    fclose(file);

    printf("\nReport saved! Open report.html in your browser.\n");
    return 0;
}
