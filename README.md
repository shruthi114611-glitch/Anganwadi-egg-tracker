Setup & Stock Validation
Reads the Anganwadi Center ID and opening weekly egg stock, then rejects negative opening stock so calculations never start from an impossible inventory.
Initializes remainingStock to track live inventory and counters (distributedEggs, beneficiaryCount) for the end-of-run summary.
Beneficiary & Quota Calculation
Prompts for the beneficiary category (1 for standard children at 3 eggs/week, 2 or 3 for priority/maternal categories at 6 eggs/week, with a fallback to 3 for unrecognized inputs) and days present (0–6).
Computes required eggs using integer ceiling division (daysPresent * weeklyQuota + 5) / 6 (with a minimum of 1 egg whenever daysPresent > 0), keeping all math in whole eggs without floating-point rounding quirks.
Stock Deduction & Shortage Handling
If remainingStock covers totalEggsRequired, it deducts the full amount and updates the running distributed total.
If stock is insufficient, it issues whatever eggs remain, reports the exact shortage, sets remainingStock to 0, and still counts the partial issuance.
Loop & Weekly Summary
Repeats while the user enters y or Y (leading space in " %c" skips leftover newline characters from prior scanf calls).
Prints a final summary showing opening stock, beneficiaries served, total eggs distributed, and closing stock.
Why We Use Each Construct
#include <stdio.h> and int main(): Standard C entry point and input/output library needed for printf and scanf.
Integer variables (int): Egg counts, center IDs, categories, and attendance days are discrete whole numbers, making int exact and straightforward.
if / else if / else branches: Handle input validation (negative stock, out-of-range days), map categories to weekly quotas, and separate full issuance from stock shortages.
Integer ceiling formula (a * b + 5) / 6: Scales a 6-day weekly quota by attendance days and rounds up to whole eggs cleanly without relying on math.h or double precision.
do...while loop with char choice: Ensures at least one beneficiary is checked per run and lets operators process an arbitrary number of entries without restarting the program, mirroring the multi-entry behavior in your screenshots.  
Summary accumulators (distributedEggs, beneficiaryCount, remainingStock): Give center staff an instant reconciliation of what went in, what went out, and what is left at the end of the week.


