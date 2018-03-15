# compare  

This command is the first and most straight forward command.  

## Pre-requisites 
- Baseline image which can come from designers or previous screenshot from ideal scenario.
- Actual image / screenshot from the current situation of the app or website. 
- This command assumes both comparing images are of same size.   
- The command does not make a copy of original image and only generates 1 diff file as output.

## Executions
Lets assume baseline or expected image is called expected.png and actual or current image is called actual.png , assuming this, following is how the command will execute:    
    
**Syntax**   
```
pixage compare <expected image file path> <actual image file path> <--options=value>
```     
**Examples**    
```    
# relative file paths
pixage compare expected.png actual.png    
  
or    
  
# absolute file paths
pixage compare /Users/johndoe/images/expected.png /Users/johndoe/images/actual.png   
      
or   
     
# command with optional options
pixage compare expected.png actual.png --threshold=1 --fuzz=25 --color=red
```   
_NOTE: file path can be absolute or relative to current working directory_    

## Options
There are 3 optional options for this command
1. **threshold** = maximum distortion allowed while matching (default = 1)
2. **fuzz** = fuzz distance between colours (default = 20)
3. **color** = highlight pixel difference with this color (default = blue)

**Usage of options**
- Options have to be used after the main requirements of the commands i.e after the 2 comparing images have been passed, as shown in the syntax.  
- All options have a default value hence all options are optional and not mandatory.

**Example**
```   
# command with optional options
pixage compare expected.png actual.png --threshold=1 --fuzz=25 --color=red
``` 

## Output
All pixie output will be created in a directory called `pixie_reports`.   
compare command will output only 1 file which will have the differences of the 2 compared images called diff.png 
       
_NOTE: compare command will not resize nor make copies of original images_