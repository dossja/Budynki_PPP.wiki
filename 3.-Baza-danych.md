# Baza danych
W projekcie została utworzona i wykorzystana baza danych MySQL.
## Tabele
W bazie `buildings` utworzono piętnaście tabel.
```sh
use buildings;
show tables;
```

| Tables_in_buildings |
| ------ |
| adresy              |
| firmyPodwykonawcze  |
| kategorieZgloszen   |
| lokale              |
| lokatorzy           |
| najmy               |
| najmyLokatorzy      |
| najmyZgloszenia     |
| nieruchomosci       |
| platnosci           |
| statusyZgloszen     |
| typyPlatnosci       |
| wspolnoty           |
| zgloszenia          |
| zlecenia            |

### Opis poszczególnych tabel
Tabela `adresy` zgodnie z nazwą przechowuje dokładny adres budynku.
```sk
describe adresy;
```
| Field        | Type        | Null | Key | Default | Extra          |
| ------ | ------ | ------ | ------ | ------ | ------ |
| id           | int(11)     | NO   | PRI | NULL    | auto_increment |
| miejscowosc  | varchar(50) | NO   |     | NULL    |                |
| numerBudynku | varchar(50) | NO   |     | NULL    |                |
| ulica        | varchar(50) | NO   |     | NULL    |                |

Tabela `fimryPodwykonawcze` składa się z informacji na temat różnych firm naprawiających usterki - oferowana usługa nie jest wymagana.
```sk
describe firmyPodwykonawcze;
```
| Field   | Type        | Null | Key | Default | Extra          |
| ------ | ------ | ------ | ------ | ------ | ------ |
| id      | int(11)     | NO   | PRI | NULL    | auto_increment |
| nazwa   | varchar(50) | NO   |     | NULL    |                |
| telefon | varchar(50) | NO   |     | NULL    |                |
| usluga  | varchar(50) | YES  |     | NULL    |                |

Tabela `kategoriaZgloszen` przechowuje kategorie dotyczące usterek i/lub zgłoszeń.
```sk
describe kategorieZgloszen;
```
| Field | Type        | Null | Key | Default | Extra          |
| ------ | ------ | ------ | ------ | ------ | ------ |
| id    | int(11)     | NO   | PRI | NULL    | auto_increment |
| nazwa | varchar(50) | NO   |     | NULL    |                |

Tabela `lokale` składa się z dokładnych informacji dotyczących mieszkania i jest połączoną z tabelą `nieruchomosci` za pomocą `nieruchomosc_id`.
```sk
describe lokale;
```
| Field           | Type    | Null | Key | Default | Extra          |
| ------ | ------ | ------ | ------ | ------ | ------ |
| id              | int(11) | NO   | PRI | NULL    | auto_increment |
| numerLokalu     | float   | NO   |     | NULL    |                |
| powierzchnia    | float   | NO   |     | NULL    |                |
| nieruchomosc_id | int(11) | YES  | MUL | NULL    |                |

Tabela `lokatorzy` składa się z danych osób zamieszkałych w lokalach.
```sk
describe lokatorzy;
```
| Field    | Type        | Null | Key | Default | Extra          |
| ------ | ------ | ------ | ------ | ------ | ------ |
| id       | int(11)     | NO   | PRI | NULL    | auto_increment |
| imie     | varchar(50) | NO   |     | NULL    |                |
| nazwisko | varchar(50) | NO   |     | NULL    |                |
| PESEL    | varchar(50) | NO   |     | NULL    |                |

Tabela `najmy` posiada informacje na temat umowy, łączy się z tabelami `lokale` oraz `lokatorzy`.
```sk
describe najmy;
```
| Field          | Type        | Null | Key | Default | Extra          |
| ------ | ------ | ------ | ------ | ------ | ------ |
| id             | int(11)     | NO   | PRI | NULL    | auto_increment |
| numerUmowy     | varchar(50) | NO   |     | NULL    |                |
| emailNajemcy   | varchar(50) | NO   |     | NULL    |                |
| dataPoczatku   | datetime    | NO   |     | NULL    |                |
| dataZakonczona | datetime    | NO   |     | NULL    |                |
| lokal_id       | int(11)     | YES  | MUL | NULL    |                |
| lokator_id     | int(11)     | YES  | MUL | NULL    |                |

Tabela `najmyLokatorzy` wskazuje lokatorów połączonych z danym najmem.
```sh
describe najmyLokatorzy;
```
| Field      | Type    | Null | Key | Default | Extra |
| ------ | ------ | ------ | ------ | ------ | ------ |
| lokator_id | int(11) | NO   | PRI | NULL    |       |
| najem_id   | int(11) | NO   | PRI | NULL    |       |

