http://datacentar.io/api/ - osnovna putanja



GET election results grouped by territories:

/api/izbori/parlamentarni/godina/<int:godina>/teritorija

godina - {2000,2003,2008,2012,2014,2016}
e.g.
http://datacentar.io/api/izbori/parlamentarni/godina/2014/teritorija


GET election results for a given territory:

/api/izbori/parlamentarni/godina/<int:godina>/teritorija/<string:territory_slug>

e.g. 
http://datacentar.io/api/izbori/parlamentarni/godina/2016/teritorija/nis-crveni-krst

GET election results grouped by parties:

/api/izbori/parlamentarni/godina/<int:godina>/izborna-lista

GET election results for a given party:

/api/izbori/parlamentarni/godina/<int:godina>/izborna-lista/<string:izborna_lista_slug>

Presidential

Note: value of 'krug' parameter can be set to either 'prvi' or 'drugi'.

GET election results grouped by territories:

/api/izbori/predsjednicki/godina/<int:godina>/krug/<string:krug>/teritorija

GET election results for a given territory:

/api/izbori/predsjednicki/godina/<int:godina>/krug/<string:krug>/teritorija/<string:teritorija_slug>

GET election results grouped by candidates:

/api/izbori/predsjednicki/godina/<int:godina>/krug/<string:krug>/kandidat

GET election results for a given candidate:

/api/izbori/predsjednicki/godina/<int:godina>/krug/<string:krug>/kandidat/<string:kandidat_slug>
