`typeof`  
   
````
 NAME:
      bb_typeof

 BRIEF:
      Variables typing and dumping.

 DESCRIPTION:
      Started as a function mostly used to pretty dump array to the
      screen, became a function to type and qualify names passes to
      it. Still, when used with variable gives info about it such as
      its value and attributes. Variable are passed by name (no $).
      With -t option, only the type, as a single word is returned.

      Types returned are: unset variable, variable, indexed array,
      associative array; also the types returned by `type` builin:
      alias, keyword, function, builtin or file.

 DEPENDENCIES:
      none

 EXAMPLE:
      bb_typeof -t BASH_ALIASES   # outputs: `associative'
      bb_typeof BASH_VERSINFO     # dumps array BASH_VERSINFO

 SYNOPSIS:
      bb_typeof [-t] NAME

 OPTIONS:
      -t, --type <flag>
      Return the type, as single word. 

 PARAMETERS:
      NAME <string>
      bare word, name, identifier, variable, array, etc.

 STDOUT:
      Type, value and attributes of the parameter.
      With -t option prints type as a single word.

 STDERR:
      Error messages.

 RETURN STATUS:
      0  great success
      1  miserable failure
      2  Parameter empty

````