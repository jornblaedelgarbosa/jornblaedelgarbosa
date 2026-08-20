```bash
$ ls -lha 
total 4K
drwxr-xr-x 1 jorn jorn  18 Aug 21 13:38 .
drwxr-xr-x 1 jorn jorn 154 Aug 21 13:38 ..
-rw-r--r-- 1 jorn jorn  39 Aug 21 02:50 purge.sql
lrwxrwxrwx 1 jorn jorn  33 Aug 21 13:38 https://github.com/jornblaedelgarbosa -> https://sr.ht/~jornblaedelgarbosa
$ cat purge.sql 
TRUNCATE TABLE Repositories RESTART IDENTITY CASCADE;
$ psql -U jornblaedelgarbosa -d github -f purge.sql
TRUNCATE TABLE
$ exit
```
