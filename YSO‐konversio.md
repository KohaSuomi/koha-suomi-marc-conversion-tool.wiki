1. Luo polku `/var/spool/koha/yso-conversion`
1. Testatessa aja komento `convert_all_yso.sh -d /var/spool/koha/yso-conversion/ -b <testi_tiedostopolku> -m <matcher_id>`
1. Konversiossa ajasta:
``` 
*/1 19-23 * * *    $TRIGGER cronjobs/convert_all_yso.sh -d /var/spool/koha/yso-conversion/ -m <matcher_id> -c
*/1 00-05 * * *    $TRIGGER cronjobs/convert_all_yso.sh -d /var/spool/koha/yso-conversion/ -m <matcher_id> -c
``` 
Matcher id:t.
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
