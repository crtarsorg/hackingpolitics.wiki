http://datacentar.io/api/ - osnovna putanja



GET election results grouped by territories:

/api/izbori/parlamentarni/godina/<int:godina>/teritorija

godina - {2000,2003,2008,2012,2014,2016}

e.g.

http://datacentar.io/api/izbori/parlamentarni/godina/2014/teritorija


GET election results for a given territory:

/api/izbori/parlamentarni/godina/<int:godina>/teritorija/<string:territory_slug>

territory_slug - ["strpce","kosovska-kamenica","zubin-potok","vitina","kosovo-i-metohija","srbobran","sombor","senta","ruma","pancevo","odzaci","novi-sad-grad","novi-knezevac","novi-becej","gora","titel","nova-crnja","leposavic", "kovin","irig","indija" ,"kikinda","zrenjanin","sremska-mitrovica","zitiste","zabalj","vrsac","subotica","bela-crkva","sid","backi-petrovac","gnjilane","bac","zvecan","kosovo-polje","apatin","alibunar","nis-grad","kostolac","nis-mediana","nis-palilula","nis-crveni-krst","beograd-surcin","niska-banja","cacak","crna-trava", "ub","cuprija","orahovac","topola", "sokobanja", "svrljig","moravicki-okrug","raska","bogatic","razanj","priboj","kraljevo","pozarevac","pirot","beograd-sopot","paracin","osecina","pomoravski-okrug","novi-pazar","petrovac","negotin","mionica","stara-pazova", "kovacica","merosina","novo-brdo","medveda","malo-crnice", "ada","raca", "vrbas", "mali-zvornik","smederevska-palanka","zapadno-backi-okrug", "arilje","jagodina","backa-palanka","ljubovija","pozega","loznica","leskovac","pec","lajkovac","kursumlija","krusevac","beograd-mladenovac","koceljeva","knic","lipljan","kladovo","ivanjica","smederevo","zagubica","presevo","zabari","temerin","brus","beograd-stari-grad","obilic","gadzin-han", "zitorada","trgoviste", "vrnjacka-banja","podunavski-okrug","vladicin-han","sabac","svilajnac","gornji-milanovac","velika-plana","majdanpek","veliko-gradiste", "varvarin","becej", "trstenik","zlatiborski-okrug","valjevo","plandiste","kolubarski-okrug","zajecar", "kosovska-mitrovica","bosilegrad","uzice","bujanovac", "aleksandrovac","cicevac","nova-varos","bor", "boljevac","secanj","kanjiza", "rasinski-okrug","sremski-karlovci","mali-idos","pozarevac-grad","beograd-cukarica","surdulica", "srednje-banatski-okrug","pirotski-okrug","vladimirci", "sumadijski-okrug","lucani","beograd-zvezdara","aleksinac","despotovac", "kosovsko-pomoravski-okrug","beograd-novi-beograd","beograd-savski-venac","beocin","knjazevac", "beograd-grocka","prijepolje", "opovo","dimitrovgrad", "nis-pantelej", "batocina", "prizrenski-okrug","zajecarski-okrug","toplicki-okrug","beograd-vracar","kragujevac-grad","kosovsko-mitrovacki-okrug","kula","severno-banatski-okrug","beograd-obrenovac","cajetina","republika-srbija","raski-okrug", "doljevac", "beograd-barajevo","borski-okrug","golubac","pristina-grad", "vranje","krupanj", "arandelovac","centralna-srbija","branicevski-okrug", "prokuplje","backa-topola","vlasotince","vucitrn","vojvodina","tutin","blace","inostranstvo","lebane","sremski-okrug","jablanicki-okrug","kucevo","zavodi-za-izvrsenje-zavodskih-sankcija","pecinci","beograd-rakovica","lapovo","bela-palanka", "beograd-palilula","macvanski-okrug","nisavski-okrug", "kosjeric","pecki-okrug","bojnik","coka","beograd-zemun","bajina-basta","severno-backi-okrug","babusnica","grad-beograd","ljig","rekovac","juzno-backi-okrug","sjenica","beograd-vozdovac","kosovski-okrug","beograd-lazarevac", "pcinjski-okrug","juzno-banatski-okrug"]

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
