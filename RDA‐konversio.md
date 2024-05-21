## Testatessa
1. Luo hakemisto /var/spool/koha/rda-conversion/
2. Testitietueiden ajaminen tiedostosta.
```shell
~/koha-suomi-marc-conversion-tool/Converter/scripts/convert_all_rda.sh /var/spool/koha/rda-conversion/ <FILE>
```
3. Testitietueiden ajaminen välivarastoon
```shell
perl -I ~/koha-suomi-marc-conversion-tool/ ~/koha-suomi-marc-conversion-tool/Converter/scripts/import_records.pl -d <INPUT_PATH> --matcher_id <number>
```
## Konversiossa
1. Aja 
```shell
~/koha-suomi-marc-conversion-tool/Converter/scripts/convert_all_rda.sh /var/spool/koha/rda-conversion/
```
2. Ajasta tietueiden ajo alkamaan iltaisin. Skripti lopettaa seuraavana aamuna klo 4.

```shell
perl -I ~/koha-suomi-marc-conversion-tool/ ~/koha-suomi-marc-conversion-tool/Converter/scripts/import_records.pl -d <INPUT_PATH> --matcher_id <number> --commit --skip_bb
```