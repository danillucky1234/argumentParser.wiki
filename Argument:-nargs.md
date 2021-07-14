## uint nargs  

This parameter means the number of arguments this key can contain.  
For example, let's take the key `{"-r", "--resolution"}`. This key will logically take two parameters:  
`./programName.exe -r 1080 720`  
This is why we need to store the number of arguments needed for your program to work correctly  
