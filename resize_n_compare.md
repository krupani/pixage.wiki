# resize_n_compare

This command is a little more advanced version of `compare` command.   

## Pre-requisites
- Baseline image which can come from designers or previous screenshot from ideal scenario.
- Actual image / screenshot from the current situation of the app or website. 
- This command does not necessarily require same size images as it resizes images on its own
- It makes copies or original images before performing resize operations

_NOTE: By default aspect ratio of the image is preserved to avoid distortion_   
   
## Executions
Lets assume baseline or expected image is called expected.png and actual or current image is called actual.png , assuming this, following is how the command will execute:    
    
**Syntax**   
```
pixage resize_n_compare <expected image file path> <actual image file path> <--options=value>
```     
**Examples**    
```    
# relative file paths
pixage resize_n_compare expected.png actual.png    
  
or    
  
# absolute file paths
pixage resize_n_compare /Users/johndoe/images/expected.png /Users/johndoe/images/actual.png   
      
or   
     
# command with optional options
pixage resize_n_compare expected.png actual.png --threshold=1 --fuzz=25 --color=red --resize=desc --force=true
```   
_NOTE: file path can be absolute or relative to current working directory_    
   
## Options
There are 5 optional options for this command
1. **threshold** = maximum distortion allowed while matching (default = 1)
2. **fuzz** = fuzz distance between colours (default = 20)
3. **color** = highlight pixel difference with this color (default = blue)
4. **resize** = By default larger image is resized to smaller one out of the 2 to avoid pixellation.   
  i. **asc** (default) : resizes the larger image of the 2 to match the smaller image size.    
  ii. **desc** : resize the smaller image out of the 2 to match the larger image size.   
5. **force** = forces to ignore aspect ratio while resizing when set to true. Its set to false by default.   

**Usage of options**
- Options have to be used after the main requirements of the commands i.e after the 2 comparing images have been passed, as shown in the syntax.  
- All options have a default value hence all options are optional and not mandatory.

**Example**
```   
# command with optional options
pixage resize_n_compare expected.png actual.png --threshold=1 --fuzz=25 --color=red --resize=desc --force=true
```   
    
## Output
All pixie output will be created in a directory called `pixie_reports`.   
`resize_n_compare` command will make copies of the original images, resize them to the best possible way preserving the aspect ratio by default (unless `--force=true` option is used), then compare the 2 newly copied and resized images to generate a `diff.png` output file containing the difference.
