# AnimeWorld-API
![AnimeWorld](https://img.animeworld.tv/general/AWGIFLOGO2.gif)

Welcome to the AnimeWorld-API wiki!

## Funzioni
- **def** [find](../Funzioni#def-find)

## Classi
- **class** [Anime](../Classi#class-anime)
- **class** [Episodio](../Classi#class-episodio)
- **class** [Server](../Classi#class-server)

### Exceptions
- **class** [ServerNotSupported(_Exception_)](../Exceptions#class-servernotsupportedexception)
- **class** [AnimeNotAvailable(_Exception_)](../Exceptions#class-animenotavailableexception)
- **class** [Error404(_Exception_)](../Exceptions#class-error404)
- **class** [DeprecatedLibrary(_Exception_)](../Exceptions#class-deprecatedlibrary)

## Esempio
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