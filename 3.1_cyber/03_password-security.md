# Password Security

## Task 1 --- Test a Weak Password

Run:

    echo "password123" | cracklib-check

### Screenshot

<img width="1600" height="1198" alt="image" src="https://github.com/user-attachments/assets/97abf3d2-1794-494c-a200-66a21c279ce5" />


### Questions

1.  What does the tool say about the password?

2.  Answer= The tool said that "password123" is based on a dictionary word. This means CrackLib identified it as a weak password because it contains a common, easily guessed word that attackers often use in dictionary attacks.
3.  
4.  Why is this password weak?

password123 is weak because it contains the common dictionary word"password" combined with the simple number sequence"123". Attackers often use dictionary attacks and password-cracking tools that try common words and predictable patterns first, so this password can be guessed very quickly. The tool identified it as weak because it is based on a dictionary word

### Reflection

Explain why weak passwords are dangerous.
Weak passwords are dangerous because they can be easily guessed or cracked by attackers using dictionary attacks, brute-force attacks, or automated password-cracking tools. If a weak password is compromised, unauthorized users may gain access to personal accounts, sensitive information, or computer systems. This can lead to data theft, privacy breaches, financial loss, and identity theft. Using strong, unique passwords helps protect accounts and reduces the risk of unauthorized access.

------------------------------------------------------------------------

## Task 2 --- Test a Strong Password

Run:

    echo "Tr4!nBicyclePlanet" | cracklib-check

### Screenshot

(Add screenshot here)

<img width="1600" height="1198" alt="image" src="https://github.com/user-attachments/assets/77629cd2-e001-4d1b-8989-c3c74324e584" />


### Questions

1.  What result did the tool return?

2.  The tool returned "OK", indicating that the password passed the security check and is considered strong.
3.  
4.  What characteristics make this password stronger?

5.  This password is stronger because it:

Is long and difficult to guess.
Contains uppercase letters (T, B, P).
Contains lowercase letters.
Includes a number (4).
Includes a special character (!).
Does not use a common or easily guessed word by itself.

### Reflection

Describe at least three characteristics of strong passwords.

Strong passwords have several important characteristics. First, they are long, usually at least 12 characters, making them harder to crack. Second, they contain a mix of uppercase and lowercase letters, numbers, and special characters, which increases complexity. Third, they avoid common dictionary words and predictable patterns, making them more resistant to dictionary and brute-force attacks. Using these characteristics helps improve security and protect accounts from unauthorized access.

------------------------------------------------------------------------

## Task 3 --- Password Analysis

Evaluate the following passwords:

-   123456
-   qwerty
-   P@ssword1
-   correcthorsebatterystaple

### Questions

1.  Which passwords are weak?
2.  The weak passwords are:

123456
qwerty
P@ssword1

These passwords are considered weak because they use common patterns, keyboard sequences, or easily guessed words.
3.  Which password is strongest?


he strongest password is correcthorsebatterystaple.

4.  Why?

5.  correcthorsebatterystaple is the strongest because it is a long passphrase made up of multiple words. The length of the password makes it much harder to crack using brute-force attacks. Even though it contains simple words, the combination creates a strong and memorable password.

### Reflection

Explain what you learned about password strength.
 ANSWER=    This task taught me that password strength depends on more than just adding numbers or special characters. Common passwords such as 123456 and qwerty are weak because they are predictable and often appear in password-cracking lists. I learned that longer passwords or passphrases are generally stronger because they increase the number of possible combinations an attacker would need to try. A strong password should be unique, difficult to guess, and long enough to provide good security.
