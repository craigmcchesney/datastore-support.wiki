# Bash Script Strategies

I did a fair amount of bash scripting in the datastore-support repo to provide support for managing the ecosystem services, including some low-level utility scripts that are shared by higher-level scripts.  In the process, I realized that it would be helpful to develop and follow some rules and patterns because otherwise it would be easy to have different solutions to the same problem in different places in code that is already difficult to read and understand.  To that end, I decided to create this document to describe my current thinking and approach on various aspects of bash script development (portability, defining variables, command substitution, passing and receiving parameters between scripts, testing conditions, checking results of commands, console output, ...) so that I can refer back to it and extend it when I have similar work to do in the future.

## portability

* Use "#!/usr/bin/env bash" instead of "#!/usr/bin/bash" in the first line of the script (she-bang) because the former is more portable than the latter which uses the directory of bash installed on the particular machine where the script is run and varies between machines.
* Not all constructs work on all OS platforms and releases so it is important to test on the ones you care about.  E.g., we found "test -v" didn't work on a current MacOS release but was fine on Centos, so we changed to "test -z" which seems to work fine in both places.  Etc.

## defining variables
* Enclose literal values where no expansion by the shell is desired in single quotes, e.g.,:
** SVC_NAME='datastore-service'
* To use the '~' character in a literal variable value for a path or filename, enclose the value in parens.  This expands the tilde to the actual home directory path that it corresponds to.  E.g., this expands to "/home/osprey/datastore/datastore-java/datastore-service", which I found is important when using the variable for checking the existence of files and directories using "test -f" and things like that:
** APP_DIR=( ~/datastore/datastore-java/datastore-service )
* Use double quotes to enclose value where expansion of variable name to value is desired.  To include other double or single quotes inside the value, escape them with '\'.  E.g.,:
** APP_CMD="mvn spring-boot:run -Dspring-boot.run.arguments=\"$APP_CMD_ARGS\""
* To concatenate variable values, surround them in double quotes.  E.g., to concatenate the values of the variables APP_CMD and $REDIRECT_AND_DISOWN:
** SVC_CMD="$APP_CMD$REDIRECT_AND_DISOWN"
* Always use double quotes for variable expansion unless not possible.
## command substitution for assigning result of command to variable
* To set the value of a variable to the result of a command, surround the command in parens and prefix with "$" for command substitution.  E.g., to run the "cat" command and the expanded value of the LOCKFILE variable path/name and store the result in the variable "PID":
** PID=$(cat "$LOCKFILE")
## passing and receiving parameters between bash scripts
* To pass parameters using variable values when invoking another bash script, use double quotes around each variable to expand its value enclosed in single quotes so that variable values that include spaces are handled properly.  E.g., to call the script "test-callee" with variables SVC_NAME, APP_DIR, and APP_CMD (where the value for APP_CMD includes spaces):
** ~/datastore/datastore-support/bin/test-callee \'"$SVC_NAME"\' \'"$APP_DIR"\' \'"$APP_CMD"\'
* In the script receiving the positional parameters as $1, $2, etc, where the values have been enclosed in single quotes, use "eval" to eat the single quotes when assigning to new variables.  E.g., to remove the single quotes surrounding the value of $3:
** eval APP_CMD="$3"
## testing conditions

* To test if a variable value is not specified, use "-z".  Use with "&&" to execute actions if the variable is not defined, or with "||" if it is defined.  Note this doesn't distinguish variables that are unset and those that have an empty value.  E.g., test if variable "M2_HOME" has a value and output an error message and exit the script if not:
** test -z "$M2_HOME" && { echo "datasstore-query-svc-start fatal error: M2_HOME variable is not set"; exit 1; }
* Use "test -f" to determine if a file exists.  Note that in my experience this fails when the variable value being tested uses the "~" character so it must be expanded first (or a literal path used directly).  (Link 5) covers all sorts of variations of file test operators for file type, directories, links, permissions, etc. E.g., to check if the file specified by variable LOCKFILE exists and take appropriate action:

<pre>
if test -f "$LOCKFILE" ; then
    echo "$LOCKFILE exists, service appears to be running already"
else
    echo "lock file: $LOCKFILE not found, service is not running"
fi
</pre>
* We discovered that "test -v" didn't work on MacOS but did work on CentOS, so we changed to using "test -z".  Make sure to test your scripts on the platforms that you care about.


## checking results of commands
* To determine if the previous command was successful, compare "$?" to zero.  E.g., to run "ps" for the specified process id and check the result:

<pre>
    ps --pid "$PID" > /dev/null
    if [ "$?" -eq 0 ]; then
        echo "service is running with process id: $PID"
        exit 1
    else
        echo "service is not running with process id: $PID, removing $LOCKFILE"
        rm "$LOCKFILE"
    fi
</pre>


* "&&" and "||" can also be used to test whether a command succeeded.  E.g., try to cd to the directory specified by variable SVC_DIR and display an error message and exit if it doesn't exist:
** cd "$SVC_DIR" || { echo "$SVC_DIR not found"; exit 1; }
## console output
* I found that it is helpful to print a header message on the console when nested scripts are involved.  That way, if one of them encounters an error you at least know where to start looking.  E.g,:

<pre>
echo
echo '================================================================'
echo 'datastore-query-svc-start'
echo '================================================================'
echo
</pre>

# Links
1. bash variables and command substitution http://www.compciv.org/topics/bash/variables-and-substitution/
2. differences between single and double quotes in shell scripts https://www.geeksforgeeks.org/difference-between-single-and-double-quotes-in-shell-script-and-linux/ 
3. tilde expansion answer 8/1/22 using parens https://stackoverflow.com/questions/3963716/how-to-manually-expand-a-special-variable-ex-tilde-in-bash 
4. check if bash variable is defined https://stackoverflow.com/questions/3601515/how-to-check-if-a-variable-is-set-in-bash 
5. bash file, directory and link tests https://linuxize.com/post/bash-check-if-file-exists/ 
6. using eval in bash script https://unix.stackexchange.com/questions/483589/does-eval-apply-the-shell-to-the-redirection-part-of-the-following-command 
7. using eval to eat enclosing single quotes https://stackoverflow.com/questions/27793125/bash-need-to-strip-single-quotes-around-a-string 
8. bash command output to variables https://linuxhint.com/bash_command_output_variable/ 
9. how to unquote in bash https://stackoverflow.com/questions/6988288/linux-bash-how-to-unquote 
10. passing arguments with single and double quotes to bash script https://unix.stackexchange.com/questions/46987/passing-arguments-with-quotes-and-doublequotes-to-bash-script 