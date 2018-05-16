Tegime jõudlustestid algselt JMeteris, kuid kahjuks ei teinud ta Webhostiga koostööd. Seega otsustasime teha jõudlustestid hoopis Loadimpactis. 

[Tulemused](https://app.loadimpact.com/load-test/17f5427a-4dba-43f6-ba6c-b337843cc2d6?charts=type%3D1%3Bsid%3D__li_bandwidth%3A1%3BdataKey%3Davg%3B%3Btype%3D1%3Bsid%3D__li_requests_per_second%3A1%3BdataKey%3Davg%3B%3Btype%3D1%3Bsid%3D__li_connections_active%3A1%3BdataKey%3Dvalue%3B%3Btype%3D8%3Bsid%3D__li_loadgen_cpu_utilization%3A1%3BdataKey%3Dvalue%3B%3Btype%3D8%3Bsid%3D__li_loadgen_memory_utilization%3A1%3BdataKey%3Dvalue%3B%3Btype%3D2%3Bsid%3D__li_url_1aaa470bde26368d398dccd9c91f8c3c%3A14%3A4005217%3A200%3AGET%3Bopt%3Davg%3Bval%3Dhttps%3A%2F%2Fwww.000webhost.com%2Fstatic%2Fdefault.000webhost.com%2Fjs%2Fvendor.js%3Fv%3BdataKey%3Davg&large-charts=type%3D1%3Bsid%3D__li_requests_per_second%3A1%3BdataKey%3Davg%3B%3Btype%3D8%3Bsid%3D__li_loadgen_cpu_utilization%3A1%3BdataKey%3Dvalue)

Testi pikkus oli 5 minutit ning maksimaalne kasutajate arv korraga lehel oli 25. Maksimaalne arv requeste sekundis oli 31.02 r/s. Kõige kauem võttis aega main.css-i laadimisega. 

![](https://www.upload.ee/image/8444668/graaf.PNG)
![](https://www.upload.ee/image/8445536/Hoiva.PNG)