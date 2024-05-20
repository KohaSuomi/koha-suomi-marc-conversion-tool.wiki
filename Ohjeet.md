# RDA-konversio

1. Luo hakemisto /var/spool/koha/rda-conversion/
2. Aja 
```shell
~/koha-suomi-marc-conversion-tool/Converter/scripts/convert_all_rda.sh /var/spool/koha/rda-conversion/
```
3. Aja tietueet välivarastoon: 

```shell
perl -I ~/koha-suomi-marc-conversion-tool/ ~/koha-suomi-marc-conversion-tool/Converter/scripts/import_records.pl -d <INPUT_PATH> --matcher_id <number>
```
4. Päivitä välivarastosta Kohaan

```shell
perl -I ~/koha-suomi-marc-conversion-tool/ ~/koha-suomi-marc-conversion-tool/Converter/scripts/import_records.pl -d <INPUT_PATH> --commit --batch_size <number>
```

# YSO-konversio
