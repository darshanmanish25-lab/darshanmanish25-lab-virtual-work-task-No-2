# darshanmanish25-lab-virtual-work-task-No-2
Number guess game#include <iostream>
#include <random>
#include <limits>

int main() {
    //Seed the Mersenne Twister engine once at the start of the program
    std::random_device rd;
    std::mt19937 gen(rd());
    std::uniform_int_distribution<int> dist(1, 100);

    int bestScore = std::numeric_limits<int>::max();
    char playAgain = 'y';

    std::cout << "=== Number Guessing Game ===\n";

    do {
        int secretNumber = dist(gen);
        int guess = 0;
        int attempts = 0;

        std::cout << "\nI have picked a number between 1 and 100.\n";

        while (true) {
            std::cout << "Enter your guess: ";
            std::cin >> guess;

            // 1. Handle non-numeric input (e.g., letters or symbols)
            if (std::cin.fail()) {
                std::cin.clear(); // Reset error flags
                std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n'); // Discard bad input
                std::cout << "Invalid input! Please enter a valid number.\n";
                continue; // Do not count as an attempt
            }

            // 2. Handle numbers outside the 1-100 range
            if (guess < 1 || guess > 100) {
                std::cout << "Out of range! Please enter a number between 1 and 100.\n";
                continue; // Do not count as an attempt
            }

            // Valid guess: count the attempt
            attempts++;

            if (guess > secretNumber) {
                std::cout << "Too High!\n";
            } else if (guess < secretNumber) {
                std::cout << "Too Low!\n";
            } else {
                std::cout << "\nCongratulations! You guessed the number in " 
                          << attempts << " attempts.\n";

                // Update session best score
                if (attempts < bestScore) {
                    bestScore = attempts;
                    std::cout << "New session best score: " << bestScore << " attempts!\n";
                } else {
                    std::cout << "Session best score remains: " << bestScore << " attempts.\n";
                }
                break; // Exit current game loop
            }
        }

        // Clear any leftover characters before reading replay choice
        std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
        std::cout << "\nPlay again? (y/n): ";
        std::cin >> playAgain;

    } while (playAgain == 'y' || playAgain == 'Y');

    std::cout << "Thanks for playing! Goodbye.\n";
    return 0;
}

