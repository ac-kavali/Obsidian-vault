```
# this path exists (file OR directory)  
[ -e $(pwd) ]  
  
# file exist (and its a regular file)
[ -f "file.txt" ]

# directory exists  
[ -d "my_folder" ]  
  
# file is readable  
[ -r "file.txt" ]  
  
# file is writable  
[ -w "file.txt" ]  
  
# file is executable  
[ -x "script.sh" ]

# Exist and its a symblolic link
[ -L "file" ]  

# Check if a strings is empty
[ -n "hello" ]
```
