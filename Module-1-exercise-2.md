> #!/bin/bash

> # Catalog root directory
> dir="/srv/ic-catalogs/"

> # Loops through each catalog's dir and locate catalog.cfg
> for d in $(find . -name catalog.cfg);
> do
>         filesize=$(stat -c%s "$d")
>         filename=${d:1}

>         # echo "dir: $d  size: $filesize  pwd: `pwd`$filename"

>         if [[ $filesize > 2114 ]]; then
>                 echo  "filesize:$filesize  location: `pwd`$filename" > mod1_exercise2_result.txt
>         fi
> done