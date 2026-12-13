# Demà, millor

Prototip iOS per al repte de l'Hospital del Mar a BitsxLaMarató 2026. Requereix iOS 17 o posterior.

## Versió ampliada

Les pestanyes són Avui, Patrons, Cost real i Calendari. Obre la roda superior dreta per accedir a les teves dades, la demo de 90 dies, el compte i els permisos. El calendari permet crear i corregir registres de dies anteriors.

El model local compara els cinc dies més semblants quan hi ha almenys deu parelles consecutives. Les associacions agrupades es mostren a partir de tres parelles. Són mínims de demostració. No hi ha estimació validada de risc clínic. Els 90 dies de la demo són inventats i no procedeixen de participants de Floodlight. La dificultat per caminar, concentrar-se i utilitzar les mans és autoinformada. La temperatura d’un registre en directe és una estimació actual, la històrica correspon a les 12 h a la ubicació seleccionada (la ubicació actual del dispositiu, si la persona hi era). Els canvis entre el dia i l’endemà usen mitjanes diàries quan estan disponibles.

A Cost real pots associar despeses amb una espera assistencial i consultar-les per comunitat. Els dies i imports són els declarats per la família. Els registres d’EQ-5D permeten anotar un perfil 5L obtingut amb l’instrument oficial. Cal obtenir els materials i l’autorització d’EuroQol per administrar el qüestionari dins l’app.

El núvol és opcional. Vegeu [estat dels comptes i permisos](Cloud/CONFIGURACIO.md). El diari i el model personal funcionen al telèfon amb el Mac apagat.

### Fonts

- [Repte Demà, millor, FIB](https://www-antic.fib.upc.edu/ca/la-marato)
- [Floodlight Open, estudi original](https://www.nature.com/articles/s41598-023-49299-4)
- [Open-Meteo, arxiu històric](https://open-meteo.com/en/docs/historical-weather-api)
- [EuroQol, obtenció de l’instrument](https://euroqol.org/register/obtain-eq-5d/how-to-obtain-eq-5d/)
- [NICE NG220, reconeixement de brots](https://www.nice.org.uk/guidance/ng220/chapter/Recommendations)
- [Canal Salut, signes d’ictus](https://canalsalut.gencat.cat/ca/salut-a-z/i/ictus/simptomes/)
- [CatSalut, prestacions ortoprotètiques](https://catsalut.gencat.cat/ca/serveis-sanitaris/prestacions-complementaries/prestacions-ortoprotetiques/)
- [Imserso, dependència](https://imserso.es/autonomia-personal-dependencia)
- [Model Qwen3-32B i llicència](https://huggingface.co/Qwen/Qwen3-32B)

## Compilar i generar IPA sense signar

Obre `DemaMillor.xcodeproj` a Xcode, o executa des de la carpeta del projecte:

```sh
xcodebuild -project DemaMillor.xcodeproj -scheme DemaMillor -configuration Release -sdk iphoneos -derivedDataPath build CODE_SIGNING_ALLOWED=NO build
mkdir -p packaging/Payload
cp -R build/Build/Products/Release-iphoneos/DemaMillor.app packaging/Payload/
(cd packaging && zip -qr ../DemaMillor.ipa Payload)
```

L'IPA de `outputs/DemaMillor-comptes.ipa` ja està compilat sense signatura. El paquet té el binari `arm64` i es pot seleccionar a Sideloadly per firmar-lo amb el teu compte. Si canvies el codi, torna a compilar i empaquetar.

## Guió de demo

1. Accepta desar dades de salut i, opcionalment, el temps. Fes un registre a **Avui**.
2. A la roda d’**Ajustos**, carrega l'exemple sintètic i torna a **Avui** per ensenyar la tendència i els factors.
3. Mostra el gràfic a **Patrons** i el càlcul de despeses i espera a **Cost real**.
4. Comparteix el resum només si el destinatari és apropiat; les dades de la demo són inventades.


## Compilació 11 — canvis

- Colors semàntics d’iOS i accents amb variants clara/fosca.
- Cas sintètic determinista de 90 dies, amb imatge i mesures simulades. Recarregar l’exemple des d’Ajustos per substituir l’exemple antic; l’acció demana confirmació.
- Cost històric durant les esperes: `CostHistory` i `aidID` opcional. Dates inclusives per dia natural. Els ajuts resolts resten el saldo actual, sense reduir la despesa històrica. Despeses no vinculades classificades per dates, sense duplicats al total global.
- Condicions del prototip amb acceptació explícita, versió i data. Recerca inactiva; no és un consentiment per a un estudi real.
- Estimació de fatiga: detalls dels factors i dels 10 dies de referència. Comparació del canvi tèrmic previst quan hi ha mitjanes equivalents disponibles. Estimació exploratòria sense validació clínica.
- Eliminació del compte: `Cloud/delete-account.sql` desplegat al projecte el 12/12/2026. Funció sense paràmetre d’usuari; actua només sobre `auth.uid()`. Elimina dades, permisos i usuari del servidor. La interfície demana confirmació i elimina el fitxer local del compte.

### Verificació i límits

Compilació Release i comprovacions del model: 90 entrades, contingut coherent de la demo, 1.000 EUR avançats i saldo net 0 EUR, interval de dates i vinculació d’ajut, còpia JSON, contrast dels accents. Al servidor s’ha comprovat que `anon` no pot executar l’eliminació i `authenticated` sí. No s’ha eliminat cap compte real durant la verificació ni s’ha fet prova visual completa en iPhone.

Abans d’ús amb dades reals: identificar responsable i contacte, documentar bases jurídiques i conservació, contractes amb proveïdors, revisió de riscos i de la informació RGPD. Les condicions del prototip no certifiquen compliment integral. Les còpies exportades o ja descarregades per un destinatari no poden retirar-se des d’eDem. HealthKit continua requerint perfil i signatura compatibles.
