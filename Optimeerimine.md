Punkti saamiseks tuleb:
* Hinnata lahenduse optimaalsust mõne optimeerimistöörista või teenusega ning saadud soovitusi järgida või põhjendada, miks ei ole soovituse järgimine asjakohane.
* Tulemid tuleks esitada aruandena, kus on kirjas optimeerimise eelne seisund, järgne seisund, optimeerimisel tehtud tegevused ja põhjendused optimeerimisvõtete kasutamise või mitte kasutamise kohta. Aruanne tuleb esitada kas dokumendina Git-s või GitHub viki sektsioonina.

Analüüsimiseks kasutasime Google PageSpeed Insights'i.

PageSpeed Insights hinnangud enne optimeerimist:
* Avaleht: Mobile (72), Desktop (84) : https://paevakad1.000webhostapp.com/
* Täna (Tartu): Mobile (71), Desktop (85) : https://paevakad1.000webhostapp.com/index.php/Home#Tartu
* Täna (Tallinn): Mobile (73), Desktop (86) : https://paevakad1.000webhostapp.com/index.php/Home#Tallinn
* Homme: Mobile (73), Desktop (85) : https://paevakad1.000webhostapp.com/index.php/Home/homme
* Statistika: Mobile (72), Desktop (84) : https://paevakad1.000webhostapp.com/index.php/Home/statistika
* Login: Mobile (73), Desktop (86) : https://paevakad1.000webhostapp.com/index.php/Home/login
* Lemmikud: Mobile (73), Desktop (86) : https://paevakad1.000webhostapp.com/index.php/Home/favs
* Andmed: Mobile (71), Desktop (85) : https://paevakad1.000webhostapp.com/index.php/Home/user
* Sinu toidud: Mobile (68), Desktop (86) : https://paevakad1.000webhostapp.com/index.php/Home/foods

PageSpeed Insights optimeerimissoovitused:
* Eliminate render-blocking JavaScript and CSS in above-the-fold content
* Leverage browser caching
* Reduce server response time
* Enable compression
* Minify JavaScript, HTML & CSS
* Prioritize visible content

### Eliminate render-blocking Javascript and CSS in above-the-fold content

### Leverage browser caching

### Reduce server response time

### Enable compression
application/.htaccess faili muutsin  
Lehe külastajale saadetavad andmed pakitakse enne kokku, mis vähendab lehe laadimisaega. Kokkupakkimine on teostatud .htaccess faili GZip implementatsiooniga:  
```
<ifModule mod_gzip.c>
mod_gzip_on Yes
mod_gzip_dechunk Yes
mod_gzip_item_include file .(html?|txt|css|js|php|pl)$
mod_gzip_item_include handler ^cgi-script$
mod_gzip_item_include mime ^text/.*
mod_gzip_item_include mime ^application/x-javascript.*
mod_gzip_item_exclude mime ^image/.*
mod_gzip_item_exclude rspheader ^Content-Encoding:.*gzip.*
</ifModule>
```
Muutused peale lahendust:
* Avaleht: Mobile (+1), Desktop (+3)
* Täna (Tartu): Mobile (+2), Desktop (+1)
* Täna (Tallinn): Mobile (+0), Desktop (+0)
* Homme: Mobile (+0), Desktop (+0)
* Statistika: Mobile (+0), Desktop (+1)
* Login: Mobile (+3), Desktop (+0)
* Lemmikud: Mobile (+0), Desktop (+0)
* Andmed: Mobile (+2), Desktop (+1)
* Sinu toidud: Mobile (+3), Desktop (+0)

Kuna 000webhost pakub kokkupakkimisteenust vaikimisi text/html sisule ning ilmselt ei luba selle override'imist, siis ei olid muutused praktiliselt olematud. Chrome'i DevTools abil on näha, et kokkupakkimine toimub.

### Minify JavaScript, HTML & CSS

### Prioritize visible content



