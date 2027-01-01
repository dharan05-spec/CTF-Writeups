# Warm-up: Base64 

## CHALLENGE OVERVIEW :
- CATEGORY : CRYPTO
- DATE : 01/01/2027

## OVERVIEW :
- THE CHALLENGE TELLS "SOMEONE ENCRYPTED THE MESSAGE --> 'VUR7YjRzZTY0X2lzX25vdF9lbmNyeXB0aW9ufQ==' " .
- AND ITSELF TELLS THAT WE WANT TO DECODE IT WITH base64 METHOD .

## METHODOLOGY :
- USED KALI TERMINAL FOR THIS CHALLENGE .
- ENCRYPTED MESSAGE --> 'VUR7YjRzZTY0X2lzX25vdF9lbmNyeXB0aW9ufQ=='

## COMMANDS USED :

- echo "VUR7YjRzZTY0X2lzX25vdF9lbmNyeXB0aW9ufQ==" | base64 -d

- echo       --> it prints whatever inside the quotes on the terminal
- |          --> combines two commands in a single line
- base64 -d  --> it translates the encoded message to its original ASCII text

## FLAG :

- UD{b4se64_is_not_encryption}
 
## EVIDENCE :

![TERMINAL OUTPUT](unixdroid/Warm-up: Base64/Warm-up:base64 -output.png)
