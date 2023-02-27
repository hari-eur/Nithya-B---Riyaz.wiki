#include <stdio.h>
#include <string.h>
#include <ctype.h>

#define MAX_LENGTH 100

int is_palindrome(char *str, int start, int end) {
    while (start < end) {
        if (tolower(str[start]) != tolower(str[end])) {
            return 0;
        }
        start++;
        end--;
    }
    return 1;
}

int main() {
    char sentence[MAX_LENGTH];
    printf("Enter a sentence: ");
    //scanf("%s", &sentence);
    fgets(sentence, MAX_LENGTH, stdin);

    int i, j, max_pal_len = 0, pal_start = -1, pal_end = -1;
    for (i = 0; i < strlen(sentence); i++) {
        for (j = i + 1; j < strlen(sentence); j++) {
            if (is_palindrome(sentence, i, j)) {
                int pal_len = j - i + 1;
                if (pal_len > max_pal_len) {
                    max_pal_len = pal_len;
                    pal_start = i;
                    pal_end = j;
                }
            }
        }
    }

    if (max_pal_len == 0) {
        printf("No palindromes found.\n");
    } else {
        printf("Largest palindrome: ");
        for (i = pal_start; i <= pal_end; i++) {
            printf("%c", sentence[i]);
        }
        printf("\n");
    }

    return 0;
}
