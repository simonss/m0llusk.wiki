Tegime jõudlustestid algselt JMeteris, kuid kahjuks ei teinud ta Webhostiga koostööd. Seega otsustasime teha jõudlustestid hoopis Loadimpactis. 

Testi pikkus oli 5 minutit ning maksimaalne kasutajate arv korraga lehel oli 50. Kõik saadetud päringud said ka ilusti vastuse, seega vigu kuskil ei tekkinud, mis on ilmselgelt hea. Maksimaalne ühe useri load time oli 4.44 sekundit, mis on päris normaalne, kuid muidugi võiks kiirem olla. Maksimaalne arv requeste sekundis oli 31.02 r/s. Kõige kauem võttis aega main.css-i lehe laadimisega. 

![](https://www.upload.ee/image/8444668/graaf.PNG)
Ajavahemikuks on sätitud 30 sekundit. Virtual User load timed kõiguvad vahemikus 2.87s kuni 4.2s. Imestama paneb natuke see, et paremal pool, kus on rohkem usereid active on load time natuke väiksem. Hetkes, kus oli 49 userit active oli load time 2.87 sekundit. 

VU load time = Load time for all HTTP transactions in scenario.

![](https://www.upload.ee/image/8445559/Hoiva2.PNG)


Kõikus vahemikust 2 sekundit kuni 10.47 sekundit. Kõige kõrgem oli load time kui oli active 42 kasutajat.
Acc. load time = Sum total of all individual load times


![](https://www.upload.ee/image/8445536/Hoiva.PNG)


