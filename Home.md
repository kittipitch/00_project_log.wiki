Welcome to the 00_project_log wiki!

* Notes on Weather report Information Extraction
  * Papers
    * [Information Extraction:Techniques, Advances and Challenges](https://pdfs.semanticscholar.org/deb1/5c87789d54fb46c7ee93ee9950df7c1a2ab9.pdf)
    * There are project Webfoot & Crystal in 1997 that did this from [US National Weather Service](http://forecast.weather.gov/MapClick.php?lat=40.4406171870005&lon=-79.99588789699965#.WKz7ziGLSCg). No implementation detail provided but the author wrote a newer paper [Learning Information Extraction Rules for Semi-Structured and Free Text](http://homes.cs.washington.edu/~soderlan/soderland_ml99.pdf) with a system called [WHISK](http://www.cis.uni-muenchen.de/~yeong/Kurse/ws0809/WebDataMining/whisk.pdf)
    * [An Information Extraction Approach to English-Vietnamese Weather Bulletins Machine Translation](http://ieeexplore.ieee.org/document/5175986/?reload=true) - built their own regex and expanded it
    * [Information Extraction on Weather Forecasts with Semantic Technologies](http://link.springer.com/chapter/10.1007/978-3-319-41754-7_12) uses their own system called AEMIX
    * [Information Extraction from the Weather Reports in Serbian](http://ceur-ws.org/Vol-920/p105-vujicic-stankovic.pdf) uses [UNITEX](http://www-igm.univ-mlv.fr/~unitex)
    
  * There is no known corpus specifically for weather forecast/report that can be used. 
    * [List of English Copora](https://en.wikipedia.org/wiki/List_of_text_corpora#English_language)
    * However there are old newspaper archives which can be searched through
      * [findmypast.co.uk](http://search.findmypast.co.uk/search/british-newspapers?keywords=temperature&date=1950-01-01&date_offsetdate=1999-12-31)
      * [britishnewspaperarchive.co.uk](http://www.britishnewspaperarchive.co.uk/search/results/1950-01-01/1999-12-31?basicsearch=temperature&somesearch=temperature)
      * [newspaperarchive.com](https://newspaperarchive.com/tags/weather-forecast?&ndt=by&py=2010&pey=2019)
      * And more list from [wikipedia](https://en.wikipedia.org/wiki/Wikipedia:List_of_online_newspaper_archives)
  * Weather forecast comes in many formats but most are semi-structured
    * Example of Semi-structured: [Excite Weather](http://weatherbug.excite.com/World/Excite/WorldObservations.aspx?zcode=z4639&) [US National Weather Service](http://forecast.weather.gov/MapClick.php?lat=40.4406171870005&lon=-79.99588789699965#.WK12viGLSCh)
    * Example of Tables: 
      * [AccuWeather](http://www.accuweather.com/en/gb/old-aberdeen/ab24-3/february-weather/710762)
      * [Weather Underground](https://www.wunderground.com/history/airport/EGPD/2017/2/21/MonthlyCalendar.html?req_city=Old%20Aberdeen&req_statename=United%20Kingdom&reqdb.zip=00000&reqdb.magic=20&reqdb.wmo=03091#calendar)
  * There are IE system that are available but will need some adjustment to recognize weather data
    * University of Sheffield's [ANNIE](https://gate.ac.uk/sale/tao/splitch6.html#chap:annie)
    * Stanford's [OpenIE](http://nlp.stanford.edu/software/openie.html)
    * University Paris-Est Marne-la-Vallée's [UNITEX](http://www-igm.univ-mlv.fr/~unitex/)
    * University of Pittsburgh's [TIES](https://ties.dbmi.pitt.edu/)
    * IBM's [AlchemyLanguage](https://www.ibm.com/watson/developercloud/alchemy-language.html)
  
