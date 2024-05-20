1. Luo hakemisto /var/spool/koha/rda-conversion/
2. Aja 
```shell
~/koha-suomi-marc-conversion-tool/Converter/scripts/convert_all_rda.sh /var/spool/koha/rda-conversion/
```
3. Aja tietueet välivarastoon ja sieltä Kohaan

```shell
perl -I ~/koha-suomi-marc-conversion-tool/ ~/koha-suomi-marc-conversion-tool/Converter/scripts/import_records.pl -d <INPUT_PATH> --matcher_id <number> --commit --batch_size <number> --skip_bb
```
