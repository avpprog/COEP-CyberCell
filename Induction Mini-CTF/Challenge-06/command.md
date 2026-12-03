```
~/Downloads$ unzip -l mystery.jpg
Archive:  mystery.jpg
  Length      Date    Time    Name
---------  ---------- -----   ----
       29  2026-10-09 10:05   flag.txt
---------                     -------
       29                     1 file

~/Downloads$ unzip mystery.jpg
Archive:  mystery.jpg
replace flag.txt? [y]es, [n]o, [A]ll, [N]one, [r]ename: n

~/Downloads$ find flag.txt
flag.txt

~/Downloads$ cat flag.txt
COEP{not_every_jpg_is_a_jpg}
```
