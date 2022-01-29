# AnimeWorld-API
![AnimeWorld](https://img.animeworld.tv/general/AWGIFLOGO2.gif)

Welcome to the AnimeWorld-API wiki!

## HOW TO START

### Installazione
Questa libreria richiede [Python 3.6](https://www.python.org/) o superiore.

È Possibile installarare la libreria tramite pip:
```shell script
pip install animeworld
```

### Utilizzo
Per ricercare un anime per nome nel sito di animeWolrd è possibile usare la funzione find().
```python
import animeworld as aw

res = aw.find("No game no life")
print(res)
```
La funzione estituirà un dizionario contentente per chiave il nome dell'anime e per valore il link della pagina di animeworld.
```python
{
	'name': 'No Game no Life',
	'link': 'https://www.animeworld.tv/play/no-game-no-life.IJUH1'
}
```
È Possibile anche scaricare gli episodi di un anime.
```python
import animeworld as aw

anime = aw.Anime(link="https://www.animeworld.tv/play/danmachi-3.Ydt8-")
for episodio in anime.getEpisodes():
    print("Episodio Numero: ", episodio.number)
        
    if(episodio.download()):
        print("scaricato")
    else:
        print("errore")

    if x.number == '1': break
```
```
Episodio Numero: 1
scaricato
```

## DOCS

### Funzioni
- **def** [find](../Funzioni#def-find)

### Classi
- **class** [Anime](../Classi#class-anime)
- **class** [Episodio](../Classi#class-episodio)
- **class** [Server](../Classi#class-server)

### Exceptions
- **class** [ServerNotSupported(_Exception_)](../Exceptions#class-servernotsupportedexception)
- **class** [AnimeNotAvailable(_Exception_)](../Exceptions#class-animenotavailableexception)
- **class** [Error404(_Exception_)](../Exceptions#class-error404)
- **class** [DeprecatedLibrary(_Exception_)](../Exceptions#class-deprecatedlibrary)

### Esempio
```python
import animeworld as aw

try:
    anime = aw.Anime(link="https://www.animeworld.tv/play/jaku-chara-tomozaki-kun.RDPHq")
    
    print("Titolo:", anime.getName()) # Titolo dell'anime

    print("\n----------------------------------\n")

    print("Trama:", anime.getTrama()) # Trama

    print("\n----------------------------------\n")

    print("Info:")
    info = anime.getInfo()
    for x in info: print(f"{x}: {info[x]}") # Informazioni presenti su Animeworld riguardanti l'anime

    print("\n----------------------------------\n")

    print("Episodi:")
    try:
        episodi = anime.getEpisodes()
    except (aw.ServerNotSupported, aw.AnimeNotAvailable) as error:
        print("Errore:", error)
    else:
        for x in episodi:
            print(f"\n-> Ep. {x.number}")
            for k in x.links:
                print(f"\t{k.name} - {k.link}")

            if x.number == '1':
                x.download()
except (aw.DeprecatedLibrary, aw.Error404) as error:
    print(error)

```