Tabela `najmyZgloszenie` łączy tabele `zgloszenia` oraz `najemy.
```sh
describe najmyZgloszenia;
```
| Field         | Type    | Null | Key | Default | Extra |
| ------ | ------ | ------ | ------ | ------ | ------ |
| zgloszenie_id | int(11) | NO   | PRI | NULL    |       |
| najem_id      | int(11) | NO   | PRI | NULL    |       |

Tabela `nieruchomosci` posiada szczegółowe informacje na temat lokalu, łączy się z tabelami `adresy` oraz `wspolnoty`.
```sh
describe nieruchomosci;
```
| Field          | Type    | Null | Key | Default | Extra          |
| ------ | ------ | ------ | ------ | ------ | ------ |
| id             | int(11) | NO   | PRI | NULL    | auto_increment |
| cenaM2         | float   | NO   |     | NULL    |                |
| kwotaOplatyAdm | float   | NO   |     | NULL    |                |
| adres_id       | int(11) | YES  | MUL | NULL    |                |
| wspolnota_id   | int(11) | YES  | MUL | NULL    |                |

Tabela `platnosci` zawiera kwoty oraz terminy płatności za najem, łącząc się z tabelami `typyPlatnosci` oraz `najmy`.
```sh
describe platnosci;
```
| Field           | Type     | Null | Key | Default | Extra          |
| ------ | ------ | ------ | ------ | ------ | ------ |
| id              | int(11)  | NO   | PRI | NULL    | auto_increment |
| kwota           | float    | NO   |     | NULL    |                |
| terminPlatnosci | datetime | NO   |     | NULL    |                |
| dataPlatnosci   | datetime | NO   |     | NULL    |                |
| typPlatnosci_id | int(11)  | YES  | MUL | NULL    |                |
| najem_id        | int(11)  | YES  | MUL | NULL    |                |


```sh
describe statusyZgloszen;
```
| Field | Type        | Null | Key | Default | Extra          |
| ------ | ------ | ------ | ------ | ------ | ------ |
| id    | int(11)     | NO   | PRI | NULL    | auto_increment |
| nazwa | varchar(50) | NO   |     | NULL    |                |

```sh
describe typyPlatnosci;
```
| Field | Type        | Null | Key | Default | Extra          |
| ------ | ------ | ------ | ------ | ------ | ------ |
| id    | int(11)     | NO   | PRI | NULL    | auto_increment |
| nazwa | varchar(50) | NO   |     | NULL    |                |

Tabela `wspolnoty` posiada szczegółowe informacje na temat danej wspólnoty mieszkaniowej, łączy się z tabelą `adresy`.
```sh
describe wspolnoty;
```
| Field    | Type        | Null | Key | Default | Extra          |
| ------ | ------ | ------ | ------ | ------ | ------ |
| id       | int(11)     | NO   | PRI | NULL    | auto_increment |
| nazwa    | varchar(50) | NO   |     | NULL    |                |
| NIP      | varchar(50) | NO   |     | NULL    |                |
| REGON    | varchar(50) | YES  |     | NULL    |                |
| email    | varchar(50) | NO   |     | NULL    |                |
| telefon  | varchar(50) | NO   |     | NULL    |                |
| adres_id | int(11)     | YES  | MUL | NULL    |                |

Tabela `zgloszenia` służy do późniejszej obsługi zgłaszanych usterek, łączy się z tabelami `kategorieZgloszen` oraz `statusyZgloszen`.
```sh
describe zgloszenia;
```
| Field                  | Type        | Null | Key | Default | Extra          |
| ------ | ------ | ------ | ------ | ------ | ------ |
| id                     | int(11)     | NO   | PRI | NULL    | auto_increment |
| opis                   | varchar(50) | NO   |     | NULL    |                |
| kosztCalkowity         | float       | NO   |     | NULL    |                |
| kategoriaZgloszenia_id | int(11)     | YES  | MUL | NULL    |                |
| statusZgloszenia_id    | int(11)     | YES  | MUL | NULL    |                |

Tabela `zlecenia` łączy `firmyPodwykonawcze` oraz `zgloszenia` do obsługi naprawy usterek.
```sh
describe zlecenia;
```
| Field                 | Type     | Null | Key | Default | Extra          |
| ------ | ------ | ------ | ------ | ------ | ------ |
| id                    | int(11)  | NO   | PRI | NULL    | auto_increment |
| koszt                 | float    | NO   |     | NULL    |                |
| terminWykonania       | datetime | NO   |     | NULL    |                |
| dataWykonania         | datetime | NO   |     | NULL    |                |
| zgloszenie_id         | int(11)  | YES  | MUL | NULL    |                |
| firmaPodwykonawcza_id | int(11)  | YES  | MUL | NULL    |                |


   [dill]: <https://github.com/joemccann/dillinger>
   [git-repo-url]: <https://github.com/joemccann/dillinger.git>
   [john gruber]: <http://daringfireball.net>
   [df1]: <http://daringfireball.net/projects/markdown/>
   [markdown-it]: <https://github.com/markdown-it/markdown-it>
   [Ace Editor]: <http://ace.ajax.org>
   [node.js]: <http://nodejs.org>
   [Twitter Bootstrap]: <http://twitter.github.com/bootstrap/>
   [jQuery]: <http://jquery.com>
   [@tjholowaychuk]: <http://twitter.com/tjholowaychuk>
   [express]: <http://expressjs.com>
   [AngularJS]: <http://angularjs.org>
   [Gulp]: <http://gulpjs.com>

   [PlDb]: <https://github.com/joemccann/dillinger/tree/master/plugins/dropbox/README.md>
   [PlGh]: <https://github.com/joemccann/dillinger/tree/master/plugins/github/README.md>
   [PlGd]: <https://github.com/joemccann/dillinger/tree/master/plugins/googledrive/README.md>
   [PlOd]: <https://github.com/joemccann/dillinger/tree/master/plugins/onedrive/README.md>
   [PlMe]: <https://github.com/joemccann/dillinger/tree/master/plugins/medium/README.md>
   [PlGa]: <https://github.com/RahulHP/dillinger/blob/master/plugins/googleanalytics/README.md>
