Tegime jõudlustestid algselt JMeteris, kuid kahjuks ei teinud ta Webhostiga koostööd. Seega otsustasime teha jõudlustestid hoopis Loadimpactis. 

[Tulemused](https://app.loadimpact.com/load-test/17f5427a-4dba-43f6-ba6c-b337843cc2d6?charts=type%3D1%3Bsid%3D__li_bandwidth%3A1%3BdataKey%3Davg%3B%3Btype%3D1%3Bsid%3D__li_requests_per_second%3A1%3BdataKey%3Davg%3B%3Btype%3D1%3Bsid%3D__li_connections_active%3A1%3BdataKey%3Dvalue%3B%3Btype%3D8%3Bsid%3D__li_loadgen_cpu_utilization%3A1%3BdataKey%3Dvalue%3B%3Btype%3D8%3Bsid%3D__li_loadgen_memory_utilization%3A1%3BdataKey%3Dvalue%3B%3Btype%3D2%3Bsid%3D__li_url_1aaa470bde26368d398dccd9c91f8c3c%3A14%3A4005217%3A200%3AGET%3Bopt%3Davg%3Bval%3Dhttps%3A%2F%2Fwww.000webhost.com%2Fstatic%2Fdefault.000webhost.com%2Fjs%2Fvendor.js%3Fv%3BdataKey%3Davg&large-charts=type%3D1%3Bsid%3D__li_requests_per_second%3A1%3BdataKey%3Davg%3B%3Btype%3D8%3Bsid%3D__li_loadgen_cpu_utilization%3A1%3BdataKey%3Dvalue)

Testi pikkus oli 5 minutit ning maksimaalne kasutajate arv korraga lehel oli 50. Kõik saadetud päringud said ka ilusti vastuse, seega vigu kuskil ei tekkinud, mis on ilmselgelt hea. Maksimaalne ühe useri load time oli 4.44 sekundit, mis on päris normaalne, kuid muidugi võiks kiirem olla. Maksimaalne arv requeste sekundis oli 31.02 r/s. Kõige kauem võttis aega main.css-i lehe laadimisega. 

![](https://www.upload.ee/image/8444668/graaf.PNG)
Ajavahemikuks on sätitud 30 sekundit. Virtual User load timed kõiguvad vahemikus 2.87s kuni 4.2s. Imestama paneb natuke see, et paremal pool, kus on rohkem usereid active on load time natuke väiksem. Hetkes, kus oli 49 userit active oli load time 2.87 sekundit. 

VU load time = Load time for all HTTP transactions in scenario.

![](https://www.upload.ee/image/8445559/Hoiva2.PNG)


Kõikus vahemikust 2 sekundit kuni 10.47 sekundit. Kõige kõrgem oli load time kui oli active 42 kasutajat.
Acc. load time = Sum total of all individual load times


![](https://www.upload.ee/image/8445536/Hoiva.PNG)


