
#include <stdio.h>

int main()
{
    int n, i;
    int received = 0, pending = 0;
    int status;

    printf("Enter number of children: ");
    scanf("%d", &n);

    for(i = 1; i <= n; i++)
    {
        printf("Child %d (1=Received, 0=Pending): ", i);
        scanf("%d", &status);

        if(status == 1)
        {
            received++;
        }
        else
        {
            pending++;
        }
    }

    printf("\n--- Egg Distribution Report ---");
    printf("\nTotal Children: %d", n);
    printf("\nEgg Received: %d", received);
    printf("\nEgg Pending: %d", pending);

    return 0;
}

