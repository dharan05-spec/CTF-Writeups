# ROT13-REWIND

## CHALLENGE OVERVIEW :
- CATEGORY : CRYPTO
- DATE:31/12/2026

## OBJECTIVE :
- THE TITLE OF THE CHALLENGE ITSELF TELLS THAT IT IS THE TYPE OF CRYPTO PROBLEM WITH ROT13  
- THE DESCRIPTIONS TELLS THAT GIVEN MESSAGE IN ENCRYPTED FORM AND WE WANT TO DECODE IT BY ROT13  ALGORITHM .
- MESSAGE --> "HQ{ebg13_vf_whfg_n_fuvsg}"

## METHODOLOGY:
- I USED KALI LINUX TERMINAL FOR THIS CHALLENGE .

## COMMANDS USED :
- echo "HQ{ebg13_vf_whfg_n_fuvsg}" | tr 'A-Za-z' 'N-ZA-Mn-za-m'

- tr --> translate
- '|' --> it is used to combine two or more commands in single line
- 'A-Za-z' --> selecting the letters
- 'N-ZA-Mn-za-m' --> mapping of the letters


## FLAG:
UD{rot13_is_just_a_shift}

## Evidence:

  ### ROT13 Decoding Process

 ![ROT13 Terminal Output](screenshots/rot13-output.png)
