## Date
Create a string variable based on the current date & time.

```DATE= `date +'%y-%m-%d--%H-%M'```

## Colors
Color the shell response from ```echo``` commands.

**Variable**

```RED='\033[0;31m'```

**In use**

``` echo "${RED}oh no red error${NC}\n"; \ ```

The ${NC}\n bit is necessary to exit the coloring. Without it, everything your shell spits out will remain that color.

Additional colors: https://gist.github.com/vratiu/9780109