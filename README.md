# Password-Strength-Checker

## What this code does:

1. Checks if it's more than 6 characters
2. Contains atleast one special character
3. Contains atleast one number
4. Contains atleast one capital letter
5. If the password falls under any of the language dictionaries
6. If the password is common enough to be brute force attacked
7. If the password falls under a name

## How each of the conditions reflects

| Criterion       | Points        |
|-----------------|---------------|
| Base length     | `+20`         |
| Uppercase       | `+15`         |
| Number          | `+15`         |
| Special char    | `+15`         |
| Length bonus    | `+0` to `+20` |
| Common password | `−30`         |
| Language word   | `−20`         |

## What are the thresholds

- `0~39` → Weak
- `40~69` → Moderate
- `67~100` → Strong
