## Testatessa
1. Luo hakemisto /dev/shm/rda-conversion/ **Huom!! Kirjoitetaan /dev/shm:lle!!**
2. Varmista, että hakemisto-oikeudet ovat kohan.
2. Testitietueiden ajaminen tiedostosta.
```shell
~/koha-suomi-marc-conversion-tool/Converter/scripts/convert_all_rda.sh /var/spool/koha/rda-conversion/ <FILE_PATH>
```
3. Testitietueiden ajaminen välivarastoon
```shell
perl -I ~/koha-suomi-marc-conversion-tool/ ~/koha-suomi-marc-conversion-tool/Converter/scripts/import_records.pl -d <INPUT_PATH> --matcher_id <number>
```
## Konversiossa
1. Lisää crontabin PERL5LIBiin konversio-hakemisto, jos se sieltä puuttuu.
```shell
PERL5LIB=/home/koha/Koha:/home/koha/koha-suomi-messaging:/home/koha/koha-suomi-marc-conversion-tool
```
2. Ajasta konversio aloittamaan kerran.
```shell
00 22 20 5 *        $TRIGGER cronjobs/convert_all_rda.sh /dev/shm/rda-conversion/
```
3. Odota, että konversio on päättynyt ja ajasta tietueiden ajo alkamaan iltaisin. Skripti lopettaa seuraavana aamuna klo 4.

```shell
00 22 * * *        $TRIGGER cronjobs/import_records.pl -d <INPUT_PATH> --matcher_id <number> --commit --skip_bb
```

## Ongelmatilanteet
Ongelmatilanteet todennäköisesti liittyvät tietueisiin ja niiden kenttiin. Pitää korjata tietueet ja ajaa uudestaan. Ehkä kannattaa listata biblionumerit ylös ja ajaa konversio uudestaan vaan ongelmallisille.