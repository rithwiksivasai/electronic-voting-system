# electronic-voting-system
 Objective

The aim of this project is to simulate a basic electronic voting machine using the C programming language.
The system allows:

Adding candidates

Casting votes

Viewing results (Admin-only)

Resetting all votes (Admin-only)

Providing a secure voting mechanism with password protection



---

⚙ How to Compile and Run the Program

1️ Compile the program

If you are using GCC:

gcc evm.c -o evm

2️ Run the program

./evm


---

 Sample Output (Short Example)

===== SIMPLE EVM (Electronic Voting Machine) =====

Enter number of candidates (1 to 5): 3

Enter candidate names:
Candidate 1 name: John
Candidate 2 name: Priya
Candidate 3 name: Ahmed

===== EVM MENU =====
1. Cast Vote
2. Show Results (Admin only)
3. Reset All Votes (Admin only)
4. Exit

Enter your choice: 1
----- CAST YOUR VOTE -----
1. Candidate 1
2. Candidate 2
3. Candidate 3
4. NOTA
Enter your choice: 2
Your vote has been recorded successfully.


---

 Important Notes / Assumptions

Maximum number of candidates = 5

Admin password is "1234" (modifiable in the code)

Votes cannot be decreased manually except through Reset All Votes

NOTA (None of the Above) is automatically added

Candidate names are taken as strings using fgets()



---

✅ CODE WITH FULL COMMENTS ADDED


---

#include <stdio.h>
#include <string.h>

#define MAX_CANDIDATES 5            // Maximum number of candidates allowed
#define ADMIN_PASSWORD "1234"       // Password for admin operations

// Function declarations
void showMenu();
void castVote(int votes[], int candidateCount);
void showResults(int votes[], char candidates[][50], int candidateCount);
void resetVotes(int votes[], int candidateCount);
int checkAdmin();

int main() {
    int votes[MAX_CANDIDATES + 1] = {0};  // Array to store votes; last index is for NOTA
    char candidates[MAX_CANDIDATES][50];  // Stores candidate names
    int candidateCount;
    int choice;
    int i;

    printf("===== SIMPLE EVM (Electronic Voting Machine) =====\n\n");

    // ----- Setup Phase: Getting number of candidates -----
    printf("Enter number of candidates (1 to %d): ", MAX_CANDIDATES);
    scanf("%d", &candidateCount);

    // Validate number of candidates
    if (candidateCount < 1 || candidateCount > MAX_CANDIDATES) {
        printf("Invalid number of candidates. Exiting...\n");
        return 0;
    }

    // ----- Input Candidate Names -----
    printf("\nEnter candidate names:\n");
    for (i = 0; i < candidateCount; i++) {
        printf("Candidate %d name: ", i + 1);

        getchar();  // Clear buffer
        fgets(candidates[i], sizeof(candidates[i]), stdin);

        // Remove newline from fgets
        size_t len = strlen(candidates[i]);
        if (len > 0 && candidates[i][len - 1] == '\n') {
            candidates[i][len - 1] = '\0';
        }
    }

    // ----- Voting Phase -----
    while (1) {
        showMenu();
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
        case 1:
            castVote(votes, candidateCount);
            break;

        case 2:
            if (checkAdmin()) {
                showResults(votes, candidates, candidateCount);
            } else {
                printf("Incorrect password! Access denied.\n");
            }
            break;

        case 3:
            if (checkAdmin()) {
                resetVotes(votes, candidateCount);
                printf("All votes have been reset to zero.\n");
            } else {
                printf("Incorrect password! Access denied.\n");
            }
            break;

        case 4:
            printf("Exiting EVM. Thank you!\n");
            return 0;

        default:
            printf("Invalid choice. Please try again.\n");
        }
    }

    return 0;
}

// ----- Display main menu -----
void showMenu() {
    printf("\n===== EVM MENU =====\n");
    printf("1. Cast Vote\n");
    printf("2. Show Results (Admin only)\n");
    printf("3. Reset All Votes (Admin only)\n");
    printf("4. Exit\n");
}

// ----- Cast vote for selected candidate -----
void castVote(int votes[], int candidateCount) {
    int i, choice;

    printf("\n----- CAST YOUR VOTE -----\n");

    // Display candidates
    for (i = 0; i < candidateCount; i++) {
        printf("%d. Candidate %d\n", i + 1, i + 1);
    }

    // Display NOTA option
    printf("%d. NOTA (None of the Above)\n", candidateCount + 1);

    printf("Enter your choice: ");
    scanf("%d", &choice);

    // Validate choice
    if (choice >= 1 && choice <= candidateCount + 1) {
        votes[choice - 1]++;   // Record vote
        printf("Your vote has been recorded successfully.\n");
    } else {
        printf("Invalid choice. Vote cancelled.\n");
    }
}

// ----- Display voting results -----
void showResults(int votes[], char candidates[][50], int candidateCount) {
    int i;
    int totalVotes = 0;
    int maxVotes = -1;
    int winnerIndex = -1;
    int tie = 0;

    printf("\n----- VOTING RESULTS -----\n");

    // Print votes for each candidate
    for (i = 0; i < candidateCount; i++) {
        printf("Candidate %d (%s): %d votes\n", i + 1, candidates[i], votes[i]);
        totalVotes += votes[i];
    }

    // Print NOTA votes
    printf("NOTA: %d votes\n", votes[candidateCount]);
    totalVotes += votes[candidateCount];

    printf("\nTotal votes cast: %d\n", totalVotes);

    // Find winner (ignore NOTA)
    for (i = 0; i < candidateCount; i++) {
        if (votes[i] > maxVotes) {
            maxVotes = votes[i];
            winnerIndex = i;
            tie = 0;
        } 
        else if (votes[i] == maxVotes) {
            tie = 1;
        }
    }

    // Display winner or tie message
    if (totalVotes == 0) {
        printf("No votes have been cast yet.\n");
    } else if (tie) {
        printf("Result: It is a TIE between candidates.\n");
    } else {
        printf("Winner: Candidate %d (%s) with %d votes.\n",
               winnerIndex + 1, candidates[winnerIndex], maxVotes);
    }
}

// ----- Reset all votes to zero -----
void resetVotes(int votes[], int candidateCount) {
    int i;
    for (i = 0; i <= candidateCount; i++) {
        votes[i] = 0;
    }
}

// ----- Check admin password -----
int checkAdmin() {
    char password[20];

    printf("Enter admin password: ");
    scanf("%s", password);

    // Compare password
    if (strcmp(password, ADMIN_PASSWORD) == 0) {
        return 1;   // Success
    }
    return 0;       // Failed login
}
