## Testatessa
1. Luo hakemisto /var/spool/koha/rda-conversion/
2. Testatessa aja komento `convert_all_rda.sh -d /var/spool/koha/rda-conversion/ -b <testitiedostopolku> -m <matcher_id>`

## Konversiossa ajasta:
``` 
*/1 19-23 * * *    $TRIGGER cronjobs/convert_all_yso.sh -d /var/spool/koha/rda-conversion/ -m <matcher_id> -c
*/1 00-05 * * *    $TRIGGER cronjobs/convert_all_yso.sh -d /var/spool/koha/rda-conversion/ -m <matcher_id> -c
``` 
## Matcher id:t.
   * Täti: 10
   * OUTI: 3
   * Siili: 3
   * Kyyti: 3
   * Lumme: 3
   * Helle: 3
   * Vaara: 8
   * Lappi: 9
   * Vaski: 3
   * Kirkes: 3
   * Lastu: 3

## Ongelmatilanteet
Ongelmatilanteet todennäköisesti liittyvät tietueisiin ja niiden kenttiin. Pitää korjata tietueet ja ajaa uudestaan. Ehkä kannattaa listata biblionumerit ylös ja ajaa konversio uudestaan vaan ongelmallisille.